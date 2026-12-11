# Job Portal Application

Existing project extended in place. The application uses React/Vite, Express/Mongoose, MongoDB, Cloudinary and a Python FastAPI + CrewAI + Groq service.

## Project structure

- `frontend/` — React, Vite, Tailwind CSS, Redux Toolkit and React Router.
- `backend/` — Express API, Mongoose models, JWT cookie authentication, Cloudinary and feature APIs.
- `ai-service/` — FastAPI resume extraction, OCR and CrewAI/Groq analysis.
- `VERIFICATION_REPORT.md` — feature-by-feature implementation and test status.

## Prerequisites

- Node.js 20+ and npm.
- Python 3.10–3.12 recommended for CrewAI compatibility.
- MongoDB (local or Atlas).
- Cloudinary account (profile/company images and private resume storage).
- Groq API key (live AI analysis).
- Tesseract OCR installed and available on PATH for scanned PDF OCR (optional for text-based PDFs).

## Configure environment variables (Windows PowerShell)

From the project root:

```powershell
Copy-Item backend/.env.example backend/.env
Copy-Item ai-service/.env.example ai-service/.env
Copy-Item frontend/.env.example frontend/.env
```

Edit the new files locally. Do not commit or share them.

### `backend/.env`

- `PORT` — Express port (default 8000).
- `MONGO_URI` — MongoDB connection string.
- `SECRET_KEY` — long random JWT signing secret.
- `CLOUD_NAME`, `API_KEY`, `API_SECRET` — Cloudinary credentials.
- `AI_SERVICE_URL` — FastAPI base URL (default `http://127.0.0.1:9000`).
- `CLIENT_ORIGINS` — comma-separated allowed frontend origins.

### `ai-service/.env`

- `GROQ_API_KEY` — Groq API key.
- `TESSERACT_CMD` — optional full path to `tesseract.exe`; set this only if Tesseract is not on PATH.

### `frontend/.env`

- `VITE_API_BASE_URL=http://localhost:8000/api/v1`

Never put backend secrets or the Groq key in a `VITE_` variable.

## Install dependencies

Run each section from the project root in its own PowerShell terminal.

### Backend

```powershell
cd backend
npm install
```

### Frontend

```powershell
cd frontend
npm install
```

### AI service

```powershell
cd ai-service
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If PowerShell blocks activation, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` in that terminal, then activate again.

## Run all three services

Open three terminals at the project root.

**Terminal 1 — backend**

```powershell
cd backend
npm run dev
```

API base: `http://localhost:8000/api/v1`

**Terminal 2 — AI service**

```powershell
cd ai-service
.\.venv\Scripts\Activate.ps1
uvicorn main:app --reload --port 9000
```

Health check: `http://127.0.0.1:9000/`

**Terminal 3 — frontend**

```powershell
cd frontend
npm run dev
```

Open the Vite URL printed in the terminal (normally `http://localhost:5173`).

## Main workflows

- Job seeker: register/login as `jobseeker`, complete profile and skills, browse/apply for jobs, upload a resume, open Resume Analysis, view interviews, and open `/features` for saved jobs, recommendations and notifications.
- Recruiter: register/login as `recruiter`, create a company, post/manage jobs, review applicants, update application status, schedule interviews, and open `/features` for analytics and messages.
- Admin: public signup intentionally cannot create an admin account. Provision an admin account securely through a controlled database/admin provisioning process; do not add a public admin signup option. Admin can view platform overview and user records through protected feature APIs.

## Feature API additions

All routes below are mounted under `/api/v1/features` and require a valid login cookie unless noted.

- `GET /saved-jobs`, `POST /saved-jobs/:jobId`, `DELETE /saved-jobs/:jobId`
- `GET /notifications`, `PATCH /notifications/:id/read`, `PATCH /notifications/read-all`
- `GET /messages` (conversation list), `GET /messages/:userId`, `POST /messages/:userId`
- `GET /companies/:companyId/reviews`, `POST /companies/:companyId/reviews`
- `GET /recommendations`, `GET /skill-gap/:jobId`
- `GET /analytics` (recruiter/admin)
- `GET /admin/overview`, `GET /admin/users`, `DELETE /admin/users/:userId` (admin only)

