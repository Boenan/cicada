# Commit messages

cicada reads [conventional commits](https://www.conventionalcommits.org/). The commit message tells cicada
three things:

- Which packages the change belongs to.
- How large the version bump must be.
- Which changelog heading the entry goes under.

This page tells you which commit types cicada accepts and what each type does.

## Format

```
type(scope)!: description

Optional body. Write as many paragraphs as necessary.

Footer-Key: value
BREAKING CHANGE: what the user must change
```

| Part | Required | Rules |
|---|---|---|
| `type` | yes | Letters, digits, `-` and `_`. cicada compares the type **exactly**, with case. `Feat` is not `feat`. |
| `(scope)` | no | One scope, or a list with commas: `(api,worker)`. Each scope must be the name of a package or of the umbrella. |
| `!` | no | Marks a breaking change. |
| `: ` | yes | A colon, then a space. `fix:handle nil` is not a conventional commit. |
| `description` | yes | The text after `: `. It becomes the changelog entry. |
| body | no | The built-in templates do not write the body into the changelog. |
| footers | no | Lines of the form `Key: value` after the last blank line. cicada acts on `BREAKING CHANGE:` only. |

On a squash-merge repository, the title of the pull request becomes the commit subject on the main branch.
Thus the title of the pull request must follow this format.

## Commit types

The table below is the default. You can change it (see [Change the type table](#change-the-type-table)).

| Type | Changelog heading | Bump | Can start a release |
|---|---|---|---|
| `feat` | Features | minor | yes |
| `fix` | Bug Fixes | patch | yes |
| `perf` | Performance | patch | yes |
| `docs` | Documentation | none | no |
| `chore` | *hidden* | none | no |
| all other types | *not shown* | none | no |

**Bump.** cicada uses the largest bump of all the commits since the last release. For example, one `feat`
and three `fix` commits give a minor release.

**Can start a release.** A type with the bump `none` cannot start a release. If the commits since the last
release are all `docs` and `chore` commits, cicada does not make a release. This is normal, and the exit code
is `0`. When a `feat`, `fix` or `perf` commit starts the next release, the `docs` commits also go into that
changelog.

**Hidden.** cicada does not show a `chore` commit in the changelog. The commit is still part of the release.

**All other types.** cicada ignores a type that is not in the table. Examples are `ci`, `test`, `build`,
`refactor`, `style` and `revert`. Such a commit does not change the version, and it does not go into the
changelog. cicada does not report an error.

### The `fix` type and the "Bug Fixes" heading

`fix` is the commit type. "Bug Fixes" is only the text of the changelog heading for that type. A `fix:` commit
always goes under the heading of the `fix` row. There is no separate "bugfix" type.

The default heading text is the same as in conventional-changelog and release-please. Thus a repository that
moves to cicada keeps the same headings in its changelog. To use a different heading, change the `title` of
the `fix` row (see [Change the type table](#change-the-type-table)).

## Breaking changes

You can mark a breaking change in two ways. Both ways have the same effect.

```
feat(api)!: remove the v1 endpoints
```

```
feat(api): remove the v1 endpoints

BREAKING CHANGE: clients must call /v2 instead.
```

cicada also accepts `BREAKING-CHANGE:` as the footer key.

A breaking change gives a **major** bump. Two rules change this:

| Situation | Result |
|---|---|
| The package is at `0.x` and `pre_major = "minor"` (the default) | minor bump: `0.3.0` → `0.4.0` |
| The package has no release yet | `1.0.0` |

The changelog shows each breaking change under the heading "⚠ BREAKING CHANGES". The entry also stays under
the heading of its type. If the commit has a `BREAKING CHANGE:` footer, cicada writes the footer text below
the entry.

The `!` also has an effect on a type with the bump `none`. For example, `chore!:` gives a major bump, and the
entry goes under "⚠ BREAKING CHANGES". The `!` has **no** effect on a type that is not in the table. cicada
cannot know how large such a change is.

## Scopes

The scope tells cicada which package the change belongs to.

| Commit | Goes to |
|---|---|
| `fix: handle nil` | the package in `default_scope` |
| `fix(api): handle nil` | the package `api` |
| `fix(api,worker): handle nil` | the packages `api` and `worker`. Both packages release, and the entry goes into each changelog. |
| `fix(apl): handle nil` | an **error**: `apl` is not a package. `cicada check` shows "did you mean 'api'?" |

The changelog writes the scope in bold before the entry: `**api:** handle nil`.

An unknown scope is an error only on a type that can start a release. On a type with the bump `none`, an
unknown scope is a warning. Thus `chore(deps): bump serde` from Dependabot or Renovate does not stop a
release.

## Footers

cicada reads all footers, but it acts on `BREAKING CHANGE:` and `BREAKING-CHANGE:` only.

cicada **ignores** the `Release-As:` footer of release-please. The version always comes from the commits and
the configuration. There is no way to set a version in a commit message.

## Commits that cicada skips

| Commit | What cicada does |
|---|---|
| Not a conventional commit, for example `update deps` | It skips the commit when it calculates a release. `cicada check` reports a problem (exit code `3`). |
| A type that is not in the table, for example `refactor:` or `Feat:` | It ignores the commit. `cicada check` does not report it. |
| A merge commit | It skips the commit when `commit_source = "commits"` (the default). |
| The release commit of cicada, `chore(...): release ...` | It ignores the commit, because `chore` cannot start a release. |

Make sure that you write the type in lower case. `cicada check` accepts `Feat: add export`, but cicada then
ignores the commit, and no release occurs.

## Check your commits

Run `cicada check` on the commits of a pull request. It needs no token and no network:

```console
$ cicada check --base origin/main --head HEAD
  ✓ feat(api,worker): add retry backoff
  ✓ fix(gateway): handle 429
  ✗ feat(aip): tune pool size
      unknown scope 'aip' — no such package
      did you mean 'api'?
  ✗ update deps
      not a conventional commit
  2 problems in 4 commits
```

`cicada check` reads a range of commits. It does not read the title of a pull request.

## Change the type table

Add a `[changelog]` table to `cicada.toml`. The `sections` list **replaces** the default table. Thus you must
write all the rows that you want to keep.

```toml
[changelog]
sections = [
  { type = "feat",     title = "Features",      bump = "minor" },
  { type = "fix",      title = "Fixes",         bump = "patch" },
  { type = "perf",     title = "Performance",   bump = "patch" },
  { type = "refactor", title = "Refactoring",   bump = "none"  },
  { type = "docs",     title = "Documentation", bump = "none"  },
  { type = "chore",    title = "Chores",        bump = "none", hidden = true },
]
```

This example does two things:

- It changes the `fix` heading from "Bug Fixes" to "Fixes".
- It adds `refactor` commits to the changelog. They cannot start a release.

| Key | Values | Effect |
|---|---|---|
| `type` | a commit type | The commit type that this row applies to. |
| `title` | text | The changelog heading. |
| `bump` | `"major"`, `"minor"`, `"patch"`, `"none"` | The bump that this type gives. `"none"` means that the type cannot start a release. |
| `hidden` | `true`, `false` (default) | `true` removes the heading from the changelog. The commits are still part of the release. |

The order of the rows is the order of the headings in the changelog.

cicada does not change the existing entries in a changelog. If you change a `title`, only new entries use the
new heading.
