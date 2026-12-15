# M1 — BBD Clock Engine (especificação, não implementado)

Alvo inicial: RP2040-Zero, Pico SDK C/C++. Dois clocks bifásicos independentes, uma state machine PIO por linha; arquitetura escalável para quatro. Sugestão preliminar: GP2/3 e GP4/5. Confirmar pinout da placa.

## Requisitos

- Sem bit-banging; fases em hardware, temporização e polaridade por perfil.
- Atualizar frequência em fronteiras de ciclo completas; investigar estratégia PIO/FIFO/DMA ou PWM. Não assumir que alteração assíncrona de divisor garante ausência de glitches.
- Manter estado seguro em boot/reset, perda de comando e parada, com pull resistors/enable no driver quando necessário.
- Perfil: número de estágios, faixa de frequência validada, definição da frequência (por fase), polaridade, timing e estado idle, origem dos dados e status de validação. Não tratar dead time como universal.
- Relação nominal a clock constante: delay_ms = stages / (2 * frequency_kHz). Em modulação dinâmica o atraso depende também do histórico do clock; não prometer equivalência exata a uma linha digital variável.
- Perfis iniciais TDA1022, MN3205, MN3207, BL3207: limites somente após conferir os datasheets exatos. BL3207 não assume todos os limites do MN3207.
- Comandos de diagnóstico USB serial: status, clock fixo, sweep, start/stop. Rejeitar valores inválidos, registrar frequência real calculada.

## Testes

Testes de host para fórmula, limites, valores não finitos, transições e quantização. Bancada sem BBD: medir frequência, duty, polaridade, não sobreposição quando exigida, pulsos mínimos, jitter, mudanças sob carga, estado de startup/reset e independência dos canais. Depois repetir no driver com carga representativa e só então instalar o BBD. Guardar capturas e resultados.
