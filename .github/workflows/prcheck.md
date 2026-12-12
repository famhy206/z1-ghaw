---
on:
  pull_request:
    types: [opened, synchronize]
permissions:
  contents: read
  pull-requests: read
  copilot-requests: write
engine: copilot
safe-outputs:
  add-comment:
    max: 1
---
# PR check

Add one short comment on pull request #${{ github.event.pull_request.number }} that starts with "Z1-PRCHECK:" and lists the changed file names.
