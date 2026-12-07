---
name: spec-to-issue
description: Create a GitHub issue from a spec file so the issue contains the complete spec verbatim plus its associated images for further development. Use when the user invokes spec-to-issue, asks to file, publish, raise, or open a GitHub issue from a spec, or wants a spec tracked as work.
compatibility: Works with repository-aware coding agents that have shell access to the GitHub CLI (gh) in a repository with a GitHub remote.
metadata:
  version: "1.0.0"
---

# Spec to Issue

Turn one spec Markdown file into one GitHub issue whose body carries the **complete spec verbatim** plus its **associated images**, so a downstream agent or developer can implement directly from the issue without opening the repo. This skill is publishing-only: do not implement the spec, modify application code, or rewrite the spec. The only intended writes are a temporary body file and the remote GitHub issue itself.

Core guarantee: never summarize, truncate, paraphrase, or "clean up" the spec when building the issue. The issue body is a faithful copy with only image URLs rewritten (see §3) and a short provenance header/footer added.

## Inputs

The spec to publish, taken from (in order):

1. The Markdown file path passed as an argument (e.g. `docs/plans/specs/04-city-inventory.md`).
2. The spec most recently created or discussed in this conversation.

If neither identifies a file, ask the user for the path with the question tool. Read the spec file in full before doing anything else. If it cannot be read, stop and say so.

Expected input is a `refine-spec` output under `docs/plans/specs/`, but any Markdown spec (`docs/specs/`, `docs/plans/`, draft) is accepted.

## Workflow

### 1. Validate preconditions

1. Confirm `gh` is installed and authenticated:
   - `gh auth status`
   - If it fails, stop and tell the user to install `gh` and run `gh auth login`. Do not proceed.
2. Confirm the current directory is inside a repo with a GitHub remote:
   - `gh repo view --json owner,name,url`
   - Record `OWNER`, `REPO`, and the repo URL. If there is no GitHub remote, stop: local image links cannot be made renderable and issue creation has no target. Tell the user the fix (add a GitHub remote) and stop.
3. Record the source-of-truth position:
   - `git rev-parse --show-toplevel`, `git branch --show-current`, `git rev-parse HEAD`
   - `git status --porcelain -- <spec-path> <image-paths>` (after §2).
4. Check for an existing duplicate before creating anything:
   - `gh issue list --search "in:title <candidate-title>" --state open --limit 10`
   - If an open issue with the same spec title or same spec path already exists, show its URL/number and ask whether to create a new issue anyway, comment on the existing one, or abort. Never silently create duplicates.

### 2. Read the spec and collect associated images

1. Read the spec file end to end. Derive the candidate issue title from the first `# <title>` heading; fall back to the humanized filename slug (`04-city-inventory` → `City inventory`) if there is no H1.
2. Extract every embedded image reference:
   - Markdown: `![alt](path "optional title")` — including reference-style definitions.
   - HTML: `<img src="...">`.
   - Record each as written (exact string), its line number, and whether it is remote (`http(s)://`, `data:`) or local.
3. Scan for associated-but-unreferenced images. Check, relative to the spec file's directory:
   - A sibling directory sharing the spec basename (e.g. `docs/plans/specs/04-city-inventory/`).
   - Sibling `assets/`, `images/`, `attachments/` directories.
   - Image extensions: `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.svg`, `.bmp`.
   - Any co-located image not already referenced counts as associated. Note each path; they will be appended under an `## Attached context images` section in §4 rather than silently dropped.
4. For every local path, resolve it relative to the spec file's directory, then to a repo-root-relative path, and verify the file exists on disk:
   - Remote URLs (`https://…`) and `data:` URIs: keep as-is, no verification beyond noting them.
   - Missing local file: stop and report the exact reference and resolved path. Ask the user to fix the path, supply the image, or approve dropping that reference. Never invent image content or guess a different file.
5. Check size early: get the spec file's character/byte count. GitHub issue bodies are limited to 65536 characters. If spec + header/footer exceeds ~60000 characters, warn the user now and agree on a fallback before creating anything (e.g. body carries the full spec up to the limit plus a linked gist/file, or the spec is attached as a gist and the issue links it). Default is to keep the full verbatim body; only deviate on explicit user approval.

### 3. Make local images renderable on GitHub

Local relative paths (e.g. `./assets/login.png`) render in the repo but break in an issue. Rewrite them to absolute `raw.githubusercontent.com` URLs pointing at pushed content.

1. If any local image exists, require it (and the spec file) to be committed and pushed first:
   - If `git status --porcelain` shows the spec or any image as modified/untracked, stop and ask the user to commit and push, or ask for explicit approval for the agent to do so. Never auto-commit product work to satisfy this skill.
   - After push, resolve `REF`: prefer the current branch name (readable, tracks updates) or the full commit SHA from §1 (immutable). Tell the user which was used. If the branch is not pushed to `origin`, the raw URLs will 404 — fix the push before continuing.
2. Rewrite each local image to:
   - `https://raw.githubusercontent.com/<OWNER>/<REPO>/<REF>/<repo-relative-path>`
   - Use forward slashes; URL-encode spaces and special characters (`%20`, etc.).
   - Keep the original alt text and title: `![alt](NEW-URL "title")`.
   - Keep remote URLs untouched.
