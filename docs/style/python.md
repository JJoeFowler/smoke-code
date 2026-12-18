# Python style

This file holds the rules that apply only to Python. The rules that apply in every language, such as how to write documentation, choose names, and structure tests, are in [STYLE.md](../../STYLE.md), and aren't repeated here.

**How to read this guide.** The baseline follows the language's common conventions and the configuration in this repository. Going the extra mile is this project's house standard, meant to keep code, much of it written with AI assistance, easy to review and maintain. It's a choice made here, not a claim about what every project in the language does, and it scales with the change: a one-line fix isn't asked for the documentation a new module needs. Tools enforce only what the guide says they enforce; the rest is for review.

**Where these rules come from.** They're compiled from Python's authoritative guides, [PEP 8](https://peps.python.org/pep-0008/) for style, [PEP 257](https://peps.python.org/pep-0257/) for docstrings, [PEP 484](https://peps.python.org/pep-0484/) and the [typing documentation](https://typing.python.org/) for types, the [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html), and the documentation of [Ruff](https://docs.astral.sh/ruff/), [mypy](https://mypy.readthedocs.io/), and [pytest](https://docs.pytest.org/), and from what well-run projects strive for. Common practice is what most Python code does; best practice is what careful Python engineers aim for. This repository, like all the maintainer's repositories, holds itself to best practice rather than just the common baseline.

The file has two parts. [The baseline](#the-baseline) is the conventions any Python contributor will already recognize. [Going the extra mile](#going-the-extra-mile) is the rules that go further than most projects ask. **Both are required here, and both are checked in review**: "extra mile" means beyond what's usual, not optional.

## The baseline

### Tools

- **[uv](https://docs.astral.sh/uv/)** manages the environment and the development dependencies, locked in `uv.lock`. Always run commands through `uv run --locked`, so everyone uses the same versions.
- **[Ruff](https://docs.astral.sh/ruff/)** formats the code and lints it. Ruff's formatter produces the same layout as Black, the long-standing standard, with one tool instead of two.
- **[mypy](https://mypy.readthedocs.io/)** checks the types.
- **[pytest](https://docs.pytest.org/)** runs the tests. It's the standard test runner for open-source Python, and its plain `assert` statements and fixtures make tests shorter and easier to read than the standard library's `unittest`.
- **Configuration** lives in each package's `pyproject.toml`, never in a separate file per tool.

### Formatting

- **Ruff's formatter decides the layout**, at its default line length of 88 characters. Don't reformat by hand, and don't change the line length. PEP 8 itself suggests 79; 88 is the Black and Ruff default that most formatted projects now use, and it's this project's choice.
- **Four spaces per indentation level**, never tabs ([PEP 8](https://peps.python.org/pep-0008/#indentation)).
- **Imports** go at the top of the module, one per line, in three groups: the standard library, third-party packages, and this package, with Ruff sorting them ([PEP 8](https://peps.python.org/pep-0008/#imports)). This project uses absolute imports, which PEP 8 recommends (it also allows explicit relative ones), and never `from module import *`.
- **Comments and docstrings wrap at the same 88 characters.** The formatter doesn't wrap them, so do it by hand.
- **Strings** are written with f-strings, not `%` or `str.format`, except in logging calls (see [Logging](#logging)).

### Naming

Python's naming conventions come from [PEP 8](https://peps.python.org/pep-0008/#naming-conventions):

| What | Style | Example |
|------|-------|---------|
| Modules and packages | `lower_snake_case` | `number_format.py` |
| Functions, methods, variables, parameters | `lower_snake_case` | `format_fixed_point` |
| Classes, exceptions, type aliases, type variables | `PascalCase` | `EvaluationBudget` |
| Constants | `UPPER_SNAKE_CASE` | `MAXIMUM_NESTING_DEPTH` |
| Internal names | a leading underscore | `_parse_operand` |

- **File names use underscores, never dashes**, because Python's `import` statement can't use a dash.
- **Exception classes end in `Error`**, such as `ConfigSyntaxError` ([PEP 8](https://peps.python.org/pep-0008/#exception-names)).
- **A leading underscore marks anything not meant for use outside its module or class.** A module that's part of the public API lists its public names in `__all__`.
- **Boolean names read as a question**, such as `is_finite` or `has_fraction_digits`.

### Docstrings

- **Use triple double quotes** for every docstring ([PEP 257](https://peps.python.org/pep-0257/)).
- **Follow the Google layout** ([Google Python Style Guide, section 3.8](https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings)): a one-line summary ending in a period, a blank line, then the description, then the sections `Args:`, `Returns:` (or `Yields:` for a generator), `Raises:`, and `Attributes:` where they describe a real contract. Don't add empty sections.
- **The summary line says what the code does** in the imperative or descriptive form, and fits on one line.

### Tests

- **Test files are named `test_<module>.py`**, and test functions `test_<what>_<condition>_<expected result>`. Because Python names already use single underscores between words, connecting words such as `with` and `when` mark where the parts begin.
- **Use plain `assert` statements.** pytest rewrites them to show both sides when they fail.
- **Use pytest's own fixtures** for temporary files (`tmp_path`), environment variables and patching (`monkeypatch`), and captured output (`capsys`, `caplog`), rather than building your own.

## Going the extra mile

### Types: complete and strict

**Every function is fully annotated, and mypy runs in `--strict` mode.** Common practice is to add type hints here and there; strict mode checks that every function has them and catches most places where a type quietly becomes `Any`, such as an untyped call. It can't stop an explicit `Any`, or a library with incomplete types, so the rule below and review cover those. ([mypy: strict mode](https://mypy.readthedocs.io/en/stable/command_line.html#cmdoption-mypy-strict))

- **Annotate every parameter and every return type**, including `-> None`. Without it, mypy treats an unannotated function as unchecked.
- **Never use `Any` as a shortcut.** For a value whose type really is unknown, such as parsed JSON, use `object` and narrow it with `isinstance` before using it, so the checker forces the validation to happen.
- **Validate data from outside at the boundary.** Read JSON or other external input as `object`, check its shape, and convert it to a typed dataclass straight away. The rest of the code then works only with typed values, never with loose dictionaries.
- **Use the typing features of the oldest supported version**, 3.12: `X | None` rather than `Optional[X]`, built-in generics such as `list[str]`, the `type` statement for aliases, and the `def first[T](items: list[T]) -> T` form for generic functions ([PEP 695](https://peps.python.org/pep-0695/)). Mark overriding methods with `@override` ([PEP 698](https://peps.python.org/pep-0698/)) so a renamed base method is caught.
- **Use `Final` for constants and `Literal` for a fixed set of values**, so the checker enforces what the name already promises.
- **Prefer a `Protocol`** to an abstract base class when a function only needs an object with certain methods ([PEP 544](https://peps.python.org/pep-0544/)).
- **A `cast` or `# type: ignore` is a last resort.** A `# type: ignore` names the exact error code, as in `# type: ignore[arg-type]`; a `cast` has no code to name. Either way, a comment beside it says why the checker can't see what's true.

### Data: say what a value is

- **Use a dataclass for a record**, not a dictionary or a tuple, whenever a value has named parts. Make it `frozen=True` unless it really must change, which also stops a misspelled attribute from quietly creating a new one. Add `slots=True` for a class created in large numbers, where it saves memory, unless it's subclassed or needs weak references, which slots complicate. Use `kw_only=True` when the fields are easy to confuse. Other shapes have their place: a `TypedDict` for a dictionary that crosses a boundary as one, such as JSON, and a `NamedTuple` or plain tuple where a position really is the meaning.
- **Use an `Enum` or `StrEnum`** for a closed set of choices, never bare strings scattered through the code.
- **Use plain attributes, not getter and setter methods.** Python's attributes already play the role that properties play in other languages; add a `@property` only when reading the value computes or validates something, and document it like a method.
- **Document every dataclass field and enum member** in the class docstring's `Attributes:` section, with its meaning, units, and valid values.

### Docstrings: the whole contract

The baseline asks for a docstring on every public name ([PEP 257](https://peps.python.org/pep-0257/)). Here, **every module, class, function, method, nested function, and test has one**, private or not, and each passes the implementation test in [STYLE.md](../../STYLE.md#documentation-is-a-specification).

- **The description after the summary carries the contract**, as STYLE.md describes. `Args:` and `Returns:` explain each value's meaning and valid range; the type annotations already give the type, so don't repeat it.
- **`Raises:` lists the errors a caller can expect**, including important ones that pass through from code this function calls, and when each happens.
- **A module docstring** says what the module is responsible for and, when it was ported from another implementation, which source file it corresponds to.
- **A class docstring** says what an instance represents and what stays true about it for its whole life.
- **A constant whose meaning isn't obvious** gets a comment directly above it, or a docstring directly below it, saying what it is, its units, and why it has this value.

### Organizing a module

- **Order a module the same way every time:** the module docstring; imports; constants; type aliases; exceptions; classes and public functions, in the order a reader needs them; then private helpers, each after the first function that uses it.
- **Order a class the same way every time:** class constants, then `__init__`, then properties, then public methods, then private methods, then other special methods such as `__repr__`.
- **Keep each module to one responsibility.** When a module needs a long introduction to explain several unrelated parts, it should be several modules.

### Writing clear Python

- **Prefer a loop to a dense comprehension.** A comprehension is fine for a simple transformation that fits on a line or two; once it has nested loops or conditions that matter, write the loop, so the order of checks is visible ([Google Python Style Guide, section 2.7](https://google.github.io/styleguide/pyguide.html#27-comprehensions--generator-expressions)).
- **Use `match` for structural decisions**, such as handling each kind of token or syntax node, where it's clearer than a chain of `if` and `isinstance`. Don't use it for a simple comparison.
- **Use `zip(..., strict=True)`** whenever the sequences must be the same length, so a mismatch raises an error instead of silently dropping items.
- **Use the walrus operator `:=` sparingly**, and only where it removes real repetition.
- **Explain the idioms a newcomer wouldn't recognize**, such as `nonlocal`, slice assignment (`names[:] = ...`), `else` on a loop, or a regular expression, as [STYLE.md](../../STYLE.md#comments-explain-why) asks.

### Errors

- **Raise specific exceptions.** Define a base exception for the package, such as `ExamplePackageError`, and subclasses for each kind of failure, so callers can catch exactly what they handle.
- **Never use a bare `except:`, and never catch `Exception`** except at a boundary such as a command-line entry point, where the code reports the failure and exits with a documented code. A broad catch hides bugs, including the ones you didn't expect.
- **Chain exceptions explicitly.** When raising a new exception while handling another, write `raise ConfigSyntaxError(...) from value_error`, so the original cause is kept ([PEP 3134](https://peps.python.org/pep-3134/)). Use `from None` only when the original is genuinely irrelevant, and say why.
- **Name a caught exception after its type:** `except ValueError as value_error:`, not `as e`. Common practice uses `e`; a full name makes the handler read as what it handles, as [STYLE.md](../../STYLE.md#names-say-what-things-are) asks.
- **Re-raise with a bare `raise`** to keep the original traceback.
- **Never return an empty result for input that couldn't be read or understood.** Raise an error instead, as [STYLE.md](../../STYLE.md#errors-and-failures) explains.

### Resources and files

- **Use `with` for everything that must be closed**: files, locks, temporary directories, and network connections. Document who owns a resource when a function hands one back to its caller.
- **Use `pathlib.Path`** for file paths, never string concatenation or `os.path`.
- **Always name the encoding** when reading or writing text: `path.read_text(encoding="utf-8")`. Without it, Python uses the platform's default, which differs between Windows and Linux.
- **Use timezone-aware times.** A `datetime` without a time zone is ambiguous; use `datetime.now(tz=UTC)`, never `datetime.utcnow()`.

### Logging

- **Get a logger per module** with `logging.getLogger(__name__)`, and never use `print` for diagnostics in library code.
- **A library never configures logging.** Setting handlers or levels is the application's decision; a library at most adds a `NullHandler` ([Python logging HOWTO](https://docs.python.org/3/howto/logging.html#configuring-logging-for-a-library)).
- **Pass values as arguments, not as an f-string**: `logger.debug("parsed %d tokens", token_count)`. The message is then formatted only if it's actually logged, and log tools can group messages by their template. This is the one place `%` formatting is right.

### Command-line tools

- **Use `argparse`**, with help text for every option.
- **Put the work in `main(arguments: list[str] | None = None) -> int`**, and end the script with `if __name__ == "__main__": raise SystemExit(main())`, so tests can call `main` directly.
- **Document every exit code**, and keep results on standard output and diagnostics on standard error.

### Concurrency

- **Use threads or `asyncio` only when there's a measured need.** Simple sequential code is easier to get right.
- **In `async` code, never call anything that blocks**, such as `time.sleep` or synchronous file or network access. Use `asyncio.TaskGroup` to run tasks together, and `asyncio.timeout` for time limits.
- **Never swallow `asyncio.CancelledError`.** If you catch it to clean up, re-raise it, so cancellation still reaches the caller.

### Tests

The rules for what a test checks and how it's documented are in [STYLE.md](../../STYLE.md#tests). In Python:

- **Give every parametrized case an id** with `pytest.param(..., id="exact-halfway-value")`, so each shows by name in the results.
- **When an exception is the expected result**, use `pytest.raises(ConfigSyntaxError, match="...")` as the "Act and Assert" section. `pytest.raises` also accepts subclasses, so when the contract names the exact type, also check `type(raised.value) is ConfigSyntaxError`.
- **Restore shared state with `monkeypatch`**, which undoes every change after the test, rather than setting and resetting by hand.
- **Control time by passing a clock in.** Give time-dependent code a parameter for the current time or a clock function, and pass a fixed one in tests.
- **Compare floating-point values exactly** unless the behavior allows approximation. Where it does, use `pytest.approx` or `math.isclose` with a stated tolerance and a comment saying why.
- **Document fixtures like functions.** A fixture's docstring says what it provides, its scope, and what it cleans up.
- **Mark a library-bug canary with `pytest.mark.xfail(strict=True)`** and a link to the library's issue, as [STYLE.md](../../STYLE.md#before-anything-else-keep-it-simple) describes. When an upgrade fixes the bug, the canary starts passing, and `strict=True` turns that into a failure that says the workaround can go.
- **Check the comments' layout.** The [check-test-comments](https://github.com/JJoeFowler/python-text-tools/tree/main/check-test-comments) tool from python-text-tools checks that every test has its Arrange, Act, and Assert comments, in order, each with words on its label line and a statement under it. The template doesn't run it yet: a project that wants it enforced adds it to its own checks and CI job, and until then review checks the layout. It can't tell whether a comment explains anything; review does.
- **Measure coverage with branches.** Run [coverage.py](https://coverage.readthedocs.io/) with `branch = true`, which reports conditions that never went both ways, not only lines that never ran. Use it to find gaps, as [STYLE.md](../../STYLE.md#evidence) describes.

### Linting

Ruff's lint rules catch much of the extra mile automatically. Beyond its defaults, each package enables these rule families in `pyproject.toml`:

- **pycodestyle, Pyflakes, and isort** (`E`, `W`, `F`, `I`): PEP 8 layout, unused names, and import order;
- **pep8-naming** (`N`): the naming conventions above;
- **pydocstyle** (`D`), with the Google convention: docstring layout and missing docstrings;
- **pyupgrade** (`UP`): the modern syntax of the oldest supported version;
- **flake8-bugbear** (`B`) and **Ruff's own rules** (`RUF`): likely bugs;
- **flake8-bandit** (`S`): security problems;
- **flake8-blind-except** (`BLE`) and **tryceratops** (`TRY`): broad catches and lost exception chains;
- **flake8-logging-format** (`G`): f-strings in logging calls;
- **flake8-use-pathlib** (`PTH`) and **flake8-datetimez** (`DTZ`): string paths and timezone-naive times;
- **flake8-pytest-style** (`PT`): consistent pytest usage.

A `# noqa` names the exact rule, as in `# noqa: S101`, and a comment beside it says why.

### What the checks catch, and what review catches

- **The checks catch:** formatting, the lint rules above, missing public docstrings and their layout, complete and consistent types, the tests, and the layout of every test's Arrange, Act, and Assert comments.
- **Review catches the rest:** whether every private and nested function is documented, whether each docstring passes the implementation test, whether names say what values are, and whether each test's comments actually explain it. Ruff's docstring-matching (`DOC`) rules aren't used: they're still in preview, and one of them forbids documenting exceptions that pass through from called code, which this standard asks for.
