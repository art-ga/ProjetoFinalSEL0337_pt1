# Caracterização de Sistemas Embarcados: Sonoff Basic R2

**SEL0337 – Projetos em Sistemas Embarcados · EESC/USP**
**Projeto Final – Parte 1**

| Integrante | Nº USP |
|---|---|
| Antonio Rosa Galindo | 15440868 |
| Gustavo Breda Coelho | 14746742 |

---

## Sumário

1. [Atendimento aos critérios de avaliação](#1-atendimento-aos-critérios-de-avaliação)
2. [Seleção do produto](#2-seleção-do-produto)
3. [Descrição geral do produto](#3-descrição-geral-do-produto)
4. [Características técnicas detalhadas](#4-características-técnicas-detalhadas)
5. [Validação científica](#5-validação-científica)
   - [Artigo 1 – Tecnologia central (SoC Wi-Fi ESP8266)](#artigo-1--tecnologia-central-soc-wi-fi-esp8266)
   - [Artigo 2 – Aplicação (automação residencial com interruptores Wi-Fi)](#artigo-2--aplicação-automação-residencial-com-interruptores-wi-fi)
6. [Considerações finais](#6-considerações-finais)
7. [Referências bibliográficas](#7-referências-bibliográficas)

---

## 1. Atendimento aos critérios de avaliação

| Critério do roteiro | Onde é atendido | Principais fontes |
|---|---|---|
| **(i)** Descrição geral de um produto de mercado que incorpora um sistema embarcado | Seções 2 e 3 | Manual do fabricante [1], registro FCC [2], ficha comercial [3] |
| **(ii)** Descrição detalhada com referências bibliográficas confiáveis | Seção 4 (12 categorias de características) | Datasheet do SoC [4], FAQ de segurança do fabricante do chip [5], manual [1], FCC [2], documentação técnica Tasmota/ESPHome [6], [7] |
| **(iii)** Validação científica por meio de artigos | Seção 5: 2 artigos revisados por pares (tecnologia + aplicação), cada um com base, termos de busca, refinamento, referência IEEE e ABNT, resumo e análise crítica | [8] (IEEE Xplore), [9] (Web of Science/Scopus) |

**Hierarquia de fontes adotada.** As especificações vêm prioritariamente de documentos **primários**: o manual do fabricante do produto, o datasheet do fabricante do chip e o registro público da FCC (agência reguladora de telecomunicações dos EUA). Fontes comunitárias (Tasmota, ESPHome) entram **apenas** para detalhes de placa que o fabricante não publica, como o mapeamento de pinos, e foram cruzadas entre si.

---

## 2. Seleção do produto

O produto escolhido é o **SONOFF BASICR2**, interruptor inteligente Wi-Fi de um canal fabricado pela Shenzhen Sonoff Technologies Co., Ltd. (antiga ITEAD Studio). A escolha segue as recomendações do roteiro:

| Recomendação do roteiro | Como o produto atende |
|---|---|
| Produto real, de mercado | Vendido mundialmente desde 2018 e ainda em catálogo de distribuidores em 2026, com preço de atacado em torno de US$ 6 [3]. Certificado FCC [2] e com declaração de conformidade com a Diretiva europeia de equipamentos de rádio 2014/53/UE [1] |
| Documentação disponível | Manual do fabricante, registro FCC com fotos internas e relatório de ensaio [2], datasheet público do SoC [4] e documentação aberta da comunidade de firmware livre [6], [7] |
| Preferência por produtos de gerações anteriores | O BASICR2 já tem sucessor na linha (BASICR4), e o próprio SoC, o ESP8285, está classificado pela Espressif como **NRND** (*not recommended for new designs*) [4] |
| Arquitetura que permita identificar os componentes | Hardware deliberadamente simples, com **um único chip principal**, o que permite caracterizar cada bloco com segurança |

---

## 3. Descrição geral do produto

| Item | Descrição | Fonte |
|---|---|---|
| **Nome / modelo** | SONOFF BASICR2 – *Wi-Fi Smart Switch* | [1], [2] |
| **Fabricante** | Shenzhen Sonoff Technologies Co., Ltd. (Shenzhen, China) | [2] |
| **Função principal** | Ligar e desligar remotamente uma carga elétrica de corrente alternada, por meio de um relé controlado via Wi-Fi | [1] |
| **Funções secundárias** | Agendamentos, cenas e automações no aplicativo eWeLink; controle por assistentes de voz (Amazon Alexa, Google Assistant); controle em rede local (LAN); acionamento manual por botão; definição do estado do relé ao energizar (*power-on state*) | [1], [3] |
| **Aplicações típicas** | Automação de iluminação (luminárias de teto, fitas de LED), ventiladores, bombas e outros aparelhos de até 10 A, instalados em série com a alimentação da carga | [1] |
| **Segmento de mercado** | Consumo / casa inteligente (*smart home*) de baixo custo e entusiastas DIY. O mesmo dispositivo também é anunciado para escritórios, hotéis e hospitais | [3] |
| **Instalação** | Bornes de entrada (L, N) e saída (L, N); o produto fica dentro do forro, atrás da luminária ou na caixa de passagem | [1] |

### 3.1 Ilustração

![Diagrama de blocos do Sonoff Basic R2](img/diagrama_blocos_sonoff.svg)

*Figura 1 – Diagrama de blocos do Sonoff Basic R2, elaborado pelo grupo a partir de [1], [4] e [6]. Os blocos em vermelho estão ligados à rede elétrica.*

Fotos oficiais externas e **internas** da placa estão públicas no registro FCC do produto [2] (*External Photos* e *Internal Photos*). Recomenda-se consultá-las junto com a Figura 1.

### 3.2 Especificações do fabricante

| Parâmetro | Valor | Fonte |
|---|---|---|
| Entrada | 100–240 V CA, 50/60 Hz, 10 A | [1] |
| Saída | 100–240 V CA, 50/60 Hz, carga máx. 10 A (2200 W) | [1], [3] |
| Wi-Fi | IEEE 802.11 b/g/n, **somente 2,4 GHz** | [1] |
| Faixa de operação de RF | 2412–2472 MHz (versão internacional) / 2412–2462 MHz (registro FCC, EUA) | [1], [2] |
| Potência de transmissão declarada | 14,43 dBm (802.11b), 11,94 dBm (802.11g), 11,96 dBm (802.11n HT20) | [1] |
| Material do invólucro | Policarbonato com classificação de inflamabilidade V0 | [1] |
| Dimensões | 88 × 39 × 24 mm | [1] |
| Plataformas do app | Android e iOS (eWeLink) | [1] |
| Certificações | FCC Parte 15C, ID **2APN5BASICR2**; Diretiva 2014/53/UE; RoHS | [1], [2], [3] |

---

## 4. Características técnicas detalhadas

### 4.1 Unidade de processamento

| Item | Valor | Fonte |
|---|---|---|
| **Tipo** | **SoC (System on Chip)** que integra CPU, memórias, rádio Wi-Fi e periféricos. Funcionalmente é um **microcontrolador** com rádio: não tem MMU e não roda SO de propósito geral | [4] |
| **Componente** | Espressif **ESP8285** (variante N08, com 1 MB de flash embutida) | [4], [6] |
| **Arquitetura** | CPU **Tensilica L106**, RISC de 32 bits | [4] |
| **Clock** | Até **160 MHz** (80 MHz é o padrão nos SDKs); cristal externo de 24–52 MHz | [4] |
| **Encapsulamento** | QFN32, 5 × 5 mm; tensão de operação 2,7–3,6 V; temperatura –40 a 85 °C | [4] |
| **Plataforma** | **Placa dedicada**: o SoC é soldado diretamente na PCB principal, junto com a fonte, o relé e a antena impressa. Não é SBC nem CoM | [2] (fotos internas), [6] |

A troca do ESP8266 + flash externa (Sonoff Basic original) pelo ESP8285 com flash no encapsulamento ocorreu numa revisão da placa por volta de novembro de 2018. A placa nova traz a serigrafia "Sonoff RF R2 POWER V1.0" [6].

### 4.2 Memória

| Tipo | Detalhe | Fonte |
|---|---|---|
| **RAM** | **SRAM estática interna**. Com o SDK RTOS e o dispositivo conectado a um roteador (modo *station*), ficam **menos de 75 kB** disponíveis para heap e dados da aplicação | [4] |
| **Flash** | **1 MB de flash SPI embutida** no encapsulamento (modo Dual SPI), que guarda programa e configurações | [4] |
| **ROM** | ROM interna com o *bootloader* de primeiro estágio, que permite a gravação via UART | [6] |
| **EEPROM** | Não há EEPROM física. Credenciais Wi-Fi e o estado do relé ficam em setores reservados da própria flash | [4], [5] |

### 4.3 Sistema operacional

**Bare metal / sem SO de propósito geral.** O firmware de fábrica é proprietário e roda sobre o SDK da Espressif: a pilha Wi-Fi/TCP-IP do fabricante do chip e a aplicação do cliente eWeLink. A Espressif oferece duas bases: o *NONOS SDK* (laço principal + *callbacks*) e o *ESP8266_RTOS_SDK*, baseado em **FreeRTOS** [4]. Como o firmware de fábrica é fechado, não é possível afirmar qual delas a SONOFF usa. Firmwares abertos instaláveis no produto (Tasmota, ESPHome) usam o *core* Arduino para ESP8266, sem RTOS exposto à aplicação [6], [7].

### 4.4 Interfaces de comunicação com fio

| Interface | No SoC [4] | Uso no produto |
|---|---|---|
| **UART** | 2 (UART0 completa; UART1 só TX, para log) | UART0 exposta em furos de serviço ao lado do botão: **3V3** (pino quadrado), **RX (GPIO3)**, **TX (GPIO1)**, **GND**. Usada para gravação e depuração [6] |
| **SPI** | 1 SPI + 1 HSPI | Uso **interno**: liga a CPU à flash embutida |
| **I²C** | 1, implementada em software (até 100 kHz) | Não utilizada |
| **I²S, SDIO** | Disponíveis | Não utilizadas |
| **CAN, Ethernet, USB** | Inexistentes no SoC | — |

### 4.5 Interfaces de comunicação sem fio

| Interface | Detalhe | Fonte |
|---|---|---|
| **Wi-Fi** | 802.11 b/g/n (HT20, até 72,2 Mbit/s), 2,4 GHz; modos *Station*, *SoftAP* e *Station+SoftAP*; segurança WPA/WPA2 (WEP, TKIP, AES). O produto usa *SoftAP* no pareamento em "modo compatível" (rede `ITEAD-******`) e *Station* na operação normal | [1], [4] |
| **Sensibilidade de recepção** | –97 dBm (802.11b, 1 Mbit/s) a –70 dBm (802.11n MCS7) | [4] |
| **Antena** | Impressa na PCB | [2] |
| **Bluetooth, Zigbee, LoRa, celular** | Não possui. O modelo irmão **RFR2** acrescenta receptor de RF de 433,92 MHz, ausente no BASICR2 | [1] |

### 4.6 Entradas e saídas (I/O)

O ESP8285 tem 17 GPIOs, 1 ADC de 10 bits, 4 saídas PWM e 1 interface de infravermelho [4]. O produto usa apenas:

| Pino | Direção | Função no produto | Fonte |
|---|---|---|---|
| **GPIO0** | Entrada | Botão físico (nível baixo = pressionado). No boot, nível baixo seleciona o modo de gravação | [6], [7] |
| **GPIO12** | Saída | Comando do relé (via transistor de acionamento) | [6], [7] |
| **GPIO13** | Saída | LED de status (lógica invertida) | [6], [7] |
| **GPIO1 / GPIO3** | UART | TX / RX dos furos de serviço | [6] |
| **GPIO2** | Livre | Disponível num furo marcado IO2, sem *pull-up*, para sensores externos em firmwares alternativos | [6] |
| **ADC, DAC, PWM** | — | ADC e PWM existem no SoC mas **não são usados**: o relé é só liga/desliga. Não há DAC | [4] |

### 4.7 Sensores e atuadores

**Sensor / entrada:**

| Elemento | Tipo | Interface |
|---|---|---|
| Botão tátil momentâneo | Entrada digital manual (sensor de comando do usuário) | GPIO0 com *pull-up* |

**Atuadores:**

| Elemento | Especificação | Interface |
|---|---|---|
| Relé eletromecânico | Bobina de 5 V CC; contato para a carga de até 10 A em CA [1]; chaveia a fase da saída | GPIO12 → transistor → bobina |
| LED de status | Indica o estado de conexão (ver Seção 4.12) | GPIO13 |

O BASICR2 **não tem sensores** de grandezas físicas (temperatura, corrente, tensão). A medição de energia existe em outro modelo da linha (Sonoff POW), e a proteção por sensor de temperatura interno só aparece no sucessor BASICR4.

### 4.8 Fonte de energia e alimentação

| Item | Detalhe | Fonte |
|---|---|---|
| **Fonte primária** | Rede elétrica, 100–240 V CA, 50/60 Hz. **Sem bateria** | [1] |
| **Conversão CA-CC** | Fonte compacta na própria placa, que gera ~5 V para a bobina do relé. Em unidades certificadas da revisão v1.4 foi relatado um módulo conversor encapsulado (família HLK-PM01) | [10] |
| **Regulação para o SoC** | Regulador linear (LDO) de 5 V para 3,3 V, dentro da faixa de 2,7–3,6 V do ESP8285 | [4] |
| **Consumo do SoC** | ~80 mA em média com o rádio ativo; 15 mA em *modem-sleep*; 0,9 mA em *light-sleep*; 20 µA em *deep-sleep*; picos de 197 mA transmitindo em 802.11b a +19 dBm | [4] |
| **Gerenciamento de energia** | Sem PMIC dedicado. O gerenciamento fica a cargo dos modos de sono internos do SoC. Como o produto está sempre na tomada, o firmware mantém o Wi-Fi ativo para responder rapidamente a comandos | [4] |
| **Reset e retenção** | *Power-on reset* interno do SoC. Sem bateria nem supercapacitor: o estado desejado do relé após falta de energia é lido da flash (opção *power-on state* do app) | [1], [4] |

### 4.9 Firmware e atualizações

| Item | Detalhe | Fonte |
|---|---|---|
| **Firmware de fábrica** | Proprietário, sobre o SDK Espressif, com cliente da nuvem eWeLink | [1] |
| **Bootloader** | Primeiro estágio em ROM. Com o botão (GPIO0) pressionado ao energizar, o SoC entra em modo de gravação serial | [6] |
| **OTA** | Suportada: o fabricante distribui atualizações pela nuvem, e o LED indica "atualizando" com três piscadas rápidas | [1] |
| **Firmware alternativo** | Tasmota e ESPHome podem ser gravados via UART (com a placa alimentada **somente** pelos 3,3 V do adaptador serial, nunca pela rede) e depois atualizados por OTA | [6], [7] |

### 4.10 Segurança e proteção

| Aspecto | Detalhe | Fonte |
|---|---|---|
| **Enlace sem fio** | WPA/WPA2 com cifras TKIP/AES suportadas pelo hardware Wi-Fi do SoC | [4] |
| **Proteção do firmware** | O ESP8285 **não suporta criptografia de firmware**, e a Espressif indica a família ESP32 para quem precisa desse recurso. Também não há *secure boot* em hardware. Consequência: quem tem acesso físico à placa pode ler o firmware e os dados gravados, incluindo as credenciais Wi-Fi, e gravar outro firmware | [5] |
| **Controle de acesso** | Conta do usuário no eWeLink; compartilhamento do dispositivo pelo app; descoberta e pareamento por rede temporária com senha padrão no modo compatível | [1] |
| **Exposição a RF** | Distância mínima de 20 cm do corpo, conforme a declaração FCC | [1] |
| **Segurança elétrica** | Invólucro de policarbonato V0 (antichama); instalação recomendada até 2 m de altura | [1] |

### 4.11 Armazenamento externo

**Não possui.** Não há cartão SD, eMMC, NAND, HDD ou SSD: todo o armazenamento não volátil é a flash de 1 MB embutida no SoC [4].

### 4.12 Interface com o usuário

| Elemento | Função | Fonte |
|---|---|---|
| **Botão** | Toque curto: liga/desliga a carga. Pressão de ~5 s: modo de pareamento rápido. Repetir os 5 s: modo de pareamento compatível (SoftAP) | [1] |
| **LED de status** | **Aceso fixo:** conectado. **Duas curtas + uma longa:** pareamento rápido. **Piscando rápido:** pareamento compatível. **Uma piscada por segundo:** não encontra o Wi-Fi. **Duas por segundo:** conectado ao Wi-Fi, mas sem acesso ao servidor. **Três rápidas:** atualizando firmware | [1] |
| **Display** | Não possui. A interface completa (agendamentos, cenas, histórico) fica no **aplicativo eWeLink** para Android/iOS e nos assistentes de voz | [1] |

### 4.13 Quadro-resumo

| Categoria | Sonoff Basic R2 |
|---|---|
| Processamento | SoC Espressif ESP8285 · Tensilica L106 32 bits · até 160 MHz · placa dedicada |
| Memória | SRAM interna (< 75 kB livres) · 1 MB flash embutida · ROM de boot · sem EEPROM |
| SO | Bare metal sobre SDK Espressif (sem SO de propósito geral) |
| Com fio | UART0 (serviço/gravação) · SPI interna (flash) |
| Sem fio | Wi-Fi 802.11 b/g/n 2,4 GHz · antena impressa |
| I/O | GPIO0 (botão) · GPIO12 (relé) · GPIO13 (LED) · GPIO2 livre |
| Sensores / atuadores | Botão digital / relé 10 A + LED |
| Energia | Rede 100–240 V CA → ~5 V → LDO 3,3 V · sem bateria |
| Firmware | Proprietário · bootloader em ROM · OTA via eWeLink |
| Segurança | WPA2 · sem criptografia de firmware nem secure boot |
| Armazenamento externo | Nenhum |
| Interface | Botão · LED de status · app de celular · voz |

---

## 5. Validação científica

Foram selecionados dois artigos revisados por pares que tratam dos dois aspectos pedidos no roteiro:

| | Aspecto | Base | Ligação com o produto |
|---|---|---|---|
| **Artigo 1** | **Tecnologia central** | IEEE Xplore | Avalia experimentalmente o ESP8266, que tem o mesmo núcleo de CPU e o mesmo rádio do ESP8285 do produto |
| **Artigo 2** | **Aplicação** | Web of Science / Scopus | Sistema de automação residencial construído com dispositivos Wi-Fi ESP8266/ESP8285 de mercado, incluindo interruptores Sonoff |

---

### Artigo 1 – Tecnologia central (SoC Wi-Fi ESP8266)

**Base:** IEEE Xplore
**Termos de busca:** `ALL=(ESP8266) AND ALL=(energy consumption) AND ALL=(Internet of Things)`
**Refinamento:** tipo de conteúdo = Conferences; ano de publicação = 2018

**Referência (IEEE):**
J. Mesquita, D. Guimarães, C. Pereira, F. Santos and L. Almeida, "Assessing the ESP8266 WiFi module for the Internet of Things," in *Proc. 2018 IEEE 23rd International Conference on Emerging Technologies and Factory Automation (ETFA)*, Turin, Italy, 2018, pp. 784–791. doi: 10.1109/ETFA.2018.8502562

**Referência (ABNT):**
MESQUITA, J.; GUIMARÃES, D.; PEREIRA, C.; SANTOS, F.; ALMEIDA, L. Assessing the ESP8266 WiFi module for the Internet of Things. *In*: IEEE INTERNATIONAL CONFERENCE ON EMERGING TECHNOLOGIES AND FACTORY AUTOMATION, 23., 2018, Turim. **Proceedings** [...]. Piscataway: IEEE, 2018. p. 784-791. DOI: 10.1109/ETFA.2018.8502562.

#### Resumo

O artigo avalia se o ESP8266 serve para nós IoT a bateria ligados diretamente ao Wi-Fi existente. Com um monitor de potência e o SDK baseado em FreeRTOS, os autores mediram a corrente nos modos ativo, *modem-sleep*, *light-sleep* e *deep-sleep* em dois cenários de envio periódico (85 B a 1 Hz e 850 B a 0,1 Hz). Também avaliaram o efeito do *beacon* e do DTIM do ponto de acesso e a cobertura num prédio. A corrente média caiu de ~71 mA (ativo) para 15,3 mA (*light-sleep*) e 9,8 mA (*deep-sleep*). Com bateria de 1000 mAh, isso dá de 2 a 4 dias de autonomia. A entrega de pacotes foi ≥ 99 % no mesmo andar e 79 % no andar inferior. Os autores concluem que o módulo é adequado para IoT com transmissões na escala de segundos.

#### Análise crítica

**Qual é a questão de pesquisa principal abordada pelo artigo?**
Saber se um SoC Wi-Fi de baixíssimo custo, divulgado como de baixo consumo, entrega na prática consumo e conectividade compatíveis com nós IoT a bateria. Os autores também querem saber quanto dessa eficiência depende de parâmetros fora do controle do dispositivo, como a configuração de *beacon* e DTIM do ponto de acesso, e não apenas dos modos de sono do chip.

**Qual a importância do problema tratado para a área do conhecimento?**
O Wi-Fi dispensa o *gateway* exigido por Zigbee ou BLE e aproveita a infraestrutura que já existe em casas e empresas, mas tem fama de gastar muita energia. Uma caracterização independente, além dos números do datasheet, orienta o projeto de milhões de produtos baseados nessa família de chips. Para o Sonoff, o artigo explica uma decisão de projeto do produto: como ele é alimentado pela rede, o fabricante pode manter o rádio sempre ativo (~71 mA ≈ 0,24 W a 3,35 V, segundo o artigo), priorizando a resposta imediata aos comandos em vez da economia de energia que seria indispensável numa versão a bateria (sensores de porta, por exemplo). Um achado do artigo afeta diretamente o produto: o desempenho depende do ponto de acesso, que o fabricante do dispositivo não controla.

**Os autores mencionam limitações do estudo? Se sim, quais?**
Sim. Os autores deixam explicitamente fora do escopo a relação entre alcance e potência de transmissão. Eles também apontam como trabalho futuro o estudo de *handover* entre pontos de acesso e dos modos sem infraestrutura (*SoftAP* e *Station+SoftAP*), necessários em aplicações como controle de processos. Há ainda limitações implícitas na metodologia:

- os testes usaram **um único ponto de acesso** em **um único prédio** de laboratório;
- a cobertura foi avaliada só com tráfego de *ping*;
- o consumo em *light-sleep* depende de a aplicação manter tarefas acordando a CPU, o que torna o resultado sensível ao firmware usado.

**Que pergunta ou crítica faríamos aos autores?**
*"Os experimentos usaram um único ponto de acesso de alto desempenho em ambiente de laboratório. Como o consumo em light-sleep e a taxa de entrega se comportariam em uma rede doméstica real e congestionada, com dezenas de dispositivos e tráfego de difusão (mDNS, SSDP, ARP), que é justamente o ambiente dos interruptores inteligentes? Seria possível separar quanto da corrente média se deve ao rádio e quanto às tarefas do FreeRTOS que mantêm a CPU acordada?"*

---

### Artigo 2 – Aplicação (automação residencial com interruptores Wi-Fi)

**Base:** Web of Science (periódico *Sensors*, MDPI, indexado também na Scopus; acesso aberto)
**Termos de busca:** `TS=("smart home" AND "home automation" AND ESP8266)`
**Refinamento:** ano de publicação = 2021; tipo de documento = *Article*

**Referência (IEEE):**
C. Stolojescu-Crisan, C. Crisan and B.-P. Butunoi, "An IoT-Based Smart Home Automation System," *Sensors*, vol. 21, no. 11, Art. no. 3784, May 2021. doi: 10.3390/s21113784

**Referência (ABNT):**
STOLOJESCU-CRISAN, C.; CRISAN, C.; BUTUNOI, B.-P. An IoT-based smart home automation system. **Sensors**, Basel, v. 21, n. 11, art. 3784, 2021. DOI: 10.3390/s21113784.

#### Resumo

O artigo apresenta o **qToggle**, um sistema aberto de automação residencial baseado em Wi-Fi. Ele é formado por uma API REST própria (JSON sobre HTTP), por um servidor em Python (*qToggleServer*) que roda numa Raspberry Pi com sistema próprio (*qToggleOS*) e por um firmware (*espQToggle*) para dispositivos ESP8266/ESP8285. Entre esses dispositivos estão produtos comerciais regravados, como os interruptores Sonoff Touch e relés Blitzwolf. Dispositivos e *hubs* formam uma árvore mestre-escravo. A segurança inclui HTTPS (Let's Encrypt), autenticação JWT, três níveis de permissão e atualização OTA. Os autores comparam o sistema com cerca de 30 trabalhos acadêmicos e com plataformas abertas (Home Assistant, openHAB e outras). Também descrevem a implantação numa casa de dois andares, com iluminação, nove termostatos, monitoramento solar, portões, alarme e irrigação.

#### Análise crítica

**Qual é a questão de pesquisa principal abordada pelo artigo?**
Saber se é possível construir um sistema de automação residencial completo, barato, extensível e **independente da nuvem do fabricante**, reaproveitando dispositivos Wi-Fi comerciais de baixo custo baseados em ESP8266/ESP8285 (a mesma família do Sonoff Basic R2) por meio de firmware e protocolo abertos.

**Qual a importância do problema tratado para a área do conhecimento?**
Os produtos de casa inteligente para consumo dependem de serviços de nuvem proprietários (no Sonoff, o eWeLink). Isso traz riscos de privacidade, dependência da internet para funções básicas, falta de interoperabilidade entre marcas e obsolescência quando o serviço é descontinuado. O artigo mostra que o hardware desses produtos é genérico o bastante para ser reaproveitado com software aberto. Isso reforça dois pontos levantados na caracterização: o *bootloader* acessível via UART e a ausência de criptografia de firmware (Seções 4.9 e 4.10), que são justamente o que torna a regravação possível. O artigo também ilustra a divisão entre nós simples (microcontrolador Wi-Fi) e um *hub* com Linux embarcado, padrão de arquitetura recorrente em sistemas embarcados distribuídos.

**Os autores mencionam limitações do estudo? Se sim, quais?**
O artigo **não tem uma seção formal de limitações**. Ao longo do texto, os autores reconhecem que:

- apenas uma lista selecionada de dispositivos é suportada diretamente, e os demais dependem de *add-ons*;
- a ferramenta de regravação sem fio usada (Tuya Convert) só funciona em dispositivos baseados na plataforma Tuya;
- algumas funções ainda não foram implementadas;
- Raspberry Pi 1 e 2 não são suportadas, por não terem Bluetooth.

Como trabalho futuro, citam monitoramento de umidade do ar e integração com videomonitoramento (MotionEye).

**Que pergunta ou crítica faríamos aos autores?**
A principal crítica é que a avaliação é **qualitativa e baseada em uma única residência**: o artigo não apresenta medições de latência, disponibilidade ou escalabilidade, embora afirme que o sistema é escalável e que os dispositivos foram exaustivamente testados. Perguntaríamos: *"Quantos dispositivos ESP8266 um hub em Raspberry Pi suporta antes que a latência entre o comando e o acionamento do relé ultrapasse um limite perceptível ao usuário (por exemplo, 200 ms para acender uma luz)? E, sabendo que o ESP8285 não suporta criptografia de firmware, como o sistema protege o segredo usado na autenticação JWT, armazenado em dispositivos instalados em locais fisicamente acessíveis?"*

---

## 6. Considerações finais

O Sonoff Basic R2 é um exemplo de sistema embarcado **mínimo e otimizado para custo**: um único SoC com Wi-Fi integrado concentra processamento, memória, comunicação e controle, cercado apenas pela fonte, pelo relé e por uma interface de um botão e um LED. Os dois artigos validam a escolha tecnológica:

- **Artigo 1:** mostra que o ESP8266/8285 tem desempenho de rádio adequado para ambientes residenciais e que seu consumo só é crítico em dispositivos a bateria, o que não é o caso do produto.
- **Artigo 2:** mostra que a mesma plataforma de hardware sustenta sistemas de automação completos, para além da nuvem do fabricante.

Ao mesmo tempo, a caracterização evidencia o principal limite da plataforma, a **segurança física do firmware**. Esse ponto também aparece nas perguntas aos autores dos dois artigos.

---

## 7. Referências bibliográficas

[1] SONOFF Technologies Co., Ltd., "BASICR2/RFR2 Wi-Fi Smart Switch – User Manual," Shenzhen, China. Disponível em: https://cdn.shopify.com/s/files/1/0252/6615/9704/files/BASIC-R2_User_Manual.pdf. Acesso em: dez. 2026.

[2] Federal Communications Commission (FCC), "FCC ID 2APN5BASICR2 – Wi-Fi Smart Switch, Shenzhen Sonoff Technologies Co., Ltd." (concessão de equipamento, Parte 15C; manual, fotos internas e externas, relatório de ensaio). Disponível em: https://fccid.io/2APN5BASICR2. Acesso em: dez. 2026.

[3] Comet Electronics, "Sonoff BasicR2 – Wi-Fi Smart Switch: Industrial Product Datasheet," 2026. Disponível em: https://store.comet.bg/download-file.php?id=27009. Acesso em: dez. 2026.

[4] Espressif Systems, *ESP8285 Datasheet*, v2.7, 2025. Disponível em: https://documentation.espressif.com/0a-esp8285_datasheet_en.pdf. Acesso em: dez. 2026.

[5] Espressif Systems, "ESP-FAQ – Security: Is it possible to encrypt firmware for ESP8285?". Disponível em: https://docs.espressif.com/projects/espressif-esp-faq/en/latest/software-framework/security.html. Acesso em: dez. 2026.

[6] Tasmota Project, "Sonoff Basic" (documentação técnica de dispositivo). Disponível em: https://tasmota.github.io/docs/devices/Sonoff-Basic/. Acesso em: dez. 2026.

[7] Tasmota Device Templates Repository, "Sonoff Basic R2 Switch Module (BASICR2)". Disponível em: https://templates.blakadder.com/sonoff_BASICR2. Acesso em: dez. 2026.

[8] J. Mesquita, D. Guimarães, C. Pereira, F. Santos and L. Almeida, "Assessing the ESP8266 WiFi module for the Internet of Things," in *Proc. 2018 IEEE 23rd Int. Conf. Emerging Technologies and Factory Automation (ETFA)*, Turin, Italy, 2018, pp. 784–791. doi: 10.1109/ETFA.2018.8502562

[9] C. Stolojescu-Crisan, C. Crisan and B.-P. Butunoi, "An IoT-Based Smart Home Automation System," *Sensors*, vol. 21, no. 11, Art. no. 3784, 2021. doi: 10.3390/s21113784

[10] Elektroda.com, "[BL602] IoT Meiq Sonoff Basic R2 teardown and flash with OpenBeken" (discussão técnica com comparação entre unidade original certificada e clone), 2023. Disponível em: https://www.elektroda.com/rtvforum/topic3965543.html. Acesso em: dez. 2026.

As referências em formato BibTeX estão em [`referencias.bib`](referencias.bib).
