## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2026-06-29 - Missing Cryptographic Verification in API Route
**Vulnerability:** The `auth` helper function in `src/api/decision.ts` only checked for the presence of `tenantId` and `k` query parameters but never actually validated them against stored credentials using `verifyTenantKeyLocal`. This allowed complete authorization bypass.
**Learning:** Parameter presence checks can be mistakenly assumed to provide security if the actual validation function is forgotten. This is a common pattern when refactoring or creating new route-specific auth helpers.
**Prevention:** When implementing custom `auth()` helpers or route validation, ensure parameter presence checks are followed by actual cryptographic or stored secret verification (e.g., calling validation functions like `verifyTenantKeyLocal`) to establish authorization and prevent bypass.
