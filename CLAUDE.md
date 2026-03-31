# Portfolio & Apps — Universal Guidelines

## About This Workspace
This folder contains a mix of:
- **Learning/practice projects** — for skill building and exploration
- **Portfolio projects** — production-quality work meant to be shared and showcased

Each project lives in its own subfolder. Treat portfolio projects to a higher standard than practice ones.

## Project Structure
- Every project gets its own subfolder (e.g., `project-name/`)
- Each project should have its own `README.md` explaining what it does and how to run it
- Keep a clean separation between projects — no shared code across project folders

## Tech Stack Defaults
- **Web apps**: React (frontend), Node.js/Express or Python/FastAPI (backend)
- **Mobile apps**: React Native (works for both iOS and Android)
- **AI/ML features**: Python with appropriate libraries
- **Database**: PostgreSQL for production projects, SQLite for practice projects
- Always choose well-supported, widely-used libraries over niche ones

## Code Quality Standards
- Write clean, readable code — prioritize clarity over cleverness
- Use meaningful variable and function names
- Keep functions small and focused on one task
- For portfolio projects, aim for production-quality code structure

## Security
- Never hardcode API keys, passwords, or secrets in code
- Always use `.env` files for secrets and add `.env` to `.gitignore`
- Never commit sensitive data to GitHub

## Git & GitHub Workflow
- Commit often with clear, descriptive messages (e.g., `add login page`, `fix navbar alignment`)
- Each project subfolder is part of the same Git repo (this folder)
- Push to GitHub regularly, especially after completing a meaningful feature
- Standard push workflow:
  ```bash
  git add .
  git commit -m "your message"
  git push
  ```

## .gitignore Defaults
Always ignore the following in every project:
- `.env` — secrets and environment variables
- `node_modules/` — JavaScript dependencies
- `__pycache__/`, `.venv/` — Python artifacts
- `.DS_Store` — macOS system files
- `*.log` — log files

## README Requirements (Portfolio Projects)
Every portfolio project must have a `README.md` with:
- What the project does (1-2 sentences)
- Tech stack used
- How to install and run it
- Screenshots or demo link (if available)

## Practice vs Portfolio Label
At the top of each project's `README.md`, indicate:
- `[PRACTICE]` — learning project, work in progress
- `[PORTFOLIO]` — production-quality, shareable work
