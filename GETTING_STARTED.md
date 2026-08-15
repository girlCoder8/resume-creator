# Getting Started with resume-creator

## Quick Start Commands

### 1. Get Started
```bash
# Navigate to the skill directory
cd resume-creator

# Check paths and verify the skill can run
python3 scripts/creator.py paths
```

This will output:
- `main` — path to your main resume
- `main_exists` — whether a main resume already exists
- `output_dir` — where generated resumes are saved
- `creator_root` — the skill's absolute directory
- `warnings` — any issues to address

### 2. Install Dependencies

Choose one of these options:

**Option A: Using `uv` (Recommended)**
```bash
# Install uv if you don't have it
curl -LsSf https://astral.sh/uv/install.sh | sh

# uv will auto-install dependencies on first run of render.py
```

**Option B: Using setup.sh (No uv required)**
```bash
bash scripts/setup.sh
```

This creates a `.venv` directory with all dependencies.

### 3. Set Up Your Main Resume (First Run)

```bash
# Search for an existing main resume on your machine
python3 scripts/creator.py locate
```

Then choose one of:
- **Have an existing main?** Adopt it with `creator.py adopt <path>`
- **First time?** Follow `references/onboarding.md` to import a resume or be interviewed

### 4. Execute the Skill

The skill is invoked through Claude with natural language, but you can test rendering directly:

**Tailor a resume for a job:**
```bash
# In Claude, ask: "Tailor my resume for this job posting: <URL or pasted text>"
# Or set it up first with: "Set up my resume"
```

**Test rendering with an existing tailored resume:**
```bash
uv run scripts/render.py \
  --tailored <path-to-tailored_resume.json> \
  --out-dir <output-directory> \
  --verify-docx
```

**Run diagnostics if something breaks:**
```bash
python3 scripts/creator.py doctor
```

### 5. Day-to-Day Commands

```bash
# Tailor a resume for a job (say this in Claude)
"Tailor my resume for this job posting: <url>"

# Add new work to your main resume
"Add this to my resume: I shipped X feature"

# Check if everything is working
"Is my resume creator working?"

# Find where your main resume is stored
"Where's my main?"
```

## Key Directories

- `~/.resume-creator/` — Your main resume and backups (default home)
- `~/.resume-creator/backups/` — Snapshots before each edit
- `~/.resume-creator/output/` — Generated resumes by company/role
- `.claude/skills/resume-creator/` — This skill's code

## Changing the Home Directory

To use a different folder for storing your resume:
```bash
python3 scripts/creator.py set-home <new-directory>
```

## Requirements

- Python 3.10+
- Network access (for first-time dependency installation)
- Optional: `uv` for zero-setup dependency installation
- Optional: LibreOffice (for `--verify-docx` page count verification)
