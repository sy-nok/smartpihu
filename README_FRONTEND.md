# Pihu Website Frontend

Standalone static frontend for Pihu V31.2. It connects to the existing Botkeep backend API; it does not contain the Python agent or Telegram bot.

## Configure backend URL

Edit `config.js` and set:

```js
window.PIHU_CONFIG = { API_BASE: "https://YOUR-BOTKEEP-BACKEND-DOMAIN" };
```

Keep the backend password in the browser prompt when the website asks for it. Never put `GROQ_API_KEY` in frontend files. The Groq key belongs only in Botkeep environment secrets.

## Deploy on Render

1. Upload this folder to a GitHub repository.
2. Create a **Static Site** on Render.
3. Build command: leave blank (or `echo frontend-ready`).
4. Publish directory: `.` (the repository root, if these files are at root).
5. Set `API_BASE` in `config.js` to the HTTPS Botkeep backend URL.
6. On Botkeep, allow the exact Render website origin in `PIHU_ALLOWED_ORIGINS`.

## Included UI

- Responsive chat interface
- Dark/light theme
- Backend online status
- Conversation history in browser storage
- Project workspace panel
- Books and web-memory panels
- Image response rendering
- Password-protected API requests

The frontend calls the backend routes already used by Pihu: `/api/health`, `/api/chat`, `/api/workspace`, `/api/books`, `/api/books/reindex`, `/api/web-memory`, `/api/status`, and `/api/session/reset`.
