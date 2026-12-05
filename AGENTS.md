# Agent Instructions

**Status:** Authoritative
**Last Updated:** 2026-09-13
**Project:** Personal website and technical blog (Astro 7 + Svelte 5 + hand-written CSS / Remarque design tokens)

This file is the canonical guidance for AI coding agents working in this repo (Claude Code, Codex, Cursor, Aider, etc.). Harness-specific entry points (e.g. `CLAUDE.md`) import this file — edit here, not there.

Additional rules: `@.rules/nexus-agents.md`

---

## Quick Start

```bash
cd astro-site
pnpm install
pnpm dev             # Dev server at localhost:4321
pnpm build           # Production build → dist/
pnpm preview         # Preview production build
pnpm check           # Astro type checking
```

**Enable the pre-commit hook** (Layer 2) once per clone — it is versioned in
`.githooks/`, which git does not wire up automatically:

```bash
git config core.hooksPath .githooks
```

**What CI actually blocks on.** `pnpm dev/build/preview/check` are the daily
commands; these are the ones that fail a PR:

```bash
cd astro-site
pnpm run audit      # 5 design audits — NOTE the `run`; bare `pnpm audit` is
                    # pnpm's built-in CVE scanner and shadows this script
pnpm check          # astro check (tsc)
pnpm lint           # eslint
pnpm test:unit      # node:test, floor of 77
npx playwright test tests/e2e/   # smoke + a11y + theme-deck + sidenotes
cd .. && uv run --with ruff ruff check scripts/   # ratchet at zero
uv run python scripts/link-validation/internal-link-check.py   # needs dist/
```

**Margin notes (opt-in).** Add `marginNotes: true` to a post's frontmatter (last
line before the closing `---`) to render inline links as margin notes
(`astro-site/src/lib/rehype-source-marginalia.mjs`). A post with a `## Sources`
list gets one note per body link matching a Sources entry. A post with no
Sources list falls back to `astro-site/src/data/citations.json` (title,
publisher, year of each external link; never fetched at build). Fill it from
`astro-site` with `pnpm citations:collect -- <slug>`, verify every entry against
the page by hand, then `pnpm citations:check -- <slug>` (no network; add
`--strict` to fail on missing or unused entries). Own-domain links and GitHub
file, commit, tree and compare links get no note. New posts are expected to
carry `marginNotes: true` and either a Sources list or full citation coverage;
`blog-factcheck` / `blog-pre-publish` check this. Inline-citing posts (no
Sources list, no footnotes) also get a generated "Sources" list at the end,
on the page and in the RSS/JSON feeds, built from `citations.json`
(`astro-site/src/lib/generatedSources.mjs`), so `citations:check` coverage also
governs the bibliography; it lists every cited source, including those whose
note was dropped as an echo. Posts with GFM footnotes are
excluded (shared counter). Review what a post would get with
`node astro-site/scripts/margin-notes-review.mjs`. A PR that touches the plugin,
schema or config, or a flagged post, also runs `scripts/ci/rendered-text-gate.py`
in the a11y workflow: it builds the base branch and fails if the text outside
the notes changed.

For a post with a Sources list, `pnpm citations:verify-sources -- <slug>` (from
`astro-site`; network; never in the build) checks each entry against the page it
links and flags dead links, title, author and year mismatches. Flags are leads:
read the page before editing an entry.

