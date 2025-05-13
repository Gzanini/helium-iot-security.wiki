# 📘 Visão Geral do Projeto

Este projeto propõe a construção de uma solução IoT segura e eficiente baseada em comunicação de longo alcance e baixo consumo energético utilizando:

- 🌐 **Rede Helium**: uma infraestrutura descentralizada com base em blockchain e gateways públicos
- 📶 **Protocolo LoRaWAN**: voltado para aplicações que exigem baixa taxa de transmissão e grande alcance
- 📊 **Plataforma TagoIO**: para armazenamento, visualização e análise dos dados enviados


## 🎯 Objetivo

Investigar e implementar uma abordagem prática para aumentar a segurança em redes IoT, utilizando a **infraestrutura da rede Helium** com o protocolo **LoRaWAN**, explorando sua viabilidade em cenários reais com sensores de ambiente e monitoramento energético.

## 🧩 Componentes Principais

O projeto é dividido em dois circuitos (C1 e C2):

- **Circuito 1 (C1)**  
  🔹 Sensor DHT11  
  🔹 Módulo LoRaWAN Radioenge RD49C  
  🔹 Leitura de temperatura e umidade  
  🔹 Transmissão via Helium  
  🔹 Decodificação e exibição no TagoIO  

  <img src="https://github.com/user-attachments/assets/5ae110ea-175b-4d62-a3fd-db12a5aef60b" width="400"/>



- **Circuito 2 (C2)**  
  🔹 Sensor INA3221  
  🔹 Monitoramento de corrente e tensão  
  🔹 Estimativa de consumo energético  
  🔹 Scripts para análise cruzada com dados do C1  

  <img src="https://github.com/user-attachments/assets/cc622ce0-8e13-4053-ba06-912706e67c12" width="400"/>




## 🏗️ Arquitetura Geral

1. Leitura de sensores nos dispositivos embarcados (ESP32)
2. Envio dos dados via LoRaWAN através da rede Helium
3. Encaminhamento automático dos dados para o **TagoIO** via Webhook
4. Execução de **scripts de análise** para monitorar status, consumo, e consistência dos dados
5. Visualização em **dashboards no-code** com alertas e métricas diárias  
<!-- Sugestão: inserir diagrama do fluxo completo da comunicação ESP32 → Helium → TagoIO -->


## 🛡️ Segurança e Eficiência

A proposta destaca o uso da **blockchain Helium** como diferencial de segurança:
- Imutabilidade dos registros
- Validação de cobertura via Proof-of-Coverage (PoC)
- Eliminação de infraestrutura privada

Além disso, o uso do LoRaWAN oferece:
- Baixo consumo energético
- Ampla cobertura geográfica
- Compatibilidade com aplicações agrícolas, industriais e urbanas


