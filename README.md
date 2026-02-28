# Python-Roadmap
Complete python in just 30 days

# 🐍 30-Day Python Learning Plan

> A complete beginner's roadmap to practical Python skills — from zero to your first real projects in 30 days.

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)
![Python](https://img.shields.io/badge/python-3.10%2B-blue?logo=python&logoColor=white)
![Level](https://img.shields.io/badge/level-beginner-orange)
![Projects](https://img.shields.io/badge/mini--projects-5%2B-purple)
![Last Updated](https://img.shields.io/badge/updated-2026-lightgrey)

---

## 📋 Table of Contents

- [About the Project](#about-the-project)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Curriculum Overview](#curriculum-overview)
- [Usage Examples](#usage-examples)
- [Architecture / Design Overview](#architecture--design-overview)
- [Configuration and Environment Variables](#configuration-and-environment-variables)
- [Testing Guide](#testing-guide)
- [Deployment Steps](#deployment-steps)
- [API Reference](#api-reference)
- [Contributing](#contributing)
- [Code of Conduct](#code-of-conduct)
- [License](#license)
- [Contact & Authors](#contact--authors)

---

## About the Project

The **30-Day Python Learning Plan** is a structured, self-paced curriculum for absolute beginners with zero programming experience. Each day introduces 1–2 core concepts paired with hands-on exercises, so you build real, practical skills — not just theoretical knowledge.

By **Day 30**, you will have:
- Completed **5+ mini-projects** (guessing game, to-do manager, weather CLI, expense tracker, and a capstone app)
- Built a **GitHub portfolio** with working code
- Gained the foundation to pursue any intermediate Python path (data analysis, web dev, automation, and more)

**Daily commitment:** 1–2 hours per day · **Total duration:** 30 days · **Cost:** Free

---

## Features

| Feature | Status |
|---|---|
| Day-by-day structured topic progression | ✅ Complete |
| Weekly mini-projects with full specifications | ✅ Complete |
| Self-assessment prompts per week | ✅ Complete |
| Curated free resource list (docs, videos, exercises) | ✅ Complete |
| Capstone project options (5 choices) | ✅ Complete |
| Post-Day 30 intermediate learning paths (5 tracks) | ✅ Complete |
| 30-day completion checklist | ✅ Complete |
| Project structure and GitHub deployment guide | ✅ Complete |
| Interactive coding exercises | 🔜 Planned |
| Progress tracker web app | 🔜 Planned |
| Community forum / Discord integration | 🔜 Planned |

---

## Prerequisites

Before starting Day 1, make sure you have the following installed:

| Requirement | Version | Notes |
|---|---|---|
| [Python](https://python.org/downloads) | 3.10+ | Use the latest stable release |
| [VS Code](https://code.visualstudio.com) | Any | Recommended editor |
| VS Code Python Extension | Any | Install from VS Code marketplace |
| pip | Bundled with Python | Package installer |
| Git | 2.x+ | Required for Day 30 deployment |
| GitHub account | — | Free account at [github.com](https://github.com) |

> **Note:** All tools are free. A browser-based alternative (no install needed) is available at [replit.com](https://replit.com).

---



## Quick Start

### Run your first Python script
```bash
python hello.py
```
```python
# hello.py
print("Hello, World!")
print("Welcome to the 30-Day Python Learning Plan!")
```

### Project folder structure
```
30-day-python-plan/
├── week1/          # Syntax, Variables & Data Types (Days 1–7)
├── week2/          # Control Flow, Functions & Modules (Days 8–14)
├── week3/          # Data Structures, File I/O & Error Handling (Days 15–21)
├── week4/          # Libraries & Real-World Python (Days 22–28)
├── capstone/       # Day 29–30 Capstone Project
├── data/           # Shared data files (JSON, .txt)
├── README.md
└── requirements.txt
```

---

## Curriculum Overview

### Week 1: Foundations — Syntax, Variables & Data Types (Days 1–7)

| Day | Topic | Time |
|---|---|---|
| Day 1 | Python Setup & Hello World | 1 hr |
| Day 2 | Variables & Data Types | 1 hr |
| Day 3 | String Operations | 1.5 hr |
| Day 4 | Numbers & Math | 1 hr |
| Day 5 | User Input & Type Conversion | 1.5 hr |
| Day 6 | Comparison & Logical Operators | 1 hr |
| Day 7 | **Mini-Project:** Personal Info Calculator | 2 hr |

### Week 2: Control Flow, Functions & Modules (Days 8–14)

| Day | Topic | Time |
|---|---|---|
| Day 8 | if / elif / else | 1 hr |
| Day 9 | while Loops | 1.5 hr |
| Day 10 | for Loops & range() | 1.5 hr |
| Day 11 | Defining Functions | 1.5 hr |
| Day 12 | Function Arguments & Defaults | 1.5 hr |
| Day 13 | Importing Modules | 1 hr |
| Day 14 | **Mini-Project:** Number Guessing Game | 2 hr |

### Week 3: Data Structures, File I/O & Error Handling (Days 15–21)

| Day | Topic | Time |
|---|---|---|
| Day 15 | Lists | 1.5 hr |
| Day 16 | Tuples & Sets | 1 hr |
| Day 17 | Dictionaries | 1.5 hr |
| Day 18 | List Comprehensions | 1.5 hr |
| Day 19 | File Reading & Writing | 1.5 hr |
| Day 20 | Error Handling (try/except) | 1.5 hr |
| Day 21 | **Mini-Project:** To-Do List Manager | 2 hr |

### Week 4: Libraries & Real-World Python (Days 22–28)

| Day | Topic | Time |
|---|---|---|
| Day 22 | Working with JSON | 1.5 hr |
| Day 23 | datetime Module | 1.5 hr |
| Day 24 | requests Library | 2 hr |
| Day 25 | **Mini-App:** Weather CLI | 2 hr |
| Day 26 | **Mini-App:** Expense Tracker | 2 hr |
| Day 27 | **Mini-App:** Quote of the Day | 2 hr |
| Day 28 | Code Review & Refactoring | 1.5 hr |

### Days 29–30: Capstone Project

| Project | Skills Used |
|---|---|
| Personal Budget App | File I/O, JSON, datetime, dicts |
| Study Flashcard Quiz | File I/O, lists, functions, loops |
| News Headline Fetcher | requests, JSON, file I/O |
| Password Generator & Vault | random, string, JSON, dicts |
| Workout Log | datetime, file I/O, lists, JSON |

---

## Usage Examples

### Week 1 — Variables and f-strings
```python
name = input("What is your name? ")
birth_year = int(input("What year were you born? "))
height_cm = float(input("What is your height in cm? "))

age = 2026 - birth_year
height_inches = height_cm / 2.54
feet = int(height_inches // 12)
inches = round(height_inches % 12)

print(f"Hello, {name}! You are {age} years old and {feet}'{inches}\" tall.")
```

### Week 2 — Functions and loops
```python
import random

def play_guessing_game():
    secret = random.randint(1, 100)
    attempts = 0

    while True:
        guess = int(input("Guess a number (1-100): "))
        attempts += 1
        if guess < secret:
            print("Too low! Try again.")
        elif guess > secret:
            print("Too high! Try again.")
        else:
            print(f"Correct! You got it in {attempts} attempts.")
            break

play_guessing_game()
```

### Week 4 — Fetching live weather data
```python
import requests

def get_weather(city: str) -> None:
    url = f"https://wttr.in/{city}?format=j1"
    try:
        response = requests.get(url, timeout=5)
        response.raise_for_status()
        data = response.json()
        temp_c = data["current_condition"][0]["temp_C"]
        desc = data["current_condition"][0]["weatherDesc"][0]["value"]
        print(f"Weather in {city}: {desc}, {temp_c}°C")
    except requests.RequestException as e:
        print(f"Could not fetch weather: {e}")

get_weather("Bengaluru")
```

---

## Architecture / Design Overview

This curriculum follows a **spiral learning** design — concepts are introduced simply and revisited with increasing complexity:
```
Week 1 ──► Primitives & I/O
              │
Week 2 ──► Control Flow + Functions
              │
Week 3 ──► Data Structures + File I/O + Error Handling
              │
Week 4 ──► External Libraries + API Integration
              │
Days 29–30 ► Capstone Project (applies all skills end-to-end)
              │
Post-30 ───► 5 Intermediate Learning Tracks
```

**Daily structure (1–2 hours):**
1. **Read** — Study the day's topic (15–30 min)
2. **Code** — Follow along with examples (20–30 min)
3. **Practice** — Complete hands-on exercise (20–40 min)
4. **Review** — Reflect and note questions (5–10 min)

---

## Configuration and Environment Variables

For Week 4 projects that use external APIs, set API keys as environment variables. **Never hard-code secrets in source files.**

### `.env` file
```env
OPENWEATHERMAP_API_KEY=your_api_key_here
NEWS_API_KEY=your_api_key_here
```

### Loading in Python
```python
import os

api_key = os.getenv("OPENWEATHERMAP_API_KEY")
if not api_key:
    raise EnvironmentError("API key not set. Check your .env file.")
```

> **Tip:** The Day 25 Weather CLI can use the [Open-Meteo API](https://open-meteo.com) — no API key required.

---

## Testing Guide

### Run all tests
```bash
python -m unittest discover -s tests/
```

### Example unit test
```python
# tests/test_week2.py
import unittest
from week2.guessing_game import check_guess

class TestGuessingGame(unittest.TestCase):
    def test_correct_guess(self):
        self.assertEqual(check_guess(42, 42), "correct")

    def test_too_low(self):
        self.assertEqual(check_guess(20, 42), "too_low")

    def test_too_high(self):
        self.assertEqual(check_guess(80, 42), "too_high")

if __name__ == "__main__":
    unittest.main()
```

### Manual testing checklist

- **Week 1:** Run the Personal Info Calculator with edge-case inputs
- **Week 2:** Play the Guessing Game to completion; test the play-again loop
- **Week 3:** Add, view, complete, and delete tasks; verify data persists after restart
- **Week 4:** Test Weather CLI with a valid city, an invalid city, and no internet connection

---

## Deployment Steps

### Push your capstone to GitHub
```bash
cd capstone/
git init
git add .
git commit -m "Initial commit: 30-day Python capstone project"
git remote add origin https://github.com/your-username/your-project-name.git
git branch -M main
git push -u origin main
```

### Freeze dependencies
```bash
pip freeze > requirements.txt
```

### Share via Replit

1. Go to [replit.com](https://replit.com) and create a free account
2. Click **Create Repl** → choose **Python** → upload your files
3. Click **Run** to verify, then share the public URL

---

## API Reference

| API | Used In | Auth Required | Docs |
|---|---|---|---|
| [Open-Meteo](https://open-meteo.com) | Day 25 — Weather CLI | ❌ No key needed | [docs](https://open-meteo.com/en/docs) |
| [OpenWeatherMap](https://openweathermap.org/api) | Day 25 — Alternative | ✅ Free tier key | [docs](https://openweathermap.org/api) |
| [ZenQuotes](https://zenquotes.io) | Day 27 — Quote of the Day | ❌ No key needed | [docs](https://docs.zenquotes.io) |
| [NewsAPI](https://newsapi.org) | Capstone — News Fetcher | ✅ Free tier key | [docs](https://newsapi.org/docs) |

---

## Contributing

1. **Fork** the repository
2. **Create a branch:** `git checkout -b feature/your-feature-name`
3. **Commit your changes:** `git commit -m "Add: Day 15 bonus exercise"`
4. **Push and open a Pull Request**

**Guidelines:** Keep exercises beginner-accessible, comment all code examples, test snippets before submitting, follow existing folder conventions.

---

## Code of Conduct

This project is committed to providing a welcoming and supportive learning environment for everyone. We expect all contributors to use inclusive language, respect different learning paces, and accept constructive feedback graciously.

Adapted from the [Contributor Covenant](https://www.contributor-covenant.org), version 2.1.

---

## License

Copyright © 2026

Licensed under the **MIT License** — free to use, copy, modify, and distribute for personal or educational purposes. See [`LICENSE`](./LICENSE) for the full text.

---

## Contact & Authors

**Maintained by:** The 30-Day Python Plan Team

- 📧 **Email:** imhusenbasharasulsab@gmail.com
- 🐛 **Issues:** [Open an issue](https://github.com/your-username/30-day-python-plan/issues)
- 💬 **Discussions:** [GitHub Discussions](https://github.com/your-username/30-day-python-plan/discussions)

---

### What's next after Day 30?

- 📖 [Automate the Boring Stuff with Python](https://automatetheboringstuff.com) — free online book
- 🎓 [Real Python](https://realpython.com) — OOP, testing, web dev tutorials
- 🏋️ [Exercism Python Track](https://exercism.io/tracks/python) — challenges with mentor feedback
- 📊 [Kaggle Python Course](https://www.kaggle.com/learn/python) — data science focus

---

*You've got this. Every expert was once a beginner. Keep building. Keep breaking things. Keep learning.*
