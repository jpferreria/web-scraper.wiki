# Developer Guide

This guide is designed for developers who wish to modify, extend, or debug the **Lokal Web Scraper** codebase.

---

## 🏗️ Codebase Structure

The repository maintains a simple, flat structure for rapid extension:

*   **`main.py`**: The FastAPI backend. Contains the API routes, headers processing, file-based history logging, and SSRF loopback validation helper.
*   **`scraper.py`**: Clean scraping utilities. Houses BeautifulSoup parser functions that strip `<script>`, `<style>`, and layout boilerplate tags. Connects with local Ollama chat API.
*   **`test_app.py`**: Automated unit test suites. Utilizes standard `unittest` and `unittest.mock` to verify status routes, parsing accuracy, and SSRF restrictions.
*   **`requirements.txt`**: Pin-pointed project dependencies (FastAPI, BeautifulSoup, Uvicorn, Click, HTTPX, Ollama, etc.).
*   **`lokalscraper`**: A standard POSIX shell shortcut to launch the CLI scraper in one command.
*   **`static/`**: Holds frontend assets:
    *   `index.html`: Houses the HTML structure, responsive settings modal markup, and status indicators.
    *   `style.css`: Contains CSS variables, Glassmorphic / Flat theme style overrides, and UI animations.
    *   `app.js`: Connects settings checkboxes, implements SpeechSynthesis, triggers toast notifications, and performs REST fetch calls.

---

## 🔌 API Endpoints Specification

### 1. Model Listing
*   **Endpoint**: `GET /api/models`
*   **Headers (Optional)**: `X-Ollama-Host` (custom host URL)
*   **Response**:
    ```json
    {
      "models": ["gemma2", "llava-phi3:latest"]
    }
    ```

### 2. Status Indicators
*   **Endpoint**: `GET /api/status`
*   **Headers (Optional)**: `X-Ollama-Host` (custom host URL)
*   **Response**:
    ```json
    {
      "ollama": "online",
      "scraper": "online"
    }
    ```

### 3. Page Summarize
*   **Endpoint**: `POST /api/summarize`
*   **Headers (Optional)**: `X-Ollama-Host` (custom host URL)
*   **Payload**:
    ```json
    {
      "url": "https://example.com",
      "model": "gemma2",
      "format": "text"
    }
    ```
*   **Response**:
    ```json
    {
      "url": "https://example.com",
      "title": "Example Domain",
      "model": "gemma2",
      "format": "text",
      "summary": "This website is designated strictly for documentation examples...",
      "raw_text": "Example Domain\n\nThis domain is for use in documentation..."
    }
    ```

### 4. History Queries
*   **Endpoint**: `GET /api/history`
*   **Response**: Returns list of past summarize items (max 50).
*   **Endpoint**: `DELETE /api/history`
*   **Response**: `200 OK` (wipes history database).

---

## 🧪 Testing and Coverage

### Mock-based Testing
Tests are designed to be hermetic and run offline. Mocks are configured for:
*   HTTP external calls (`fetch_page` and network connectivity checks).
*   Local Ollama client integrations (modelling lists, chat generations).
*   Safe DNS checks to bypass external name resolution.

### Execution
Run the unit test suite inside your virtual environment:
```bash
python -m unittest test_app.py
```
To run tests with detailed verbosity:
```bash
python -m unittest -v test_app.py
```
