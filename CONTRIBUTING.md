# Contributing to smoke-code

Thanks for your interest in smoke-code! Bug reports, questions, ideas, and pull requests are all welcome. This page starts with the quick path for a small fix. Everything after that is detail you only need for a bigger change.

## Making a small fix

A typo, a broken link, a wrong command in the documentation, or a small bug with an obvious fix needs no issue and no approval first:

1. **Edit the file.** For a fix to documentation, the pencil icon on the file's page on GitHub is enough: GitHub makes the fork and the branch for you. For code, fork the repository and work on a branch, as [Your first pull request](#your-first-pull-request) shows.
2. **Open a pull request**, and fill in the short template that appears. A sentence or two on what changed and why is plenty.
3. **Let CI check it.** Every pull request runs the checks automatically. Run them yourself first if you can. If you can't install the tools, say so in the pull request, and the maintainer will help with anything that fails. The checks must pass before the change is merged, but you don't have to get them there alone.

What a small fix needs, and what it doesn't:

- **Tests** are needed when the change alters behavior, as a bug fix does. A change to prose alone needs none.
- **Markdown** is written with each paragraph on one line, never wrapped, which CI checks.
- **The commit message** can be a clear one-line subject, such as `docs: fix a typo in the install steps`. The maintainer may squash a small contribution when merging and write the full message, keeping you as the author. If an AI assistant made a real contribution to the change, name it in the pull request, and the maintainer keeps the credit in that message.
- **Don't add new warnings.** If a check reports a problem that was already there and has nothing to do with your change, mention it in the pull request instead of fixing it there.

For a fix to prose, you can stop here. For a small code fix, read the README in the language's folder and its guide in [docs/style/](docs/style/), add a test that shows the fix, and run [the checks](#running-the-checks) for that language if you can; the maintainer can help if you can't. Either way, you can skip the full [commit message guide](COMMIT_MESSAGE_GUIDE.md) and the detailed pull request template. Those are for larger changes, such as a new feature, a design change, or anything that touches CI or security, and for commit messages and pull requests an AI assistant writes: [AGENTS.md](AGENTS.md) asks assistants for the full format. If an assistant helped with a change you're writing up yourself, the short template is fine; say which assistant in the pull request.

Two things apply to every contribution, however small:

- **Everything here is public.** Never paste anything personal, including the text of a private conversation, into an issue, a file, or a commit.
- **Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).**

## Larger changes: what matters most