**Prerequisites:** Node.js 22+, pnpm, Git. Python 3.11+ and [UV](https://docs.astral.sh/uv/) for link validation scripts only. The repo is pnpm-only (`astro-site/pnpm-lock.yaml`); CI and the pre-commit hook both run `pnpm`.

---

## Project Structure

```
├── src/                       # Content collections (loaded by astro-site)
│   └── posts/                 # Blog posts (Markdown) — astro-site/src/content.config.ts globs ../src/posts
├── astro-site/                # Website source (Astro 7 + Svelte 5)
│   ├── src/
│   │   ├── components/        # Svelte & Astro components
│   │   ├── content.config.ts  # Content collection schemas (points at ../src/posts)
│   │   ├── layouts/           # Page layouts (BaseLayout.astro)
│   │   ├── pages/             # Route pages
│   │   └── styles/            # Global CSS (hand-written; Remarque design tokens)
│   ├── public/                # Static assets
│   ├── astro.config.mjs       # Astro configuration
│   └── package.json           # Node.js dependencies (pnpm)
├── gists/                     # Mirror of the published example gists
│   └── gist-mapping.json      # file -> gist URL; the gists are canonical
├── scripts/                   # Python tooling (see "Python Scripts" below)
│   ├── lib/                   # Shared: logging_config, link_gatekeepers
│   ├── link-validation/       # Citation and link health checking (7 scripts)
│   ├── compliance/            # NDA + citation-coverage check (advisory)
│   ├── blog-audit/            # Author-time audit helpers
│   ├── corpus-audit/          # One-shot corpus analyses
│   ├── theme-deck/            # Theme-deck token generator
│   ├── zine-art/              # Doodle masking
│   └── gist-drift-check.py    # gists/ vs published gists
├── tests/unit/                # node:test suites (run by audits.yml)
├── docs/                      # Operational docs + historical research
├── .github/workflows/         # CI/CD (7 workflows)
└── nexus-agents.yaml          # AI agent orchestration config
```

---

## Core Principles

### NDA Compliance

**Golden rules:**
- NEVER discuss current or recent work incidents (2-3 year minimum buffer)
- ALWAYS use homelab attribution for technical examples
- NEVER reference specific government systems or agencies
- ALWAYS time-buffer work references ("years ago I worked on...")

Public About/Now biography follows these same attribution restrictions; there is
no employer-specific biography exception. A displayed page-edit date records an
edit, not independent verification of every author-supplied activity statement.

**Safe patterns:**
```markdown
"In my homelab, I discovered X vulnerability in Y."
"Years ago, I worked on systems that faced Z challenge."
"Research shows this attack pattern is common."
```

**Unsafe patterns:**
```markdown
"Last month at work..."
"My current employer uses..."
"We recently discovered..."
```

### Writing Style

**"Polite Linus Torvalds, with a pulse" — precise and direct, but genuinely funny.**

The old rule was right about precision and wrong to strip out the personality. Keep every precise thing; add the wit that makes a post worth reading twice.

**Keep (non-negotiable):**
- Technical precision without explanation bloat
- Active voice; vary sentence length (mostly short, the occasional long one for rhythm)
- Zero corporate hedging ("arguably", "potentially"), zero academic formality ("furthermore", "moreover"), zero filler ("in order to" -> "to")
- Results-oriented: show the thing, then say what you learned

**Add (the pulse):**
- **Dry wit through observation, not jokes bolted on.** The funny comes from noticing something true and stating it deadpan. If a line would survive being cut and the sentence is worse without it, keep it. If it's a joke for its own sake, cut it.
- **Understatement over enthusiasm.** "The browser had opinions about this" beats "it was SO frustrating!!"
- **Apt, unexpected analogies.** A moody API is a temperamental analog synth. Use sparingly; one good image beats five.
- **Self-aware first person.** The story of building the thing, including the parts that went sideways, told without self-flagellation. Warm about your own projects, not a roast.
- **Register: dry British humor with an American bent** — sardonic when something earns it, never mean; a bit absurdist in small, earned doses.

**Lead with what the thing IS.** For project posts especially: introduce it, make the reader want it, tell the story of building it, *then* get into the sharp technical or security details. Don't open a "here's a fun thing I built" post like a threat-model doc.

- **Start with a consequence the reader can picture.** Show a choice, the mechanism that makes it matter, and who feels the effect. When the essay widens in scope, return to that concrete stake so the reader can see what changed.
- **Give first person a job.** Use it for motives, judgments, and experiences the author can stand behind. Put the author’s reason for making the thing where it shapes the story. Describe what the thing does directly when another “I wanted” would only repeat the design.
- **Let specific detail do the work.** Name the resource, limit, or decision that makes a trade-off real. Use a short sentence where a point needs room to land. Give cause and effect a longer sentence when they belong together. Cut the sentence that explains a consequence the reader has just seen.
- **Follow convenience into dependence.** When people come to rely on a system, show what they gain and what they would have to give up to refuse it. Name who can change the terms, who benefits, and who bears the cost. Ground those choices in an ordinary detail, such as who has to finish the job after someone pulls the kill switch.

Use the [blog research workflow](docs/blog-research.md) for evidence, review, and scoped line edits.

**Still prohibited:** exclamation-mark enthusiasm, memes/references that will date, quirk that obscures the technical point, TED-talk uplift, three-item parallelism as a crutch, "it's not X, it's Y" as a reflex.

**Em-dashes:** allowed for a genuine parenthetical aside, banned for manufactured drama. If the dash is doing comic timing or clarifying an aside, fine. If it's there to sound profound, cut it.

**Quality test:** If it reads like a sharp engineer being honest and a little funny about their own work -> correct. If it reads like a TED talk, a marketing page, or a robot performing whimsy -> wrong.

### Technical Authority & Security Expertise

**Author background:** Senior security engineer with system/network administration foundation.

**Technical depth required:**
- System-level: network protocols, OS internals, infrastructure security, virtualization, hardware
- Security: vulnerability assessment, incident response, forensics, architecture, compliance (NIST, CIS, DISA STIGs), threat modeling

**Credibility markers (NDA-compliant):**
- "Years of system administration taught me..." (vague timeframe)
- "After managing enterprise networks..." (no employer details)
- "In production environments, I've seen..." (no work specifics)
- "Homelab testing confirmed industry patterns..." (safe attribution)

**Security best practices in examples:**
- Least privilege (not root unless necessary)
- Defense in depth (multiple security layers)
- Fail-secure defaults (deny-by-default)
- Input validation and sanitization
- Secure credential management (never hardcoded secrets)

### Code Block Quality

**Decision framework:**
- **KEEP inline (<15 lines):** Teaches core concept, context-critical, complete and runnable
- **EXTRACT to gist (>20 lines):** Complete implementations, reference material, reusable
- **DELETE (any length):** Truncated pseudocode, redundant with official docs, better as prose/diagram

### File Organization

**NEVER save working files to the root folder.**

| Directory | Purpose |
|-----------|---------|
| `astro-site/src/` | Website source code |
| `scripts/<family>/` | Python tooling — see the Python Scripts section |
| `tests/` | Test files |
| `docs/` | Documentation |

### Content Standards

- Blog posts require frontmatter: title, date, description, tags
- Tags: reuse an existing tag (`/tags/` lists them); the kicker shows a post's
  least-used tag. Retired tags live in `astro-site/src/lib/tag-taxonomy.mjs`
  and fail the build if used; retiring one there also emits its redirect.
- Citations required for technical claims (target 90%+ coverage; the
  advisory check in `scripts/compliance/content_check.py` warns below the
  same 90% — it used to say 70%, which contradicted this line. Actual
  coverage is 95.7%, counting only external, non-badge links.)
- Social images are generated per post at build time (`/og/<slug>.png`) — no hero-image frontmatter
- **Visuals:** follow `docs/content-visuals.md` — `.flow` for processes, `.arch` for layers/zones, Markdown tables for matrices, split dense diagrams; Mermaid is legacy for genuine node graphs. Zine doodles must carry the idea visually (a specific metaphor), never a stamped label. All authored visuals use `var(--color-*)` tokens (never hardcoded colors), stay ≥0.8125rem, and reflow on mobile. Agents generating site UI or CSS read `docs/design/remarque/DESIGN.md` first (tokens, components, do/don't).
- SEO: canonical URLs, Open Graph, Twitter Cards, structured data

---

## Blog research and proposals

Use [docs/blog-research.md](docs/blog-research.md) to discover papers and practical
topics, verify sources, check prior work, propose issues, and develop evidenced
posts. It owns the author-time research workflow and Nexus review/fallback rules;
this file remains authoritative for voice, attribution and QA policy. Use the
[blog proposal template](.github/ISSUE_TEMPLATE/blog-proposal.md) for new ideas.

## Content QA pipeline

Four layers, each owning a distinct concern. When adding a new check,
pick the layer that matches the latency, cost, and feedback profile.
The canonical Layer-1 skills live in `.agents/skills/blog-*/SKILL.md`, versioned
with this repository in the open Agent Skills format. Read the relevant skill
from that directory when requested or when its review concern applies. A native
skill dispatcher is optional: a harness can read the same file and perform its
procedure with available capabilities. See [docs/skills.md](docs/skills.md) for
discovery, invocation and migration from the former author-local copies.
Use repository skills for this project even if an older personal skill has the
same name. Do not copy their procedures into harness entry points or link to
machine-specific home directories. Credentials and personal settings stay local.
These are interactive author-time reviews; CI tests their mechanical helpers,
not the factual or editorial quality of every post.

`blog-pre-publish` records all seven stages as `completed`, `manual`,
`not-applicable` (with a reason), `missing`, or `failed`, separately from findings.
Missing or failed required coverage must produce HOLD, never an unqualified READY.
Only the artifact stage can be marked not applicable when no artifacts exist;
the other stages must at least inspect the post and record their inventory.

```
┌─ 1. Pre-publish (interactive, portable skill procedures) ─────────┐
│   blog-pre-publish runs:                                          │
│     blog-overlap        → topic overlap with prior posts          │
│     blog-factcheck      → semantic verification of cited claims   │
│     blog-llm-tells      → voice/prose LLM-tell scrub              │
│     blog-nda-check      → contextual NDA-compliance               │
│     blog-argument-shape → thesis + evidence + falsifiability      │
│     blog-visuals        → zine doodle, diagram a11y, tokens       │
│     blog-artifact-check → gist provenance, keys vs upstream       │
│                                                                   │
│   blog-deep-review (separate, deliberate, expensive):             │
│     4 parallel adversarial reviewers — reason-to-exist,           │
│     fact-check vs primary source, prose/structure, prior-art +    │
│     fairness + ethics. For load-bearing posts and the back        │
│     catalogue. The gate passes posts that are wrong; this is      │
│     what finds them.                                              │
└───────────────────────────────────────────────────────────────────┘
                            │ author commits
                            ▼
┌─ 2. Pre-commit (synchronous, blocking) ───────────────────────────┐
│   .git/hooks/pre-commit                                           │
│     pnpm run build (only when astro-site/ or src/ files changed)  │
└───────────────────────────────────────────────────────────────────┘
                            │ author pushes
                            ▼
┌─ 3. On push / PR (every commit, blocking) ────────────────────────┐
│   deploy.yml             → build + deploy to GitHub Pages         │
│   audits.yml             → Remarque design audits                 │
│                            (contrast, typography, color tokens,   │
│                            APCA-advisory)                         │
│   a11y.yml               → axe-playwright accessibility           │
│   compliance-monitor.yml → Lighthouse, HTML validation,           │
│                            citation coverage %, NDA pattern grep, │
│                            Trivy + Gitleaks + pip-audit           │
│   tests.yml              → pytest for scripts/link-validation     │
│                            + ruff. Job-level gated on scripts/**  │
└───────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─ 4. Scheduled (cron) ─────────────────────────────────────────────┐
│   link-monitor.yml       → daily 03:00 UTC + on PR to             │
│                            src/posts/**: external link health,    │
│                            via scripts/link-validation/ pipeline. │
│                            Detection + reporting only: the repair │
│                            job was removed in #495.               │
│   citation-validation.yml → weekly Mon 09:00 UTC: deeper          │
│                            citation link audit; opens tracking    │
│                            issue on broken citations.             │
└───────────────────────────────────────────────────────────────────┘
```

### Concern-to-layer ownership table

| Concern | Owner | Why |
|---------|-------|-----|
| Voice / LLM tells | Layer 1 (`blog-llm-tells`) | Author-time judgment call, not blocking |
| Citation accuracy (semantic) | Layer 1 (`blog-factcheck`) | Requires LLM to compare claim vs source page |
| Citation link health (HTTP) | Layer 4 (`link-monitor.yml`) | Cheap, automated, scales |
| Topic overlap with prior posts | Layer 1 (`blog-overlap`) | Author decides refinement vs new arg |
| Thesis / evidence / falsifiability | Layer 1 (`blog-argument-shape`) | Author-time editorial judgment |
| Visual coverage, diagram a11y, design tokens | Layer 1 (`blog-visuals`) | The prose audits all pass on a wall of text |
| Linked artifacts: gist provenance, config keys, CLI flags | Layer 1 (`blog-artifact-check`) | Machine-generated config is *plausible* and parses clean, so no CI check can see an ignored key. Needs the tool's upstream schema fetched and compared key by key |
| Unanswered objections, uncited prior art, self-flattering arithmetic, claims that outlived their evidence | Layer 1 (`blog-deep-review`) | Needs adversarial judgment and a web search; too expensive per-commit. **Reviewers are confidently wrong — recompute every challenged number from raw inputs before accepting a correction.** |
| Build correctness | Layer 2 (pre-commit) | Fast, blocks bad commits |
| Astro design tokens | Layer 3 (`audits.yml`) | Per-commit, blocks broken design |
| Accessibility | Layer 3 (`a11y.yml`) | Per-commit, axe-playwright |
| Lighthouse / HTML validation | Layer 3 (`compliance-monitor.yml`) | Per-commit, advisory |
| NDA enforcement (mechanical) | Layer 3 (`compliance-monitor.yml`) | Per-commit grep, 13 phrases — ADVISORY by design: 7 of the 13 (e.g. "in production", "sensitive", "government") appear in legitimate prose across 20-30 existing posts, so blocking would red every build. The contextual Layer-1 `blog-nda-check` is the real gate. |
| NDA enforcement (contextual) | Layer 1 (`blog-nda-check`) | Author-time LLM judgment: tense, scale revelations, implicit current-engagement, gov-agency context — beyond what grep can catch |
| Citation coverage % | Layer 3 (`compliance-monitor.yml`) | Per-commit metric, advisory |
| Security scans (Trivy, Gitleaks, pip-audit) | Layer 3 (`compliance-monitor.yml`) | Per-commit |

### Deploy does not wait for the gates — deliberately

`deploy.yml` has no `needs:` on the audit workflows. Measured on one push to
main: the site went live 18s before the a11y suite finished and 3m44s before
token-drift started. **This is a decision, not an oversight** (issue #501,
settled by consensus vote 6-0). Do not re-file it.

Why it is acceptable: branch protection requires `remarque`, `axe`,
`check-lint` and `pytest` with `strict: true`, so a PR cannot merge until
those pass on an up-to-date branch. Pushes to main therefore only ever carry
code those checks already approved — the re-runs on main are confirmation,
not gating. The scenario #501 described (a broken commit ships) is closed.

Three residual risks remain, named here so they are not rediscovered:

1. **Semantic conflict between two independently-green PRs** merged close
   together. No PR-time check could have caught it, and no ordering change on
   main would either.
2. **`compliance-check` and `token-drift` are not required**, so they can
   only ever report after the fact. That is by design: the NDA grep is
   advisory because several of its patterns appear in legitimate prose, and
   making the job required would red every content PR.
3. **`enforce_admins` is `false`**, so a direct push to main bypasses all of
   the above. Deliberate.

Why not fix it: GitHub Actions cannot express a cross-workflow `needs:`. Every
implementation is `workflow_run` chaining, a polling job, or merging the
workflows into one — each slower, each harder to read, all to close an
18-second window on a static site with no runtime backend, where the worst
outcome is a visual or content defect and rollback is a revert plus an ~80s
redeploy.

Two alternatives were considered and rejected as worse than the problem:
making the two advisory checks required (reds every content PR), and
auto-revert-on-red (wires destructive git automation to advisory signals, on
a repo with a documented transient font-CDN build flake — it would eventually
revert good content because a CDN hiccuped).

### Anti-patterns to avoid

- **Don't add a check in Layer 1 that already exists in Layer 3.** Voice
  scrub is a Layer-1 concern (author judgment); NDA pattern enforcement
  is a Layer-3 concern (mechanical, advisory).
- **Don't add a check in Layer 3 that's already in Layer 4.** External
  link checking belongs in Layer 4; running it on every push wastes CI.
- **Don't add a check in Layer 1 that requires CI access.** Skills are
  interactive and depend on the author running them. Anything that must
  run on every commit belongs in Layer 2 or 3.

### Workflow detail

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `deploy.yml` | push/dispatch/daily 10:17 UTC | Build and deploy to GitHub Pages, including eligible scheduled posts |
| `audits.yml` (Remarque) | push/PR | Design tokens, contrast, typography floor |
| `a11y.yml` (axe-playwright) | push/PR | Accessibility test suite |
| `compliance-monitor.yml` | push/PR/daily | Lighthouse, HTML validation, citation coverage, NDA pattern grep, Trivy/Gitleaks/pip-audit |
| `link-monitor.yml` | daily/dispatch + PR on `src/posts/**` | External link health via Python pipeline. Detection and reporting only — the auto-repair job was removed in #495 after running for months without ever opening a PR, while carrying three reproduced markdown-corruption modes. |
| `citation-validation.yml` | weekly/dispatch | Deeper weekly citation audit; opens tracking issue |
| `tests.yml` | push/PR to main, dispatch | pytest + `ruff check scripts/`. Job-level path gating (not `on: paths:`), so the required `pytest` check always reports instead of wedging a PR as "expected". |

---

## Python Scripts

Tooling families under `scripts/`, sharing helpers from `scripts/lib/`
(`logging_config.py`, `link_gatekeepers.py`):

| directory | what it is | runs in CI? |
|-----------|------------|-------------|
| `link-validation/` | 7 scripts + pytest suite — the link/citation pipeline | yes (`link-monitor.yml`, `citation-validation.yml`, `tests.yml`) |
| `compliance/` | `content_check.py` — NDA patterns + citation coverage | yes (`compliance-monitor.yml`, advisory) |
| `blog-audit/` | `batch.py`, `pages.py` — author-time audit helpers; `bold_density.py` (bold per 400 words, worst first) and `plaintext_gate.py` (fails if a markup-only post edit changed any words) for #698 | regression tests only (`tests.yml`) |
| `skills/` | stdlib review-coverage report validator; checks evidence bookkeeping, not claim truth | regression tests only (`tests.yml`) |
| `corpus-audit/` | `grim_check.py`, `provenance.py` — one-shot analyses; hardcode `/tmp/grim/` paths | no |
| `theme-deck/` | `generate.py` — regenerates `theme-deck.css`/`.json`; needs an external themes repo | no |
| `zine-art/` | `ink-mask.py` — doodle masking; needs Pillow | no |
| `ci/` | stdlib workflow input selector and real-git-history regression tests | yes (`tests.yml`) |
| `security-labs/` | disposable PostgreSQL, memory-recovery, retention and page-cache experiments; only offline regression tests run in CI | offline tests only (`tests.yml`) |
| `gist-drift-check.py` | compares `gists/` against the published gists | no (run before touching `gists/`) |

Runtime dependencies are declared in `pyproject.toml` (aiohttp, certifi,
tqdm, and pinned PyYAML for blog-audit frontmatter); `ruff` and `pytest` are the
dev extras. Install with `uv sync`; run the batch audit with
`uv run python scripts/blog-audit/batch.py`.
Two tools need packages that are NOT declared, because they never run in CI —
invoke them with `uv run --with playwright` (`link-validator.py`'s browser
escalation) and `uv run --with pillow` (`ink-mask.py`).

`ruff check scripts/` runs in `tests.yml` and is a ratchet at zero.

---

## Key Configuration

- **Astro:** `astro-site/astro.config.mjs` (integrations, prefetch, syntax highlighting)
- **TypeScript:** `astro-site/tsconfig.json` (strict mode, path aliases)
- **Styling:** Hand-written CSS with Remarque design tokens in `astro-site/src/styles/` (no Tailwind)
- **Content schemas:** `astro-site/src/content.config.ts` (Zod validation)

---

## Standards

- **Standards repo:** https://github.com/williamzujkowski/standards
- **Compliance:** NDA 100%, political neutrality 100%, personal focus 100%
- **Pre-commit:** Build validation on Astro file changes
- **CI:** GitHub Actions enforce standards on all pushes and PRs
