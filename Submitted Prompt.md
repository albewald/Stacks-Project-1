## The Problem

We’re building a **“BTCPay-like self-hosted payment gateway for sBTC + Stripe-style API for Bitcoin on Stacks”** — a simple payment gateway that lets merchants accept **Bitcoin (sBTC)** as easily as sending a link or using a qrcode.

Merchants will manage their own **store accounts** (with branding, webhook, and API key), invoices, and subscriptions — similar to how BTCPay organizes merchants and stores.

We must build a service interface that lets businesses easily accept Bitcoin payments via sBTC on Stacks. The goal is a seamless, low-friction payment gateway - think “Stripe for sBTC, with BTCPay-style checkout.”

* **Merchants**: Get paid in Bitcoin with zero technical setup.
* **Customers**: Pay with Bitcoin in one click, no hassle.
* **Stores**: Each merchant has a store profile that powers checkout branding and webhooks.

---

## Features

* **Simple Clarity contract** for accepting sBTC payments (`contracts/sbtc-payment.clar`).
  The `pay-invoice` function is called via wallet and transfers sBTC using the contract’s logic.
  ✅ Payments are **always contract-calls**, never raw fungible token transfers built off-chain.
  > **Required:** Every payable invoice **must be created on-chain** via `create-invoice`. Off-chain invoices are not payable. The backend must persist the 32-byte invoice ID (as 64-char hex) so wallets can call `pay-invoice` with the exact `(buff 32)` identifier.

