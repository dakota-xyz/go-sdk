# Dakota Go SDK - Agent Instructions

This file helps AI coding agents (Claude Code, Cursor, Codex, Copilot, etc.) understand and integrate with the Dakota Go SDK.

## What is Dakota?

Dakota is a **stablecoin payments infrastructure** platform. It provides APIs for:

- **On-ramp**: USD bank transfer → USDC/USDT to blockchain wallet
- **Off-ramp**: USDC/USDT → USD to bank account (ACH/Wire)
- **Swap**: Exchange stablecoins across networks
- **Wallets**: Non-custodial multi-sig wallets

## SDK Structure

```
github.com/dakota-xyz/go-sdk/
├── client/           # Main API client
│   ├── client.go     # Client initialization & options
│   ├── environment.go # Sandbox/Production environments
│   ├── errors.go     # Error handling
│   ├── pagination.go # Iterator helpers
│   ├── parsers.go    # Model converters
│   └── gen/          # Auto-generated from OpenAPI
│       ├── client.gen.go  # Generated API methods
│       └── openapi.yaml   # OpenAPI spec (source of truth)
├── webhook/          # Webhook signature verification
└── errors/           # SDK error types
```

## Quick Integration Pattern

```go
import (
    "context"
    "github.com/dakota-xyz/go-sdk/client"
    "github.com/dakota-xyz/go-sdk/client/gen"
)

// 1. Create client (sandbox by default)
c, err := client.New(client.WithAPIKey("api_key"))

// 2. Make API calls using c.Raw().<MethodName>WithResponse()
resp, err := client.CheckResponse(
    c.Raw().ListCustomersWithResponse(ctx, nil),
)

// 3. Access response data
customers := resp.JSON200.Data
```

## Key Patterns

### API Call Pattern
Always use `client.CheckResponse()` wrapper for proper error handling:

```go
resp, err := client.CheckResponse(
    c.Raw().<MethodName>WithResponse(ctx, params),
)
if err != nil {
    // Handle error (APIError or TransportError)
}
// Success: use resp.JSON200, resp.JSON201, etc.
```

### Resource Hierarchy
Dakota follows this dependency chain for money movement:

```
Customer (must have kyb_status: "active")
    └── Recipient (payment destination entity)
        └── Destination (bank account or crypto wallet)
            └── Account (on-ramp, off-ramp, or swap)
```

### Common Flows

#### Off-Ramp (Crypto → USD)
1. `CreateCustomerWithResponse` → Get customer ID, wait for KYB approval
2. `CreateRecipientWithResponse` → Create recipient under customer
3. `CreateDestinationWithResponse` → Add bank account (fiat_us destination)
4. `CreateAccountWithResponse` → Create off-ramp account, get crypto deposit address
5. Customer sends USDC → Dakota converts and sends USD via ACH

#### On-Ramp (USD → Crypto)
1. Create customer, recipient (same as above)
2. `CreateDestinationWithResponse` → Add crypto wallet (crypto destination)
3. `CreateAccountWithResponse` → Create on-ramp account, get bank details
4. Customer sends USD → Dakota converts and sends USDC to wallet

#### One-Off Transaction
```go
c.Raw().CreateTransactionWithResponse(ctx, nil, gen.OneOffTransactionRequest{
    CustomerId:             customerID,
    Amount:                 "1000.00",
    SourceAsset:            "USDC",
    SourceNetworkId:        gen.NetworkId("ethereum-mainnet"),
    DestinationId:          destinationID,
    DestinationAsset:       "USD",
    DestinationPaymentRail: ptr(gen.PaymentCapability("ach")),  // Required for fiat destinations
})
```

## Environments

| Environment | Usage | Code |
|-------------|-------|------|
| Sandbox (default) | Testing | `client.New(client.WithAPIKey("key"))` |
| Production | Live | `client.New(client.WithAPIKey("key"), client.WithEnvironment(client.EnvironmentProduction))` |

