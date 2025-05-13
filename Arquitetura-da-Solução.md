A arquitetura do projeto **Helium IoT Security** foi pensada para ser modular, de baixo consumo energético e com uso de infraestrutura descentralizada. A solução permite a coleta de dados ambientais e energéticos via dispositivos LoRaWAN, envio por meio da rede Helium, processamento no TagoIO e visualização em tempo real.

## 🔄 Etapas da Comunicação

O pipeline de dados segue as etapas abaixo:

### 1. Dispositivos IoT (ESP32)

- Os circuitos C1 e C2 realizam leituras periódicas de sensores (DHT11, INA3221).
- Os dados são preparados e formatados para transmissão compacta.
- Envio dos dados via LoRaWAN com o módulo Radioenge RD49C.

<img src="https://github.com/user-attachments/assets/7a534c53-bb79-417f-a306-d829ff34c975" width="400"/>

### 2. Rede Helium (LoRaWAN + Blockchain)

- Os dados LoRaWAN são recebidos por gateways públicos da rede Helium.
- A rede valida a cobertura e entrega os pacotes com segurança.
- Utiliza-se o modo **OTAA** para autenticação dos dispositivos.

### 3. Webhook → TagoIO

- No console da Helium, é configurado um **Webhook** para enviar os dados recebidos diretamente para o TagoIO.
- O Webhook age como ponte entre a rede LoRaWAN e a plataforma de nuvem.


### 4. Plataforma TagoIO

- Os dados chegam no bucket do dispositivo correspondente.
- **Scripts de análise (Analysis)** processam o payload e extraem variáveis como:
  - `temperature`, `humidity`, `consumo_Wh`, `status`, `horas_ativas_dia`, etc.
- Os scripts também excluem registros antigos por série e geram métricas agregadas.

### 5. Dashboards no-code

- As variáveis recebidas são exibidas em **dashboards personalizados no TagoIO**.
- São exibidas:
  - Séries temporais de temperatura e umidade
  - Gráficos de consumo energético estimado
  - Status de atividade dos sensores

<img src="https://github.com/user-attachments/assets/4698f398-c7fb-4e04-8999-752bab540fff" width="400"/>

<img src="https://github.com/user-attachments/assets/f03d32d1-c29f-4eef-bad1-640120467045" width="400"/>


## 📐 Diagrama Resumido da Arquitetura

O processo de comunicação ocorre em sete etapas principais:

<img src="https://github.com/user-attachments/assets/50cd038e-0113-40c3-8c2e-95e262c69603" width="600"/>

1. O sensor DHT11 coleta os dados de temperatura e umidade do ambiente.
2. O microcontrolador ESP32 lê os dados, os formata e os transmite ao módulo LoRaWAN Radioenge RD49C por meio da interface serial.
3. O módulo transmite os dados via LoRaWAN utilizando a frequência definida pelo plano LA915.
4. O sinal é recebido por um hotspot público da Rede Helium, que encaminha o pacote para a infraestrutura da rede por meio de conexão à internet.
5. A mensagem é roteada até o console utilizado no projeto, o HeyIoT Helium IoT Service Provider.
6. O console processa o pacote, decodifica o conteúdo e o encaminha para um destino externo configurado via webhook.
7. Os dados são recebidos pela plataforma TagoIO, onde são armazenados e exibidos em dashboards em tempo real.


## 🔍 Vantagens da Arquitetura

- Sem necessidade de servidor ou infraestrutura própria
- Alta cobertura geográfica com a rede Helium
- Consumo extremamente baixo de energia
- Facilidade de visualização via TagoIO
- Modularidade para expandir sensores ou circuitos


