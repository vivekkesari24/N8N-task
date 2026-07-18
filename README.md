# AI Article Generator

A simple static web app that lets users enter a topic and generate a short article through an n8n webhook connected to Google Gemini.

## Features
- Clean single-page UI
- Topic input
- Article generation via webhook
- Copy generated article

## Publish to GitHub
1. Create a new repository on GitHub.
2. In the project folder, run:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
   git push -u origin main
   ```
3. Enable GitHub Pages:
   - Go to Settings → Pages
   - Select the main branch
   - Your site will be available at `https://YOUR_USERNAME.github.io/YOUR_REPOSITORY/`

## Notes
- The page uses the n8n webhook URL already configured in the app.
- If the webhook stops working, the page will show an error message.
