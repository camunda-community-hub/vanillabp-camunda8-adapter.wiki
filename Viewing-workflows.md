How this adapter serves VanillaBP's [viewing API](https://github.com/vanillabp/adapter-platform-integration/wiki/Viewing-workflows)
(`getProcessDefinitions`, `getBpmnXml`, `getWorkflowHistory`).

## Where the data comes from

Camunda 8 is remote and eventually consistent, so the adapter uses two sources:

| Data | Source |
|------|--------|
| Process definitions, versions, BPMN XML | what **this application version deployed** — VanillaBP reads every workflow module's BPMN at each boot, so the models are available without contacting the cluster |
| Which version a running workflow uses, the workflow timeline, definitions of PREVIOUS application versions | the cluster's **query API** (requires [secondary storage](https://docs.camunda.io/)) |

## Without secondary storage

A cluster running without secondary storage (e.g. a bare broker) has no query API. The adapter then degrades
honestly instead of failing:

- `getProcessDefinitions` reports the definitions **deployed by the running application version** (with the
  cluster's process definition key and version, recorded at deployment time),
- `getBpmnXml` serves those models,
- `getWorkflowHistory` reports the definition and a `null` element history — the SPI's documented "not supported
  by the underlying BPMS",
- a warning naming the reason is logged once per adapter id.

Configure secondary storage for the full viewing experience.

## Eventual consistency

The query API lags behind the engine. A workflow started moments ago may not be visible yet; the adapter reports
what *is* visible and never raises an error for the lag — a viewer polling shortly after sees the data. The same
holds for elements which just completed.

## Addressing

- Instance queries are restricted to what the workflow module actually uses: the **tenant** in mode `by-adapter`,
  the **prefixed process definition id** in mode `use-prefix` (see
  [Configuration](Configuration#bpmn-deployment)) — so another module deploying the same BPMN process id can never
  be reported here.
- The workflow is found by the process variable holding the **workflow aggregate's ID** (see
  [workflow aggregates](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates)).
- The **history context** of a call activity is the called instance's **process instance key**. A context whose
  instance does not belong to that workflow is rejected (and logged).
- The **process definition id** inside VanillaBP's opaque id is the Camunda 8 **process definition key**.

## Element history

Element instances are reported in start order with Camunda 8's element instance types mapped onto the SPI's
`WorkflowElementType`. `isCanceled` corresponds to the `TERMINATED` element state, and the `error` attribute
carries the message of an **active incident** of that element.

## The application-version boundary

Definitions deployed by a **previous application version** (a long-running workflow surviving a redeployment) are
not held by the adapter any more. They are then fetched from the cluster, which needs the query API; without it,
`getBpmnXml` answers with the guiding `ProcessDefinitionNotFoundException` and the definitions of the currently
deployed version are reported instead.

## BPMN XML

The XML returned is the model **as deployed**, i.e. including VanillaBP's wiring modifications (message
subscription correlation keys, user-task lifecycle listeners). That is exactly what the cluster executes.
