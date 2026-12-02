# MinTK Evaluation Scope

## Purpose

An evaluation establishes whether MinTK works with a defined client, provider,
model, and workload in your environment. It is not a production approval,
security certification, or a promise of savings.

## What to measure

Use a representative, non-sensitive test workload and record:

- the client and model used;
- provider-reported input, output, and cached-token usage where available;
- the MinTK version and configuration; and
- whether the response and tool behavior remain acceptable for your use case.

Compare like with like. Changing a model, prompt, provider pricing plan, or
generation parameters invalidates a simple before/after cost comparison.

## Boundaries

- Do not use production credentials or regulated/customer data in a public
  issue, benchmark, or screenshot.
- Keep an evaluation gateway on a loopback or otherwise access-controlled
  endpoint unless your organization has deliberately deployed suitable TLS,
  authentication, and network controls.
- Verify a release checksum before running an artifact.
- An evaluation build must be used only under its accompanying licence and
  documented limits.

## Before a broader pilot

Require all of the following:

1. a release-specific SHA-256 verification result;
2. successful tests with your intended provider and client;
3. an explicit decision on credential storage and access control;
4. measured results based on provider-reported usage; and
5. your security and procurement approvals where required.
