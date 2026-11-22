# Delivery Workflow

## Required delivery report

Every delivery Issue should include:

- Workstream and branch
- Delivery name and version
- Changed file paths
- Preview image or link
- Source/editable-file availability
- Dimensions, format, transparency and color profile where relevant
- What changed since the previous version
- Known limitations / items requiring review
- Explicit acceptance checklist

## Status vocabulary

- **Proposed** — scope and intended result agreed; work has not been reviewed.
- **Ready for review** — files have been uploaded and are ready for inspection.
- **Changes requested** — reviewer feedback requires another revision.
- **Accepted** — user has explicitly approved this version.
- **Merged** — accepted delivery has been integrated into `main`.

## Versioning

Use incremental versions such as `v001`, `v002`, `v003`. Do not silently replace a reviewed export. Preserve a prior accepted version until its replacement is accepted.

## Branch routing

- `theme`: theme and interface system
- `background`: desktop background and atmospheric environment
- `pet`: character artwork, cutouts, poses, motion assets and pet-specific effects

If a delivery affects more than one workstream, open one coordinating Issue and cross-link the workstream Issues.
