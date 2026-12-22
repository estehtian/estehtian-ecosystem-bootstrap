# Initial audit register

Audit is partial and based on repository metadata plus selected README/package manifests available through the connected GitHub account. This is not a full code/security audit.

| Repository | Initial evidence | Initial finding | Next action |
|---|---|---|---|
| POLAROID | README and package.json | Next.js 15.5.9 / React 19; README describes prototype scope and limited ASCII DXF subset | Audit routes, DXF tests, data persistence, build |
| KOPERASI-COMMERCE-3000 | README | README explicitly requires preserving app/database and avoiding direct main changes | Inspect actual tree, runtime, DB, API and deployment |
| autoktik | package.json | React 19, Vite 8, Express 4, Firebase and Gemini SDK dependencies | Inspect server, auth, secrets and build |
| autoktik-v2 | Repository metadata | README unavailable in current fetch | Inspect tree and compare with autoktik |
| Estehtian-Pati- | README | Static HTML; demo/localStorage data; README warns Gemini key is browser-side | Remove public key exposure through backend before public AI use |
| FEBRIA-MEDIA | Repository metadata | Not yet source-audited | Inspect README and file tree |
| DXF- | Repository metadata | Not yet source-audited | Inspect README, package and license |
| CUPTEA | Repository metadata | Not yet source-audited | Inspect README and application files |
| ESTEHTIAN-CREATION | Repository metadata | Not yet source-audited | Inspect README, package and deployment |

## Repository visibility gap
AGUSCAD was not found in the repository list returned by the connected GitHub account at the time of this audit. Confirm repository name, owner, and connector access before integration.

## Gate
No application repository, branch, database, DNS, or production deployment has been modified by this bootstrap package.