Existing job endpoints also include recruiter/admin `PUT /api/v1/job/:id` and `DELETE /api/v1/job/:id`. Deletion is blocked when applications exist to preserve application history.

## AI resume analysis

The React page uploads a PDF/DOCX and job description to the authenticated Node endpoint. Node forwards the upload to FastAPI. FastAPI extracts selectable PDF/DOCX text and attempts OCR on scanned PDF pages / embedded DOCX images, then runs the CrewAI tasks using Groq. Configure Groq and Tesseract locally before expecting live AI output.

## Manual verification

1. Start MongoDB and all three application services.
2. Register separate job seeker and recruiter test accounts.
3. Create a recruiter company and a test job.
4. Apply as the job seeker and confirm the application appears for the recruiter.
5. Change application status and check the job seeker notifications.
6. Schedule an interview and check the job seeker Interviews page and notification list.
7. Save/remove a job and verify it in `/features`.
8. Add skills to the job seeker profile and inspect recommended jobs and skill gaps.
9. Send a message using the other test user's account ID in the Messages panel.
10. Submit a company review and inspect the company review API.
11. Configure Groq/Tesseract and test text-based PDF, DOCX and scanned PDF analysis.

Use fictional test users and resumes. Do not upload another person's personal resume without permission.

## Troubleshooting

- **MongoDB connection error:** check `MONGO_URI`, Atlas network access and database credentials.
- **401 responses:** sign in again; the API uses an HTTP-only JWT cookie and requests must include credentials.
- **CORS errors:** set `CLIENT_ORIGINS` to the exact Vite origin, including its port.
- **Resume upload errors:** check file extension/size, Cloudinary credentials and AI service availability.
- **Groq errors:** verify `GROQ_API_KEY`, model availability and account limits in the Groq console.
- **OCR not running:** install Tesseract and set `TESSERACT_CMD` to the actual executable path.
- **Frontend build errors:** delete local `node_modules` only if needed, then run `npm install` in `frontend` and `backend`.

## Security notes

- Never share `.env` files, JWT cookies, database URLs or API keys.
- Rotate credentials if they were ever included in a shared archive.
- Do not expose private resume URLs in ordinary profile or applicant API responses.
- The feature additions are an incremental development stage; see the verification report for unimplemented and unverified requirements.


## Stage 3 update

This incremental update builds on the Stage 2 archive and does not replace the original stack.

- Added a persistent light/dark theme toggle to the shared navigation. The preference is stored in browser local storage.
- Added an Admin workspace user list with a guarded delete action and a confirmation prompt.
- Added a notification unread count and a "mark all as read" action.
- Tightened direct-message history access so only a job seeker/recruiter pair connected by an application can retrieve the conversation.
- Updated the job details page to check the signed-in job seeker's own application list instead of depending on applicant records being exposed in public job details.
- Job details now return an application count without exposing the underlying applicant/application documents.

The theme overrides cover common existing Tailwind utility classes; individual pages may still need visual review in both themes. Messaging remains request/response based, not Socket.IO real-time delivery.


## Stage 4 update

This update continues the Stage 3 project and includes:
- A mobile collapsible navigation menu.
- Skill-gap results accessible directly from recommendation cards.
- Safer message relationship checks across all applications between a recruiter and candidate.
- Input ID validation for selected feature APIs.
- Less detailed client-facing errors for AI-service connection failures.

The project remains an incremental build. Refer to `VERIFICATION_REPORT.md` for the actual feature status and tests. The project has not been fully end-to-end verified and must not be represented as a completed 26-feature release.


## Stage 5 implementation — password recovery and structured AI output

