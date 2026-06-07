## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2026-06-07 - [Timing Attack] Hashing Inputs Before `timingSafeEqual`
**Vulnerability:** Comparing strings of unequal lengths using `timingSafeEqual` directly (or returning early if lengths don't match) leaks the length of the expected key, making it vulnerable to length-deduction timing attacks.
**Learning:** Node.js `crypto.timingSafeEqual` throws an error or fails if lengths mismatch, and manual length checks before it create a measurable timing difference depending on string length.
**Prevention:** Both strings should be hashed (e.g., using SHA-256) to a fixed length before comparison using `crypto.timingSafeEqual`.
