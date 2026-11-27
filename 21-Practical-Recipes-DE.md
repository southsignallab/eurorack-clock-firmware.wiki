> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/21-practical-recipes.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/21-practical-recipes.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/21-practical-recipes.md @ sha256:b8c05a7421b93ff5 -->

# 21 Praktische Rezepte

### Acht exakte Kopien eines Mastertakts

1. Wählen Sie **One Clock**.
2. Stellen Sie `DIV/MULT = ×1` und `HUMANIZE = OFF` ein.
3. Wählen Sie die gemeinsame Gate-Länge.
4. Drücken Sie **START**.

### Ein herkömmlicher Taktbaum

1. Wechseln Sie zu **Independent**.
2. Laden Sie die Vorlage **CLOCK TREE**, oder stellen Sie die Kanalraten von Hand ein.
3. Verwenden Sie `RESET = GLOBAL` für Kanäle, die zur selben Eins zurückkehren müssen.

### Eine euklidische Percussion-Linie

1. Wählen Sie **Euclid**.
2. Stellen Sie `STEPS = 16` ein.
3. Wählen Sie **HITS**.
4. Platzieren Sie die Hits mit **ROTATE**.
5. Fügen Sie **PROB** (Wahrscheinlichkeit) nur hinzu, wenn kontrollierte Auslassungen gewünscht sind.

### Eine ausdrucksstarke Gate-Phrase mit 64 Schritten

1. Wählen Sie **Sequencer**; wählen Sie auf dessen Einstellungsseite das benötigte `PATTERN` P1–P8, und stellen Sie `LENGTH = 64` ein.
2. Öffnen Sie **EDITOR**.
3. Drehen Sie den Encoder durch das Pattern; der Ausschnitt von acht Schritten folgt automatisch.
4. Schalten Sie Gates durch Drücken des Encoders um. Verwenden Sie TAP TEMPO + Drücken des Encoders für Wahrscheinlichkeit, Gate/Tastverhältnis, Ratchet oder Tie (Haltebogen) auf besonderen Schritten.
5. Drücken Sie START, um vorzuhören, ohne den Bearbeitungscursor zu verlieren; das Dreieck ist der unabhängige Wiedergabekopf.
6. BACK kehrt zu den Sequencer-Einstellungen zurück.

### Einen Groove nach Gefühl aufnehmen — Schritt für Schritt

Verwenden Sie diesen kurzen Ablauf, wenn das musikalische Gefühl wichtiger ist, als Versätze von Hand einzuzeichnen. Das ausführliche Verhalten von Recorder und Editor beschreibt [Kapitel 13](13-Grooves-and-Custom-Groove-Record-DE).

1. Öffnen Sie `TIMING → GROOVE → RECORD`.
2. Drücken Sie den Encoder lange, und stellen Sie **LENGTH**, den Recorder-**COUNT IN** sowie `ONE SHOT` oder `ENDLESS` ein.
3. Drücken Sie **START**; die Aufnahme beginnt nach dem optionalen Recorder-Count-In.
4. Tippen Sie das Gefühl mit **TAP TEMPO** zum laufenden Wiedergabekopf ein.
5. Drücken Sie erneut START, um den Recorder zu stoppen und zurückzuspulen.
6. Öffnen Sie `EDITOR >` für die genaue Korrektur der Markierungen, und speichern Sie mit **SAVE** in einen benannten Custom-Groove-Speicherplatz.

Der Recorder-Count-In gilt nur für Groove Record und ist unabhängig vom globalen Pre-Count des Transports. Bei `ENDLESS` überschreiben spätere Durchläufe nur Schritte, die ein neues TAP erhalten.
