# Detection algorithm

Status: design, not yet built. Date: 2026-12-02.

How the patient station turns webcam frames into a double-blink event, with no trained or
pretrained model. Scope and rules: [gesture-detection-scope.md](gesture-detection-scope.md).
Targets: [success-bar.md](success-bar.md).

## Where it runs

On the patient station, in a Web Worker of the station page, on grayscale frames downscaled to
320×240 at up to 30 fps. The detector reports gestures and a heartbeat to the local
`edge-service` (see [fail-safe.md](fail-safe.md)).

## Pipeline

### 1. Calibration

The caregiver draws a box around one eye on a still frame. The detector stores:

- the eye patch as a template;
- the open-eye baseline of the closure signal (median of 3 s with eyes open);
- the closed-eye level (the patient is asked to close their eyes for 1 s; if they cannot, a
  default ratio of the baseline is used).

### 2. Tracking (head drift)

Each frame, the template is searched in a window around its last position with normalized
cross-correlation, written by hand. Rules:

- Best score below a threshold for 0.5 s → tracking is lost → `CANNOT_SEE`.
- The template is refreshed slowly (blended) only while the eye is judged open, so a closed
  eye never becomes the reference.

### 3. Closure signal (poor light)

Inside the tracked patch:

- **Edge energy**: sum of absolute horizontal gradients. An open eye has strong edges (iris,
  lid line); a closed eye has fewer.
- **Frame difference**: mean absolute difference from the previous frame, which marks the lid
  moving.

Both are normalized by the running mean and standard deviation of the patch brightness, so a
uniform change of light does not look like a blink. The signal is the edge energy relative to
the calibrated open and closed levels, smoothed over 3 frames.

### 4. Image quality

If patch contrast (standard deviation of brightness) stays below a threshold for 1 s, the
detector stops judging closure and reports `CANNOT_SEE`. That is shown on the bedside screen
and sent to the caregiver within ≤ 2 s. It is never silent.

### 5. State machine (double blink)

```
OPEN --signal < close_th--> CLOSED_1 --signal > open_th--> GAP --signal < close_th--> CLOSED_2 --signal > open_th--> DETECTED
```

- Hysteresis: `close_th` < `open_th`, so noise near one threshold does not toggle the state.
- Each closure must last between 120 ms and 600 ms. Shorter is noise, longer is a rest or sleep.
- The gap between the two closures must be between 100 ms and 700 ms.
- The whole gesture must fit in 1.5 s.
- After `DETECTED`, a refractory period of 3 s ignores further blinks.
- Any timing rule broken → back to `OPEN`.

All values are configuration, not code constants.

## Synthetic test video

A generator draws a procedural face (ellipses for head, eyes, iris and lids) and writes clips
with a ground-truth file of gesture times. Parameters:

| Parameter | Range |
|---|---|
| Brightness | 100% down to 40% |
| Sensor noise | Gaussian, σ 0 to 12 grey levels |
| Head drift | up to 40 px, up to 20 px/s |
| Spontaneous blinks | 10 to 20 per minute, single, random timing |
| Double blink timing | inside and just outside the state-machine windows |

Positive clips contain double blinks. Negative clips contain only spontaneous blinks, drift and
light changes, and total at least 10 h.

## Benchmark

One script runs the detector over the synthetic set, matches detections to ground truth and
prints detection rate per light level, false alarms per hour and latency percentiles. It exits
non-zero if any target in [success-bar.md](success-bar.md) is missed. The generator seed and
parameters are published with every result.
