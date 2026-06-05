## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2024-05-24 - Path Traversal Prevention
**Vulnerability:** The `/api/pack/:packId/download.zip` endpoint used the user-supplied `packId` directly in `path.join` without validation, allowing directory traversal.
**Learning:** Any user-supplied identifier used in file system paths must be strictly validated against an allowed character set to prevent attackers from breaking out of intended directories.
**Prevention:** Always validate user-supplied identifiers used in file paths against a strict regex (e.g., `^[a-zA-Z0-9_-]+$`) before usage.
