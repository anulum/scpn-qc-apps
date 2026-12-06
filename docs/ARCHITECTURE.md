<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-APPS — repository foundation
-->

# Repository architecture

## Current executable tooling

**What it contains:** the repository's metadata, source-provenance, workflow, dependency-alignment, documentation, inventory and preflight controls.

**What each control does:** it inspects its fixed, declared local scope.

**What received metadata cannot do:** select another acceptance policy or grant domain authority.

Foundation qualification is in progress.

## Intended domain boundaries

| Record | Responsibility | Required evidence |
| --- | --- | --- |
| Application workflow | One application with its inputs, operating point and outcome definition | Operational definition of the outcome |
| Operating point | The fixed settings under which an application is run and compared | Every setting recorded with its unit |
| Classical comparator | The classical method an outcome is compared with | Comparator identity and its own result |
| Outcome | A measured result with its uncertainty and the comparison | Uncertainty and comparator at the same operating point |
| Entropy-source report | The health and statistical test results of a random-number source | Raw-source tests and their thresholds |

## Isolation

- **Leaf of the graph.** No member of the group imports this repository.
- **No certification.** Cryptographic and random-number outputs carry test results, not certificates.
- **Dependencies.** A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

## Planned record schemas

- `scpn_qc_apps.application_workflow.v1`
- `scpn_qc_apps.operating_point.v1`
- `scpn_qc_apps.classical_comparator.v1`
- `scpn_qc_apps.outcome.v1`
- `scpn_qc_apps.entropy_source_report.v1`

These are planned identifiers. None of them is registered or qualified here.

Read [validation tooling](validation-tooling.md) for the executable repository interfaces.
