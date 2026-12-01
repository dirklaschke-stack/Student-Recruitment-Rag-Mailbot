# ROI- & Token-Analyse – Student Recruitment RAG Mailbot

Diese Auswertung verbindet die gemessenen Token-Werte aus der 12-teiligen End-to-End-Testreihe (`Gemini 3.8 Flash`) mit einer Vollkosten-Wirtschaftlichkeitsrechnung für das Student Recruitment & Admissions Team einer Hochschule.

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
* **Gemessener Token-Verbrauch & API-Preise (`Gemini 3.8 Flash`):**
  * Gesamt über 12 Testläufe: **200.981 Tokens**
  * **Durchschnitt:** **16.748 Tokens / E-Mail** (Median: **14.129 Tokens**, Spanne: **7.556 bis 43.552 Tokens**; Aufteilung ca. **90 % Input-Tokens** / **10 % Output-Tokens**).
  * **API-Standardpreise:** **1,50 $** / 1 Mio. Input-Tokens, **7,50 $** / 1 Mio. Output-Tokens.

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

## 3. Token-Volumen & API-Kosten

Auf Basis des real gemessenen Durchschnitts von **16.748 Tokens pro E-Mail** (~15.073 Input-Tokens und ~1.675 Output-Tokens) sowie einem kalkulatorischen Wechselkurs von **1,00 $ = 0,92 €** ergeben sich folgende laufende API-Kosten:

| Kennzahl (`Gemini 3.8 Flash`) | 250 Mails / Monat (3.000 / Jahr) | 500 Mails / Monat (6.000 / Jahr) |
| :--- | :---: | :---: |
| **Token-Volumen / Monat** | ~4,19 Mio. Tokens | ~8,37 Mio. Tokens |
| **Token-Volumen / Jahr** | ~50,25 Mio. Tokens | ~100,49 Mio. Tokens |
| **API-Kosten / E-Mail** *(1,50 $ / 7,50 $ pro 1M)* | **~0,035 $** (~0,032 €) | **~0,035 $** (~0,032 €) |
| **API-Kosten / Monat** | **~8,79 $** (~8,09 €) | **~17,59 $** (~16,18 €) |
| **API-Kosten / Jahr** | **~105,53 $** (~97,08 €) | **~211,05 $** (~194,17 €) |
| **Monatliche Indexierung (Pinecone-Update)** | < 0,10 € / Jahr | < 0,10 € / Jahr |

## 4. Netto-Wirtschaftlichkeit (Brutto-Ersparnis abzüglich API-Kosten)

| Szenario | 250 Mails / Monat (3.000 / Jahr) | 500 Mails / Monat (6.000 / Jahr) |
| :--- | :---: | :---: |
| **Netto-Ersparnis Szenario B (1,0 Min./Mail)** | **~5.953 € / Jahr** (~496 €/Monat) | **~11.906 € / Jahr** (~992 €/Monat) |
| **Netto-Ersparnis Szenario A (2,5 Min./Mail)** | **~3.684 € / Jahr** (~307 €/Monat) | **~7.368 € / Jahr** (~614 €/Monat) |

*(Hinweis: Eventuelle laufende Infrastrukturkosten für n8n Cloud oder Pinecone Serverless liegen je nach gewähltem Tarif bei ca. 0 € bis 25 € pro Monat und ändern am deutlich positiven ROI nichts).*

## 5. Einfluss der Test-Erkenntnisse & Optimierungshebel

* **Ausreißer reduzieren (`TEST-12` mit 43.552 Tokens):** Wenn Anfragen als `unknown` klassifiziert werden oder Basisinformationen (z. B. Campus-Anschrift, Curriculum-PDFs) fehlen, entstehen mehrfache ReAct-/Tool-Schleifen und doppelter bis dreifacher Token-Verbrauch. Durch gezielte Ergänzung der Wissensbasis sinkt der Durchschnittswert pro Anfrage voraussichtlich unter 13.000 Tokens.
* **Voraussetzung für Szenario B (1,0 Minute Prüfzeit):** Damit das Team Entwürfe tatsächlich in einer Minute prüfen und absenden kann, müssen interne Hinweise (`[Note for Admissions Team...]`) konsequent ganz oben stehen, zuverlässig an `needs_human_review` gekoppelt sein und deutsche Antworten direkt in der passenden Du-Ansprache formuliert werden.
* **Modell-Split für Klassifizierung:** Der Einsatz von `gemini-3.5-flash-lite` im vorgeschalteten `Information Extractor` bietet weiteres Einsparpotenzial bei den Input-Tokens.