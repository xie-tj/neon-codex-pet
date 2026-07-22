# neon-codex-pet

`Lev-neon` (`id: lev-neon`) is a warm, thoughtful animated pet for Codex: a golden explorer with emerald eyes and a deep-blue scarf vest.

It includes the complete Codex v2 animation contract:

- 9 standard animation states
- 16 clockwise look directions
- 8 × 11 sprite atlas
- 192 × 208 pixel cells
- transparent WebP output
- `spriteVersionNumber: 2`

![Lev-neon animation contact sheet](assets/contact-sheet.png)

## Install

Clone the repository directly into the Codex custom-pet directory:

```bash
git clone https://github.com/xie-tj/neon-codex-pet.git ~/.codex/pets/lev-neon
```

Alternatively, copy `pet.json` and `spritesheet.webp` into:

```text
~/.codex/pets/lev-neon/
```

Restart or refresh Codex if the pet does not appear immediately.

## Package

```text
pet.json
spritesheet.webp
```

The `assets/` directory contains visual QA previews and is not required for installation.

## Validation

- Atlas: `1536 × 2288`
- Grid: `8 × 11`
- Format: transparent WebP
- Chroma cleanup: passed
- Codex v2 atlas validation: passed
- Independent direction blind review: passed
- Final visual QA: passed

See [qa/validation.json](qa/validation.json) for the compact machine-readable result.
