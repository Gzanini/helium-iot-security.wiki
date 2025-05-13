Esta página detalha o funcionamento dos firmwares embarcados utilizados nos dois circuitos do projeto, bem como o formato dos dados enviados para a nuvem via rede Helium e consumidos pela plataforma TagoIO.


### 🔹 Firmware do Circuito 1 (C1)

O firmware do **C1** foi desenvolvido para realizar leituras periódicas de temperatura e umidade utilizando o sensor **DHT11**, formatar os dados de maneira compacta e transmiti-los via **LoRaWAN** com o módulo RD49C.

#### 🧠 Características principais:
- Leitura a cada intervalo configurável (ex: 1 hora)
- Payload compacto, ideal para redes LoRa (evita consumo excessivo de DCs)
- Sem uso de bibliotecas pesadas — código leve, direto
- Comunicação via OTAA com a Helium Network

#### 🔄 Exemplo de payload enviado:
```
T=25.4 H=60.2
```

Esse formato permite que o dado seja transmitido como uma string leve e posteriormente decodificado por um script no TagoIO.

<img src="https://github.com/user-attachments/assets/b70068d8-d896-4c0f-aae1-5aa2771f0312" width="400"/>


### 🔹 Firmware do Circuito 2 (C2)

O firmware do **C2** realiza a leitura dos canais de corrente e tensão do sensor **INA3221** e prepara os dados para envio (ou análise interna).

#### 🧠 Características principais:
- Leitura de múltiplos canais (até 3 sensores simultâneos)
- Permite cálculo posterior de consumo em Wh/h via script
- Envia os dados pela w-fi

<img src="https://github.com/user-attachments/assets/582e0d17-7177-40c6-913a-dd201e7b9db8" width="400"/>


## 📦 Formato dos Dados no TagoIO

Após o envio via rede Helium, os dados são recebidos pelo **TagoIO Webhook**, que os repassa ao bucket do dispositivo. Um script de análise processa o payload bruto (caso necessário).

### 🧩 Exemplo de decodificação de payload (C1):
```js
// Entrada: "T=25.4 H=60.2"
return [
  { variable: "temperature", value: 25.4, unit: "°C" },
  { variable: "humidity", value: 60.2, unit: "%" }
];
```

Esse processamento é feito pelo script **Payload Parser** cadastrado dentro do TagoIO.

## 📁 Onde encontrar os códigos

- O firmware do C1 e C2 estão localizados em [`firmware/src`](https://github.com/Gzanini/helium-iot-security/tree/main/firmware/src)
- O Payload Parser do C1 em [`firmware/tago/`](https://github.com/Gzanini/helium-iot-security/blob/main/firmware/tago/payload-parser-c1.txt)
