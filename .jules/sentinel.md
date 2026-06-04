## 2026-06-04 - Hardcoded OpenWeatherMap API Key Removal
**Vulnerability:** A valid OpenWeatherMap API key was hardcoded as a fallback in `src/services/weatherService.ts`.
**Learning:** Developers often include fallback keys during local development or to ensure the app "works" out of the box, but this leaks credentials in the source code.
**Prevention:** Always use environment variables for secrets and implement mandatory validation checks (e.g., `ensureApiKey()`) to throw clear errors when configuration is missing instead of falling back to hardcoded secrets.
