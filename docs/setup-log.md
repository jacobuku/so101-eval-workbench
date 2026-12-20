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

## 2026-12-19 — Serial Mapping & 60 Hz Teleop Bring-Up
- Leader Port: `/dev/tty.usbmodem5C821080991` (`so101_leader_main`)
- Follower Port: `/dev/tty.usbmodem5C4C1241061` (`so101_follower_main`)
- SDK: `feetech-servo-sdk==1.0.0`
- Result: Calibration complete; smooth teleoperation verified at **60 Hz (16.67ms loop time)** on macOS Apple Silicon.
- Known Issue on Exit: `RuntimeError: Failed to write 'Torque_Enable' on id_=3 with '0' after 6 tries` during `robot.disconnect()`. Next step: reseat 3-pin servo cable on `elbow_flex` (id=3) and run 10-min stability test.