## Available API Methods (84 Total)

All methods are on `c.Raw()` and follow pattern: `<Action><Resource>WithResponse(ctx, ...)`

### Customers
- `CreateCustomerWithResponse(ctx, params, request)` - params contains idempotency key
- `ListCustomersWithResponse(ctx, params)`
- `GetCustomerWithResponse(ctx, customerID)`
- `WithdrawCustomerApplicationWithResponse(ctx, customerID, applicationID, params, request)` - withdraw an UNDECIDED onboarding application (e.g. after an RFI the customer will not answer). FINAL: status becomes `withdrawn`, onboarding again needs a new application; already decided → 409. Body is required — send `gen.WithdrawCustomerApplicationJSONRequestBody{}` at minimum; `Reason` (≤500 chars) is shown to reviewers. Answers a bare 200 with NO body: check `StatusCode()`, there is no `JSON200`. Emits `customer.application.withdrawn`.

### Recipients
- `CreateRecipientWithResponse(ctx, customerID, params, request)` - params contains idempotency key
- `ListRecipientsWithResponse(ctx, customerID, params)`
- `GetRecipientWithResponse(ctx, recipientID)`
- `UpdateRecipientWithResponse(ctx, recipientID, params, request)`

### Destinations
- `CreateDestinationWithResponse(ctx, recipientID, params, request)` - params contains idempotency key
- `ListDestinationsWithResponse(ctx, recipientID, params)`

### Accounts (On-ramp/Off-ramp/Swap)
- `CreateAccountWithResponse(ctx, params, request)` - params contains idempotency key
- `ListAccountsWithResponse(ctx, params)` - **params.AccountType is REQUIRED**
- `GetAccountWithResponse(ctx, accountID)`
- `UpdateAccountWithResponse(ctx, accountID, params, request)`

### Transactions (One-Off)
- `CreateTransactionWithResponse(ctx, params, request)` - params contains idempotency key
- `ListOneOffTransactionsWithResponse(ctx, params)` - Note: method is ListOneOff*, not ListTransactions*
- `GetOneOffTransactionWithResponse(ctx, transactionID)` - Note: method is GetOneOff*
- `CancelOneOffTransactionWithResponse(ctx, transactionID)` - Note: method is CancelOneOff*

### Auto Transactions (Recurring)
- `ListAutoTransactionsWithResponse(ctx, params)`
- `GetAutoTransactionWithResponse(ctx, transactionID)`

### Wallets
- `CreateWalletWithResponse(ctx, params, request)`
- `GetWalletBalancesWithResponse(ctx, walletID)`
- `CreateWalletTransactionWithResponse(ctx, walletID, params, request)`

### Signer Groups (Multi-sig)
- `CreateSignerGroupWithResponse(ctx, params, request)`
- `ListSignerGroupsWithResponse(ctx, params)`
- `GetSignerGroupWithResponse(ctx, signerGroupID)`
- `GetSignerGroupsForWalletWithResponse(ctx, walletID)`
- `CreateSignerWithResponse(ctx, params, request)`
- `DeleteSignerWithResponse(ctx, signerID)`
- `CreateSignerGroupSignerWithResponse(ctx, signerGroupID, params, request)`
- `DeleteSignerGroupSignerWithResponse(ctx, signerGroupID, signerID)`
- `UpsertWalletSignerGroupRelationshipWithResponse(ctx, walletID, params, request)`
- `DeleteWalletSignerGroupRelationshipWithResponse(ctx, walletID, request)`
- `RemoveSignerGroupSignersWithResponse(ctx, signerGroupID, params, request)` - signed removal (POST /signer-groups/{id}/signer-removals)
- `UpdateSignerGroupGovernanceWithResponse(ctx, signerGroupID, params, request)` - signed governance update (PATCH /signer-groups/{id}/governance)

