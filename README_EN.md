<div align="center">

# DIY Dual 25-100 Harmonic Equatorial Mount

An open-source harmonic mount I designed from scratch—custom CNC housing, custom controller PCB, and heavily tweaked OnStep 4.24 firmware. Total build comes in around 2,900 RMB with the latitude base, guiding at 0.4″–0.6″ RMS under a 13 kg Newtonian rig.

<p>
  <a href="./README.md"><img src="https://img.shields.io/badge/简体中文-555555?style=flat-square&logo=googletranslate&logoColor=white" alt="简体中文"></a>
  <a href="./README_EN.md"><img src="https://img.shields.io/badge/English-4285F4?style=flat-square&logo=googletranslate&logoColor=white" alt="English"></a>
  <a href="./LICENSE-GPL"><img src="https://img.shields.io/badge/Software-GPL--3.0-blue?style=flat-square" alt="GPL-3.0"></a>
  <a href="./LICENSE-CERN"><img src="https://img.shields.io/badge/Hardware-CERN--OHL--S%20v2-green?style=flat-square" alt="CERN-OHL-S v2"></a>
</p>

<p>
  <a href="#specifications">Specs</a> ·
  <a href="#field-imaging-and-guiding">Field Tests</a> ·
  <a href="#electronics-and-pcb">Electronics &amp; PCB</a> ·
  <a href="#custom-firmware">Custom Firmware</a> ·
  <a href="#mechanics-and-files">Files &amp; BOM</a> ·
  <a href="#license-and-commercial-use">License</a>
</p>

<p>
  <img src="./images/3D-Views/1.png" alt="SolidWorks 3D assembly model" height="340">
  &nbsp;&nbsp;
  <img src="./images/3D-Views/3.jpg" alt="Finished DIY harmonic equatorial mount" height="340">
</p>

<sub>Left: SolidWorks 3D CAD assembly &nbsp;|&nbsp; Right: Finished build</sub>

</div>

---

## Why I Built This

I got tired of hauling a heavy EQ3D mount out to shoot deep-sky targets and wanted a lighter harmonic mount. Commercial harmonic mounts with similar specs cost a small fortune and lock everything down, so you can't tweak the hardware or firmware to fit your own rig. I ended up drawing the mechanics, laying out a dedicated PCB, modifying OnStep 4.24, and open-sourcing the whole setup for anyone who wants to build one.

Highlights at a glance:

- Reasonable cost: roughly 2,900 RMB all-in with the latitude base, including CNC aluminum parts under 1,800 RMB
- Easy to carry: about 7.5 kg for the head alone, or 9.5 kg with the dovetail saddle and latitude base
- Ready to replicate: CAD models, BOMs, PCB Gerbers, assembly photos, and pre-tuned firmware are all in the repo
- Field tested: power-on, GoTo, closed-loop PHD2 guiding, and deep-sky imaging all verified with a ~13 kg imaging payload (typical steady guiding at 0.4″–0.6″ total RMS)

---

## Specifications

| Item | Details |
| :--- | :--- |
| Mount Type | German Equatorial Mount (GEM) |
| Drivetrain | NEMA 17 steppers (1.8°/step) + 2GT belt (20T / 80T, 4:1) + 25-100 harmonic drive (100:1), 400:1 total reduction |
| Harmonic Drive | Leaderdrive LHS-25-100-C-III (fits other 25-100 drives with the same bolt pattern) |
| Payload | Designed for 30 kg with counterweights / 20–25 kg without; field-tested at ~13 kg |
| Firmware | Customized OnStep 4.24 on MaxESP3 (not compatible with OnStepX) |
| MCU &amp; Wireless | ESP32-WROOM-32E (16 MB) + ESP-07S (SmartWebServer), onboard DS3231SN RTC |
| Connectivity | USB-B, Wi-Fi, Bluetooth, ST4 (RJ12); works with ASCOM, INDI, N.I.N.A., Stellarium, SkySafari |
| Safety &amp; Drivers | RA power-off brake; dual-axis optical home &amp; limit sensors; jumper-selectable TMC5160 (SPI) or TMC2209 (STEP/DIR); 12V / 24V input |
| Estimated Cost | ~2,900 RMB (including latitude base) |
| Weight | ~7.5 kg (head only) / ~9.5 kg (with saddle and latitude base) |
| Guiding Performance | Typically 0.4″–0.6″ total RMS during steady PHD2 guiding under ~13 kg payload |

