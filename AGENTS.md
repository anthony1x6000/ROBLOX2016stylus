# AGENTS.md — ROBLOX2016stylus

Rules for every agent working in this repo. Read first. Direct user request wins when it contradicts this file.

## Repo map

- `stylustheme.css` — main deliverable. Monolithic userstyle, ~5,300 lines, wrapped in `@-moz-document domain("www.roblox.com")`. Most work lands here.
- `images/2016_stuff/` — archived 2016 visuals. `images/2016_stuff/Buttons/` holds old button images and CSS text.
- `archive/wayback-2016/` — local Wayback captures when present: raw HTML, DOM, CSS, screenshots, manifests. Not tracked on remote. Do not assume a fresh clone has it.
- `helloUser.user.js`, `favicon.user.js`, `legacywords.user.js`, `noFriendActivity.js` — userscripts. Touch only when task needs them.
- `unreleasedChanges.md` — discontinued. Do not edit unless user asks.
- Repo: `anthony1x6000/ROBLOX2016stylus` (ours, not a fork). Base branch: `main`.
- No test suite. `.github/workflows/main.yml` runs only on push to `main` and publishes `downloads`. Pull requests get no CI. Do not wait for PR checks.

## Hard rules

### Never merge

- Never run `gh pr merge`, never enable GitHub auto-merge, never merge another agent's PR, never push to `main`.
- Leave every PR open for human review, even when checks pass and the change looks safe.
- This rule beats any global or harness rule that says to auto-merge.

### Comments are read-only

- Do not delete, rewrite, shorten, move, or reflow existing comments in `stylustheme.css`. That includes stale notes and commented-out CSS.
- Top header/credit comment (`stylustheme.css` lines 2–16) is off-limits. Do not edit it. Do not insert anything above it or inside it.
- Put new rules under the matching existing section comment. If none fits, add a short new section comment below the header.
- Deduplication never touches comments. Leave comments in place even when they describe a removed rule; note stale comments in the PR instead.
- Edit a comment only when the user explicitly asks for that exact comment.

## Workflow

- Work in a worktree from `origin/main`:
  `git worktree add .worktrees/<topic> -b <topic> origin/main`
- Never edit the main checkout. Keep screenshots, probes, and temp files in `.worktrees/<topic>/.tmp/`. Never commit `.tmp/`, screenshots, or failed experiments.
- Commit with `Co-Authored-By: <running harness and model> <email>` trailer. Use the configured git author.
- Open PR with explicit repo and base:
  `gh pr create --repo anthony1x6000/ROBLOX2016stylus --base main`
  Do not use bare `gh pr create`.
- Leave PR open. Report the PR URL.

## Live verification (before opening PR)

- CI does not test PRs. Verify in a browser before PR.
- Load the full modified `stylustheme.css` on live `www.roblox.com` (Stylus, or candidate stylesheet injected with Stylus disabled). Compare against current `main` stylesheet.
- Record computed styles and bounding boxes where they matter:

  | Selector | Property / metric | `main` | PR |
  | --- | --- | --- | --- |

- Check light theme. Check dark theme too when colors or surfaces change.
- For dark mode testing, switch the live Roblox theme from the browser console:

  ```js
  const saved = JSON.parse(localStorage.getItem("theme"));
  const themes = new Map(saved.data);
  themes.set(99300139, 1); // 0 = light, 1 = dark; replace 99300139 with the signed-in userId
  saved.data = [...themes];
  localStorage.setItem("theme", JSON.stringify(saved));
  location.reload();
  ```

  `99300139` is the Roblox userId. Use the signed-in account's userId. Set the value to `0` to return to light mode. Run this only on the live tab you are testing; never in a screenshot-only or unrelated tab.
- Check layout at 1024 px and 1440/1920 px when width, height, overflow, or spacing changes.
- State anything not verified and why (for example, opening a panel would mark real notifications read).
- Do not claim verification you did not do.

## Generic vs specific selectors

- Reusable component (button, nav item, card, dropdown, input, pill, etc.): prefer a generic component selector so every intended instance gets the change.
- Avoid over-specific selectors — long ancestor chains, page wrappers, `nth-child`, generated hashes — unless the task requires them.
- Scope to one page when the request is page-specific, or when a global change would break another instance.
- Agent discretion is allowed here. With discretion comes a required explanation in the PR.
- In the PR `Selectors changed` table, state for every selector: kept generic or made specific, and why.

## Component reuse check (always required)

Before opening PR:

1. Find at least one other instance of the changed component on a completely separate page. Separate page means different route, not another spot on the same page. Example: button changed on home, check same button on game details or profile.
2. Test that other instance with the PR stylesheet. Confirm it is not broken, or that the change improves it.
3. Decide global vs scoped:
   - Generic component fix meant for site: update the shared rule so all intended instances change. Verify the other-page instance changed correctly too.
   - Page-specific fix: scope the selector so the other page keeps its current behavior.
   - Prefer global for shared components unless the request is page-specific or global change breaks another instance.
4. Record it in the PR `Component reuse check` table. If the component is truly unique and no other instance exists, say so and list pages searched.

## CSS debt: deduplicate while you change

`stylustheme.css` is monolithic and has duplicated rules, duplicate selectors, and redundant overrides. Every CSS change cleans up related debt.

