## 2026-06-04 - Hardcoded API Key in weatherService.ts
**Vulnerability:** A hardcoded OpenWeatherMap API key was found as a fallback in `src/services/weatherService.ts`.
**Learning:** Hardcoded secrets, even as fallbacks, pose a significant security risk as they are easily discoverable in the source code or compiled bundles.
**Prevention:** Always use environment variables for secrets and implement validation to ensure they are present before proceeding with sensitive operations.
