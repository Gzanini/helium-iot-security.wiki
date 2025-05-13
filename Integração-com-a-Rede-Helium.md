A Rede Helium é uma rede descentralizada de gateways públicos que utiliza blockchain e o protocolo LoRaWAN para conectar dispositivos IoT. Neste projeto, ela foi utilizada para transmitir os dados dos sensores dos circuitos C1 e C2 com confiabilidade, baixo custo e sem necessidade de infraestrutura própria.


## 🔑 Método de Conexão – OTAA

A conexão dos dispositivos à rede foi realizada utilizando o método **OTAA (Over-The-Air Activation)**, que garante mais segurança na autenticação.

### 📋 Parâmetros utilizados:
- **DevEUI**: Identificador do dispositivo
- **AppEUI**: Identificador da aplicação
- **AppKey**: Chave secreta para criptografia

Essas chaves foram configuradas no firmware e cadastradas no console da Helium Network utilizando os comandos abaixo:

## 🔁 Feedback visual da conexão

Durante os testes, foi implementado um feedback via **LEDs** para indicar o sucesso ou falha no join OTAA:

- 🟢 LED verde → join realizado com sucesso
- 🟡 LED amarelo → falha na conexão

Isso facilitou a validação em campo, sem depender apenas da saída serial.

## 📜 Logs e Debug

Os logs da comunicação LoRa foram visualizados em tempo real no terminal serial do ESP32. Os eventos **LMIC** retornam mensagens como:

```
EV_JOINING
EV_JOINED
EV_TXCOMPLETE
```

Esses eventos permitiram identificar falhas de configuração, perda de sinal ou problemas com chaves.

## 📁 Exemplos de configuração no repositório

- Testes com conexão OTAA estão disponíveis em:  
  [`firmware/tests/radioenge_config`](https://github.com/Gzanini/helium-iot-security/tree/main/tests/firmware/radioenge_config)

- O firmware final do C1 também realiza OTAA de forma automática.

## 🧠 Considerações

A escolha da Rede Helium permitiu:
- Eliminar a dependência de gateways locais
- Reduzir custos de operação
- Ampliar a cobertura para áreas remotas
- Garantir confiabilidade e segurança com validação blockchain