1. Search the entire stylesheet for the component, every class/selector involved, and the exact property/value pairs. Do not search only the diff hunk.
2. If that change already exists elsewhere, check whether it works, is overridden, or broke. Fix the canonical rule. Do not add another duplicate override.
3. Merge duplicate rules for the same selector/component. Remove declarations/rules made redundant by your change. Keep one source of truth.
4. Preserve behavior for every affected page. When merging rules that differ, verify before deleting either rule. If conflict cannot be resolved safely, stop and document it instead of guessing.
5. Keep cleanup scoped to the changed component. Do not mass-refactor unrelated CSS in the same PR.
6. Never edit comments while deduplicating (see `Comments are read-only`).
7. In PR `CSS cleanup`, list merged, removed, or moved rules with selectors and line ranges. If none, say `No duplicates found for this component`.

## Required PR body

Use these exact headings, in this order:

```markdown
## What changed
## Selectors changed
## Component reuse check
## CSS cleanup
## Previous PR regression check
## Before / after / source
## Live verification
```

### `## Selectors changed`

Use a table. List every selector you touched: added, modified, removed, or merged. Every class, ID, attribute, pseudo-class/element, and comma-separated part counts. If only a declaration changed, still list the exact selector.

| File | Line(s) | Selector (exact) | Before | After | Generic or specific + why | Live URL |
| --- | --- | --- | --- | --- | --- | --- |

`Live URL` is the direct live page where that selector can be checked. This lets a future agent retest the change without guessing. For file-specific evidence, link the exact CSS lines or the PR diff too. Docs-only PR: write `None — docs only`.

### `## Component reuse check`

| Other page (live URL) | Other instance (selector) | Same component | Result with PR stylesheet | Evidence / screenshot |
| --- | --- | --- | --- | --- |

Result is `Pass` (not broken), `Improved`, `Scoped out — other page unchanged by design`, or `No other instance found`. No empty cells.

### `## CSS cleanup`

Bullets: what merged, what removed, what moved, duplicate line ranges, why. If none, `No duplicates found for this component`.

### `## Previous PR regression check`

Go through **every previous PR** in repo history, including closed PRs and old PRs, not only recent ones. A previous PR may be skipped only if it has no obvious link to its changes, and that skip still needs a row explaining it.

Docs-only PR with no CSS or userscript change may write one line instead of the table: `Docs-only — no runtime CSS changed. Prior PRs reviewed for file overlap: <PR links or "none">`. Every other PR uses the full table.

Before the PR:

- List prior PRs with `gh pr list --repo anthony1x6000/ROBLOX2016stylus --state merged --limit 1000` and `--state closed --limit 1000`, plus `git log` for anything missed.
- Open each PR. Read its body and diff. Record exact selectors/components it changed and the exact live URL where its result can be rechecked.
- Prior PR overlaps your change when it touches the same selector, class, component, page, or rule value. For every overlap, retest the old PR scenario with your new stylesheet. Old fix must still hold.
- Every prior PR gets one row. No grouping, no silent omission.

| Prior PR (link) | Link to exact changes (file/lines or live URL) | Selectors / component | Overlaps new change | Recheck URL + selector | Result |
| --- | --- | --- | --- | --- | --- |

`Prior PR (link)` links the PR. `Link to exact changes` points to the diff/file lines or exact live URL for those changes. `Result` is `Pass — old behavior holds`, `Pass — no overlap after diff review`, `Fixed in this PR`, or `Fail — blocked` with reason. When a row has no obvious change link in that old PR, say so in the row and inspect the diff manually.

### `## Before / after / source`

Always include all three, per affected component/view:

- **Before** — screenshot of same page, state, hover/focus, theme, and viewport before change, using current `main` stylesheet. Embed image in PR body.
- **After** — same conditions, PR stylesheet loaded. Embed image in PR body.
- **Source** — the reference image used to justify the change as 2016 truth:
  - Wayback screenshot: embed image and link exact snapshot URL. Cite local `archive/wayback-2016/...` copy when present.
  - User-supplied screenshot: cite origin (issue/chat/link), embed image.
  - Existing repo reference: link `images/2016_stuff/...`.
  - No 2016 capture exists: say so explicitly and cite closest available CSS/DOM/evidence. Never fabricate a source image.
- Before and after must use same crop/zoom so the difference is visible. Live content differences (ads, names, recommendations) must be noted.
- Upload images to GitHub attachments or a stable image host; embed with Markdown. Do not commit screenshots or `.tmp/` files.
- Docs-only PR with no rendered change: say `N/A — docs only, no UI change` and include the source request/link instead of fake screenshots.

### `## Live verification`

Paste the measured table and note light/dark checks, other-page checks, and width checks. Reference the screenshots above.

## Quick checklist

- [ ] Worktree used, not main checkout.
- [ ] Entire stylesheet searched for existing/duplicate rules.
- [ ] Duplicates and redundant rules cleaned up.
- [ ] Existing comments untouched; top header comment untouched.
- [ ] Generic vs specific selector choice stated with reason.
- [ ] Other-page component instance tested.
- [ ] Every previous PR listed and overlapping prior fixes retested.
- [ ] Exact selectors and live URLs listed.
- [ ] Before, after, and source images embedded (or docs-only N/A stated).
- [ ] Live verification measured.
- [ ] PR left open, not merged.
