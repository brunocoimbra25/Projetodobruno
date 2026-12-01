# Verificação do cluster local — 2026-11-30

**Horário:** 2026-12-01T02:39:48Z
**Fonte:** saída de `kubectl` no PowerShell; contexto local.

```text
kubectl config current-context
docker-desktop

kubectl get nodes -o wide
NAME                    STATUS   ROLES           VERSION   INTERNAL-IP
desktop-control-plane   Ready    control-plane   v1.36.1   172.19.0.2

kubectl get pods -n mlops -o wide
NAME                           READY   STATUS    RESTARTS
spam-service-6745d957c-4l2wp   1/1     Running   0

kubectl rollout status deployment/spam-service -n mlops
deployment "spam-service" successfully rolled out

Deployment image: classificador-spam:version4
```

Estado observado: o nó está Ready, o pod da API está Running/Ready e o rollout terminou. Esta evidência confirma apenas o estado no horário acima; não substitui nova verificação após outra implantação.

## Probes, recursos e tarefa recorrente

**Horário da inspeção:** 2026-12-01T02:49:31Z. A saída de `kubectl describe pod` confirmou:

```text
Image: classificador-spam:version4
State: Running
Ready: True
Restart Count: 0
Limits: memory 256Mi
Requests: cpu 100m, memory 128Mi
Liveness: GET /health, delay 10s, period 10s
Readiness: GET /ready, period 5s
Startup: GET /ready, period 5s
Environment: APP_ENV=test, MODEL_VERSION=v4
API_KEY: vem do Secret spam-api-key (valor não exibido)
```

Às **2026-12-01T02:50:12Z**, apliquei `k8s/cronjob-health.yaml`. O recurso `spam-health-check` foi criado com agenda `*/5 * * * *`.

Na primeira execução agendada, o Job `spam-health-check-29934895` terminou `Complete` (1/1, 4 s). Em **2026-12-01T02:56:03Z**, seu log foi:

```json
{"status":"health_check_ok","http_status":200}
```

Na mesma verificação, `kubectl rollout status deployment/spam-service -n mlops` retornou `successfully rolled out`; o Deployment permaneceu 1/1 disponível na imagem `classificador-spam:version4`.

## Verificação do deploy online

Em **2026-12-01T02:58:41Z**, a consulta pública ao endpoint de health do Render respondeu:

```text
GET https://projetodobruno.onrender.com/health
HTTP 200
{"status":"ok","versao":"v4","ambiente":"production"}
```

## Verificação posterior da v2 remota e restauração

Em **2026-12-01T03:16:24Z**, a consulta read-only aos refs remotos mostrou branches `main` e
`ci-evidence/red-demo`, e tags `v1` (`820e938`) e `v2` (`6afecda`). A tag v2 tem execução de CI
concluída com sucesso, mas não havia uma branch v2. O build local isolado da tag não terminou; não
foi possível verificar seu comportamento HTTP e nenhuma causa foi atribuída a ela.

Às **2026-12-01T03:09:26Z**, durante a preparação, o Deployment recebeu temporariamente a
referência local `classificador-spam:professor-v2`, que ainda não existia no Docker Desktop. Os
eventos registraram `ErrImageNeverPull` até **2026-12-01T03:10:42Z**; o pod antigo permaneceu
`1/1 Running` e `Available=1` graças a `maxUnavailable: 0`. Isso foi um erro de preparação do
exercício, não evidência de defeito na tag.
Às **2026-12-01T03:16:53Z**, a imagem `classificador-spam:version4` foi restaurada e o Deployment
voltou a `1/1 Available`. O Render não foi alterado.
