# EduMind AI — Smart Video Learning and Study Assistant

Paste a YouTube educational video; EduMind builds a **timestamped transcript** (YouTube captions when usable, otherwise
**faster-whisper**), optionally **translates** it chunk by chunk with a local model, and creates **summaries, chapters, quizzes,
flashcards and a Q&A assistant that answers only from the transcript and cites timestamps**.
Everything runs on your own computer: **no paid APIs, no API keys**. The language model is **Qwen3-1.7B**.

> BTech final-year project template. Read [Verification status](#verification-status-read-this-first) before your viva so you
> know exactly what has been tested and what you still need to run yourself.

## What is in the box

| Area | What it does | Where |
|---|---|---|
| YouTube input | Validates the URL (SSRF-safe), reads title / duration / thumbnail / captions with yt-dlp, explains private / deleted / restricted / live videos | `backend/app/security.py`, `services/youtube.py` |
| Chunked transcription | Prefers captions; else yt-dlp + FFmpeg + faster-whisper on overlapping 30–60 s windows with bounded concurrency, retries, cancel, resume | `services/transcription.py`, `chunking.py`, `pipeline.py` |
| Translation | Per-chunk translation (NLLB-200 by default, or Qwen3), merged in timestamp order; original always preserved; editable | `services/translation.py` |
| Local LLM | Qwen3-1.7B via Transformers (or any local OpenAI-compatible server such as Ollama), resource check, 4-bit option on CUDA | `services/llm.py`, `resources.py` |
| RAG | multilingual-e5-small embeddings, per-video FAISS (NumPy fallback) index, cited answers, “not enough evidence” handling | `services/retrieval.py`, `rag.py` |
| Study material | Short / detailed / chapter summaries, key points, definitions, takeaways, MCQ quizzes with explanations, flashcards with difficulty; validated, de-duplicated, evidence-checked | `services/study.py` |
| Learning | Library, chapters, jump-to-timestamp links, quiz scores (server graded), exam mode, spaced-repetition flashcards, progress charts, recommendations | `services/progress.py`, `frontend/src/pages` |
| UI | Dark navy / blue-violet, responsive, accessible; split-view transcript, quiz player, flip cards, RAG chat | `frontend/` |

Not implemented (clearly out of scope for this version): user accounts / authentication, uploading your own audio or video files,
IndicTrans2, streaming (token-by-token) answers, Docker packaging. See [Future work](docs/ARCHITECTURE.md#future-work).

## Verification status (read this first)

I want this README to be honest, so here is what was actually run when the project was assembled:

| Part | Status |
|---|---|
| Backend logic: URL validation, caption parsing, chunk windows/overlap/dedupe, transcript merging, translation orchestration, retrieval relevance, RAG grounding/refusal, quiz & flashcard validation, persistence, progress/spaced repetition, pipeline (captions path, audio path, cache, cancel, resume), API behaviour | **278 automated tests, all passing** (`python -m unittest discover -s tests -t .` in `backend/`). They use test doubles for YouTube, Whisper, the translator and the LLM, and a deterministic stand-in for the embedding model. |
| FastAPI/pydantic wiring (`app/routes`, `schemas.py`, `main.py`) | Route handlers were exercised through a small stand-in for FastAPI; the real HTTP tests are in `tests/test_api.py` and **have not been run by the author** (they need `pip install -r requirements-dev.txt`). |
| React frontend | All 32 source files **parse without syntax errors, with no undefined names or broken imports** (checked with the TypeScript parser). It has **not been built or opened in a browser** by the author: run `npm install && npm run dev` and expect to fix small visual or runtime issues. |
| Real YouTube access (yt-dlp), faster-whisper, Qwen3-1.7B, multilingual-e5-small, NLLB, FAISS, GPU paths | **Not executed** in the build environment (no internet, no models, no GPU). The code follows each library's documented API, and `backend/scripts/smoke.py` lets you check each one in minutes on your machine. |
| Quality numbers (WER, translation quality, retrieval hit-rate, quiz quality, speed, memory) | **None are claimed.** `docs/EVALUATION.md` and `backend/scripts/` show how to measure them on your hardware. |

## Quick start (step by step)

You need: **Python 3.10–3.12**, **Node.js 20+** (22+ if you want Node to act as yt-dlp's JavaScript runtime), **FFmpeg**,
~10 GB free disk for models, and 8 GB RAM minimum (16 GB recommended). See [hardware guidance](docs/HARDWARE_AND_MODELS.md).

### 1. Install the system tools

* **FFmpeg** — Windows: `winget install Gyan.FFmpeg` · macOS: `brew install ffmpeg` · Ubuntu/Debian: `sudo apt install ffmpeg`.
  Check: `ffmpeg -version`.
* **A JavaScript runtime for yt-dlp** (YouTube now requires one): install **Deno** from <https://deno.com> (used automatically)
  *or* Node.js 22+ and put `YTDLP_JS_RUNTIME=node` in `.env`. Details: <https://github.com/yt-dlp/yt-dlp/wiki/EJS>.

### 2. Backend

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate        macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt           # web server, yt-dlp, numpy
pip install -r requirements-ml.txt        # PyTorch, Transformers, faster-whisper, sentence-transformers, FAISS (large download)
cp ../.env.example ../.env                # Windows: copy ..\.env.example ..\.env   (the defaults are fine)
python -m scripts.check_resources         # shows what is missing and whether Qwen3 fits in your memory
python -m scripts.download_models --all   # optional now; otherwise models download on first use
uvicorn main:app --reload --port 8000
```

Open <http://127.0.0.1:8000/docs> for the interactive API documentation (Swagger UI).

### 3. Frontend

```bash
cd frontend
npm install
npm run dev
```

Open <http://localhost:5173>. The dev server forwards `/api/*` to the backend on port 8000.

### 4. First run

1. Paste a short (2–10 minute) captioned lecture and press **Process video**. Watch the live timeline.
2. Open the **Transcript** tab, translate it, edit a line, download SRT.
3. In **Summary**, **Quiz**, **Flashcards**, **Ask**: the first generation loads Qwen3-1.7B (slow once; later calls reuse it).
4. Try a question the video does **not** answer: EduMind should say it cannot find evidence.

Low on RAM or no GPU? Serve a quantized Qwen3 with [Ollama](https://ollama.com) (`ollama pull qwen3:1.7b`) and set
`LLM_BACKEND=openai_compat` in `.env`. That is usually much faster on CPU than loading the model in Python.

## Check each milestone on your machine

`docs/MILESTONES.md` lists the 10 build milestones with files, commands, expected results and troubleshooting. The quickest real-world checks:

```bash
cd backend
python -m scripts.smoke metadata   "https://www.youtube.com/watch?v=VIDEO_ID"     # milestone 2: metadata + caption choice
python -m scripts.smoke captions   "https://www.youtube.com/watch?v=VIDEO_ID"     # milestone 2: caption parsing and chunking
python -m scripts.smoke transcribe "https://www.youtube.com/watch?v=VIDEO_ID" --seconds 120   # milestone 3: audio -> Whisper
python -m scripts.smoke translate  "Gradient descent minimizes the loss." --src en --tgt hi    # milestone 4
python -m scripts.smoke llm        "Explain overfitting in two sentences."                     # milestone 5
python -m scripts.smoke embed      "what is gradient descent" "an optimisation method" "a pasta recipe"   # milestone 6
```

## Tests

```bash
cd backend
python -m unittest discover -s tests -t .        # 278 tests, ~10 s, no network or models needed
pip install -r requirements-dev.txt && python -m pytest   # also runs the HTTP tests (tests/test_api.py)
EDUMIND_LIVE=1 EDUMIND_URL_CAPTIONED=... python -m pytest tests/integration -s   # opt-in tests with real videos and models
```

## Configuration

Everything is in `.env` (see `.env.example`, every option is explained there). The ones you will touch most:

| Setting | Meaning |
|---|---|
| `WHISPER_MODEL` | `tiny`/`base`/`small`/`medium`/`large-v3`: bigger = more accurate, slower, more memory |
| `CHUNK_SECONDS`, `TRANSCRIBE_WORKERS` | chunk length and parallel chunks (measure with `scripts/benchmark_chunking.py`) |
| `LLM_BACKEND`, `LLM_DTYPE`, `LLM_QUANTIZATION` | how Qwen3-1.7B is run (in-process, or via Ollama / llama.cpp) |
| `TRANSLATION_BACKEND` | `nllb` (non-commercial licence), `llm`, or `none` |
| `RAG_MIN_SIMILARITY`, `RAG_HARD_FLOOR` | when to answer vs. say “not enough evidence”; tune with `scripts/evaluate_retrieval.py` |
| `RETENTION_*`, `MAX_VIDEO_MINUTES` | cleanup and safety limits |

## Folder structure

```
edumind-ai/
├── README.md  .env.example  .gitignore
├── docs/                    ARCHITECTURE · API · HARDWARE_AND_MODELS · EVALUATION · MILESTONES · REPORT_OUTLINE
├── models/                  downloaded models (git-ignored)      data/  database, indexes, temp files (git-ignored)
├── backend/
│   ├── main.py              entry point: uvicorn main:app
│   ├── requirements*.txt    pytest.ini
│   ├── app/
│   │   ├── main.py config.py errors.py security.py schemas.py deps.py container.py jobs.py
│   │   ├── database.py repositories.py            SQLite schema and all SQL
│   │   ├── api_logic.py                           API behaviour (framework-free, unit-tested)
│   │   ├── routes/          system · videos · study · learning
│   │   └── services/        youtube captions audio chunking transcription translation languages embeddings
│   │                        vector_store retrieval chapters llm study rag pipeline tasks progress export
│   │                        resources metrics textutil
│   ├── scripts/             check_resources download_models smoke benchmark_chunking evaluate_* 
│   └── tests/               unit + API-logic + HTTP tests; tests/integration = opt-in live tests
└── frontend/                React + Vite + Tailwind (src/pages, src/components, src/hooks, src/api)
```

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| “FFmpeg was not found” | Install FFmpeg and reopen the terminal; or set `FFMPEG_PATH` in `.env`. |
| yt-dlp mentions a JavaScript runtime / challenge / “n” signature | Install Deno (or Node 22+ with `YTDLP_JS_RUNTIME=node`) and run `pip install -U "yt-dlp[default]"`. YouTube changes often: updating yt-dlp fixes most failures. |
| “YouTube is asking to prove you are not a bot” / HTTP 429 | YouTube is limiting your network. Wait, or try another network. EduMind does not bypass this by design. |
| “Qwen3 needs about X GB but only Y GB is free” | Close programs, set `LLM_DTYPE=bfloat16`, or use Ollama with `LLM_BACKEND=openai_compat`. |
| Very slow answers on CPU | Expected with Transformers on CPU. Use Ollama/llama.cpp with a quantized model, or a GPU. |
| `cublas`/`cudnn` errors with faster-whisper on GPU | Install the CUDA/cuDNN versions your faster-whisper release requires, or set `WHISPER_DEVICE=cpu`. |
| Browser says “Cannot reach the EduMind server” | Backend not running on port 8000, or the Vite proxy was bypassed: check `uvicorn` is up. |
| Translation “model_load_failed” | First use downloads ~2.5 GB for NLLB; check internet, or `python -m scripts.download_models --nllb`. |
| Video fails with “private / members-only / age-restricted / live” | Working as designed: those videos cannot be processed. |

## Limitations (please state these in your report)

* A 1.7B model makes mistakes. Quizzes and answers are labelled AI-generated; “Grounded” only means the quoted evidence was found in the transcript, not that the answer is proven correct.
* Non-English generation quality of Qwen3-1.7B and translation quality of NLLB vary a lot by language and are **unmeasured until you run the evaluation scripts**.
* Chunks are transcribed independently (no cross-chunk context), so rare words near boundaries can differ from a single-pass transcription. Chunking and parallelism are **not** guaranteed to be faster: benchmark them.
* Per-chunk translation can read less smoothly than translating the whole text, because chunk boundaries can fall mid-sentence.
* The anonymous session id separates libraries; it is **not authentication**. Do not expose this server to the public internet without adding real auth.
* YouTube access depends on yt-dlp and YouTube's current behaviour and may fail for some videos or networks at any time.

## Licences and responsible use

Qwen3-1.7B: Apache-2.0 · multilingual-e5-small: MIT · Whisper / faster-whisper: MIT · yt-dlp: Unlicense · FAISS: MIT ·
**NLLB-200 (facebook/nllb-200-distilled-600M): CC-BY-NC-4.0, non-commercial only** (fine for coursework; switch `TRANSLATION_BACKEND` for commercial use) ·
FFmpeg: LGPL/GPL depending on your build. Always check the current model cards before redistributing anything.
Only process videos you are allowed to use, respect YouTube's Terms of Service and creators' copyright, and do not redistribute transcripts.
EduMind never bypasses access controls: private, restricted or protected videos simply fail with an explanation.
