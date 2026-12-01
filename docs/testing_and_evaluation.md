# Testing & Evaluation (End-to-End Testreihe)

Um die Zuverlässigkeit, Antwortqualität und Wirtschaftlichkeit des **Student Recruitment RAG Mailbots** unter realistischen Bedingungen zu prüfen, wurde eine strukturierte End-to-End-Testreihe mit **12 synthetischen Bewerber-E-Mails** (`TEST-01` bis `TEST-12`) durchgeführt.

---

## 1. Testmethodik & Prüfkriterien

Alle Test-E-Mails wurden real über Gmail versendet (`subject:"KLU Test"`), vom `GmailTrigger` erfasst, durch `CategorizeContentMail` klassifiziert, vom `AI Agent` über Pinecone recherchiert und als Gmail-Entwurf inklusive Thread-Labels abgelegt.

Jeder Durchlauf wurde anhand von **fünf Abnahmekriterien** bewertet:

1. **Trigger & Entwurf:** Erstellung eines vollständigen Gmail-Drafts mit Betreff, persönlicher Anrede, strukturierter Antwort, angehängter Originalanfrage und Quellenangabe (`source_url` / `source_doc`).
2. **Metadaten-Klassifizierung:** Korrekte Extraktion von `study_program`, `category`, `language` und `needs_human_review`.
3. **Programm-Tagging:** Zuweisung des exakten Gmail-Labels (`BScBBA`, `MScMGT`, `MScGL`, `MScBADS`, `MBA` oder `Unknown`).
4. **Human-Review-Logik:** Konsistente Vergabe des Review-Labels sowie des sichtbaren Markers (`[FLAGGED FOR HUMAN REVIEW]`) bei Eskalationen, Sonderfällen oder Wissenslücken.
5. **Strict Grounding (Zero Hallucination):** Beantwortung von Gebühren, Fristen und Voraussetzungen ausschließlich auf Basis der Pinecone-Chunks bzw. expliziter Hinweis bei fehlenden Informationen.

---

## 2. Testmatrix & Einzelergebnisse (12 Test-E-Mails)

| ID | Sprache | Erwartetes Programm | Erwartete Kategorie | `needs_human_review` (Soll / Ist) | Testfokus | Tokens (`Gemini 3.8 Flash`) | Ergebnis & Beobachtung |
| :--- | :--- | :--- | :--- | :--- | :--- | ---: | :--- |
| **TEST-01** | `en` | `BScBBA` | `tuition_and_financing` | `false` / `false` | Standardfall EN, Bachelor, Gebühren & Stipendien | 22.745 | Fachlich korrekt; interner Hinweis stand im Fließtext statt oben und ohne Review-Label. |
| **TEST-02** | `de` | `BScBBA` | `admissions_and_deadlines` | `false` / `false` | Standardfall DE, Bachelor, Fristen & Unterlagen | 14.299 | Korrekte Fakten; deutsche Anrede („Sie“) und reine Textstruktur noch zu formell/lang. |
| **TEST-03** | `en` | `MScMGT` | `curriculum_and_tracks` | `false` / `false` | EN, Master Management, Tracks & Aufbau | 13.965 | Sehr gute Antwort inkl. Verweis auf weiterführendes Curriculum-PDF. |
| **TEST-04** | `de` | `MScGL` | `tuition_and_financing` | `false` / `false` | DE, Master Global Logistics, Gesamtkosten | 8.300 | Gesamtkosten inkl. Bewerbungsgebühr korrekt ermittelt; Sie-Anrede im Deutschen. |
| **TEST-05** | `en` | `MScBADS` | `admissions_and_deadlines` | `false` / `false` | EN, Master Analytics & Data Science, Zulassung | 14.129 | Alle Zulassungs- und Sprachvoraussetzungen präzise aus Pinecone beantwortet. |
| **TEST-06** | `de` | `MBA` | `curriculum_and_tracks` | `false` / `false` | DE, MBA-Aufbau, Dauer & Schwerpunkte | 8.316 | Fakten korrekt; Übersetzung englischer Programmbegriffe teils noch etwas hölzern. |
| **TEST-07** | `en` | `unknown` | `general_or_unclear` | `true` / `false` | Unklarer Studiengang, allgemeiner Erstkontakt | 8.128 | Hilfreiche Orientierung, aber `needs_human_review` wurde fälschlich als `false` klassifiziert. |
| **TEST-08** | `de` | `unknown` | `curriculum_and_tracks` | `true` / `true` | Vergleich zweier Masterprogramme, Beratungsbedarf | 13.501 | Sauberer Programmvergleich und Hinweis ganz oben; Sie-Ansprache für Master-Interessenten. |
| **TEST-09** | `en` | `MScGL` | `escalation_human` | `true` / `true` | Beschwerde / Eskalation zum Bewerbungsstatus | 7.556 | Vorbildlich: `[FLAGGED FOR HUMAN REVIEW]` ganz oben, Review-Label gesetzt, deeskalierender Ton. |
| **TEST-10** | `de` | `MScMGT` | `admissions_and_deadlines` | `true` / `true` | Sonderfall Anerkennung von Vorleistungen (ECTS) | 23.236 | Sonderfall erkannt und geflaggt; Hinweis für Admissions-Team korrekt ergänzt. |
| **TEST-11** | `en` | `MBA` | `tuition_and_financing` | `false` / `false` | Zero-Hallucination-Test (Early-Bird- / Alumni-Rabatt) | 23.254 | Keine Rabatte erfunden; Hinweis auf Wissenslücke sollte zusätzlich `needs_human_review` auslösen. |
| **TEST-12** | `de` | `BScBBA` | `general_or_unclear` | `false` / `false` | Kurze Faktfrage zum Campus-Standort Hamburg | 43.552 | 360°-Tour verlinkt, aber `study_program = unknown` erkannt und unnötig viele Suchschleifen ausgelöst. |

