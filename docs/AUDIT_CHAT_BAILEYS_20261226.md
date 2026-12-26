# Auditoria do WappHub Chat e Baileys

Data de referência 26/12/2026. Escopo de leitura e testes locais isolados. Nenhum deploy, alteração remota, pareamento ou envio real foi realizado.

## Base examinada

- [WappHub Chat — 39b7f414](https://github.com/uillaneduardo/wapphub-chat/tree/39b7f4147cf5150b2f978ee4d7c957b914c3f0f7)
- [WappHub Core — 0d4356bc](https://github.com/uillaneduardo/wapphub-core/tree/0d4356bc3d40b18def703b55a9c46309b6027ffb), incluindo services/wapphub-provider-web, Worker e contratos.
- [wapphub-bayles-provider](https://github.com/uillaneduardo/wapphub-bayles-provider) estava vazio no acesso consultado. O adapter em uso no código está no Core.
- Baileys fixado em 7.0.0-rc14. A versão em execução no homelab não foi verificada.

## Resumo

A separação Chat → Core/Worker → Provider → Baileys é coerente. O Core controla autorização e domínio. Há persistência criptografada, journal com ACK, deduplicação e replay de interface. Os principais riscos observados são perda silenciosa em lotes grandes, recuperação incompleta após pressão na fila e dependências com avisos de segurança. A integração real com WhatsApp continua dependendo de homologação controlada.

## Achados priorizados

| Prioridade | Evidência e impacto | Ação recomendada |
| --- | --- | --- |
| P0 | O handler de messages.upsert limita notify a 250 antes de contabilizar. Sonda com socket simulado entregou 251, registrou 250 e rejeitou 0. O item excedente não chega ao journal. [baileys.ts L314–321](https://github.com/uillaneduardo/wapphub-core/blob/0d4356bc3d40b18def703b55a9c46309b6027ffb/services/wapphub-provider-web/src/baileys.ts#L314-L321) | Processar em lotes limitados com admissão durável e pressão de retorno. Testar 249/250/251, múltiplos lotes, reinício e duplicatas. |
| P0 | Em SYNC_BACKPRESSURE, processingFailure fecha o socket e persiste FAILED. A elegibilidade de recuperação não inclui esse código. Sonda com falha injetada resultou FAILED, transporte inativo e recoveryEligible=false. [sessions.ts L46–51](https://github.com/uillaneduardo/wapphub-core/blob/0d4356bc3d40b18def703b55a9c46309b6027ffb/services/wapphub-provider-web/src/sessions.ts#L46-L51), [L207–227](https://github.com/uillaneduardo/wapphub-core/blob/0d4356bc3d40b18def703b55a9c46309b6027ffb/services/wapphub-provider-web/src/sessions.ts#L207-L227) | Drenar journal, verificar saúde do armazenamento e retomar sessão existente com backoff limitado. Testar saturação, reinício, falha persistente e ausência de novo QR. |
| P1 | Append fora de bootstrap/histórico aceita apenas janela de 5 minutos. Mensagens mais antigas são omitidas e sinalizadas como limitadas. Não há garantia de recuperar um dia offline. [baileys.ts L314–321](https://github.com/uillaneduardo/wapphub-core/blob/0d4356bc3d40b18def703b55a9c46309b6027ffb/services/wapphub-provider-web/src/baileys.ts#L314-L321) | Tratar cobertura parcial de forma visível, documentar limites e testar reconexão com lacunas. Recuperar somente histórico disponibilizado pelo protocolo e autorizado. |
| P1 | O journal tem limites de 512 eventos, 2 MiB de staging live e 8 MiB por registro criptografado. Cada atualização do vault copia, cifra e sincroniza o registro inteiro. Sob carga há risco de latência e saturação. [events.ts L17–25](https://github.com/uillaneduardo/wapphub-core/blob/0d4356bc3d40b18def703b55a9c46309b6027ffb/services/wapphub-provider-web/src/events.ts#L17-L25), [vault.ts](https://github.com/uillaneduardo/wapphub-core/blob/0d4356bc3d40b18def703b55a9c46309b6027ffb/services/wapphub-provider-web/src/vault.ts) | Medir p95/p99, fsync, RSS, backlog e tempo de drenagem antes de alterar armazenamento. Testar 1/5/16 sessões e Worker indisponível. |
| P1 | npm audit apontou avisos de segurança nas dependências. Chat usa react-router 7.18.4, com avisos de SSR e desserialização. Core/Provider usam zod 4.6.5, fastify 5.12.5 e ws 8.22.0 em suas árvores. A exploração no produto não foi demonstrada. | Atualizar versões compatíveis em PR isolado, revisar lockfiles e verificar advisories e exposição efetiva. Priorizar Zod e ws; testar o caminho WebSocket e limites de entrada. |
| P2 | A UI do provedor faz revalidação a cada 30 s quando visível e o realtime tem watchdog de 20 s, limite de 256 frames e até 8 tentativas automáticas. [WebProvider.tsx L103–116](https://github.com/uillaneduardo/wapphub-chat/blob/39b7f4147cf5150b2f978ee4d7c957b914c3f0f7/src/features/providers/WebProvider.tsx#L103-L116), [realtime.ts L129–192](https://github.com/uillaneduardo/wapphub-chat/blob/39b7f4147cf5150b2f978ee4d7c957b914c3f0f7/src/lib/realtime.ts#L129-L192) | Medir reconexão e recuperação de replay em abas suspensas e redes lentas. Validar se o estado stale é compreensível ao operador. |

P0 indica prioridade de correção por risco de integridade ou continuidade, sem comprovação de incidente atual em produção.

## Segurança e arquitetura

- O Provider valida comandos internos por HMAC, timestamp e nonce persistido. O vault usa AES-256-GCM com escopo autenticado e gravação atômica.
- O Core verifica escopo da organização, permissões e leases na ingestão e no envio. O Chat usa sessão por cookie e proteção CSRF nas mutações. Testes de integração com banco continuam necessários para validar isolamento em execução.
- O envio utiliza outbox e reserva durável antes do transporte. Resultado incerto evita repetição automática. Recibos atualizam estados monotonicamente no caminho examinado.
- O adapter aceita conversas diretas PN/LID e exclui grupos, status e chamadas. Identidades LID não são convertidas em telefone por inferência.
- Baileys é uma integração não oficial baseada no protocolo Web. A disponibilidade depende de mudanças do WhatsApp e não há garantia de acesso a todo histórico. Para operação empresarial crítica, avaliar também a API oficial Meta conforme requisitos comerciais e funcionais.

## Validação executada

| Componente | Resultado |
| --- | --- |
| Chat | lint sem erros, 5 warnings; typecheck e build aprovados; 483/483 testes em 55 arquivos. |
| Provider | lint, typecheck e build aprovados; 155/155 testes sintéticos. |
| Core | lint, typecheck e build aprovados; OpenAPI validado; 25/25 testes unitários selecionados sem banco. |
| Core integrado | Suíte completa não validada. Os testes exigem MariaDB/Redis isolados e NODE_ENV=test. Docker e serviços locais não estavam disponíveis. |
| Segurança | npm audit --omit=dev relatou Chat 2 high; Provider 2 high, 2 moderate, 1 low; Core 5 high, 3 moderate, 1 low. São contagens do relatório npm, incluindo dependências transitivas e metavisos. Não equivalem a falhas exploráveis distintas. A árvore do Core inclui avisos relacionados ao Prisma de desenvolvimento, cuja presença na imagem final deve ser verificada. |

Os testes do Provider foram executados com Node 22 e node --import tsx --test para evitar o IPC Unix bloqueado no ambiente. O comando npm test original do Provider encontrou EPERM no IPC do tsx; a execução equivalente passou. A validação OpenAPI usou configuração fictícia sem conexão a serviços.

## Plano de correção

1. Corrigir admissão e recuperação do Provider em branch isolada. Criar regressões para as duas sondas e testar dedupe após reinício.
2. Atualizar dependências vulneráveis com revisão das versões transitivas e executar as três suítes.
3. Executar integração Core com MariaDB/Redis descartáveis, incluindo autorização negativa entre organizações, envio incerto, recibos fora de ordem e mídia.
4. Medir filas e latência com carga sintética. Definir alertas para transporte inativo, idade da última mensagem, backlog, rejeições e dead letters.
5. Comparar SHAs e imagens com o homelab antes de publicar. Preservar vault, chaves e sessões. Validar recebimento e envio reais somente em homologação autorizada.

## Referências externas

- [Baileys — repositório](https://github.com/WhiskeySockets/Baileys) e [eventos](https://baileys.wiki/concepts/events)
- [Zod — aviso](https://github.com/advisories/GHSA-mrhx-c7xc-m3w5)
- [ws — aviso](https://github.com/advisories/GHSA-37g9-w4hg-h9qr)
- [React Router — aviso de desserialização](https://github.com/advisories/GHSA-qhgm-jj2j-75wj) e [aviso SSR](https://github.com/advisories/GHSA-2rq8-3rm6-2w8f)

As sondas usaram dados fictícios e mocks locais. Não foi possível confirmar a situação do runtime, dos números vinculados ou da homologação visual no homelab.
