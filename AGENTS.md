# AGENTS.md — ROBLOX2016stylus
User request wins over this file.

## Repo
`stylustheme.css` userstyle for `www.roblox.com`; `images/2016_stuff/` refs; optional untracked `archive/wayback-2016/`. Userscripts/`unreleasedChanges.md`: only if asked. Repo `anthony1x6000/ROBLOX2016stylus` ours, not fork, base `main`; no PR CI; don't wait; `main` push publishes `downloads`.
**Never edit existing comments/lines 1–16 of `stylustheme.css`** (`@-moz-document`+header); byte-identical. New section comments after 16 only; existing only if asked. Rules after 16 under matching/new section; dedup leaves comments, notes stale in `CSS cleanup`.
Never merge (overrides auto-merge): no `gh pr merge`/auto-merge/`main` push; PRs stay open.
Worktree: `git fetch origin`; `git worktree add .worktrees/<topic> -b <topic> origin/main`; never edit main. Artifacts `.worktrees/<topic>/.tmp/`; never commit `.tmp/`/images; exclude both.
Author+`Co-Authored-By: <harness> <model> <email>`. Push; `gh pr create --repo anthony1x6000/ROBLOX2016stylus --base main --body-file <file>`; report URL.

## Live verification (pre-PR)
Load CSS on `www.roblox.com`; compare `main` vs PR. Signed-in pages/snippet need session; none: stop+ask; never claim verified. Table `Selector | Property/metric | main | PR`.
Light always, dark on color/surface. Run signed-in userId (`localStorage.theme` exists):
```js
const userId = 0; // signed-in Roblox userId
const saved = JSON.parse(localStorage.getItem("theme"));
const themes = new Map(saved.data);
themes.set(userId, 1); // 0 light, 1 dark
saved.data = [...themes];
localStorage.setItem("theme", JSON.stringify(saved)); location.reload();
```
Widths 100/50/25% of original 100% (not 25% of 50%); 1920→1920/960/480; 480 breakage, README min 1024. Heights 100/50%; 1080→1080/540. Say unverified+why.

Before any PR, spawn subagent: review, compare after vs source screenshots, give input; address findings or explain in PR.

## Refs & selectors
Use Wayback DOM/CSS (URL), not eyeballing; screenshots for look. Shared components (button/nav/card/dropdown/input/pill): generic so intended instances update; avoid chains/`nth-child`/wrappers/hashes unless needed. Scope page-specific/global-breakage at will; state generic/specific+reason per selector in PR.
Other instance, different route (home button→game); test PR CSS. Site-wide: shared rule+confirm other changed. Page-specific: scope; other unchanged. Prefer global unless page-specific or breaks another. Record URL+result; unique: say so.

## CSS debt
Search all CSS for component/selectors/properties; conflicting override → fix canonical; merge duplicate rules/selectors; drop redundant rules/declarations; one truth. Preserve pages; verify before deleting; unsafe → note in `CSS cleanup`. No mass refactor. Report merged/removed/moved rules+selectors+lines; else `No duplicates found for this component`.

## PR headings (exact order)
`## What changed`, `## Selectors changed`, `## Component reuse check`, `## CSS cleanup`, `## Previous PR regression check`, `## Before / after / source`, `## Live verification`.

- **Selectors changed**: every added/changed/removed/merged selector incl. class/ID/attribute/pseudo/comma parts; live URL+line/diff links; table `File | Line(s) | Selector | Before | After | Generic/specific+why | Live URL`.
- **Component reuse**: `Other page URL | Instance selector | Same component | Result with PR CSS | Evidence`; `Pass`/`Improved`/`Scoped out — other page unchanged`/`No other instance found`.
- **CSS cleanup**: rules moved/merged/removed+lines+reasons; else `No duplicates found for this component`.
- **Previous PRs**: All prior PRs (closed too), one row; no grouping/omission. Skip retest only if no shared selector/class/component/page/rule; explain. List `gh pr list --repo anthony1x6000/ROBLOX2016stylus --state all --limit 1000` (paginate)+`git log`; link PR+exact change; recheck URL+selector. Retest overlaps; old fix holds. Table `Prior PR | Link to exact changes | Selector/component | Overlaps? | Recheck URL+selector | Result`; `Pass — old holds`/`Pass — no overlap`/`Fixed here`/`Fail — blocked`+reason. No change link: note+inspect diff.
- **Before / after / source**: all three per component/view in PR; same page/state/hover/focus/theme/viewport, `main` then PR CSS; Source Wayback screenshot+exact URL (+local `archive/wayback-2016/...`), user screenshot+origin/link, or `images/2016_stuff/...`; none: say so+closest CSS/DOM/evidence; never fabricate. Same crop/zoom; note live diff. Upload images directly into the PR body (GitHub-uploaded attachments, not catbox/external links); never commit images/`.tmp/`.
- **Live verification**: table; light/dark+width/height checks; other-page check+screenshots+subagent review.

Docs-only PR: CSS/visual subsections say docs-only+source; prior PRs checked for overlap (`<links or "none">`).
