## 2025-05-15 - Hardcoded OpenWeatherMap API Key
**Vulnerability:** A plaintext OpenWeatherMap API key was hardcoded as a fallback for the `VITE_OPENWEATHER_API_KEY` environment variable in `src/services/weatherService.ts`.
**Learning:** Hardcoding secrets, even as "convenient" fallbacks, exposes them to anyone with access to the source code or build artifacts. This can lead to unauthorized API usage and potential cost/quota exhaustion.
**Prevention:** Always use environment variables for secrets and implement validation logic (like the `ensureApiKey` helper) to fail gracefully with descriptive error messages when they are missing.
