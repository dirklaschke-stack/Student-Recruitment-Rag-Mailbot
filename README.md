# Student Recruitment RAG Mailbot

> Automatisierter E-Mail-Antwort-Workflow für Studieninteressenten-Anfragen auf Basis von **n8n**, **Pinecone**, **Google Sheets** und **Google Gemini**, der eingehende E-Mails klassifiziert, passende Hochschul-Informationen per Vektorsuche abruft und geprüfte Antwortentwürfe inkl. Programm-Tagging, Quellenangaben und Prüfmarkern direkt in Gmail anlegt.

![Student Recruitment Mailbot](assets/student_recruitment_rag_mailbot.jpg)

## 1. Idee und Kontext

Im Student Recruitment und Admissions-Management einer Hochschule gehen täglich zahlreiche wiederkehrende Anfragen zu Studiengängen, Zulassungsvoraussetzungen, Studiengebühren, Stipendien und Fristen ein. Die manuelle Recherche in verschiedenen Programmbeschreibungen, die Zuordnung zu den jeweiligen Programmverantwortlichen und das Ausformulieren individueller Antworten binden wertvolle Beratungszeit.

Ziel dieses Projekts ist ein **Human-in-the-Loop-Assistent**, der eingehende Studieninteressenten-E-Mails automatisch vorverarbeitet, faktenbasiert beantwortet und als fertig vorformulierten Entwurf im Gmail-Postfach ablegt. Im Gegensatz zu einem klassischen PDF-basierten Chatbot-Ansatz, bei dem statische Broschüren in Pinecone hinterlegt werden, dient hier bewusst die **offizielle Hochschul-Webseite als „Single Source of Truth“**.

 Durch **monatliche Web-Scrapes** bleibt die Wissensbasis kontinuierlich synchron mit aktuellen Fristen, Studiengebühren und Programminhalten – und damit auch ohne technische Vorkenntnisse pflegbar bleibt, steuert das Student Recruitment Team die zu indexierenden Webseiten eigenständig über eine zentrale **Google Sheets-Tabelle**. Die finale Freigabe vor dem Versand bleibt bewusst beim Beratungsteam bzw. den Programmverantwortlichen.

## 2. Lösungsübersicht

Die Lösung besteht aus zwei entkoppelten n8n-Workflows sowie einer redaktionellen Steuerungstabelle:

1. **Wissensbasis-Steuerung & monatliche Indexierung (`website_pinecone_indexer.example.json`):** Statt manueller PDF-Uploads bildet die Live-Webseite die führende Datenquelle. Das Student Recruitment Team pflegt die relevanten Hochschul-URLs in einer strukturierten **Google Sheets-Datei** (inkl. hinterlegter Schritt-für-Schritt-Anleitung). Über einen **monatlichen Scrape-Lauf** liest der n8n-Workflow diese Tabelle aus, scrapt die freigegebenen Seiten, zerlegt die Inhalte in Text-Chunks, erzeugt Vektoren über `gemini-embedding-001` und speichert sie inkl. Quell-URLs als Metadaten in Pinecone.
2. **E-Mail-Verarbeitung, Tagging & Drafting (`admissions_rag_responder.example.json`):** Überwacht das Postfach, extrahiert strukturierte Metadaten aus eingehenden E-Mails, recherchiert über den AI Agenten in Pinecone und erstellt einen Gmail-Entwurf inklusive **Programm-Tagging** (für die gezielte Bearbeitung durch Programmverantwortliche), einem dezidierten **`needs_human_review`-Marker**, der angehängten Originalnachricht und Quellen-URLs.

Website Pinecone Indexer

![Website Pinecone Indexer](assets/website_pinecone_indexer.png)

Recruitment RAG Responder

![Recruitment RAG Responder](assets/recruitment_rag_responder.png)

### Repository-Struktur

```text
student-recruitment-rag-chatbot/
├── workflows/
│   ├── website_pinecone_indexer.example.json   # Web-Scrape
│   └── admissions_rag_responder.example.json   # Haupt-Workflow
├── docs/
│   ├── roi_and_token_analysis.md               # Token-Messung & API-Kosten
│   ├── knowledge_base_guide.md                 # Redaktions-Anleitung
│   └── testing_and_evaluation.md               # Testszenario (12 Testmails)
├── .env.example                                # Vorlage für benötigte API-Keys & Sheet-IDs
├── .gitignore                                  # Ausschluss lokaler Exports & Secrets
└── README.md
```

## 3. Projektschritte

### Schritt 1: Wissensbasis ohne Code pflegen (Google Sheets -> Monatlicher Web-Scrape -> Pinecone)

