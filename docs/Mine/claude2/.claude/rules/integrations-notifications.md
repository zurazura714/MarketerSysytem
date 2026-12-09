---
paths:
  - "src/Craftsmen.Application/Common/Interfaces/**/*.cs"
  - "src/Craftsmen.Application/Auth/**/*.cs"
  - "src/Craftsmen.Infrastructure/ApiProviders/**/*.cs"
  - "src/Craftsmen.Infrastructure/**/*Email*.cs"
  - "src/Craftsmen.Infrastructure/**/*Sms*.cs"
  - "src/Craftsmen.Infrastructure/**/*Push*.cs"
  - "src/Craftsmen.Infrastructure/**/*Verification*.cs"
  - "src/Craftsmen.Web.Common/Configuration/**/*.cs"
  - "src/Craftsmen.ClientApi/**/*Webhook*.cs"
---

# Integrations, notification and verification rules

The transport/verification ports intentionally do not all share the same failure contract.
Do not "simplify" them into one behavior without an explicit architectural decision.

## Push

`IPushSender` currently treats send failures as non-transactional/non-blocking. A push transport outage must
not roll back an already committed business command.

## Email

`IEmailSender` is used for transactional email through the configured real provider outside Development.

- Hard provider failures must remain observable to the outbox dispatcher so it can retry.
- Dispatched handlers use the project's send-or-throw convention rather than ignoring a failed provider result.
- A caller that swallows a hard email failure can cause an outbox row to be marked processed without delivery.
- Logging/no-op email transport is Development-only; deployed environments must not silently "succeed" through
  a logging sender.

Verify the current selected provider/config in `docs/ENVIRONMENTS.md` and current Infrastructure code before
changing provider-specific behavior.

## SMS

`ISmsSender` has a multi-outcome result model rather than bool/throw-only semantics. Preserve the distinction
between accepted, suppressed, retryable and permanent outcomes.

Do not add a generic `SendOrThrowAsync` twin to the SMS port unless an accepted architectural decision changes
the dispatcher contract; retryability/provider metadata belongs to the result.

Billable SMS delivery is ledger-backed and is staged consistently with its outbox work. Preserve cost-control
and delivery-state behavior when changing SMS paths.

## Verification

The current verification abstraction uses `IVerificationSender` / `IVerificationCodeChecker` for both signup
channels through the configured verification provider.

According to the current project guidance:

- Craftsmen does not itself generate/store the provider verification code on this path.
- verification starts are staged as `verification-start` outbox work
- email verification does not use the SMS ledger/spend breaker
- verification checks are synchronous external calls and must not run inside the normal command transaction
- the current verify commands are explicitly exempted from the command marker/transaction rule so failure
  attempt state can be saved before a typed failure is surfaced
- Development uses its doubly-fenced development verification client when the provider is off; deployed hosts
  must not accidentally resolve that permissive client
- email verification sends are ledger/cap controlled through the current email verification send tracking

Before modifying verification, inspect the current ADRs and code because this area has changed transport strategy
more than once historically.

## Third-party adapters

Third-party integrations live under `Infrastructure/ApiProviders/<Vendor>/`.

Current examples include `Twilio/`, `SendGrid/` and `Qwen/`.

Each vendor folder owns its provider-specific:

- options
- DI registration
- startup validation
- client/adapter implementation

Application depends on ports, not vendor SDK types.

Fallback implementations register only when no real provider registered the port (for example through the
current `TryAdd`/provider-selection pattern).

Removing a provider means removing the whole integration surface deliberately: provider folder, webhook surface
if any, DI registration calls and related shared/per-API configuration. Do not leave half-configured provider
blocks that still look supported.

## Auth infrastructure ports

`ITokenIssuer` and `IPasswordHasher` remain Application-owned interfaces with Infrastructure-owned implementations.
Do not move JWT/password implementation details into Application.
