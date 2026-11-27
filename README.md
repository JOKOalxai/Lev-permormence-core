# LEV Performance Core

Minecraft 1.20.1 / Forge 47.4.10 / Java 17 client-side performance HUD and adaptive video settings.

The complete source project is stored in four text-safe Base64 chunks:
- `LEVPerformanceCore-Source.tar.gz.b64.aa`
- `LEVPerformanceCore-Source.tar.gz.b64.ab`
- `LEVPerformanceCore-Source.tar.gz.b64.ac`
- `LEVPerformanceCore-Source.tar.gz.b64.ad`

GitHub Actions reassembles and extracts the archive, builds with Java 17 and Gradle 8.1.1, then uploads the JAR as the `LEVPerformanceCore-Forge-1.20.1` artifact. No local Gradle setup is required on the Chromebook.

Open the Actions tab and select the latest **Build LEV Performance Core** run. Download the artifact only after the workflow succeeds. The first build and in-game test are required before treating the JAR as verified.
