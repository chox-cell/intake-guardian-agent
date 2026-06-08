## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2025-01-20 - Decision API Auth Bypass
**Vulnerability:** The `auth()` function in `src/api/decision.ts` only checked for the existence of `tenantId` and `k` queries, omitting actual key validation, causing an authentication bypass.
**Learning:** Always ensure parameter presence checks are followed by cryptographic or stored secret verification to establish authorization.
**Prevention:** When implementing bespoke `auth()` helpers locally in modules, rigorously review that the validation mechanism (e.g. `verifyTenantKeyLocal`) is actually called and enforced.
