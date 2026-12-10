# Krea Notes Hub

A student-run note-sharing site for Krea University, built by **Angel Bothra** and **Manavi Khanna**.

Live version (needs a Claude sign-in): https://claude.ai/artifact/QfkDS5QyYL52gdqnV6X7Ck

## What it does
- Notes organised by Krea majors (Data Science, Economics, Biological Sciences, Psychology) and their core and elective courses, with department faculty
- Uploads: PDF, Word, PowerPoint, Excel/CSV, images, videos, Jupyter notebooks, code, Markdown; Google Drive import
- PDF chapter splitting, study-time estimates, checklists and progress
- AI Study helper: handwriting to typed notes, simpler explanations, more detail, diagrams, quizzes, cheat sheets, narrated slide "talklets"
- AI-assisted moderation, master notes compiled from all notes for a course
- Ratings, corrections sent to uploaders, inbox, requests board, leaderboards with streaks and coins
- Study and Contribute modes; copy, download and print protection with watermarks

## Files
- `index.html` – the whole site in one file
- `docs-prompt.md` – the original product prompt (S-T-A-R-T)

## Running it elsewhere
`index.html` uses Claude's artifact platform (`window.claude.use(...)`) for sign-in, the database, file storage, AI, voice, dictation and Google Drive. Opened anywhere else, it stops at the sign-in screen.
To run it as a standalone site (for example on Vercel), replace those calls:

| Platform call | Replace with |
|---|---|
| `db` | Supabase Postgres (or Firestore) |
| `user` | Supabase Auth with Google sign-in limited to Krea emails |
| `assets` | Supabase Storage (private bucket, signed URLs) |
| `sample` | An AI API called from a server route |
| `tts`, `dictation` | Browser Web Speech API |
| `mcp` (Google Drive) | Google Picker API |

Student project. Not an official Krea University service.
