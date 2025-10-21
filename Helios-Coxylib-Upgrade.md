# ⚡ **Helios Coxylib Developer Acceleration Project**

### *(Vanilla JavaScript Edition — Web3 Full-Stack on Cardano)*

### Jobs - hiring

[Application Form](https://docs.google.com/forms/d/e/1FAIpQLSfKSQCulhab0hgj1QelcRvoIDWPx8tLrYIX9T-uZ2shw5E6nw/viewform?usp=header)

[Coxylib Library](https://coxylib.xyz/)

* Student Jobs available : 20
* Duration : 4 months 
* Remuneration rate : 15 ADA / hour @ 20 hours / month
* Requirements Skills: 
> EBU Plutus Haskell, Coxygen Gloobal Onchain Haskell Plutus,  Vanilla Javascript,  php,  html,  css,  mysql,  Helios DSL Cardano,  AI,  Cybersecurity basics,  State Management,  EUTXO, Coxylib JS,  Jimba JS,  etc_
* Email cv to cto@wims.io

French :

### Offres d’emploi – Recrutement

**Postes étudiants disponibles :** 20
**Durée :** 4 mois
**Taux de rémunération :** 15 ADA / heure pour 20 heures / mois

**Compétences requises :**

> EBU Plutus Haskell, Coxygen Global Onchain Haskell Plutus, Vanilla JavaScript, PHP, HTML, CSS, MySQL, Helios DSL Cardano, IA, notions de cybersécurité, gestion d’état, EUTXO, Coxylib JS, Jimba JS, etc.

**Envoyez votre CV à : cto@wims.io

## 🧭 Table of Contents

1. [🎯 Introduction](#1-introduction)
2. [🚀 Project Objectives](#2-project-objectives)
3. [🧩 Core Technology Stack](#3-core-technology-stack)
4. [🧰 Pre-Requisites](#4-pre-requisites)
5. [🌐 Git & GitHub Best Practices](#5-git--github-best-practices)
6. [🧪 Code Quality & Testing Standards](#6-code-quality--testing-standards)
7. [🧬 Testing with Jimba.js](#7-testing-with-jimbajs)
8. [🔢 Functional & Property-Based Testing](#8-functional--property-based-testing)
9. [🔐 Security Best Practices](#9-security-best-practices)
10. [🗓️ Agile Workflow & Project Process](#10-agile-workflow--project-process)
11. [🔗 Coxylib Integration Guidelines](#11-coxylib-integration-guidelines)
12. [⚙️ Helios Smart Contract Guidelines](#12-helios-smart-contract-guidelines)
13. [🖥️ Coxylib Playground IDE & VS Code Extension](#13-coxylib-playground-ide--vs-code-extension)
14. [🌍 cPanel Hosting & Deployment](#14-cpanel-hosting--deployment)
15. [🏗️ Real-World Template Library](#15-real-world-template-library)
16. [📖 Glossary of Terms](#16-glossary-of-terms)
17. [🧮 Formal Methods & Software Provability](#17-formal-methods--software-provability)

## 1️⃣ 🎯 Introduction

The **Helios × Coxylib Developer Acceleration Project** aims to empower 50 developers to create **functional, secure, provable Web3 applications** using **Helios**, **Coxylib**, and **Jimba.js** — all in **vanilla JavaScript/HTML/CSS**, deployed easily on **cPanel**.

This initiative integrates **functional programming, property-based testing, and lightweight formal verification** into the JavaScript ecosystem.

## 2️⃣ 🚀 Project Objectives

* Train & mentor 20 developers in **Web3 full-stack Cardano** development.
* Build **50 decentralized mini-projects** featuring minting, DeFi, DAOs, and GraphQL explorers.
* Promote **Coxylib + Helios** ecosystem adoption.
* Embed **provability and correctness-by-construction** through testing and logic contracts.
* Deliver **Playground IDE** and **VS Code extension** for rapid prototyping.

## 3️⃣ 🧩 Core Technology Stack

| Layer     | Icon | Technology                  | Description                                        |
| :-------- | :--: | :-------------------------- | :------------------------------------------------- |
| On-Chain  |  🔥  | **Helios**                  | Functional Cardano contract language               |
| Off-Chain |  🔗  | **Coxylib**                 | Atomic functions integrating wallets, Tx, metadata |
| Testing   |  🧪  | **Jimba.js**                | Embedded testing + profiling framework             |
| Frontend  |  💻  | **Vanilla JS / HTML / CSS** | UI + browser wallet integration                    |
| Hosting   |  ☁️  | **cPanel / HTTPS**          | Static or Node server deployment                   |
| SCM       |  🧮  | **GitHub**                  | CI/CD, version control, collaboration              |

## 4️⃣ 🧰 Pre-Requisites

* 🐙 Git + GitHub account
* 🌐 Modern browser (ESM support)
* 🔑 Coxy Wallet connected to Preprod testnet
* 🧱 Helios + Coxylib + Jimba scripts:

  ```html
  <script type="module" src="js/helios.js"></script>
  <script type="module" src="js/coxylib.js"></script>
  <script type="module" src="js/jimba.js"></script>
  ```


## 5️⃣ 🌐 Git & GitHub Best Practices

| 🧭           | Policy                                  | Notes |
| :----------- | :-------------------------------------- | :---- |
| 🌳 Branching | `main`, `develop`, `feat/*`, `fix/*`    |       |
| 💬 Commits   | Conventional Commits                    |       |
| 🧾 Docs      | `spec.md`, `design.md`, `acceptance.md` |       |
| 🧩 CI/CD     | Auto-run Jimba + property tests         |       |
| ⚖️ License   | MIT open-source license                 |       |
| 🔍 PRs       | Require review + passing checks         |       |

## 6️⃣ 🧪 Code Quality & Testing Standards

* Pure functional style — no mutations or hidden state.
* Minimalism: ES modules, no frameworks.
* Strong separation of concerns:

  ```
  /contracts/*.helios
  /offchain/*.js
  /tests/unit/*.test.js
  /tests/property/*.prop.js
  /public/index.html
  ```
  
## 7️⃣ 🧬 Testing with Jimba.js

**Jimba.js** simplifies testing by combining **unit tests, tracing, and profiling**.

```js
import { j, opt } from './jimba.js';
opt._T = 1;

const res = 2 + 3;
j.test("Addition", "sum", res).eq(5);
```

✅ Features:

* Unit + Property testing
* Profiling (`j.s()` / `j.e()`)
* Random data generators: `j.gNo()`, `j.gBool()`
* Inline object tracing via `j.log()`

## 8️⃣ 🔢 Functional & Property-Based Testing

* 🧮 Immutable data & pure functions
* 🧰 Composition over mutation
* 🔁 Executable properties:

  ```js
  const commutative = () => {
    const a = j.gNo(), b = j.gNo();
    j.test("sum(a,b) = sum(b,a)", "sum", a+b).eq(b+a);
  };
  j.trics(commutative, 500);
 ```

## 9️⃣ 🔐 Security Best Practices

| ⚠️ Domain          | ✅ Practice                                  |
| ------------------ | ------------------------------------------- |
| Wallet Access      | Verify `window.cardano` and `walletEnabled` |
| Transactions       | Validate `txPrerequisites` constants        |
| HTTPS              | Enforce CSP, HSTS                           |
| DOM Safety         | Use `textContent` not `innerHTML`           |
| Replay Protection  | Use unique time-locks and redeemers         |
| Value Conservation | Off-chain pre-checks before submission      |

## 🔟 🗓️ Agile Workflow

| Sprint | Duration | Output                     |
| ------ | -------- | -------------------------- |
| 0      | 1 Week   | Setup CI + Docs            |
| 1–4    | 2 Weeks  | 2 templates + test suite   |
| 5–6    | 2 Weeks  | Developer deployment phase |

## 1️⃣1️⃣ 🔗 Coxylib Integration Guidelines

Coxylib wraps Helios for wallet + transaction abstraction.

**Example:**

```js
import { mint, walletEssentials } from "./coxylib.js";
await mint("HeliosNFT", "Demo token", "https://img.url");
```

**Wallet Connection:**

```js
const walletData = await walletEssentials("nami", Cip30Wallet, WalletHelper, Value, 2000000, j);
j.test("Wallet Connected", "walletEnabled", walletData.walletEnabled).eq(true);
```

## 1️⃣2️⃣ ⚙️ Helios Smart Contract Guidelines

Helios scripts live in `/contracts/` and can be composed dynamically:

```js
const policy = `
minting myToken
const OWNER = PubKeyHash::new(#owner)
func main(ctx: ScriptContext) -> Bool {
  tx.signatories.contains(OWNER)
}`;
const compiled = new hlib.Program(policy).compile(true);
```

Coxylib provides `attachScript`, `mintTokens`, and `txFunc` for off-chain binding.

## 1️⃣3️⃣ 🖥️ Coxylib Playground IDE & VS Code Extension

🧩 **Playground**

* Live Helios compile
* Wallet simulation
* Jimba test console
* GraphiQL explorer
* Export to cPanel

🧠 **VS Code Extension**

* Syntax highlighting
* Snippets for Helios and Coxylib
* Commands: `Compile`, `Run Tests`, `New Template`

## 1️⃣4️⃣ 🌍 cPanel Hosting & Deployment

1. Upload `/public/` contents.
2. Add `.htaccess`:

   ```
   Header set Content-Security-Policy "default-src 'self' https://*.cardano.org"
   Header always set Strict-Transport-Security "max-age=31536000"
   ```
3. Verify wallet connectivity in browser.

## 1️⃣5️⃣ 🏗️ Real-World Template Library

| #  | Template             | Description               |
| -- | -------------------- | ------------------------- |
| 1  | 🪙 Token Minting     | NFT mint + metadata       |
| 2  | 🛒 Marketplace       | Fixed price + escrow      |
| 3  | 🕒 Auction           | Bidding validator         |
| 4  | 🤝 Escrow            | Two-party ADA contract    |
| 5  | 💰 DeFi Pool         | Simple yield model        |
| 6  | 🏛️ DAO Lite         | Voting & execution        |
| 7  | 📊 Portfolio Tracker | Wallet + assets UI        |
| 8  | 🤖 AI Wallet Agent   | Fee/UTxO advisor          |
| 9  | 🔍 Graph Explorer    | On-chain introspection    |
| 10 | 🔄 Web2→Web3 Wrapper | NFT on legacy site action |

## 1️⃣6️⃣ 📖 Glossary of Terms

| Term              | Definition                                              |
| ----------------- | ------------------------------------------------------- |
| **Helios**        | Cardano’s functional smart-contract language            |
| **Coxylib**       | JS library for Helios integration + wallet ops          |
| **Jimba.js**      | Lightweight testing + profiling toolkit                 |
| **FP**            | Functional programming paradigm                         |
| **Property Test** | Validation via random invariants                        |
| **UTxO**          | Unspent transaction output                              |
| **ConstrData**    | Helios data type for redeemers/datums                   |
| **GADT**          | Generalized Algebraic Data Type (simulated via JS tags) |

## 1️⃣7️⃣ 🧮 Formal Methods & Software Provability

### 17.1 Goals

* Prove **safety**, **liveness**, and **value conservation** properties.
* Encode **authorization** and **time validity** checks.
* Maintain formal *pre/post conditions* via predicates.

### 17.2 Proof Artefacts

Each project includes a `/proof/` folder:

* **Invariants.md** → Rules that always hold.
* **Obligations.md** → Preconditions and postconditions.
* **Counterexamples.md** → Known failed properties.
* **Executable Tests** → Jimba-based invariant enforcement.

### 17.3 Logical Properties

**Pre/Post & Frame Conditions:**

```js
export const pre = (c, m) => { if(!c) throw new Error(m) };
export const post = (c, m) => { if(!c) throw new Error(m) };
pre(txPrerequisites.minAda >= 1_000_000, 'minAda too low');
```
**Equational Laws:**

```js
j.test('commutative law', 'add', a+b).eq(b+a);
```

**Temporal Validity:**

```js
await deadLine(tx, networkParams, 5, j); // ensures valid window:contentReference[oaicite:10]{index=10}
```

### 17.4 JS GADT Simulation

Tag and guard data types:

```js
const Unsigned = body => ({_tag:'UnsignedTx', body});
const Signed = (body,sig) => ({_tag:'SignedTx', body, sig});
const signTx = (wallet, u) => {
  if(u._tag!=='UnsignedTx') throw Error('Expected Unsigned');
  return Signed(u.body, wallet.signTx(u.body));
};
```

Ensures phase correctness for Tx assembly.

### 17.5 Refinement Predicates

```js
const Positive = n => Number.isInteger(n) && n>=0;
const NonEmpty = arr => Array.isArray(arr)&&arr.length>0;
```

Used before every `tx.addInputs()` or `walletEssentials()` call.

### 17.6 Value Conservation

```js
const checkConservation = (txBefore, txAfter, feeCap) => {
  const valB = txBefore.lovelace, valA = txAfter.lovelace;
  j.test("Value Conserved","delta", valB - valA <= feeCap).eq(true);
};
```

### 17.7 Model-Based Testing

Model states (Init → Bid* → Close) and use random traces to prove monotonic transitions.

### 17.8 Integration Points

| Function     | Proof Concern                   |
| ------------ | ------------------------------- |
| `mintAssets` | Valid UTxO + metadata           |
| `txFunc`     | NetworkParams, fees, signatures |
| `deadLine`   | Valid slot timing               |

### 17.9 Continuous Verification

CI runs Jimba properties across all templates; failed invariants block merge.

### 17.10 Summary

Formal methods in JS ensure every deployed Coxylib-based Helios project is:

* ✅ Functionally pure
* 🔍 Logically consistent
* 🧮 Mathematically verifiable
* 💎 Secure under invariants

## 🧾 Conclusion

The **Helios × Coxylib** initiative unites **formal logic**, **property testing**, and **functional programming** to establish the world’s first **provably correct vanilla JavaScript Web3 dApp ecosystem** — auditable, modular, and secure by construction.


