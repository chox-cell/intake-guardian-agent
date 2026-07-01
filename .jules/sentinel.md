## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2023-10-24 - Hardcoded Secret Fallback Prevention
**Vulnerability:** A hardcoded fallback value (`dev_admin_key_123`) was used for `ADMIN_KEY` when the environment variable was missing.
**Learning:** Providing hardcoded defaults for sensitive credentials acts as a backdoor, allowing unauthorized administrative access if the environment is ever misconfigured or the variable is omitted.
**Prevention:** Always default sensitive environment variables to an empty string and explicitly deny access if the credential is not configured.
