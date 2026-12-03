<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Development-Environment-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Development-Environment-light.jpg">
  <img alt="HomePod Sensor Link — Development Environment" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Development-Environment-light.jpg" width="1800">
</picture>

# Development environment

Run the repository gate from a source checkout with Docker and Python 3 available.

```sh
sh scripts/validate.sh
```

The gate runs the pinned Home Assistant test matrix, coverage, typing, formatting, hassfest and repository checks. Test containers mount source read-only and run offline. See the [validation settings](https://github.com/barneyonline/ha-homepod-sensor-link/blob/main/devtools/validation.json) for the current versions and the [contribution guide](https://github.com/barneyonline/ha-homepod-sensor-link/blob/main/CONTRIBUTING.md#development-and-validation) for prerequisites.

## Focused commands

```sh
python3 scripts/check_repository.py
python3 scripts/check_public_content.py --history --require-git
sh scripts/validate_automation.sh
```

See the [contribution guide](https://github.com/barneyonline/ha-homepod-sensor-link/blob/main/CONTRIBUTING.md#development-and-validation) for running a single Home Assistant version and checking coverage. See the [packaging command](https://github.com/barneyonline/ha-homepod-sensor-link/blob/main/CONTRIBUTING.md#privacy-and-security) for a local build.

## Exact coverage policy

The gate requires 100% Python statement and branch coverage in every integration module on each pinned Home Assistant version, with zero excluded lines. Background task exceptions fail validation. The Node suite exercises GitHub issue and pull request automation. Codecov reports Python integration coverage.

## macOS helper checks

On macOS, run the synthetic helper check and build the normal binary into a new output directory.

```sh
sh scripts/test_macos_homekit.sh
sh scripts/build_macos_homekit.sh /tmp/homepod-helper-build
/tmp/homepod-helper-build/homekit-export --help
/tmp/homepod-helper-build/homekit-export --describe-query
```

The [macOS CI job](https://github.com/barneyonline/ha-homepod-sensor-link/blob/main/.github/workflows/validate.yml) runs these checks without signing or accessing a keychain. The Docker gate runs separately.

## Quality and release gates

Use the [quality checks](https://github.com/barneyonline/ha-homepod-sensor-link/blob/main/CONTRIBUTING.md#quality-checks) for the evidence inventory and stricter checks. The repository’s [release workflows](https://github.com/barneyonline/ha-homepod-sensor-link/blob/main/CONTRIBUTING.md#automation) build and verify artifacts for release preparation. Use [published releases](https://github.com/barneyonline/ha-homepod-sensor-link/releases) to check which changes users can install.

## Documentation and automation

Edit the Wiki on GitHub or in its separate Git repository. Keep the theme-aware banner pairs and review page links before publishing. See the [documentation workflow](https://github.com/barneyonline/ha-homepod-sensor-link/blob/main/CONTRIBUTING.md#documentation) for artwork and navigation.
