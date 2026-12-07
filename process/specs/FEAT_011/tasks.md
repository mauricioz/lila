# FEAT_011 - Tasks

Status: in progress · Owner: @mauricioz · Branch:
`devs/mauri/feat/FEAT_011-lila-screensaver` (stacked on FEAT_009, PR #8)

Each task is one reviewable commit or less. Mark `[x]` only when the code,
tests and docs for that task are in the same commit.

## 1. Spec and standards

- [x] Write `FEAT_011.md` against the display and asset code
- [x] Record the applicable standards (`process/standards/firmware-cpp.md`,
      `docs.md`, `security.md`)
- [x] Create the OpenSpec change `FEAT-011-lila-screensaver`

## 2. Assets

- [x] Add the `idle` animation to `generate_eyes.py`
- [x] Regenerate the collection and check that the 21 previous GIFs did not
      change
- [x] Document the animation and the screensaver in the collection README

## 3. Firmware

- [x] `LvglDisplay`: `NotifyUiActivity()` hook, called by `SetStatus()` and
      `ShowNotification()`
- [x] `LvglDisplay`: write the clock without counting it as activity
- [x] `LcdDisplay`: the idle timer, the activity timestamp and the current
      emotion
- [x] `LcdDisplay`: start the screensaver when the device is idle and the
      screen has been quiet for the timeout
- [x] `LcdDisplay`: stop it on any activity and restore the previous face
- [x] Disable the screensaver silently when the collection has no `idle`
      emotion
- [x] `main/Kconfig.projbuild`: `LCD_IDLE_SCREENSAVER_TIMEOUT`

## 4. Tests

- [x] Unit test: the collection ships the 21 server emotions plus `idle`
- [x] Build: the firmware compiles with the new timer and the new option
- [x] Build: the assets partition still fits with the new animation

## 5. Documentation

- [x] `process/ROADMAP.md`
- [x] `CHANGELOG.md`
- [x] `main/boards/wk-esp32s3-dev/README.md`

## 6. Verification

- [x] `python -m compileall -q scripts`
- [x] `python scripts/sync_skills.py --check`
- [x] `python scripts/check_workflow.py`
- [x] `python -m unittest discover -s scripts/tests -v`
- [x] `python scripts/build_lila.py --dry-run`
- [x] `python scripts/check_format.py --base origin/main`
- [x] Firmware build with ESP-IDF 6.1 and assets partition check

## 7. Hardware (pending)

- [ ] Lila falls asleep after the timeout and wakes up on the wake word
- [ ] The clock keeps running while she sleeps
- [ ] The face that was showing comes back when she wakes up
- [ ] A conversation never leaves her asleep
