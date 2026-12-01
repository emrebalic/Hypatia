# Hypatia — "Though this be madness, yet there is method in't"

Upload a debate, meeting recording or podcast. Hypatia transcribes it, maps
every argument (premises → conclusion, with clickable timestamps), flags
logical fallacies, verifies its own claims, and lets you ask a philosopher —
Aristotle, Socrates, Hypatia, Kant, Marcus Aurelius or Epicurus — who is
right, each judging with their *own* method. Use it wherever a decision
rests on spoken reasoning: find where the argument breaks before the
decision does.

Left panel: media player. Middle: argument map (React Flow). Right:
philosopher panel. Click a map node to seek the player to that second.
Fallacy badges (e.g. "Straw man", "Ad hominem") carry the exact quote and a
short explanation. Every item shows verifier status: verified or uncertain
(shown, greyed). Demo debates are non-political, and Hypatia never gives
medical or mental-health advice.

## Screenshots

Workspace on the seeded demo debate: transcript rail, argument map and philosopher panel.

![Hypatia workspace](docs/screenshots/workspace.png)

Argument map: premises and rebuttals flow into the conclusion, each card shows its verifier status, and the
flagged rebuttal carries a "Fallacy: Straw man" badge.

![Argument map with a fallacy badge](docs/screenshots/argument-map.png)

| Load a debate | The Library |
|---|---|
| ![Intake screen](docs/screenshots/intake.png) | ![Philosophers library](docs/screenshots/library.png) |

## Architecture

```mermaid
flowchart LR
    subgraph UI [Frontend: React + Vite + @xyflow/react]
        Intake[Upload audio/video or paste transcript]
        Player[Media player]
        Map[Argument map]
        Phil[Philosopher panel]
    end
    subgraph API [Backend: FastAPI]
        TR[POST /api/transcribe<br/>ffmpeg convert + 10-min limit]
        TP[POST /api/transcript<br/>paste parser, no model call]
        AN[POST /api/analyze<br/>Analyst -> verifier -><br/>FallacyHunter -> semantic verifier]
        PH[POST /api/philosopher<br/>6 philosopher judges]
        DM[GET /api/demo<br/>saved last_result.json, no model calls]
    end
    subgraph META [Meta Model API]
        TX[Muse Voice Transcribe]
        SP[Muse Spark]
    end
    Intake --> TR
    Intake --> TP
    TR --> AN
    TP --> AN
    AN --> TX
    AN --> SP
    AN --> DM
    AN --> Map
    Map --> Player
    Map --> Phil
    Phil --> PH
    PH --> SP
    DM --> Map
```

Pipeline detail: the Analyst drafts nodes + edges, the deterministic verifier
checks every quote against the transcript and every timestamp against its
segment (failures become `verified=false`), the FallacyHunter drafts fallacy
flags (verified the same way), and the semantic verifier asks the model "does
this quote actually support this label?" and can only downgrade, never
upgrade. All network calls go through one module,
`backend/app/meta_client.py`, so tests can mock it.

## Which Meta model does what

Model IDs always come from env vars (`META_TEXT_MODEL`,
`META_TRANSCRIBE_MODEL`, `META_IMAGE_MODEL`); defaults are in
`backend/.env.example`. Base URL: `https://api.meta.ai/v1`.

| Step | Agent | Model (env var) | How it is called |
|---|---|---|---|
| Speech → text with speakers + timestamps | Transcriber | `META_TRANSCRIBE_MODEL` (Muse Voice Transcribe) | `POST {BASE}/asr/transcribe` via httpx multipart (WAV only, up to 10 min; other formats converted with ffmpeg first) |
| Claims / premises / conclusions → JSON graph | Analyst | `META_TEXT_MODEL` (Muse Spark) | Chat Completions structured output (`json_schema`), validated with pydantic, retried once |
| Fallacy detection with quote + timestamp | FallacyHunter | `META_TEXT_MODEL` | Same structured-output chat call, then deterministic verifier |
| Check every quote and label against transcript | Verifier | Deterministic checks + `META_TEXT_MODEL` (semantic verifier, tool-style question) | Deterministic first, model only for semantic support checks |
| Verdict / questions / proof check | Philosopher (Aristotle, Socrates, Hypatia, Kant, Marcus Aurelius, Epicurus) | `META_TEXT_MODEL` | Structured output; every point must cite real node ids or the reply is rejected |
| Learn-card illustrations (one-off) | `scripts/generate_images.py` | `META_IMAGE_MODEL` (Muse Image) | `POST {BASE}/images/generations`, one square WebP per card, ~$0.01/image; not run by check.ps1 |