---

## Appearance and Internals

The core drivetrain uses two secondhand industrial Leaderdrive 25-100 harmonic reducers housed in a CNC aluminum body, paired with a machined latitude wedge and PETG-GF/CF 3D-printed covers.

<p align="center">
  <img src="./images/3D-Views/5.JPG" alt="Powered-on mount and side interface panel" width="48%">
  &nbsp;
  <img src="./images/3D-Views/2.jpg" alt="Internal electronics bay and stepper motor" width="48%">
</p>
<p align="center"><sub>Left: Powered-on side panel (power switch, USB-B, ST4, DC jack, LEDs) &nbsp;|&nbsp; Right: Internal electronics bay, motor, and wiring</sub></p>

<p align="center">
  <img src="./images/3D-Views/4.jpg" alt="DEC flange and latitude base front view" width="320">
</p>
<p align="center"><sub>DEC output flange, printed reducer shrouds, and latitude adjustment mechanism</sub></p>

---

## Field Imaging and Guiding

Here is a field shot of Herschel 36 (core of the Lagoon Nebula) captured with ~13 kg on the saddle:

<p align="center">
  <img src="./images/Test/Herschel-36.jpg" alt="Herschel 36 test image" width="560">
</p>

| Test Rig | Details |
| :--- | :--- |
| Main Scope | Modified Sky-Watcher 150/750 Newtonian + MPCC coma corrector |
| Main / Guide Camera | Nikon D7000 / ZWO ASI662MC (2.9 μm pixels, 200 mm guide scope, ~2.99″/px) |
| Payload / Conditions | ~13 kg / Light breeze |
| Guiding Setup | PHD2 Guiding 2.6.13 (OnStep ASCOM), 0.2 s exposures, 52 min 45 s full log |

### PHD2 Guiding Results

| Segment | RA RMS | Dec RMS | Total RMS | Notes |
| :--- | ---: | ---: | ---: | :--- |
| Steady guiding window | 0.43″ | 0.50″ | 0.66″ | PHD2 live stats screenshot (~0.22 px) |
| Full 52 min 45 s log | 0.45″ | 0.82″ | 0.94″ | Includes dithering, settling, and a few wind spikes |

Notes from the test run:

- Normal steady guiding sits around 0.4″–0.6″ total RMS; the live screenshot segment shows RA 0.43″, Dec 0.50″, and total 0.66″—balanced across both axes with no sustained single-axis oscillation
- The full-log number jumped to 0.94″ mainly from Dec spikes during dithering, settling, and light wind gusts, while RA stayed steady at 0.45″ the whole time
- Running nearly an hour under a 13 kg Newtonian + DSLR rig showed no divergence or mechanical resonance, so the frame stiffness and drive loop hold up fine for real imaging
- Short 0.2 s exposures catch harmonic error quickly but also pick up seeing and wind gusts—treat these numbers as real results from that specific rig and night, not a fixed guarantee everywhere
- The 2206.6 s low-frequency peak (~0.1″) in the frequency plot comes from a closed-loop guiding log mixed with drift and dithering, so it only shows rough frequency content and is not an unguided periodic error (PE) measurement

<details>
<summary>View PHD2 screenshots and frequency analysis (4 images)</summary>

<br>

<p align="center">
  <img src="./images/Test/2026-07-03%20002555.png" alt="PHD2 steady guiding screenshot" width="48%">
  &nbsp;
  <img src="./images/Test/2026-07-03%20133401.png" alt="PHD2 full 52 min 45 s log" width="48%">
</p>
<p align="center"><sub>Left: PHD2 live statistics during steady guiding &nbsp;|&nbsp; Right: Full 52 min 45 s guiding log</sub></p>

