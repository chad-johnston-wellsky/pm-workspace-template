# PM Workspace - Quick Reference

> For workspace orientation, reading order, and PRD pipeline guide, see [GETTING-STARTED.md](../GETTING-STARTED.md). For PM frameworks (RICE, JTBD, User Stories), see [CLAUDE.md](../CLAUDE.md). For git workflows, see [SETUP.md](../SETUP.md) (if applicable).

---

## Common Commands for Claude

### Document Creation
```
"Create a new PRD for [feature] using the template"
"Write a one-pager for [initiative]"
"Draft a feature spec for [capability]"
"Create a competitive analysis for [competitor]"
```

### Analysis & Research
```
"Analyze user feedback and identify top 5 themes"
"Review this PRD and identify risks and gaps"
"Compare our feature set with [competitor] based on the competitive analysis"
"Summarize the key insights from user research files"
```

### Prioritization
```
"Help me calculate RICE scores for these features: [list]"
"Prioritize this feature backlog based on user impact"
"Create a prioritization matrix for [initiatives]"
```

### Roadmap & Planning
```
"Create a Q1 roadmap based on these priorities"
"Update the roadmap with this new feature"
"Generate a timeline for [feature] launch"
```

### Metrics & Tracking
```
"Define success metrics for [feature]"
"Create a metrics dashboard for [product area]"
"Track these KPIs: [list]"
```

### Communication
```
"Draft a stakeholder update based on recent PRDs"
"Summarize progress on Q1 roadmap items"
"Create talking points for [feature] launch"
```

---

## File Organization

### Naming Convention

**Initiative folders:** `lowercase-hyphenated-slug` (e.g., `smart-notifications`)

**Core docs (no dates):** `prd.md`, `spec.md`, `onepager.md`, `rice-score.md`, `user-research.md`

**Supplementary files (keep dates):** `2026-03-03-sprint-review.md`, `2026-Q1-user-feedback.md`

### Folder Usage
| Folder | What Goes Here | Example |
|--------|---------------|---------|
| `initiatives/[slug]/` | All docs for one initiative | `initiatives/smart-notifications/prd.md` |
| `shared/templates/` | 7 reusable templates | `prd-template.md` |
| `shared/roadmaps/` | Cross-initiative roadmaps | `2026-Q1-roadmap.md` |
| `shared/research/` | Exploratory research | `market-analysis.md` |
| `tasks/` | Task tracking & lessons | `todo.md`, `lessons.md` |

---

## Team Tools Quick Links

### Microsoft Teams
WellSky uses **Microsoft Teams** as the standard communication and collaboration platform. **Do not use Slack** -- all team communication, channels, and announcements should use Microsoft Teams.

**Team Channel:** [Your Team]([TEAMS_CHANNEL_URL])

### Microsoft 365 Enterprise Suite
WellSky uses the full **Microsoft 365 Enterprise** suite for productivity and collaboration:

| Tool | Use Case |
|------|----------|
| **Outlook** | Email, calendar, scheduling |
| **Teams** | Chat, channels, video calls, announcements |
| **SharePoint** | Document libraries, intranet, team sites |
| **OneDrive** | Personal cloud storage, file sharing |
| **Word / Excel / PowerPoint** | Document creation, data analysis, presentations |
| **OneNote** | Meeting notes, brainstorming |
| **Power Automate** | Workflow automation, approvals |
| **Power BI** | Business intelligence, dashboards |
| **Forms** | Surveys, feedback collection |
| **Lists** | Lightweight tracking, structured data |

### Microsoft 365 Copilot Premium
WellSky has access to **Microsoft 365 Copilot Premium**, which provides AI-assisted capabilities across the M365 suite.

### Jira Queries
**All Team Items:**
```jql
project = [JIRA_PROJECT] AND Team = [JIRA_TEAM_NAME]
```

**Current Sprint:**
```jql
project = [JIRA_PROJECT] AND Team = [JIRA_TEAM_NAME] AND sprint in openSprints()
```

**My Open Items:**
```jql
project = [JIRA_PROJECT] AND assignee = currentUser() AND Team = [JIRA_TEAM_NAME] AND status != Done
```

### Common Commands

**Create Jira Epic:**
```
"Draft Jira Epic details for this PRD with [JIRA_TEAM_LABEL] label"
```

**Create Confluence Page:**
```
"Prepare a Confluence page outline for this feature under [PRODUCT_NAME] parent"
```

**Reference Figma:**
```
"Add Figma URL placeholders to this PRD's wireframes section"
```

**Include Analytics Metrics:**
```
"Add baseline analytics metrics to the success metrics section"
```

### Tool URLs
- **Jira Board:** [JIRA_BOARD_URL]
- **Confluence:** [Your Confluence URL]
- **Figma:** [FIGMA_PROJECT_URL]

**See [TOOLS-CONFIG.md](../TOOLS-CONFIG.md) for detailed workflows.**

---

## Task Management

### Starting New Work
```
"I'm working on [project name]. Create a task plan in tasks/todo.md with checkable items."
```

### Track Progress
```
"Update tasks/todo.md - mark the following items complete: [list items]"
```

### Capture Learning
```
"Add this pattern to tasks/lessons.md: [describe pattern or correction]"
```

### Review Work
```
"Add review section to tasks/todo.md for [project name] - what worked well and what to improve"
```

### Workflow Commands

**Plan First:**
```
"Enter plan mode for [task description]"
```

**Verify Phase:**
```
"Review the plan before implementing"
```

**Explain Changes:**
```
"Document what changed and why in [file]"
```

### Task File Locations
- **Active Tasks:** `tasks/todo.md`
- **Lessons Learned:** `tasks/lessons.md`

---

## Document Status Labels

Use in document headers:

- **Draft** -- Work in progress, not ready for review
- **In Review** -- Ready for stakeholder feedback
- **Approved** -- Finalized, ready for execution
- **In Progress** -- Feature is being built
- **Launched** -- Feature is live
- **Archived** -- Completed or deprioritized

---

**Last Updated:** [YYYY-MM-DD]
