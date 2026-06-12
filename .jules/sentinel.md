## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2025-01-22 - Path Traversal in File Download
**Vulnerability:** The `/api/pack/:packId/download.zip` endpoint accepted unsanitized `packId` parameters directly into `path.join`, enabling directory traversal attacks.
**Learning:** URL parameter matching in frameworks like Express does not inherently prevent path traversal payloads if the parameter is later used in file system operations.
**Prevention:** Always validate user-supplied file identifiers against a strict allowlist character set (e.g., `^[a-zA-Z0-9_-]+$`) before using them to construct file paths.
