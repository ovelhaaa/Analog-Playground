# Catálogo de experimentos

Cada item é uma hipótese de projeto, não um circuito validado. P0 = primeiro ciclo; P1 = após blocos básicos; P2 = investigação avançada.

| ID | Experimento | Componentes | Prioridade | Principal risco |
|---|---|---|---|---|
| E01 | Clock BBD universal | RP2040-Zero | P0 | atualizações sem glitches, temporização |
| E02 | Chorus mono | BL3207/MN3207 | P0 | bias, clock feedthrough, filtros |
| E03 | VCA / mixer CV | LM13700 | P0 | corrente Iabc, headroom, distorção |
| E04 | Ring mod programável | MC1496, XR2206 ou DAC | P1 | carrier bleed, nível diferencial |
| E05 | Sample-rate reducer analógico | LF398 | P1 | aquisição, droop, hold capacitor |
| E06 | Dual BBD / Dimension-inspired | 2 x MN3207 | P1 | relação de fase, compatibilidade mono |
| E07 | Triple ensemble | 3 x MN3207/BL3207 | P1 | clocks simultâneos, mix, fase |
| E08 | TDA1022 flanger / through-zero | 2 x TDA1022 | P1 | driver e referência de tensão |
| E09 | Delay multitap Hydra-inspired | 2–4 x MN3205, NE570/571 | P2 | ruído cumulativo, headroom, filtros |
| E10 | Multimode filter | LM13700/LM13600 | P1 | estabilidade, tracking, Q |
| E11 | OTA/JFET phaser | CA3080, LM13700, JFETs | P1 | faixa CV, matching, feedback |
| E12 | PLL guitar synth | CD4046 | P1 | aquisição e perda de lock |
| E13 | Differential waveshaper | SL360C/SL362C (identity pending) | P1 | pinagem, baixa VCEO, oscilação RF |
| E14 | Polynomial waveshaper | MC1495 | P1 | offsets, escalonamento |
| E15 | Frequency shifter | 2 multiplicadores, redes em quadratura | P2 | rejeição de banda lateral |
| E16 | Ladder filter/phaser | CA3086 / CA3083 / CA3054 | P2 | matching, temperatura, disponibilidade |
| E17 | Super Robot | HT8950 | P2 | interface e clock específicos |
| E18 | Glitch echo | LF398 + MN3205 | P2 | aliasing, ganho de feedback |
| E19 | Compander caracterizado | NE570/571 | P1 | retificação, tempos, ruído |
| E20 | Comparação de pares diferenciais | array NPN, SL360C/SL362C, CA3080 | P1 | offset, THD, deriva, estabilidade |
| E21 | Conversor exponencial CV | CA3086 | P1 | compensação térmica, tracking |
| E22 | Detector seletivo de tom | LM567/LMC567 | P1 | harmônicos; janela; tempo de aquisição |
| E23 | Banco de triggers por registro | vários LM567/LMC567 + RP2040 | P2 | falsos disparos; interface lógica |
| E24 | Buffer de alta impedância / envelope hold | CA3130, LF398 | P1 | fuga; compensação; alimentação |
| E25 | Slew-rate / clipping lab | LM301, confirmar variante | P1 | estabilidade; compensação |
| E26 | Detector com portadora RF | possível SL525C | P2 | identidade; ganho; demodulação; layout |
| E27 | Delay com feedback seletivo por nota | LM567 + LM13700 + BBD | P2 | falsos disparos; ganho de loop |
| E28 | Detector espectral por bandas | BA3830; suffix pending | P1 | offset; interface; timing |
| E29 | Spectral Modulation Engine | detector espectral + RP2040 | P1 | calibração; CV; falsos triggers |
| E30 | EQ analógico de cinco bandas | LA3600 | P1 | headroom; Q; ruído |
| E31 | EQ analógico programável | LA3600 + controle resistivo | P2 | limites dos digipots; transientes |
| E32 | Feedback espectral de delay | LA3600 + MN3205 + LM13700 | P2 | estabilidade da malha |
| E33 | Dynamic bandwidth lab | LM1894N | P1 | detector; sensitivity; headroom |
| E34 | DNR para BBD | LM1894N + MN3205 | P1 | pumping; feedback stability |
| E35 | dbx compander lab | AN6291 | P1 | access to encode/decode; tracking |
| E36 | Vintage preamp comparison | TA7063P / LA3161 / BA301 | P1 | bias; noise; clipping |
| E37 | JFET characterization fixture | RP2040 + DAC/ADC | P1 | precision; negative gate bias |
| E38 | Matched JFET phaser | 2N5951 / BF244 / measured sets | P1 | matching; VCR linearity |
| E39 | JFET preamp and saturation | J201 / BF245 / MPF102 / 2SK117 / 2SK170 | P1 | individual bias; headroom |
| E40 | Germanium characterization fixture | RP2040 + DAC/ADC + Ge BJTs | P1 | leakage; temperature; polarity |
| E41 | Rangemaster component profiles | OC42 / 2SA101/102 / Ge BJTs | P1 | bias; source impedance |
| E42 | Fuzz selection and bias lab | Ge NPN/PNP | P1 | matching; leakage; thermal drift |
| E43 | Programmable germanium bias | Ge BJT + DAC/CV | P2 | DC transients; safe bias |
| E44 | Germanium physical modeling | measured curves + DSP | P2 | parameter identifiability; validation |
| E45 | Metal-can silicon fuzz comparison | BC107/108/109; BCY58IX; 2N2369 | P1 | individual gain; bias; RF oscillation |
| E46 | Hybrid Ge/Si fuzz | Ge NPN or PNP + same-polarity Si | P1 | VBE mismatch; bias; thermal drift |
| E47 | Vintage op amp comparison | CA307S / LM301 / CA3130 | P1 | different compensation; supply; stability |
| E48 | Dual differential waveshaper | CA3054 / CA3083 | P1 | current bias; substrate; stability |
| E49 | Norton waveshaper and function generator | LM3900 | P1 | input currents; calibration |
| E50 | Programmable Norton filter | LM359 | P1 | compensation; RF stability |
| E51 | Parallel spectral CV | BA3830 + CD4051 / OTA | P1 | high impedance loading; reset; voltage scaling |
| E52 | Tape preamp and EQ comparison | TDA1522 / TA7784 / LA3161 | P1 | equalization; bias; clipping |
| E53 | Small amplifier lab | TDA7053 / TDA2822 / TDA1905 and others | P1 | thermal; BTL; load |
| E54 | Dual Robot stereo / cascade | 2 x HT8950 | P1 | clock; mode transitions; output conditioning |

