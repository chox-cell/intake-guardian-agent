## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2025-02-14 - Path Traversal Prevention
**Vulnerability:** User-supplied identifiers like `packId` and `tenantId` were used directly in file system paths without validation, allowing directory traversal vulnerabilities.
**Learning:** File paths constructed with user input must be strictly validated to prevent attackers from accessing arbitrary files outside the intended directories.
**Prevention:** Always validate user-supplied identifiers used in file paths against a strict regex (e.g., `^[a-zA-Z0-9_-]+$`).
