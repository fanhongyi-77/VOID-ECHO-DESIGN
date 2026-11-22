# VOID ECHO — Design Repository

**Repository:** `fanhongyi-77/VOID-ECHO-DESIGN`  
**Visibility:** Private  
**Purpose:** The canonical home for VOID ECHO design specifications, visual assets, delivery reviews, and accepted design decisions.

## Workstreams

| Branch | Scope | Owns |
|---|---|---|
| `theme` | UI theme | Color system, typography, UI surfaces, components, layout rules |
| `background` | Backgrounds | Desktop scenes, atmospheric layers, nebulae, lighting and ambient effects |
| `pet` | Character / desktop pet | Xal'atath character assets, poses, cutouts, animation source material and effects |

`main` is the index and accepted-delivery record. Work should happen on the relevant workstream branch and be reviewed before merging into `main`.

## Delivery workflow

1. Create or update an Issue before starting a distinct delivery or revision.
2. Work on the matching branch: `theme`, `background`, or `pet`.
3. Add source files and exported previews with a short README describing the contents.
4. In the Issue, provide the branch, file paths, preview, version, and known limitations.
5. Review feedback in the Issue. Record each revision there.
6. After explicit acceptance, merge the delivery into `main`.

Do not overwrite approved assets without a versioned replacement or a clear change record.

## Asset and file conventions

- Use descriptive, lowercase, hyphen-separated file names where practical.
- Include a version in delivery names, for example `xalatath-idle-v001.png`.
- Keep editable/source files separate from final exports.
- Prefer lossless PNG for transparent character/UI exports; preserve layered source files when available.
- Add a small `README.md` beside a new asset group describing dimensions, color profile, transparency, software/source format, and intended use.
- Record external references, authorship, licenses, and usage restrictions. Do not commit assets whose redistribution rights are unclear.
- Never commit API keys, access tokens, passwords, private user data, or machine-specific configuration.

## Review principles

- Preserve approved character identity and visual direction.
- Distinguish source artwork, working edits, previews, and accepted exports.
- Report limitations honestly; do not describe a proposed or incomplete asset as finished.
- Issue discussion is the review record; the repository files are the deliverable record.

A file upload is not acceptance. Acceptance must be recorded in the associated Issue before merging into `main`.
