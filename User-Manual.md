# User Manual

This manual explains how to install, run, configure, and use all the visual features of the **Lokal Web Scraper** application.

---

## 🚀 Getting Started

### Prerequisites
Make sure you have the following installed on your machine:
*   **Python 3.10+** (with virtual environment capability)
*   **Ollama Desktop** (running in the background). Download from [ollama.com](https://ollama.com).

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/jpferreria/web-scraper.git
   cd web-scraper
   ```
2. Set up the virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```
3. Pull a compatible model:
   ```bash
   ollama pull gemma2
   ```

---

## 🖥️ Running the Application

### Running the Web Server
Launch the FastAPI web server from the repository root:
```bash
.venv/bin/uvicorn main:app --port 8000 --host 127.0.0.1 --reload
```
Once running, open your web browser to [http://127.0.0.1:8000](http://127.0.0.1:8000).

### Running the Command Line Interface (CLI)
You can run the python scraper script directly in your terminal:
```bash
./scraper.py https://example.com --model gemma2 --format text
```
Alternatively, use the shell shortcut:
```bash
./lokalscraper https://example.com
```

---

## 🎨 User Interface & Features

### ⚙️ Settings Modal
Click the **Gear** icon in the top-right corner to open the Settings Modal. It contains the following configurations:
1.  **Color Mode (Light/Dark)**: Easily toggle between Light and Dark interface colors. Dark mode uses rich obsidian violet tones; Light mode uses crisp slate white tones.
2.  **Interface Style (Glassmorphic/Flat)**:
    *   **Glassmorphic Design**: An elegant translucent design utilizing backdrop blur filters and gradients.
    *   **Flat Design**: A minimal, high-contrast, flat style that swaps translucent glass panels with solid containers and classic drop shadows.
3.  **Ollama Host URL**: Input a custom local or remote Ollama endpoint (e.g., `http://192.168.1.100:11434` if running Ollama on a local server). If left empty, it defaults to `http://localhost:11434`.
4.  **Storage Management**: Wipe all saved history records from your local storage database.

### 📢 Text-to-Speech Summaries
Once a summary is successfully generated, a **Speak** button appears in the top-right corner of the result box.
*   Clicking **Speak** reads the text out loud using the browser's native Web Speech Synthesis API.
*   The button transitions to a pulsing **Stop** button, which allows you to cancel the speech output at any point.

### 🕒 Persistent Search History
The right-hand panel logs all successfully scraped domains.
*   Each history item shows the scraped title, target URL, and timestamp.
*   Clicking on a history card instantly restores the cached summary and text contents in the result window without needing to scrape the page again.
*   Delete individual entries by clicking the trash-can icon on each history item.
