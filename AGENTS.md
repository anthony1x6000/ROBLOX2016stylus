# AGENTS.md — ROBLOX2016stylus

Direct user request wins over this file.

## Repo

- `stylustheme.css` — main deliverable, monolithic userstyle for `www.roblox.com`.
- `images/2016_stuff/` — 2016 visual references; `Buttons/` has old button assets.
- `archive/wayback-2016/` — local Wayback captures when present; untracked, may be absent.
- `*.user.js` and `noFriendActivity.js` — userscripts; touch only when asked.
- `unreleasedChanges.md` — discontinued; do not edit unless asked.
- Repo `anthony1x6000/ROBLOX2016stylus` is ours and not a fork. Base branch: `main`.
- No test suite or PR CI. `.github/workflows/main.yml` runs only on push to `main` to publish `downloads`.

## Hard rules

- Never merge a PR. No `gh pr merge`, no GitHub auto-merge, never push to `main`. Leave every PR open for review, even when it looks safe. This overrides any rule telling you to auto-merge.
- Never edit existing comments in `stylustheme.css`, including stale or commented-out CSS. The top header/credit comment (lines 2–16) and the `@-moz-document` wrapper at line 1 are off-limits: no edits above or inside them. Put new rules under the matching section comment, or add a new section comment below the header. Deduplication must not touch comments; note stale ones in the PR instead. Edit a comment only when the user asks for that exact comment.
- Work in a fresh worktree from current `origin/main`: run `git fetch origin` first, then `git worktree add .worktrees/<topic> -b <topic> origin/main`. Never edit the main checkout. Keep artifacts in `.worktrees/<topic>/.tmp/`; never commit `.tmp/`, screenshots, or scratch files.
- Commit with a `Co-Authored-By: <running harness and model> <email>` trailer (for example `Co-Authored-By: DSH Deepseek v4.1 <deepseek-harness@anthonyis.online>`).
- Push the branch, then open PRs with explicit repo and base: `gh pr create --repo anthony1x6000/ROBLOX2016stylus --base main --body-file <file>`. Report the URL and leave the PR open.

## Verify in browser before PR

CI does not test PRs. Load the full modified `stylustheme.css` on live `www.roblox.com` (Stylus disabled and stylesheet injected, or via Stylus) and compare against current `main`. A signed-in browser session is needed for signed-in pages and the theme snippet. If you have no live browser/session available, stop and ask the user; do not open a PR claiming verification you did not run. Record key computed styles and bounding boxes:

| Selector | Property / metric | `main` | PR |
| --- | --- | --- | --- |

- Check light theme; check dark theme when colors or surfaces change. Switch the live Roblox theme in the browser console with the signed-in userId:

  ```js
  const userId = 0; // replace with signed-in Roblox userId
  const saved = JSON.parse(localStorage.getItem("theme"));
  const themes = new Map(saved.data);
  themes.set(userId, 1); // 0 = light, 1 = dark
  saved.data = [...themes];
  localStorage.setItem("theme", JSON.stringify(saved));
  location.reload();
  ```

- Check responsive widths on every change: full working-monitor width (100%), half that width (50%), then quarter of the original 100% width (25%, not 25% of the 50% width). Set the viewport to these sizes in device emulation/CDP. Example for a 1920 px monitor: 1920 → 960 → 480 px viewport. The 480 px check is a breakage check, not a supported layout; README's supported minimum remains 1024 px.
- Check responsive heights on every change: full working-monitor height (100%), then half that height (50%). Set the viewport to these sizes. Example for a 1080 px monitor: 1080 → 540 px viewport.
- State what was not verified and why. Never claim unperformed verification.

## Selectors: generic vs specific

- Shared components (buttons, nav items, cards, dropdowns, inputs, pills): prefer generic component selectors so intended instances update together. Avoid ancestor chains, `nth-child`, wrappers, and generated hashes unless the task needs them.
- Scope to one page for page-specific requests or when a global change would break another instance.
- Agent discretion is allowed, but every selector's generic/specific choice and reason must be stated in the PR.

## Component reuse check

Try to find at least one other instance of the changed component on a separate page (different route, not another spot on the same page), e.g. button changed on home → check it on game details. Test it with the PR stylesheet and decide:

- Site-wide fix: update the shared rule and confirm the other page changed correctly.
- Page-specific fix: scope the selector so the other page is unchanged by design.
- Prefer global for shared components unless the request is page-specific or global breaks another instance.

