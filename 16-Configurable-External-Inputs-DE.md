> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/16-configurable-external-inputs.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/16-configurable-external-inputs.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/16-configurable-external-inputs.md @ sha256:9c8c1a1b0e559960 -->

# 16 Konfigurierbare externe Eingänge

Öffnen Sie `SETTINGS → GENERAL SETTINGS → INPUTS`, um die beiden aufbereiteten Komparatoreingänge zuzuweisen. Auf der Platine tragen sie weiterhin die physischen bzw. Netzbezeichnungen **SYNC/PA8** und **RST/PA9**; die Firmware stellt sie als **INPUT 1** und **INPUT 2** dar, sodass jeder der beiden elektrischen Pfade jede unterstützte digitale Eingangsrolle übernehmen kann. Die Werkszuweisung ist `INPUT 1 = SYNC`, `INPUT 2 = RESET`.

Drei Einstellungen beantworten drei verschiedene Fragen und sollten nicht miteinander vermengt werden:

| Einstellung | Beantwortete Frage |
| --- | --- |
| **INPUT-Rolle** | Was bedeutet diese Buchse gerade — SYNC, RESET, RUN, START, STOP, RESTART, TAP oder OFF? |
| **SOURCE** | Wer bestimmt die musikalische Zeit — CLOCK selbst (`INT`), der zugewiesene SYNC-Eingang (`EXT`) oder die automatische Übergabe (`AUTO`)? |
| **LOSS** | Nachdem ein externer Takt eingerastet war: Was geschieht, wenn dieser Takt ausbleibt — `STOP`, `FREE` oder `INT`? |

Eine Buchse, der **SYNC** zugewiesen ist, erzwingt für sich allein noch keine externe Zeitführung. Die Rolle stellt diese Buchse als Takteingang bereit; `SOURCE` entscheidet, ob die Timing-Engine ihr folgt.

### Eingangsrollen

| Rolle | Verhalten |
| --- | --- |
| `OFF` | Der aufbereitete Eingang wird ignoriert. `OFF` darf beiden Eingängen zugewiesen werden. |
| `SYNC` | Die gewählten Flanken dienen zur externen Periodenmessung, zum Einrasten und zur Phasenausrichtung. |
| `RESET` | Löst einen globalen Phasen-Reset aus; `RST MODE` wählt die Semantik `TRIGGER` oder `GATE`. |
| `RUN` | Nach dem Scharfschalten gilt für den aufbereiteten Pegel `HIGH = PLAY`, `LOW = STOP`. Beim Zuweisen oder Wiederherstellen von RUN wird zunächst der aktuelle Pegel als Ausgangswert erfasst und auf eine spätere physische Änderung gewartet. Ein START/PAUSE oder STOP an der Frontplatte hat Vorrang, bis sich der RUN-Pegel das nächste Mal ändert. |
| `START` | Eine positive Flanke fordert PLAY an. |
| `STOP` | Eine positive Flanke fordert STOP an. |
| `RESTART` | Eine positive Flanke führt ein deterministisches STOP→PLAY ab Phase null aus. |
| `TAP` | Eine positive Flanke wird mit ihrem erfassten Eingangszeitstempel an die normale Tap-Tempo-Schätzung weitergegeben. |

`FILL` ist reserviert und noch nicht wählbar. Aktive Rollen außer `OFF` schließen sich zwischen den beiden Eingängen gegenseitig aus. Beim Wechsel einer Rolle werden die noch anstehenden Flanken der alten Bedeutung aus der Warteschlange geleert, bevor die neue Rolle aktiv wird; so kann ein elektrischer Übergang nicht nachträglich als ein anderer Befehl umgedeutet werden.

Kurze Trigger zählen. Ein Trigger, der bereits vorbei ist, wenn der Eingangsinterrupt läuft, löst START, STOP, RESTART, TAP und RESET (`TRIGGER`) trotzdem genau einmal aus; RUN und RESET (`GATE`) folgen nur dem Eingangspegel. Mehrere Trigger innerhalb einer Interrupt-Latenz zählen als einer; das kann nur geschehen, solange der Prozessor blockiert ist, zum Beispiel während bei angehaltenem Takt ein Preset in den Flash geschrieben wird. Ein START-Trigger während eines solchen Schreibvorgangs kommt verspätet an, höchstens um die Restdauer des Schreibvorgangs, geht aber nicht verloren.

