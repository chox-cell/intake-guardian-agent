## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2025-06-04 - Path Traversal Vulnerability in Pack Download
**Vulnerability:** The `/api/pack/:packId/download.zip` endpoint used the user-supplied `packId` directly in a file system path without validation, leading to a path traversal vulnerability.
**Learning:** Always validate user-supplied input used in file system operations. Relying on the framework's routing or the file extension does not adequately prevent directory traversal if the parameter itself contains traversal sequences (e.g., `../`).
**Prevention:** Ensure any user-supplied identifiers used to construct file paths are strictly validated against an allowed character set (e.g., `^[a-zA-Z0-9_-]+$`).
