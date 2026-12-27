# Git commit practice · 3 staging puzzles

Can you commit one file without losing the changes you staged in another? Predict the result of each command, then open the answer. All three exercises start from the **same fresh snapshot**. Both files are already tracked.

| File | Last commit (HEAD) | Staging area (index) | Working file |
| --- | --- | --- | --- |
| menu.txt | tea | coffee | cocoa |
| price.txt | 3 | 4 | 5 |

Read each cell as the entire contents of a file. Answers list menu first, then price.

## 1. What gets saved?

You run `git commit -m "Update menu and price"`. Does the commit contain coffee or cocoa? What will `git status --short` show afterward?

<details>
<summary>Check your prediction</summary>

**Commit: coffee, 4.** The index matches the new commit. Cocoa and 5 are still on disk as unstaged changes. Both files show a space followed by M in short status.

A plain commit takes the staged snapshot. Use `git diff --cached` before committing to see that snapshot compared with HEAD.

</details>

## 2. Ship the menu, hold the price

Starting from the original table, you need cocoa in the commit, the committed price to stay at 3, and 4 to remain staged for later. Which command works?

- A. `git commit -m "Menu only" -- menu.txt`
- B. `git commit --include -m "Menu only" -- menu.txt`
- C. `git commit -a -m "Menu only"`

<details>
<summary>Compare all three outcomes</summary>

| Choice | New commit | Index afterward | On disk |
| --- | --- | --- | --- |
| A | cocoa, 3 | cocoa, 4 | cocoa, 5 |
| B | cocoa, 4 | cocoa, 4 | cocoa, 5 |
| C | cocoa, 5 | cocoa, 5 | cocoa, 5 |

**A** uses the working copy of the named file and leaves the other staged change for later. B includes the previously staged price. C picks up both tracked files from disk. The message does not control which files Git records.

</details>

## 3. Keep an earlier edit

Reset mentally to the original table. You want **coffee and 5** committed together, with cocoa still on disk. What happens if you run these two commands?

```sh
git add -- price.txt
git commit -m "Set coffee price"
```

<details>
<summary>Reveal the result</summary>

**It works.** Adding just the price updates its index entry to 5. The staged menu remains coffee. After the commit, only menu.txt has an unstaged change. Running `git add .` from the repository root instead would stage cocoa too.

</details>

## More practice

[Try a free interactive question](https://oranuri-practice.lightbetta2048.chatgpt.site/?utm_source=github&utm_medium=readme&utm_campaign=git_triads#git) · [Index Room on Gumroad · $5](https://geeanster.gumroad.com/l/nytadt?utm_source=github&utm_medium=readme&utm_campaign=git_triads)

We make Index Room. The optional paid download includes 16 prediction cards and an interactive two-file lab. These three exercises are free and require no signup.

[Git commit reference](https://git-scm.com/docs/git-commit) · [Git status reference](https://git-scm.com/docs/git-status)
