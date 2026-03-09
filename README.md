# PM Workspace Template

A ready-to-use Claude Code workspace template for WellSky Product Managers. Includes the full PRD pipeline, document templates, and team tooling configuration.

---

## What's Included

| Component | Description |
|-----------|-------------|
| **CLAUDE.md** | AI instructions with PM workflows, frameworks (RICE, JTBD, Gherkin), and product context placeholders |
| **TOOLS-CONFIG.md** | Jira, Confluence, Figma, and analytics integration guide with workflows |
| **GETTING-STARTED.md** | Workspace orientation and PRD pipeline guide |
| **7 Document Templates** | PRD, feature spec, one-pager, user research, competitive analysis, launch plan, roadmap |
| **Product Context Templates** | PRODUCT-CONTEXT.md, PERSONAS.md, CODEBASE-FINDINGS.md |
| **Folder Structure** | Pre-built initiative, research, roadmap, and task tracking folders |
| **Claude Settings** | Pre-configured plugins (Figma, Atlassian, GitHub, WellSky workflow plugins) |

### Available Commands (via WellSky Plugins)

| Command | Description |
|---------|-------------|
| `/prd <description>` | Full 9-agent PRD pipeline (research + PRD + spec + one-pager + RICE) |
| `/prd-review <file>` | Quality review of an existing PRD |
| `/competitive-analysis <area>` | Standalone competitive intelligence |
| `/rice-score <feature>` | RICE scoring with metrics analysis |
| `/tech-feasibility <feature>` | Codebase exploration and feasibility assessment |
| `/tech-landscape <capability>` | External technology and vendor research |
| `/plan <task>` | Interactive implementation planning |

---

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed
- Access to `mediwareinc/wellsky-claude-code-plugins` GitHub repo (for the PRD pipeline)
- WellSky Jira access (project key and team name)
- Confluence space for your product
- Figma project (optional but recommended)

---

## Quick Start

### 1. Clone this template

```bash
# Option A: Use GitHub template feature
# Click "Use this template" on the GitHub repo page

# Option B: Clone directly
git clone https://github.com/mediwareinc/pm-workspace-template.git my-product-workspace
cd my-product-workspace
```

### 2. Rename the product folder

```bash
mv products/your-product products/[your-product-slug]
```

### 3. Find and replace placeholders

Open `CLAUDE.md` and replace all `[PLACEHOLDER]` values. The Setup Checklist at the top of the file lists every placeholder with a description.

**Key placeholders to fill in:**

| Placeholder | Where Used | What to Enter |
|-------------|------------|---------------|
| `[PRODUCT_NAME]` | CLAUDE.md, TOOLS-CONFIG.md, GETTING-STARTED.md | Your product's full name |
| `[PRODUCT_SHORT_NAME]` | CLAUDE.md | Abbreviation for internal docs |
| `[PRODUCT_SLUG]` | CLAUDE.md, folder paths | Lowercase-hyphenated name for folders |
| `[JIRA_PROJECT]` | CLAUDE.md, TOOLS-CONFIG.md, templates | Your Jira project key |
| `[JIRA_TEAM_NAME]` | CLAUDE.md, TOOLS-CONFIG.md | Your Jira team name |
| `[JIRA_TEAM_LABEL]` | CLAUDE.md, TOOLS-CONFIG.md | Label format (e.g., "Team:YourTeam") |
| `[JIRA_BOARD_URL]` | CLAUDE.md, TOOLS-CONFIG.md | Full Jira board URL |
| `[CONFLUENCE_PARENT_PAGE]` | CLAUDE.md, TOOLS-CONFIG.md | Confluence parent page name and URL |
| `[FIGMA_PROJECT_URL]` | CLAUDE.md, TOOLS-CONFIG.md | Figma project URL |
| `[TEAMS_CHANNEL_URL]` | CLAUDE.md, TOOLS-CONFIG.md | Microsoft Teams channel URL |
| `[PERSONA_1_NAME]` | CLAUDE.md | Primary persona name |
| `[PERSONA_1_ROLE]` | CLAUDE.md | Primary persona role |
| `[ANALYTICS_TOOL]` | CLAUDE.md, TOOLS-CONFIG.md | Your analytics platform (e.g., "Pendo") |

Also update placeholders in:
- `TOOLS-CONFIG.md`
- `GETTING-STARTED.md`
- `pm-workspace/QUICK-REFERENCE.md`

### 4. Populate your product context

Fill in the template files in `products/[your-product-slug]/`:

1. **PERSONAS.md** -- Define 3+ personas with workflows, pain points, JTBD statements, and metrics
2. **PRODUCT-CONTEXT.md** -- Product overview, market context, features, strategy
3. **CODEBASE-FINDINGS.md** -- Technical architecture (populate as you explore the codebase)

### 5. (Optional) Clone your codebase repos

If your team has code repositories for read-only reference:

```bash
git clone https://github.com/mediwareinc/[your-repo].git
```

Uncomment the codebase section in `CLAUDE.md` and add your repo details.

### 6. Start using it

```bash
claude   # Start Claude Code in your workspace directory
```

Try: `/prd Add [your feature idea here]`

---

## Folder Structure

```
pm-workspace-template/
|
|-- CLAUDE.md                        # AI config (customize with your product)
|-- GETTING-STARTED.md               # Workspace orientation
|-- TOOLS-CONFIG.md                  # Team tooling integration guide
|-- README.md                        # This file
|
|-- pm-workspace/                    # PM working space
|   |-- initiatives/                 # One folder per initiative
|   |-- shared/
|   |   |-- templates/               # 7 document templates
|   |   |-- roadmaps/                # Product roadmaps
|   |   '-- research/                # Cross-initiative research
|   |-- tasks/
|   |   |-- todo.md                  # Task tracking
|   |   '-- lessons.md               # Lessons learned
|   '-- QUICK-REFERENCE.md          # Daily cheat sheet
|
|-- products/your-product/           # Product documentation (rename folder)
|   |-- PRODUCT-CONTEXT.md           # Product overview template
|   |-- PERSONAS.md                  # User persona template
|   '-- CODEBASE-FINDINGS.md         # Tech architecture template
|
|-- thoughts/shared/                 # Workflow plugin artifacts
|   |-- research/
|   |-- plans/
|   '-- handoffs/
|
|-- archives/                        # Completed/shipped work
|
'-- .claude/
    '-- settings.json                # Plugin config (WellSky plugins pre-enabled)
```

---

## Customization Guide

### Adding Terminology Rules
In `CLAUDE.md` under "Terminology Standards", add rules specific to your product:
```markdown
- **"[Full Name]" in leadership docs:** Spell out the full product name in one-pagers
- **"[Term A]" not "[Term B]":** Always use [Term A] in documents
```

### Adding Codebase Repos
If you have code repositories to reference:
1. Clone them into your workspace directory
2. Uncomment the codebase section in `CLAUDE.md`
3. Fill in the repo table
4. Add READ-ONLY deny rules in `.claude/settings.json` if needed

### Customizing the Analytics Section
The template uses `[ANALYTICS_TOOL]` as a placeholder. Replace with your actual analytics tool (Pendo, Amplitude, Mixpanel, etc.) and update the analytics section in `TOOLS-CONFIG.md` with tool-specific instructions.

---

## Support

- **Template questions:** Contact the ERM team (original template authors)
- **Claude Code issues:** https://github.com/anthropics/claude-code/issues
- **WellSky plugins:** See `mediwareinc/wellsky-claude-code-plugins` repo

---

**Template Version:** 1.0
**Created from:** ERM PM Workspace (StarTrek team)
**Last Updated:** 2026-03-09
