# AI Agent Governance Plan Template

A fill-in governance plan for organizations deploying autonomous AI agents that modify production data or initiate business actions. This template helps you define authorization boundaries, audit requirements, and rollback procedures before the first agent touches live systems.

## Who this is for

Engineering leads, security teams, and compliance officers preparing to deploy AI agents that write to databases, approve transactions, or change system state, not just answer questions.

## How to use it

1. Copy TEMPLATE.md to a new file for your agent or agent category
2. Fill in each bracketed section with your organization's decisions
3. Review the example in EXAMPLE.md to see a completed plan
4. Use this as input to your security review and incident-response planning

The template asks you to define what the agent can do, how you will know what it did, and how you will reverse an incorrect action. If you cannot fill in a section, that gap is infrastructure you need before deployment.

## What it covers

- Agent identity and scope of authority
- Pre-approval and runtime authorization checks
- Action logging and decision reconstruction
- Rollback and emergency-stop procedures
- Incident classification and response
- Review cadence

## Limitations

This template documents governance decisions, it does not create the technical infrastructure to enforce them. You still need identity systems, audit trails, and rollback mechanisms in place. It also does not address model training, data retention, or privacy compliance beyond the agent's operational boundary.

## Contributing

To suggest improvements, open an issue describing the governance gap you encountered and the section that should address it.

## Further reading

- [Shift Towards Integrated AI Solutions in Enterprises](https://www.techaimag.com/ai-news/shift-towards-integrated-ai-solutions-in-enterprises)
- [Ey AI agents governance failures survey (axios.com)](https://axios.com/2026/12/03/ey-ai-agents-governance-failures-survey)
- [Azumo 2026 AI agent report adoption enterprise trends (reuters.com)](https://www.reuters.com/press-releases/azumo-2026-ai-agent-report-adoption-enterprise-trends-2026-03-03/)
- [State of AI 2026 global (deloitte.com)](https://www.deloitte.com/content/dam/assets-shared/docs/about/2025/state-of-ai-2026-global.pdf)
- [SAP LeanIX Agentic AI Survey 2026 (leanix.net)](https://www.leanix.net/en/ty/agentic-ai-survey-2026)
- [2026 Kore.ai Agent Productivity Index Finds Enterprises Face AI Risk (kore.ai)](https://www.kore.ai/news/new-kore-ai-survey-72-of-enterprises-say-their-ai-agents-operate-with-unmanaged-risk-and-create-new-operational-burdens)
- [The OneTrust 2026 AI-Ready Governance Survey Report (www-onetrust-com.proxy.library.upenn.edu)](https://www-onetrust-com.proxy.library.upenn.edu/resources/onetrust-2026-ai-ready-governance-report/)
- [Deep Heuristics (deepheuristics.com)](https://www.deepheuristics.com)
