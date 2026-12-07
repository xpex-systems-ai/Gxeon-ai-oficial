# XPeX Shopify Auditor — implementation checklist

## Delivered in this branch
- [x] Agent mission and read-only operating contract
- [x] Audit workflow, dimensions, severity and evidence schema
- [x] Commercial product definition and pilot price hypotheses
- [x] Merchant onboarding and authorization checklist
- [x] Client-facing report template
- [x] Operator runbook for first real audit
- [x] Bilingual sales one-pager (Portuguese / English)
- [x] Prior internal demo audit recorded as a format test only

## Pending before a real merchant Admin audit
- [ ] Obtain first merchant's storefront URL and exact myshopify domain
- [ ] Obtain written authorization and approved scope using MERCHANT-ONBOARDING.md
- [ ] Establish per-merchant least-privilege Shopify authorization; current connected shop is an internal trial/demo store, not a customer store
- [ ] Verify exact shop identity before reading any merchant data
- [ ] Run a merchant-authorized read-only audit and produce a reviewed report

## Pending before automated SaaS / self-service launch
- [ ] Register the agent in existing LibreChat using the supported Agents/Skills configuration
- [ ] Build or configure a secure per-merchant Shopify OAuth connection
- [ ] Bind only the minimum Shopify read-only tools/scopes; exclude customers, orders and payments
- [ ] Add persistent audit-run/evidence records after inspecting the existing Evidence Engine schema
- [ ] Add report rendering/export path
- [ ] Verify no write tools are exposed to the agent
- [ ] Run integration, privacy, security and regression tests
- [ ] Configure billing/subscription only after payment provider and merchant terms are approved

## Explicit non-goals for v0.1
- No automatic fixes or publishing
- No customer PII, payment details or order-level personal data
- No checkout transaction or payment authorization testing
- No legal/compliance certification or guaranteed commercial uplift
- No new database, Railway service or separate dashboard without a verified need
- No production rollout until review and integration tests pass

## Current readiness statement
The commercial service package and manual operator process are documented. This is not yet an installed LibreChat agent, a merchant-facing SaaS application, or a production Shopify OAuth integration. The first real audit is blocked only on receiving a merchant target and written authorization for that store; the current internal demo store is not a valid customer target.
