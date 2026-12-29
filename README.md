<div align="center">

# Shashank Jangid

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=2800&pause=1000&color=FF6B00&center=true&vCenter=true&width=780&lines=M.Tech+AI+%40+IIT+Jodhpur+%7C+Founder+%40+Orange+Future+Tech;NVIDIA+CUDA+C%2B%2B+%26+CUDA-Q+%7C+GPU+Compute+%26+Vision;Industrial+IoT+%26+Data+Center+Telemetry+(THSTI);Apache+Open-Source+AI+Agents+%7C+LangGraph+%26+MCP;Full-Stack+Engineering+%7C+React+%2B+Next.js+%2B+FastAPI" alt="Typing animation" />

<br/>

<a href="https://orangefuturetech.com"><img src="https://img.shields.io/badge/Orange_Future_Tech-orangefuturetech.com-FF6B00?style=for-the-badge&logo=icloud&logoColor=white" /></a>
<a href="https://shashankjangid.vercel.app"><img src="https://img.shields.io/badge/Portfolio-shashankjangid.vercel.app-0A0A0A?style=for-the-badge&logo=vercel&logoColor=white" /></a>
<a href="https://cardgen.shashankjangid.vercel.app"><img src="https://img.shields.io/badge/CardGen_Platform-cardgen.shashankjangid.vercel.app-1C1C1C?style=for-the-badge&logo=buffer&logoColor=FF6B00" /></a>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=ShashankJangid&style=flat-square&color=FF6B00&label=profile+views" />

</div>

<br/>

---

I operate at the intersection of **AI systems**, **NVIDIA GPU / CUDA compute**, **industrial IoT & data center telemetry**, **Apache open-source tooling**, and **React / full-stack software** — building systems that run in the real world, not just in notebooks.