<p align="center">
  <img src="./images/Test/2026-07-03%20153632.png" alt="Drift-corrected curve with RA corrections removed" width="48%">
  &nbsp;
  <img src="./images/Test/2026-07-03%20153353.png" alt="PHD2 frequency analysis" width="48%">
</p>
<p align="center"><sub>Left: RA corrections removed (still includes drift &amp; dithering) &nbsp;|&nbsp; Right: Frequency plot (not a substitute for unguided PE testing)</sub></p>

</details>

### Current Validation Status

- [x] Controller power-up, USB serial, and wireless communication
- [x] OnStep ASCOM connection, basic GoTo, and sidereal tracking
- [x] PHD2 calibration, closed-loop guiding, dithering, and settling
- [x] 52 min 45 s continuous guiding log and ~13 kg Herschel 36 field imaging
- [x] Multi-night repeat runs across different loads, balance points, and counterweight setups
- [ ] Long unguided intrinsic periodic error (PE) test with guiding and dithering turned off
- [ ] Longer-term testing across more focal lengths, exposures, and weather conditions

---

## Electronics and PCB

The custom PCB is sized to fit inside the aluminum enclosure and follows the MaxESP3 architecture:

- **MCU &amp; wireless**: ESP32-WROOM-32E (16 MB) runs OnStep, ESP-07S runs SmartWebServer for Wi-Fi web control, plus Bluetooth and CP2102GMR USB-B
- **RTC &amp; power**: onboard DS3231SN (with CR1220 cell) supplies time and PPS sync; takes 12V / 24V input regulated by a TPS5450 buck converter and AMS1117 LDOs
- **Safety headers**: dedicated ports for the RA brake (`BRAKE`), dual optical home sensors (`HOME-RA` / `HOME-DEC`), dual limit sensors (`LIMIT-RA` / `LIMIT-DEC`), ST4, and a home button
- **Dual driver support**: physical `SPI` jumpers switch between SPI and standalone STEP/DIR drivers (reflash matching firmware after switching)
  - TMC5160 SPI mode (recommended): close the SPI jumpers and use `TMC5160_QUIET` (see [`Config-5160.h`](./software/Config-5160.h))—no VREF pot tuning, software-set currents and microsteps (64 tracking / 32 GoTo), automatic StealthChop/SpreadCycle switching
  - TMC2209 standalone mode (fallback): open the SPI jumpers and use `TMC2209` (see [`Config-2209.h`](./software/Config-2209.h))—tune VREF manually with a multimeter and ceramic screwdriver; this repo's custom firmware supports synchronized 64 / 32 microstep switching on both axes

Two Gerber packages are ready in [`hardware/PCB/`](./hardware/PCB/) for JLCPCB or any standard fab:

- `ONSTEP_Gerber_PCB_2026-06-03.zip`: standard revision where USB can power the logic side for bench flashing
- `ONSTEP_Gerber_PCB_withoutVbusPower_2026-08-02.zip`: USB VBUS disconnected so only main power feeds the board, preventing USB back-feeding conflicts

<p align="center">
  <img src="./images/PCB/PCB-1.jpg" alt="Custom controller PCB front" width="48%">
  &nbsp;
  <img src="./images/PCB/PCB-2.jpg" alt="PCB reverse side with TMC5160 drivers" width="48%">
</p>
<p align="center"><sub>Left: Front layout and external ports &nbsp;|&nbsp; Right: Reverse side with TMC5160 drivers (SPI) and CR1220 cell</sub></p>

<p align="center">
  <img src="./images/PCB/PCB-3.jpg" alt="PCB reverse side with TMC2209 drivers" width="460">
</p>
<p align="center"><sub>Reverse side with compatible dual TMC2209 drivers (STEP/DIR)</sub></p>

<details>
<summary>View PCB ordering, soldering, and first power-up notes</summary>

