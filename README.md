# Free AI Resume Parser & Job Finder

A modular, free-to-use tool that parses resumes, extracts skills via NLP, finds global remote jobs (via Jobicy), and ranks them based on semantic similarity using AI embeddings.

## Installation

1. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Download the NLP model:
   ```bash
   python -m spacy download en_core_web_sm
   ```

## Usage

**Web UI:**
```bash
python web_app.py
```
Then open http://127.0.0.1:5000 in your browser.