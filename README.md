# n8n Admissions RAG Assistant

Automatisierter E-Mail-Antwort-Workflow für Studieninteressenten-Anfragen auf Basis von **n8n**, **Pinecone**, **Google Sheets** und **Google Gemini**, der eingehende E-Mails klassifiziert, passende Hochschul-Informationen per Vektorsuche abruft und geprüfte Antwortentwürfe inkl. Programm-Tagging, Quellenangaben und Prüfmarkern direkt in Gmail anlegt.

```mermaid
flowchart LR
    S[Google Sheets<br/>URL-Steuerung durch Team] --> I[n8n Web-Scraper<br/>Monatlicher Scrape & Indexer]
    I --> F[(Pinecone Vector Store<br/>Gemini Embedding 1)]
    A[Gmail Trigger] --> B[Information Extractor<br/>Gemini Chat Model]
    B --> C{Relevante Anfrage?}
    C -- Nein --> D[Ignorieren / Log]
    C -- Ja --> E[AI Agent<br/>Gemini 3.8 Flash]
    E <--> F
    E --> G[Structured Output Parser<br/>Programm-Tag & Review-Flag]
    G --> H[Gmail: Create a Draft<br/>Antwort + Tags + Original + Quellen]
```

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
│   ├── admissions_rag_responder.example.json   # Haupt-Workflow (Trigger bis Gmail-Draft)
│   └── website_pinecone_indexer.example.json   # Google Sheets -> Web-Scrape -> Pinecone
├── prompts/
│   ├── system_prompt_agent.md                  # System Message & Guardrails des AI Agenten
│   └── output_schema.json                      # JSON-Schema für den Structured Output Parser
├── docs/
│   ├── roi_and_token_analysis.md               # Token-Messung, API-Kosten & Zeitersparnis
│   └── knowledge_base_guide.md                 # Redaktions-Anleitung für Google Sheets (Team)
├── .env.example                                # Vorlage für benötigte API-Keys & Sheet-IDs
├── .gitignore                                  # Ausschluss lokaler Exports & Secrets
└── README.md
```

## 3. Projektschritte

### Schritt 1: Wissensbasis ohne Code pflegen (Google Sheets -> Monatlicher Web-Scrape -> Pinecone)

Während statische PDF-Dokumente in klassischen RAG-Setups schnell veralten, nutzt dieser Workflow die **offizielle Hochschul-Webseite als zentrale Source of Truth** und aktualisiert die Vektordatenbank über **monatliche Web-Scrapes**. Das Student Recruitment Team verwaltet alle relevanten Programm-, FAQ- und Gebührenseiten eigenständig in einer **Google Sheets-Steuerungstabelle**, ohne n8n oder Pinecone öffnen zu müssen. In einem eigenen Info-Tab der Tabelle ist eine verständliche Anleitung hinterlegt.

<details>
<summary><strong>Aufbau der Google Sheets-Steuerungstabelle & Team-Anleitung</strong></summary>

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

Der `Gmail Trigger` erkennt neue E-Mails im Postfach. Ein vorgeschalteter `Information Extractor` (gestützt auf ein Gemini-Modell) prüft auf Programm, Hauptthema, Sprache und Sonderfälle, die in jeden Fall noch mal gesondert klassifziert und von einem Mitarbeiter begutachtet werden müssen.

| Attribut (`Attribute Name`) | Datentyp (`Type`) | Pflichtfeld | Beschreibung & erlaubte Werte |
| :--- | :--- | :--- | :--- |
| `study_program` | `String` | Ja | Erkannter KLU-Studiengang (`BScBBA`, `MScGL`, `MScMGT`, `MScBADS`, `MBA` oder `unknown`) |
| `category` | `String` | Ja | Hauptthema der Anfrage (`tuition_and_financing`, `admissions_and_deadlines`, `curriculum_and_tracks`, `general_or_unclear` oder `escalation_human`) |
| `language` | `String` | Ja | Sprache der E-Mail (`en` oder `de`) |
| `needs_human_review` | `Boolean` | Ja | `true` bei Beschwerden, sensiblen Sonderfällen, mehrdeutigen Anfragen oder Fällen, die menschliche Beurteilung erfordern; sonst `false` |

### Schritt 3: RAG-Recherche, Programm-Tagging & Structured Output

Der `AI Agent` (`Gemini 3.8 Flash`) nutzt Pinecone als Tool, um gezielt nach Studieninhalten, Fristen oder Finanzierungsoptionen zu suchen. Ein `Structured Output Parser` erzwingt ein valides JSON-Format mit folgenden Steuerungsfeldern für das Team:

* **`program_tag`:** Kennzeichnet den betroffenen Studiengang (z. B. `[BSc Business Administration]` oder `[MSc Global Logistics]`), sodass die E-Mail im Postfach sofort dem zuständigen **Programmverantwortlichen** zugeordnet oder per Filterregel weitergeleitet werden kann.
* **`needs_human_review`:** Ein dezidierter Prüf-Marker (`true`/`false` bzw. sichtbarer Hinweis im Draft), der komplexe oder kritische Anfragen (z. B. individuelle ECTS-Anrechnung, Visumsfragen, Sonderstipendien oder fehlende Informationen in der Wissensbasis) eindeutig für eine manuelle Detailprüfung durch das Team hervorhebt.

<details>
<summary><strong>Beispiel-Struktur des Gmail-Drafts (Expression-Aufbau)</strong></summary>

Im Node `Create a draft` werden der generierte Antworttext, die internen Steuerungs-Marker (`program_tag` und `needs_human_review`), die ursprüngliche Anfrage zur schnellen Kontrolle sowie die verwendeten Quellen-URLs kombiniert:

```text
{{ $json.output.email_body }}

