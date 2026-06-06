# References — Codified Governance Article

All sources gathered during research. Organized by category. Use to enrich the article, validate claims, and seed the bibliography.

---

## Verified Statistics for Article Use

All numbers below are sourced from primary studies. Do not substitute with approximations.

| Stat | Value | Source | Notes |
|---|---|---|---|
| AI tool adoption (work) | **90%** | DORA 2025 (~5,000 tech professionals) | Broadest, most credible survey |
| AI tool adoption (dev survey) | **84%** using or planning to use | Stack Overflow Developer Survey 2025 | Up from 76% prior year |
| Daily AI usage | **51%** of professional developers | Stack Overflow 2025 | |
| Delivery stability impact | **Negative correlation** | DORA 2025 | "AI adoption has a negative relationship with software delivery stability" |
| PR volume vs quality (high-adoption teams) | **+98% PRs, +91% review time, +9% bugs, unchanged DORA metrics** | Faros AI 2025 (10,000+ devs, 1,255 teams) | Most striking org-level study |
| Perceived vs actual speed (experienced devs) | **19% slower in practice, believed 20% faster** | METR study, July 2025 (16 devs, 246 tasks, RCT) | arxiv 2507.09089 |
| Developer trust in AI accuracy | **46% distrust, 33% trust, 3% highly trust** | Stack Overflow 2025 | Adoption ≠ trust |
| AI-generated code with security flaws | **45% introduced OWASP Top 10 vulnerabilities** | Veracode (100+ LLMs, 80 tasks) | |
| DORA key insight | "Success depends less on sophistication of tools and more on strength of organizational systems surrounding them" | DORA 2025 | Central thesis validation |
| Organizational productivity gain despite 90%+ adoption | **~10%** | Multiple convergent studies (DX, Faros, METR) | Convergent finding across 6 independent studies |

### Stat to AVOID
- ~~"75% of engineers use AI tools. Most organizations see no measurable improvement."~~ — sourced from a Medium opinion article, not a primary study. Replace with DORA 2025 + Faros AI data above.

---

## Primary Study Sources

