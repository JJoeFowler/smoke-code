# TypeScript style

This file holds the rules that apply only to TypeScript. The rules that apply in every language, such as how to write documentation, choose names, and structure tests, are in [STYLE.md](../../STYLE.md), and aren't repeated here.

**How to read this guide.** The baseline follows the language's common conventions and the configuration in this repository. Going the extra mile is this project's house standard, meant to keep code, much of it written with AI assistance, easy to review and maintain. It's a choice made here, not a claim about what every project in the language does, and it scales with the change: a one-line fix isn't asked for the documentation a new module needs. Tools enforce only what the guide says they enforce; the rest is for review.

**Where these rules come from.** They're compiled from TypeScript's authoritative guides, the [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) and [TSConfig reference](https://www.typescriptlang.org/tsconfig/), [TSDoc](https://tsdoc.org/) for doc comments, [typescript-eslint](https://typescript-eslint.io/)'s strict configurations, the [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html), and the documentation of [Prettier](https://prettier.io/docs/) and [Vitest](https://vitest.dev/), and from what well-run projects strive for. Common practice is what most TypeScript code does; best practice is what careful TypeScript engineers aim for. This repository, like all the maintainer's repositories, holds itself to best practice rather than just the common baseline.

The file has two parts. [The baseline](#the-baseline) is the conventions any TypeScript contributor will already recognize. [Going the extra mile](#going-the-extra-mile) is the rules that go further than most projects ask. **Both are required here, and both are checked in review**: "extra mile" means beyond what's usual, not optional.

## The baseline

### Tools

- **npm** manages the development dependencies, locked in `package-lock.json`. Install with `npm ci`, which uses exactly the locked versions.
- **The TypeScript compiler, `tsc`,** checks the types; `npm run check` runs it with the other checks.
- **[ESLint](https://eslint.org/)**, with [typescript-eslint](https://typescript-eslint.io/), lints the code.
- **[Prettier](https://prettier.io/)** formats TypeScript, JSON, and YAML.
- **[Vitest](https://vitest.dev/)** runs the tests, with `vitest run`, which runs once and exits, never in watch mode.
- **`npm run check`** is the one command CI runs, so the package's `check` script runs everything: `tsc --noEmit` (or the package's build), ESLint, Prettier's check, and `vitest run`.
- **Configuration** lives in the package's own `tsconfig.json`, `eslint.config.js`, and `package.json`. Set `module`, `moduleResolution`, and the target for where the package runs: `nodenext` for a Node.js package, `bundler` for code a bundler builds, so the compiler resolves imports the way the runtime will.

### Formatting

- **Prettier decides the layout, at its default settings**, including its default line width of 80 characters. Don't reformat by hand, and don't change the settings: Prettier's defaults are what a contributor's editor will already expect.
- **Doc comments and ordinary comments wrap at the same 80 characters**, by hand where Prettier leaves them alone.

### Naming

TypeScript's naming conventions follow the [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html#identifiers):

| What | Style | Example |
|------|-------|---------|
| Variables, functions, methods, parameters, properties | `camelCase` | `formatFixedPoint` |
| Classes, interfaces, type aliases, type parameters | `PascalCase` | `EvaluationBudget` |
| Module-level constants holding fixed values | `CONSTANT_CASE` | `MAXIMUM_NESTING_DEPTH` |
| Files | `kebab-case` | `number-format.ts` |

- **Treat acronyms as words**: `parseSvgPath`, not `parseSVGPath`, so names stay readable when words run together.
- **Don't prefix interfaces with `I`**, and don't mark private members with an underscore; TypeScript's `private` modifier already says it.
- **Boolean names read as a question**, such as `isFinite` or `hasFractionDigits`.

### Modules

- **Use ES modules with named exports.** Don't use default exports: a named export has one name everywhere it's imported, so searches and renames find every use ([Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html#exports)).
- **Import types with `import type`**, so it's clear which imports exist only for the type checker.
- **A module does nothing when it's imported** beyond defining things: no work, no logging, no changes to global state.

### Doc comments

- **Doc comments use `/** ... */` and the [TSDoc](https://tsdoc.org/) tags**: a summary sentence, then `@remarks` for the detailed description, `@param name - meaning`, `@returns`, `@throws {ErrorType}`, and `@example` where an example helps.
- **Don't repeat types in doc comments**: the signature already gives them.

### Tests

- **Test files sit beside the code as `<module>.test.ts`**, or in the package's `tests/` folder, as the package's README says.
- **Group tests with `describe`** for the function or class under test, and write each `it` description in the same three parts as a test name: what's tested, under what condition, and what's expected, as in `it("toFixed with an exact halfway value rounds up")`.

## Going the extra mile

### Types: strict, with no escape hatches

**The compiler runs with every strictness option that catches real mistakes**, not just `strict`. Each one closes a gap that `strict` leaves open ([TSConfig reference](https://www.typescriptlang.org/tsconfig/)):

- **`strict`**: the standard set, including null checks and `unknown` in `catch` clauses;
- **`noUncheckedIndexedAccess`**: reading `items[index]` may give `undefined`, so the code must handle a missing element;
- **`exactOptionalPropertyTypes`**: an optional property can be left out, but not set to `undefined` unless that's declared, which keeps "missing" and "empty" distinct;
- **`noImplicitOverride`**: an overriding method must say `override`, so renaming the base method can't silently break it;
- **`noImplicitReturns`** and **`noFallthroughCasesInSwitch`**: a function that returns a value somewhere can't fall off the end without one on another path, and no `case` falls into the next by accident;
- **`noPropertyAccessFromIndexSignature`**: a key that comes from an index signature, rather than a declared property, is read with `record["name"]`, so the code shows it isn't a known property; `noUncheckedIndexedAccess` is what makes its value possibly `undefined`;
- **`verbatimModuleSyntax`**: type-only imports are written as such, so nothing is imported only by accident.

The rules that follow keep that strictness from being bypassed:

- **Never use `any`.** For a value whose type really is unknown, such as parsed JSON, use `unknown` and narrow it with checks before using it, so the compiler forces the validation to happen.
- **Validate data from outside at the boundary.** Check the shape of external input once, convert it to a typed value, and let the rest of the code work only with typed values.
- **Avoid type assertions (`as`) and the non-null assertion (`!`).** Narrow with a check instead. Where an assertion really is needed, a comment beside it says why the compiler can't see what's true. A `@ts-expect-error` is a last resort, with an explanation; never use `@ts-ignore`.
- **Use `satisfies`** to check that a value matches a type without losing its more precise inferred type.
- **Write a type guard as a documented function** returning `value is SomeType`, and test it, since the compiler trusts it completely.

### Data: say what a value is

- **Make things read-only unless they must change.** Use `readonly` properties, `ReadonlyArray<T>` or `readonly T[]`, and `as const` for fixed tables, so an accidental change is a type error.
- **Use a union of string literals, or an `as const` object, instead of `enum`.** This is the project's preference, not a flaw in `enum`: since TypeScript 5.0 every enum is a union enum, and an out-of-range number literal is an error. But an `enum` produces runtime code, and a value typed `number` can still be assigned to a numeric enum, while a union produces no code and is checked structurally by the compiler. Use an `enum` where an API or interoperability needs one, such as bit flags ([TypeScript Handbook: enums](https://www.typescriptlang.org/docs/handbook/enums.html#objects-vs-enums)).
- **Use a discriminated union instead of a set of boolean flags** when a value can be in one of several states, so impossible combinations can't be written.
- **Prefer plain functions and objects to classes.** Use a class when something holds state over time and its methods protect that state; then use `private` and `readonly` modifiers rather than naming conventions. Both are checked only by the compiler: at run time the property is an ordinary one. Where privacy must hold at run time, use a `#private` field.

### Doc comments: the whole contract

The baseline documents what's exported. Here, **every function, class, method, type, and constant has a doc comment, exported or internal**, and each passes the implementation test in [STYLE.md](../../STYLE.md#documentation-is-a-specification).

- **The summary and `@remarks` carry the contract**, as STYLE.md describes; `@param` and `@returns` explain each value's meaning and valid range.
- **`@throws` lists every error a caller can expect**, including important ones that pass through from code this function calls, and when each happens.
- **A module's first doc comment** says what the module is responsible for.

### Writing clear TypeScript

- **Use `===` and `!==` only**, and convert values explicitly with `Number(text)` or `String(value)`, never by relying on JavaScript's automatic conversions such as `+text` or `"" + value`.
- **Order a module the same way every time:** imports, constants, types, exported functions and classes in the order a reader needs them, then internal helpers, each after the first function that uses it.
- **Explain the idioms a newcomer wouldn't recognize**, such as `satisfies`, a type guard, a conditional or mapped type, optional chaining combined with `??`, or a regular expression, as [STYLE.md](../../STYLE.md#comments-explain-why) asks.
- **Don't write to the console from library code.** A library reports problems by throwing, or by returning them, and leaves output to the application.

### Errors

- **Throw only `Error` objects**, never strings or plain objects, and define a subclass for each kind of failure, with its `name` set, so callers can tell failures apart.
- **Chain errors with `cause`:** `throw new ConfigSyntaxError(message, { cause: caughtError })`, so the original error is kept ([MDN: Error cause](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error/cause)).
- **A `catch` clause handles only what it expects.** Its variable is `unknown`; check it with `instanceof`, handle the expected type, and re-throw anything else. Name it for what it holds, as [STYLE.md](../../STYLE.md#names-say-what-things-are) asks: `caughtError` until it's narrowed, and then a constant named after its type, such as `rangeError`.
- **Never leave a `catch` empty**, and never return an empty result for input that couldn't be read or understood, as [STYLE.md](../../STYLE.md#errors-and-failures) explains.

### Asynchronous code

- **Never leave a promise unhandled.** Every promise is awaited, returned, or explicitly handed to something that handles its failure.
- **Don't pass an `async` function where a plain callback is expected**, such as to `forEach`, where its errors and timing are lost; use a `for...of` loop instead.
- **Accept an `AbortSignal`** for anything long-running that a caller might need to cancel, and pass it on to whatever it calls.

### Linting

ESLint uses typescript-eslint's **`strict-type-checked`** and **`stylistic-type-checked`** configurations, the strictest it offers, which read the compiler's type information to catch mistakes the compiler allows ([typescript-eslint shared configs](https://typescript-eslint.io/users/configs)). They cover much of this file automatically, including `any`, unhandled promises, assertions, and throwing things that aren't errors. On top of them, the package turns on `no-console` and the rule against default exports.

An `eslint-disable` comment names the exact rule, applies to the single line it's needed on, and says why.

### Tests

The rules for what a test checks and how it's documented are in [STYLE.md](../../STYLE.md#tests). In TypeScript:

- **Each test has a doc comment** saying why it exists, and `// Arrange:`, `// Act:`, and `// Assert:` comments that follow STYLE.md. No tool checks their layout yet, so review does.
- **Give every parametrized case a name.** Use `it.each` with objects that include a `name` field, and put `$name` in the description, so each case shows by name in the results.
- **When an error is the expected result**, `expect(() => ...).toThrow(ConfigSyntaxError)` is the "Act and Assert" section. It also accepts subclasses, so when the contract names the exact type, capture the error and check its `constructor` too.
- **Choose the matcher that states the contract:** `toBe` for the same value or the same object, `toStrictEqual` for an equal structure, which also checks for `undefined` properties and class types, and `toEqual` only when those differences genuinely don't matter.
- **Control time with Vitest's fake timers**, `vi.useFakeTimers()` and `vi.setSystemTime(...)`, and restore real timers in `afterEach`.
- **Restore everything a test changes** in `afterEach`: `vi.restoreAllMocks()`, `vi.unstubAllEnvs()`, and `vi.unstubAllGlobals()`.
- **Mark a library-bug canary with `it.fails`** and a link to the library's issue, as [STYLE.md](../../STYLE.md#before-anything-else-keep-it-simple) describes; it starts failing once an upgrade fixes the bug.
- **Measure coverage with branches**, using Vitest's V8 coverage provider, to find gaps as [STYLE.md](../../STYLE.md#evidence) describes.

### What the checks catch, and what review catches

- **The checks catch:** types in the strict settings above, the typescript-eslint rules, formatting, and the tests.
- **Review catches the rest:** whether every function, type, and constant has a doc comment that passes the implementation test, whether names say what values are, and whether each test's Arrange, Act, and Assert comments actually explain it.
