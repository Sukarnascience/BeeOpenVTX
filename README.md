# BeeOpenVTX

**An open-source FPGA digital video transmitter (VTX) and ground station for FPV.**

![Status](https://img.shields.io/badge/status-design%20stage-orange)
![Hardware](https://img.shields.io/badge/hardware-CERN--OHL--S--2.0-blue)
![Gateware and firmware](https://img.shields.io/badge/gateware%20%2F%20firmware-Apache--2.0-green)
![Docs](https://img.shields.io/badge/docs-CC--BY--4.0-lightgrey)

BeeOpenVTX takes camera video into an FPGA on the aircraft, sends it over a digital radio link, and displays it from a second FPGA on the ground. An ESP microcontroller at each end handles configuration and control. Both ends have hooks for SD card recording.

The aim is to publish the schematics, PCB layouts, gateware and firmware for the whole video path, and to state clearly where closed silicon remains.

> **Status: design stage.** Nothing here is ready to build or fly yet. The RF/baseband link and video codec have not been selected.

**Anyone can use, fork and build on BeeOpenVTX, [with credit](#credit).** V0/V1 is a Master's project, so changes to it are accepted only from the author, BITS Pilani and Tonbo Imaging. From V2 onwards, the project is community-driven and open to contributions from everyone.

## Contents

- [Why this project exists](#why-this-project-exists)
- [Architecture](#architecture)
- [Variants](#variants)
- [V0/V1 scope](#v0v1-scope)
- [Open design decisions](#open-design-decisions)
- [Repository layout](#repository-layout)
- [Roadmap](#roadmap)
- [Testing and benchmarks](#testing-and-benchmarks)
- [RF compliance and safety](#rf-compliance-and-safety)
- [Contributing](#contributing)
- [Credit](#credit)
- [Licensing](#licensing)
- [Disclaimer](#disclaimer)
- [Related projects](#related-projects)
- [Acknowledgements and academic attribution](#acknowledgements-and-academic-attribution)

## Why this project exists

Most of the FPV stack already has strong open-source options. Digital video that does not depend on Wi-Fi chipsets is the main gap.

| Layer | Open-source state | Examples |
|---|---|---|
| Flight-control firmware | Mature | Betaflight, INAV, ArduPilot, PX4 |
| ESC firmware | Mature | AM32, Bluejay |
| Frames | Mature | TBS Source One, OpenFrame |
| Control links | Mature | ExpressLRS |
| Analog VTX | Mature firmware, early-stage hardware | OpenVTx, OpenDrone-hw/OpenVTX |
| Wi-Fi-based digital video | Open software on commodity camera SoCs and 802.11 radios | OpenIPC/WFB-NG, APFPV, OpenHD, RubyFPV, DroneBridge |
| **Non-Wi-Fi digital video** | **Partly open firmware on proprietary silicon** | HDZero, fpvOS, Open8030, ar_libre |

HDZero publishes its VTX firmware and goggle software, but the Divimath DM5680, DM6300 and DM6302 chips are proprietary. The Artosyn AR803X has a growing set of open firmware projects, also on proprietary silicon.

BeeOpenVTX explores an FPGA-based route, where the video pipeline can be read, simulated and modified.

## Architecture

```mermaid
flowchart LR
    subgraph AIR["Air unit"]
        CAM["Video input<br/>MIPI CSI-2 or HDMI"] --> AFPGA["FPGA<br/>capture, encode, packetise"]
        AESP["ESP companion"] <--> AFPGA
        AFPGA -.-> ASD[("SD recording")]
    end

    AFPGA --> ATX["RF / baseband<br/>TBD"]
    ATX -. "radio link" .-> GRX["RF / baseband<br/>TBD"]

    subgraph GND["Ground station"]
        GFPGA["FPGA<br/>recover, decode, display timing"] --> OUT["Video output<br/>MIPI DSI, HDMI or UVC"]
        GESP["ESP companion"] <--> GFPGA
        GFPGA -.-> GSD[("SD recording")]
    end

    GRX --> GFPGA
```

| Block | Planned role |
|---|---|
| **FPGA** | All real-time video work: capture, buffering, compression, packetisation, error handling and display timing |
| **ESP companion** | Camera and display setup, link settings, status, telemetry and recording control |
| **RF/baseband** | Carries the video link. Kept behind a defined interface so options can be swapped |
| **SD recording** | The air side stores video before the radio link. The ground side stores what was received |

The ESP's built-in Wi-Fi and Bluetooth radio is **not** part of the video link.

## Variants

| Variant | Air input | Radio link | Ground output | Track |
|---|---|---|---|---|
| **V0/V1** | MIPI CSI-2 | RF/baseband (TBD) | MIPI DSI | **Master's project** |
| **V2** | MIPI CSI-2 | RF/baseband (TBD) | HDMI | Community |
| **V3** | MIPI CSI-2 | RF/baseband (TBD) | UVC (USB video) | Community |
| **V4/V5** | HDMI | RF/baseband (TBD) | HDMI / UVC | Community |

Variants share common hardware blocks and gateware. Only the input, output and board-specific parts differ.

## V0/V1 scope

**In scope**

- MIPI CSI-2 camera capture on the air unit
- A digital video link between the air unit and ground station
- MIPI DSI display output on the ground station
- ESP companion control at both ends
- Defined SD recording hooks at both ends
- Simulation, bench validation and documented latency measurements

**Out of scope**

- HDMI and UVC interfaces (V2–V5)
- A full real-time H.265/HEVC encoder in FPGA fabric
- Custom silicon
- Certified or production-ready radio hardware

## Open design decisions

### 1. Video compression

Uncompressed camera video does not fit in a practical FPV radio channel. As a reference point, the Open8030 project reports 30–40 Mbps over a 40 MHz channel.

| Video mode | Raw active-pixel rate | Compression needed for 30 Mbps |
|---|---:|---:|
| 640×480, 60 fps, RAW8 | 147 Mbps | about 5:1 |
| 1280×720, 60 fps, RAW8 | 442 Mbps | about 15:1 |
| 1280×720, 60 fps, RAW10 | 553 Mbps | about 18:1 |
| 1920×1080, 60 fps, RAW12 | 1,493 Mbps | about 50:1 |

These figures exclude blanking, packet overhead and error correction.

| Candidate | Attraction | Main concern |
|---|---|---|
| H.265/HEVC | High compression, widely supported | Too heavy for full FPGA implementation in the Master's timeline |
| JPEG XS / VC-2 | Very low latency, suits FPGAs | JPEG XS tops out near 16:1. No established open RTL core was found for either |
| VDWT (integer wavelet) | Reduces detail instead of freezing | Beta software with author-published benchmarks. Needs an RTL port |
| SoftCast / hybrid digital-analog | Quality degrades smoothly with signal | Academic stage, not proven on 5.8 GHz FPV hardware |

### 2. RF and baseband

| Candidate | Notes |
|---|---|
| AD9361 / AD9364 | 70 MHz–6 GHz, up to 56 MHz bandwidth. High unit cost, no built-in digital pre-distortion |
| ADRV9002 | 30 MHz–6 GHz, 40 MHz per channel, with digital pre-distortion. High cost, up to about 2.85 W |
| LMS7002M | Lower cost and power. Stops at 3.8 GHz, so 5.8 GHz needs external frequency conversion |
| Commercial baseband (such as AR8030) | Practical size and cost, but the silicon stays closed |

An SDR-based air unit also needs an RF front end, filtering and thermal design, so size, weight and power are major selection criteria.

### 3. FPGA and video interfaces

- **MIPI CSI-2 / DSI:** High-speed D-PHY usually needs hard blocks or a bridge IC. ECP5 CSI-2 reception, for example, is limited to roughly 900 Mbps per lane without bridging.
- **HDMI:** Needs suitable high-speed I/O or a bridge IC, plus a review of licensing and trademark rules. This project will not bypass HDCP.
- **UVC:** Uncompressed 720p60 YUY2 needs about 885 Mbps, which is more than USB 2.0 can carry. V3 will need compressed video or USB 3.x.

## Repository layout

```text
BeeOpenVTX/
├── README.md
├── LICENSE.md
├── NOTICE                       # Credit notice to keep in copies
├── THIRD_PARTY_NOTICES.md
├── LICENSES/                    # Full licence texts
├── hardware/
│   ├── common/                  # Shared schematics and layout blocks
│   ├── libs/                    # Symbols, footprints and 3D models
│   └── variants/
│       ├── v0_v1_csi_dsi/       # Master's project hardware
│       ├── v2_csi_hdmi/
│       ├── v3_csi_uvc/
│       └── v4_v5_hdmi_bridge/
├── fpga/
│   ├── common/                  # Shared RTL
│   ├── sim/                     # Testbenches and models
│   └── variants/
│       ├── v0_v1/               # Master's project gateware
│       ├── v2/
│       ├── v3/
│       └── v4_v5/
├── esp_fw/                      # ESP companion firmware
├── docs/
│   ├── thesis/                  # Dissertation material (V0/V1 only)
│   ├── ip_and_compliance/       # IP provenance and RF compliance notes
│   └── benchmarks/              # Test methods and results
└── tools/                       # Build, test and analysis scripts
```

Folders will be added as work on each part begins. Build instructions will be added to each variant once its FPGA, toolchain and boards are selected.

## Roadmap

### Master's project: V0/V1

- [ ] Set resolution, frame rate, latency, range and power targets
- [ ] Select the FPGA, camera, display and ESP device
- [ ] Select the codec and RF/baseband approach
- [ ] Simulate the capture, transport and display pipeline
- [ ] Show CSI-2 input to DSI output on the bench
- [ ] Demonstrate the link over a wired or conducted path
- [ ] Add ESP control and SD recording hooks
- [ ] Run radiated tests, where legally permitted
- [ ] Publish design files and measurements
- [ ] Open the shared core to community contributions

### Community: V2 onwards

- [ ] **V2:** CSI-2 to HDMI
- [ ] **V3:** CSI-2 to UVC
- [ ] **V4/V5:** HDMI to HDMI / UVC
- [ ] **Codec research:** wavelet, mezzanine and hybrid digital-analog
- [ ] **RF research:** custom waveforms, antenna diversity and SDR ground stations

## Testing and benchmarks

Results will be stored in `docs/benchmarks/`. Each result should include:

- Hardware revision, gateware version and firmware version
- Resolution, frame rate, codec settings and bitrate
- Test setup, sample count and raw data
- Median and worst-case latency, not only the best result

Latency should be measured **glass to glass**, from light reaching the camera to light leaving the display. Simulated, conducted and over-the-air results must be labelled separately.

## RF compliance and safety

You are responsible for operating legally where you are. Rules on frequency, power, bandwidth, licensing and equipment approval vary by region and can change.

| Region | Starting point |
|---|---|
| India | WPC/DoT rules for the band used, Equipment Type Approval (ETA), and an experimental licence for R&D testing where required |
| United States | FCC Part 15 certification, or Part 97 for licensed amateur operators |
| Europe | ETSI EN 300 440 and national rules |

**Power limits:** BeeOpenVTX is designed to stay within the legal limits of the selected region. This project does not provide, document or accept changes that unlock higher transmit power.

**Testing:** a lab or shielded room does not remove the need for a licence. Before any radiated test:

1. Test through cables and suitable attenuators, or into a dummy load, at the lowest useful power.
2. Check output power, occupied bandwidth, harmonics and spurious emissions.
3. Confirm that the frequency, power and equipment are permitted at your location, and get any licence needed.
4. Never power an RF amplifier without an antenna or matched load.

Publishing a design here does not mean it is certified or approved for use.

## Contributing

Anyone can use and fork every version. Who can change this repository depends on the part:

| Part | Changes accepted from |
|---|---|
| V0/V1 | The author, BITS Pilani and Tonbo Imaging |
| Shared core | The same group until V0/V1 is complete, then everyone |
| V2 onwards | Everyone |

Anyone can report a bug or suggest an idea for any version by opening an issue.

To send a change:

1. Fork the repository and make your change in your fork.
2. Open an issue first if the change is large.
3. Send a pull request focused on one variant or shared block.
4. Include a testbench or test evidence for RTL and hardware changes.
5. Add the file notice shown in [LICENSE.md](LICENSE.md#file-notices) to each new source file.
6. Record third-party material in `THIRD_PARTY_NOTICES.md`.

The maintainer reviews and approves every change.

**Keep IP provenance clean.** Do not submit leaked vendor files, confidential information, extracted firmware or vendor IP that cannot be redistributed. Do not copy GPL or AGPL code into Apache-2.0 files.

## Credit

If you share, publish or sell anything based on BeeOpenVTX, **you must keep the original notices and state what you changed**. Please use this credit:

> Based on BeeOpenVTX by Sukarna Jana (BeeBotix) and contributors.
> Original source: https://github.com/Sukarnascience/BeeOpenVTX
> Changes made: [describe your changes, or "none"]

If you distribute modified hardware, or products made from it, you must also share your complete hardware source under the same licence. See [LICENSE.md](LICENSE.md#credit-is-required) for details.

## Licensing

The same licences apply to everyone and to every version.

| Material | Licence |
|---|---|
| Hardware designs | [CERN-OHL-S-2.0](LICENSES/CERN-OHL-S-2.0.txt) |
| FPGA gateware, ESP firmware and tools | [Apache-2.0](LICENSES/Apache-2.0.txt) |
| Documentation and figures | [CC-BY-4.0](LICENSES/CC-BY-4.0.txt) |
| Written dissertation | See [docs/thesis/LICENSE.md](docs/thesis/LICENSE.md) |
| Third-party material | Its original licence, listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) |

See [LICENSE.md](LICENSE.md) for the full terms.

## Disclaimer

This project is provided **"AS IS", without warranty of any kind**, to the extent permitted by law. It is experimental and must not be relied on for safety-critical use.

Anyone who builds, modifies, sells or operates a design from this repository is responsible for electrical safety, RF compliance, aviation rules, export rules and third-party rights. An open-source licence does not make unlawful use lawful, and it does not guarantee protection from legal claims.

Product names and trademarks belong to their owners. Their mention does not imply endorsement.

## Related projects

- [OpenDrone-hw/OpenVTX](https://github.com/OpenDrone-hw/OpenVTX): open analog VTX hardware
- [OpenVTx](https://github.com/OpenVTx/OpenVTx): open analog VTX firmware
- [HDZero VTX](https://github.com/hd-zero/hdzero-vtx) and [HDZero Goggle](https://github.com/hd-zero/hdzero-goggle): open firmware and software on proprietary chips
- [fpvOS](https://github.com/gehee/fpvOS) and [ar_libre](https://github.com/gehee/ar_libre): open software for Artosyn-based systems
- [OpenHD](https://openhdfpv.org/): open digital video using Wi-Fi radios
- [ExpressLRS](https://www.expresslrs.org/): open radio control link
- [VDWT](https://github.com/niko3x/vdwt): integer wavelet video codec

These projects are listed for reference. BeeOpenVTX is not affiliated with them.

## Acknowledgements and academic attribution

Created and maintained by **Sukarna Jana** (BeeBotix).

**Tonbo Imaging** supports V0/V1 by helping to provide parts and components.

V0/V1 is being developed as a Master's project / dissertation at **BITS Pilani, Work Integrated Learning Programmes (WILP)**. V2 onwards is a community project and is not part of the dissertation.