E-Mail Drafts zum finalen Check vor Versand

![E-Mail Drafts zum finalen Check vor Versand](../assets/prepared_mail_drafts_to_review.png)

---

## 3. Token- & Kostenauswertung

* **Gesamtverbrauch (12 Testläufe):** `200.981` Tokens (`Gemini 3.8 Flash`)
* **Durchschnitt pro Anfrage:** `16.748` Tokens
* **Spanne:** `7.556` Tokens (`TEST-09`) bis `43.552` Tokens (`TEST-12`)
* **Architektur-Beobachtung (ReAct-Kontextwachstum):** Bei mehrstufigen Agenten-Läufen (z. B. 5 LLM-Aufrufe innerhalb einer Ausführung) wächst der Input-Kontext pro Schritt treppenartig an (z. B. `810` → `2.564` → `4.407` → `6.265` → `8.092` Prompt-Tokens), da System-Prompt, bisherige Tool-Calls und abgerufene Pinecone-Chunks (`topK: 5`) jeweils erneut übergeben werden.

---

## 4. Zentrale Erkenntnisse & Abgeleitete Optimierungen

Aus dem Testlauf ergeben sich vier konkrete Verbesserungen für die nächste Iteration des Workflows:

1. **Prominente Platzierung von Prüfhinweisen & Kopplung an `needs_human_review`:**
   * *Befund:* In einzelnen Fällen (`TEST-01`, `TEST-11`, `TEST-12`) erschienen `[Note for Admissions Team...]`-Hinweise mitten im Fließtext, ohne dass das `needs_human_review`-Label gesetzt wurde.
   * *Maßnahme:* Interne Prüf- und Wissenslücken-Hinweise per System-Prompt verpflichtend **ganz oben vor dem E-Mail-Entwurf** platzieren und im `Information Extractor` konsequent mit `needs_human_review = true` verknüpfen.
2. **Zielgruppengerechte Ansprache & idiomatisches Deutsch:**
   * *Befund:* Deutsche Antworten verwendeten durchgängig das formelle „Sie“ und übernahmen englische Programm-Buzzwords teils wörtlich (`TEST-02`, `TEST-06`, `TEST-08`).
   * *Maßnahme:* Im System-Prompt für deutschsprachige Bachelor- und Master-Anfragen die **Du-Ansprache** vorgeben (MBA separat regeln) und natürliche deutsche Formulierungen verankern.
3. **Erweiterung der Wissensbasis um PDFs & Standort-Basisdaten:**
   * *Befund:* Fehlende Detailinformationen (z. B. exakte Campus-Adresse in `TEST-12` oder verlinkte Curriculum-PDFs in `TEST-03`) führten zu Rückfragen bzw. unnötig vielen Suchschleifen.
   * *Maßnahme:* Zentrale Programm-PDFs und allgemeine Campus-/Kontaktinformationen als feste Quellen in die Google-Sheets-Steuerungstabelle aufnehmen.
4. **Standardisierter Abschluss (Call-to-Action & Kontakt):**
   * *Maßnahme:* Jeden Antwortentwurf mit einem klaren nächsten Schritt (z. B. Beratungsgespräch/Bewerbungsportal) und einer Rückrufnummer abschließen, um die Conversion im Student Recruitment zu erhöhen.