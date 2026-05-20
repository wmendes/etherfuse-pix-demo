# pix-demo

End-to-end Brazilian PIX on/off-ramp demo against the Etherfuse sandbox on
Stellar testnet.

Runs as a single Node.js script. Every step prints to stdout, and the bundled
`EtherfuseClient` logs every HTTP request/response with an `[Etherfuse]`
prefix — so if any step fails, the trail in the terminal is sufficient to
diagnose it without re-running.

## What it does

1. Generates a fresh Stellar testnet keypair
2. Funds it via Friendbot
3. Creates an Etherfuse customer
4. Submits programmatic KYC (identity + placeholder document images + accepts agreements)
5. Polls until KYC is approved (the sandbox auto-approves)
6. Registers a PIX bank account (CPF key) against the customer's stub
   bankAccountId — required before either ramp will accept the stub
7. Resolves the TESOURO asset's testnet `CODE:ISSUER` via `/ramp/assets`
8. Establishes a TESOURO trustline (signs + submits with the local keypair)
9. Gets an on-ramp quote (BRL → TESOURO, 100 BRL)
10. Creates the on-ramp order
11. Calls `simulateFiatReceived` to mark the payment as received
12. Polls until the on-ramp order is `completed`
13. Verifies the TESOURO balance on Horizon
14. Gets an off-ramp quote (TESOURO → BRL, half the balance) and creates the order
15. Polls until Etherfuse returns the burn-transaction XDR (deferred signing)
16. Signs and submits the burn transaction on Stellar
17. Polls until the off-ramp order is `processing` (Etherfuse `funded` — burn
    confirmed) or `completed`

## Setup

```bash
cp .env.example .env
# Fill in ETHERFUSE_API_KEY (sandbox key from Etherfuse)
pnpm install
pnpm typecheck       # must pass with zero errors
```

## Run

```bash
pnpm dev
```

A successful run ends with a `=== Demo completed successfully ===` section
listing `customerId`, `publicKey`, both `orderId`s, and the burn transaction
hash.

A failed run ends with a `=== FAILED on step N ===` section showing the
`AnchorError` (or other error) and the failing step number. The last
`[Etherfuse] METHOD URL …` and `[Etherfuse] Response (NNN): …` lines above
that point identify the failing API call and Etherfuse's error body.

## Sandbox quirks we hit (so future-you isn't surprised)

The Etherfuse sandbox + portable library have a few gaps that this demo
papers over. They're worth knowing about if you're integrating the library
elsewhere:

1. **`EtherfuseKycIdentityRequest` is missing fields.** The starter-pack type
   only declares `name`, `dateOfBirth`, `address`, `idNumbers`. The actual
   `/ramp/customer/{id}/kyc` endpoint *also* requires `email`, `phoneNumber`,
   and `occupation` — without them the customer-agreement step downstream
   rejects with `"Phone number not provided"`. We pass the extras via a cast
   in `src/main.ts`.

2. **`registerFiatAccount` is documented but unimplemented in
   `EtherfuseClient`.** The README on the starter pack shows the call; the
   `client.ts` doesn't implement it. We call `POST /ramp/bank-account`
   directly in `src/etherfuse-extras.ts`.

3. **The starter-pack's `EtherfusePixAccountBody` doesn't match the API.** It
   declares `{ pixKey, pixKeyType, firstName, lastName, cpf }`, but the
   actual endpoint also requires a `transactionId` (UUID). We probed shapes
   against the sandbox and the variant that works is
   `{ transactionId, firstName, lastName, pixKey, pixKeyType, cpf }`. PIX is
   not in the public Etherfuse OpenAPI / docs at all — only Mexican
   Personal/Business with CLABE — but the sandbox does accept this shape.

4. **The bank-account registration response doesn't match
   `EtherfuseBankAccountResponse`.** It returns
   `{ accountId, label, status, organizationId }`. Our extras file declares
   its own `EtherfusePixRegistrationResponse` type to match. The `accountId`
   equals the `bankAccountId` we generated in `createCustomer`, confirming
   the call fills in the existing stub rather than creating a new account.

5. **The bank-account stub is required by `createOnRamp`.** If you skip step
   17 and pass the auto-generated `bankAccountId` from `createCustomer`
   straight to `createOnRamp`, the API rejects with `"Proxy account not
   found"`. That's why we register the PIX details before either ramp.

6. **Off-ramp sandbox payouts don't actually complete.** Etherfuse docs
   claim sandbox off-ramps auto-progress from `funded` (`processing` in the
   shared types) to `completed`, but PIX off-ramps in particular sit in
   `processing` indefinitely — there's no real PIX rail to send to and no
   documented `simulateFiatSent`-style endpoint. We accept `processing` as
   the terminal state for the demo and print a note.

7. **On-ramp completion time varies.** It usually settles in ~30s after
   `simulateFiatReceived`, but we've seen it sit in `processing` for several
   minutes. The on-ramp polling timeout is 10 min.

## Project layout

```
src/
├── main.ts                # 20-step orchestrator
├── logger.ts              # step / section / ok / info / fail helpers
├── stellar.ts             # Friendbot + sign-and-submit on testnet
├── etherfuse-extras.ts    # POST /ramp/bank-account (PIX shape) — gap above
├── mock-identity.ts       # Brazilian mock KYC payload
└── lib/                   # copied verbatim from regional-starter-pack
    ├── anchors/
    │   ├── types.ts
    │   └── etherfuse/{client,types,index}.ts
    └── wallet/{types,stellar}.ts
```
