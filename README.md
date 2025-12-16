# IQE Festive Year-End Dashboard

This repository contains a single-page festive dashboard with an embedded IQE quiz game designed for deployment on GitHub Pages.

To publish as a user site (username.github.io):
1. Create a repository named `yourusername.github.io` (replace `yourusername`).
2. Copy the `index.html` file to the repository root.
3. Commit and push to the `main` branch.
4. GitHub Pages will automatically serve the site at `https://yourusername.github.io/`.

Notes:
- The leaderboard uses `localStorage` and is local to each browser. For shared cross-user leaderboards, a backend or database is required.
- The feedback button opens the user's default mail client (e.g., Outlook) with the feedback content prefilled.
- All interactive features (confetti, snow, countdown, quiz, leaderboard) run client-side with no dependencies.

Enjoy the celebration! 🎉
