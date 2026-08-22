# Contributing

These projects are maintained by one person, so the fastest way to get a change
merged is to make it easy to review.

## Before you start

**Open an issue first for anything non-trivial.** A five-line bug fix does not
need one. A new feature, a new dependency, or a refactor does. It is a bad
afternoon for everyone when a well-built pull request gets closed because the
feature was already decided against.

**Look for `good first issue`.** Those are scoped deliberately: the problem is
described, the file is named, and the acceptance criteria are written down.

## Setting up

```bash
git clone https://github.com/Tisankan-dev/<repo>.git
cd <repo>
npm install          # Node projects
dart pub get         # Dart and Flutter projects
```

Then run the project's checks before you change anything, so you know they were
green when you started:

```bash
npm run check                 # Node
dart run tool/check.dart      # Dart, where the repo has one
```

One command, one exit code. That matters more than it sounds: reading four
separate outputs is where mistakes happen, and a formatted line can be
misread. `dart test` prints a stack-trace hint on some passing runs, and
`dart analyze` prints an issue count that says nothing about severity. A single
exit code cannot be misread.

## The house style

The code is written to be read by someone who joined yesterday.

- **Plain names that say what they do.** `generateShareUrl`, not `process`.
- **Small functions that do one thing.**
- **No clever one-liners.** If a colleague needs five minutes to read your
  reduce chain, write the loop.
- **No premature abstraction.** Three similar lines beat a clever generic. No
  base classes or dependency injection unless the project already has them.
- **Comments explain why, not what.** If the comment restates the next line,
  delete it. If it explains a constraint that is not obvious from the code,
  keep it.
- **Validate at the boundary, then trust.** Do not re-check a value three
  layers down that the validator already guaranteed.
- **Match the file you are editing.** Naming, indentation, import order, error
  handling. The codebase has a voice.

## Tests

**A bug fix needs a test that fails without the fix.** That is the only proof
the bug is actually fixed, and the only thing stopping it coming back.

For the security packages (`vetdeps`, `capdrift`) there is a stricter rule: any
new detector needs a fixture asserting the exact output it must produce. A
detector that silently stops working is the worst failure these tools have, and
a labelled fixture is the only thing that catches it.

## Commits and pull requests

- Lowercase imperative subject: `fix(auth): pin jwt algorithms`
- The body explains the why. Someone reading it in six months should understand
  the decision without the pull request thread.
- Simple English, short sentences, full technical detail.
- No emojis and no em-dashes in commits, pull requests or reviews.

## What gets a fast yes

- A failing test plus the fix
- A documentation fix, including typos and unclear wording
- A reproduction on an open issue, even without a fix
- A dependency removal

## What gets a slow no

- A new dependency without a strong reason. Every dependency is attack surface,
  install time, and a future breaking change.
- A large refactor bundled with a behaviour change. Split them.
- A feature that was declined on an existing issue.

## Reporting security problems

Do not open a public issue. Email
[hello@tisankan.dev](mailto:hello@tisankan.dev). See [SECURITY.md](SECURITY.md).

## Licence

By contributing, you agree your work is licensed under the same MIT licence as
the project.
