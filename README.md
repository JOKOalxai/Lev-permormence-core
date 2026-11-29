# LEV Performance Core 2.2.1

Minecraft 1.20.1 / Forge 47.4.10 / Java 17 client-side performance HUD and LEX AI world awareness.

## LEX AI model defaults

- Groq: `openai/gpt-oss-120b`
- OpenAI: `gpt-6.2-astra`
- Gemini: `gemini-4-neon`
- OpenRouter: `google/gemini-4-neon`

The Model ID remains editable in LPC Settings > API KEY. On first launch, known 2.1.0 default IDs are migrated to the current defaults automatically; custom model IDs are preserved. LEX now shows clearer messages for unavailable model IDs, invalid API keys, rate limits/quota, and malformed provider responses.

Provider access and billing vary by account. Check availability and usage limits before sending requests. Never share your API key or `config/levperformancecore/lexai.json`.

## LEX world awareness

LEX receives the player's coordinates, dimension, and biome. Ore and structure scans are limited to chunks already loaded by the client; LEX does not load unexplored chunks or invent unseen coordinates. Local item grants remain limited by LPC's rules and single-player authority.

## Build

GitHub Actions builds with Java 17 and Gradle 8.1.1 for Minecraft 1.20.1 / Forge 47.4.10. Download the JAR artifact from the latest successful workflow run. A successful build is not a substitute for an in-game test.

Close Minecraft, back up or remove older LPC JARs, then place only `LEVPerformanceCore-2.2.1.jar` in the Forge 1.20.1 `mods` folder. Do not load multiple LPC versions together.
