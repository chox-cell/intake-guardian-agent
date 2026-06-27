## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2025-01-20 - Constant-Time Comparison Length Leakage
**Vulnerability:** String comparison functions returning early on length mismatch leaked the expected string's length, potentially aiding timing attacks.
**Learning:** crypto.timingSafeEqual requires buffers of the exact same length. Comparing lengths beforehand leaks information about the secret. Hashing the strings before comparison makes the lengths identical and safe to compare without length leakage.
**Prevention:** Always hash both strings (e.g., using SHA-256) before passing them to crypto.timingSafeEqual.