Currently pursuing **M.Tech in AI at IIT Jodhpur** and running **[Orange Future Tech](https://orangefuturetech.com)** — delivering industrial automation, data center telemetry, robotics R&D, and production AI platforms.

> Open to **AI/ML Engineer**, **CUDA / GPU Systems**, **Industrial IoT / Infrastructure**, **Full-Stack (React / Next.js)**, or **Robotics Software** roles. Available for full-time, contract, and consulting engagements.

---

### Industrial IoT, Data Center & Infrastructure (THSTI & Campus Systems)

| Project | Description | Stack |
|---|---|---|
| **THSTI Data Center Telemetry & PDU Monitoring** | Production offline-ready Indian Government Data Center monitoring — 20 Windows Servers (Active-Only mTLS), 10 NAS & 5 Switches (SNMPv3 `authPriv` + RFC 5425 TLS Syslog), 6 Smart PDUs/ATS & Dual-PSU BMCs (Redfish + Schneider/Selec Modbus 5-state engine), and 16–20 RS-485 SHT35/45 probes via PoE ESP32-S3 gateways (TLS 1.3 mTLS MQTT, ASHRAE TC 9.9, Teltonika SMS alerts) | `Zabbix 8.0` `TimescaleDB` `ESP32-S3` `Modbus` `Redfish` `MQTT` `RHEL 9` |
| [**ESPBasics**](https://github.com/ShashankJangid/ESPBasics) | Zero-dependency modular utility library for ESP32 and ESP8266 (WiFi manager, LittleFS storage, OTA, web server, timer, GPIO, logging) | `C++` `ESP32` `ESP8266` `OTA` |
| [**DPSI_School_Bell**](https://github.com/ShashankJangid/DPSI_School_Bell) | Production ESP32 autonomous campus bell (`V31.0`) + Industrial Cloud IoT Bell architecture — dual NTP + offline flash sync, mDNS web UI, OTA, 45s hardware watchdog, relay control | `C++` `ESP32` `MQTT` `IoT` |
| [**distributed-db-sharding**](https://github.com/ShashankJangid/distributed-db-sharding) | Consistent hash ring sharding engine with MD5 virtual nodes, scatter-gather query router (15,000+ QPS), and automated failover | `C++` `Python` `PostgreSQL` `Bash` |
| [**enterprise-cicd-pipeline**](https://github.com/ShashankJangid/enterprise-cicd-pipeline) | 6-stage automated test matrix (Smoke, Alpha/Beta, Security, SLA, Compliance, Regression) with zero-downtime Blue-Green & Canary rollouts | `CI/CD` `GitHub Actions` `Docker` `Kubernetes` `FastAPI` |

---

### NVIDIA, CUDA & GPU Compute Projects

| Project | Description | Stack |
|---|---|---|
| [**cudaq-pulse**](https://github.com/ShashankJangid/cudaq-pulse) | Pulse-level quantum control for the **NVIDIA CUDA-Q** platform — write, calibrate, and schedule quantum control pulses in Python, compiled with MLIR | `NVIDIA CUDA-Q` `Python` `MLIR` `Quantum` |
| [**gpu-monte-carlo-option-pricing**](https://github.com/ShashankJangid/gpu-monte-carlo-option-pricing) | High-throughput GPU Monte-Carlo option pricing and portfolio risk analysis engine | `CUDA C++` `NVIDIA` `Finance` |
| [**cuda-edge-detection**](https://github.com/ShashankJangid/cuda-edge-detection) | Shared-Memory & Constant Sobel + 4-stage Canny GPU pipeline with Roofline analysis and Nsight profiling (59× speedup, <0.8ms/1080p frame) | `CUDA` `C++17` `Nsight` `TensorRT` `OpenCV` |
| [**AI-From-Scratch**](https://github.com/ShashankJangid/AI-From-Scratch) | Production Generative AI and LLM architecture built strictly from scratch with RoPE, RMSNorm, and SwiGLU | `PyTorch` `CUDA` `Transformers` |

---

### Apache, AI Agents & ML Systems

| Project | Description | Stack |
|---|---|---|
| [**magpie**](https://github.com/ShashankJangid/magpie) | Agent-assisted maintainership and development framework for **Apache** projects — Triage, Mentoring, Drafting (agent-authored fixes with human review), and Pairing skills | `Apache` `AI Agents` `OSS` `Python` |
| [**reevesagents**](https://github.com/ShashankJangid/reevesagents) | Open-source orchestrator to run Claude Code, Codex, Kimi, OpenCode, Hermes & 22+ coding agents side-by-side via CLI, TUI, Web UI, or MCP | `MCP` `Agents` `CLI` `Web UI` |
| [**aegis-stack**](https://github.com/ShashankJangid/aegis-stack) | Production-ready FastAPI platform with modular components and a built-in control plane | `FastAPI` `Python` `Docker` |
| [**ai-agent-framework**](https://github.com/ShashankJangid/ai-agent-framework) | Multi-agent orchestration with LangGraph — Supervisor-Worker flows, Critic reflection loop, checkpointed vector memory | `LangChain` `LangGraph` `MCP` `Pydantic` |
| [**ple-harness**](https://github.com/ShashankJangid/ple-harness) | Autonomous agent harness for Google Physical-Engineering's Last Exam (PLE) Kaggle competition | `Python` `Agents` `Kaggle` |
| [**Eagles-Eye**](https://github.com/ShashankJangid/Eagles-Eye) | High-precision AI camera and student attention monitoring with LMS sync and parent escalation | `Computer Vision` `YOLO` `Python` |
| [**ai-exam-surveillance**](https://github.com/ShashankJangid/ai-exam-surveillance) | Autonomous proctoring suite with multi-student gaze & posture analysis and anomaly detection | `OpenCV` `PyTorch` `Vision` |
| [**MLOps-Pipeline**](https://github.com/ShashankJangid/MLOps-Pipeline) | End-to-end MLOps pipeline — DistilBERT fine-tuning on UCSD Goodreads, W&B tracking, Docker & FastAPI serving ([Kaggle](https://www.kaggle.com/code/shashankjangid/mlops-pipeline)) | `PyTorch` `HuggingFace` `W&B` `Docker` |

---

### React, Full-Stack Web & Enterprise Platforms

| Project | Description | Stack |
|---|---|---|
| [**orange-future-tech**](https://github.com/ShashankJangid/orange-future-tech) | Official **Orange Future Tech** web platform for enterprise software, industrial electronics/robotics, and STEM education | `React` `Vite` `Tailwind` `Three.js` |
| [**ID_PRO / CardGen Platform**](https://github.com/ShashankJangid/ID_PRO) | Institutional ID card software platform deployed for **IIT Jodhpur** (IIT Jodhpur Appreciation) — batch ingestion, QR codes, and re-issuance workflows | `TypeScript` `React` `Node.js` `Canvas API` |
| [**dpsi-exhibition**](https://github.com/ShashankJangid/dpsi-exhibition) | Interactive 360° WebGL exhibition & institutional web platform with GenAI concierge and Firebase backend | `React` `WebGL` `Firebase` `Three.js` |
| [**UPI_QR_TO_CRYPTO**](https://github.com/ShashankJangid/UPI_QR_TO_CRYPTO) | Production UPI QR-to-Crypto payment bridge with Nginx reverse proxy and containerized deployment | `React` `Node.js` `Nginx` `Web3` |
| [**Crypto-bot**](https://github.com/ShashankJangid/Crypto-bot) | Full-stack automated cryptocurrency trading bot with live dashboard and strategy engine | `React` `Node.js` `TypeScript` |
| [**enterprise-dms**](https://github.com/ShashankJangid/enterprise-dms) | Production document management system with RBAC, audit trails, versioning, and REST API | `TypeScript` `PostgreSQL` `Docker` |

---

### Robotics & Embodied AI

| Project | Description | Stack |
|---|---|---|
| [**Unitree_G1**](https://github.com/ShashankJangid/Unitree_G1) | Simulation, Cartesian teleoperation, motion recording, and hardware deployment framework for the **Unitree G1** humanoid robot | `Python` `C++` `Robotics` |
| [**Unitree_Z1_SDK**](https://github.com/ShashankJangid/Unitree_Z1_SDK) | Precision SDK & controller for the Unitree Z1 arm — CAN bus communication, joint-space & task-space trajectories | `C++` `ROS2` `Kinematics` |
| [**lerobot**](https://github.com/ShashankJangid/lerobot) | End-to-end robot learning workflows built on Hugging Face LeRobot | `PyTorch` `Robotics` `Python` |
| [**Blimp-Club-Project**](https://github.com/ShashankJangid/Blimp-Club-Project) | Autonomous aerial robotics / drone platform for Swarm Robotics | `C++` `Embedded` `Swarm` |

---

### Tech Stack

<p align="left">

**Languages & GPU**<br/>
<img src="https://img.shields.io/badge/NVIDIA_CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white" />
<img src="https://img.shields.io/badge/CUDA--Q-76B900?style=for-the-badge&logo=nvidia&logoColor=white" />
<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white" />
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
<img src="https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white" />

<br/><br/>

**AI · ML · Agents**<br/>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
<img src="https://img.shields.io/badge/TensorRT-76B900?style=for-the-badge&logo=nvidia&logoColor=white" />
<img src="https://img.shields.io/badge/LangGraph-22314E?style=for-the-badge&logo=langchain&logoColor=white" />
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
<img src="https://img.shields.io/badge/MCP-111111?style=for-the-badge&logo=anthropic&logoColor=FF6B00" />
<img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" />
<img src="https://img.shields.io/badge/YOLO-FF6B00?style=for-the-badge&logo=ultralytics&logoColor=white" />
<img src="https://img.shields.io/badge/W%26B-FFBE00?style=for-the-badge&logo=weightsandbiases&logoColor=black" />

<br/><br/>

**Web · React · Backend**<br/>
<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Tailwind-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" />
<img src="https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />

<br/><br/>

**Industrial IoT · Data Center · Robotics**<br/>
<img src="https://img.shields.io/badge/Zabbix-D40000?style=for-the-badge&logo=zabbix&logoColor=white" />
<img src="https://img.shields.io/badge/TimescaleDB-FDB515?style=for-the-badge&logo=timescale&logoColor=black" />
<img src="https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white" />
<img src="https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=eclipse-mosquitto&logoColor=white" />
<img src="https://img.shields.io/badge/ROS2-22314E?style=for-the-badge&logo=ros&logoColor=white" />
<img src="https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white" />
<img src="https://img.shields.io/badge/Raspberry_Pi-C51A4A?style=for-the-badge&logo=raspberrypi&logoColor=white" />

<br/><br/>

**OSS · Cloud · Infra**<br/>
<img src="https://img.shields.io/badge/Apache-D22128?style=for-the-badge&logo=apache&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
<img src="https://img.shields.io/badge/Red_Hat_%2F_RHEL-EE0000?style=for-the-badge&logo=redhat&logoColor=white" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
<img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" />

</p>

---

### Activity

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=ShashankJangid&theme=github-dark-blue&hide_border=true&stroke=FF6B00&ring=FF6B00&fire=FF6B00&currStreakNum=FF6B00&currStreakLabel=E6EDF3&sideNums=E6EDF3&sideLabels=8B949E&dates=8B949E&background=0d1117" width="95%" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=ShashankJangid&bg_color=0d1117&color=FF6B00&line=FF6B00&point=ffffff&area=true&hide_border=true" width="100%" />
</p>
