# PHP package template

[Copier](https://copier.readthedocs.io/) template for Konrad Michalik's PHP packages: libraries, PHPStan extensions and Composer plugins. TYPO3 extensions use [typo3-extension-template](https://github.com/konradmichalik/typo3-extension-template) instead.

## What you get

* `composer.json` with the fixed script names `fix`, `lint`, `sca`, `migration`, `test`
* PHP CS Fixer (`konradmichalik/php-cs-fixer-preset`), PHPStan at level `max`, Rector, PHPUnit, EditorConfig and Composer normalize, all in the root `require-dev`
* GitHub workflows calling `konradmichalik/reusable-github-actions` (CGL, tests, release, security, scorecard, PR labels), all pinned to one release
* Renovate, issue templates, `SECURITY.md`, `CODEOWNERS`, `LICENSE.md`, `README.md`, `CONTRIBUTING.md`, `AGENTS.md`

## Usage

```bash
copier copy git@github.com:konradmichalik/php-package-template.git my-package
cd my-package
git init -b main
composer install
composer lint && composer sca && composer test
```

Pull later changes into an existing package with `copier update`.

## Questions

| Answer | Effect |
|--------|--------|
| `package_name`, `vendor`, `php_namespace`, `description` | Identity, README, `composer.json`. `vendor` is also the GitHub owner in README and workflow URLs |
| `maintainer` | GitHub user in `CODEOWNERS` and as assignee in the issue templates, an organization is not valid there |
| `license` | `GPL-3.0-or-later`, `GPL-2.0-or-later` or `MIT`, renders the matching `LICENSE.md` |
| `php_min`, `php_max` | Lowest and highest supported PHP version |
| `cgl` | `false` drops PHP CS Fixer and the CGL workflow |
| `rector` | `false` drops `rector.php` and the `migration` script |
| `own_tests` | `true` drops `.github/workflows/tests.yml` for packages with their own matrix, Coveralls, Phar or Docker setup |

## Conventions

See [CONVENTIONS.md](CONVENTIONS.md). Adopting the template in an existing package: see [AGENTS.md](AGENTS.md).