No other model calls exist in the app. Demo mode (`GET /api/demo`) makes
zero model calls — it serves `backend/data/last_result.json`.

## Setup (Windows)

Prerequisites: Python 3.12 (`py -3.12`), Node.js + npm, and ffmpeg on `PATH`
(needed to convert mp3/m4a/mp4 uploads to WAV; WAV uploads work without it).

1. Backend config — copy the example and fill in your key:

   ```powershell
   Copy-Item backend\.env.example backend\.env
   # edit backend\.env: META_API_KEY=<your key>
   ```

   Secrets live only in `backend\.env` (gitignored). Never commit a key.

2. Backend — create the venv and install (or let `scripts/check.ps1` do it):

   ```powershell
   py -3.12 -m venv backend\.venv
   backend\.venv\Scripts\python.exe -m pip install -r backend\requirements.txt
   cd backend
   .\.venv\Scripts\python.exe -m uvicorn app.main:app --port 8000
   ```

3. Frontend — in a second terminal from the repo root:

   ```powershell
   cd frontend
   npm ci        # first run only: npm install
   npm run dev   # Vite dev server; /api is proxied to http://localhost:8000
   ```

4. Open the Vite URL in a browser. Upload audio (mp3, wav, m4a, mp4, up to
   10 minutes), paste a transcript (`[MM:SS] Speaker: words`, one turn per
   line), or click **Load demo instantly** (serves the saved
   `backend/data/last_result.json` with no model calls — for recording the
   demo video).

5. Quality gate (backend offline tests + frontend production build):

   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts/check.ps1
   ```

Unit tests run offline with the model mocked; canned replies live in
`fixtures/`. The live smoke test in `backend/tests/live/` runs only with
`RUN_LIVE=1` and is not part of `check.ps1`. Never download media from
YouTube or other sites.

## Recording the 3-minute demo

1. **0:00-0:20 — the problem.** Spoken decisions hide broken reasoning.
   Open Hypatia on the seeded debate (Demo mode, no API calls).
2. **0:20-1:30 — the agents at work.** Run one real analysis. Point at the
   pipeline naming each agent (Analyst, Fallacy hunter, Verifier), the
   verifier proof strip, and one greyed `uncertain` item: the system shows
   its own failures instead of hiding them.
3. **1:30-2:30 — the judges.** Ask Aristotle for the verdict, then contrast
   Socrates (questions, no winner) or Hypatia (proof check). Click a cited
   node: the map highlights it and the transcript rail shows its segment.
4. **2:30-3:00 — the models.** Name which Meta model does what (table
   above) and close on the quote: method in the madness.

Keep at least one analysis real; cut waiting, not evidence.

## Built during the hackathon

Everything in this repo was built during the Meta Global AI Developer
Hackathon (Indie track, theme **Build for Your World**) toward the Nov 4
submission deadline: FastAPI backend (transcribe / transcript / analyze /
philosopher / demo endpoints), the Analyst → verifier → FallacyHunter →
semantic-verifier pipeline with all calls through `meta_client.py`, the
React + Vite + React Flow UI (intake screen, clickable argument map, fallacy
side card, philosopher panel with node highlighting and one follow-up), the
six philosopher methods (Aristotle's syllogistic verdict, Socrates'
verdict-free probing questions, Hypatia's geometric proof check — with the
note that none of her writings survive, so the method is inspired by the
mathematical tradition she taught — Kant's universalisability test, Marcus
Aurelius' Stoic control-and-virtues audit, and Epicurus' calm check), demo mode with a seeded non-political
debate, offline tests for every module, and this README.
