# Licensing

Copyright © 2026 Sukarna Jana (BeeBotix) and BeeOpenVTX contributors, except where ownership is stated otherwise.

Original source: https://github.com/Sukarnascience/BeeOpenVTX

BeeOpenVTX is open source. Anyone may use, fork, modify and sell work based on it, **but you must give credit and follow the licences below.** The same licences apply to everyone and to every version, V0/V1 included.

## Credit is required

If you share, publish or sell BeeOpenVTX, or anything based on it, the licences require you to:

1. **Keep the original notices**, including the copyright, licence and source link.
2. **Say that you changed it**, if you did.
3. **Include or link to the licence**, as that licence requires.
4. **Share your hardware source** under the same licence, if you distribute modified hardware or products made from it.

Please use this credit:

> Based on BeeOpenVTX by Sukarna Jana (BeeBotix) and contributors.
> Original source: https://github.com/Sukarnascience/BeeOpenVTX
> Changes made: [describe your changes, or "none"]

Good places for it are your README, product documentation, "About" screen and, for hardware, the PCB silkscreen or case.

**Removing the notices or presenting this work as entirely your own breaks the licence**, and you may lose the right to use it.

## Which licence applies

| Path | Material | Licence (SPDX identifier) |
|---|---|---|
| `hardware/` | Schematics, PCB layouts, BOMs, fabrication and mechanical files | `CERN-OHL-S-2.0` |
| `fpga/` | RTL, constraints, testbenches and simulation models | `Apache-2.0` |
| `esp_fw/` | ESP companion firmware | `Apache-2.0` |
| `tools/` | Build, test and analysis scripts | `Apache-2.0` |
| `docs/`, except `docs/thesis/` | Documentation, figures and benchmark data | `CC-BY-4.0` |
| Root `.md` files | Project documentation | `CC-BY-4.0` |
| `docs/thesis/` | Written dissertation | See [docs/thesis/LICENSE.md](docs/thesis/LICENSE.md) |

A licence notice inside a file, or in its accompanying `.license` file, takes priority over this table.

## What each licence requires

| Licence | You may | You must |
|---|---|---|
| **CERN-OHL-S-2.0** (hardware) | Use, modify, make and sell | Keep the notices and source link, record your changes, and share the complete source of modified designs and products made from them |
| **Apache-2.0** (gateware, firmware and tools) | Use, modify and sell, including in closed products | Include the licence and the `NOTICE` file, keep the notices, and state which files you changed |
| **CC-BY-4.0** (documentation) | Share and adapt, including commercially | Give credit, link to the licence and indicate changes |

This is a summary. The full texts in `LICENSES/` take precedence, and nothing in this file adds conditions to them.

## Who can contribute

This section covers changes to this repository only. It does not limit anyone's right to use, fork or modify the project.

| Part | Changes accepted from |
|---|---|
| V0/V1 | The author, BITS Pilani and Tonbo Imaging |
| Shared core, until V0/V1 is complete | The author, BITS Pilani and Tonbo Imaging |
| Shared core, after V0/V1 is complete | Everyone |
| V2 onwards | Everyone |

All changes are made through pull requests and need the maintainer's approval.

The shared core is `hardware/common/`, `hardware/libs/`, `fpga/common/`, `fpga/sim/`, `esp_fw/` and `tools/`.

Unless you clearly state otherwise, any contribution you submit is provided under the licence that applies to that part of the repository. By contributing, you confirm that you have the right to submit it.

## Support does not transfer ownership

Providing parts, funding, supervision or advice does not by itself transfer ownership of this project, except where the law, an applicable policy or a written agreement says otherwise.

## Third-party material

Third-party material keeps its original licence and is listed in `THIRD_PARTY_NOTICES.md`. FPGA vendor IP and tools are subject to the vendor's own terms, so check those before distributing a bitstream.

## File notices

Every source file should carry one of these notices. Do not remove them from copies or modified versions.

**RTL and C/C++**

```text
// SPDX-FileCopyrightText: 2026 Sukarna Jana (BeeBotix) and BeeOpenVTX contributors
// SPDX-License-Identifier: Apache-2.0
// Original source: https://github.com/Sukarnascience/BeeOpenVTX
```

**Python and shell scripts**

```text
# SPDX-FileCopyrightText: 2026 Sukarna Jana (BeeBotix) and BeeOpenVTX contributors
# SPDX-License-Identifier: Apache-2.0
# Original source: https://github.com/Sukarnascience/BeeOpenVTX
```

**Hardware** (schematic title block and, where space allows, PCB silkscreen)

```text
Copyright 2026 Sukarna Jana (BeeBotix) and BeeOpenVTX contributors
Licensed under CERN-OHL-S-2.0
Source: https://github.com/Sukarnascience/BeeOpenVTX
```

For files that cannot hold comments, add a text file with the same name plus `.license`.

## Names and trademarks

These licences do not allow use of the BeeOpenVTX, BeeBotix, BITS Pilani or Tonbo Imaging names or logos in a way that suggests endorsement. Using the names to give credit is allowed. All names and trademarks belong to their owners.

## No warranty

All material is provided **"AS IS", without warranty of any kind**, and liability is limited as set out in the applicable licence and to the extent permitted by law.

These licences do not provide radio certification, spectrum authorisation, aviation approval, export clearance or permission to use third-party patents. Anyone who builds, sells or operates a design is responsible for meeting the laws that apply to them.