### Signer-group governance helpers (signed changes)
Groups with governance settings (and every group of a client with governance enforcement on) change members and governance only with signatures. Use the helpers; do not hand-build the canonical JSON.
- `c.AddSignerToGroupSigned(ctx, groupID, memberKey, signers...)`, `c.RemoveSignersFromGroupSigned(ctx, groupID, memberKeys, signers...)`, `c.UpdateSignerGroupGovernanceSigned(ctx, groupID, settings, signers...)` - read the version, sign, send
- `c.PrepareAddSignerToGroup` / `c.PrepareRemoveSignersFromGroup` / `c.PrepareUpdateSignerGroupGovernance` then `intent.Sign(ctx, signers...)` or per-signer `SignIntent(ctx, intent.Canonical)`, then `c.SubmitGovernanceIntent(ctx, intent, signatures)` - for quorums signed over time
- Signers: `client.ES256IntentSigner(p256Signer)`, `client.WebAuthnSigner(assertFunc)` (challenge = the raw canonical intent, NOT its hash), `client.EncodeWebAuthnAssertion(canonical, assertionJSON)`
- Builders: `AddSignersToGroupIntent`, `RemoveSignersFromGroupIntent` (key is `group_id`; member order is signed), `UpdateSignerGroupGovernanceIntent` (nil setting = absent = cleared), `CreateCryptoDestinationIntent`
- Errors: `errors.Is(err, client.ErrStaleSignerGroupVersion)`; likewise `client.ErrInsufficientEndorsements`, `client.ErrBelowThreshold`, `client.ErrEndorsementRequired`
- `GovernanceSettings` replaces both settings (nil clears); clearing a setting the group has now needs `AllowClearing: true`
- A refused submit uses up the intent (the key is signed): prepare and sign again. After a lost response, resubmit the same intent, do not call a `*Signed` helper again
- `CreateCryptoDestinationIntent` is a builder only: send with `c.Raw().CreateDestinationWithResponse` and the same key
- Gotchas: the idempotency key must be a lowercase UUID and equal the X-Idempotency-Key header; `signer_group_version` is the group's current `version`, always sent, including 0

### Policies (Transaction Rules)
- `CreatePolicyWithResponse(ctx, params, request)`
- `ListPoliciesWithResponse(ctx, params)`
- `GetPolicyWithResponse(ctx, policyID)`
- `DeletePolicyWithResponse(ctx, policyID, params, request)`
- `AddPolicyRuleWithResponse(ctx, policyID, params, request)`
- `UpdatePolicyRuleWithResponse(ctx, policyID, ruleID, params, request)`
- `DeletePolicyRuleWithResponse(ctx, policyID, params, request)`
- `UpsertPolicyWalletRelationshipWithResponse(ctx, policyID, params, request)`
- `DeletePolicyWalletRelationshipWithResponse(ctx, policyID, params, request)`
- Signed attach/detach payloads: `client.AttachPolicyPayload(walletID, policyID, key, client.WithPolicyVersion(v))` / `client.DetachPolicyPayload(...)`. `WithPolicyVersion` is optional; when used, read `v` from `GetPolicyWithResponse` (`JSON200.Version`) and send the same value as the intent's `PolicyVersion`. A stale version is `errors.Is(err, client.ErrStalePolicyVersion)` (409 `stale_policy_version`): read the policy again and re-sign under a new key

### Applications (KYB/KYC)
- `ListApplicationsWithResponse(ctx, params)`
- `GetApplicationWithResponse(ctx, applicationID)`
- `CreateApplicationSubmissionWithResponse(ctx, applicationID)`
- `UpdateBusinessApplicationDetailsWithResponse(ctx, applicationID, request)`
- `UpdateIndividualApplicationDetailsWithResponse(ctx, applicationID, entityID, request)`
- `AddAssociatedIndividualWithResponse(ctx, applicationID, request)`
- `UpdateAssociatedIndividualWithResponse(ctx, applicationID, entityID, request)`
- `DeleteAssociatedIndividualWithResponse(ctx, applicationID, entityID)`
- `CreateOrUpdateEDDWithResponse(ctx, applicationID, request)`
- `GetEDDWithResponse(ctx, applicationID)`
- `SubmitAttestationWithResponse(ctx, applicationID, request)`

