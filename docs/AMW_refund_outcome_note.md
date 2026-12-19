# Agent Middleware (Preview): what the refund outcome proof covers, and the case it leaves open

Giorgio Roth · 19 December 2026

AI-assisted reading of public code and documentation; not an independent audit. The conclusions are mine; the AMW maintainer has not reviewed this note.

**Scope.** In November 2026 I reviewed the Stripe test-mode refund retry example in Agent Middleware (AMW), which is in Preview, and discussed it with its maintainer by email. This note records where that review ended. It is based on the public code and documentation at commit [`3868d9c`](https://github.com/agentmiddleware/agent-middleware/tree/3868d9c400811ae42b2862d7cd4f64782f5d8cad) (18 December 2026). Nothing was executed for this note.

## 1. Case with a provider record

On 12 December 2026, commit [`ecae115`](https://github.com/agentmiddleware/agent-middleware/commit/ecae115896adfe0d29b28b731cdd4b07f74cfa2f) ([PR #487](https://github.com/agentmiddleware/agent-middleware/pull/487)) added an opt-in outcome proof to the [refund example](https://github.com/agentmiddleware/agent-middleware/blob/3868d9c400811ae42b2862d7cd4f64782f5d8cad/examples/permit_stripe_refund_retry.py) (`AMW_STRIPE_OUTCOME_PROOF=success|drop`). The 6 November version of the example ([`d288ce3`](https://github.com/agentmiddleware/agent-middleware/commit/d288ce3c6fd0d512562fda966d09fd0667c9b99f)) had none of these modes.

From reading the code: in this proof, the refund sent to Stripe carries correlation metadata (`business_operation_id`, `amw_invocation_id`) that ties it to the original operation. In `drop` mode, the example discards the provider's reply after the refund and expects AMW to report `delivery_uncertain`. It then registers a read-back adapter that finds the refund at Stripe, checks that AMW returns a separate signed outcome, retries with the same key, compares the receipts and counts the Stripe calls.

Where such a provider record exists and is tied to the original operation, it shows that the operation reached the provider.

## 2. Case without a provider record

A worker that holds the one-shot dispatch claim can pause before its first send. That leaves no provider record. The claim has no lease or fence, so the paused worker can still resume and send, and the case cannot be closed as "not sent".

This is a documented limitation of the Preview, not a new finding. The documented scenario is a provider status lookup that answers "not delivered": the attempt stays `delivery_uncertain` and no refund is issued, because a safe refund would need a claim lease or fence, which the documentation says requires a schema change. The case without any record has the same root cause. Sources:

- [`gateway/TRUST_MODEL.md`](https://github.com/agentmiddleware/agent-middleware/blob/3868d9c400811ae42b2862d7cd4f64782f5d8cad/gateway/TRUST_MODEL.md#L176-L185), "Provider-confirmed non-delivery does not refund";
- the comment in [`gateway/app/services/mcp_dispatch_reconciliation.py`, lines 631–636](https://github.com/agentmiddleware/agent-middleware/blob/3868d9c400811ae42b2862d7cd4f64782f5d8cad/gateway/app/services/mcp_dispatch_reconciliation.py#L631-L636);
- [`gateway/TROUBLESHOOTING.md`, line 110](https://github.com/agentmiddleware/agent-middleware/blob/3868d9c400811ae42b2862d7cd4f64782f5d8cad/gateway/TROUBLESHOOTING.md#L110);
- [`site/docs-src/pilot-operations.md`, line 234](https://github.com/agentmiddleware/agent-middleware/blob/3868d9c400811ae42b2862d7cd4f64782f5d8cad/site/docs-src/pilot-operations.md#L234) and [line 417](https://github.com/agentmiddleware/agent-middleware/blob/3868d9c400811ae42b2862d7cd4f64782f5d8cad/site/docs-src/pilot-operations.md#L417).

Stripe idempotency keys address a different risk. The example forwards the gateway's idempotency key to Stripe, prefixed `amw-refund-`, "so Stripe also deduplicates if a dispatch were ever repeated" ([example, lines 36–38](https://github.com/agentmiddleware/agent-middleware/blob/3868d9c400811ae42b2862d7cd4f64782f5d8cad/examples/permit_stripe_refund_retry.py#L36-L38)). That protects against a second send under the same key, for as long as Stripe keeps the key: for API v1, Stripe removes keys once they are at least 24 hours old ([Stripe documentation](https://docs.stripe.com/api/idempotent_requests)). It does not help with the paused worker's send: unless an earlier request used the same key, that send would be the first request under its key, so Stripe would have nothing to deduplicate it against. AMW's pilot operational handbook (§5.2, step 5) says never to retry an uncertain outcome automatically under a new key, and to do so only after establishing that the original attempt cannot later dispatch and obtaining a fresh non-execution lookup ([`pilot-operations.md`, line 238](https://github.com/agentmiddleware/agent-middleware/blob/3868d9c400811ae42b2862d7cd4f64782f5d8cad/site/docs-src/pilot-operations.md#L238)). Under a different key, Stripe cannot match the two requests.

## Conclusion

Within what I read, the case with a provider record is exercised by the opt-in proof in the example, which registers its own read-back adapter (read, not executed). The case without a record remains open by design until a lease or fence exists.

**Not verified:** execution of the `drop` mode; behaviour against live Stripe; whether other code paths or documents address the case without a record; whether any path re-sends under the original key.

My thanks to the maintainer for an open and careful exchange.
