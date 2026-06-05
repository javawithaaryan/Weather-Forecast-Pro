## 2026-06-04 - [CRITICAL] Remove hardcoded OpenWeatherMap API key
**Vulnerability:** A hardcoded API key for OpenWeatherMap was present in `src/services/weatherService.ts` as a fallback for the `VITE_OPENWEATHER_API_KEY` environment variable.
**Learning:** Hardcoding secrets, even as fallbacks, exposes them in the version control system, allowing unauthorized access to paid or rate-limited services and potentially leading to data breaches or financial loss.
**Prevention:** Always use environment variables for secrets and never provide hardcoded fallbacks in the source code. Implement validation to ensure required environment variables are present and provide clear error messages if they are missing.
