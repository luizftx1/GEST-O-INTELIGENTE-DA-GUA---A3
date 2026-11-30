# Arquitetura geral

![Diagrama de componentes](diagrama-componentes.png)

A solução tem quatro camadas.

## 1. Coleta em campo (IoT)

- Transdutor de pressão 4–20 mA, faixa 0 a 10 bar (0 a 100 mca), na entrada do setor e no ponto crítico.
- Medidor de vazão ultrassônico com saída 4–20 mA na entrada do setor (vazão contínua e vazão mínima noturna).
- Nó ESP32 + rádio LoRa: lê os sensores a cada minuto e transmite com baixo consumo até um gateway.
- Protótipo de bancada: ESP32 + sensor de vazão YF-S201 (efeito Hall), para validar a lógica.

## 2. Ingestão e armazenamento (Supabase)

- API de ingestão (Edge Functions / REST) que valida e grava as leituras.
- PostgreSQL: setores, sensores, telemetria, alertas, ordens de serviço e histórico de ações.
- Auth + RLS: perfis de operador, equipe e cliente; telemetria residencial anonimizada (LGPD).
- Realtime: envia novas leituras e alertas para as telas abertas.

## 3. Engine de IA (API em Python)

- Linha de base: vazão esperada = vazão de base do setor × curva de demanda horária; faixa normal ±2σ (σ = 2,2 L/s no MVP).
- Detecção: resíduo (medido − esperado) suavizado pela média das últimas 5 leituras; escore z = resíduo / σ; z ≥ 4,2 gera alerta.
- Severidade do vazamento pela vazão excedente: Média (< 12 L/s), Alta (12 a 20 L/s), Crítica (≥ 20 L/s).
- Confiança: 100 × (1 − e^(−0,45·z)), limitada entre 50% e 99%.
- Pressão: média das últimas 3 leituras nas faixas da NBR 12218:

| Faixa (mca) | Nível |
| --- | --- |
| < 5 | Perigo (baixa) |
| 5 a 10 | Alta preocupação |
| 10 a 15 | Preocupação média |
| 15 a 40 | Normal |
| 40 a 50 | Preocupação média |
| 50 a 60 | Alta preocupação |
| > 60 | Perigo (alta) |

## 4. Visualização e integrações

- Painel operacional e app do cliente em HTML, CSS e JavaScript (`index.html`).
- Firebase Cloud Messaging para push; e-mail para as ordens de serviço.

## Dados

Séries temporais de vazão (L/s) e pressão (mca/kPa) com granularidade de 1 minuto por setor e por hidrômetro. No MVP elas são geradas por simulação com ruído gaussiano; em campo, o histórico de cada setor ajusta a linha de base, e os alertas confirmados ou descartados pela equipe viram rótulos para modelos supervisionados.
