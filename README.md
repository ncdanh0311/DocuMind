<div align="center">
  <img src="./assets/logo.png" alt="DocuMind logo" width="160" />
  <h1>DocuMind</h1>
  <p>Personal document notebooks and flashcard review for web and Android.</p>
  <p><a href="https://docu-mind-eight-sable.vercel.app/">Try the web app</a> · <a href="https://github.com/ncdanh0311/DocuMind/releases/download/v1.0.0-beta.1-build.1047/DocuMind-1.0.0-beta.1-1047.apk">Download Android APK · build 1047</a> · <a href="./README_VN.md">Tiếng Việt</a></p>
</div>

## About

DocuMind helps students and researchers organize documents into notebooks, read extracted text and create flashcards linked to source passages. Review schedules and progress are stored on the server for use across clients.

The current beta is `1.0.0-beta.1` (Android build `1047`). Web learning flows have been checked with a test account. Installation, in-place updates and web–Android synchronization still await verification on a physical Android device.

**AI chat and summarization are temporarily disabled.** The beta supports text extraction from PDFs with a text layer, DOCX and UTF-8 TXT. Scanned PDFs require OCR, which is currently unavailable. Reviews require an internet connection.

## Quick start

1. Open the [web app](https://docu-mind-eight-sable.vercel.app/) and register or sign in.
2. Create a notebook and upload a PDF with selectable text, a DOCX or a UTF-8 TXT file.
3. Open the document with **Đọc tài liệu**. Select a passage to create a source-linked flashcard, or open **Thẻ học và ôn tập** to create a card manually.
4. Choose **Ôn thẻ đến hạn**, reveal the answer and select **Đã nhớ** or **Chưa nhớ**. The next review date and progress are saved to your account.
5. Return to the notebook or reload the page to see the saved documents, cards and progress.

For Android, download the [signed beta APK](https://github.com/ncdanh0311/DocuMind/releases/download/v1.0.0-beta.1-build.1047/DocuMind-1.0.0-beta.1-1047.apk). The [release page](https://github.com/ncdanh0311/DocuMind/releases/tag/v1.0.0-beta.1-build.1047) includes the checksum and build manifest. Sign in with the same account to access server-side data. Physical-device installation and synchronization remain unverified.

## What you can do

- Organize documents in notebooks, upload files and download originals.
- Read extracted text, search notebook content and reopen saved source versions.
- Create, edit and delete flashcards, including cards linked to selected passages.
- Review due cards and track daily progress and learning streaks.
- Manage your account and recover access using email OTP.

## Architecture

| Component | Technology |
| --- | --- |
| Web | Next.js, React, TypeScript |
| Mobile | Flutter |
| API | FastAPI, SQLModel, Alembic |
| Data | PostgreSQL with pgvector, Neon object storage in the cloud beta |
| Deployment | Vercel, Render, GitHub Actions |

`backend/` contains the API, document processing and migrations. `web/` and `mobile/` contain the clients. `ai/` contains research and inference code, and `contracts/` contains shared fixtures. Operational guides live in `docs/`.

The clients communicate with the FastAPI backend over HTTPS in the cloud. The API checks account ownership, stores metadata and review state in PostgreSQL, and accesses the private document bucket on the server. Text extraction runs on demand. The cloud beta keeps `AI_ENABLED=false`.

## Local development

Requirements include Python 3.12.9+, uv, PostgreSQL with pgvector, Node.js 22 and Flutter for mobile development.

1. Copy `.env.example` to `.env`. Configure a fresh PostgreSQL database, a unique `SECRET_KEY` and the allowed web origins in `CORS_ORIGINS`. Keep secrets outside version control.
2. From the repository root, install backend dependencies, migrate the database and start the API.

   ```bash
   uv sync --frozen --only-group backend --only-group dev
   uv run --no-sync alembic upgrade head
   uv run --no-sync uvicorn backend.main:app --host 127.0.0.1 --port 8000
   ```

3. In another terminal, start the web app.

   ```bash
   cd web
   npm ci
   npm run dev
   ```

   Open http://localhost:3000. Set `NEXT_PUBLIC_API_URL=http://127.0.0.1:8000/api/v1` in `web/.env.local` if needed.

4. To run mobile locally, use a backend address reachable from the device.

   ```bash
   cd mobile
   flutter pub get
   flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8000/api/v1
   ```

   The example address is for an Android emulator. Physical devices need a reachable LAN address or an appropriate port forward.

Use a fresh database for the baseline migration. See the [Phase 1 guide](docs/PHASE1_IMPLEMENTATION_VI.md) for setup and existing database considerations. [Docker setup](docs/docker_setup.md) is also available.

### Configuration

| Variable | Purpose |
| --- | --- |
| `SECRET_KEY` | Random signing secret of at least 32 characters |
| `DATABASE_URL_OVERRIDE` | PostgreSQL connection URL for the API |
| `DATABASE_DIRECT_URL` | Direct database URL for migrations and backup operations |
| `CORS_ORIGINS` | JSON array of allowed web origins |
| `STORAGE_BACKEND` | `local` for local files or `neon_s3` for cloud storage |
| `AI_ENABLED` | Keep `false` for the current beta |
| `EMAIL_PROVIDER` | `smtp`, `brevo` or `gmail_api` for password reset email |
| `NEXT_PUBLIC_API_URL` | Web API base URL, including `/api/v1` |

Generate a signing secret with `python -c "import secrets; print(secrets.token_hex(32))"`. Configure provider credentials only on the backend. See `.env.example` for the complete variable list.

### API health

- `GET /health` reports that the API process is responding.
- `GET /ready` checks the database connection, migration revision and pgvector extension.
- Interactive API documentation is available at `/docs` on the local backend.

The Render Free service can spin down during inactivity. The first login after a pause may take roughly a minute while the service starts.

## Verification

```bash
uv run --no-sync pytest
```

```bash
cd web
npm test
npm run lint
npm run build
```

```bash
cd mobile
flutter test
```

Database integration tests require a dedicated `TEST_DATABASE_URL` ending in `_test`. Tests may truncate its tables. See the [test setup](docs/PHASE1_IMPLEMENTATION_VI.md#kiểm-thử-cô-lập).

GitHub Actions runs backend tests and migration checks, web lint and production build, and Flutter tests and APK builds. Signed beta builds require the release signing configuration. See the [release guide](docs/CLOUD_BETA_RELEASE_VI.md) for provenance and publication details.

## Documentation

- [Document reading and history](docs/PHASE3_READING_VI.md)
- [Flashcards and review scheduling](docs/PHASE4_STUDY_VI.md)
- [Storage, backup and operations](docs/PHASE3_OPERATIONS_VI.md)
- [Cloud beta release guide](docs/CLOUD_BETA_RELEASE_VI.md)
- [Gmail OTP configuration](docs/GMAIL_OTP_VI.md)
- [AI pipeline and model setup](docs/PHASE2_IMPLEMENTATION_VI.md)
- [Project roadmap](docs/PERSONAL_PROJECT_ROADMAP_VI.md)

## Attribution

DocuMind was originally based on the project by [Đoàn Tấn Minh Tân](https://github.com/TanDoan1234).
