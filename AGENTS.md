# Instructions for AI agents

You are aligning a PHP package repository with this template. The standard is defined by `template/` (the files) and `CONVENTIONS.md` (the rules). Read both before changing anything.

## Preferred path: Copier

1. Create a branch `chore/adopt-template`.
2. Run `copier copy --overwrite git@github.com:konradmichalik/php-package-template.git .` and answer the questions from the existing `composer.json` (name, namespace, description, license, lowest PHP version) and the existing workflows (`cgl`, `rector`, `own_tests`).
3. Review `git diff` file by file and restore project-specific content (see below).
4. Run `composer lint`, `composer sca`, `composer test`.
5. Commit with `chore: adopt php-package-template`.

For a repository with `.copier-answers.yml`: branch `chore/template-<version>`, `copier update --vcs-ref <tag> --defaults --skip-answered`, resolve conflicts, run the checks, commit with `chore: update to php-package-template <version>`. `_src_path` in `.copier-answers.yml` must be the Git URL, not a local path.

## What to keep from the existing repository

* `composer-require-checker.json` and `composer-unused.php`: the reusable CGL workflow runs both tools and reads these files from the root, so their symbol whitelists and exclusions stay. A package that never ran them can fail on first contact: `composer-require-checker` reports symbols that arrive transitively (add them to `symbol-whitelist`), `composer-unused` reports runtime-only requirements such as `symfony/framework-bundle` (add `NamedFilter` exclusions in `composer-unused.php`, each with a comment). Do not change the package's requirements to silence them
* Additional `require` and `require-dev` entries, extra `autoload` entries, `keywords`, `version`, `bin`, `extra` and `type` in `composer.json`. The template renders `type: library` and no `extra`, so Composer plugins (`composer-plugin`) and PHPStan extensions (`phpstan-extension`, `extra.phpstan.includes`) lose what makes them work until you restore it
* The dev constraints of the package when it supports PHP 8.1: `armin/editorconfig-cli`, `konradmichalik/php-cs-fixer-preset` and PHPUnit 11 need PHP 8.2, so the template's constraints do not resolve with `config.platform.php` 8.1
* `config.platform.php`: drop it when a CI job installs a dependency set that needs a higher PHP than the lowest supported one (for example a Symfony 8.1 pin that requires PHP 8.4), otherwise that job cannot resolve
* `.editorconfig` exceptions for generated or vendored files (`package-lock.json`, test fixtures without a final newline), the template's `.editorconfig` has none
* Extra Composer scripts (`build:phar`, `demo`, `docs:*`, `test:integration`)
* Project-specific rules and ignores in `phpstan.neon`, `rector.php` and `.php-cs-fixer.php`, and an existing `phpstan-baseline.neon`. Check that they still run with the tool versions of the template (Rector 2.9.3, `php-cs-fixer-preset` 0.4): removed options such as `strictBooleans` or `Rules\Set\Set` need migrating
* A custom `tests.yml` (answer `own_tests: true`) and extra workflows such as `docs.yml`, `phar.yml` or `docker.yml`
* `php-version` and other inputs of the reusable workflows
* `.gitattributes` export-ignore entries for files the package really has (`MIGRATION.md`, `examples`)
* `README.md`, `CONTRIBUTING.md`, `AGENTS.md`, `CLAUDE.md` (Copier keeps existing ones). Add missing sections by hand. If the instructions live in `CLAUDE.md`, move them into `AGENTS.md` and reduce `CLAUDE.md` to `@AGENTS.md`
* The package's `LICENSE` text and license identifier: answer `license` accordingly, then delete the old `LICENSE`

## What to remove

* `LICENSE` (replaced by `LICENSE.md`)
* `phpunit.xml.dist` once `phpunit.xml` exists. The same applies to `phpstan.neon.dist`: PHPStan prefers `phpstan.neon`, so a rendered file shadows the project's `.dist` and its excludes. Either delete the rendered file and keep the `.dist`, or move the project's content into `phpstan.neon`
* Leftover caches (`.php-cs-fixer.cache`, `.phpunit.result.cache`), the template writes them to `.build/`

## Afterwards

* Delete the `.gitkeep` files Copier created next to existing code in `src/` and `tests/`
* If PHPUnit reports configuration or deprecation problems, fix the tests or report it, do not remove the strict flags silently
* A committed `composer.lock` stays only if the package wants it. The template ignores it, remove the entry from `.gitignore` if the lock is meant to be tracked

## Packages without existing tooling

A package that had no PHP CS Fixer, PHPStan or Rector gets findings across `src/` and `tests/`. Keep the adoption commit free of code changes and add the follow-ups as separate commits in the same pull request:

1. `chore: adopt php-package-template` (tooling and metadata only)
2. `refactor: apply php-cs-fixer and rector` (mechanical, run the tests afterwards, turn `php_unit_strict` off with a comment if `assertSame` breaks them)
3. `chore: baseline existing phpstan findings` (`phpstan-baseline.neon`, included in `phpstan.neon`)

The header comment in `.php-cs-fixer.php` and `rector.php` says "Composer package". For other package types (`symfony-bundle`, `phpstan-extension`) the preset derives its own wording, so the autofix rewrites those two lines. Accept the change.

## Special cases

* `konradmichalik/php-cs-fixer-preset` and `rector-preset` cannot require themselves: keep their own `composer.json` and do not take over the `require-dev` line for the package itself
* A package without a `release.yml` (for example one that releases through a Phar workflow) gets the template's release workflow. Delete it if the package releases differently
* Check the default branch first. The template assumes `main`, rename `master` with `git branch -m master main` before adopting
* Start from a fresh `origin/<default branch>`, not from a stale local checkout

## Do not

* Change code in `src/` as part of the adoption
* Raise or lower PHP support, take the current lowest version
* Invent README sections outside the structure of the rendered `README.md`

Verify every claim against the repository, do not rely on general knowledge for project specifics.