### Documents
- `ListDocumentsWithResponse(ctx, applicationID, params)`
- `DownloadDocumentWithResponse(ctx, applicationID, documentID)`
- `DeleteOnboardingDocumentWithResponse(ctx, applicationID, documentID)`
- `CreateApplicationDocumentWithResponse(ctx, applicationID, request)`
- `CreateApplicationDocumentUploadWithResponse(ctx, applicationID, request)`
- `CreateApplicationDocumentVerificationWithResponse(ctx, applicationID, documentID)`
- `UploadIndividualDocumentWithResponse(ctx, applicationID, entityID, request)`
- `CreateAssociatedIndividualDocumentUploadWithResponse(ctx, applicationID, entityID, request)`

### Webhooks
- `CreateWebhookTargetWithResponse(ctx, params, request)`
- `ListWebhookTargetsWithResponse(ctx, params)`
- `GetWebhookTargetWithResponse(ctx, targetID)`
- `UpdateWebhookTargetWithResponse(ctx, targetID, params, request)`
- `DeleteWebhookTargetWithResponse(ctx, targetID)`
- `ListWebhookHistoryWithResponse(ctx, targetID, params)`
- `GetWebhookDeliveryWithResponse(ctx, targetID, deliveryID)`
- `ReplayWebhookDeliveryWithResponse(ctx, targetID, deliveryID)`

### Events
- `ListEventsWithResponse(ctx, params)`

### API Keys
- `CreateApiKeyWithResponse(ctx, params, request)`: `Name` and `Scope` are optional. A key created without a scope has full access.
- `ListApiKeysWithResponse(ctx, params)`: each key has `Name`, `Scope` and `LastUsedAt`.
- `UpdateApiKeyWithResponse(ctx, keyID, params, request)`: changes `Name`, `Scope` or both.
- `DeleteApiKeyWithResponse(ctx, keyID)`
- `DeleteAllApiKeysWithResponse(ctx)`

A key can do what its scope allows: `gen.ApiKeyScopeFullAccess`, `gen.ApiKeyScopeOperate` or `gen.ApiKeyScopeReadOnly`. It does not take the role of the person who created it, and it keeps working after that person is removed.

### Users (Dashboard)
- `CreateClientUserWithResponse(ctx, request)`
- `ListClientUsersWithResponse(ctx, params)`
- `UpdateClientUserWithResponse(ctx, userID, request)`
- `DeleteClientUserWithResponse(ctx, userID)`

### Platform Info
- `GetCountriesWithResponse(ctx)`
- `GetSupportedNetworksWithResponse(ctx)`

### RD Marketing Fee
- `ListRDMarketingFeeStatementsWithResponse(ctx)` / `GetRDMarketingFeeStatementWithResponse(ctx, month)` - statements; `YBpsAnnual` is the CONTRACT rate, `YBpsMonthly` what THIS month was charged at
- `GetRDPayoutDestinationWithResponse(ctx)` - the wallet the fee is paid to. 404 = nothing registered yet (ordinary, not an error); 403 = not in the programme
- `PutRDPayoutDestinationWithResponse(ctx, params, request)` - register or replace it. Base only, so the request is just `Address`; response `Chain` is always `eip155:8453`. SEPARATE from the developer-fee destination (`PutFeePayoutDestination…`) — different programme, different asset. Emits `rd_payout_destination.updated`

