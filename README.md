# FC36

<p align="center">
  <img src="assets/fc36-capa.webp" width="100%" alt="FC36 R12 in perspective. STM32F405 board for autonomous drones, 36 mm in diameter, designed for ArduPilot.">
</p>

<p align="center">
  <strong>Controladora de voo circular para drones pequenos</strong><br>
  <a href="#abra-no-kicad">Projeto KiCad</a> ·
  <a href="#pinagem">Pinagem</a> ·
  <a href="#arquivos-de-fabricação">Fabricação</a> ·
  <a href="LICENSE">AGPLv3</a>
</p>

A **FC36** reúne controle de voo, sensores inerciais, barômetro, registro de voo e OSD analógico em uma PCB de **Ø36 mm**. Os quatro furos M2 seguem o padrão **20 × 20 mm**. O ESC 4 em 1 é externo, com conexão por JST-SH de oito posições ou pelos pads de solda.

> **R12 · Primeiro artigo.** No KiCad 10.0.7, a unidade passou no ERC com zero ocorrências e no DRC com zero erros, zero conexões abertas e zero divergências entre PCB e esquema. O DRC registrou nove avisos de diferença em relação à biblioteca de footprints. A revisão aguarda aprovação CAM e ensaios físicos de alimentação, USB e funcionamento.

## A placa em 3D

<p align="center">
  <a href="assets/fc36-topo.webp"><img src="assets/fc36-topo.webp" width="48%" alt="Top view of the FC36, with USB-C and STM32F405."></a>
  <a href="assets/fc36-verso.webp"><img src="assets/fc36-verso.webp" width="48%" alt="Bottom view of the FC36, with regulators, OSD and ESC connector."></a>
</p>

<details>
<summary>Ver a placa em movimento</summary>

<p align="center">
  <img src="assets/fc36-perspectiva.gif" width="95%" alt="A loop of original KiCad renders of the FC36 R12 at different angles.">
</p>

</details>

## O que tem na placa

| Recurso | R12 |
| --- | --- |
| Formato | Circular, Ø36 mm, quatro furos não metalizados de Ø2,2 mm, espaçamento de 20 × 20 mm |
| PCB | Seis camadas, espessura de 1,6 mm, acabamento ENIG e montagem nas duas faces |
| Processador | STM32F405RGT6 |
| Sensores | IMU TDK IIM-42652 e barômetro Infineon DPS368 |
| Vídeo e logs | OSD analógico AT7456E e flash SPI W25Q128JV de 16 MB |
| Alimentação | Entrada projetada para 3–6S e BECs de 5 V e 9 V |
| Interfaces | USB-C, SBUS, UART, I²C e conexão para ESC com quatro sinais de motor |
| Firmware alvo | [ArduCopter 4.7.3 para SpeedyBeeF405Mini](https://firmware.ardupilot.org/Copter/stable-4.7.3/SpeedyBeeF405Mini/), pendente de validação na FC36 |

## Abra no KiCad

1. Clone este repositório ou baixe o ZIP pelo menu **Code**.
2. Abra [hardware/FC36.kicad_pro](hardware/FC36.kicad_pro) no **KiCad 10**, com as bibliotecas padrão e os modelos 3D instalados.
3. Abra [o esquema](hardware/FC36.kicad_sch) ou [o layout](hardware/FC36.kicad_pcb) pelo gerenciador do projeto. Para inspecionar a montagem no editor de PCB, abra **Exibir → Visualizador 3D**.

O esquema também está disponível em [PDF](docs/esquematico-r12.pdf). A pasta [hardware](hardware) inclui os símbolos, footprints e modelos locais usados pelo projeto.

## Pinagem

O [mapa de pinagem da R12](docs/pinagem-r12.svg) mostra os 40 pads, com o USB-C para cima nas duas vistas. Os sinais do ESC aparecem no conector J2 e nos pads correspondentes do verso.

<details>
<summary>Ver o mapa de pinagem</summary>

<p align="center">
  <img src="docs/pinagem-r12.svg" width="100%" alt="Mapa de ligação da FC36 R12 com os 40 pads identificados no topo e no verso.">
</p>

</details>

## Arquivos de fabricação

Arquivos da **placa unitária R12**, destinados à análise CAM e ao primeiro artigo.

| Arquivo | Conteúdo |
| --- | --- |
| [Gerbers e furação](fabricacao/FC36_R12_Gerbers.zip) | Seis camadas de cobre e arquivos de fabricação |
| [BOM com MPN](fabricacao/FC36_R12_BOM.csv) | Componentes e códigos de fabricante |
| [BOM JLCPCB](fabricacao/FC36_R12_BOM_JLCPCB.csv) · [CPL JLCPCB](fabricacao/FC36_R12_CPL_JLCPCB.csv) | Lista de montagem, posição e orientação dos componentes |

A especificação CAM prevê seis camadas de cobre de 35 µm e preenchimento com epóxi e capeamento das 15 vias nos pads térmicos dos dois BECs. Confira o empilhamento, as tolerâncias e a prévia da montagem com o fabricante antes do pedido. O primeiro artigo ainda precisa confirmar os dois BECs sob carga, o USB e o funcionamento em bancada.

## Licença

O projeto FC36 está sob a [GNU Affero General Public License v3.0](LICENSE). Os avisos relativos ao material de biblioteca do KiCad constam no [NOTICE](NOTICE.txt).
