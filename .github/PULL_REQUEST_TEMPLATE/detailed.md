<!--
This is the detailed template, for substantial changes and for every pull request an AI assistant prepares. For a small change, the shorter default template is enough. How to fill this in: each section below says what it's for and shows a short example, in comments like this one. Comments don't show once the pull request is posted, so you can leave them or delete them.

The description is a handoff to someone who hasn't seen your work: a reviewer now, or an AI assistant months from now. From it alone, they should understand what changed, why, how it works, and what still needs checking.

These rules apply to every section:
- Write each paragraph as one long line, never wrapped. Lists, code blocks, and tables keep their structure.
- Fill in every section. If one doesn't apply, write "Not applicable" and why in a few words; that's normal for sections a change doesn't touch. If something is still open, write "TBD", what's missing, and who will resolve it.
- Tick the type, part, and platform boxes for whatever applies, and leave the rest; they need no explanation. Tick an acceptance, testing, safety, or author box only when it's actually true for the revision you describe, and say briefly why any of those is left unticked.
-->

# 🚀 Pull Request

## 📋 Summary

<!--
What this pull request does and why it matters, in two to four sentences, for someone deciding whether to read the rest. Describe the effect, not the files.

Example: Fixes how the Python package rounds a number exactly halfway between two results, such as 0.125 to two places. It gave "0.12" and now gives "0.13", as the TypeScript package already does through JavaScript's toFixed, so both packages label the same chart the same way.
-->

## 🧩 Related Work

- **Issue(s):** <!-- "Closes #12" for an issue this pull request resolves (GitHub closes it on merge), "Related to #12" for one it only touches, or "None". -->
- **Related pull requests:** <!-- Earlier or follow-up pull requests this one depends on or leads to, or "None". -->

## 🔍 Details

<!-- Tick every type that applies, and every part of the repository the change touches. -->

- **Type of change:**
  - [ ] `feat`: new capability
  - [ ] `fix`: bug fix
  - [ ] `test`: tests only
  - [ ] `docs`: documentation
  - [ ] `style`: formatting only, no change in meaning
  - [ ] `refactor`: restructuring with no change in behavior
  - [ ] `perf`: speed or memory
  - [ ] `build` / `ci` / `chore`: environment, automation, housekeeping
  - [ ] `revert`: undoes an earlier change (name the commit under Why)
  - [ ] ⚠️ **Breaking change** (explain under Additional Notes)

- **Parts affected:**
  - [ ] `docs/`: the repository's documentation and style guides
  - [ ] `python/`
  - [ ] `typescript/`
  - [ ] `tools/`: the repository's development tools
  - [ ] CI, release, or repository configuration, including `.editorconfig`

- **Output:**
  - [ ] This changes what the project outputs for some input. If ticked, say what now comes out differently under Additional Notes.

## ❓ Why

<!--
The problem or need behind the change, with the context a reader needs to understand it. For a bug fix, the root cause: what went wrong, under what conditions, and why. For a new feature, who needs it and what they can't do without it. Don't describe the code yet; the next two sections do that.

