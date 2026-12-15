# Norton, transistor arrays and vintage audio amplifiers

Inventory update: 23 IC codes and MP11 reported. NE571 confirmed without duplicating existing compander-family entry; BA3830 resolves the likely spectrum sensor entry (confirm exact suffix). All quantities unknown unless previously reported. No circuit or hardware validated in this round.

## CA3054 / CA3083

- [CA3054 Intersil](https://www.alldatasheet.com/html-pdf/66311/INTERSIL/CA3054/320/1/CA3054.html): two independent differential amplifiers with associated current-source transistors on common substrate. Six transistors, two cells. E48: compare differential transfer curves, current bias, degeneration, offset, symmetry and THD; explore balanced modulation after DC and AC validation. Use conditioned DAC current control, not direct GPIO.
- [CA3083 Intersil](https://www.alldatasheet.com/html-pdf/66317/INTERSIL/CA3083/320/1/CA3083.html): five independent NPNs, Q1/Q2 matched at 1 mA, collector current maximum 100 mA per transistor subject to dissipation and other limits. Separate substrate terminal; verify connection. More flexible than internally joined CA3086 pair for some ladder topologies; not pin-compatible. Extend E16/E20/E21. Measure matching at intended current, thermal drift and leakage before choosing devices.

## Norton Lab — E49/E50

[TI LM3900](https://www.ti.com/product/LM3900), [AN-72](https://www.ti.com/lit/an/snoa653/snoa653.pdf), [TI LM359](https://www.ti.com/product/LM359), [AN-278](https://www.ti.com/lit/an/snoa666b/snoa666b.pdf). LM3900 has four current-differencing amplifiers; LM359 has two faster programmable Norton amplifiers. Not standard voltage-input op amps and not interchangeable. Check current input limits, supply, compensation, noise and bias. LM359 catalog supply 5–22 V, gain bandwidth and slew rate depend on gain and Iset.

Serge references: [Tim Stinchcombe VCS](https://www.timstinchcombe.co.uk/index.php?pge=vcs), [DAFx 2018 Norton amplifier modeling](https://dafx.de/paper-archive/2018/papers/DAFx2018_paper_67.pdf), [Serge-related circuit experiments](https://www5b.biglobe.ne.jp/~houshu/synth/). E49: begin with one LM3900 integrator and nonlinear transfer cell; measure triangle waves, attack/decay, hysteresis and folding before building full waveshaper or function generator. E50: review LM359 voltage-controlled pole circuits, build fixed filter then conditioned CV, measure cutoff/Q, stability and noise. High speed requires short wiring and local decoupling. No exact clone or validated design claimed.

## BA3830

See [Spectral Control](SPECTRAL_CONTROL.md), updated for six parallel level outputs. E51: use CD4051 and buffered/scaled ADC, or independent conditioned analog CV. Measure loading/reset and calibrate centers, response and dynamic range.

## Vintage preamplifiers and other devices

| IC | Identification | Candidate role |
|---|---|---|
| TA7064P | AF amplifier driver, secondary catalog | driver comparison |
| AN360 | low-noise preamp, secondary catalog | preamp comparison |
| TA7784 | dual tape autoreverse preamp (TA7784P catalog) | tape EQ/preamp |
| TDA1522 | stereo cassette head preamp and EQ | color/EQ |
| MC3403N | quad conventional op amp | mixer, filter, envelope |
| CA3089 | FM IF amplifier/detector | receiver research; low priority |
| TBA920 | TV horizontal sync/oscillator | timing study; low priority |
| TDA3048 | infrared receiver | remote control, not audio path |
| AN5256 | TV sound IF detector and AF output | receiver research |
| MC44603 | SMPS PWM controller | not audio; no mains prototype planned |

E52: compare TA7784 and TDA1522 with LA3161 and other E36 preamps, correct tape equalization/feedback for chosen purpose, high-Z guitar buffer, compare gain, noise and clipping using level-matched signals. TA7064P and AN360 only after original sheets or verified service circuit.

Sources: [TA7064P](https://www.radiomuseum.org/tubes/tube_ta7064p.html), [AN360 catalog](https://www.qservice.eu/shopdisplayproducts.asp?cat=AN+Series+IC&id=393), [TA7784P archive](https://www.datasheetarchive.com/?q=preamplifier+st), [TDA1522 Philips](https://dtsheet.com/doc/212280/philips-tda1522), [MC3403](https://www.ti.com/product/MC3403), [CA3089 archive](https://lb-pub.se.aws.datasheetarchive.com/?q=ca300), [TBA920 sheet](https://panda-bg.com/resources/prod_1147_1272-034440-tba920s-sgs.pdf), [TDA3048 infrared receiver](https://www.newtoncbraga.com.br/index.php/projetos/17280-receptor-infravermelho-art1963.html), [AN5256 Panasonic catalog](https://bitsavers.org/components/panasonic/_dataBooks/1987_Panasonic_Linear_Integrated_Circuits_ICs_for_Video.pdf#page=145), [MC44603 index](https://www.alldatasheet.com/view_datasheet.jsp?Searchword=MC44603).

## E53 — Small amplifier lab

| IC | Role |
|---|---|
| TA7313AP | mono audio power amplifier, secondary catalog; nominal 0.5 W reported, conditions unverified |
| TDA7053 | stereo, 2 x 1 W catalog nominal |
| TDA7231 | mono low-power amplifier, verify suffix |
| TDA1905 | mono nominal 5 W with muting |
| UPC1316 | dual audio power amplifier |
| TDA7267 | mono nominal 2 W, distinguish TDA7267A |
| TDA2822 | dual low-voltage amplifier, distinguish M/other packages |

Power figures depend on supply, load, THD and thermal design; not predictions for 9 V. Start with low-voltage isolated current-limited DC supply and dummy resistive load. Follow exact manufacturer application circuit and PCB thermal requirements. BTL outputs must not be tied to ground or common-return headphones; use differential measurement and suitable loads. Measure DC offset, clipping, power at specified THD, idle current, noise, thermal behavior and supply sag. Compare small practice amp, stereo synth monitor and headphone amp only where output topology and loads allow. MC44603 mains supply excluded from this work.

Sources: [TA7313AP catalog](https://www.littlediode.com/components/TA7313AP.html), [TDA7053](https://dtsheet.com/doc/260133/philips-tda7053), [TDA7231A catalog](https://www.digikey.com/en/products/detail/stmicroelectronics/TDA7231A/1665057), [TDA1905 ST](https://www.st.com/resource/en/datasheet/cd00000121.pdf), [UPC1316 NEC](https://www.alldatasheetpt.com/datasheet-pdf/pdf/6671/NEC/UPC1316.html), [TDA7267](https://dtsheet.com/doc/1024635/stmicroelectronics-tda7267), [TDA2822 ST](https://www.st.com/resource/en/datasheet/tda2822.pdf).

## MP11

Soviet NPN germanium low-power audio transistor per [historical catalog](https://www.radiomuseum.org/tubes/tube_mp11.html). Extend E40/E41/E42/E46; verify suffix, polarity, pinout and limits before measuring leakage and gain. No separate experiment necessary.