<table>
<tr>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/settings-inputs.png" alt="Einstellungsseite INPUTS mit INPUT 1 auf SYNC und INPUT 2 auf RESET." width="220"><br><sub>Zuweisung der Eingangsrollen</sub></td>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/settings-input-config.png" alt="Seite CONFIG mit der Konfiguration von externem Timing und Reset." width="220"><br><sub>Gemeinsame Takt-/Reset-Konfiguration</sub></td>
</tr>
</table>

### SOURCE — wer bestimmt die musikalische Zeit?

| SOURCE | Verhalten |
| --- | --- |
| `INT` | CLOCK ist der Master. Das eingestellte interne Tempo (BPM) und die Taktart bestimmen die musikalische Zeit. |
| `EXT` | CLOCK folgt einem gültigen zugewiesenen SYNC-Eingang. Die erste akzeptierte gewählte Flanke startet die Erfassung; die zweite ergibt die erste messbare Periode und das Tempo (BPM) und stellt das Einrasten her. |
| `AUTO` | CLOCK läuft intern, bis eine gültige externe Periode erfasst ist, und übergibt dann die Zeitführung an das externe SYNC. Ein Ausfall wird über `LOSS` behandelt. |

Die Erfassung bei `AUTO` läuft bewusst in Stufen ab:

1. Ohne gültige externe Periode läuft CLOCK mit dem internen Tempo bzw. dem Ersatztempo (BPM).
2. Die erste akzeptierte gewählte SYNC-Flanke startet die Erfassung, kann aber noch kein Einrasten herstellen, weil es noch keine Periode gibt.
3. Die zweite gültige gewählte Flanke legt Periode und externes Tempo (BPM) fest, stellt das Einrasten her und setzt die externe Phase neu auf null. Ein Einrasten startet den Transport nur, solange der externe Autotransport scharfgeschaltet ist: nach dem Einschalten nur mit `AUTOSTART = ON`; während einer Sitzung nach einem START an der Frontplatte und erneut nach einem Stopp durch Synchronisationsverlust.
4. Bleiben die externen Flanken später für die Dauer des wirksamen Timeouts aus, geht das Einrasten verloren, und `LOSS` entscheidet, was danach geschieht.

Ein ausdrückliches STOP oder PAUSE durch Sie hat Vorrang; ein eingehender Takt kann eine manuelle Transportentscheidung nicht stillschweigend rückgängig machen.

### LOSS — nach Verlust des externen Einrastens

| LOSS | Verhalten |
| --- | --- |
| `STOP` | Hält den Transport an. Eine spätere gültige Neuerfassung darf nur dann neu starten, wenn der Stopp durch Synchronisationsverlust verursacht wurde; ein manuelles STOP bleibt maßgeblich. |
| `FREE` | Läuft mit dem zuletzt gemessenen externen Tempo weiter und behält diesen BPM-Wert nach dem Verlust des Einrastens als wirksames und angezeigtes Tempo. |
| `INT` | Läuft mit dem eingestellten internen Tempo bzw. dem Ersatztempo (BPM) weiter. |

#### Zustandsdiagramme: automatischer Start und Tempoführung

Ob ein externer Takt den Transport starten darf, ist ein eigener Zustand, getrennt vom Transport selbst. Ein eingehender Takt macht ein STOP oder PAUSE an der Frontplatte nie rückgängig:

```mermaid
stateDiagram-v2
    direction LR
    [*] --> NoAutoStart: power-up, AUTOSTART OFF (factory)
    [*] --> AutoStartArmed: power-up, AUTOSTART ON
    NoAutoStart --> AutoStartArmed: PLAY on the panel, START or RESTART input, RUN level goes HIGH
    AutoStartArmed --> NoAutoStart: STOP or PAUSE on the panel, STOP input, RUN level goes LOW
    NoAutoStart --> AutoStartArmed: AUTOSTART switched ON while stopped
    AutoStartArmed --> NoAutoStart: AUTOSTART switched OFF while stopped
    AutoStartArmed --> AutoStartArmed: SYNC lock acquired, transport starts (SOURCE EXT or AUTO)
    AutoStartArmed --> AutoStartArmed: lock lost with LOSS STOP, transport stops and restarts on the next lock
```

Ohne Autostart startet ein Einrasten den Transport nie, und ein Verlust des Einrastens hält ihn nie an. Bei einem zugewiesenen `RUN`-Eingang bleibt ein PLAY, PAUSE oder STOP an der Frontplatte wirksam, bis sich der RUN-Pegel das nächste Mal ändert.

Tempoführung mit `SOURCE = AUTO`:

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Internal
    Internal --> Acquiring: first selected SYNC edge
    Acquiring --> Locked: second valid edge sets period, BPM and phase zero
    Locked --> Internal: no edge within TIMEOUT, LOSS INT or STOP
    Locked --> Freewheel: no edge within TIMEOUT, LOSS FREE
    Freewheel --> Internal: tempo changed by hand (encoder, TAP or TEMPO)
    Freewheel --> Acquiring: selected SYNC edge
