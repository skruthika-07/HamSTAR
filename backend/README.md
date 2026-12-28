# HamSTAR backend

FastAPI service behind the HamSTAR frontend. Its job: **detect the misconception, not the wrong answer.**

```
wrong answer → the specific wrong option → evidence → competing hypotheses
→ discriminating follow-up → re-evaluation → confidence (a diagnosis needs MORE than 70%)
```

## Setup (Windows)

```
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env        # then fill in the keys, see below
alembic upgrade head          # creates the tables
uvicorn app.main:app --reload # http://localhost:8000
```

On macOS/Linux use `source venv/bin/activate` and `cp`.

A small verified starter bank (Fractions and Algebra) is loaded automatically on first start. Uploaded material can be on any subject: it becomes its own folder, named after the subject.

- Interactive API docs: http://localhost:8000/docs (click **Authorize** and paste a token from `/api/auth/login`)
- Reference docs: http://localhost:8000/redoc
- Health check: http://localhost:8000/health

## Environment (`.env`)

| Variable | What it is |
| --- | --- |
| `DATABASE_URL` | `sqlite:///./hamstar.db` for local work, `postgresql://user:password@host:5432/hamstar` for production |
| `MISTRAL_API_KEY` | Mistral key: reading uploads, concept extraction, question generation |
| `MISTRAL_CHAT_MODEL` | Default `ministral-14b-latest`. Use a larger model if your Mistral plan allows it |
| `MISTRAL_OCR_MODEL` | Default `mistral-ocr-latest`. Needs a plan that includes OCR |
| `GROQ_API_KEY` | Groq key (console.groq.com): reasoning analysis, follow-ups for generated questions, feedback, marking written answers |
| `GROQ_MODEL` | Default `openai/gpt-oss-120b` |
| `JWT_SECRET` | Long random string used to sign login tokens |
| `FRONTEND_URL` | Allowed browser origins, comma-separated. Default `http://localhost:5173` |
| `UPLOAD_DIR`, `MAX_UPLOAD_SIZE_MB` | Where uploads are stored and their size limit |
| `UNDERSTANDING_THRESHOLD` | `70`. A diagnosis or a correction needs more than this |

Keys are read only by the backend and are never sent to the browser. `.env` is git-ignored.

### What works without keys

| | No keys | With keys |
| --- | --- | --- |
| Fractions / Algebra: questions, diagnosis, follow-ups, retest, rewards | yes | yes |
| Reading the student's explanation | phrase matching | Groq |
| Explanations ("Explain again" in simpler words) and feedback wording | built-in | Groq |
| Question types other than MCQ | no | Mistral writes them, Groq marks the written ones |
| Reading notes, Word, PowerPoint, text PDFs | yes | yes |
| Naming the subject of an upload (any subject) | keyword guess, else the student picks it | Mistral, else the student picks it |
| Reading images and scanned PDFs | no | Mistral (OCR, or the vision model for images) |
| Generating questions from uploads | no | Mistral |
| Follow-ups for generated questions, marking written answers | no | Groq |

## How the diagnosis works

`app/engine/bayes.py` keeps, per topic, a probability over hypotheses: *understands* (any error is a slip),
one per known misconception, and *unknown*. Each answer updates it with Bayes' rule. The follow-up is the
unused question with the highest expected information gain, i.e. the one the competing hypotheses answer
differently. The confidence returned to the frontend is that probability, so it is reproducible and never
a number invented by a language model. Groq contributes evidence (what the student's explanation points to,
capped so that words alone can never pass the threshold) and the wording of the feedback.

Diagnosis labels: `MISCONCEPTION`, `CARELESS_SLIP`, `CALCULATION_ERROR`, `MISINTERPRETATION`,
`INCOMPLETE_UNDERSTANDING`. Session status: `FOLLOWUP_REQUIRED` → `SUPPORTED` | `UNCERTAIN` → `CORRECTED`.

A mistake becomes `CORRECTED` only after targeted help and a retest whose understanding confidence is above 70%
(or when the follow-up itself shows the error was a slip).

## Frontend → API map

