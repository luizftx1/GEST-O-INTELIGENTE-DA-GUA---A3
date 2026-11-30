# Requisitos não funcionais

Requisitos de desempenho, precisão, usabilidade, segurança (LGPD), disponibilidade e escala.

| ID | Categoria | Descrição |
|---|---|---|
| RNF01 | Desempenho | O alerta deve ser exibido no painel em até 60 segundos após a leitura que caracteriza a anomalia; as telas devem se atualizar a cada nova leitura sem recarregar a página. |
| RNF02 | Precisão da IA | O modelo deve ter precisão acima de 85% e menos de 10% de falsos alarmes na validação em campo. |
| RNF03 | Usabilidade e acessibilidade | Taxa de sucesso acima de 90% nas tarefas principais; interface responsiva (computador e celular), tema claro e escuro, navegação por teclado e rótulos para leitores de tela. |
| RNF04 | Segurança e LGPD | Comunicação por HTTPS/TLS, autenticação, controle de acesso por linha no banco (RLS), anonimização da telemetria residencial e opção do cliente de não compartilhar dados. |
| RNF05 | Disponibilidade | Disponibilidade mínima de 99,5% ao mês para ingestão e alertas; o nó de campo deve guardar as leituras localmente se a conexão cair e reenviá-las depois. |
| RNF06 | Escalabilidade | Suportar crescimento de 6 para centenas de setores e milhares de hidrômetros, com 1 leitura por minuto por sensor. |
| RNF07 | Baixo consumo e baixo custo de hardware | Comunicação LoRa de longo alcance e baixo consumo; monitoramento da bateria com aviso abaixo de 20%. |
| RNF08 | Manutenibilidade e configuração | Limiares de pressão e de detecção configuráveis por setor; código versionado no GitHub e documentado. |
| RNF09 | Auditoria | Registrar em linha do tempo todas as ações do operador e da equipe (fechamento de registro, envio e etapas da ordem, encerramento). |

