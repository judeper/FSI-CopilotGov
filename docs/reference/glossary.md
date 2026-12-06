# Glossary

Definitions of key terms, products, regulations, and concepts used throughout the FSI Copilot Governance Framework.

!!! warning "Disclaimer"
    This framework is provided for informational purposes only and does not constitute legal, regulatory, or compliance advice. See [full disclaimer](../disclaimer.md).

---

!!! note "Naming scope note"
    Microsoft is still using **Microsoft 365 Copilot**, **Microsoft 365 Copilot Chat**, and related labels in some SKU names, UI labels, Cloud Policy names, reports, and Microsoft Learn pages. This framework applies the rename claim-by-claim: current app and surface references are refreshed to **Microsoft Copilot** / **Microsoft Copilot Chat** where supported by primary-source wording, while exact SKU names, policy labels, historical references, and quoted Microsoft strings remain unchanged.

## Products and Services

### Agent 365
Microsoft's centralized platform for monitoring, managing, and configuring Copilot agents across Microsoft 365 apps, Copilot Studio, and third-party integrations.

### Anthropic Claude
A third-party foundation model provider available through Microsoft 365 Copilot Premium where Microsoft enables the provider. Governance review should consider provider-specific Product Terms, data-boundary commitments, and tenant eligibility.

### Agent Mode
See *Edit with Copilot*.

### Copilot in SharePoint
Previously referred to in some Microsoft Learn articles as AI in SharePoint. A SharePoint feature set that includes AI-assisted site creation, document library creation, autofill metadata columns, and related organization actions. Availability, preview/GA state, model-provider settings, and user/group scope are tenant-specific and should be verified in the SharePoint admin center and Microsoft 365 admin center before relying on generated metadata or structures for governance.

### Azure Information Protection (AIP)
Microsoft's cloud-based solution for classifying and protecting documents and emails by applying labels. Sensitivity labels in Microsoft Purview are the successor to AIP labels; the underlying encryption and rights management capabilities remain.

### Microsoft Copilot Chat
The chat experience now delivered through the Microsoft Copilot app and web entry points such as `copilot.cloud.microsoft` (previously Microsoft 365 Copilot Chat). Copilot Chat Basic uses web grounding and allows users to provide organizational data in the conversation; it does **not** automatically query all Microsoft Graph data the user can access. Full Microsoft Graph grounding across permitted organizational data requires Copilot Chat Premium through a Microsoft 365 Copilot license. PAYG can separately enable agents that have access to organizational content, but that is not the same as making Copilot Chat itself automatically Graph-grounded.

### Copilot Chat (Basic)
The no-additional-license tier of Copilot Chat available to Microsoft 365 users. Basic is web-grounded and can use organizational data that users explicitly provide, but it does not provide automatic tenant-wide Microsoft Graph grounding.

### Copilot Chat (Premium)
The paid tier of Copilot Chat included with a Microsoft 365 Copilot license. Provides Microsoft Graph grounding across permitted organizational data, priority access, and advanced features across Microsoft 365 apps.

