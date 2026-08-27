<p align="center">
  <img src="assets/banner.svg" alt="Awesome Robot Operations Platform Banner" width="100%" />
</p>

<h1 align="center">🤖 Awesome Robot Operations Platform (RobOps)</h1>

<p align="center">
  <strong>A Curated Directory of Enterprise SaaS Platforms & Open-Source Projects for Autonomous Robot Fleet Management, Teleoperation, Mission Dispatch, Multi-Robot Interoperability & ROS 2 Observability.</strong>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Robot-Operations-Platform/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Robot-Operations-Platform?style=flat-square&logo=github&color=gold" alt="GitHub Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Robot-Operations-Platform/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Robot-Operations-Platform?style=flat-square&logo=github&color=blue" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Robot-Operations-Platform/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Robot-Operations-Platform/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg?style=flat-square" alt="License" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

---

## 📌 Overview & Scope

**Robot Operations (RobOps)** platforms provide the critical software foundation required to scale, operate, monitor, and coordinate heterogeneous fleets of physical robots (AMRs, AGVs, robotic arms, quadrupeds, inspection drones, and delivery robots). 

Key capabilities tracked across this ecosystem include:
- 📡 **Remote Teleoperation & Low-Latency Video Streaming (WebRTC / WebSockets)**
- 🗺️ **Multi-Robot Traffic Management & Fleet Interoperability (Open-RMF / VDA 5050)**
- 📊 **Robotics Observability, MCAP / ROS Data Logging & Real-Time Analytics**
- ⚡ **Autonomous Mission Planning, Dispatch & Facility System Integration (WMS / ERP / MES)**
- 🔄 **Over-the-Air (OTA) Edge Deployments & Containerized Robot Fleet Software Management**

---

## 📑 Table of Contents

