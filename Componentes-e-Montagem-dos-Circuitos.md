Esta página detalha os componentes utilizados em cada circuito (C1 e C2), suas funções e como foram conectados ao ESP32.

## 🔹 Circuito 1 (C1) – Sensor Ambiental

Este circuito foi projetado para **coletar dados de temperatura e umidade** usando o sensor DHT11 e transmitir via módulo LoRaWAN da Radioenge.

### 📦 Componentes principais
- ESP32 DevKit v1
- Sensor DHT11
- Módulo LoRaWAN Radioenge RD49C (com antena)
- LED vermelho (status)
- Resistor 330 Ω para o Led vermelho
- Resistor de 10 kΩ no pino de dados do sensor DHT11
- Jumpers, fonte externa e protoboard

### 🔌 Ligações principais
- DHT11 → GPIO 13 (sinal), 5V e GND
- RD49C → Alimentado em 5V, comunicação via UART GPIO 26 e 27
- LED vermelho → GPIO 25 e GND

<img src="https://github.com/user-attachments/assets/5ae110ea-175b-4d62-a3fd-db12a5aef60b" width="400"/>

## 🔹 Circuito 2 (C2) – Monitoramento de Consumo

Este circuito realiza **a leitura de corrente e tensão** utilizando o sensor INA3221. Os dados são utilizados para análise de consumo e validação da atividade do C1.

### 📦 Componentes principais
- ESP32 DevKit v1
- Sensor INA3221 (3 canais)
- LED para sinalizar erro
- LED para sinalizar conexão com a internet
- Resistores 330 Ω para os LEDs
- Carga simulada (ou circuito real)
- Jumpers, fonte externa e protoboard

### 🔌 Ligações principais
- INA3221 → Comunicação via I2C (SDA: GPIO 19, SCL: GPIO 21)
- Alimentação → 5V para ESP32, 5V para INA3221
- LED verde → GPIO 4 e GND
- LED vermelho → GPIO 22 e GND

<img src="https://github.com/user-attachments/assets/cc622ce0-8e13-4053-ba06-912706e67c12" width="400"/>

## 🧰 Observações

- O RD49C é alimentado diretamente pelo ESP32 (máximo 5V)
- O INA3221 requer alimentação separada (idealmente 5V para maior precisão)
- O uso de LEDs foi útil para feedback visual durante os testes (join bem-sucedido, falhas, etc.)
- Os dispositivos foram alimentados por banco USB ou fonte DC regulada

## 🧠 Mais informações

- Os códigos utilizados estão em [`firmware/src`](https://github.com/Gzanini/helium-iot-security/tree/main/firmware/src) 
- A lógica de funcionamento dos circuitos é explicada na página [Firmware e Payload](./Firmware-e-Payload)

