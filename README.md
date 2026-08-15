# resume-creator

A Claude skill that keeps a **main resume** for you and generates **tailored one-page
resumes** for specific job postings, as an editable `.docx` with a matching PDF.

You give it a job posting (URL or pasted text). It selects from everything it knows
about your career, rewrites it in that posting's vocabulary, renders the document, looks
at the rendered page, and revises. The main resume persists between sessions and grows
as you ship things, so the fifth resume is better than the first.

No API keys. No accounts. No services. Your resume never leaves your machine.

## Install

Clone straight into your skills folder:

```bash
# available in every project
git clone https://github.com/girlCoder8/resume-creator.git ~/.claude/skills/resume-creator

# or just one project
git clone https://github.com/girlCoder8/resume-creator.git <project>/.claude/skills/resume-creator
```

Already have the directory (from a `.skill` file or a downloaded zip)? Copy it in instead:

```bash
cp -r resume-creator ~/.claude/skills/resume-creator
```

Then start a session and say *"set up my resume"* or *"tailor my resume for this job:
<url>"*.

Recommended: install [`uv`](https://docs.astral.sh/uv/) (`curl -LsSf
https://astral.sh/uv/install.sh | sh`). The renderer's dependencies then install
themselves on the first run. Without uv, run `bash scripts/setup.sh` once.

## First run

If you have already have a resume that you like, if not already, save it as a **PDF** (or text you can paste). The skill
reads it and converts it. If you don't, it interviews you. Either way it ends with a
validated `main_resume.json` and tells you what's in it.

The main holds more than a resume does: 2-3 headline and summary variants for
different kinds of roles, tags on every bullet, and priorities. That's what makes
tailoring produce something specific rather than a reformat.

## Where your data lives

Everything stateful lives outside the skill, so updating or re-sharing the skill never
touches your data:

```
~/.resume-creator/
  main_resume.json                       # the source of truth
  backups/                               # a snapshot before every edit
  output/<company>/<role>/
    resume.docx                          # the deliverable, edit it however you like
    resume.pdf                           # same document, and what most applications want
    resume.page1.png, fit.json, tailored_resume.json, job_description.txt
```

Point it elsewhere with `python3 scripts/creator.py set-home <dir>` (or `$RESUME_CREATOR_HOME`).

## Day to day

- *"Tailor my resume for this posting: <url>"* is the main loop.
- *"Add this to my resume: I shipped X"* does an additive update, with a backup first.
- *"Is my resume creator working?"* runs `python3 scripts/creator.py doctor`.
- *"Where's my main?"* runs `python3 scripts/creator.py locate`, which finds an existing one
  anywhere on the machine and tells you how to adopt it.

Wherever your main ends up living, the skill drops a `CLAUDE.md` in that folder
(`creator.py note`) explaining how to load it and that an empty home is not a first run. That
note is what makes a fresh session pick up where the last one left off instead of asking
who you are. It updates its own section and leaves the rest of an existing `CLAUDE.md`
untouched.

## How the page gets to one page

`scripts/render.py` does the layout itself: it measures the content, picks the
typographic scale that fills exactly one page, and only trims if the writing can't be
made to fit, reporting whatever it dropped. So "one page" is a property of the renderer,
not a thing the model has to keep re-checking. The model's job is content: what goes on
the page, and whether the page answers the posting.

The .docx is built from the same solved geometry and names Calibri, which is
metric-compatible with the Carlito the PDF embeds, so Word breaks the lines where the
measured layout broke them. Where LibreOffice is installed, `--verify-docx` confirms the
page count rather than assuming it.

## Where it runs

| | Works? |
|---|---|
| Claude Code (CLI, desktop, IDE) | Yes, the primary target |
| Cowork | Yes, with one setup step: see below |
| claude.ai chat | No. Nothing persists between conversations, so there's no main resume to build on |

Requirements: Python 3.10+, and network access the first time dependencies install.

**Cowork:** sub-agents are supported, so the review step gets an independent reviewer.
The thing to get right is where the main lives. Cowork sessions run in the cloud by
default and each session gets its own sandbox that is destroyed when the session ends, so
a main resume written to `~/.resume-creator` inside that sandbox does not survive. Point the
home at a location that persists (a connected folder in local execution, or a folder in
your Claude account's files) before onboarding:

```bash
python3 scripts/creator.py set-home <persisted-folder>
```

If the session can only reach your folders through a file-transfer bridge rather than a
real path, `set-home` won't help. The skill keeps the home local and writes your main
back to your folder whenever it changes, then leaves a note there so the next session
finds it.

Either way, a later session that starts with an empty sandbox will not re-interview you.
`main_exists: false` sends the skill to `creator.py locate`, which searches your documents,
sync folders, and the paths agent sandboxes stage connected folders into, and adopts what
it finds. Onboarding only runs after that search comes back empty *and* you confirm you
have never built one.

## Layout

```
SKILL.md                          entry point: routing and the tailoring loop
references/
  onboarding.md                   first run: import a resume, or interview
  main-resume.md                schema + additive update rules
  tailoring.md                    how to write the tailored JSON
  review.md                       the checklist before anything is delivered
scripts/
  render.py                       tailored JSON -> one-page .docx + PDF (+ PNG, metrics)
  docx_out.py                     the editable copy, from the same solved geometry
  prose.py                        house-style lint: no em dashes, no filler
  creator.py                          paths, locate, adopt, note, validate, backup, doctor (stdlib only)
  setup.sh                        dependency install without uv
assets/
  main_resume.example.json      complete valid main (fictional person)
  tailored_resume.example.json    complete valid tailored input
  fonts/                          Carlito (SIL OFL 1.1), embedded in every PDF
```

## Credits

Bundles the [Carlito](https://github.com/googlefonts/carlito) typeface, licensed under
the SIL Open Font License 1.1 (`assets/fonts/OFL.txt`). Rendering uses
[reportlab](https://www.reportlab.com/) and [pypdfium2](https://github.com/pypdfium2-team/pypdfium2).
