# Changelog

All notable changes to the Dakota Go SDK are documented in this file.

## [0.7.0] - 2026-12-16

### Breaking — the `fednow` rail is now `instant_payment` (ENG-7619)

Since 2026-12-15 the platform API calls this rail instant payments. It refuses
the old values with a 400 and keeps no alias, so update any code or stored value
that names them:

- `gen.PaymentCapabilityFednow` → `gen.PaymentCapabilityInstantPayment`
  (`instant_payment`).
- `gen.SimulateInboundJSONBodyTypeFednowInbound` →
  `gen.SimulateInboundJSONBodyTypeInstantPaymentInbound`
  (`instant_payment_inbound`).
- The credits pricing field `FednowFeeCents` → `InstantPaymentFeeCents`
  (`instantPaymentFeeCents`).
- Problem type `…/errors#fednow-destination-unreachable` →
  `…/errors#instant-payment-destination-unreachable`, with the title
  "Instant Payment Destination Unreachable". The status stays 422.

Deposit webhooks carry `instant_payment` in `fiat_rail`. Events sent before
the change keep `fednow`.

`client/gen/openapi.yaml` takes only these renames from platform
`openapi.public.yaml`, and `client/gen/client.gen.go` is regenerated from it.

## [0.6.0] - 2026-11-25

### Added — sign a policy attach or detach at the policy's version (ENG-6773)

The platform (v0.3.181) accepts an optional, signed `policy_version` on a
policy attach (`PUT /policies/{policy_id}/wallets/{wallet_id}`) or detach
(`DELETE` on the same path). If the policy changed after the signatures were
made, the request is refused with `409 stale_policy_version` and nothing
changes, so a policy's rules cannot be loosened between the signers' approval
and the request landing.

- `AttachPolicyPayload` and `DetachPolicyPayload` take an optional
  `WithPolicyVersion(version)`. With it, `policy_version` joins the signed
  bytes, exactly as the policy engine verifies them. Without it, the bytes are
  the same as before. A version below 1 returns an error.
- `gen.AttachPolicyToWalletIntent` and `gen.DetachPolicyFromWalletIntent` have
  `PolicyVersion *int32` (`policy_version`, omitted when nil). Send the value
  you signed.
- `ErrStalePolicyVersion` matches the 409 with `errors.Is`.

Both helpers gained a variadic parameter. Calls compile unchanged; code that
stores either helper in a variable typed `func(string, string, string)
([]byte, error)` needs the new signature.

## [0.5.1] - 2026-11-24

### Changed — `WithPublicKeys` replaces `WithPublicKey` instead of adding to it (ENG-6720)

In 0.5.0 a handler given both options trusted the keys from both. An
integrator who removed a retired key from their key list but kept an old
`WithPublicKey` setting kept trusting the retired key without noticing. The
handler now follows the same rules as dakota-ts-sdk 3.5.0.

**Action required if you pass your current key through `WithPublicKey` and
only the next key through `WithPublicKeys`:** add the current key to the list
before upgrading, or deliveries signed with it get 401.

- **`WithPublicKeys` gives at least one key:** only those keys are trusted.
  `WithPublicKey` is ignored; if its key is not in the list, `NewHandler` logs
  one warning through the handler's logger (`WithLogger`; silent by default): "Dakota webhook handler: ignoring
  the WithPublicKey option (key id `<8 hex>`) because WithPublicKeys is set;
  add that key to WithPublicKeys if you still need it". A malformed
  `WithPublicKey` value is skipped with a warning that never quotes it, instead
  of failing `NewHandler`.
- **`WithPublicKeys` empty or not given** (for example an unset
  `DAKOTA_WEBHOOK_PUBLIC_KEYS`): `WithPublicKey` works exactly as before,
  including failing `NewHandler` on a malformed key.
- `NewVerifier` and `ParsePublicKeys` are unchanged. `NewListener` passes its
  handler options to `NewHandler`, so the same rules apply there.

### Changed — the listener's handler logs through `WithListenerLogger` (ENG-6720)

- `NewListener` now gives its handler the `WithListenerLogger` logger, so
  listener users see the warning above, and the handler's existing request
  warnings (rejected signatures, bad timestamps, callback errors) that were
  silent before. A `WithLogger` among `WithHandlerOptions` still wins.
- A rejected delivery is logged with the reason only (error code and
  message). The underlying JSON or timestamp parse error, which can quote a
  character or number from the body or the timestamp header, is no longer
  logged; the body and signature headers never were.

## [0.5.0] - 2026-11-24

### Added — webhook verification against several Dakota public keys (ENG-6685)

Dakota is rotating its webhook signing key. An integration that trusts one
public key stops verifying at cutover; one that trusts a list keeps working
through the overlap, the cutover and the retirement of the old key.

- **`webhook.WithPublicKeys(keys...)`** for the handler and listener, and
  **`webhook.NewVerifier(keys...)`** with `Verify`, `VerifyHeaders`,
  `ConstructEvent` and `KeyIDs` for everything else. Each argument may be one
  hex key or a comma-separated list, so
  `WithPublicKeys(os.Getenv("DAKOTA_WEBHOOK_PUBLIC_KEYS"))` works as is.
- **`X-Dakota-Webhook-Signatures`** (`webhook.SignaturesHeader`) is verified
  as the live docs specify: split on `,`, trim, `<key id>:<base64 signature>`
  with the key id the first 8 hex characters of the public key
  (`webhook.KeyID`), compared in lowercase. Entries with an untrusted id or no
  `:` are skipped; the first entry naming a trusted key is the only one
  checked for it, even if malformed; any trusted key that verifies accepts.
  Several header lines are joined, and empty lines ignored.
  `X-Webhook-Signature` is used only when the new header is missing or empty;
  a new header that is present but fails is rejected.
- **`webhook.ParsePublicKeys`** refuses a malformed key without quoting it.
- Tested against platform's golden vector (platform#2668).

### Changed — `WithPublicKey` handlers read X-Dakota-Webhook-Signatures (ENG-6685)

- `NewHandler` with `WithPublicKey` (one key) now verifies
  `X-Dakota-Webhook-Signatures` first, like `WithPublicKeys`:
  - a delivery that carries only that header is accepted (it got 400);
  - a delivery whose `X-Dakota-Webhook-Signatures` is present but fails is
    rejected with 401 even if `X-Webhook-Signature` is valid (it got 200).
    Dakota always signs both headers with the current key, so real deliveries
    are unaffected; a relay or test harness that rewrites only
    `X-Webhook-Signature` must drop or re-sign the new header.
- `VerifySignature` and the package-level `ConstructEvent` are unchanged.
  They check `X-Webhook-Signature` with one key, so they stop verifying at a
  key cutover; move to `Verifier.ConstructEvent`.

### Added — signed signer-group governance changes, ES256 and passkey (ENG-6468)

Signer groups with governance settings (and every group of a client with
governance enforcement on) change their members and governance only with
signatures from the group's governance. The SDK now builds, signs and sends
those changes.

