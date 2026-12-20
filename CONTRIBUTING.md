# Contributing to FACELOG

Thanks for your interest in improving FACELOG. This guide covers the local workflow.

## Ground rules

- **Never commit face images or databases.** `student_faces/` and `attendance.db` are git-ignored; keep it that way. Use photos of yourself, or of people who have agreed, for testing, and keep them out of issues, pull requests and screenshots.
- Keep pull requests focused: one fix or feature per PR.
- Don't commit secrets or `.env` files. Add new variable names to `.env.example` instead.

## Local setup

1. Fork the repository and clone your fork.
2. Install the backend and frontend dependencies as described in the [README](README.md#installation).
3. Create a branch from `main`:

   ```bash
   git checkout -b fix/short-description
   ```

4. Run both parts from the repository root:

   ```bash
   python app.py     # Flask API on http://localhost:5000
   npm run dev       # Vite dev server on http://localhost:8080
   ```

## Before you open a pull request

- Frontend: `npm run lint` and `npm run build` pass.
- Backend: `python -m py_compile app.py` passes, and you have exercised any endpoint you changed (for example with `curl`).
- If you change an API route or its parameters, update the API reference in `README.md` and, if the frontend uses it, `src/lib/api.ts`.
- If you add a Python dependency, mention it in the README's installation section.

## Commit messages

Use short, descriptive messages, ideally in the [Conventional Commits](https://www.conventionalcommits.org/) style, e.g. `fix: handle missing image in recognize` or `docs: update API table`.

## Reporting bugs and requesting features

Use the issue templates under **Issues → New issue**. For bugs, include your OS, Python and Node versions, the steps to reproduce, and the full error from the Flask terminal or browser console (with any personal data removed).
