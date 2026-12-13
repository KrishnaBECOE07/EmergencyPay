# EmergencyPay

A prototype for peer-to-peer payments during network outages. The design explores how two nearby devices could exchange a payment request over Bluetooth and reconcile it when connectivity returns.

## Proposed transaction flow

1. **Pair devices.** The sender and recipient establish a local connection.
2. **Exchange a request.** The sender shares a token and transfer details. The recipient records a pending transaction.
3. **Reconcile online.** The service checks the pending request and handles duplicate submissions before confirming a transfer.

## Repository guide

| File | What it describes |
| --- | --- |
| [Package manifest](package.json) | React, TypeScript and Express dependencies and build scripts |
| [Vite configuration](vite.config.ts) | Frontend entry directory and aliases for shared modules |
| [Drizzle configuration](drizzle.config.ts) | Database tooling and schema location |

This repository contains project configuration. The client, server and shared schema directories referenced by the build are absent, so this snapshot cannot run end to end. The [companion fork](https://github.com/KrishnaBECOE07/EmergencyPaySolution/tree/main/server) contains server-side code, including [transaction routes](https://github.com/KrishnaBECOE07/EmergencyPaySolution/blob/main/server/routes.ts).

The flow above describes the prototype design. Offline acceptance is provisional, and this project is for demonstrations with simulated funds.