```

Im Zustand `Locked` ändern der Drehgeber (Encoder) und TAP in der Performance-Ansicht das Tempo nicht, und das Display zeigt **EXTERNAL CLOCK**. Mit `SOURCE = EXT` gelten dieselben Einrastzustände, aber Drehgeber und TAP ändern das Tempo nie, und mit `LOSS = FREE` bleibt das zuletzt gemessene Tempo bis zum nächsten Einrasten erhalten.

### PPQN, EDGE, FILTER, SMOOTHING, TIMEOUT und AUTOSTART

| Einstellung | Bedeutung |
| --- | --- |
| **PPQN** | `1 / 2 / 4 / 24` Pulse pro Viertelnote. Der Wert muss zur Quelle passen, weil die Umrechnung von Periode in BPM ihn verwendet. |
| **EDGE** | Steigend oder fallend. Nur der gewählte Übergang ist ein Timing-Puls; die Pulsbreite ist nicht die Taktperiode. |
| **FILTER** | `0…5000 µs` Mindestabstand zwischen Flanken, unterhalb dessen Flanken verworfen werden, in Schritten von 250 µs. Unplausibel kurze Abstände zwischen gewählten Flanken werden als Störimpulse verworfen und werden nicht zur nächsten Periodenreferenz. |
| **SMOOTHING** | `OFF = 100%` neueste Periode; `LOW = 75% new / 25% previous`; `MEDIUM = 50/50`; `FULL = 25% new / 75% previous`. Werkseinstellung ist `LOW`. |
| **TIMEOUT** | `200…5000 ms` eingestellte Untergrenze für den Verlust des Einrastens. Das wirksame Timeout ist nie kürzer als etwa zwei erwartete Pulsperioden, sodass ein gültiger langsamer Takt zwischen den Pulsen nicht in ein Timeout läuft. |
| **AUTOSTART** | `OFF / ON`, Werkseinstellung `OFF`. `OFF`: CLOCK startet nach dem Einschalten nie von selbst, auch dann nicht, wenn bereits ein externer Takt läuft. `ON`: Ein SYNC-Einrasten darf den Transport starten, auch das erste Einrasten nach dem Einschalten. Ein Umschalten im gestoppten Zustand gilt für das nächste Einrasten. |

`FILTER` und `SMOOTHING` lösen unterschiedliche Probleme. FILTER verwirft unplausibel kurze Flankenabstände, **bevor** sie zu einer neuen Periodenreferenz werden können. SMOOTHING bestimmt, wie schnell **gültige** Periodenänderungen das gemessene Tempo verändern. Ein großer FILTER-Wert kann legitime, sehr schnelle Taktflanken verwerfen; starkes SMOOTHING folgt echten Tempoänderungen bewusst langsamer.

### RESET — `TRIGGER` gegenüber `GATE`

| RST MODE | Verhalten |
| --- | --- |
| `TRIGGER` | Eine akzeptierte aktive (HIGH-)Flanke fordert einen globalen Phasen-Reset an. Ein dauerhaft auf HIGH gehaltener Eingang löst keinen wiederholten Reset aus, und RESET selbst schaltet den Transport weder auf PLAY noch auf PAUSE oder STOP. |
| `GATE` | Der aufbereitete Eingangspegel wird zu einem gehaltenen Reset-Zustand. HIGH setzt die Phase zurück und hält den musikalischen Fortschritt an; LOW gibt das Halten frei und verankert die Laufzeit beim Übergang neu. |

Der globale Reset berücksichtigt weiterhin die lokale `RESET`-Regel jedes Independent-Kanals: `GLOBAL`-Kanäle werden neu verankert; `FREE`-Kanäle behalten ihre lokale Zyklusbeziehung gemäß dem Reset-Vertrag der Kanäle bei. Transportrollen (`RUN / START / STOP / RESTART`) bleiben von der RESET-Rolle getrennt.

Beide physischen Komparatorpfade werden über GPIO-EXTI mit Mikrosekunden-Zeitstempeln von TIM5 erfasst und vom deterministischen Scheduler verarbeitet. Host-Tests decken diesen digitalen Vertrag aus Rollen und Zustandsmaschine ab; die tatsächlichen LM393-Schwellen, die Signallaufzeit, das Timing auf Buchsenebene und der Jitter der Ausgänge bleiben HIL-Nachweise.
