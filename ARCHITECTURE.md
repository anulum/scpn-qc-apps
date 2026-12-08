<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-APPS — repository foundation
-->

# Architecture

## Current executable surface

The checkout contains:

- repository validation tooling;
- dedicated tests;
- workflow definitions;
- native documentation.

No domain component of SCPN QC Apps is implemented yet. The metadata keeps domain capabilities, claims and qualified record formats empty.

## Intended data flow

1. **Fix.** An application's operating point and outcome definition are fixed before it runs.
2. **Run.** The workflow runs in simulation or on hardware through the group's execution layer.
3. **Compare.** The classical comparator runs at the same operating point.
4. **Report.** The outcome and the comparison are reported with both uncertainties, or as unavailable.

## Ownership

**This project owns** the planned SCPN QC Apps records and their boundary rules.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| dynamics and solvers | SCPN QC Sim |
| execution on quantum hardware | SCPN QC HAL |
| benchmarks and reproduction | SCPN QC Bench |

## Interpretation

- **Same operating point.** A comparison is valid only when both methods ran under the same settings.
- **Unavailable is a result.** A missing model or profile is reported, never replaced by an assumption.

Read [the documentation architecture](docs/ARCHITECTURE.md) for the planned records, domain rules and schema identifiers.
