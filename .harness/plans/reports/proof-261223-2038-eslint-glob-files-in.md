# Proof: the ESLint file globs lose the IIFE (readability refactor)

Scope: `src/commands/init/templates/eslint-config-mjs.template.ts` only, plus the regenerated
snapshot. Status: done. Every claim below was run for real; commands and outputs follow it.

## Outcome

The generated `eslint.config.mjs` no longer computes the three file-glob arrays inside an
immediately invoked function expression (IIFE). It now declares `TEST_FOLDERS`, `SOURCE_FOLDERS`,
the three extension constants, a `filesIn(extensions)` helper and the three `*_FILES` constants as
flat top-level declarations. The globs are byte-identical to the ones the IIFE produced, for the
node preset and for the monorepo variant, and the generated project's own ESLint run is green in
all three generated projects. Nothing was staged, committed or pushed.

## The change

`src/commands/init/templates/eslint-config-mjs.template.ts`, template body only (the escaping
conventions of the outer template string are untouched: inner backticks stay `` \` ``, inner
interpolations stay `\${}`, and the outer `${monorepoFolders}` interpolation still works):

```js
const TEST_FOLDERS = 'test{,s},__test{s,}__,spec{,s},e2e';
const SOURCE_FOLDERS = `src,lib{,s},bin{,s},script{,s},tool{,s},config{,s},type{,s},${TEST_FOLDERS}${monorepoFolders}`;

const JAVASCRIPT_EXTENSIONS = 'cjs,mjs,js,jsx';
const TYPESCRIPT_EXTENSIONS = 'cts,mts,ts,tsx';
const CODE_EXTENSIONS = `${JAVASCRIPT_EXTENSIONS},${TYPESCRIPT_EXTENSIONS}`;

const filesIn = (extensions) => {
	return [`{${SOURCE_FOLDERS}}/**/*.{${extensions}}`, `*.{${extensions}}`];
};

const JAVASCRIPT_FILES = filesIn(JAVASCRIPT_EXTENSIONS);
const TYPESCRIPT_FILES = filesIn(TYPESCRIPT_EXTENSIONS);
const CODE_FILES = filesIn(CODE_EXTENSIONS);
```

The arrow function uses a block body with an explicit `return`, which is what the generated
project's own rules require (`prefer-arrow-functions` with `returnStyle: 'explicit'`, plus
`arrow-body-style: 'always'`).

## The repository checks

```console
$ pnpm typecheck
$ tsc --noEmit
(no output, exit 0)

$ pnpm lint
$ eslint "{src,lib{,s},bin{,s},script{,s},tool{,s},config{,s},type{,s},test{,s},__test{s,}__,spec{,s},e2e}/**/*.{cjs,mjs,js,jsx,cts,mts,ts,tsx}" "*.{cjs,mjs,js,jsx,cts,mts,ts,tsx}"
(no output, exit 0)

$ pnpm test -u
  Snapshots  1 updated
 Test Files  38 passed | 4 skipped (42)
      Tests  611 passed | 35 skipped (646)

$ pnpm test
 Test Files  38 passed | 4 skipped (42)
      Tests  611 passed | 35 skipped (646)
```

The snapshot was regenerated with the test runner's own update flag (`pnpm test -u`), not by hand.
Only the `renders eslint.config.mjs 1` entry changed.

## The real proof (generated projects, outside the repository)

Scratch directory, per `.claude/skills/verify-init-template/SKILL.md` (never in the repo, never in
/tmp):

```console
$ SCRATCH=~/.claude/projects/-Users-tandm-Documents-jjuidev-tools-jss-devtools/scratchpad/eslint-glob-refactor
$ cd /Users/tandm/Documents/jjuidev/tools/jss-devtools && pnpm build
✔ Build complete in 32ms
```

### 1. Node preset

```console
$ cd "$SCRATCH" && node .../jss-devtools/dist/cli.mjs init node-app --pm pnpm -y
│  Installed with pnpm (2.3s)
│  Formatted 44 files

$ cd "$SCRATCH/node-app" && pnpm lint
$ eslint "{src,lib{,s},bin{,s},script{,s},tool{,s},config{,s},type{,s},test{,s},__test{s,}__,spec{,s},e2e}/**/*.{cjs,mjs,js,jsx,cts,mts,ts,tsx}" "*.{cjs,mjs,js,jsx,cts,mts,ts,tsx}"
(no output, exit 0)

$ cd "$SCRATCH/node-app" && pnpm exec prettier --check .
Checking formatting...
All matched files use Prettier code style!
```

The generated `eslint.config.mjs` in `node-app` matches the template output verbatim — the
formatting step did not rewrite it, so Prettier accepts it as written.

### 2. The globs are unchanged (old template vs new template)

The pre-change template was taken from git (`git show HEAD:src/.../eslint-config-mjs.template.ts`)
and rendered next to the new one; both were imported inside the generated project (so the real
`eslint/config`, `typescript-eslint` and plugins resolved) and their resolved config objects were
compared:

```console
plain files arrays equal: true
monorepo files arrays equal: true
plain full rules/settings equal: true
monorepo full rules/settings equal: true
```

The comparison covers every config entry's `files`, `ignores`, `extends`, `rules`, `settings` and
`languageOptions`, so the lint set, the rule order and the rule contents are identical. The
resolved folder lists are the same too, for example:

```text
new plain    {src,lib{,s},bin{,s},script{,s},tool{,s},config{,s},type{,s},test{,s},__test{s,}__,spec{,s},e2e}/**/*.{cjs,mjs,js,jsx,cts,mts,ts,tsx}
old plain    {src,lib{,s},bin{,s},script{,s},tool{,s},config{,s},type{,s},test{,s},__test{s,}__,spec{,s},e2e}/**/*.{cjs,mjs,js,jsx,cts,mts,ts,tsx}
new monorepo {src,…,e2e,apps/*/{src,test,tools,e2e},packages/*/{src,test,tools}}/**/*.{cjs,mjs,js,jsx,cts,mts,ts,tsx}
old monorepo {src,…,e2e,apps/*/{src,test,tools,e2e},packages/*/{src,test,tools}}/**/*.{cjs,mjs,js,jsx,cts,mts,ts,tsx}
```

### 3. Monorepo variant

```console
$ cd "$SCRATCH" && node .../jss-devtools/dist/cli.mjs init mono-app --monorepo --framework nest --pm pnpm -y
$ cd "$SCRATCH/mono-app" && pnpm install --strict-peer-dependencies=false   # see the note below
$ cd "$SCRATCH/mono-app" && pnpm lint
$ turbo run lint lint:root
//:lint:root: $ eslint "*.{cjs,mjs,js,jsx,cts,mts,ts,tsx}"
@mono-app/nest:lint: $ eslint "{src,test}/**/*.{cjs,mjs,js,jsx,cts,mts,ts,tsx}" "*.{cjs,mjs,js,jsx,cts,mts,ts,tsx}"
 Tasks:    2 successful, 2 total
MONOREPO LINT EXIT: 0
```

The monorepo root config carries the new shape and keeps the workspace folders:

```js
const SOURCE_FOLDERS = `src,lib{,s},…,test{,s},__test{s,}__,spec{,s},e2e,apps/*/{src,test,tools,e2e},packages/*/{src,test,tools}`;
```

### 4. Nest preset

```console
$ cd "$SCRATCH" && node .../jss-devtools/dist/cli.mjs init nest-app2 --framework nest --pm pnpm -y
$ cd "$SCRATCH/nest-app2" && pnpm install --strict-peer-dependencies=false
$ cd "$SCRATCH/nest-app2" && pnpm lint
$ eslint "{src,test}/**/*.{cjs,mjs,js,jsx,cts,mts,ts,tsx}" "*.{cjs,mjs,js,jsx,cts,mts,ts,tsx}"
NEST LINT EXIT: 0
```

The nest preset is **not** served by the changed template: it ships its own static
`templates/nest/eslint.config.mjs`, which still carries the old IIFE shape and was left untouched
by design. The proof above shows the preset keeps installing and linting; it is not evidence for
the refactor itself, which is covered by the node preset and the monorepo root (both use the
changed template). The same holds for `templates/react/eslint.config.mjs`.

## Pre-existing failures (unrelated to this change)

- `pnpm install` inside a generated nest project (and inside the monorepo's `apps/nest`) fails with
  `ERR_PNPM_PEER_DEP_ISSUES`: `unmet peer chokidar, installed 5.0.0, wanted ^6.0.0` from
  `@angular-devkit/core@22.3.0`. The install writes the files first and only the exit code fails,
  so init stops before its formatting step. Installing with
  `pnpm install --strict-peer-dependencies=false` completes the proof. This is a dependency
  resolution problem of the nest preset, not of the ESLint config.
- Because init stopped before its formatting step, `prettier --check .` in `nest-app2` and
  `mono-app` reports `.claude/settings.json` (and `tsconfig.base.json`, `turbo.json` in the
  monorepo) as unformatted. `eslint.config.mjs` is not among them; the node preset, whose init
  ran the formatting step, is fully clean.

## Harness knowledge

- `.harness/MEMORY.md` gained three lines: the preset-specific ESLint configs, the nest peer
  dependency trap, and the `padding-line-between-statements` matching order that decided the
  blank-line shape of the generated code.
