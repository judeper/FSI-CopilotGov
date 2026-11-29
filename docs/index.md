---
hide:
  - navigation
  - toc
---

<div class="hero" markdown>

# M365 Copilot Governance for **Financial Services**

Govern Microsoft 365 Copilot with confidence across every M365 application.
{{ counts.controls }} controls, {{ counts.playbooks_total }} playbooks, and regulatory mappings for
FINRA, SEC, SOX, and GLBA compliance.

[Get Started](getting-started/quick-start.md){ .md-button .md-button--primary }
[View Controls](controls/index.md){ .md-button }

</div>

<div class="metrics-strip">
  <div class="metric">
    <span class="metric-number">{{ counts.controls }}</span>
    <span class="metric-label">Controls</span>
  </div>
  <div class="metric">
    <span class="metric-number">{{ counts.playbooks_total }}</span>
    <span class="metric-label">Playbooks</span>
  </div>
  <div class="metric">
    <span class="metric-number">{{ counts.pillars }}</span>
    <span class="metric-label">Governance Pillars</span>
  </div>
  <div class="metric">
    <span class="metric-number">3</span>
    <span class="metric-label">Governance Levels</span>
  </div>
</div>
<p class="metrics-regulations">
  FINRA · SEC · SOX · GLBA · OCC/SR 11-7
</p>

## Quick Start by Role

<div class="grid cards" markdown>

-   :material-shield-check:{ .lg .middle } **Compliance Officer**

    ---

    Map controls to FINRA, SEC, SOX, and GLBA requirements.
    Understand governance levels and regulatory mappings.

    [:material-arrow-right: Executive Summary](framework/executive-summary.md)

-   :material-cog:{ .lg .middle } **M365 Admin**

    ---

    Configure Copilot governance controls, admin toggles,
    and DLP policies across your tenant.

    [:material-arrow-right: Quick Start](getting-started/quick-start.md)

-   :material-security:{ .lg .middle } **IT Security / InfoSec**

    ---

    Implement DLP, conditional access, information barriers,
    and security controls for Copilot.

    [:material-arrow-right: Security Controls](controls/index.md)

-   :material-file-document-check:{ .lg .middle } **Examination Readiness**

    ---

    Prepare for FINRA/SEC examinations with
    audit logging, retention, and evidence standards.

    [:material-arrow-right: Regulatory Mappings](reference/regulatory-mappings.md)

-   :material-chart-bar:{ .lg .middle } **Governance Scorecard**

    ---

    Assess your governance posture across all {{ counts.controls }} controls
    with the interactive scorecard tool.

    [:material-arrow-right: Start Assessment](assessment/index.md)

</div>

## Framework Architecture

<div class="arch-diagram" markdown>
<div class="arch-layer">
<div class="arch-label">Governance Levels</div>
<div class="arch-row">
<div class="arch-card arch-zone">
<strong>Baseline</strong>
Minimum viable governance
</div>
<div class="arch-card arch-zone">
<strong>Recommended</strong>
Production best practices
</div>
<div class="arch-card arch-zone">
<strong>Regulated</strong>
Examination-ready
</div>
</div>
</div>
<div class="arch-arrow">▼</div>
<div class="arch-layer">
<div class="arch-label">{{ counts.controls }} controls across {{ counts.pillars }} Pillars</div>
<div class="arch-row">
<div class="arch-card arch-pillar">
<strong>Readiness</strong>
16 controls
</div>
<div class="arch-card arch-pillar">
<strong>Security</strong>
17 controls
</div>
<div class="arch-card arch-pillar">
<strong>Compliance</strong>
15 controls
</div>
<div class="arch-card arch-pillar">
<strong>Operations</strong>
16 controls
</div>
</div>
</div>
<div class="arch-arrow">▼</div>
<div class="arch-layer">
<div class="arch-label">Copilot Surfaces Covered</div>
<div class="arch-row">
<div class="arch-card arch-reg">
<strong>Productivity</strong>
Word, Excel, PPT
</div>
<div class="arch-card arch-reg">
<strong>Communication</strong>
Outlook, Teams
</div>
<div class="arch-card arch-reg">
<strong>Collaboration</strong>
SharePoint, OneDrive
</div>
<div class="arch-card arch-reg">
<strong>AI-Native</strong>
Copilot Chat, Pages
</div>
</div>
</div>
</div>

## Companion Repository

| Site | Description |
|------|-------------|
| [FSI Agent Governance](https://judeper.github.io/FSI-AgentGov/) | For Copilot Studio, Agent Builder, and custom AI agents (FSI-AgentGov: 79 controls) |
| [FSI Copilot Governance](https://judeper.github.io/FSI-CopilotGov/) | This site — M365 Copilot governance ({{ counts.controls }} controls) |

### What This Framework Does *Not* Cover

This framework governs the **Microsoft 365 Copilot surface**, including the Copilot-side controls for agents. The following adjacent domains are **out of scope** here:

- **Copilot Studio agents, declarative agents, Agent Builder, custom pro-code agents**, beyond the Copilot-side controls in this framework (for example, Controls 2.14 and 4.14) — agent registration, risk tiering, environment zoning, model-card review → covered by [FSI-AgentGov](https://github.com/judeper/FSI-AgentGov).
- **Power Platform ALM** — solutions, environment variables, connection references, `deploymentSettings.template.json`, managed-solution promotion, `pac cli` → covered by FSI-AgentGov + Microsoft's [Copilot Studio ALM guidance](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/alm).
- **Power Platform DLP** (connector classification, environment routing) → covered by FSI-AgentGov.
- **Tenant identity / Conditional Access design**, privileged identity management, network segmentation → owned by your existing Entra and security-engineering programs.
- **Records-management, supervisory-policy authoring, exam-response procedures** → owned by your compliance, legal, and RIM programs (this framework provides the *evidence plumbing*, not the policy text).

See [Governance Fundamentals → What This Framework Does Not Cover](framework/governance-fundamentals.md#what-this-framework-does-not-cover) for the full table, and [Relationship to FSI-AgentGov](framework/relationship-to-agentgov.md) for the boundary map.

---

!!! warning "Disclaimer"
    This framework is provided for informational purposes only and does not constitute legal, regulatory, or compliance advice. See [full disclaimer](disclaimer.md).
