# PocketWise update: hand-over kit

This kit holds the redesigned PocketWise app and its story-by-story history, ready to go into **pocketwisegroup6/pocketwise**.

| File | What it is |
|---|---|
| `pocketwise-update.bundle` | Git bundle with the branch `pocketwise-update`: 17 commits on top of your current `main` (bbaccf9). One redesign commit, one commit per user story P07-US01 to US15 (`docs/stories/`), and a tests commit. |
| `index.html` | The new app on its own, for the no-git option below. |
| `HANDOFF.md` | This file. |

## Option A: let your Claude do it (GitHub connected)

1. Open Claude, the one where your GitHub is connected to **pocketwisegroup6/pocketwise**.
2. Upload `pocketwise-update.zip` (or the `.bundle` file inside it) into the chat.
3. Paste this prompt:

```
I've uploaded pocketwise-update.bundle. It contains a branch called
pocketwise-update for our repo pocketwisegroup6/pocketwise, built on our
current main (commit bbaccf9).

Please:
1. Clone pocketwisegroup6/pocketwise.
2. Run: git bundle verify <path to pocketwise-update.bundle>
3. Run: git fetch <path to pocketwise-update.bundle> pocketwise-update:pocketwise-update
4. Push the branch: git push -u origin pocketwise-update
5. Open a pull request from pocketwise-update into main titled
   "PocketWise UI redesign and story-by-story docs (P07)". Use
   docs/UI_CHANGES.md for the description.
6. Do not merge yet. Show me the pull request link and the list of commits.
```

4. Review the pull request with your team. When you merge it, GitHub Pages (https://pocketwisegroup6.github.io/pocketwise/) shows the new app within a minute or two.

## Option B: by hand, with git

```bash
git clone https://github.com/pocketwisegroup6/pocketwise.git
cd pocketwise
git fetch /path/to/pocketwise-update.bundle pocketwise-update:pocketwise-update
git push -u origin pocketwise-update
# then open a pull request on GitHub: pocketwise-update → main
```

## Option C: no git at all

On GitHub, open the repo → **Add file → Upload files** → drop the new `index.html` → choose **Create a new branch** → **Propose changes** → **Create pull request**. This brings in the app only, without the story-by-story history.

## What changed

- **Welcome page** with the PocketWise logo → **Student / Contractor** choice → **I already have an account / Create a new account**, plus **Forgot password**.
- **Any email** (xime.org or other) can sign in or reset without "couldn't find an account" errors. A wrong password on an existing account is still refused.
- **Pocket Clear-style look:** sidebar on laptops, bottom tabs with **+ Add** on phones, balance card with Money in / Money out, category icons, donut chart, progress rings, dark theme.
- All money logic, data and the contractor tools are kept.
- **Tests:** run `python3 -m http.server 8000`, then `python3 tests/acceptance_checks.py`. 18 / 18 checks passed on 6 Dec 2026.
- **US12** (the usability week with five students) needs real participants. Its notes are left blank on purpose.