1. **Ordering the board**: upload the Gerber zip directly and check the outline, holes, and cutouts so the fab doesn't auto-scale anything; if you change thickness or copper weight, recheck enclosure clearance
2. **Double-check polarity**: match diodes, LEDs, electrolytic caps, regulators, and ESP modules against the schematic and silkscreen; install the CR1220 positive-side-out as marked, and keep metal away from the ESP32 antenna
3. **Solder low-to-tall**: SMDs first, then power parts, headers, sockets, and buttons, then tall connectors (XH2.54, USB-B, RJ12, DC, XT60); wait until after short checks to install drivers, wireless modules, and the coin cell
4. **Never guess driver orientation**: drivers plug into the back of the PCB—verify `GND`, `VM`, `EN`, `STEP`, and `DIR` against the silkscreen pin by pin since third-party TMC5160/TMC2209 boards vary; reversed insertion or hot-plugging will fry them instantly
5. **Staged power-up**: check for power-rail shorts with a multimeter first, then bring the board up on a current-limited bench supply with drivers, motors, and sensors unplugged; once rails and comms look good, add drivers and test movement at low current and low speed
6. **Check harness pinouts**: confirm `LIMIT-RA/DEC`, `HOME-RA/DEC`, `RA/DEC-XH2.54`, `BRAKE`, and LED polarity against the schematic, and don't connect multiple main power inputs at once unless you've verified how they're wired

</details>

> [!WARNING]
> Always unplug both main power and USB completely before soldering, swapping drivers, moving jumpers, or plugging in motors and sensors.

---

## Custom Firmware

> [!IMPORTANT]
> This mount runs a customized build of OnStep 4.24 in [`software/OnStep4.24-Modified/`](./software/OnStep4.24-Modified/). **Do not flash OnStepX.**

Stock OnStep 4.24 is built for general mounts and leaves some real hazards on clutch-free harmonic drives. Based on actual field use, the local firmware includes 20 targeted changes:

