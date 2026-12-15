# Detectores de tom, operacionais vintage e Plessey

Status: pesquisa de documentação; nenhum circuito dimensionado, simulado ou medido. Confirmar marcações e diagramas de encapsulamentos metálicos antes de energizar.

## LM567 / LMC567 — E22, E23, E27

Detectores PLL de tom com saída lógica ativa em detecção. O LM567 bipolar e LMC567 CMOS são funcionalmente semelhantes, mas a frequência do oscilador interno do LMC567 é duas vezes a frequência central de detecção; não trocar automaticamente os componentes RC. LMC567 especificado para 2–9 V. Confirmar variante, saída, pull-up para 3,3 V e níveis seguros para o MCU, inclusive na partida. Fontes: [LM567](https://www.ti.com/product/LM567C), [LMC567](https://www.ti.com/product/LMC567).

E22: testar uma senoide em 110 Hz, sweep de frequência e amplitude, largura de janela, tempo de lock/release e histerese por software. Depois testar guitarra, harmônicos, ruído e decaimento. E23: banco E2/A2/D3/G3 (82,41/110/146,83/196 Hz, A4=440), buffers e filtros conforme necessário, saídas separadas para GPIO; medir matriz de falsos positivos e atraso. Não alegar detecção polifônica nem identificação inequívoca de corda. E27: mapear gates para CV de LM13700 no feedback do delay; suavizar CV e limitar ganho de malha, manter mute de segurança. Aplicações: alteração de timbre por registro, modulação acionada por notas, sustain seletivo como hipótese.

## CA3130 — E24

[Renesas CA3130](https://www.renesas.com/en/products/ca3130): BiMOS, entrada MOSFET, saída CMOS, GBW 15 MHz, corrente de entrada típica 5 pA a 15 V, alimentação total 5–16 V. Não conectar diretamente a ±12/±15 V. Conferir compensação externa, common-mode, carga, ESD e pinagem da variante.

Prototipar buffer de piezo e envelope peak-hold; comparar com buffer convencional. LF398 pode ser usado para amostragem comandada. Medir droop por segundo, tempo de aquisição, ruído, offset e recuperação. Fugas de PCB, capacitor e chave podem dominar. Não pressupor que um buffer externo melhora automaticamente o hold interno do LF398.

## LM301 — E25

[TI LM301A](https://www.ti.com/product/LM301A-N-MIL) admite compensação externa convencional de 30 pF; confirmar se os CIs físicos são LM301 ou LM301A e suas fichas. Explorar clipping e limitação de slew rate com ganhos fechados conhecidos e compensação estável. Medir resposta, overshoot, oscilação, THD vs amplitude/frequência, recuperação de clipping e comparar com LM308 se disponível. Não assumir intercâmbio de pinagem/compensação em pedais RAT nem equivalência sonora.

## Plessey SL525C — E26

Identificação provisória: usuário lembra SLC525. O [manual Plessey 1980](https://manuals.plus/m/812a06dd9796180ebed526dcf07ed4092005f15c3081f64d5d3c3905b2d48baa) descreve SL525C como estágio de FI para detecção logarítmica sucessiva, faixa central de aplicação 10–60 MHz, ganho intermediário típico de 12 dB e ensaio a 6 V. Isso não significa que seja um amplificador logarítmico completo de áudio, nem que a resposta em banda base esteja garantida.

Prioridade baixa: primeiro confirmar identidade, pinagem, limites e topologia do detector. Se viável, investigar detecção de envelope em portadora modulada em bancada, com baixa potência e sem emissão intencional; caracterizar transferência, faixa dinâmica, linearidade após demodulação e ruído. Comparar custo/complexidade com envelope follower convencional e NE570/571. Não sugerir ligação direta a guitarra até conhecer resposta e bias.

## CA3086

Modelo confirmado; ver [arrays](TRANSISTOR_ARRAYS.md). E16/E20/E21 permanecem como experimentos de ladder, saturação e conversão exponencial.
