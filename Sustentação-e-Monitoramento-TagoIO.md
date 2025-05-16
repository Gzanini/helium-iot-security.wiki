A sustentação da solução na nuvem foi realizada por meio de scripts executados na própria plataforma TagoIO. Esses scripts automatizam análises, geram variáveis de status e facilitam o monitoramento sem depender de servidores externos.


### ⚙️ Scripts (Analysis) Desenvolvidos

| Script                          | Função                                                         |
|-------------------------------|----------------------------------------------------------------|
| register_last_update_time   | Registra o horário da última leitura recebida (`last_success`) |
| count_daily_messages       | Conta o número de mensagens por dia (`total_messages_today`)   |
| daily_status_and_message_counter | Determina se o sensor está `Ativo` ou `Inativo` com base em tempo e volume |
| estimate_daily_energy_consumption | Calcula consumo diário estimado com base nas horas de envio     |
| calculate_energy_metrics    | Calcula consumo horário (Wh), tensão média e consumo médio     |
| analyze_current_standby_peak| Identifica correntes de pico e standby via desvio padrão       |

---

### 📊 Dashboards no-code

As variáveis geradas pelos scripts são exibidas em painéis com:

- Gráficos de `temperature`, `humidity`, `consumo_Wh`
- Indicadores como `status`, `horas_ativas_dia`
- Visão por dia (`serie: daily-YYYY-MM-DD`)
- Histórico da última leitura (`last_success`)


### 🔔 Alertas configuráveis

A própria plataforma permite criar ações como:

- E-mail se o `status` for `"Inativo"`
- Notificações push se `total_messages_today = 0`
- Limites e filtros por data, unidade, ou valor das variáveis

### 🧪 Testes de Sustentação

- Foram simuladas falhas de conexão para testar a mudança automática de status.
- A visualização em tempo real dos scripts facilitou o debug.
- Dados recebidos manualmente também foram usados para validar os scripts.

### 🧠 Por que migramos do GCP para o TagoIO?

A solução anterior com Google Cloud exigia:

- Cloud Pub/Sub, Functions, GCS e BigQuery
- Monitoramento e manutenção complexa
- Custo e latência maiores

O **TagoIO** ofereceu:

- Recepção direta via Webhook da Helium
- Processamento local via scripts
- Dashboards embutidos
- Redução de serviços intermediários

### ✅ Conclusão

- A sustentação da plataforma foi automatizada, visual, e sem dependência de backend.
- A estrutura modular permite que novos sensores ou variáveis sejam adicionados com facilidade.
- O uso do TagoIO reduziu drasticamente a complexidade e o tempo de resposta a falhas.

📁 Scripts disponíveis no repositório: [`firmware/tago`](https://github.com/Gzanini/helium-iot-security/tree/main/firmware/tago)
