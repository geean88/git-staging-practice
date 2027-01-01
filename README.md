# Git commit practice · 4 staging puzzles

You staged a price change. A teammate needs the new menu now, but the price has to wait. Can you send just the menu and keep the price staged?

**New to Git?** Start with [the snapshot](#1-what-gets-saved). **Preparing a release?** Try [the menu-only commit](#2-ship-the-menu-hold-the-price). Each answer opens here. No installation or sign-up is needed to predict the results.

**한국어로 풀어보기** · 메뉴는 지금 올려야 하고 가격은 검토 중이에요. 가격을 다음 커밋에 남기면서 최신 메뉴만 올릴 수 있을까요? 아래 표의 두 파일은 이미 Git이 추적하고 있어요. 첫 세 문제는 매번 같은 표에서 시작합니다.

The first three exercises each start from this **same snapshot**. Both files are tracked.

| File | Last commit (HEAD) | Staging area (index) | Working file |
| --- | --- | --- | --- |
| menu.txt | tea | coffee | cocoa |
| price.txt | 3 | 4 | 5 |

Each cell is the whole file. Answers list menu first, then price.

왼쪽부터 파일명, 마지막 커밋, 커밋 대기 중인 내용, 작업 폴더에 저장된 내용입니다. 답은 메뉴와 가격 순서예요.

## 1. What gets saved?

You run `git commit -m "Update menu and price"`. Does the commit contain coffee or cocoa? What will `git status --short` show afterward?

두 파일을 수정한 뒤 다시 스테이징하지 않았습니다. 일반 커밋에는 어느 메뉴와 가격이 들어갈까요?

<details>
<summary>Check your prediction</summary>

**Commit: coffee, 4.** The index matches the new commit. Cocoa and 5 are still on disk as unstaged changes. Both files show a space followed by M in short status.

**정답은 coffee와 4입니다.** 일반 커밋은 대기 중인 내용을 기록합니다. 나중에 고친 cocoa와 5는 작업 폴더에 남아요.

A plain commit takes the staged snapshot. Use `git diff --cached` before committing to see that snapshot compared with HEAD.

</details>

## 2. Ship the menu, hold the price

최신 메뉴 cocoa만 올리고, 커밋의 가격은 3, 다음 커밋 대기 가격은 4로 두려면 어떤 명령을 골라야 할까요?

Starting from the original table, you need cocoa in the commit, the committed price to stay at 3, and 4 to remain staged for later. Which command works?

- A. `git commit -m "Menu only" -- menu.txt`
- B. `git commit --include -m "Menu only" -- menu.txt`
- C. `git commit -a -m "Menu only"`

<details>
<summary>Compare all three outcomes · 세 명령의 결과 확인</summary>

| Choice | New commit | Index afterward | On disk |
| --- | --- | --- | --- |
| A | cocoa, 3 | cocoa, 4 | cocoa, 5 |
| B | cocoa, 4 | cocoa, 4 | cocoa, 5 |
| C | cocoa, 5 | cocoa, 5 | cocoa, 5 |

**정답은 A입니다.** 메뉴를 파일명으로 지정하면 현재 작업 파일의 cocoa가 커밋됩니다. 가격은 이전 커밋의 3이 그대로이고, 대기 목록에는 4가, 작업 파일에는 5가 남아요. B는 이미 대기 중인 가격 4까지, C는 추적 중인 두 파일의 최신 값인 cocoa와 5까지 기록합니다.

**A** uses the working copy of the named file and leaves the other staged change for later. B includes the previously staged price. C picks up both tracked files from disk. The message does not control which files Git records.

</details>

## 3. Keep an earlier edit

메뉴는 한 단계 전의 coffee로 두고, 가격만 최신 값 5로 기록하고 싶어요. 아래 두 명령을 실행하면 cocoa는 어디에 남을까요?

Reset mentally to the original table. You want **coffee and 5** committed together, with cocoa still on disk. What happens if you run these two commands?

```sh
git add -- price.txt
git commit -m "Set coffee price"
```

<details>
<summary>Reveal the result</summary>

**coffee와 5가 커밋됩니다.** 가격 파일만 다시 추가해서 메뉴는 coffee로 유지됩니다. cocoa는 커밋되지 않은 변경으로 남아요.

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

### Practice without touching a working repository

All four exercises above are free. If you still mix up the commit, index and working file, try one prediction before choosing a download. We make both practice tools.

- **English** · [Try a free question](https://oranuri-practice.lightbetta2048.chatgpt.site/try/?utm_source=github&utm_medium=readme&utm_campaign=git_triads#git). To compare commands on two files and retry missed questions, see [Index Room on Gumroad · $5](https://geeanster.gumroad.com/l/nytadt?utm_source=github&utm_medium=readme&utm_campaign=git_triads&utm_content=release_en).
- **한국어** · [한 문제 무료로 풀기](https://oranuri-workbook.lightbetta2048.chatgpt.site/try/?utm_source=github&utm_medium=readme&utm_campaign=practice_ko#git). 커밋에 들어가는 값과 작업 폴더에 남는 값을 더 연습하려면 [오라누리 Git 실습실 16문제 · 그로블 6,900원](https://groble.im/products/2Z4RQE?utm_source=github&utm_medium=readme&utm_campaign=git_triads&utm_content=release_ko)을 확인하세요. 위 네 문제는 모두 무료입니다.

[Git commit reference](https://git-scm.com/docs/git-commit) · [Git status reference](https://git-scm.com/docs/git-status)