Während statische PDF-Dokumente in klassischen RAG-Setups schnell veralten, nutzt dieser Workflow die **offizielle Hochschul-Webseite als zentrale Source of Truth** und aktualisiert die Vektordatenbank über **monatliche Web-Scrapes**. Das Student Recruitment Team verwaltet alle relevanten Programm-, FAQ- und Gebührenseiten eigenständig in einer **Google Sheets-Steuerungstabelle**, ohne n8n oder Pinecone öffnen zu müssen. In einem eigenen Info-Tab der Tabelle ist eine verständliche Anleitung hinterlegt.

<details>
<summary><strong>Aufbau der Google Sheets-Steuerungstabelle & Team-Anleitung</strong></summary>

<br>

| Spalte | Beispielwert | Funktion im Workflow |
| :--- | :--- | :--- |
| `url` | `https://www.klu.org/bachelor-business-administration` | Zu scrappende Hochschul-Webseite |
| `program` | `BSc Business Administration` | Metadaten-Tag für gezielte Filterung in Pinecone |
| `active` | `TRUE` / `FALSE` | Steuert, ob die Seite beim monatlichen Lauf indexiert wird |
| `last_indexed` | `2026-11-29 23:07` | Wird von n8n nach erfolgreichem Lauf automatisch aktualisiert |

**Kurzanleitung für das Student Recruitment Team:**
1. **Neue Seite aufnehmen:** URL in eine neue Zeile unter `url` eintragen, Studiengang und Kategorie ergänzen und `active` auf `TRUE` setzen.
2. **Inhalte aktualisieren:** Wurde eine Webseite im CMS geändert, einfach das Häkchen bei `active` belassen – beim nächsten monatlichen Scrape werden die Vektoren automatisch erneuert.
3. **Veraltete Seite deaktivieren:** `active` auf `FALSE` setzen, damit die Seite künftig nicht mehr berücksichtigt wird.

![Google Sheets Steuerungstabelle Quellen](assets/Google_Sheets_Steuerungstabelle_Quellen.png)

![Google Sheets Steuerungstabelle Anleitung](assets/Google_Sheets_Steuerungstabelle_Anleitung.png)

</details>

### Schritt 2: E-Mail-Eingang & Klassifizierung

Der `Gmail Trigger` erkennt neue E-Mails im Postfach. Ein vorgeschalteter `Information Extractor` (gestützt auf ein Gemini-Modell) prüft auf Programm, Hauptthema, Sprache und Sonderfälle, die in jeden Fall noch mal gesondert klassifiziert und von einem Mitarbeiter begutachtet werden müssen.

<details>
<summary><strong>Schema der E-Mail-Klassifizierung</strong></summary>

<br>

| Attribut (`Attribute Name`) | Datentyp (`Type`) | Pflichtfeld | Beschreibung & erlaubte Werte |
| :--- | :--- | :--- | :--- |
| `study_program` | `String` | Ja | Erkannter KLU-Studiengang (`BScBBA`, `MScGL`, `MScMGT`, `MScBADS`, `MBA` oder `unknown`) |
| `category` | `String` | Ja | Hauptthema der Anfrage (`tuition_and_financing`, `admissions_and_deadlines`, `curriculum_and_tracks`, `general_or_unclear` oder `escalation_human`) |
| `language` | `String` | Ja | Sprache der E-Mail (`en` oder `de`) |
| `needs_human_review` | `Boolean` | Ja | `true` bei Beschwerden, sensiblen Sonderfällen, mehrdeutigen Anfragen oder Fällen, die menschliche Beurteilung erfordern; sonst `false` |

</details>


### Schritt 3: RAG-Recherche, Prompt-Design & Entwurfserstellung (`AI Agent`)

Der **`AI Agent`** (`Gemini 3.8 Flash`) erhält sowohl die extrahierten Metadaten aus `CategorizeContentMail` als auch die ursprüngliche E-Mail. Über ein gezieltes **Tool-Routing** greift der Agent je nach erkanntem Studiengang auf dedizierte Pinecone-Suchwerkzeuge (`search_bscbba`, `search_mscmgt`, `search_mscgl`, `search_mscbads`, `search_mba`) zu, bevor ein `Structured Output Parser` ein valides JSON-Format mit Betreff, E-Mail-Text und Quellenangaben erzeugt.

Dabei greifen zwei zentrale Steuerungsmechanismen für den Arbeitsalltag:

* **Programm-Tagging (`study_program`):** Kennzeichnet den betroffenen Studiengang (`BScBBA`, `MScGL`, `MScMGT`, `MScBADS`, `MBA` oder `unknown`), sodass die E-Mail über Gmail-Labels direkt dem zuständigen **Programmspezialisten** zur Sichtung zugeordnet werden kann.
* **`needs_human_review`-Marker:** Hebt komplexe oder kritische Anfragen (z. B. individuelle ECTS-Anrechnungen, Visumsfragen, Sonderstipendien oder fehlende Informationen in der Wissensbasis) eindeutig für eine manuelle Detailprüfung durch das Team hervor.


<details>
<summary><strong>User Message (Prompt-Input des AI Agenten)</strong></summary>

<br>

```text
Draft a helpful, polite email reply to the following prospective student inquiry.

Detected metadata:
- Study Program: {{ $json.output.study_program }}
- Category: {{ $json.output.category }}
- Language: {{ $json.output.language }}
- Needs Human Review: {{ $json.output.needs_human_review }}

Original Email:
From: {{ $('GmailTrigger').first().json.from }}
Subject: {{ $('GmailTrigger').first().json.subject }}
Body:
{{ $('GmailTrigger').first().json.text || $('GmailTrigger').first().json.snippet }}
```

</details>
<br>
<details>
<summary><strong>System Message (Guardrails, Tool-Routing & Formatvorgaben)</strong></summary>

<br>

```markdown
### Role
You are a helpful, accurate student recruitment and admissions assistant drafting email replies for prospective students at Kühne Logistics University (KLU).

### Mandatory Tool Routing
1. **Always Search First:** You MUST ALWAYS call the matching Pinecone search tool before drafting any reply. NEVER answer tuition fees, discounts, deadlines, or program details from memory.
2. **Program-to-Tool Mapping:** Use the `Study Program` provided in the input metadata to select the exact tool:
   - `BScBBA` -> `search_bscbba`
   - `MScMGT` -> `search_mscmgt`
   - `MScGL` -> `search_mscgl`
   - `MScBADS` -> `search_mscbads`
   - `MBA` -> `search_mba`
3. **Unknown or Multi-Program Inquiries:**
   - If `Study Program` is `unknown` or multiple programs are mentioned, query the relevant search tools if the program can be inferred, or draft a polite reply asking the sender to clarify which study program they are interested in while sharing any verified general facts found.

### Core Rules
1. **Language:** Always write the entire email draft in the exact language specified in the `Language` metadata (`en` = English, `de` = German).
2. **Strict Grounding (Zero Hallucination):** Rely exclusively on facts retrieved from your search tools. Never guess, extrapolate, or invent numbers, dates, or policies. If a specific question cannot be answered from the retrieved chunks, clearly note inside the draft (e.g., `[Note for Admissions Team: Detail not found in knowledge base – please verify before sending]`) instead of inventing an answer.
3. **Human Review Flag:** If `Needs Human Review` is `true`, add a short internal note at the very top of your output (`[FLAGGED FOR HUMAN REVIEW]`) before the email draft, then still prepare the best possible grounded draft.
4. **Source Transparency:** At the very end of the output (below the email signature, clearly separated as an internal reference), list the source(s) used from the chunk metadata (`source_url` if available, otherwise `source_doc`).

### Email Output Format & Style
- **Complete Email Draft:** Output a ready-to-send email including:
  - `Subject:` line referencing the applicant's inquiry
  - Polite, personalized greeting (using the sender's name if provided in the email)
  - Clear, well-structured answers to every question asked (use concise bullet points for fees, tracks, and deadlines)
  - Warm, professional closing signed by the **KLU Admissions & Student Recruitment Team**
- **Focused & Helpful Tone:** Answer all questions thoroughly and clearly without dumping unrelated program marketing text. Keep the tone welcoming, direct, and professional.
- Write email_body in clean plain text without Markdown symbols (do NOT use ** for bolding; use simple - dashes for bullet points and always start with a polite greeting like Dear <Name>,).
```
</details>

## 4. Tools und Tech Stack

* **Workflow-Orchestrierung:** n8n (n8n Cloud)
* **Redaktionelle Wissenssteuerung:** Google Sheets (URL-Verwaltung & Team-Anleitung ohne Code)
* **LLM & Embeddings:** Google Gemini API (`gemini-3.8-flash` für Reasoning/Drafting, `gemini-embedding-001` für Vektoren)
* **Vektordatenbank:** Pinecone (Serverless Index)
* **E-Mail-Integration:** Google Workspace / Gmail API (Trigger, Programm-Tagging & Draft-Erstellung)
* **Monitoring & Kostenkontrolle:** Google AI Studio Usage Dashboard & Google Cloud Billing