Novos experimentos: [Metal Can Lab](METAL_CAN_LAB.md).

Novos experimentos: [Germanium Lab](GERMANIUM_LAB.md).

Novos experimentos: [Vintage audio ICs and JFET Lab](JFET_AND_DYNAMICS.md).

Novos experimentos: [Spectral sensing and analog EQ](SPECTRAL_CONTROL.md).

Detalhamento e critérios: [Tone detection, op amps and Plessey](VINTAGE_SIGNAL_ICs.md).

## Combinações

- Hydra analógico: MN3205 em cascata, taps com buffers e filtros, mixer e feedback selecionável. Quatro CIs a 20,48 kHz dão cerca de 400 ms nominais, assumindo a convenção de clock por fase e 4096 estágios por CI. Não pressupõe companding ideal em todos os taps: estudar cada percurso.
- Ensemble para P4my: três linhas, LFO lento e rápido em fases distribuídas, mix estéreo ajustável. Comparar compatibilidade mono.
- Through-zero: uma referência atrasada e uma linha modulada que cruza o atraso de referência; testar cancelamento e polaridade. Não confundir dry direto com referência atrasada.
- Spectral feedback: ring modulator ou sample & hold no feedback de um BBD, com limite de ganho e mute de segurança.
- OTA multimode: usar as saídas de múltiplos polos em combinações ponderadas; começar com dois polos, depois quatro.
- Ladder de transistores: começar com caracterização dos pares e um estágio, depois filtro ressonante e controle CV. Ver [arrays](TRANSISTOR_ARRAYS.md).

- Dual Robot: [HT8950 research and experiments](HT8950_LAB.md).
