# Product requirements

The goal is to show the throwing wrist's acceleration and estimate disc
release speed from one phone video. These requirements describe planned
behavior. See the [roadmap](roadmap.md) for status.

## Input and analysis

- **R01** Support one throw per iPhone or Android video. The thrower must
  be clearly identifiable with the front of the body visible. Allow modest
  changes in viewing angle and people in the background.
- **R02** Detect the disc automatically regardless of color. Track both
  wrists and compare their proximity to the disc over time before release.
  A two-handed setup must not determine the throwing arm.
- **R03** Determine anatomical handedness and forehand or backhand technique.
  Place the speed panel in the displayed video according to the table below.
- **R04** Handle real time and partial slow motion automatically. Prefer
  reliable timing metadata, then analyze the images. Require no manual
  timing corrections. Withhold physical speeds when timing is unresolved.
- **R05** Estimate camera angular velocity and compensate for camera motion
  in trails and speed measurements. Preserve the player's own movement.

| Class | Throwing arm | Technique | Speed panel |
| --- | --- | --- | --- |
| RHBH | Right | Backhand | Bottom right |
| LHFH | Left | Forehand | Bottom right |
| RHFH | Right | Forehand | Bottom left |
| LHBH | Left | Backhand | Bottom left |

## Output

- **R06** Show only the throwing wrist trail and speed panel by default.
  Require explicit options for landmarks, skeleton, or diagnostics.
  Keep disc tracking invisible. A visible disc trail is out of scope for now.
- **R07** Use pose and movement to select the trail window. Cover the main
  acceleration before release and a short follow-through. Avoid tracing
  the full rotation. Evaluate maximum reachback as a possible start and
  assess forehand and backhand separately.
- **R08** Map relative wrist speed within the throw to a continuous dark-to-light
  blue gradient. Equal speeds must have equal shades. Preserve each segment's
  color. Disc speed and throw phase must not control this gradient.
- **R09** Show current disc speed and release speed separately in km/h.
  Prioritize release speed. Estimate it at hand separation using multiple
  observations and retain it after release. Continue updating current speed
  during reliable flight until a confirmed stop or impact. Distinguish a
  collision from a tracking error.
- **R10** Show `--` for unavailable values. Allow time-weighted interpolation
  only for short gaps in current speed bounded by valid measurements.
  Never interpolate across an impact or unresolved release.
- **R11** Support export and temporary preview. Open the preview in a separate
  player window. Remove temporary output on close, interruption, or handled
  failure. Preserve the source video.

## Open decisions

Define supported camera angles, mirrored input behavior, exact trail boundaries,
maximum interpolation duration, and measurement tolerances. Decide how to
present partial results when the class is uncertain. The proposed fallback
is to report uncertainty without guessing the arm or panel position.
