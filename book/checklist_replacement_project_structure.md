# Project structure guidance

Start with the same minimum standards when setting up or reviewing a Python or R project: give the code and tests clear locations, document how to run the project, and make its dependencies reproducible. Use the advanced techniques where they solve a specific problem. A clear structure makes the route from inputs to outputs easier to follow and reduces reliance on individual knowledge.

## Starting an installable package

For an analytical Python package, use govcookiecutter-lite, a lightweight public-sector template, where it meets the project’s needs. For an installable R package, use `usethis::create_package()` to create the basic package structure. Script-based projects can start with the source, tests and documentation described in the minimum standards.

After generating the package, review its files against the minimum standards below. Keep the generated package layout, replace starter examples, add tests for the project’s own logic and document how to install and use the package.

See the [govcookiecutter-lite documentation](https://best-practice-and-impact.github.io/govcookiecutter-lite/) for setup instructions and the generated layout.

## Minimum standards

- **Source code** — choose a layout based on how people will use the project. For a Python package, put the code in a named package folder at the project root or inside `src/`. For a R package, put package code in `R/`.
- **`tests/`** — automated checks that compare actual results with what you expect. Cover important calculations, data transformations and error handling. For an R package using testthat, place test files in `tests/testthat/`.
- **Project metadata and dependencies** — record the language version and packages needed to run the project. For Python, use `pyproject.toml` to record the project name, supported Python versions, dependencies and tool settings. For an installable R package, declare package metadata and dependencies in `DESCRIPTION`.
- **`config.yaml`** — a file for settings that may change. Keep settings such as input file locations in this single file at the top level of the project, rather than writing them into the code. Include only non-sensitive settings and never save passwords or access keys here.
- **Project environment** — isolate each project’s packages. For Python, use the `venv` package and for R, use the `renv` package to set up a project-local package library.
- **`.gitignore`** — a list of files and folders Git should leave out. Use it to exclude `.venv/`, temporary files, generated results, secrets and restricted data.
- **`LICENSE`** — a file explaining how others may use the code. Check what you are allowed to share and include approved licence wording where applicable.
- **`README.md`** — the starting guide for anyone using the project. It should pass the two-minute test: a new reader should be able to find answers to these five questions within two minutes.
  - **What?** What does this project do?
  - **Why?** Why should I use it?
  - **How?** How do I install and run it?
  - **Example?** What is the smallest working example?
  - **Support?** Where do I get help?

## Advanced techniques (Python only)

- **pre-commit hooks** — automate formatting, linting and secret checks. Keep the shared hook configuration in `.pre-commit-config.yaml` and pin the hook versions. After installing pre-commit, each contributor runs `pre-commit install` in their local checkout. Run the same checks in continuous integration where available so they also run when local hooks do not.
- **uv** — manage the project environment and dependencies together. Use uv if you want one tool to handle the manual environment setup and package installation steps. The project still uses an isolated environment.
- **Containerisation with Docker** — Use Docker when system dependencies or deployment require a defined runtime. Use an approved, maintained base image, and rebuild regularly. Keep secrets and controlled data out of the image and supply them securely at runtime.

## Further reading

- [Python Packaging User Guide: writing `pyproject.toml`](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/)
- [Python Packaging User Guide: src layout versus flat layout](https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/)
- [Python documentation: virtual environments](https://docs.python.org/3/library/venv.html)
- [R Packages: package structure](https://r-pkgs.org/structure.html)
- [renv: creating and restoring R project environments](https://rstudio.github.io/renv/articles/renv.html)
- [pre-commit documentation](https://pre-commit.com/)
- [uv: working on projects](https://docs.astral.sh/uv/guides/projects/)
- [Docker: Python guide](https://docs.docker.com/guides/python/)
