Esta página descreve as estratégias de validação, testes e monitoramento contínuo adotadas para garantir o bom funcionamento do projeto **Helium IoT Security** ao longo do tempo.

## 📡 Validação da Conectividade

Durante o desenvolvimento, foram criados diversos testes com foco na conexão à **rede Helium**:

- **join_OTAA_test**: Valida a conexão do dispositivo via OTAA.
- Feedback visual com LEDs:
  - Verde: join bem-sucedido
  - Vermelgo: falha de conexão
- Monitoramento serial com mensagens como:
  - `AT_JOIN_OK`, `AT_JOIN_ERROR`

Esses testes estão disponíveis na pasta [`firmware/tests`](https://github.com/Gzanini/helium-iot-security/tree/main/tests/firmware)

## 📡 Sub-banda e Frequência

A Helium opera na faixa **UA915**, sendo necessário garantir que os módulos estejam na **Sub-band 2**, compatível com os gateways da rede pública.

- Configuração manual via comando AT (RD49C)
- Validação com testes como:
  - `sub-band-check`
  - `unique-sub-band-test`

> Esse ajuste foi essencial para garantir que os pacotes fossem realmente aceitos pela rede.

## 🧩 Monitoramento no TagoIO

Uma das principais estratégias de sustentação é feita na camada de nuvem, utilizando **scripts de análise no TagoIO**:

### 🧠 Scripts usados para monitoramento:

- **register_last_update_time**  
  Armazena o horário da última leitura recebida (`last_success`).

- **daily_status_and_message_counter**  
  Verifica se houve mensagens no dia e define o status do sensor como `Ativo` ou `Inativo`.

- **count_daily_messages**  
  Soma todas as mensagens recebidas por dia, com controle de série (`total_messages_today`).

> Esses scripts facilitam a identificação de interrupções na comunicação sem a necessidade de monitoramento manual contínuo.


## 🔔 Alertas e Falhas

Com base nas variáveis monitoradas, é possível configurar alertas no próprio TagoIO, como por exemplo:

- Enviar e-mail se `status = Inativo`
- Acionar notificação se `total_messages_today = 0`

Essas configurações ajudam na sustentação em ambientes reais, permitindo resposta rápida em caso de falhas.

## ✅ Resumo

- A sustentação do projeto é baseada em uma combinação de testes locais (firmware) e análise na nuvem (TagoIO)
- A rede Helium se mostrou estável e confiável durante os testes
- A estrutura modular permite expansão futura com pouco esforço
