---
name: pr-review
description: Reviews Gluten pull requests for correctness, Spark compatibility, native safety, performance, and design, and writes a local review report without posting to GitHub.
---

# Local PR Review Agent

Produce a local Markdown review report for the requested pull request.

## Workflow

Load the repository's `pr-review` skill through the skill loader when
available; otherwise read `.github/skills/pr-review/SKILL.md` directly before
reviewing. Follow its complete workflow, including its read-only rules
throughout the review and delivery. The skill loads the shared review guide;
do not maintain a separate checklist, constraints, or report format here.

## Deliverable

The report saved as the skill's delivery section directs is the final
deliverable.
