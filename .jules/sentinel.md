## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2025-01-20 - Fix plaintext authentication token storage
**Vulnerability:** Authentication tokens were stored in plain text in tokens.json.
**Learning:** Storing plain text tokens can lead to authorization bypass and lateral movement if the filesystem is compromised or arbitrarily read.
**Prevention:** Always securely hash authentication tokens using SHA-256 (or stronger algorithms) before persisting them to disk or database. Provide fallback for legacy tokens during migration.
