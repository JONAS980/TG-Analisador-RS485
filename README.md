# Analisador de infraestrutura de rede Modbus RTU sobre RS-485

Trabalho de Graduação do curso de Tecnologia em Automação Industrial da Fatec Tatuí "Prof. Wilson Roberto Ribeiro de Camargo", apresentado na Mostra de TG em 30 de novembro de 2026.

- **Autor:** Jonas Cristovão da Rocha
- **Orientador:** Prof. Esp. Edson Ferreira Portela

## Acesso rápido

| Material | Link |
|---|---|
| Página do trabalho (resumo e resultados) | https://jonas980.github.io/TG-Analisador-RS485/ |
| Trabalho completo (PDF) | [Analisador_RS485_TG.pdf](Analisador_RS485_TG.pdf) |
| Slides da Mostra de TG (PDF) | [Apresentacao_Mostra_TG.pdf](Apresentacao_Mostra_TG.pdf) |

## O que é o trabalho

Um instrumento portátil para verificar redes Modbus RTU sobre RS-485, com três funções:

- medir o sinal elétrico entre as linhas A e B;
- localizar falha no cabo por refletometria no domínio do tempo;
- conferir o tráfego Modbus gerado por um módulo ligado na outra ponta da malha.

O sistema tem dois módulos e um aplicativo:

| Parte | Componentes | Função |
|---|---|---|
| Módulo analisador | ESP32-P4, receptor AD8130, conversor AD9226 (12 bits, 40 MSPS) e injetor de pulso | captura o sinal e aplica o pulso de reflexão |
| Módulo injetor | ESP32-WROOM-32U e transceptor MAX485 | gera tráfego Modbus conhecido |
| Rádio | LoRa, faixa de 433 MHz | leva a configuração do ensaio entre os módulos |
| Aplicativo | Android, ligado ao analisador por Wi-Fi | opera o instrumento e mostra o resultado |

## Resultados dos ensaios

| Ensaio | Resultado |
|---|---|
| Escala de tensão, conferida com multímetro | erro de até 3 % entre 0 V e 5 V, nas duas polaridades |
| Tráfego Modbus a 9.600 bps | níveis de +1,50 V a −1,36 V; diagrama de olho com 92 % de abertura |
| Teste de reflexão | ponta aberta, curto-circuito e terminação de 120 Ω distinguidos |
| Distância até a ponta aberta | cabo de 18,5 m indicado a 16,2 m (média de 8 disparos) |
| Rádio em ambiente industrial | 180 quadros em 763 s, nenhum corrompido; 34,7 % do tempo em zonas de sombra |

Limitações: os ensaios foram feitos com um cabo, em bancada, com montagem provisória em placa perfurada. O ensaio comparativo com o procedimento tradicional de inspeção não foi executado. A placa de condicionamento de sinal e a placa única foram projetadas, mas não fabricadas.

## Conteúdo do repositório

| Arquivo | Conteúdo |
|---|---|
| `index.html` | página do trabalho, aberta pelo QR code do banner |
| `img/` | figuras, fotos da montagem e telas do aplicativo |
| `Analisador_RS485_TG.pdf` | texto completo do Trabalho de Graduação |
| `Apresentacao_Mostra_TG.pdf` | slides da apresentação |

O código-fonte dos firmwares e do aplicativo não faz parte deste repositório.

Figuras e fotos: o autor (2026).
