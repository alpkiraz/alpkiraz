# Alp Kiraz

Electrical and Electronics Engineering graduate (Istanbul Bilgi University) working on
R&D software where sensors, data and algorithms meet: state estimation, control,
embedded real-time systems and machine learning. I write Python and C++17, take
algorithms from simulation to hardware, and back results with measurements, tests and CI.

## IMU Attitude Pipeline: Estimation, Control, Telemetry and Fault Detection

One IMU pipeline, built in five stages. Each stage is a separate repository with its
own tests and GitHub Actions CI, and each one builds on the previous one.

```mermaid
flowchart LR
  A[Attitude estimation<br/>simulation] --> B[Roll control<br/>simulation]
  B --> C[ESP32 telemetry<br/>hardware]
  C --> D[Ground station<br/>PyQt6]
  D --> E[Anomaly detection<br/>PyTorch]
```

| Stage | Repository | What it does | Measured result |
|---|---|---|---|
| 1 · Attitude estimation *(simulation)* | [imu-attitude-estimation](https://github.com/alpkiraz/imu-attitude-estimation) | Complementary and Kalman filters with gyro-bias estimation; Python and a C++17 port | Roll RMSE 0.48° vs. 1.14° for the complementary filter on 5 unseen simulations; C++ matches Python to within 1e-15 rad |
| 2 · Roll control *(simulation)* | [pid-roll-control](https://github.com/alpkiraz/pid-roll-control) | PID with anti-windup and a cascade angle-rate loop for one axis of a multirotor with motor lag, saturation and wind gusts | On 5 unseen scenarios, mean ITAE −59 % and overshoot 13.8 % → 2.0 % against hand-picked gains |
| 3 · ESP32 telemetry *(hardware)* | [esp32-imu-telemetry](https://github.com/alpkiraz/esp32-imu-telemetry) | ESP32 reads an MPU6500 over I2C; two FreeRTOS tasks stream CRC-16-checked frames over UART at 100 Hz | 60,004 frames in 10 minutes, 0 lost, 0 CRC errors; resynchronises by itself after a board reset |
| 4 · Ground station *(hardware)* | [imu-ground-station](https://github.com/alpkiraz/imu-ground-station) | PyQt6 desktop app: live plots, artificial horizon, link health, recording and replay | Median redraw 1.8 ms at 30 FPS; gyro bias (−1.6, +1.1, +0.1) °/s, matching stage 3's measurement |
| 5 · Anomaly detection *(real recordings)* | [imu-anomaly-detection](https://github.com/alpkiraz/imu-anomaly-detection) | PyTorch autoencoder, statistical baseline and physics rules on sessions recorded with stage 4 | With the design frozen, mean recall at 1 % false alarms on three new recordings is 0.75, against 0.47 for the best single method; a frequency sweep shows where each detector is blind |

**How the stages connect:**
- The bias that the Kalman filter estimates in stage 1 is the bias that stage 3 measures on the real sensor.
- Stage 4 checks that bias a second time with its calibration button.
- Stage 5 turns the resting gyro bias into a physics rule for detecting a faulty gyro.
- The recordings that stage 5 learns from were made with stage 4, over the link from stage 3.

## Also

**Graduation project.** Subject-independent EEG emotion recognition on the DEAP
dataset (32 subjects), using leave-one-subject-out validation. Valence needs a median of only 8 channels,
which beats the full 32-channel montage (AUC 0.606 vs. 0.542, p = 0.019).

**Tools.** Python, C++17, PyTorch, NumPy, scikit-learn, PyQt6, ESP32, FreeRTOS, CMake,
PlatformIO, pytest, GitHub Actions
