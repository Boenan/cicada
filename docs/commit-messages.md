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
| `!` | no | Marks a breaking change. Put it directly before the colon, after the type or the scope. See [Breaking changes and major releases](#breaking-changes-and-major-releases). |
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

## Breaking changes and major releases

A breaking change is a change that makes the users of a package change their code or their configuration.
A breaking change gives a **major** bump: `1.4.2` → `2.0.0`.

There is no separate commit type for a major release. You add a breaking-change marker to a commit of any
type in the table.

### Mark a breaking change

You can mark a breaking change in two ways. Both ways have the same effect.

**1. Put `!` directly before the colon:**

```
feat!: remove the --legacy flag
feat(api)!: remove the v1 endpoints
fix(api,worker)!: change the default port to 8443
```

The `!` is not a prefix. It goes after the type, or after the scope if there is one. If you put it in a
different position, the commit is not a conventional commit:

| Commit subject | Result |
|---|---|
| `feat!: remove the --legacy flag` | correct |
| `feat(api)!: remove the v1 endpoints` | correct |
| `!feat: remove the --legacy flag` | not a conventional commit |
| `feat!(api): remove the v1 endpoints` | not a conventional commit |
| `feat !: remove the --legacy flag` | not a conventional commit |
| `feat(api) !: remove the v1 endpoints` | not a conventional commit |

cicada skips a commit that is not a conventional commit. Thus a wrong `!` gives **no** release at all.
`cicada check` reports each of these errors.

**2. Add a `BREAKING CHANGE:` footer:**

```
feat(api): remove the v1 endpoints

BREAKING CHANGE: clients must call /v2 instead.
```

The footer must be after the last blank line of the message. cicada also accepts `BREAKING-CHANGE:` as the
key. The footer works without a `!` in the subject.

We recommend that you use **both**. The `!` makes the breaking change visible in the subject, for example in
`git log --oneline` and in the title of a pull request. The footer tells the users what they must change.
cicada writes the footer text into the changelog, below the entry.

On a squash-merge repository, the pull request title becomes the commit subject. Thus put the `!` in the
title of the pull request. Put the `BREAKING CHANGE:` footer at the end of the squash commit message.

### Which version you get

| Current version of the package | `pre_major` | Breaking change gives |
|---|---|---|
| `1.0.0` or higher | (no effect) | next major: `1.4.2` → `2.0.0` |
| `0.x` | `"minor"` (default) | next minor: `0.3.0` → `0.4.0` |
| `0.x` | `"major"` | `1.0.0` |
| no release yet | (no effect) | `1.0.0` |

On `0.x`, `cicada plan` shows the bump as `major`, but the version is the next minor version. This is
correct. With the default `pre_major`, a breaking change never moves a package to `1.0.0` by accident.

### Release `1.0.0` from `0.x`

The move to `1.0.0` is a decision about the package. Thus you state it in `cicada.toml`, not only in a commit.

1. Set `pre_major = "major"` on the package in `cicada.toml`:

   ```toml
   [packages.app]
   path       = "."
   tag_format = "v{version}"
   pre_major  = "major"
   ```

2. Merge a commit that has a breaking-change marker, for example `feat!: stable public API`.

3. Run `cicada plan`. Make sure that it shows `0.x.y → 1.0.0`.

4. Merge the release pull request.

After `1.0.0`, `pre_major` has no effect. You can keep the setting or remove it.

### Do a check before you merge

Run `cicada plan` before you merge a breaking change. The output shows the bump and the new version:

```console
$ cicada plan
  app  1.4.2 → 2.0.0  major
       feat(api)!: remove the v1 endpoints

  1 release
```

If the output shows a minor or patch bump, cicada did not see the marker. Look for these causes:

- The `!` is in the wrong position. Run `cicada check`.
- The footer is not after the last blank line, or the key is not `BREAKING CHANGE:`.
- The package is at `0.x` and `pre_major` is `"minor"`.
- The type is not in the type table, for example `refactor!:`. See the next section.

### What the changelog shows

The changelog shows each breaking change under the heading "⚠ BREAKING CHANGES", at the top of the entry.
The change also stays under the heading of its type. If the commit has a `BREAKING CHANGE:` footer, cicada
writes the footer text below the line.

### Types with the bump `none`, and unknown types

The `!` also has an effect on a type with the bump `none`. For example, `docs!:` and `chore!:` give a major
bump. A `chore!:` commit goes under "⚠ BREAKING CHANGES", but not under a "Chores" heading, because that
heading is hidden.

The `!` has **no** effect on a type that is not in the table, for example `refactor!:` or `ci!:`. cicada
ignores the commit, and `cicada check` does not report it. cicada cannot know how large such a change is.
Use `feat!:` or `fix!:` for a breaking change, or add the type to the table.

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
