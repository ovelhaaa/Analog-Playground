# Arquitetura modular — rascunho

## Princípio

O áudio permanece analógico por padrão. O RP2040 controla clocks, gates, CV, MIDI e presets. Módulos como HT8950 são exceções digitais deliberadas. Sem ADC/DAC de áudio obrigatório; DAC de controle é opcional.

```mermaid
flowchart TD
  MCU[RP2040-Zero] --> PIO[PIO: clocks e triggers]
  MCU --> CV[DAC externo ou PWM filtrado]
  MCU --> ROUTE[GPIO: roteamento]
  PIO --> DRIVER[Drivers específicos]
  DRIVER --> BBD[BBD]
  CV --> OTA[OTA / VCA / filtros]
  ROUTE --> SWITCH[Chaves ou relés]
  IN[Entrada de instrumento] --> BUF[Buffer e adaptação de nível]
  BUF --> BBD
  BUF --> OTA
  BBD --> MIX[Mixer e saída]
  OTA --> MIX
```

## Contratos preliminares

- Áudio: referência e amplitude acordadas por módulo; interface AC-coupled quando necessário. Definir headroom antes de escolher o nível de barramento.
- CV: domínio lógico de 0–3,3 V separado do CV analógico; condicionamento e conversão V/I para OTAs. Não injetar GPIO/PWM diretamente em Iabc.
- Clock: par de sinais lógicos por linha, referência de terra definida, conversão de nível junto ao BBD; perfil específico por componente, inclusive estado de repouso e timing.
- Alimentação: avaliar ±12 V ou ±15 V para bancada e trilhos locais de baixa tensão. A tensão do barramento NÃO é a tensão admissível de todos os CIs. MAX1044 só após orçamento de corrente, ruído e frequência de chaveamento.
- Roteamento: patchbay manual primeiro; switches e VCAs depois. CD4051 só com tensões, resistência e headroom compatíveis.
- Layout: desacoplar localmente, controlar caminhos de retorno, manter clocks longe de entradas de alta impedância; medir diafonia e batimentos.

Sem pinout de conector definitivo antes de validar os níveis reais das primeiras células.
