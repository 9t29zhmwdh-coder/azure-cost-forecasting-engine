# Changelog

## [1.1.8] - 2026-12-06

### Changed

Dependency and CI updates merged since v1.1.7, each with green checks:

- ci(dependabot): monatlich und gruppiert (#60)
- chore(ci): bump the actions group across 1 directory with 5 updates (#50)
- chore(deps): Python-Abhaengigkeiten mit Hashes aktualisieren (#61)
- chore(deps): Python-Abhaengigkeiten komplett aktualisieren (#62)

---

## [1.1.7] - 2026-12-05

### Changed

Dependency and CI updates merged since v1.1.6, each with green checks:

- security(deps): verwundbare Pakete aus den Dependabot-Warnungen anheben (#57)

---

## [1.1.6] - 2026-10-12

### Changed

Dependency and CI updates merged since v1.1.5, each with green checks:

- chore(deps): bump the python group across 1 directory with 10 updates (#41)
- chore(ci): bump the actions group with 4 updates (#42)

---

## [1.1.5] - 2026-10-11

### Fixed

- The OpenSSF Scorecard badge in the README showed a broken image on GitHub. The live badge is fetched through GitHub's image proxy, which gives up after four seconds, and the Scorecard lookup behind it often takes longer. The badge is now a small image stored in `docs/badges/` with the score of the last release, so it always loads.

---

## [1.1.4] - 2026-09-30

### Changed

Dependency and CI updates merged since v1.1.3, each with green checks:

- chore(deps): bump ruff from 0.16.1 to 0.16.8 in the python group (#37)
- chore(ci): bump the actions group with 3 updates (#38)

---

## [1.1.3] - 2026-09-27

### Security

- The editable install in CI now runs with `--no-build-isolation`, so the build backend pinned in `requirements/ci.txt` builds it. Before, pip fetched a fresh, unpinned backend into an isolated environment for that one step, which undercut the hash-pinned installs from v1.1.2.
- Workflows call `python -m pip` rather than `pip`, because `pip.exe` cannot replace itself on Windows when the lock pins a newer pip.

---

## [1.1.2] - 2026-09-27

### Security

- Every package the CI and the release build install now comes from `requirements/ci.txt` with its hash checked (`pip install --require-hashes`). Before, the workflows took whatever version the package index served at that moment, which OpenSSF Scorecard marks down under pinned dependencies. The project itself is installed with `--no-deps`, and wheels are built with `--no-isolation` so the build backend is the pinned one rather than a fresh download.
- CI checks that `requirements/ci.txt` still matches `pyproject.toml`, starting from the committed pins, so a changed dependency cannot slip past the lock. Dependabot keeps the pins current.
- CI now runs `pip-audit` against the installed dependencies on every push and pull request; before, no step checked them for known vulnerabilities.

---

## [1.1.1] - 2026-09-27

### Security

- `SECURITY.md` links GitHub's private advisory form in full. The link was missing or relative, so OpenSSF Scorecard found no reporting channel and scored the policy 4 of 10.
- Vulnerabilities were to be reported as a public issue labelled `security`, which discloses them before a fix exists. Reports now go through the private advisory form only.
- The supported-versions table named a version line that is no longer current; it now says that the latest release gets security fixes.

### Changed

Dependency updates merged since v1.1.0:

- chore(ci): bump the actions group with 3 updates (#32)
- chore(deps): bump ruff from 0.16.0 to 0.16.1 in the python group (#31)

---

## [1.1.0] - 2026-09-25

### Added

- Trends per service and per resource group, in every output format. The README had promised both ("which resource group is trending in the wrong direction", "classifies each service"), but only the subscription total got a trend. A slope counts only when its t-statistic reaches 2, so services that merely fluctuate stay "stable".
- JSON, Markdown and HTML reports now list the anomaly days. Until now only the terminal table showed them.
- The demo spreads its services over three resource groups, so the new view has something to show.

### Fixed

- Live mode read no costs. The client asked the Consumption UsageDetails API (api-version 2023-03-01) for `pretaxCost`, a field that version no longer returns, so every record came in at 0; its date filter on `usageStart` is also not supported there. The client now uses the Azure Cost Management Query API, which Microsoft recommends because it is retiring UsageDetails. It returns daily cost per service and resource group directly, follows every result page and waits when Azure throttles. The required role stays Cost Management Reader.
- Rightsizing never fired. The threshold of 1.5% growth per day means doubling within about 50 days; it is now 0.25% per day (about 7.5% a month) with the same significance check as the trends.
- A cost spike could be reported with the wrong date when a service had days without cost, because its series was shorter than the calendar.
- A subscription with less than a week of history, or a rejected Azure request, ended in a Python traceback. Both now print one line and exit with code 1.
- The versions were out of step: `pyproject.toml` said 1.0.8 and `acfe.__version__` 1.0.0. Both now say 1.1.0.

---

## [1.0.9] - 2026-08-04

### Fixed

- The release workflow no longer fails when the release for a tag already exists. It called `gh release create` unconditionally and aborted with `a release with the same tag name already exists` whenever the release had come about some other way. The build had succeeded by then; only the step after it went red. In repositories that attach binaries the release was left with nothing to download, which is the same failure wearing a friendlier face.

---

## [1.0.8] - 2026-07-31

### Fixed

- The supported-versions table in `SECURITY.md` still listed `0.1.x`, a release line that no longer exists. Somebody reporting a vulnerability reads that table first, and it told them the current release was out of scope. It lists `1.0.x`.

---

## [1.0.7] - 2026-07-31

### Changed

- Both READMEs now open with the questions the tool answers, which are whether the quarter lands over budget and what is worth cutting first, rather than restating the four processing steps. `run --demo` is shown first so a visitor can try it without an Azure account, and a short paragraph sends people wanting live spend alerts to Azure Cost Management budgets instead.

---

## [1.0.6] - 2026-07-29

### Security

- The release workflow no longer grants `contents: write` for its whole run. The permission moves to the one job that publishes the release, and everything else runs with `contents: read`. OpenSSF Scorecard scores the Token-Permissions check 0 out of 10 whenever any workflow holds a top-level write permission, regardless of how little of the run needs it, so this single line was what held the check at zero.

---

## [1.0.5] - 2026-07-29

### Changed

Dependency and workflow updates merged since 1.0.4:

- chore(ci): bump the actions group across 1 directory with 4 updates

---

## [1.0.4] - 2026-07-28

### Changed

- CodeQL moved from GitHub's default setup to an advanced setup with a committed `.github/workflows/codeql.yml`. The default setup skips pull requests that touch no code of a given language, so a dependency pull request changing only a lock file reported `skipping` on the required `Analyze (...)` checks forever and could never be merged. The workflow runs on every pull request regardless of what changed and uses the `security-extended` query suite, which the default setup does not allow choosing. Required checks are unchanged.
- The CodeQL job requests only `security-events: write` beyond the workflow-level `contents: read`. Repeating read grants at job level is what OpenSSF Scorecard counts as excessive token permissions, and it costs the full `Token-Permissions` score.
- Dependabot now groups only minor and patch updates per ecosystem; majors arrive as individual pull requests. The previous grouping bundled breaking changes with urgently needed security patches into one unreviewable diff. Actions stay grouped wholesale. Follows `engineering-standards` v0.11.0.

## [1.0.3] - 2026-07-28

### Added

- `.github/dependabot.yml`, with grouped weekly updates. The file was missing, and without it there are no version updates at all: repository security alerts only fire for disclosed vulnerabilities, which is how action pins across this portfolio quietly went stale. Follows `engineering-standards` v0.10.0.

### Fixed

- 2 action references used a mutable version tag rather than a commit SHA. A tag can be moved to point at different code after the fact without the workflow file changing; a SHA cannot. All are now pinned, with the version in the comment, per `standards/ci-cd.md` section 2. Pinned at the version that was actually running rather than upgraded, so any major bump arrives as its own reviewable Dependabot PR.
- `actions/checkout` pins now carry the full version in the comment instead of a bare major, and all workflows use the same SHA.

## [1.0.2] - 2026-07-28

### Fixed

- CI ran `ruff check acfe/ cli.py tests/`, a path list that left `examples/run_demo.py` unchecked. Nothing was hiding there, it is clean, but any future code in `examples/` would have gone unreviewed. CI now checks the whole tree. See `engineering-standards` `standards/ci-cd.md` section 3: a stage is not kept green by narrowing what it looks at.
- Added `ruff format --check` to CI, which did not exist. It reformatted 5 files, all of it cosmetic line breaks and blank lines. 24 tests pass unchanged.

### Changed

- `ruff` is pinned to 0.16.0 instead of `>=0.4`. Without the pin the format check just added could turn red on unchanged source as soon as a new ruff changes what it considers formatted, per `engineering-standards` v0.7.0.

## [1.0.1] - 2026-07-20

### Changed

- OpenSSF Scorecard workflow and badge.
- `copilot-instructions.md` for consistent AI-assisted contributions.
- Fixed the stale `__version__` string in `acfe/__init__.py` (was 0.1.0, now matches the packaged version).
- Split the README's security/CI badges onto their own line, separate from the platform/tech/AI badges (they were rendering as a single merged line).

## [1.0.0] - 2026-07-18

First stable release: a real release pipeline now builds a wheel/sdist
and attaches it to every GitHub Release, the prerequisite for a 1.0
release per this portfolio's own SemVer discipline.

### Fixed
- The `acfe` console script was broken in any real installed environment: `[project.scripts] acfe = "cli:cli"` pointed at the top-level `cli.py`, but `[tool.setuptools.packages.find]` only packaged the `acfe/` package, so the built wheel never included `cli.py` and the installed command failed with `ModuleNotFoundError: No module named 'cli'`. Added `py-modules = ["cli"]`. Found and fixed by actually installing the built wheel into a fresh virtualenv and running the command, not just building it.
- `acfe --version` reported a hardcoded `"0.1.0"` regardless of the real installed version. Now reads it from package metadata (`importlib.metadata.version(...)`).

### Added
- Release workflow (`release.yml`) that builds a wheel and sdist on every `v*` tag push and attaches them to a GitHub Release. Previously there was no packaged distribution; users had to install from source.

## [0.1.3] (2026-07-12)

### Added

- README/README.de.md: "How it runs" callout, a real screenshot of a demo-generated HTML report (`docs/screenshot.png`), and an "In practice" paragraph, all missing until now.
- README.de.md: "App-Registrierung einrichten" (App Registration Setup), "Optimierungsempfehlungen" (Optimization Recommendations), and "GitHub Action Integration" sections, matching README.md; it was missing all three.
- "Uninstall/Cleanup" section (EN + DE).

### Fixed

- Removed em-dashes/en-dashes from GETTING_STARTED.md.
- Fixed ASCII-substituted umlauts throughout README.de.md ("naechsten", "lueckenlose", "Glaettung", "ueberschreiten", "taeglich", "Vollstaendige", "Benoetigte", "befuellen", "hoeher", "noetig", and more), including one in a section heading.

## [0.1.2] (2026-07-11)

### Added

- Documented Dual-Licensing readiness assessment in ROADMAP.md.

## [0.1.1] (2026-07-11)

### Fixed

- Updated SHA-pinned actions/checkout and actions/setup-python to their latest major versions in CI, since GitHub is deprecating the Node.js 20 runtime and the previously pinned versions (v4.2.2/v5.6.0) were being forced onto Node 24 and crashing during post-run cleanup.

## [0.1.0] (2026-06-18)

### Added

- Azure Consumption API client with OAuth2 client credentials (GET only)
- Usage normalization: per-service daily aggregation and missing-day gap filling
- Forecasting engine: linear regression, Holt two-parameter exponential smoothing, ensemble
- 80% prediction intervals for all forecast points
- Anomaly detection via z-score (configurable threshold, default 2.5)
- Cost optimization analyzer: Reserved Instance candidates, cost spikes, growing services
- Recommendations sorted by estimated monthly saving
- Output formats: terminal table, JSON, Markdown, HTML
- Demo mode with 90-day synthetic Azure usage data (no credentials required)
- CLI: `acfe run [--demo] [--history N] [--format FORMAT] [--output FILE]`
- pytest test suite covering forecasting, normalization and analyzer (35 tests)
- CI pipeline: ubuntu-latest + windows-latest, ruff + pytest
- Sample reports: JSON and Markdown
- Forecasting methodology documentation
- Azure setup guide
