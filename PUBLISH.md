# Publishing `mthreads-ml-py` to PyPI

## Automatic publishing

Every pull request builds a wheel, checks its metadata with Twine, and
installs and imports `pymtml` on a GitHub-hosted runner. The wheel is available
as a workflow artifact.

On a push to `main`, the workflow compares the literal `version` passed to
`setup()` in `setup.py` at the two push endpoints. A version change builds
and publishes the checked wheel to PyPI. CI and documentation changes can
retain the current version.

Register a [PyPI Trusted Publisher](https://docs.pypi.org/trusted-publishers/adding-a-publisher/)
on the existing `mthreads-ml-py` project with these settings.

| Field | Value |
| --- | --- |
| Owner | `MooreThreads` |
| Repository | `mthreads-ml-py` |
| Workflow filename | `publish-pypi.yml` |
| Environment | `pypi` |

The GitHub environment allows deployments from `main`. If publishing fails,
check whether the wheel already exists on PyPI before rerunning the failed job.

## Manual publishing

```bash
# Build the distribution packages
python setup.py bdist_wheel
# Upload the packages to PyPI
python -m twine upload --repository pypi dist/*
```
