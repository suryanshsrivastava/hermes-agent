# default profile export is broken

Observed on local Hermes usage:
- failing command: `hermes profile export default -o ~/default-q1-26_snapshot.tar.gz`
- expected source directory: `/home/suryanshsrivastava/.hermes`
- actual attempted source directory: `/home/suryanshsrivastava/default`

## Symptom

Exporting a named profile should work, but exporting the `default` profile fails because Hermes treats `default` like a literal directory name instead of the alias for `~/.hermes`.

Observed failure:
- `Error: No such file or directory: '/home/suryanshsrivastava/default'`

A tiny partial archive may still be left behind because the archive creation starts before the missing source directory causes the failure.

Example junk artifact:
- `~/default-q1-26_snapshot.tar.gz`

## Why this happens

In the profile system, named profiles live under a real directory like:
- `~/.hermes/profiles/<name>`

But the default profile is special:
- profile name: `default`
- actual directory: `~/.hermes`

The export path logic appears to treat all profile names the same and effectively does this for export:
- archive root dir = `profile_dir.parent`
- archive base dir = `name`

That works for named profiles because:
- `profile_dir = ~/.hermes/profiles/coder`
- `profile_dir.parent = ~/.hermes/profiles`
- `name = coder`

But it breaks for the default profile because:
- `profile_dir = ~/.hermes`
- `profile_dir.parent = /home/suryanshsrivastava`
- `name = default`

So the archive code looks for:
- `/home/suryanshsrivastava/default`

instead of archiving:
- `/home/suryanshsrivastava/.hermes`

## Likely implementation area

This logic exists in the profile export code in the runtime checkout:
- `~/.hermes/hermes-agent/hermes_cli/profiles.py`

Relevant function observed there:
- `export_profile(name: str, output_path: str)`

Current effective pattern there is equivalent to:

```python
profile_dir = get_profile_dir(name)
base = str(output).removesuffix(".tar.gz").removesuffix(".tgz")
result = shutil.make_archive(base, "gztar", str(profile_dir.parent), name)
```

That is correct for named profiles but wrong for `default`.

## Rough plan to fix it later

### 1. Add a regression test first

Add a focused test for exporting the default profile.

Test should verify:
- `export_profile("default", out)` archives the actual default Hermes home directory
- it does not try to archive a sibling directory literally named `default`
- resulting archive contains top-level entries under a stable directory name

Useful assertions:
- archive creation succeeds
- archive contains expected files from `~/.hermes` test fixture, e.g. `config.yaml` or `SOUL.md`
- no `FileNotFoundError` for `<home>/default`

### 2. Special-case the default profile in export logic

Handle `name == "default"` differently.

Two likely safe approaches:

Option A: keep archive top-level directory named `default`
- create a temporary staging directory
- copy or symlink the contents of `~/.hermes` into `<tmp>/default`
- archive `<tmp>/default`

Pros:
- imported archive still behaves like a normal named profile archive shape
- easier compatibility with existing import behavior that expects a single top-level directory name

Cons:
- extra temp directory step

Option B: archive the actual `.hermes` directory name directly
- archive parent `/home/...` with base dir `.hermes`

Pros:
- simplest export path logic

Cons:
- may complicate `import_profile()` because import currently appears to infer profile name from the archive top-level directory and validate it as a profile name
- `.hermes` is probably not a valid import profile name for the existing import flow

Recommendation:
- prefer Option A so the archive structure remains profile-oriented and import/export semantics stay predictable

### 3. Confirm import expectations

Before implementing the export fix, check whether `import_profile()` expects the archive top-level directory name to equal the eventual profile name.

Questions to answer:
- should exporting `default` produce an archive that imports back as `default`?
- or should import of a default export require `--name some-new-profile`?
- should default export/import be backup-only, not direct round-trip restore?

My default expectation:
- exporting `default` should produce an archive with top-level directory `default`
- importing that archive should probably require either:
  - explicit special handling for restoring into `~/.hermes`, or
  - use `--name` to import into a named profile clone

### 4. Decide minimal PR scope

For a first PR, keep scope narrow:
- fix `profile export default`
- add regression tests
- clarify CLI help or docs if needed

Avoid expanding scope unless necessary:
- no profile import redesign unless export tests reveal it is required
- no broader profile migration changes

### 5. Add user-facing note in docs or release notes

Document that:
- `default` is an alias for `~/.hermes`
- export now handles it explicitly
- older versions may leave a tiny broken archive when export fails

## Safe workaround right now

Until the bug is fixed, a raw tar backup is the reliable workaround:

```bash
tar -czf ~/default-q1-26_snapshot.tar.gz -C /home/suryanshsrivastava .hermes
```

Verify:

```bash
tar -tzf ~/default-q1-26_snapshot.tar.gz | head -20
```

## Cleanup note

If a broken tiny archive was already created, it is safe to remove it and recreate a real backup.

Example:

```bash
rm ~/default-q1-26_snapshot.tar.gz
```

## Suggested future PR title

- `fix: export default profile from ~/.hermes instead of literal default path`

## Suggested future commit plan

1. add failing regression test for `export_profile("default", ...)`
2. patch export logic with explicit default-profile handling
3. run targeted profile tests
4. update help text or docs if needed
5. open PR against upstream
