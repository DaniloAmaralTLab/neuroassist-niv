# Decision: gesture detection is a hand-written algorithm, with no model

Status: accepted, revisable. Date: 2026-11-22. Revised: 2026-12-02.

## Context

The submission manual excludes AI model development, training, serving and evaluation. The
reviewer confirmed that a hand-written algorithm (frame differencing, optical flow, geometry,
thresholds, a state machine) is eligible and counts as a real hard core, while a trained model
or a pretrained vision library is not.

The first version of this decision used face landmarks that already existed. Landmarks normally
come from a pretrained model, and with them the rule is a single threshold, so that version is
withdrawn.

The GEST backend service stays a **registry**: it records which gesture types and detector
versions exist and which ones a station can detect. It never sees video.

## Decision

Detection is an algorithm written in this project, working directly on pixels. The full design
is in [detection-algorithm.md](detection-algorithm.md). In short:

- The caregiver marks the eye region once, at calibration.
- The region is tracked frame to frame by hand-written normalized cross-correlation, which
  handles head drift.
- An eye-closure signal is computed from frame differencing and edge energy in the region,
  normalized with running statistics, which handles poor light.
- A state machine with timing windows and refractory periods recognises the double blink and
  rejects spontaneous blinks.
- When image quality is too low, the detector reports `CANNOT_SEE` instead of staying silent.

Rules:

- No model is trained, fine-tuned, evaluated or served. No pretrained vision library
  (MediaPipe, dlib, OpenCV face or landmark detectors, or similar) is used. Plain image
  access (reading pixel arrays) is the only dependency.
- No dataset of real faces is collected. Test video is generated procedurally.
- Every threshold is plain configuration, set at calibration or in a file.

## Consequences

- Detection becomes the hard core of the project, and its quality is measured, not assumed
  (targets in [success-bar.md](success-bar.md)).
- Figures hold for the synthetic set only. Accuracy on real faces is not claimed.
- Two more sessions are needed: the synthetic video generator and the detector with its
  benchmark (see [session-plan.md](session-plan.md)).

## Open question for the program contact

Whether the project owner may record their own face (a healthy adult, not a patient) as an
extra sanity check outside the official figures. Until the contact agrees, only synthetic
video is used.
