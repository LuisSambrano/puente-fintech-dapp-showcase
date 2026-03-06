<div align="center">

<!-- HEADER -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=2,6,11&height=200&section=header&text=Puente%20Fintech&fontSize=50&fontColor=fff&animation=twinkling&fontAlignY=35&desc=P2P%20Remittance%20System%20%7C%20DeFi%20%7C%20Open%20Source&descSize=18&descAlignY=55"/>

<!-- BADGES -->
<p>
  <img src="https://img.shields.io/badge/Type-DApp-blueviolet?style=for-the-badge" alt="Type: DApp"/>
  <img src="https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js" alt="Next.js" />
  <img src="https://img.shields.io/badge/TypeScript-Strict-blue?style=for-the-badge&logo=typescript" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Celo-Blockchain-FCFF52?style=for-the-badge&logo=celo&logoColor=black" alt="Celo" />
  <img src="https://img.shields.io/badge/Supabase-Database-green?style=for-the-badge&logo=supabase" alt="Supabase" />
  <a href="https://doi.org/10.5281/zenodo.18775409"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.18775409.svg" alt="DOI" /></a>
</p>

<!-- LANGUAGE SWITCHER -->
<p>
  <a href="./README.md"><img src="https://img.shields.io/badge/🇺🇸_English-Selected-blue?style=flat-square" alt="English"/></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/🇪🇸_Español-Available-lightgrey?style=flat-square" alt="Español"/></a>
  <a href="./README.pt.md"><img src="https://img.shields.io/badge/🇧🇷_Português-Available-lightgrey?style=flat-square" alt="Português"/></a>
</p>

</div>

---

**A decentralized Peer-to-Peer (P2P) remittance application leveraging cUSD stablecoins, non-custodial wallets, and SocialConnect identity mapping.**

---

## 🏛️ Project Abstract

This repository contains the source code for Puente, a decentralized Peer-to-Peer (P2P) remittance application built on the **Celo L2 Blockchain**. The system leverages **cUSD stablecoins**, **Privy Embedded Wallets** for non-custodial authentication, and **Celo SocialConnect** for phone-number-to-address mapping, significantly reducing the friction associated with traditional web3 interfaces.

---

## ⚙️ Core Technical Features

### 1. Blockchain Integration (Celo L2)

The application utilizes the Celo network to enable high-speed transactions (5-second finality) at near-zero gas costs. It interacts natively with the cUSD ERC-20 contract for cross-border value transfer.

### 2. Identity Mapping (SocialConnect)

Integrates Celo's Open Data Identity Standard (ODIS) allowing the resolution of standard E.164 phone numbers to hexadecimal wallet addresses. This obfuscated mapping is managed securely via a Supabase Edge Function serving as the Issuer.

### 3. Non-Custodial Authentication

Employs Privy to instantiate embedded, non-custodial wallets linked to standard authentication methods (Email, OTP). This isolates cryptographic complexity from the end-user while maintaining absolute sovereign control over funds.

### 4. Zero Trust Security Architecture

Implements strict Webhook & API Zero Trust directives to protect against financial exploits and resource exhaustion:

- **Volumetric Defenses (Circuit Breakers):** Global IP-based rate limiting on public webhooks and User-based rate limiting on authenticated endpoints using Upstash Redis to prevent Sybil attacks and ODIS quota exhaustion.
- **Data Minimization:** Explicit constraint of database query scopes to prevent over-fetching sensitive identity information.

---

## 🏗️ Technical Architecture Overview

```text
puente-fintech-dapp/
├── apps/web/                 # Next.js 15 Frontend
│   ├── src/app/              # App Router Pages & API Routes
│   ├── src/components/       # Modular UI Components (Glassmorphism)
│   └── src/lib/              # Blockchain context, hooks, and utilities
├── supabase/                 # Backend Infrastructure
│   ├── functions/            # Edge Functions (e.g., socialconnect-issuer)
│   └── migrations/           # Database Schema definitions
```

**Enterprise Tech Stack:**

- **Blockchain:** Celo L2, cUSD Smart Contracts, SocialConnect/ODIS
- **Frontend Framework:** Next.js 15
- **Auth & Wallet Provider:** Privy
- **Backend Infrastructure:** Supabase (PostgreSQL, Edge Functions)
- **Engine:** TypeScript (Strict Mode)

---

## 🔑 SocialConnect Service Setup

To enable the Phone-to-Address resolution, configure the Issuer service running on Supabase Edge Functions:

1. **Generate an Issuer Wallet:**
   ```bash
   npx tsx scripts/generate-wallet.ts
   ```
2. **Set Edge Function Secrets:**
   ```bash
   pnpm exec supabase secrets set \
     TWILIO_ACCOUNT_SID=your_sid \
     TWILIO_AUTH_TOKEN=your_token \
     TWILIO_FROM_NUMBER=your_number \
     ISSUER_PRIVATE_KEY=your_generated_key
   ```
3. **Deploy the Issuer Function:**
   ```bash
   pnpm exec supabase functions deploy socialconnect-issuer --no-verify-jwt
   ```

---

## ⚡ Installation & Development

Ensure you have `Node.js 18+` and `pnpm` installed.

1. **Clone the repository:**

   ```bash
   git clone https://github.com/LuisSambrano/puente-fintech-dapp.git
   cd puente-fintech-dapp
   ```

2. **Install dependencies:**

   ```bash
   pnpm install
   ```

3. **Configure Environment Variables:**
   Create an `.env.local` file inside `apps/web/`:

   ```bash
   cp apps/web/.env.example apps/web/.env.local
   ```

4. **Run the local development server:**
   ```bash
   pnpm dev
   ```

---

## 🎨 Code Standards

This repository enforces strict engineering standards:

1. `pnpm run lint` must yield zero errors or warnings before committing.
2. `tsc --noEmit` must pass without type errors.
3. No `any` types allowed; use strict typing or `unknown` with Type Guards.
4. Conventional Commits are required for version control.

---

## � How to Cite

If you use this software or reference this repository, please cite it using the following DOI:

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18775409.svg)](https://doi.org/10.5281/zenodo.18775409)

A `CITATION.cff` file is included in the root directory. You can also use GitHub's standard "Cite this repository" widget on the right sidebar.

---

## �📄 License & Contributing

This project is licensed under the [Business Source License 1.1](./LICENSE). You may view and study the source code for educational purposes. Commercial use requires a separate license. See [SECURITY.md](./SECURITY.md) and [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md) for related policies.
