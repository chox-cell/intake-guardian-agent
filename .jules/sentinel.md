## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2024-05-18 - Fix Authorization Bypass in decision.ts
**Vulnerability:** The `auth()` function in `src/api/decision.ts` only checked for the presence of the `tenantId` and `k` query parameters, but failed to actually verify the provided key cryptographically or against a stored secret.
**Learning:** Custom auth wrappers must not only extract parameters but must explicitly call the underlying verification logic (e.g., `verifyTenantKeyLocal`) to establish authorization. Checking for parameter presence is not authentication.
**Prevention:** Always ensure parameter extraction is paired with actual cryptographic/secret verification. Implement integration tests that specifically send invalid keys to verify that authorization is correctly enforced and returns 401 Unauthorized.
