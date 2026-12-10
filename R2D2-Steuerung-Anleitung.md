# R2-D2 Steuerung – Funktionsanleitung

**Aktuelle Version:** 15 · **Stand:** 10.12.2026  
**Roboter:** Sphero R2-D2 (Bluetooth-Name `D2-5BDC`)  
**Adresse:** `https://kaiserschnitte.github.io/R2D2-App-Robot-Sphero-/r2d2-steuerung.html`

Eine Web-Seite, mit der du den Sphero R2-D2 direkt vom iPhone aus steuerst, ohne Sphero-App und ohne Raspberry Pi. Die Seite verbindet sich per Bluetooth Low Energy direkt mit dem Roboter.

Die Oberfläche ist als futuristisches Raumschiff-Schaltpult gestaltet: Jeder Bereich ist ein verschraubtes Konsolen-Modul mit Kennung (z. B. „A-02 Antrieb“). Tasten haben eine Kontrollleuchte, die **bernsteinfarben leuchtet, wenn eine Funktion eingeschaltet ist**. Die Schriften werden aus dem Internet geladen; ohne Verbindung erscheint eine Ersatzschrift, alles funktioniert trotzdem.

---

## 1. Voraussetzungen

| Was | Details |
|---|---|
| Browser | **Bluefy** (App Store). Safari und Chrome auf dem iPhone können kein Web-Bluetooth. |
| Adresse | Die Seite muss über die GitHub-Pages-Adresse geöffnet werden. In claude.ai eingebettet blockiert Bluefy die Bluetooth-Verbindung. |
| Roboter | Geladen, vom Ladegerät genommen und wach (kurz schütteln). |
| Sphero-App | Muss **komplett beendet** sein (in der App-Übersicht wegwischen). R2-D2 nimmt nur eine Verbindung gleichzeitig an. |

---

## 2. Verbinden

1. Seite in Bluefy öffnen.
2. **„Mit R2-D2 verbinden“** antippen.
3. Im Auswahlfenster **D2-5BDC** wählen.
4. Oben rechts erscheint **„verbunden“** mit grünem Punkt. Alle Bereiche werden freigeschaltet.

**Verbindungsprotokoll:** Unter dem Knopf wird jeder Schritt mit Zeit angezeigt (→ gestartet, ✓ erfolgreich, ✗ Fehler). Bleibt es an einer Stelle hängen, zeigt die letzte Zeile, wo. Nach einer erfolgreichen Verbindung steht dort u. a. „✓ Sensoren starten“.

**Trennen:** Stoppt R2-D2 und beendet die Verbindung. Beim nächsten Verbinden erscheint wieder das Auswahlfenster.

---

## 3. Antrieb (A-02)

| Element | Funktion |
|---|---|
| **Radar-Joystick** | Den Knopf in der Mitte in eine Richtung ziehen: R2-D2 fährt dorthin. Je weiter vom Mittelpunkt, desto schneller. Loslassen stoppt ihn. Oben am Radar steht „Bug · vorne“. |
| **Max. Tempo** | Höchstgeschwindigkeit beim Joystick (30 bis 255). |
| **STOPP** (rot, mit Warnstreifen) | Hält sofort an und beendet auch das Erkunden. Der Knopf leuchtet kurz grün, darunter erscheint „✓ Gestoppt“. |
| **Vorne = jetzt** | Ausrichten: R2-D2 so hinstellen, dass er von dir wegschaut, dann tippen. Diese Richtung gilt ab dann als „vorne“. Er bewegt sich dabei nicht. Rückmeldung: „✓ Vorne gespeichert“. |

Hinweis: Fahren geht nur auf **3 Beinen**. Steht er auf 2 Beinen, stellt die Seite beim Fahren automatisch auf 3 Beine um.

---

## 4. Sensoren · Interaktiv (S-03)

R2-D2 hat **kein Mikrofon und keinen Annäherungssensor**. Er hat aber einen Beschleunigungssensor, ein Gyroskop, eine Lageerkennung und eine Kollisionserkennung. Diese nutzt die Seite.

### 4.1 Knöpfe und Regler

