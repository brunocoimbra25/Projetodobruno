# Relatório técnico — simulação local e verificação da v2 remota

**Data:** 2026-11-30 (Manaus)
**Ambiente:** cluster Kubernetes local do Docker Desktop (`docker-desktop`, namespace `mlops`)
**Severidade:** SEV2 — falha funcional em uma condição de entrada
**Autor/relator:** Bruno Coimbra

**Formato de todos os horários da linha do tempo:** UTC (`Z`).

## 1. Resumo

Na simulação local, a imagem de treinamento v2 respondeu 500 em `/predict` para texto vazio.
`/health` permaneceu 200, mas `/metrics` contou um erro 5xx e o log JSON registrou `RuntimeError`.
A revisão estável v1 foi restaurada com `kubectl rollout undo --to-revision=1`.
Após validar a v1, o manifesto atual v4 foi reaplicado e confirmado saudável no cluster local.
Não houve impacto em produção; o Render não foi alterado e a v2 não foi publicada.

## 2. Impacto

- **Usuários afetados:** nenhum usuário de produção. Exercício controlado no cluster local; a checagem pública posterior confirmou Render v4/production com HTTP 200.
- **Rotas afetadas:** `/predict` para texto vazio retornou 500 na v2. `/health` seguiu 200. Uma classificação comum na v1 retornou 200.
- **Janela observada:** primeiro erro às `2026-12-01T02:25:11Z`; recuperação validada às `2026-12-01T02:27:00Z`.
- **Efeito:** erro funcional reproduzido para a entrada de teste; serviço permaneceu disponível pela estratégia de rollout com `maxUnavailable: 0`.

## 3. Linha do tempo

Todos os horários abaixo estão em UTC (`Z`). Os horários foram convertidos das saídas do terminal em Manaus (UTC-04:00) e do log da aplicação em UTC. Durante a inicialização do cluster, o relógio do host e as idades exibidas pelo Kubernetes divergiram; o horário do deploy não é usado para calcular duração até a detecção. Os eventos da janela 02:25–02:27Z têm registros consistentes.

