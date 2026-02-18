# GrowthX Raffle Wheel

A branded spin-the-wheel raffle app for GrowthX events. Single HTML file, no build step, no server required.

## Features

- Canvas-based spin wheel with smooth easing animation
- CSV upload (drag & drop or file picker) to bulk-add participants
- Manual name entry
- Winner celebration with confetti
- "Remove Winner & Spin Again" for multiple draws
- Fully responsive

## Deploy to GitHub Pages

1. Create a new repository on GitHub (e.g. `raffle-wheel`)
2. Push this folder:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/raffle-wheel.git
   git push -u origin main
   ```
3. Go to **Settings > Pages** in the repo
4. Under "Source", select **main** branch and **/ (root)** folder
5. Click **Save** -- your raffle will be live at `https://YOUR_USERNAME.github.io/raffle-wheel/`

## CSV Format

One name per row. The first column is used. Headers like "Name", "Attendee", etc. are automatically skipped.

```csv
Name
Alice Johnson
Bob Smith
Charlie Brown
```
