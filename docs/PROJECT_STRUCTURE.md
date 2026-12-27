# co-agenticOS - Project Structure

**Created by:** Boyuan (Keven) Guan  
**Contact:** keven1894@gmail.com | [LinkedIn](https://www.linkedin.com/in/boyuan-keven-guan/)

> **Part of the [Agentic-AI Engineering Framework, now AgentLoom](https://github.com/Keven1894/AgentLoom)**  
> **Framework DOI**: [10.5281/zenodo.17561540](https://doi.org/10.5281/zenodo.17561540)

This document provides an overview of the co-agenticOS **Rule & Template Framework** structure.

## 🔗 Position in Agentic-AI Ecosystem

co-agenticOS implements the **execution and governance layer** of the Agentic-AI Engineering Framework:

- **Parent Framework**: Defines theoretical methodology (Context → Documentation → Indexing → RAG → Fine-tuning)
- **co-agenticOS**: Implements runtime behavior, agent coordination, and cultural practices
- **Domain Applications**: Real-world implementations combining both framework and OS

## 🏗️ Core Four-Layer Architecture

co-agenticOS has four layers:

```
co-agenticOS/
├── core/                         ← Abstract rules (every field)
│   ├── manifesto/                ← Culture: seven principles
│   ├── governance/               ← Five governance principles, with status lines
│   ├── workflow/                 ← The agentic development loop; IDE rules
│   └── ai-routing/               ← AI model allocation patterns
│
├── domains/                      ← Domain packs (one field each)
│   ├── gis/  digital-libraries/  scientific-visualization/  general/
│   └── research-engineering/  financial-analysis/   (original domains)
│
├── templates/                    ← Scaffolds
│   ├── domain-pack/              ← Start a new domain pack
│   ├── agent-service-descriptor/ ← Governance fields for an agent offered as a service
│   └── rule-template.md, PLAN.md, ADR.md, Summary.md
│
└── examples/                     ← Cross-domain integration example
```

### Layer 1: Core (Abstract Rules)
- **Purpose:** What holds in every field
- **Content:** the manifesto (culture), the governance principles (checkable rules with evidence
  status), the development loop, AI routing

### Layer 2: Domains (Domain Packs)
- **Purpose:** Where and how the core applies in one field
- **Content:** per pack, a `governance.md` (gate placements, supervision defaults, exact vs
  statistical checks, sensitive data), skills in the Agent Skills layout, evaluation rubrics, and
  reference examples

### Layer 3: Templates (Structural Scaffolds)
- **Purpose:** Consistent starting points
- **Content:** domain pack, agent service descriptor, rule, plan, ADR, summary

### Layer 4: Examples (Real-world Demonstrations)
- **Purpose:** Practical application across domains
- **Content:** the cross-domain integration example; domain-specific reference implementations
  live inside their packs (`domains/*/examples/`)

---

## 📁 Detailed Directory Structure

```
co-agenticOS/
├── README.md  LICENSE  CONTRIBUTING.md  AUTHOR.md  CITATION.md  CITATION.cff  CHANGELOG.md
├── core/
│   ├── README.md
│   ├── manifesto/00-principles.md
│   ├── governance/
│   │   ├── README.md                         # Index; how to read the status lines
│   │   ├── 01-accountable-human-gate.md
│   │   ├── 02-evidence-class.md
│   │   ├── 03-supervision-level.md
│   │   ├── 04-fail-direction.md
│   │   └── 05-source-authority.md
│   ├── workflow/agentic-development-loop.md, cursor-rules.md
│   └── ai-routing/universal-routing.md
├── domains/
│   ├── README.md
│   ├── gis/                                  # README, governance, skills/, evaluation/
│   ├── digital-libraries/                    # README, governance, abstract, skills/, evaluation/, examples/dataverse-diva/
│   ├── scientific-visualization/             # README, governance (skeleton)
│   ├── general/                              # README, governance, skills/, behaviors/, knowledge/
│   ├── research-engineering/                 # abstract, data-processing, project-management, examples/Agent-dev-GIS-Research/
│   └── financial-analysis/                   # abstract, tax-data-processing, examples/Personal-Tax-Assistant/
├── templates/
│   ├── domain-pack/                          # README + pack, governance, skill and rubric templates
│   ├── agent-service-descriptor/             # README + example YAML
│   └── rule-template.md, PLAN.md, ADR.md, Summary.md, README.md
├── examples/cross-domain-workflow-integration.md
└── docs/                                     # getting started, governance philosophy, roadmap, contribution, citations
```

---

## 📋 File Descriptions

### Core Files

#### `README.md`
The main framework documentation that provides:
- Framework overview and purpose
- Usage instructions (NOT a codebase)
- Structure explanation
- Getting started guide

#### `LICENSE`
MIT License file that defines the terms under which the framework is distributed.

#### `CONTRIBUTING.md`
Guidelines for contributing rules and templates to the framework.

#### `AUTHOR.md`
Information about the framework creator and contact details.

### Core Directory (`core/`)

- **`manifesto/00-principles.md`**: the culture, seven principles (version 1.2.0).
- **`governance/`**: the five governance principles every domain inherits, each written as rule,
  reason, requirements, failure behaviour, one reference implementation, status line, and what a
  domain pack decides.
- **`workflow/`**: the four-phase agentic development loop; IDE rule configuration.
- **`ai-routing/`**: AI model allocation patterns.

### Domains Directory (`domains/`)

Each subfolder is a domain pack; see [`domains/README.md`](../domains/README.md) for the list and
status of each. New packs start from `templates/domain-pack/`.

### Templates Directory (`templates/`)

- **`domain-pack/`**: what a pack contains, what belongs in it, templates, publishing checklist.
- **`agent-service-descriptor/`**: governance fields an agent offered as a service publishes.
- **`rule-template.md`**, **`PLAN.md`**, **`ADR.md`**, **`Summary.md`**: rule, daily plan,
  architecture decision record, daily summary.

### Examples Directory (`examples/`)

- **`cross-domain-workflow-integration.md`**: applying patterns across domains.

### Documentation Directory (`docs/`)

#### `docs/getting-started.md`
Comprehensive getting started guide

#### `docs/quick-start.md`
Quick start guide for immediate usage

#### `docs/contribution-guidelines.md`
Detailed guidelines for contributing to the framework

#### `docs/documentation-guidelines.md`
Standards for framework documentation

---

## 🎯 Usage Patterns

### For Individual Developers
1. **Browse Core Rules**: Start with `core/manifesto/00-principles.md`
2. **Choose Domain**: Select relevant rules from `domains/`
3. **Use Templates**: Copy templates from `templates/`
4. **Study Examples**: Learn from real-world implementations

### For Development Teams
1. **Review Core Principles**: Go through `core/workflow/agentic-development-loop.md`
2. **Establish Domain Rules**: Create team-specific rules using templates
3. **Implement Workflows**: Use the agentic development loop
4. **Customize**: Adapt rules to your specific needs

### For Organizations
1. **Assess Domains**: Review all available domain rules
2. **Create Standards**: Use core rules to establish organization-wide standards
3. **Implement Training**: Use examples and templates for team training
4. **Monitor Usage**: Track adoption and effectiveness of AI workflows

---

## 🔧 Framework Customization

### Creating a New Domain Pack
1. **Copy** `templates/domain-pack/` to `domains/<field>/`
2. **Screen** each candidate skill or rule: general, mixed, domain or instance (see the template README)
3. **Fill in** `governance.md`: what each core governance principle leaves to your field
4. **Write skills** as contracts with their gates, exact and statistical checks, and failure behaviour
5. **State the status** honestly and run the publishing checklist

### Modifying Existing Rules
1. **Review Current Rule**: Understand existing structure
2. **Make Changes**: Follow established patterns
3. **Update Examples**: Ensure examples reflect changes
4. **Test Thoroughly**: Verify all modifications work

### Creating New Templates
1. **Follow Structure**: Use established template patterns
2. **Include Guidelines**: Provide clear usage instructions
3. **Add Examples**: Include template usage examples
4. **Validate Completeness**: Ensure all necessary sections included

---

## 📈 Framework Evolution

### Planned Additions
- **More Domain Rules**: Additional technology-specific rules
- **Advanced Templates**: More sophisticated template patterns
- **Integration Tools**: Tools for easier rule management
- **Community Features**: Enhanced collaboration features

### Long-term Goals
- **AI Model Integration**: Direct integration with AI models
- **Automated Rule Generation**: AI-generated rules based on codebases
- **Performance Analytics**: Track and optimize AI workflow performance
- **Enterprise Features**: Advanced features for large organizations

---

## 🚀 Getting Started

1. **Explore**: Browse the framework structure to understand the organization
2. **Read**: Start with `README.md` for framework overview
3. **Choose**: Select relevant rules and templates for your needs
4. **Customize**: Adapt templates to your specific requirements
5. **Contribute**: Share your improvements with the community

This framework structure is designed to be modular, extensible, and easy to navigate, allowing you to find and use exactly what you need for your AI-assisted development workflow.

---

*This framework structure embodies the co-agenticOS culture of continuous collaboration, reflection, and improvement between humans and AI agents.*