A sustentação do projeto com base na **Rede Helium** foi realizada por meio de testes práticos, validações em tempo real e configurações específicas que garantiram a conexão estável dos dispositivos via LoRaWAN, sem a necessidade de gateways próprios.

### 🔄 OTAA com Feedback Visual

A conexão dos dispositivos foi feita utilizando o modo **OTAA (Over-The-Air Activation)**. Para facilitar o monitoramento em campo, foi implementado um sistema de feedback por LEDs:

- 🟢 LED verde: conexão realizada com sucesso (`AT_JOIN_OK`)
- 🔴 LED vermelho: falha de conexão (`AT_JOIN_ERROR`)

A saída serial do ESP32 também foi utilizada para visualização dos eventos da pilha LMIC, como `AT_JOIN_OK`, `AT_JOIN_ERROR`, `AT_OK`.

![image](https://github.com/user-attachments/assets/69b911b4-8d0a-4e35-8802-29592a7efb34)



### 📡 Configuração de Frequência e Sub-banda

A Rede Helium opera na banda **AU915**, dividida em sub-bandas. Após diversos testes, a **sub-banda 2** foi a única que resultou em join bem-sucedido com gateways públicos no Brasil.

O módulo **Radioenge RD49C** foi configurado manualmente com o seguinte comando:

```
AT+CHMASK=00FF:0000:0000:0000:0002:0000
```

Esse ajuste foi essencial para alinhar a frequência do dispositivo aos canais aceitos pela rede Helium.


### 🧪 Testes de Join e Diagnóstico

- Foram realizadas **mais de 140 tentativas** até que o primeiro join fosse aceito.
- O erro `UPLINK_MIC` foi resolvido após ajustes nas chaves OTAA (DevEUI, AppEUI, AppKey).
- A sequência correta de eventos foi validada visualmente (LEDs) e via logs do console Helium.

Historico de atividades:

<img src="https://github.com/user-attachments/assets/d444c0dd-a143-436c-85ce-d580da6964d6" width="400"/>

UPLINK_MIC:

<img src="https://github.com/user-attachments/assets/ce09eea8-75aa-4c7a-a6f4-d9dbc1b365be" width="400"/>


### 🌐 Console HeyIoT

Foi utilizado o **console da HeyIoT** (alternativa brasileira ao Helium Console) para:

- Cadastro e gerenciamento dos dispositivos
- Configuração de Webhook para envio ao TagoIO
- Monitoramento de eventos como Join Accept, Uplink e falhas

<img src="https://github.com/user-attachments/assets/1a77ca92-715f-4eeb-ae37-0e4a458d7ed6" width="400"/>

### 📶 Protocolo Proof-of-Coverage

A Rede Helium utiliza o protocolo **PoC (Proof-of-Coverage)** para validar a atividade dos hotspots e garantir a integridade da rede descentralizada.

Embora o projeto não utilize hotspot próprio, ele se beneficia da presença de **gateways públicos da rede**, eliminando a necessidade de infraestrutura local.

### ✅ Conclusão

- A conexão via Helium foi validada e mantida de forma estável após a configuração correta da sub-banda.
- O uso de LEDs e logs simplificou o diagnóstico em campo.
- A Helium se mostrou viável e robusta como backbone de comunicação para redes IoT de baixo consumo.

