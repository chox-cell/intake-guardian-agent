## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2025-01-20 - Missing Cryptographic Verification in Custom Auth Helpers
**Vulnerability:** The `auth()` helper function in `src/api/decision.ts` checked for the presence of `tenantId` and `k` (tenant key) parameters but failed to call `verifyTenantKeyLocal()` to actually validate them, leading to a complete authentication bypass for decision API endpoints.
**Learning:** Custom authentication helpers must not stop at parameter presence checks. They must be explicitly chained with the actual stored secret validation logic.
**Prevention:** Always verify that cryptographic or stored secret validation (e.g., `verifyTenantKeyLocal()`) is invoked when building custom route validation middleware.
