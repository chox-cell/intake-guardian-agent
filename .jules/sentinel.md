## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2025-01-20 - Timing Attack via Length Mismatch
**Vulnerability:** String comparison functions used early length checks before calling `crypto.timingSafeEqual`, which leaked the expected key lengths and could be used to optimize brute-force attacks.
**Learning:** Even when using `crypto.timingSafeEqual`, comparing buffers of different lengths or checking lengths explicitly before comparison negates the constant-time guarantee by leaking the target length.
**Prevention:** Always hash strings (e.g., with SHA-256) to ensure a fixed length before calling `crypto.timingSafeEqual` to avoid length-mismatch leaks.
