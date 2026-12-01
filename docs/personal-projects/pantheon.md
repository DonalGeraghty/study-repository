---
tags:
  - personal-projects
---

# Pantheon

Pantheon is a personal app for tracking habits, logging nutrition, and reviewing finances. **Nyx** is the web interface. **Janus API** handles accounts, stores app data, reads the finance ledger, and talks to AI providers.

## Quick Refresh

**60-second interview introduction**

> I brought three workflows into one web app with a shared account. I kept Nyx focused on the user experience and put authorisation, data access, and financial calculations in Janus. Janus calls Google Sheets and the AI providers with server-side credentials. That separation gives me one place to enforce account boundaries and one set of finance totals for every screen.

```mermaid
flowchart TD
    Browser["Browser · Nyx"] -->|"HTTPS + JSON"| Janus["Janus API"]
    Janus --> Firestore["Firestore · account-owned data"]
    Janus -->|"Read-only import"| Sheets["Google Sheets · finance ledger"]
    Janus --> KMS["Cloud KMS · credential encryption"]
    Janus --> Providers["AI providers · meal analysis and finance questions"]
```

## Languages and Frameworks

I used **JavaScript and JSX** with **React** for Nyx. Reusable components suited an app with three distinct areas that share navigation, account settings, forms, and feedback. **Vite** gave me a fast development loop and a static production bundle. The trade-off with JavaScript is that an API response can drift without a compile-time error, so tests and clear response contracts matter.

I used **Python and Flask** for Janus. Flask lets me group related endpoints with blueprints while keeping financial calculations in ordinary Python modules that I can test independently. **Pydantic** validates structured inputs at the API boundary, and **Decimal** keeps currency arithmetic precise. Flask leaves more structure up to the project, so keeping routing, business logic, and storage responsibilities separate is deliberate.

## Design Patterns

| Decision | Why I chose it | Trade-off to discuss |
| --- | --- | --- |
| React component composition | The same account settings, controls, and feedback patterns can be composed into different screens. | Share components when the behaviour is genuinely shared. Similar-looking screens can still have different rules. |
| Provider adapters behind a common interface | OpenAI, Anthropic, and Mistral expose different SDKs. Janus can switch providers without putting provider-specific details in UI or finance code. | Normalise the operations and errors the app needs while allowing provider-specific capabilities to differ. |
| Layered backend and one calculation path | Routes handle HTTP, services coordinate work, and calculation code derives budgets from ledger rows. The Dashboard, Ledger, and Finance Ask all use those rules. | A change to shared logic has a wider impact, so regressions need tests across the features that consume it. |

## Architecture and Cloud

I split the app into a browser frontend and a small shared REST API so the browser could focus on presentation while Janus enforced ownership and handled integrations. The services can be released independently, which makes the API contract important. The unified frontend also gives habits, nutrition, and finance one account and navigation model.

I chose **Cloud Run** so I could ship containers without managing servers or a Kubernetes cluster. **Firestore** gives me managed storage for records grouped by account, such as habits, nutrition logs, settings, and finance rules. Its document model fits those access patterns. A relational database would be more attractive if cross-account joins or ad hoc reporting became central.

Google Sheets remains authoritative for finance. Janus reads an approved workbook with a dedicated identity and read-only access. Keeping rules and calculations in Janus lets the app explain its reports without writing back to the ledger. Imported data is cached in memory, so a restart or another instance can require a fresh import. I would move snapshots to shared durable storage if that became a frequent operational problem.

## CI/CD

I chose **GitHub Actions** to keep checks and release definitions with the source code. Nyx runs lint, tests, and a production build. Janus runs Python tests, including synthetic ledger and API cases. Both deploy containers to **Cloud Run** through their release workflows, and Nyx publishes images to **Artifact Registry**. Keeping the workflows separate supports independent releases, but changes that span the API and frontend need a deployment order. I release a compatible backend endpoint before the UI starts calling it.

## Authentication and Encryption

I chose different mechanisms for different jobs. **Password hashing** lets Janus verify a password without recovering it. **Signed JWTs** let the API verify a session token’s integrity, and Janus checks the account is still current. Signing keeps the claims verifiable. Anyone with the token can still read them.

AI provider keys must be recoverable for API calls, so Janus uses **Google Cloud KMS** to encrypt them before storing ciphertext in Firestore. Newer ciphertext is bound to the normalised account email and provider through **additional authenticated data**. That prevents a ciphertext copied to a different account or provider from decrypting in that context. Janus decrypts keys server-side when needed. I chose managed keys and IAM to keep key management separate from the database, knowing that KMS and its permissions become dependencies of AI requests.

## Worked Example

Suppose a synthetic month contains €2,000 of net pay, €120 of purchases, a €20 refund, and a €300 transfer between owned accounts. Janus applies the same deterministic rules before the result reaches the Dashboard or Finance Ask. The report shows €120 of gross spending, €20 of refunds, and €1,900 net cash flow. The transfer contributes zero. The AI can explain that result using the totals Janus calculated.

## Common Failure Modes

If Google Sheets is inaccessible, an earlier validated import may still be available and marked stale. With no import available, Janus asks for a new sync. If the selected model or credential fails, AI requests can fail even while the app’s ordinary data views continue to work. A breaking frontend-first API change can cause the UI to call a route that has yet to deploy.

## Worked Prediction

A provider key’s ciphertext is copied into another account’s stored record. What happens when Janus requests decryption?

**Check your reasoning**

KMS rejects the request because the account email in the authenticated data differs from encryption time. Now change the scenario so the caller can act as the Janus runtime identity with the original context. Explain why service-account permissions are still part of the trust boundary.

## Interview Questions

> [!question] Interview Questions
> - Why did you put business logic in Janus, and how would you trace a finance question from Nyx to its answer?
> - Why did you use provider adapters, and what would you avoid hiding behind a common interface?
> - How do password hashing, signed tokens, and KMS encryption solve different problems in Pantheon?
> - What breaks if a frontend change ships before a new API route, and what would you change if several Cloud Run instances need consistent ledger snapshots?

## Answer Notes

1. Nyx sends an authenticated request. Janus checks account ownership and uses the imported ledger and shared calculation code to provide exact results for the AI to explain. Keeping those calculations in one place also keeps the UI and Ask consistent.
2. Adapters keep SDK differences out of the callers and give them a consistent way to request work and handle errors. Model capabilities, tool support, and provider limits may still need to be surfaced.
3. Hashing verifies a password without recovering it. Signing lets Janus verify token integrity. Encryption lets the backend recover a provider key for an API call. IAM and authenticated data limit who can decrypt the key and in which context.
4. The UI can receive an error for a route that has yet to deploy. Release and verify a compatible API first. If process-local snapshots become a reliability issue, use durable shared snapshots keyed by account and import version, with explicit freshness and access controls.

## Project References

- [Nyx frontend](https://github.com/DonalGeraghty/nyx)
- [Janus API backend](https://github.com/DonalGeraghty/janus-api)

## Related Guides

- [Design Patterns](../software-design/design-patterns.md)
- [REST APIs](../quality-engineering/rest-api.md)
- [GitHub Actions](../platform-engineering/ci-cd/github-actions.md)
- [Cloud Run](../platform-engineering/cloud/gcp/gcp-cloud-run.md)
- [Firestore](../platform-engineering/cloud/gcp/gcp-firestore.md)
- [Encryption](../engineering-foundations/encryption.md)

Return to [Personal Projects](./README.md).
