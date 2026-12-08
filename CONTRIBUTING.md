# Contributing

This repository is a Copier template, not a PHP package: changes go into the files under `template/` and into `copier.yml`. Open an issue first for larger changes.

## Requirements

- Copier ≥ 9.6 (`pipx install copier` or `brew install copier`)
- Composer and PHP, to run the checks in the rendered package

## Preparation

```bash
git clone https://github.com/konradmichalik/php-package-template.git
cd php-package-template
```

## Check a change

Render the template into a scratch directory and run the package checks there:

```bash
copier copy --defaults --data package_name=php-example --data description="Example" . /tmp/php-example
cd /tmp/php-example
git init -b main
composer install
composer lint && composer sca
```

`composer test` fails on a freshly rendered package until the first test exists. Repeat the render with `cgl`, `rector` and `own_tests` switched (`--data cgl=false`) when the change touches those switches.

## Conventions

- Commit messages follow `<type>: <description>` (feat, fix, refactor, docs, test, chore, perf, ci)
- [`CONVENTIONS.md`](CONVENTIONS.md) describes the standard `template/` implements. When the two disagree, the template wins and the document gets fixed
- Document pitfalls for existing packages in [`AGENTS.md`](AGENTS.md)

## Submit a pull request

Open a pull request with a description of the change. Ideally it references an issue that explains the problem.
