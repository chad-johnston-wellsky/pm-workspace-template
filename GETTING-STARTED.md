# Getting Started with the PM Workspace

Welcome to the Product Manager workspace for **[PRODUCT_NAME]**. This workspace is powered by Claude Code and contains product documentation, reusable templates, team tooling guides, and an AI-orchestrated PRD creation pipeline.

This is the single entry point for new team members. Read this file first, then follow the reading order below.

---

## Reading Order

Read these documents in order based on what you need:

| Priority | Document | When to Read |
|----------|----------|--------------|
| 1 | **This file** (GETTING-STARTED.md) | First day -- full workspace orientation |
| 2 | [PERSONAS.md](products/your-product/PERSONAS.md) | First day -- meet your user personas |
| 3 | [PRODUCT-CONTEXT.md](products/your-product/PRODUCT-CONTEXT.md) | First day -- understand the product |
| 4 | [TOOLS-CONFIG.md](TOOLS-CONFIG.md) | When you need Jira, Confluence, Figma, or analytics details |
| 5 | [QUICK-REFERENCE.md](pm-workspace/QUICK-REFERENCE.md) | Keep open as a daily cheat sheet |

---

## Workspace Map

```
projects/
|
|-- CLAUDE.md                        # AI config (auto-loaded every session, edit carefully)
|-- GETTING-STARTED.md               # THIS FILE -- start here
|-- TOOLS-CONFIG.md                  # Jira, Confluence, Figma, analytics integration
|
|-- pm-workspace/                    # YOUR WORKING SPACE
|   |-- initiatives/                 # Active initiative folders (one per initiative)
|   |-- shared/                      # Cross-initiative resources
|   |   |-- templates/               # 7 reusable templates
|   |   |-- roadmaps/                # Product roadmaps
|   |   '-- research/                # Exploratory research not tied to an initiative
|   |-- tasks/                       # Active task tracking (todo.md and lessons.md)
|   '-- QUICK-REFERENCE.md          # Daily cheat sheet for commands and folder usage
|
|-- products/[your-product]/         # PRODUCT DOCUMENTATION
|   |-- PERSONAS.md                  # User personas with workflows and JTBD
|   |-- PRODUCT-CONTEXT.md           # Comprehensive product overview
|   '-- CODEBASE-FINDINGS.md         # Architecture and implementation documentation
|
|-- archives/                        # COMPLETED WORK (organized by year)
|   '-- YYYY/                        # Initiative folders moved here when shipped
|
'-- thoughts/                        # Workflow plugin artifact storage
    '-- shared/
        |-- research/                # Research docs per initiative
        |-- plans/                   # Implementation plans per initiative
        '-- handoffs/                # Session handoff documents
```

### Folder-by-Folder Guide

| Folder | What Goes Here | Example Files |
|--------|---------------|---------------|
| `initiatives/[slug]/` | All docs for one initiative -- PRD, spec, research, prototypes, launch plan | `initiatives/smart-notifications/prd.md` |
| `shared/templates/` | 7 reusable templates -- do not save work product here | `prd-template.md` |
| `shared/roadmaps/` | Cross-initiative quarterly and annual roadmaps | `2026-Q1-roadmap.md` |
| `shared/research/` | Exploratory research not yet tied to an initiative | `market-analysis.md` |
| `tasks/` | Active task tracking (todo.md) and lessons learned (lessons.md) | `todo.md` |

---

## How Claude Knows About Your Product

Claude Code loads product context from three sources that work together:

| Source | Loaded | Purpose | Update When |
|--------|--------|---------|-------------|
| **CLAUDE.md** | Every session (automatic) | High-level product context, PM instructions, tool config | Product positioning changes or new capabilities launch |
| **MEMORY.md** | Every session (automatic) | Persistent preferences, persona summaries, workflow patterns | You develop new preferences or key metrics change |
| **PRODUCT-CONTEXT.md** | On demand (when Claude needs detail) | Deep product knowledge -- features, architecture, workflows, metrics | New features launch or market landscape shifts |

You do not need to explain your product to Claude in each session. It already knows the product, personas, and your preferred frameworks (RICE, JTBD, Gherkin acceptance criteria).

---

## PRD Creation Pipeline

The `/prd` command orchestrates **specialized AI agents** across **3 phases** to produce a complete, engineering-ready document suite from a single feature description.

### How to Use It

Type `/prd` followed by your feature description (minimum 10 words):

```
/prd Add smart notification preferences so users can customize
which alerts they receive and through which channels
```

Claude will ask clarifying questions if needed (feature name, primary personas, constraints), then run the full pipeline.

### Pipeline Overview

