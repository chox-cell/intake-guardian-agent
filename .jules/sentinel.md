## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2025-02-24 - Prevent Timing Attacks via Hash Comparison
**Vulnerability:** Using early length checks before `crypto.timingSafeEqual` leaks the length of the expected string.
**Learning:** Checking string lengths prior to a `timingSafeEqual` comparison introduces a subtle timing leak that attackers could exploit to infer the length of secret keys or hashes.
**Prevention:** Hash both strings (e.g., using SHA-256) before passing them to `timingSafeEqual`. This normalizes their lengths and ensures a constant-time comparison without leaking the original lengths.
