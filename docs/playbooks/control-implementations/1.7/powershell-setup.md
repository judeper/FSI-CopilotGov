# Control 1.7: SharePoint Advanced Management Readiness — PowerShell Setup

Automation scripts for configuring and monitoring SharePoint Advanced Management features.

## Prerequisites

- SharePoint Online Management Shell (latest version)
- SharePoint Admin role
- SharePoint Advanced Management access: an eligible Microsoft 365 base subscription plus either at least one user with a Microsoft Copilot license or the SharePoint Advanced Management Plan 1 add-on (some features, such as restricted site creation, need the add-on)

## Scripts

### Script 1: Review Tenant Sharing and Access Settings

```powershell
# Show tenant sharing and access settings and the Restricted SharePoint Search status (retiring; new enablement blocked from July 31, 2026). This doesn't check which SAM features are enabled.
# Requires: SharePoint Online Management Shell

Import-Module Microsoft.Online.SharePoint.PowerShell
Connect-SPOService -Url "https://<tenant>-admin.sharepoint.com"

$tenantSettings = Get-SPOTenant

Write-Host "=== Tenant Sharing and Access Settings ==="
Write-Host "Restricted Search Mode: $(Get-SPOTenantRestrictedSearchMode -ErrorAction SilentlyContinue)"
Write-Host "Conditional Access Policy: $($tenantSettings.ConditionalAccessPolicy)"
Write-Host "Allow Downloading NonWeb Viewable: $($tenantSettings.AllowDownloadingNonWebViewableFiles)"
Write-Host "External Sharing: $($tenantSettings.SharingCapability)"
Write-Host "Default Sharing Link Type: $($tenantSettings.DefaultSharingLinkType)"
Write-Host "Site Creation Default: $($tenantSettings.SelfSiteCreationDisabled)"
```

### Script 2: Configure Site Lifecycle Policy

```powershell
# Set up site lifecycle management for inactive sites
# Requires: SharePoint Online Management Shell
# NOTE: Site lifecycle management is configured via SharePoint admin center >
# Site lifecycle management. No PowerShell cmdlet exists for all policy
# thresholds, notifications, and enforcement settings.

Import-Module Microsoft.Online.SharePoint.PowerShell
Connect-SPOService -Url "https://<tenant>-admin.sharepoint.com"

# Site lifecycle policy must be configured in the admin portal:
#   SharePoint admin center > Site lifecycle management
#   - Configure inactive site, ownership, or attestation policies
#   - Use firm-approved thresholds (for example, 180 days for inactive-site review)
#   - Enable owner/admin notifications
#   - Configure enforcement or archival workflows where approved

Write-Host "Site lifecycle policy configuration:"
Write-Host "  Configure via: SharePoint admin center > Site lifecycle management"
Write-Host "  Example inactive-site review threshold: 180 days, subject to firm policy"
Write-Host "  Configure inactive site, ownership, or attestation policies"
Write-Host "  Enable owner/admin notifications: Yes"
Write-Host ""
Write-Host "Review inactive sites in SharePoint admin center > Sites > Active sites > Inactive filter"
```

### Script 3: Site Property Inventory Export

```powershell
# Export a site property inventory (sharing, sensitivity label, RCD flag, last content change). This isn't a Data access governance report; run those in the SharePoint admin center under Reports > Data access governance.
# Requires: SharePoint Online Management Shell

Import-Module Microsoft.Online.SharePoint.PowerShell
Connect-SPOService -Url "https://<tenant>-admin.sharepoint.com"

$sites = Get-SPOSite -Limit All -IncludePersonalSite $false
$governanceReport = @()

foreach ($site in $sites) {
    $detail = Get-SPOSite -Identity $site.Url -Detailed
    $governanceReport += [PSCustomObject]@{
        Url                    = $site.Url
        Title                  = $site.Title
        Template               = $site.Template
        SharingCapability      = $detail.SharingCapability
        SensitivityLabel       = $detail.SensitivityLabel
        ConditionalAccessPolicy = $detail.ConditionalAccessPolicy
        RestrictContentOrg     = $detail.RestrictContentOrgWideSearch
        LastContentModified    = $detail.LastContentModifiedDate
        StorageMB              = [math]::Round($detail.StorageUsageCurrent, 2)
        IsInactive             = ($detail.LastContentModifiedDate -lt (Get-Date).AddDays(-180))
        LockState              = $detail.LockState
    }
}

$inactive = ($governanceReport | Where-Object IsInactive).Count
$sensitive = ($governanceReport | Where-Object { $_.SensitivityLabel -ne "" }).Count
$rcdEnabled = ($governanceReport | Where-Object { $_.RestrictContentOrg -eq $true }).Count

Write-Host "=== Site Property Inventory Summary ==="
Write-Host "Total sites: $($governanceReport.Count)"
Write-Host "Inactive sites (>180 days): $inactive"
Write-Host "Labeled sites: $sensitive"
Write-Host "Sites with RCD enabled: $rcdEnabled"

$governanceReport | Export-Csv "SitePropertyInventory_$(Get-Date -Format 'yyyyMMdd').csv" -NoTypeInformation
```

