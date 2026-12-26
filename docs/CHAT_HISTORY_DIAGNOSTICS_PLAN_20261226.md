# Recuperação de mensagens e diagnóstico do WappHub

## Contexto

O usuário observou lentidão ao recuperar mensagens e dificuldade para interpretar a tela de diagnóstico. A auditoria de referência está em [AUDIT_CHAT_BAILEYS_20261226.md](AUDIT_CHAT_BAILEYS_20261226.md). A base examinada foi Core 0d4356bc e Chat 39b7f414. O runtime do homelab não foi acessado.

O Core coordena o trabalho entre repositórios. Este documento detalha o plano desta entrega. O registro de andamento permanece em WHATSAPP_WEB_CONSOLIDATION_PROGRESS.md.

## Evidências e limites

- A abertura da conversa aguardava primeiro o GET da conversa e depois todos os GETs de mensagens, contato, notas e tags, inclusive os lentos. A interface só saía do estado de carregamento após todos terminarem.
- Eventos conversation.history.updated reconsultavam as páginas carregadas sequencialmente e aguardavam na fila realtime compartilhada. Em importações, vários eventos podem repetir esse trabalho.
- O endpoint de mensagens usa paginação por cursor e índice por organização, conversa, data e ID no WhatsApp Web. O plano de execução SQL e os tempos reais do banco ainda precisam ser medidos.
- O painel de diagnóstico misturava informações de conexão, fila e atividade. Revisões frequentes limpavam os dados e reiniciavam a espera de consulta, dificultando a leitura.
- A auditoria encontrou corte silencioso acima de 250 mensagens e falha de recuperação sob pressão de fila. As sondas foram sintéticas. A ocorrência desses problemas na instância do usuário continua sem confirmação.

## Entrega em revisão

1. Buscar a primeira página em paralelo com a conversa. Exibir somente após a conversa autorizada e liberar o carregamento sem esperar os painéis opcionais.
2. Agrupar notificações de importação em janelas de 500 ms e executar a reconciliação fora da fila realtime compartilhada. Manter cancelamento ao trocar conversa e revalidar o escopo de leitura.
3. Agrupar a saúde em conexão, fila/falhas e atividade. Mostrar descrição, estado, horário e código por ocorrência. Preservar dados durante atualização e limitar atualizações disparadas por revisões a uma por segundo.
4. Cobrir carregamento parcial e rajadas de histórico com testes. A homologação visual e a medição em produção seguem pendentes.

## Próximas etapas

| Ordem | Trabalho | Critério de aceite |
| --- | --- | --- |
| 1 | Medir GET de conversa, mensagens, notas e tags separadamente, tempo até primeira mensagem, p50/p95/p99 e contagem de consultas por evento | Comparar antes/depois com 50, 500 e 5.000 mensagens e com múltiplas páginas abertas |
| 2 | Verificar EXPLAIN e índices no MariaDB de teste, incluindo piso de visibilidade e histórico | Paginação estável, sem vazamento entre organizações ou escopos de atendente |
| 3 | Corrigir admissão de lotes e recuperação sob pressão do Provider conforme auditoria | 249/250/251 e lotes grandes sem descarte silencioso; recuperação controlada com sessão preservada |
| 4 | Atualizar dependências com avisos e revisar exposição | Checks de segurança e regressão executados; exceções documentadas |
| 5 | Validar na rede local e via túnel após autorização de publicação | Medir RTT, tempo até primeira mensagem e atraso de sincronização; confirmar legibilidade em desktop e mobile |

## Segurança e operação

Preservar sessões, volumes e chaves. Nenhum novo pareamento, envio real, solicitação de histórico ou deploy faz parte dos testes locais. Não registrar conteúdo de mensagens ou credenciais nas métricas. Para rollback, reverter as imagens de Chat e Core/Provider conforme o componente alterado. Confirmar compatibilidade dos contratos antes de implantar versões distintas.
