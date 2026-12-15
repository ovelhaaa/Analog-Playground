# Arrays de transistores — identificação e experimentação

## Estoque

Atualização: o proprietário confirmou CA3086; outros arrays ainda podem existir, mas não serão contabilizados separadamente sem identificação. O CA3086 contém cinco NPN, três independentes e dois com emissores comuns. Substrato no pino 13; VCEO absoluto de 15 V por transistor e tensão coletor-substrato absoluta de 20 V na ficha Intersil. Não assumir que uma alimentação bipolar respeita esses limites. [Datasheet CA3086 — Intersil](https://www.alldatasheet.net/html-pdf/88768/INTERSIL/CA3086/320/1/CA3086.html). O CA3046 possui cinco NPN monolíticos, dois com emissores conectados internamente formando par diferencial e três transistores individuais. O substrato comum favorece acompanhamento térmico, mas não garante matching perfeito.

Fontes: [CA3046 — Intersil](https://www.drtube.com/datasheets/ca3046.pdf), [LM3045/LM3046/LM3086](https://s3.amazonaws.com/snapeda/datasheet/CA3046_STMicroelectronics.pdf). Descrição textual consultada; verificar diagramas e limites na revisão correspondente ao CI físico.

## Aplicações

- Ladder low-pass estilo Moog (E16): pares de transistores por estágio, fonte de corrente, realimentação para ressonância e conversor exponencial. Pode exigir vários arrays; o par de emissor comum não substitui automaticamente dois transistores independentes em qualquer posição.
- Phaser transistor ladder: investigar Tau de Jürgen Haible; conferir topologia e número de transistores.
- E20 — waveshaper diferencial: comparar array, Plessey SL360C e OTA CA3080, com níveis e ganho comparáveis. Variar drive, corrente de cauda, degeneração e offset. Capturar transferência, espectro, ruído, THD e áudio normalizado.
- E21 — conversor exponencial: avaliar VBE, tracking, espelhos de corrente e compensação térmica antes de controlar VCO/VCF. RP2040 com DAC e condicionamento CV pode fornecer controle programável.
- VCA e amplificador logarítmico: avaliar linearidade, feedthrough e faixa de corrente.

## Primeiro teste de bancada

1. Registrar marcação, fabricante, foto, encapsulamento e quantidade. Conferir pinagem e conexão do substrato.
2. Usar fonte limitada e tensão conservadora, sem aplicar ±15 V diretamente ao array. O substrato precisa ficar no potencial mais negativo permitido pelo datasheet; verificar limites de junções e dissipação, inclusive transitórios.
3. Medir VBE de cada transistor à mesma corrente e temperatura, offset diferencial e deriva após aquecimento. Não presumir que o par interno e todos os transistores isolados possuem o mesmo matching.
4. Simular e prototipar um diferencial simples; medir antes de escalar para ladder ou realimentação ressonante.

Status: ideia documentada; nenhum circuito dimensionado ou validado.

Additional confirmed arrays: CA3054 (two differential cells with current-source transistors), CA3083 (five independent NPNs, two matched at 1 mA). See [Norton Audio Lab](NORTON_AUDIO_LAB.md). Different pinout/substrate requirements; no automatic interchange.
