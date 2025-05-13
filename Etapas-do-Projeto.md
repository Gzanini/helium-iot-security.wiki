Abaixo estão listadas as principais etapas que estruturaram o desenvolvimento do projeto **Helium IoT Security**, com foco em redes IoT seguras e eficientes utilizando LoRaWAN, a rede Helium e a plataforma TagoIO.

## 1. Levantamento de Requisitos

- Definição do escopo do projeto (segurança, baixo consumo, rede descentralizada).
- Identificação dos sensores e variáveis a serem monitoradas (temperatura, umidade, corrente, tensão).
- Escolha dos módulos de comunicação e plataformas de integração.

> Cuidados: respeitar as limitações de energia, cobertura LoRaWAN e simplicidade no protótipo.

## 2. Escolha da Arquitetura

- Definição da divisão em dois circuitos: C1 (sensor ambiental) e C2 (monitoramento de consumo).
- Estruturação da comunicação via LoRaWAN utilizando a rede Helium.
- Escolha da TagoIO como plataforma de recepção e análise dos dados.

> Cuidados: garantir compatibilidade entre sensores, módulos e rede LoRaWAN; reduzir dependências.

## 3. Desenvolvimento do Firmware

- Criação dos firmwares `tcc-helium-c1.ino` e `tcc-helium-c2.ino` com foco em confiabilidade e baixo consumo.
- Envio de payloads compactos via LoRaWAN (`T=25.3 H=61.2`).
- Configuração dos módulos para conexão via OTAA com a Helium.

> Cuidados: evitar uso excessivo de memória e ciclos longos de leitura.

## 4. Montagem dos Circuitos

- Montagem do **Circuito 1 (C1)** com sensor DHT11, ESP32 e módulo LoRaWAN RD49C.
- Montagem do **Circuito 2 (C2)** com sensor INA3221 e ESP32 para leitura de corrente e tensão.
- Conexões realizadas em protoboard com alimentação 5V (ESP32) e 5V (INA3221).
- Uso de LEDs para feedback visual de status (join LoRaWAN, leitura, envio).

> Cuidados: garantir isolamento adequado, evitar queda de tensão no sensor, revisar I2C (SDA/SCL) e UART.

## 5. Integração com a Rede Helium

- Cadastro dos dispositivos no console da Helium com DevEUI, AppEUI e AppKey.
- Testes de conexão via OTAA com LEDs para feedback visual.
- Validação da frequência e sub-banda (UA915, Sub-band 2).

> Cuidados: validar join, downlink e visibilidade dos pacotes recebidos no console.

## 6. Processamento no TagoIO

- Criação de Webhook para recepção de dados via Helium.
- Desenvolvimento de scripts (Analysis) para:
  - Decodificação dos payloads recebidos
  - Geração de variáveis estruturadas (`temperature`, `humidity`, `status`, `consumo_Wh`)
  - Cálculo de consumo energético e horas ativas

> Cuidados: respeitar limites de execução dos scripts e evitar duplicidade de dados.

## 7. Visualização e Monitoramento

- Configuração de dashboards no TagoIO para exibição em tempo real.
- Criação de gráficos diários com métricas como:
  - Total de mensagens por dia
  - Status do sensor
  - Horas ativas
  - Consumo estimado (Wh)

> Cuidados: validar a série dos dados enviados para não sobrescrever registros importantes.

## 8. Testes e Validação

- Testes unitários com LEDs e monitor serial.
- Validação dos dados de consumo usando o C2 como referência cruzada.
- Simulação de falhas e inatividade para verificar alertas e status.

> Cuidados: documentar os resultados e ajustar intervalos de envio conforme consumo e estabilidade da rede.


## 9. Documentação Final

- Organização dos códigos em `firmware/`, `tago/`, `tests/` e `legacy/`.
- Escrita da documentação no repositório (README e Wiki).
- Registro das decisões técnicas e comparativo com a arquitetura anterior via GCP.

> Cuidados: manter rastreabilidade das versões e justificar as escolhas realizadas no projeto.

