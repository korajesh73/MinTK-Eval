# MinTK Evaluation

MinTK is a customer-hosted AI gateway that measures and can reduce avoidable
request overhead before traffic reaches the AI provider you configure.

This repository is the public home for the MinTK evaluation program. It does
not contain MinTK's proprietary source code, production build system, or
customer credentials.

## What the evaluation is for

Use an evaluation build to test MinTK with your own representative workload:

1. keep the gateway in your environment;
2. point a supported client at its local endpoint;
3. compare provider-reported usage before and after; and
4. decide whether the observed result justifies a broader pilot.

Savings are workload-, model-, provider-, and configuration-dependent. Do not
use illustrative examples or a single run as a cost-saving commitment.

## Availability

**There is no public evaluation binary or GitHub Release today.**

That is deliberate: a public release must have a versioned package, a published
SHA-256 checksum, a scope-limited evaluation licence, and tested installation
instructions. Until those are available, do not download MinTK from an
unofficial mirror or an attachment claiming to be an evaluation build.

When an evaluation release is published, it will appear in this repository's
[Releases](../../releases) page with its checksum and supported platforms.

## Documentation

- [Evaluation scope and safety](docs/evaluation.md)
- [Installation and verification](docs/installation.md)

## Data boundary

MinTK is intended to run in the customer's environment. It does not require a
MinTK-hosted service to process AI prompts or replies. Requests are sent to the
AI-provider endpoint that the evaluator configures. The evaluator remains
responsible for its provider account, network controls, credentials, and data
handling obligations.

## Feedback

Use [Issues](../../issues) for reproducible product feedback. Do not include
prompts, replies, credentials, customer data, or internal endpoint details.

For product information, visit [mintk.io](https://mintk.io/).
