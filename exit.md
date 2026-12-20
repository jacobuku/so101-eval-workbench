# 48-Hour Hardware Exit Gate (Deadline: Mon, Dec 21, 2026 22:00 PST)

## Track A: Real-Hardware Loop (SO-101 on macOS)
Pass criteria (ALL must succeed before deadline):
- [ ] macOS detects leader & follower USB serial ports reliably (`/dev/tty.usb*`)
- [ ] `lerobot` environment installed cleanly on Apple Silicon
- [ ] Calibration + 10-minute teleoperation runs without motor disconnect
- [ ] Record at least 5 clean episodes in LeRobot dataset format

## Track B: Pure-Software Pivot (Triggered automatically if Track A fails)
- Freeze hardware debugging immediately.
- Pull public LeRobot datasets from Hugging Face Hub.
- Build an end-to-end **LeRobot Failure-Mode Annotation & Eval CLI/Web Tool** (episode replay, failure taxonomy tagging, success-rate breakdown report).