- **Partial spec sync.** `client/gen/openapi.yaml` takes the governance hunks
  of platform's `openapi.public.yaml` (`93cb530b7`), checked against the
  platform's internal `openapi.yaml` and served routes:
  `POST /signer-groups/{id}/signer-removals`,
  `PATCH /signer-groups/{id}/governance`, `signatures` and
  `signer_group_version` on `POST /signer-groups/{id}/signers`,
  `version` / `governance_threshold` / `effective_governance_threshold` /
  `governance_signer_group_id` on `SignerGroup`, the governance fields on
  group create, and `signatures` / `signer_group_id` on crypto destination
  create. Other drift from the platform spec is left for the full sync.
- **Canonical intent builders** — `AddSignersToGroupIntent`,
  `RemoveSignersFromGroupIntent`, `UpdateSignerGroupGovernanceIntent`,
  `CreateCryptoDestinationIntent` — byte-equal to policy-engine's
  `intent.CanonicalIntentBytes` (golden vectors in `client/testdata`). They
  refuse an idempotency key that is not a lowercase UUID, which the platform
  would refuse anyway.
- **Signers** — `IntentSigner`, `ES256IntentSigner` (over the existing
  `Signer` / `P256Signer`) and `WebAuthnSigner` for passkeys: the challenge is
  the raw canonical intent, and the signature entry is base64url of the
  assertion JSON. `EncodeWebAuthnAssertion` packages an assertion collected
  elsewhere and refuses one whose challenge is not the intent (a hashed
  challenge, or one over another version).
- **Helpers** — `AddSignerToGroupSigned`, `RemoveSignersFromGroupSigned`,
  `UpdateSignerGroupGovernanceSigned` read the group's version, generate the
  idempotency key, sign and send in one call. `Prepare*` +
  `SubmitGovernanceIntent` split the flow for quorums signed over time.
- **Guards** — `Sign` and `SubmitGovernanceIntent` refuse an intent whose
  canonical bytes disagree with its fields; Submit refuses fewer signatures
  than the group's quorum, and the one-call helpers refuse too few signers
  before anyone is asked to sign; a governance update refuses to clear a
  setting the group has now unless `AllowClearing` is set; member keys with
  surrounding whitespace, duplicate keys and more than 100 keys are refused
  (the platform refuses them too); a passkey assertion without the
  user-present flag is refused locally, as the platform always refuses it.
- **Typed errors** — `ErrEndorsementRequired`, `ErrInsufficientEndorsements`,
  `ErrStaleSignerGroupVersion`, `ErrBelowThreshold` (`*ProblemCodeError`
  sentinels), matched with `errors.Is` on the returned `*APIError` by status
  and problem code.
- **Example** — `cmd/signer-group-governance` runs the flow against sandbox.

### Added — status_code beside status (ENG-3254)

A partial sync: `client/gen/openapi.yaml` takes the `openapi.public.yaml`
hunks of platform ENG-3254 (`5edd8b1`, platform v0.3.129): the
`TransactionStatusCode` schema, `status_code` on `Transaction`,
`NestedTransaction` and `WalletTransaction`, the `TransactionStatus`
additions, the `GET /auto-transactions` `status` filter and the wallet
examples. The `cancelled` value and the `canceled` note of platform ENG-4163
come along, because the new `TransactionStatus` enum carries them. The FX
transaction schemas are left for the full sync, so the `FXPageKnownTransaction`
and `FXTransaction` objects the generated docs mention arrive with it.

- `status` is unchanged on the wire. On wallet transactions, the
  `wallet.transaction.*` events and the auto-account transactions listed by
  `GET /transactions`, it is a display label such as `Waiting For Signature`
  or `Success`, meant for showing to people.
- `gen.Transaction`, `gen.NestedTransaction` and `gen.WalletTransaction` have
  `StatusCode`, the machine-readable status. Branch on it instead of
  `Status`. Its 17 values are the `gen.TransactionStatusCode*` constants, for
  example `gen.TransactionStatusCodeCompleted` where `status` reads `Success`.
- `types.WalletTransactionData` has `StatusCode` for the
  `wallet.transaction.created` and `wallet.transaction.updated` events.
- New values may be added: treat a value you don't recognise like `unknown`.
  No value is final. A `completed` payout can later be returned or reversed,
  and a `failed` or `returned` one can be sent again and complete, so keep
  consuming updates and never send a payment again only because it reads
  `failed`.
- `gen.TransactionStatus` also lists the display labels
  (`gen.TransactionStatusLabel*`), `gen.TransactionStatusCancelled` and
  `gen.TransactionStatusPausedCredits`. Every existing constant keeps its
  name. The `GET /auto-transactions` `status` filter is still a
  `*gen.TransactionStatus`, accepts `paused_credits`, and refuses display
  labels with a 400: pass a snake_case value.
- A cancelled auto transaction's status is `cancelled`: compare against
  `gen.TransactionStatusCancelled`. `gen.TransactionStatusCanceled` is only an
  accepted filter spelling and never matches a returned status, so code that
  compared against it never saw a cancelled transaction.

### Added — API key names, last-used time and scopes (ENG-4792)

A partial sync: `client/gen/openapi.yaml` takes the `/api-keys` paths and the
API key schemas of platform's `openapi.public.yaml` (platform ENG-3939 and
ENG-4790), the `api_key.updated` value of `EventType`, and the
`DELETE /users/{user_id}` description.

- **Breaking:** `CreateApiKeyWithResponse(ctx, params)` becomes
  `CreateApiKeyWithResponse(ctx, params, body)`. Pass
  `gen.CreateApiKeyJSONRequestBody{}` to create a key as before.
- The create body takes an optional `Name` and an optional `Scope`:
  `gen.ApiKeyScopeFullAccess`, `gen.ApiKeyScopeOperate` or
  `gen.ApiKeyScopeReadOnly`. A key created without a scope has full access.
- `UpdateApiKeyWithResponse` changes the `Name`, the `Scope` or both of a
  key. A new scope applies from the next request made with the key.
- `gen.ApiKeyResponse` and `gen.ApiKeyListItem` have `Name` and `Scope`. `Scope`
  is a pointer, because the platform leaves it out while scoped API keys are off.
  `gen.ApiKeyListItem` also has `LastUsedAt`, which is nil for a key that was
  never used.
- `webhook.EventAPIKeyUpdated` (`"api_key.updated"`) is in `AllEventTypes`,
  with the payload `types.APIKeyUpdatedData`. The event's
  `PreviousAttributes` holds the values that the change replaced.
- `types.APIKeyData` has `CreatedByAPIKeyID` when a key created the key.

### Added — deposit.held and deposit.returned event types (ENG-4687)

A partial sync: `client/gen/openapi.yaml` takes only the two new values of
platform's `EventType` enum.

- `webhook.EventDepositHeld` (`"deposit.held"`) and
  `webhook.EventDepositReturned` (`"deposit.returned"`), both in
  `AllEventTypes`, so `IsValid` accepts them. `gen.EventTypeDepositHeld` and
  `gen.EventTypeDepositReturned` name them in a webhook target's
  `event_types`.
