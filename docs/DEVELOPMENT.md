# Development approach

Approved development tasks allow routine implementation, related refactoring,
defect correction, focused checks, contained disposable fixtures and local commits
within scope. Material changes to scope, architecture, business policy, financial
or security behavior, expenditure or external effects require escalation.

Qualification scales to risk: low-risk changes receive focused verification;
moderate changes receive relevant functional/regression checks; high-risk changes
require independent review of affected cumulative behavior; critical changes require
independent design/implementation review, rigorous contained qualification and
appropriate recovery evidence. Applicable accepted evidence is reused, with
additional checks for changed behavior, dependencies, material gaps or discrepancies.

Substantial visual implementation requires concept approval. Material UX and business
changes receive meaningful owner acceptance; minor/nonvisual changes do not require
repetition of comprehensive owner checks. Compatible plugins may release independently;
changes within a plugin preserve accepted deltas and relevant dependency contracts.

Staging and Production authorizations remain separate. Promote identical accepted
artifacts with appropriate compatibility, identity, recovery and smoke checks.
Preserve security, permissions, financial/data integrity and applicable restrictions.
Historical documents, test totals and repository presence do not establish current
qualification, deployment approval or public-submission readiness.
