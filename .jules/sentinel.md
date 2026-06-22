## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2025-01-20 - Path Traversal in Pack Download
**Vulnerability:** The `/api/pack/:packId/download.zip` endpoint allowed path traversal because the `packId` parameter from `req.params` was directly used in the file path without validation.
**Learning:** Express route parameters automatically decode URL-encoded values (like `%2E%2E%2F` to `../`). Unvalidated parameters passed directly to file system APIs can lead to directory traversal.
**Prevention:** User-supplied identifiers used to construct file paths must be strictly validated against an allowed character set (e.g., `^[a-zA-Z0-9_-]+$`) to prevent directory traversal vulnerabilities.
