# StudyFlow AI

A responsive single-page study summarizer interface.

## Features
- Responsive layout for desktop and mobile
- Dark/light theme toggle
- Text input with word count
- Summary modes: Balanced, Short, Detailed, Bullet points
- Example study content
- Plain text upload
- Copy summary and download Markdown
- No API secrets committed

## Demo limitation
The current summarize action is a lightweight local demo that selects sentences. It does not call an AI model yet. To enable AI-generated summaries, add a server-side API route and configure your provider key in server environment variables. Never put secrets in client-side code or commit them to GitHub.

## Run locally
Open index.html in a browser.

## Deploy
This static frontend can be hosted with GitHub Pages. AI functionality requires a separate backend deployment.
