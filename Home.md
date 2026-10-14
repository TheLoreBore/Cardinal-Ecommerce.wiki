# Cardinal Market: Intern Quick Start

How to get the site on your computer, edit it, and send your changes to GitHub.

## 1. Get the project (one time)

Install [Git](https://git-scm.com/downloads), accept the repo invitation, then run:

```bash
git clone https://github.com/TheLoreBore/Cardinal-Ecommerce.git
cd Cardinal-Ecommerce
```

Open the site: double-click `sandbox/index.html`. It opens in your browser.
Keep the whole `sandbox` folder together, because the pages load CSS, JS and images from the folders next to them.

## 2. Find your task

Your assignment is on the [Issues tab](https://github.com/TheLoreBore/Cardinal-Ecommerce/issues). It lists your files and a checklist. Tick the boxes yourself as you finish each item.

| Person | Page | Files you edit |
|---|---|---|
| Nathan | Browse | `listings.html`, `css/nathan.css`, `js/nathan.js` |
| Sophia | Sell | `sell.html`, `css/sophia.css`, `js/sophia.js` |
| Maria | Item | `item.html`, `css/maria.css`, `js/maria.js` |
| Isabella | Home and Account | `index.html`, `account.html`, `css/isabella.css`, `js/isabella.js` |

**Do not edit `css/main.css` or `js/main.js`.** Ask the team first.

## 3. Edit and test

Edit your files in any editor (VS Code works well). The type of change doesn't matter:

- **HTML** (`.html`): save, then refresh the browser tab (F5).
- **CSS** (`.css`): save, then refresh. If it looks unchanged, hard refresh with Ctrl+F5.
- **JS** (`.js`): save, then refresh. Press F12 and open the Console tab to see errors.

Add comments that explain your code. They're part of the grade.

## 4. Save your work to GitHub

Do this every time you finish a chunk of work. Replace `maria-work` with your own name.

```bash
git checkout main
git pull                          # get the team's latest changes first
git checkout -b maria-work        # first time only; later use: git checkout maria-work
# ...edit and test your files...
git status                        # check that only YOUR files changed
git add .
git commit -m "Add save button to item page"
git push -u origin maria-work     # first push; later just: git push
```

## 5. Open a Pull Request

1. On GitHub, click the green **Compare & pull request** banner (or the **Pull requests** tab, then **New**).
2. Base: `main`. Compare: your branch.
3. In the description, write `Closes #3` (use your own issue number) so the issue closes when it's merged.
4. Create the pull request and ask a teammate to look at it.

## If something goes wrong

- **Push rejected or merge conflict:** run `git pull origin main`, fix any conflict markers (`<<<<<<<`), then `git add .`, `git commit` and `git push`.
- **You edited a file that isn't yours:** run `git checkout -- path/to/file` before committing to undo it.
- **Stuck?** Post a comment on your issue, or ask the team before forcing anything. Never use `git push --force`.

## Rules

- Work on your own branch, never directly on `main`.
- Only edit your own files.
- Keep the folder layout: `sandbox/` with `css/`, `js/`, `images/` and the `.html` files.
- Keep the navigation links identical on every page.
- Never put passwords or tokens in any file.
- **Deadline: 10/18/2026**
