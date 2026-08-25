<!-- Auto-generated from CLAUDE.md by scripts/claude-to-agents.mjs on 2026-08-25. -->
<!-- Hook-triggered sections removed (no Codex equivalent) -- see below if any were stripped. Review before relying on it. -->
# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repo purpose

Public GitHub Pages portfolio hosting monthly work retrospectives as standalone HTML files. Served at `jiawen-shen.github.io/worklog/`. Content sourced from commit history of two accounts (`JiaWen-Shen` personal + `karen-shen_tmemu` work) plus Claude Code session token/cost accounting.

**No build system, no framework, no JS deps.** Pure static HTML with inline `<style>` and one small inline `<script>` for tab switching. Deploy = `git push` to `main` → GitHub Pages.

## File layout contract

- `index.html` — month index. Aggregated totals (months / cumulative commits / tokens / USD cost) + linked list of monthly cards.
- `YYYY-MM.html` — one file per month. Self-contained: own `<style>`, own tab script, own footer. Do NOT extract shared CSS or JS across months — each month is an archived snapshot and must render standalone.
- `README.md`, `.gitignore` — repo-level.

`.claude_review_state.json` is gitignored (local review tool state, not repo content).

## Monthly HTML structure (`YYYY-MM.html`)

Every month follows the same 5-block skeleton — mirror an existing month (2026-06 is current template) rather than reinvent:

1. `<header>` — title, subtitle (project count · commits · token/cost line), `nav.month-nav` linking to `index.html` + prev/next months.
2. `section.highlights` — 3-6 bullet `<ol>` of the month's most substantial threads. Written narratively, not commit-log style.
3. `section.usage-chart` — SVG line chart of daily Claude Code usage % (cumulative). Hand-authored `<polyline points="…">` + one `<circle>` per data point. Solid dot = measured day; light dot = carry-forward (skip/TBD). Update `references/palette` inline (`--accent-work: #2563eb`, etc.) not from external file.
4. `.tabs` + `.tab-btn` for **Work** / **Personal** / **Archive**. Work tab default active. Archive uses `h4.archive-divider` (dashed top border) to split "已封存" projects from active projects inside the SAME tab they belong to (see 9a153b4 refactor).
5. Per-project `<article>` cards: `<h3>` project name + `<span class="repo">org/repo</span>` + `<span class="stat">N commits · Xk tok · $Y</span>`, then `<p>` one-line desc, then `<ul>` of concrete outputs.

## Adding a new month

1. Copy latest month file → `YYYY-MM.html`. Update `<title>`, `<h1>`, subtitle, `nav.month-nav` (add prev-month link, remove old current class).
2. Fill highlights, per-project cards, usage chart SVG (recompute polyline points against `y = 230 - (pct * 2.1)` scale from 2026-06's chart).
3. Update `index.html`:
   - `.totals` cells: bump `已整理月份`, add commits, tokens, USD.
   - Prepend new `<li>` at top of `ul.months` with the same meta string format.
   - Update the `Generated YYYY-MM-DD` footer.
4. If token/cost not available for a month, mirror 2026-06 pattern: subtitle says `token/成本本月未計`, totals get `<sup>*</sup>` footnote, month `<li>` shows `token 未計`.

## Public sanitization rule

This repo is **PUBLIC**. Before every commit that adds/updates a month:

- Company-internal repos → mask as `(company-internal，repo 名不公開)` or `(內部活動網站，原名不公開)`. Never leak real internal repo names, project codenames, client names, or Confluence/Jira IDs.
- Client project names (e.g. Qoome customer names) → mask.
- Personal repos on `JiaWen-Shen` / `karen-shen_tmemu` → fine to name directly.
- Concrete internal metrics (headcount, revenue, deal size) → drop or bucket.

Reference commit for sanitize pass pattern: `9c6c8da` ("sanitize for public + backfill 2026-05 thru 5/31").

Before every push, grep the changed HTML for leaks and redact:
- Must redact: `trendmicro` company email, `trendlife-general/*` paths (→ `team/<generic-name>`), product codenames (`TrendLife`/`Kaleidoscope`/`Constellation`/`AI Butler`/`Bloom`/`hie-rei` → generic description), coworker names (real or persona → `designer A`/`teammate`), internal product detail.
- OK to keep: personal repo/project names (`JiaWen-Shen/*`, `karen-shen_tmemu/*` EMU, `fortune-stick-web`, `Holylot`, `line-obsidian-bot`), personal email, work-volume numbers (commits/tokens/USD), skill names.
- Check: `grep -E "(trendmicro|trendlife-general|TrendLife|Kaleidoscope|Constellation|AI Butler|Bloom|hie-rei)" *.html` before commit.

## Data sources (out-of-repo)

Content is compiled from — Claude cannot re-derive these; ask if missing:
- `git log --no-merges --author=…` across both GitHub accounts' repos under `~/Jottacloud/vibe/`
- Claude Code session token/cost from `/usage` + session logs at `~/.claude/projects/*/…`
- Karen's daily-summaries at `~/dotclaude/vibe-house-keeping/daily-summaries/YYYY-MM-DD.md`

## Editing conventions specific to this repo

- Keep each month file self-contained — don't factor CSS/JS out into shared files. Archived months must render years from now unchanged.
- Never delete or amend a shipped month's structure retroactively; corrections go in a new commit with real diff. The `9a153b4` refactor is the one licensed exception (archive tab restructure across all months).
- Anchor links inside a month use bare `#token-note` etc. — cross-month anchors are `2026-05.html#…`. `../index.html` is wrong (see `83b7507` fix); use `index.html`.
