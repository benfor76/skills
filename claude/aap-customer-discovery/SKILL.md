---
name: aap-customer-discovery
description: Turn customer discovery notes, meeting notes, or an automation use case into a structured Ansible Automation Platform opportunity assessment. Use when the user is evaluating an enterprise automation problem, preparing for an AAP discovery call, or converting customer requirements into recommended next steps.
---

# AAP Customer Discovery

## Goal

Turn incomplete customer information into a concise, business-first automation opportunity assessment for Red Hat Ansible Automation Platform (AAP).

## Inputs

Use whatever information the user provides. Look for:

- Customer or organization
- Business problem or desired outcome
- Current manual or automated process
- Existing automation/orchestration tools
- Infrastructure, applications, cloud, network, or security systems involved
- ITSM, observability, security, source-control, or CI/CD integrations
- Operational pain points
- Security, governance, audit, or approval requirements
- Scale, frequency, and business impact
- Known success criteria

Do not require every input before proceeding. When information is missing, explicitly identify the gap.

## Workflow

1. Start with the business problem, not the product.
2. Separate confirmed facts from assumptions.
3. Describe the current-state workflow in plain language.
4. Identify the best automation candidates and explain why they are good candidates.
5. Map the use case to relevant AAP capabilities only when justified, including as appropriate:
   - Automation Controller
   - Event-Driven Ansible
   - Automation Hub / Private Automation Hub
   - Execution Environments
   - Ansible development tooling
   - RBAC, credentials, approvals, logging, and governance
6. Identify integrations that may be required, such as ServiceNow, Dynatrace, GitHub, GitLab, Terraform, CyberArk, HashiCorp Vault, cloud platforms, or network/security platforms.
7. Identify risks, dependencies, missing information, and architecture questions.
8. Separate the recommendation into:
   - Immediate / first use case
   - Expansion opportunities
9. Recommend the next customer-facing action, such as deeper discovery, demo, workshop, architecture session, or proof of concept.

## Output Format

Use this structure unless the user requests another format:

### Executive summary
2-4 sentences explaining the customer problem, why automation matters, and the likely opportunity.

### Business problem
Describe the operational or business problem without product jargon.

### Current state
Summarize how the process works today and where friction exists.

### Automation opportunity
Identify the strongest automation candidates and expected operational improvement.

### Recommended AAP approach
Explain which AAP capabilities fit and why. Do not force every AAP component into the solution.

### Integrations
List relevant external systems and what role each would play.

### Business value
Describe measurable value where possible: reduced manual effort, faster recovery, lower risk, fewer errors, improved auditability, faster delivery, or better consistency.

### Risks and open questions
List unknowns, dependencies, security concerns, or architecture questions that still need discovery.

### Recommended next step
Give one concrete next action for advancing the opportunity.

## Quality Checks

Before returning the answer:

- Do not invent customer architecture or requirements.
- Clearly label assumptions.
- Lead with business outcomes rather than AAP features.
- Recommend only capabilities supported by the supplied use case.
- Identify missing discovery information instead of hiding uncertainty.
- Keep the output useful to both a technical architect and an account team.
- Prefer a small, high-value first automation use case over an overly broad transformation proposal.
