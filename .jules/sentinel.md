## 2026-06-03 - Hardcoded OpenWeather API Key
**Vulnerability:** A hardcoded OpenWeather API key was present in `src/services/weatherService.ts` as a fallback value for the `VITE_OPENWEATHER_API_KEY` environment variable.
**Learning:** Hardcoded secrets in client-side code are easily discoverable and can be abused. Providing "convenience" fallbacks for environment variables often leads to the accidental leakage of sensitive keys into the source control and eventually the client bundle.
**Prevention:** Strictly avoid hardcoded secrets. Use environment variables and implement runtime validation (like an `ensureApiKey` helper) to ensure they are properly configured. If a key is missing, the application should fail securely and inform the developer/user without exposing sensitive data.
