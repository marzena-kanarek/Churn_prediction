# Churn Prediction NovaMobility – Track A

Studienarbeit im Modul DATA0 Data Analytics, Master Data Science & Management, DBU
[Nachname, Vorname] · [Matrikelnummer]

## Fragestellung

Welche aktiven Kunden von NovaMobility werden voraussichtlich im Folgemonat kündigen? Ziel ist, die begrenzten Kontakte eines Retention-Teams auf die am stärksten gefährdeten Kunden zu lenken.

## Inhalt der Abgabe

- `Churn_Prediction.ipynb` – vollständiges, reproduzierbares Analyse-Notebook
- `requirements.txt` – benötigte Python-Pakete mit Versionen
- `README.md` – diese Datei
- `Report.pdf` – Bericht

Die Rohdaten sind nicht Teil der Abgabe.

## Ordnerstruktur

```
Churn_Prediction/
├── Churn_Prediction.ipynb
├── requirements.txt
├── README.md
├── data/        ← Rohdaten hier ablegen (nicht enthalten)
└── outputs/     ← wird beim Ausführen erzeugt
```

## Einrichtung

1. Python 3.13 installieren.
2. Virtuelle Umgebung anlegen und Pakete installieren:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Die sieben Rohdateien des NovaMobility-Datensatzes v0.3 in den Ordner `data/` legen:
   `customers.csv`, `billing.csv`, `rides.csv`, `app_events.csv`, `support.csv`, `campaigns.csv`, `context_daily.csv`

## Ausführung

`Churn_Prediction.ipynb` öffnen, die Umgebung als Kernel wählen und **Run All** ausführen. Die Laufzeit beträgt etwa [X] Minuten. Der Ordner `outputs/` wird automatisch angelegt; dort wird der analytische Datensatz `analytical_data_track_A.csv` gespeichert. Alle Zufallsschritte verwenden den festen Startwert `SEED = 2026`, die Ergebnisse sind daher bei jedem Lauf gleich.

## Aufbau des Notebooks

1. **Datenbasis und Datenaufbereitung:** Projektdesign, Körnung und Schlüssel, Datenqualität, Bereinigung, Leakage-Prüfung, Feature-Konstruktion, deskriptive Analyse
2. **Modellierung:** zeitliche Aufteilung in Training, Validierung und Test, zwei Baselines, logistische Regression, Entscheidungsbaum, Vergleich
3. **Evaluation und Robustheit:** Kapazität als Schwellenwert, einmalige Bewertung auf dem Test, Kalibrierung, Güte je Monat, Android-Check, Failure Test
4. **Interpretation und Limitationen**
5. **Data Story und Handlungsempfehlung**

## Analysedesign in Kürze

- Beobachtung: Kunde × Stichtag (1. jedes Monats, 07/2024–06/2026), alle Regionen
- Target `churn_30d`: Kündigung im Kalendermonat ab dem Stichtag
- Features: 22 Merkmale aus Daten vor dem Stichtag (Lookback höchstens sechs Monate)
- Aufteilung: Training 07/2024–06/2025, Validierung 07–12/2025, Test 01–06/2026

## Zentrales Ergebnis

Die logistische Regression erkennt im Test Kündiger etwa doppelt so gut wie der Zufall (PR-AUC 0,180 gegenüber 0,086) und besser als eine einfache Regel nach der Zahl der Fahrten (0,164). Werden je Stichtag die 5 % Kunden mit dem höchsten Risiko kontaktiert, kündigen 28 von 100 Kontaktierten. Der Vorsprung gegenüber der Regel ist klein, gilt vor allem bei kleiner Kapazität und setzt regelmäßiges Neulernen voraus. Das Modell sagt das Risiko vorher, nicht die Wirkung einer Retention-Maßnahme.
