## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2024-06-17 - Path Traversal in Pack Download
**Vulnerability:** User-supplied `packId` in `/api/pack/:packId/download.zip` was used directly in `path.join` without validation, allowing potential path traversal.
**Learning:** Express route parameters decode URL-encoded values (like `%2E%2E%2F` to `../`), meaning simple path routing doesn't inherently prevent traversal if the decoded parameter is passed to file system APIs.
**Prevention:** Always strictly validate user-supplied identifiers used in file paths against an allowed character set (e.g., `^[a-zA-Z0-9_-]+$`) before constructing file paths.