- [☁️ SaaS & Hosted RobOps Platforms](#️-saas--hosted-robops-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🏗️ Architectural Reference Stacks](#️-architectural-reference-stacks)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [📜 Disclaimer & Safety Notes](#-disclaimer--safety-notes)

---

## ☁️ SaaS & Hosted RobOps Platforms

> 📊 **Market Size & Industry Structure**: The global Robot Operations (RobOps) & Autonomous Fleet Management software market is estimated at **$3.8 Billion in 2026** and is projected to reach **$10.5+ Billion by 2030** (CAGR ~22.5%). The sector is currently **moderately to highly fragmented** rather than winner-take-all, driven by distinct hardware ecosystems, specialized operational domains (warehouses, healthcare, outdoor agriculture, industrial manufacturing), and the accelerating industry adoption of open standards (e.g., ROS 2, Open-RMF, VDA 5050).

*The table below is sorted by **Company Size / Valuation / Revenue** in descending order.*

| Platform | Company Size / Valuation / Revenue | Description | Starting Pricing | Free Tier / Trial Limit |
| :--- | :--- | :--- | :--- | :--- |
| **[NVIDIA Isaac Mission Dispatch](https://developer.nvidia.com/isaac)** | **$3.0T+ Market Cap** (NASDAQ: NVDA) / ~$120B+ ARR | NVIDIA tools and frameworks for robot mission management, VDA 5050 fleet communication, Omniverse simulation, and Isaac robotics deployment. | Free & Open-Source (Apache 2.0); NVIDIA AI Enterprise starts at $4,500/GPU/yr | 100% Free & Open-Source under Apache 2.0 (unlimited robots, VDA 5050 dispatching, NGC microservices; Isaac Sim free for local development) |
| **[Intrinsic](https://intrinsic.ai/)** | **Alphabet Subsidiary ($2.0T+ Parent)** / ~$27M+ ARR | Software platform (Alphabet/Google) for industrial robotics and automation, aiming to simplify robot application development and operations (Flowstate). | Developer platform licenses starting at ~$500/developer/month | Free Developer Preview / beta tier (full access to Flowstate web IDE, behavior trees, and simulated robot environments) |
| **[Waypoint Robotics / Locus](https://waypointrobotics.com/)** | **~$2.0B Valuation** (Series F, $400M+ raised) | Heavy-payload AMRs and fleet management software (Dispatcher / LocusONE) for dynamic material handling and industrial facilities. | Robots-as-a-Service (RaaS) subscription starting at ~$1,800/robot/mo (includes AMR hardware, LocusONE software, and maintenance) | 30-day onsite pilot trial & facility evaluation (includes turnkey AMR deployment and full Dispatcher / LocusONE fleet suite) |
| **[Rocos](https://www.rocos.io/)** | **$845M Acquisition Valuation** (by Procore) / ~$55M ARR | Robot operations and connectivity platform for monitoring and managing deployed robots at scale (integrated into DroneDeploy Ground Robotics). | Core / Individual plan starts at $329/mo (billed annually at $3,948/yr) | 14-day free trial (no credit card required; includes reality capture dashboard, ground robot simulation, and project tools) |
| **[Clearpath Fleet / OTTO](https://clearpathrobotics.com/)** | **$609M Acquisition** (by Rockwell Automation) | Fleet and operations tooling associated with Clearpath’s outdoor, research, and industrial AMR robot platforms (OutdoorNav / OTTO Fleet Manager). | OutdoorNav software license starts at ~$3,500/robot/yr; OTTO Fleet Manager starts at ~$1,500/robot/mo | 30-day development simulator trial via OutdoorNav Developer Partner Program (virtual AMR simulation, mission planning UI, ROS API access) |
| **[Viam](https://www.viam.com/)** | **~$500M Valuation** ($117M Total Funding, Series C) | Modular robotics and smart-machine platform for building, deploying, and managing robots and devices with cloud and edge components. | Pay-as-you-go starting at $0.05/GB/mo (unstructured storage), $0.25/GB/mo (tabular data), $0.0025/sec compute | Free forever tier with $5/month in free cloud service credits (no credit card required; unlimited connected machines) |
| **[Realtime Robotics](https://www.rtr.ai/)** | **~$200M Valuation** ($107M Total Funding) / ~$20M ARR | Motion-planning and multi-robot coordination technology focused on collision-free, high-speed industrial robot operations (RapidPlan). | Starts at ~$15,000/workcell/year base licensing for RapidPlan motion planning | 30-day free trial / guided demo evaluation ("Try Resolver for Free" with simulation tools and custom workcell test environment) |
| **[Rapyuta Robotics](https://www.rapyuta-robotics.com/)** | **~$150M Valuation** ($81M Total Funding, Series C) | Cloud robotics platform (rapyuta.io) and AMR fleet management used for logistics and warehouse automation. | rapyuta.io Cloud platform starts at ~$250/mo base connectivity; PA-AMR RaaS starting at ~$2,500/robot/mo | Free Community Plan on rapyuta.io forever (free developer account with up to 2 connected robots/simulations and basic cloud execution) or 30-day warehouse PoC trial |
| **[Foxglove](https://foxglove.dev/)** | **~$150M Valuation** ($58.7M Total Funding, Series B) / ~$5.4M ARR | Robotics visualization, observability, and data platform (Studio + cloud) widely used for debugging, logging, and analyzing robot data; strong ROS/MCAP support. | Pro plan starts at $20/mo base (includes 3 developer seats, 1 TB storage; +$42/user/mo for additional developer seats) | Free forever plan (up to 3 developer seats, 10 GB cloud storage, unlimited local MCAP/bag visualization, unlimited free view-only seats) |
| **[Formant](https://formant.io/)** | **~$100M Valuation** ($45M Total Funding, Series B) | Cloud robot operations platform focused on remote observability, teleoperation, video/sensor streaming, and edge-to-cloud workflows for mixed robot fleets. | Starts at ~$250/device/mo (Standard tier) | Free forever plan (up to 2 devices, live telemetry, ROS 1/2 integration, SSH access & basic teleoperation) |
| **[SVT Robotics](https://www.svtrobotics.com/)** | **~$100M Valuation** ($31M Total Funding, Series A) | Integration and orchestration platform (SOFTBOT) for connecting heterogeneous robots and automation equipment in warehouses and facilities. | Starts at ~$2,500/connector/mo (~$30,000/year base platform licensing) | 30-day proof-of-concept sandbox trial upon consultation (access to pre-built SOFTBOT connectors and virtual simulation environment) |
| **[InOrbit](https://www.inorbit.ai/)** | **~$35M Valuation** ($13.5M Total Funding, Series A) / ~$1.7M ARR | Cloud robot operations platform supporting multi-brand fleets, ROS 2 environments, mission editing, and operational analytics. | Developer tier starts at $500/year (~$42/mo for up to 8 robots); Standard from $100/robot/mo | Free Edition forever with unlimited robots (basic fleet observability, telemetry, and RobOps Copilot; no credit card required) |
| **[Relay Robotics](https://www.relayrobotics.com/)** | **~$25M Valuation** ($12M Total Funding, Series A) | Service robot provider with fleet operations capabilities (Relay+ and Relay Portal) for hospitality and healthcare environments. | Robots-as-a-Service (RaaS) subscription starting at ~$2,000/robot/mo (hardware, cloud fleet software, and maintenance included) | 30-day pilot trial period (includes 1 deployed Relay+ unit with full Relay Portal fleet monitoring and navigation access) |
| **[Freedom Robotics](https://www.freedomrobotics.com/)** | **~$20M Valuation** ($6.6M Total Funding, Seed) | Robot operations and monitoring platform aimed at mixed fleets with cloud dashboards and remote management capabilities. | Standard tier starts at ~$300/device/mo | 14-day free trial (up to 5 devices with full access to teleoperation, cloud data logging, remote SSH, and ROS integration) |

---

## 🔓 Open-Source GitHub Projects

*The open-source projects below are sorted in **descending order by GitHub star counts**. Star badges link directly to each repository's stargazers.*

1. **[Autoware](https://github.com/autowarefoundation/autoware)** [![GitHub stars](https://img.shields.io/github/stars/autowarefoundation/autoware?style=social&color=white)](https://github.com/autowarefoundation/autoware/stargazers)  
   World-leading open-source autonomous driving and mobile robot software stack built on ROS 2 for industrial, delivery, and mobility AMRs.

2. **[PlotJuggler](https://github.com/facontidavide/PlotJuggler)** [![GitHub stars](https://img.shields.io/github/stars/facontidavide/PlotJuggler?style=social&color=white)](https://github.com/facontidavide/PlotJuggler/stargazers)  
   The fast, intuitive time series visualization and timeseries data analysis tool for ROS, ROS 2, and robotics operational logs.

3. **[ROS 2](https://github.com/ros2/ros2)** [![GitHub stars](https://img.shields.io/github/stars/ros2/ros2?style=social&color=white)](https://github.com/ros2/ros2/stargazers)  
   The foundational open-source robotics middleware (Robot Operating System 2) powering modern robot software stacks for communication, control, and multi-node execution.

4. **[Nav2 (Navigation 2)](https://github.com/ros-navigation/navigation2)** [![GitHub stars](https://img.shields.io/github/stars/ros-navigation/navigation2?style=social&color=white)](https://github.com/ros-navigation/navigation2/stargazers)  
   Production-grade autonomous navigation, global/local path planning, controller, recovery, and collision avoidance system for mobile robots.

5. **[Webots](https://github.com/cyberbotics/webots)** [![GitHub stars](https://img.shields.io/github/stars/cyberbotics/webots?style=social&color=white)](https://github.com/cyberbotics/webots/stargazers)  
   Open-source 3D robot simulator providing a complete development environment to model, program, and simulate multi-robot fleets and autonomous mobile robots.

6. **[BehaviorTree.CPP](https://github.com/BehaviorTree/BehaviorTree.CPP)** [![GitHub stars](https://img.shields.io/github/stars/BehaviorTree/BehaviorTree.CPP?style=social&color=white)](https://github.com/BehaviorTree/BehaviorTree.CPP/stargazers)  
   High-performance C++ behavior tree framework for orchestrating complex robot autonomy workflows, mission dispatching, and decision logic.

7. **[Zenoh](https://github.com/eclipse-zenoh/zenoh)** [![GitHub stars](https://img.shields.io/github/stars/eclipse-zenoh/zenoh?style=social&color=white)](https://github.com/eclipse-zenoh/zenoh/stargazers)  
   Ultra-low-overhead, zero-copy pub/sub/query protocol unifying data in motion and data at rest across edge robots, ROS 2 nodes, and cloud backends.

8. **[iceoryx](https://github.com/eclipse-iceoryx/iceoryx)** [![GitHub stars](https://img.shields.io/github/stars/eclipse-iceoryx/iceoryx?style=social&color=white)](https://github.com/eclipse-iceoryx/iceoryx/stargazers)  
   True zero-copy inter-process communication (IPC) middleware designed for high-throughput robotics sensor data transfer (LiDAR, point clouds, cameras).

9. **[MoveIt 2](https://github.com/moveit/moveit2)** [![GitHub stars](https://img.shields.io/github/stars/moveit/moveit2?style=social&color=white)](https://github.com/moveit/moveit2/stargazers)  
   Premier open-source motion planning framework for robotic manipulation, inverse kinematics, 3D trajectory generation, and collision checking in ROS 2.

10. **[Gazebo Sim](https://github.com/gazebosim/gz-sim)** [![GitHub stars](https://img.shields.io/github/stars/gazebosim/gz-sim?style=social&color=white)](https://github.com/gazebosim/gz-sim/stargazers)  
    Next-generation open-source physics simulator and multi-robot environment builder for testing fleet operations and sensor pipelines before physical rollout.

11. **[Cyclone DDS](https://github.com/eclipse-cyclonedds/cyclonedds)** [![GitHub stars](https://img.shields.io/github/stars/eclipse-cyclonedds/cyclonedds?style=social&color=white)](https://github.com/eclipse-cyclonedds/cyclonedds/stargazers)  
    High-performance, OMG-compliant Data Distribution Service (DDS) implementation widely used as a default ROS 2 RMW middleware layer.

12. **[rosbridge_suite](https://github.com/RobotWebTools/rosbridge_suite)** [![GitHub stars](https://img.shields.io/github/stars/RobotWebTools/rosbridge_suite?style=social&color=white)](https://github.com/RobotWebTools/rosbridge_suite/stargazers)  
    JSON-over-WebSocket API bridge exposing ROS and ROS 2 topics, services, and actions to web browsers, dashboards, and cloud teleoperation UIs.

13. **[MCAP](https://github.com/foxglove/mcap)** [![GitHub stars](https://img.shields.io/github/stars/foxglove/mcap?style=social&color=white)](https://github.com/foxglove/mcap/stargazers)  
    Modular, high-performance container format for multimodal robotics telemetry, sensor recordings, and ROS log storage and replay.

14. **[micro-ROS](https://github.com/micro-ROS/micro_ros_setup)** [![GitHub stars](https://img.shields.io/github/stars/micro-ROS/micro_ros_setup?style=social&color=white)](https://github.com/micro-ROS/micro_ros_setup/stargazers)  
    Brings ROS 2 natively to microcontrollers (MCUs) and resource-constrained edge IoT devices, bridging low-level motor controllers to high-level fleet systems.

15. **[Free Fleet](https://github.com/open-rmf/free_fleet)** [![GitHub stars](https://img.shields.io/github/stars/open-rmf/free_fleet?style=social&color=white)](https://github.com/open-rmf/free_fleet/stargazers)  
    Open-source multi-robot fleet management client/server adapter framework for integrating custom AMRs, AGVs, and mobile robots with Open-RMF.

16. **[Open-RMF Core](https://github.com/open-rmf/rmf_ros2)** [![GitHub stars](https://img.shields.io/github/stars/open-rmf/rmf_ros2?style=social&color=white)](https://github.com/open-rmf/rmf_ros2/stargazers)  
    Robotics Middleware Framework (Open-RMF) integration layer for multi-fleet traffic deconfliction, task allocation, and facility infrastructure (doors, lifts, gates) integration.

17. **[Foxglove Studio](https://github.com/foxglove/studio)** [![GitHub stars](https://img.shields.io/github/stars/foxglove/studio?style=social&color=white)](https://github.com/foxglove/studio/stargazers)  
    Open robotics visualization and debugging suite for robotics data, supporting live WebSocket connections and MCAP / ROS bag replays.

---

## 🏗️ Architectural Reference Stacks

```
┌────────────────────────────────────────────────────────────────────────┐
│                   Cloud / Enterprise Operations Layer                  │
│       (Fleet Management • Mission Dispatch • WMS/MES • Analytics)      │
│          [Formant / InOrbit / Viam / Foxglove / Open-RMF Web]          │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ WebRTC / Zenoh / MQTT / VDA 5050
┌───────────────────────────────────▼────────────────────────────────────┐
│                    Facility / Multi-Fleet Integration                  │
│     (Open-RMF Traffic Deconfliction • Lift/Door Gateways • Free Fleet)  │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ Cyclone DDS / Zenoh / Fast DDS
┌───────────────────────────────────▼────────────────────────────────────┐
│                    On-Robot Autonomy & Control Stack                   │
│   (ROS 2 Core • Nav2 Navigation • BehaviorTree.CPP • MCAP Logging)     │
│   (MoveIt 2 Manipulation • iceoryx Zero-Copy IPC • micro-ROS MCUs)     │
└────────────────────────────────────────────────────────────────────────┘
```

- **Production-Grade Open Stack**: Run **ROS 2** with **Nav2** on each AMR, coordinate multi-vendor fleets and building infrastructure via **Open-RMF**, bridge edge data using **Zenoh**, and record/visualize telemetry with **MCAP** + **Foxglove**.
- **Hybrid Commercial Approach**: Pair open-source ROS 2 / Nav2 edge runtimes with turnkey commercial RobOps platforms (such as **Formant**, **InOrbit**, **Foxglove**, or **Viam**) for enterprise teleoperation, cloud observability, access controls, and managed SLAs.

---

## 🤝 How to Contribute

We welcome contributions from robotics engineers, researchers, and RobOps practitioners!

1. 🍴 **Fork the repository**.
2. 🌿 **Create a new branch**: `git checkout -b feature/add-platform-name`.
3. 📝 **Add or update entries** in `README.md` keeping formatting consistent (include name, links, accurate pricing/star badges, and concise descriptions).
4. 🚀 **Submit a Pull Request** with a brief summary of the added platform or open-source tool.

⭐ **Star this repository** if you find it helpful for your robotics workflows!

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Robot-Operations-Platform&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Robot-Operations-Platform&type=date&legend=top-left)

---

## 📜 Disclaimer & Safety Notes

- This repository is a **community-curated directory** provided for educational and informational purposes; inclusion does not constitute an endorsement.
- Physical robot systems operating in dynamic or shared human workspaces require comprehensive safety certifications, emergency stop fail-safes (ISO 3691-4, ANSI/RIA R15.08), cybersecurity hardening, and thorough simulation testing before production rollout.
- Always prioritize physical human safety and regulatory compliance when configuring autonomous robot operations.

---

<p align="center">
  <sub>Maintained for robotics engineers, automation architects, and RobOps teams building the future of physical AI.</sub>
</p>
