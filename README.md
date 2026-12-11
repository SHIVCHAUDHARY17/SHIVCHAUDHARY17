<p align="center">
  <img src="assets/banner.svg" alt="Shiv Chaudhary - Computer Vision, Robotics and ML Engineering" width="100%">
</p>

<p align="center">
  <img src="assets/highlights.svg" alt="Highlights: 0.77 mIoU in adverse weather, 2.24x faster TensorRT INT8, 100% coverage with noisy, late and dropped sensor data, 48/48 correct test verdicts" width="100%">
</p>

<p align="center">
  <a href="Shiv_Chaudhary_Engineering_Portfolio.pdf"><img src="https://img.shields.io/badge/Portfolio-Download_PDF-8AE3CD?style=for-the-badge&logo=readthedocs&logoColor=0E1B2C&labelColor=0E1B2C" alt="Download portfolio (PDF)"></a>
  <a href="https://www.linkedin.com/in/shiv1716/"><img src="https://img.shields.io/badge/LinkedIn-shiv1716-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:shivchaudhary1716j@gmail.com"><img src="https://img.shields.io/badge/Email-shivchaudhary1716j%40gmail.com-0E1B2C?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Based_in-Ingolstadt,_Germany-087F6F?style=for-the-badge" alt="Ingolstadt, Germany">
</p>

I'm an automotive engineer (M.Eng., TH Ingolstadt) working on **perception, sensor fusion and robotics software**.
I have trained segmentation models that hold up in rain, fog, snow and night, synchronized camera and LiDAR streams in **ROS 2** on a real test vehicle, and written **C++** test tools for V2X hardware.
Each project below shows what I built, how I tested it, and the numbers I measured.

**Quick look:** &nbsp;🎓 Master's thesis at Fraunhofer IGCV &nbsp;·&nbsp; 🚗 2.5 years at the CARISSMA research center &nbsp;·&nbsp; 🤖 ROS 2 · C++ · Python · PyTorch

---

## 🎓 Featured: Master's thesis

### [Transformer-based semantic segmentation in adverse weather](https://github.com/SHIVCHAUDHARY17/adverse-weather-segmentation-thesis)
*Fraunhofer IGCV & TH Ingolstadt · submitted December 2025*

<p align="center">
  <a href="https://github.com/SHIVCHAUDHARY17/adverse-weather-segmentation-thesis"><img src="https://github.com/SHIVCHAUDHARY17/adverse-weather-segmentation-thesis/raw/main/mask2former_/acdc_actual_adverse/fog/overlay.png" width="24%" alt="Fog"></a>
  <a href="https://github.com/SHIVCHAUDHARY17/adverse-weather-segmentation-thesis"><img src="https://github.com/SHIVCHAUDHARY17/adverse-weather-segmentation-thesis/raw/main/mask2former_/acdc_actual_adverse/rain/overlay.png" width="24%" alt="Rain"></a>
  <a href="https://github.com/SHIVCHAUDHARY17/adverse-weather-segmentation-thesis"><img src="https://github.com/SHIVCHAUDHARY17/adverse-weather-segmentation-thesis/raw/main/mask2former_/acdc_actual_adverse/snow/overlay.png" width="24%" alt="Snow"></a>
  <a href="https://github.com/SHIVCHAUDHARY17/adverse-weather-segmentation-thesis"><img src="https://github.com/SHIVCHAUDHARY17/adverse-weather-segmentation-thesis/raw/main/mask2former_/acdc_actual_adverse/night/overlay.png" width="24%" alt="Night"></a>
  <br><sub>My final model on real ACDC scenes: fog · rain · snow · night</sub>
</p>

**Question:** can one segmentation model handle clear weather *and* rain, fog, snow and night?<br>
**Approach:** Mask2Former (Swin-L), alternating Cityscapes and ACDC batches, plus weather- and time-of-day supervision heads, tested in a seven-stage ablation study.

| Cityscapes mIoU | ACDC mIoU (adverse) | Gain on ACDC |
|:---:|:---:|:---:|
| **0.83** | **0.77** | **+14 pp** vs. Cityscapes-only Mask2Former |

Training on both domains drove most of the gain; weather and time supervision added smaller improvements, especially at night.