| Hora | Fato | Fonte |
|---|---|---|
| 2026-11-30T20:27:29Z | Baseline v1: health 200, predict 200, 5xx=0. | Saída HTTP e `/metrics`, `docs/evidencias/rollback-simulacao.md` |
| 2026-11-30T20:29:19Z | Horário do terminal ao iniciar o deploy local da v2. | Saída de terminal da simulação; relógio depois divergiu |
| 2026-12-01T02:25:11Z | `/health` 200 na v2; texto vazio em `/predict` retornou 500; métrica `erros_5xx=1`. | HTTP e `/metrics`, evidências da simulação |
| 2026-12-01T02:25:11Z | Detecção no mesmo ciclo: log JSON registrou status 500 e `erro_tipo=RuntimeError`. | `kubectl logs`, trecho sanitizado nas evidências |
| 2026-12-01T02:25:29Z | Início do rollback para revisão 1. | Registro de terminal |
| 2026-12-01T02:25:36Z | Rollout da v1 concluído. | `kubectl rollout status` |
| 2026-12-01T02:27:00Z | Recuperação: health 200, predict comum 200, texto vazio 422, 5xx=0 e nenhum ERROR recente. | HTTP, `/metrics` e logs da réplica ativa |
| 2026-12-01T02:39:48Z | Estado atual conferido: nó Ready, pod 1/1 Running, rollout concluído, imagem version4. | `docs/evidencias/estado-cluster-2026-11-30.md` |
| 2026-12-01T02:58:41Z | Health público do Render confirmou HTTP 200, v4/production. | GET público a `/health`, saída em `docs/evidencias/estado-cluster-2026-11-30.md` |
| 2026-12-01T03:16:24Z | Consulta aos refs confirmou branches `main` e `ci-evidence/red-demo`; `v2` existe como tag no commit `6afecda`, não como branch. A execução CI associada à tag concluiu com sucesso. | `git ls-remote --heads/--tags origin` e API pública Actions; link em `docs/evidencias-ci.md` |
| 2026-12-01T03:09:26Z | O pod de teste foi agendado com a referência `classificador-spam:professor-v2`; eventos registraram `ErrImageNeverPull` até 03:10:42Z porque a imagem ainda não existia localmente. O pod v4 antigo permaneceu disponível por `maxUnavailable: 0`. | Eventos do pod `spam-service-5dbdb4cd65-zgtf7` e estado do Deployment |
| 2026-12-01T03:16:53Z | Imagem v4 restaurada e Deployment confirmado `1/1 Available`; o serviço voltou ao estado final esperado. | `kubectl get deployment/pods -n mlops` |
| 2026-12-01T03:29:13Z | Workflow do commit `3c95df0` concluiu com `testes`, `lint`, `publicar` e `deploy_test` em sucesso. | [GitHub Actions run 46568690124](https://github.com/brunocoimbra25/Projetodobruno/actions/runs/46568690124) |
| 2026-12-01T03:31:18Z | Health público do Render respondeu HTTP 200 com `versao=v4` e `ambiente=production`. | Consulta GET ao endpoint público, registrada em `docs/evidencias-ci.md` |

**Tempo até detectar:** menos de 1 segundo no cenário controlado; a falha foi injetada e consultada no mesmo ciclo.
**Tempo até recuperar:** 1 minuto e 49 segundos do primeiro erro à validação completa.

## 4. Evidências

- [Saídas HTTP, métricas, logs JSON e rollback](evidencias/rollback-simulacao.md).
- [Estado atual do cluster](evidencias/estado-cluster-2026-11-30.md).
- [Caderno de comandos e investigação](comandos-diagnostico.md).
- Não foram incluídas capturas de tela binárias nesta execução; os resultados e trechos de log foram copiados como texto. Os logs foram sanitizados: não incluem texto classificado, API key, token ou dado pessoal.
- A lista de refs remotos mostrou as branches `main` e `ci-evidence/red-demo`, e as tags `v1` e `v2`. Portanto, não havia uma branch v2 do professor para investigar; havia uma tag v2 no commit `6afecda`. A execução de CI dessa tag passou, o que não comprova o comportamento HTTP. O build local da tag não terminou, então não foi possível implantá-la e observar suas rotas. Nenhum diff foi aberto.
- Durante a preparação, uma tentativa de usar uma imagem local ainda inexistente criou um pod `ErrImageNeverPull`. O pod v4 anterior permaneceu disponível, o Render não foi alterado e a imagem v4 foi restaurada. Esse erro foi de procedimento da simulação e não é evidência contra a tag v2.

## 5. Causa provável

**Confirmada somente para a imagem local de treinamento anterior:** a requisição de texto vazio atingiu um caminho que lançou `RuntimeError`; o servidor transformou a exceção em 500. A confirmação se baseia na reprodução HTTP, no incremento `erros_5xx=1` e no evento JSON correspondente. Para a tag remota `v2`, não há causa confirmada: o build não concluiu e não houve teste de runtime. A branch v2 mencionada no exercício não estava nos refs remotos consultados.

| Hipótese | Evidência que confirma | Evidência que descarta | Conclusão |
|---|---|---|---|
| Falha funcional na imagem v2 local | `/predict` vazio 500; log `RuntimeError`; `/metrics` 5xx subiu para 1; health ficou 200. | Classificação comum voltou a 200 após rollback v1. | Confirmada para a simulação local. |
| Falta de configuração/Secret | Não há evidência de variável obrigatória ausente no log do pod saudável v2. | V2 estava Running/Ready e atendia `/health`; não houve `CrashLoopBackOff` na reprodução válida. | Descartada para o 500 observado. |
| OOM/memória | Manifesto tem limite 256Mi. | Na reprodução válida não houve `OOMKilled`, reinício ou latência anormal; log registrou `RuntimeError`. | Descartada para o 500 observado. |
| Defeito na v2 remota do professor | Não há branch v2; há uma tag v2 e CI verde no commit `6afecda`. | Build local da tag não concluiu; não houve deploy/HTTP de runtime dessa tag. | Não avaliada; pedir ao professor a branch correta ou imagem executável. |

## 6. Mitigação e recuperação

- **Decisão:** reverter a revisão de imagem para a v1 estável.
- **Comando:** `kubectl rollout undo deployment/spam-service -n mlops --to-revision=1`.
- **Validação:** rollout concluído; `/health=200`; POST comum em `/predict=200`; entrada vazia voltou a 422; métrica manteve 5xx em zero; latência média observada de 1,8–1,9 ms; sem novos ERROR na réplica ativa.
- **Estado final local:** manifesto atual reaplicado; Deployment usa `classificador-spam:version4`, pod `1/1 Running`, `/health=200`.
- **Simulação da tag remota v2:** não concluída. A referência de imagem temporária ausente provocou `ErrImageNeverPull` no pod novo; o pod v4 antigo manteve `Available=1`, e a v4 foi restaurada às `2026-12-01T03:16:53Z`.
- **Comunicação:** ainda não há segundo integrante informado. O professor ainda precisa ser convidado ao repositório; convite não foi enviado nesta execução.

## 7. Ações corretivas e preventivas

| Ação | Tipo (corretiva/preventiva) | Responsável | Prazo | Como verificar |
|---|---|---|---|---|
| Restaurar o manifesto versionado v4 após o treino local | Corretiva | Bruno Coimbra | Concluído em 2026-11-30 | Deployment v4 e pod Ready, evidência do cluster |
| Manter a v2 de treinamento somente no Docker local | Preventiva | Bruno Coimbra | Imediato; aplicado | Tag não foi enviada ao registry; Render inalterado |
| Cobrir texto vazio com teste no CI | Preventiva | Bruno Coimbra | Próxima atualização do CI | Teste falha na regressão e passa após correção |
| Usar porta livre e confirmar versão por `/health` antes de coletar evidência | Preventiva | Bruno Coimbra | Próximo exercício | URL local retorna a versão esperada |
| Repetir o exercício quando a branch v2 do professor estiver disponível | Corretiva/validação | Bruno Coimbra | Quando a branch for criada | Observar sinais sem ler o diff e anexar nova linha do tempo |

## 8. Melhorias de observabilidade

- **Logs:** para o cenário local, já havia request ID, rota, status, duração, tipo e mensagem segura do erro; não faltou dado para correlacionar o 500. Manter a regra de não registrar conteúdo classificado nem segredo.
- **Métricas:** `/metrics` tem requisições, 5xx e latência média. A métrica é acumulada em memória e reinicia com o pod; considerar janela/contagem por intervalo e métrica de memória/reinícios para triagem de OOM.
- **Alertas:** automatizar aviso para mais de 5 erros 5xx/minuto, três falhas consecutivas de health, pods não Ready/CrashLoopBackOff e latência média >500 ms; definir destinatário/canal.
- **Pipeline e deploy:** workflow possui dois portões independentes (`testes` e `lint`); publicação depende de ambos e `deploy_test` aciona o Render após publicar no push da `main`. O run `46568690124` concluiu os quatro jobs com sucesso; o health público depois respondeu v4/production com HTTP 200. As evidências verde/vermelha estão em `docs/evidencias-ci.md`.
- **Operação:** probes `/health` e `/ready` foram vistas em `kubectl describe`; o CronJob `spam-health-check` executou com status HTTP 200; o procedimento de rollback local foi exercitado e validado.
