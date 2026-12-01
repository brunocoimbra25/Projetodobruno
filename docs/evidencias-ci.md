# Evidências do CI

As execuções estão disponíveis na aba Actions do GitHub:

- [Pipeline verde em `main` (testes, Ruff, publicação e deploy condicional)](https://github.com/brunocoimbra25/Projetodobruno/actions/runs/45730549438)
- [Pipeline vermelho controlado: expectativa do teste propositalmente incorreta](https://github.com/brunocoimbra25/Projetodobruno/actions/runs/45731036573)
- [Pipeline verde depois de corrigir a expectativa](https://github.com/brunocoimbra25/Projetodobruno/actions/runs/45731149751)
- [Pipeline verde do commit `3c95df0`: testes, lint, publicação e deploy no Render](https://github.com/brunocoimbra25/Projetodobruno/actions/runs/46568690124)

A falha controlada foi feita apenas na branch `ci-evidence/red-demo`; a publicação da imagem
foi ignorada nessa branch. O código correto permaneceu em `main` e foi validado com seis testes
locais e seis testes no container Linux Python 3.12, além do Ruff.

Em 2026-12-01T02:58:41Z, `/health` do Render retornou HTTP 200 com `versao=v4` e
`ambiente=production`. Consulte a [URL pública de health](https://projetodobruno.onrender.com/health).

A execução [CI do commit da tag `v2`](https://github.com/brunocoimbra25/Projetodobruno/actions/runs/45731955969)
concluiu com sucesso. A API do GitHub indica `event=push`, `head_branch=v2` e o SHA `6afecda`; a
consulta aos refs confirma que `v2` é uma **tag**, não uma branch. O CI verde valida os portões
configurados, mas não substitui uma verificação HTTP do runtime dessa imagem.

O push do commit `3c95df0` terminou em **2026-12-01T03:29:13Z** com todos os jobs verdes: `testes`,
`lint`, `publicar` e `deploy_test`. Às **2026-12-01T03:31:18Z**, o health público do Render
respondeu HTTP 200 com `versao=v4` e `ambiente=production`.

## Verificação local da imagem Docker

Imagem: `classificador-spam:version4`. O container ficou `Healthy` com a porta
`127.0.0.1:8000->8000/tcp`. Foram verificados `/`, `/health`, `/ready`, `/metrics` e duas
previsões (`spam` e `nao_spam`). A chave foi lida em memória do `.env` e não foi incluída nos
comandos registrados, nos logs ou no Git.

## Kubernetes

Os manifestos estão em `k8s/`. Em 2026-12-01T02:39:48Z, o contexto `docker-desktop`, nó
`desktop-control-plane` (`Ready`), pod do `spam-service` (`1/1 Running`) e rollout foram
confirmados. `kubectl describe pod` confirmou probes e recursos; a saída sanitizada está em
[`evidencias/estado-cluster-2026-11-30.md`](evidencias/estado-cluster-2026-11-30.md).

O CronJob `spam-health-check` (`*/5 * * * *`) foi aplicado às 2026-12-01T02:50:12Z. O primeiro
Job terminou `Complete` (1/1, 4 s) e registrou `{"status":"health_check_ok","http_status":200}`.
A evidência de probes, recursos, rollout e Job está em
[`evidencias/estado-cluster-2026-11-30.md`](evidencias/estado-cluster-2026-11-30.md). O roteiro de
diagnóstico está em [`comandos-diagnostico.md`](comandos-diagnostico.md).
