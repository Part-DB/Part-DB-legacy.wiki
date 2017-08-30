# Tips und Tricks

## BBCode verwenden
In den Bauteilefeldern "Beschreibung" und "Bemerkung" lässt sich BBCode zur besonderen Textauszeichnung verwenden:
So lässt `[b]Test[/b]` den Text **fett** erscheinen. Eine Übersicht über BBCodes findet sich hier: https://de.wikipedia.org/wiki/BBCode

## Reguläre Ausdrücke
Es besteht die Möglichkeit in der Suchfunktion sogenannte [reguläre Ausdrücke](https://de.wikipedia.org/wiki/Regul%C3%A4rer_Ausdruck) zu verwenden: Dazu muss die Suchoption "RegEx Matching" aktiviert sein, oder der Ausdruck in Backslashes "\" gesetzt werden. So würde die Suche `\^BC\d{3}$\` nur Bauteile finden, die ein Wort "BC" gefolgt von genau drei Zahlen, finden.

## Suchmodifikatoren
Mit Hilfe von Suchmodifikatoren, kann man angeben, welches Feld mit welcher Suchwort durchsucht werden soll.
So würde die Suche `inname:BC547` nur Bauteile liefern die im Namen BC547 stehen haben.
Insgesamt gibt es bisher:
* `inname:`: Durchsucht das Namensfeld
* `indescription:` / `indesc:`: Durchsucht die Bauteilebeschreibungen
* `incomment:`: Durchsucht Kommentare
* `infootprint:` / `infoot:`: Durchsucht die Footprint
* `incategory:` / `incat:`: Durchsucht Kategoriennamen
* `inlocation:` / `inloc:`: Durchsucht die Lagerortsnamen
* `insupplier:` / `insup:`: Durchsucht die Lieferanten
* `inpartnr:`: Durchsucht Bestellnummern
* `inmanufacturer:`: Durchsucht Herstellernamen.

Hinweis: Diese Modifikatoren können auch in Verbindung mit Regulären Ausdrücken verwendet werden (z.B. `\inname:^BC547$\`

## Neues Teil in aktueller Kategorie anlegen.

Möchte man ein neues Teil in der selben Kategorie anlegen, wie das Teil, welches man gerade bearbeitet, so muss man auf der Bearbeitungsseite (edit_part_info.php) ganz herunter scrollen, bis zum Panel _Aktionen_ und dann dort auf den Button "Neues Bauteil erfassen". Man wird nun auf die Seite zum Anlegen neuer Bauteile geleitet, und sieht eine Eingabemaske, die mit den Werten des vorherigen Bauteils vorausgefüllt ist, unter anderem auch die Kategorie. Nun kann man die Werte so anpassen, das sie auf das neue Bauteil zutreffen und mit Klick auf "Bauteil erstellen" anlegen.

Dies ist insbesondere dann hilfreich, wenn man viele Bauteile einer Kategorie anlegen möchte.



