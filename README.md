# 📋 Lab Notebook · Session Logger

An offline-first, structured logging tool for projects, study sessions, coding, and labs. 
It timestamps your actions, categorizes them, and exports both a human-readable Markdown report and a machine-readable JSON file.

## Why this exists
When you're deep in a project—whether it's debugging code, studying for a certification, or setting up a lab—the last thing you want to do is write documentation afterward. 
This tool captures your actions in real-time so you never forget what you did, what broke, or how you fixed it.

## Features
- **Session Metadata**: Project, Goal, and Tools (auto-saved in your browser).
- **9 Log Categories**: Research, Observation, Reference, Action, Finding, Problem, Solution, Next Step, Check-in.
- **Auto Check-in**: Asks what you're doing every 30 minutes (great for time-awareness).
- **Distraction Logger**: One-click log for when you lose focus.
- **Dual Export**: 
  - `session-YYYY-MM-DD.md` – Clean Markdown report for your GitHub repo.
  - `session-YYYY-MM-DD.json` – Structured data for archiving or analysis.
- **Screenshot Placeholders**: Auto-generates image links for your `assets/` folder.

## How to Use
1. Open `index.html` in your browser (or use VS Code Live Server).
2. Fill in your session details (e.g., Project: "Wazuh SIEM", Goal: "Detect brute force").
3. Log entries as you go using the dropdown categories.
4. When the 10-minute popup appears, type a quick update.
5. At the end, click **Export Markdown** and **Export JSON** to save your session.

## Tech Stack
- Vanilla HTML/CSS/JS (zero dependencies)
- Browser `localStorage` for persistence
- Web Blob API for file generation

## Example Workflow
- **Coding**: Log `Action` for `git commit`, `Problem` for a bug, `Solution` for the fix.
- **Studying**: Log `Research` for a new concept, `Observation` for a key fact.
- **Labs**: Log `Command` for terminal inputs, `Finding` for results, `Next Step` for your plan.