# Analog Playground

**Real analog circuits. Programmable control. Open-ended musical experiments.**

Laboratório de efeitos e síntese analógica baseado em componentes disponíveis em bancada, com controle digital opcional (RP2040/RP2350). O objetivo é construir, medir, ouvir e documentar circuitos reutilizáveis — não projetar imediatamente um multiefeitos completo.

## Explore

- [Inventário de componentes](inventory/components.csv) — estoque declarado, sem presumir quantidades desconhecidas.
- [Catálogo de experimentos](docs/EXPERIMENTS.md) — ideias, dependências e prioridade.
- [Arquitetura modular](docs/ARCHITECTURE.md) — áudio, alimentação, clocks e CV.
- [Roadmap](docs/ROADMAP.md) — etapas verificáveis.
- [SL360C / SL362C](docs/SL360C.md) — comparação e identificação pendente.
- [Arrays de transistores](docs/TRANSISTOR_ARRAYS.md) — identificação e propostas de experimentos.
- [Detectores de tom, operacionais vintage e SL525C](docs/VINTAGE_SIGNAL_ICs.md) — pesquisa e experimentos E22–E27.
- [Controle espectral e EQ analógico](docs/SPECTRAL_CONTROL.md) — experimentos E28–E32.
- [Dinâmica vintage e JFET Lab](docs/JFET_AND_DYNAMICS.md) — E33–E39, caracterização e comparação de circuitos.
- [Germanium Lab](docs/GERMANIUM_LAB.md) — E40–E44, caracterização, fuzz, booster e modelagem física.
- [Metal Can Lab](docs/METAL_CAN_LAB.md) — E45–E47, silício vintage, germânios adicionais, CA307S.
- [Norton & Vintage Audio Lab](docs/NORTON_AUDIO_LAB.md) — E48–E53, arrays, Norton, BA3830 e amplificadores.
- [Dual Robot — HT8950](docs/HT8950_LAB.md) — E17/E54, processamento lo-fi e controle digital.
- [Referências](docs/REFERENCES.md) — documentação a consultar.
- [Firmware: M1](firmware/README.md) — especificação do gerador de clocks.
- [Hardware](hardware/README.md) — critérios de projeto de células analógicas.
- [Protocolo de experimentos](experiments/TEMPLATE.md).

## Primeiro experimento

RP2040-Zero → gerador PIO bifásico → driver compatível → BL3207 ou MN3207 → filtros e mixer. Começar com clock fixo, qualificar a célula, depois modular. Preservar BBDs raros até validar alimentação, driver e pinagem.

## Status

M0: documentação inicial. Nenhum circuito, firmware ou PCB é apresentado como implementado ou validado. Quantidades aproximadas e referências ainda pendentes estão marcadas. Licenciamento a critério do proprietário.