📄 [Read the full thesis (PDF)](https://github.com/SHIVCHAUDHARY17/adverse-weather-segmentation-thesis/blob/main/Report/THI_Master_Thesis_Shiv_Chaudhary_Transformer_Semantic_Segmentation_Adverse_Weather.pdf) &nbsp;·&nbsp; 💻 [Code and ablations](https://github.com/SHIVCHAUDHARY17/adverse-weather-segmentation-thesis)

---

## 🚗 Research experience

**CARISSMA, TH Ingolstadt · E2E DriveAI** &nbsp;<sub>2023–2024</sub><br>
Built a ROS 2 framework for end-to-end vehicle control with my supervisor: migrated the ROS 1 actuator drivers, wrote a camera–LiDAR timestamp sync node, built the dataset pipeline and trained a Transformer that forecasts speed and steering. Braking ran live on the test track.<br>
<sub><code>ROS 2</code> <code>Python</code> <code>C++</code> <code>PyTorch</code> <code>ResNet-18</code> <code>PointPillars</code></sub>

**CARISSMA, TH Ingolstadt · V2X** &nbsp;<sub>2024–2025</sub><br>
Wrote a C++ NMEA generator for repeatable hardware-in-the-loop tests on Cohda MK5 units; checked ETSI CAM / DENM / MAPEM timing and latency with PCAP and Wireshark.<br>
<sub><code>C++</code> <code>Linux</code> <code>TCP</code> <code>Wireshark</code></sub>

**Fraunhofer IGCV** &nbsp;<sub>2025–2026</sub><br>
Master's thesis (above), plus YOLO traffic-detection evaluation and camera–LiDAR calibration work.<br>
<sub><code>PyTorch</code> <code>Mask2Former</code> <code>YOLO</code></sub>

---

## 🛠️ Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/SHIVCHAUDHARY17/ros2-coverage-robot-sim"><img src="https://github.com/SHIVCHAUDHARY17/ros2-coverage-robot-sim/raw/main/docs/images/demo.gif" width="100%" alt="Coverage robot simulation demo"></a>
<h3><a href="https://github.com/SHIVCHAUDHARY17/ros2-coverage-robot-sim">Safe coverage robot in ROS 2</a></h3>
Perception, coverage planning and a safe controller for a waterjet-style nozzle, with injected sensor faults. Simulation only.<br>
<b>100 %</b> coverage under noise, latency and drops · lane error <b>40 → 3 mm</b> at 100 ms latency · <b>69</b> tests in CI<br>
<sub><code>ROS 2 Jazzy</code> <code>C++17</code> <code>Python</code> <code>OpenCV</code> <code>FastAPI</code> <code>Docker</code></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/SHIVCHAUDHARY17/hmi-multimodal-test-bench"><img src="https://github.com/SHIVCHAUDHARY17/hmi-multimodal-test-bench/raw/main/docs/images/example_timeline.png" width="100%" alt="HMI test bench timeline catching a delayed chime"></a>
<h3><a href="https://github.com/SHIVCHAUDHARY17/hmi-multimodal-test-bench">Automated HMI warning tests</a></h3>
Camera + microphone test bench: finds warning symbols, reads display text with OCR, classifies chimes and gives requirement-based PASS/FAIL verdicts.<br>
<b>48 / 48</b> correct verdicts · <b>0</b> missed faults · <b>2.4 ms</b> mean latency error<br>
<sub><code>Python</code> <code>OpenCV</code> <code>RapidOCR</code> <code>librosa</code> <code>ONNX</code> <code>pytest</code></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/SHIVCHAUDHARY17/Camera-LiDAR-Fusion"><img src="https://github.com/SHIVCHAUDHARY17/Camera-LiDAR-Fusion/raw/main/docs/sample_fused.jpg" width="100%" alt="Camera and LiDAR boxes fused on a KITTI frame"></a>
<h3><a href="https://github.com/SHIVCHAUDHARY17/Camera-LiDAR-Fusion">Camera–LiDAR fusion and tracking</a></h3>
Projects LiDAR boxes into the image, matches detections with the Hungarian algorithm and tracks them with a Kalman filter on KITTI.<br>
AP <b>0.39 → 0.85</b> (camera only → fusion, simulated LiDAR) · <b>0.62</b> MOTA<br>
<sub><code>Python</code> <code>YOLOv8</code> <code>KITTI</code> <code>OpenCV</code> <code>SciPy</code></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/SHIVCHAUDHARY17/optical-flow-pipeline"><img src="https://github.com/SHIVCHAUDHARY17/optical-flow-pipeline/raw/main/docs/comparison.jpg" width="100%" alt="Optical flow comparison"></a>
<h3><a href="https://github.com/SHIVCHAUDHARY17/optical-flow-pipeline">Optical flow and motion masks</a></h3>
Compares Lucas–Kanade, Farneback and RAFT-Small on traffic video and turns flow into moving-object masks; experiments logged in MLflow.<br>
LK <b>166 FPS</b> vs. RAFT <b>4.4 FPS</b> on a GTX 1650 · served with FastAPI + Docker<br>
<sub><code>Python</code> <code>OpenCV</code> <code>RAFT</code> <code>MLflow</code> <code>FastAPI</code></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/SHIVCHAUDHARY17/Monocular-Depth-Estimation"><img src="https://github.com/SHIVCHAUDHARY17/Monocular-Depth-Estimation/raw/main/docs/demo.gif" width="100%" alt="Monocular depth demo"></a>
<h3><a href="https://github.com/SHIVCHAUDHARY17/Monocular-Depth-Estimation">Monocular depth and TensorRT</a></h3>
Benchmarks MiDaS and Depth Anything V2, then deploys MiDaS-Small via PyTorch → ONNX → TensorRT with my own INT8 entropy calibrator and CUDA-event profiling.<br>
INT8 <b>2.24×</b> faster than FP32 on a GTX 1650 (<b>6.18 → 2.76 ms</b>)<br>
<sub><code>PyTorch</code> <code>ONNX</code> <code>TensorRT</code> <code>CUDA</code> <code>YOLO</code></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/SHIVCHAUDHARY17/traffic-mot"><img src="https://github.com/SHIVCHAUDHARY17/traffic-mot/raw/main/docs/output_frame.jpg" width="100%" alt="Multi-object tracking with vehicle counting"></a>
<h3><a href="https://github.com/SHIVCHAUDHARY17/traffic-mot">Traffic multi-object tracking</a></h3>
YOLOv8 + ByteTrack keep stable vehicle IDs across frames and count virtual line crossings; packaged as a CLI.<br>
Unit-tested counting logic · GitHub Actions CI<br>
<sub><code>Python</code> <code>YOLOv8</code> <code>ByteTrack</code> <code>pytest</code> <code>GitHub Actions</code></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/SHIVCHAUDHARY17/traffic-object-detection-yolo"><img src="https://github.com/SHIVCHAUDHARY17/traffic-object-detection-yolo/raw/main/results/example1_after.jpg" width="100%" alt="YOLO11 traffic detection"></a>
<h3><a href="https://github.com/SHIVCHAUDHARY17/traffic-object-detection-yolo">Traffic object detection (YOLO11)</a></h3>
Full workflow from label validation to training, inference and failure analysis on road-scene images.<br>
mAP50 <b>0.199 → 0.235</b> with the full training set<br>
<sub><code>Python</code> <code>YOLO11</code> <code>PyTorch</code> <code>BDD100K-style data</code></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/SHIVCHAUDHARY17/lane-detection-pipeline"><img src="https://github.com/SHIVCHAUDHARY17/lane-detection-pipeline/raw/main/docs/demo.gif" width="100%" alt="Lane detection demo"></a>
<h3><a href="https://github.com/SHIVCHAUDHARY17/lane-detection-pipeline">Classical lane detection</a></h3>
Color masks, edges, perspective transform and polynomial fits, with every intermediate stage saved so each step can be inspected.<br>
No deep learning, only OpenCV and NumPy<br>
<sub><code>Python</code> <code>OpenCV</code> <code>NumPy</code></sub>
</td>
</tr>
</table>

---

## 🧰 Tech stack

**Perception & ML** &nbsp;
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLOv8%20%2F%2011-111F68?style=flat-square)
![Mask2Former](https://img.shields.io/badge/Mask2Former-0E1B2C?style=flat-square)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![TensorRT](https://img.shields.io/badge/TensorRT-76B900?style=flat-square&logo=nvidia&logoColor=white)

**Robotics & hardware** &nbsp;
![ROS 2](https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Sensor fusion](https://img.shields.io/badge/Camera%20%2B%20LiDAR%20fusion-087F6F?style=flat-square)
![HiL](https://img.shields.io/badge/HiL%20%2F%20V2X-087F6F?style=flat-square)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)

**Software & testing** &nbsp;
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![GoogleTest](https://img.shields.io/badge/GoogleTest-4285F4?style=flat-square&logo=google&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)

---

<p align="center">
  <b>Open to roles in perception, robotics software, embedded AI and validation.</b><br>
  <a href="Shiv_Chaudhary_Engineering_Portfolio.pdf">Portfolio (PDF)</a> · <a href="https://www.linkedin.com/in/shiv1716/">LinkedIn</a> · <a href="mailto:shivchaudhary1716j@gmail.com">shivchaudhary1716j@gmail.com</a>
</p>
