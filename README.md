# jadphotoweb

**Photo gallery and preview-watermarking platform for sports photographers.**

Photographers who shoot youth football matches face the same problem: they need
to show hundreds of photos to parents so they can find their kid, without giving
the full-resolution files away for free.

This platform solves that. Photos are organised per match, and every uploaded
image is automatically processed into a watermarked preview. The preview is what
the public browses; the original stays with the photographer.

---

## How it works

```
Photographer                     Server                      Public gallery
     │                             │                               │
     ├── create match ────────────►│  Match document (MongoDB)     │
     │   name, date, category      │                               │
     │                             │                               │
     ├── bulk upload ─────────────►│  multer (memory storage)      │
     │   JPEG/PNG/GIF              │         │                     │
     │                             │         ▼                     │
     │                             │  sharp pipeline:              │
     │                             │   1. resize to 900px          │
     │                             │   2. composite watermark.png  │
     │                             │   3. write sample_<name>      │
     │                             │         │                     │
     │                             │         ▼                     │
     │                             │  Photo document ──────────────►  browse by match
     │                             │  linked to Match                 watermarked only
```

The image never touches disk unprocessed: `multer` keeps the upload in memory
and `sharp` writes only the derived preview.

---

## Architecture

Two independent applications, deployable separately.

### `backend/` — Express + MongoDB

| Concern | Implementation |
|---|---|
| Upload handling | `multer`, memory storage, MIME + extension allowlist |
| Image processing | `sharp` — resize + watermark composite |
| Persistence | `mongoose` — `Match` and `Photo` with referential linking |
| Delivery | Streams stored previews with explicit content type |

**Data model**

```
Match                                  Photo
├── matchName      String required     ├── filename   String required
├── date           Date required       ├── match      ObjectId → Match
├── time           String required     └── createdAt  Date
├── category       9|11|13|15|17|19
├── mainImagePath  String
└── photos         [ObjectId → Photo]
```

`category` is constrained by enum to the youth age brackets actually used in
amateur competition, so invalid categories are rejected at the schema level
rather than in application code.

**API**

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/createMatch` | Create a match with its cover image |
| `POST` | `/uploadPhotos` | Bulk upload; generates watermarked previews |
| `GET` | `/getAllMatches` | List all matches |
| `GET` | `/getMatchInformation` | Match detail |
| `GET` | `/getImagesByMatch` | Previews belonging to a match |
| `GET` | `/uploads/:photoId` | Stream a single preview |

### `frontend/` — React + TypeScript + Vite

| Concern | Implementation |
|---|---|
| UI primitives | Radix UI + Tailwind CSS |
| Forms | `react-hook-form` with `zod` schema validation |
| Uploads | `react-dropzone`, multi-file drag and drop |
| HTTP | `axios`, isolated in `services/` |
| Routing | `react-router-dom` |
| Feedback | `sonner` toasts |

```
src/
├── pages/        Home · Gallery · Match · CreateMatch · AddPhotos
├── components/   Hero · Navbar · PhotoGallery · MatchesGallery ·
│                 ImageUpload · ImageDialog · PhotoCard · MatchCard
├── services/     API access layer
├── hooks/        Shared React hooks
└── interfaces/   Shared TypeScript types
```

---

## Stack

**Backend** — Node.js · Express · MongoDB (Mongoose) · Sharp · Multer
**Frontend** — React · TypeScript · Vite · Tailwind CSS · Radix UI · Zod

---

## Running locally

Requires Node.js and a MongoDB instance.

```bash
# Backend
cd backend
npm install
cp .env.example .env      # set MONGODB_URI and PORT
npm run dev

# Frontend
cd frontend
npm install
npm run dev
```

---

## Status

Working project, last active 2024. Built as a complete vertical slice —
upload, processing, persistence and public browsing — rather than a prototype.

Not currently deployed.
