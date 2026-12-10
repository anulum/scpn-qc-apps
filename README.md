<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-APPS — repository foundation
-->

<p align="center">
  <img src="docs/assets/scpn_qc_apps_header.png" width="1280" alt="SCPN QC Apps — a quantum sensing experiment and an independent reference observe the same quantity">
</p>

# SCPN QC Apps

[![Repository correctness](https://github.com/anulum/scpn-qc-apps/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-qc-apps/actions/workflows/ci.yml)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25049870.svg)](https://doi.org/10.5281/zenodo.25049870)

SCPN QC Apps is being built as the application layer of the SCPN quantum computing repositories: quantum workflows for sensing, optimisation, cryptography and random-number generation, each with an operationally defined outcome and a classical comparator. It covers:

- application workflows with a fixed operating point;
- the classical reference each workflow is compared with;
- outcomes stated as measured, with their uncertainty;
- entropy-source reports for quantum random-number generation.

SCPN QC Apps is part of the **SCPN Quantum Computing Systems** group (SCPN-QUANTUM-COMPUTING-SYSTEMS). The [group and project map](https://github.com/anulum/scpn-quantum-control/blob/main/docs/ecosystem.md) shows the group's repositories, their dependencies and where this repository sits.

**What this checkout holds:** repository validation tooling and documentation only. Full foundation qualification is in progress.

There is no run or compare command, no registered record format, and no application outcome or comparison.

**What does not exist yet:**

- an application workflow or its CI;
- an outcome or comparator record;
- an entropy-source report;
- a registered record schema;
- any source moved from SCPN Quantum Control.

## Boundary

**What this project owns:**

| Record | Scope |
|---|---|
| Application workflow | One application with its inputs, operating point and outcome definition |
| Operating point | The fixed settings under which an application is run and compared |
| Classical comparator | The classical method an outcome is compared with |
| Outcome | A measured result with its uncertainty and the comparison |
| Entropy-source report | The health and statistical test results of a random-number source |

**Static imports:** only SCPN QC Sim and SCPN QC HAL, for simulation and execution. A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

**Records read without importing their code:**

| Source | Records consumed |
|---|---|
| SCPN Quantum Control releases | existing application results at a pinned release, by digest, for parity checks |

**Downstream:** application pilots and SCPN QC Bench read its outcomes by digest; nothing in the group imports it.

**Explicit non-claims and operating boundaries:**

- No advantage over a classical method is claimed without the comparator at the same operating point.
- A missing model or profile yields an unavailable result, never an advantage claim.
- Cryptographic and random-number outputs are not certified by this repository.
- Source moves here from SCPN Quantum Control only through a reviewed, history-preserving extraction with a written rollback plan.

## Current tooling

Repository controls inspect:

- metadata and source attribution;
- workflows and dependency alignment;
- native documentation and repository inventory;
- preflight orchestration.

Metadata declares architecture-only maturity with empty implemented domain capability and claim inventories.

- Use the exact environment in [Contributing](CONTRIBUTING.md).
- Full CI and preflight belong in CI or in an explicitly admitted pre-push environment.
- See [Validation](VALIDATION.md) for the maintained validation scope.

## Intended evidence

Every application outcome will be compared with its classical reference at the same fixed operating point, with both uncertainties reported, and every entropy source will carry its raw-source test results.

None of the planned record schemas is registered or qualified by this foundation.

## Documentation and support

Read [Architecture](ARCHITECTURE.md), [support](SUPPORT.md), [security reporting](SECURITY.md) and [citation metadata](CITATION.cff).

Every release's source archive is deposited on Zenodo under the concept DOI [10.5281/zenodo.25049870](https://doi.org/10.5281/zenodo.25049870), which resolves to the newest version.

**Not claimed:**

- a hosted service or a released package;
- a public CI status;
- an application outcome, a comparison or an entropy-source report.

## Licence

Source is licensed under [AGPL-3.0-or-later](LICENSE). A commercial licence is available through the contact in [NOTICE](NOTICE.md).

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/brand/anulum_aaa_transparent.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-12-02. Requests for permission: contact the
rightsholder through the contact listed in this repository.
