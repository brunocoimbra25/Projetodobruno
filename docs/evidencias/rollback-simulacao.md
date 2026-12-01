# Evidências — simulação de rollback local

**Ambiente:** Docker Desktop Kubernetes, contexto `docker-desktop`, namespace `mlops`.  
**Recursos:** Deployment `spam-service`; contêiner `api`; Service `spam-service`.  
**Escopo:** local. Nenhuma imagem foi enviada ao registry e o Render não foi alterado.

## Imagens e preparação

- `spam-service:v1`: código estável do projeto no momento do exercício; label OCI `v1`.
- `spam-service:v2`: cópia temporária do código com validação de texto vazio removida e uma exceção deliberada nesse caso; label OCI `v2`.
- A cópia defeituosa foi criada em `.rollback-v2-build/` somente para construir a imagem. Ela não alterou `app/main.py` e será removida após registrar as evidências.
- O cluster usa containerd e `imagePullPolicy: Never`; foi necessário importar as tags para o nó `desktop-control-plane`. As imagens permaneceram locais.

## Baseline v1

Manifesto implantado com `spam-service:v1`; pod `spam-service-785c6bcbc5-xtxrb` ficou `1/1 Running` e `Ready`.

```text
[2026-11-30 16:27:29 -04:00] BASELINE health=200 body={"status":"ok","versao":"v1","ambiente":"test"}
[2026-11-30 16:27:29 -04:00] BASELINE predict=200 body={"rotulo":"nao_spam","probabilidade":0.6249,"versao":"v1"}
[2026-11-30 16:27:29 -04:00] BASELINE metrics={"requisicoes":282,"erros_5xx":0,"latencia_media_ms":1.7}
```

## Falha controlada na v2

A atualização da v2 foi registrada no terminal às 16:29:19 -04. Durante a inicialização do cluster, o relógio do host e as idades exibidas pelo Kubernetes divergiram em várias horas. Por isso não uso esse horário para calcular o tempo entre deploy e detecção. O horário consistente do erro, rollback e recuperação foi registrado abaixo.

Houve dois problemas de preparação, corrigidos antes da simulação observada:

1. A primeira imagem v2 temporária tinha erro de sintaxe, entrou em `CrashLoopBackOff` e não recebeu o tráfego. `maxUnavailable: 0` manteve a v1 disponível. O log anterior mostrou `SyntaxError`; a cópia foi corrigida, recompilada e a imagem reconstruída.
2. A porta local 8000 já respondia por outro serviço. As primeiras chamadas atingiram esse serviço (v4/dev) e foram descartadas como evidência do cluster. O port-forward foi movido para 127.0.0.1:8001, confirmado pela resposta `/health` v2/teste.

Após confirmar que o pod `spam-service-5787bd5f6b-4ngz2` estava `1/1 Running`, o envio proposital de texto vazio produziu:

```text
[2026-11-30 22:25:11 -04:00] v2 health=200 body={"status":"ok","versao":"v2","ambiente":"test"}
[2026-11-30 22:25:11 -04:00] PRIMEIRO_ERRO predict=500
{"detail":"Falha interna ao processar a solicitação.","request_id":"6b5b60df-d5fb-454b-aca0-cc078126a15e"}
[2026-11-30 22:25:11 -04:00] v2 metrics={"requisicoes":257,"erros_5xx":1,"latencia_media_ms":2.0}
spam-service:v2
```

Linha ERROR sanitizada registrada pela aplicação:

```json
{"hora":"2026-12-01T02:25:11.771239+00:00","nivel":"ERROR","mensagem":"requisicao_falhou","request_id":"6b5b60df-d5fb-454b-aca0-cc078126a15e","metodo":"POST","rota":"/predict","status":500,"duracao_ms":11.46,"erro_tipo":"RuntimeError","erro_mensagem":"Falha interna ao processar a solicitação."}
```

O corpo da mensagem classificada, API key e quaisquer dados pessoais não foram registrados.

## Rollback e recuperação

Comandos usados:

```powershell
kubectl rollout history deployment/spam-service -n mlops
kubectl rollout undo deployment/spam-service -n mlops --to-revision=1
kubectl rollout status deployment/spam-service -n mlops --timeout=180s
```

Saída/horários:

```text
[2026-11-30 22:25:29 -04:00] INICIO_ROLLBACK
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
3         <none>
deployment.apps/spam-service rolled back
deployment "spam-service" successfully rolled out
[2026-11-30 22:25:36 -04:00] FIM_ROLLBACK
image=spam-service:v1 model=v1
spam-service-785c6bcbc5-wfkh2  1/1  Running  0  7s  10.244.0.8
```

As primeiras chamadas imediatamente após o rollback falharam porque o port-forward anterior encerrou quando o endpoint do Service mudou. O túnel foi recriado na porta 8001 e as verificações seguintes chegaram ao pod v1:

```text
[2026-11-30 22:27:00 -04:00] RECUPERACAO health=200 body={"status":"ok","versao":"v1","ambiente":"test"}
[2026-11-30 22:27:00 -04:00] RECUPERACAO predict=200 body={"rotulo":"nao_spam","probabilidade":0.6249,"versao":"v1"}
[2026-11-30 22:27:00 -04:00] RECUPERACAO predict_texto_vazio=422 (esperado 422, sem 5xx)
[2026-11-30 22:27:00 -04:00] RECUPERACAO metrics1={"requisicoes":29,"erros_5xx":0,"latencia_media_ms":1.9}
[2026-11-30 22:27:00 -04:00] RECUPERACAO metrics2={"requisicoes":32,"erros_5xx":0,"latencia_media_ms":1.8}
[2026-11-30 22:27:00 -04:00] RECUPERACAO Nenhum ERROR na réplica ativa nos últimos 2 minutos.
spam-service:v1
spam-service-785c6bcbc5-wfkh2  1/1  Running  0  93s  10.244.0.8
```

**Tempo até detectar:** menos de 1 segundo no cenário controlado; a requisição foi intencional e métricas/log foram consultados no mesmo ciclo.  
**Tempo até recuperar:** 1 minuto e 49 segundos desde o primeiro erro às 22:25:11 até as verificações pós-rollback às 22:27:00. O rollback terminou às 22:25:36.

## Estado final do cluster

Depois de validar o rollback para v1, reimplantei a configuração versionada do projeto para não deixar o cluster local no estado de exercício:

```text
image=classificador-spam:version4 version=v4
deployment "spam-service" successfully rolled out
pod spam-service-6745d957c-4l2wp  1/1  Running  0  10.244.0.9
health=200 body={"status":"ok","versao":"v4","ambiente":"test"}
```

O resultado do rollback v1 foi registrado antes desta limpeza final. A tag defeituosa v2 continua apenas no cache local do Docker; não foi exportada/publicada.
