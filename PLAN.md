# Plan: Image Annotation Web App for MLLM Fine-Tuning

## Context

This repo currently contains only a personal profile README — there is no
existing application code. This document plans a brand-new (greenfield) web
app for annotating images with LLM assistance, producing a dataset formatted
for fine-tuning a multimodal LLM (MLLM).

Requirements gathered up front:

- **Annotation type**: VQA pairs — each image gets one or more
  (question, answer) pairs. Scope is limited to QA pairs for v1 (no bounding
  boxes/segmentation, no open-ended captions, no multi-turn dialogues yet).
- **LLM's role**: the LLM drafts, a human reviews/edits/approves. For each
  image the app calls a vision-capable Claude model to auto-generate a draft
  set of QA pairs; the annotator corrects, adds, deletes, and approves them.
  This is the default path, not just an on-demand helper.
- **Stack**: Next.js (App Router, TypeScript) + MongoDB (Mongoose) + Tailwind
  — matches the user's existing React/Next.js/Mongo background.
- **Scale**: single user, local-first for v1. No auth needed yet (noted as a
  stretch item). Should run on a laptop via Docker Compose (local MongoDB) or
  a free MongoDB Atlas cluster.

## 1. Architecture

A single Next.js app serves both the UI and the API (route handlers) — no
separate backend process.

```
React UI (App Router pages)
        │  fetch
        ▼
Route Handlers (app/api/**)
  - projects, images, annotations, generate, export
        │                         │
        ▼                         ▼
  lib/db.ts (Mongoose)      lib/llm.ts (Anthropic SDK)
        │                         │
        ▼                         ▼
  lib/storage.ts             Claude API (vision, claude-sonnet-5)
  (interface + local impl)
        │
        ▼
  MongoDB              Local filesystem (./uploads/<project>)
  (Docker Compose or Atlas)
```

Key abstraction boundaries:

- `lib/storage.ts` exposes `save` / `read` / `delete` so the v1
  local-filesystem implementation can later be swapped for S3-compatible
  storage without touching routes or UI. Images are served through
  `app/api/files/[...path]/route.ts` rather than `/public`, so the storage
  backend can change without touching any `<img src>`.
- `lib/llm.ts` wraps all Claude calls (prompt construction, structured output
  schema, error handling) so the rest of the app never touches the Anthropic
  SDK directly.

## 2. LLM Integration

**Model**: `claude-sonnet-5`, vision-capable — the right tier for bulk
per-image generation (near-Opus quality at lower cost for what could be
thousands of calls).

**Structured output**: use `output_config.format` with a JSON schema instead
of prompt-and-parse, so responses are guaranteed valid:

```json
{
  "type": "object",
  "properties": {
    "qa_pairs": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "question": { "type": "string" },
          "answer": { "type": "string" },
          "category": { "type": "string", "enum": ["grounding", "factual", "reasoning"] }
        },
        "required": ["question", "answer", "category"],
        "additionalProperties": false
      }
    }
  },
  "required": ["qa_pairs"],
  "additionalProperties": false
}
```

**System prompt** (cached via `cache_control: {type: "ephemeral"}` since it's
reused on every generation call): instructs the model to act as a VQA dataset
annotator, generate a mix of grounding / factual / reasoning questions
strictly grounded in the image, with no hallucinated detail. Number of pairs
per image (`N`, default 5) is a per-project config value.

**Cost control**:
- Downscale images (via `sharp`) to a configurable max long-edge (default
  1568px) before sending to the API — the original is kept for storage/export.
- Pre-flight cost estimate endpoint before bulk-generate actions.
- Server-side guard: generation refuses to re-run for `reviewed`/`approved`
  images unless `force: true` is passed.
- Persist prompt/completion token usage per image for a running cost view.
- Stretch: route large "regenerate all" jobs (20+ images) through the Batches
  API (50% cheaper, async) instead of the synchronous path.

**Error handling**: rely on SDK retries for 429/5xx; explicitly handle
`stop_reason === "refusal"` by leaving the image `pending` with a
`generationError` field so the annotator can label manually instead of
silently failing.

## 3. Data Model (Mongoose)

**Project**: `name`, `description`, `generationConfig.numQuestionsPerImage`
(default 5), `generationConfig.customInstructions`,
`generationConfig.maxImageLongEdgePx` (default 1568),
`stats.imageCount`/`stats.approvedCount` (denormalized), timestamps.

**Image**: `projectId` (indexed), `storageKey`, `originalFilename`,
`mimeType`, `width`, `height`, `sizeBytes`, `status` (`pending` → `drafted` →
`reviewed` → `approved`), `annotationCount`/`approvedCount` (denormalized),
`lastGeneratedAt`, `generationError`, `usage.promptTokens`/
`usage.completionTokens`, timestamps.

**QAPair**: `imageId` (indexed), `projectId` (denormalized, indexed),
`question`, `answer`, `category` (`grounding`/`factual`/`reasoning`),
`source` (`llm`/`human`, immutable), `status` (`draft`/`edited`/`approved`/
`rejected`), `order`, timestamps.

Indexes: `Image{projectId, status}` for the review queue,
`QAPair{imageId, order}` and `QAPair{projectId, status}` for export.

## 4. Core Workflow

1. **Create project** with generation defaults.
2. **Batch upload images** (drag-and-drop / multi-select) →
   `POST /api/projects/[id]/images` → resize/validate, store, create `Image`
   docs as `pending`.
