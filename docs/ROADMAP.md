# Roadmap

- M0 — inventário e arquitetura: identificar encapsulamentos e modelos exatos, registrar referências e disponibilidade. Estado inicial: em andamento.
- M1 — BBD clock engine: PIO, perfis, clock fixo e sweep, dois canais independentes inicialmente; testar quatro GPIOs no analisador lógico antes de ligar driver.
- M2 — primeira célula analógica BL3207/MN3207: fonte e driver validados sem CI, bias, filtros, atraso medido, sweep sem artefatos excessivos; comparar SNR e resposta.
- M3 — musicalidade: LFOs em atraso, sincronização, tap tempo, suavização, presets e proteção de limites. Testar chorus com instrumento.
- M4 — módulos VCA e ring mod: LM13700, MC1496; CV e ganho de áudio caracterizados. LF398 e caracterização de pares diferenciais como experimentos paralelos.
- M5 — dual/triple BBD: ensemble e estéreo; quantificar batimentos, feedthrough e cancelamento mono. TDA1022 somente após revisão elétrica dedicada.
- M6 — delay longo e compander: MN3205 com NE570/571, medir cada estágio, depois multitap. Limitar feedback e evitar saturação acidental.
- M7 — matriz de modulação e roteamento: presets, MIDI, CV, interface; só após células independentes qualificadas.

Cada etapa fecha com evidência de bancada e documentação dos defeitos conhecidos; protótipo funcional não equivale a produto validado.
