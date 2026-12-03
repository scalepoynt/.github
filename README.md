# .github

Shared GitHub defaults for the scalepoynt organization: issue templates and the shared release workflow. Kept by the HQ task (claude.data RULES.md, TRACK-5). Public because GitHub only reads organization defaults from a public `.github` repo; nothing confidential goes here.


## Release workflow (TRACK-4)

`.github/workflows/release.yml` publishes a GitHub Release on every merge into a repo's `main`: the release PR's text,
then what changed since the previous release (the repo's own `tools/release-notes.mjs <prev> <target>` if it has one,
otherwise every feature PR merged since, with links). Each repo calls it from its own `.github/workflows/release.yml`:

```yaml
name: release
on:
  push: { branches: [main] }
  workflow_dispatch:
    inputs:
      mode: { description: "create a past release, append a note, or regenerate the notes", type: choice, options: [append, regenerate, create], default: append }
      tag: { description: "Release tag, e.g. v0.17.3 or 2026.12.03", required: true }
      notes: { description: "append: the note to add (e.g. Chrome Web Store: published 2026-12-04). create: text above the generated notes", required: false }
      title: { description: "create only", required: false }
      target: { description: "create only: the commit it shipped", required: false }
      prev: { description: "optional: the release to compare with (default: the previous version tag)", required: false }
permissions: { contents: write, pull-requests: read }
jobs:
  release:
    uses: scalepoynt/.github/.github/workflows/release.yml@main
    with:
      tag_cmd: 'echo "v$(jq -r .version package.json)"'   # or: TZ=America/New_York date +%Y.%m.%d
      mode: ${{ inputs.mode }}
      tag: ${{ inputs.tag }}
      notes: ${{ inputs.notes }}
      title: ${{ inputs.title }}
      target: ${{ inputs.target }}
      prev: ${{ inputs.prev }}
```
