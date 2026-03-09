# Team Tooling Configuration

**Last Updated:** [YYYY-MM-DD]
**Team:** [JIRA_TEAM_NAME]
**Product:** [PRODUCT_NAME]

This document provides detailed instructions for integrating team tools (Microsoft Teams, Jira, Confluence, Figma, [ANALYTICS_TOOL]) into PM workflows when working with Claude Code.

---

## Table of Contents
1. [Microsoft Teams - Communication & Collaboration](#microsoft-teams---communication--collaboration)
2. [Jira - Issue Tracking](#jira---issue-tracking)
3. [Confluence - Documentation](#confluence---documentation)
4. [Figma - Design & Prototyping](#figma---design--prototyping)
5. [Analytics - Usage & Insights](#analytics---usage--insights)
6. [Integration Workflows](#integration-workflows)

---

## Microsoft Teams - Communication & Collaboration

### Overview
WellSky uses **Microsoft Teams** as the standard communication and collaboration platform. All team communication, channels, announcements, and automated alerts use Microsoft Teams. **Do not use Slack.**

### Team & Channel URLs

| Resource | URL | Purpose |
|----------|-----|---------|
| **Team Channel** | [Open in Teams]([TEAMS_CHANNEL_URL]) | Primary team hub for communication |
| **Alerts Channel** | [Open in Teams]([TEAMS_ALERTS_CHANNEL_URL]) | Automated alert notifications |

### Microsoft 365 Enterprise Suite
WellSky has the full Microsoft 365 Enterprise suite available: Outlook, Teams, SharePoint, OneDrive, Word, Excel, PowerPoint, OneNote, Power Automate, Power BI, Forms, and Lists.

### Microsoft 365 Copilot Premium
AI-assisted capabilities across the M365 suite including meeting summaries, document drafting, data analysis, presentation creation, and custom agents via Copilot Studio.

### When to Reference Teams in PM Documents
- **PRDs/Specs:** Reference the alerts channel for alert delivery integrations
- **Launch Plans:** Use Teams channels for stakeholder announcements
- **Communication Plans:** Use Teams for all internal announcements and updates
- **Alert Routing:** Reference the alerts channel URL for automated alert delivery

---

## Jira - Issue Tracking

### Project Information
- **URL:** [JIRA_BOARD_URL]
- **Project Code:** [JIRA_PROJECT]
- **Team:** [JIRA_TEAM_NAME]

### Required Fields for ALL Items

**CRITICAL:** Every Jira item created MUST have:
1. **Label:** `[JIRA_TEAM_LABEL]`
2. **Team Field:** `[JIRA_TEAM_NAME]`

**Failure to include both will result in items not appearing in team filters and reports.**

### Item Types

#### 1. Initiatives
- **When to Create:** Strategic themes spanning multiple quarters
- **Required Fields:**
  - Summary
  - Description (include strategic rationale and expected impact)
  - Label: `[JIRA_TEAM_LABEL]`
  - Team: `[JIRA_TEAM_NAME]`
  - Strategic Theme (if applicable)
- **Naming Convention:** `[Theme] - [Brief Description]`

#### 2. Epics
- **When to Create:** Major features or bodies of work spanning 2-8 weeks
- **Required Fields:**
  - Epic Name
  - Summary
  - Description (link to PRD)
  - Label: `[JIRA_TEAM_LABEL]`
  - Team: `[JIRA_TEAM_NAME]`
  - Initiative (link parent initiative if applicable)
  - Epic Link
- **Naming Convention:** `[Feature Area] - [Feature Name]`
- **Best Practice:** Link PRD in description: "PRD: `/pm-workspace/initiatives/[initiative-slug]/prd.md`"

#### 3. Stories
- **When to Create:** User-facing functionality, typically 1-5 days of work
- **Required Fields:**
  - Summary (use user story format)
  - Description
  - Acceptance Criteria
  - Label: `[JIRA_TEAM_LABEL]`
  - Team: `[JIRA_TEAM_NAME]`
  - Epic Link (parent epic)
  - Story Points
  - Priority
- **User Story Format:** "As [Persona - Role], I want [goal], so that [benefit]"
- **Best Practice:** Reference personas from `/products/[PRODUCT_SLUG]/PERSONAS.md`

#### 4. Bug Fixes
- **When to Create:** Defects or issues in production or development
- **Required Fields:**
  - Summary
  - Description (steps to reproduce)
  - Environment (production, staging, dev)
  - Label: `[JIRA_TEAM_LABEL]`
  - Team: `[JIRA_TEAM_NAME]`
  - Severity
  - Priority
- **Naming Convention:** `[Component] - [Brief issue description]`

#### 5. Tasks
- **When to Create:** Technical work, spikes, research, non-user-facing work
- **Required Fields:**
  - Summary
  - Description
  - Label: `[JIRA_TEAM_LABEL]`
  - Team: `[JIRA_TEAM_NAME]`
  - Epic Link (if applicable)

### Gherkin Acceptance Criteria Format

**REQUIRED for all Stories and Bug Fixes.** Acceptance criteria MUST use Given/When/Then format.

**Basic Syntax:**
```gherkin
Scenario: [Descriptive scenario name]
  Given [a precondition or context]
  And [additional context if needed]
  When [the user performs an action]
  Then [the expected result]
  And [additional expected results]
```

**Example -- Story:**
```gherkin
Scenario: User customizes notification preferences
  Given [PERSONA_1_NAME] is logged into [PRODUCT_SHORT_NAME] as a [PERSONA_1_ROLE]
  And they navigate to Settings > Notification Preferences
  When they disable email notifications for a specific event type
  And they save their preferences
  Then they no longer receive email notifications for that event type
  And they still receive notifications for other enabled event types

Scenario: Default preferences for new users
  Given a new user account is created
  When the user logs in for the first time
  Then notification preferences are set to role-based defaults
  And the user sees a prompt to review their settings
```

**Example -- Bug Fix:**
```gherkin
Scenario: Duplicate notifications are no longer sent
  Given an event is triggered for a user
  When the notification fires
  Then exactly one notification is sent
  And no duplicates appear
```

**Guidelines:**
- Write scenarios from the user's perspective using persona names
- Include happy path, edge cases, and error scenarios as separate scenarios
- Keep each Given/When/Then step atomic and testable
- Use "And" for additional conditions within a step type

### Jira Query Examples

**All Team Items:**
```jql
project = [JIRA_PROJECT] AND Team = [JIRA_TEAM_NAME]
```

**Current Sprint Items:**
```jql
project = [JIRA_PROJECT] AND Team = [JIRA_TEAM_NAME] AND sprint in openSprints()
```

**Backlog Items by Priority:**
```jql
project = [JIRA_PROJECT] AND Team = [JIRA_TEAM_NAME] AND status = "To Do" ORDER BY priority DESC
```

**My Open Items:**
```jql
project = [JIRA_PROJECT] AND Team = [JIRA_TEAM_NAME] AND assignee = currentUser() AND status != Done
```

### Integration with PM Workflows

**When Claude Should Suggest Creating Jira Items:**
1. **During PRD Creation:** Suggest creating an Epic for the feature
2. **During Spec Creation:** Suggest breaking down into Stories and Tasks
3. **When Identifying Bugs:** Immediately suggest creating a bug ticket
4. **During Roadmap Planning:** Link initiatives and epics to roadmap items
5. **In Git Commits:** Reference Jira ticket (e.g., "[JIRA_PROJECT]-1234: Add feature")

**Claude Workflow:**
- When creating a PRD, ask: "Would you like me to draft Jira Epic details for this feature?"
- Include Epic description template with required fields pre-populated
- Remind about [JIRA_TEAM_LABEL] label and Team field requirements
- Suggest linking Epic to existing Initiative if applicable

---

## Confluence - Documentation

### Project Space
- **Space:** [Your Confluence space key]
- **Parent Page:** [PRODUCT_NAME]
- **URL:** [Your Confluence parent page URL]

### Page Creation Workflow

#### When to Create Confluence Pages
1. **Feature Documentation:** After PRD approval, create detailed feature documentation
2. **Technical Specs:** Mirror detailed technical specs for engineering reference
3. **User Guides:** End-user documentation for new features
4. **Architecture Decisions:** Document significant architectural choices
5. **Release Notes:** Summarize releases and new features
6. **Runbooks:** Operational procedures and troubleshooting guides

#### Page Hierarchy
```
[PRODUCT_NAME] (Parent)
+-- Product Documentation
|   +-- Feature: [Feature Name]
|   +-- Technical Specifications
|   +-- Architecture Decisions
+-- User Guides
|   +-- [Role-based guides]
+-- Release Notes
|   +-- [Year-Quarter]
+-- Runbooks & Operations
```

#### Page Template Structure
```markdown
# [Feature/Topic Name]

**Status:** Draft | In Review | Published
**Owner:** [PM Name]
**Last Updated:** YYYY-MM-DD

## Overview
[Brief description]

## Target Users
[Personas and roles]

## Key Capabilities
[What it does]

## How to Use
[Step-by-step instructions with screenshots]

## Technical Details
[Architecture, APIs, integrations]

## FAQs
[Common questions]

## Related Resources
- PRD: [Link to GitHub PRD]
- Jira Epic: [Link to [JIRA_PROJECT]-####]
- Figma Designs: [Link to Figma]
```

#### Integration with PRDs
- **In PRD Template:** Under "Appendix > References" section, add Confluence link
- **In Confluence:** Link back to PRD in GitHub with full path
- **Sync Points:** Keep PRD as source of truth; Confluence for stakeholder communication

### Claude Workflow
**When creating PRDs or specs, Claude should:**
1. Ask: "Would you like me to prepare a Confluence page outline for this feature?"
2. Provide page structure following the template
3. Remind to create under [PRODUCT_NAME] parent
4. Include both PRD -> Confluence and Confluence -> PRD links

---

## Figma - Design & Prototyping

### Project Information
- **Project Name:** [PRODUCT_NAME]
- **URL:** [FIGMA_PROJECT_URL]
- **Primary Use:** UI/UX prototyping, design concepts, user flow diagrams

### When to Use Figma

#### Use Cases
1. **New Feature UI:** Design mockups before development
2. **User Flows:** Visual workflows showing user journeys
3. **Design System:** Component library and style guide
4. **Prototypes:** Interactive clickable prototypes for user testing
5. **Stakeholder Review:** Visual communication of design intent

### Integration with PRDs and Specs

#### In PRD Template
- **Section:** "Wireframes/Mocks"
- **Format:** `[Feature Name - Component] - Figma: [URL]`

#### In Feature Specs
- **Section:** "Design Considerations" or "User Flow"
- **Include:** Screenshots of key screens with Figma URLs for full context
- **Best Practice:** Export key frames as images, embed in markdown, link to live Figma

#### Naming Conventions in Figma
- **Pages:** `[Feature Name] - [Component/Flow]`
- **Frames:** `[Screen Name] - [State]` (e.g., "Settings Page - Default", "Settings Page - Saving")

### Claude Workflow
**When discussing UI/UX in PRDs or specs:**
1. Ask: "Have you created Figma designs for this feature?"
2. If yes: "Please provide the Figma URL to include in the PRD"
3. If no: "I recommend creating Figma mockups before finalizing the spec. Shall I include a reminder in the 'Open Questions' section?"
4. Include placeholder in PRD: `### Wireframes/Mocks\n[TODO: Add Figma link]`

---

## Analytics - Usage & Insights

### Overview
[ANALYTICS_TOOL] provides product analytics and user engagement capabilities for [PRODUCT_SHORT_NAME].

### When to Reference Analytics Data

**Use analytics for:**
1. **PRD Problem Statement:** Quantify user pain points with usage data
2. **Success Metrics:** Define baseline and targets
3. **Feature Adoption Tracking:** Monitor rollout success
4. **User Segmentation:** Understand persona behaviors

#### Metrics to Include in PRDs

**Standard Metrics:**
- **Feature Adoption Rate:** % of users who used feature in last 30 days
- **Active Users:** DAU, WAU, MAU by persona/role
- **Click-Through Rate:** For UI elements and notifications
- **Time to Complete Task:** Funnel analysis from start to finish
- **Drop-Off Points:** Where users abandon workflows

**Example PRD Metrics Section:**
```markdown
### Success Metrics
| Metric | Baseline | Target | Timeframe |
|--------|----------|--------|-----------|
| Feature Adoption | 8% | 60% | 90 days post-launch |
| Task Completion Rate | 67% | 90% | 60 days |
| User Retention (7-day) | 82% | 85% | 60 days |
```

### Claude Workflow

**When creating PRDs:**
1. **Problem Statement Section:** Ask "Do you have analytics data on current user behavior?"
2. **Success Metrics Section:** Suggest "Would you like to include baseline metrics?"
3. **Launch Plan Section:** Remind "Include analytics tracking plan for adoption monitoring"

---

## Integration Workflows

### Workflow 1: New Feature (Idea -> Launch)

**Step-by-step with Tools:**

1. **Research Phase**
   - Analyze usage data for user behavior patterns
   - Document in `/pm-workspace/initiatives/[initiative-slug]/`

2. **PRD Creation**
   - Use template: `/pm-workspace/shared/templates/prd-template.md`
   - Include analytics baselines in Success Metrics
   - Add Figma placeholder in Wireframes section
   - Save to `/pm-workspace/initiatives/[initiative-slug]/prd.md`

3. **Jira Epic Creation**
   - Create Epic in [JIRA_PROJECT] project
   - **REQUIRED:** Label `[JIRA_TEAM_LABEL]`, Team `[JIRA_TEAM_NAME]`
   - Link PRD in Epic description
   - Set parent Initiative if applicable

4. **Design Phase**
   - Create Figma mockups in [PRODUCT_NAME] project
   - Update PRD with Figma URLs
   - Share for stakeholder review

5. **Confluence Documentation**
   - Create feature page under [PRODUCT_NAME] parent
   - Link to PRD (GitHub) and Epic (Jira)
   - Include Figma embeds for visual reference

6. **Spec Creation**
   - Use template: `/pm-workspace/shared/templates/feature-spec-template.md`
   - Break down into Jira Stories and Tasks
   - **REQUIRED:** All stories have Label `[JIRA_TEAM_LABEL]`, Team `[JIRA_TEAM_NAME]`
   - Link Stories to Epic

7. **Development**
   - Git commits reference Jira tickets: "[JIRA_PROJECT]-1234: Implement feature"
   - Update Confluence with technical details as implementation progresses

8. **Launch Plan**
   - Create analytics tracking campaign (release notes, tooltips)
   - Update Confluence user guide
   - Tag feature for adoption tracking

9. **Post-Launch**
   - Monitor analytics for adoption and engagement
   - Update Confluence based on user feedback
   - Create Jira bugs as issues are discovered

---

### Workflow 2: User Research Analysis

1. **Data Collection**
   - Export analytics for relevant time period
   - Gather user feedback from support, interviews
   - Document in the relevant initiative folder

2. **Theme Identification**
   - Analyze funnel drop-offs
   - Categorize feedback themes
   - Prioritize by frequency and impact

3. **Recommendations**
   - Create Jira Initiatives or Epics for top themes
   - **REQUIRED:** Label `[JIRA_TEAM_LABEL]`, Team `[JIRA_TEAM_NAME]`
   - Link research document in Jira description

4. **Roadmap Update**
   - Update roadmap in `/pm-workspace/shared/roadmaps/`
   - Link to Jira Initiatives
   - Share on Confluence for stakeholder visibility

---

### Workflow 3: Bug Reporting & Resolution

1. **Bug Discovery**
   - Identified via error tracking, user reports, or QA
   - Document repro steps

2. **Jira Bug Creation**
   - Create Bug in [JIRA_PROJECT] project
   - **REQUIRED:** Label `[JIRA_TEAM_LABEL]`, Team `[JIRA_TEAM_NAME]`
   - Severity: Critical, High, Medium, Low

3. **Fix & Deployment**
   - Git commit references Jira: "[JIRA_PROJECT]-5678: Fix bug description"
   - Update Jira status through workflow

4. **Documentation**
   - If significant bug, document in Confluence under Runbooks
   - Update user guide if behavior changed

---

### Workflow 4: Competitive Analysis

1. **Research**
   - Analyze competitor features
   - Compare with your product's usage data
   - Document in `/pm-workspace/initiatives/[slug]/`

2. **Gap Identification**
   - Create Jira Initiatives for strategic gaps
   - **REQUIRED:** Label `[JIRA_TEAM_LABEL]`, Team `[JIRA_TEAM_NAME]`
   - Link competitive analysis in Initiative description

3. **Sharing Insights**
   - Create Confluence page under Product Documentation
   - Include visual comparisons (screenshots, Figma mockups)
   - Share with stakeholders

---

### Workflow 5: Feature Launch

1. **Pre-Launch (T-2 weeks)**
   - Verify all Jira Stories in Epic are complete
   - Finalize Figma designs
   - Create Confluence user guide
   - Prepare analytics tracking campaign

2. **Launch Week (T-1 week)**
   - QA testing complete
   - Confluence documentation reviewed
   - Analytics tracking scheduled for launch day
   - Stakeholder communication prepared

3. **Launch Day**
   - Deploy to production
   - Activate analytics tracking (release note + tooltips)
   - Update Jira Epic status to "Done"
   - Announce via email/Teams

4. **Post-Launch (T+1 week)**
   - Monitor adoption dashboard daily
   - Review session recordings for issues
   - Create Jira bugs for any problems
   - Update Confluence FAQ based on questions

5. **Post-Launch (T+30 days)**
   - Generate adoption report
   - Update Confluence with lessons learned
   - Close Jira Epic
   - Plan iteration based on feedback

---

## Quick Reference: Tool URLs

| Tool | URL | Purpose |
|------|-----|---------|
| **Microsoft Teams** | [TEAMS_CHANNEL_URL] | Team communication hub |
| **Teams Alerts** | [TEAMS_ALERTS_CHANNEL_URL] | Automated alert notifications |
| **Jira Board** | [JIRA_BOARD_URL] | Sprint planning, backlog |
| **Confluence Parent** | [Your Confluence URL] | Documentation home |
| **Figma Project** | [FIGMA_PROJECT_URL] | Design & prototyping |
| **Analytics** | [Your analytics URL] | Usage analytics |
| **GitHub Repo** | [Your GitHub URL] | Codebase |

---

## Required Field Checklist

### Every Jira Item MUST Have:
- [ ] Project: [JIRA_PROJECT]
- [ ] Label: `[JIRA_TEAM_LABEL]`
- [ ] Team: `[JIRA_TEAM_NAME]`
- [ ] Summary
- [ ] Description

### Every PRD SHOULD Reference:
- [ ] Jira Epic (created or "To be created")
- [ ] Figma designs (if UI changes)
- [ ] Analytics baseline metrics (for quantitative validation)
- [ ] Confluence page (for stakeholder sharing)

### Every Feature Launch SHOULD Include:
- [ ] Confluence user documentation
- [ ] Analytics tracking campaign
- [ ] Jira Epic with all stories linked
- [ ] Figma final designs
- [ ] All Jira items have [JIRA_TEAM_LABEL] label and team field

---

## FAQ

**Q: What happens if I forget the [JIRA_TEAM_LABEL] label?**
A: The item won't appear in team board filters. Use the quality control query to find missing labels and add them retroactively.

**Q: Should I create Confluence pages for every feature?**
A: Create Confluence pages for stakeholder-facing features, user-facing changes, and complex technical implementations. Small bug fixes or internal changes may not need Confluence documentation.

**Q: When should I reference Figma in a PRD?**
A: Always reference Figma for UI changes. For backend-only changes or non-visual features, Figma may not be needed.

**Q: Should every git commit reference a Jira ticket?**
A: Yes, for all feature work, bug fixes, and significant changes. Minor doc updates or README changes may not need Jira tickets.

---

**Last Updated:** [YYYY-MM-DD]
**Owner:** [PM Name] (Product Manager, [JIRA_TEAM_NAME] Team)
