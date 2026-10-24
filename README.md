<div align="center">

# Prasanth Kuna

**Payments & Backend Infrastructure Engineer**

I build the part of software that moves money, and make it stay correct when retries, timeouts, crashes and partial failures hit.

[![Email](https://img.shields.io/badge/Email-prasanthkuna%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:prasanthkuna@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Prasanth%20Kuna-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/prasanth-kuna-1463631b3)
[![X](https://img.shields.io/badge/X-%40prasanth__kuna-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/prasanth_kuna)
[![Railguard](https://img.shields.io/badge/Railguard-site-5CF2B2?style=flat-square)](https://railguard-site.vercel.app)
[![Open to roles](https://img.shields.io/badge/Open%20to-remote%20roles-2ea44f?style=flat-square)](mailto:prasanthkuna@gmail.com)

</div>

---

## Featured: Railguard

<a href="https://github.com/prasanthkuna/railguard-gateway">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/prasanthkuna/railguard-gateway/main/docs/assets/readme/wordmark-dark.svg">
    <img alt="Railguard" src="https://raw.githubusercontent.com/prasanthkuna/railguard-gateway/main/docs/assets/readme/wordmark-light.svg" height="40">
  </picture>
</a>

**[railguard-gateway](https://github.com/prasanthkuna/railguard-gateway)** is my open-source personal project (Apache-2.0): a financial execution firewall that sits between an AI agent and the wallet or payment API it controls.

- **Check before signing.** Policy, allow list and budget reservation run before the wallet is asked to sign.
- **Timeout = `UNKNOWN`, not failed.** The budget stays frozen and nothing is re-sent until the payment is reconciled by `request_id` against the chain or provider.
- **Prove from facts.** A payment is final only after it is matched on chain and a receipt is written.

**Testnet proofs** (each row links to the explorer): Arbitrum Sepolia (settlement verified, hook contracts source-verified) · Monad testnet (CONFIRMED) · Stellar Soroban policy contract (CONFIRMED) · plus Metal testnet, Airwallex sandbox and a Base Sepolia check re-run by CI on every push. Testnet only, not mainnet.

[**Site**](https://railguard-site.vercel.app) · [**Live demo**](https://railguard-site.vercel.app/demo) · [**Proofs**](https://railguard-site.vercel.app/proof) · [**Architecture**](https://github.com/prasanthkuna/railguard-gateway/blob/main/docs/ARCHITECTURE.md) · [**State machine**](https://github.com/prasanthkuna/railguard-gateway/blob/main/docs/STATE_MACHINE.md) · [**2-min video**](https://youtu.be/L-Gss08bzR0)

<a href="https://railguard-site.vercel.app/demo">
  <img src="https://raw.githubusercontent.com/prasanthkuna/railguard-gateway/main/docs/assets/readme/demo.gif" alt="Railguard blocks a payment to an unknown wallet, stops a retry after a timeout, and lets an allowed payment through" width="720">
</a>

## More work

| Project | What it shows |
|---|---|
| [**agent-payment-failure-lab**](https://github.com/prasanthkuna/agent-payment-failure-lab) | Executable failure profiles (APF-001..006): duplicate authorization, budget races, crash recovery, stale approval |
| [**x402-guard**](https://github.com/prasanthkuna/x402-guard) | Pre-sign policy for x402 payments: caps, replay protection, rolling budgets, receipts |
| [**railguard-protocol**](https://github.com/prasanthkuna/railguard-protocol) | Railguard core layer: Go authority engine, OPA policy, Redis reservations, SignGate, Foundry contracts |
| [**stellar-payment-assurance-kit**](https://github.com/prasanthkuna/stellar-payment-assurance-kit) | Payment reliability and reconciliation for Stellar business payouts |
| [**dispute-defense-engine**](https://github.com/prasanthkuna/dispute-defense-engine) | Payment dispute operations: deterministic policy, human approval, idempotent ingestion, audit logs |

## What I work on

- Idempotent execution and retry safety
- Ledgers, reconciliation and treating "unknown" as a real state
- Concurrency control and budget reservation under races
- Clear authority boundaries around AI-driven workflows

11+ years building production backends in .NET, Python, Node.js and AWS.

## Stack

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![.NET](https://img.shields.io/badge/.NET%208-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity%20%2F%20EVM-363636?style=flat-square&logo=solidity&logoColor=white)
![Stellar](https://img.shields.io/badge/Stellar%20%2F%20Soroban-7D00FF?style=flat-square&logo=stellar&logoColor=white)
![Bun](https://img.shields.io/badge/Bun-000000?style=flat-square&logo=bun&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)

## Open to

Backend, payments infrastructure, fintech platform and web3 infrastructure roles. Remote preferred.

<div align="center">

Hyderabad, India · [prasanthkuna@gmail.com](mailto:prasanthkuna@gmail.com) · [@prasanth_kuna](https://x.com/prasanth_kuna)

</div>
