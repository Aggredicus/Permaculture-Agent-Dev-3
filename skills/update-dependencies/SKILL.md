---
name: update-dependencies
description: Safely update project dependencies, remediate security advisories, regenerate lockfiles and generated metadata, and verify release gates without forced resolution or weakening security.
---

# Update Dependencies

Use when asked to update dependencies, fix npm audit or security advisory failures, review dependency freshness, or prepare a dependency-only release. Reuse the target repository's own package manager, governance, and test contract. A dependency update is not authorization to merge or deploy.

## 1. Preflight and triage
- Resolve repository, default branch, exact base SHA, review requirements, package-manager version, manifests, lockfiles, lifecycle approvals, CI, and deployment contract. Read target agent instructions and audit configuration. Validate existing generated ontology where available.
- Record current audit evidence (production and full dependency tree), advisory IDs, affected and patched ranges, reachability where supportable, and exact currently resolved versions. Distinguish presence from confirmed exploitability, runtime from development-only findings, and current evidence from historical reports.
- Inspect registry metadata, release notes and peer/engine constraints. Choose the smallest compatible patched versions; update tightly coupled packages together. For general freshness, group compatible patch/minor changes; isolate major migrations and unrelated changes. Do not assume latest is safe.
- Create a dedicated review branch from verified main. Keep application/design work and remediation separate.

## 2. Resolve safely
- Use the native package manager to update explicit version constraints and generate the lockfile. For npm with exact pins, use npm install --save-exact for runtime packages and --save-dev --save-exact for tooling, or npm pkg set followed by npm install --package-lock-only --ignore-scripts to separate resolution from execution.
- Never use --force, --legacy-peer-deps, audit suppression, fabricated hashes, manually invented lockfile entries, or a weakened lifecycle policy.
- Review lockfile delta: package identities, integrity and registry origin, transitive changes, dependency graph, peer compatibility, engine requirements, and lifecycle scripts. Treat new script approvals as security-sensitive; inspect provenance and purpose before exact version approval. Do not broadly approve scripts.
- Run target generators for ontology or other derived metadata. Never hand-edit generated files.
- If no local registry/shell access, use authorized read-only CI with minimal permissions, pinned actions, no deployment credentials, and checkout credentials disabled. Transfer only allowlisted generated nonsecret files via artifacts or verified complete output; verify lengths/digests and provenance before committing. Remove temporary workflows from the release diff. If registry resolution or output verification fails, stop and report the specific blocker, never invent metadata.

## 3. Verify
Use target commands; typical npm checks: npm ci, ontology freshness, static security, project audit, typecheck/tests, production build, npm audit --omit=dev --audit-level=high, full npm audit, secret scan. Review all advisory severities and record residual risks even if policy permits them. Use exact-head CI evidence. Do not relax thresholds.
- Validate integration and preview smoke tests for affected routes, redirects, security headers, data boundaries, embeds, and responsive/keyboard flows. Use synthetic test data and avoid unintended live transactions.
- If peer conflicts or unavailable fixes arise, choose a verified compatible alternative, isolate dependency migration, or record an upstream blocker; never silently bypass.
- Open a focused PR with manifest, generated lockfile, generated metadata and narrowly necessary compatibility changes. Do not merge without owner approval and required gates. After approved merge, verify deployment separately and bring pending feature branches onto secured main with fresh checks.

## 4. Output and completion
Report exact base/head, PR, previous and proposed resolved versions, advisory IDs/severity, direct vs transitive changes, registry/peer/lifecycle review, tests with actual outcomes and links, production and dev audit counts, residual risk, live verification, and merge/deployment status. Use Verified pass, Verified finding, Tracked risk, Unverified. Missing evidence is never a pass. Completion requires reproducible lockfile, verified required checks, no unresolved blocking advisories and review-ready diff; production protection is not claimed until deployment is independently verified.

For periodic maintenance use existing scheduled scans and reviewed dependency-update PRs; recommend an appropriate cadence rather than modifying automation without authorization.
