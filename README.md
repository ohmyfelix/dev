![](https://heatbadger.now.sh/github/readme/contributte/dev/)

<p align=center>
  <a href="https://github.com/contributte/dev/actions"><img src="https://badgen.net/github/checks/contributte/dev/master?cache=300"></a>
  <a href="https://codecov.io/gh/contributte/dev"><img src="https://badgen.net/codecov/c/github/contributte/dev"></a>
  <a href="https://packagist.org/packages/contributte/dev"><img src="https://badgen.net/packagist/dm/contributte/dev"></a>
  <a href="https://packagist.org/packages/contributte/dev"><img src="https://badgen.net/packagist/v/contributte/dev"></a>
</p>
<p align=center>
  <a href="https://packagist.org/packages/contributte/dev"><img src="https://badgen.net/packagist/php/contributte/dev"></a>
  <a href="https://github.com/contributte/dev"><img src="https://badgen.net/github/license/contributte/dev"></a>
  <a href="https://bit.ly/ctteg"><img src="https://badgen.net/badge/support/gitter/cyan"></a>
  <a href="https://bit.ly/cttfo"><img src="https://badgen.net/badge/support/forum/yellow"></a>
  <a href="https://contributte.org/partners.html"><img src="https://badgen.net/badge/sponsor/donations/F96854"></a>
</p>

<p align=center>
Website 🚀 <a href="https://contributte.org">contributte.org</a> | Contact 👨🏻‍💻 <a href="https://f3l1x.io">f3l1x.io</a> | Twitter 🐦 <a href="https://twitter.com/contributte">@contributte</a>
</p>

Development helpers and shortcuts for Nette and Tracy projects.

## Versions

| State       | Version | Branch   | Nette | PHP     |
|-------------|---------|----------|-------|---------|
| dev         | `^0.6`  | `master` | 4.0+  | `>=8.2` |
| stable      | `^0.5`  | `master` | 3.1+  | `>=8.1` |

## Installation

To install latest version of `contributte/dev` use [Composer](https://getcomposer.org).

```bash
composer require contributte/dev
```

## Usage

The package registers several global development shortcuts through Composer autoloading.

| Shortcut | Description |
|----------|-------------|
| `d` | Dump value |
| `dd` | Dump value and terminate |
| `ed` | Echo value and terminate |
| `fd` | Dump values in a foreach loop |
| `fdd` | Dump values in a foreach loop and terminate |
| `td` | Dump table |
| `tdd` | Dump table and terminate |
| `bd` | Dump value to Tracy bar |
| `wc` | Show where the call came from (backtrace) |
| `ss` | Convert value to shortcut |
| `e` | Show debug bar |
| `l` | Log message |
| `erd` | Throw error and dump parameters |
| `c` | Return instance |
| `cl` | Clone instance |
| `callback` | Call object method |

## Development

See [how to contribute](https://contributte.org) to this package. This package is currently maintained by these authors.

<a href="https://github.com/f3l1x">
    <img width="80" height="80" src="https://avatars2.githubusercontent.com/u/538058?v=3&s=80">
</a>

-----

Consider to [support](https://contributte.org/partners) **contributte** development team.
Also thank you for using this package.
