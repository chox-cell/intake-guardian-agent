## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2025-01-20 - Timing Attack Prevention in Admin Key Verification
**Vulnerability:** The `adminKeyOk` function used strict equality (`===`) to compare the `ADMIN_KEY` environment variable against user input, making the endpoint vulnerable to timing attacks.
**Learning:** Using `crypto.timingSafeEqual` directly on strings of varying lengths throws an error, potentially leaking the expected key length. We must hash both strings (e.g., with SHA-256) to ensure they are the same length before performing the constant-time comparison.
**Prevention:** Always use `crypto.timingSafeEqual` on hashed representations of strings when comparing secrets or authentication tokens.
