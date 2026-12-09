<p align="center">
  <img src="brand/logos/full/circle.png" width="180" alt="Cowlsly Labs">
</p>

<!-- cowlsly-labs-animated-banner -->
<p align="center"><img src="assets/branding/animations/cowlsly-labs-beach-trio.gif" width="540" alt="Cowlsly Labs: Marla, Ussylia and Sascha on the beach" /></p>
<!-- /cowlsly-labs-animated-banner -->

# Cowlsly Labs Public Repository Template

The starting point for a new public Cowlsly Labs repository: README, licence, contribution and security files, plus the canonical brand assets.

**Status:** maintenance · **Version:** 1.1.0 · **Updated:** 2026-12-08

## What it is

A template repository. Use it as the GitHub template for a new public project, then replace the README body, `PROJECT.yml`, the `docs/` examples and the `packages/` placeholder with the real thing.

It is also the **canonical copy of the 21 brand assets** under `brand/logos/`, which the rest of the estate links to at a pinned commit. Do not recolour, flatten or re-export those files.

## Quick start

**Prerequisites**

- Node.js 20+ (template check only)

```bash
gh repo create <org>/<name> --template Cowlsly-Labs/cowlsly-labs-public-repository-template --public
git clone https://github.com/<org>/<name>.git
cd <name>
```

Then edit `README.md`, `PROJECT.yml` and the files in `docs/`. The template check workflow runs on pull requests.

## Project structure

```text
  README.md, PROJECT.yml, LICENSE, SECURITY.md, CONTRIBUTING.md
  docs/             schema, template guidance and example documents
  packages/         placeholder package layout
  .github/          CI and issue/PR templates
  brand/logos/      the 21 canonical brand assets (master, simple, lockups)
```

## Security and permissions

- **Data:** None; template content only.
- **Permissions:** None.
- **Secrets:** Never committed — this repository is public. A generated project must keep keys in its platform secret store.
- **Reporting a vulnerability:** See [SECURITY.md](SECURITY.md).

## Licence

Apache License 2.0 — see [LICENSE](LICENSE).

---

©2026 Cowlsly Labs.
