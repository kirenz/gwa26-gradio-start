# Startprojekt: der Agent als App mit Gradio

Generative AI & Web Analytics, Termin 11. Das Projekt enthält einen fertigen Agenten für die Rösterei Morgenrot (erfundenes Beispiel), den Ordner `gradio_lernen` mit drei leeren Lerndateien und die leere Datei `app.py`. Den Code für alle vier Dateien holen Sie aus den Folien. Im Termin entsteht daraus eine App im Browser.

## Inhalt

```text
gwa26-gradio-start/
├── AGENTS.md            Regeln für den Agenten
├── daten/kampagne.csv   Werbezahlen von Morgenrot
├── app.py               leer, hier entsteht die App mit dem Agenten
├── gradio_lernen/       hallo.py, kennzahlen.py, chat.py, leer für die Übungen
├── kontext/             Unternehmen und Zielgruppe
├── my_agent/
│   ├── .env.example     Vorlage für den API-Schlüssel
│   ├── agent.py         root_agent
│   └── tools.py         Werkzeuge kennzahlen und feiertage
└── pyproject.toml       Python 3.13, google-adk, gradio, python-dotenv
```

## Einrichten

Voraussetzungen: ein GitHub-Konto, Git, uv und VS Code sind eingerichtet. In der Antigravity IDE sind alle Schritte gleich.

1. Oben rechts auf dieser Seite **Use this template**, dann **Create a new repository** wählen.
2. Als Namen `gwa26-gradio-<nachname>` eingeben, **Private** wählen und **Create repository** klicken.
3. Im neuen Repository **Code** klicken und die HTTPS-Adresse kopieren.
4. In VS Code die Befehlspalette öffnen: `Strg + Shift + P`, auf dem Mac `Cmd + Shift + P`. `Git: Clone` eintippen, Enter, die Adresse einfügen, Enter.
5. Im Dialog den Ordner **Dokumente** wählen und **Select as Repository Destination** klicken.
6. Auf die Frage unten rechts **Open** klicken. VS Code öffnet den Projektordner.
7. Über die Befehlspalette **Terminal: Create New Terminal** wählen. Das Terminal startet im Projektordner. Alle Pakete installieren:

   ```bash
   uv sync
   ```

8. Die Python-Umgebung des Projekts im Terminal aktivieren.

   Mac:

   ```bash
   source .venv/bin/activate
   ```

   Windows (PowerShell):

   ```powershell
   .venv\Scripts\Activate.ps1
   ```

   Meldet Windows `running scripts is disabled`, zuerst diesen Befehl ausführen und dann erneut aktivieren:

   ```powershell
   Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned -Force
   ```

   Danach steht `(gwa26-gradio)` vor der Eingabezeile.

9. In der Befehlspalette **Python: Select Interpreter** wählen und den Eintrag mit `.venv` anklicken. Neue Terminals nutzen die Umgebung dann selbst.

   **Prüfen:** Dieser Befehl gibt eine Versionsnummer aus, zum Beispiel `6.33.1`:

   ```bash
   uv run python -c "import gradio; print(gradio.__version__)"
   ```

10. Im Explorer Rechtsklick auf `my_agent`, **New File**, Name `.env`. Diese zwei Zeilen einfügen:

   ```text
   GOOGLE_GENAI_USE_VERTEXAI=FALSE
   GOOGLE_API_KEY=hier-Ihren-Schluessel-einfuegen
   ```

11. Den Platzhalter durch den eigenen Gemini-Schlüssel aus [Google AI Studio](https://aistudio.google.com/apikey) ersetzen. Speichern.

## Die Apps starten

Im Terminal von VS Code, im Projektordner. Die Adresse ist jeweils http://127.0.0.1:7860, beenden mit `Strg + C` (Mac: `control + C`).

```bash
uv run gradio gradio_lernen/hallo.py
uv run gradio gradio_lernen/kennzahlen.py
uv run gradio gradio_lernen/chat.py
uv run gradio app.py
```

Jede Zeile startet eine App, also immer nur eine davon ausführen.

Optional: `uv run adk web` öffnet denselben Agenten in der Testoberfläche von ADK. Er antwortet dort auf die Frage „Welcher Kanal ist günstiger je Reservierung?“.

> **Warnung:** Die Datei `my_agent/.env` enthält den Schlüssel. Sie steht in `.gitignore` und kommt nie in ein Commit.