------------------------------------------------------------------------
[Interner Hinweis] Programm-Tag: {{ $json.output.program_tag }} | Needs Human Review: {{ $json.output.needs_human_review ? 'JA - Bitte prüfen' : 'Nein' }}
Original inquiry (from {{ $('GmailTrigger').first().json.from.text }})
Subject: {{ $('GmailTrigger').first().json.subject }}
------------------------------------------------------------------------

{{ $('GmailTrigger').first().json.text || $('GmailTrigger').first().json.snippet }}

{{ $json.output.sources }}
```

</details>

<details>
<summary><strong>JSON-Schema für den Structured Output Parser</strong></summary>

```json
{
  "type": "object",
  "properties": {
    "subject": {
      "type": "string",
      "description": "Passender E-Mail-Betreff für die Antwort"
    },
    "program_tag": {
      "type": "string",
      "description": "Erkannter Studiengang zur Zuordnung an Programmverantwortliche (z. B. BSc Business Administration, MSc Management, General)"
    },
    "email_body": {
      "type": "string",
      "description": "Höflicher, faktenbasierter Antwortentwurf in der Sprache der Anfrage"
    },
    "sources": {
      "type": "string",
      "description": "Verwendete Quell-URLs aus den Pinecone-Metadaten"
    },
    "needs_human_review": {
      "type": "boolean",
      "description": "Dezidierter Marker (true), wenn eine manuelle Prüfung durch Berater oder Programmverantwortliche erforderlich ist"
    }
  },
  "required": ["subject", "program_tag", "email_body", "sources", "needs_human_review"]
}
```

</details>

## 4. Tools und Tech Stack

* **Workflow-Orchestrierung:** n8n (Self-Hosted via Docker / n8n Cloud)
* **Redaktionelle Wissenssteuerung:** Google Sheets (URL-Verwaltung & Team-Anleitung ohne Code)
* **LLM & Embeddings:** Google Gemini API (`gemini-3.8-flash` für Reasoning/Drafting, `gemini-embedding-001` für Vektoren)
* **Vektordatenbank:** Pinecone (Serverless Index)
* **E-Mail-Integration:** Google Workspace / Gmail API (Trigger, Programm-Tagging & Draft-Erstellung)
* **Monitoring & Kostenkontrolle:** Google AI Studio Usage Dashboard & Google Cloud Billing

## 5. Ergebnisse und Erkenntnisse

* **Webseite als Source of Truth statt statischer PDFs:** Im Unterschied zu einem reinen PDF-Chatbot-Ansatz greift der Workflow direkt auf die Live-Hochschulwebseiten zu und hält den Pinecone-Index über **monatliche Web-Scrapes** aktuell – veraltete Broschüren-Stände werden so vermieden.
* **Self-Service-Pflege durch das Fachteam:** Durch die Entkopplung über Google Sheets kann das Student Recruitment Team neue Studiengänge, Fristen oder FAQ-Seiten eigenständig hinzufügen und aktualisieren, ohne in technische Workflows eingreifen zu müssen.
* **Klare Zuständigkeiten & Human-in-the-Loop:** Durch das automatische **Programm-Tagging** lassen sich Entwürfe direkt den jeweiligen Programmverantwortlichen zuordnen, während der dezidierte **`needs_human_review`-Marker** komplexe Sonderfälle (wie ECTS-Anrechnungen oder individuelle Stipendienvereinbarungen) zuverlässig für eine manuelle Prüfung markiert.
* **Transparenter Token-Verbrauch:** Ein typischer Durchlauf mit zwei Pinecone-Abfragen benötigt ca. **8.300 bis 10.000 Tokens** (~90 % Input-Tokens durch System-Prompt und RAG-Kontext, ~10 % Output-Tokens). Details siehe [docs/roi_and_token_analysis.md](docs/roi_and_token_analysis.md).
* **Hohe Wirtschaftlichkeit:**
  * Monatliche Indexierung der Webseiten (~35.000 Embedding-Tokens pro Update-Lauf): **< 0,01 €**
  * Laufende E-Mail-Beantwortung (10.000 Tokens pro Mail): **~0,01 € bis 0,02 € pro Anfrage** (~58 € bis 115 € API-Kosten pro Jahr bei 250–500 Mails/Monat)
  * Bei **250 bis 500 Anfragen pro Monat** und einer Halbierung der Bearbeitungszeit (von 5 auf 2,5 Minuten) ergibt sich eine jährliche Zeitersparnis von **125 bis 250 Arbeitsstunden** (Netto-Ersparnis von **~3.770 € bis 7.545 € pro Jahr**).

## 6. Nächste Schritte / Roadmap

* **Modell-Split optimieren:** Einsatz von `gemini-3.5-flash-lite` für den vorgeschalteten `Information Extractor` zur weiteren Senkung der Input-Token-Kosten.
* **Differenzielles Re-Indexing:** Ergänzung des monatlichen Web-Scrapes um einen Content-Hash-Vergleich, damit nur tatsächlich geänderte Webseiten neu vektorisiert werden.
* **HTML-Formatierung & Gmail-Labels:** Umstellung des Gmail-Drafts auf sauberes HTML mit visuell abgesetzter Info-Box für das Programm-Tagging und automatischer Zuweisung von Gmail-Labels auf Basis des `program_tag`-Feldes.