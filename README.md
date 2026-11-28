# HackClient (Fabric 1.21.4)

Features (Tasten aenderbar unter Optionen > Steuerung > HackClient):
- Rechts-Shift: Menue zum An/Aus-Schalten
- G Fly (Leertaste hoch, Shift runter)
- H Speed
- J NoFall
- B Fullbright
- V AutoSprint

Nur fuer die eigene Singleplayer-Welt gedacht. Auf Multiplayer-Servern kann es zu Kicks/Bans fuehren.

## Jar bauen
1. JDK 21 installieren (z.B. Temurin 21).
2. Ordner in IntelliJ IDEA Community oeffnen (File > Open > Ordner "HackClient").
   IntelliJ laedt Gradle 8.12 und alles Noetige automatisch (dauert beim ersten Mal einige Minuten).
   Falls Gradle-Fehler: Settings > Build Tools > Gradle > "Gradle JVM" = JDK 21.
3. Rechts im Gradle-Tab: Tasks > build > build (Doppelklick).
4. Fertige Datei: build/libs/hackclient-1.0.0.jar
5. Diese Jar in den mods-Ordner legen, zusammen mit Fabric Loader 0.16.x und Fabric API 0.119.2+1.21.4.

Alternativ mit installiertem Gradle 8.12 im Ordner: `gradle build`
