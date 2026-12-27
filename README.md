# co-agenticOS  
### The Culture of AI-Involved Software Engineering  

[![Part of Agentic-AI Ecosystem](https://img.shields.io/badge/Ecosystem-Agentic--AI-blue)](https://github.com/Keven1894/AgentLoom)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24815413.svg)](https://doi.org/10.5281/zenodo.24815413)
[![Framework DOI](https://img.shields.io/badge/Framework%20DOI-10.5281%2Fzenodo.17561540-blue)](https://doi.org/10.5281/zenodo.17561540)
[![Framework](https://img.shields.io/badge/Framework-Research--Roadmap-green)](https://github.com/Keven1894/AgentLoom)

> **Part of the [Agentic-AI Engineering Framework, now AgentLoom](https://github.com/Keven1894/AgentLoom)**  
> This repository is the **governance strand** of the Agentic-AI Engineering Framework: its culture, governance principles and per-field domain packs.  
> **co-agenticOS DOI**: [10.5281/zenodo.24815413](https://doi.org/10.5281/zenodo.24815413) (all versions; v1.2.0: [10.5281/zenodo.24815414](https://doi.org/10.5281/zenodo.24815414))  
> **Framework DOI** (AgentLoom, all versions): [10.5281/zenodo.17561540](https://doi.org/10.5281/zenodo.17561540)

---

**Version:** 1.3.0 (December 2026) · [Release notes](https://github.com/Keven1894/co-agenticOS/releases/tag/v1.3.0)

**co-agenticOS** is a living operating system for human–AI collaboration in software development.  
It defines the culture, workflows, and shared rituals that allow engineers and agents to co-create, iterate, and document software continuously.

> *"Culture is the new compiler."*  
> — co-agenticOS Manifesto

---

## 🔗 Relationship to the AgentLoom Family

Four roles across the AgentLoom family — split by *what they are* and by *agent lifecycle phase*:

| Repo | Role | Lifecycle phase | Current release |
|------|------|-----------------|-----------------|
| **co-agenticOS** (this repo) | Governance **spec** — culture, five governance principles every field inherits, and per-field domain packs | sets the rules | [v1.3.0](https://github.com/Keven1894/co-agenticOS/releases/tag/v1.3.0) |
| [**AgentLoom**](https://github.com/Keven1894/AgentLoom) | Build **framework** — knowledge-graph governance, validators, propose-review-accept, the skill contract (`agentloom-skills`), a general skill set, and the specification of the execution mechanisms that enforce the principles | **authoring time** (build & govern the agent) | [v3.11.0](https://github.com/Keven1894/AgentLoom/releases/tag/v3.11.0) |
| [**AgentLoom Runtime**](https://github.com/Keven1894/agentloom-runtime) | Runtime **library** — four-tier memory including cross-machine working-session memory, federated and deep retrieval, file→DB sync, effect gating, and authenticated callers | **run time** (the deployed agent remembers, retrieves and acts within its boundaries) | [v0.12.0](https://github.com/Keven1894/agentloom-runtime/releases/tag/v0.12.0) |
| [**agentloom-reference-instance**](https://github.com/Keven1894/agentloom-reference-instance) | A minimal, working **instance** made by `agentloom init` with this repository's `general` and `scientific-visualization` packs; a 15-minute quick start that CI runs on three operating systems | start here: from clone to the first checkpoint | — |
| [**ucgis-agentloom-2026-workshop**](https://github.com/Keven1894/ucgis-agentloom-2026-workshop) | A frozen teaching **instance** — a worked, forkable example from the UCGIS 2026 workshop | a snapshot of an earlier release | — |

> co-agenticOS sets the rules → AgentLoom is the framework you build and govern
> an agent with (authoring time) → AgentLoom Runtime is the library the deployed
> agent uses to remember, retrieve and act within its boundaries (run time) →
> `agentloom-reference-instance` (and the UCGIS workshop snapshot) put all of them to work.

Theory and methodology lineage: [Agentic-AI Research Roadmap](https://github.com/Keven1894/AgentLoom).

---

## How to consume this repo

**There is no `pip install co-agenticOS`.** This repository is a **governance spec +
template library**, not runnable application code. To use it:

1. **Read** the [manifesto](core/manifesto/00-principles.md) (culture) and the
   [governance principles](core/governance/README.md) (the checkable rules every field
   inherits, each with its evidence status).
2. **Pick or start a domain pack.** Use an existing pack under [`domains/`](domains/README.md)
   (GIS, digital libraries and research data management, scientific visualization, general
   practices) or copy [`templates/domain-pack/`](templates/domain-pack/README.md) for your field.
   Copy its skills (Agent Skills layout) into your project and fill in the instance settings.
3. **Build** your executable agent with [AgentLoom](https://github.com/Keven1894/AgentLoom)
   (authoring-time KG governance) and deploy with
   [agentloom-runtime](https://github.com/Keven1894/agentloom-runtime) when you need
   production memory and retrieval.
4. **Study** a worked instance in the
   [UCGIS 2026 workshop repo](https://github.com/Keven1894/ucgis-agentloom-2026-workshop)
   if you want a forkable geospatial example.
5. **Offering an agent as a service?** Publish the governance fields in
   [`templates/agent-service-descriptor/`](templates/agent-service-descriptor/README.md) with it,
   so callers know what its outputs may be used for and where a person must step in.

If you expected an importable Python package, use **AgentLoom** or **agentloom-runtime**
instead — co-agenticOS sets the *rules culture* those tools implement.

---

**Framework Citation**:

```
Guan, B. K. (2026). AgentLoom: Executable Governance Framework
    for Builder Agents [Software]. Zenodo. https://doi.org/10.5281/zenodo.17561540
```

---

## ⚠️ Important: This is NOT a Codebase

**co-agenticOS is not a codebase.**  
It's a **Rule & Template Framework** — you import its structure into your own repo to build your AI collaboration culture.

### 🤖 AI Agent-Friendly Repository

This repository is designed to be **equally accessible to both human engineers and AI agents**. Contributions can come from:
- 👤 **Human Contributors** - Engineers, researchers, and practitioners
- 🤖 **AI Agents** - Cursor, Claude, GPT, and other AI coding assistants
- 🤝 **Human-AI Pairs** - Collaborative contributions following co-agenticOS principles

### Quick Start for Different Users

#### For Human Contributors
```bash
# Clone and explore the repository
git clone https://github.com/Keven1894/co-agenticOS.git
cd co-agenticOS

# Study the reference implementation
cat domains/research-engineering/examples/Agent-dev-GIS-Research/README.md

# Use templates for your own projects
cp templates/rule-template.md your-project/rules/your-rule.md
```

#### For AI Agents (Cursor, Claude, etc.)
```bash
# When opening this project in Cursor:
# 1. Cursor automatically loads rules from .cursor/rules/
# 2. Follow system_behavior.md for project identity
# 3. Follow language_standards.md for English-only requirement
# 4. Follow content_standards.md for quality guidelines
# 5. Follow contribution_workflow.md for submitting changes

# Quick reference:
cat .cursor/README.md
```

#### For Human-AI Collaboration
```bash
# Initialize a new project with co-agenticOS patterns
curl -O https://raw.githubusercontent.com/Keven1894/co-agenticOS/main/templates/rule-template.md

# Create your domain-specific rules
mkdir -p rules/domains/research-engineering
cp templates/rule-template.md rules/domains/research-engineering/data-processing.md

# AI agents will follow .cursor/ rules when contributing
```

---

## Why It Matters

co-agenticOS turns AI coding assistants into true engineering collaborators — combining code, documentation, and culture into one continuous system. While most engineering practices were designed for human-only teams, co-agenticOS redefines this foundation for the AI-involved era.

## 🧭 Vision

Software is no longer written *by* humans alone — it's *co-created* by humans and AI agents.  
Yet most engineering practices, from Agile to DevOps, were designed for human-only teams.  
**co-agenticOS** redefines this foundation: it is an **Operating System for the culture of AI-involved software engineering.**

---

## 🧩 Core Principles

**Culture**: the [manifesto](core/manifesto/00-principles.md), seven principles.
1. **We believe in co-agency**: humans and agents are partners.
2. **Culture is the compiler**: shared intent shapes quality more than any tool.
3. **Transparency is trust**: every AI action is explainable and documented, and **reversible, or gated if not**.
4. **Documentation is dialogue**.
5. **Iteration is reflection**.
6. **The system learns us**.
7. **Decentralized self-regulation over top-down control**: culture sets the norms; checks that can fail enforce them.

**Governance**: [five principles](core/governance/README.md) every domain pack inherits, each with one
reference implementation and an honest status line.
1. **Accountable human gate**: nothing irreversible happens until a named person takes an explicit, logged action.
2. **Evidence class**: only exact evidence may block or auto-approve; statistical evidence may only annotate or flag.
3. **Supervision level**: set per agent, task and environment; moves up on evidence, down after incidents.
4. **Fail direction follows recoverability**: advisors fail open; authorities fail closed.
5. **Source authority**: live state is read, not searched; conflicts are resolved by precedence and shown.

> "In the absence of effective top-down regulation, bottom-up self-regulation  
>  through shared cultural norms is our best defense against AI risks."

---

## ⚙️ Framework Structure

```
co-agenticOS/
│
├── core/                         ← Abstract rules (every field)
│   ├── manifesto/                ← Culture: seven principles
│   ├── governance/               ← Five governance principles, with status lines
│   ├── workflow/                 ← The agentic development loop
│   └── ai-routing/               ← AI model allocation patterns
│
├── domains/                      ← Domain packs (one field each)
│   ├── gis/                      ← Geospatial collection and analysis
│   ├── digital-libraries/        ← Repositories, RDM / FAIR publication (with the DIVA example)
│   ├── scientific-visualization/ ← Figures and presentations (seed: three skills)
│   ├── general/                  ← Practices every field shares
│   ├── research-engineering/     ← Research engineering (with the GIS Agent Platform example)
│   └── financial-analysis/       ← Financial analysis (with the Personal Tax Assistant example)
│
├── templates/                    ← Scaffolds
│   ├── domain-pack/              ← Start a new domain pack
│   ├── agent-service-descriptor/ ← Governance fields for an agent offered as a service
│   ├── rule-template.md, PLAN.md, ADR.md, Summary.md
│
├── examples/                     ← Cross-domain integration example
└── docs/                         ← Guides, philosophy, roadmap, contribution rules
```

---

## 🧠 Concept Hierarchy

| Concept | Meaning |
|---------|---------|
| **Rule** | A reusable human–AI collaboration behavior pattern |
| **Abstract Rule** | Domain-independent best practice |
| **Instance Rule** | Domain-specific implementation |
| **Template** | Structural scaffold for writing rules |
| **Example** | Real-world demonstration of applying a rule |

---

## 🔁 The Agentic Development Loop

1. **Plan** → AI drafts daily plan based on issues.  
2. **Implement** → Engineers and agents co-edit code in IDEs like Cursor.  
3. **Refactor** → Agents propose structural improvements; humans review.  
4. **Summarize** → Agents document and log daily changes automatically.  

This loop runs continuously — forming the "co-agentic flywheel."

---

## 🧰 Tooling Matrix

| Role | Tool | Function |
|------|------|-----------|
| Code Generation | **GPT-5 / Cursor** | Implement, test, refactor |
| Design & Docs | **Claude 4.5** | Architecture, risk, rationale |
| Long Context | **Gemini 1.5** | Research synthesis, multi-doc context |
| Automation | **n8n / MCP Server** | Daily summary, changelog sync |
| Docs Site | **MkDocs / Docusaurus** | Publish living documentation |

---

## 🧱 Getting Started

### Step 1: Understand the Framework
co-agenticOS is a **Rule & Template Framework** — not a codebase. You import its patterns into your own projects to build AI collaboration culture.

### Step 2: Study the Reference Example
Start with the **GIS Agent Platform** example:
```bash
# Explore the complete reference implementation
domains/research-engineering/examples/Agent-dev-GIS-Research/
```

This example demonstrates:
- **System Behavior Rules**: Environment management, language policy, engineering standards
- **Development Workflow**: Four-phase lifecycle with strict documentation separation
- **Quality Standards**: Comprehensive code and documentation requirements
- **AI Collaboration**: Effective human-AI partnership patterns

### Step 3: Choose Your Domain
Select rules that match your project type:

**For Research Projects:**
- `domains/research-engineering/project-management.md` - Complete project management framework
- `domains/research-engineering/data-processing.md` - Data processing with AI assistance

**For GIS, research data, visualization, or shared practices:**
- `domains/gis/`, `domains/digital-libraries/`, `domains/scientific-visualization/`, `domains/general/` - domain packs with governance placements and skills

**For Financial Analysis:**
- `domains/financial-analysis/tax-data-processing.md` - Tax data processing with AI assistance
- `domains/financial-analysis/examples/Personal-Tax-Assistant/` - Complete tax assistant example

### Step 4: Use Templates
Copy and customize templates for your project:
```bash
# Copy rule template
cp templates/rule-template.md your-project/rules/your-domain-rule.md

# Copy planning template
cp templates/PLAN.md your-project/plans/daily-plan.md

# Copy summary template
cp templates/Summary.md your-project/summaries/daily-summary.md
```

### Step 5: Implement the Workflow
Follow the **Agentic Development Loop**:
1. **Plan** → AI drafts daily plan, humans refine
2. **Implement** → Human-AI co-edit in Cursor
3. **Refactor** → AI suggests improvements, humans review
4. **Summarize** → AI documents changes, humans reflect

### Step 6: Learn from Cross-Domain Patterns
Study how patterns transfer across domains:
- `examples/cross-domain-workflow-integration.md` - How GIS patterns apply to financial analysis

---

## 🎯 Quick Start Examples

### For Individual Developers
1. **Browse Core Rules**: Start with `core/manifesto/00-principles.md`
2. **Study Reference Examples**: 
   - GIS Platform: `domains/research-engineering/examples/Agent-dev-GIS-Research/`
   - Tax Assistant: `domains/financial-analysis/examples/Personal-Tax-Assistant/`
3. **Choose Domain**: Select relevant rules from `domains/`
4. **Use Templates**: Copy templates from `templates/`

### For Teams
1. **Review Core Principles**: Go through `core/workflow/agentic-development-loop.md`
2. **Study Reference Implementations**: 
   - Research projects: GIS platform example
   - Financial projects: Personal Tax Assistant example
3. **Establish Domain Rules**: Create team-specific rules using templates
4. **Implement Workflows**: Use the agentic development loop

### For Organizations
1. **Assess Domains**: Review all available domain rules
2. **Study Cross-Domain Patterns**: Learn from `examples/cross-domain-workflow-integration.md`
3. **Create Standards**: Use core rules to establish organization-wide standards
4. **Implement Training**: Use examples and templates for team training

---

## 📜 License & Citation

MIT License — open and remixable.  

**If you use or adapt co-agenticOS**, please credit:
*"Based on co-agenticOS: The Culture of AI-Involved Software Engineering by Boyuan (Keven) Guan (2025)"*

**For academic papers, presentations, or articles**, see [CITATION.md](CITATION.md) for proper citation formats.

### Quick Citation (APA)
```
Guan, B. K. (2026). co-agenticOS: The Culture of AI-Involved Software Engineering 
    (Version 1.3.0) [Software framework]. Zenodo. 
    https://doi.org/10.5281/zenodo.24815413
```

---

## 🌐 Learn More

### Parent Framework
- [Agentic-AI Engineering Framework, now AgentLoom](https://github.com/Keven1894/AgentLoom) - Theoretical foundation and methodology
- [Framework DOI: 10.5281/zenodo.17561540](https://doi.org/10.5281/zenodo.17561540) - Permanent academic reference
- [Ecosystem Integration Guide](docs/ecosystem-integration.md) - How co-agenticOS fits into the broader framework

### co-agenticOS Documentation
- [Core Manifesto](core/manifesto/00-principles.md) - Cultural foundation and principles
- [GIS Platform Example](domains/research-engineering/examples/Agent-dev-GIS-Research/) - Research engineering reference
- [Tax Assistant Example](domains/financial-analysis/examples/Personal-Tax-Assistant/) - Financial analysis reference  
- [Cross-Domain Patterns](examples/cross-domain-workflow-integration.md) - Pattern transferability
- [Domain Rules](domains/) - Domain-specific implementations
- [Rule Templates](templates/) - Structural scaffolds
- [Roadmap](docs/roadmap.md) - Future vision and development plans
- [Project Evolution](docs/project-evolution.md) - The story of how co-agenticOS came to be
- [Contributors](docs/contributors.md) - Recognition of all contributors
- [Citation Guide](CITATION.md) - How to cite co-agenticOS in academic and professional work

---

## 👨‍💻 Author

**Boyuan (Keven) Guan**  
📧 keven1894@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/boyuan-keven-guan/)  

*Creator of co-agenticOS: The Culture of AI-Involved Software Engineering*

For more information about the author, see [AUTHOR.md](AUTHOR.md).

---

**co-agenticOS** — where engineers and agents build together.