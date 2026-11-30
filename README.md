# Gestão Inteligente de Água

Monitoramento preditivo e detecção de anomalias com IA na rede de distribuição de água.

Projeto da A3 da UC Projeto e Engenharia de Software da Universidade Anhembi Morumbi (Profa. Cássia Assis), 2026.

## Descrição

O Brasil perde cerca de 40% da água tratada na distribuição (Trata Brasil, SINISA 2023). A maior parte dos vazamentos só é percebida quando a água aflora na rua ou quando a conta chega.

Esta solução monitora pressão e vazão de cada setor da rede com sensores IoT (transdutor 4–20 mA, medidor ultrassônico e nó ESP32 + LoRa) e usa um modelo de séries temporais para detectar anomalias em tempo real:

- a vazão medida é comparada a uma linha de base esperada (curva de demanda horária, faixa ±2σ);
- um escore z ≥ 4,2 sobre o resíduo indica desvio persistente e gera alerta de possível vazamento;
- a pressão é classificada em faixas derivadas da ABNT NBR 12218 (Normal, Preocupação média, Alta preocupação, Perigo);
- cada alerta recebe severidade (Média, Alta ou Crítica), confiança e perda acumulada, e pode gerar o fechamento remoto do registro e uma ordem de serviço.

## Integrantes

| Nome | RA |
| --- | --- |
| Luiz Felipe Teixeira | 12526157581 |
| João Pedro Pereira Patta | 12526164108 |

## Links

- MVP publicado (Vercel): https://vercel.app
- Product Backlog (Jira): https://atlassian.net
- Vídeo demonstrativo: [inserir link do vídeo]

## Como acessar os artefatos

| Artefato | Onde está |
| --- | --- |
| MVP (painel operacional + app do cliente) | `index.html` |
| Requisitos funcionais | `requirements/requisitos-funcionais.md` |
| Requisitos não funcionais | `requirements/requisitos-nao-funcionais.md` |
| Priorização MoSCoW | `requirements/priorizacao-moscow.md` |
| Arquitetura | `architecture/arquitetura-geral.md` e `architecture/diagrama-componentes.png` |
| Cronograma e sprints | `planning/cronograma.md` |
| Product Backlog | `planning/product-backlog.md` |
| Roteiro do vídeo | `planning/roteiro-video.md` |
| Prints do protótipo | `images/` |

### Rodar o MVP localmente

Não precisa instalar nada. Baixe o repositório e abra o `index.html` no navegador.

### Como testar

1. No painel, abra o alerta do Setor B2 e veja o ponto de início da anomalia no gráfico.
2. Clique em Executar para fechar o registro remoto e em Solicitar para enviar a ordem de serviço à equipe.
3. Acompanhe a ordem até Concluída e marque o incidente como resolvido.
4. Em Simulador, gere um vazamento em outro setor, uma falha na VRP ou um vazamento na residência e abra o App do cliente.

Os dados são simulados: cada leitura equivale a 1 minuto, e a demonstração roda 30 vezes mais rápido que o tempo real.

## Tecnologias

- Protótipo e MVP / front-end: HTML, CSS e JavaScript (sem dependências)
- Back-end previsto: Supabase (API, Auth, Realtime) e PostgreSQL
- Engine de IA prevista: API em Python
- Notificações previstas: Firebase Cloud Messaging
- Hardware: transdutor de pressão 4–20 mA, medidor de vazão ultrassônico, ESP32 + LoRa (bancada: ESP32 + YF-S201)

## Status do projeto

| Item | Status |
| --- | --- |
| Diagnóstico, requisitos e arquitetura | Concluído |
| Protótipo navegável e MVP (HTML/CSS/JS) | Concluído |
| MVP com simulação, detecção de anomalias e ordens de serviço | Concluído |
| Notificações push reais (FCM) | Previsto |
| Login e banco em nuvem (Supabase) | Previsto |
| Integração com sensores reais e piloto em campo | Previsto |
