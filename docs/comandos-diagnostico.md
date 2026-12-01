# Caderno de investigação e comandos de diagnóstico

Comandos para uma investigação local no contexto `docker-desktop` e namespace `mlops`. O conjunto abaixo é somente diagnóstico; os comandos que alteram o cluster estão identificados como mitigação.

## 1. Observar: cluster, Deployment e pods

```powershell
kubectl config current-context
kubectl get nodes -o wide
kubectl get deployment spam-service -n mlops -o wide
kubectl rollout status deployment/spam-service -n mlops --timeout=60s
kubectl get pods -n mlops -l app=spam-service -o wide
kubectl get rs -n mlops -l app=spam-service -o wide
```

## 2. Delimitar: eventos, probes, reinícios e configuração

```powershell
kubectl describe deployment spam-service -n mlops
kubectl describe pod -n mlops <nome-do-pod>
kubectl get events -n mlops --sort-by=.lastTimestamp
kubectl get deployment spam-service -n mlops -o jsonpath='{.spec.template.spec.containers[0].image}'
kubectl get pod -n mlops <nome-do-pod> -o jsonpath='{.status.containerStatuses[*].restartCount}'
```

Logs do contêiner ativo e da tentativa anterior (útil para `CrashLoopBackOff`):

```powershell
kubectl logs deployment/spam-service -n mlops --tail=100
kubectl logs -n mlops <nome-do-pod> -c api --previous --tail=100
```

Não use `kubectl get secret -o yaml` em capturas ou relatórios. Registre apenas o nome da variável ausente ou o tipo do erro; nunca copie seu valor.

## 3. Levantar hipóteses e testar sinais da aplicação

Inicie um túnel para uma porta local livre; a porta 8001 evita conflito com Docker Compose na 8000:

```powershell
kubectl port-forward -n mlops service/spam-service 8001:8000
```

Em outro terminal:

```powershell
Invoke-RestMethod http://127.0.0.1:8001/health
Invoke-RestMethod http://127.0.0.1:8001/ready
Invoke-RestMethod http://127.0.0.1:8001/metrics
Invoke-RestMethod -Method Post `
  -Uri http://127.0.0.1:8001/predict `
  -ContentType 'application/json' `
  -Body '{"texto":"mensagem de teste não sensível"}'
```

Compare horários e não aceite `/health=200` isoladamente como prova de que `/predict` funciona. Use `/metrics`, logs e eventos no mesmo intervalo. Em PowerShell, filtrar linhas de erro:

```powershell
kubectl logs deployment/spam-service -n mlops --since=10m | Select-String '"nivel": "ERROR"'
```

## 4. Conter e confirmar recuperação

**Mitigação — altera o Deployment; execute somente após decidir o rollback:**

```powershell
kubectl rollout history deployment/spam-service -n mlops
kubectl rollout undo deployment/spam-service -n mlops
kubectl rollout status deployment/spam-service -n mlops --timeout=180s
```

Se a causa for ConfigMap ou Secret, `rollout undo` não restaura sua versão. Reaplique o objeto correto de fonte segura e reinicie:

```powershell
kubectl apply -f <configmap-correto.yaml>
kubectl rollout restart deployment/spam-service -n mlops
kubectl rollout status deployment/spam-service -n mlops --timeout=180s
```

Depois confirme `/health=200`, `POST /predict` no formato esperado, pods `Ready`, métricas sem novos 5xx, latência dentro do normal e ausência de novos ERROR.

## Caderno de investigação

Use uma linha por fato. Escreva horário em um único fuso com offset e indique fonte. Não misture horário do host, do contêiner e do cluster sem conversão explícita.

| Hora (ISO 8601 com offset) | Observação | Hipótese | Teste | Resultado / fonte |
|---|---|---|---|---|
| AAAA-MM-DD HH:MM:SS -04:00 | Sintoma visto | Causa possível | Comando/rota consultado | Evidência que confirma ou descarta |

Anote no início se os relógios divergirem. Ao salvar logs, remova texto de usuário, dados pessoais, API keys, tokens e valores de Secret.