### Script 4: Configure Restricted Access Control on Sensitive Sites

```powershell
# Apply Restricted Access Control (RAC) to sites containing NPI or MNPI
# RAC limits access to members of the configured groups (up to 10 Microsoft 365 or Microsoft Entra security groups) who also have permission to the content. Configure shared and private channel sites separately; external shared-channel participants aren't evaluated against RAC. By default, users can still share the site and its content with people outside the RAC groups (see AllowSharingOutsideRestrictedAccessControlGroups), and search and Copilot can take time to reflect the policy
# Requires: SharePoint Online Management Shell

Import-Module Microsoft.Online.SharePoint.PowerShell
Connect-SPOService -Url "https://<tenant>-admin.sharepoint.com"

$sensitiveSites = Import-Csv "SensitiveSites.csv"
# CSV must include columns: Url, RestrictedGroupId (a group to add to the site's RAC policy; on a group-connected site the connected Microsoft 365 group stays a RAC group unless you remove it, so check the groups with Get-SPOSite afterwards)

# Enable RAC at the tenant level (required before per-site RAC can be configured).
# Microsoft documents that this command might take up to one hour to take effect.
Set-SPOTenant -EnableRestrictedAccessControl $true

$configLog = @()

foreach ($site in $sensitiveSites) {
    try {
        # Enable RAC on the site, then add the designated group. The tenant setting above can take up to one hour to take effect; if a site fails here, re-run the script for that site later.
        # A site can have up to 10 Microsoft Entra security groups or Microsoft 365 groups.
        Set-SPOSite -Identity $site.Url -RestrictedAccessControl $true
        Set-SPOSite -Identity $site.Url -AddRestrictedAccessControlGroups $site.RestrictedGroupId

        $configLog += [PSCustomObject]@{
            Url    = $site.Url
            Status = "RAC Configured"
            Group  = $site.RestrictedGroupId
            Date   = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
        }
        Write-Host "RAC enabled on $($site.Url)"
    } catch {
        $configLog += [PSCustomObject]@{
            Url    = $site.Url
            Status = "Failed: $($_.Exception.Message)"
            Group  = $site.RestrictedGroupId
            Date   = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
        }
        Write-Warning "Failed to configure RAC on $($site.Url): $($_.Exception.Message)"
    }
}

$configLog | Export-Csv "RACConfiguration_$(Get-Date -Format 'yyyyMMdd').csv" -NoTypeInformation
Write-Host "RAC configuration complete. $($configLog | Where-Object Status -eq 'RAC Configured' | Measure-Object | Select-Object -ExpandProperty Count) sites configured."
```

### Script 5: Bulk Configure Site-Level Access Policies

```powershell
# For sensitive sites: allow sharing outside the organization only with external users already in your directory, and allow only limited, web-only access from unmanaged devices. First create the Microsoft Entra Conditional Access policy that uses app-enforced restrictions. WebPreviewableFiles is known to cause problems with PDF and image files.
# Requires: SharePoint Online Management Shell

Import-Module Microsoft.Online.SharePoint.PowerShell
Connect-SPOService -Url "https://<tenant>-admin.sharepoint.com"

$sensitiveSites = Import-Csv "SensitiveSites.csv"
$configLog = @()

foreach ($site in $sensitiveSites) {
    try {
        Set-SPOSite -Identity $site.Url `
            -SharingCapability "ExistingExternalUserSharingOnly" `
            -ConditionalAccessPolicy "AllowLimitedAccess" `
            -LimitedAccessFileType "WebPreviewableFiles"

        $configLog += [PSCustomObject]@{
            Url    = $site.Url
            Status = "Configured"
            Date   = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
        }
    } catch {
        $configLog += [PSCustomObject]@{
            Url    = $site.Url
            Status = "Failed: $($_.Exception.Message)"
            Date   = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
        }
    }
}

$configLog | Export-Csv "SAMSiteConfig_$(Get-Date -Format 'yyyyMMdd').csv" -NoTypeInformation
```

## Scheduled Tasks

| Task | Frequency | Purpose |
|------|-----------|---------|
| Tenant Settings Review | Monthly | Re-run Script 1 and check that tenant sharing and access settings haven't changed unexpectedly |
| Inactive Site Review | Monthly | Identify and act on inactive sites |
| Site Property Inventory Export | Quarterly | Export site properties, including RCD status, to review alongside the Data access governance reports |
| RAC Group Membership Review | Quarterly (Regulated) | Verify security group membership for all RAC-enabled sites |

## Next Steps

- See [Verification & Testing](verification-testing.md) to validate SAM configuration
- See [Troubleshooting](troubleshooting.md) for SAM-related issues
- Back to [Control 1.7: SharePoint Advanced Management](../../../controls/pillar-1-readiness/1.7-sharepoint-advanced-management.md)
