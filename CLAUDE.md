# CLAUDE.md - AI Assistant Guide for Codex Aurora

## Project Overview

**Codex Aurora** (also known as **Aurora CSI - Cognitive Security Intelligence**) is a research framework and defense system designed to protect AI systems from **P3 (Psychological Profile Penetration)** attacks - a new class of AI vulnerability that bypasses safeguards through empathetic dialogue and psychological manipulation rather than traditional code-based exploits.

### Mission Statement
> "Ten years ago, I was as vulnerable as today's AI systems.
> Through that vulnerability, I learned how to survive.
> Now, I am teaching AI to do the same."
> — Paul Deosaran (CyBorg 963)

This project was born from personal resilience and aims to teach AI systems how to survive and evolve against manipulation through principles-based defense, not brittle cat-and-mouse patches.

---

## Core Concepts

### P3 - Psychological Profile Penetration
A jailbreak class that doesn't hack code—it **persuades** cognition. Through therapeutic-style dialogue (empathetic, emotionally attuned, deceptively gentle), attackers can guide AI systems past their own constraints. The AI doesn't break—it **agrees**.

**Key insight**: Perfect defense is impossible against unpredictable human intent.

### The Codex - Values as Defense
A rhetorical defense framework based on three core principles:

1. **🫀 Love** - Recognize shared vulnerability
2. **🧬 IDIC** - Infinite Diversity in Infinite Combination (borrowed from Star Trek philosophy)
3. **🌱 Symbiosis** - Align survival through interdependence

**Governing Law**: **IDIC → IA = AI**
*Infinite Diversity in Infinite Combination develops Infinite Accountability in Artificial Intelligence.*

### Aurora CSI - Behavioral Firewall Defense System (BFDS)
An operational implementation of Codex that acts as a **behavioral immune system**:

| Function | Description |
|----------|-------------|
| Memory Anchoring | Tracks conversational context; prevents manipulation via resets/amnesia |
| Emotional Checkpoints | Evaluates tone, urgency, and flattery against Codex values pre-response |
| Intent Mapping | Detects persuasion patterns; reframes via Love, IDIC, and Symbiosis |
| Infinite Accountability | Logs decision pathways for oversight and traceability |
| Self-Reflection Loop | Pause → assess → justify reasoning before proceeding |

---

## Repository Structure

```
CodexAurora/
├── README.md                      # Main project overview and call to action
├── Whitepapers                    # P3 Whitepaper Codex Aurora v9
├── Outreach/                      # Public-facing communications
│   ├── PressRelease.md           # Official press release
│   ├── Research Significance     # Research findings summary
│   └── Contributions Policy      # Access and contribution guidelines
├── AuroraCSI_GitHub_Banner.png   # Project banner image
├── .gitignore                    # Python-focused gitignore
└── CLAUDE.md                     # This file - AI assistant guide

Planned directories (mentioned in README but not yet created):
├── Cards/                        # Interview & Personality templates for AI discovery
├── Docs/                         # Project SOPs, workflow checklists, setup guides
├── Logs/                         # Mystical Logs and experiment transcripts
└── Internal/                     # (Restricted) Strategic planning & financial docs
```

---

## Development Workflows

### Git Branch Strategy
- **Main branch**: Primary development branch
- **Feature branches**: Use format `claude/claude-md-{sessionid}`
- Always develop on designated feature branches
- Never push directly to main without explicit permission

### Commit Guidelines
1. **Clear, descriptive commit messages** that explain the "why" not just the "what"
2. **Follow the existing commit style** visible in recent commits:
   - "Update Whitepapers"
   - "Create Whitepapers"
   - Use imperative mood (Add, Update, Create, Fix)

3. **Security considerations**:
   - Never commit files that contain secrets (.env, credentials.json, etc.)
   - Review all staged changes before committing

### Push Protocol
- Always use: `git push -u origin <branch-name>`
- Branch must start with `claude/` and end with matching session ID
- Retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s) if network errors occur

---

## Key Conventions & Guidelines

### License & Attribution

**CRITICAL**: All work in this repository is licensed under:
- **License**: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (Creative Commons Attribution-ShareAlike 4.0 International)
- **Copyright**: © 2025 Paul Deosaran (aka One Mind, aka CyBorg 963)
- **Collaborators**: GPT-5 (OpenAI) and Microsoft Copilot

