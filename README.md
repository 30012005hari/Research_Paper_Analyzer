# Research Paper Analyzer

A lightweight **Streamlit** application that extracts text from research paper PDFs (`pdfplumber`), parses structured sections, and generates explanations, equations, architecture breakdowns, comparisons, critiques, flashcards, and runnable implementation code using **Ollama** or optional **Gemini**.

> Looking for the full packaged edition with a prebuilt **Windows EXE (`v1.0.0`)**, optional FastAPI backend, Docker/Render config, and `paperli-ide/`? See [`Paperli-exe`](https://github.com/30012005hari/Paperli-exe) and [`PAPERLI`](https://github.com/30012005hari/PAPERLI).

## Key Modules (`modules/`)
- `pdf_extractor.py` — PDF text extraction via `pdfplumber`
- `section_parser.py` — Paper section detection
- `prompt_engine.py` — Prompt assembly using templates in `prompts/`
- `llm_client.py` & `gemini_client.py` — Local Ollama client & optional Gemini API client
- `code_generator.py` & `project_builder.py` — Starter code & downloadable project generation

## Prompt Templates (`prompts/`)
`architecture`, `chat`, `code_gen`, `comparison`, `critique`, `deployment`, `equations`, `explain`, `flashcards`

## How to Run
```bash
pip install -r requirements.txt
python launcher.py
```
Or run Streamlit directly:
```bash
streamlit run app.py
```
- **Packaging scripts included:** `build_exe.bat` (PyInstaller) and `apk_wrapper/` + `build_apk.sh` (Android wrapper).
- **Dependencies (`requirements.txt`):** `streamlit>=1.30`, `pdfplumber>=0.10`, `requests>=2.31`, `pyyaml>=6.0`.