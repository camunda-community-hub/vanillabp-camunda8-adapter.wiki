# Message correlation on Camunda 8

The API and its rules (aggregate = source of truth, no payload travels to the BPMS, call within a transaction) are
described in the
[VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki/Message-correlation). This page
adds what Camunda 8 does with it.

## Subscription injection — nothing to model

Camunda 8 correlates messages by a **correlation key** which the model has to point at via a
`zeebe:subscription` expression. VanillaBP's technical correlation key is the workflow aggregate's ID, so at
deployment the adapter **injects** the correlation-key expression `=<aggregate-ID variable>` into every message
subscription lacking one:

- message catch events (intermediate catch events, boundary events, receive tasks) work **without manual model
  tweaks**;
- an expression you modelled yourself stays untouched — Version-1 models deploy unchanged.

## Correlating

`correlateMessage(aggregate, messageName)` publishes the message AFTER your commit (through the phase-two outbox)
with `correlationKey = aggregate ID` and **no variables** (the payload doctrine). Camunda 8 buffers published
messages for the message TTL, so correlating slightly *before* the instance reaches the catch event is fine.

`correlateMessage(aggregate, messageName, correlationId)` uses the correlation id AS the message's correlation
key. In that case the model's `zeebe:subscription` must reference the variable holding that id — the injected
default targets the aggregate ID, so model the expression explicitly where correlation ids are used.

## Starting a workflow by message

`startWorkflowByMessage(aggregate, messageName)` publishes with an empty correlation key, the start's idempotency
key as the message id and ONLY the aggregate-ID variable.

## Idempotency

- **With a correlation id:** the outbox idempotency key doubles as the Zeebe *message id*, so redelivered
  dispatches are rejected engine-side **within the message TTL** (engine default). A redelivery after the TTL
  could correlate again — the documented uniqueness window.
- **Without one:** deduplication is deliberately absent, since the same message may legitimately arrive several
  times over an instance's lifetime.

## Awareness (BPMS election)

`awarenessOfWorkflow` — the probe deciding which BPMS holds a workflow in a
[migration setup](https://github.com/vanillabp/adapter-platform-integration/wiki/BPMS-migration) — uses the
process-instance search of the query API. **Without secondary storage the adapter answers optimistically** (with a
one-time guiding WARN): fine for single-BPMS setups, but configure secondary storage for the cluster when running
migration scenarios.
