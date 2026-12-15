# Vintage audio ICs and JFET Lab

Status: research and proposed experiments, not dimensioned or validated circuits. All inventory quantities unknown unless explicitly stated.

## Vintage audio ICs

- TA7063P: Toshiba low-noise preamplifier; [catalog evidence](https://www.radiomuseum.org/tubes/tube_ta7063p.html). Full original application and pinout pending. Do not assume interchangeable with TA7136P.
- AN6291: Panasonic stereo dbx II noise reduction, [datasheet index](https://www.alldatasheet.com/datasheet-pdf/pdf/13390/PANASONIC/AN6291.html). Investigate complementary compression/expansion and access to individual paths, spectral weighting and levels; no claim that it is a drop-in NE571 replacement.
- LA3161: Sanyo dual tape/car stereo preamp, [datasheet page 1](https://www.alldatasheet.com/html-pdf/760512/ONSEMI/LA3161/215/1/LA3161.html). Recommended supply 9 V; typical closed-loop gain 35 dB in NAB test, input resistance 100 kΩ typical. Adapt external feedback/equalization, use high-impedance instrument buffer. Evaluate flat response vs NAB and clipping.
- BA301: Rohm mono general-purpose preamp with emitter follower, [catalog evidence](https://www.radiomuseum.org/tubes/tube_ba301.html). Full application, limits and pinout pending.
- LM1894N: stereo DNR, single-ended/non-complementary. [TI product and application notes](https://www.ti.com/product/LM1894). Supply 4.5–18 V; 10 dB effective tape noise reduction under specified weighted measurement, not a guaranteed BBD figure. Both audio channels share bandwidth control. [AN-390](https://manuzoid.com/manuals/BbAXk-Texas%20Instruments%20AN-390%20DNR%20Applications%20of%20the%20LM1894%20%28Rev.%20C%29%20Application%20notes) describes nominal 300 mVrms input, control sensitivity, and cutoff scaling with capacitors. Standard 3.3 nF gives roughly 1–35 kHz. Detector responds to frequency content and level, not just broadband amplitude. Confirm historical N package pinout and design using full manufacturer drawings before wiring.

## E33 — Dynamic bandwidth lab

Build stock LM1894 circuit first; compare bypass, active filter and forced-wideband per AN-390. Measure response vs input amplitude/frequency, noise, attack/release, headroom, stereo tracking. Explore lower cutoff range through filter capacitors after verifying limits. Do not treat as independent dual VCF or conventional noise gate. E34: test on wet output of MN3205 first, then optionally inside feedback with low gain and mute; compare pre-emphasis, compander, static LPF and DNR; measure loss of harmonics, pumping and noise.

## E35 — dbx companding

Review AN6291 block diagram and switch modes before design. Characterize compression and expansion separately if available, transfer curves, spectral weighting, attack/release, tracking, noise and overload. Compare NE570/571. Test round trip before BBD insertion; avoid claiming exact 2:1 audio-band response without measurement.

## E36 — Vintage preamp comparison

TA7063P, LA3161, BA301; use common buffered source, comparable closed-loop gains and output level, suitable individual supplies and bias. Measure flat response, noise with known source impedance, clipping asymmetry, THD vs frequency and amplitude, overload recovery. Compare blind level-matched audio. Do not infer tone from age alone.

## JFET stock and candidate roles

| Part | Initial use | Qualification |
|---|---|---|
| BF244 | buffer / VCR / booster | suffix, pinout, curve |
| BF245B | buffer/preamp | IDSS 6–15 mA per onsemi |
| BF245C | buffer/current source | IDSS 12–25 mA per onsemi |
| J201 | low-current gain stage / overdrive | IDSS 0.2–1 mA (catalog); verify |
| 2N5951 | VCR / phaser / tremolo | match curves |
| 2SK117 | low noise preamp | grade; IDSS range 1.2–14 mA |
| 2SK170 | low noise preamp | grade; IDSS range 2.6–20 mA |
| 2SK304 | audio small-signal FET | exact manufacturer and pinout |
| 2SK30 | buffer/switch | confirm suffix A/ATM or other |
| 2SK42 | RF FET, experimental buffer | exact datasheet pending |
| BF511 | RF N-JFET; buffer / VCR experiments | corrected by owner; catalog IDSS 2.5–7 mA; verify pinout |
| MPF102 | vintage buffer / booster | broad spread; bias individually |
| 2SK44 | N-channel FET / RF | reported confirmed; exact datasheet pending |
| 2SK40 | N-channel JFET / buffer | original datasheet pending |
| 2N5458 | N-channel JFET / phaser, buffer | catalog IDSS 2–9 mA |

References: [JFET design](https://sound-au.com/articles/jfet-design.htm), [BF245 onsemi](https://www.alldatasheet.com/html-pdf/172155/ONSEMI/BF245C/215/1/BF245C.html), [2SK170 Toshiba](https://www.alldatasheet.com/html-pdf/549078/TOSHIBA/2SK170/293/1/2SK170.html), [2SK117 Toshiba index](https://www.eserviceinfo.com/pdfjsviewer.php?fileid=149837), [2SK304](https://radio-hobby.org/uploads/datasheets/2sk/2sk304.pdf), [2SK42 catalog](https://www.radiomuseum.org/tubes/tube_2sk42.html). Values are catalog summaries, not measured stock.

## E37 — JFET Lab

RP2040-Zero + external DAC/ADC + current sense and conditioned negative gate bias, regulated/limited drain supply, socket and configurable pin mapping. Begin with manual bench characterization, then automate. Avoid forward gate bias; verify voltage/current/power limits per exact part. Measure IDSS at VGS=0 and specified VDS, VGS(off) at documented cutoff criterion, transfer curves at fixed VDS and temperature, gm locally, and low-VDS channel resistance vs gate bias. Record gate leakage if measurement floor permits. Calibrate ADC, DAC, reference, resistor tolerance and offsets, track repeatability and thermal conditions. ADC range protection mandatory. CSV fields: specimen ID, part, grade, pinout source, VDS, VGS, ID, temperature, measurement method and uncertainty. Fit simple Shockley/SPICE models only in their applicable regions, validate against held-out curves; no claim of accurate noise prediction.

## E38 — JFET phaser

Compare 2N5951/BF244/J201 and other confirmed N-JFETs in voltage-controlled resistance region; match Rds(Vgs) under actual signal bias and temperature rather than IDSS alone. Test single all-pass cell, then four stages with fixed clock-free CV from RP2040 DAC/filtered PWM, gate level conditioning and optional linearization. Measure sweep, distortion vs amplitude, cancellation and feedback stability. Extend to six/eight stages only after qualification. Reuse BlueLFO2 concepts for tap tempo, shape and phase.

## E39 — JFET preamp and saturation

Compare J201, BF245B/C, MPF102, 2SK117 and 2SK170 with individually chosen bias for comparable gain/headroom; test 9 V first where feasible, not same resistor network for all. Evaluate clean buffer, common source overdrive and cascaded gain stages. Use high-Z instrument source simulation and a second low-Z test source; level match audio. Preserve scarce devices until fixture verified.

Updated stock and sources: [Metal Can Lab](METAL_CAN_LAB.md).
