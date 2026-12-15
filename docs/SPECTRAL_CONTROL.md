# Spectral sensing and analog equalization

Status: propostas de pesquisa; hardware e firmware não implementados. O proprietário confirmou LA3600 e BA3830 (sufixo pendente). BA3830 é o candidato prioritário ao sensor anteriormente não identificado. MSGEQ7 e BA3834 são alternativas de referência, não estoque confirmado. Ver atualização ao final.

## E28 — Spectral sensor

[MSGEQ7 datasheet, MSI, maio 2011](https://cdn.sparkfun.com/datasheets/Dev/Arduino/Shields/MSGEQ7_5-11.pdf): sete bandas nominais (63, 160, 400, 1000, 2500, 6250, 16000 Hz), saída DC multiplexada de pico, não sete saídas de áudio. Alimentação 2,7–5,5 V; melhor desempenho indicado a 5 V. A 5 V, saída pode superar 3,3 V; adaptar sinal ao ADC do RP2040 e verificar limiares RESET/STROBE. Referência interna de terra não é VSS. Observar timing da página 4: reset >=100 ns, reset-to-strobe >=72 us, pulse >=18 us, strobe-to-strobe >=72 us, settling >=36 us sob carga especificada. A leitura reduz o nível retido em aproximadamente 10% a cada leitura de canal; controlar cadência para obter decaimento repetível. Frequências centrais acompanham oscilador; estudar clock e limites antes de alterar RC. Não assumir que a mesma interface serve ao BA383x.

[ROHM BA3834S/F](https://dtsheet.com/doc/205901/rohm-ba3834s): sete bandas com saída serial por divisão temporal. BA3830S tem 6+1 bandas e saída de indicação de gravação. Confirmar marcação, encapsulamento, pinagem e interface antes de alimentar. 

Bancada: senoides em cada centro, sweep, matriz banda x frequência, offset, saturação, attack/release dependente da leitura, repetibilidade, ruído e níveis. Calibrar por banda, normalizar e suavizar; comparar com envelopes de filtros digitais em bancada, sem exigir ADC de áudio no pedal final.

## E29 — Spectral Modulation Engine

Buffer de guitarra alimenta ramo de áudio analógico e detector espectral. RP2040 lê envelopes, calibra offset/ganho, calcula macro-controles, suaviza CV e mapeia para clock de BBD, Iabc via conversor V/I, cutoff, mix e feedback. Saídas DAC/CV e drivers específicos são necessários. Começar com três macrobandas (grave/médio/agudo), mapeamento independente, limites e mute de feedback. Testar notas, acordes, ruído, saturação do detector e resposta musical. Não alegar identificação polifônica de notas nem separação espectral do áudio.

## E30 — LA3600 Graphic EQ

[Sanyo LA3600, ENN1513D](https://radio-hobby.org/uploads/datasheets/la/la3600.pdf), pp. 1–4: EQ mono de cinco bandas, DIP16, 5–15 V, 8 V recomendados, boost/cut típico ±10 dB, THD típica 0,03% (1 kHz, Vo=1 V), Icc típico 5 mA, nas condições do fabricante. Frequência central por capacitores externos; circuito exemplo usa potenciômetros 100 kΩ. Fórmula f0 = 1/(2*pi*sqrt(C1*C2*1.2k*68k)); relação entre capacitores também afeta resposta, validar Q e tolerâncias. Propostas de centros guitarra 100/250/630/1600/4000 Hz; baixo 50/125/315/800/2500 Hz. São alvos, não valores calculados de componentes. Buffer de entrada para captadores, medir resposta flat, boost/cut, headroom, THD e ruído. Dois CIs podem formar EQ estéreo ou multibanda em cascata, se disponíveis.

## E31 — Programmable analog EQ

Avaliar substituição dos controles LA3600 por potenciômetros digitais ou redes resistivas chaveadas. Verificar tensão em TODOS os terminais analógicos, resistência de wiper, polarização DC, faixa, ganho e ruído de comutação. Não ligar um digipot de 3,3 V a um circuito de 9 V sem garantir limites. Começar com resistores fixos, depois automação de uma banda, medir resposta e transientes. Presets e interpolação somente se hardware permitir; mute ou crossfade em mudanças se necessário.

## E32 — Spectral feedback

EQ LA3600 no caminho de feedback de MN3205 e VCA LM13700 controlado por envelopes de banda (E28/E29). Diferenciar EQ estático de alteração dinâmica do ganho global da malha; não implica controle independente por banda sem estágios adicionais. Limitar ganho em toda a faixa de frequências e em todas as posições de EQ; testar estabilidade, saturação, silêncio e desligamento. Começar com feedback baixo e mute.

## Famílias AN / TA / BA

Relato de vários CIs de áudio sem códigos completos. Prefixos frequentemente associados a Matsushita/Panasonic (AN), Toshiba (TA) e ROHM (BA), mas não garantem fabricante nem função. Identificar marcação completa, sufixo, fabricante, encapsulamento, quantidade e datasheet. Buscar preamps, ALC/AGC, VCAs, tone control, filtros, Dolby/noise reduction (dependente de modelo), switches, headphone amps e power amps. Não registrar exemplos hipotéticos como estoque confirmado. Referência inicial [Panasonic selection guide 1990](https://manuals.plus/m/ab85748fa40203a445a25f3eb87ce4f9a622bbabd32e56379b24d7d8f6e7450e).

## Update — BA3830 confirmed by owner (suffix pending)
[ROHM BA3830S original datasheet](https://media.digikey.com/pdf/Data%20Sheets/Rohm%20PDFs/BA3830S.pdf), printed pp. 583–585; block diagram and electrical table visually checked. Six parallel BPF+detector outputs, pins 17–12; centers 63, 150, 330, 1000, 3300, 10000 Hz nominal; pin 11 separate REC LEVEL detector, not seventh spectral band. Supply recommended 4.5–8 V; 3.8 mA typical at 5 V, Q=4.5, 4.2 V typical maximum band output at specified test level, 4.8 V REC LEVEL. Test conditions include 10 MΩ load, so use high impedance buffers and characterize loading. CD4051 can multiplex conditioned outputs into RP2040 ADC with safe voltage scaling and settling; alternatively use external ADC or independent analog CV conditioning. Verify switch supply/logic levels and reset timing. Do not apply MSGEQ7 reset/strobe sequence or treat outputs as raw band audio. E28/E29 prioritize this part; E51 compares direct analog CV with MCU modulation. Datasheet pin labels not a complete wiring plan.