| Element | Funktion |
|---|---|
| **Auf Bewegung reagieren** | Schaltet die Reaktionen auf Anstupsen, Schütteln, Kippen und Drehen ein oder aus (blau umrandet = an). |
| **Bei Anstoßen ausweichen** | Schaltet das automatische Ausweichen bei Zusammenstößen ein oder aus. |
| **Erkunden starten / stoppen** | R2-D2 fährt selbstständig herum, biegt gelegentlich ab, plappert und weicht Hindernissen aus. Joystick oder STOPP beenden das Erkunden ebenfalls. |
| **Erkunden-Tempo** | Geschwindigkeit beim Erkunden (40 bis 160). |
| **Empfindlichkeit** | 1 = reagiert nur auf kräftige Bewegungen, 10 = reagiert schon auf ganz leichte Berührungen. Standard ist 7. Gilt auch für die Kollisionserkennung beim Fahren. |
| **Lageanzeige** (runde Anzeige wie im Cockpit) | Zeigt, wie R2-D2 gegenüber seiner Ruhelage gekippt ist: Der Horizont wandert bei Neigung nach vorn/hinten nach oben oder unten und dreht sich bei seitlichem Kippen. |
| **Balkenanzeigen** | Stoß/Beschleunigung, Drehung und Kippung als Balken von Grün (wenig) über Bernstein bis Rot (stark). |
| **Live-Anzeige** | **Kippung** relativ zur Ruhelage (vor/zur Seite), die gemessene **Ruhelage**, Richtung, Beschleunigung und Drehgeschwindigkeit in Echtzeit. |
| **Stoß-Richtung kalibrieren** | Bringt R2-D2 bei, wo bei ihm vorne und rechts ist (siehe 4.4). Leuchtet, solange die Kalibrierung läuft. Noch einmal tippen bricht ab. |
| **Kopf spiegeln** | Falls er nach der Kalibrierung genau zur falschen Seite schaut (links statt rechts): einmal antippen. Leuchtet, wenn gespiegelt. |
| **Ruhelage neu messen** | Misst neu, wie R2-D2 gerade „normal“ steht. Danach kurz still stehen lassen. Passiert auch automatisch beim Verbinden und beim Wechsel zwischen 2 und 3 Beinen. |

### 4.2 Was die Werte bedeuten

- **Ruhelage:** Auf 3 Beinen steht R2-D2 von Natur aus um etwa 22° nach hinten geneigt, auf 2 Beinen fast gerade (etwa −2°). Das ist richtig so. Deshalb misst die Seite die Kippung immer relativ zur Ruhelage. Im Stand zeigt die Kippung also etwa 0°.
- **Beschleunigung um 1,00 g im Stand ist korrekt:** Das ist die Erdanziehung. Reaktionen werden erst ausgelöst, wenn der Wert davon abweicht.

### 4.3 Reaktionen

| Auslöser | Reaktion |
|---|---|
| **Anstupsen** | **Dreht den Kopf in die Richtung, aus der der Stoß kam**, „Hey“-Sound, Logik-Display blinkt, Holo-Projektor leuchtet. Schaut gut 2 Sekunden hin und dreht den Kopf dann zurück. Die Live-Anzeige zeigt „Letzter Stoß: von rechts (+88°)“. |
| **Schütteln** | Schreit, blinkt rot, wackelt mit dem Kopf. |
| **Hochheben oder Kippen** (ab 21° Abweichung von der Ruhelage bei Empfindlichkeit 7, ab 15° bei 10) | Alarm-Sound, rotes Blinken, Holo-Projektor blitzt. |
| **Wieder gerade hinstellen** | Erleichtertes Piepen. |
| **Von Hand drehen** | Fröhliches Quietschen, LEDs laufen durch den Regenbogen. |
| **Zusammenstoß beim Fahren** | Stoppt, **schaut zum Hindernis**, „Aua“-Sound, rotes Licht, setzt zurück, dreht sich in eine neue Richtung und schaut wieder nach vorne. |

Gut zu wissen:

- Zwischen zwei Reaktionen liegen mindestens 1,8 Sekunden.
- Für „Schütteln“ reichen zwei kräftige Bewegungen innerhalb von 1,2 Sekunden.
- Während er fährt, watschelt, eine Show oder Animation abspielt oder den Kopf bewegt, sind die Bewegungsreaktionen pausiert. Sonst würde er auf seine eigenen Bewegungen reagieren.
- Wird er beim Fahren mit dem Joystick gestoppt, den **Joystick kurz loslassen**. Sonst würde er wieder in das Hindernis fahren.

### 4.4 Stoß-Richtung kalibrieren

Die Richtung eines Stoßes berechnet die Seite aus dem **Beschleunigungssensor**: R2-D2 wird vom Stoß weggeschoben, also kommt der Stoß von der Gegenseite der Bewegung. (Das Gyroskop misst nur Drehungen, nicht die Stoßrichtung.) Wie die Sensorachsen im Roboter liegen, ist nicht dokumentiert. Deshalb einmal kalibrieren:

1. R2-D2 auf 3 Beinen ruhig hinstellen, Kopf nach vorne.
2. **„Stoß-Richtung kalibrieren“** antippen.
3. Ihn einmal kurz **von vorne** anstupsen (gegen das Gesicht). Meldung: „✓ Vorne gemerkt“.
4. Ihn einmal kurz **von rechts** anstupsen, rechts aus seiner Sicht. Meldung: „✓ Kalibriert!“.
5. Zur Probe schaut er nach rechts. Schaut er nach links, **„Kopf spiegeln“** antippen.