3. Record a rewrite table (old → new) for the provenance footer and the report-back. If there are no local images, state `Images rewritten: none` and skip this step.
4. Do not copy, rename, or re-encode image files. Do not upload via external hosts. If the repo cannot be pushed (no network, no permission), offer the choice: abort, or create the issue with local paths knowing images will be broken (record this limitation in the issue footer and the report-back).

### 4. Build the issue body file verbatim

1. Create the body in a temp file (never inline on the command line — specs contain quotes, newlines, and markup that break `-F body=`). Use the OS temp dir (`%TEMP%` on Windows; `$TMPDIR` else `/tmp`):
   - PowerShell: `$body = Join-Path $env:TEMP "spec-issue-<slug>.md"`
   - Bash: `body="$(mktemp /tmp/spec-issue-XXXXXX.md)"`
2. Body structure, in order:
   ```markdown
   > Created from spec `docs/plans/specs/<NN>-<slug>.md` at commit `<SHA>` on branch `<branch>`.
   > This issue body is the complete spec for implementation. Do not treat the summary as a substitute.

   ---

   <ENTIRE SPEC VERBATIM, with only the §3 image-URL rewrites applied>

   ---

   ## Provenance
   - Spec path: `docs/plans/specs/<NN>-<slug>.md`
   - Commit: `<SHA>` / branch `<branch>`
   - Images: <N> embedded (<M> rewritten to raw URLs, <K> remote kept) + <J> attached context images
     - `<old-path>` → `<new-url>` (one line per rewrite; `None` if no rewrites)
   - Creation method: `spec-to-issue` skill via `gh issue create --body-file`
   ```
3. Rules for the verbatim block:
   - Copy every section, checkbox, code fence, and table exactly. No summarization or reordering.
   - The only allowed edits inside the block are the §3 URL rewrites. If no rewrite was needed, the block is byte-identical to the spec file.
   - Append unreferenced associated images from §2 under a trailing `## Attached context images` subsection inside the verbatim-adjacent area (after the spec copy, before `## Provenance`), one Markdown image per line with its raw URL. Never omit an associated image silently; if the user approved dropping one, note it in Provenance.
4. Verify the temp file: re-read it, confirm the spec copy is complete (spot-check first/last lines against the source file) and every local image string now resolves to a `raw.githubusercontent.com` URL or is accounted for in Provenance.

### 5. Confirm title and metadata, then create the issue

1. Confirm with the question tool before running `gh issue create` (one small batch):
   - Title (default: spec H1, no `#` prefix). Keep it short; GitHub titles truncate visually past ~70 chars.
   - Labels (default: none). Offer only labels that exist: get them via `gh label list --json name,description`. Never invent label names.
   - Any extra `--assignee`, `--milestone`, or `--project` only if the user asks; default to none.
   - If §1 found a possible duplicate, include the create-anyway / comment-instead / abort choice here.
2. Create the issue with the body file:
   ```bash
   gh issue create --title "<confirmed-title>" --body-file "<temp-body-file>" --label "<label1,label2>"
   ```
   Omit `--label` entirely when no label was confirmed. On Windows PowerShell use the same `gh` arguments (quoting per PowerShell rules).
3. Capture the returned issue URL/number. Do not claim creation without it. If `gh` errors (e.g. body too long, validation failed), report the exact error, keep the temp body file path, and ask how to proceed (gist fallback, split, or fix-and-retry). Do not retry with a truncated body unless the user approves.
4. Optional verification (read-only, cheap): `gh issue view <number> --json url,title,body --jq .url` and confirm the rendered body contains the spec tail and the image URLs.

### 6. Report back

Tell the user:

- The issue URL and number, and the title used.
- The source spec path + commit/branch it was taken from.
- Image handling: how many embedded, how many rewritten (old → new for each), how many remote-kept, how many attached context images, or `None` if the spec had no images.
- Labels/assignees applied, or `None`.
- The temp body-file path (kept for debugging) and that the spec file itself was not modified.
- Suggested next step: hand the issue URL to planning/implementation (e.g. `plan-spec` with the issue URL, or `implement-plan` once a plan exists).

Do not start implementation automatically. Wait for a separate, explicit instruction.

## Interaction rules

- Be concise in conversation; the issue body carries the detail.
- Use the question tool for the §5 confirmation and for any blocking decision (missing image, unpushed content, duplicate issue, oversize body). One small batch at a time with recommended defaults.
- Never implement the spec, never write a plan, and never edit the spec file to satisfy this skill — except fixing a broken image path and only on explicit user request.
- Never claim the issue was created, or that images render, without the `gh` returned URL and (when applicable) a `gh issue view` check.
- If `gh` is missing/unauthenticated or there is no GitHub remote, explain the limitation and stop. Provide the prepared body file path so the user can create the issue manually.
- Redact secrets: if the spec contains tokens, passwords, or PII pasted by mistake, warn before publishing and ask whether to redact. Do not publish secrets to GitHub without explicit approval.
