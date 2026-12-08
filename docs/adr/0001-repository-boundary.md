<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-APPS — repository foundation
-->

# Decision: keep application workflows and their classical comparators in SCPN QC Apps

## Context

Application claims are where overstatement is most likely. Keeping applications apart from the libraries they use, each with its own classical comparator and fixed operating point, lets every claim be checked against a reference instead of against expectations.

## Decision

**What SCPN QC Apps owns:**

- application workflow;
- operating point;
- classical comparator;
- outcome;
- entropy-source report.

**What it imports:** only SCPN QC Sim and SCPN QC HAL, for simulation and execution.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| dynamics and solvers | SCPN QC Sim |
| execution on quantum hardware | SCPN QC HAL |
| benchmarks and reproduction | SCPN QC Bench |

## Consequences

**What can be qualified now:** repository governance and validation tooling, before domain code exists.

**What it cannot qualify:** unimplemented schemas, checks or records.

**Architectural consequences:**

- Every application carries its classical comparator.
- Libraries below never depend on an application.
- A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.