Example: A pie chart with slices of 12.5% and 87.5% was labeled "12%" and "88%" by the Python package but "13%" and "88%" by the TypeScript package. (Each label is rounded on its own, so the TypeScript labels add up to 101%; that's expected.) The cause: the Python code used round(), which sends a value exactly halfway to the even neighbor, while JavaScript's toFixed, which the TypeScript package calls, rounds it away from zero. The two packages are meant to draw identical charts.
-->

## 🛠️ What Changed

<!--
What is different after this pull request, one bullet per file or behavior, saying what that part now does. A reviewer uses this as a map of the diff, so describe results here and leave the mechanics for How It Works.

Example:
- python/src/example_charts/number_format.py: to_fixed rounds a halfway value away from zero, as toFixed does.
- python/tests/test_number_format_to_fixed.py (new): 24 halfway cases, with expected results worked out by hand.
- cases/to-fixed-cases.json: the same cases added to the shared file both packages test against. It's in a top-level folder of its own, so a change to it runs both languages' checks.
-->

## ⚙️ How It Works

<!--
How the change does what it does, in enough detail for a reviewer to check it against the diff: the approach, the key functions or steps, and how edge cases are handled. Someone who reads this first should be able to predict what the code looks like.

Example: to_fixed now formats with Python's decimal module. It converts the float to its exact decimal value and rounds that with ROUND_HALF_UP, which sends a tie away from zero. Using the exact value matters: 1.005 is stored as slightly less than 1.005, so it still becomes "1.00", just as toFixed gives, and only values that are truly halfway round up. This matches toFixed for the finite, ordinary-sized numbers the cases cover; very large numbers and negative zero are out of scope, as below.
-->

## 🤔 Why This Approach

<!--
The decisions behind the design: what else you considered, why it lost, and what you deliberately left out. This is what stops a later reader from "fixing" a choice that was made on purpose.

Example: Adding 0.5 and rounding down is shorter, but it's wrong for negative numbers and for values like 1.005 that aren't exactly halfway in binary. Formatting with "%.2f" breaks ties toward even, like round(). The decimal module is in the standard library, so this adds no dependency. Left out: very large numbers, which toFixed writes in exponent form; that's issue #31.
-->

## 📁 Files Changed

<!--
Every file this pull request adds, changes, deletes, or renames, one per line, with Git's status letter: A added, M modified, D deleted, R renamed. `git diff --name-status origin/main...HEAD` prints this list, after `git fetch origin` (working in a fork, where `origin` is your fork, use `upstream` for the main repository in both commands); for a rename it prints a similarity score and the two paths separated by a tab, such as "R100", which you can write as "R  old/path -> new/path". Keep the list in the code block below so the letters and paths line up, replacing the placeholder line.

Example:
M  cases/to-fixed-cases.json
M  python/src/example_charts/number_format.py
A  python/tests/test_number_format_to_fixed.py
-->

```text
Replace this line with the list of files.
```

## ✅ Acceptance Criteria

<!--
The conditions that must all be true for this work to be finished, each specific enough that someone else could check it. "It works" isn't a criterion; "to_fixed(0.125, 2) returns "0.13"" is. Tick each one only when it's met.

Example:
- [ ] to_fixed(0.125, 2) returns "0.13", and to_fixed(-0.125, 2) returns "-0.13".
- [ ] to_fixed(1.005, 2) still returns "1.00".
- [ ] Every case in to-fixed-cases.json gives the same result in both packages.
-->

- [ ] <!-- Replace with your first criterion, and add one line per criterion. -->

## 🧪 Testing

<!--
Which exact code you tested, so a reviewer knows your results apply to what they're reading:
- Reviewed head SHA: the last commit on your branch (`git rev-parse HEAD`).
- Reviewed base SHA: the commit main points to now, which the pull request merges into: after `git fetch origin`, `git rev-parse origin/main` (`upstream` in place of `origin` when working in a fork), or the base commit GitHub shows for the pull request. (Where your branch started, `git merge-base origin/main HEAD`, is a different commit once main has moved.)
- Tested commit or combined tree SHA: what you ran the checks on, and which kind it is. Usually that's the head commit. If you tested your branch combined with the latest main, give that merge commit's SHA, or its tree's (`git rev-parse HEAD^{tree}` on the merge), and say which. GitHub's own CI runs on a merge it makes itself, so its link covers that.
- CI run link(s): the Actions run for this pull request, once it has run. Don't tick "all checks passed" before it has.
-->

- **Reviewed head SHA:**
- **Reviewed base SHA:**
- **Tested commit or combined tree SHA:**
- **CI run link(s), if any:**

**Checks** (tick only after the command actually ran and passed on the revision identified above; leave a part's checks unticked, and say so, if the change doesn't affect it; during the approved setup phase, name each check that can't run yet and say why; CONTRIBUTING.md, "Running the checks", has the exact commands):

- [ ] `all checks` passed in CI
- [ ] Markdown: `tools/markdown/check_markdown.py` passes, so every tracked Markdown file is unwrapped, has no trailing spaces, and has no broken relative link
- [ ] Repository tools, in `tools/`: Ruff, mypy, and pytest
- [ ] Python, in `python/`: `ruff format --check`, `ruff check`, `mypy --strict`, and `pytest`
- [ ] TypeScript, in `typescript/`: `npm run check`

**Test cases performed:**

<!--
What you actually tested beyond the checks above, how, and what happened, including failures you fixed and tests you skipped. Never list a test that didn't happen.

Example:
- Ran the 24 new halfway cases before the fix: 9 failed, as expected. After it, all pass.
- Rendered the example pie chart with both packages and compared the SVG files: identical, with labels "13%" and "88%".
-->

- [ ] <!-- Replace with your first test case, and add one line per case. -->

**Platforms tested:**

- [ ] Windows
- [ ] Linux
- [ ] macOS
- **Language and runtime version(s):** <!-- e.g. Python 3.12.13 and 3.14.2, or "Not applicable" for a change to Markdown only -->

**Validation still needed:**

<!-- What hasn't been tested yet, and why, such as a platform you don't have or a case that needs real data. Write "None" only if that's truly the case. Example: Not run on macOS; CI covers Linux and Windows only. -->

## 🔐 Security and Safety

<!-- Tick each box only after checking it for this revision. If one can't apply, leave it unticked and say why under Additional Notes. -->

- [ ] Every outgoing commit's file changes (including content added and later removed), author, committer, message, and trailers, and this description and its attachments, were checked for secrets, private data, personal email addresses, and private paths.
- [ ] No new runtime dependency, network access, or file access, or it's documented and the maintainer has approved it.
- [ ] No new development dependency, or each one is named with its reason and license, meets the license rules in CONTRIBUTING.md, and its lockfile change was approved.
- [ ] The change keeps every promise in SECURITY.md, and comes with tests showing that misuse is refused where it adds a way to reach something. If it can't affect them, leave this unticked and say so.
- [ ] Workflows keep actions pinned to commit SHAs and permissions read-only unless a job needs more. If no workflow changed, leave this unticked and say so.

## ⚠️ Risks

<!-- What could go wrong after this is merged, how likely it is, and how someone would notice. Write "None known" if so. Example: Low. A chart whose labels relied on the old rounding will show some values one higher in the last digit; that's the intended change, and the changelog says so. -->

## 📎 Additional Notes

<!-- Anything else a reviewer should know: for a breaking change, what users must do; follow-up work; open questions for the maintainer; and why any box above is left unticked. Example: Follow-up: issue #31, large numbers in exponent form. -->

## ✍️ Author Checklist

<!-- Tick each item once you've done it for the revision under review; explain anything left unticked. CONTRIBUTING.md, "Working through a change", says why each matters. -->

- [ ] I read my own diff from top to bottom once, fixed what I found, and then went through this checklist.
- [ ] If I changed code:
  - [ ] Every new or changed module, type, function, test, fixture, and helper is documented to STYLE.md's standard, and every docstring still matches its code.
  - [ ] Names say what each value is, constants sit at the right scope, and no existing helper already did what I wrote.
  - [ ] Each new or changed test explains its Arrange, Act, and Assert, and checks expected values worked out independently of the code.
  - [ ] No test was deleted, skipped, or weakened to make it pass.
- [ ] Every check for each part I touched ran on this revision, with no warnings left; any suppression is narrow and explained.
- [ ] Markdown I wrote has one line per paragraph, and lines that must stay separate end with a backslash (`\`), never two spaces, with none on the last line, so unwrap-markdown `--check` makes no unintended joins.
- [ ] The Testing section above reports what actually ran, including failures I fixed and anything I couldn't run.

