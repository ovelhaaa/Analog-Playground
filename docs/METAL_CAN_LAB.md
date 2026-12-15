# Metal Can Lab — vintage silicon and additional germanium

Status: stock reported; no specimens measured. The following are catalog identifications and research hypotheses, not a validated schematic. Verify exact suffix, pinout, package and ratings before energizing. Unknown quantities remain blank.

## RCA CA307S

Original [RCA Linear Integrated Circuits Databook 1975, File 785, printed pp. 35–36](https://bitsavers.trailing-edge.com/components/rca/_dataBooks/1975_RCA_Linear_Integrated_Circuits.pdf#page=37): general-purpose bipolar monolithic operational amplifier, internal 30 pF compensation, S suffix 8-lead TO-5 with dual-in-line formed leads. CA307 commercial grade; absolute maximum supply differential 36 V is not an operating target. Case connected to V− (pin 4 in catalog text). Text and extracted diagram labels were accessible; screenshot failed, so physical orientation/pin drawing must be checked from original before wiring. Keep metal case insulated where necessary. Not a drop-in replacement for externally compensated LM301 or MOS-input CA3130. No claim of intrinsic vintage tone.

## Silicon metal cans

| Part | Catalog polarity | Initial experiment |
|---|---|---|
| 2N2369 | NPN | fast switching, hard clipping, glitch/fuzz; verify stability |
| 2N2904 / 2N2905 / 2N2907 | PNP | drivers, complementary stages, PNP fuzz |
| BC107 / BC108 / BC109 | NPN | classic booster and silicon fuzz; sort by gain |
| BCY58IX | NPN | high gain preamp/fuzz; historical grade IX 250–460 under specified catalog conditions |
| PAM6003 | NPN silicon | Philco audio driver/output; marking confirmed on a second specimen; pinout pending |

References: [Central 2N2904/2905](https://www.mouser.com/datasheet/2/68/2n2904-5a-15195.pdf), [2N series historical table](https://www.futurlec.com/TransGenSpec2N.shtml), [RTC engineer guide 1986 p. 88](https://retronik.silicium.org/DOCUMENTS/Composants/RTC/1986_RTC_Guide_Ingenieur.pdf#page=88), [Fuzz Central silicon Fuzz Face](https://fuzzcentral.ssguitar.com/fuzzface.php/fuzzface.php). Verify can/tab/pin connections: do not assume identical pinouts or that case is electrically isolated.

## Additional germanium

2SA202, 3AX31B, 2SB77, 2SB54, 2SB175, 2SB171, 2SB173, 2SB186 and 2SA12: PNP Ge per historical catalog/secondary sources. 3BX31B and Soviet MP38 (МП38): NPN Ge. Full primary datasheets for several types remain pending; especially 3AX31B/3BX31B and 2SA12. 2SA202 documented as IF amplifier; 2SB54/171/173/175/186 audio family; do not infer guaranteed low noise from historical classification. Use E40 fixture to measure leakage, current gain, transfer and drift at the same VCE and temperature, then evaluate circuit suitability. No model-specific measured values.

References: [2SA202](https://www.radiomuseum.org/tubes/tube_2sa202.html), [historical Japanese Ge table](https://dl7avf.info/charts/semi/gekt.html), [2SB186](https://www.radiomuseum.org/tubes/tube_2sb186.html), [Chinese 3AX31B/3BX31B catalog](https://synthcube.com/transistors/), [2SA12 collection](https://www.transparentsound.com/vintage-transistors/japan/japan.htm), [MP38 index](https://www.ok1opt.cz/tranzistory.php). Sources are mixed quality; no exact limits asserted without full datasheet.

## FET corrections and additions

BF551 was a transcription error: BF511 confirmed by owner. [NXP BF511](https://www.nxp.com/products/BF511) asymmetrical N-channel silicon junction FET, SOT23, catalog IDSS 2.5–7 mA. Verify physical package and pinout; do not assume source/drain interchangeable. [2SK40 Hitachi index](https://www.datasheets360.com/part/detail/2sk40/-3752707801038490774/), [2SK44](https://www.radiomuseum.org/tubes/tube_2sk44.html) N-channel Si FETs; exact operating limits pending. [Central 2N5458](https://www.mouser.com/datasheet/2/68/get_document-1518584.pdf), N-channel JFET, IDSS 2–9 mA at catalog conditions. 2SK44 already inventoried; no duplicate row.

## E45 — Metal-can silicon fuzz comparison

Socketed negative-ground Fuzz Face reference, compare BC107/108/109, BCY58IX and 2N2369 with individual bias. Use common simulated pickup source impedance, fixed reference gain and separately optimized bias. Measure VCE, collector current, gain, input loading, THD, intermodulation, noise and out-of-band oscillations; record level-matched audio and guitar-volume cleanup. PNP 2N290x experiments require a separately appropriate topology/power arrangement. Do not infer audible differences from metal packaging alone.

## E46 — Hybrid Ge/Si fuzz

Compare all-Ge, all-Si and hybrid same-polarity NPN pairs (MP38/3BX31B/AC187 and BC108/109) first, then PNP pairs with appropriate supply. Because Ge/Si VBE, leakage and gain differ, retune bias rather than swapping blindly. Sweep temperature and supply, record clipping, cleanup and gating. Compare fixed and matched operating conditions; no promise that any combination is musically better. Optional programmable bias later per E43.

## E47 — Vintage op amp comparison

Compare CA307S (internal compensation), LM301 (external compensation per variant), CA3130 (MOS input, lower allowable total supply) using separate safe fixtures. Establish a common gain, output load, input level and feasible rails or normalized headroom; measure gain-bandwidth, step response, slew, clipping recovery, noise, THD and stability. Try overdrive with feedback clipping and hard clipping after qualifying linear operation. Do not connect metal cases to chassis without confirming electrical connection; don't treat parts as pin-compatible. No hardware results yet.

## Identification backlog

PAM6003: marking confirmed by owner on a second, legible specimen (at least two reported). Larger metal can with gold-colored leads. Historical catalog identification: Philco, NPN silicon, TO-5, complementary PBM6003. A historical [component table](https://es.passeidireto.com/arquivo/190080103/radiotecnico-e-tv-pb-e-a-cores-06) lists 25 V VCEO, 800 mA collector current, 800 mW dissipation, 150 MHz transition frequency and gain 40 (test conditions not recovered; verify original before design). A [Philco substitution table](https://pt.scribd.com/document/352539793/Philco-Equivalencia-de-Transistores-Diodos-CI-s-1998-1) lists PAM6003 for audio output and BD135 among substitutes; this does not establish pin compatibility. Candidate roles: emitter follower, discrete headphone driver with suitable output stage, small class-AB amp if a complementary part is found, or comparative clipping test. The part number is confirmed; manufacturer logo, physical pinout and primary datasheet remain to be verified. Photograph under oblique light; verify junctions with diode mode before powering. Do not use catalog maxima as operating targets.
