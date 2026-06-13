# Versionsinformationen

## version 1.60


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
