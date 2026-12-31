# Incident Log

[Português](TROUBLESHOOTING.pt-BR.md) · [Back to the project](README.md)

Three real incidents from the Azure pipeline in June 2026. The environment has since been shut down; this log keeps the diagnosis, the fix and the lesson from each one.

| # | Incident | Root cause | Fix |
|---|---|---|---|
| 1 | Pipeline failed for 8 days without an alert | VM type unavailable in the region | Changed the cluster VM type |
| 2 | Error 3202 on `base_parameters` | Expression pointed to a parameter that did not exist | Used `@pipeline().RunId` |
| 3 | CPU quota exceeded | Subscription limited to 4 vCPUs | Single-node cluster |

## Incident 1: silent failure for 8 days

**Symptom.** The Data Factory trigger showed `Started`, but no new data had arrived since June 6.

**Diagnosis.** About 24 recent runs of `pl_ingest_bronze` had failed at the same activity. The generic notification hid the cause; the activity message showed it:

```text
Databricks execution failed with error state: InternalError.
Reason: CLOUD_PROVIDER_RESOURCE_STOCKOUT (CLOUD_FAILURE).
SkuNotAvailable: The requested VM size for resource
'Standard_DS3_v2' is currently not available in location 'brazilsouth'.
```

**Root cause.** Azure had no capacity for that VM type in the region. The trigger ran daily, so every window failed.

**Fix.** Changed `newClusterNodeType` in the Data Factory linked service to `Standard_D4ds_v5`.

**Lessons**

- A scheduled pipeline without failure alerts is a blind spot.
- Read the full activity error before changing anything.
- No code change fixes a capacity shortage. It is an infrastructure decision.

## Incident 2: error 3202 on `base_parameters`

**Symptom.** After the first fix, new runs failed in about 5 seconds with a different error:

```text
Could not parse request object: Expected both 'key' and 'value'
to be set on elements in the field 'base_parameters'
```

**Diagnosis.** The failure was too fast to be a cluster or code problem, which suggested an invalid request. In the notebook activity, `pipeline_run_id` used `@pipeline().parameters.pipeline_run_id`, but the pipeline had no such parameter.

**Root cause.** The expression sent an empty value, and the request was rejected before reaching the notebook.

**Fix.** Replaced it with `@pipeline().RunId`, a native expression, in both the bronze and silver activities.

**Lessons**

- Run `Validate all` before `Publish all`.
- When an activity fails within seconds, check the request first.
- A pattern copied across pipelines tends to break in all of them. Search for every occurrence.

## Incident 3: CPU quota exceeded

**Symptom.** With the first two issues fixed, a third error appeared:

```text
AZURE_QUOTA_EXCEEDED_EXCEPTION (CLIENT_ERROR)
QuotaExceeded: Total Regional Cores quota.
Current Limit: 4, Current Usage: 0, Additional Required: 8.
```

**Root cause.** This time Azure had capacity, but the subscription allowed only 4 vCPUs in the region and the cluster asked for 8.

**Fix.** Switched to a single-node cluster (`Standard_DS3_v2`, no workers), which fits in 4 vCPUs, and requested a quota increase.

**Lessons**

- `SkuNotAvailable` depends on Azure. `QuotaExceeded` depends on your subscription. The messages look alike, but the fixes differ.
- Check the regional quota before choosing the cluster size.
- For small workloads, a single node runs Spark without the cost of extra machines.

## Commands used

Set these first:

```bash
FACTORY="<data-factory-name>"; RG="<resource-group>"
AFTER="$(date -u -d '1 day ago' +%Y-%m-%dT%H:%M:%SZ)"
BEFORE="$(date -u +%Y-%m-%dT%H:%M:%SZ)"
```

List recent runs:

```bash
az datafactory pipeline-run query-by-factory \
  --factory-name "$FACTORY" --resource-group "$RG" \
  --last-updated-after "$AFTER" --last-updated-before "$BEFORE" \
  --query "value[].{status:status, message:message, runId:runId}" -o yaml
```

Get the real error of a failed run, and the parameters that were actually sent:

```bash
RUNID="<run-id>"
az datafactory activity-run query-by-pipeline-run \
  --factory-name "$FACTORY" --resource-group "$RG" --run-id "$RUNID" \
  --last-updated-after "$AFTER" --last-updated-before "$BEFORE" \
  --query "value[].{activity:activityName, status:status, error:error.message, params:input.baseParameters}" -o yaml
```

## What I would add next time

- [ ] Failure alerts by e-mail or Teams.
- [ ] Automatic fallback between VM types.
- [ ] Quality gates between layers, such as stopping silver when bronze has no rows.
- [ ] A data freshness target.