- `deposit.held` fires each time a deposit Dakota could not process is held
  (for example below the account's minimum deposit), so one `deposit_id` can
  get it more than once. `deposit.returned` fires when the funds are back
  with the sender. Delivery order is not guaranteed: order by `held_at` /
  `returned_at`, and handle a `deposit.returned` for a `deposit_id` you
  haven't seen held. There are no typed payload structs yet;
  decode `Data.Object` with `EventDataAs` into your own type. See
  [Deposit Events](https://docs.dakota.xyz/documentation/webhooks#deposit-events).

### Added — fixed developer fee for agentic payments (ENG-3923)

A partial sync: `client/gen/openapi.yaml` takes only the `openapi.public.yaml`
hunks of platform ENG-3921 (`5b497b9b`, `1d0200b0`), both in platform
v0.3.97. Platform's removal of the deprecated `fee_bps` and `developer_fee`
(ENG-3907) is left for the full sync, so those still appear here as
deprecated, but the server has rejected them with a 400 since platform
v0.3.82: do not send `FeeBps` or `DeveloperFee`. Existing `DeveloperFeeBps`
usage is unchanged.

- **Agentic defaults.** `DeveloperFeeRate` (the `Swap` and `Offramp` of
  `DeveloperFeeDefaults`) takes `DeveloperFeeFixed` (`*string`): a flat fee
  per payment in units of the asset deposited, a decimal string such as
  `"10.00"` with at most 2 decimals, greater than 0. It cannot be combined
  with `DeveloperFeeBps` on the same payout type; send one or the other.
- **Agentic action override.** `CreateAutoAccountAction.DeveloperFeeFixed`
  (`*string`, same format) is an explicit override that wins over
  `DeveloperFeeDefaults`, like `DeveloperFeeBps`. It cannot be combined with
  `DeveloperFeeBps`.
- **Gross-up.** A fixed fee is added on top of a payment's `amount`, so the
  payee receives exactly the amount named, which must be at least 0.01. With
  `AmountIncludesFee: true` the amount must be at least the fee plus 0.01.

### Added — fixed developer fee amount (ENG-3918)

A partial sync: `client/gen/openapi.yaml` takes only the `openapi.public.yaml`
hunks of platform ENG-3916 (`76b510fb`) and ENG-4029 (`ec4d623a`), both in
platform v0.3.79. Platform's other changes are left for a separate full sync.
Existing `DeveloperFeeBps` usage is unchanged.

- **Requests.** `AccountCreateRequest`, `AccountUpdateRequest` and
  `OneOffTransactionRequest` take `DeveloperFeeFixed` (`*string`): a fixed
  developer fee in units of the deposited asset, a decimal string such as
  `"10.00"` with at most 2 decimals, greater than 0 and with no upper cap. It
  cannot be combined with `DeveloperFeeBps`; send one or the other. On an
  account update, setting either one replaces the other.
- **One-offs.** The depositor sends the destination amount plus the fixed fee.
  A deposit that does not cover the fee is not converted. The API does not
  compare `amount` with the fee.
- **Responses.** `AccountResponse.DeveloperFeeFixed` and
  `AccountResponse.MinimumDeposit` (`*string`, fixed-fee accounts only;
  `MinimumDeposit` is the fee + 0.01, and smaller deposits are not converted).
  `OneOffTransaction.DeveloperFeeFixed` (`*string`). All three are omitted,
  not null, when no fixed fee is set.

### Added — fixed developer fee (ENG-3905)

A partial sync: `client/gen/openapi.yaml` takes only the developer-fee hunks
of platform ENG-3899 (`ae739649`) and ENG-3900 (`9e438daa`) on top of the
x402 copy. Platform's other changes since then are left for a separate full
sync. Every deprecated field below is still sent and accepted, so existing
code keeps working. Move to the new names before the next major version.

- **Receipts.** `TransactionReceipt.DeveloperFee` (`*AmountDetails`) is the new
  name for `ClientFee`, which is now deprecated and always carries the same
  value.
- **Accounts and one-offs report their rate.** `AccountResponse.DeveloperFeeBps`
  and `OneOffTransaction.DeveloperFeeBps` (`int32`, always present, `0` when
  no developer fee is charged). One-offs created before the field existed
  report `0`, whatever fee they were created with.
- **Agentic defaults.** `CreateInstructionsRequest.DeveloperFeeDefaults` and
  `CreateProposalsRequest.DeveloperFeeDefaults` take a `DeveloperFeeDefaults`
  containing `Swap` and `Offramp`, each a `DeveloperFeeRate` with a
  `DeveloperFeeBps`. They replace the deprecated `DeveloperFee` (`SwapBps` /
  `OfframpBps`). Sending both is a 400.
- **Agentic action override.** `CreateAutoAccountAction.DeveloperFeeBps`
  replaces the deprecated `FeeBps`. Sending both is a 400.
- **Webhooks (hand-written).** `types.Receipt.DeveloperFee` is the new name
  for `ClientFee`, which is now deprecated. Webhook receipts carry it as a flat
  decimal string, like every other amount in them. Events emitted before the
  field existed (and redeliveries of them) leave it empty, so fall back to
  `ClientFee` there.

### Added — x402, and the rest of the 2026-09-23 spec sync

`client/gen/openapi.yaml` is refreshed from platform `openapi.public.yaml` at
`fef7169e`, which is the first copy to carry x402.

**x402 agentic payments.** Six operations on `c.Raw()`: `EnableX402` and
`GetX402` (the agent's x402 wallet and the address to fund),
`CreateX402Mandate` and `ListX402Mandates` (the spending allowance, with the
window's committed spend), `CreateX402Signature` (the signing endpoint), and
`ListX402Holds` (the record of what was authorized). Platform's settle
endpoint stays internal and is deliberately absent.

Two things worth knowing before you call them:

- `CreateX402Signature` is idempotent on `X-Idempotency-Key`, and it means it:
  one key mints at most one payment authorization, so a request that times out
  is safe to retry under the same key. Reuse a key for a DIFFERENT payment and
  you get a 409. One 409 must not be retried — the one saying the payment
  already settled — because a fresh key would pay the seller a second time.
- `payment_header` is the value to send, and `payment_header_name` tells you
  which header to put it in (`X-PAYMENT` for x402 v1, `PAYMENT-SIGNATURE` for
  v2). Treat the header value like cash: anyone holding it can settle the
  payment until `valid_before`.

**Webhooks (hand-written, as ever).** `EventDeploymentPayoutDestinationUpdated`
("deployment_payout_destination.updated") and its payload
`types.DeploymentPayoutDestinationUpdatedData`. It splits from
`rd_payout_destination.updated` so a subscriber to RD's event is never handed
another deployment's wallet as RD's; it carries the same three fields plus the
`asset` and `network` naming the deployment. The spec-drift test caught its
absence, which is what that test is for.

The sync also brings in everything else platform published since `39c2aa1e` —
the RD marketing-fee and self-serve surfaces among it — since this is a full
re-copy rather than an x402-only edit.


### Added — the surface the 2026-09 spec sync brought in

`client/gen/openapi.yaml` is a copy of platform `openapi.public.yaml` at
`39c2aa1e` (2026-09-14), replacing one 839 lines behind, and is byte-identical
to the spec the TypeScript SDK carries at the same sync. The platform now gates
its public spec with a `check-openapi-fresh` CI job, and the commit that last
touched the internal spec regenerated the public one alongside it, so this copy
is not stale against `routes.go`: all four new operations (three paths) are
registered there.

Everything on `c.Raw()` below comes from the regeneration. What needed a hand
is the webhook package, which does not generate.

**Withdraw an onboarding application.**
`WithdrawCustomerApplicationWithResponse(ctx, customerID, applicationID,
params, body)` — for a customer who will not or cannot continue, after a
request for information they chose not to answer, say. FINAL: the customer's
status becomes `withdrawn` and onboarding them again needs a new application;
an already decided application answers 409. The body is required (send an
empty `WithdrawCustomerApplicationJSONRequestBody{}` at minimum); `Reason`
(≤500 chars) is recorded for audit and shown to reviewers. Note the success
shape: a bare 200 with NO body, so there is no `JSON200` — check
`StatusCode()`. Emits `customer.application.withdrawn`.

**Client-level portfolio insights (BETA).**
`GetClientInsightsWithResponse(ctx, params)` is the whole-book companion of
`GetCustomerInsightsWithResponse`: one deterministic, read-only
`ClientInsightReport` over every customer's agentic activity. Items reuse
`InsightItem`, which gains `CustomerId` (nil on cross-customer aggregates) and
`Responsibility` (`payment_ops` / `compliance` — a grouping label for routing,
not ownership). On top: KPI `Snapshot.Metrics` (`ClientInsightMetric`, with
previous-window values for trend deltas), daily `Series` (open-set map keys —
`<metric>` for counts, `<metric>.<ASSET>` for amounts), `Facets` listing the
values present BEFORE item filters, and a per-customer roll-up in `Customers`
sorted worst-first. Every filter in `GetClientInsightsParams` is optional and
only narrows; the slice filters (`Kind`, `Severity`, `Responsibility`) go on
the wire comma-separated, as the spec's `explode: false` says. Scans at most
100 customers per request — `Snapshot.Customers.Scanned < Total` says so. Two
kinds are emitted only at this scope today: `volume_anomaly` and
`recipient_dormant`.

**RD marketing-fee payout destination.** `GetRDPayoutDestinationWithResponse`
and `PutRDPayoutDestinationWithResponse`, with `RDPayoutDestination` and
`RDPayoutDestinationRequest`. A SEPARATE registration from the developer-fee
destination — the two programmes pay different assets. RD exists only on Base,
so the request is just `Address` and the response's `Chain` is always
`eip155:8453`. GET answers 404 while nothing is registered (the ordinary state
for a new client) and 403 when the client is not in the programme. PUT replaces
any existing destination and emits `rd_payout_destination.updated`.

**Webhook event types, with typed payloads.** `webhook` gains
`EventCustomerRFIRequested`, `EventCustomerRFIResponded`,
`EventCustomerApplicationWithdrawn` and `EventRDPayoutDestinationUpdated`, and
`webhook/types` gains their payloads — `CustomerRFIRequestedData` (with
`RFIRequirement` and `RFIRequirementEntity`), `CustomerRFIRespondedData`,
`CustomerApplicationWithdrawnData`, `RDPayoutDestinationUpdatedData` — shaped
from the platform's emitters in `pkg/core/events` and held to them by the
strict fixture decoder. Two things worth knowing about the RFI payload: it
carries NO resubmission link on purpose (the link embeds a credential and
webhook bodies come to rest in logs — read it from the customer resource), and
`MessageID` is the correlation handle for deduping redeliveries and pairing the
later `customer.rfi.responded`.

**Three event types the spec already listed but this SDK did not.** The same
pass adds `EventCustomerCapabilityStatusUpdated`
(`customer.capability_status.updated`, payload
`CustomerCapabilityStatusUpdatedData` + `CapabilityRequirement`),
`EventFeePayoutDestinationUpdated` (`fee_payout_destination.updated`, payload
`FeePayoutDestinationUpdatedData`) and `EventFeePayoutDestinationDeleted`
(`fee_payout_destination.deleted`, empty payload). They have been in the public
`EventType` enum for a while; without constants `IsValid()` reported the
platform's own events as unknown, and a consumer had only a string literal to
register on. `AllEventTypes` is now 46 entries, and a new test
(`TestAllEventTypes_MatchesSpec`) pins it to the spec's enum in both directions
so the next sync cannot drift again.

**Smaller shape changes, all additive.**
- `RDMarketingFeeStatement.YBpsAnnual` (required): the CONTRACT rate as the
  Order Form quotes it, beside `YBpsMonthly`, now documented as the rate
  APPLIED to the month (annual × days in month / 365, 2 dp).
- `ApplicationStatusClosed` — compliance took the application out of review
  without a decision; it may be reopened to `under_review`.
- International bank destinations (request and response) gain
  `IntermediaryBic`: the correspondent bank between Dakota's bank and `Bic`.
  Leave it unset unless a payment is refused for want of one; a destination
  that needs one is replaced, not edited.
- `TransactionSettlement` and `TransactionReceipt` gain `Uetr`, the RFC 4122
  end-to-end reference that identifies a payment across every institution on
  the wire rail. Nil for non-wire rails and for wires whose reference has not
  been assigned yet.
- `MandateBudgetLine.PriorScope`: true on a `per_target` line whose spend was
  booked under an EARLIER target scope. On such a line a nil `RemainingCount`
  / `RemainingAmount` means NO headroom, not "not capped".
- Sandbox `SimulateInbound` gains `swift_inbound`, `swift_outbound_settled` /
  `_failed` / `_returned` / `_rejected` and `swift_reversal`. The rail a
  deposit books on is derived from the RECEIVING account, so `swift_inbound`
  and `fedwire_inbound` behave identically. `AccountId` is now documented as
  required for EVERY fiat type — outbound and reversal simulations take the
  funding offramp account alongside `OneOffTransactionId`.
- Mandate amend: `target_type` may now change, and doing so requires the
  resulting rule to carry an aggregate ceiling. Documentation only here;
  `MandateAmendSignPayload` is unchanged.
- Signer create / delete descriptions now state the ownership rules and which
  of 403 / 404 / 409 each case answers.

### Removed — `gen.EventTypeBvnkOnboardingCreated` / `Updated`

The platform dropped `bvnk.onboarding.*` from the public `EventType` enum, so
the regeneration drops the two `gen` constants. The `webhook` package removed
its own BVNK constants and payload in #16 already; nothing in this SDK
referenced the `gen` ones.

### Changed — the agentic surface is BETA, not alpha (ENG-3168)

Platform promoted the whole agentic surface from alpha to beta. Nothing about
the wire contract moved: same paths, parameters, schemas, status codes and
response shapes. What changed is the maturity marker, and it reaches this SDK
three ways — the vendored spec's `x-alpha: true` is now `x-beta: true`, the 21
operation summaries read `(BETA)`, and the generated doc comments that quote
them followed. The hand-written notes in `README.md`, `client/doc.go` and the
`client/agentic*.go` helpers say beta too.

Beta is not a promise of stability. These helpers may still change, or be
removed, without a major-version bump, and the endpoints stay flag-gated on the
platform (`404` unless enabled for your key).

### Added — `AgenticProposal.PaymentAgentId`

Picked up by the same re-vendor. It names the payment agent a proposal was
drafted under, and is present on proposals returned by the drafting endpoint —
it echoes the agent you called. Ignored on input: the accept endpoint takes the
agent in its own `payment_agent_id` field. Optional, so nothing existing breaks.

### Changed — spec sync with platform main

`client/gen/openapi.yaml` is a copy of platform `openapi.public.yaml` at the
alpha-to-beta commit, replacing one that was 82 lines behind. Beyond the two
items above the delta is documentation only, and the corrections are worth
reading if you touch SWIFT:

- **A payment reference DOES reach a SWIFT payee**, carried as the wire's
  remittance information. The old text said SWIFT "carries no payment reference
  at all" and told you not to plan on one — that was wrong. Whether the payee
  sees it still depends on the receiving bank and any intermediaries, so it is
  not something to reconcile against, but it is delivered.
- **SWIFT reference formatting is tighter than documented**: 5-140 characters
  across at most 4 lines of 35, and only letters, numbers, spaces, commas and
  periods.
- **The self-serve SWIFT banking fee is 2500 ($25.00), not 4000.** Debited from
  the prepaid credit balance on outbound transfers only; deposits carry no
  banking fee.
- **International (SWIFT) wire returns carry no NACHA code**, and may return a
  reduced amount after intermediary fees. Intermediary and beneficiary banks can
  deduct en route; Dakota neither controls nor learns those deductions, and they
  do not appear in external fees — so the amount received can be lower than the
  amount sent.
- Onboarding submission is no longer `pending`-only: applicants may also submit
  in `request_for_information` and `compliance_review`, and Dakota admins in
  `admin_revision`.

### Removed

- **Insight chat (alpha).** `ChatCustomerInsightsWithResponse` and the
  `InsightChat{Message,Request,Response}` types are gone from `client/gen`:
  platform removed `POST /customers/{customer_id}/insights/chat` for the agentic
  BETA (ENG-3153), so the call had no server to reach. The deterministic report
  `GetCustomerInsightsWithResponse` is unaffected. Nothing here shipped in a
  tagged release — the operation existed only on `main` — and the conversational
  surface is expected to return in a reshaped form after the beta.

### Added — agentic payments catch-up (alpha)

Regenerated `client/gen` against the current platform spec, bringing the Go
SDK level with three weeks of platform work (17 operations, 22 schemas).
Everything generated is reachable via `c.Raw()`; the items below also got a
hand-written surface.

- **Turn blockers.** `ConversationTurn.Blockers` / `HasBlockers` carry
  machine-actionable reasons a drafting turn could not complete, for the
  CLIENT APPLICATION rather than the customer — `Reply` says the same thing
  in prose, which software cannot branch on. They **accompany proposals
  rather than replacing them**, and routinely do: the common case is a payee
  who does not exist yet, where the turn proposes creating them *and*
  reports that the limit will not reach them. Codes today are
  `mandate_does_not_cover_payee` and `no_mandate`; switch on `Code` and
  ignore ones you do not recognize.
- **Mandate versions.** `MandateAmendSignPayload(m, version, rule)` produces
  the canonical bytes for an amend — the approve/cancel bytes plus a
  `version` key, which is what stops a signature collected for v2 from being
  replayed to append v3. `MandateSignPayload` now REFUSES the amend verb, so
  a versionless amend payload cannot be constructed. Byte-exact against the
  platform's own `MandateAmendPayload`. The endpoints
  (`AmendMandateWithResponse`, `ListMandateVersionsWithResponse`,
  `GetMandateBudgetWithResponse`) are on `c.Raw()`.
- **`rejected_input` no longer poisons the transcript.** The spec's fourth
  `conversation_status` means the message was refused WHOLESALE and must
  not be added to the conversation history. `AgentConversation` now rolls
  the refused user turn back and records no assistant turn, so the
  transcript is byte-identical to before the call — while the caller still
  gets the reply explaining what to resend. Left in, the refused message
  was re-transmitted on every later turn, corrupting the conversation from
  that point on. `warned` and `blocked` are unaffected: those turns
  happened and stay in the transcript.
- **Conversation options.** `WithTimezone` resolves "tomorrow" and "10 am" in
  the customer's IANA zone instead of UTC. It is resent on every turn, since
  the endpoint is stateless — and must be passed again to
  `ResumeAgentConversation`, which restores the transcript, not the options.
- **Client policy registration.** `GET`/`PUT /agentic-policy` via
  `c.Raw().GetClientAgenticPolicyWithResponse` /
  `UpdateClientAgenticPolicyWithResponse`. This is the ONLY way to set a
  policy: it belongs to the client, not to a request, so a drafting turn and
  the accept that follows it cannot be judged by different rules. Registration
  is a full replace; `{}` clears it.
- **Developer fee per payout type.** `CreateInstructionsRequest.DeveloperFee`
  declares `swap_bps` and `offramp_bps` independently.
- Also generated: proposals progress, per-payment network selection,
  Persona share-token imports, customer capabilities / re-engagement /
  delete, and the fee payout destination.

### Changed

- `NewAgentConversation` and `ResumeAgentConversation` are variadic
  (`...ConversationOption`). Existing calls compile unchanged.
- `ConversationTurn.ConversationStatus` is converted from the now-typed
  generated enum; it remains a `string` on the SDK surface.
- `GetSignerGroupWithResponse` gained a params argument upstream
  (`include_removed`); internal call sites pass `nil`.

### Added

- **Agentic payments (alpha).** Hosted payment-agent client surface: wallet
  endorsement helpers (`AttachUserToWallet` / `DetachUserFromWallet`), multi-turn
  proposal drafting (`AgentConversation`), and the §8 mandate-signing kit
  (`Signer`, `P256Signer`, `MandateSignPayload`, `VerifyMandateSignature`). See
  `client/example_test.go` and the README "Agentic Payments (Alpha)" section.
  This surface is `x-alpha`/flag-gated and may change without a major bump.
- **Customer insight (alpha).** The read-only account-insight operation
  generated into `client/gen` and reachable via `c.Raw()`:
  `GetCustomerInsightsWithResponse` (the deterministic report — snapshot,
  `insights[]`, `suggestions[]`, each item carrying typed `evidence`). Also
  `x-alpha`/flag-gated. (This entry also announced a companion
  `ChatCustomerInsightsWithResponse`; see **Removed** above — it never reached
  a tagged release.)

### Changed

- Regenerated `client/gen` against the renamed platform spec (ENG-2701): the
  payment-agent resource is `/payment-agents` (was `/agents`), the path/body id
  is `payment_agent_id` (was `agent_id`), operations are `…PaymentAgent`, schemas
  are `PaymentAgent…`, and the single-value `type` field is dropped.

### Fixed

- **`types.AmountThreshold.MinAmount` is now `int64`, not `string`.** The
  platform emits a policy rule's `min_amount` as a whole number of the
  asset's smallest currency unit — a JSON number, as the bundled spec's
  example shows. Because `webhook.EventDataAs` is a strict
  `json.Unmarshal`, a `string` field here did not decode to an empty value
  the way the rest of this sweep did: it failed the *entire* event. Any
  `wallet.created`, `wallet.updated`, `wallet.policy.created`, or
  `wallet.policy.updated` carrying an `amount_threshold` rule returned
  `MALFORMED_PAYLOAD` and delivered nothing to the consumer. The type change
  is source-breaking for anything that referenced `.MinAmount` as a string,
  but no such reference can have been reading a real value, because no event
  containing the field ever decoded.
- **`types.KYBStatusData` now matches the payload the platform actually sends.**
  The struct decoded `status` and `reason`, but `customer.kyb_status.created`
  and `customer.kyb_status.updated` carry `kyb_status` and an optional
  `reason_code`. Every real KYB webhook therefore unmarshalled into an empty
  `Status` and a nil `Reason`. `Status` is retagged to `kyb_status`, and
  `Reason` is renamed to `ReasonCode` (tag `reason_code`). The rename is
  source-breaking for anything that referenced `.Reason`, but that field never
  held a value on any released version, so no working code can regress.
- **`types.KYBLinkData` now matches the payload the platform actually sends.**
  The struct decoded a single `link` string and a required `expires_at`, but
  `customer.kyb_link.created` and `customer.kyb_link.updated` carry
  `link_type`, `url`, and `status`, with `expires_at` present only when the
  link actually expires. Every real KYB link webhook therefore unmarshalled
  into an empty `Link` and a zero `ExpiresAt` indistinguishable from "expires
  at the Unix epoch". `Link` is removed in favor of `LinkType`, `URL`, and
  `Status`, and `ExpiresAt` becomes `*int64` so a genuinely absent expiry
  decodes to `nil` instead of `0`. Both changes are source-breaking: `Link`
  is removed, and `time.Unix(data.ExpiresAt, 0)` no longer compiles against
  an `*int64`. Neither field ever held a usable value on any released
  version — `Link` was always empty and `ExpiresAt` was always either a real
  timestamp or a `0` indistinguishable from the Unix epoch — so no working
  code can regress. Note also that a nil `ExpiresAt` is the *common* case on
  `customer.kyb_link.created`, not the exception: check for nil before
  dereferencing.
- **`types.KYBApplicationSubmittedData` now matches the payload the platform
  actually sends.** The struct decoded a bare `type` string, but
  `customer.kyb_application.submitted` carries `application_id` and
  `application_type` — there is no `type` key. `Type` is removed in favor of
  `ApplicationID` and `ApplicationType`. The removal of `Type` is
  source-breaking, but that field never held a value on any released
  version, so no working code can regress.
- **The six `Provider*` fields on `types.AutoTransactionData` and
  `types.OneOffTransactionData` are removed.** The platform's outbound
  webhook sanitizer strips every `provider_`-prefixed key before a webhook
  is ever delivered, so `ProviderID`, `ProviderExternalID`, and
  `ProviderStatus` on both structs could never be populated by a *delivered
  webhook payload* — the only thing these structs are for, and the only
  thing this package models. Removing them is source-breaking for anything
  that referenced those fields, but they never held a value on any released
  version, so no working code can regress.
- **`bvnk.onboarding.created`, `bvnk.onboarding.updated`, and
  `types.BVNKOnboardingData` are removed.** Dakota does not use BVNK as a
  provider — the platform has no emitter for these event types and never
  sends them, so no consumer of this SDK could ever have received one.
  (The event types remain in the platform's published public event-type
  enum for now; removing them there is tracked separately and out of scope
  for this SDK.) Removing `EventBVNKOnboardingCreated`,
  `EventBVNKOnboardingUpdated`, and `types.BVNKOnboardingData` is
  source-breaking for anything that referenced them, but since no delivered
  webhook could ever carry this shape, no running code can regress.
- **`types.CustomerData` now matches the payload the platform actually
  sends.** The struct tagged its primary key `id`, but `customer.created`
  and `customer.updated` carry `customer_id` — so the customer ID on every
  customer webhook decoded to `""`, the same silent-empty-identifier failure
  as the KYB structs above. `ReferenceID` was a mis-tag of the emitted
  `external_id`, and `Email`, `Status`, `PhoneNumber`, `DateOfBirth`,
  `SSNLastFour`, `IncorporatedOn`, and `Address` are not emitted on these
  events at all. `ID` becomes `CustomerID` (tag `customer_id`),
  `ReferenceID` becomes `ExternalID` (tag `external_id`), the seven
  never-populated fields are removed, and `ImportReference`
  (`{source, reference}`, present on `customer.created` for token-sharing
  imports) is added. The rename and removals are source-breaking, but none
  of those fields ever held a value on any released version, so no working
  code can regress.
- **`types.TargetCreatedData`, `types.TargetUpdatedData`, and
  `types.TargetDeletedData` described the wrong concept entirely.** The
  structs modeled a savings/payout target (`amount`, `currency`,
  `frequency`); a platform *target* is a registered webhook endpoint.
  `target.created` carries `target_id`, `url`, `global`, and an optional
  `event_types`; `target.updated` and `target.deleted` carry the same
  endpoint under `target_url` instead of `url`, which is why these remain
  three types rather than one. Every previous field is removed. This is
  source-breaking, but no field on any of the three ever held a value on any
  released version, so no working code can regress.
- **`types.ExceptionData` and `types.ExceptionClearedData` now match the
  payloads the platform actually sends.** Both events identify the exception
  as `exception_id`, not `id`, and carry a `type`; `exception.created` adds
  an optional `customer_id` and an open-ended `exception_content` blob.
  Neither event carries a timestamp of its own — the enclosing envelope's
  `Created` is the time. `AutoAccountID`, `TransactionID`, `Message`, and
  `CreatedAt`/`ClearedAt` are removed; `ExceptionID`, `CustomerID`, and
  `Content` are added. Five of the six fields on the first struct and all
  three on the second never held a value on any released version, so no
  working code can regress.
- **`types.RecipientData` and `types.RecipientUpdatedData` now match the
  payloads the platform actually sends.** `Type` and `BankAccount` are not
  emitted on either event, and the emitted `status` and `address` were not
  decodable. Both fields are removed in favor of `Status` and `Address`.
  Separately, **`recipient.updated` carries no `customer_id` at all**, so
  `RecipientUpdatedData.CustomerID` always decoded to `""`; it is removed
  rather than left to read as an empty string — resolve the owner from `ID`,
  or retain the `customer_id` delivered with `recipient.created`.
  `types.RecipientDeletedData` gains `CustomerID`, which that event always
  emits. The removals are source-breaking, but none of the removed fields
  ever held a value on any released version, so no working code can regress.
- **`types.DestinationData` now matches the payload the platform actually
  sends.** `destination.created` carries `id`, `recipient_id`, `name`,
  `type`, and exactly one of an optional `crypto` or `bank_account` block.
  `CustomerID` and `Currency` are not emitted and are removed; `Name`,
  `Type`, and `Crypto` are added. `types.DestinationDeletedData` gains
  `RecipientID`, which that event always emits. The removals are
  source-breaking, but neither field ever held a value on any released
  version, so no working code can regress.
- **`types.APIKeyData` now matches the payload the platform actually
  sends.** `api_key.created` carries `id` and `last_6`; `UserID` and `Name`
  are not emitted, and `last_6` — the one fragment of a key that is safe to
  display and the field clients use to identify a key in a list — was not
  decodable. `UserID` and `Name` are removed and `Last6` is added. The event
  also carries the key's `hash`, which is deliberately *not* surfaced on the
  SDK's typed payload. The removals are source-breaking, but neither field
  ever held a value on any released version, so no working code can regress.
- **`types.WalletTransactionIntent.Sponsor` is removed and
  `types.WalletTransactionOperation` gains `AssetID`.** No platform event
  ever emits a `sponsor` key, so the field was always `false` — a value a
  consumer could easily mistake for "gas is not sponsored". Conversely
  `asset_id` is emitted on every wallet transaction operation and was not
  modeled, so the asset silently decoded to `""`. The removal is
  source-breaking, but the field never held a meaningful value on any
  released version, so no working code can regress.
- **`types.OneOffTransactionData` gains `SenderDetails`.** The platform
  emits `sender_details` on one-off transactions (the crypto subset:
  `sender_wallet_address` and `sender_network`) and the sanitizer does not
  strip it, but only the auto-transaction struct modeled it, so the
  originating wallet was unreachable from a one-off payload. Additive only.

### Deliberately deferred

The sweep above corrects the field-level mismatches found against the
platform emitters. These emitted keys are knowingly *not* modeled yet, and
are additive whenever they land — no struct below decodes incorrectly
without them:

- `fiat_rail`, `return_code`, `return_reason`, `return_initiated_at`,
  `return_deadline`, `net_recovered_amount`, `reversal_reason`, and
  `reversal_initiated_at` on the transaction payloads (the return and
  reversal lifecycles).
- `developer_fee_bps` on `auto_account.created` / `auto_account.updated`.
- `hash` on `api_key.created`, which will stay unmodeled by choice.
- The gap between `webhook.AllEventTypes` and the set of event types the
  platform actually emits, which is tracked separately.

### Changed

- **A second regeneration of `client/gen`**, on top of the one described at the
  top of this section: the vendored spec was last synced 2026-08-04, and this
  brings it level with platform main again. `c.Raw()` and the `gen.` types are
  a documented part of this SDK's surface, so it carries source-breaking
  changes for code using them directly:
  - `PaginatedOneOffTransactionResponse.Meta`,
    `PaginatedWalletTransactionResponse.Meta` and
    `PaginatedCustomerTransactionResponse.Meta` are now
    `gen.TransactionListMeta` (was `gen.Meta`) — the same three pagination
    fields plus a required `transaction_type` naming the family the page
    lists. A whole-struct assignment between the two no longer compiles.
  - `ApplicationDocumentUploadUrlRequest.Country` is now `*string` (was
    `string`): some supporting documents, such as the generic `other` type,
    have no issuing country.
  - `gen.CreateProposalsRequest.ClientPolicy` and
    `gen.CreateInstructionsRequest.ClientPolicy` are gone — see **Removed**.
- **`OneOffTransactionsIterator` now rejects an explicit `TransactionType`
  other than `one_off`**, where it previously honored it silently. The iterator
  yields `gen.OneOffTransaction`, so asking it for the wallet or auto-account
  family was always incoherent — it just failed quietly, unmarshalling foreign
  rows into zeroed structs. The error surfaces from the first `Next` call.
  Reach the other families through `Raw().ListTransactionsWithResponse`. See
  **Fixed** for the silent-substitution half of this.
- **Five operations added**, reachable via `c.Raw()`:
  `GetLegalAcceptanceContextWithResponse`, `ListLegalDocumentsWithResponse`,
  `GetLegalDocumentWithResponse`, `ListRDMarketingFeeStatementsWithResponse`,
  `GetRDMarketingFeeStatementWithResponse`.

  These five also join `gen.ClientInterface` and
  `gen.ClientWithResponsesInterface` (185 methods each, now 190). `c.Raw()`
  returns the concrete `*gen.ClientWithResponses`, so most code is unaffected —
  but if you implement either interface, typically a generated mock, regenerate
  it or add the five methods.

### Fixed

- **`OneOffTransactionsIterator` could return another family's transactions.**
  `GET /transactions` serves three resource families from one path, and when
  `transaction_type` is omitted the server infers the family from the other
  filters — `customer_id` alone infers `auto_account`. The iterator did not
  name a family, so the obvious spelling of "this customer's one-off
  transactions":

  ```go
  c.OneOffTransactionsIterator(&gen.ListTransactionsParams{CustomerId: &id})
  ```

  returned that customer's **auto-account** transactions, which unmarshal into
  `gen.OneOffTransaction` with zeroed fields rather than erroring. Nothing
  surfaced the substitution, so a caller could not tell.

  The iterator now always sends `transaction_type=one_off`, and additionally
  verifies the family the response reports before yielding a page — a positive
  mismatch only, since an absent `transaction_type` means the response did not
  say rather than that it served the wrong family.

  **What changes for you:** if you filter by `customer_id` without naming a
  family, you were receiving auto-account rows and will now receive one-off
  rows. That is the correction, but it *is* a change in the data you get back.
  See also the related breaking change under **Changed**.

  This was live before the regen; the newly-synced spec is what made it
  visible, since responses now name the family they served.

  The README example at the "Iterate transactions with filters" heading taught
  exactly this trap, and additionally named a `gen.ListOneOffTransactionsParams`
  type that the generated client had already dropped by the time that example
  was written — so it never compiled as printed. Both corrected.

### Removed

- **`WithClientPolicy` — added and removed within this same unreleased cycle.**
  No tagged release ever carried it, so no released version can regress. It is
  called out only for anyone tracking an unreleased commit; if that is you, see
  the migration below.

  The platform removed `client_policy` from the
  `POST /payment-agents/{id}/proposals` and `POST /instructions` bodies
  deliberately — dropping the field from both
  `gen.CreateProposalsRequest` and `gen.CreateInstructionsRequest`: a policy is a
  property of the CLIENT, not of a request, and carrying one per request let a
  two-call conversation disagree with itself — a proposal drafted under one
  policy and accepted without it is judged by different rules, so a legal draft
  could be refused at the customer's approval click. The field is gone from the
  request schema, so the option could no longer do anything, and it failed
  *silently*: the agent simply narrated in platform's nouns again, with no
  error anywhere.

  If you are pinned to an unreleased commit that used it, register the policy
  once instead of passing it per conversation:

  ```go
  // before
  conv := c.NewAgentConversation(agentID, client.WithClientPolicy(policy))

  // after — once per client, at startup
  _, err := c.Raw().UpdateClientAgenticPolicyWithResponse(ctx, nil, policy)
  conv := c.NewAgentConversation(agentID)
  ```

  See `ExampleClient_Raw_registerAgenticPolicy`.

### Internal

- `OneOffTransactionsIterator` now copies the transactions page `Meta` field-by-field
  instead of by whole-struct assignment. Transaction list responses now carry their
  own `TransactionListMeta`, which is not assignable to `gen.Meta`; the keyed copy
  is what keeps the regeneration above compiling. Its `transaction_type` field is
  not surfaced on `Page` — see the comment at the assignment site. No behavior change.

## [0.4.0] - 2026-06-17

### Summary

Sync against platform OpenAPI spec — nine platform commits since 0.3.0
(2026-05-11). Regenerated `client/gen/client.gen.go` from the latest
`openapi.public.yaml`. Adds 4 new operations, 2 new types, and field
additions across customers, transactions, wallet transactions, and
send-transaction intents.

### Added

#### Wallets read-only UI (ENG-1886/1887/1888/1889/1890/1891)
- `GetWalletWithResponse(ctx, walletId)` — fetch one wallet by id
  (`GET /wallets/{walletId}`).
- `GetPoliciesForWalletWithResponse(ctx, walletId)` — list policies
  attached to a wallet (`GET /wallets/{walletId}/policies`).
- `GetWalletsForPolicyWithResponse(ctx, policyId)` — list wallets
  attached to a policy (`GET /policies/{policyId}/wallets`).
- `GetWalletsForSignerGroupWithResponse(ctx, signerGroupId)` — list
  wallets attached to a signer group
  (`GET /signer-groups/{signerGroupId}/wallets`).

#### New generated types
- `AttachedPolicy` — slim `{id, name}` reference for policies attached
  to a wallet.
- `AttachedWallet` — slim `{id, name, family}` reference for wallets
  attached to a policy or signer group.

#### New optional fields

- **Customers (ENG-2454):** `Customer.IsSubClient *bool` +
  `CustomerCreateRequest.IsSubClient *bool`. Designate a customer as a
  sub-client at creation. A regular customer cannot be promoted to a
  sub-client afterwards; cannot be combined with `SubClientId`.
- **Transactions list (ENG-2368):** `ListTransactionsParams.WalletId *KSUID`
  + `ListTransactionsParams.Direction` (`in`, `out`). Both filter wallet
  transactions and require `TransactionType=wallet`.
- **Wallet transactions (ENG-2368):** `WalletTransaction.CreatedAt *int64`
  + `WalletTransaction.ConfirmedAt *int64` (Unix seconds; `ConfirmedAt`
  absent until on-chain confirmation).
- **Send transaction intent (ENG-1962):** `SendTransactionIntent.ContextDigest *string`
  — optional opaque SHA-256d digest of an upstream operator-meaningful
  context envelope. Policy-engine includes it in canonical hashing so
  the WebAuthn signature commits to it; the pre-image is persisted
  upstream for forensic / non-repudiation purposes.

### Changed

- Regenerated `client/gen/client.gen.go` from
  `~/Work/dakota/platform/openapi.public.yaml` (HEAD as of 2026-06-17).
- Wallet balance description tightened (ENG-2064): `total_amount_usd`
  and `amount_usd` are rounded DOWN to cents (truncated toward zero),
  never up, so the value never exceeds the holder's spendable balance.
  Description only — no schema impact.
- Webhook target URL validation now rejects loopback and private IPs
  in both sandbox and production (ENG-1997). Server-side enforcement
  only — the SDK's `WebhookTarget` types are unchanged.
- Transaction amount validation tightened at the platform endpoints
  (ENG-1959). Server-side only.
- Onboarding: original customer is now kept parented to Dakota on
  Provider (ENG-1227). Doc text on the application document upload
  endpoint about the rolling 7-day individual-PoA limit.
- Self-serve credit tiles: removed $5k and $10k presets (ENG-2008).

### Validated

- `go build ./...` clean.
- `go vet ./...` clean.
- `go test ./...` passes (`client`, `errors`, `log`, `webhook`,
  `webhook/idempotency`, `webhook/types`).

## [0.3.0] - 2026-05-11

### Summary

Sync the SDK's OpenAPI spec to the latest Dakota Platform API docs
(`mintlify-docs`). Regenerated `client/gen/client.gen.go` from the updated
spec — adds 2 new endpoints, 4 new schemas, and pulls in shape updates for
~18 schemas / 16 operations that already existed.

### Added

#### Customers
- `BulkImportFromSumsubTokensWithResponse()` — bulk-import customers from
  one or more Sumsub share tokens (`POST /customers/bulk-import-sumsub-tokens`).
  Returns per-token results so partial successes are observable.

#### Self-Serve Credits
- `GetSelfServeCreditsPricingWithResponse()` — fetch the caller's
  `ClientPricingConfig` (fee schedule: ACH / wire / SEPA / SWIFT / KYC / KYB
  + monthly minimum) (`GET /self-serve/credits/pricing`). Self-serve clients only.

#### New generated types
- `ClientPricingConfig`
- `FiatUSDestinationAddress`
- `InsufficientCreditsError`, `InsufficientCreditsErrorError`
- `SenderDetails`

### Changed

- Regenerated `client/gen/client.gen.go` from the latest `openapi.yaml`
  (mintlify-docs source of truth). Pulls in shape changes for `Application`,
  `AutoAccountTransaction`, `ClientUser`, `Customer`, `FiatIBANDestinationRequest`,
  `FiatIBANDestinationResponse`, `FiatUSDestinationRequest`, `KybLinkType`,
  `OneOffTransaction`, `OneOffTransactionRequest`, `OneOffTransactionStatus`,
  `PaymentCapability`, `Policy`, `SelfServeCreditsLedgerEntry`, `Signer`,
  `SignerCreateRequest`, `Transaction`, and `TransactionStatus`.

## [0.2.0] - 2026-04-17

### Summary

Full SDK audit and sync against the OpenAPI public spec. Regenerated the client from the updated specification, adding 10 new endpoints and all associated types.

### Added

#### Customers
- `UpdateCustomerSubClientWithResponse()` — associate or disassociate a customer with a sub-client (`PATCH /customers/{id}/sub-client`)
- `GetSubClientSummaryWithResponse()` — list all sub-clients with customer counts (`GET /customers/sub-client-summary`)
- `ListCustomersParams` now supports `SubClientId` and `IsSubClient` query filters

#### Recipients & Destinations
- `DeleteRecipientWithResponse()` — soft-delete a recipient (`DELETE /recipients/{id}`)
- `DeleteDestinationWithResponse()` — delete a destination (`DELETE /recipients/{id}/destinations/{id}`)

#### Accounts
- `DeleteAccountWithResponse()` — soft-delete an account (`DELETE /accounts/{id}`)

#### API Keys
- `CreateApiKeyForClientWithResponse()` — create API key for a specific client, admin only (`POST /api-keys/admin`)

#### Self-Serve Credits (new)
- `CreateSelfServeCreditsPurchaseWithResponse()` — create Stripe checkout session (`POST /self-serve/credits/purchase`)
- `GetSelfServeCreditsBalanceWithResponse()` — get current credit balance (`GET /self-serve/credits/balance`)
- `ListSelfServeCreditsLedgerWithResponse()` — list ledger entries (`GET /self-serve/credits/ledger`)
- `ListSelfServeCreditTiersWithResponse()` — list available purchase tiers (`GET /self-serve/credits/tiers`)

#### Types
- `UpdateCustomerSubClientRequest`, `SubClientSummary`
- `SelfServeCreditsPurchaseRequest`, `SelfServeCreditsPurchaseResponse`
- `SelfServeCreditsBalanceResponse`
- `SelfServeCreditsLedgerEntry`, `SelfServeCreditsLedgerResponse`
- `SelfServeCreditTier`, `SelfServeCreditTiersResponse`
- `Customer` model now includes `SubClientId`, `SubClientName`, `IsSubClient` fields
- `OneOffTransaction` now includes `ResourceType` field

### Fixed

- Event type count test updated from 39 to 40 (was already incorrect after `customer.kyb_application.submitted` was added)
- `OneOffTransaction` no longer includes a `FailureReason` field (removed from spec)
- Various response examples updated to match current spec

### Internal

- Synced `client/gen/openapi.yaml` with the platform's `openapi.public.yaml`
- Regenerated `client/gen/client.gen.go` via oapi-codegen v2.5.1
