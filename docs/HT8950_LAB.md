# Dual Robot — HT8950

Stock confirmed: two HT8950. Holtek [datasheet rev. 1.10, 2006](https://cdn.sparkfun.com/assets/b/8/3/8/0/8950v110.pdf), pp. 1, 3–5; mode table on p. 4 visually verified. HT8950 DIP18 has direct mode inputs SW0–SW2; HT8950A DIP16 lacks them. Confirm physical package before wiring.

Nominal 8-bit ADC/DAC, 8 kHz sampling, SRAM, 2.4–4 V supply, Robot and vibrato. AUDIO is a current-output DAC requiring suitable analog conversion and filtering. Use regulated 3.3 V supply and verify logic thresholds, bias, signal amplitude and ground. Buffer high-impedance instrument input. Do not feed pedal 9 V into the chip. Use the manufacturer's oscillator and application circuit first; external clock control is a hypothesis requiring electrical verification.

## E17 Super Robot
Direct mode table (SW2 SW1 SW0): 110 = 2; 101 = 8/5; 100 = 4/3; 011 = 1; 010 = 8/9; 001 = 4/5; 000 = 2/3. 111 enables button stepping; ROB and VIB are separate triggers. These are nominal speed/pitch ratios, not all equal-tempered intervals. Measure pitch, latency, artifacts, output level and transitions. Compare stock oscillator before clock experiments. Mode automation through RP2040, presets and sequenced switching. Avoid clicks with mute or crossfade.

## E54 Dual Robot
Two independent buffered channels, each HT8950 with its own clock and mode. Parallel wet/dry mix, stereo outputs or cascade. Try ratio 2/3 left and 4/3 right, octave up on one channel and normal/robot on the other, or slow mode switching. The 2/3 and 4/3 ratios differ by exactly an octave nominally. Stereo and cascade are experimental, not phase-coherent high-fidelity pitch shifting. Optional LM13700 mixers and BBD feedback after qualification; bound loop gain and provide mute. Compare independent clocks, artifacts, noise, latency and musical recordings. Preserve one device during single-chip bring-up.
