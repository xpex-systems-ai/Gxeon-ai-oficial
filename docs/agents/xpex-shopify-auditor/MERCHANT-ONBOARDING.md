# Merchant Onboarding — XPeX Shopify Auditor v0.1

Use this checklist before any real-store audit.

## A. Merchant intake
- [ ] Merchant/business name and primary contact.
- [ ] Storefront URL and exact `*.myshopify.com` domain.
- [ ] Country, language, currency and target market.
- [ ] Audit package and agreed deliverables.
- [ ] Written confirmation that the requester owns the store or is authorized to commission the audit.
- [ ] Written scope approval and report recipient.
- [ ] Desired deadline and any accessibility constraints.

## B. Access method
Preferred order:
1. Public storefront review without Admin access.
2. If catalog evidence requires Admin access, merchant installs/authorizes an XPeX integration with minimum read-only scopes, or provides a merchant-controlled collaborator route.
3. Never ask the merchant to send passwords, API tokens, recovery codes or payment credentials in chat/email.
4. Never reuse the connected internal demo store credentials for a client store.
5. Confirm the exact shop identity after OAuth and before reading data.

## C. Data minimization
- [ ] Request only product/catalog and publication/SEO read scopes required for the approved audit.
- [ ] Do not request customers, orders, payments, financials, or customer analytics scopes.
- [ ] Do not export full customer or order datasets.
- [ ] Keep tokens in approved secret storage only; never commit them or place them in prompts/reports/logs.
- [ ] Define retention/deletion period for audit artifacts with the merchant.

## D. Audit authorization record
Record:
- Audit ID
- Merchant contact and authorization timestamp
- Exact store domain
- Authorized scope and exclusions
- Access method and granted scopes (names only; never token values)
- Start/end timestamps
- Reviewer
- Report delivery recipient

## E. Stop conditions
Stop and escalate if:
- Store identity differs from the approved domain.
- Authorization cannot be verified.
- Access requests permissions outside the approved read-only scope.
- The audit would require customer PII, order contents, payment details or an unapproved write.
- Tool output exposes secrets or personal data.
- A requested conclusion cannot be supported by available evidence.

## F. Merchant sign-off
The merchant confirms:
- They are authorized to commission the audit.
- XPeX may inspect only the approved store data and public pages.
- XPeX will not modify the store.
- Findings are operational observations, not a guarantee of sales performance or legal compliance.

**No real-store Admin audit begins until the authorization and exact domain are recorded.**
