# AGENTS.md — ROBLOX2016stylus
User request wins over this file.

## Caveman mode
Write `.md`, docs, PR/commit bodies, and chat in caveman voice: terse, facts only, short words, not short content. Technical facts, code, commands, paths, numbers, errors verbatim. Code comments: normal prose.

## Repo
`stylustheme.css` userstyle for `www.roblox.com`; `images/2016_stuff/` refs; optional untracked `archive/wayback-2016/`. Userscripts/`unreleasedChanges.md`: only if asked. Repo `anthony1x6000/ROBLOX2016stylus` ours, not fork, default branch `main`; no PR CI; don't wait; `main` push publishes `downloads`.
**Never edit existing comments/lines 1–16 of `stylustheme.css`** (`@-moz-document`+header); byte-identical. New section comments after 16 only; existing only if asked. Rules after 16 under matching/new section; dedup leaves comments, notes stale in `CSS cleanup`.
Never merge PRs (overrides auto-merge): no `gh pr merge`/auto-merge/`main` push; PRs stay open. Local merge of `origin/main` is allowed; retarget a stacked PR only after the user/external merge of its base PR.
Up to date: before any edit, `git fetch origin`; ensure branch includes latest `origin/main` (rebase or local merge of `origin/main`; this is not a PR merge). Never edit stale main. For stacked PR, update the base PR first.
Stack PRs: first PR in chain bases on `main`; stacked PR base = most recent open PR branch, not `main`. Branch from that PR head. After the user/external merge of the base PR, rebase/retarget to `main`.
Worktree: `git fetch origin`; first PR: `git worktree add .worktrees/<topic> -b <topic> origin/main`; stacked PR: `git worktree add .worktrees/<topic> -b <topic> <most-recent-PR-branch>`; never edit main. Artifacts `.worktrees/<topic>/.tmp/`; never commit `.tmp/`/images; exclude both.
Author+`Co-Authored-By: <harness> <model> <email>`. Push; `gh pr create --repo anthony1x6000/ROBLOX2016stylus --base <most-recent-PR-branch> --body-file <file>`; first PR uses `main`; report URL.

## Live verification (pre-PR)
Load CSS on `www.roblox.com`; compare the PR base branch vs PR CSS (first PR: `main`; stacked PR: base PR branch). Signed-in pages/snippet need session; none: stop+ask; never claim verified. Table `Selector | Property/metric | base | PR`.
Light always, dark on color/surface. Run signed-in userId (`localStorage.theme` exists):
```js
const userId = 0; // signed-in Roblox userId
const saved = JSON.parse(localStorage.getItem("theme"));
const themes = new Map(saved.data);
themes.set(userId, 1); // 0 light, 1 dark
saved.data = [...themes];
localStorage.setItem("theme", JSON.stringify(saved)); location.reload();
```
Widths 100/50/25% of original 100% (not 25% of 50%); 1920→1920/960/480; 480 below README min 1024. At 25% and 50% widths, the agent itself reviews the site and makes changes to polish the look; do not spawn a subagent for this responsive review. Heights 100/50%; 1080→1080/540. Say unverified+why. Button and functionality preservation applies at every width and height, not only these check sizes.

At 50% width, 25% width, and 50% height, compare against Wayback Machine when a 2016 reference exists: open live `www.roblox.com` with PR CSS at the test viewport and open the Wayback 2016 reference at the same viewport; compare side by side, then adjust PR CSS so the live layout/look runs parallel to the reference at that viewport. Do all three viewport tests: 50% width, 25% width, and 50% height. Record before/after/source screenshots at matching viewport sizes. At smaller widths the 2016 site may itself be broken; treat Wayback as a reference, not a 1:1 target, and prioritize a polished result over matching the old layout.

Before any PR, spawn subagent: review, compare after vs source screenshots, give input; address findings or explain in PR. This does not replace the agent's own 25%/50% polish pass.

## Refs & selectors
Use Wayback DOM/CSS (URL), not eyeballing; screenshots for look. Shared components (button/nav/card/dropdown/input/pill): generic so intended instances update; avoid chains/`nth-child`/wrappers/hashes unless needed. Scope only if the generic rule breaks another page; state generic/specific+reason per selector in PR.
Generic first: shared selector/component, not page-only scope. Generic fix should fix other broken instances too. Scope only if generic breaks another page; test other instances; record URL+result.
Other instance, different route (home button→game); test PR CSS. Site-wide: shared rule+confirm other changed. Scope only if the generic rule breaks another page; other unchanged. Record URL+result; unique: say so.

## Buttons & functionality
Never remove buttons, controls, links, or behavior at any width or height, or to match an older reference. A 2016 reference may show fewer buttons than the live site; keep every current button and function, and restyle it to 2016. If the reference lacks that button, style it from the closest 2016 CSS/DOM evidence and record the new button + source in the PR. Do not hide live controls with CSS to match an old reference unless the user asks.

## CSS debt
Search all CSS for component/selectors/properties; conflicting override → fix canonical; merge duplicate rules/selectors; drop redundant rules/declarations; one truth. Preserve pages; verify before deleting; unsafe → note in `CSS cleanup`. No mass refactor. Report merged/removed/moved rules+selectors+lines; else `No duplicates found for this component`.

## PR headings (exact order)
`## What changed`, `## Selectors changed`, `## Component reuse check`, `## CSS cleanup`, `## Previous PR regression check`, `## Before / after / source`, `## Live verification`.
Proof images: put the before/after/source proof images at the very top of the PR body, before `## What changed`. Keep the seven headings in exact order; `## Before / after / source` keeps the source notes/links and points to the top images.

- **Selectors changed**: every added/changed/removed/merged selector incl. class/ID/attribute/pseudo/comma parts; live URL+line/diff links; table `File | Line(s) | Selector | Before | After | Generic/specific+why | Live URL`.
- **Component reuse**: `Other page URL | Instance selector | Same component | Result with PR CSS | Evidence`; `Pass`/`Improved`/`Scoped out — other page unchanged`/`No other instance found`.
- **CSS cleanup**: rules moved/merged/removed+lines+reasons; else `No duplicates found for this component`.
- **Previous PRs**: All prior PRs (closed too), one row; no grouping/omission. Skip retest only if no shared selector/class/component/page/rule; explain. List `gh pr list --repo anthony1x6000/ROBLOX2016stylus --state all --limit 1000` (paginate)+`git log`; link PR+exact change; recheck URL+selector. Retest overlaps; old fix holds. Table `Prior PR | Link to exact changes | Selector/component | Overlaps? | Recheck URL+selector | Result`; `Pass — old holds`/`Pass — no overlap`/`Fixed here`/`Fail — blocked`+reason. No change link: note+inspect diff.
- **Before / after / source**: all three per component/view in PR; same page/state/hover/focus/theme/viewport, base branch then PR CSS; Source Wayback screenshot+exact URL (+local `archive/wayback-2016/...`), user screenshot+origin/link, or `images/2016_stuff/...`; none: say so+closest CSS/DOM/evidence; never fabricate. Same crop/zoom; note live diff. Upload images directly into the PR body at the top (GitHub-uploaded attachments, not catbox/external links); never commit images/`.tmp/`.
- **Live verification**: table; light/dark+width/height checks; other-page check+screenshots+subagent review.

Docs-only PR: CSS/visual subsections say docs-only+source; prior PRs checked for overlap (`<links or "none">`).
