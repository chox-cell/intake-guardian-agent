## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2026-06-15 - Insecure usage of timingSafeEqual leaking expected key length
**Vulnerability:** Returning early from string comparisons when lengths mismatch before using `crypto.timingSafeEqual` leaks the exact length of expected tokens or keys.
**Learning:** `crypto.timingSafeEqual` requires buffers of the exact same length, making early return on length mismatch tempting. However, this early return breaks the constant-time guarantee by revealing the exact required length to an attacker.
**Prevention:** Always hash strings using a constant-length cryptographic hash (like SHA-256) before passing them to `crypto.timingSafeEqual` when comparing strings of potentially unequal or secret lengths.
