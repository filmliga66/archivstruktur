# Beispielhafter Archivbaum

Fiktiver, aber vollständig regelkonformer Ausschnitt eines Archivs. Illustriert
alle fünf Hierarchie-Ebenen sowie typische Sonderfälle.

```text
archiv/
├── Ordnerstruktur/                           (reservierter, ignorierter Ordner auf Ebene 1)
│   └── archivstruktur.md
├── Digitalfoto/
│   ├── 2019/
│   │   ├── F-Film-Liga/
│   │   │   ├── F_2019-07-20_Sommerfest/
│   │   │   │   ├── F_2019-07-20_001.jpg
│   │   │   │   ├── F_2019-07-20_002.jpg
│   │   │   │   ├── F_2019-07-20_003.jpg
│   │   │   │   └── F_2019-07-20_003_bearbeitet.tif
│   │   │   └── F_2019_Jahresrueckblick/
│   │   │       └── F_2019_001.jpg
│   │   └── M-Musikverein/
│   │       └── M_2019-05_Probenwoche/
│   │           ├── M_2019-05_001.jpg
│   │           └── M_2019-05-00_002.jpg
│   └── 2026/
│       └── N-Narrenzunft/
│           └── N_2026-02-08_Narrentreffen/
│               ├── N_2026-02-08_001.jpg
│               └── N_2026-02-08_002.jpg
├── Ton/
│   └── 2012/
│       └── M-Musikverein/
│           └── M_2012-05-03_Fruehjahrskonzert/
│               ├── M_2012-05-03_001.wav
│               ├── M_2012-05-03_001_-6dB.wav
│               └── M_2012-05-03_001_-12dB.wav
└── Video/
    └── 2026/
        └── F-Film-Liga/
            └── F_2026-04-18_GV/
                ├── F_2026-04-18_001.mp4
                └── F_2026-04-18_002.mp4
```

## Erläuterungen

- `Ordnerstruktur/` direkt unter der Archivwurzel (Ebene 1) oder innerhalb eines
  Asset-Ordners (z. B. `Digitalfoto/Ordnerstruktur/` oder `Video/Ordnerstruktur/`)
  ist für lokale Dokumentation reserviert und wird von Werkzeugen ignoriert.
- Bei `M_2019-05_Probenwoche` steht der fehlende Tag für `00`. Beide Dateien
  beziehen sich auf den gesamten Mai 2019.
- Bei `F_2019_Jahresrueckblick` stehen der fehlende Monat und Tag jeweils für
  `00`. Die Datei bezieht sich auf das gesamte Jahr 2019.
- `F_2019-07-20_003.jpg` und `F_2019-07-20_003_bearbeitet.tif` demonstrieren
  Original und nachbearbeitete Fassung.
- `M_2012-05-03_001_-6dB.wav` zeigt dieselbe Tonaufnahme in gedämpfter
  Aufnahmeaussteuerung.