Die Kalibrierung wird im Browser gespeichert und bleibt beim nächsten Öffnen erhalten.

---

## 5. Kuppel · Beine (K-04)

| Element | Funktion |
|---|---|
| **Kuppel-Regler** | Dreht den Kopf von −160° bis +180°. Der **Kuppel-Kompass** links daneben zeigt die eingestellte Richtung mit roter Nadel. |
| **Kuppel mittig** | Kopf zurück nach vorne (0°). |
| **2 Beine / 3 Beine** | Wechselt die Haltung. Zum Fahren werden 3 Beine gebraucht. |
| **Watscheln** | Lässt ihn auf der Stelle watscheln. Noch einmal tippen beendet es. |

---

## 6. Beleuchtung (L-05)

| Element | Funktion |
|---|---|
| **Farbleuchte Front-LED / Heck-LED** (runde Lampe) | Farbe wählen. Die LED geht dabei automatisch an. |
| **aus / an** | Schaltet die LED aus bzw. wieder in der gewählten Farbe ein. |
| **Aura** | Die LED wechselt fließend durch alle Farben. Sind beide auf Aura, leuchten Front und Heck in Gegenfarben. Noch einmal tippen oder eine Farbe wählen beendet die Aura. |
| **Aura-Tempo** | Geschwindigkeit des Farbwechsels. |
| **Holo-Projektor** | Helligkeit des weißen Holo-Lichts (0 bis 255). |
| **Logik-Display** | Helligkeit der Logik-Anzeigen (0 bis 255). |

Während Sounds, Animationen und Shows pausiert die Aura kurz und läuft danach weiter.

---

## 7. Ton (T-06)

- **Lautstärke** einstellen, dann einen der 29 Sounds antippen (Hey, Fröhlich, Lachen, Plappern, Traurig, Alarm, Schrei, Kurzschluss, Hyperantrieb u. a.).
- **Sound stoppen** bricht einen laufenden Sound ab.
- Die Sounds kommen direkt aus R2-D2. Der Stummschalter des iPhones spielt keine Rolle.

---

## 8. Shows (P-07)

Selbst programmierte Abläufe, die Kopf, Licht und Sound kombinieren:

| Show | Ablauf |
|---|---|
| **Hallo!** | Dreht den Kopf hin und her, blaues Licht, begrüßt dich. |
| **Umschauen** | Schaut sich neugierig um und plappert. |
| **Alarm!** | Rotes Blinklicht, Alarmton, hektisches Kopfschütteln. |
| **Disco** | Farbwechsel vorne und hinten, blitzender Holo-Projektor, Kopfschwenks. |
| **Lachen** | Kichert und wackelt, gelb-oranges Licht. |
| **Traurig** | Licht wird langsam dunkler, Kopf senkt sich, trauriges Piepen. |
| **Kurzschluss** | Wildes Flackern und Zucken, danach „Burnout“. |
| **Scanner** | Rotes Licht, langsamer Kopfschwenk mit pulsierendem Holo, am Ende grün. |
| **Holo-Botschaft** | Flackernder Holo-Projektor wie bei einer Nachricht. |
| **Hyperantrieb** | Licht fährt hoch, Kopf dreht sich schnell hin und her. |
| **Wache halten** | Läuft dauerhaft: schaut zufällig umher, gelegentlich Geräusche. |

**Show stoppen** (rot, mit Warnstreifen) bricht jederzeit ab. Danach werden Kopfposition und Lichter wieder so eingestellt, wie es in den Reglern steht.

---

## 9. Animationen (A-08)

30 fest eingebaute Animationen des Roboters mit Bewegung und Ton, z. B. Alarm, Wütend, Lachen, Ja, Nein, Scannen, Verbeugen, Glücklich, Traurig, Ängstlich, Juhu.

Kurz antippen, nicht gedrückt halten (sonst markiert iOS den Text).

---

## 10. Updates einspielen

1. Neue Datei `r2d2-steuerung.html` aus dem Chat in der Dateien-App sichern.
2. In Safari auf GitHub: Repository öffnen, **Add file → Upload files**, Datei wählen, **Commit changes**. Gleicher Name überschreibt die alte Version.
3. 1 bis 2 Minuten warten.
4. In Bluefy öffnen und die Zahl hinter `?v=` erhöhen, damit sicher die neue Version geladen wird, z. B. `…/r2d2-steuerung.html?v=16`.

---

## 11. Fehlerbehebung