- **Each kind of code lives in its own folder**, and a change in behavior comes with tests (see [Repository layout](#repository-layout)).
- **Commit messages explain why, not just what.** The format is in the [commit message guide](COMMIT_MESSAGE_GUIDE.md).
- **Discuss it first.** Open an issue before starting a larger change, so you don't spend time on something that might not fit.

## Asking questions and reporting problems

Use [GitHub Issues](https://github.com/JJoeFowler/smoke-code/issues); [SUPPORT.md](SUPPORT.md) says which form fits which kind of question. Please report security problems privately, as [SECURITY.md](SECURITY.md) describes, never in a public issue.

## Your first pull request

1. **Fork the repository and make a branch.** Replace `YOUR-GITHUB-ACCOUNT` with your GitHub account name:

   ```bash
   git clone https://github.com/YOUR-GITHUB-ACCOUNT/smoke-code.git
   cd smoke-code
   git remote add upstream https://github.com/JJoeFowler/smoke-code.git
   git fetch upstream
   git switch -c fix/short-description upstream/main
   ```

   Name the branch with the kind of change, a slash, and a short description, as in `fix/short-description`, and start it from the latest `upstream/main`.
2. **Make your change, with tests for any change in behavior.** Put each file in the folder it belongs in (see [Repository layout](#repository-layout)).
3. **Run the checks** for every part your change affects (see [Running the checks](#running-the-checks)). If you can't run one, say which in the pull request; CI runs them all.
4. **Write your commit messages.** For a substantial change, follow the [commit message guide](COMMIT_MESSAGE_GUIDE.md): such pull requests are normally rebase-merged, so each of your commits lands on `main` as it is, and each one needs a full message explaining why the change was made and how it works. For a small fix, a clear subject line is enough, and the maintainer may squash it and write the full message.
5. **Push the branch to your fork and open a pull request** into `main`, filling in the pull request template. The default template is short and fits most changes; a substantial change, such as a new feature or a design change, uses the detailed one in `.github/PULL_REQUEST_TEMPLATE/detailed.md`. To get it, add `template=detailed.md` to the address of the page you open the pull request on, after a `?`, or after an `&` if the address already has a `?`; or copy the file's contents into the description.

The maintainer reviews every pull request. `main` is protected, so nothing is committed to it directly, and a release is a version tag on `main`. The details of merging and releasing are in the [commit message guide](COMMIT_MESSAGE_GUIDE.md#branches-and-pull-requests).

## Repository layout

Every repository made from the maintainer's template has the same top-level folders, with each kind of content in its own, and a folder for each language it uses:

| Folder | What goes in it |
|--------|-----------------|
| `docs/` | The repository's own documentation, such as how-to guides, and the style guides every repository shares, in `docs/style/`. |
| `python/` | The Python project, with its `pyproject.toml` and `uv.lock`. |
| `typescript/` | The TypeScript project, with its `package.json` and `package-lock.json`. |
| `tools/` | The repository's own development tools: the Markdown check and the script that decides which CI jobs run. |

The governance files, such as this one, the README, and the commit message guide, stay at the root, where GitHub looks for them.

A language's folder holds nothing but a short README until its project is added. Once the language's project and its required configuration are in place, CI starts running that language's checks; [A language's first project](#a-languages-first-project) says what the pull request that adds it must show.

### Adding a language

Only the languages a repository uses have a folder, a style guide, CI jobs, and, for C#, its settings and tools; the others aren't there. To add one, update from the template with a new answer that lists **every** language the repository should have, the ones it has now and the new one, at the template release it's already on, so nothing else changes in the same update. The release is the `_commit` value in `.copier-answers.yml`, written below as `<current-tag>`. Do it on a branch from a clean checkout, then review and commit the result like any other change.

This repository has `python` and `typescript`. To add `csharp`, for example, in Bash:

```bash
uvx copier@9.19.1 update --defaults --vcs-ref <current-tag> --data 'languages=["python", "typescript", "csharp"]'
```

PowerShell passes the quotes differently, so there, or anywhere quoting gets awkward, put the answer in a file instead. Create `.local/new-languages.yml`, in the ignored `.local/` folder so the checkout stays clean, holding this one line:

```yaml
languages: ["python", "typescript", "csharp"]
```

Then run:

```bash
uvx copier@9.19.1 update --defaults --vcs-ref <current-tag> --data-file .local/new-languages.yml
```

The languages are `python`, `typescript`, `csharp`, and `powershell`. The update adds the new language's folder, guide, and CI job, and records the answer in `.copier-answers.yml`, so later updates keep it; check that file's `languages` before committing. Adding a language needs the maintainer's approval, like any change to the repository's structure.

**Languages can only be added, never removed, and the kind and the license never change.** CI enforces this: it compares the answers in `.copier-answers.yml` with the ones on `main`, and fails if a language is gone, if the kind or the license changed, or if a language's whole project was deleted. An update with a language left out of the answer would otherwise delete its CI job while its code stayed, untested. If a repository really must drop a language, change its kind, or change its license, that's a migration to plan with the maintainer, never an ordinary update, and changing a license never takes back rights already granted.

### A language's first project

A language's folder holds only a placeholder README until its first project is added. The pull request that adds it is where the language's checks run for the first time, so it must show them working:

- **Everything the checks need is in it**: the manifest and lockfile, the configuration the language's guide in `docs/style/` requires, and at least one real test. CI's first job fails when a required file is missing; the language's job then checks that the configuration works and the tests pass.
- **It reads only what it may.** Its build configuration, package metadata, fixtures, and tests follow [What a project may read](#what-a-project-may-read): nothing from another language's folder, and no Markdown outside its own folder, so its own README sits in its folder. If it really needs another project's files or shared Markdown, change `tools/ci/decide_jobs.py` and its tests to say so, in the same pull request.
- **The language's CI job ran and passed** on the pull request, on every system in its matrix, with at least one test actually passing on each.
- **The checks can fail.** Before merging, show once, in a throwaway commit or a draft pull request, that a failing test and a lint warning each turn the job red.
- **Its ecosystem is added to `.github/dependabot.yml`**, with a weekly schedule and a group for minor and patch updates like the existing entries, so its dependencies get update proposals in one weekly pull request.

### What a project may read

CI runs a language's checks when a change touches that language's folder, or any file outside the language folders that isn't Markdown. For that to be safe, a project follows one rule: **its build and tests read only its own folder and shared files outside the language folders, never another language's folder, and never Markdown outside its own folder.** Data that two languages share, such as test cases, lives in a top-level folder of its own, such as `cases/`, where a change runs every language.

## Running the checks

Every pull request runs the checks in `.github/workflows/ci.yml` and reports one combined result, `all checks`. The Markdown and tools checks run on every change; a language's checks run once its project is in place, when a change could affect it. These are the same commands CI runs, to run yourself before opening a pull request if you can. They need [uv](https://docs.astral.sh/uv/getting-started/installation/), which installs Python and the tools for you, and Git; each language adds its own tools. If you can't run a check, say which in the pull request.

**Markdown**, on every change. One script checks every tracked Markdown file, meaning every file Git tracks whose name ends in `.md`: that its paragraphs are unwrapped, with python-text-tools' [unwrap-markdown](https://github.com/JJoeFowler/python-text-tools/tree/main/unwrap-markdown); that no line outside a code block ends in spaces; and that its relative links and anchors resolve. Files listed in `.unwrapignore` are exempt from the first two, never from the links. Get unwrap-markdown once, at the commit CI uses, then run the script from the repository root; the same commands work in Bash and PowerShell:

```bash
git clone https://github.com/JJoeFowler/python-text-tools.git ../python-text-tools
git -C ../python-text-tools checkout 39a89044349b92ba962331c81e05d97fecdb14b9  # v0.2.0, the commit CI uses
uv run --locked --no-dev --project tools python tools/markdown/check_markdown.py --unwrap-markdown ../python-text-tools/unwrap-markdown/src/unwrap_markdown.py
```

Only tracked files are checked, so `git add` a new file before checking it. To fix lines unwrap-markdown reports, run it with `--write` on the files it names, review the result, and commit it. To check only the links and trailing spaces, without unwrap-markdown, pass `--skip-unwrap` in place of `--unwrap-markdown` and its path. [Documentation, Markdown, and line endings](#documentation-markdown-and-line-endings) explains the check, and what to do when lines must stay separate.

**The repository's tools**, in `tools/`, on every change. Starting from the repository root:

```bash
cd tools
uv sync --locked
uv run --locked ruff format --check .
uv run --locked ruff check .
uv run --locked mypy .
uv run --locked pytest
cd ..
```

**Each language**, once its project is in place:

```bash
# Python, in python/, with uv
uv sync --locked
uv run --locked ruff format --check .
uv run --locked ruff check .
uv run --locked mypy --strict .
uv run --locked pytest

# TypeScript, in typescript/, with Node.js; "check" runs tsc, ESLint, Prettier's check, and Vitest
npm ci
npm run check
```

All checks must pass before a pull request is merged; a required check is never excused as "not applicable". In a substantial pull request, say which revision you tested, on which operating system, and with which language versions. If a command says a lockfile is out of date, stop rather than regenerating it: changing a lockfile changes the dependencies, which needs the maintainer's approval like any other change.

Until a project and its tests are in place, its checks can't run. Report each as not yet available, with the reason, never as passed.

## Working through a change

These habits save the most time, and they're what the pull request templates' checklists ask you to confirm:

- **When a check fails, read the first error before retrying.** Most failures have one cause, and the first message usually names it; rerunning unchanged rarely helps.
- **Rerun what your fix affects.** After a behavior fix, rerun the tests that exercise it; after a change to configuration or dependencies, rerun the checks that read it; and before opening the pull request, run the checks for each part you touched if you can. If you can't, say what didn't run and let CI check it; the required checks must pass before merging.
- **Review your own diff once, then go through the checklist once.** Read the actual diff from top to bottom and follow the changed code or text far enough to catch mistakes; fix what you find; then go through the checklist in the pull request template. If the checklist turns up a problem, fix it and recheck what the fix affects.
- **Leave no new warnings.** Fix each warning your change causes at its source; a suppression is a last resort, as narrow as possible, with a comment saying why. A warning that was already there and is unrelated to your change is the maintainer's to deal with: mention it in the pull request rather than widening your change to fix it.
- **Report honestly.** In the pull request, say what ran and passed, what failed and how you fixed it, and anything you couldn't run and why. A skipped or blocked check is never reported as a pass.

## Code style

The code is written mostly by AI assistants and reviewed by a person, so it's held to a higher standard of documentation than most projects: every docstring is a specification, comments explain why, names say exactly what a value is, and tests are named for what they check, follow Arrange-Act-Assert with every step explained, and check independently worked-out results. [STYLE.md](STYLE.md) is the full standard for every language, and explains the reasons. The rules for each language this repository uses are in [docs/style/](docs/style/): [Python](docs/style/python.md), [TypeScript](docs/style/typescript.md), with [Content](docs/style/content.md) for the writing in `content/` and the Markdown rules every file follows. Please read STYLE.md and the file for your language before writing code here.

## Content

This repository has no `content/` folder, and can't gain one: `content/` belongs to documentation repositories, and CI fails if a code repository has it. Its documentation is in `docs/` and the READMEs, and [Content style](docs/style/content.md) has the Markdown rules every file follows.

## This repository

> **Fill this in for each repository**, then delete this note: anything a contributor must know about this project in particular, such as parts that must stay in step, files that are generated and never edited by hand, data that must stay private, and the project's own policy on runtime dependencies. If there's nothing beyond the general rules, write "Nothing beyond the general rules above."

## Licenses

The rules depend on how a dependency reaches the people who use what this repository publishes, because the licenses that bind them are the ones on what they receive or must install. There are three kinds:

1. **Distributed**: code or assets copied, vendored, or bundled into anything the repository publishes, such as a package or a built file.
2. **Required at install or run time**: everything a user's package manager installs alongside a published package, including the dependencies of those dependencies, and any library, service, or SDK the published code needs in order to run.
3. **Development-only**: what's used only to build, test, check, and release, and never reaches a user, such as compilers, linters, analyzers, formatters, test frameworks, and CI actions.

For the first two kinds, MIT, BSD, ISC, or a similar permissive license is preferred, and Apache 2.0 is accepted, with its license and any NOTICE file kept as it requires. Every other license needs the maintainer's approval, the weak copyleft licenses such as the MPL, EPL, and CDDL included, and the GPL, LGPL, and AGPL, and any source-available license, are never allowed.

For development-only tools, any license approved by the [Open Source Initiative](https://opensource.org/licenses) is fine, Apache 2.0 and the MPL included. Two kinds of tool that aren't open source are also accepted, each only with the maintainer's approval:

- a free-to-use **source-available** analysis tool that runs at build time, such as SonarAnalyzer; and
- a free or commercial **proprietary** tool, such as ReSharper or JetBrains' CleanupCode command-line tool.

A tool is development-only when its terms put no obligations on what's published. Most code generators qualify, because their license doesn't reach their output; one that copies its own code into the output, or an SDK that ships a runtime component, is judged as distributed or required at run time instead. Before asking for any tool, check that its terms allow how it's used here, including in CI and by AI assistants. And no required check may depend on a paid tool or an account: a proprietary tool can make work easier, but every required check must run with free tools, so anyone can contribute.

When a pull request adds a dependency, list it, and the dependencies it brings with it, under the kind each one is: distributed, required at install or run time, or development-only. Say why it was chosen. `uv tree` and `npm ls` show the whole dependency graph; they don't reliably show licenses, so check the license and any NOTICE file of the exact versions selected. Ask the maintainer before adding anything outside the preferred licenses.

Prefer a well-established, actively maintained library to writing your own version of something it already does well.

## Documentation, Markdown, and line endings

- Write each ordinary Markdown paragraph as a **single unwrapped line**, including paragraphs inside list items, and keep the structure of lists, code blocks, and tables. Don't hard-wrap Markdown at a fixed width.
- **If lines must stay separate, end each one except the last with a backslash (`\`).** Lines with no blank line between them are one paragraph in Markdown, so a stack of lines such as `**Term:** phrase` already displays as one run-on line, and unwrap-markdown joins it in the source too. Never use two trailing spaces for a line break: they're invisible, and the `.editorconfig` trims them. [Content style](docs/style/content.md#lines-that-must-stay-separate-end-with-a-backslash) has examples, and the other forms, such as a list, that fit some content better.
- **CI enforces this for every tracked Markdown file**, by running unwrap-markdown with `--check` and failing any line outside a code block that ends in spaces (see [Running the checks](#running-the-checks)); [Content style](docs/style/content.md#paragraphs-are-one-line) says exactly what's covered. Prose, above all in `content/`, is reviewed with word-level diffs, such as `git diff --word-diff` or `--color-words`, which are far less noisy when each paragraph is one line.
- **A file whose lines must never be joined**, such as text copied verbatim from elsewhere, a generated file, or a test fixture whose exact bytes matter, is listed in `.unwrapignore`, the list of Markdown files exempt from the unwrap check, in `.gitignore`'s format, with a comment above each pattern saying why. CI refuses a pattern without a reason, and one that matches nothing. Adding to the list needs the maintainer's approval like any other change.
- Commit message bodies are the exception: they're plain text wrapped at about 80 columns.
- Text files are UTF-8 with LF line endings, in the repository and in every checkout, on every operating system: `.gitattributes` sets that, so diffs show only real changes. Windows batch files are the one exception, with CRLF. Never reformat test fixtures or data files whose exact bytes matter; `.gitattributes` and `.editorconfig` both leave files under a `tests/fixtures/` folder exactly as they are.

## Privacy

This is a public repository, and everything pushed to it stays visible, including commit metadata. Deleting something in a later commit doesn't remove it from the earlier one.

- Before committing, set the name and email you want public. To keep your email private, use your GitHub-provided noreply address: `git config --local user.name "Your Public Name"` and `git config --local user.email "YOUR-NOREPLY-ADDRESS"`.
- Don't include credentials, personal email addresses, private paths, employer or customer data, or private conversation transcripts. Use made-up examples.
- Keep scratch files, private inputs, and notes in `.local/`, which Git ignores, or outside the repository, and never force-add them. Check `git status --short` and `git diff --cached` before every commit.

The [commit message guide](COMMIT_MESSAGE_GUIDE.md#privacy-before-pushing) has the full checks the maintainer runs before pushing.

## Working with AI assistants

AI assistants are welcome, and follow the same rules as everyone else. Every commit made with one ends with a `Co-Authored-By` trailer naming it, as the [commit message guide](COMMIT_MESSAGE_GUIDE.md#the-ai-trailer) shows. [AGENTS.md](AGENTS.md) is written for them.

An assistant working in your own fork for you can commit, push, and open pull requests without asking the maintainer. An assistant working directly in this repository on the maintainer's behalf needs his explicit approval for each commit, push, pull request, merge, tag, and release, as [Approval comes first](COMMIT_MESSAGE_GUIDE.md#approval-comes-first) describes, and follows [AGENTS_MAINTAINER.md](AGENTS_MAINTAINER.md).

## Updates from the template

This repository was made from the maintainer's repository template with [Copier](https://copier.readthedocs.io/), and `.copier-answers.yml` records which template version it's at. The shared files, such as this one, the style guides, and the commit message guide, are kept up to date by the maintainer with `copier update`, in an ordinary pull request (see [Updating from the template](COMMIT_MESSAGE_GUIDE.md#updating-from-the-template)). Never edit `.copier-answers.yml` by hand. A change that would help every repository belongs in the template; open an issue there rather than changing a shared file here.
