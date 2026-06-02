## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2026-06-02 - Path Traversal Prevention in API Endpoints
**Vulnerability:** The `/api/pack/:packId/download.zip` endpoint in `src/api/decision.ts` constructs a file path using an unvalidated user input (`packId`). This could allow directory traversal attacks if `packId` contains sequence like `../`.
**Learning:** Always validate user-supplied identifiers used in file system paths against a strict allowed character set to prevent directory traversal.
**Prevention:** Enforce a strict regex match (e.g., `^[a-zA-Z0-9_-]+$`) on all path parameters used in file path construction.
