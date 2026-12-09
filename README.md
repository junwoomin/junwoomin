# Woomin Jun

**English** · [한국어](docs/README.ko.md)

Autonomous Driving AI · BEV Perception · Reinforcement Learning · NPU Kernel Optimization

I work on efficient perception, simulation and data generation, driving policies, and deployment on constrained hardware.

**Portfolio** · [English](https://github.com/junwoomin/portfolio) · [한국어](https://github.com/junwoomin/portfolio/blob/main/docs/README_ko.md) · [Notion portfolio · access required](https://app.notion.com/p/4295e838a145815da108f0a8fd7040ac)  
**Email** · [kpwoomin@gmail.com](mailto:kpwoomin@gmail.com)

[![LinkedIn](assets/linkedin.svg)](https://www.linkedin.com/in/%EC%9A%B0%EB%AF%BC-%EC%A0%84-61277b372/)

## Selected Publications

**21 published papers** (10 journal articles and 11 conference papers) and **1 accepted journal article**. Of 9 works presented at IEEE ICCE, Woomin Jun gave **6 oral presentations** (3 in 2025 and 3 in 2024). The proceedings include 5 of his talks and 3 papers presented by others. The proceedings status of his BEV transformation talk is unconfirmed. [Full publication and presentation list](docs/publications.md)

### Accepted journal article

- **AGILE-Q: Attention-Based CrossQ Control with Waypoint Guidance for Camera-Only End-to-End Driving**  
  Yechan Park†, **Woomin Jun†**, Sungjin Lee · *Robotics and Autonomous Systems*, accepted November 17, 2026.  
  I handled the CARLA setup and the full perception pipeline, including data collection design and acquisition, BEV segmentation, and traffic-light perception.  
  † Yechan Park and **Woomin Jun** are co-first authors. Jun is listed second of three.

### Published papers

- **[SAFE-Q: Safety-Aware End-to-End Driving Using CrossQ Deep Reinforcement Learning](https://doi.org/10.1109/JSEN.2025.3633658)**  
  Yechan Park†, **Woomin Jun†**, Sungjin Lee · *IEEE Sensors Journal*, 26(2), 2848–2855, 2026.  
  Multi-task perception, safety-aware local waypoints, and CrossQ-based driving control evaluated in CARLA.  
  † Yechan Park and **Woomin Jun** are co-first authors. Jun is listed second of three.

- **[A Comparative Study and Optimization of Camera-Based BEV Segmentation for Real-Time Autonomous Driving](https://doi.org/10.3390/s25072300)**  
  **Woomin Jun**, Sungjin Lee · First author (1/2) · *Sensors*, 25(7), 2300, 2025.  
  Implemented camera-based BEV segmentation models and evaluated FP16 compression and inference on NVIDIA Jetson AGX Orin.

- **[Performance Analysis of Cam-Lidar Fusion-Based BEV Segmentation in Weather and Day/Night Environments](https://doi.org/10.1109/ICCE63647.2025.10929954)**  
  **Woomin Jun**, Pusik Park, Sungjin Lee · First author (1/3) · *IEEE ICCE*, 2025.  
  Compared camera-only and camera–LiDAR fusion BEV segmentation across weather and day/night conditions.

- **[Synthetic Data Enhancement and Network Compression Technology of Monocular Depth Estimation for Real-Time Autonomous Driving System](https://doi.org/10.3390/s24134205)**  
  **Woomin Jun**, Jisang Yoo, Sungjin Lee · First author (1/3) · *Sensors*, 24(13), 4205, 2024.  
  Synthetic data augmentation and model compression for monocular depth estimation, with deployment evaluation on NVIDIA Jetson AGX Orin.

- **[Optimal Configuration of Multi-Task Learning for Autonomous Driving](https://doi.org/10.3390/s23249729)**  
  **Woomin Jun**, Minjun Son, Jisang Yoo, Sungjin Lee · First author (1/4) · *Sensors*, 23(24), 9729, 2023.  
  Multi-task configuration and optimization balancing perception accuracy, latency, and model size.

## Associate degree

**Dong Seoul University · Associate Degree in Engineering, Department of Electronic Engineering**

- Second major · Convergence Major in Autonomous Driving Mobility (SPC: Perception, Decision-Making and Control)
- Additional coursework · AI/Big Data Creative Convergence Track

## Awards

**KICS Outstanding Paper Award (Korean-language journal)** · November 20, 2025. Woomin Jun and Sungjin Lee received the award for [Research on BEV Segmentation for Autonomous Driving](https://doi.org/10.7840/kics.2024.49.10.1345), published in 2024.

**First Generative AI Learning Methods Competition · Bronze Award**  
October 30, 2024 · Dong Seoul University · Individual entry on GAN-based style transfer. [University results](https://ctl.du.ac.kr/ko/community/review/view/196)

<a href="https://github.com/junwoomin/portfolio/blob/main/assets/generative-ai-learning-bronze-2024.webp"><img src="https://raw.githubusercontent.com/junwoomin/portfolio/main/assets/generative-ai-learning-bronze-2024.webp" alt="2024 competition results showing the individual bronze award for GAN-based style transfer" width="360"></a>

**Connected Mobility Autonomous Driving Competition · Special Award**  
December 1, 2023 · Team Rover, Dong Seoul University · Team prize of ₩200,000. [Award photo](https://github.com/junwoomin/portfolio/blob/main/assets/connected-mobility-special-award.webp)

**Dong Seoul University Autonomous Driving Competition · Gold Award**  
November 24, 2022 · Held under the university’s specialization program for emerging industries.

<a href="https://github.com/junwoomin/portfolio/blob/main/assets/autonomous-driving-gold-2022.webp"><img src="https://raw.githubusercontent.com/junwoomin/portfolio/main/assets/autonomous-driving-gold-2022.webp" alt="Gold award ceremony at Dong Seoul University’s 2022 autonomous driving competition" width="480"></a>

## Selected Projects

| Project | Work and evidence | Stage / next focus |
| --- | --- | --- |
| **[Tenstorrent P100a](https://github.com/junwoomin/tenstorrent_p100a_project)** | Tuned VGG11 with TTNN, then studied core partitioning, L1 buffers, and data movement for a 1×1 → 3×3 → 1×1 ResNet bottleneck in TT-Metalium. | [Recorded timings](https://github.com/junwoomin/tenstorrent_p100a_project/blob/main/projects/block/results/resnet50_layer_timing.json) for batch 8 at 256 × 256 were 17.89 ms with the custom block and 15.31 ms with TTNN alone. |
| **[HBLR](https://github.com/junwoomin/HBLR)** | Analysis and correction of CARLA BEV ground-truth errors in lane markings, drivable areas, and road elevation. [Implementation](https://github.com/SungjinDavidLee/AGILEQ-Training/tree/main/data_gen). | Research module with visual comparisons and technical analysis. |
| **[SDV](https://github.com/junwoomin/SDV)** | CARLA experiment UI for sensor configuration → data collection → model training → result inspection. The basic workflow ran during development. [UI demo](https://youtu.be/Y6UTaquOltg) · [FMTC map / four-LiDAR demo](https://youtu.be/UsxVp50MeAM). | Working prototype during development; further work planned on reproducibility and experiment integration. |
| **[LRS — Low Resource Simulation](https://github.com/junwoomin/LRS)** | Lightweight 2D BEV simulation with vehicle dynamics, shared RL policy control of NPCs, multi-vehicle data collection, and an experimental PPO workflow. | Basic workflow ran during development; learning performance and data extraction throughput remain improvement priorities. |
| **[Real-Vehicle Integration](https://github.com/junwoomin/portfolio/blob/main/docs/projects.md)** | ERP42 hardware/software integration, RS232 communication, ROS control, camera-based lane keeping, multi-task perception, and 3D SLAM. | Vehicle demonstrations: [lane keeping](https://youtu.be/_pjnSMG2kxE) · [perception / SLAM](https://youtu.be/ng5Ybwfu_Hg). |

SDV was independently developed over approximately three months at KETI, following a senior principal researcher's suggestion. It was an exploratory prototype rather than a formal research project; development paused when I left KETI. The current public SDV and LRS snapshots still need work to reproduce the original development workflows.

## Next Development Priorities

- **LRS:** reduce per-tick overhead when extracting data from multiple vehicles, improve policy learning, and benchmark simulation and collection throughput.
- **SDV:** make the basic experiment workflow reproducible, strengthen integration with LRS and the FMTC CARLA map, and explore UniScene-inspired style transfer and data augmentation using real data or other simulator styles. CARLA validation and robustness evaluation are planned follow-up work.

[More projects, demonstrations, and research background →](https://github.com/junwoomin/portfolio)
