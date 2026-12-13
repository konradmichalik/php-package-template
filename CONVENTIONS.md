# Conventions for konradmichalik PHP packages

This document describes the standard that `template/` implements. When the template and this document disagree, the template wins and this document gets fixed.

## Scope

Applies to `konradmichalik/*` PHP packages that are libraries, PHPStan extensions or Composer plugins. TYPO3 extensions follow `typo3-extension-template`. Forks, apps and non-PHP tools are out of scope.

## Layout

```
src/        PSR-4 root
tests/      PHPUnit tests, mirror src/
docs/       optional documentation by chapter, see Documentation
.github/    workflows and issue templates (template-managed)
```

The code quality tools live in the root `require-dev`, not in an isolated `Tests/CGL/` project. Config files sit in the root: `.php-cs-fixer.php`, `phpstan.neon`, `rector.php`, `phpunit.xml`.

## Composer scripts

| Script | Purpose |
|--------|---------|
| `fix`, `lint` | Run `composer`, `editorconfig` and `php` (with `cgl`) |
| `fix:composer`, `fix:editorconfig`, `fix:php` | Single tools |
| `lint:composer`, `lint:editorconfig`, `lint:php` | Dry runs of the same |
| `sca`, `sca:php` | PHPStan |
| `migration`, `migration:rector` | Rector (with `rector`) |
| `test`, `test:coverage` | PHPUnit without and with coverage |

Packages may add scripts (`build:phar`, `demo`), never rename these.

## Workflows

Every workflow is a thin caller of `konradmichalik/reusable-github-actions`, pinned to a commit SHA with the release tag as comment. Renovate bumps the pin. Packages with a special setup set `own_tests` and keep their own `tests.yml`. `docs-check.yml` runs the repo-docs checker and markdownlint; it is not called `docs.yml` because packages with a documentation site already use that name.

## PHP versions

`composer.json` lists every supported minor as `~8.2.0 || ~8.3.0 || …` and sets `config.platform.php` to the lowest one. CI tests all of them with highest and lowest dependencies.

## Licenses

One of `GPL-3.0-or-later` (default), `GPL-2.0-or-later` or `MIT`, in `LICENSE.md`.

## Documentation

The standard is the repo-docs skill in [`konradmichalik/claude-repo-docs`](https://github.com/konradmichalik/claude-repo-docs): README and `docs/` for users, `CONTRIBUTING.md` for contributors, `docs/.concepts/` for the maintainer, a fixed chapter catalog, page patterns, and `scripts/check-docs`, which CI runs. It is not repeated here.

The template ships `/docs export-ignore` in `.gitattributes`, the documentation rule in `CONTRIBUTING.md` and `AGENTS.md`, `.github/pull_request_template.md` with the documentation checkbox, and `.github/workflows/docs-check.yml`, which reports findings as warnings until the package sets `warn-only: false`. It does not create `docs/`: a package starts with the README alone and adds chapters when it needs them.

## Tests

PHPUnit fails on warnings, notices, deprecations and risky tests. Assertions use `assertSame` unless two instances are compared by value.
