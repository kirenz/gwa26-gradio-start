# Startprojekt: der Agent als App mit Gradio

Generative AI & Web Analytics, Termin 11. Das Projekt enthält einen fertigen Agenten für die Rösterei Morgenrot (erfundenes Beispiel) und den Ordner `gradio_lernen` für die Lerndateien. Im Termin entsteht daraus eine App im Browser.

## Inhalt

```text
gwa26-gradio-start/
├── AGENTS.md            Regeln für den Agenten
├── daten/kampagne.csv   Werbezahlen von Morgenrot
├── gradio_lernen/       hier entstehen hallo.py, kennzahlen.py, chat.py
├── kontext/             Unternehmen und Zielgruppe
├── my_agent/
│   ├── .env.example     Vorlage für den API-Schlüssel
│   ├── agent.py         root_agent
│   └── tools.py         Werkzeuge kennzahlen und feiertage
└── pyproject.toml       Python 3.13, google-adk, gradio, python-dotenv
```

## Einrichten

Voraussetzungen: ein GitHub-Konto, Git, uv und eine IDE (Antigravity oder VS Code) sind eingerichtet.

1. Oben rechts auf dieser Seite **Use this template**, dann **Create a new repository** wählen.
2. Als Namen `gwa26-gradio-<nachname>` eingeben, **Private** wählen und **Create repository** klicken.
3. Im neuen Repository **Code** klicken und die HTTPS-Adresse kopieren.
4. In der IDE ein Terminal öffnen und in den Ordner Dokumente wechseln.

   Mac:

   ```bash
   cd ~/Documents
   ```

   Windows (PowerShell):

   ```powershell
   cd ([Environment]::GetFolderPath("MyDocuments"))
   ```

5. Das eigene Repository klonen (Adresse aus Schritt 3 einfügen):

   ```bash
   git clone https://github.com/<konto>/gwa26-gradio-<nachname>.git
   ```

6. In der IDE **File → Open Folder** wählen und den neuen Ordner öffnen. Das Terminal der IDE steht danach in diesem Ordner.
7. Alle Pakete installieren:

   ```bash
   uv sync
   ```

8. Die Vorlage für den Schlüssel kopieren.

   Mac:

   ```bash
   cp my_agent/.env.example my_agent/.env
   ```

   Windows (PowerShell):

   ```powershell
   copy my_agent\.env.example my_agent\.env
   ```

9. `my_agent/.env` öffnen und den eigenen Gemini-Schlüssel aus [Google AI Studio](https://aistudio.google.com/apikey) eintragen. Speichern.

**Prüfen:** Dieser Befehl gibt eine Versionsnummer aus, zum Beispiel `6.33.1`:

```bash
uv run python -c "import gradio; print(gradio.__version__)"
```

Der Agent antwortet in `uv run adk web` auf die Frage „Welcher Kanal ist günstiger je Reservierung?“.

> **Warnung:** Die Datei `my_agent/.env` enthält den Schlüssel. Sie steht in `.gitignore` und kommt nie in ein Commit.
