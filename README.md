# nlp-03-text-exploration

[![EPIC Workflows](https://img.shields.io/badge/EPIC--Workflows-epic-green)](https://professional-analytics.github.io/epic/)
[![Python 3.14](https://img.shields.io/badge/python-3.14%2B-blue?logo=python)](pyproject.toml)
[![CI](https://github.com/denisecase/nlp-03-text-exploration/actions/workflows/ci-python-zensical.yml/badge.svg)](https://github.com/denisecase/nlp-03-text-exploration/actions/workflows/ci-python-zensical.yml)
[![Documentation](https://img.shields.io/badge/docs-site-blue?logo=github)](https://denisecase.github.io/nlp-03-text-exploration/)

[![uv managed](https://img.shields.io/badge/uv-managed-DE5FE9)](https://docs.astral.sh/uv/)
[![ty type checked](https://img.shields.io/badge/ty-type_checked-2F80ED)](https://docs.astral.sh/ty/)
[![Zensical docs](https://img.shields.io/badge/Zensical-docs-purple)](https://zensical.org/)
[![MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)

> Explore text corpora using token frequencies, categories, and contextual patterns.

## Project Overview

Author: Denise Case

Date: 2026 October

Third project in the Web Mining and Applied NLP course.

This project introduces exploratory text analysis.

The goal is to examine a collection of text documents,
identify patterns in vocabulary,
compare categories,
and explore relationships between words.

These techniques provide foundations for understanding
more advanced NLP methods, including
language representations and embeddings.

The project is configured in
[pyproject.toml](pyproject.toml).

## Data

The example uses a small, controlled text corpus
defined directly in the Python script.

The corpus contains 22 short documents
organized into four categories:

- Dogs.
- Cats.
- Cars.
- Trucks.

Each document includes a category label
and a short text passage.

No external input dataset or web connection is required.

## Approach

The project uses Python and Polars
to explore patterns in a labeled text corpus.

The example demonstrates:

- Representing a collection of documents as a corpus.
- Tokenizing and cleaning text.
- Computing global token frequencies.
- Comparing token frequencies across categories.
- Identifying frequently occurring words within categories.
- Examining word co-occurrence using context windows.
- Creating and counting bigrams.
- Visualizing and interpreting token distributions.

Explore these important project components:

- [pyproject.toml](pyproject.toml) - project identity, dependencies, and tool configuration.
- [src/nlp/nlp_corpus_explore.py](src/nlp/nlp_corpus_explore.py) - executable Python corpus analysis.
- [tests/](tests/) - automated tests.
- [.github/workflows/](.github/workflows/) - automated testing and documentation deployment.
- [docs/](docs/) - project documentation.
- [zensical.toml](zensical.toml) - documentation configuration.

The goal is to observe structure in text
before applying machine learning or language models.

## Get Started

1. Complete [Setup](https://professional-analytics.github.io/setup/).
2. Follow the [EPIC Workflows](https://professional-analytics.github.io/epic/).
3. See the [Project Instructions](./docs/project-instructions.md) for this project.

For a short list of commands, see [CONTRIBUTING.md](./CONTRIBUTING.md).

## Run the Project

From a VS Code terminal in the project root:

```shell
uv run python -m nlp.nlp_corpus_explore
```

Close each visualization window after viewing
so the script can continue executing.

## Results

The analysis produces frequency distributions,
category comparisons, co-occurrence information,
and bigram frequencies.

The results demonstrate how vocabulary and
word proximity reveal patterns within a corpus.

Successful execution produces:

```shell
========================
Pipeline executed successfully!
========================
```

A `project.log` file is created in the project root.

This confirms that the Python analysis executes
and the logging system works.

## Verification

Run the automated tests:

```shell
uv run python -m pytest
```

## Project Documentation

The [hosted documentation site](https://denisecase.github.io/nlp-03-text-exploration/)
is published using Zensical and GitHub Pages.

The documentation site is used to present the project report,
covering such sections as data, methods, results, visualizations,
interpretation, and conclusions.

## CI/CD and GitHub Actions

This project includes continuous integration and continuous deployment (CI/CD)
to check project files and publish the docs.

GitHub Actions include:

- [CI: Python and Documentation Checks](https://github.com/denisecase/nlp-03-text-exploration/actions/workflows/ci-python-zensical.yml)
- [CD: Documentation Deployment](https://github.com/denisecase/nlp-03-text-exploration/actions/workflows/deploy-zensical.yml)

## Developer Reference

For the commands used to set up, check, and save this project,
see [CONTRIBUTING.md](CONTRIBUTING.md).

## Developer Notes

- Use the **UP ARROW** and **DOWN ARROW** in the terminal to scroll through past commands.
- Use `CTRL+f` to find (and replace) text within a file.

## Developer Tools

This project uses professional Python tools to support development,
testing, documentation, and code quality.

- [uv](https://docs.astral.sh/uv/) - Python environments and dependencies.
- [Ruff](https://docs.astral.sh/ruff/) - Python linting and formatting, configured in [.ruff.toml](.ruff.toml).
- [ty](https://docs.astral.sh/ty/) - Python type checking.
- [pytest](https://docs.pytest.org/) - automated Python testing, configured in [.pytest.toml](.pytest.toml).
- [prek](https://prek.j178.dev/) - Git hooks and automated checks, configured in [prek.toml](prek.toml).
- [Zensical](https://zensical.org/) - project documentation, configured in [zensical.toml](zensical.toml).

## Links

- [Hosted Documentation](https://denisecase.github.io/nlp-03-text-exploration/)
- [EPIC Workflows](https://professional-analytics.github.io/epic/)
- [Citation](CITATION.cff)
- [License](LICENSE)
