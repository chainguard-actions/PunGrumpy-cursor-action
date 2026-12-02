<!-- markdownlint-disable -->

# Hardening Report: PunGrumpy--cursor-action/v2.1.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **PunGrumpy--cursor-action/v2.1.2** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The composite step 'Setup Node.js' points to a mutable tag instead of a full 40-character commit SHA: `uses: actions/setup-node@v6`. Pin it to a commit SHA, with the tag in a trailing comment.

Locations:

- `action.yml:91`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned actions/setup-node@v6 to commit 249970729cb0ef3589644e2896645e5dc5ba9c38 and kept the tag as a trailing # v6 comment in action.yml.

