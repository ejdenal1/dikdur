# Changelog

## [1.0.0] - 2026-12-13

First public version.

- Watches your sitting posture through the webcam on five channels: neck
  shortening, head dropping forward, leaning toward the screen, shoulders
  rolling forward and leaning sideways.
- A short alert appears in the corner of the screen when a slouch lasts
  30 seconds, at most 4 times an hour; nothing is shown while you sit tall.
  Posture and break alerts have no buttons and disappear by themselves.
- No alerts while you are away or standing, and no neck alerts while you
  look down at your desk or phone.
- Guided calibration with a live camera preview: work normally while sitting
  tall, then show your usual slouch in three short steps (head forward,
  leaning in, leaning sideways); a step you never make can be skipped. A
  measured channel's limit comes from its own step (head dropping shares the
  head-forward step; shoulder rolling keeps a fixed limit) and can only be
  tighter than the default; a limit is looser only where your natural sway
  in the upright step already exceeds the default. Optional sharing of the
  numerical calibration results, which you can delete again from the
  Calibration page; it asks before sending the deletion request.
- Break reminder after long sitting (45 minutes by default), with an exercise
  matched to the channel you struggled with most.
- Dashboard: today's share of sitting tall with a short coach line, the last
  seven days, your change against last week, your streak and the last eight
  weeks. It reads only your local measurement files and refreshes at most
  once a minute while it is visible.
- Pause for 15 minutes, 1 hour or until you resume.
- Settings: start with Windows, break reminder, alert sound, language
  (Turkish, English or automatic) and update check.
- Daily new-version check (can be turned off); the news shows only in the
  window.
- "Feedback" link at the bottom of the window.
- Windows installer for the current user (no admin rights needed).
- Calmer window, calibration and alerts with a live status chip and motion
  that follows the Windows "reduce animations" setting.
- Optional corner indicator: a small posture symbol at a corner of the
  screen. Off by default; turn it on in Settings. It hides while an app runs
  full screen or a presentation is on, and never takes focus or clicks.
- The packaged self-test builds the whole window hidden (three pages, glyphs
  and the indicator image), so a module missing from the package is caught
  before release.
