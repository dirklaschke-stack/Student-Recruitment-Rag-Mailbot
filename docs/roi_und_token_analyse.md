# ROI- & Token-Analyse – Student Recruitment RAG Mailbot

Diese Auswertung verbindet die gemessenen Token-Werte aus der 12-teiligen End-to-End-Testreihe (`Gemini 3.8 Flash`) mit einer Vollkosten-Wirtschaftlichkeitsrechnung für das Student Recruitment & Admissions Team einer Hochschule.

---

## 1. Annahmen und Modellgrundlage

* **E-Mail-Volumen:** **250 bis 500 Anfragen/Monat** (**3.000 bis 6.000 Anfragen/Jahr**).
* **Personalkosten (Arbeitgeber-Vollkosten):**
  * **Arbeitnehmer-Brutto:** **45.000,00 € / Jahr**
  * **Lohnnebenkosten (ca. +21 %):** **9.450,00 € / Jahr**
  * **Arbeitgeber-Brutto (Vollkosten):** **54.450,00 € / Jahr**
  * **Produktive Jahresarbeitszeit:** **1.800 Stunden/Jahr** (40 Std./Woche abzüglich Urlaub, Feiertagen, Krankheit und internen Terminen; nominal entspräche dies 2.080 Std./Jahr).
  * **Realer Vollkosten-Stundensatz:** **30,25 € / Stunde** (**0,5042 € / Minute**).
* **Bearbeitungszeit pro E-Mail:**
  * **Status quo (ohne Assistent):** **5,0 Minuten** pro E-Mail (Sichtung, Recherche auf der Website/in PDFs, Zuordnung, Formulierung).
  * **Szenario A – Konservativ (-50 %):** **2,5 Minuten** pro E-Mail (**2,5 Min. Zeitgewinn** = **1,26 € Ersparnis/Mail**).
  * **Szenario B – Optimiert (-80 %):** **1,0 Minute** pro E-Mail nach Umsetzung der Test-Optimierungen (**4,0 Min. Zeitgewinn** = **2,02 € Ersparnis/Mail**).
* **Gemessener Token-Verbrauch (`Gemini 3.8 Flash`):**
  * Gesamt über 12 Testläufe: **200.981 Tokens**
  * **Durchschnitt:** **16.748 Tokens / E-Mail** (Median: **14.129 Tokens**, Spanne: **7.556 bis 43.552 Tokens**)

---

## 2. Zeit- und Personalkostenersparnis (Arbeitgeber-Vollkosten)

### Szenario B: Optimierter Betrieb (Reduktion von 5,0 auf 1,0 Minute / -80 %)

| Kennzahl | 250 Mails / Monat (3.000 / Jahr) | 500 Mails / Monat (6.000 / Jahr) |
| :--- | :---: | :---: |
| **Bisheriger Zeitaufwand (5,0 Min./Mail)** | 20,8 Std./Monat (250,0 Std./Jahr) | 41,7 Std./Monat (500,0 Std./Jahr) |
| **Neuer Zeitaufwand (1,0 Min./Mail)** | 4,2 Std./Monat (50,0 Std./Jahr) | 8,3 Std./Monat (100,0 Std./Jahr) |
| **Gesparte Zeit (4,0 Min./Mail)** | **16,7 Std./Monat (200,0 Std./Jahr)** | **33,3 Std./Monat (400,0 Std./Jahr)** |
| **Brutto-Personalkostenersparnis (30,25 €/h)** | **504,17 € / Monat (6.050,00 € / Jahr)** | **1.008,33 € / Monat (12.100,00 € / Jahr)** |

### Szenario A im Vergleich: Konservative Schätzung (Reduktion von 5,0 auf 2,5 Minuten / -50 %)

| Kennzahl | 250 Mails / Monat (3.000 / Jahr) | 500 Mails / Monat (6.000 / Jahr) |
| :--- | :---: | :---: |
| **Gesparte Zeit (2,5 Min./Mail)** | **10,4 Std./Monat (125,0 Std./Jahr)** | **20,8 Std./Monat (250,0 Std./Jahr)** |
| **Brutto-Personalkostenersparnis (30,25 €/h)** | **315,10 € / Monat (3.781,25 € / Jahr)** | **630,21 € / Monat (7.562,50 € / Jahr)** |

*(Hinweis: Würde man statt 1.800 produktiven Stunden mit 2.080 nominalen Stunden rechnen, läge der Vollkosten-Stundensatz bei 26,18 €/Std. und die jährliche Ersparnis im optimierten Szenario bei 5.235,58 € bzw. 10.471,15 €).*

---

## 3. Token-Volumen & Einfluss der Test-Erkenntnisse

Auf Basis des real gemessenen Durchschnitts von **16.748 Tokens pro E-Mail** (`Gemini 3.8 Flash`) ergibt sich folgender laufender Token-Bedarf:

* **Bei 250 Mails/Monat:** ~**4,19 Mio. Tokens / Monat** (~**50,25 Mio. Tokens / Jahr**)
* **Bei 500 Mails/Monat:** ~**8,37 Mio. Tokens / Monat** (~**100,49 Mio. Tokens / Jahr**)
* **Monatliches Website-Re-Indexing (`gemini-embedding-001`):** ~**35.000 Tokens / Monat** (~**420.000 Tokens / Jahr** – vernachlässigbar gering)

### Wie die Test-Erkenntnisse den ROI direkt absichern

Damit die **1,0-Minuten-Bearbeitungszeit (Szenario B)** im Alltag zuverlässig erreicht wird, greifen drei Erkenntnisse aus den 12 Testläufen unmittelbar auf die Prüfzeit und den Token-Verbrauch ein:

1. **Prominente Prüfhinweise & `needs_human_review`-Kopplung:** Stehen `[Note for Admissions Team...]`-Hinweise ganz oben vor dem Entwurf statt im Fließtext (wie noch in `TEST-01` und `TEST-11`), erkennt das Team auf einen Blick, ob eine manuelle Ergänzung nötig ist – Standardmails lassen sich dadurch in unter einer Minute prüfen und absenden.
2. **Weniger Suchschleifen durch vollständige Basisdaten:** In `TEST-12` führte eine fehlende Campus-Adresse zu `study_program = unknown` und **43.552 Tokens** (mehr als dem 2,5-fachen des Durchschnitts). Die Ergänzung von Standort-Basisdaten und verlinkten Curriculum-PDFs senkt sowohl Token-Spitzen als auch Rückfragen.
3. **Zielgruppengerechte Tonalität (Du-Ansprache bei Bachelor/Master):** Reduziert manuelles Umschreiben deutscher Entwürfe vor dem Versand.

---

## 4. Fazit & Weitere Optimierungshebel

* **Starker Business Case:** Selbst nach Abzug der geringen laufenden API-Kosten für ein Flash-Modell und die monatliche Pinecone-Indexierung bleibt im optimierten Szenario eine **Netto-Wertschöpfung von rund 6.000 € bis 12.000 € pro Jahr** (200 bis 400 gewonnene Beratungsstunden).
* **Nächste Effizienzhebel:**
  * **Modell-Split:** Einsatz eines noch schlankeren Modells (z. B. `gemini-3.5-flash-lite`) für den vorgeschalteten `Information Extractor` (`CategorizeContentMail`).
  * **Differenzielles Re-Indexing:** Content-Hash-Abgleich im monatlichen Scrape-Workflow, damit nur tatsächlich geänderte Webseiten neu vektorisiert werden.