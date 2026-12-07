# Changelog

All notable changes to Lila are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Lila is a fork of [XiaoZhi AI Chatbot](https://github.com/78/xiaozhi-esp32).
Changes made upstream are not repeated here; this file tracks what Lila adds and
what it changes on top of the upstream baseline. Lila versions are independent of
the upstream `PROJECT_VER` in `CMakeLists.txt` (currently `2.5.3`); the Lila
version is the release tag and the heading below.

## [0.3.0] - 2026-11-10

The documentation release: Lila in Spanish, a home for the 3D-print files and a
step-by-step guide from an empty machine to a working device.

### Added

- `README.es.md`: the Spanish front page, with a language switcher in both
  files.
- `docs/lila-build-guide.md` and `docs/lila-build-guide.es.md`: the guide from
  installing ESP-IDF on Windows, Linux or macOS to configuring `.env`, building,
  flashing, printing the case and assembling it.
- The build guide gained a shopping list (BOM), copy-paste `.env`
  configuration recipes, per-connector wiring tables and assembly steps that
  each end with a verification checkpoint.
- `STL/`: the home of the `.stl` files of the Lila case, with a bilingual index
  (`STL/README.md`, `STL/README.es.md`) that names the target hardware, the
  naming convention, the print settings and the files still to come.
- `docs/variants/`: the build-variations chooser — one comparison matrix of
  what each variation changes — plus the circular-display and speaker pages in
  both languages, every page following the same five sections.
- `scripts/check_workflow.py`: `check_translations()`, `check_stl_index()` and
  `check_variants()`, so a missing translation, a broken language switcher, a
  section that only exists in one language, a variation page that deviates
  from the template or a chooser that disagrees with its pages fails the pull
  request.
- `main/assets/emoji/lila-gif/`: 22 animated 240x240 faces for Lila, one per
  emotion the server sends plus the resting face of the idle screensaver, with
  a Pillow generator and a README that documents the design and how to
  regenerate the collection. The eyes have long curved lashes, an eyeliner
  wing and a violet iris, and the whole set is about 271 KiB.
- An idle screensaver for the LCD layout: after 20 seconds without activity,
  and only while the device is idle, Lila rests her face with half-closed
  eyes, a drifting moon and blinking stars. The wake word, a notification, a
  message or any other device state wakes her up. The timeout is
  `LCD_IDLE_SCREENSAVER_TIMEOUT` and the resting face is the `idle` emotion
  of the collection, so a board without it keeps its current behaviour.

### Changed

- `README.md` and `README.es.md` link to the build guide, the build-variations
  chooser and the 3D-print index.
- `process/standards/docs.md`: DOC-2 now separates the upstream translations
  (not mirrored) from Lila's own translations (maintained here); DOC-16,
  DOC-17 and DOC-18 define the translation, 3D-print and build-variation
  rules, and the build guide links the chooser at the top.
- `process/ROADMAP.md`: v0.3.0 is the documentation release; the planned
  quality/automation and product milestones move to v0.4.0 and v0.5.0.
- `main/boards/wk-esp32s3-dev/README.md` links the guide and the STL index.
- The `wk-esp32s3-dev` build now packs the `lila-gif` collection and the 16 px
  common font instead of the stock 64 px PNGs and the 20 px font. The display
  renders a GIF as wide as the panel as a full-screen face behind the status
  text, while smaller collections and every other board keep the classic
  top-middle layout.
- `scripts/build_default_assets.py` resolves an emoji collection name against
  `main/assets/emoji/<name>` before the noto-fonts and `otto-gif` vendor
  locations, so a collection shipped in this repository can be selected by
  name.

## [0.2.0] - 2026-11-10

The development workflow release: specs, standards, skills, and CI.

### Added

- Spec-driven development with OpenSpec (`openspec/`) and per-feature specs in
  `process/specs/FEAT_XXX/`, including a template and task list.
- Process documentation: `process/README.md`, `WORKFLOW.md`, `STANDARDS.md`,
  `ROADMAP.md`, `TOOLING.md`, plus five area standards and an ADR for the
  PR-only policy.
- Vendored workflow skills in `.opencode/skills/` and `.claude/skills/`:
  `feature-pipeline`, `standards-injector`, `architecture-compliance-check` and
  `code-review-checklist`, with `scripts/sync_skills.py` enforcing parity.
- `scripts/check_workflow.py`: required files and links, `.env` policy, roadmap
  feature markers, skills parity and a secret scan.
- `scripts/check_format.py`: validates the C/C++ lines a branch changed with the
  pinned clang-format 23.1.5, so upstream style inside a patched file is not a
  failure.
- `scripts/pr.py`: creates and verifies pull requests against the repository in
  the `origin` remote and refuses `78/xiaozhi-esp32` as a target.
- PR-only `main`: `.github/workflows/pr-guard.yml` detects direct pushes,
  `.github/BRANCH_PROTECTION.md` documents the preventive ruleset, and
  `.github/PULL_REQUEST_TEMPLATE.md` carries the review gates.
- CI: `.github/workflows/ci.yml` runs compile checks, policy checks, skill
  parity, the host test suite, the build preview and `clang-format` on changed
  C/C++ files for every pull request.
- Manual firmware build workflow: `.github/workflows/firmware-build.yml` builds
  the configurable Lila image in the ESP-IDF 6.1 container.
- CodeGraph and RTK onboarding, including `.codegraph/` in `.gitignore`.

### Changed

- `AGENTS.md` now states the repository workflow and links the process docs.
- The root `README.md` documents the development workflow, the tooling and the
  checks every pull request runs.
- The root `README.md` is now a Lila-only front page: the copied upstream README
  body was removed, the upstream is credited and linked from a short "Upstream
  project" section, and the upstream translations `README_zh.md` and
  `README_ja.md` were deleted. The upstream keeps its own documentation and
  translations.
- Every pull request must target `mauricioz/lila:main`; the rule is stated in
  the workflow, the standards, the branch protection guide, the PR template and
  `AGENTS.md`, and the `PR target guard` CI step fails a pull request aimed at
  another repository or branch.
- Telegram and Tavily HTTP failures log a provider label instead of the request
  URL, so a bot token embedded in the Telegram URL never reaches the log.

### Fixed

- The `clang-format (changed lines)` CI job now resolves the diff base of a
  branch push to the fork point (`git merge-base origin/main HEAD`). The first
  push of a new branch reports no previous revision, and the job used to fall
  back to the root commit, which checked the whole upstream tree and failed on
  pre-existing upstream formatting.

### Security

- Documented the rule that URLs or bodies embedding a secret are never logged,
  and added a mechanical scan for committed token shapes.

## [0.1.0] - 2026-11-10

The first Lila release: a configurable build and two opt-in device tools.

### Added

- Lila identity and documentation, with credit to the upstream project.
- `.env`-driven build wrapper `scripts/build_lila.py` (board, variant, language,
  wake word, panel, credentials, extra sdkconfig, zip) with `--dry-run`.
- Custom MultiNet wake words from the CLI (`scripts/build.py --wake-word
  custom:<word>`), defaulting to `custom:lila`.
- Repeatable `--sdkconfig KEY=VALUE` overrides applied after derived options.
- `web.search` MCP tool backed by Tavily, registered only when
  `XIAOZHI_TAVILY_API_KEY` is set.
- `self.telegram.send` MCP tool delivered from a one-shot worker task, registered
  only when the bot token and chat id are set.
- Spanish + ST7789 240x240 hardware profile for the `wk-esp32s3-dev` board,
  including the 7-pin variant without a CS line.
- Board documentation for the wrapper, the display variants and both tools.

### Notes

- Upstream baseline: Wi-Fi/Ethernet/4G networking, WebSocket and MQTT+UDP
  transports, ESP-SR wake word, Opus audio pipeline, speaker recognition,
  OLED/LCD UI, camera input on supported boards, MCP, 39 interface languages and
  the full board matrix.
