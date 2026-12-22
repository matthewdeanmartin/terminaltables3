# Contributing

Everyone that wants to contribute to the project should read this document.

## Getting Started

You may follow these steps if you wish to create a pull request. Fork the repo and clone it on your local machine. Then
in the project's directory:

```bash
uv sync --frozen
make check
```

Run tests with a specific Python version using `uv run --python 3.9 --frozen pytest tests`.
The CI matrix covers Python 3.9, 3.12, and 3.15 on Linux and the low and high
versions on macOS and Windows.

## Preparing a Release

1. Add user-visible changes under `Unreleased` in `CHANGELOG.md`.
2. Run **Prepare Release** from the Actions tab. It bumps the changelog and version
   files on a branch, tests and builds it, then opens a pull request.
3. Merge that pull request. **Create Draft Release** drafts a GitHub release for it.
4. Publish the draft. That tags the bumped commit and runs `build.yml`, which
   uploads to PyPI.

If a release fails, do not bump again. Re-run the failed job, or merge a fix, run
`uvx --from keepachangelog-manager-fork kaclm release-rollback --tag vX.Y.Z --retry --yes`, run
**Create Draft Release**, and publish the same version.

## Updating Docs

Documentation lives in `docs/` and can be edited directly. Build it with:

```bash
make docs
```

The HTML output is written to `docs/_build/html`.

## Consistency and Style

Keep code style consistent with the rest of the project. Some suggestions:

1. **Write tests for your new features and for bug fixes.**
2. Write docstrings for all classes, functions, methods, modules, etc.
3. Document all function/method arguments and return values.
4. Document all class variables instance variables.
5. Documentation guidelines also apply to tests, though not as strict.
6. Keep code style consistent, such as the kind of quotes to use and spacing.
7. Don't use `except:` or `except Exception:` unless you have a `raise` in the block. Be specific about error handling.
8. Don't use `isinstance()` (it breaks [duck typing](https://en.wikipedia.org/wiki/Duck_typing#In_Python)).

## Thanks

Thanks for fixing bugs or adding features to the project!
