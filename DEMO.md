# CI Blind Spot | Demo script

**Target length 2 minutes 45 seconds.** Read the quoted lines. The rest is screen direction. Leave the last 15 seconds for switching tabs or pausing on the result.

## Before recording

Open the [move](https://github.com/shivasync0/prove-the-fix/commit/46c862f8876f83fa66340f5d1f0322c757a5e42a), [hosted results](evidence/hosted.txt), [fix](https://github.com/shivasync0/prove-the-fix/commit/d0d0443ca7e3564e0e5e4d39e919abbac08abdcf) and [portability results](evidence/portability.txt). Turn on word wrap. In the hosted log, use the first two sections marked **Both workflows**. Have a clean local target repository ready beside the extracted `ci-blind-spot` folder.

The saved runs are on-demand evidence. For the [Checkmate submission](https://www.wemakedevs.org/hackathons/checkmate), show the failing and passing commits on the **same event pull request**. Use that PR's actual annotation and results. Keep the Check unchanged between the two commits.

## 0:00–0:20 | The question

**Show** the two changed files in the move commit. Point to `refund.py`.

> A developer moves this file. The payments check runs and passes. Now imagine tomorrow's pull request changes only that file. Will the check even start? I built CI Blind Spot for maintainers who need to answer that question before they merge a refactor.

## 0:20–0:48 | Why payments stayed green

**Show** the [original filter](https://github.com/shivasync0/prove-the-fix/blob/46c862f8876f83fa66340f5d1f0322c757a5e42a/.chainguard/demo.yaml#L9), then the change to `fee.py`.

> I planted this example. Payments watches the services folder. I moved refunds into modules, outside that folder. But I also changed the fee in the old location. That second edit still triggers the payments check. Take away the fee change, and a future edit to refunds would slip past it.

## 0:48–1:20 | The catch

**Show** the failed run. Highlight `1 failed, 1 passed`, then zoom in on `demo.yaml,line=9` and the old and new paths.

> Here are the Chainguard results. Payments passed. CI Blind Spot failed. It points to line nine, shows where the file used to live and tells me what to add. Under the hood, Git identifies the move. The Check compares the old rule against the old path and the new rule against the new path. That gives me a concrete example of what would be missed.

## 1:20–1:48 | One line fixes it

**Show** the green addition in the fix. Switch to the second run and hold on `0 failed, 2 passed`.

> I kept the original directory and added one line for the new payments directory. I could cover just the file, but the folder also protects the next module we add. Same base commit, same Check. Now both checks pass. The trigger covers refunds again.

## 1:48–2:25 | Copy it into another repo

**Show** the [install instructions](README.md#install). Run the two commands for your shell. Show the validation output, then switch to `actions/github-script` in the portability log. Highlight `SKIP`, `line=7` and the next `PASS`.

> To reuse it, copy this one folder into a repository with Chainguard Checks enabled and validate it. There's no network access inside the Check. Here's my local test on GitHub Script. With nothing relevant to compare, it skipped cleanly. I excluded a TypeScript file and it caught the change on line seven. Restoring coverage made it pass.

## 2:25–2:45 | Close

**Show** the [results table](README.md#tested-in-unrelated-repositories) and finish on the opening question.

> I tested it on Flask too. Across both repositories, all ten portability cases behaved as expected, alongside seventy-two regression cases. CI Blind Spot answers a small question with a big consequence. When this file changes again, will CI still be watching?

---

## If a judge asks

**Does it prove the tests cover the code?** It checks whether a path would trigger CI. It cannot tell what the tests assert.

**What if a rule is too complex?** The Check prints `UNSUPPORTED` and counts that rule separately. A missing base commit is a setup error. A demonstrated loss exits with code 1.

**What did Flask teach you?** GitHub's `*.yaml?` makes the last letter optional, matching `.yam` and `.yaml`. The first version skipped this filter. The final version understands that suffix and caught three lost paths in the local experiment.
