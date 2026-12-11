# Document AI Assistant

A chatbot that answers questions about one PDF or TXT file. Built with Python, Streamlit and OpenRouter.

## How it works

1. You upload a file.
2. The app extracts its text (PyPDF for PDFs) and keeps it in session state.
3. The text and your question are sent to an AI model through OpenRouter.
4. The model gives a summary and answers using the document.

## Files

| File | Purpose |
| --- | --- |
| `app.py` | The whole application |
| `requirements.txt` | Python packages |
| `.env` | Your API key (keep private) |
| `.gitignore` | Stops `.env` being uploaded to Git |

## Setup in Antigravity

1. Install [Python](https://www.python.org/downloads/) 3.10 or newer. On Windows, tick **Add Python to PATH**.
2. Install **Antigravity IDE** from https://antigravity.google/download and sign in.
3. Extract the zip, then choose **File → Open Folder** and pick `document-chatbot`.
4. Check that `.env` has your [OpenRouter key](https://openrouter.ai/keys).
5. Open **Terminal → New Terminal** and run:
   ```
   pip install -r requirements.txt
   python -m streamlit run app.py
   ```
6. The app opens at http://localhost:8501. Press `Ctrl+C` to stop it.

If `python` or `pip` is not found on Windows, use `py -m pip` and `py -m streamlit`.

## Limitations

- Scanned (image-only) PDFs are not supported.
- Only the first 100,000 characters are used.
- The model can still make mistakes.
- Do not upload private documents; the text is sent to an online AI service.

## Credit

Adapted from [AI-PDF-Assistant-Pro](https://github.com/ypranit/AI-PDF-Assistant-Pro) by ypranit.
