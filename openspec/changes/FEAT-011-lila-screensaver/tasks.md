# FEAT-011-lila-screensaver - Tasks

## 1. Assets

- [x] Add the `idle` animation to `generate_eyes.py`
- [x] Regenerate the collection and verify the previous GIFs did not change
- [x] Document the animation in the collection README

## 2. Firmware

- [x] `LvglDisplay`: `NotifyUiActivity()` hook in `SetStatus()` and
      `ShowNotification()`
- [x] `LvglDisplay`: the clock update does not count as activity
- [x] `LcdDisplay`: the idle timer, the activity timestamp and the current
      emotion
- [x] `LcdDisplay`: start the screensaver only while the device is idle
- [x] `LcdDisplay`: stop it on any activity and restore the previous face
- [x] `LcdDisplay`: disable the screensaver when the collection has no
      `idle` emotion
- [x] `main/Kconfig.projbuild`: `LCD_IDLE_SCREENSAVER_TIMEOUT`

## 3. Documentation

- [x] `process/specs/FEAT_011/`
- [x] `process/ROADMAP.md`
- [x] `CHANGELOG.md`
- [x] `main/boards/wk-esp32s3-dev/README.md`

## 4. Verification

- [x] Host checks: `compileall`, `sync_skills --check`, `check_workflow.py`,
      unit tests, `build_lila.py --dry-run`, `check_format.py`
- [x] Firmware build with ESP-IDF 6.1 and the assets partition size guard
- [ ] Hardware: Lila falls asleep after the timeout
- [ ] Hardware: the wake word wakes her up and the face comes back
- [ ] Hardware: the clock keeps running while she sleeps
- [ ] Hardware: a conversation never leaves her asleep
