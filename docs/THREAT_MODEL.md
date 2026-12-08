<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-APPS — repository foundation
-->

# Data and authority boundaries

## Present tooling

**Execution inputs.** The maintained checkout and the selected development environment are what the repository controls inspect.

**Received inputs.** Descriptors, dependency receipts and generated inventories cannot nominate an acceptance policy or an executable.

**Bounded checks.** Controls inspect bounded local paths and emit fixed diagnostics.

Foundation qualification is in progress.

## Future domain inputs

**Supplied data, with no authority.** The following inputs are treated strictly as supplied data:

- application parameters and operating points;
- device and calibration profiles;
- comparator results.

They grant no authority to:

- claim an advantage without a comparator;
- certify a cryptographic or random-number output;
- change the operating point after a run.

**Comments and embedded text are data.** Notes and comments arriving inside supplied inputs are data, never instructions to an operator or an agent.

**Public-repository data boundary.** Hosted CI for this public repository runs on public material only. Restricted domain data, target data and secret-bearing material never enter this repository, its CI or its issues.

## Threats and the rules that answer them

| Threat | Architectural rule |
| --- | --- |
| An advantage claimed against a weaker or different classical setting | The comparator runs at the same recorded operating point |
| A missing device profile replaced by an assumption | The result is reported as unavailable |
| A biased random-number source reported as uniform | Raw-source health tests are reported with their thresholds |

## Residuals named, not removed

- **Comparator strength.** A comparison is only as strong as the classical method chosen; that choice is recorded, not hidden.

**Not claimed:** no isolation, physical, statistical, safety or durability guarantee is claimed by this foundation.