### Copilot Cowork
A Microsoft 365 Copilot capability that enables delegation of multi-step business tasks to Copilot, with users able to monitor and intervene in the process. Cowork reached **general availability in June 2026**; access is now gated by usage-based billing on Copilot Credits (model responses, tools/skills, image generation, browser tasks), and the current **AI experiences enabled by usage-based billing** discovery setting lets users request access when billing is not yet enabled for them. Microsoft now documents that setting as deprecated pending replacement by a request-access control. For current model availability, preview flags, and provider-retention notes, review the current [Choose a model for Cowork](https://learn.microsoft.com/en-us/microsoft-365/copilot/cowork/cowork-models) page rather than relying on a static list. Cowork also includes an optional **Cowork Browsing** capability (off by default) that drives the user's local Microsoft Edge browser under Conditional Access, Purview DLP, browser management policy, and site allow/block/view-only rules.

### Copilot Pages
A collaborative AI-powered canvas created from Microsoft Copilot Chat responses. Users can convert a Copilot response into a Page for further editing and sharing. Copilot Pages (`.page` files) are stored in a user-owned SharePoint Embedded container shared with Copilot Notebooks and Loop My workspace, and creation is governed through Microsoft 365 Cloud Policy.

### Copilot Notebooks
An AI-assisted notebook surface in the Microsoft Copilot app for collecting, grounding, and working with related Copilot content. Copilot Notebooks use the same user-owned SharePoint Embedded container as Copilot Pages and Loop My workspace.

### Microsoft Copilot Search
The Search module in the Microsoft Copilot app and its Microsoft 365 admin center management experience. Microsoft Copilot Search helps users discover Microsoft 365 and configured third-party data source content within their existing permissions.

### Copilot Studio
Microsoft's agent authoring environment for creating declarative, custom, and pro-code agents. SharePoint declarative agents and Agent 365 inventory/policy oversight are covered by this framework; detailed Copilot Studio build, environment, ALM, and model-card governance belongs in FSI-AgentGov.

### Copilot Tuning
A preview capability for organizations with 5,000 or more Microsoft 365 Copilot licenses to create fine-tuned AI agents from proprietary organizational data. Microsoft Learn states that eligible tenants see Copilot Tuning in the admin center and it is enabled by default during preview, so organizations should review enablement before users request access. Includes admin controls for enabling/disabling per user or group, request access workflows, and data residency enforcement.

### Declarative Agents
Custom Copilot agents defined through configuration (not code) that scope Copilot's behavior to specific data sources, instructions, and capabilities. Can be created in Copilot Studio, SharePoint, or Teams developer tools.

### DSPM for AI (Data Security Posture Management for AI)
A Microsoft Purview capability that provides visibility into AI usage across the organization, identifies data risks related to AI interactions, and helps manage AI-related compliance. In the current experience, these capabilities are surfaced from **Microsoft Purview > Solutions > DSPM**, with older AI hub references retained only for classic DSPM-era navigation.

### Edit with Copilot
Formerly known as "Agent Mode." An iterative, multi-step document creation and refinement experience in Word, Excel, and PowerPoint. Available to all Microsoft 365 users; unlicensed users are limited to web data sources only.

### Frontier preview program
Microsoft's opt-in preview channel for early-stage Copilot capabilities. Frontier scoping in Copilot > Settings > Frontier selects which users and admin accounts in the tenant have Frontier access; preview capabilities such as Microsoft Scout resolve their admin and user surfaces only when Frontier is scoped. Preview features may have restricted functionality, are subject to preview terms, and may change before general availability.

### Entra Agent ID
A unique identity assigned to Copilot agents in Microsoft Entra ID, enabling security and compliance tracking, policy enforcement, and audit trail for agent activities.

### Graph Connectors
Connectors that bring external data (from third-party systems, databases, or file shares) into the Microsoft Graph, making that data searchable and available to Copilot for grounding. Each connector requires security review as it expands Copilot's data access surface.

### Microsoft 365 Copilot
Microsoft's licensed, work-grounded AI assistant embedded across Microsoft 365 applications. The standalone app is now named Microsoft Copilot, while the add-on license and many admin/report surfaces continue to use Microsoft 365 Copilot. Copilot uses large language models (LLMs) grounded in organizational data accessed through the Microsoft Graph and operates within the user's existing permission boundaries.

### Copilot orchestrator
The orchestration layer for Microsoft 365 Copilot that coordinates prompts, retrieval from Microsoft Graph and Copilot Search, tool use, responsible AI processing, and foundation model calls. Microsoft Learn describes Microsoft 365 Copilot as acting as an *orchestrator*. *"Microsoft 365 Brain"* is an informal term for this layer and is not canonical Microsoft product terminology.

### Microsoft Defender for Cloud Apps
A Cloud Access Security Broker (CASB) that provides visibility, control, and threat protection for cloud services including Microsoft 365. Used to create browser-session policies for supported Microsoft 365 web apps, discover and govern Shadow AI, and complement Purview audit records when governing Copilot usage.

### Microsoft Entra ID
Microsoft's cloud-based identity and access management service. Provides Conditional Access, identity protection, and access governance capabilities used to control who can access Copilot and under what conditions.

### Microsoft Graph
The unified API and data model that connects Microsoft 365 services. Copilot uses the Microsoft Graph to access emails, files, chats, meetings, and other organizational data when generating responses. Users' existing permissions govern what Graph data Copilot can access.

### Microsoft Purview
Microsoft's unified data governance, risk, and compliance platform. Includes information protection (sensitivity labels), DLP, audit, retention, eDiscovery, communication compliance, information barriers, insider risk management, and DSPM for AI.

### Microsoft Scout
A Frontier-preview, endpoint-installed, agentic Copilot experience delivered as a native app for Windows 11 or later and macOS 12 or later. Scout can read and write local workspace files, execute shell commands (per-command permission modes), drive a browser through Playwright, reach into Microsoft 365 and Work IQ, load skills and subagents, and schedule or trigger automations. Access is gated by three independent admin gates — Frontier scoping in the M365 admin center, Intune endpoint policy (`AllowScoutFrontierAccess` on Windows or a macOS `.mobileconfig`) combined with an admin attestation, and a per-user **GitHub Copilot Business or Enterprise** entitlement on a linked GitHub account. Session and memory data are stored in OneDrive; **automation instructions and tool output are stored locally on the endpoint and are outside the Microsoft 365 Data Protection Addendum (DPA)**. Some inference is processed through **GitHub Copilot and third-party model providers** under those providers' separate terms, outside M365 residency, retention, sensitivity-label enforcement, and eDiscovery. Governed by [Control 4.16](../controls/pillar-4-operations/4.16-microsoft-scout-governance.md).

### Model Context Protocol (MCP)
An open protocol for exposing tools, data sources, and prompts to AI agents. Copilot surfaces that support MCP (including federated Copilot connectors under [Control 2.16](../controls/pillar-2-security/2.16-federated-connector-mcp-governance.md)) can call MCP servers as extensibility. MCP servers may be local or remote, may authenticate differently from Microsoft-managed connectors, and may egress data outside the M365 DPA — treat them under connector and extensibility governance ([Control 4.13](../controls/pillar-4-operations/4.13-extensibility-governance.md)) with MCP-specific approvals for data path, authentication mechanism, and external egress.

### Microsoft Sentinel
Microsoft's cloud-native Security Information and Event Management (SIEM) and Security Orchestration, Automation, and Response (SOAR) solution built on Azure. Used to collect, analyze, and respond to Copilot audit data at enterprise scale.

### Plugins
Extensions that allow Copilot to interact with external services and APIs during a conversation. Plugins can retrieve real-time data, perform actions, or connect to line-of-business applications. Each plugin requires governance review for data handling and security.

### Restricted Content Discovery (RCD)
The current Microsoft-recommended per-site discoverability control for Microsoft 365 Copilot governance, replacing Restricted SharePoint Search (RSS) which is retiring. RCD is a site-level setting that excludes specific SharePoint sites from organization-wide search results and Copilot grounding while leaving permissions and direct user access unchanged. RCD also removes AI-powered entry points (Copilot button, AI action menus) from restricted sites. Requires a Microsoft 365 Copilot license, which includes the SharePoint Advanced Management capabilities RCD depends on. Cannot be applied to OneDrive sites. *(See [Control 1.3](../controls/pillar-1-readiness/1.3-restricted-sharepoint-search.md).)*

### Restricted SharePoint Search (RSS)
**Legacy — retiring.** A SharePoint Admin Center tenant-level setting that limited Copilot Chat's grounding to a curated allow-list of up to 100 SharePoint sites. Useful during Copilot onboarding for organizations needing a temporary positive-list posture while permissions and labels were remediated. RSS is retiring: Microsoft has blocked new enablement starting July 31, 2026. Organizations with existing RSS configurations should plan migration to Restricted Content Discovery (RCD), which is the current per-site discoverability control. *(See [Control 1.3](../controls/pillar-1-readiness/1.3-restricted-sharepoint-search.md).)*

### Semantic Index
Microsoft's AI-powered index that enhances Microsoft 365 search and Copilot grounding by understanding the meaning and relationships in organizational content. The Semantic Index processes content that users already have access to and respects existing permissions.

### SharePoint Advanced Management (SAM)
An add-on for SharePoint that provides advanced governance capabilities including oversharing reports, data access governance reports, inactive site policies, and site lifecycle management. Important for pre-deployment Copilot readiness assessments.

### SpaceXAI Grok
A third-party foundation model provider (Grok models operated by SpaceXAI) available in preview. As an independent processor it is used with Copilot Studio and Copilot Cowork and is hosted outside Microsoft-managed environments under xAI's separate terms; as a Microsoft subprocessor (Frontier-program preview) it is supported in Copilot in Word, Excel, and PowerPoint under the Microsoft Product Terms and DPA, except as disclosed. Because provider terms and processing boundaries differ from the Microsoft-hosted default path, organizations should review enablement, data handling, and risk approvals before use.

### Viva Insights
Part of the Microsoft Viva suite providing productivity and wellbeing insights. Includes a Copilot dashboard showing organizational Copilot adoption and usage patterns. Used for Copilot governance monitoring and license optimization.

### Viva Engage
Enterprise social networking service within Microsoft Viva (formerly Yammer). Copilot in Viva Engage assists with drafting posts and summarizing discussions.

### Work IQ
A workplace intelligence layer that continuously builds a permission-aware semantic understanding across Microsoft 365 and external systems, allowing Copilot and agents to prioritize and personalize assistance using work context. It is distinct from per-user Copilot memory.

### xAI Grok
Former name for [SpaceXAI Grok](#spacexai-grok); see that entry.

---

## Governance and Security Concepts

### Authoritative Sources
SharePoint sites designated by administrators as authoritative content in the Microsoft 365 admin center. These sites rank higher in Microsoft Copilot Search results and improve the trustworthiness of AI-generated answers.

### Auto-labeling
The ability to automatically apply sensitivity labels to content based on sensitive information type detection or other conditions, without requiring user action. Includes client-side auto-labeling (label recommendation) and service-side auto-labeling (automatic application).

### Baseline Security Mode (BSM)
An opt-in secure-by-default configuration in the Microsoft 365 Admin Center that enforces a minimum security baseline across Office, Exchange, Teams, SharePoint, and Entra. Covers approximately 18–20 settings including authentication, file handling, and room device controls.

### Conditional Access
Microsoft Entra ID policies that control access to cloud applications based on conditions such as user identity, device compliance, location, sign-in risk, and application sensitivity. Used to require specific conditions (e.g., compliant device, MFA) for Copilot access.

### Communication Compliance
A Microsoft Purview solution that helps organizations detect, capture, and act on potentially inappropriate messages. In FSI contexts, used to implement FINRA 3110 supervisory review requirements for Copilot-assisted communications.

### Data Loss Prevention (DLP)
Microsoft Purview policies that identify, monitor, and protect sensitive information across Microsoft 365 services. DLP policies can be applied to the Microsoft 365 Copilot location to scan Copilot interactions for sensitive content.

### Discovery Amplification
The phenomenon where Copilot makes existing permissions problems more visible and impactful. If a user has access to content they should not see (due to overly broad permissions), Copilot can surface that content more readily than traditional search. This is not a Copilot security flaw — it is an amplification of existing permission gaps.

### Domain Exclusion
An administrative control that allows specifying external domains to exclude from Microsoft 365 Copilot web grounding. Excluded domains are not referenced in AI-generated responses, while web grounding continues to function for all other sources.

### eDiscovery
The process of identifying, collecting, producing, and reviewing electronically stored information (ESI) for legal, regulatory, or investigative purposes. Microsoft Purview eDiscovery enables searching and exporting Copilot interaction data.

### Editor
A sensitivity label permission level (formerly "Co-Author") that grants view, edit, copy, and print rights to labeled content. When the level is configured in the Microsoft Purview portal, "Save As, Export" is not included — assign it through custom permissions where it is required. See also *Restricted Editor*.

### Graph Grounding
The process by which Copilot retrieves relevant organizational data from the Microsoft Graph to inform its responses. Grounding data includes emails, documents, chats, meetings, and other Microsoft 365 content the user can access.

### Information Barriers (IB)
Microsoft Purview policies that restrict communication and collaboration between specific groups of users. In FSI, information barriers support compliance with MNPI walls between departments such as investment banking and research.

### Label Inheritance
The behavior where Copilot applies the highest-priority sensitivity label from the source items used to generate new content. For example, if Copilot references one "Internal" document and one "Confidential" document, the new content inherits the "Confidential" label. Supported for Copilot in Word, Copilot in PowerPoint, and Copilot in Outlook.

### Oversharing
A condition where Microsoft 365 content is accessible to more users than intended, typically due to broad SharePoint permissions (e.g., "Everyone except external users"), open Microsoft 365 Group membership, or permissive OneDrive sharing defaults. Copilot amplifies the impact of oversharing through discovery amplification.

### RAG (Retrieval-Augmented Generation)
An AI architecture pattern where a language model retrieves relevant data from external sources (in Copilot's case, the Microsoft Graph) and incorporates it into generated responses. RAG enables Copilot to provide contextual, organization-specific answers rather than relying solely on its training data.

### Restricted Editor
Renamed sensitivity label permission level (formerly "Reviewer"). See also *Editor*.

### Sensitivity Labels
Classification labels applied to documents, emails, and other content that define how the content should be protected. Labels can enforce encryption, content marking (headers, footers, watermarks), access restrictions, and DLP policy matching.

### Zero Trust
A security model based on the principle of "never trust, always verify." Every access request is authenticated, authorized, and encrypted regardless of network location. Microsoft's Zero Trust architecture applies to Copilot governance through Conditional Access, device compliance, identity protection, and data classification.

---

## Regulatory Bodies and Regulations

### CFPB (Consumer Financial Protection Bureau)
Federal agency responsible for consumer protection in the financial sector. Issues guidance on unfair, deceptive, or abusive acts or practices (UDAAP) that may apply to AI-generated consumer communications.

### FDIC (Federal Deposit Insurance Corporation)
Federal agency that provides deposit insurance and examines state-chartered banks.

### FFIEC (Federal Financial Institutions Examination Council)
Interagency body that prescribes uniform principles, standards, and examination procedures for federal financial institution regulators. The FFIEC IT Examination Handbook provides examination guidance that applies to AI governance.

### FINRA (Financial Industry Regulatory Authority)
Self-regulatory organization that oversees broker-dealers in the United States. Issues rules governing communications (2210), supervision (3110), and books and records (4511) that apply to Copilot usage.

### FINRA Rule 2210 — Communications with the Public
Governs content standards, approval requirements, and filing obligations for broker-dealer communications. Copilot-drafted communications to retail customers may be subject to principal pre-approval and content standards requirements.

### FINRA Rule 3110 — Supervision
Requires broker-dealers to establish and maintain written supervisory procedures and to supervise associated persons. Copilot interactions may fall within the scope of supervisory review requirements.

### FINRA Rule 4511 — General Requirements for Books and Records
Requires broker-dealers to make and preserve books and records as prescribed. Copilot interaction data may constitute records that must be retained and produced upon regulatory request.

### GLBA (Gramm-Leach-Bliley Act)
Federal law requiring financial institutions to explain their information-sharing practices and safeguard sensitive data. Section 501(b) requires institutions to develop a comprehensive information security program.

### OCC (Office of the Comptroller of the Currency)
Federal agency that charters, regulates, and supervises national banks and federal savings associations. Issues guidance including OCC Bulletin 2026-13 on model risk management. OCC Bulletin 2011-12 was rescinded, and Federal Reserve SR 11-7 was superseded, on 17 April 2026. Both were replaced by revised interagency model risk management guidance (OCC Bulletin 2026-13; Federal Reserve SR 26-2). That guidance states that generative AI and agentic AI models are not within its scope.

### OCC Bulletin 2026-13 / Fed SR 26-2 — Model Risk Management
Revised interagency guidance on sound model risk management practices for banking organizations (April 2026). It does not set forth enforceable standards or prescriptive requirements, and generative AI and agentic AI models, such as Copilot, are not within its scope.

### SEC (Securities and Exchange Commission)
Federal agency that regulates securities markets and protects investors. Issues rules governing record-keeping (17a-3/4), privacy (Reg S-P), and best interest (Reg BI).

### SEC Rule 17a-3 — Records to be Made
Specifies the records that broker-dealers must create and maintain, including memoranda of orders, trades, and written communications.

### SEC Rule 17a-4 — Records to be Preserved
Specifies retention periods and storage requirements for broker-dealer records. Requires 3-6 year retention depending on record type and WORM-compliant storage for electronic records.

### SEC Regulation Best Interest (Reg BI)
Requires broker-dealers to act in the best interest of retail customers. Imposes disclosure, care, conflict of interest, and compliance obligations that may apply when Copilot assists with client-facing recommendations.

### SEC Regulation S-P — Privacy of Consumer Financial Information
Requires broker-dealers, investment companies, and investment advisers to protect the security and confidentiality of customer records and information.

### SOX (Sarbanes-Oxley Act)
Federal law establishing requirements for public company financial reporting, internal controls, and corporate governance. Sections 302 and 404 require CEO/CFO certification of internal controls and auditor attestation.

### SR 11-7
Superseded Federal Reserve letter on model risk management; see OCC Bulletin 2026-13 / Fed SR 26-2.

### UDAAP (Unfair, Deceptive, or Abusive Acts or Practices)
Prohibition under federal consumer financial protection law against unfair, deceptive, or abusive acts or practices. AI-generated communications and recommendations may be evaluated under UDAAP standards.

---

## Acronyms

| Acronym | Definition |
|---------|-----------|
| AIP | Azure Information Protection |
| BSM | Baseline Security Mode |
| CA | Conditional Access |
| CASB | Cloud Access Security Broker |
| CFPB | Consumer Financial Protection Bureau |
| DLP | Data Loss Prevention |
| DSPM | Data Security Posture Management |
| EDM | Exact Data Match |
| ESI | Electronically Stored Information |
| FDIC | Federal Deposit Insurance Corporation |
| FFIEC | Federal Financial Institutions Examination Council |
| FINRA | Financial Industry Regulatory Authority |
| FSI | Financial Services Industry |
| GLBA | Gramm-Leach-Bliley Act |
| GRC | Governance, Risk, and Compliance |
| IB | Information Barriers |
| LLM | Large Language Model |
| MFA | Multi-Factor Authentication |
| MNPI | Material Nonpublic Information |
| OCC | Office of the Comptroller of the Currency |
| RAG | Retrieval-Augmented Generation |
| RCD | Restricted Content Discovery |
| RSS | Restricted SharePoint Search |
| SAM | SharePoint Advanced Management |
| SEC | Securities and Exchange Commission |
| SIEM | Security Information and Event Management |
| SIT | Sensitive Information Type |
| SOAR | Security Orchestration, Automation, and Response |
| SOX | Sarbanes-Oxley Act |
| UDAAP | Unfair, Deceptive, or Abusive Acts or Practices |
| WORM | Write Once Read Many |

---

*FSI Copilot Governance Framework v1.8.0 - July 2026*
