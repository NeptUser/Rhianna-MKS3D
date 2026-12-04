# 🖨️ Rihanna: impressora 3D HyperCube (MKS TinyBee)

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow) ![Marlin](https://img.shields.io/badge/Marlin-2.1.x-blue) ![PlatformIO](https://img.shields.io/badge/PlatformIO-F5822A?logo=platformio&logoColor=white)

> 🚧 **Projeto em desenvolvimento**: as configurações ainda estão sendo ajustadas.

Firmware Marlin da impressora 3D **"Rihanna"**, de estrutura **HyperCube (CoreXY)**, com placa-mãe **[MKS TinyBee v1.0](https://github.com/makerbase-mks/MKS-TinyBee)**. A TinyBee, baseada em ESP32, permite controlar a impressora pela rede, uma aplicação de Internet das Coisas (IoT) alinhada aos objetivos do Laboratório de Automação e Robótica (LAR) da UFRN.

O projeto começou no [Studio Saturn](https://github.com/StudioSaturn/MKS3D). Quando o Studio Saturn foi descontinuado, o firmware veio para este repositório para facilitar o versionamento com os novos colaboradores.

## Características

| Item | Valor |
| --- | --- |
| Cinemática | CoreXY (HyperCube) |
| Placa | MKS TinyBee v1.0 |
| Área de impressão | 240 × 240 × 200 mm |
| Nivelamento | Mesh Bed Leveling (manual) |
| Conectividade | Wi-Fi via ESP3D |

## Histórico

| Versão | Responsável | Mudanças |
| --- | --- | --- |
| Configuração inicial | [Studio Saturn](https://github.com/StudioSaturn/MKS3D) | Primeira configuração |
| Atualização 2 | [Rutileno Gabriel](https://github.com/BigLeno) | Ajustes de configuração |
| Atualização 3 (11/10/2023) | [Pedro Albuquerque](https://github.com/NeptUser) | Mesh bed leveling, UUID e correção de erros |

## Como compilar e gravar

```bash
pio run -e mks_tinybee -t upload
```

Ferramentas: [VS Code](https://code.visualstudio.com/) + [PlatformIO](https://platformio.org/). Veja também a [documentação da MKS TinyBee](https://github.com/makerbase-mks/MKS-TinyBee).

## Créditos

Baseado no firmware open source [Marlin](https://marlinfw.org/) (licença GPL-3.0, veja [`LICENSE`](LICENSE)). A documentação original do Marlin está em [marlinfw.org](https://marlinfw.org/docs/basics/introduction.html).

## Autores

| [<img src="https://avatars.githubusercontent.com/u/92885893?v=4" width=100><br><sub>Rutileno Gabriel</sub>](https://github.com/BigLeno) | [<img src="https://avatars.githubusercontent.com/u/25187825?v=4" width=100><br><sub>Luis Martins</sub>](https://github.com/luissssmartins) | [<img src="https://avatars.githubusercontent.com/u/73067899?v=4" width=100><br><sub>Pedro Albuquerque</sub>](https://github.com/NeptUser) |
| :---: | :---: | :---: |