* **Express server** (`src/index.js`) with REST endpoints to generate invoices and build unsigned **contract-call payloads** (`pay-invoice`) using [`@stacks/transactions`](https://www.npmjs.com/package/@stacks/transactions).
* **Environment-based configuration** for network type, merchant (store) address, and sBTC token contract address.
* **Invoice + Store Database**

Key features:

1. **Stores / Merchant Accounts** – each merchant has a store profile (API key, webhook secret, branding, support links).
2. **Magic Payment Links** – a merchant generates a link (invoice) and sends it to a customer. The customer clicks, opens their wallet, and pays in one step.
3. **Automatic Payment Detection** – no manual checking; the system automatically marks invoices as paid once confirmed.
4. **USD Pricing Snapshot** – checkout shows the USD value snapshot at invoice creation.
5. **BTCPay-style Checkout Page** – branded invoice screen with store logo/name, QR code, expiration countdown, and status badge.
6. **Merchant Dashboard** – manage invoices, refunds, subscriptions, webhook logs, and **store settings** (branding, keys, webhook).
7. **Refunds and Subscriptions** – merchants can issue refunds or set up recurring invoices.
8. **Admin Console (POC)** – single‑user admin UI to:
   - Create/activate/deactivate stores
   - Rotate API/HMAC keys
   - Sync on‑chain merchant registry
   - Set sBTC token contract (on‑chain `set-sbtc-token`)
   - Monitor poller status & last processed height/tx
   - Inspect webhook queue/logs & retry failures
   - Inspect/cancel unpaid invoices
> **POC scope:** one admin only (no RBAC). Auth via `ADMIN_TOKEN` env or basic auth.


# **what needs to be implemented**, with the core **features/methods/endpoints/queries** for each — structured for **clarity and future detailing**.

## 🔐 1. Clarity Smart Contract (on-chain)

The **Clarity smart contract** is a **program deployed on the Stacks blockchain** — specifically written in **Clarity**, a language designed for secure, deterministic smart contracts.

---

### ✅ Its Role in Your System

Think of it as your **"immutable payment rules engine"** that lives on-chain and **enforces core logic**, such as:

* Has this invoice been paid?
* Was the exact amount received?
* Did the payment arrive before expiration?
* Was it paid by a valid sender?

It acts as **the source of truth** for all sBTC payments.

---

### 🔗 How It Works

Smart contracts on Stacks are **invoked by transactions**.

For example:

1. The **payer’s wallet** signs and sends a transaction that **calls** `pay-invoice(id)` on the smart contract.
2. The smart contract then:

   * Checks the invoice exists.
   * Validates the amount.
   * Rejects if invoice is expired (`block-height >= expires-at`).
   * Transfers sBTC using SIP-010 `transfer?` (exact amount), then writes invoice state and emits an event.
   * Emits an event (that your backend can detect).

3. That's it — the contract just **executes and exits**.

**Additional Responsibilities for BTCPay-style behavior:**

Additional responsibilities for BTCPay-style behavior:

* Maintain a **merchant (store) registry**:
  * `register-merchant(principal, name?)` (admin-only).
  * `set-merchant-active(principal, active)` (admin-only).
* Enforce:
  * Only registered & active merchants can `create-invoice`.
  * Invoice’s `merchant` must still be active to accept payment.

---

### 🧠 Why It's Critical

The Clarity contract ensures that:

* The payment **logic is secure** and can’t be bypassed.
* The invoice **can’t be double-paid** or underpaid.
* Refunds only happen under defined rules.
* Anyone (e.g., your backend or a 3rd-party indexer) can **verify** payments directly on-chain.

---

### 🛠️ How Your Backend Uses It

While the contract runs on-chain:

* Your **backend reads from it** (via the Stacks API).
* Your backend **does not modify it**, only **users’ wallets** do by submitting contract calls.

> Think of the Clarity contract as your **Stripe Terminal** — it's the "machine" the user pays into, but it lives on the blockchain.
> Your **backend is like the POS system** that watches the terminal and updates records in response.

**Artifact Name**: `sbtc-payment`

**Purpose**: On-chain invoice tracking, sBTC payments, and refunds.

**To Implement**:
* **Functions**:
   * `bootstrap-admin()` → 🔒 [One-time; sets the initial admin to `tx-sender`. Fails if already set]
   * `set-sbtc-token(contract-principal)` → 🔒 [Admin-only; **typed** as `(contract-of ft-trait)` to enforce compile-time trait match]
   * `register-merchant(principal, name?)` → 🔒 [Admin-only; adds merchant to registry as active]
   * `set-merchant-active(principal, active)` → 🔒 [Admin-only; toggles merchant active flag]
   * `create-invoice(id, amount, memo, expires-at?)` → 📌 [caller is the `merchant`; requires **registered & active** merchant; rejects duplicate `id`]
   * `pay-invoice(id)` → 📌 [rejects if paid, canceled, or expired (`block-height >= expires-at` when present); **enforces exact amount** via SIP-010 `transfer?`]
   * `refund-invoice(id, amount, memo?)` → 📌 [only invoice’s merchant; invoice must be paid; **cumulative cap**: `refund-amount + amount <= original amount`; tracks `refund-amount`]
   * `create-subscription(id, merchant, subscriber, amount, interval)` → 📌 [caller must equal `merchant`; merchant must be active; `interval > 0` blocks; subscriber must be a principal]
   * `pay-subscription(id)` → 📌 [caller must be subscriber; **`block-height >= next-due`**; transfers exact `amount`; schedules next period]
   * `cancel-invoice(id)` → 📌 [sets `canceled = true`; callable by merchant **or** admin; invoice must not be paid]
   * `cancel-subscription(id)` → 📌 [sets subscription `active = false`; callable by subscription merchant **or** admin]
   * `get-invoice-status(id)` → 📌 returns `"paid"`, `"unpaid"`, `"canceled"`, `"expired"`, or `"not-found"`
   * `mark-expired(id)` → 📌 callable event helper; prints `invoice-expired` if `block-height >= expires-at`

> ⚠️ `set-sbtc-token` is typed as `(contract-of ft-trait)` in Clarity, which enforces a **compile-time** trait match for the provided contract principal. The Admin UI should still warn that even trait-typed tokens can fail at runtime if the external contract misbehaves.



* **Read-Only Functions**:
   * `get-invoice(id)`
   * `is-paid(id)`
   * `get-invoice-status(id)` → 📌 returns `"paid"`, `"unpaid"`, `"canceled"`, `"expired"`, or `"not-found"`
   * `get-subscription(id)`
   * `next-due(id)`
   * `get-sbtc()` → 📌 returns **optional** current sBTC token contract principal
   * `get-admin()` → 📌 returns **optional** admin principal

* **Emits Events** for:
  * `invoice-created`
  * `invoice-paid`
  * `invoice-refunded`
  * `invoice-canceled` → 📌 [emitted when `cancel-invoice` is called]
  * `invoice-expired` — optional, via a cheap callable `mark-expired(id)` that prints when `block-height >= expires-at`; backend may also detect off-chain without calling.
  * `subscription-created`
  * `subscription-paid`
  * `subscription-canceled`

* **Enforce**:
  * Merchant registry:
    * Only **registered & active** merchants can `create-invoice`
    * Invoice’s `merchant` must still be active to accept payment
  * Invoices:
    * Exact payment amount — contract rejects under/over-payments
    * Expiration — `pay-invoice` rejects if `block-height >= expires-at` (when present)
    * Uniqueness — `create-invoice` rejects duplicate `id`
    * Double-pay prevention — `paid = true` blocks replay
    * Canceled invoices cannot be paid
    * `cancel-invoice` — merchant **or** admin only; only when not paid
    * Refunds — only invoice’s merchant can call; cumulative cap `refund-amount + amount ≤ original amount`
  * Subscriptions:
    * Creation — caller must equal `merchant`; merchant must be active; `interval > 0`
    * Payment — caller must be `subscriber` and `block-height ≥ next-due`
    * Cancel — `cancel-subscription` by subscription merchant **or** admin
  * Admin authority — `bootstrap-admin`, `set-sbtc-token`, and merchant registry setters are admin-only
    * POC admin is **immutable** after `bootstrap-admin`. To change the admin, redeploy a new contract and reconfigure the backend.

**Admin operations used by the Console:**
- `register-merchant(principal, name?)` (admin-only)
- `set-merchant-active(principal, active)` (admin-only)
- `set-sbtc-token(contract-principal)` (admin-only)

> Admin UI will surface these as “Sync Store on‑chain”, “Activate/Deactivate Store”, and “Set sBTC Token”.

---

## 🧠 2. Backend Service (Node.js / Express)

**Artifact Name**: `payment-backend`

**Purpose**: Business logic, coordination, API endpoints, payment tracking.

---

awesome — you’re super close. below is a **clean, copy‑paste MD fix** that:

* moves `public-profile` to **Customer-facing** (so RN/Web can fetch it without an API key),
* fixes the **broken JSON fence**,
* adds a **private profile** endpoint for the dashboard,
* **dedupes** the internal logic bullets,
* clarifies **CORS** and **camelCase vs snake\_case**,
* and tightens the DB bits.

---

### 🌍 Customer‑facing Endpoints (public, global)

* `GET /i/:invoiceId` → serves the **public invoice DTO** (includes store branding/profile).
* `POST /create-tx` → builds **unsigned `pay-invoice`** with **two fungible post-conditions** (payer “sent ≥”, merchant “received ≥” sBTC).
* `GET /api/v1/stores/:storeId/public-profile` → public store fields (logo, displayName, brandColor, support links).
* `POST /api/v1/stores/:storeId/prepare-invoice` to obtain **{ invoice, magicLink, unsignedCall, stacksPayURI }**

**Normative UI rule:** The checkout page **MUST** trigger the wallet *immediately* using either:

* the **StacksPay deeplink** (`stacksPayURI`) if provided, or
* the **unsignedCall** from `/create-tx` (Connect) as a fallback.
  Preflight/CORS and 64-hex `id_hex` validation remain required on these routes.&#x20;

  **Notes**
* CORS allowed only for origins in `merchants.allowed_origins`.
* Response uses **camelCase** field names; DB keeps snake_case.
* `/create-tx` MUST only build payloads for invoices that are: **found**, **unpaid**, **not canceled**, **not expired**, and whose **merchant is active**.
* `/create-tx` MUST attach **two fungible post-conditions** to enforce directionality:
  * **Payer**: “sent ≥ amountSats” for the payer principal (sBTC asset).
  * **Merchant**: “received ≥ amountSats” for the merchant principal (sBTC asset).
* Validate the invoice ID before building payloads:
  * `id_hex` is **exactly 64 hex chars** and **round-trips** to a `(buff 32)`.
* Public routes must implement **rate-limiting** and handle `OPTIONS` preflight. Include `Access-Control-Allow-Headers` for the API key and **both** webhook HMAC headers.
* `POST /api/v1/stores/:storeId/prepare-invoice` is called to obtain **{ invoice, magicLink, unsignedCall, stacksPayURI }**
in one hop, while `/i/:invoiceId` and `/create-tx` continue to serve the page-first flow and tests.

#### Appendix — StacksPay mapping (wallet-first QR)
Build `stacksPayURI` as a StacksPay URL:
- **Scheme/encoding:** `web+stx:stxpay1…` (Bech32m HRP `stxpay`, ≤512 chars).
- **Operation:** contract-call to `pay-invoice` (encode address/name + function).
- **Fields:**
  - `recipient` ← `merchant_principal`
  - `token` ← sBTC SIP-010 contract (`contractAddress.contractName`)
  - `amount` ← `amount_sats` (base units)
  - `description` ← `memo` (optional)
  - `expiresAt` ← `quote_expires_at` (ISO-8601)
**UI usage:**
* **E-commerce servers** SHOULD call this once at “Place order” and **immediately render** the QR using `stacksPayURI`; keep `magicLink` as universal fallback.
* **POS flows** SHOULD call this once when the amount is finalized and **display the QR** (wallet opens on scan).
* Checkout pages **SHOULD NOT** fetch additional data before prompting the wallet; branding/details can update in the background.&#x20;
* *The QR shown to customers **MUST encode** the `stacksPayURI` when available; the visible “Pay” button **MUST** link to the same deeplink. Fallback is the `magicLink` page.&#x20;
---

### 🏬 Merchant API Endpoints (store‑scoped, require API key: `merchants.api_key`)
> **Subscription Mode (canonical):** Generate **per-period invoices** and subscribers pay via `pay-invoice`.
> **Advanced (optional direct):** `pay-subscription(id)` lets subscribers pay on schedule **without** creating an invoice.
> **UI requirement:** The dashboard must **clearly label** the mode per subscription, and the poller must handle both `subscription-paid` events and invoice lifecycles.

* `POST /api/v1/stores/:storeId/invoices`

* **POST /api/v1/stores/:storeId/prepare-invoice** → **single call** that:
  - creates the invoice (DB row) and returns the **public invoice DTO**,
  - builds the **unsigned `pay-invoice`** contract-call (same semantics as `/create-tx`),
  - returns a **StacksPay deeplink** for wallet-first QR.

  **Request**
  ```json
  { "amount_sats": 25000, "ttl_seconds": 900, "memo": "Order #123", "webhook_url": null, "payerPrincipal": "SP..." }
```

**Response**

```json
{
  "invoice": { /* PublicInvoiceDTO */ },
  "magicLink": "/i/<invoiceId>",
  "unsignedCall": { /* unsigned pay-invoice with fungible PCs */ },
  "stacksPayURI": "web+stx:stxpay1..."
}
```

**Rules**

* `unsignedCall` **MUST** include the same **two fungible post-conditions** as `/create-tx` (payer “sent ≥ amountSats” and merchant “received ≥ amountSats” for the sBTC SIP-010 asset).
* `stacksPayURI` **MUST** use the **`web+stx:`** scheme with **Bech32m HRP `stxpay`** and **base-unit amounts**; it encodes a contract-call to `pay-invoice` (see *StacksPay mapping* below).
* Does **not** remove or change public endpoints; it’s a convenience aggregator for POS/e-commerce servers.

* `GET /api/v1/stores/:storeId/invoices/:invoiceId`
* `GET /api/v1/stores/:storeId/invoices` → list invoices for this store
* `POST /api/v1/stores/:storeId/refunds`
* `POST /api/v1/stores/:storeId/subscriptions`
* `POST /api/v1/stores/:storeId/subscriptions/:id/invoice`
* `GET /api/v1/stores/:storeId/webhooks` → view webhook logs
* **`GET /api/v1/stores/:storeId/profile`** → full store profile (private fields; API key required)
* **`PATCH /api/v1/stores/:storeId/profile`** → update: `name`, `display_name`, `logo_url`, `brand_color`, `webhook_url`, `support_*`, `allowed_origins`
* **`POST /api/v1/stores/:storeId/rotate-keys`** → rotate `api_key` and/or `hmac_secret` (returns new values once)
* `POST /api/v1/stores/:storeId/subscriptions/:id/mode` → `{ mode: "invoice" | "direct" }`
- `POST /api/admin/invoices/:invoiceId/cancel` → admin override to cancel unpaid (calls on-chain `cancel-invoice`); merchants can also cancel via their own endpoint.

* **Cancel unpaid invoice (merchant)**
  * `POST /api/v1/stores/:storeId/invoices/:invoiceId/cancel`
  * Marks invoice canceled in DB and calls on-chain `cancel-invoice` (merchant must own the invoice; invoice must be unpaid)

* **Cancel subscription (merchant)**
  * `POST /api/v1/stores/:storeId/subscriptions/:id/cancel`
  * Calls on-chain `cancel-subscription` (merchant or admin)

---

### 🔑 Admin Console (single demo admin)

**Auth**
- Env var: `ADMIN_TOKEN` (bearer token), or **Basic Auth** with `ADMIN_USER` / `ADMIN_PASS`.
- All admin endpoints require this auth.
- This is **POC‑only**, not multi‑tenant admin.

**Admin UI Routes**
- `GET /admin` → serves Admin Console SPA
- Static assets: `/admin/*`

**Admin API Endpoints**
- **Stores**
  - `POST /api/admin/stores` → create store (id, principal, display/brand fields)
  - `PATCH /api/admin/stores/:storeId/activate` → `{ active: true|false }`
  - `POST /api/admin/stores/:storeId/rotate-keys` → returns `{ apiKey, hmacSecret }` **once**
  - `POST /api/admin/stores/:storeId/sync-onchain` → calls/registers on chain (`register-merchant`, `set-merchant-active`)
  - `GET /api/admin/stores` → list all stores (with active status)
- **Chain Config**
  - `POST /api/admin/set-sbtc-token` → body: `{ contractAddress, contractName }` → calls `set-sbtc-token`
  - **Admin Key Control (wallet action)**
    - `Bootstrap Admin` (one-time) → calls on-chain `bootstrap-admin` from the operator wallet
> **Note:** In the demo, the admin is immutable after bootstrap. To change admin, redeploy and reconfigure.
> **Warning:** Even with trait typing, external token transfers can fail at runtime; show a red banner on failure and prompt operator to correct the token contract.

> **Warning:** The platform cannot runtime-verify full SIP-010 behavior. Even with trait typing, transfers can still fail at runtime; show a red banner on transfer failure and prompt operator to correct the token contract.

> **Warning:** The platform cannot runtime-verify SIP-010 conformance. Display a red banner if transfers fail after setting the token, and prompt the operator to revert or correct the token contract.
- **Poller**
  - `GET /api/admin/poller` → `{ running, lastRunAt, lastHeight, lastTxId, lagBlocks }`
  - `POST /api/admin/poller/restart` → restarts loop (POC: toggles in‑process poller)
- **Webhooks**
  - `GET /api/admin/webhooks?storeId=&status=failed|all` → latest logs
  - `POST /api/admin/webhooks/retry` → `{ webhookLogId }`
- **Invoices**
  - `GET /api/admin/invoices?status=unpaid|expired|…&storeId=` → filter
  - `POST /api/admin/invoices/:invoiceId/cancel` → marks canceled in DB and (optionally) calls on‑chain `cancel-invoice` if created there
- **Rotate Keys (response)**
`POST /api/admin/stores/:storeId/rotate-keys`
```json
{ "apiKey": "new_api_key_value", "hmacSecret": "new_hmac_value" }
```
- **Set sBTC Token**
`POST /api/admin/set-sbtc-token`
```json
{ "contractAddress": "SPXXXX...", "contractName": "sbtc-token" }
```
- **Poller Status**
`GET /api/admin/poller`
```json
{ "running": true, "lastRunAt": 1724300000, "lastHeight": 123456, "lastTxId": "0xabc...", "lastBlockHash": "0xdef...", "lagBlocks": 2 }
```
- **Cancel Invoice**
`POST /api/admin/invoices/:invoiceId/cancel`
```json
{ "canceled": true, "invoiceId": "..." }
```

> All write operations log an audit entry (optional POC: stdout or simple DB table).


**On‑chain parity:** when using the contract merchant registry, admin flows should call `register-merchant(principal, name?)` and `set-merchant-active(...)` accordingly.

---

### 🔧 Internal Logic

* Poll Stacks API for contract‑call events (`pay-invoice`, `refund-invoice`, `pay-subscription`).
* Also track: `invoice-canceled`, `subscription-created`, `subscription-paid`, and `subscription-canceled` events for dashboard parity and webhook dispatch.
* Trigger webhooks to merchant endpoints; sign with store‑scoped HMAC.
* Verify HMAC signatures (incoming/outgoing, as applicable).
* Build wallet‑ready transaction payloads (`pay-invoice`, refunds).
* USD pricing snapshot (via external API).
* Scheduler to generate recurring subscription invoices.
* Enforce `refund_amount ≤ invoice.amount_sats`; block duplicate refund attempts.
* Authenticate merchant actions with **per‑store API key**.
* Maintain webhook delivery logs and **durable retry** (attempt counter + backoff).
* Detect & mark expired invoices:
  - Translate quote TTL (seconds) to **block height** for on-chain `expires-at` at creation (`currentHeight + ceil(ttlSeconds / avgBlockSeconds)`).
  - Treat invoice as **expired** if either the DB quote is past **or** on-chain `get-invoice-status(id)` returns `"expired"`.
* Rate‑limit invoice creation per store/IP.
* Ensure invoice ID uniqueness and collision checks.
* Enforce invoice **ID immutability**: DB row `id_hex` must match on-chain `(buff 32)` exactly; reject mismatches.
* Before preparing a refund tx, **pre-check** merchant’s sBTC balance (read via token `get-balance` API) to avoid wallet failures.
* Reject any payload build where `id_hex` fails **64-hex** validation or cannot **round-trip** to a 32-byte buffer.

**CORS**

* Public endpoints (`/i/:invoiceId`, `/create-tx`, `/api/v1/stores/:storeId/public-profile`) enforce CORS using `merchants.allowed_origins`.
* Preflight (`OPTIONS`) MUST include:
  - `Access-Control-Allow-Origin` (validated against store’s allowed origins)
  - `Access-Control-Allow-Headers` including: `Content-Type`, your store API key header, and **webhook HMAC headers** (`X-Webhook-Timestamp`, `X-Webhook-Signature`).

---

## 🧾 3. Database (SQLite)

**Artifact Name**: `invoices.sqlite`

**Purpose**: Store merchant (store) profiles, invoice metadata, payment state, subscriptions, and webhook logs.

### Table: `merchants`

* `id` (UUID / storeId, PRIMARY KEY) → StoreID === MerchantID
* `principal` (string, NOT NULL, UNIQUE) → on‑chain merchant principal
* `name` (string, optional) → internal store name
* `display_name` (string, optional) → shown on checkout header
* `logo_url` (string, optional) → URL to store logo
* `brand_color` (string, optional) → hex color for checkout accent
* `webhook_url` (string)
* `hmac_secret` (string, NOT NULL)
* `api_key` (string, NOT NULL, UNIQUE) → used for store API auth
* `active` (bool, default 1)
* `support_email` (string, optional)
* `support_url` (string, optional)
* `allowed_origins` (text, optional) → CSV/domain list for CORS (web/RN)
* `created_at` (int, timestamp)

> Optional branding/support fields power the BTCPay‑like checkout (logo/name/color) and multi‑client usage (Web & React Native).

### Table: `invoices`

* `id_raw` (UUID, PRIMARY KEY)
* `id_hex` (64-char hex string; encodes 32-byte `(buff 32)` invoice ID)
* `store_id` (FK → merchants.id)
* `amount_sats` (integer)
* `usd_at_create` (real)
* `quote_expires_at` (int)
* `merchant_principal` (string) → denormalized mirror for quick lookup
* `status` (`unpaid` | `paid` | `partially_refunded` | `refunded` | `canceled` | `expired`)
* `payer` (string, principal)
* `txid` (string)
* `memo` (text)
* `webhook_url` (text, optional override; defaults to merchants.webhook\_url)
* `created_at` (int)
* `refunded_at` (int, nullable)
* `refund_amount` (integer, default 0)
* `refund_txid` (string, nullable)
* `subscription_id` (nullable, FK → subscriptions.id)
* `refund_count` (int, default 0)
* `expired` (bool, default 0)

* **Constraints**:
  * `CHECK (length(id_hex) = 64)`
  * `CHECK (id_hex GLOB '[0-9A-Fa-f]*')`

> `partially_refunded` is derived as `refund_amount > 0 AND refund_amount < amount_sats` with `status='paid'` until fully refunded.


### Table: `subscriptions`

* `id` (UUID, PRIMARY KEY)
* `store_id` (FK → merchants.id)
* `merchant_principal` (string, denormalized)
* `subscriber` (string, principal)
* `amount_sats` (integer)
* `interval_blocks` (integer) → measured in **Stacks block height intervals**
* `active` (bool)
* `created_at` (int)
* `last_billed_at` (int, nullable)
* `next_invoice_at` (int)
* `last_paid_invoice_id` (UUID, nullable)

### Table: `webhook_logs`

* `id` (UUID, PRIMARY KEY)
* `store_id` (FK → merchants.id)
* `invoice_id` (UUID, nullable)
* `subscription_id` (UUID, nullable)
* `event_type` (`paid` | `refunded` | `subscription` | `invoice-expired`)
* `payload` (text, JSON)
* `status_code` (int)
* `success` (bool)
* `attempts` (int)
* `last_attempt_at` (int)

### Recommended Indexes

* `CREATE INDEX idx_invoices_store ON invoices(store_id);`
* `CREATE INDEX idx_invoices_status ON invoices(status);`
* `CREATE INDEX idx_subs_store_next ON subscriptions(store_id, next_invoice_at);`
* `CREATE INDEX idx_webhooks_store ON webhook_logs(store_id);`
* `CREATE UNIQUE INDEX ux_invoices_id_hex ON invoices(id_hex);`


### Queries

* `SELECT * FROM merchants WHERE api_key=? AND active=1` → auth store by API key.
* `SELECT * FROM invoices WHERE store_id=?` → list invoices for a store.
* `SELECT * FROM subscriptions WHERE store_id=?` → list subscriptions for a store.
* `SELECT * FROM webhook_logs WHERE store_id=?` → list webhooks for a store.
* `UPDATE merchants SET active=0 WHERE id=?` → deactivate store.
* `UPDATE invoices SET status='paid', payer=?, txid=? WHERE id_raw=?` → mark paid.

---

## 🧾 4. Frontend
### Cornerstones (UI contract)

1. **The QR code *or* link at the end of any checkout path MUST open the wallet.**
   Wallet-first via a **StacksPay** deeplink; page-first remains as fallback. The wallet is the only signer.&#x20;
2. **No Customer Utility/portal.** Customers only interact through **Checkout/Invoice** and **Subscription payment** pages. No “My account / My subscriptions” area is in scope.&#x20;

### Checkout Page

**Artifact Name**: `checkout.html` (or `checkout.js`)

**Purpose**: BTCPay‑style customer-facing invoice UI (no change to transaction handling).

**To Implement**:

* Fetch **invoice** and **store public profile**:
  - Either a single payload from `GET /api/invoices/:invoiceId` (includes store fields),
  - Or two calls: `GET /api/invoices/:invoiceId` + `GET /api/v1/stores/:storeId/public-profile`.
* Render:
  - Store branding: **display_name**, **logo_url**, **brand_color**.
  - Amount in sats + USD snapshot (at invoice creation).
  - Expiration countdown (visually highlight near expiry).
  - **QR code (mandatory)** and an **“Open Wallet”** button.
  - Status badge: **Unpaid**, **Paid**, or **Expired**.
* Wallet call:
  - Trigger `pay-invoice(id)` via Stacks Wallet.
  - Include **two fungible post-conditions**:
    - Payer principal “sent ≥ amountSats” for sBTC.
    - Merchant principal “received ≥ amountSats” for sBTC.

* Error banners:
  - Already paid, expired, canceled, not found.
  - Wallet not connected, user rejected tx, wrong network.
* Success:
  - Show confirmation once tx is detected (via poller) and update status.

> This section only augments the **UI**, not the transaction logic. The payment remains a contract‑call with post‑conditions.

- When available, prefer `unsignedCall` and `stacksPayURI` returned by
  `POST /api/v1/stores/:storeId/prepare-invoice` to avoid an extra network hop;
  keep `/create-tx` for public-only/fallback flows.
---

### Merchant Dashboard

**Artifact Name**: `merchant-dashboard` (React)

**Purpose**: Web interface for merchants to manage their **store** (invoices, subscriptions, settings).

**To Implement**:

* Views:
  * Invoice list (sortable/filterable).
  * Invoice detail page.
  * Subscriptions list.
  * **Store Settings** page:
    - Store name + logo + brand color (for checkout header).
    - Webhook URL & test button.
    - API key + HMAC secret (rotate/regenerate).
    - Support contact fields (email / URL).
    - Enable/disable store.

* Actions:
  * Trigger refund (calls backend to generate refund contract call).
  * View webhook delivery logs per invoice.
  * Download CSV of invoice or refund history.
  * Set and test webhook configuration.
  * View explorer links to tx.
  * Create subscription.
  * Manually generate invoice from subscription.
  * **Update store branding/settings** (affects checkout page UI).
  * **Rotate API keys / secrets**.

---

### **Admin Console**

**Artifact Name**: `admin-console` (React)

**Purpose**: Single‑user console for ops tasks in POC.

**Views**
- **Stores**
  - List: id, principal, active, created_at
  - Actions: Create, Activate/Deactivate, Rotate Keys, Sync on‑chain
- **Chain Config**
  - sBTC token contract: current value from chain, “Set” button → triggers `set-sbtc-token`
- **Poller**
  - Status card: running, last run, last height/tx, lag
  - Button: Restart Poller
- **Webhooks**
  - Table: last N deliveries with status; filter by failed/all
  - Action: Retry
- **Invoices**
  - Filter table by store/status
  - Action: Cancel unpaid (and optionally trigger on‑chain `cancel-invoice`)

**Security**
- All pages require `ADMIN_TOKEN` or Basic Auth.
- Key rotation response displayed **once**; ask to copy immediately.

---

## 🧩 5. Webhook Delivery Module

**Artifact Name**: `webhook-dispatcher.js`

**Purpose**: Notify merchant backend when invoices are paid.

**To Implement**:

* Fire `POST` request on payment:
  * Payload: { invoiceId, status, txId, payer, amountSats }

* Include HMAC signature headers:
  * `X-Webhook-Timestamp: <unix>`
  * `X-Webhook-Signature: v1=<hex>` where `hex = HMAC_SHA256(hmac_secret, timestamp + "." + rawBody)`
  * Reject if clock skew > 300s; keep a 10-minute replay cache keyed by signature.
* Retries and error logging
  * Store delivery logs to `webhook_logs` table
  * Exponential backoff retry (3–5 attempts)
  * Fire delayed jobs via polling loop or job queue
* Merchant verifies signature before accepting
  * Fire `POST` request on refund:
    * Payload: { invoiceId, status: "refunded", refundTxId, refundAmount }
  * Fire `POST` request on subscription invoice creation:
    * Payload: { subscriptionId, invoiceId, amountSats, nextDue, subscriber }
* Emit `invoice-expired` webhook if invoice has not been paid within expiration window
* admin conveniences:
  - Support **manual retry** by `webhookLogId` (idempotent).
  - Expose latest N logs via `/api/admin/webhooks`.


---

## 🔄 6. Payment Poller

**Artifact Name**: `poller.js`

**Purpose**: Periodically query Stacks API to detect confirmed payments.

**To Implement**:

* Poll every X seconds (configurable; recommended ≥ Stacks block time).
  * Check for contract call events: `pay-invoice`, `refund-invoice`, `pay-subscription`, `cancel-invoice`, `create-subscription`, `cancel-subscription`
  * Detect and process `refund-invoice` and `pay-subscription` events
  * Adjust polling interval to match Stacks block time (~30s) to avoid hitting rate limits

* If event found:
  * Update DB: set status, txid, payer
  * Trigger webhook if needed
  * Update invoice with refund metadata if applicable

* Recognize and persist:
  * `invoice-canceled` → mark canceled, emit webhook if configured
  * `subscription-created` → upsert subscription row if needed
  * `subscription-paid` → update `last_paid_invoice_id` or last paid time as applicable
  * `subscription-canceled` → set subscription `active = 0`

* Detect unpaid invoices that exceed `quote_expires_at` or Clarity `expires-at`
  - Mark as `expired` in DB
  - Trigger optional `invoice-expired` webhook

- Track in memory (and optionally in DB) the fields:
  - `lastRunAt`, `lastHeight`, `lastTxId`, `lagBlocks`
- Expose via `/api/admin/poller`.
- Add `/api/admin/poller/restart` to re‑init the loop.

**Confirmations & Reorgs**
* Config: `{ minConfirmations: 2, reorgWindowBlocks: 6 }` (increase on mainnet).
* Maintain a cursor `{ lastHeight, lastTxId, lastBlockHash }`.
* On tip regressions **or parent mismatch** (compare the stored `lastBlockHash` to the API’s parent), rewind up to `reorgWindowBlocks` and reprocess.
* Only mark invoices **paid/refunded** after `minConfirmations`.

---

## 🌐 7. External Service Integrations

**To Use**:

* **Stacks API**: for:
  * Read-only contract state
  * Confirm tx status
  * Poll contract logs (events)
  * Subscription state tracking

* **Pricing API**: BTC/USD quotes (cached)
* **Stacks Wallet** (Browser Extension / Mobile):
  * Contract-call: `pay-invoice`
  * Post-conditions: ≥ sats required
  * Merchant uses wallet to sign `refund-invoice`
  * Merchant may use wallet to sign `pay-subscription` (if manual)

_Admin Console will:_
- call wallet to sign `set-sbtc-token` and merchant registry updates (or use a configured admin key for testnet only).
- display current token contract (read‑only via Stacks API).


---

## Developer & Operator Checklist for features to be implemented in the overall system

**Health Checks**:

* `GET /` → returns OK
* Test contract state with `get-invoice`
* Test tx via explorer

**Failure Handling**:

* Block expired quotes
* Reject underpayments via post-conditions
* Restart backend with state recovery

## 🗺️ End‑to‑End (Admin in context)

**Admin Console** (POC, single admin)
Manages stores, key rotation, on‑chain merchant registry sync, sBTC token configuration, poller status, webhook inspection/retry, and cancelation of unpaid invoices.

**Merchant Dashboard**
Daily ops for a single store: create/manage invoices, trigger refunds, create subscriptions, set webhook URL, view delivery logs, and adjust store branding (name/logo/color).

**Checkout**
Public BTCPay‑style invoice page focused on the `pay-invoice` contract call, QR + “Open Wallet”, countdown, and status updates. No changes to transaction handling.



### ✅ End-to-End Flow

```
                             +-------------------------------+
                             |     [ Merchant Dashboard ]     |
                             |        (React Web UI)          |
                             +-------------------------------+
                                          |
                           create invoice | manage refunds/subs
                                          v
+-------------------------------------------------------------------------+
|                        Backend Service (Node.js / Express)             |
|------------------------------------------------------------------------|
|  - API endpoints (invoice, refund, subscription)                       |
|  - Magic link generator                                                |
|  - Wallet tx builder (Stacks tx payloads)                              |
|  - USD price snapshot service                                          |
|  - HMAC signature verifier                                             |
|  - Auth middleware (per-merchant API keys or JWT)                      |
|------------------------------------------------------------------------|
|                          Internal Modules                              |
|  +----------------     +----------------------     +----------------   |
|  |   Scheduler     |    |   Webhook Dispatcher |    |   Poller       |  |
|  | (cron-based)    |    |  (retry logic, logs) |    | (Stacks events)|  |
|  +----------------     +----------------------     +----------------   |
|       | generate invoices   | enqueue webhooks   | scan for         |  |
|       v                     v                    v                  |  |
|                    +------------------------                         |  |
|                    |    Webhook Queue       |                        |  |
|                    |  (retry/backoff logic) |                        |  |
|                    +------------------------                         |  |
+-------------------------------------------------------------------------+
        |                        |                        |
        v                        v                        v
+---------------      +-------------------      +----------------------+
|   Database     |     |     Stacks API    |     |  Stacks Blockchain   |
| (SQLite)       |     | (contract logs,   |     |  (Clarity contracts) |
|---------------|     |  tx status, etc.) |     |----------------------|
| Tables:        |     +-------------------      | - sBTC Token (SIP-010)|
|  - invoices    |                                | - Payment Contract   |
|  - subscriptions                               | - Events:            |
|  - webhook_logs                                |   - invoice-paid     |
|  - merchants                                   |   - invoice-refunded |
|  - auth_keys                                   |   - subscription-paid|
+---------------                                 +----------------------+
        ^
        |
        | Store state updates (invoice status, refunds, subs, logs)
        v

                             +-------------------------------+
                             |  [ Payer – Checkout Page ]     |
                             |         (HTML/JS UI)           |
                             +-------------------------------+
                                          ^
                              Clicks Magic Payment Link
                                          |
                                          v
                              +-----------------------+
                              | [ Stacks Wallet ]     |
                              | - pay-invoice         |
                              | - sign refund tx      |
                              +-----------------------+

```

### ✅ Updated Version (with Refunds & Subscriptions fully integrated):

---

## 🔄 Concrete Data Flow (step-by-step)

### 1. **Prepare invoice (single call)**
* Merchant/e-commerce server calls `POST /api/v1/stores/:storeId/prepare-invoice`
  → returns **{ invoice, magicLink, unsignedCall, stacksPayURI }**.

* Merchant or backend generates `invoiceId` (UUID), computes `idHex` (32 bytes), and stores:

  * `amountSats` (e.g., `25000`)
  * `usdAtCreate` (BTC/USD snapshot)
  * `quoteExpiresAt = now   5min`
  * `status = 'unpaid'`
* If created manually: via dashboard/API.
* If from subscription: auto-generated by backend scheduler.
* Backend **must** call `create-invoice` on-chain (required) so `pay-invoice` can enforce amount/expiry and emit canonical events. Persist the 32-byte ID as 64-char hex (`id_hex`) in the DB.


### 2. **Show link/QR immediately**
* Render **StacksPay QR** from `stacksPayURI` (wallet-first).
* Keep **magicLink** `/i/<invoiceId>` as universal fallback (page opens wallet using `unsignedCall`).


* Backend returns: `https://pay.yourdomain.com/i/<invoiceId>`
* Page fetches invoice via `GET /api/invoices/:id`, displays:

  * Amount in sats
  * USD snapshot
  * Expiry countdown (based on quote TTL)
  * (Optional) Subscription badge or note if recurring

### 3. **Wallet Contract Call**
* Wallet opens to sign/broadcast `pay-invoice(id)` with fungible PCs (payer “sent ≥”, merchant “received ≥”).

* Page triggers `pay-invoice(id)` contract call via Stacks Wallet.
* Includes post-conditions to enforce minimum payment (`amountSats`).
* Wallet signs & broadcasts transaction.

### 4. **Detect Payment**

* Backend polls Stacks API or listens for contract events:

  * `invoice-paid`
  * (Later: `pay-subscription`)
* Once confirmed:

  * DB is updated:

    * `status = 'paid'`
    * `payer = <principal>`
    * `txId = <txid>`

### 5. **Notify Merchant**

* If `webhookUrl` is set:

  * Backend sends `POST` to merchant backend:

    ```json
    {
      "invoiceId": "...",
      "status": "paid",
      "txId": "...",
      "payer": "...",
      "amountSats": ...
    }
    ```
  * Includes **HMAC signature** in headers for verification

### 6. **Refunds**

* Merchant clicks "Refund" on dashboard.
* Backend prepares transaction for `refund-invoice(id, amount)`.
* Wallet opens, merchant signs refund.
* On-chain event confirms refund.
* DB updated: `status = 'refunded'`, `refundTxId`, `refundAmount`, `refundedAt`.
* Webhook fires to merchant backend with refund details.

### 7. **Subscriptions**

* Merchant creates subscription via dashboard (`POST /subscription`).
* Backend stores:

  * `subscriptionId`, `merchant`, `subscriber`, `amount`, `interval`, `next_invoice_at`
* On a timer (cron/scheduler), backend:

  * Checks due subscriptions
  * Auto-generates new invoices linked to `subscriptionId`
  * Fires webhook: `subscription-invoice-created`
  * Subscriber must later call `pay-subscription(id)` via wallet when due

---

## 🔐 Security Basics

* Never trust values in browser (like USD or invoice state).
* Backend enforces rules (quote expiry, exact sats, status).
* Webhooks must be HMAC signed and verified by recipient.
  * Sign using merchant-specific secrets (per-merchant HMAC keys) for scoping & rotation
  * Admin-only functions restricted to contract-owner (Clarity-level auth)
* **Settlement is in sats**. USD is for display only.
* Post-conditions in wallet transactions enforce **directionality** (payer sent ≥, merchant received ≥).
* Before refunds, **pre-check** merchant sBTC balance to avoid failing `transfer?` at runtime.
* Contract enforces **exact match** on-chain.
* Subscriptions cannot auto-debit; subscriber must sign `pay-subscription`.
* **Admin bootstrap (immutable in POC)**: Admin is set once via `bootstrap-admin`. No rotation function is exposed in POC; redeploy to change.
* **Single admin (immutable)**: Exactly one admin principal is set once via `bootstrap-admin` and cannot be changed. To change admin in the demo, redeploy a new contract and reconfigure the backend.
* **Token typing**: `set-sbtc-token` uses a trait-typed contract principal (compile-time enforced). Still treat the external token as untrusted and handle transfer failures defensively.
- Admin endpoints **not** exposed publicly in production; for POC behind VPN or restricted IPs.
- Key rotation responses are shown **once**; never logged in plain text.

---


# Minimal Tech Stack to Stand Up

* **Backend**: Node.js (v18+), Express, TypeScript.
  * Handles invoice generation, refunds, subscriptions, wallet tx building, polling, and webhooks.

* **DB**: SQLite (file-based) with raw SQL.
  * Stores invoices, refunds, and subscriptions.

* **Front-end**:
  * **Merchant Dashboard**: React (or any SPA framework).
  * **Checkout Page**: Plain HTML   JS (lightweight, wallet-triggered).

* **Infra**:
  * Single public **HTTPS server** that:
    * Serves dashboard   checkout frontend
    * Hosts all API endpoints
    * Handles scheduled tasks (subscriptions)
  * **Environment-based configuration**:
    * Stacks network (testnet/mainnet)
    * Contract addresses
    * Webhook signing secret
    * Pricing API keys (if used)

* **Dev/Prod Environments**:
  * Start with **Stacks Testnet** (for wallet   contract testing)
  * Transition to **Stacks Mainnet** for production launch

Got it 👍 — here’s a short **developer notes** doc, meant as a peer-to-peer pointer list for someone experienced but overlooking some critical Clarity gotchas.

---

# 📝 Developer Notes

### 1. **Broken list zipping**

* **Issue**: `zip-actions` relies on fake closure-style accessors → always panics.
* **Fix**: Write a real zipper with recursion over the three lists, or prebuild tuples before storage.
* **Principle**: Clarity has no closures or implicit scope capture; pass lists explicitly.

---

### 2. **Incorrect unwrap layering**

* **Issue**: Calling `unwrap-panic` on `uint` values returned from helpers.
* **Fix**: `get-total-supply!` and `get-balance!` already unwrap → don’t double unwrap.
* **Principle**: Respect return types (`response` vs raw `uint`) to keep type safety clean.

---

### 3. **Execution flow type mismatch**

* **Issue**: `fold` uses `bool` accumulator but returns `(err ...)`. Won’t type-check.
* **Fix**: Use `(response bool uint)` as accumulator and short-circuit on first error.
* **Principle**: In Clarity, `fold` must unify types across all branches.

---

### 4. **Transfers from wrong principal**

* **Issue**: `stx-transfer?` uses `tx-sender` (caller) → drains executor’s STX, not DAO’s.
* **Fix**: Wrap in `(as-contract ...)` to use the contract’s balance.
* **Principle**: DAO/timelock execution should always act as the contract principal.

---

### 5. **SIP-010 trait over-strictness**

* **Issue**: Defined `transfer` with memo → won’t match canonical SIP-010 tokens.
* **Fix**: Define minimal trait with only the methods you actually call (`get-balance`, `get-total-supply`).
* **Principle**: Keep traits minimal to maximize compatibility.

---

### 6. **Lifecycle edge cases**

* **Queue**: No guard against already executed proposals.
* **Cancel**: Allows cancel after execution.
* **Fix**: Add explicit asserts.
* **Principle**: State machine transitions must be total and mutually exclusive.

---

### 7. **Governance design debt**

* **No voting snapshot** → Sybil via token splitting. Needs token-side checkpoints.
* **Admin hot-swap token** → can undermine governance. Add timelock or restrict.
* **Fix**: Document limitations and tighten admin functions.
* **Principle**: Governance contracts must be non-mutable or changes must themselves go through governance.

---

### 8. Missing Refund Limit Checks

* Issue: Refunds are not capped by original invoice amount.
* Fix: Enforce `refund-amount + refund-request <= invoice amount` **in Clarity** to ensure refunds never exceed funds received.
* Principle: Prevent merchant or contract from over-refunding or draining unexpected funds.

---

✅ **Summary:** Core technical debt is around Clarity semantics (lists, fold typing, contract principal) and governance hygiene (snapshots, admin powers). Fix those and the contract will both compile cleanly and behave as intended in real deployments.

---

Do you want me to consolidate these notes into an **action checklist** (like a punch-list the dev can tick off), or keep it as this higher-level “awareness memo”?

---

# 👨‍💻 Developer Implementation Details

This section provides **clarity-focused guidance** for implementing the sBTC Gateway. All backend and frontend development assumes full familiarity with Node, Express, and React. The focus here is to surface **critical implementation notes, contract caveats, and event-driven integration patterns** that are unique to Clarity and the Stacks blockchain.

---

## 🔐 Smart Contract – `contracts/sbtc-gateway.clar`

### 📌 Core Contract Design Principles

- **State lives on-chain**: Invoices are stored in a `map`, keyed by a 32-byte invoice ID.
- **Execution is transactional**: Clarity runs synchronously during transaction execution; there is no async, no future effects.
- **No looping, recursion only**: Clarity disallows loops. Write recursive functions when list iteration is needed.
- **Immutable logic, predictable execution**: All control flow must be explicit. Design for auditability and determinism.

---

### 🔧 Functions Overview

All contract interactions happen via **public functions**, each executing within a single transaction. They **must not depend on backend state or external APIs**.

#### ✅ `create-invoice`

- Called by the **merchant** (or contract owner for controlled deployments).
- Stores invoice in the `invoices` map with fields:
  - `merchant`: recipient of payment.
  - `amount`: amount in sats.
  - `expires-at`: optional block height expiry.
  - `memo`: optional metadata.
  - `paid`: initialized to `false`.
- Emits event: `invoice-created`.
- Rejects creation if `id` already exists (checked using `map-get?`)

#### ✅ `pay-invoice`

- Called by **payer (customer)** via wallet.
- Validates:
  - Invoice exists.
  - Not already paid or canceled.
  - Not expired (`expires-at` check).
  - If `expires-at` is present, ensure `block-height < expires-at`.

- Transfers sBTC using `contract-call?` to SIP-010 `transfer?`.
- Marks `paid = true`, records `payer`.
- Emits event: `invoice-paid`.
- Reject if:
  - Invoice already marked paid
  - Invoice is expired
  - Invoice is canceled

#### ✅ `refund-invoice`

- Called by the **merchant** (must match `merchant` on invoice).
- Only valid if invoice was paid.
- Transfers sBTC **from merchant to payer** via `transfer?`.
- Emits event: `invoice-refunded`.
- Reject if:
  - Refund exceeds remaining invoice amount (enforced in contract)
  - Invoice is not yet paid

#### ✅ `cancel-invoice`

- Callable by **merchant or admin**, but only if **not paid**.
- Prevents invoice from being paid.
- Use case: stale or spam invoices.

---

### 📌 Event Strategy

Events are emitted using `print` statements with JSON-style objects. These are surfaced via Stacks API as `contract_log` entries.

> Example event:
```clarity
(print { event: "invoice-paid", id: id, payer: tx-sender, amount: amount })
```

Use event fields to **index invoice activity** and drive webhook triggers.

---

### 📑 Data Structure

```clarity
(define-map invoices
  { id: (buff 32) }
  {
    merchant: principal,
    amount: uint,
    payer: (optional principal),
    memo: (optional (buff 34)),
    paid: bool,
    expires-at: (optional uint),
    canceled: bool,
    refund-amount: uint ; ✳️ Track cumulative refunds (prevents over-refund)
  }
)

  (define-map subscriptions
    { id: (buff 32) }
    {
      merchant: principal,
      amount: uint,
      interval: uint,
      last-paid: (optional uint),
      active: bool
    }
  )

```

Use `map-get?` and `merge` to safely update entries.

---

### ✅ SIP-010 Integration

To send sBTC, the contract **delegates to the external sBTC contract** via:

```clarity
(contract-call? sbtc-token transfer? amount tx-sender merchant none)
```

- `sbtc-token` is settable by admin (`set-sbtc-token`) and implements a **minimal trait**:
```clarity
(define-trait ft-transfer-only
  (
    (transfer? (uint principal principal (optional (buff 34))) (response bool uint))
  )
)
- This avoids compatibility issues with overly strict SIP-010 traits.

---

### 🛡️ Security Model

- **Authority**:
  - Only contract owner can `create-invoice` and `cancel-invoice`.
  - Only merchant can `refund-invoice`.

- **State Safety**:
  - Prevents double-pay via `paid` flag.
  - Rejects payment if invoice is `expired` or `canceled`.
  - Validates refund amount against original invoice (optional: enforce in contract or backend).

- **Principal Management**:
  - Use `tx-sender` to authorize users.
  - Use `(as-contract ...)` only if contract is meant to hold/transfer its own funds (not needed here).

---

### 💡 Clarity Design Tips

#### ✅ Use `(some <val>)` consistently for optional types
Ensure `payer` is wrapped in `(some tx-sender)` upon setting.

#### ✅ Match every branch
Always exhaust all possible branches in `(match)` and `(if)` expressions. Don't assume a field will always be present.

#### ✅ Prefer `(ok true)` over side effects
Contracts should return clean success/failure codes — don’t encode logic in error messages.

#### ✅ Buffers must be exactly sized
If using `(buff 32)` for IDs, client-side IDs **must be padded or truncated** correctly when passed to Clarity.

---

## 🔗 Wallet Interactions

### `pay-invoice`

- Users initiate a transaction that calls `pay-invoice(id)`.
- Must include **post-condition**:
  - ≥ `amountSats` of sBTC leaves wallet.
- Args:
  - `id: (buff 32)`.

### `refund-invoice`

- Merchants initiate from dashboard.
- Wallet must include post-condition to ensure no more than the intended `amount` of sBTC is transferred.
- Contract ensures `tx-sender == merchant`.
- Args:
  - `id: (buff 32)`
  - `amount: uint`
  - `memo: optional (buff 34)`

---

## 🧠 Best Practices

| Concern                   | Practice                                                                 |
|---------------------------|--------------------------------------------------------------------------|
| Invoice ID format         | Always generate UUID → truncate to 32-byte hex for Clarity buffer.      |
| sBTC precision            | Store and transfer in satoshis (integer only).                          |
| USD pricing               | Use USD snapshot only for display; **sats are source of truth**.        |
| Expiration enforcement    | Optional field (`expires-at`) is used **only if present**.              |
| Refund amount validation  | **Enforced in contract**: cumulative `refund-amount + amount ≤ original amount`. |
| Webhook timing            | Backend triggers webhooks after event is detected, not from Clarity.    |
| Subscription mode         | Canonical path is **invoice-per-period**; `pay-subscription` is optional direct mode and must be explicitly configured per subscription. |

---

## 🧪 Testing & Dev

| Activity            | Recommendation                                 |
|---------------------|------------------------------------------------|
| Testnet setup       | Deploy contract to Stacks testnet              |
| Integration test    | Use `clarinet integrate` or custom test suite  |
| Debug events        | Use Hiro Explorer contract logs panel          |
| Test wallet flows   | Use Hiro Wallet in test mode                   |
| Contract upgrade    | Not supported directly — deploy v2 and update backend |

---

## ✅ Recap: Clarity Implementation Coverage

| Function              | Description                                  |
|-----------------------|----------------------------------------------|
| `create-invoice`      | Admin creates invoice                        |
| `pay-invoice`         | Customer pays invoice                        |
| `cancel-invoice`      | Admin cancels unpaid invoice                 |
| `refund-invoice`      | Merchant refunds customer                    |
| `set-sbtc-token`      | Set external sBTC contract reference         |
| `get-invoice`         | Read-only, returns invoice data              |
| `is-paid`             | Read-only, true if invoice is marked paid    |
| `get-sbtc`            | Read-only, returns sBTC contract principal   |

---

## 🛠️ DevTool Reference

| Tool/Lib               | Usage                                                        |
|------------------------|-------------------------------------------------------------|
| [`@stacks/transactions`](https://www.npmjs.com/package/@stacks/transactions) | Build & sign txs in JS (contract calls, post-conditions) |
| [Stacks Wallet](https://wallet.hiro.so)         | Test contract interactions from user wallet                |
| [Stacks API](https://docs.hiro.so/stacks-api/)  | Poll contract logs, tx status, block height               |
| [Clarinet](https://docs.stacks.co/write-smart-contracts/clarinet/overview) | Test & dev Clarity contracts locally                     |

---

✅ Your backend handles the business logic.

✅ Your smart contract handles payment safety, transfer rules, and state enforcement.

✅ The contract is minimal but production-capable — perfect for low-friction commerce on Stacks.
