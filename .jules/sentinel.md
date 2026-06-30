## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2025-10-24 - Hardcoded Secrets & Timing Attacks in Auth
**Vulnerability:** A hardcoded fallback `dev_admin_key_123` was used for `ADMIN_KEY`, and string equality (`===`) was used for sensitive token comparisons.
**Learning:** Hardcoded fallback secrets defeat the purpose of environment variables and create a backdoor. Furthermore, direct string comparisons on secrets are vulnerable to timing attacks.
**Prevention:** Ensure sensitive keys have no fallback in code, and always compare secrets using `crypto.timingSafeEqual` on their SHA-256 hashes.