| Frontend page | Endpoint(s) | Service |
| --- | --- | --- |
| Sign in / create account | `POST /api/auth/login`, `/register`, `GET /api/auth/me` | `core/security` |
| Dashboard, sidebar, header | `GET /api/dashboard` | `personalization_service` |
| Learn | `GET /api/dashboard` (progress), `GET /api/questions/next` | `answer_evaluation_service` |
| Upload | `POST /api/study-materials/upload`, `POST /api/questions/generate` | `document_service`, `question_generation_service` → Mistral |
| Question | `POST /api/attempts/evaluate`, `POST /api/attempts` (skip) | `answer_evaluation_service`, `reward_service` |
| After a wrong answer | `POST /api/diagnostics/{id}/explain`, `/followup`, `/evaluate-followup` | `explanation_service`, `diagnostic_service` → engine (+ Groq) |
| Help and retest | `POST /api/mistakes/{id}/retry`, `/retry/evaluate` | `diagnostic_service` |
| Past Mistakes | `GET /api/mistakes` | `diagnostic_service` |
| Profile | `GET/PATCH /api/profile` | `personalization_service`, `reward_service` |
| Settings → Judge demo | `POST /api/evaluation/run`, `GET /api/evaluation/results` | `evaluation_service` → `engine/simulation` |
| Settings → demo data | `POST /api/demo` | `demo_service` |

Also available: `GET /api/progress`, `GET /api/learning/recommendations`, `GET /api/attempts/history`,
`GET /api/questions/{id}`, `GET/DELETE /api/study-materials/{id}`, `GET /api/diagnostics/{id}`, `POST /api/diagnostics`.

Every response is `{"success": true, "data": ...}` or `{"success": false, "error": {"code", "message"}}`.

## Rules enforced here

- Question types and marks: `ONE_WORD` 1 · `FILL_BLANK` 1–2 · `MCQ` 1 · `SHORT_ANSWER` (answer in brief) 4–8 · `LONG_ANSWER` (answer in detail) 12–20.
  `GET /api/questions/next?...&question_type=` serves one type at a time; `NO_QUESTIONS_OF_TYPE` means call
  `POST /api/questions/generate` for that type first (with `study_material_id`, or `folder` for a starter folder).
- After a wrong answer the student is shown the correct answer and an explanation, not why they were wrong:
  `POST /api/diagnostics/{id}/explain` (or `/api/attempts/{id}/explain` for written answers). `level` 1+ re-explains
  more simply with an everyday example. "I understood" then asks the follow-up (`/followup`).
- One correct question = one Tiara. Send `client_key` with a submission and a repeated request returns the
  original result without awarding anything again.
- A skip earns nothing, is not a mistake, and resets both the streak and the no-skip run.
- Badges: 10 correct in a row · 25 questions without skipping · 50 mistakes corrected. Certificate at 500 Tiara.
- A user can only read their own materials, attempts, mistakes, progress and certificate.
- Uploads: extension, MIME type, size and file signature are checked; files are stored under generated names.

## Tests

```
venv\Scripts\python -m pytest -q
```

64 tests. Mistral and Groq are replaced by fakes, so no keys or network are needed.

## Layout

```
app/core      settings, database, JWT, error envelope, logging
app/models    SQLAlchemy tables
app/schemas   request validation and the shapes every AI reply must fit
app/engine    the diagnosis maths and the simulated students (no database, no AI)
app/services  mistral_service, groq_service, and the services the routes call
app/prompts   versioned prompts (…_PROMPT_V1)
app/api       routes
app/seed      the verified question bank
alembic       migrations
tests
```

## Added: password reset, folders, recurring mistakes, notes

- **Password reset by email**: `POST /api/auth/forgot-password` emails a 6-digit code (15 minutes, single use), `POST /api/auth/reset-password` sets the new password. Needs `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` in `.env` (Gmail: smtp.gmail.com, 587, and an app password).
- **Folders**: `GET /api/folders` returns parent folders, subfolders and documents with confidence, weak flags and the weakest subfolder. Uploads take `parent` and `subject` (subfolder); both are detected when omitted.
- **Recurring mistakes**: `GET /api/recurring-mistakes`; `GET /api/practice?concept=` (mini-drill) or `?document=` (one document). Answer with `practice: true`.
- **Notes**: `POST /api/notes` (file), `GET /api/notes`, `GET /api/notes/{id}`, `GET /api/notes/{id}/pdf`, `DELETE /api/notes/{id}`.
- Run `alembic upgrade head` and `pip install -r requirements.txt` (adds fpdf2) after pulling.
