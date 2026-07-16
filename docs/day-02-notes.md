# Day 2 Notes

## Today's Focus

Today I am learning how to think about AI agents using production engineering concepts.

## Agent Flow

An AI agent usually follows this loop:

1. Receive task
2. Understand current state
3. Decide next action
4. Use a tool
5. Observe the result
6. Update state
7. Decide whether to continue or stop

## Production Engineering Connection

This is similar to payment transaction processing:

1. Receive transaction
2. Parse request
3. Validate fields
4. Route to processor/gateway
5. Receive response
6. Update transaction state
7. Decide next action

## Important Insight

Agent systems are powerful, but they are risky because the decision layer may be probabilistic.

In payment systems, decisions must be evidence-based, auditable, and reviewed before production impact.
