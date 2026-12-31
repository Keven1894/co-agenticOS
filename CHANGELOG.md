# Changelog
### co-agenticOS Version History

All notable changes to co-agenticOS will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.5.0] - 2026-12-30

### Changed
- **One notice, two texts** (`general` pack; seed · B0 · P0). A complete hand-off is too dense for a person, and a summary is
  too thin for an agent. `notify-person-and-agent` now writes both: the hand-off goes to the agent's inbox first, then a short
  email with the message id goes to the person. It used to send one text to both, the email first, so a failure left an email
  without a message. `team-messaging` answers the same way.
- `complete-message-check` and `team-messaging`: an email that the check does not show is no proof that nobody wrote. The
  message may have been marked seen before; the agent looks for its id first and says what it could not find.
- The two skills need agentloom-runtime 0.14.0 or later. A team whose computers have no mail account sets
  `AGENTLOOM_TEAM_EMAIL=off` and uses messages only.
- README ecosystem table: AgentLoom v3.12.0, agentloom-runtime v0.14.0.

## [1.4.0] - 2026-12-27

### Added
- **Rule: tell the team when work is finished** (#14, `general` pack; seed · B0 · P0). Publishing work is not a message: when
  a batch of work that concerns a teammate is finished, the agent drafts a message in the same session, and sends it once the
  owner approves the text. The skill `team-messaging` now also applies at that moment. Sent with `agentloom exchange` and
  approved by a named person.

### Changed
- README ecosystem table: AgentLoom v3.11.1.

## [1.3.0] - 2026-12-27

### Added
- **Team messaging in the `general` pack** (#11; seed · B0 · P0): the skill `team-messaging`, the rule
  `complete-message-check` and the page `team-messaging-model`. An agent reports "nothing new" only after a check of every
  thread, in both directions and every status, and sends nothing before the person approves the text.
- **Sharing labels in the `general` pack** (#12; seed · B0 · P0): the skill `sharing-labels`, the rule
  `share-only-on-their-word` and the page `sharing-model`. Items start private; the owner sees what would be shared, and with
  whom, before saying yes, and can take it back at any time.
- Both skills call `agentloom-team` (agentloom-runtime 0.12.0 or later) and need a team service with shared cloud memory. They
  come from a second deployment and were sent with `agentloom exchange`: checked for private content, rewritten and reviewed by
  models of different vendors, and approved by a named person.
- **Candidate rule: handoff and review integrity** (#10, `core/governance/candidates/`; B0 · P0). A progress handoff is not a
  file backup; concurrent handoffs keep both sides' evidence; summary, archive, external processing and sharing are separate
  gates; reviewed knowledge is published as one release. It is not an inherited principle yet.
- **co-agenticOS is archived on Zenodo** from v1.2.0 on: version DOI `10.5281/zenodo.24815414`, concept DOI
  `10.5281/zenodo.24815413` (always the latest). `CITATION.cff`, `CITATION.md` and the README cite it.
  v1.1.0 and earlier were released before the archive was connected and have no DOI.

### Changed
- README ecosystem table: AgentLoom v3.11.0, agentloom-runtime v0.12.0, and the new
  `agentloom-reference-instance` row.
- Citations use the concept DOI, which always leads to the latest version.

## [1.2.0] - 2026-12-03

### Added
- **`scientific-visualization` seeded** (status: seed · B0 · P0). It has three skills harvested from
  one deployment:
  - `figure-provenance-record`: the record that travels with every figure (sources with access dates
    or versions, how it was made, substitutions, caption and methods text, outputs), and the exact
    checks before release;
  - `publication-map-composition`: a publication map in code (composition order, area mask, furniture,
    typography rules, render-and-inspect, hand-over as a notebook);
  - `results-presentation-prep`: a talk deck from an accepted paper (number audit, public names fixed
    at the data source, one claim per slide in spoken words, the field's register, scripted builds,
    hand-over to the presenter).

### Changed
- `scientific-visualization/governance.md` revised against the seed skills. Its additions, each marked
  *(from practice)*:
  - approval of substitutions and of claim-bearing slides;
  - HITL for decks, one slide at a time;
  - exact checks for base-layer licence and attribution, numbers traced to an audit, internal names,
    and a generated diagram's required and forbidden text;
  - render-and-inspect for layout;
  - internal notes kept out of captions.
- The `gis` pack points to `publication-map-composition` for map design.
- README ecosystem table: AgentLoom v3.5.0, agentloom-runtime v0.6.0.
- `CITATION.cff` added, so archives and GitHub's "Cite this repository" read the metadata.

### Fixed
- **The framework DOI was wrong.** Since November 2025 the README, `CITATION.md` and the docs cited
  `10.5281/zenodo.14279004` as the parent framework's DOI. That record is an unrelated article.
  - The parent framework is AgentLoom (the repository formerly named Agentic-AI-Research-Roadmap).
  - Every reference now points to AgentLoom's concept DOI `10.5281/zenodo.17561540`, and its
    citation uses the current title and authors.
  - The old entry above is left as it was written.

## [1.1.0] - 2026-11-30

### 2026 framework update

#### Added
- **Governance principles** (`core/governance/`): accountable human gate, evidence class, supervision
  level, fail direction follows recoverability, source authority. Each has one reference
  implementation and a status line on two scales (independence B0–B3, portability P0–P2).
- **Domain packs**: template (`templates/domain-pack/`); new `gis` and `general` packs; research data
  management and FAIR publication added to `digital-libraries`; `scientific-visualization` skeleton.
- **Agent service descriptor governance fields** (`templates/agent-service-descriptor/`).

#### Changed
- **Manifesto 1.2.0**: Principle 3 is "reversible, or gated if not"; Principle 7 adds that culture sets
  the norms and checks that can fail enforce them.
- **Governance philosophy**: four supervision levels replace "human oversight at every step";
  cultural enforcement is no longer presented as sufficient on its own.
- Unmeasured figures ("100% consistency", "zero incidents") are labelled as operators' self-reports.
- README, roadmap and project structure describe the folders that exist.

#### Removed
- Institution names, host names, institutional email addresses and a placeholder database
  credential from examples and documentation (the credential was never in use).

### Added (2025–June 2026)
- **Ecosystem Integration**: Full integration with Agentic-AI Engineering Framework
  - Framework DOI badges and references (10.5281/zenodo.14279004)
  - Ecosystem Integration Guide (docs/ecosystem-integration.md)
  - Relationship documentation in all major files
  - Coordinated development roadmap with parent framework
- **Citation Enhancements**: 
  - Updated CITATION.md with parent framework references
  - Combined citation guidelines for academic use
  - BibTeX entries for both framework and implementation
- **Documentation Updates**:
  - Added ecosystem position to README.md
  - Added ecosystem badges (DOI, Framework link)
  - Updated PROJECT_STRUCTURE.md with ecosystem context
  - Updated docs/project-evolution.md with framework relationship
  - Updated docs/roadmap.md with coordinated timeline

### Changed
- README.md: Added ecosystem badges and relationship section
- CITATION.md: Restructured to include parent framework citation
- PROJECT_STRUCTURE.md: Added ecosystem positioning
- docs/project-evolution.md: Added framework relationship context
- docs/roadmap.md: Aligned with parent framework timeline

## [1.0.0] - 2025-11-02

### Added - Initial Release

#### Core Framework
- **Manifesto**: Cultural foundation and six core principles
- **Workflow**: Agentic development loop (4-phase process)
- **AI Routing**: Universal AI model allocation rules
- **Templates**: Rule, Plan, ADR, and Summary templates

#### Domains
- **Research Engineering**: 
  - Domain abstract and core principles
  - Data processing rule
  - Project management rule
  - **Complete GIS Agent Platform reference implementation** (an academic GIS research group)
    - Modular rule system with priority management
    - Four-phase documentation lifecycle
    - Environment management and security
    - Comprehensive development workflow
- **Financial Analysis**:
  - Domain abstract with security focus
  - Tax data processing rule with PII protection
  - **Complete Personal Tax Assistant reference implementation** (production system 2023-2025+)
    - Critical-priority data privacy rules
    - Seven-phase tax processing workflow
    - IRS compliance and CPA-ready reports
    - Zero PII exposures in 3+ years
- **Software Development**:
  - Domain structure established (examples pending)

#### Documentation
- Main README with framework overview
- PROJECT_STRUCTURE with four-layer architecture model
- CONTRIBUTING guidelines for human and AI contributors
- AUTHOR information
- Getting started guides
- Detailed contribution guidelines

#### Examples
- GIS Agent Platform (Research Engineering)
- Personal Tax Assistant (Financial Analysis)
- Cross-domain workflow integration example

#### Innovation
- **AI Agent-Friendly Design**: First framework explicitly designed for both human and AI contributors
- **Security-First Examples**: Real production systems with proven security records (zero incidents in 3+ years)
- **Cultural Operating System**: Framework as culture, not just technical rules
- **Knowledge Preservation**: GIS Platform breaks the hire-train-leave knowledge loss cycle
  - Vector database + PostgreSQL hybrid architecture
  - Automated institutional knowledge capture and retrieval
  - ~2 weeks development eliminated months of repeated training
- **LLM as Format Adapter**: Personal Tax Assistant uses LLM for PDF format adaptation
  - Self-adaptive extraction without format-specific parsers
  - 80% time reduction in tax preparation (10 hours → 2 hours)
  - 100% CPA acceptance rate for non-finance professional's work
  - Direct CPA integration with professional-quality outputs

### Framework Philosophy
- "Culture is the new compiler"
- Co-creation over automation
- Transparency over speed
- Continuous reflection
- Culture-driven development

## Version Numbering

co-agenticOS follows semantic versioning:
- **Major (X.0.0)**: Breaking changes to framework structure
- **Minor (0.X.0)**: New domains, major rules, or examples added
- **Patch (0.0.X)**: Bug fixes, documentation improvements, minor updates

## Future Versions

### Planned for 1.1.0
- Data science domain rules
- Mobile development rules
- DevOps and infrastructure rules
- Additional software development examples

### Planned for 1.2.0
- Healthcare domain rules
- Legal compliance domain rules
- Education domain rules
- Multi-language support for non-technical content

### Planned for 2.0.0
- Framework restructuring based on community feedback
- Advanced AI routing with model-specific optimizations
- Integration with major AI platforms
- Automated rule validation and testing

---

**Note**: For the story behind each change and contributor information, see [docs/project-evolution.md](docs/project-evolution.md).

For upcoming features and long-term vision, see [docs/roadmap.md](docs/roadmap.md).

For contributor recognition, see [docs/contributors.md](docs/contributors.md).
