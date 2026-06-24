## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2025-06-24 - Cryptographic Timing Attack Prevention
**Vulnerability:** String comparison functions using `crypto.timingSafeEqual` leaked the expected string length by returning early when buffer lengths mismatched.
**Learning:** Avoiding length mismatch errors by early returning re-introduces timing side channels, defeating the purpose of `timingSafeEqual`. We established a reusable security pattern for this codebase where inputs must be hashed before comparison.
**Prevention:** Always hash both strings (e.g., using `crypto.createHash('sha256')`) to fixed-length buffers before comparing them with `crypto.timingSafeEqual`.
