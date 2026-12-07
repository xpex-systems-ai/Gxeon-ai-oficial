# XPeX Shopify Auditor — implementation checklist

## Delivered in this branch
- [x] Agent mission and boundaries documented
- [x] Read-only operating contract
- [x] Audit workflow and dimensions
- [x] Severity and evidence schema
- [x] Acceptance criteria

## Pending before pilot
- [ ] Review the specification in a pull request
- [ ] Register the agent in the existing LibreChat deployment using the supported Agents/Skills configuration
- [ ] Bind only the Shopify read-only tools required for v0.1
- [ ] Configure least-privilege Shopify scopes and per-store authorization
- [ ] Add a persistent audit-run/evidence record in the existing XPeX Evidence Portfolio after schema review
- [ ] Add a report renderer/export path
- [ ] Test against a merchant-authorized development/test store
- [ ] Verify no write tools are exposed to the agent
- [ ] Run security and regression tests before production rollout

## Explicit non-goals for v0.1
- No automatic fixes or publishing
- No customer, payment, or order-level personal data
- No billing, settlement, or revenue claims
- No new database, Railway service, or separate dashboard
- No production rollout until review and integration tests pass
