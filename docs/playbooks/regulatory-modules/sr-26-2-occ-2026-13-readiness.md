# SR 26-2 / OCC Bulletin 2026-13: Model-Risk Transition Readiness

Guidance for FSI organizations navigating the April 2026 interagency model-risk management updates and the explicit generative AI exclusion.

!!! warning "Disclaimer"
    This module is provided for informational purposes only and does not constitute legal or regulatory advice. The regulatory interpretation of SR 26-2 and OCC Bulletin 2026-13 is evolving — consult legal counsel and your primary regulator for institution-specific guidance.

---

## Background

In April 2026, the Federal Reserve Board issued **SR 26-2** and the OCC issued **OCC Bulletin 2026-13**, updating the interagency framework for model risk management. OCC Bulletin 2011-12 was rescinded, and Federal Reserve SR 11-7 was superseded, on 17 April 2026. Both were replaced by revised interagency model risk management guidance (OCC Bulletin 2026-13; Federal Reserve SR 26-2). That guidance states that generative AI and agentic AI models are not within its scope.

- Federal Reserve guidance on model risk management (April 2011), superseded by SR 26-2
- OCC sound practices for model risk management (April 2011), rescinded by OCC Bulletin 2026-13

### The Generative AI Exclusion

SR 26-2 and OCC Bulletin 2026-13 **explicitly exclude generative AI and agentic AI systems** from the updated model-risk framework. The exclusion acknowledges that generative AI presents fundamentally different risk characteristics — non-deterministic outputs, emergent behavior, and the absence of traditional model validation techniques — that require separate regulatory treatment.

**What this means for Copilot governance:**

- Microsoft 365 Copilot, as a generative AI system, is **not governed by SR 26-2 / OCC 2026-13**
- The revised guidance does not cover generative AI, and the prior guidance has been replaced; firms govern generative AI model risk under their own model risk management policies
- Organizations can apply model risk management principles to Copilot deployments under their own policies, and monitor agency communications on AI
- The exclusion does not mean generative AI is unregulated; other applicable laws, regulations, and the firm's own policies continue to apply

!!! info "Regulatory Timeline"
    The agencies have said they plan to issue a request for information that addresses model risk management and banks’ use of AI, including generative AI and agentic AI. FSI organizations should monitor Federal Reserve, OCC, and FDIC communications. Until then, each firm governs generative AI model risk under its own model risk management policy.

---

## Impact Assessment: What Changes and What Does Not

### What SR 26-2 / OCC 2026-13 Changes (for Traditional Models)

| Area | Prior guidance (2011) | Revised guidance (SR 26-2 / OCC 2026-13) |
|------|-------------------------------|----------------------------------|
| **Scope** | Models used for decision-making, financial reporting, regulatory compliance | Risk-based; expected to be most relevant to banking organizations with over $30 billion in total assets; generative AI and agentic AI models are outside its scope |
| **Validation** | Effective challenge, independent validation | Model validation and monitoring, including validating conceptual soundness and outcomes analyses, tailored to the organization’s model risk profile |
| **Governance** | General board awareness | Governance and controls, including clear policies and roles and responsibilities |
| **Third-party model risk** | General vendor risk | More detailed third-party model due diligence and ongoing monitoring |
| **Enforceability** | Supervisory guidance | Does not set forth enforceable standards or prescriptive requirements |

### What Does NOT Change for Copilot (Generative AI Remains Under SR 11-7 / OCC 2011-12)

| Copilot Governance Area | Applicable Guidance | Framework Control |
|------------------------|--------------------|--------------------|
| Model inventory — documenting Copilot in the firm's AI system inventory | SR 11-7 / OCC 2011-12 principles (interim) | [Control 3.8](../../controls/pillar-3-compliance/3.8-model-risk-management.md) |
| Output validation — establishing review procedures for Copilot-generated content | SR 11-7 / OCC 2011-12 principles (interim) | [Control 3.8](../../controls/pillar-3-compliance/3.8-model-risk-management.md), [Control 3.5](../../controls/pillar-3-compliance/3.5-finra-2210-compliance.md) |
| Ongoing monitoring — tracking Copilot behavior and output quality | SR 11-7 / OCC 2011-12 principles (interim) | [Control 4.5](../../controls/pillar-4-operations/4.5-usage-analytics.md) |
| Vendor risk — Microsoft as the model provider | SR 11-7 / OCC 2011-12 + OCC Bulletin 2023-17 (third-party risk) | [Control 1.10](../../controls/pillar-1-readiness/1.10-vendor-risk-management.md) |
| Board reporting — generative AI risk reporting | SR 11-7 / OCC 2011-12 principles (interim) | [Control 3.8](../../controls/pillar-3-compliance/3.8-model-risk-management.md) |
| Third-party model governance — Anthropic, xAI | SR 11-7 / OCC 2011-12 + OCC Bulletin 2023-17 | [Control 3.8a](../../controls/pillar-3-compliance/3.8a-generative-ai-model-governance.md) |

