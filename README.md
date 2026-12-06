# Embedded Linux, Edge AI & Offline-First IoT Systems

Building practical, resilient hardware-software systems that run 24/7 on constrained edge hardware (Raspberry Pi 3B/4) — designed to keep working when cloud services, cellular towers, or rural internet connections fail.

---

## Featured Open-Source Projects

### 🛰️ [lemos-os-survival](https://github.com/renatoll22/lemos-os-survival)
**Autonomous 100% Offline Survival & Emergency OS for Raspberry Pi**
- Turns a Raspberry Pi into a self-contained Wi-Fi Access Point + captive portal requiring **zero internet** once provisioned.
- **Offline Knowledge & Navigation:** 6 Portuguese Kiwix ZIM archives (Wikipedia + medical + survival + tech) alongside a full Brazil PMTiles vector map (`MapLibre GL`) and an offline **A\* road routing engine** across 115,888 OSM junctions and 5,588 municipalities.
- **Field Emergency Utilities:** Interactive medical triage + 110 BPM audio/visual CPR metronome, local LAN text/voice communicator, encrypted local file vault, Chrony NTP sync, and hardened Linux kernel/Wi-Fi tuning (`zram`, `bbr`, WMM QoS fixes).

### 🐟 [smart-pond-feeder-pi](https://github.com/renatoll22/smart-pond-feeder-pi)
**Autonomous Edge-AI Pond Monitor & Calibrated Micro-Dosing Fish Feeder for Raspberry Pi 3B**
- Solves overfeeding in small rural fish ponds by pairing a commercial 12V high-flow feeder (~53 g/s) with a local Tuya Wi-Fi smart plug and an **Ordinary Least Squares (OLS) dead-time calibration model** ($R^2 \approx 0.99$) over pre-warmed persistent TCP/AES sockets to dispense repeatable **10–15 g** portions with triple-layer fail-safe OFF watchdogs.
- **60-FPS GPU WebGL Night Vision (0% Pi CPU):** 5 real-time GLSL fragment shaders (*CLAHE HD*, *Multi-Scale Retinex*, *Military NVG*, *Ironbow Pseudo-Thermal*, and *Day+Night YCbCr color fusion* without turning on the floodlight).
- **Edge Computer Vision (<465 MB total system RAM):** Vectorized perpendicular ridge+valley biofilter water-jet tracker (<25 ms/frame) with PTZ dome-shift auto-recalibration, optical pond waterline gauge, dual-zone MOG2 + zoomed-crop MobileNet-SSD wildlife/person detection, direct binary DVRIP LED control, and a zero-SD-wear RAM ring buffer capturing 10s-before + 10s-after Full-HD feeding clips.

---

## Core Focus & Tooling

- **Edge & Embedded Linux:** Raspberry Pi OS, `systemd` cgroup hardening, LZ4 ZRAM, `nginx`, Wi-Fi watchdogs, Tailscale / WireGuard, offline-first networking
- **Computer Vision & Signal Processing:** OpenCV, MobileNet-SSD, WebGL / GLSL shaders, `go2rtc` (WebRTC / MSE / RTSP), FFmpeg zero-copy pipelines
- **Hardware & IoT Protocols:** Local Tuya AES TCP (`tinytuya`), XiongMai/Sofia binary DVRIP, ONVIF/RTSP, sensorless optical monitoring, empirical calibration modeling
- **Languages & Stack:** Python (Flask, Waitress, NumPy), Bash, JavaScript / HTML5 / SVG / GLSL, SQLite