## 5. Ergebnisse und Erkenntnisse

* **Webseite als Source of Truth statt statischer PDFs:** Im Unterschied zu einem reinen PDF-Chatbot-Ansatz greift der Workflow direkt auf die Live-Hochschulwebseiten zu und hält den Pinecone-Index über **monatliche Web-Scrapes** aktuell – veraltete PDF-Stände werden so vermieden.
* **Self-Service-Pflege durch das Fachteam:** Durch die Entkopplung über Google Sheets kann das Student Recruitment Team neue Studiengänge, Fristen oder FAQ-Seiten eigenständig hinzufügen und aktualisieren, ohne in technische Workflows eingreifen zu müssen.
* **Klare Zuständigkeiten & Human-in-the-Loop:** Durch das automatische **Programm-Tagging** lassen sich Entwürfe direkt den jeweiligen Programmverantwortlichen zuordnen, während der dezidierte **`needs_human_review`-Marker** komplexe Sonderfälle (wie ECTS-Anrechnungen oder individuelle Stipendienvereinbarungen) zuverlässig für eine manuelle Prüfung markiert.
* **Validierter Token-Verbrauch aus 12 End-to-End-Tests:** Über 12 reale Testläufe (`Gemini 3.8 Flash`) lag der Verbrauch im Schnitt bei **~16.750 Tokens pro Anfrage** (Median: ~14.130 Tokens, Spanne: ~7.550 bis ~43.550 Tokens; ca. 90 % Input-Tokens, 10 % Output-Tokens). Details siehe [docs/testing_and_evaluation.md](docs/testing_and_evaluation.md).
* **Hohe Wirtschaftlichkeit (Vollkosten-Rechnung):**
  * Monatliche Indexierung der Webseiten (~35.000 Embedding-Tokens pro Update-Lauf): **< 0,10 € / Jahr**
  * Laufende E-Mail-Beantwortung (Ø 16.748 Tokens pro Mail, Standardpreis 1,50 $ / 7,50 $ pro 1M Tokens): **~0,032 € pro Anfrage** (**~97 € bis 194 € API-Kosten pro Jahr** bei 250–500 Mails/Monat)
  * Bei **250 bis 500 Anfragen pro Monat** und einer Reduktion der Bearbeitungszeit von 5,0 auf 1,0 Minute (-80 % im optimierten Betrieb) ergibt sich eine jährliche Zeitersparnis von **200 bis 400 Arbeitsstunden** – das entspricht einer **Netto-Ersparnis von ~5.953 € bis 11.906 € pro Jahr** (konservativ bei 2,5 Min./Mail: **~3.684 € bis 7.368 € pro Jahr**). Details siehe [docs/roi_and_token_analysis.md](docs/roi_and_token_analysis.md).

## 6. Nächste Schritte / Roadmap

* **Standardmäßig auf Englisch antworten (Empfehlung):** Da alle Studiengänge an der KLU auf Englisch unterrichtet werden und die offizielle Hochschulwebseite primär auf Englisch gepflegt ist, empfiehlt es sich, künftig **standardmäßig auf Englisch zu antworten** (mit einem kurzen, freundlichen Hinweis bei deutschsprachigen Anfragen, dass die Beratung für internationale Studiengänge auf Englisch erfolgt). Das vermeidet holprige Übersetzungen englischer Programmbegriffe und sorgt für eine einheitliche Tonalität.
* **Prominente Review-Warnungen & Kopplung:** Interne Prüf- und Wissenslücken-Hinweise (`[Note for Admissions Team...]`) per System-Prompt verpflichtend **ganz oben vor dem E-Mail-Entwurf** platzieren und im `Information Extractor` konsequent an `needs_human_review = true` koppeln.
* **Wissensbasis & Standard-Closing erweitern:** Zentrale Curriculum-PDFs sowie Standort-Basisdaten (Campus-Anschrift) in die Google-Sheets-Steuerungstabelle aufnehmen und Antworten mit einem klaren *Next Step* (Beratungsgespräch/Bewerbungsportal) sowie einer Rückrufnummer abschließen.
* **Modell-Split optimieren:** Einsatz von `gemini-3.5-flash-lite` für den vorgeschalteten `Information Extractor` zur weiteren Senkung der Input-Token-Kosten.
* **Differenzielles Re-Indexing:** Ergänzung des monatlichen Web-Scrapes um einen Content-Hash-Vergleich, damit nur tatsächlich geänderte Webseiten neu vektorisiert werden.
