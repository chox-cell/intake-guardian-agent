## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2025-01-20 - Remove Hardcoded Admin Key Fallback & Fix Timing Attack
**Vulnerability:** The `ADMIN_KEY` in `src/server.ts` had a hardcoded fallback (`dev_admin_key_123`), providing backdoor access if the environment was misconfigured. Additionally, the admin key check used direct string comparison (`key !== ADMIN_KEY`), which is vulnerable to timing attacks.
**Learning:** Hardcoding fallback values for sensitive secrets creates dangerous backdoors. Direct string comparisons leak secret length and content via early returns. When mitigating this, hashing both strings before `crypto.timingSafeEqual` prevents length-mismatch errors.
**Prevention:** Never hardcode fallback values for secrets (e.g., `process.env.KEY || 'fallback'`). Always use `crypto.timingSafeEqual` on hashed values (e.g. SHA-256) when comparing secrets like authentication keys to prevent timing attacks.
