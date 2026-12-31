# Registro de Incidentes

[English](TROUBLESHOOTING.md) · [Voltar ao projeto](README.pt-BR.md)

Três incidentes reais do pipeline Azure, em junho de 2026. O ambiente já foi encerrado; este registro guarda o diagnóstico, a correção e a lição de cada um.

| # | Incidente | Causa raiz | Correção |
|---|---|---|---|
| 1 | Pipeline falhou por 8 dias sem alerta | Tipo de VM indisponível na região | Troca do tipo de VM do cluster |
| 2 | Erro 3202 em `base_parameters` | Expressão apontava para um parâmetro inexistente | Uso de `@pipeline().RunId` |
| 3 | Cota de CPU excedida | Assinatura limitada a 4 vCPUs | Cluster de nó único |

## Incidente 1: falha silenciosa por 8 dias

**Sintoma.** O gatilho do Data Factory aparecia como `Started`, mas nenhum dado novo chegava desde 6 de junho.

**Diagnóstico.** Cerca de 24 execuções recentes de `pl_ingest_bronze` tinham falhado na mesma atividade. A notificação genérica escondia a causa; a mensagem da atividade a mostrava:

```text
Databricks execution failed with error state: InternalError.
Reason: CLOUD_PROVIDER_RESOURCE_STOCKOUT (CLOUD_FAILURE).
SkuNotAvailable: The requested VM size for resource
'Standard_DS3_v2' is currently not available in location 'brazilsouth'.
```

**Causa raiz.** O Azure não tinha capacidade para aquele tipo de VM na região. Como o gatilho era diário, todas as janelas falhavam.

**Correção.** Troquei o `newClusterNodeType` no linked service do Data Factory para `Standard_D4ds_v5`.

**Lições**

- Pipeline agendado sem alerta de falha é um ponto cego.
- Leia o erro completo da atividade antes de mudar qualquer coisa.
- Nenhuma mudança de código resolve falta de capacidade. É uma decisão de infraestrutura.

## Incidente 2: erro 3202 em `base_parameters`

**Sintoma.** Depois da primeira correção, as novas execuções falhavam em cerca de 5 segundos, com outro erro:

```text
Could not parse request object: Expected both 'key' and 'value'
to be set on elements in the field 'base_parameters'
```

**Diagnóstico.** A falha era rápida demais para ser problema de cluster ou de código, o que indicava uma requisição inválida. Na atividade do notebook, `pipeline_run_id` usava `@pipeline().parameters.pipeline_run_id`, mas o pipeline não tinha esse parâmetro.

**Causa raiz.** A expressão enviava um valor vazio, e a requisição era recusada antes de chegar ao notebook.

**Correção.** Substituí por `@pipeline().RunId`, uma expressão nativa, nas atividades bronze e silver.

**Lições**

- Rode `Validate all` antes de `Publish all`.
- Quando uma atividade falha em segundos, verifique primeiro a requisição.
- Um padrão copiado entre pipelines tende a quebrar em todos. Procure cada ocorrência.

## Incidente 3: cota de CPU excedida

**Sintoma.** Com os dois primeiros problemas resolvidos, surgiu um terceiro erro:

```text
AZURE_QUOTA_EXCEEDED_EXCEPTION (CLIENT_ERROR)
QuotaExceeded: Total Regional Cores quota.
Current Limit: 4, Current Usage: 0, Additional Required: 8.
```

**Causa raiz.** Desta vez o Azure tinha capacidade, mas a assinatura permitia só 4 vCPUs na região e o cluster pedia 8.

**Correção.** Passei para um cluster de nó único (`Standard_DS3_v2`, sem workers), que cabe em 4 vCPUs, e solicitei aumento de cota.

**Lições**

- `SkuNotAvailable` depende do Azure. `QuotaExceeded` depende da sua assinatura. As mensagens se parecem, mas as correções são diferentes.
- Confira a cota regional antes de escolher o tamanho do cluster.
- Para cargas pequenas, um único nó roda Spark sem o custo de máquinas extras.

## Comandos usados

Defina antes:

```bash
FACTORY="<nome-do-data-factory>"; RG="<grupo-de-recursos>"
AFTER="$(date -u -d '1 day ago' +%Y-%m-%dT%H:%M:%SZ)"
BEFORE="$(date -u +%Y-%m-%dT%H:%M:%SZ)"
```

Listar as execuções recentes:

```bash
az datafactory pipeline-run query-by-factory \
  --factory-name "$FACTORY" --resource-group "$RG" \
  --last-updated-after "$AFTER" --last-updated-before "$BEFORE" \
  --query "value[].{status:status, mensagem:message, runId:runId}" -o yaml
```

Ver o erro real de uma execução com falha e os parâmetros que foram de fato enviados:

```bash
RUNID="<id-da-execucao>"
az datafactory activity-run query-by-pipeline-run \
  --factory-name "$FACTORY" --resource-group "$RG" --run-id "$RUNID" \
  --last-updated-after "$AFTER" --last-updated-before "$BEFORE" \
  --query "value[].{atividade:activityName, status:status, erro:error.message, params:input.baseParameters}" -o yaml
```

## O que eu acrescentaria na próxima vez

- [ ] Alertas de falha por e-mail ou Teams.
- [ ] Troca automática entre tipos de VM.
- [ ] Travas de qualidade entre camadas, como parar o silver quando o bronze vier sem linhas.
- [ ] Uma meta de atualidade dos dados.
