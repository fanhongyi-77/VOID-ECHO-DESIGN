# Pet Workstream — Xal'atath

This branch owns the character and desktop-pet visual assets for VOID ECHO.

## Visual master

The user-provided Xal'atath reference artwork is the visual master. Preserve the same character identity, mature proportions, face, long hair, pointed ears, violet eyes, black-and-metal armor, purple gemstones and original art style.

Do not redesign the character, cartoonify her, or change her face, body proportions or costume without explicit approval.

## Initial pose plan

1. **Idle** — establish a high-quality full-body transparent character asset first.
2. **Floating** — derive or repaint a consistent floating pose after Idle is approved.
3. **Resting** — create a resting pose suitable for the lower-right area of a client window.

The three poses must read as the same character.

## Suggested structure

- `character/` — master reference notes and character consistency guide
- `poses/idle/` — first pose and its revisions
- `poses/floating/` — floating pose
- `poses/resting/` — resting pose
- `effects/` — independent violet void effects and particles
- `source/` — layered/editable source files
- `previews/` — review renders and comparison sheets

## Asset strategy

Separate the character from the effects wherever practical. Do not use a crude black-background removal that damages dark hair, armor or the void orb. Clearly identify areas requiring manual repainting or reconstruction. Keep effects purple; do not introduce ice-blue accents into the character energy system.

## First milestone

Create and review the Idle full-body transparent asset before proceeding to the other poses. This is a visual-asset milestone, not a code milestone.

## Current status

Scaffold created. The reference artwork has been discussed, but no production-ready isolated character asset has been accepted in this branch yet.
