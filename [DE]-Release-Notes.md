# Versionsinformationen

## Version 1.64

Neue Funktionen:
- „Erfolge“ eingeführt (bisher 32)

Sonstiges:
- Verbesserungen im Build-Prozess (dank grimreaper)
- Aufräumarbeiten im Code
- SDK Target-Version 37

## Version 1.64

Neue Funktionen:
- Die Schaltfläche zum Kauf mehrerer Updates ist für alle Arten von Chips verfügbar (Issue #262)

Fehlerbehebungen:
- Die Bedingungen für Helden wurden korrigiert, sodass Sid Meier wieder verfügbar ist (behebt Issue #267)
- SHR und SHL hatten oberhalb einer bestimmten Chip-Stärke nur eine begrenzte Wirkung (behebt Issue #265)
- ACC-Chips werden nach Ablauf der Abklingzeit neu gezeichnet (behebt Issue #264)

Sonstiges:
- Die Positionen der Schaltflächen für Verkauf und Mehrfachkauf für Chip-Upgrades wurden getauscht (behebt Issue #263)
- Die Schaltfläche „Scroll-Lock“ wurde an den oberen Bildschirmrand verschoben
- Die 7-Segment-Anzeige hat ein leicht profiliertes Design bekommen und sieht dadurch etwas hübscher aus.

## Version 1.63

Neue Funktionen:
- Schaltflächen hinzugefügt, um mehrere SUB- oder SHR-Chips auf einmal zu kaufen
- Neuer LED-Block auf dem Begrüßungsschirm

Fehlerbehebungen:
- Bedingungen für Margaret Hamilton korrigiert
- Layout für den Dialog „Alle Helden zurücksetzen?“ korrigiert
- Einen weiteren kleinen Fehler in der Speicherbank-Ansicht behoben

Sonstiges:
- Neue Heldenfarbe für Sid Meier. Außerdem wurden einige der Bedingungen für die Helden geändert und an die Darstellung im Wiki angepasst.

## Version 1.62

Neue Funktionen:
- Neue Heldin für die ENDLESS-Reihe: Karen Spärck Jones. Diese Heldin erhöht die Anzahl der Angreifer, die denselben Pfad nutzen, und erleichtert so die Abwehr.

Fehlerbehebungen:
- Behebung eines Absturzes beim Spielstart auf Systemen mit Android-Versionen kleiner als 15 (behebt Issue #354).

Verschiedenes:
- Übersetzungen aktualisiert.

## Version 1.61

Neue Funktionen:
- Eine schwache Linie simuliert ein „eingebranntes“ Bild auf dem Terminal-Display.

Fehlerbehebungen:
- Layoutfehler behoben, Titelleiste entfernt
- In der Speicherbank-Ansicht konnte die oberste Zeile über den Rahmen hinausragen.
- Die Stufenbeschränkungen für Helden und Heldinnen gelten nicht mehr für die Turbo-Serie. Behebt Issue #252.

Sonstiges:
- Übersetzungen aktualisiert.

## Version 1.60

Neue Funktionen:
- Die Zoom-Buttons können im Einstellungen-Dialog deaktiviert werden.
- Der „Über dieses Spiel“-Dialog wurde durch eine neue „Extras“-Aktivität ersetzt, die durch Wischen nach links und rechts navigierbar ist und mehr Platz für zusätzliche Elemente bietet.
- Eine Uhr mit Sieben-Segment-Anzeige wurde zur „Extras“-Aktivität hinzugefügt.
- Eine Darstellung „Speicherbänke“-Visualisierung wurde hinzugefügt, um die im Spiel gesammelten Informationen darzustellen. Dies ist rein kosmetisch und hat keine Spiel-Funktionalität. Hinweis: Informationen werden erst ab Version 1.59 registriert.
- Der „Release Notes“-Abschnitt wurde entfernt. Stattdessen wird die Browser-App aufgerufen, um die Release Notes im Web anzuzeigen.
- Die Sieben-Segment-Anzeige hat nun einen Dezimalpunkt.
- Chinesische Übersetzung hinzugefügt (dank lalala_233).

Fehlerbehebungen:
- Das Scrollen reagiert schneller.
- Die CPU verschwand nach dem Verlust eines Lebens.

Sonstiges:
- Die veraltete Speicherdatei „prefs.xml.xml“ wird gelöscht.



## Version 1.59

Neue Funktionen:
- Skalieren der Ansicht erfolgt über Buttons statt über den Zweifingergriff.
- Die Levelauswahl scrollt automatisch ans Ende der Liste.

Fehlerbehebungen:
- Weitere Anpassungen für den „Edge-to-Edge“-Modus
- Behebung von Issue #249 (hoffentlich)
- Beim Import von Spielständen war die Nachricht über unterschiedliche Versionsstände unverständlich.



## Version 1.58

Neue Funktionen:
- Das Spiel kann im Dialogfeld „Einstellungen“ exportiert und wiederhergestellt werden
- Die Spielansicht unterstützt nun den „Edge-to-Edge“-Modus (Vollbildmodus)

Fehlerbehebungen:
- Ein Problem beim Scrollen wurde behoben (Issue #247)
- Die Darstellung von MEM-Chips mit mehreren internen Registern wurde korrigiert (Issue #233)
- Das Platzieren zusätzlicher Chips konnte beim Erstellen einer Stufe zu einer Endlosschleife führen.

Sonstiges:
- Die Mindestanforderung an die SDK-Version wurde von 21 auf 23 (entspricht Android 6) geändert.
- Einbindung neuerer Versionen einiger System-Bibliotheken.


## Version 1.57

Neue Funktionen:
- Keine.

Fehlerbehebungen:
- Code-Optimierung deaktiviert, um App-Abstürze zu vermeiden

Sonstiges:
- Kompilierung für Target-SDK 36


## Version 1.56

Neue Funktionen:
- Die Spielansicht kann durch die „Zweifingergeste“ skaliert werden.

Fehlerbehebungen:
- Die verfügbaren Chip-Typen und die Anzahl der Wellen für die Level 22 und 32 wurden korrigiert.
- Der Umriss um aktive MEM-Chips wurde besser erkennbar gemacht (issue #233).
- Das grafische Level-Layout ist nicht mehr so in die Länge gezogen, vor allem auf großen Bildschirmen.

Sonstiges:
- Helden, die in den Urlaub gehen, müssen jedes Mal neu ausgewählt werden, wenn ein Urlaubslevel erneut betreten wird (issue #210).


## Version 1.55

Neue Funktionen:
- Italienische Übersetzung hinzugefügt

Fehlerbehebungen:
keine

Sonstiges:
- Aktualisierung der Build-Umgebung, API-Modernisierungen


## Version 1.54

Neue Funktionen:
- Erläuternder Text zu Level 98 hinzugefügt. Behebt Issue #214.

Fehlerbehebungen:
- Der Verkauf von Chips, die von Neumann erstellt wurden, konnte absurd hohe Mengen an Informationen liefern. Diese Chips werden jetzt nur noch für maximal 8 Bit verkauft. Behebt Issue #211.
- Chips, die von Neumann erstellt wurden, sind nun auf Stufe 10 begrenzt. Behebt Issue #207.

## Version 1.53

Neue Funktionen:
- Neue Schaltfläche „Schneller Zeitraffer“ (muss in den Einstellungen aktiviert werden)

Fehlerbehebungen:
- Die Levelnummer wurde nicht in Hex angezeigt, wenn ein Level nicht bestanden wurde

Sonstiges:
- Der „Zeitraffer“-Modus wurde leicht verlangsamt
- Neuer „Schon gewusst“-Eintrag
