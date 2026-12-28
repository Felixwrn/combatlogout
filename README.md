# CombatLogout

Minecraft **26.4** Plugin für Paper mit **Java 25**. Die Paper-API ist auf `26.4.build.71-alpha` festgelegt.

## Bauen

```sh
bash ./gradlew --no-daemon build
```

Die Plugin-JAR liegt in `build/libs/`. Kopiere sie in den `plugins/`-Ordner eines Paper-26.4-Servers und starte den Server mit Java 25.

Für einen lokalen Entwicklungsserver ist `bash ./gradlew runServer` auf Minecraft 26.4 konfiguriert. Der Server erstellt seine Dateien im ignorierten Verzeichnis `run/`; beachte dabei die Minecraft-Server-EULA.
