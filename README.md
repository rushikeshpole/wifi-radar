# WiFi Radar — Motion Detection via Channel State Information (CSI) on ESP32-S3

Wi-Fi as a radar. Uses **Wi-Fi Channel State Information (CSI)** captured
on an ESP32-S3 to detect room motion — no camera, no PIR sensor, no host
computer. Everything runs on-device; results shown live on the onboard OLED.

---

## How it works

Wi-Fi signals reflect off moving objects. When someone moves in a room,
the multipath propagation of 802.11 signals changes — and these changes
are measurable in the **Channel State Information (CSI)**: the amplitude
and phase response of each OFDM subcarrier.

```
ESP32-S3 transmits Wi-Fi probe frames
        │
        ▼
CSI captured per packet (amplitude per subcarrier)
        │
        ▼
Variance / energy computed across subcarrier amplitudes
        │
        ▼
Threshold comparison → motion / no motion
        │
        ▼
OLED display updated live (no host needed)
```

**Key insight:** A static room → stable CSI. A moving person →
CSI variance spikes. No ML required for basic motion detection —
the physics does the work.

---

## Why this is interesting

- **Passive sensing** — uses existing Wi-Fi infrastructure, no dedicated
  sensors
- **Through-wall capable** — Wi-Fi penetrates walls; a camera cannot
- **Privacy-preserving** — no image data, only signal statistics
- **Fully embedded** — runs entirely on ESP32-S3, no Raspberry Pi,
  no cloud, no host computer

---

## Hardware

| Component | Role |
|-----------|------|
| ESP32-S3 | CSI capture, processing, display |
| OLED (SSD1306) | Live motion indicator output |
| 802.11 Wi-Fi | Signal source (uses existing network) |

---

## Technical Details

- **CSI API:** ESP-IDF `esp_wifi_set_csi()` — captures CSI callback
  per received packet
- **Subcarriers:** 52 OFDM subcarriers per packet (802.11n HT20)
- **Feature:** Per-packet amplitude variance across subcarriers
- **Detection:** Sliding window variance threshold
- **Update rate:** Real-time, driven by packet reception rate (~50–100Hz)
- **Display:** SSD1306 OLED over I2C, motion bar + status text

---

## Applications

- Room occupancy detection for smart buildings
- Security/intrusion detection without cameras
- Sleep monitoring (breathing motion detection)
- Robotics: passive environment sensing without dedicated sensors
