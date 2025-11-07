# Python Tutorial (Your Personal Course)

Welcome! This repo is structured as a full-time, self-paced Python course where **each folder is a lesson**, and the `projects/` folder contains **mini projects** to practice what you learn.

## Contents

- `00-setup` – install Python, set up Git + VS Code, create a virtual environment
- `01-basics` – variables, types, input, print
- `02-control-flow` – `if/elif/else`, `while`, `for`, boolean logic
- `03-functions` – defining functions, arguments, returns, docstrings
- `04-data-structures` – lists, tuples, sets, dicts, comprehensions
- `05-oop` – classes, objects, methods, inheritance, dataclasses
- `06-modules-and-packages` – imports, `__init__`, venvs
- `07-files-and-io` – reading/writing files, paths
- `08-error-handling` – exceptions, `try/except/else/finally`, custom exceptions
- `09-virtual-environments` – `venv`, `pip`, `requirements.txt`
- `10-testing` – pytest basics, assertions, fixtures
- `11-packaging-and-publishing` – `pyproject.toml`, build & publish to TestPyPI
- `projects/` – mini apps: calculator-cli, todo-cli

## Quickstart

```bash
# clone your repo (after you create it on GitHub)
git clone https://github.com/<your-username>/python-tutorial.git
cd python-tutorial

# create a virtual environment
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

# install dev tools
pip install -r requirements.txt
```

## Suggested Study Workflow

1. Pick a lesson folder (e.g., `02-control-flow`) and open the `README.md` inside.
2. Complete the exercises.
3. Commit your progress on a **feature branch** (example: `lesson/02-control-flow`).
4. Open a Pull Request and link it to the lesson Issue on your Project board.
5. When finished, merge and move the card to **Done**.

## Project Board

Create a **GitHub Project** (v2) and add these default fields:
- **Status**: `To do` → `In progress` → `Review` → `Done`
- **Type**: `Lesson`, `Project`, `Exercise`
- **Difficulty**: `Beginner`, `Intermediate`

Then create Issues for each lesson and project, and add them to the board. Link branches/PRs to the Issues.

## Commit Message Convention

Use short, present-tense messages:

```
lesson: add while-loop examples
tests: add basic pytest for calculator
project(todo): implement add/list commands
```

## How to Run Tests

```bash
pytest -q
```

---

Happy learning! 🎉
