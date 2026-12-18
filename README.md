# Gooqi Health Transcriber

Clinical AI scribe that records doctor–patient consultations, transcribes them with
speaker labels (Indian English / Hindi / Hinglish), and generates a structured SOAP
note + prescription for the doctor to review and sign off. Full spec: `PRD.md`.

## Monorepo layout

```
apps/
  web/      Next.js 15 (App Router, PWA) — auth + MFA, recording, patients, review, sign-off
  api/      Express REST API — sessions, patients, chunked upload, and the in-process
            pipeline (ASR → Gemini SOAP/prescription → visit summary)
packages/
  shared/   @gooqi/shared — ASR provider abstraction, Zod schemas, LLM tool defs,
            DB types, WER metrics
supabase/   SQL migrations (0001–0014), RLS, storage bucket, ALL_MIGRATIONS.sql
docs/       DPDP compliance checklist, DPA template
scripts/    preflight.mjs — env + connectivity check
```

## Prerequisites

- Node ≥ 20 and pnpm 9 (`corepack enable`)
- A Supabase project
- A Google Gemini API key (note generation)
- An ASR key for real transcription (Sarvam recommended), or use `ASR_PROVIDER=mock`

## Setup

```bash
pnpm install
cp .env.example .env                              # server + shared vars
cp apps/web/.env.local.example apps/web/.env.local # NEXT_PUBLIC_* vars for the browser
```

| Var | Used by | Notes |
|-----|---------|-------|
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` | API | Service-role key is server-only (bypasses RLS). |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Web | Browser-safe. |
| `NEXT_PUBLIC_API_URL` | Web | Default `http://localhost:4000`. |
| `API_PORT` / `PORT`, `WEB_ORIGIN` | API | Port (default 4000) and CORS origin (default `http://localhost:3000`). |
| `GEMINI_API_KEY` | API | SOAP note, prescription and visit-summary generation (`gemini-2.5-flash`). |
| `ASR_PROVIDER` | API | `mock` \| `sarvam_batch` (recommended) \| `sarvam` \| `deepgram` \| `assemblyai` \| `google_chirp` \| `faster_whisper` |
| `SARVAM_API_KEY`, `DEEPGRAM_API_KEY`, `ASSEMBLYAI_API_KEY`, `FASTER_WHISPER_URL`, `GOOGLE_APPLICATION_CREDENTIALS` | API | Only the key for the selected provider is needed. |

### Database

Run `supabase/ALL_MIGRATIONS.sql` in the Supabase SQL Editor, or with the CLI:

```bash
supabase link --project-ref <your-project-ref>
supabase db push
```

Enable **Email OTP** under Authentication → Providers → Email.

## Run

```bash
pnpm preflight   # checks env vars, Supabase schema and the Gemini key
pnpm dev         # web on :3000, api on :4000 (Turborepo)
```

Or individually: `pnpm --filter @gooqi/web dev` / `pnpm --filter @gooqi/api dev`.

With `ASR_PROVIDER=mock`, recording any audio yields a deterministic doctor–patient
transcript, so the whole flow (record → transcribe → draft note → sign-off) can be
tested without an ASR key.

## Quality checks

```bash
pnpm lint && pnpm typecheck && pnpm test && pnpm build
```

CI (`.github/workflows/ci.yml`) runs the same steps on every push and PR.

## Architecture notes

- **Swappable ASR** behind `ASRProvider` (`packages/shared/src/asr`); select with
  `ASR_PROVIDER`, no code change.
- **Note generation**: two forced Gemini function calls (SOAP, then prescriptions),
  validated with Zod before any DB write, with one retry on validation failure.
- **Background processing** runs in the API process (`apps/api/src/lib/queue.ts` →
  `processor.ts`). There is no external queue, so a job in flight is lost if the
  process restarts.
- **Crash-safe recording**: 30 s `MediaRecorder` chunks persisted to IndexedDB before
  upload, retry/backoff, resume banner on reload, WakeLock.
- **Consent** is a hard gate (EN/HI) and every consent is written to the
  append-only `consent_log`.

## Security & compliance

- TOTP MFA (Settings), enforced at AAL2 by `apps/web/src/middleware.ts`.
- Sign-off needs fresh re-authentication; method, IP and user-agent are recorded.
- Per-doctor isolation through RLS plus ownership checks in the API.
- DPDP erasure endpoints: delete a session, delete a patient, erase audio only.
- See `docs/compliance/DPDP_CHECKLIST.md` for open items and pre-launch blockers.

## Deployment

Web → Vercel (`apps/web/vercel.json`), API → Render (`render.yaml`), data → Supabase.
Step-by-step guide: `DEPLOYMENT.md`.