Record the result and other page URL in the PR. If the component is truly unique, say so and list pages searched.

## CSS debt: deduplicate as you change

`stylustheme.css` is monolithic with duplicate rules, selectors, and redundant overrides. Clean related debt with every change:

1. Search the whole stylesheet for the component, every involved class/selector, and exact property/value pairs. Do not search only the diff hunk.
2. If the change (or a conflicting override) exists elsewhere, fix the canonical rule instead of adding another duplicate override.
3. Merge duplicate rules for the same selector/component and remove declarations/rules made redundant by your change. Keep one source of truth.
4. Preserve behavior on every affected page. Verify before deleting conflicting rules; if unsafe, stop and document it in the PR `CSS cleanup` section instead of guessing.
5. Keep cleanup scoped to the changed component; do not mass-refactor unrelated CSS.
6. Never edit comments while deduplicating.
7. Report merged, removed, and moved rules with selectors and line ranges in the PR. If none, write `No duplicates found for this component`.

## Required PR body (exact headings, this order)

```markdown
## What changed
## Selectors changed
## Component reuse check
## CSS cleanup
## Previous PR regression check
## Before / after / source
## Live verification
```

### Selectors changed

List every added, modified, removed, or merged selector, including every class, ID, attribute, pseudo part, and comma-separated part. Include a direct live URL for future retesting and line/file links for exact changes.

| File | Line(s) | Selector (exact) | Before | After | Generic or specific + why | Live URL |
| --- | --- | --- | --- | --- | --- | --- |

Docs-only PR: `None — docs only`.

### Component reuse check

| Other page (live URL) | Other instance (selector) | Same component | Result with PR stylesheet | Evidence |
| --- | --- | --- | --- | --- |

Result: `Pass`, `Improved`, `Scoped out — other page unchanged by design`, or `No other instance found`.

### CSS cleanup

Bullets for merged/removed/moved rules, duplicate line ranges, and reasons. Or `No duplicates found for this component`.

### Previous PR regression check

Check **every previous PR** in repo history, including closed PRs, not only recent ones. Skipping a re-test is allowed only when the prior PR's diff/body has no obvious link to the changed selectors/components, and that row must explain why.

- List PRs with `gh pr list --repo anthony1x6000/ROBLOX2016stylus --state all --limit 1000`, plus `git log` for gaps.
- For each PR, read body and diff, record exact selectors/components and the live URL where its result can be rechecked, and link the PR plus its exact changes (diff/file line or live URL).
- Prior PR overlaps when it touches the same selector, class, component, page, or rule value. Retest every overlap with your stylesheet; the old fix must still hold.
- Every prior PR gets a row; no grouping or silent omission.

| Prior PR | Link to exact changes | Selectors / component | Overlaps new change | Recheck URL + selector | Result |
| --- | --- | --- | --- | --- | --- |

Result: `Pass — old behavior holds`, `Pass — no overlap after diff review`, `Fixed in this PR`, or `Fail — blocked` with reason. Note rows whose old PR lacks an obvious change link and inspect the diff manually.

Docs-only PR: `Docs-only — no runtime CSS changed. Prior PRs reviewed for file overlap: <links or "none">`.

### Before / after / source

Include all three per affected component/view; embed images in the PR body.

- **Before** — same page, state, hover/focus, theme, and viewport using current `main` stylesheet.
- **After** — same conditions with the PR stylesheet loaded.
- **Source** — 2016 reference: Wayback screenshot with exact snapshot URL (and local `archive/wayback-2016/...` copy when present), user-supplied screenshot with origin/link, or existing repo reference under `images/2016_stuff/`. If no 2016 capture exists, say so and cite closest CSS/DOM/evidence; never fabricate a source image.

Use the same crop/zoom for before and after; note live content differences. Upload to GitHub attachments or a stable image host (existing PRs use catbox.moe links) and embed the Markdown images in the PR body; never commit screenshots or `.tmp/`. Docs-only PR: `N/A — docs only, no UI change` plus the source request/link.

### Live verification

Paste the measured table, state light/dark and responsive width/height checks, and reference the other-page check and screenshots above.

## Final check

- No PR merge; PR left open.
- Existing CSS comments and top header untouched.
- Whole stylesheet searched; duplicates cleaned.
- Responsive checks done: width 100%/50%/25% and height 100%/50% of the working monitor.
- Generic/specific choice, other-page instance, selector table with live URLs, all prior PRs, and before/after/source images all present.