### Insights (Beta)
- `GetCustomerInsightsWithResponse(ctx, customerID)` - one customer's deterministic, read-only report
- `GetClientInsightsWithResponse(ctx, params)` - the whole book: KPI `Snapshot.Metrics` with previous-window values, daily `Series` (open-set keys: `failed_payments`, `executed_volume.USDC`, …), `Facets`, per-customer roll-up in `Customers` sorted worst-first. Filters (`CustomerId`, `WalletId`, `Kind`, `Severity`, `Responsibility`, `WindowDays` 1–90) only narrow; slice filters go on the wire comma-separated. Items gain `CustomerId` (nil on cross-customer aggregates) and `Responsibility` (label, not ownership). Scans ≤100 customers — check `Snapshot.Customers.Scanned < Total`. 404 = agentic off or unknown `CustomerId`

### Sandbox Simulation
- `SimulateInboundWithResponse(ctx, params, request)` - Simulate a deposit (`ach_inbound`, `fedwire_inbound`, `swift_inbound`, `instant_payment_inbound` take `AccountId`; `crypto_inbound` takes `WalletAddress`), or an outbound settlement/return/reversal (`*_outbound_*`, `*_reversal` take the funding offramp `AccountId` AND `OneOffTransactionId`). `swift_inbound` and `fedwire_inbound` behave identically — the rail is derived from the receiving ACCOUNT
- `SimulateOnboardingWithResponse(ctx, request)` - Simulate KYB status changes (request needs SimulationId)
- `ListSandboxScenariosWithResponse(ctx, params)`
- `GetSimulationWithResponse(ctx, simulationID)`
- `AdvanceSimulationWithResponse(ctx, simulationID, request)`

**Note**: SimulateInbound and SimulateOnboarding require a `SimulationId` field (UUID string) in the request body.

## Pagination

Use built-in iterators for large collections:

```go
it := c.CustomersIterator(nil)
for {
    customer, ok, err := it.Next(ctx)
    if err != nil || !ok {
        break
    }
    // process customer
}
```

Available iterators:
- `CustomersIterator(params)`
- `ApplicationsIterator(params)`
- `OneOffTransactionsIterator(params)`
- `RecipientsIterator(customerID, params)`
- `EventsIterator(params)`

## Error Handling

```go
resp, err := client.CheckResponse(c.Raw().GetCustomerWithResponse(ctx, id))
if err != nil {
    var apiErr *client.APIError
    if errors.As(err, &apiErr) {
        // API error: apiErr.StatusCode, apiErr.Message, apiErr.Code
        // apiErr.Retryable indicates if safe to retry
    }
    var transportErr *client.TransportError
    if errors.As(err, &transportErr) {
        // Network/transport error
    }
}
```

## Webhook Handling

```go
import (
    "log"
    "os"

    "github.com/dakota-xyz/go-sdk/webhook"
)

handler, err := webhook.NewHandler(
    // Comma-separated hex keys; a list survives Dakota's signing-key rotation.
    webhook.WithPublicKeys(os.Getenv("DAKOTA_WEBHOOK_PUBLIC_KEYS")),
    webhook.OnDefault(func(ctx context.Context, event webhook.Event) error {
        // Handle event
        return nil
    }),
)
if err != nil {
    log.Fatal(err) // e.g. DAKOTA_WEBHOOK_PUBLIC_KEYS unset or malformed
}
http.Handle("/webhooks", handler)
```

