# budgetBot Golden Set — Visuals (GitHub Pages ready)

`index.html` is a single, self-contained page collecting the budgetBot
golden-set visuals built on 2026-12-03:

1. Title + summary (test the data, not the wording)
2. Mental map — 3 nested boxes (road / exam hall / 4 marks)
3. Animated SS-01 run, with a buggy-bot replay (the Dec 2 failure)
4. Interactive demo — SS-01, SS-02, SS-04, SS-07, SS-12 × correct/buggy bot
5. Concept map table (course word → budgetBot piece → SS-01 example)
6. Problem-first table (Problem | Issue | Solution | How to validate | Remarks)
7. Prototype scoreboard (correct bot 15/15, exit 0 · buggy bot 10/15, exit 1)
8. Footer with next step

No external assets, no CDN (content delivery network), no build step.
Works offline and on a phone. Warm cream / terracotta palette.

**Status: NOT published.** Nothing has been pushed anywhere. The page is
labelled at the top as simulated prototype visuals — the runner is not
wired into the live budgetBot app yet. Rows SS-01 to SS-04 are real
Dec 2, 2026 cases; SS-05 to SS-15 are invented sample rows.

## To publish on GitHub Pages (joshi's steps)

1. Create a new **public** repo on GitHub (joshi creates repos himself —
   Muse's GitHub app cannot), e.g. `budgetbot-golden-set`.
2. Add this `index.html` to the repo root (upload via GitHub web, or
   clone, copy the file in, commit, push).
3. Repo → Settings → Pages → Build and deployment → Source:
   “Deploy from a branch” → branch `main`, folder `/ (root)` → Save.
4. GitHub gives the live URL, usually
   `https://papajo.github.io/budgetbot-golden-set/` — wait a minute or
   two for the first build, then open it and check the animations and
   the demo on a phone.

## Sources it was built from

- `~/workspace/goals/budgetbot-v1-finish/files/budgetbot-settle-split-golden-set.md` (+ `.json`) — golden set v1.1
- `~/workspace/goals/budgetbot-v1-finish/files/budgetbot-settle-split-problem-table.md`
- `~/workspace/goals/budgetbot-v1-finish/files/agentops-course-incorporation-map.md`
- `~/workspace/goals/budgetbot-v1-finish/files/golden-runner-baseline-2026-12-03.md` — real prototype scores
- `~/workspace/builds/budgetbot-golden-runner/` — the prototype runner the demo is based on
