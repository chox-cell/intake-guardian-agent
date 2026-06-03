## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2025-01-20 - Authorization Bypass in API Auth Helper
**Vulnerability:** The `auth` helper in `src/api/decision.ts` extracted `tenantId` and `k` parameters but failed to validate them using `verifyTenantKeyLocal`, allowing unauthorized access to decision and pack endpoints.
**Learning:** Importing a security function (`verifyTenantKeyLocal`) without actually invoking it is a critical oversight. Missing the actual validation check meant the endpoint was virtually unauthenticated despite checking for the presence of the parameters.
**Prevention:** Always ensure that imported security validation functions are invoked and their return values are explicitly checked to authorize the request.
