# CI Demo with GitHub Actions

[![CI](https://github.com/sujinoven/cicd_demo/actions/workflows/ci.yml/badge.svg)](https://github.com/sujinoven/cicd_demo/actions/workflows/ci.yml)

A minimal Python project showing a continuous integration pipeline.

## What the pipeline does

On every push or pull request to `main`, [the workflow](.github/workflows/ci.yml):

1. Checks out the code and sets up Python 3.12.
2. Runs the application.
3. Runs the unit tests.
4. Packages `app.py` and uploads it as a build artifact.

It does not deploy anywhere.

## Run locally

```bash
python app.py
python -m unittest discover
```

No third-party packages are required.
