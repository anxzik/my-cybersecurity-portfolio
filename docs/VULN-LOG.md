# Portfolio — dependency inventory and vulnerability log

## 2026-12-08 — before publishing to architsec.co (Cloudflare Pages)

The site has no build step and no npm dependencies. Its only third-party code is loaded
from unpkg/jsdelivr at runtime, pinned to exact versions with SRI hashes in `index.html`.

### Inventory

| Component | Ecosystem | Version | Loaded by |
|---|---|---|---|
| `react` | npm (unpkg UMD) | 18.3.1 | `index.html`, `Portfolio.html` |
| `react-dom` | npm (unpkg UMD) | 18.3.1 | `index.html`, `Portfolio.html` |
| `@babel/standalone` | npm (unpkg) | 7.29.0 | `index.html`, `Portfolio.html` |
| `bootstrap-icons` | npm (jsdelivr CSS) | 1.11.3 | `Portfolio.html` only (index.html uses the self-hosted copy in `assets/`) |

### Checks (queried 2026-12-08T00:32Z)

| Source | Query | Result |
|---|---|---|
| OSV.dev | `/v1/querybatch`, all four package@version pairs | HTTP 200, **0 advisories** |
| NVD | `keywordSearch` = `react-dom`, `babel standalone`, `bootstrap-icons`, `react 18.3` | HTTP 200 each, **0 results** |

No ecosystem auditor applies: there is no `package.json` or lockfile.

**Result: clean.** Re-check before changing any pinned version.
