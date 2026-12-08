# Human-like drag

Slider captchas and similar drag checks score both the environment and the pointer
stroke. The notes below come from an Alibaba slider (baxia/nc) in Chromium 156,
December 2026; other vendors may weigh signals differently.

## Environment

The challenge frame reads `navigator.webdriver` again during the drag, and no stroke
passes while it is true. `scripts/private-browser` keeps it false. Check the challenge
frame itself, for example `iframe.contentWindow.navigator.webdriver` for a same-origin
frame.

## Stroke

`scripts/human-drag X0 Y0 X1 Y1` presses at `X0 Y0`, drags to `X1 Y1`, and releases,
sending real X input through xdotool. Take the knob position from a fresh screenshot
and aim `X1` at the knob center's position at the end of the track.

The stroke has what passing drags had in common:

- Along the path, a minimum-jerk speed profile: zero speed at both ends, peak in the
  middle. A step-based ease with randomly spaced steps failed even after resampling it
  at 125 Hz and giving it a smooth sideways drift.
- Sideways, a slow drift of a few pixels. Fresh ±1 px noise on every sample failed even
  on a minimum-jerk path.
- Samples about every 8 ms.

Wandering before the drag, a curved approach to the knob, and overshoot-and-correct
made no difference.

## Attempts

Challenge services rate-limit and flag accounts after repeated failures. Space attempts
the way a person would, and stop to report when a stroke that passed before starts
failing. A retry inside a failed challenge sometimes keeps the old token: the same error
code returns with a different message. Trigger a fresh challenge from the page then.
