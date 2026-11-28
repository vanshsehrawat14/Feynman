# Feynman

Feynman is a UNLV Rebel Hacks project for learning math, science, and computing
through animation. Pick a topic or enter a question. The Express backend
renders a Manim scene, and the React frontend plays the animation alongside a
written explanation.

[View the hackathon demo on Devpost](https://devpost.com/software/feynman-cry8hm).

## Run locally

Install Node.js, Python, and Manim's system dependencies, including LaTeX for
math rendering. From the repo root, install Manim:

```sh
python -m pip install -r manim/requirements.txt
```

Set `GROQ_API_KEY` in `backend/.env`. For narration, also set
`ELEVENLABS_API_KEY`. The narration script expects FFmpeg and ffprobe at
`C:/ffmpeg/bin` on Windows.

Start the backend:

```sh
cd backend
npm ci
npm start
```

In a second terminal, start the frontend from the repo root:

```sh
cd frontend
npm ci
npm run dev
```

Open the URL printed by Vite. The frontend expects the backend on port 3001.
