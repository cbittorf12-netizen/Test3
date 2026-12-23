# RS MET Arcade

Das Portal läuft direkt aus dem Stammverzeichnis von `main` unter `/rs-met/`. Es ist kein Build nötig. Zum lokalen Test im übergeordneten Ordner `python -m http.server 8000` ausführen und [das Portal](http://localhost:8000/rs-met/) öffnen.

**Neon Pong** gewinnt, wer zuerst sieben Punkte hat. Der Trefferpunkt am Schläger bestimmt den Rückprallwinkel. **Coin Rush Duell** endet bei 15 Punkten. Beide Hälften zeigen dieselbe Münze gespiegelt. Tippe sie an oder bewege deinen Ring zur Münze. Pro Münze vergibt der Host nur einen Punkt.

## Test-Checkliste

Bei beiden Spielen prüfen, vorzugsweise auf Desktop und iPad in Safari und Chrome.

- [ ] **Solo** – Leicht, Mittel und Schwer starten. Stufe im Kopfbereich prüfen. Per Touch, WASD, Pfeilen und Controller spielen. Mit P, Esc, Start oder Pause unterbrechen, fortsetzen, neu starten und das Spiel verlassen.
- [ ] **Lokal** – Links WASD und rechts Pfeiltasten gleichzeitig testen. Danach mit zwei Fingern auf getrennten Hälften und mit zwei Controllern spielen. Sieger prüfen und Revanche starten.
- [ ] **Online auf zwei Geräten** – Dasselbe Spiel wählen. Auf Gerät A ohne Code starten, auf B den angezeigten Code eingeben. Erst auf B „Bereit“ wählen. Bis A bestätigt, müssen Uhr und Spiel stehen bleiben.
- [ ] **Synchronisierung** – Beide sehen sich links. Spielstände müssen spiegelverkehrt übereinstimmen. Pause auf B auslösen, auf A fortsetzen. Sieg und Niederlage überprüfen. Nur eine Revanche bestätigen und warten. Erst die zweite Zustimmung darf Punkte und Uhr zurücksetzen.
- [ ] **Fehlerfall** – Verbindung trennen oder falschen Code eingeben. Neu verbinden oder gegen den Bot spielen. Nach dem Verlassen erneut einen Raum erstellen. Bei blockiertem PeerJS müssen Solo und Lokal weiter funktionieren.
- [ ] **Darstellung** – Gerät drehen, kleines Fenster testen, Menüs scrollen und das Spielfeld ohne Seitenscrollen bedienen. Auf der veröffentlichten Seite beide Vorschaubilder und alle drei Spiele öffnen.

Nur Online lädt PeerJS 1.5.4 von unpkg und verwendet den öffentlichen PeerJS-Dienst zur Vermittlung. Für WebRTC und Controller HTTPS oder localhost nutzen. Restriktive Netze können die Direktverbindung verhindern. Beim Neuverbinden beginnt eine neue Lobby. Wenn der Host einen neuen Code bekommt, tritt der Gast über das Portal erneut bei.
