# Force AI to Follow TDD - AI Assisted Development You Can Actually Trust

Build apps with Codex (or any other agent) using Test-Driven Development (TDD).

## 🎥 Video Tutorial

This repository contains the source code and starter files from my Python Simplified video tutorial, where we make OpenAI Codex follow Test Driven Development (TDD) and build an entire application with just ONE prompt!

<a href="https://youtu.be/YMGPttdQF8U" target="_blank"><img width="600" alt="AI Coding You Can Actually Trust" src="./thumbnail.png"/></a>

## Repository Files

- `starter_files/` — everything you need before prompting Codex.
- `complete_code/` — the completed application and tests.

The `AGENTS.md` file contains **reusable TDD instructions** and **doesn't change from project to project**. The remaining starter files are specific to each project - you'd have to adjust `SPEC.md`, `requirements.txt`, `wireframe.png`, and `PROMPT.md` based on your project needs.

## Starter Files Explained

- `AGENTS.md` — instructions that Codex must follow to develop using TDD.
- `SPEC.md` — what the application should do and how it should behave.
- `PROMPT.md` — the initial prompt we send to Codex.
- `wireframe.png` — a visual reference for the application's layout.
- `requirements.txt` — the Python packages needed for the project.

**Remember:** `AGENTS.md` is universal and reusable across different projects.

## Try It Yourself
### 1. Set Up Your Environment

I'm using WSL (Linux) inside VS Code with Conda installed.

Open `starter_files` in VS Code and run the following commands in your terminal:

```bash
conda create -n tdd_env python=3.12
conda activate tdd_env
pip install -r requirements.txt
python -m playwright install --with-deps chromium
```

I recommend setting up the environment manually to avoid inconsistent or incorrect installations.
<br>
Also, install Codex if you don't have it already:

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

### 2. Initialize Git

```bash
git init
git add .
git commit -m "Initialize TDD Workflow"
```

This allows us to track every step of the TDD process.

### 3. Build the App with Codex

```bash
codex
```

Copy the contents of `PROMPT.md` and send them to Codex.

Codex will build the entire application autonomously, following the TDD rules in `AGENTS.md` and the project requirements in `SPEC.md`.

### 4. Run the Tests

We use two types of tests:

- **Backend tests (pytest):** Test the registration logic on the server.
- **Browser tests (Playwright):** Test how the application behaves in a real Chromium browser.

Run all automated tests:

```bash
python -m pytest -v
```

To watch the browser tests in action, run:

```bash
python -m pytest tests/test_browser.py -v --headed
```

To see the TDD development history:

```bash
git log --oneline --reverse
```

### 5. Launch the App

```bash
python -m flask run
```

Open http://127.0.0.1:5000 in your browser.
