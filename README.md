# LEV Performance Core 2.2.3

Minecraft 1.20.1 / Forge 47.4.10 / Java 17.

## 2.2.3 changes

- LEX AI output limit increased from 650 to 4096 tokens for longer replies.
- Gemini multi-part text and OpenAI-compatible text-part responses are combined instead of reading only the first part.
- LEX conversations are saved locally in `config/levperformancecore/lex-conversations.json`, separately from API keys.
- Added a conversation manager with up to 10 saved conversations, New Chat, open/restore, and Delete controls. The complete transcript is retained when the chat screen is closed; only the latest 14 messages are sent as model context to keep requests bounded.
- Added ten extra client controls: FPS limit, VSync, clouds, smooth lighting, entity shadows, view bobbing, auto jump, mipmap level, particle quality, and fullscreen.
- Existing 2.2.2 settings and world-awareness behavior are retained.

## Privacy and storage

Conversation transcripts are stored locally in `config/levperformancecore/lex-conversations.json`. Provider API keys remain in `config/levperformancecore/lexai.json`. Neither file is included in the mod JAR. Do not share either file.

## Build

Build with GitHub Actions, Java 17, and Gradle 8.1.1. Download the `LEVPerformanceCore-Forge-1.20.1-2.2.3` artifact from the successful workflow run. A successful build is not a substitute for an in-game test.
