# Licensing

Copyright © 2026 Sukarna Jana (BeeBotix) and BeeOpenVTX contributors

Source repository: https://github.com/Sukarnascience/BeeOpenVTX

BeeOpenVTX uses different licences for different kinds of material. The full licence texts are in the `LICENSES/` folder.

## Which licence applies

| Path | Material | Licence (SPDX identifier) |
|---|---|---|
| `hardware/` | Schematics, PCB layouts, BOMs, fabrication and mechanical files | `CERN-OHL-S-2.0` |
| `fpga/` | RTL, constraints, testbenches and simulation models | `Apache-2.0` |
| `esp_fw/` | ESP companion firmware | `Apache-2.0` |
| `tools/` | Build, test and analysis scripts | `Apache-2.0` |
| `docs/`, except `docs/thesis/` | Documentation, figures and benchmark data | `CC-BY-4.0` |
| Root `.md` files | Project documentation | `CC-BY-4.0` |
| `docs/thesis/` | Dissertation material | As marked in each file |

If more than one licence could apply, use this order:

1. The licence stated in the file itself or in its accompanying `.license` file
2. The licence stated in the nearest parent folder
3. The table above

Files in `docs/thesis/` that carry no licence notice are **not** covered by an open licence. University copyright terms may apply to them.

## What each licence means

These summaries are for convenience only. The full licence texts take precedence.

### Hardware: CERN-OHL-S-2.0

You may use, study, modify, make and sell hardware based on these designs. If you distribute modified designs, or products made from them, you must make the complete source available under the same licence and keep the existing notices.

Source location: https://github.com/Sukarnascience/BeeOpenVTX

### Gateware, firmware and tools: Apache-2.0

You may use, modify and distribute the code, including in closed-source products. You must include the licence, keep the existing notices and state which files you changed. Contributors grant a patent licence, which ends for anyone who brings a patent claim alleging that the work infringes.

### Documentation: CC-BY-4.0

You may share and adapt the documentation, including commercially, if you give credit, link to the licence and indicate any changes.

Suggested credit:

> "BeeOpenVTX" by Sukarna Jana (BeeBotix) and contributors, licensed under CC BY 4.0. https://github.com/Sukarnascience/BeeOpenVTX

## Third-party material

Third-party components, libraries, footprints, IP cores and code keep their original licences. They are listed in `THIRD_PARTY_NOTICES.md` and are not relicensed by this project.

FPGA vendor IP and tools are subject to the vendor's own terms. A generated bitstream may contain vendor IP, so check those terms before distributing one.

## File notices

Add the matching notice to each new source file.

**RTL and C/C++**

```text
// SPDX-FileCopyrightText: 2026 Sukarna Jana (BeeBotix) and BeeOpenVTX contributors
// SPDX-License-Identifier: Apache-2.0
```

**Python and shell scripts**

```text
# SPDX-FileCopyrightText: 2026 Sukarna Jana (BeeBotix) and BeeOpenVTX contributors
# SPDX-License-Identifier: Apache-2.0
```

**Hardware** (place in the schematic title block and, where space allows, on the PCB silkscreen)

```text
Copyright 2026 Sukarna Jana (BeeBotix) and BeeOpenVTX contributors
Licensed under CERN-OHL-S-2.0
Source: https://github.com/Sukarnascience/BeeOpenVTX
```

For files that cannot hold comments, add a text file with the same name plus `.license`, such as `board.step.license`.

## Contributions

Unless you clearly state otherwise, any contribution you submit is provided under the licence that applies to that part of the repository. By contributing, you confirm that you have the right to submit the work under that licence.

## Trademarks

These licences do not grant rights to use the BeeOpenVTX or BeeBotix names or logos in a way that suggests endorsement. You may use the names to describe the origin of the work accurately. Other product names and trademarks belong to their owners.

## No warranty

All material is provided **"AS IS", without warranty of any kind**, and liability is limited as set out in the applicable licence and to the extent permitted by law.

## Legal and regulatory notice

This section is information, not an additional licence condition.

These licences cover copyright and, where stated, related rights such as patents. They do not provide radio certification, spectrum authorisation, aviation approval, export clearance or permission to use third-party patents. Anyone who builds, sells or operates a design from this repository is responsible for meeting the laws that apply to them.
