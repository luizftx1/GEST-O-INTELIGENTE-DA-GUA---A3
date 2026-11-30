# Cronograma e planejamento de Sprints

Checkpoints da A3: 07/09/2026, 19/10/2026 e 23/11/2026.

## Planejamento de Sprints

| Sprint | Período | Objetivo | Entregas |
|---|---|---|---|
| Sprint 1 | até 07/09/2026 | Definir problema e técnica de IA | Tema, diagnóstico, visão de transformação, técnica de IA (séries temporais) e post no LinkedIn (Checkpoint 1). |
| Sprint 2 | 08/09 a 19/10/2026 | Planejar a solução | Requisitos priorizados, backlog no Jira, arquitetura preliminar, escopo do MVP, telas no Figma e post no LinkedIn (Checkpoint 2). |
| Sprint 3 | 20/10 a 23/11/2026 | Construir o protótipo e o MVP | Especificação de sensores (LoRa, transdutor, ultrassônico), análise de mercado, painel operacional e app do cliente em HTML, CSS e JS, motor de simulação e post no LinkedIn (Checkpoint 3). |
| Sprint 4 | 24/11/2026 até a entrega final | Validar e documentar | Testes de usabilidade e do simulador, repositório no GitHub, MVP publicado, relatório final e vídeo demonstrativo. |
| Sprint 5 (futura) | após a A3 | Integrar o back-end | Supabase (Auth, PostgreSQL, Realtime), notificações reais pelo Firebase, API em Python e piloto com o protótipo de bancada. |

## Riscos e mitigação

| Risco | Impacto | Probabilidade | Mitigação |
|---|---|---|---|
| Falsos alarmes do modelo geram desconfiança da equipe | Alto | Média | Exigir desvio persistente (média de 5 leituras e escore z ≥ 4,2), mostrar a confiança e usar o retorno da equipe para recalibrar. |
| Modelo validado só com dados simulados | Alto | Alta | Planejar piloto em um setor real e comparar os alertas com os reparos registrados pela concessionária. |
| Perda de comunicação LoRa ou falta de bateria no nó | Médio | Média | Armazenar leituras no nó e reenviar; alertar sensor offline e bateria abaixo de 20%. |
| Fechamento indevido do registro deixa ligações sem água | Alto | Baixa | Confirmação explícita com o número de ligações afetadas, perfil autorizado e registro na linha do tempo. |
| Vazamento de dados de consumo residencial (LGPD) | Alto | Baixa | Anonimização, RLS no banco, HTTPS e opção do cliente de não compartilhar dados. |
| Custo do hardware industrial no piloto | Médio | Média | Validar primeiro com o protótipo de bancada (ESP32 e YF-S201) e usar LoRa para reduzir custo de comunicação. |
| Prazo acadêmico curto e equipe de duas pessoas | Médio | Alta | Priorização MoSCoW, sprints curtas e backlog no Jira com responsáveis. |
| Limites do plano gratuito dos serviços em nuvem | Baixo | Média | Agregar leituras antigas e migrar para plano pago apenas no piloto. |

