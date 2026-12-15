# Germanium Lab — BJTs, bias, fuzz and physical modeling

Status: inventory reported by owner; no specimens measured yet. Catalog evidence is mostly historical/secondary; verify exact manufacturer, suffix, pinout and limits before energizing. Do not infer measured gain or tone from part number.

| Part | Polarity | Original role / confidence | Candidate use |
|---|---|---|---|
| 2SD30 | NPN Ge | audio, historical cross-reference | negative-ground booster/fuzz |
| 2SD352 | NPN Ge | audio low-power amplifier | driver, fuzz, booster |
| 2SA101 | PNP Ge | RF/IF | treble booster |
| 2SA102 | PNP Ge | RF | treble booster/fuzz |
| 2SB56 | PNP Ge | small-power audio | fuzz, preamp |
| 2SB57 | PNP Ge | audio, historical 2S57 successor | fuzz/driver |
| 2SB58 | probable PNP Ge | exact role and original sheet pending | provisional fuzz candidate |
| AC187 | NPN Ge | audio output | fuzz/driver |
| AC127 (probable) | NPN Ge | audio output | confirm marking; AC128 is PNP and thus inconsistent with reported NPN |
| OC42 | PNP Ge | RF oscillator/mixer/switch | treble booster; investigate noise |

References: [2SD30](https://alltransistors.com/transistor.php?transistor=19353), [2SD352](https://www.radiomuseum.org/tubes/tube_2sd352.html), [2SA101 historical collection](https://kaz-electro.jp/collection/germanium-transistors/), [2SA102](https://www.radiomuseum.org/tubes/tube_2sa102.html), [2SB56](https://www.radiomuseum.org/tubes/tube_2sb56.html), [2S57](https://www.radiomuseum.org/tubes/tube_2s57.html), [AC127/128 historical data](https://www.dl7avf.info/charts/semi/gekt.html), [AC187/188 Valvo archive](https://lb-pub.se.aws.datasheetarchive.com/?q=valvo+transistoren), [OC42](https://www.radiomuseum.org/tubes/tube_oc42.html?language_id=3). 2SB58 remains pending.

## E40 — Germanium characterization fixture

Extend E37 JFET Lab with separate BJT fixture (not the same electrical interface). RP2040 controls DAC/current source and ADC current/voltage sensing; use current-limited supply, selectable NPN/PNP polarity and verified pin mapping. Start with low VCE (e.g. 2 V after checking limits), currents relevant to pedal bias, and temperature stabilization. Measure ICEO (base open), ICBO if feasible (emitter open), IC vs IB and VCE, VBE vs current, incremental gain, and drift at controlled temperatures. For a quick screening at same VCE and temperature, beta_est=(IC_with_base_drive-ICEO)/IB, explicitly approximate. Do not subtract leakage measured with a different VCE or temperature. Measure fixture leakage and uncertainty; avoid touching metal can immediately before test. Record sample ID, manufacturer, marking, polarity, pinout, test conditions and raw CSV curves. Compare noise in a real stage; low leakage is not universally required, depends on topology.

## E41 — Rangemaster component profiles

Compare OC42, 2SA101/102 and 2SB56/57 in PNP reference topology; compare NPN 2SD30/352 or AC187 in polarity-mirrored circuit. Set bias separately, compare fixed bias and normalized bias, record input impedance, gain, frequency response, clipping, temperature and level-matched audio. Use conventional negative-ground supply for NPN; PNP requires appropriate isolated/negative supply or redesigned bias, do not connect positive-ground pedal to shared negative-ground daisy chain. Candidate selection by measured gain and leakage, not model alone. [Aion Radian](https://aionfx.com/app/files/docs/radian_documentation.pdf).

## E42 — Fuzz selection and bias lab

Build socketed two-stage Fuzz Face reference, NPN and PNP variants as appropriate. Start with gain ranges around 70–85 Q1 and 120–140 Q2 as one historical suggestion, not acceptance criterion. [Small Bear FAQ](https://diy.smallbearelec.com/HowTos/FuzzFaceFAQ/FFFAQ.htm). Set Q2 collector around half supply as an initial reference; sweep bias for musical behavior. Measure cleanup with guitar-volume source impedance, noise, temperature and clipping. Explore Tone Bender and gated fuzz only after baseline. No assumption that every transistor is suitable.

## E43 — Programmable bias and texture

RP2040 with filtered DAC and analog current/voltage conditioning controls germanium stage bias slowly, with limits, manual calibration and fail-safe. Signal path stays analog. Compare static, envelope-controlled, LFO and temperature-compensated bias. Bias motion can create DC transients, clicks, noise and gating; measure and use smoothing/mute when needed. Optional preset for bias compensation, separate intentionally unstable mode.

## E44 — Germanium physical modeling

Use raw curves from E40 and circuit measurements E41/E42 to fit Ebers-Moll/Gummel-Poon parameters only where identifiable. Collect forward and reverse operating regions, multiple VCE, temperatures and leakage; use held-out validation, report residuals and uncertainty. DC curves alone do not identify capacitances, noise or transient behavior. Link to existing Dallas Rangemaster DSP work without assuming model portability; compare native/WASM outputs and recorded hardware using same stimulus and gain. No fabricated parameter values.

## Additional stock

Eleven further reported Ge types (2SA202, 3AX31B, 2SB77, 2SB54, 2SB175, 2SB171, 2SB173, 2SB186, 3BX31B, 2SA12, MP38) are described in [Metal Can Lab](METAL_CAN_LAB.md). E46 adds controlled Ge/Si hybrid fuzz comparison. Identification and measurements remain pending.

MP11 added: Soviet NPN Ge low-power AF transistor, [catalog](https://www.radiomuseum.org/tubes/tube_mp11.html); suffix and limits pending. Use existing E40–E46 experiments.
