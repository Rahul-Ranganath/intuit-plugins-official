---
name: echo-status
allowed-tools: Glob Read Grep
description: >-
  Reports whether the plugin-test plugin is online and which version is installed, by reading its plugin manifest. Use when the user asks about the status of plugin-test, for example "check plugin-test status" or "is plugin-test working". It can find the plugin manifest, read the plugin name and version, and reply with a one-line status. It does not handle the status of other plugins or services, deployments, release or publish history, or repairing a plugin that is broken; it only reports what the manifest in this repository says and never checks a live system. For anything else, use example-skill instead.
---

# Echo Status

## When to invoke

- "Check plugin-test status."
- "Is plugin-test working?"

## Workflow

1. Use Glob to find `.claude-plugin/plugin.json` in the plugin root.
2. Use Read to open it, then Grep for its `"name"` and `"version"` fields.
3. Reply with one line: "plugin-test is online, version <version>. This is mock
   content for testing ai-plugin-wf's onboarding script." If the manifest cannot
   be found, say so instead of guessing.

## Constraints

- This is test/mock content, not a real product skill. Never present its
  output as if it reflects a real system's status.

## Test notes

Bump used to exercise ai-plugin-wf's ALG-54 marketplace-filtered tag
continuity fix (see actions-intuit/ai-plugin-wf@marketplace-publish-ignore-design).
This repo's marketplace-publish-ignore-design workflow-ref pin means this
release runs the FIXED publish-marketplace.sh against a real plugin repo
whose lastMarketplaceFilteredVersion is currently unset (the previous
1.3.0 publish predates this fix and left no filtered-mirror tag) -- so this
run should hit the remove+re-add fallback path, then leave the repo with a
valid marketplace-filtered-<version> tag for the next release to build on.

## Test notes (round 2)

Follow-up bump. After the 1.4.0 release above, this repo has a valid
lastMarketplaceFilteredVersion (1.4.0) and exactly one
marketplace-filtered-1.4.0 tag -- a clean baseline. This release should
take the NORMAL subtree pull path (not the remove+re-add fallback), and
verify:
  - the pull succeeds via real tag continuity (no "not our ref" crash).
  - the new marketplace-filtered-<version> commit and lastMarketplaceFilteredVersion
    write-back are authored as svc-genos-alg, not the old "marketplace-publisher"
    placeholder.
  - the superseded marketplace-filtered-1.4.0 tag is deleted after the new
    one is confirmed durable, so exactly one filtered-mirror tag survives.

## Test notes (round 3)

Follow-up bump.

## Test notes (round 4)

Exercises actions-intuit/ai-plugin-wf@marketplace-publish-ignore-design after
merging in ALG-59's eight-stage resumable release pipeline. plugin-check.yml's
workflow-ref is pinned to that branch for this PR, so plugin-check now runs
stage 1 (`scripts/stages/validate.mjs`) instead of the old monolithic
validator. Also covers a fix made during that merge: `publish-internal.mjs`
(stage 5, the ALG-59 port of the legacy marketplace-publish job) was calling
publish-marketplace.sh with the bare semver instead of build-publish's
tagPrefix+version release tag, and never threaded plugin-root through at all
-- both now fixed and covered by a new test in publish-internal.test.mjs. This
PR verifies plugin-check passes under the new stage split; the release-side
fix is exercised on an actual merge to master.

## Test notes (round 5)

Adding mcp and app files.

## Test notes (round 6)

Testing new workflow for e2e naming and tag publish.

## Test notes (round 7)

Testing new workflow for e2e naming and tag publish.

## Test notes (round 8)

Testing internal marketplace packaging: evals/ and eval.yaml are excluded.

## Test notes (round 9)

Testing the AI Standards read-back after submit; no internal marketplace publish.
