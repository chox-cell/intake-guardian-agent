## 2025-01-20 - CSV Formula Injection Prevention
**Vulnerability:** Multiple CSV export utilities (`toCSV`, `csvEscape`, `toCsvCell`, etc.) across UI and library files lacked escaping for characters that could trigger formula execution in spreadsheet applications (CSV Injection).
**Learning:** Formula injection is a recurring pattern in projects that export tabular data. We established a reusable security pattern for this codebase where all CSV export logic must defensively escape fields starting with `=`, `+`, `-`, or `@`.
**Prevention:** Always prepend a single quote (`'`) to string values beginning with `=`, `+`, `-`, or `@` during CSV serialization.

## 2025-02-12 - Auth Bypass via Undefined Evaluation
**Vulnerability:** The `isAdminOk` function in `src/ui/start_route.ts` checked `req.query.adminKey === process.env.ADMIN_KEY`. If `process.env.ADMIN_KEY` was missing and the `adminKey` query parameter was omitted, the expression evaluated to `undefined === undefined` which is `true`, allowing complete authentication bypass.
**Learning:** In JavaScript, accessing missing object properties or environment variables yields `undefined`. Comparing two missing values with strict equality evaluates to true.
**Prevention:** Always verify that sensitive configuration values exist and are non-empty before using them in authorization comparisons, and use secure hashed timing-safe equality checks.
