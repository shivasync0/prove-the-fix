# CI Blind Spot

**Would CI still run if the next pull request changed only the file you just moved?**

CI Blind Spot is a Chainguard Check for maintainers who move code or edit workflow filters. It spots files that used to trigger a PR check and now fall outside its rules.

## How a green check hides a problem

The payments workflow watches `demo/services/payments/**`. I deliberately planted this regression in a small demo.

| Changes in one demo commit | What the payments check sees |
| --- | --- |
| Move `refund.py` to `demo/modules/payments/` | Future edits there are outside the watched directory. |
| Edit `fee.py` in the original directory | This edit still triggers the check, which passes. |

CI Blind Spot flags [line 9 of the workflow](https://github.com/shivasync0/prove-the-fix/blob/46c862f8876f83fa66340f5d1f0322c757a5e42a/.chainguard/demo.yaml#L9). The message names both paths and suggests adding the moved file. I chose to protect the whole new directory while keeping the old one.

```diff
     when:
       changed:
         - 'demo/services/payments/**'
+        - 'demo/modules/payments/**'
```

| Chainguard run | Payments | CI Blind Spot |
| --- | --- | --- |
| [Move and fee edit](https://github.com/shivasync0/prove-the-fix/commit/46c862f8876f83fa66340f5d1f0322c757a5e42a) | Passed | **Failed** on one lost path |
| [One-line fix](https://github.com/shivasync0/prove-the-fix/commit/d0d0443ca7e3564e0e5e4d39e919abbac08abdcf) | Passed | **Passed** |

These [hosted runs](evidence/hosted.txt) used the same base commit and the same Check. They ran on demand. The [final version reproduced both results locally](evidence/replay.txt) after the Flask improvement below.

## Install

[Enable Chainguard Checks](https://www.chainguard.dev/docs/get-started/checks-and-workspaces) on the destination repository and install `chainctl` for validation. Only [`.chainguard/ci.yaml`](.chainguard/ci.yaml) is needed at runtime.

Place this project in a directory named `ci-blind-spot` next to your target repository. From the target's root, on a new branch with **no existing `.chainguard` folder**, run either block.

**Bash or Git Bash**

```bash
cp -R ../ci-blind-spot/.chainguard .
chainctl checks validate .
```

**PowerShell**

```powershell
Copy-Item -LiteralPath ../ci-blind-spot/.chainguard -Destination . -Recurse
chainctl checks validate .
```

Already have workflows? Keep them. Copy just `ci.yaml` into `.chainguard/` under an unused name such as `ci-blind-spot.yaml`. Check that the name `ci-blind-spot` is available, then run `chainctl checks validate .`.

Commit the new YAML file, push your branch and open a pull request. Validation checks the configuration. The hosted run compares commits. After a failed run, use `chainctl checks failures .` from the same commit to see the finding.

## What to configure

**No project settings to change.** The Check runs on `presubmit` with a two-minute timeout. It uses Chainguard's `CHAINGUARD_BASE_REVISION` and the checkout's `HEAD`. Both Git commits must be available. Leave this Check unfiltered so a move outside a watched folder can still be detected.

| Package | Purpose |
| --- | --- |
| `git` | Read tracked paths, detect renames and read workflow files at both commits. |
| `python-3.14` | Compare path patterns and print findings. |
| `py3.14-pyyaml` | Read YAML and locate the line to fix. |

**Allowed network hosts — none.** The Check reads local Git data. It needs no API keys, application dependencies or test runner. It never executes the project's workflows or imports its code.

## How to read the result

For each existing workflow, the Check pairs files by path or Git-detected rename. It asks whether a change to that file alone matched before and still matches now. It can also catch a new `!changed([...])` rule that lets a docs edit suppress a code check in the same PR.

| Result | Exit | What to do |
| --- | --- | --- |
| `PASS` or `SKIP` | 0 | No loss found, or no relevant comparison. Check the unsupported count. |
| `FAIL` | 1 | Review the path and line. Restore the trigger or extend the filter, then rerun. |
| `SETUP ERROR` | 2 | Check Git history, dependency availability and YAML syntax. |

## Scope and limits

- **GitHub Actions** — reads `pull_request` rules for `paths` and `paths-ignore` in `.github/workflows/` (`.yml` or `.yaml`).
- **Chainguard** — reads `presubmit` rules for `when.changed` and a single negated `changed()` expression with a JSON list in `.chainguard/*.yaml` and `.chainguard/ci/*.yaml`.
- Checks path triggers. Branch filters, job conditions and what tests actually exercise are outside its scope. A deliberate narrowing can still raise a finding.
- New files have no earlier coverage to compare. A heavily rewritten move can escape Git's rename detection.
- Complex patterns, YAML merges and compound expressions can produce `UNSUPPORTED`. Those rules are skipped and counted. Other findings still fail the Check.

## Tested in unrelated repositories

| Local copy | What happened |
| --- | --- |
| [GitHub Script](https://github.com/actions/github-script/tree/3a2844b7e9c422d3c10d287c895573f7108da1b3) | Clean skip on install. Excluding an existing TypeScript file raised a finding on line 7. |
| [Flask](https://github.com/pallets/flask/tree/49943b5a94413a530761350f04e896f76e8d620e) | Its `**/*.yaml?` filter exposed a gap. I added support for a final optional letter or digit. The Check then caught three lost paths. |

Both copies passed validation without repository-specific edits. [10/10 portability cases](evidence/portability.txt) and [72/72 regression cases](evidence/results.txt) matched expectations, including deliberate failures and setup errors.

## Credits

Built by Shivam Tiwari with coding and testing assistance from OpenAI Codex. References include [Chainguard Checks](https://www.chainguard.dev/docs/chainguard/checks), [Erika Heidi's examples](https://github.com/erikaheidi/checks-examples) and [GitHub's filter syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#filter-pattern-cheat-sheet).

[MIT license](LICENSE) · [Demo script](DEMO.md)