---

## Readiness Checklist

Organizations should complete the following steps to maintain model-risk compliance during the transition period.

### Step 1: Classify AI Systems by Applicable Guidance

Separate the firm's AI/model inventory into two categories:

| Category | Applicable Guidance | Action Required |
|----------|--------------------|--------------------|
| **Traditional models** (credit scoring, pricing, fraud detection, AML, valuation) | SR 26-2 / OCC 2026-13 | Review model-risk policies and validation procedures against the revised guidance |
| **Generative and agentic AI** (Microsoft 365 Copilot, Copilot Studio agents, third-party LLMs) | SR 11-7 / OCC 2011-12 (interim) | Continue applying current model-risk principles; prepare for future generative AI guidance |

### Step 2: Update Model-Risk Policies

- Revise the firm's model-risk management policy to reference SR 26-2 / OCC 2026-13 for traditional models
- Add an explicit section documenting the generative AI exclusion and how the firm's own model risk management policy applies to Copilot and other generative AI tools
- Document the rationale for the classification decision in examination-ready format

### Step 3: Review Model Inventory Documentation

- Verify that Microsoft 365 Copilot is documented in the firm's model or AI system inventory
- Confirm the inventory entry records that generative AI is outside SR 26-2 / OCC 2026-13 and names the firm's own model risk management policy as the governing framework
- Document any Copilot Tuning deployments with tuning corpus metadata, snapshot versions, and approval chains
- Include third-party model providers (Anthropic, xAI) if enabled, with data flow documentation

### Step 4: Prepare for Forthcoming Generative AI Guidance

- Establish a monitoring process for Federal Reserve, OCC, and FDIC communications regarding generative AI model-risk guidance
- Identify the team responsible for analyzing and implementing new generative AI guidance when issued
- Consider whether current Copilot governance controls (this framework) provide a defensible baseline that demonstrates proactive risk management
- Document the firm's position: "We govern generative AI model risk under our own model risk management policy; SR 26-2 / OCC 2026-13 states that generative AI models are outside its scope"

### Step 5: Examination Readiness

Prepare documentation that demonstrates:

1. **Awareness** — The firm is aware of SR 26-2 / OCC 2026-13 and the explicit generative AI exclusion
2. **Classification** — The firm has classified its AI systems and applied the correct guidance to each category
3. **Internal framework** — The firm applies the firm's own model risk management policy to Copilot and other generative AI systems
4. **Monitoring posture** — The firm is actively monitoring agency communications on generative AI model risk
5. **Controls in place** — The firm has implemented governance controls for Copilot (this framework) that demonstrate proactive model-risk management

---

## Examiner Talking Points

When discussing Copilot model-risk governance during regulatory examinations:

- "We classify Microsoft 365 Copilot as a generative AI system, which SR 26-2 / OCC 2026-13 states is outside its scope. We govern its model risk under our own model risk management policy."
- "Our Copilot deployment is documented in our AI system inventory with risk assessment, output validation procedures, and ongoing monitoring under our own model risk management policy."
- "We are monitoring Federal Reserve, OCC, and FDIC communications on generative AI model risk, including the planned request for information on banks’ use of AI, and have identified the team responsible for responding."
- "For third-party model providers enabled within Copilot (Anthropic, xAI), we apply our own model risk management policy and OCC Bulletin 2023-17 third-party risk management guidance."

---

## Related Controls and Resources

- [Control 3.8 — Model Risk Management](../../controls/pillar-3-compliance/3.8-model-risk-management.md) — Primary control for Copilot model-risk governance
- [Control 3.8a — Generative AI Model Governance](../../controls/pillar-3-compliance/3.8a-generative-ai-model-governance.md) — Third-party model provider governance
- [Control 1.10 — Vendor Risk Management](../../controls/pillar-1-readiness/1.10-vendor-risk-management.md) — Microsoft and third-party vendor risk
- [State AI Laws Compliance Matrix](state-ai-laws-compliance-matrix.md) — State-level AI legislation
- [Regulatory Mappings](../../reference/regulatory-mappings.md) — Federal regulatory control mappings

---

*FSI Copilot Governance Framework v1.8.0 - July 2026*
