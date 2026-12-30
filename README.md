# Git commit practice · 4 staging puzzles

Can you commit one file without losing the changes you staged in another? Predict the result of each command, then open the answer. The first three exercises start from the **same fresh snapshot**. Both files are already tracked.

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

## 4. Undo staging without throwing away a correction

Start a separate exercise in a **new empty folder**. You maintain two test fixtures. A paint estimate uses a required area of 350 sq ft, and a birthday record uses a regular lunar month. The calendar change is ready, but the area needs review. How do you commit only the month without losing the latest area estimate?

```sh
git init
echo 350 > coverage.txt
echo regular > birth-month.txt
git add coverage.txt birth-month.txt
git commit -m "Start with two fixtures"
echo 352 > coverage.txt
echo leap > birth-month.txt
git add coverage.txt birth-month.txt
echo 360 > coverage.txt
git restore --staged coverage.txt
git commit -m "Fix month type"
git show HEAD:coverage.txt
git show HEAD:birth-month.txt
git status --short
```

<details>
<summary>What happened to 350, 352 and 360?</summary>

The commit contains **350** and **leap**. The working copy of coverage.txt still says **360**. Unstaging replaced the intermediate 352 in the index with the original 350. The last line of output is ` M coverage.txt`. Compare `git diff` and `git diff --cached` before committing to see why.

The data comes from two free examples we made. Check [paint coverage with RenoDigits](https://renodigits.com/paint-calculator/) or compare [regular and leap months using Oranuri](https://oranuri.com/calendar/). Use fictional dates in practice repositories.

</details>

### 한국어 실습 · 수정한 값을 남겨 두고 한 파일만 커밋하기

위 명령을 빈 폴더에서 따라 해 보세요. `git restore --staged coverage.txt`로 준비 목록에서 면적 변경을 빼면 커밋에는 350이 들어가고 작업 파일에는 360이 남아요. 달력 파일에는 leap이 기록됩니다. 면적 예제와 달력 예제는 [무료 실습 12개](https://oranuri-workbook.lightbetta2048.chatgpt.site/try/?utm_source=github&utm_medium=readme&utm_campaign=practice_ko#git)에서 골라 볼 수 있어요. 예제 아래에 저희가 제작한 유료 도구와 실습서도 표시돼요.

[Try the interactive Git quiz and eight other free exercises](https://oranuri-practice.lightbetta2048.chatgpt.site/try/?utm_source=github&utm_medium=readme&utm_campaign=practice_en#git). Our paid workbooks and tools are optional.

## More practice

Before committing a calculator change, try `git diff --cached -- fees.csv` to inspect the staged price and `git diff -- fees.csv` to see any later edits. In a practice repository, stage a fixed cost of 220 and then edit it to 275 without staging again. At a price of 9 and variable cost of 3.50, the staged version breaks even at 40 sales and the working copy at 50. [Check the numbers in our free calculator](https://oranuri-practice.lightbetta2048.chatgpt.site/try/?utm_source=github&utm_medium=readme&utm_campaign=fees#truck) · [한국어 실습](https://oranuri-workbook.lightbetta2048.chatgpt.site/try/?utm_source=github&utm_medium=readme&utm_campaign=fees#truck)

[Try a free interactive question](https://oranuri-practice.lightbetta2048.chatgpt.site/try/?utm_source=github&utm_medium=readme&utm_campaign=git_triads#git) · [Index Room on Gumroad · $5](https://geeanster.gumroad.com/l/nytadt?utm_source=github&utm_medium=readme&utm_campaign=git_triads)

We make Index Room. The optional paid download includes 16 prediction cards and an interactive two-file lab. These four exercises are free and require no signup.

[Git commit reference](https://git-scm.com/docs/git-commit) · [Git status reference](https://git-scm.com/docs/git-status)
