## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2025-01-21 - Missing Authentication Validation
**Vulnerability:** The `auth()` helper function in `src/api/decision.ts` only checked for the presence of `tenantId` and `k` parameters in the query string, but failed to actually verify the secret key against the tenant registry, causing an authentication bypass.
**Learning:** Parameter presence (checking if a value exists or is truthy) does not establish authorization. Missing actual secret verification allows any provided values to be accepted.
**Prevention:** Always follow parameter presence checks with active cryptographic verification against stored secrets (e.g., using `verifyTenantKeyLocal`) before granting access to protected routes.
