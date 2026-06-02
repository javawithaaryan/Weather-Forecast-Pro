## 2025-05-14 - [CRITICAL] Hardcoded OpenWeatherMap API Key

**Vulnerability:** A hardcoded OpenWeatherMap API key (`78c23b8cf7cbbb4ee3f94a28a23e7fd1`) was found in `src/services/weatherService.ts` as a fallback for the `VITE_OPENWEATHER_API_KEY` environment variable.

**Learning:** Hardcoding API keys, even as fallbacks, exposes sensitive credentials to anyone with access to the source code, increasing the risk of unauthorized usage and quota exhaustion. This pattern was likely used for development convenience but should have been replaced with proper environment variable checks.

**Prevention:** Always use environment variables for sensitive secrets and ensure that the application fails gracefully or provides clear instructions when those variables are missing, instead of falling back to hardcoded defaults.
