# Plano de rollback — spam-service

## Identificação

- **Deployment:** `spam-service`, namespace `mlops`.
- **Contêiner:** `api`.
- **Versão estável usada no exercício local:** imagem `spam-service:v1`, construída do código atual validado.
- **Versão com falha:** `spam-service:v2`, imagem de teste local com falha injetada em `/predict`. Nunca publicar no GHCR nem usar no Render.
- **Ambiente:** cluster Kubernetes local do Docker Desktop; este exercício não altera o Render.

## Decisão e comunicação

| Item | Definição |
|---|---|
| **Gatilho** | Reverter se houver mais de 5 erros 5xx em 1 minuto, nenhum pod `Ready`, ou falha observada em `/predict` após uma implantação. Para a simulação, um 500 reproduzível na v2 é suficiente para disparar a reversão. |
| **Quem decide** | Bruno Coimbra, único integrante informado para este repositório. |
| **Comando** | `kubectl rollout undo deployment/spam-service -n mlops`; para uma revisão específica, `kubectl rollout undo deployment/spam-service -n mlops --to-revision=<N>`. Alternativa explícita: `kubectl set image deployment/spam-service api=spam-service:v1 -n mlops`. |
| **Validação** | Confirmar rollout concluído e pod `Ready`; `GET /health` retorna 200; `POST /predict` para texto comum retorna o JSON esperado; consultar `/metrics` e confirmar que novos 5xx pararam e a latência está normal; conferir logs sem novos eventos `ERROR`. |
| **Comunicação** | Bruno registra a ocorrência neste repositório e avisa o professor pelo canal de comunicação da disciplina. Como não há dupla informada, não atribuir aviso ou commit a uma segunda pessoa. |

## Severidade

| Nível | Critério |
|---|---|
| **SEV1** | Serviço fora do ar para todos: nenhum pod pronto. |
| **SEV2** | `/predict` falha para parte das requisições. |
| **SEV3** | Serviço lento, mas funcionando. |
| **SEV4** | Aviso nos logs, sem impacto para usuários. |

## Papéis

Em uma dupla, os papéis devem alternar a cada incidente:

- **Comandante:** avalia severidade e decide entre reverter ou corrigir.
- **Responsável técnico:** investiga, executa a mitigação e valida o serviço.
- **Comunicação:** mantém equipe e professor atualizados.
- **Relator:** registra horários, comandos, evidências e tempos de detecção/recuperação.

Neste exercício individual, Bruno Coimbra acumula os quatro papéis. Se uma segunda pessoa integrar o projeto, alternar os papéis entre os integrantes em exercícios futuros.

### Modelo de atualização

```text
[HH:MM] SEV2: erros no /predict
Impacto: parte das classificações está falhando.
Ação: investigando a versão v2.
Próxima atualização: HH:MM
```

## Fluxo de decisão

1. A falha afeta quem usa o serviço agora? Se não, investigar com calma e manter severidade baixa.
2. Se afeta usuários, houve mudança recente? Se sim, reverter a versão.
3. Se não houve mudança recente, investigar configuração, recursos e dependências; reiniciar ou escalar apenas quando isso for a mitigação adequada.
4. Validar a recuperação em todos os casos. Na dúvida entre corrigir durante o incidente e reverter, reverter primeiro.

## Diagnóstico por tipo de falha

| Falha | Sintomas | Onde olhar | Ação |
|---|---|---|---|
| Imagem com defeito | 5xx aumentam; `/health` continua 200 | `/metrics`, logs do pod e `kubectl logs` | `kubectl rollout undo deployment/spam-service -n mlops` |
| Variável ausente ou errada | `CrashLoopBackOff`; erro de configuração | `kubectl logs <pod> -n mlops --previous`, `kubectl describe pod <pod> -n mlops` | Corrigir a configuração versionada e reiniciar os pods |
| Memória em excesso | Reinícios, `OOMKilled`, latência alta | `kubectl describe pod <pod> -n mlops`, eventos e `/metrics` | Ajustar limite ou código e reiniciar os pods |

**Atenção:** `rollout undo` reverte a revisão do Deployment; não desfaz alterações em ConfigMap nem Secret. Se a causa for configuração, reaplique o ConfigMap correto e execute `kubectl rollout restart deployment/spam-service -n mlops`. A configuração só passa a valer para os pods quando eles reiniciam.

## Procedimento do exercício local

1. Habilitar e iniciar Kubernetes no Docker Desktop; confirmar `kubectl config current-context` como `docker-desktop` e nó `Ready`.
2. Construir `spam-service:v1` a partir do código validado e implantar no namespace `mlops`.
3. Confirmar a saúde e uma classificação normal da v1.
4. Construir `spam-service:v2` com falha deliberada e somente para esta simulação local; atualizar a imagem do contêiner `api`.
5. Enviar texto vazio, observar o 500 em `/metrics` e nos logs e anotar os horários.
6. Executar `kubectl rollout undo deployment/spam-service -n mlops`, registrar horários e validar a v1.
7. Salvar os comandos, resultados e trechos de logs sanitizados em `docs/evidencias/rollback-simulacao.md`.

Exemplo de comandos de inspeção:

```powershell
kubectl rollout history deployment/spam-service -n mlops
kubectl rollout status deployment/spam-service -n mlops
kubectl get pods -n mlops -l app=spam-service -o wide
kubectl logs deployment/spam-service -n mlops --tail=50
kubectl port-forward service/spam-service 8000:8000 -n mlops
```

Com o port-forward ativo, consultar `http://localhost:8000/health`, `http://localhost:8000/metrics` e enviar `POST http://localhost:8000/predict` com JSON conforme o contrato da API.

## Alerta

- **Serviço fora do ar:** três falhas consecutivas em `/health` (checagem a cada 10 segundos) devem gerar alerta e iniciar triagem. Em Kubernetes, verificar também pods não prontos e eventos antes de reiniciar.
- **Erro parcial de classificação:** mais de 5 respostas 5xx em 1 minuto na métrica `/metrics` é gatilho de SEV2 e de avaliação imediata de rollback.
- **Latência alta:** média acima de 500 ms deve gerar investigação de SEV3.

## Limites e segurança da simulação

- `v2` é deliberadamente defeituosa e deve existir somente como imagem local de treinamento; não enviar a tag a um registry, pipeline ou serviço de produção.
- Não guardar API keys, tokens, texto completo de mensagens ou dados pessoais nas evidências.
- O contador de métricas fica em memória e zera quando o pod reinicia; comparar o contador antes e depois do rollback levando isso em conta.
