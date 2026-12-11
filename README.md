# LEV Performance Core 2.2.2

Minecraft 1.20.1 / Forge 47.4.10 / Java 17 client-side performance HUD and LEX AI world awareness.

## LPC 2.2.2 changes

- LEX AI chat supports mouse-wheel scrolling and a draggable scrollbar, with clipped conversation rendering and auto-scroll to new replies.
- LPC Settings includes a Simulation Distance control. Default: 6 chunks; alternate: 8 chunks. EFPS/Ultra Low respects this configured value rather than forcing 2.
- LEX defaults use low-cost compatible text-chat models:
  - Groq: `openai/gpt-oss-20b`
  - OpenAI: `gpt-6-luna`
  - Gemini: `gemini-2.5-flash-lite`
  - OpenRouter: `openrouter/free`

Model prices, free-tier availability, and provider limits may change. Custom model IDs are preserved. Known 2.2.1 defaults migrate to the new defaults.

## LEX world awareness

LEX receives the player's coordinates, dimension, and biome. Ore and structure scans are limited to chunks already loaded by the client; LEX does not load unexplored chunks or invent unseen coordinates. Local item grants remain limited by LPC's rules and single-player authority.

Never share your API key or `config/levperformancecore/lexai.json`.

## Build

GitHub Actions builds with Java 17 and Gradle 8.1.1 for Minecraft 1.20.1 / Forge 47.4.10. Download the JAR artifact from the successful 2.2.2 workflow run. A successful build is not a substitute for an in-game test.

Close Minecraft, back up or remove older LPC JARs, then place only `LEVPerformanceCore-2.2.2.jar` in the Forge 1.20.1 `mods` folder. Do not load multiple LPC versions together.
