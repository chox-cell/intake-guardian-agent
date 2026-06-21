## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2024-06-21 - Authorization Bypass in Decision API
**Vulnerability:** The `auth` middleware in `src/api/decision.ts` only checked for the presence of `tenantId` and `k` parameters but did not actually verify them against the stored keys, leading to a complete authorization bypass.
**Learning:** Parameter presence checks are insufficient for authentication; custom auth helpers must always follow up with cryptographic or stored secret verification to establish authorization and prevent bypasses.
**Prevention:** Always use established verification functions like `verifyTenantKeyLocal` in any custom `auth()` helper or route validation logic.
