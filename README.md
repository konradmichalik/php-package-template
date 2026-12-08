<div align="center">

![icon](icon.png)

# `php-package-template`

</div>

[Copier](https://copier.readthedocs.io/) template for Konrad Michalik's PHP packages: libraries, PHPStan extensions and Composer plugins. TYPO3 extensions use [typo3-extension-template](https://github.com/konradmichalik/typo3-extension-template) instead.

Tooling, workflows and documentation files copied by hand from package to package drift apart. The files in [`template/`](template/) are the single standard, rendered from a handful of answers per package and stored in its `.copier-answers.yml`. [`CONVENTIONS.md`](CONVENTIONS.md) explains what that standard is.

> [!IMPORTANT]
> Personal development template, built for my own packages and not meant for general use. Expect breaking changes without notice.

## ✨ Features

- **Fixed Composer scripts**: `fix`, `lint`, `sca`, `migration` and `test`, the same in every package
- **Quality tooling in the root `require-dev`**: PHP CS Fixer (`konradmichalik/php-cs-fixer-preset`), PHPStan at level `max`, Rector, PHPUnit, EditorConfig and Composer normalize
- **Pinned CI**: workflows call `konradmichalik/reusable-github-actions` (CGL, tests, release, security, scorecard, PR labels), all pinned to one release
- **Repository files**: Renovate, issue templates, `SECURITY.md`, `CODEOWNERS`, `LICENSE.md`, `README.md`, `CONTRIBUTING.md` and `AGENTS.md`

## 🔥 Installation

### Requirements

- Copier ≥ 9.6 (`pipx install copier` or `brew install copier`)
- PHP 8.2 or higher in the generated package (8.1 only with own dev constraints)

## 🚀 Quick start

```bash
copier copy git@github.com:konradmichalik/php-package-template.git my-package
cd my-package
git init -b main
composer install
composer lint && composer sca && composer test
```

The package now has its tooling, workflows and documentation files. Pull later template changes into it with `copier update`.

## ⚙️ Configuration

Copier asks these questions on `copier copy`:

| Answer | Effect |
|--------|--------|
| `package_name`, `vendor`, `php_namespace`, `description` | Identity, README, `composer.json`. `vendor` is also the GitHub owner in README and workflow URLs |
| `author_name`, `author_email`, `copyright_year` | `composer.json` and file headers. An empty email is omitted |
| `maintainer` | GitHub user in `CODEOWNERS` and as assignee in the issue templates, an organization is not valid there |
| `license` | `GPL-3.0-or-later`, `GPL-2.0-or-later` or `MIT`, renders the matching `LICENSE.md` |
| `php_min`, `php_max` | Lowest and highest supported PHP version, they derive the `composer.json` constraint and the CI matrix |
| `cgl` | `false` drops PHP CS Fixer and the CGL workflow |
| `rector` | `false` drops `rector.php` and the `migration` script |
| `own_tests` | `true` drops `.github/workflows/tests.yml` for packages with their own matrix, Coveralls, Phar or Docker setup |

## 📚 Documentation

| Topic | What's inside |
|-------|---------------|
| [Conventions](CONVENTIONS.md) | Layout, Composer scripts, workflows, PHP versions, licenses and test rules the template implements |
| [Agent instructions](AGENTS.md) | How to adopt the template in an existing package |

## 🧑‍💻 Contributing

Please have a look at [`CONTRIBUTING.md`](CONTRIBUTING.md).

## ⭐ License

This project is licensed under [GPL-3.0-or-later](LICENSE.md).