Key rotation: trust every key in `DAKOTA_WEBHOOK_PUBLIC_KEYS` (`WithPublicKeys`, or `webhook.NewVerifier(...)` then `v.ConstructEvent(body, r.Header)` outside a handler). The SDK checks `X-Dakota-Webhook-Signatures` (`<8-hex key id>:<base64 sig>` entries), each trusted key at most once, and falls back to `X-Webhook-Signature` only when that header is missing or empty. `WithPublicKey` (one key) still works but stops verifying at cutover. Once `WithPublicKeys` has at least one key, `WithPublicKey` is ignored (one warning naming its 8-hex key id if the list doesn't include it, logged through `WithLogger` (for a listener, `WithListenerLogger` unless the handler options set `WithLogger`) and silent by default; a malformed value is skipped with a warning that does not quote it), so removing a key from the list always stops trusting it; it applies only when the list is empty or absent.

Typed payloads live in `webhook/types`; decode with `webhook.EventDataAs[T](event)`. Onboarding lifecycle events a client integration must handle:

- `customer.rfi.requested` → `types.CustomerRFIRequestedData`. A reviewer needs more. `Requirements` lists what is owed (switch on `Type`: `document` with `DocumentType` XOR `Purpose` + `Status` `missing`/`on_file`; `field` with `Path`; `question` with `Key`/`Prompt`, and `RequireDocument` means the answer MUST come with an upload). NEVER carries the resubmission link (it embeds a credential) — read it from the customer resource. `MessageID` dedupes redeliveries and pairs the response.
- `customer.rfi.responded` → `types.CustomerRFIRespondedData`. Stop chasing. No `rfi.resolved` exists: the decision arrives as `customer.kyb_status.updated`.
- `customer.application.withdrawn` → `types.CustomerApplicationWithdrawnData`. Terminal. `Reason` omitted when none was recorded.
- `customer.capability_status.updated` → `types.CustomerCapabilityStatusUpdatedData`. A rail's standing changed; `Requirements` is what still gates it (empty array, never absent).
- `wallet.transaction.created` / `wallet.transaction.updated` → `types.WalletTransactionData`. Branch on `StatusCode` (a `gen.TransactionStatusCode` value, e.g. `completed`), never on `Status`, which is a display label (`Success`). Treat a code you don't recognise like `unknown`. No value is final: keep consuming updates, and never send a payment again only because it reads `failed`.
- `fee_payout_destination.updated` → `types.FeePayoutDestinationUpdatedData` (`Type` only); `fee_payout_destination.deleted` → empty object; `rd_payout_destination.updated` → `types.RDPayoutDestinationUpdatedData` (`PreviousAddress` empty on first registration, always present).

## Supported Networks

| Network | Production ID | Sandbox ID |
|---------|--------------|------------|
| Ethereum | `ethereum-mainnet` | `ethereum-sepolia` |
| Polygon | `polygon-mainnet` | `polygon-amoy` |
| Arbitrum | `arbitrum-mainnet` | `arbitrum-sepolia` |
| Base | `base-mainnet` | `base-sepolia` |
| Solana | `solana-mainnet` | `solana-devnet` |

## Union Types

### Request Union Types (use From* methods to set)
```go
// Destination creation - use DestinationRequestUnion
destBody := gen.DestinationRequestUnion{}

// For bank accounts (fiat):
err = destBody.FromFiatUSDestinationRequest(gen.FiatUSDestinationRequest{
    Name:              "Bank Account",
    BankName:          "Chase Bank",  // Required
    AccountHolderName: "Acme Corp",
    AccountNumber:     "123456789",
    AbaRoutingNumber:  "021000021",   // Note: AbaRoutingNumber, NOT RoutingNumber
    AccountType:       gen.FiatUSDestinationRequestAccountTypeChecking,
})

// For crypto wallets:
networkID := gen.NetworkId("ethereum-mainnet")
err = destBody.FromCryptoDestinationRequest(gen.CryptoDestinationRequest{
    Name:          "Wallet",
    CryptoAddress: "0x...",
    NetworkId:     &networkID,
})
```

### Response Union Types (use As* methods to extract)
```go
// Destination responses - DestinationResponseUnion has As* methods
if resp.JSON201.Destination != nil {
    cryptoDest, err := resp.JSON201.Destination.AsCryptoDestinationResponse()
    fiatUSDest, err := resp.JSON201.Destination.AsFiatUSDestinationResponse()
    fiatIBANDest, err := resp.JSON201.Destination.AsFiatIBANDestinationResponse()
}

// Transaction list responses - use AsPaginatedOneOffTransactionResponse
txResp, err := resp.JSON200.AsPaginatedOneOffTransactionResponse()
```

### Account Responses (NOT a union type)
```go
// AccountResponse is a regular struct, NOT a union type
// Access fields directly - no As* methods needed
account := resp.JSON201
fmt.Println(account.AccountType)  // "onramp", "offramp", or "swap"
fmt.Println(account.Id)
if account.BankAccount != nil {
    fmt.Println(account.BankAccount.RoutingNumber)
}
if account.SourceCryptoAddress != nil {
    fmt.Println(*account.SourceCryptoAddress)
}
```

## Required Fields Reference

### Account Creation (AccountCreateRequest)
```go
gen.AccountCreateRequest{
    AccountType: gen.AccountTypeOnramp,  // Required: onramp, offramp, or swap

    // For on-ramp (USD → Crypto):
    CryptoDestinationId:  &cryptoDestID,   // Where crypto goes
    SourceAsset:          &sourceAsset,    // "USD"
    DestinationAsset:     &destAsset,      // "USDC"
    DestinationNetworkId: &destNetwork,    // gen.NetworkId("ethereum-mainnet")
    Capabilities:         &capabilities,   // gen.Capabilities{gen.PaymentCapability("ach")}

    // For off-ramp (Crypto → USD):
    FiatDestinationId: &fiatDestID,        // Where USD goes
    SourceAsset:       &sourceAsset,       // "USDC"
    DestinationAsset:  &destAsset,         // "USD"
    SourceNetworkId:   &sourceNetwork,     // gen.NetworkId("ethereum-mainnet")
    Capabilities:      &capabilities,      // gen.Capabilities{gen.PaymentCapability("ach")}
    Rail:              &rail,              // gen.PaymentCapability("ach") - Required for off-ramp
}
```

### Fiat Destination (FiatUSDestinationRequest)
```go
gen.FiatUSDestinationRequest{
    Name:              "Account Name",  // Required
    BankName:          "Chase Bank",    // Required
    AccountHolderName: "Acme Corp",     // Required
    AccountNumber:     "123456789",     // Required
    AbaRoutingNumber:  "021000021",     // Required - NOTE: AbaRoutingNumber, NOT RoutingNumber
    AccountType:       gen.FiatUSDestinationRequestAccountTypeChecking,  // Required
}
```

### Recipient for Fiat Destinations
Recipients that will have fiat destinations MUST include an Address:
```go
gen.RecipientRequest{
    Name: "Recipient Name",
    Address: &gen.Address{
        Street1: "123 Main St",
        City:    "New York",
        Country: "US",
        PostalCode: ptr("10001"),
        Region:     ptr("NY"),
    },
}
```

## Common Mistakes to Avoid

1. **Don't skip CheckResponse** - Always wrap API calls with `client.CheckResponse()`
2. **Don't forget KYB** - Customers need `kyb_status: "active"` before creating accounts
3. **Don't mix environments** - Sandbox and Production have different API keys
4. **Don't ignore webhooks** - Use webhooks to track transaction status changes
5. **Don't use wrong field names** - Use `AbaRoutingNumber` not `RoutingNumber` for US bank accounts
6. **Don't forget params** - Most create/update methods have a `params` argument (can be `nil`)
7. **Don't forget Capabilities** - Account creation requires `Capabilities` field
8. **Don't forget Rail for off-ramp** - Off-ramp accounts require `Rail` field
9. **Don't skip Address on Recipients** - Recipients for fiat destinations need an address
10. **Don't branch on a transaction's `Status`** - On wallet transactions, `wallet.transaction.*` events and `GET /transactions` it is a display label; branch on `StatusCode`, and compare a cancelled auto transaction against `gen.TransactionStatusCancelled`
