<div align="center">

# DIY Dual 25-100 Harmonic Equatorial Mount

An open-source harmonic equatorial mount built for amateur astrophotographers, powered by a custom MaxESP3 controller board and customized OnStep 4.24 firmware—balancing portability, payload capacity, and build cost.

<p>
  <a href="./README.md"><img src="https://img.shields.io/badge/简体中文-555555?style=flat-square&logo=googletranslate&logoColor=white" alt="简体中文"></a>
  <a href="./README_EN.md"><img src="https://img.shields.io/badge/English-4285F4?style=flat-square&logo=googletranslate&logoColor=white" alt="English"></a>
  <a href="./LICENSE-GPL"><img src="https://img.shields.io/badge/Software-GPL--3.0-blue?style=flat-square" alt="GPL-3.0"></a>
  <a href="./LICENSE-CERN"><img src="https://img.shields.io/badge/Hardware-CERN--OHL--S%20v2-green?style=flat-square" alt="CERN-OHL-S v2"></a>
</p>

<img src="./images/3D-Views/3.jpg" alt="Finished DIY harmonic equatorial mount" width="760">

</div>

---

## Contents

- [Background and Current Status](#background-and-current-status)
- [Key Specifications](#key-specifications)
- [Appearance and Structure](#appearance-and-structure)
- [Field Imaging and Guiding Tests](#field-imaging-and-guiding-tests)
- [License and Non-Commercial Notice](#license-and-non-commercial-notice)
- [Repository Layout and BOM](#repository-layout-and-bom)
- [Electronics and Control System](#electronics-and-control-system)
- [Firmware Highlights and Flashing Guide](#firmware-highlights-and-flashing-guide)
- [Mechanical Structure and Assembly](#mechanical-structure-and-assembly)

---

## Background and Current Status

This project started with a very simple frustration: hauling a heavy EQ3D equatorial mount out to dark skies was exhausting, and I wanted a much lighter harmonic mount. After comparing commercial harmonic mounts, I found that retail units with comparable specs were pricey and left little room for customization. So I designed the mechanical structure, laid out a dedicated control board, adapted the firmware, and put together this open-source build for fellow DIY makers.

The design targets three common headaches in amateur deep-sky imaging: the high price of commercial harmonic mounts, closed hardware and software ecosystems that are hard to modify, and the lack of clutch-free safety protections in many generic DIY firmware setups.

What sets this build apart:

- Reasonable build cost: estimated total build cost is around 2,900 RMB (including the latitude base), with custom CNC-machined aluminum parts under 1,800 RMB.
- Compact and portable: the mount head weighs about 7.5 kg on its own, or about 9.5 kg with the dovetail saddle and latitude base installed.
- Maker-friendly documentation: CAD models, BOM spreadsheets, PCB Gerbers, photo-illustrated assembly steps, and pre-tuned firmware are all included so you can replicate the build with basic workshop tools and standard outsourced fabrication.
- Field-verified performance: power-on, basic GoTo, closed-loop PHD2 guiding, and real deep-sky imaging have been verified under an actual imaging payload of roughly 13 kg. During stable guiding intervals, total RMS typically stays between 0.4″ and 0.6″ (actual numbers will naturally vary with assembly precision, balance, and sky conditions).

---

## Key Specifications

| Item | Specification |
| :--- | :--- |
| Mount Type | German Equatorial Mount (GEM) |
| Drivetrain | NEMA 17 stepper motors (1.8°/step) + 2GT timing belt (20T/80T, 4:1) + 25-100 harmonic drive (100:1), 400:1 total reduction |
| Harmonic Drive Model | Leaderdrive LHS-25-100-C-III (compatible with other 25-100 reducers sharing the same mounting pattern) |
| Payload Capacity | Designed for up to 30 kg with counterweights and 20–25 kg without counterweights; verified in field imaging at roughly 13 kg |
| Control System | Customized OnStep 4.24 firmware on a MaxESP3-based board (not compatible with OnStepX) |
| MCU and Wireless | ESP32-WROOM-32E (16 MB flash) + ESP-07S running SmartWebServer, with an onboard DS3231SN RTC |
| Connectivity | USB-B, Wi-Fi, Bluetooth, and ST4 (RJ12); compatible with ASCOM, INDI, N.I.N.A., Stellarium, SkySafari, and other LX200 clients |
| Hardware Safety and Drivers | RA electromagnetic power-off brake; RA/Dec optical home and limit sensors; jumper-selectable TMC5160 (SPI) or TMC2209 (STEP/DIR) drivers; 12 V / 24 V input |
| Estimated Cost | Approx. 2,900 RMB (including latitude base) |
| Estimated Weight | Approx. 7.5 kg (head only) / 9.5 kg (with dovetail saddle and latitude base) |
| Measured Guiding | Typically 0.4″–0.6″ total RMS during stable PHD2 guiding at approx. 13 kg payload |

---

## Appearance and Structure

The mechanical core uses two secondhand industrial Leaderdrive 25-100 harmonic reducers paired with a CNC-machined aluminum housing, an adjustable latitude base, and PETG-GF/CF 3D-printed protective covers—keeping the assembly rigid, clean, and compact.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./images/3D-Views/1.png" alt="SolidWorks 3D assembly model" width="100%">
      <br><sub>Full 3D CAD assembly showing the internal stepper motor and controller layout</sub>
    </td>
    <td align="center" width="50%">
      <img src="./images/3D-Views/4.jpg" alt="DEC flange and latitude base front view" width="100%">
      <br><sub>DEC output flange, reducer housings, and latitude adjustment mechanism</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./images/3D-Views/5.JPG" alt="Powered-on mount and side interface panel" width="100%">
      <br><sub>Powered-on status and side interface panel (power switch, USB-B, ST4, DC input, and LEDs)</sub>
    </td>
    <td align="center" width="50%">
      <img src="./images/3D-Views/2.jpg" alt="Internal electronics bay and stepper motor layout" width="100%">
      <br><sub>Internal electronics bay with custom PCB, stepper motor, belt drive, and optical sensors</sub>
    </td>
  </tr>
</table>

---

## Field Imaging and Guiding Tests

### Deep-Sky Test Image

Below is a field image of Herschel 36 (the bright core region of the Lagoon Nebula) captured under an actual imaging payload of roughly 13 kg:

<div align="center">
  <img src="./images/Test/Herschel-36.jpg" alt="Herschel 36 field test image" width="760">
</div>

| Imaging Item | Setup and Conditions |
| :--- | :--- |
| Main Telescope | Modified Sky-Watcher 150/750 Newtonian reflector with MPCC coma corrector |
| Main Camera | Nikon D7000 |
| Guide Camera | ZWO ASI662MC |
| Actual Imaging Payload | Approx. 13 kg |
| Weather Conditions | Light breeze |

### Validation Checklist

- [x] Controller power-up and basic USB/wireless communication
- [x] OnStep ASCOM driver connection
- [x] Basic GoTo slewing and sidereal tracking
- [x] PHD2 calibration and closed-loop guiding
- [x] Dithering and settling cycles
- [x] Continuous guiding log of approx. 52 min 45 s
- [x] Field imaging of Herschel 36 at approx. 13 kg payload
- [x] Multi-night repeat tests across varying payloads and balance points
- [x] Comparison between counterweighted and counterweight-free setups
- [ ] Long-duration unguided intrinsic periodic-error test (guiding and dithering disabled)
- [ ] Long-term imaging validation across additional focal lengths, exposure times, and conditions

### PHD2 Guiding Details

| Test Parameter | Configuration |
| :--- | :--- |
| Guiding Software | PHD2 Guiding 2.6.13 |
| Mount Connection | OnStep ASCOM |
| Guide Camera and Pixel Size | ZWO ASI662MC (2.9 μm pixels) |
| Guide Focal Length and Scale | 200 mm focal length, approx. 2.99″/px |
| Guide Exposure | 0.2 s |
| Payload and Environment | Approx. 13 kg, light breeze |
| Full Log Duration | 52 min 45 s |

| Interval | RA RMS | Dec RMS | Total RMS | Notes |
| :--- | ---: | ---: | ---: | :--- |
| Stable guiding interval | 0.43″ | 0.50″ | 0.66″ | PHD2 live statistics screenshot |
| Full 52 min 45 s log | 0.45″ | 0.82″ | 0.94″ | Includes dithering, settling, and a few outlier spikes |

Key takeaways from the guiding data:

- Balanced two-axis performance during steady tracking: in the representative stable window, RA RMS was 0.43″ and Dec RMS was 0.50″, giving a total RMS of 0.66″ (about 0.22 px at 2.99″/px—roughly 0.14 px in RA and 0.17 px in Dec) with no sign of sustained single-axis oscillation. In routine stable segments, total RMS generally sits between 0.4″ and 0.6″.
- Higher full-log RMS was driven by transient Dec events: across the full 52 min 45 s log, RA RMS remained steady at 0.45″ while Dec RMS rose to 0.82″. That increase reflects dithering, settling, light wind gusts, and occasional spikes rather than continuous 0.82″ Dec error during steady tracking.
- Solid behavior under a 13 kg imaging rig: with the modified 150/750 Newtonian, DSLR, MPCC, and guiding setup onboard, guiding showed neither divergence nor persistent mechanical resonance, confirming that structural rigidity, belt/harmonic transmission, and control responsiveness hold up well in real imaging.
- Context around 0.2 s exposures: short guide exposures react quickly to rapid harmonic errors, but they also pick up seeing and brief wind gusts more readily. Treat 0.4″–0.6″ as an honest field result for this specific rig and night rather than a guaranteed constant for every setup.
- Interpreting the frequency-domain plot: the highlighted low-frequency component has a period around 2206.6 s and a displayed amplitude near 0.1″. Because it comes from a closed-loop guiding log containing drift, dithering, and settling, it is only useful for inspecting frequency content and should not be treated as the harmonic reducer's intrinsic periodic error.

<details>
<summary>View PHD2 guiding screenshots and frequency-domain analysis</summary>

<br>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./images/Test/2026-07-03%20002555.png" alt="PHD2 stable guiding screenshot" width="100%">
      <br><sub>PHD2 live statistics during stable guiding (RA 0.43″ / Dec 0.50″ / Total 0.66″)</sub>
    </td>
    <td align="center" width="50%">
      <img src="./images/Test/2026-07-03%20133401.png" alt="PHD2 full 52 min 45 s log" width="100%">
      <br><sub>Full 52 min 45 s guiding log including dithering and settling</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./images/Test/2026-07-03%20153632.png" alt="Drift-corrected curve with RA corrections removed" width="100%">
      <br><sub>RA corrections removed (still includes low-frequency drift, dithering, and settling)</sub>
    </td>
    <td align="center" width="50%">
      <img src="./images/Test/2026-07-03%20153353.png" alt="PHD2 frequency analysis plot" width="100%">
      <br><sub>Frequency-domain inspection (not a substitute for an unguided PE test)</sub>
    </td>
  </tr>
</table>

</details>

---

## License and Non-Commercial Notice

This repository uses dual open-source licensing tailored separately to software and hardware:

- Software (firmware source code and configuration files): licensed under the [GNU General Public License v3.0 (GPL-3.0)](./LICENSE-GPL). See `LICENSE-GPL` for details.
- Hardware (PCB designs, schematics, and 3D CAD models): licensed under the [CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S v2)](./LICENSE-CERN). See `LICENSE-CERN` for details.

Fellow hobbyists are welcome to build, modify, and share improvements—just credit the original author and repository in the spirit of open source. Please do not use these designs for commercial manufacturing or resale without explicit permission.

### A Straightforward Word to Anyone Planning a "Budget Commercial Clone"

In the spirit of open-source hardware, I am always glad to see enthusiasts replicate this mount, trade ideas, and build one for themselves. That said, if your plan is to mass-produce a cheap clone to sell while treating the author as a free engineering consultant, please keep a few things in mind:

- This repository is not a free factory-training program. Open source shares the design files, not complimentary production-line support. If basic mechanical concepts—like locating a bearing, understanding an arc slot, or importing STEP files into SolidWorks—are still unfamiliar, please build those fundamentals first. I am not responsible for walking a commercial workshop through assembly, redesigns, or worker training.
- If you modify the CAD and break it, you own the debug. Scaling parts arbitrarily or altering reducer bolt patterns and then complaining that the latitude adjustment no longer fits is on you, not the original design.
- If the design feels too expensive or complex, simply skip it. Picking up an open-source layout for a commercial venture and then complaining to the author that it adds a couple hundred yuan to your bill of materials misses the point entirely.
- A friendly heads-up on commercial risk. Slapping a cosmetic tweak on someone else's open-source mechanical structure for mass resale goes against the intent of this project and invites IP and support headaches. If you want to sell a product, take full ownership of your engineering, IP clearance, quality control, customer support, and business operations—leave the author out of it.

Everyone is busy, so let's keep DIY fun. Best of luck with your "affordable commercial mount," Peace & Love.

If you are curious what prompted this note, you can read the original chat screenshots here (in Chinese): [Chat History Archive](./images/Chat%20history/readme.md).

---

## Repository Layout and BOM

### Directory Overview

| Path | Description |
| :--- | :--- |
| [`BOM/`](./BOM/) | Mechanical hardware BOM ([`MechanicalBOM.xlsx`](./BOM/MechanicalBOM.xlsx)) and PCB component BOMs ([`BOM_PCB_2026-06-03.xlsx`](./BOM/BOM_PCB_2026-06-03.xlsx), [`BOM_PCB_2026-06-03.html`](./BOM/BOM_PCB_2026-06-03.html)) |
| [`hardware/PCB/`](./hardware/PCB/) | Controller board 3D STEP model (`OnStep.step`) and two production Gerber archives |
| [`hardware/STEP/`](./hardware/STEP/) | Neutral STEP files for every mechanical part and the full assembly |
| [`hardware/SW2024/`](./hardware/SW2024/) | Native SolidWorks 2024 part and assembly project files |
| [`hardware/Assembly_EN.md`](./hardware/Assembly_EN.md) | Step-by-step mechanical and electrical assembly guide with photos (Chinese version: [`Assembly.md`](./hardware/Assembly.md)) |
| [`software/OnStep4.24-Modified/`](./software/OnStep4.24-Modified/) | Customized OnStep 4.24 controller firmware tailored for this harmonic mount |
| [`software/SmartWebServer/`](./software/SmartWebServer/) | Pre-configured SmartWebServer Wi-Fi web UI firmware for the ESP-07S module |
| [`software/Config-5160.h`](./software/Config-5160.h) / [`Config-2209.h`](./software/Config-2209.h) | Ready-to-use `Config.h` templates for TMC5160 (SPI) and TMC2209 (STEP/DIR) drivers |
| [`software/README.md`](./software/README.md) | Detailed breakdown of all 20 source-level firmware modifications over stock OnStep 4.24 (in Chinese, with code comparisons) |
| [`software/Firmware_Setup_EN.md`](./software/Firmware_Setup_EN.md) | Arduino IDE build settings, step calculations, and ESP32 passthrough flashing guide for ESP-07S (Chinese version: [`Firmware_Setup.md`](./software/Firmware_Setup.md)) |

### Bill of Materials and Cost Estimate

All mechanical parts, fasteners, motors, reducers, and electronic components are documented in [`BOM/`](./BOM/):

- Mechanical BOM: [`MechanicalBOM.xlsx`](./BOM/MechanicalBOM.xlsx)
- Electronics BOM: [`BOM_PCB_2026-06-03.xlsx`](./BOM/BOM_PCB_2026-06-03.xlsx) and interactive HTML view [`BOM_PCB_2026-06-03.html`](./BOM/BOM_PCB_2026-06-03.html)

Estimated total cost is roughly 2,900 RMB (including the latitude base), with CNC-machined aluminum parts under 1,800 RMB. The mount body relies heavily on custom-machined components and two size 25-100 harmonic drives, while the base plate can be adapted to common astronomy tripods. Actual prices will vary with secondhand reducer availability, motor suppliers, CNC batch quantities, and region.

---

## Electronics and Control System

The electronics are built around a compact custom PCB based on the MaxESP3 architecture:

- Main controller and connectivity: an ESP32-WROOM-32E (16 MB flash) runs the core firmware, paired with an ESP-07S Wi-Fi module for SmartWebServer, onboard ESP32 Bluetooth, and a CP2102GMR USB-B serial bridge—working seamlessly with N.I.N.A., ASCOM, INDI, and mobile planetarium apps.
- Timekeeping and power: an onboard DS3231SN real-time clock (backed by a CR1220 coin cell) provides time and PPS sync. The board accepts 12 V or 24 V main power and uses a TPS5450 buck converter plus AMS1117 linear regulators for clean logic rails.
- Dedicated safety I/O: includes connectors for the RA power-off brake (`BRAKE`), dual-axis optical home sensors (`HOME-RA`, `HOME-DEC`), dual-axis optical limit sensors (`LIMIT-RA`, `LIMIT-DEC`), an ST4 guide/hand-controller port, and a dedicated home-button header.
- Dual driver mode support: physical jumpers on the PCB let you switch between SPI mode and traditional STEP/DIR mode (reflashing the matching firmware is required after switching):
  - TMC5160 SPI mode (recommended): close the `SPI` jumpers and select `TMC5160_QUIET` in `Config.h` (see [`Config-5160.h`](./software/Config-5160.h)). No manual VREF tuning is needed—firmware sets run/hold currents and microstepping directly (64 microsteps tracking / 32 microsteps GoTo by default) and automatically switches between quiet StealthChop tracking and high-torque SpreadCycle slewing.
  - TMC2209 standalone mode (backward compatible): open the `SPI` jumpers and select `TMC2209` in `Config.h` (see [`Config-2209.h`](./software/Config-2209.h)). Motor current must be tuned manually via the driver VREF potentiometer. The customized firmware synchronizes microstep mode switching across both axes on the shared MaxESP3 M0/M1 pins so TMC2209 can reliably run 64-microstep tracking with 32-microstep GoTo.

### PCB Revisions and Board Photos

Two Gerber archives are provided in [`hardware/PCB/`](./hardware/PCB/) and can be uploaded directly to board houses such as JLCPCB:

- `ONSTEP_Gerber_PCB_2026-06-03.zip`: standard revision allowing USB power to run the logic section during bench testing and flashing.
- `ONSTEP_Gerber_PCB_withoutVbusPower_2026-08-02.zip`: revision with USB VBUS power removed so the board is powered exclusively from the main power input, preventing USB/main-supply back-feeding conflicts.

<table>
  <tr>
    <td align="center" colspan="2">
      <img src="./images/PCB/PCB-1.jpg" alt="Custom controller PCB front layout" width="760">
      <br><sub>Front side: ESP32-WROOM-32E, ESP-07S, DS3231, power regulation, and motor/sensor/communication ports</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./images/PCB/PCB-2.jpg" alt="PCB reverse side with TMC5160 drivers" width="100%">
      <br><sub>Reverse side: dual TMC5160 drivers (SPI mode) and CR1220 battery holder</sub>
    </td>
    <td align="center" width="50%">
      <img src="./images/PCB/PCB-3.jpg" alt="PCB reverse side with TMC2209 drivers" width="100%">
      <br><sub>Reverse side: compatible installation with dual TMC2209 drivers (STEP/DIR mode)</sub>
    </td>
  </tr>
</table>

### PCB Fabrication and Assembly Workflow

1. Order the PCB: upload your chosen Gerber archive directly to the PCB fab. Double-check the board outline, mounting holes, slots, and connector cutouts before ordering so nothing is auto-scaled; if you alter board thickness, copper weight, or footprints, recheck enclosure clearance and current capacity.
2. Verify components and polarity: check every part against the schematic, BOM, and silkscreen before soldering, paying close attention to diodes, LEDs, electrolytic capacitors, regulators, the ESP32, and the ESP-07S. Install the CR1220 battery per the silkscreen (positive side facing outward in the photos), and keep metal shields away from the ESP32 antenna area.
3. Solder from low to tall: start with low-profile SMDs (resistors, capacitors, diodes, small ICs), then power components, headers, sockets, and tactile switches, and finish with tall connectors (XH2.54, USB-B, RJ12, DC jack, XT60). Leave the TMC drivers, wireless modules, and coin cell uninstalled until basic short-circuit checks pass.
4. Check driver pinout carefully: stepper drivers mount on the reverse side of the PCB. Verify `GND`, `VM`, `EN`, `STEP`, and `DIR` pin-by-pin against the PCB silkscreen before insertion—boards from different vendors vary in layout and heatsinking, so never judge orientation by appearance alone. Reversed insertion or hot-plugging can destroy both the driver and the controller immediately.
5. Perform staged first power-up: check for shorts across the main power rails with a multimeter before applying power. Use a current-limited bench supply with motors, sensors, and drivers disconnected first. Once voltage rails, thermal behavior, USB, and Wi-Fi check out, install the drivers and motors and test direction, home, and limit logic at low current and low speed.
6. Verify external wiring: connect `LIMIT-RA`, `LIMIT-DEC`, `HOME-RA`, and `HOME-DEC` to the corresponding optical sensors, and confirm pin order against the schematic for `RA-XH2.54`, `DEC-XH2.54`, `BRAKE`, and the LED headers. Avoid connecting multiple main power inputs simultaneously unless you have verified their electrical connection from the schematic.

> [!WARNING]
> Always disconnect both main power and USB completely before soldering, inserting or removing drivers, changing jumpers, or wiring sensors and motors. Double-check power polarity, solder bridges, driver orientation, and harness pinouts before every first power-on.

---

## Firmware Highlights and Flashing Guide

> [!IMPORTANT]
> This mount runs a customized version of OnStep 4.24 located in [`software/OnStep4.24-Modified/`](./software/OnStep4.24-Modified/). Do not flash OnStepX.

Built specifically for clutch-free harmonic equatorial mounts, the modified firmware introduces 20 targeted enhancements over stock OnStep 4.24 so every automated move relies on a verified mechanical position:

- Anti-backdrive motor hold on boot: enables both stepper drivers immediately at power-on (`MOTOR_HOLD_ON_BOOT`) to hold an unbalanced telescope safely in place, while keeping tracking off and refusing to assume the startup coordinates are trusted.
- Independent position-trust safety lock: after boot or a physical limit event, GoTo, Sync, Park, and starting Tracking are locked until position is recovered (returning immediate rejections so N.I.N.A. or ASCOM never hang waiting for timeouts), while manual slewing remains available for positioning and recovery.
- Three-stage automatic homing with one-press ST4 trigger: Find Home runs fast search, slow precision search, and configurable dual-axis zero-offset moves to compensate for sensor mounting offsets. Besides client commands, holding ST4 East + West together for more than 3 seconds triggers homing without a PC.
- Directional physical limit lock with safe reverse escape: when a physical limit triggers, the firmware records the hazardous direction and stops immediately, blocking further movement into the limit while still allowing manual movement in the opposite direction to back out safely.
- Synchronized TMC2209 microstep switching on shared MaxESP3 pins: because Axis 1 and Axis 2 share M0/M1 pins on MaxESP3, the firmware waits for safe step boundaries and switches hardware microstepping and software step sizes in lockstep—enabling 64-microstep tracking and 32-microstep GoTo with standalone TMC2209 drivers.

Firmware documentation and configuration files:

- Complete build and flashing walkthrough (16 MB ESP32 flash partitioning, step calculations, and ESP32-to-ESP-07S passthrough flashing for SmartWebServer): [`software/Firmware_Setup_EN.md`](./software/Firmware_Setup_EN.md)
- Full breakdown of all 20 source-level firmware changes and runtime flowcharts (Chinese): [`software/README.md`](./software/README.md)
- Configuration templates: [`software/Config-5160.h`](./software/Config-5160.h) (default setup, `AXIS1/2_STEPS_PER_DEGREE = 14222.222` at 64 microsteps) and [`software/Config-2209.h`](./software/Config-2209.h)

---

## Mechanical Structure and Assembly

The mechanical build combines a CNC-machined aluminum frame and latitude wedge, two 25-100 harmonic reducers, 10 mm-wide 2GT belt drives (20T to 80T for a 4:1 stage; the 80T pulley requires minor machining per the CAD drawings), a dual-shaft NEMA 17 stepper with an electromagnetic power-off brake on the RA axis, and PETG-GF/CF 3D-printed reducer shrouds and sensor brackets.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./images/Assembly%20process/DSC%20(5).JPG" alt="2GT belt drive and dual optical slot sensors" width="100%">
      <br><sub>2GT 4:1 timing belt drive alongside the optical home and limit sensors</sub>
    </td>
    <td align="center" width="50%">
      <img src="./images/Assembly%20process/DSC%20(11).JPG" alt="RA dual-shaft stepper motor with electromagnetic brake" width="100%">
      <br><sub>RA dual-shaft NEMA 17 stepper motor with rear power-off brake inside the CNC aluminum housing</sub>
    </td>
  </tr>
</table>

For the full photo-illustrated walkthrough—covering heat-set inserts, reducer mounting, belt tensioning, optical sensor wiring, internal harness routing, and initial power-on checks—see [`hardware/Assembly_EN.md`](./hardware/Assembly_EN.md).

---

## Acknowledgments and Contributions

Many thanks to Howard Dutton and the OnStep community for building and maintaining such a capable open-source telescope control platform. If you discover mechanical tolerances, wiring layouts, or firmware behaviors that can be improved while building your own mount, feel free to open an Issue or submit a Pull Request.
