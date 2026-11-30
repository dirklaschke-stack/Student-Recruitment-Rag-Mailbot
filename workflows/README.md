# Setup & Konfiguration der n8n-Workflows

Dieser Ordner enthält die beiden anonymisierten n8n-Workflow-Vorlagen für den Student Recruitment RAG E-Mail-Assistenten:

* `recruitment_rag_responder.json` – Klassifiziert eingehende Studieninteressenten-Anfragen in Gmail, ruft programmspezifisches Wissen aus Pinecone ab und erstellt zweisprachige Antwortentwürfe inklusive Postfach-Labeling.
* `website_pinecone_indexer.json` – Scrapt aktive Programmseiten aus einer Google-Sheets-Liste über Firecrawl, zerlegt den Inhalt in Chunks und indexiert die Embeddings in die jeweiligen Pinecone-Namespaces.

---

## 1. Allgemeine Hinweise zu den Vorlagen

Beide JSON-Dateien wurden für die Veröffentlichung bereinigt:
* **Instanz- und Webhook-IDs** (`meta.instanceId`, `webhookId`) wurden entfernt.
* **Credential-IDs, Google-Sheets-IDs, Pinecone-Host-URL und Gmail-Label-IDs** wurden durch `<YOUR_...>`-Platzhalter ersetzt.
* **`pinData`** ist leer (`{}`), sodass keine realen Testdaten enthalten sind.

### Import in n8n
1. Öffne deine n8n-Instanz und erstelle jeweils einen neuen Workflow.
2. Wähle oben rechts das **Drei-Punkte-Menü (`...`)** → **Import from File**.
3. Importiere nacheinander `website_pinecone_indexer.json` und `recruitment_rag_responder.json`.

---

## 2. Setup: `website_pinecone_indexer.json` (Knowledge Base Indexer)

Dieser Workflow sollte zuerst eingerichtet und ausgeführt werden, damit die Vektordatenbank vor dem ersten E-Mail-Durchlauf befüllt ist.

### Credentials verknüpfen
* **Google Sheets OAuth2:** In `GetUrlAndProgramCode` und `UpdateIndexDate`
* **Pinecone API:** In `DeleteNameSpaceInPincone` und `InsertScrapeResultInPincone`
* **Firecrawl API (`HTTP Header Auth`):** In `FirecrawlScrape` (`Authorization: Bearer <FIRECRAWL_API_KEY>`)
* **Google Gemini (PaLM) API:** In `EmbeddingsGoogleGemini1`

### Konfiguration anpassen
1. **Google Sheet vorbereiten (`GetUrlAndProgramCode` & `UpdateIndexDate`):**
   * Ersetze `<YOUR_GOOGLE_SHEET_ID>` bzw. wähle dein eigenes Spreadsheet im Tabellenblatt `URLs` aus.
   * Erforderliche Spalten im Sheet: `active` (Boolean `TRUE`/`FALSE`), `program_code` (z. B. `BScBBA`, `MScGL`, `MScMGT`, `MScBADS`, `MBA`), `url` und `last_indexed`.
2. **Pinecone-Host-URL setzen (`DeleteNameSpaceInPincone`):**
   * Ersetze `https://<YOUR_PINECONE_INDEX_HOST>/vectors/delete` durch die Host-URL deines Pinecone-Indexes.
   * *Hinweis zur Logik:* Der Node leert vor dem Einfügen den gesamten Namespace `prog-<program_code>`. Falls mehrere aktive Zeilen denselben `program_code` verwenden, wird der Namespace bei jedem Durchlauf neu aufgebaut.
3. **Pinecone-Index prüfen (`InsertScrapeResultInPincone`):**
   * Stelle sicher, dass der Index `campus-recruitment-web` (oder dein eigener Index-Name) existiert und zur Embedding-Dimension von `gemini-embedding-001` passt.

---

## 3. Setup: `recruitment_rag_responder.json` (Mail-Assistent)

### Credentials verknüpfen
* **Gmail OAuth2:** In `GmailTrigger`, `Create a draft` sowie allen `AddLabel*`-Nodes
* **Google Gemini (PaLM) API:** In `LLMGemini3.8.Flash`, `LLMGemini3.8.Flash1` und `LLMEmbeddingGemini-embedding-001`
* **Pinecone API:** In allen fünf Retrieval-Tools (`search_bscbba`, `search_mscmgt`, `search_mscgl`, `search_mscbads`, `search_mba`)

### Konfiguration anpassen
1. **Pinecone-Index & Namespaces abgleichen:**
   * Prüfe in allen fünf `search_*`-Nodes, ob der Index-Name (`campus-recruitment-web`) und die Namespaces (`prog-bscbba`, `prog-mscmgt`, `prog-mscgl`, `prog-mscbads`, `prog-mba`) mit dem Indexer-Workflow übereinstimmen.
2. **Gmail-Label-IDs ersetzen:**
   * Öffne die sieben Labeling-Nodes und wähle im Dropdown das jeweilige Label deines Postfachs aus (ersetzt die Platzhalter `<LABEL_ID_...>`):
     * `AddLabelBScBBA` → `<LABEL_ID_BSCBBA>`
     * `AddLabelMScMGT` → `<LABEL_ID_MSCMGT>`
     * `AddLabelMScGL` → `<LABEL_ID_MSCGL>`
     * `AddLabelMScBADS` → `<LABEL_ID_MSCBADS>`
     * `AddLabelMBA` → `<LABEL_ID_MBA>`
     * `AddLabelUnknown` → `<LABEL_ID_UNKNOWN>`
     * `AddlabelNeedsHumanReview` → `<LABEL_ID_HUMAN_REVIEW>`
3. **Suchfilter im `GmailTrigger` anpassen:**
   * Standardmäßig filtert der Trigger nach `subject:"KLU Test"`. Passe den Filter für den Produktivbetrieb an (z. B. `in:inbox -from:me`) oder entferne ihn.

---

## 4. Empfohlener Testablauf

1. Führe `website_pinecone_indexer.json` einmal manuell aus und prüfe, ob im Google Sheet unter `last_indexed` ein Zeitstempel eingetragen wurde.
2. Sende eine Test-E-Mail mit dem Betreff `KLU Test` und einer Frage zu einem Studiengang an das verbundene Gmail-Postfach.
3. Starte `recruitment_rag_responder.json` und prüfe in Gmail, ob ein Antwortentwurf im Ordner **Entwürfe** angelegt und der Thread korrekt gelabelt wurde.