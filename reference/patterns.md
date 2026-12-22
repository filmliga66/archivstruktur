# Reguläre Ausdrücke

Die Muster beschreiben die Namensformate der Archivstruktur. Die zusätzlichen
Prüfregeln unten gelten beim Abgleich mit dem Archivpfad und den Dateien im
Event-Ordner. Die Referenzimplementierung
[ligarchivar](https://github.com/filmliga66/ligarchivar) verlangt derzeit alle
drei Datumssegmente in Event-Ordnern und nummerierten Dateien.

## Bausteine

| Baustein     | Regex                       | Beschreibung                              |
| ------------ | --------------------------- | ----------------------------------------- |
| `ClubPart`   | `([A-Z])`                   | Vereinsbuchstabe, ein Großbuchstabe.      |
| `YearPart`   | `([12][0-9]{3})`            | Jahr, 1000–2999.                          |
| `MonthPart`  | `(0[0-9]\|1[0-2])`          | Monat, `00`–`12`.                         |
| `DayPart`    | `(0[0-9]\|[12][0-9]\|3[01])`| Tag, `00`–`31`.                           |
| `EventName`  | `([a-zA-Z0-9\-_]{1,200})`   | Eventname, 1–200 Zeichen.                 |
| `NumberPart` | `([0-9]{3})`                | Laufende Nummer, exakt drei Ziffern.      |
| `Property`   | `([a-zA-Z0-9\-_]{1,200})`   | Dateieigenschaft, 1–200 Zeichen.          |

## Zusammengesetzte Muster

Das jeweilige Muster wird auf den gesamten Namen angewandt. Die Gruppen für
Monat und Tag können unbelegt sein. Für den Datumsvergleich wird eine unbelegte
Gruppe als `00` gelesen.

### Event-Ordner

```regex
([A-Z])_([12][0-9]{3})(?:-(0[0-9]|1[0-2])(?:-(0[0-9]|[12][0-9]|3[01]))?)?_([a-zA-Z0-9\-_]{1,200})
```

Gruppen: `1` = Verein, `2` = Jahr, `3` = Monat, `4` = Tag, `5` = Eventname.

Beispiele sind `F_2019-07-20_Sommerfest`, `F_2019-07_Sommerfest` und
`F_2019_Sommerfest`.

### Dateiname (ohne Endung)

```regex
([A-Z])_([12][0-9]{3})(?:-(0[0-9]|1[0-2])(?:-(0[0-9]|[12][0-9]|3[01]))?)?_([0-9]{3})(_([a-zA-Z0-9\-_]{1,200}))?
```

Gruppen: `1` = Verein, `2` = Jahr, `3` = Monat, `4` = Tag, `5` = Nummer,
`7` = Eigenschaft (optional).

Basisnamen wie `F_2019-07-20_001`, `F_2019-07_001`, `F_2019_001`,
`F_2019-07-20_042_bearbeitet` und `M_2012-05-03_015_-6dB` entsprechen
dem Muster. Für Kurzformen gelten die folgenden Einschränkungen.

## Zusätzliche strukturelle Einschränkungen

Diese werden nicht durch die Regex allein geprüft, sondern durch die
Werkzeug-Logik:

- **Asset-Ordner** auf Ebene 1: Name muss in [assets.json](assets.json) stehen. Für `Dia` und `Negativ` ist die Unterstruktur noch nicht definiert; sie werden von Werkzeugen vorerst ignoriert. `Ordnerstruktur` ist sowohl direkt unter `<Archivwurzel>` (Ebene 1) als auch innerhalb eines Asset-Ordners (Ebene 2) als reservierter, ignorierter Ordner zulässig.
- **Jahr-Ordner** auf Ebene 2: Vierstellig, `1700` ≤ Jahr ≤ `3000`.
- **Vereins-Ordner** auf Ebene 3: Name muss exakt in [clubs.json](clubs.json) stehen.
- Bei **Event-Ordnern** müssen Vereinsbuchstabe und Jahr zum Eltern-Vereinsordner
  und Eltern-Jahr-Ordner passen.
- Die **Datumsprüfung** ergänzt fehlende Segmente in Ordner- und Dateinamen vor
  der Prüfung als `00`. Bei Monat `00` muss der so ermittelte Tag `00` sein.
  Andere Tage müssen im jeweiligen Monat existieren.
- Bei **Dateien** müssen Vereinsbuchstabe und Datum nach Ergänzung der fehlenden
  Segmente mit dem Event-Ordner übereinstimmen. Fehlt im Event-Ordner mindestens
  ein Datumssegment, darf auch im Dateinamen ein Datumssegment fehlen. Bei drei
  Datumssegmenten im Ordnernamen sind alle drei im Dateinamen Pflicht.
- **Dateien im selben Event-Ordner** mit demselben Basisnamen nach Ergänzung
  fehlender Datumssegmente müssen unterschiedliche Endungen haben.
- **XMP-Begleitdateien** dürfen eine doppelte Endung tragen (z. B.
  `F_2019-07-20_001.JPG.xmp`). Werkzeuge ignorieren `Thumbs.db`.
