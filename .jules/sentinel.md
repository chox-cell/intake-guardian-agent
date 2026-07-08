## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2026-01-15 - Auth Bypass due to Missing Environment Variable Validation
**Vulnerability:** Comparing `req.query.adminKey` with `process.env.ADMIN_KEY` directly without checking if they are truthy leads to an authentication bypass if the environment variable is undefined, as `undefined === undefined` evaluates to true.
**Learning:** In JavaScript, missing object properties and missing environment variables are both `undefined`. Strict equality comparisons for missing values yield true. Additionally, string comparisons of secrets are vulnerable to timing attacks.
**Prevention:** Always verify sensitive configuration values exist, are truthy, and of the correct type before performing authorization checks. Use `crypto.timingSafeEqual` with SHA-256 hashed strings for comparisons.