| Problem | Lösung |
|---|---|
| Protokoll bleibt bei „→ Gerät auswählen“ stehen | Seite läuft in claude.ai. Die GitHub-Pages-Adresse verwenden. |
| D2-5BDC erscheint nicht im Auswahlfenster | Sphero-App komplett beenden, R2-D2 vom Ladegerät nehmen und schütteln. |
| Knöpfe reagieren nicht | Ist oben „verbunden“ zu sehen? Sonst neu verbinden. Bei roter Meldung „Senden fehlgeschlagen“ einmal trennen und neu verbinden. |
| Neue Funktionen fehlen | Alte Version im Zwischenspeicher: `?v=` erhöhen und neu laden. |
| Reagiert zu oft oder zu selten auf Bewegung | Regler **Empfindlichkeit** anpassen. |
| Kopf schaut in die falsche Richtung | „Stoß-Richtung kalibrieren“ durchführen (Abschnitt 4.4). Ist er danach seitenverkehrt: „Kopf spiegeln“. |
| Ruhelage bleibt bei „wird gemessen …“ | R2-D2 ein paar Sekunden ganz ruhig stehen lassen, nicht berühren. |
| Live-Anzeige bleibt bei „Sensoren: –“ | Sensordaten kommen nicht an. Trennen, neu verbinden und im Protokoll nach „Sensoren starten“ schauen. |

---

## 12. Versionshistorie

| Version | Datum | Änderungen |
|---|---|---|
| **15** | 10.12.2026 | **Kopf schaut zum Stoß**: Beim Anstupsen dreht R2-D2 den Kopf in die berechnete Richtung, aus der der Stoß kam; auch bei Zusammenstößen schaut er zum Hindernis. Kalibrierung „Stoß-Richtung kalibrieren“ (vorne + rechts) und „Kopf spiegeln“, gespeichert im Browser. Sensoren werden schneller abgefragt (alle 80 statt 150 ms), Stoßerkennung nutzt den 3D-Stoßvektor statt nur der Gesamtbeschleunigung. Live-Anzeige zeigt den letzten Stoß. |
| 14 | 10.12.2026 | **Neues Design im Stil eines futuristischen Raumschiff-Schaltpults**: Konsolen-Module mit Kennungen und Warnstreifen, Tasten mit Kontrollleuchten, Fader-Schieberegler, Radar-Joystick mit umlaufendem Scan, Cockpit-Lageanzeige, Balkenanzeigen für Stoß/Drehung/Kippung, Kuppel-Kompass, runde Farbleuchten, Sternenhimmel-Hintergrund. Alle Funktionen unverändert. |
| 13 | 10.12.2026 | **Kippen wird relativ zur Ruhelage gemessen**: Die schräge Haltung auf 3 Beinen (ca. 22°) löst keinen Fehlalarm mehr aus. Ruhelage wird automatisch beim Verbinden und Beinwechsel gemessen, zusätzlich Knopf „Ruhelage neu messen“. Live-Anzeige zeigt Kippung und Ruhelage. |
| 12 | 10.12.2026 | **Empfindlichkeit erhöht**: Anstupsen, Schütteln, Kippen/Hochheben und Drehen werden viel früher erkannt; Kollisionserkennung beim Fahren hängt jetzt ebenfalls vom Empfindlichkeitsregler ab; Standardwert 7 statt 5; kürzere Pause zwischen Reaktionen. |
| 11 | 10.12.2026 | Neuer Bereich **Interaktiv (Sensoren)**: Reaktionen auf Anstupsen, Schütteln, Hochheben/Kippen und Drehen; Ausweichen bei Zusammenstößen; Modus **Erkunden**; Regler für Empfindlichkeit und Erkunden-Tempo; Live-Anzeige der Sensordaten. |
| 10 | 10.12.2026 | Rückmeldung für **STOPP** und **Vorne = jetzt**: Knopf leuchtet grün, Bestätigungstext darunter. |
| 7 / 8 | 10.12.2026 | Verworfen. |
| **6** | 10.12.2026 | Animationsbefehl korrigiert. Gültige Basis für alle weiteren Versionen. |
| 5 | 10.12.2026 | Befehls-Warteschlange mit Zeitgrenze (hängende Befehle blockieren nicht mehr), Aura langsamer getaktet und pausiert bei Sounds und Animationen. |
| 4 | 10.12.2026 | **Aura-Licht** für Front- und Heck-LED mit Tempo-Regler. |
| 3 | 08.12.2026 | Licht-Knopf schaltet die LEDs jetzt **aus und wieder an**. |
| 2 | 08.12.2026 | Bereich **Shows** mit 11 kombinierten Abläufen und „Show stoppen“. |
| 1 | 08.12.2026 | Erste Version: Web-Bluetooth-Verbindung über Bluefy mit Verbindungsprotokoll, Joystick, Tempo, Kuppel, Beine, Watscheln, LED-Farben, Holo-Projektor, Logik-Display, 29 Sounds mit Lautstärke, 30 Animationen. |