3. **Generate with AI** (per-image or "generate for all pending") →
   `POST /api/images/[id]/generate` → Claude vision call with structured
   output → persist `QAPair` docs (`source: llm`, `status: draft`) →
   `Image.status → drafted`.
4. **Review UI**: queue defaults to `pending`/`drafted` images, oldest first.
   Per image: edit text inline, delete a pair, add a human pair, approve
   individual pairs or the whole image. Keyboard-driven (approve, edit
   focused pair, delete, add, next/previous image, regenerate) so the common
   path never needs a mouse.
5. **Bulk actions**: regenerate selected, approve-all for drafted-only
   images, filter by status.
6. **Export**: pick scope (project / filtered subset) → download JSONL.

## 5. Export Format

Default: one JSONL record per image, approved QA pairs collapsed into a
multi-turn conversation — the standard LLaVA/ShareGPT shape used by most open
MLLM fine-tuning frameworks (LLaVA, Qwen-VL, etc.):

```json
{"id": "<imageId>", "image": "images/<originalFilename>", "conversations": [
  {"from": "human", "value": "<image>\nWhat color is the car in the foreground?"},
  {"from": "gpt", "value": "The car in the foreground is red."},
  {"from": "human", "value": "How many people are visible?"},
  {"from": "gpt", "value": "Three people are visible in the frame."}
]}
```

A secondary single-turn-per-row mode is a toggle on the same export function,
not a separate pipeline. Only `approved` pairs are exported by default (with
an option to include `edited`). Export streams JSONL directly in the
response — datasets are small enough at single-user scale to skip a
background job — with an option to bundle referenced images into an
`images/` subfolder.

## 6. API Surface

```
POST   /api/projects                            create project
GET    /api/projects                             list projects
GET    /api/projects/[projectId]                 project detail + stats
PATCH  /api/projects/[projectId]                  update generation config
DELETE /api/projects/[projectId]

POST   /api/projects/[projectId]/images           batch upload (multipart)
GET    /api/projects/[projectId]/images           list images (filter/paginate)
GET    /api/images/[imageId]                      image detail
DELETE /api/images/[imageId]

POST   /api/images/[imageId]/generate             trigger draft generation
POST   /api/images/[imageId]/generate/estimate    pre-flight cost estimate

GET    /api/images/[imageId]/annotations          list QA pairs
POST   /api/images/[imageId]/annotations          add human-authored pair
PATCH  /api/annotations/[annotationId]             edit / change status
DELETE /api/annotations/[annotationId]
POST   /api/annotations/bulk                       approveAll / delete

POST   /api/projects/[projectId]/export           stream JSONL (+ images)
GET    /api/files/[...path]                        serve stored images
```

## 7. File/Directory Layout

```
app/
  layout.tsx, page.tsx                          dashboard / project list
  projects/[projectId]/page.tsx                  gallery + upload
  projects/[projectId]/review/page.tsx           keyboard-driven review queue
  api/...                                        route handlers (see §6)
lib/
  db.ts            Mongoose connection singleton
  storage.ts        storage interface + LocalStorage implementation
  llm.ts             Anthropic client wrapper, prompt + schema
  export.ts          JSONL builders (multi-turn / single-turn)
  validation.ts       zod request schemas
models/
  Project.ts, Image.ts, QAPair.ts
components/
  UploadDropzone.tsx, ImageGrid.tsx, ImageCard.tsx, StatusBadge.tsx
  AnnotationEditor.tsx, ReviewQueue.tsx, CostEstimateDialog.tsx
hooks/
  useKeyboardShortcuts.ts, useReviewQueue.ts
docker-compose.yml   local MongoDB
.env.local.example    ANTHROPIC_API_KEY, MONGODB_URI, UPLOAD_DIR
```

## 8. Phased Build Plan

- **Phase 0 — Scaffolding**: `create-next-app` (TS, App Router, Tailwind);
  install `mongoose`, `@anthropic-ai/sdk`, `sharp`, `zod`; Docker Compose for
  local Mongo; `.env.local.example`.
- **Phase 1 — Upload/storage/gallery**: `lib/storage.ts`, minimal `Image`
  model, upload route + gallery with thumbnails.
- **Phase 2 — Full data model + CRUD**: `Project`/`Image`/`QAPair` schemas,
  CRUD route handlers, `lib/validation.ts`.
- **Phase 3 — Claude vision integration**: `lib/llm.ts`, generate route +
  persistence, cost-estimate route, error handling.
- **Phase 4 — Review/edit UI**: `AnnotationEditor.tsx`, `ReviewQueue.tsx`,
  keyboard shortcuts, optimistic updates.
- **Phase 5 — Export pipeline**: `lib/export.ts`, export route + UI.
- **Phase 6 — Polish**: stats/cost dashboard, search/filter, bulk actions,
  Batch API option, empty states.
- **Phase 7 — Stretch**: auth (multi-user), S3 storage backend, dataset
  export versioning, multi-turn dialogue annotation type.

## 9. Non-Functional Notes

- **Env vars**: `ANTHROPIC_API_KEY`, `MONGODB_URI`, `UPLOAD_DIR` (default
  `./uploads`, kept outside `/public`).
- **Image handling**: accept JPEG/PNG/GIF/WebP, convert others via `sharp`,
  cap upload size (~10MB), resize a copy to `maxImageLongEdgePx` before every
  API call to bound token cost.
- **Review queue speed**: default filter to `pending`/`drafted`, oldest
  first; full keyboard control over the common review path; visible
  progress indicator (X/Y images reviewed).
