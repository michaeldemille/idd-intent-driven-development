---
id: billing
scope: domain
status: active
owners:
  - billing
related_code:
  - app/billing/
related_tests:
  - tests/billing/
related_intents: []
---

# Billing Domain Intent

## Purpose

Maintain accurate customer billing state across local application behavior and external payment provider events.

## User Outcome

Customers are charged correctly, receive the access they paid for, and can understand the state of their subscription.

## Behavioral Contract

- Billing state must be reconstructable from durable records.
- External provider events must be handled idempotently.
- User-visible billing status must not contradict provider-backed subscription state.

## Invariants

- Provider event handlers must be safe to retry.
- Money movement must be traceable to a provider event, user action, or administrative action.
- Access decisions must be explainable from subscription state.

## Edge Cases

- Duplicate provider webhooks.
- Out-of-order provider webhooks.
- Payment succeeds after a temporary failure.
- Local state is stale when a user opens billing settings.

## Non-Goals

This domain intent does not define pricing strategy, plan packaging, or tax policy.

## Design Rationale

The payment provider is treated as an external source of billing events, while the application maintains local state optimized for product behavior, support visibility, and access decisions.

## Change Policy

Any change that modifies state transitions, retry behavior, or access implications must update domain-level tests and relevant feature intent files.

## QA Notes

- Verify duplicate webhooks do not duplicate charges or state transitions.
- Verify billing status remains understandable during payment failure and recovery.
- Verify support staff can inspect relevant billing state.

## Support Notes

Support explanations should distinguish between payment status, subscription status, and product access.

## Open Questions

- Which provider events should be considered authoritative when local user action and provider state conflict?

