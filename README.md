# MinTK-Eval
MintK Evaluation Edition — reduce AI token usage with zero-egress deployment.

# MinTK

## Reduce AI Token Usage — Inside Your Own Environment

MinTK is a token optimization tool that **compresses and prunes AI request tokens** to help reduce unnecessary token usage before requests are sent to your configured Large Language Model (LLM).

### 🔒 Zero Egress

**MinTK runs inside your environment.**

Your application data does not need to pass through a MinTK cloud service.

MinTK processes the request within your environment and sends the resulting request only to the LLM endpoints you have configured.

```text
Your Application
       │
       ▼
     MinTK
       │
       ├── Token Compression
       ├── Token Pruning
       └── Optimization
       │
       ▼
Your Configured LLM
```

## Why MinTK?

AI applications can consume significant numbers of tokens. Reducing unnecessary tokens can help reduce AI usage and associated costs.

MinTK is designed to optimize AI requests while allowing the processing to remain inside your environment.

## See It for Yourself

In one test:

| Configuration | Token Usage |
|---|---:|
| Without MinTK | 185 tokens |
| With MinTK | 46 tokens |
| Reduction | **75%** |

> This is an example result from a specific test. Actual savings will vary depending on the workload, prompt, model, and configuration.

## 🚀 Try MinTK

Download the **MinTK Evaluation Edition**, install it in your own environment, connect it to your configured LLM, and measure the results yourself.

**Download the latest evaluation release**

## Quick Start

### 1. Download

Download the MinTK Evaluation Edition for your environment.

### 2. Install

Install MinTK inside your environment.

### 3. Configure

Configure MinTK to use your approved LLM endpoint.

### 4. Run

Run MinTK with the included example or your own test workload.

### 5. Compare

Compare token usage with and without MinTK.

**Download → Install → Configure → Run → Measure**

## 🔐 Security and Privacy

MinTK is designed for **zero-egress deployment**.

MinTK runs within the customer's environment and does not require application data to be sent to a MinTK-hosted cloud service for token optimization.

Your LLM connection is determined by the endpoints configured in your environment.

## Evaluation Edition

This repository provides an evaluation edition of MinTK so developers and organizations can test MinTK in their own environments.

The evaluation edition may have limitations compared with the commercial or enterprise edition.

## 💬 Feedback

We want to hear from developers and organizations testing MinTK.

If you find a problem, have a question, or have an idea for improvement, open a GitHub Issue.

**Please do not include confidential or sensitive application data in GitHub Issues.**

## Documentation

- Installation Guide
- Configuration Guide
- Zero Egress Architecture
- Troubleshooting

## About MinTK

MinTK is designed to help organizations reduce unnecessary AI token usage while maintaining control of their data and deployment environment.

**Website:** https://MinTK.io