### Password recovery
The backend now exposes:
- `POST /api/v1/user/password/forgot` with `{ "email": "account@example.com" }`
- `POST /api/v1/user/password/reset/:token` with `{ "password": "new-password" }`

Reset tokens are generated with a cryptographically secure random generator, stored only as SHA-256 hashes, expire after 15 minutes, and are single-use. Passwords are re-hashed with bcrypt. Account existence is not disclosed by the request endpoint.

Configure these backend environment variables to enable email delivery:
- `SMTP_HOST`
- `SMTP_PORT` (587 for STARTTLS or 465 for implicit TLS)
- `SMTP_USER`
- `SMTP_PASS`
- `MAIL_FROM`
- `CLIENT_URL` (for example `http://localhost:5173`)

Install the added mail dependency in `backend` with `npm install`. Without valid SMTP configuration, the forgot-password endpoint returns HTTP 503 and does not expose reset tokens.

### Structured AI resume response
The CrewAI final task now requests a strict JSON object and validates JSON syntax and required top-level fields before returning it. Unsupported match-status values are rejected. The frontend currently displays the structured response as formatted JSON text; a dedicated visual report layout remains future work.

### Stage 5 testing notes
Static code compilation and source checks are included in `VERIFICATION_REPORT.md`. Live SMTP delivery, MongoDB reset-token persistence, Groq calls with the new JSON-only prompt, and browser-based password recovery remain unverified until configured and run in your environment.

## Stage 6 — moderation, messaging and analytics

The next implementation stage adds:
- Admin report queue, job moderation, account activation/deactivation and audit history.
- Authenticated Socket.IO messaging. Only job seekers/recruiters connected through a job application can join/send in a conversation. Messages are persisted in MongoDB.
- Expanded recruiter/admin analytics with actual MongoDB aggregates and daily application trend counts.
- A structured AI resume analysis report interface for the validated CrewAI JSON response.

### Install updated dependencies
Run these commands after extracting the project:

```powershell
cd backend
npm install
cd ../frontend
npm install
```

The backend now requires `socket.io`; the frontend requires `socket.io-client`. The npm lockfiles may need to be refreshed by `npm install` in an environment with package registry access.

### Stage 6 environment and run
Keep existing MongoDB, JWT, Cloudinary, SMTP and Groq environment variables. Do not put actual `.env` files in the archive. Start MongoDB, then run backend (`npm run dev`), frontend (`npm run dev`), and AI service (your existing FastAPI/Uvicorn command). The frontend uses the same `VITE_API_BASE_URL` for REST and derives the Socket.IO origin by removing `/api/v1`.

### Admin UI
- `/admin/moderation` — admin-only user, job, report and activity views.
- `/admin/analytics` — recruiter/admin analytics dashboard.
- `/messages` — live messaging page; conversations are only available to users connected through an application.

### Moderation policy
Public job search excludes jobs explicitly deactivated or rejected by moderation. Newly created jobs retain the schema default moderation state (approved) for backward compatibility; configure a pending-review policy separately if every new posting must be held for approval.


## Stage 7 incremental changes

- Profile editing now supports education, experience, certifications and portfolio links as validated JSON arrays, in addition to existing contact details and skills.
- Profile page displays these sections and a transparent profile-completion percentage.
- Resume replacement cleans up the previous private Cloudinary asset after a successful new upload; an explicit remove-resume option is available.
- Job details now include a saved-job toggle backed by the MongoDB saved-jobs API.
- Interview management now includes recruiter/admin edit and cancellation APIs, with candidate notifications.
- Application uniqueness is enforced with a compound MongoDB index as a second line of defence against duplicate applications.
- Password-reset email validation was corrected to reject whitespace and malformed addresses correctly.

The Stage 7 changes remain incremental. Do not treat features as fully verified until the integration steps in `VERIFICATION_REPORT.md` have been run with configured MongoDB, SMTP, Cloudinary and Groq credentials.


