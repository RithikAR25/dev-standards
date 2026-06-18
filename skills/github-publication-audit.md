# Skill — GitHub Publication Audit

**Pre-publication checklist before pushing any project to a public GitHub repository.**

Run this skill as the last step before making a repo public. A failed audit is a blocker — do not publish until all checks pass.

---

## Phase 1 — Credentials Sweep

Scan the entire codebase for secrets, API keys, and credentials.

**Files to check manually:**
- `.env` (should NOT be committed — verify `.gitignore`)
- `src/main/resources/application.properties`
- `src/main/resources/application-*.properties` (all profiles)
- Any test config files (`src/test/resources/`)
- `docker-compose.yml`
- Any CI/CD config files (`.github/workflows/`)

**Patterns to grep for:**

```powershell
# Hardcoded secrets (PowerShell)
Select-String -Path "**\*" -Pattern "(password|secret|api[_-]?key|token|private[_-]?key)\s*=\s*[^$\{]" -Recurse -CaseSensitive:$false

# Hardcoded connection strings
Select-String -Path "**\*" -Pattern "jdbc:mysql://[^$\{]|mongodb\+srv://[^$\{]" -Recurse

# Common secret patterns
Select-String -Path "**\*" -Pattern "(sk_live|rk_live|AKIA|sg\.|razorpay_)" -Recurse
```

**Pass condition:** Every sensitive value uses env var placeholders (`${VAR_NAME}` or `${VAR_NAME:default}`). No raw credentials anywhere in committed code.

---

## Phase 2 — `.gitignore` Audit

Verify the `.gitignore` covers all required patterns:

```gitignore
# Required — verify each is present
.env
.env.local
.env.*.local

# Java / Maven
target/
*.class
*.jar
!**/src/main/**/*.jar

# IDE
.idea/
*.iml
.vscode/
*.swp

# OS
.DS_Store
Thumbs.db

# Node / React
node_modules/
dist/
build/
.vite/

# Logs
*.log
logs/
```

**Pass condition:** Running `git status` after a fresh clone shows no `.env` or `target/` files as tracked.

---

## Phase 3 — `.env.example` Completeness

Every environment variable used in the application must have a corresponding entry in `.env.example` with:
1. The exact variable name
2. A placeholder value (never a real value)
3. A comment explaining what it is and where to get it

```env
# .env.example — copy to .env and fill in your values

# Database — run MySQL via Docker Compose or use a cloud DB
DB_HOST=localhost
DB_PORT=3306
DB_NAME=your_app_db
DB_USER=root
DB_PASSWORD=your_password_here

# JWT — generate a secure random 256-bit string for production
# Example: openssl rand -hex 32
JWT_SECRET=replace-with-a-secure-random-256-bit-secret

# Cloudinary — get from cloudinary.com dashboard
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

**Pass condition:** A developer can clone the repo, copy `.env.example` to `.env`, and know exactly what to fill in without asking anyone.

---

## Phase 4 — README Completeness

The `README.md` must include all of the following sections:

- [ ] **Project title and one-line description**
- [ ] **Tech stack** (with versions)
- [ ] **Screenshots or demo** (at least one)
- [ ] **Prerequisites** (Java version, Node version, Docker, etc.)
- [ ] **Setup steps** in exact order:
  1. Clone the repo
  2. Configure `.env`
  3. Start Docker services
  4. Run database migrations/seed
  5. Start backend
  6. Start frontend
- [ ] **Default credentials** (if any — e.g. admin account created by seed)
- [ ] **Key features list**
- [ ] **Architecture overview** (brief — one paragraph or diagram)

**Pass condition:** A developer who has never seen the project can get it running in under 30 minutes by following the README alone.

---

## Phase 5 — Seed Data Check

The project must be runnable from a fresh clone without manual database setup.

- [ ] A seed SQL file exists and is committed (e.g. `docs/database/seed_data.sql`)
- [ ] The README references the seed file and explains how to apply it
- [ ] The seed file creates all required data (categories, products, admin user, etc.)
- [ ] A new developer can get the app to a working state using only the seed file

**Test:** Follow your own README on a fresh environment. Time it.

---

## Phase 6 — Documentation Consistency

Verify that documentation matches the actual running code:

- [ ] Schema files (`schema.sql`) match the actual database structure (run a fresh migration and compare)
- [ ] API examples in the README or docs match the actual response shape from the backend
- [ ] Setup steps in the README actually work (test them)
- [ ] Port numbers in docs match what the app actually listens on
- [ ] Docker service names in docs match `docker-compose.yml`

---

## Phase 7 — Git History Secret Scan

Check that secrets were never committed — even in old commits that were later removed.

```powershell
# Check if .env was ever committed
git log --all --full-history -- ".env"

# Check git history for secret patterns
git log --all -p | Select-String -Pattern "(password|secret|api_key)\s*=\s*[^$\{]" -CaseSensitive:$false
```

**If secrets are found in git history:**
1. Use `git filter-repo` or BFG Repo Cleaner to purge the history
2. Force-push the cleaned history
3. Rotate all exposed secrets immediately

**Pass condition:** `git log --all --full-history -- ".env"` returns no results.

---

## Final Checklist

- [ ] Phase 1: No credentials in code
- [ ] Phase 2: `.gitignore` complete
- [ ] Phase 3: `.env.example` complete with comments
- [ ] Phase 4: README covers all required sections
- [ ] Phase 5: App is runnable from a fresh clone
- [ ] Phase 6: Documentation matches running code
- [ ] Phase 7: Git history is clean

**All 7 must pass before making the repo public.**