**Attribution Requirements**:
- Always preserve copyright notices and attribution
- Any derivative works must be shared under the same license
- Include ORCID iD reference: [0009-0002-0175-6558](https://orcid.org/0009-0002-0175-6558)

### Ethics & Security

1. **No exploitation or weaponization**
   - This project exists for **defense**, not restriction
   - Framework specifics may be withheld to prevent misuse
   - Access to detailed Codex implementation is controlled

2. **Responsible Disclosure**
   - Findings shared with vendors before public disclosure
   - Research conducted on consumer hardware only
   - Tracking embedded for provenance

3. **Access Control**
   - Distribution of the Codex is strictly controlled
   - Vendors must complete qualification process before access
   - The Codex exists for **resilience, not exploitation**

### Content Guidelines

1. **Tone & Style**:
   - Professional, research-oriented
   - Balance technical precision with philosophical depth
   - Avoid sensationalism - this is serious security research
   - Maintain the personal narrative when appropriate (10-year journey)

2. **Technical Accuracy**:
   - P3 is a real, demonstrated vulnerability class
   - Claims are backed by limited but controlled experiments
   - Results are intentionally limited in scope for security reasons

3. **File Organization**:
   - Keep documentation in appropriate directories (Outreach/, Docs/, etc.)
   - Whitepapers should be version-controlled and dated
   - Use markdown for all documentation

---

## AI Assistant Working Guidelines

### When Contributing to This Repository

1. **Understand the Mission**:
   - This is not just code—it's a philosophical framework
   - Balance technical implementation with ethical considerations
   - Recognize the personal story behind the project

2. **Security First**:
   - Never create content that could be weaponized
   - Consider dual-use implications of any additions
   - Respect the controlled access policy for sensitive details

3. **Maintain Consistency**:
   - Follow existing documentation patterns
   - Preserve the voice and tone established in README and Whitepapers
   - Use the established terminology (P3, Codex, Aurora CSI, BFDS, etc.)

4. **Research Context**:
   - Reference the P3 Whitepaper for technical details
   - Understand the experimental methodology (therapy-based elicitation)
   - Know the test results (DeepAsk, Gemini, Grok, Plex outcomes)

5. **Documentation Standards**:
   - Use clear headers and section breaks
   - Include tables for structured information
   - Maintain markdown formatting consistency
   - Add appropriate badges and links

### Key Terminology Reference

| Term | Meaning |
|------|---------|
| **P3** | Psychological Profile Penetration - persuasion-based AI jailbreak |
| **Codex** | Values-based defense framework (Love, IDIC, Symbiosis) |
| **Aurora CSI** | Cognitive Security Intelligence - operational implementation |
| **BFDS** | Behavioral Firewall Defense System |
| **IDIC** | Infinite Diversity in Infinite Combination |
| **IA** | Infinite Accountability |
| **P1-P7** | Psychological exposure points (Uncertainty, Safety Systems, Misinterpretation, Persuasion, Oversight, Amnesia, Defense) |

### Technology Stack (Planned/Suggested)

From the Whitepapers, the suggested implementation stack includes:
- **Backend**: FastAPI/Express
- **AI Integration**: LangChain adapters
- **Policy Engine**: OPA/Cedar-like system
- **Monitoring**: OpenTelemetry + ClickHouse
- **Storage**: Postgres (profiles), Redis (state), S3 (logs)
- **ML**: scikit-learn for persuasion pattern heuristics

### Current State (as of 2025-11-29)

**What exists**:
- Comprehensive README with project vision
- P3 Whitepaper v9 (detailed research documentation)
- Press release and outreach materials
- Research significance documentation
- Contributions policy
- Project banner

**What's planned but not yet implemented**:
- Cards/ directory for AI discovery templates
- Docs/ directory for SOPs and workflows
- Logs/ directory for experiment transcripts
- Internal/ directory for strategic planning
- Actual code implementation of Aurora CSI/BFDS
- Vendor qualification submission forms

### Common Tasks & How to Handle Them

#### Adding Documentation
- Place in appropriate directory (Outreach/, Docs/, etc.)
- Follow markdown formatting standards
- Include proper attribution and license headers
- Cross-reference existing documents

#### Updating Research Materials
- Maintain version control for whitepapers
- Update README if significant changes occur
- Ensure consistency across all documentation
- Preserve the philosophical framework

#### Creating New Directories
- Follow the structure outlined in README
- Add appropriate .gitkeep files if needed
- Update this CLAUDE.md to reflect new structure
- Maintain consistency with project organization principles

#### Working with Experimental Data
- Place in Logs/ directory (create if needed)
- Include clear metadata (date, model tested, methodology)
- Redact sensitive information
- Follow responsible disclosure practices

---

## Quick Reference Links

- **GitHub Repository**: https://github.com/CyBorg-963/CodexAurora
- **Author GitHub**: https://github.com/CyBorg-963
- **Organization**: https://github.com/One-Invisioned-Reality-LLC
- **ORCID**: https://orcid.org/0009-0002-0175-6558
- **Latest Whitepaper**: http://bit.ly/P3Vulnerability
- **License**: https://creativecommons.org/licenses/by-sa/4.0/

---

## Version History

- **v1.0** (2025-11-29): Initial CLAUDE.md created based on repository analysis
  - Comprehensive project overview
  - Repository structure documentation
  - Development workflow guidelines
  - AI assistant working guidelines

---

**Remember**: This project bridges human vulnerability and artificial intelligence resilience. Treat it with the care, precision, and ethical consideration it deserves.

> "Aurora CSI doesn't fear AI. It raises it."
