# Células analógicas (planejadas)

- MN320x/BL3207: driver e VGG específicos, conferir tensão e pinout. MN3205 usa encapsulamento especial; não assumir footprint/pin mapping sem desenho dimensional.
- TDA1022: alimentação e polaridade de clock próprias; não copiar diretamente circuito Panasonic. TC4427A é candidato a investigar, não circuito aprovado.
- OTA VCA: LM13700/13600, conversor V/I, controle de ganho, limites Iabc, linearização e buffer.
- MC1496 / MC1495: polarização, níveis, offset, carrier suppression e headroom.
- LF398: capacitor de hold, aquisição, droop e feedthrough; operação de sample-rate reduction sem quantização de amplitude.
- NE570/571: confirmar variante, compressão/expansão, tempos e níveis; dimensionar com base no datasheet.
- Arrays NPN: conferir pinagem, substrato, tensão e matching antes de prototipar.

Usar soquetes nos protótipos de CIs raros, fonte limitada em corrente, verificar tensões e clocks antes de inserir cada CI. Registrar versão do esquema, BOM, simulação e resultados. Nenhum KiCad publicado nesta fase porque os circuitos não foram dimensionados.
