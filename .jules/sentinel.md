## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2025-01-20 - Auth Bypass Fix
**Vulnerability:** Authorization bypass in `src/api/decision.ts` allowed the API to be invoked without checking the provided key's validity.
**Learning:** Checking for presence of keys without verifying them via a validation function (e.g. `verifyTenantKeyLocal`) creates an auth bypass vulnerability.
**Prevention:** Parameter presence checks must be followed by actual cryptographic or stored secret verification to establish authorization and prevent bypass.
