## 2025-05-22 - Remove hardcoded OpenWeather API key
**Vulnerability:** A hardcoded OpenWeather API key was present in `src/services/weatherService.ts` as a fallback for the environment variable.
**Learning:** Hardcoded secrets in client-side code are easily discoverable and can lead to quota exhaustion or unauthorized billing. Fallbacks for environment variables should never include real secrets.
**Prevention:** Use CI/CD secrets and proper environment variable management. Add linting rules or pre-commit hooks to scan for secrets.
