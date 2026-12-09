# Releasing to PyPI

The SDK is published to PyPI as [`froala-editor-python-sdk`](https://pypi.org/project/froala-editor-python-sdk/).
Install it with `pip install froala-editor-python-sdk` and import it as `froala_editor`.

## Before a release

- The version lives in two places, `bower.json` and `pyproject.toml`, and they must match.
  The Sync Version workflow updates both when it opens the release PR.
- PyPI never accepts the same version twice, even after a file is deleted. Check the version
  before uploading.

## Build and check locally

From the repo root, with Python 3.10 or later:

```bash
python -m pip install --upgrade build twine
python -m build
python -m twine check dist/*
```

`python -m build` writes a source archive and a wheel to `dist/`. Delete `dist/` before
building again so an old file isn't uploaded with the new one.

## Try it on TestPyPI first

```bash
python -m twine upload --repository testpypi dist/*
python -m pip install --index-url https://test.pypi.org/simple/ \
  --extra-index-url https://pypi.org/simple/ froala-editor-python-sdk
```

The extra index is there because Wand, the SDK's one dependency, isn't on TestPyPI.

## Upload to PyPI

```bash
python -m twine upload dist/*
```

twine asks for credentials. Use `__token__` as the username and a PyPI API token as the
password, or set them in `~/.pypirc`. Never commit a token or a `.pypirc`.

## From GitHub Actions

The **Publish to PyPI** workflow builds and checks the package on every pull request that
touches it. To upload, run it by hand from the Actions tab and pick `testpypi` or `pypi`.
It needs, set once by a maintainer:

- the repository secrets `TEST_PYPI_API_TOKEN` and `PYPI_API_TOKEN`;
- the environments `testpypi` and `pypi`. Add required reviewers on `pypi` so an upload
  waits for approval.

Merging a release PR does not publish to PyPI. Run the workflow after the GitHub release
is created.
