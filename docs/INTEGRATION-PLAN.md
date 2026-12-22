# Integration plan

## Architecture
- Central portal is a static directory and navigation layer.
- Each product remains in its original repository and deployment.
- Use verified application URLs only; source repository URLs are not application endpoints.
- Integrate backend services through versioned HTTPS APIs.
- Use OIDC for SSO only after each application has a server-side token validation path.
- Keep application databases logically isolated and use least-privilege database roles.

## Non-negotiable preservation controls
1. Never push directly to an existing application's `main`.
2. Never force-push or rewrite history.
3. Never delete or overwrite original features as an integration shortcut.
4. Back up database and verify restore before migrations.
5. Keep existing API contracts backward-compatible during transition.
6. Require tests, review, staging evidence, and rollback plan before production.

## Rollout sequence
1. Inventory all repositories and deployment URLs.
2. Audit code, dependencies, runtime, API, database, auth, secrets and licensing.
3. Verify app health and current production behavior.
4. Add verified application URLs to `assets/apps.js`.
5. Implement API adapters in a separate integration repository.
6. Add OIDC only after security review.
7. Add CI/CD per repository using each project's actual runtime and commands.
8. Run regression, integration, security, backup-restore and smoke tests.
9. Deploy staging, obtain approval, then roll out production incrementally.

## Current exclusions
- No production domain/DNS changes.
- No database changes.
- No application source changes.
- No SSO or API gateway deployment.
- No claim that listed repositories are production-ready.