**Lockfile note:** The Stage 6 archive declares Socket.IO dependencies that are not yet recorded in the bundled npm lockfiles. Run `npm install` once in both `backend` and `frontend` with registry access; this refreshes lockfiles. Thereafter, `npm ci` can be used for reproducible clean installs.


## Stage 8 — UI/UX redesign

The Stage 8 update redesigns the existing React frontend without replacing the
application architecture or changing backend APIs. It introduces a shared navy
and royal-blue design system, consistent surfaces and form controls, responsive
navigation, persistent light/dark theme selection, refreshed public hero and
footer, and shared styling for dashboards, tables, cards, dialogs, forms, and
AI interfaces.

### Run the redesigned frontend

```bash
cd frontend
npm install
npm run dev
```

For a production bundle:

```bash
npm run build
```

The theme control in the navigation bar switches between light and dark mode.
The selected mode is saved in browser local storage under `jobportal-theme`.
The UI continues to use the existing API endpoints and Redux/router flows.


## Stage 9 — final quality audit

The Stage 9 pass continues from the Stage 8 project and includes a source-level UI/UX quality review. It fixes the broken Navbar import in the Messages page, prevents global table sizing from causing page-level horizontal overflow, improves keyboard focus and reduced-motion behavior, strengthens legacy dark-theme compatibility, and applies the saved theme before the React app mounts.

### Final verification status
- Backend JavaScript syntax: PASS (28 files).
- Python AI-service syntax: PASS (3 files).
- Frontend relative imports: PASS (no unresolved relative imports found).
- Package JSON parsing: PASS.
- Frontend install/build: BLOCKED in the packaging environment. Refresh the package lockfiles by running `npm install` in both `backend` and `frontend`, then run `npm run build` in `frontend`.
- Live MongoDB, SMTP, Cloudinary, Socket.IO, Groq/CrewAI and browser/device tests: BLOCKED or NOT RUN. No successful live integration or browser test is claimed.

See `VERIFICATION_REPORT.md` and `FEATURE_COMPLETION_CHECKLIST.md` for the 26-feature audit, test evidence, limitations and local verification commands.

### Security reminder
Create local `.env` files from the included `.env.example` files. Never commit or share actual API keys, SMTP passwords, database credentials, JWT secrets, or production environment files.


## Resume document extraction notes

The resume-analysis upload accepts `.pdf` and `.docx` files up to 5 MB and checks the file signature on both the Express and FastAPI sides.

### PDF processing

- Text-based pages are read with PyMuPDF.
- Pages with little or poor selectable text are rendered and passed through Tesseract OCR.
- OCR evaluates Tesseract page segmentation modes 6, 11 and 3 using OCR confidence plus text-readability heuristics; it does not simply select the longest output.
- Each page is processed separately and page extraction methods are returned to the frontend.
- Password-protected, damaged, empty and over-limit PDFs are rejected with a readable error.

### DOCX processing

- Paragraphs and tables are read in document order.
- Section headers and footers are included.
- Embedded images are passed through OCR when Tesseract is available.
- DOCX page count is intentionally reported as unavailable because pagination depends on the word processor and rendering environment.

### Extraction quality

The service returns an extraction diagnostic and warnings. The heuristic is not a calibrated probability of correctness. Poorly extracted content is rejected before CrewAI is called. A medium-quality document may still contain OCR mistakes, so users should review the report and original resume.

### Important limitations

No general-purpose OCR pipeline can guarantee correct extraction from every resume. Complex Word text boxes, SmartArt, unusual floating objects, handwriting, very low-resolution scans, complex multi-column layouts and unusual scripts may need a specialized layout/OCR engine or manual review. The current implementation does not claim universal support for those cases. Tesseract must be installed on the machine running the AI service for scanned documents and embedded-image OCR.

### Local configuration

The distribution excludes `.env`, `node_modules`, Python virtual environments, `.git` and cache files. Copy each `.env.example` to `.env` and enter your own credentials. Never share real API keys in project archives.