```
                          /prd "feature description"
                                     |
                           Step 0: Validation
                       (input check, load context)
                                     |
     ================================================================
      PHASE 1: Research  (agents run in parallel)
     ================================================================
                                     |
      .-----------. .----------. .----------. .---------. .----------.
      |   MAYA    | |  VICTOR  | |   THEO   | |  DIANA  | |  NADIA   |
      |   User    | |  Compet. | |   Tech   | | Metrics | |   Tech   |
      | Research  | |  Intel   | |  Feasib. | |  & RICE | | Landscape|
      '-----------' '----------' '----------' '---------' '----------'
           |             |            |            |            |
      user-research competitive  technical    metrics-     tech-
          .md       -analysis.md feasibility  analysis.md  landscape.md
                                    .md
                                     |
     ================================================================
      PHASE 2: Drafting  (agents run in parallel, after Phase 1)
     ================================================================
                                     |
            .-----------.  .------------.  .---------------.
            |   PETRA   |  |   FELIX    |  |    OSCAR      |
            |    PRD    |  |  Feature   |  |   Executive   |
            |  Author   |  |    Spec    |  |   One-Pager   |
            '-----------'  '------------'  '---------------'
                 |               |                |
              prd.md          spec.md        onepager.md
                                     |
     ================================================================
      PHASE 3: Quality Review  (sequential, after Phase 2)
     ================================================================
                                     |
                          .--------------------.
                          |       QUINN        |
                          |  Quality Reviewer  |
                          '--------------------'
                                     |
                            9 files saved to
                     initiatives/[feature-slug]/
```

### Standalone Slash Commands

You can run individual agents without the full pipeline:

| Command | What It Does | When to Use |
|---------|--------------|-------------|
| `/prd <description>` | Full pipeline: research + PRD + spec + one-pager + RICE score | Starting a new feature from scratch |
| `/competitive-analysis <area>` | Competitive comparison for a feature area | Quick competitor check |
| `/rice-score <feature>` | RICE scoring with metrics analysis | Prioritizing a feature idea |
| `/tech-feasibility <feature>` | Codebase exploration and feasibility rating | Checking if something is buildable |
| `/tech-landscape <capability>` | External technology and vendor research | Evaluating build vs. buy options |
| `/prd-review <filepath>` | Quality review of an existing PRD file | Reviewing before engineering handoff |

---

## Using the Archives

The `archives/` folder stores completed or historical PM work that is no longer actively referenced.

**What to archive:** Shipped initiatives, past roadmaps, deprecated or sunset features.

**How to organize:** Move the entire initiative folder into a year folder:
```
archives/
'-- 2026/
    |-- smart-notifications/       # Entire initiative folder, intact
    |   |-- README.md              # Status updated to "Archived"
    |   |-- prd.md
    |   |-- spec.md
    |   '-- ...
    '-- roadmaps/                  # Archived quarterly roadmaps
        '-- 2026-Q1-roadmap.md
```

**When to archive:**
- Initiatives: when a feature ships or is sunset
- Roadmaps: end of each quarter

The initiative folder is the unit of archival -- no need to split files across type-based subdirectories.

---

## Naming Conventions

**Initiative folders:** `lowercase-hyphenated-slug` (e.g., `smart-notifications`, `user-onboarding`)

**Core docs (no date prefix):** Simple type-based names within initiative folders:
- `prd.md`, `spec.md`, `onepager.md`, `rice-score.md`
- `user-research.md`, `competitive-analysis.md`, `technical-feasibility.md`

**Supplementary files (keep dates):** Chronological or recurring files:
- `2026-03-03-sprint-review.md`, `2026-Q1-user-feedback.md`

**Document status labels** (use in document headers):
- **Draft** -- Work in progress
- **In Review** -- Ready for stakeholder feedback
- **Approved** -- Finalized, ready for execution
- **In Progress** -- Feature is being built
- **Launched** -- Feature is live
- **Archived** -- Completed or deprioritized

---

## Quick Start Checklist

- [ ] Read this file (GETTING-STARTED.md) -- you are here
- [ ] Review your personas in [PERSONAS.md](products/your-product/PERSONAS.md)
- [ ] Skim [PRODUCT-CONTEXT.md](products/your-product/PRODUCT-CONTEXT.md) for product knowledge
- [ ] Try a simple command: ask Claude "Create a one-pager for [your feature idea]"
- [ ] Try the full pipeline: run `/prd <your feature description>` and watch the agents work
- [ ] Bookmark [QUICK-REFERENCE.md](pm-workspace/QUICK-REFERENCE.md) as your daily cheat sheet
- [ ] Review [TOOLS-CONFIG.md](TOOLS-CONFIG.md) for Jira/Confluence/Figma workflows

---

**Last Updated:** [YYYY-MM-DD]
**Version:** 1.0
