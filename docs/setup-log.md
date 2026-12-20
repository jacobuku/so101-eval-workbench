# macOS Apple Silicon Bring-Up Log

## 2026-12-19 — Environment Setup
- Machine: MacBook Air (Apple Silicon)
- Tooling: `uv` (installed via Homebrew)
- Virtual Env: `.venv` (Python 3.10)
- Status: `lerobot` and `torch` imported cleanly (MPS verified)
- USB Serial Ports: TBD (next session)

## 2026-12-19 — Serial Mapping & Teleop Bring-Up
- Leader Port: `/dev/tty.usbmodem5C821080991` (`so101_leader_main`)
- Follower Port: `/dev/tty.usbmodem5C4C1241061` (`so101_follower_main`)
- SDK: `feetech-servo-sdk==1.0.0`
- Status: Calibration & basic teleoperation verified on macOS
