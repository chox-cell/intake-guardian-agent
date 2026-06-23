## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2025-01-20 - Timing Safe Equality Key Length Leak
**Vulnerability:** The application used `crypto.timingSafeEqual()` for string comparisons but checked string lengths first. This early return leaked the length of the expected authentication key via timing differences.
**Learning:** Checking string length before using `timingSafeEqual` defeats the purpose of constant-time comparison when the secret key length is unknown to the attacker.
**Prevention:** Always hash both strings (e.g., using SHA-256) before passing them to `timingSafeEqual()` to ensure a consistent length and avoid leaking the expected key length.
