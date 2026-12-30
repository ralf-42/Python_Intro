# Python Einführungskurs

Dieses Repository enthält Materialien für einen Python-Einführungskurs auf Deutsch mit interaktiven Jupyter Notebooks und Übungsdatensätzen.

## 🚀 Kursordner einrichten

**[→ Kursordner in Google Drive einrichten (Colab)](https://colab.research.google.com/github/ralf-42/Python_Intro/blob/main/01_notebook/B000_Kursordner_einrichten.ipynb)**

Das Notebook legt Notebooks, Daten, Skript und Python-Module im eigenen Google Drive ab, ohne Herunterladen und Entpacken.

## 📁 Projektstruktur

```
Python_Intro/
├── 01_notebook/                    # Jupyter Notebooks
│   ├── B000_Kursordner_einrichten.ipynb # Kursordner in Google Drive anlegen
│   ├── B101_Intro_Python.ipynb     # Python-Grundlagen (Basis)
│   ├── T101_Intro_Python.ipynb     # Python-Grundlagen (Tutorial)
│   └──X101_Exkurse_Python.ipynb   # Exkurse & Vertiefungen
├── 02_daten/                       # Übungsdatensätze
│   ├── titanic.csv / .xlsx         # ML-Datensatz
│   ├── Kundendaten.json / .xlsx    # JSON- und Excel-Beispieldaten
│   ├── chinook.db                  # SQLite-Datenbank (Musik)
│   ├── northwind.db                # SQLite-Datenbank (Handel)
│   └── weitere Dateien...          # CSV, TXT, LOG-Dateien
├── 03_skript/                      # Dokumentation und Kursskript
│   └── PY Skript V3.pdf            # Kursskript
├── 04_modul/                       # Wiederverwendbare Python-Module
│   ├── my_modul.py                 # Hilfsfunktionen (fib_r, caesar, swap_case)
│   ├── class_auto.py               # OOP-Beispielklasse
│   └── inspect_modul.py            # Modul-Inspektion und Analyse
├── LICENSE                         # MIT-Lizenz
└── README.md                       # Diese Datei
```

## 📚 Kursmaterialien

### 01_notebook/ – Jupyter Notebooks

| Notebook | Typ | Beschreibung |
|----------|-----|--------------|
| `B000_Kursordner_einrichten.ipynb` | Einrichtung | Legt den Kursordner im eigenen Google Drive an |
| `B101_Intro_Python.ipynb` | Basis | Python-Grundlagen — Hauptnotebook für den Kurs |
| `T101_Intro_Python.ipynb` | Tutorial | Tutorial-Version mit Schritt-für-Schritt-Anleitungen |
| `X101_Exkurse_Python.ipynb` | Exkurs | Vertiefende Themen und Exkurse |

### 02_daten/ – Übungsdatensätze

**CSV/Datenbank-Dateien:**
- `titanic.csv` / `titanic.xlsx` - Titanic-Passagierdaten für ML-Übungen
- `demofile.csv` - Allgemeine CSV-Demonstrationsdatei
- `urls.csv` - URL-Liste für Web-Scraping-Übungen
- `chinook.db` - SQLite-Datenbank (Musikshop) für SQL-Übungen
- `northwind.db` - SQLite-Datenbank (Handelsunternehmen) für SQL-Übungen

**Excel/JSON-Dateien:**
- `Kundendaten.json` - Kundendaten im JSON-Format
- `Kundendaten.xlsx` - Kundendaten in Excel-Format
- `Wasserfall.xlsx` - Excel-Datei für Wasserfalldiagramme

**Text/Log-Dateien:**
- `datei_in.txt` - Textdatei für Datei-I/O-Übungen
- `logdatei` - Log-Datei für Parsing-Übungen

### 03_skript/ – Dokumentation

- `PY Skript V3.pdf` - Kursskript (PDF-Version)

### 04_modul/ – Python-Module

Wiederverwendbare Python-Module, die in den Notebooks importiert werden:

| Modul | Beschreibung |
|-------|--------------|
| `my_modul.py` | Hilfsfunktionen: Fibonacci (`fib_r`), Caesar-Chiffre (`caesar`), String-Manipulation (`swap_case`) |
| `class_auto.py` | OOP-Beispielklasse `Auto` für Objektorientierungs-Übungen |
| `inspect_modul.py` | Modul-Inspektion und Analyse mit `inspect` |

## 🔑 Voraussetzungen

- Browser mit Internet-Zugang
- Google-Account
- Google Colab (keine lokale Installation erforderlich)

## ⚖️ Lizenzen

Der **Quellcode** steht unter der [MIT License](./LICENSE).       

Die **Kursmaterialien** (z. B. Folien, Texte, Grafiken) sind unter der [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) veröffentlicht, soweit nicht anders angegeben.   

**Northwind SQLite-Datenbank**: basiert auf Microsofts Northwind-Beispieldatenbank. Die hier verwendete SQLite-Version stammt aus dem Projekt `jpwhite3/northwind-SQLite3` und steht unter der MIT License (Copyright © 2016 JP White); siehe [`Licence NorthwindDB.md`](./02_daten/Licence%20NorthwindDB.md). Microsofts SQL-Server-Samples, einschließlich Northwind/Pubs, stehen ebenfalls unter MIT License (Copyright Microsoft Corporation).   

**Chinook SQLite-Datenbank**: stammt aus dem Projekt `lerocha/chinook-database` und steht unter der MIT License (Copyright © 2008-2024 Luis Rocha); siehe [`Licence ChinookDB.md`](./02_daten/Licence%20ChinookDB.md).   

© 2025–2026 Ralf-42     

> [!NOTE]
> **Hinweis zur Entstehung:** Bei der Erstellung dieser Unterlagen wurden KI-Werkzeuge unterstützend eingesetzt, unter anderem für Recherche, Strukturierung, Formulierung und einzelne Medien. Die Inhalte wurden anschließend fachlich geprüft, eingeordnet und redaktionell überarbeitet.

---

**Stand:** Dezember 2026     
