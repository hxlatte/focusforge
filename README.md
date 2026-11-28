# 🌿 FocusForge ⭐

A gamified productivity web app that helps users stay consistent, focused, and disciplined through task completion, Pomodoro focus sessions, study logs, and a virtual garden growth system.

---

## Introduction

FocusForge is designed to make productivity engaging instead of stressful.  
Rather than using a basic to-do list, the app motivates users through visual rewards and focus tools.

This project helped me practice:
- Building a productivity system
- Implementing focus techniques (Pomodoro)
- Tracking daily learning progress
- Designing motivational user experiences

---
## Technologies Used

- **HTML** – Structure and components  
- **CSS**  – Layout and styling  
- **JavaScript** – App logic & interactivity  
- **Firebase Authentication** – Sign-up, sign-in and Google sign-in  
- **Cloud Firestore** – Storing tasks, sessions and progress  
- **Python (FastAPI)** – Backend for the Intelligence layer  
- **pandas, scikit-learn, SciPy** – Statistics and modelling  
- **Sentence-Transformers, FSRS** – Topic grouping and revision scheduling  
- **Netlify and Render** – Hosting for the frontend and the backend  

---

## Features

### Garden Growth System
- Completing tasks grows plants and flowers
- Daily consistency builds a thriving garden
- Missed tasks slow garden growth

### Pomodoro Focus Timer
- Structured focus sessions for deep work
- Break reminders to avoid burnout
- Improves concentration and productivity

### Study Logs
- Write daily study reflections
- Track learning consistency
- Build accountability and self-evaluation

### Task Management
- Add, edit, and delete tasks
- Mark tasks as completed
- Stay organized and focused

### Gamified Productivity
- Visual rewards increase motivation
- Encourages long-term habit building

---

## How It Works

1. Sign up or sign in (email or Google)  
2. Add your daily tasks  
3. Start a Pomodoro focus session. Finished and stopped-early sessions are both recorded  
4. After a session, write a short reflection and rate your confidence  
5. Complete your tasks to grow your garden 🌱  
6. Open the **Intelligence** page to see when your sessions get completed, which topics you struggled with, and what to revise next  
7. Rate how well you recalled a topic, and accept or dismiss the suggested revision sessions  

---

## What I Learned :)

- Designing systems that encourage habit formation  
- Recording failures as well as successes, so a completion rate means something  
- Building a Python backend that verifies Firebase sign-in tokens and keeps each user's data separate  
- Using statistics (confidence intervals, significance tests) and simple models without over-claiming  
- Reading free-text reflections with rule-based NLP and grouping related topics with embeddings  
- Scheduling revisions with spaced repetition (FSRS)  
- Writing Firestore security rules and testing them, along with backend and browser tests  
- Deploying a static frontend and a Python API on separate hosts  

---

## How to Run the Project

The frontend is static files, so it needs no build step.

1. Clone the repository:
   ```
   git clone https://github.com/hxlatte/focusforge.git
   cd focusforge
   ```
2. Serve the frontend:
   ```
   python -m http.server 5504 --bind 127.0.0.1
   ```
3. Open http://127.0.0.1:5504 in your browser and sign up.
4. (Optional, for the Intelligence page) start the backend. It needs a Firebase service-account key; see [`backend/README.md`](backend/README.md).
   ```
   cd backend
   pip install -r requirements.txt
   uvicorn app.main:app --port 8000
   ```

---

## Future Improvements

- Introducing achievement badges and rewards  
- Measuring whether the Intelligence recommendations actually help  
- Improving mobile responsiveness  
- Adding customizable themes and garden styles

---

## FocusForge Intelligence (new)

An analytics layer on top of the app: a **Cognitive Rhythm Engine** (when and how you study best,
learned from your own sessions), a **Study-Log Analyzer** (topics, difficulties and revision needs read from
your reflections, scheduled with FSRS), and **recommendations** that combine both. Everything is shown
in the **Intelligence** page and nothing is added to your tasks unless you accept it.

* Honest by design: it explains when there is not enough data, separates observed patterns from model
  predictions, and shows the evidence (your own sentences) behind every insight.
* Setup and architecture: [`backend/README.md`](backend/README.md). Evaluation, with limits: [`docs/EVALUATION.md`](docs/EVALUATION.md).
* Run locally: see *How to Run the Project* above.
