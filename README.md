# open-exam

A private online examination system built on Next.js and SQLite, running as a standalone application with zero reliance on external databases, supporting the reuse of exam sessions.

## Key Features

- **Multi-session exam management**: Each exam session can be independently configured with its own question bank, number of questions selected, time limit, pass mark, maximum screen refreshes and access password; a unique entry point `/exam/[slug]` is generated, and the default exam displayed on the homepage can be specified.
- **Random Question Selection and Anti-Leakage**: The server uses `crypto.randomInt` for non-repeating random question selection; data sent to the front-end during the exam does not contain answers or explanations; if a student with the same registration number loses connection or refreshes the page, the original exam paper, selected draft answers and remaining time are automatically restored.
- **Screen-switching anti-cheating**: Simultaneously monitors `visibilitychange` and `window.blur` (with a 850ms deduplication period to prevent false positives), recording the time of each screen switch and the duration of absence; if the set limit (default > 3 times) is exceeded, the front-end is frozen and the server automatically locks the exam paper, marking it as a cheating attempt and submitting the answer sheet; the backend supports viewing the timeline and manual review.
- **Automatic Marking and Statistics Backend (`/admin`)**: Automatic marking, breakdown of accuracy rates by subject/question type, score distribution, ranking of incorrect questions in the question bank, individual exam details, JSON question bank import and UTF-8 BOM CSV export.
- **Two-tier integration of faculties and classes**: Supports keyword searches for classes; the backend allows online maintenance of a global dictionary of faculties and classes.

## Quick Start

Requires **Node.js 22.13+** (using the built-in `node:sqlite`).

```bash
cp .env.example .env.local
# Please ensure you amend ADMIN_PASSWORD and ADMIN_SESSION_SECRET in .env.local

npm ci
npm run build
npm run start
```

- Exam portal: `http://localhost:3000`
- Admin dashboard: `http://localhost:3000/admin` (see `.env.example` for the default development password; please change this before going live)

## Docker deployment

```bash
ADMIN_PASSWORD=your_strong_password \
ADMIN_SESSION_SECRET=your_long_random_secret \
docker compose up -d --build
```

The SQLite data file is persistently mounted at `./data/exam.db`. If you need to log client IP addresses after reverse proxy, please configure the `X-Real-IP` and `X-Forwarded-For` request headers in Nginx.

## Initialising the Private Question Bank and Classes

Upon first launch, when the database is empty, the system will prioritise loading `./data/seed-exam.json` (initial exams and question bank) and `./data/seed-colleges.json` (colleges and classes dictionary, formatted as `{ ‘College Name’: [‘Class 1’, ‘Class 2’] }`) ; if these do not exist, the system will automatically populate the database with the built-in generic sample data. The `/data/` directory is ignored by `.gitignore`, and data can also be imported directly via the `/admin` backend.

## Licence

MIT


Translated with DeepL.com (free version)