- **Hold motors on boot to stop backdriving**: enables both stepper drivers right at power-on (`MOTOR_HOLD_ON_BOOT`) so an unbalanced scope won't drop, while keeping tracking off and refusing to trust startup coordinates
- **No blind automatic slews before homing**: locks out GoTo, Sync, Park, and starting Tracking after boot or a limit trip (returning immediate rejections so N.I.N.A. / ASCOM won't hang), while keeping manual directional buttons working for recovery
- **Three-stage homing + ST4 one-press shortcut**: runs fast search, slow precision pass, and a configurable dual-axis zero-offset move to cancel out sensor mounting offset; holding ST4 East + West together for 3 seconds triggers homing without a PC
- **Directional limit lock with safe reverse escape**: hard-stops on a physical limit trip, blocks further motion into the limit, lets you manually back out in the opposite direction, and clears the lock 500 ms after release
- **Synchronized TMC2209 microstep switching**: handles the shared MaxESP3 M0/M1 pins cleanly by switching hardware microsteps and software step sizes across both axes in lockstep, enabling steady 64-microstep tracking and 32-microstep GoTo on TMC2209

Guides and configs:

- Build &amp; flashing guide (16 MB ESP32 partitions + ESP32 passthrough flashing for ESP-07S SmartWebServer): [`software/Firmware_Setup_EN.md`](./software/Firmware_Setup_EN.md)
- Detailed walkthrough of all 20 firmware changes and state flows (Chinese, with code diffs): [`software/README.md`](./software/README.md)
- Ready-to-use configs: [`software/Config-5160.h`](./software/Config-5160.h) (default, `14222.222` steps/deg at 64 microsteps) and [`software/Config-2209.h`](./software/Config-2209.h)

---

## Mechanics and Files

The mount combines a CNC aluminum housing and latitude wedge, two 25-100 harmonic reducers, 10 mm 2GT belts (20T / 80T; the 80T pulley needs minor machining per the drawings), a dual-shaft RA stepper with a rear electromagnetic power-off brake, and PETG-GF/CF printed shrouds and sensor brackets. The base can be adapted to standard astronomy tripods.

<p align="center">
  <img src="./images/Assembly%20process/DSC%20(5).JPG" alt="2GT belt drive and optical sensors" width="48%">
  &nbsp;
  <img src="./images/Assembly%20process/DSC%20(11).JPG" alt="RA dual-shaft stepper motor and electromagnetic brake" width="48%">
</p>
<p align="center"><sub>Left: 2GT 4:1 belt drive with optical home &amp; limit sensors &nbsp;|&nbsp; Right: RA dual-shaft stepper with rear power-off brake</sub></p>

For the full photo-illustrated assembly walkthrough (heat-set inserts, reducer mounting, belt tensioning, sensor wiring, and internal cable routing), see [`hardware/Assembly_EN.md`](./hardware/Assembly_EN.md).

### Repository Files

| Path | What's Inside |
| :--- | :--- |
| [`BOM/`](./BOM/) | Mechanical BOM ([`MechanicalBOM.xlsx`](./BOM/MechanicalBOM.xlsx)), PCB BOM ([`BOM_PCB_2026-06-03.xlsx`](./BOM/BOM_PCB_2026-06-03.xlsx)), and HTML view ([`BOM_PCB_2026-06-03.html`](./BOM/BOM_PCB_2026-06-03.html)) |
| [`hardware/PCB/`](./hardware/PCB/) | Controller board STEP model (`OnStep.step`) and both Gerber zip revisions |
| [`hardware/STEP/`](./hardware/STEP/) | Neutral STEP files for every part and the full assembly |
| [`hardware/SW2024/`](./hardware/SW2024/) | Native SolidWorks 2024 part and assembly files |
| [`hardware/Assembly_EN.md`](./hardware/Assembly_EN.md) | Step-by-step mechanical &amp; electrical assembly guide (Chinese: [`Assembly.md`](./hardware/Assembly.md)) |
| [`software/OnStep4.24-Modified/`](./software/OnStep4.24-Modified/) | Customized OnStep 4.24 controller firmware |
| [`software/SmartWebServer/`](./software/SmartWebServer/) | ESP-07S Wi-Fi web UI firmware |
| [`software/Firmware_Setup_EN.md`](./software/Firmware_Setup_EN.md) | Build &amp; flashing instructions (Chinese: [`Firmware_Setup.md`](./software/Firmware_Setup.md)) |
| [`software/README.md`](./software/README.md) | Source-level breakdown of all 20 firmware modifications (Chinese) |

---

## License and Commercial Use

Software and hardware are licensed separately:

- Software (firmware &amp; configs): [GPL-3.0](./LICENSE-GPL)
- Hardware (PCB, schematics &amp; 3D models): [CERN-OHL-S v2](./LICENSE-CERN)

Hobbyists are welcome to build, tweak, and share improvements—just credit the original author and repository. Commercial manufacturing or resale is not permitted without explicit permission.

### A Straight Word to Anyone Planning a "Budget Commercial Clone"

This repo is open-sourced so fellow makers can build and learn together. If you're planning to take the CAD, mass-produce a cheap clone to sell, and treat the author as free engineering support, please read this first:

- **No free factory training**: open source gives you design files, not complimentary assembly-line consulting—if finding a bearing, reading an arc slot, or importing STEP into SolidWorks is still new to you, learn the mechanical basics first
- **You break it, you debug it**: if you scale parts arbitrarily or alter reducer hole patterns and the latitude wedge stops fitting, don't blame the original CAD
- **Too pricey? Just skip it**: if copying an open-source build for your business adds a couple hundred yuan to your BOM and feels like too much hassle, pick another design instead of complaining to the author
- **Own your commercial risk**: slapping a new shell on open-source mechanics to sell at scale isn't "free commercial use"—handle your own IP clearance, QC, and customer support

Everyone's busy, so keep DIY fun. Best of luck with your "budget mount," Peace &amp; Love.

Curiosity check—original chat screenshots that inspired this note (Chinese): [Chat History](./images/Chat%20history/readme.md)

---

Big thanks to Howard Dutton and the OnStep community for an awesome open-source platform. If you run into tolerances, wiring, or firmware quirks you can improve while building yours, feel free to open an Issue or PR.
