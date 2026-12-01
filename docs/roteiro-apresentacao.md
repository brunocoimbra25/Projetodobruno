# Roteiro de apresentação — investigação e rollback

**Duração sugerida:** 4–5 minutos.
**Apresentador:** Bruno Coimbra. O projeto tem um integrante informado, então este roteiro não inventa uma segunda pessoa para dividir a fala.

## 1. Contexto e sintoma (aprox. 45 s)

> “O projeto é uma API de classificação de spam executada em Docker Desktop Kubernetes. Na simulação local, a v2 respondeu 500 no `/predict` para uma entrada vazia, embora `/health` continuasse 200. Isso mostrou por que uma rota de health sozinha não confirma que a função principal está operando.”

## 2. Investigação com evidências (aprox. 1 min)

> “Segui a ordem observar, delimitar, levantar hipóteses, testar e confirmar. Comparei a imagem e a linha do tempo do rollout, verifiquei o alcance da falha, consultei `/metrics`, logs JSON, pods e eventos. A métrica `erros_5xx` mudou de zero para um, e o log registrou a rota, o status e `RuntimeError`, com request ID e sem o texto classificado.”

Mostrar: [evidências da simulação](evidencias/rollback-simulacao.md) e, se solicitado, [comandos de diagnóstico](comandos-diagnostico.md).

## 3. Mitigação e recuperação (aprox. 1 min)

> “Classifiquei o caso como SEV2 porque a classificação falhou em uma condição de entrada, mas o serviço não ficou fora do ar para todos. Executei `kubectl rollout undo` para a revisão estável v1. O rollout concluiu, `/health` voltou 200, uma classificação comum voltou 200, texto vazio foi rejeitado com 422, os novos 5xx pararam e não houve ERROR novo na réplica ativa. Depois restaurei o manifesto do projeto para a imagem v4.”

## 4. Operação e prevenção (aprox. 1 min)

> “O Deployment usa startup, readiness e liveness probes, requests de CPU e memória e limite de memória. O CronJob `spam-health-check` roda a cada cinco minutos; a primeira execução registrada concluiu e recebeu HTTP 200. O pipeline tem os portões de testes e Ruff; publicação depende de ambos e o job de deploy aciona o Render na branch principal.”

Mostrar: [estado do cluster e probes](evidencias/estado-cluster-2026-11-30.md), [evidências de CI](evidencias-ci.md) e [plano de rollback](plano-rollback.md).

## 5. Limites e próximos passos (aprox. 30 s)

> “A simulação funcional documentada foi local. Na consulta ao remoto, não havia branch v2; havia uma tag v2 com CI verde. O build da tag não concluiu, então não atribuímos a ela a falha nem confirmamos seu runtime. Quando o professor disponibilizar a branch ou uma imagem executável, a triagem deve usar sinais observáveis sem ler o diff. O Render continuou em v4/production com HTTP 200.”

## Perguntas

- Por que `/health=200` não descarta uma falha em `/predict`?
- Que sinais diferenciam defeito de imagem, configuração ausente e OOMKilled?
- O que `rollout undo` não reverte?
- Como validar que a recuperação ocorreu, além de conferir que o pod está `Running`?
