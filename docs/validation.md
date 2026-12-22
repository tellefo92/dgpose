# Validation plan

This plan covers the [product requirements](requirements.md). Phase 0
defines checks. It makes no claims about application accuracy.

## Acceptance checks

| Requirement | Exercise | Evidence required |
| --- | --- | --- |
| R01 | Vary phone platform, orientation, and background activity | Verify orientation, frame order, timestamps, and player identity |
| R02 | Compare both wrists and disc around release, including occlusions | Report wrong-arm decisions, false detections, coverage, and position error relative to disc diameter |
| R03 | Test panel placement for known classes separately from end-to-end recognition | All four placements must match. Report a classification confusion matrix including unknowns |
| R04 | Compare real time, partial slow motion, ramps, duplicates, and missing metadata | Check reconstructed time and segment boundaries against known timing. Suppress physical speed when timing is ambiguous |
| R05 | Exercise a fixed camera, known pans, zoom, and parallax | Measure residual motion on independent background points, angular velocity error, and speed consistency under camera motion |
| R06 | Inspect default export and each optional layer separately | No landmarks, skeleton, disc markers, or diagnostics by default |
| R07 | Compare trail boundaries with independently identified throw events for both techniques | Check coverage of acceleration and early follow-through. Report start and end errors |
| R08 | Repeat wrist speeds at different phases and vary only disc speed | Equal wrist speeds give equal shades. Faster motion is lighter. Check constant speed and stable historical colors |
| R09 | Compare with synchronized motion and independent release measurements | Report release timing, release speed, and instantaneous speed errors separately. Stop updating current speed at impact |
| R10 | Remove observations at uneven intervals, release, impact, and identity changes | Verify time weighting and interpolation status. Reject unsupported filling and extrapolation |
| R11 | Export and preview the same analysis. Close, interrupt, and simulate writer and player failures | Verify matching overlays, intact source, temporary file cleanup, and rejection of output paths that alias the source |

## Known answers

- A 0.215 m disc spanning 43 pixels and moving 20 pixels laterally in
  0.01 s gives 36 km/h. Eightfold playback stretching must preserve that
  estimate when the timing map is known.
- Background translation of −20 pixels and observed disc displacement of
  +30 pixels give +50 pixels after correction. Also check zero motion.
- For 40 and 80 km/h at 0 and 40 ms, an eligible gap at 10 ms gives
  50 km/h. An impact at 8 ms must prevent this interpolation.
- A single outlier at separation must not determine release speed.

## Decision rule

Pass every deterministic check. Before empirical evaluation, define numerical
limits for errors, minimum coverage, independent trials per group, and maximum
gap duration. Justify them from intended use, resolution, and reference
uncertainty. An unresolved limit blocks acceptance of the affected capability.

Report median and 95th percentile absolute error, signed mean error, and
uncertainty per throw. Separate measured, rejected, and interpolated values.
Include missing results in coverage denominators. Break down results by
class and recording conditions. Mark insufficient evidence explicitly.

For each phase, report the revision, commands, environment, requirement,
predefined limit, actual result, numerator, denominator, visual checks,
and decision. Distinguish passed, failed, blocked, and untested checks.
Resolve discrepancies and rerun affected checks and regressions before advancing.
