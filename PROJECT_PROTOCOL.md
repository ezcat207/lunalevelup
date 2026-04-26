# Project Protocol

GitHub-native delivery protocol. Applicable to **any** project. All work flows through **Roadmap → Milestone → Issue → Branch → PR → Done**.

## Pipeline

```
GitHub Project (Roadmap)
  └─ Milestone / Epic
       └─ Issue (Issue Form — mandatory fields enforced)
            └─ Branch (linked to issue)
                 └─ PR (closing keyword → issue auto-close)
                      └─ Merge → Done
```

## Issue Mandatory Fields

Every issue MUST contain:

| Section | Required | Purpose |
|---|---|---|
| Background / Goal | Yes | Why this task exists |
| Observation | **Yes** | Evidence-based problem statement |
| Expected Behavior | Yes | Ideal outcome |
| Acceptance Criteria | **Yes** | Verifiable completion checklist |
| Out of Scope | Recommended | Prevents scope creep |
| Associations | Recommended | Roadmap/milestone/related issues |

**Validation rule:** Issues without "Observation" or "Acceptance Criteria" are rejected.

## Observation Format

Describe what was observed, not what to build:

- What is happening now
- Who is affected
- In what scenario
- What damage or friction it causes
- Existing evidence or examples

## Acceptance Criteria Format

Write concrete, verifiable conditions as a checklist:

```
- [ ] User can see roadmap summary on project page
- [ ] PR merge auto-closes linked issue
- [ ] No console errors on page load
```

Bad example (vague): "Make the page load faster."
Good example (verifiable): "Page LCP < 2.5s on 3G simulation."

## PR Rules

1. Title or body MUST contain closing keyword: `Fixes #N`, `Closes #N`, or `Resolves #N`
2. Include summary of changes
3. **Reference** the issue's Acceptance Criteria — do NOT re-write them
4. Verify each AC is met before requesting review

## Project Bootstrap

For any new project, set up:

1. GitHub Project with roadmap view and custom fields (Priority, Estimate, Iteration, Status)
2. `.github/ISSUE_TEMPLATE/config.yml` — disable blank issues
3. `.github/ISSUE_TEMPLATE/feature.yml` — feature issue form
4. `.github/ISSUE_TEMPLATE/bug.yml` — bug issue form
5. `.github/PULL_REQUEST_TEMPLATE.md` — PR template
6. Initial roadmap issues
7. Verify issue forms enforce Observation + Acceptance Criteria as required

## Agent Integration

The `github-project-orchestrator` skill enforces this protocol during AI-assisted development. When creating or reviewing issues, it validates mandatory fields and checks acceptance criteria quality. See `SKILL.md` for details.
