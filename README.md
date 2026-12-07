# Václav Vaník Coding Standard

The Václav Vaník Coding Standard `VVCS` is a set of [PHP_CodeSniffer](https://github.com/PHPCSStandards/PHP_CodeSniffer)
rules applied to my projects.

VVCS is inspired by [Doctrine Coding Standard](https://github.com/doctrine/coding-standard)
and heavily based on [Slevomat Coding Standard](https://github.com/slevomat/coding-standard).

## Requirements

- PHP `^7.3 || ^8.0`
- [Composer](https://getcomposer.org/download/)

## Installation

The recommended way to install VVCS is to use [Composer](https://getcomposer.org/download/)
in a dedicated `composer.json` file in your project, for example in the
`tools/php-coding-standard` directory:

```bash
mkdir --parents tools/php-coding-standard
composer require --working-dir=tools/php-coding-standard vaclavvanik/coding-standard
cp tools/php-coding-standard/vendor/vaclavvanik/coding-standard/phpcs.dist.xml tools/php-coding-standard/.phpcs.xml
cp tools/php-coding-standard/vendor/vaclavvanik/coding-standard/.gitignore tools/php-coding-standard/.gitignore
```

## Configuration

Dist configuration file: [phpcs.dist.xml](./phpcs.dist.xml). It is meant to be
placed in `tools/php-coding-standard/.phpcs.xml` and checks `../../src` and
`../../test` by default - adjust the `<file>` paths to match your project layout.

To enable or disable individual rules, edit `.phpcs.xml` - see the commented-out
examples in [phpcs.dist.xml](./phpcs.dist.xml).

### PHP 8.3 and newer

Projects on PHP 8.3 and newer can use the `VaclavVanikPhp83` ruleset instead of `VaclavVanik`. It adds rules
which need newer PHP, currently native type hints for class constants and format of union type hints.
Set `php_version` in `.phpcs.xml`:

```xml
<config name="php_version" value="80300"/>

<rule ref="VaclavVanikPhp83"/>
```

[Ruleset documentation](https://github.com/PHPCSStandards/PHP_CodeSniffer/wiki/Annotated-Ruleset).

## Usage

Fix:

`./tools/php-coding-standard/vendor/bin/phpcbf --standard=tools/php-coding-standard/.phpcs.xml`

Check:

`./tools/php-coding-standard/vendor/bin/phpcs --standard=tools/php-coding-standard/.phpcs.xml`
