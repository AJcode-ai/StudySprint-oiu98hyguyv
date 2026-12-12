# StudySprint: Smart Study Planner

A browser-based study tracker that turns study logs into clear feedback and reminders. No login screen.

## Features
- Add, edit and delete sessions with validation; search and filters
- 7-day and 30-day goals, subject chart, heatmap, weakest subject, smart alerts
- Pomodoro timer, spaced repetition and other study technique tools
- Streak, next-step suggestion and exam countdown
- Light and dark themes, works on phones

## Data
Saved in the browser (localStorage). Cloud sync (Firebase Firestore, anonymous sign-in) is off until a config is added to `FIREBASE_CONFIG` in `index.html`, with `firestore.rules` published. Data is private to each browser.

## Tools and libraries
Claude and any other AI assistants used, HTML, CSS, JavaScript, Firebase, Google Fonts, GitHub Pages, Playwright (testing).

## Screenshots
![Desktop](screenshots/desktop.png)
![Mobile](screenshots/mobile.png)
