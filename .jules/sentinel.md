## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2026-07-04 - Path Traversal Prevention in File Downloads
**Vulnerability:** The `/api/pack/:packId/download.zip` endpoint directly used the user-supplied `packId` parameter to construct a file path without sufficient validation, leading to a path traversal vulnerability. Express automatically decodes URL-encoded values, making simple validation insufficient.
**Learning:** Explicit regex validation against allowed character sets is required to prevent path traversal when passing route parameters to file system APIs.
**Prevention:** User-supplied identifiers used to construct file paths must be strictly validated against an allowed character set (e.g., `^[a-zA-Z0-9_-]+$`) before usage.
