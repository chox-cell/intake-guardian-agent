## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2024-05-18 - Prevent Directory Traversal in Pack Download Route
**Vulnerability:** Unsanitized `packId` parameter used directly in a file path allows directory traversal.
**Learning:** User-supplied parameters concatenated into file paths without validation risk exposing unintended files outside the intended directory.
**Prevention:** Validate all input parameters that are part of a file path against a strict, safe regex like `^[a-zA-Z0-9_-]+$`.
