---
on:
  issues:
    types: [opened]
permissions:
  contents: read
  issues: read
  copilot-requests: write
engine: copilot
safe-outputs:
  add-comment:
    max: 1
---
# Issue triage

Read issue #${{ github.event.issue.number }} and add one short comment that starts with "Z1-TRIAGE:" followed by a one-sentence summary of the issue title.
