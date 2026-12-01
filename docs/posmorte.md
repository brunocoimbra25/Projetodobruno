# Pós-morte: simulação de rollback da imagem v2

**Data:** 2026-11-30 (Manaus)
**Severidade:** SEV2 — `/predict` falhou na imagem v2 de teste.  
**Ambiente:** cluster local Kubernetes do Docker Desktop; sem impacto em produção ou no Render.

**Formato dos horários:** UTC (`Z`).

## Resumo e impacto

A imagem v2 defeituosa foi implantada no cluster local. Uma requisição de texto vazio em `/predict` devolveu 500. `/health` continuou 200, enquanto `/metrics` registrou `erros_5xx=1` e os logs JSON registraram `RuntimeError`. A revisão estável v1 foi restaurada por `rollout undo --to-revision=1`.

Nenhum usuário de produção foi afetado. Depois de validar a recuperação v1, o Deployment local foi restaurado para o manifesto atual `classificador-spam:version4`; o pod final ficou `Ready` e `/health` retornou 200/v4. Os detalhes e saídas sanitizadas estão em `docs/evidencias/rollback-simulacao.md`.

## Linha do tempo

| Hora (Manaus, UTC-4) | Evento |
|---|---|
| 2026-11-30T20:27:29Z | Baseline v1: `/health=200`, `/predict=200`, `erros_5xx=0`. |
| 2026-11-30T20:29:19Z | Horário do terminal ao aplicar a imagem de teste v2. A leitura de relógio/idade do cluster divergiu depois; não calcular duração deste marco até o erro. |
| 2026-12-01T02:25:11Z | A v2 corrigida estava `Running/Ready`; `/health` confirmou `v2/test` em um port-forward dedicado na porta 8001. |
| 2026-12-01T02:25:11Z | Primeiro 500 controlado em `/predict` com texto vazio; `/health` 200; `/metrics` mostrou `erros_5xx=1`; log ERROR registrou `RuntimeError`. |
| 2026-12-01T02:25:11Z | Problema detectado no mesmo ciclo de verificação (menos de 1 segundo, por ser injeção e observação deliberadas). |
| 2026-12-01T02:25:29Z | Início do rollback para a revisão 1. |
| 2026-12-01T02:25:36Z | Rollout v1 concluído. |
| 2026-12-01T02:27:00Z | Recuperação validada: `/health=200`, `/predict=200`, vazio `422`, `erros_5xx=0`, latência média de 1,8–1,9 ms e nenhum ERROR recente na réplica ativa. |
| 2026-12-01T02:39:48Z | Manifesto do projeto reaplicado; cluster local voltou a `classificador-spam:version4`, pod `Ready`, `/health=200`. |

**Tempo até detectar:** menos de 1 segundo a partir do primeiro erro observado.  
**Tempo até recuperar:** 1 minuto e 49 segundos do primeiro erro à validação completa da recuperação.

> A primeira construção temporária de v2 teve erro de sintaxe e entrou em `CrashLoopBackOff`; foi corrigida antes do incidente simulado. A v1 permaneceu atendendo por `maxUnavailable: 0`. A porta 8000 também estava ocupada por outro serviço local, então as chamadas de evidência foram refeitas em `127.0.0.1:8001`. Esses desvios estão descritos em `docs/evidencias/rollback-simulacao.md`.

## Causa raiz — cinco porquês

1. **Por que** `/predict` devolveu 500? A imagem de teste v2 lançou uma exceção ao receber texto vazio.
2. **Por que** a exceção foi alcançada? A cópia de teste removeu a validação de entrada para simular a regressão solicitada.
3. **Por que** `/health` não detectou o problema? A rota verifica disponibilidade da aplicação, e não o comportamento funcional do classificador.
4. **Por que** o problema foi detectável mesmo com health 200? Métricas e logs registram o status real da rota `/predict` e o tipo de exceção.
5. **Por que** a recuperação foi possível? A revisão estável v1 foi mantida no histórico do Deployment e as probes mantiveram a réplica anterior disponível até a nova estar pronta.

## O que funcionou e o que não

- A simulação ficou isolada no cluster local; o Render e o registry não foram alterados.
- O `rollout undo --to-revision=1` restaurou a imagem v1 e a réplica ficou `Ready`.
- `/health` não denunciou a falha funcional, mas `/metrics` e logs JSON mostraram o 500 sem registrar o conteúdo do usuário.
- O primeiro build temporário v2 tinha erro de sintaxe; identificar o `CrashLoopBackOff` antes de provocar tráfego evitou confundir falha de inicialização com erro de `/predict`.
- A porta 8000 apontou a verificação inicial para outro serviço local; o port-forward dedicado na 8001 resolveu a ambiguidade.
- O port-forward terminou durante a troca de endpoint no rollback; recriá-lo permitiu concluir a validação.
- Bruno Coimbra é o único integrante informado; por isso não houve alternância de papéis nem comunicação a um segundo integrante.

## Ações corretivas e preventivas

| Ação | Tipo | Responsável | Prazo |
|---|---|---|---|
| Restaurar o manifesto versionado v4 no cluster após concluir o treino | Corretiva | Bruno Coimbra | Concluído em 2026-11-30 |
| Manter a imagem defeituosa v2 fora do registry e da pipeline | Preventiva | Bruno Coimbra | Imediato; aplicada |
| Manter teste de entrada vazia no portão de CI para impedir regressão semelhante | Preventiva | Bruno Coimbra | Próxima atualização do CI |
| Usar porta livre e confirmar `/health`/versão antes de coletar evidências via port-forward | Preventiva | Bruno Coimbra | Próximo exercício |
