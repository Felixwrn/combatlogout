CombatLogout compatibility release for Minecraft 26.4 and Java 25. The existing project version remains `1.0-SNAPSHOT`; the plugin descriptor reports `1.0`.

Built against Paper API 26.4.build.71-alpha. Download `combatlogout-1.0-SNAPSHOT.jar` and place it in the Paper 26.4 server's `plugins` folder. The server requires Java 25. `SHA256SUMS` contains the checksum of this exact release build.

Servers older than 26.4, such as 26.3, refuse to load this build; keep using the `mc26.3` release there.

The release workflow performs a clean Gradle build before uploading the JAR. This repository has no automated test sources; live server and multiplayer gameplay were not tested.
