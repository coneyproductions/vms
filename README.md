# Backstage Venue Manager

Backstage Venue Manager is a WordPress project for venue operations and related
workflows. This repository contains development history and documentation; its
contents do not by themselves establish a current supported release, production
installation or WordPress.org submission readiness.

## Source lineage and packaging boundary

The previously accepted cumulative source baseline is
[`backstage-venue-manager/`](backstage-venue-manager/), version
`1.3.21-cumulative.20261117.61021431`. Its owner-approved source-path integration
is recorded in [merge commit 7627b6e](https://github.com/coneyproductions/vms/commit/7627b6e70362a32d282784f70c9bb3834959e8a0).
See the existing [source containment and packaging record](docs/BVM-SOURCE-BASELINE.md);
its proposal-era authority wording predates that accepted integration.

Repository-root plugin files are historical and distinct from that cumulative tree.
**Do not combine these trees for packaging.** The public cumulative export also
excludes two privately retained release assets and is not the complete accepted
distributable; follow the containment record's complete-package boundaries.
Historical source acceptance establishes neither current deployment nor current
qualification or release authority. Later changes and releases require applicable
source reconciliation, qualification and separate environment authorization.

## Development and release approach

Development uses scoped tasks, risk-based qualification and reuse of applicable
accepted evidence. Changes preserve accepted functionality, security, financial
integrity and recovery. Compatible plugins can be released independently when
actual dependencies permit. Hosted releases require separate Staging and Production
authorization for the identical accepted artifact.

See [Development approach](docs/DEVELOPMENT.md). Historical handoffs and dated
readiness checklists describe their original checkpoints and are not current
release approval or the sole authority for future priorities.

## Architectural direction

Retain useful WooCommerce functionality, reduce unnecessary paid plugin dependencies,
reuse existing workflows and avoid competing checkout implementations. Future vendor
invoicing and verified payment recording should support modular payment/bookkeeping
integrations. These are planning priorities, not claims that features are complete
or authorization to change existing financial contracts.
