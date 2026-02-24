# Qaamuuska Af-Soomaaliga — Somali Dictionary

A production-ready Somali dictionary web application built with Next.js, SQLite, and Tailwind CSS.

## Quick Start

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) — the database auto-creates on first request.

## Features

- **Real-time search** with 200ms debounce, partial matching, pagination
- **Bulk import** via `/admin` (password-protected)
- **Auto-setup** — database, table, and indexes created automatically
- **Scalable** to 100,000+ entries with prepared statements and WAL mode

## Stack

| Component | Technology |
|-----------|-----------|
| Framework | Next.js (App Router) |
| Database | SQLite via better-sqlite3 |
| Styling | Tailwind CSS |
| Language | TypeScript |

## Project Structure

```
├── src/
│   ├── app/
│   │   ├── page.tsx              # Search UI
│   │   ├── layout.tsx            # Root layout + metadata
│   │   ├── globals.css           # Global styles
│   │   ├── admin/
│   │   │   └── page.tsx          # Admin panel (bulk import)
│   │   └── api/
│   │       ├── search/
│   │       │   └── route.ts      # GET /api/search?q=&page=
│   │       └── admin/
│   │           └── import/
│   │               └── route.ts  # POST /api/admin/import
│   └── lib/
│       └── db.ts                 # SQLite singleton + auto-setup
├── dictionary.db                 # Auto-created, gitignored
├── .env.local                    # ADMIN_PASSWORD
└── next.config.ts                # better-sqlite3 config
```

## Admin Import

1. Go to `/admin`
2. Enter the admin password (default: `changeme`, set via `ADMIN_PASSWORD` env var)
3. Upload a JSON file:

```json
[
  {
    "term": "baraf",
    "definition": "Ice, frozen water",
    "partOfSpeech": "noun",
    "gender": "masculine",
    "plural": "barafyo",
    "example": "Barafku wuu dhalaalayaa.",
    "root": "b-r-f"
  }
]
```

Required fields: `term`, `definition`. All others are optional.  
Duplicates (same normalized term + definition) are automatically skipped.

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `ADMIN_PASSWORD` | `changeme` | Password for `/admin` route |

## Database

The SQLite database (`dictionary.db`) is auto-created in the project root on first API request. It is **not** in the `public/` folder and is not web-accessible.

**Table schema:**
- `id` — auto-increment primary key
- `term` — original word
- `normalized` — lowercased for search
- `partOfSpeech`, `gender`, `plural` — grammar metadata
- `definition` — word definition
- `example` — usage example
- `root` — etymological root
- `createdAt` — timestamp

**Indexes:** `term`, `normalized`, unique on `(normalized, definition)`

## Deployment

### Self-hosted / VPS

```bash
npm run build
npm start
```

The SQLite database persists on disk. Suitable for single-server deployments.

### Vercel / Serverless

SQLite on disk doesn't work in serverless environments. Options:
- Use [Turso](https://turso.tech/) (libSQL, SQLite-compatible)
- Use [LiteFS](https://fly.io/docs/litefs/) on Fly.io
- Use PostgreSQL / PlanetScale instead

## Security

- No public write endpoints
- Admin route requires password header
- Database file outside web root
- Server-side queries only with prepared statements

## License

MIT
