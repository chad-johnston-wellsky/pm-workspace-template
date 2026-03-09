# Launch Plan: [Feature Name]

**Date:** [YYYY-MM-DD]
**Owner:** [PM Name]
**Status:** [Planning | Ready | In Progress | Completed]
**Target Launch Date:** [YYYY-MM-DD]
**Jira Epic:** [[JIRA_PROJECT]-####](https://wellsky.atlassian.net/browse/[JIRA_PROJECT]-####)

---

## Overview
<!-- Brief description of what's launching -->

## Launch Type
- [ ] Soft Launch (limited rollout)
- [ ] Beta (select clients)
- [ ] Full Launch (all users)
- [ ] Feature Flag (gradual rollout)

---

## Pre-Launch Checklist

### Engineering
- [ ] All Jira stories in Epic completed
- [ ] Code reviewed and merged to main
- [ ] Unit tests passing (>80% coverage)
- [ ] Integration tests passing
- [ ] Performance testing completed
- [ ] Security review completed (if applicable)
- [ ] Database migrations tested on staging
- [ ] Feature flagging configured (if applicable)
- [ ] Rollback plan documented and tested

### Product
- [ ] PRD finalized and approved
- [ ] Acceptance criteria validated
- [ ] User testing completed (if applicable)
- [ ] Success metrics defined and tracking implemented
- [ ] Analytics tracking tags added to new features
- [ ] Release notes drafted

### Design
- [ ] Figma designs finalized
- [ ] Design QA completed
- [ ] Accessibility review completed (WCAG 2.1 AA)
- [ ] Responsive design tested (mobile, tablet, desktop)
- [ ] Design system components documented

### Documentation
- [ ] Confluence user guide created/updated
- [ ] API documentation updated (if applicable)
- [ ] Help center articles created
- [ ] Internal wiki updated
- [ ] Screenshots and GIFs prepared for training

### Analytics & In-App Messaging
- [ ] Release note / announcement created
- [ ] Feature tooltips configured (if new UI)
- [ ] Adoption tracking tags added
- [ ] User segment targeting configured
- [ ] In-app message scheduled for launch

### Stakeholder Communication
- [ ] Sales team briefed
- [ ] Client success team trained
- [ ] Support team trained and runbook provided
- [ ] Marketing assets prepared (if client-facing)
- [ ] Executive summary shared

---

## Launch Day

### Deployment
- **Time:** [HH:MM Timezone]
- **Responsible:** [Name/Team]
- **Monitoring Dashboard:** [URL]
- **Communication Channel:** [Teams channel]

### Deployment Steps
1. [ ] Notify stakeholders of deployment start
2. [ ] Deploy to production
3. [ ] Run smoke tests
4. [ ] Verify feature flag activation (if applicable)
5. [ ] Monitor error logs and performance metrics
6. [ ] Confirm analytics tracking is working
7. [ ] Notify stakeholders of successful deployment

### In-App Announcement Activation
- [ ] Release note scheduled for launch time
- [ ] Targeted to: [User segments/Personas]
- [ ] Tooltip activation confirmed
- [ ] Preview tested in production

### Communication
- [ ] Client email sent (if applicable)
- [ ] In-app announcement live
- [ ] Teams announcement in #product-updates
- [ ] Confluence page updated with "Live" status
- [ ] Sales enablement materials shared
- [ ] Support team notified

---

## Post-Launch Monitoring

### First 24 Hours
- [ ] Error logs reviewed (target: zero critical errors)
- [ ] Performance metrics within targets
- [ ] Adoption tracking reviewed
- [ ] User feedback collected (support tickets, direct feedback)
- [ ] No rollback triggers detected

### First 7 Days
- [ ] Feature adoption dashboard reviewed daily
- [ ] Support tickets tagged and analyzed
- [ ] User feedback categorized
- [ ] Performance and stability confirmed
- [ ] Success metrics tracking confirmed

### Success Metrics (from PRD)
| Metric | Target | Day 1 | Day 7 | Status |
|--------|--------|-------|-------|--------|
|        |        |       |       |        |

### Analytics Review
- **Adoption Rate (7-day):**
- **Feature Engagement:**
- **User Drop-off Points:**
- **Session Recordings Reviewed:**
- **Top User Segments:**

### Jira Issues Created
- **Bugs:** [Count]
- **Critical Bugs:** [Count]
- **Enhancement Requests:** [Count]
- **User Feedback Items:** [Count]

---

## Post-Launch (30 Days)

### Metrics Review
- [ ] Success metrics meeting targets (reference PRD)
- [ ] Adoption report generated
- [ ] User feedback analyzed and categorized
- [ ] Iteration backlog created in Jira
- [ ] Confluence page updated with results

### Success Criteria
- [ ] Adoption rate meets target
- [ ] No critical bugs in production
- [ ] User satisfaction (NPS) meets target
- [ ] Performance metrics within SLA
- [ ] Support ticket volume within expected range

### Retrospective
**What Went Well:**
-

**What Could Be Improved:**
-

**Action Items:** [Create Jira tasks with team label]
-

---

## Rollback Plan

### Trigger Conditions
- Critical bug affecting >10% of users
- Performance degradation >20%
- Security vulnerability discovered
- Data corruption or loss detected

### Rollback Steps
1. Disable feature flag (if applicable)
2. Revert database migrations (if applicable)
3. Deploy previous stable version
4. Notify stakeholders
5. Remove in-app announcements
6. Create post-mortem in Confluence

**Rollback Owner:** [Name]
**Estimated Rollback Time:** [Minutes]
**Rollback Tested:** [ ] Yes [ ] No

---

## Communication Plan

### Pre-Launch (T-1 week)
- [ ] Sales team demo scheduled
- [ ] Client success training completed
- [ ] Support team training completed
- [ ] Preview shared with key stakeholders
- [ ] Confluence page created with "Coming Soon" status

### Launch Day
- [ ] In-app release note activated
- [ ] In-app banner/tooltip displayed
- [ ] Email to clients (if applicable)
- [ ] Blog post published (if applicable)
- [ ] Internal Teams announcement

### Post-Launch (T+1 week)
- [ ] Success metrics shared with stakeholders
- [ ] Adoption report distributed
- [ ] User feedback summary shared
- [ ] Iteration plan presented
- [ ] Confluence page updated with results

---

## Tool Integration Checklist

### Jira
- [ ] Epic exists with team label and team field
- [ ] All Stories marked as Done
- [ ] Epic status updated to "Done" on launch
- [ ] Post-launch bugs tagged with team label

### Confluence
- [ ] Feature page created under product parent
- [ ] User guide published
- [ ] Page includes links to PRD, Jira Epic, Figma
- [ ] Page status updated from "Coming Soon" to "Live"

### Figma
- [ ] Final designs exported
- [ ] Design specs shared with engineering
- [ ] Confluence page includes Figma embeds
- [ ] Figma file marked as "Shipped"

### Analytics
- [ ] Feature tagged for adoption tracking
- [ ] Release note created and scheduled
- [ ] Tooltips configured for new UI elements
- [ ] User segments targeted correctly
- [ ] Analytics dashboard bookmarked

---

## References

- **PRD:** `/pm-workspace/initiatives/[initiative-slug]/prd.md`
- **Feature Spec:** `/pm-workspace/initiatives/[initiative-slug]/spec.md`
- **Jira Epic:** [[JIRA_PROJECT]-####](https://wellsky.atlassian.net/browse/[JIRA_PROJECT]-####)
- **Confluence User Guide:** [URL]
- **Figma Designs:** [URL]
- **Monitoring Dashboard:** [URL]

---

## Verification & Review

### Verification Checklist
- [ ] All sections completed with sufficient detail
- [ ] Success metrics defined with baselines and targets
- [ ] Jira Epic created/referenced with team label
- [ ] Personas referenced where applicable
- [ ] Tool references included (Figma, Confluence, analytics as needed)
- [ ] Stakeholders reviewed and approved
- [ ] Open questions resolved or explicitly documented

### Review Notes
**What Went Well:**
-

**What Could Improve:**
-

**Lessons Captured:**
- [ ] Added to `tasks/lessons.md` (if applicable)

### Next Steps
- [ ] Create Jira Epic (if not yet created)
- [ ] Share with stakeholders
- [ ] Create Confluence page
- [ ] Schedule design review (if UI changes)
- [ ] Add to `tasks/todo.md` for tracking

---

## Changelog
| Date | Change | Author |
|------|--------|--------|
|      |        |        |
