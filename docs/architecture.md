# Architecture proposal

Analyze the entire clip before rendering. Separate observations from estimates
so a change to colors or layout can reuse the same analysis. Library, model,
and storage choices remain open.

## Processing sequence

1. Read orientation and timing. Give each decoded frame a stable index and
   presentation timestamp. Maintain a separate timeline for physical motion.
2. Locate stationary background features, both wrists, body pose, and disc
   candidates in clean frames. Preserve alternatives when uncertain.
3. Compare observations forward and backward. Evaluate disc and wrist motion
   jointly before selecting the throwing arm. Avoid assuming handedness.
4. Bound release between last reliable contact and first reliable separation.
   Check subsequent flight. Use body rotation, arm trajectory, and exit direction
   to classify the throw. Derive the trail window from actual motion.
5. Estimate speed and uncertainty. Pass the result to a renderer that uses
   the [class table](requirements.md) and projects earlier trail points into
   the current view. Share rendering between export and preview.

## Analysis output

| Scope | Information |
| --- | --- |
| Clip | Orientation, analysis version, calibration, and assumptions |
| Frame | Index, presentation and capture times in seconds, timing source and uncertainty |
| Observation | Object, center in oriented pixels, visibility, extent, and quality |
| Camera | Transform, valid region, residual error, angular velocity in rad/s when supported |
| Throw | Arm, technique, trail window, release interval, possible impact, and uncertainty |
| Measurement | Time, value, unit, method, and status with a reason for missing values |

## Measurement assumptions

**Time.** Check whether metadata maps capture time to individual segments.
A single frame rate cannot describe local playback changes. Compare timing
with presentation timestamps to avoid double correction. Repeated frames,
background motion, and motion blur may help identify a change. Cadence alone
cannot establish a slowdown factor. Withhold affected physical speeds if
export has removed essential timing information.

**Camera.** Evaluate robust background alignment on points excluded from the
fit. An image transform can correct pixel motion. Angular velocity also needs
reliable camera geometry, rotation, and elapsed time. Check parallax, zoom,
and digital stabilization before attributing motion to rotation.

**Speed.** For motion approximately parallel to the image plane at constant
depth, test `v = 3.6 × s × D / (d × Δt)`. Here s is corrected displacement
in pixels, D is physical disc diameter in meters, d is apparent diameter
in pixels, and Δt is elapsed capture time in seconds. The result is in km/h.
Treat 0.21–0.22 m as an uncertain starting range. Perspective, occlusion,
and blur can invalidate scale. A single projection cannot uniquely recover
3D speed. Validate against independent release measurements. Never substitute
wrist speed for disc speed.

**Gaps.** Within the accepted gap duration, use
`v(t) = v₀ + (v₁ − v₀) × (t − t₀) / (t₁ − t₀)` between valid observations.
Distinguish interpolated values from observations. Interpolation cannot
provide independent evidence of release.