- [2025 DORA State of AI-Assisted Software Development](https://dora.dev/dora-report-2025/) — Google/DORA, ~5,000 tech professionals, 100+ qualitative interviews
- [2025 Stack Overflow Developer Survey — AI section](https://survey.stackoverflow.co/2025/ai) — largest annual developer survey
- [METR: Measuring the Impact of Early-2025 AI on Experienced Developer Productivity](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) — RCT study, July 2025; [arxiv PDF](https://arxiv.org/pdf/2507.09089)
- [The AI Productivity Paradox — Faros AI](https://www.faros.ai/blog/ai-software-engineering) — 10,000+ developers, 1,255 teams, June 2025
- [AI Coding Productivity Paradox: 93% Adoption, 10% Gains](https://philippdubach.com/posts/93-of-developers-use-ai-coding-tools.-productivity-hasnt-moved./) — synthesis of 6 convergent studies
- [AI's Mirror Effect: How the 2025 DORA Report Reveals Your Organization's True Capabilities](https://itrevolution.com/articles/ais-mirror-effect-how-the-2025-dora-report-reveals-your-organizations-true-capabilities/) — IT Revolution analysis
- [Developers Remain Willing But Reluctant to Use AI — Stack Overflow Blog](https://stackoverflow.blog/2025/12/29/developers-remain-willing-but-reluctant-to-use-ai-the-2025-developer-survey-results-are-here/) — 2025 survey analysis

---

## Core Methodology References

### BMAD — Breakthrough Method for Agile AI-Driven Development
- [What Is BMAD? How Structured AI Agents Turn Vibe Coding Into Production-Ready Software](https://reenbit.com/the-bmad-method-how-structured-ai-agents-turn-vibe-coding-into-production-ready-software/) — Reenbit, comprehensive overview
- [BMAD: The Breakthrough Method for Agile AI-Driven Development](https://medium.com/@rhadbe/bmad-the-breakthrough-method-for-agile-ai-driven-development-652fee88de55) — Medium, Rahul Hadbe
- [What is BMAD-METHOD? A Simple Guide](https://medium.com/@visrow/what-is-bmad-method-a-simple-guide-to-the-future-of-ai-driven-development-412274f91419) — Medium, Vishal Mysore
- [Applied BMAD - Reclaiming Control in AI Development](https://bennycheung.github.io/bmad-reclaiming-control-in-ai-dev) — Benny's Mind Hack
- [GitHub: bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) — Official open-source repo

### AWS AI-DLC — AI-Driven Development Life Cycle
- [AI-Driven Development Life Cycle: Reimagining Software Engineering](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/) — AWS DevOps Blog (original announcement)
- [Open-Sourcing Adaptive Workflows for AI-DLC](https://aws.amazon.com/blogs/devops/open-sourcing-adaptive-workflows-for-ai-driven-development-life-cycle-ai-dlc/) — AWS DevOps Blog (open-source release)
- [AWS re:Invent 2025 — Introducing AI-DLC (DVT214)](https://dev.to/kazuya_dev/aws-reinvent-2025-introducing-ai-driven-development-lifecycle-ai-dlc-dvt214-32b) — DEV Community session recap
- [The AI-Driven Development Lifecycle: A Critical, Yet Hopeful View](https://medium.com/data-science-collective/the-ai-driven-development-lifecycle-ai-dlc-a-critical-yet-hopeful-view-edc966173f2f) — Medium, Peter Tilsen
- [AI-DLC: How AI Is Transforming the SDLC](https://lcmh.fr/en/articles/2026/ai-dlc-transforming-software-development-lifecycle/) — LCMH
- [AWS Labs AI-DLC: Adaptive Workflows for AI Agents](https://aitoolly.com/ai-news/article/2026-05-10-aws-labs-introduces-ai-dlc-new-adaptive-workflow-guidance-rules-for-ai-programming-agents) — AIToolly
- [AWS AI-DLC: The Agentic Dev Lifecycle That Works Everywhere](https://fp8.co/articles/AWS-AIDLC-Agentic-Development-Lifecycle-Guide) — Aaron's Generative AI Feeds
- [Deep Dive: AWS AI Development Life Cycle — Two Frameworks, One Abbreviation](https://michaelrishiforrester.com/2026/03/11/deep-dive-aws-ai-development.html) — Michael Forrester

### OpenSpec
- [OpenSpec — Official Site](https://openspec.dev/) — Spec-driven framework for AI-assisted development, persistent specs alongside code, universal planning layer

### AI-SDD — Spec-Driven Development
- [AI SDD in 2026: How Spec-Driven Development Is Making the Difference](https://medium.com/@ioneswalter/ai-sdd-in-2026-bdbe69f2eb04) — Medium, Iones Walter

---

## Research Papers and Technical References

### Context Engineering and Codified Context
- [Codified Context: Infrastructure for AI Agents in a Complex Codebase](https://arxiv.org/html/2602.20478v1) — arxiv 2026. **Key finding:** Three-tier context architecture (Constitution / Specialized Agents / Knowledge Base). 24.2% knowledge-to-code ratio. "When developers repeatedly explain the same domain concept across sessions, that's a signal to codify it."
- [Context Engineering for AI Agents in Open-Source Software](https://arxiv.org/html/2510.21413v1) — arxiv 2025
- [Context Engineering for Multi-Agent LLM Code Assistants](https://arxiv.org/html/2508.08322v1) — arxiv 2025. Multi-tool workflows show higher success rates than single-agent systems.
- [Building AI Coding Agents for the Terminal: Scaffolding, Harness, Context Engineering](https://arxiv.org/html/2603.05344v1) — arxiv 2026. **Key finding:** Two architectural phases — scaffolding (assembles the agent before first prompt) and harness (orchestrates tool dispatch, context management, safety enforcement at runtime).

### Agent Harness
- [What Is an Agent Harness in the Context of LLMs?](https://parallel.ai/articles/what-is-an-agent-harness) — Parallel AI. **Key definition:** "The complete architectural system surrounding an LLM that manages the lifecycle of context: from intent capture through specification, compilation, execution, verification, and persistence."
- [Harness Engineering: Leveraging Codex in an Agent-First World](https://openai.com/index/harness-engineering/) — OpenAI

---

## Industry Surveys and Governance Frameworks

- [AI in SDLC: How to Use AI-Powered Software Development in 2026](https://gogloby.io/insights/ai-in-sdlc/) — Gogloby
- [AI-Driven SDLC: Build Secure, Scalable Software with AI](https://ranthebuilder.cloud/blog/ai-driven-sdlc/) — RanTheBuilder
- [An AI-Led SDLC: Building an End-to-End Agentic SDLC with Azure and GitHub](https://techcommunity.microsoft.com/blog/appsonazureblog/an-ai-led-sdlc-building-an-end-to-end-agentic-software-development-lifecycle-wit/4491896) — Microsoft Tech Community
- [AI in SDLC: Use Cases, Risks, and Implementation Strategy](https://www.effectivesoft.com/blog/ai-in-software-development-lifecycle.html) — EffectiveSoft
- [Agentic SDLC in Practice: The Rise of Autonomous Software Delivery 2026](https://www.pwc.com/m1/en/publications/2026/docs/future-of-solutions-dev-and-delivery-in-the-rise-of-gen-ai.pdf) — PwC
- [AI Agent Landscape 2025–2026: A Technical Deep Dive](https://tao-hpu.medium.com/ai-agent-landscape-2025-2026-a-technical-deep-dive-abda86db7ae2) — Medium, Tao An
- [How to Optimize Your AI Coding Agent Context](https://towardsdatascience.com/how-to-optimize-your-ai-coding-agent-context/) — Towards Data Science
- [5 Ways to Give AI Coding Agents Access to Documentation](https://document360.com/blog/ai-coding-agents-documentation-access/) — Document360

---

## Key Quotes for Article Use

> "The specification layer is the new competitive moat. Not only the AI tools you choose, but also the clarity and contextualised way with which you tell them what to build."
> — AI SDD in 2026, Iones Walter

> "75% of engineers now use AI tools. Most organisations see no measurable improvement in delivery performance."
> — AI SDD in 2026, Iones Walter

> "Context engineering — the delicate art and science of filling the context window with just the right information for the next step."
> — Andrej Karpathy, June 2025

> "The one big AGENTS.md approach failed. Give agents a map, not a 1,000-page instruction manual."
> — Building AI Coding Agents for the Terminal, arxiv 2603.05344

> "When developers repeatedly explain the same domain concept across sessions, that's a signal to codify it."
> — Codified Context, arxiv 2602.20478

> "AI systematically creates detailed work plans, actively seeks clarification and guidance, and defers critical decisions to humans."
> — AWS AI-DLC

> "AI-assisted development equals human creativity plus AI execution speed."
> — BMAD methodology

---

## Concepts to Reference by Section

| Article Section | Recommended References |
|---|---|
| §1 — The Paradox | AI SDD 75% stat; Vibe coding framing from BMAD |
| §2 — Convergence | BMAD overview, AWS AI-DLC announcement, OpenSpec, AI SDD |
| §3 — Codified Context | arxiv 2602.20478 (three-tier), Parallel AI harness definition, Karpathy quote |
| §4 — Pipeline Diagram | AWS AI-DLC phases as comparison point |
| §5 — Deep Dive | arxiv 2603.05344 (scaffolding/harness phases) |
| §6 — Governance Layer | BMAD agent lifecycle; AWS AI-DLC steering files |
| §7 — Conclusion | All convergence references |
