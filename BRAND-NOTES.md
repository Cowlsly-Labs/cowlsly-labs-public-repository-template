# Brand notes — cowlsly-labs-public-repository-template

Sweep 2 applied the Cowlsly Labs kit (`branding-cowlsly-labs` @ `459596f`). This repository is the interior host for the asset copy: the other 14 repositories fetched the 21 files from a pinned commit here.

## Changed

- `brand/logos/` — 21 canonical logo files, byte-identical (blob SHAs match the kit).
- `brand/brand.css` — canonical `--cl-*` tokens.
- Rewrote `README.md` to `docs/REPOSITORY-README-SCHEMA.md` v1.0.0, keeping the template usage instructions.
- Added this file.

## Not changed

- `docs/`, `packages/`, `PROJECT.yml`, `LICENSE`, `SECURITY.md`, `CONTRIBUTING.md` and the CI workflows are untouched; no deletions or renames.

## Palette

Ivory `#F5F1E8` · Light ivory `#FFFCF7` · Marble `#EDE8DF` · Gold `#C9A96E` · Deep gold `#94713E` · Emerald `#008F65` · Deep emerald `#006B4C` · Charcoal `#252321` · Ruby `#B3202C`. Wordmark: Playfair Display 700 as outlines. Footer: `©2026 Cowlsly Labs.`

## Follow-up

- Because this is the pinned source, a future brand release must update `brand/logos/` here first and then bump the commit the other repositories reference.

## Logo artwork

README header: `brand/logos/full/circle.png` (detailed circle logo), 180 px wide.
All six real logos live under `brand/logos/`: `full/square.png`, `full/circle.png`, `full/ivory-square.png`, `simple/square.png`, `simple/circle.png`, `simple/bar.png`.
Canonical set: `assets/logos/` in `Cowlsly-Labs/branding-cowlsly-labs`, same layout. These are the owner's real artwork; the redrawn SVGs were wrong, have been deleted and must not come back.
