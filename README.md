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

**MinTK 1.1.14 Preview** is available for testing:
[Download from Releases](https://github.com/korajesh73/MinTK-Eval/releases/tag/v1.1.14-preview.1)

- Desktop edition only, for macOS, Windows and Linux. MinTK Enterprise is not distributed here.
- These preview builds are not yet signed or notarised; your system will warn you on first launch. See the release notes for how to open them.
- A licence key is required. Get a free Personal licence at https://mintk.io.
- Verify every download against `SHA256SUMS` before opening it.

Download MinTK only from this repository's Releases page or from mintk.io. Do not use unofficial mirrors or attachments that claim to be MinTK builds.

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
