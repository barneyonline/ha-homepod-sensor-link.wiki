<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Development-Environment-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Development-Environment-light.jpg">
  <img alt="HomePod Sensor Link — Development Environment" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Development-Environment-light.jpg" width="1800">
</picture>

# Development environment

Python 3.14 runs in the official HA images. Docker is required; no local virtualenv or live installation is needed. `devtools/validation.json` holds the deliberate runtime/tooling matrix: HA 2026.11.0 with aiohomekit 4.0.1, pinned coverage/Ruff/Node/hassfest, and strict mypy 2.3.1 on HA 2026.11.0.

```sh
sh scripts/validate.sh
```

This runs working-content checks, repository/wiki contracts, host tooling/artifact tests, spelling and workflow syntax checks, the HA suite with exact coverage gates, strict typing, the 54-rule quality evidence audit, pinned hassfest, Ruff and Node behavior tests. Containers run without networking and mount source read-only. Reports go outside the source tree. Public tooling-image/package downloads during image construction require network access; test execution does not. `sh scripts/validate_automation.sh` runs the spelling/actionlint/metadata subset independently.

## Focused commands

```sh
python3 scripts/check_repository.py
python3 scripts/run_tests.py --version 2026.11.0 --output /tmp/homepod-link-tests
python3 scripts/check_coverage.py /tmp/homepod-link-tests/coverage.json
python3 scripts/check_public_content.py --history --require-git
python3 scripts/package.py --output /tmp/homepod-sensor-link-local.zip
```

Strict typing uses the image built by full validation:

```sh
docker run --rm --network none -v "$PWD:/project:ro" -w /project --entrypoint mypy homepod-link-quality:2026.11.0 --cache-dir /tmp/homepod-link-mypy custom_components/homepod_sensor_link
```

The image exposes the actual HA source through `MYPYPATH`. It checks every packaged module with strict options and no blanket missing-import suppression, disabled errors or excluded modules. Dynamic HAP/storage dictionaries are validated at boundaries; lifecycle objects, callbacks, collections, readings, config-entry runtime data and coordinator snapshots are typed. Narrow callable casts describe aiohomekit's incompletely annotated public methods. See [dependencies](https://github.com/barneyonline/ha-homepod-sensor-link/blob/main/CONTRIBUTING.md).

## Exact coverage policy

Every integration Python module must have **zero missing statements, zero missing branches and zero excluded lines** on the supported HA runtime. The checker compares the report against the complete on-disk module inventory and uses integer miss counts rather than rounded percentages. No tolerated-miss baseline remains. New modules enter the same gate automatically. Background task exceptions fail the runner even if unittest reports no failures.

The credential-panel Node suite separately requires **100% lines, branches and functions** for the production JavaScript. It simulates HA authentication, selected files, field input, size limits, session errors, server/network refusal, clearing secrets and removing the nonce.

## Quality and release gates

The [quality guide](https://github.com/barneyonline/ha-homepod-sensor-link/blob/main/CONTRIBUTING.md) describes all 54 rule targets and the release checklist. Run the stricter quality and release checks with:

```sh
docker run --rm --network none -v "$PWD:/project:ro" -w /project --entrypoint python homepod-link-quality:2026.11.0 scripts/validate_quality_scale.py --require-complete
docker run --rm --network none -v "$PWD:/project:ro" -w /project --entrypoint python homepod-link-quality:2026.11.0 scripts/validate_quality_scale.py --require-release-ready
```

The Git audit checks working files, staged content and reachable history, and requires actual Git metadata. Use generated identities in tests and keep real credentials, backups and household data out of source and reports.

## Documentation and automation

Documentation is maintained directly in this GitHub Wiki. Edit pages through GitHub or clone `https://github.com/barneyonline/ha-homepod-sensor-link.wiki.git`. Keep page content and navigation in that separate repository; the integration repository retains its README, contributing/security guidance and artwork.

Banner source images remain under `docs/images/wiki/` in the integration repository. Copy the selected light/dark pair into the Wiki's `images/` directory and preserve each page's theme-aware picture header. Check links and review changes before publishing. CI does not write to the Wiki.

The [contribution guide](https://github.com/barneyonline/ha-homepod-sensor-link/blob/main/CONTRIBUTING.md) contains repository validation, dependency and quality policies.

Every workflow defaults to `contents: read`; validation, reporting and package jobs retain read-only repository access. `validate.yml` keeps its existing `local`, `platinum` and `release` readiness modes. Standalone workflows add spelling/actionlint, current hassfest, HACS and quality-evidence checks. HACS uses only the job's read-only GitHub token in the pinned validator; it executes no repository integration code. It reads public repository metadata, so its check requires network access, unlike the runtime tests. Dependabot proposes weekly Action updates.

Four isolated issue/PR metadata jobs additionally receive `issues: write`, with `pull-requests: write` only for PR assignment/review. They check out literal trusted `main` with no persisted credentials. The sole `pull_request_target` workflow never checks out or executes PR-head code. Issue text is parsed as bounded data and never inserted into shell/code or logged; attachments are never fetched. Unrelated labels/comments are preserved, and only the bot's own guidance marker can be updated. Label and guidance workflows independently handle form events, because token-generated label events do not launch other workflows. Manual dispatch always previews; it cannot apply changes. Policy tests use disposable fixtures, including injection, forged-marker and API-failure cases.

`release-candidate.yml` builds a scanned development archive, SHA-256 sidecar and provenance tied to an exact clean source commit. `release-assets.yml` calls that builder, downloads its artifact and checks source identity, checksum, version, archive entries and component/licence boundaries. Both are manual, read-only artifact workflows. They do not create tags, publish releases, attach public assets or deploy. Wiki publication remains a separate authorised Git operation. See [repository standards](https://github.com/barneyonline/ha-homepod-sensor-link/blob/main/CONTRIBUTING.md) for the complete Enphase workflow comparison.

After validation succeeds, a separate Codecov job downloads this run's coverage artifact and uploads only `coverage.xml` from the supported HA runtime. The `CODECOV_TOKEN` secret is scoped to the pinned upload action and is never passed to validation or pull-request runs. Uploads run only on this repository's trusted `main`; forks skip reporting. The job checks out source without persisted Git credentials and executes no repository-authored shell commands. Uploader integrity verification remains enabled. Codecov configuration uses 100% project/patch targets; the exact local per-module and JavaScript gates remain authoritative for every pull request. The public badge reports Python integration coverage, while JavaScript is gated separately.

Deterministic performance regressions in `test_performance_storage.py` and `test_performance_publication.py` cover seven simulated days of audits, protected journal writes/fsyncs, 64-record defensive-copy isolation, and actual HA entity reports at 1, 16 and 64 devices. They compare operation counts rather than machine-dependent timing thresholds. Pairing checkpoints and fresh report verification remain mandatory.
