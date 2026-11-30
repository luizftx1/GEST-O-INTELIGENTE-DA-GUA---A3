# Requisitos funcionais

Requisitos que envolvem Inteligência Artificial estão marcados com (IA).

| ID | Requisito | Descrição |
|---|---|---|
| RF01 | Coleta e ingestão de telemetria | Receber continuamente leituras de vazão (L/s) e pressão (mca) dos sensores de cada setor e dos hidrômetros inteligentes, com granularidade de 1 minuto. |
| RF02 | Linha de base e detecção de anomalias de vazão (IA) | Calcular a vazão esperada pela curva de demanda horária, com faixa de ±2σ, e detectar desvios persistentes pelo escore z do resíduo (limiar configurável, padrão 4,2). |
| RF03 | Monitoramento de pressão por faixas (IA) | Classificar a pressão média em Normal, Preocupação média, Alta preocupação ou Perigo, com base nos limites da NBR 12218, e normalizar o alerta automaticamente quando a pressão voltar à faixa normal. |
| RF04 | Triagem e classificação de severidade (IA) | Classificar cada alerta em Média, Alta ou Crítica conforme a vazão excedente estimada e a faixa de pressão, e calcular a confiança do modelo (%) e a perda acumulada (m³). |
| RF05 | Painel operacional | Exibir mapa esquemático da rede, indicadores (vazão total, pressão média, perdas estimadas e alertas abertos) e gráficos de vazão e pressão por setor. |
| RF06 | Central de alertas | Listar e filtrar alertas; exibir para cada alerta o gráfico com o ponto de início da anomalia, o diagnóstico do algoritmo e a linha do tempo. |
| RF07 | Fechamento remoto de registro | Permitir ao operador fechar e reabrir o registro do setor, com confirmação que informa quantas ligações serão afetadas. |
| RF08 | Ordem de serviço | Abrir ordem de serviço para a equipe escolhida, com prioridade e observações, e acompanhar as etapas Enviada, Recebida, A caminho, Em reparo e Concluída. |
| RF09 | Notificações | Enviar notificação push e e-mail à equipe de manutenção e notificação push ao cliente afetado. |
| RF10 | Encerramento do incidente | Permitir marcar o incidente como resolvido somente após o reparo concluído e a telemetria normalizada. |
| RF11 | App do cliente: consumo | Exibir o consumo do dia, a comparação com a média diária, a pressão da rede e a meta mensal. |
| RF12 | App do cliente: análises e alertas (IA) | Exibir o fluxo medido contra a linha de base por dia, semana e mês e alertar consumo atípico contínuo na residência, com ações de mitigação. |
| RF13 | Gestão de sensores | Listar os hidrômetros pareados com status, bateria, sinal e versão de firmware, destacando bateria baixa. |
| RF14 | Autenticação e perfis | Controlar o acesso por perfil: operador da concessionária, equipe de manutenção e cliente. |
| RF15 | Previsão de picos de consumo (IA) | Prever a demanda das próximas horas com base no histórico e no clima, para apoiar a operação. |
| RF16 | Simulador de ocorrências | Simular vazamento no setor, falha na VRP e vazamento na residência, para demonstração e treinamento. |

