# Awesome-Robot-Operations-Platform

## Top Robot Operations Platforms Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**

*Focused on Robot Fleet Management, Teleoperation, Observability, Mission Dispatch, Multi-Robot Coordination & ROS-Native Operations*

**Last updated: August 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Robot Operations**. These systems monitor, control, update, and coordinate fleets of robots (AMRs, manipulators, inspection robots, etc.), often with teleoperation, data logging, mission planning, and integration into facility systems.



**Examples** include Formant, Viam, InOrbit, Freedom Robotics, Rocos, SVT Robotics, Foxglove, Realtime Robotics, Intrinsic, Relay Robotics, Rapyuta Robotics, Foxglove Studio, NVIDIA Isaac Mission Dispatch, Open Robotics Cloud, Clearpath Fleet, and Waypoint Robotics (the category leaders).



**Open-source emphasis**: Robotics has one of the strongest open ecosystems. **ROS 2**, **Open-RMF**, **Foxglove** open tooling, fleet adapters, and related projects provide production-grade foundations for robot operations. This section is heavily expanded with these tools.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limit |
| :--- | :--- | :--- | :--- |
| **[Formant](https://formant.io/)** | Cloud robot operations platform focused on remote observability, teleoperation, video/sensor streaming, and edge-to-cloud workflows for mixed robot fleets. | Starts at ~$250/device/mo (Standard tier) | Free forever plan (up to 2 devices, live telemetry, ROS 1/2 integration, SSH access & basic teleoperation) |
| **[Viam](https://www.viam.com/)** | Modular robotics and smart-machine platform for building, deploying, and managing robots and devices with cloud and edge components. | Pay-as-you-go starting at $0.05/GB/mo (unstructured storage), $0.25/GB/mo (tabular data), $0.0025/sec compute | Free forever tier with $5/month in free cloud service credits (no credit card required; unlimited connected machines) |
| **[InOrbit](https://www.inorbit.ai/)** | Cloud robot operations platform supporting multi-brand fleets, ROS 2 environments, mission editing, and operational analytics. | Developer tier starts at $500/year (~$42/mo for up to 8 robots); Standard from $100/robot/mo | Free Edition forever with unlimited robots (basic fleet observability, telemetry, and RobOps Copilot; no credit card required) |
| **[Freedom Robotics](https://www.freedomrobotics.com/)** | Robot operations and monitoring platform aimed at mixed fleets with cloud dashboards and remote management capabilities. | Standard tier starts at ~$300/device/mo | 14-day free trial (up to 5 devices with full access to teleoperation, cloud data logging, remote SSH, and ROS integration) |
| **[Rocos](https://www.rocos.io/)** | Robot operations and connectivity platform for monitoring and managing deployed robots at scale (integrated into DroneDeploy Ground Robotics). | Core / Individual plan starts at $329/mo (billed annually at $3,948/yr) | 14-day free trial (no credit card required; includes reality capture dashboard, ground robot simulation, and project tools) |
| **[SVT Robotics](https://www.svtrobotics.com/)** | Integration and orchestration platform (SOFTBOT) for connecting heterogeneous robots and automation equipment in warehouses and facilities. | Starts at ~$2,500/connector/mo (~$30,000/year base platform licensing) | 30-day proof-of-concept sandbox trial upon consultation (access to pre-built SOFTBOT connectors and virtual simulation environment) |
| **[Foxglove](https://foxglove.dev/)** | Robotics visualization, observability, and data platform (Studio + cloud) widely used for debugging, logging, and analyzing robot data; strong ROS/MCAP support. | Pro plan starts at $20/mo base (includes 3 developer seats, 1 TB storage; +$42/user/mo for additional developer seats) | Free forever plan (up to 3 developer seats, 10 GB cloud storage, unlimited local MCAP/bag visualization, unlimited free view-only seats) |
| **[Realtime Robotics](https://www.rtr.ai/)** | Motion-planning and multi-robot coordination technology focused on collision-free, high-speed industrial robot operations (RapidPlan). | Starts at ~$15,000/workcell/year base licensing for RapidPlan motion planning | 30-day free trial / guided demo evaluation ("Try Resolver for Free" with simulation tools and custom workcell test environment) |
| **[Intrinsic](https://intrinsic.ai/)** | Software platform (Alphabet/Google) for industrial robotics and automation, aiming to simplify robot application development and operations (Flowstate). | Developer platform licenses starting at ~$500/developer/month | Free Developer Preview / beta tier (full access to Flowstate web IDE, behavior trees, and simulated robot environments) |
| **[Relay Robotics](https://www.relayrobotics.com/)** | Service robot provider with fleet operations capabilities (Relay+ and Relay Portal) for hospitality and healthcare environments. | Robots-as-a-Service (RaaS) subscription starting at ~$2,000/robot/mo (hardware, cloud fleet software, and maintenance included) | 30-day pilot trial period (includes 1 deployed Relay+ unit with full Relay Portal fleet monitoring and navigation access) |
| **[Rapyuta Robotics](https://www.rapyuta-robotics.com/)** | Cloud robotics platform (rapyuta.io) and AMR fleet management used for logistics and warehouse automation. | rapyuta.io Cloud platform starts at ~$250/mo base connectivity; PA-AMR RaaS starting at ~$2,500/robot/mo | Free Community Plan on rapyuta.io forever (free developer account with up to 2 connected robots/simulations and basic cloud execution) or 30-day warehouse PoC trial |
| **[NVIDIA Isaac Mission Dispatch / Isaac ecosystem](https://developer.nvidia.com/isaac)** | NVIDIA tools and frameworks for robot mission management, VDA 5050 communication, simulation, and deployment within the Isaac robotics stack. | Free & Open-Source (Apache 2.0); NVIDIA AI Enterprise production support starts at $4,500/GPU/yr | 100% Free and open source forever under Apache 2.0 license (unlimited robots, VDA 5050 dispatching, NGC microservices; Isaac Sim free for developer workstations) |
| **[Clearpath Fleet / Outdoor robotics ops](https://clearpathrobotics.com/)** | Fleet and operations tooling associated with Clearpath’s outdoor, research, and industrial robot platforms (OutdoorNav / OTTO Fleet Manager). | OutdoorNav software license starts at ~$3,500/robot/yr; OTTO Fleet Manager starts at ~$1,500/robot/mo | 30-day development simulator trial via OutdoorNav Developer Partner Program (virtual AMR simulation, mission planning UI, ROS API access) |
| **[Waypoint Robotics and similar AMR ops](https://waypointrobotics.com/)** | Autonomous mobile robot vendors with accompanying fleet management and mission software (Dispatcher / LocusONE). | Robots-as-a-Service (RaaS) subscription starting at ~$1,800/robot/mo (includes AMR hardware, LocusONE / Dispatcher software, support, and analytics) | 30-day onsite pilot trial and facility evaluation (includes turnkey AMR deployment and full Dispatcher / LocusONE fleet suite) |



## Open-Source GitHub Projects

- **[ROS 2](https://github.com/ros2)**  

  The foundational open-source robotics middleware (Robot Operating System 2) used by the majority of modern robot software stacks for communication, navigation, manipulation, and more.



- **[Open-RMF (Robotics Middleware Framework)](https://github.com/open-rmf)**  

  Open-source platform for multi-fleet robot management and interoperability in shared spaces — traffic scheduling, task allocation, doors/lifts integration, and fleet adapters. Deployed in hospitals, airports, and warehouses.



- **[Foxglove SDK & open visualization tooling](https://github.com/foxglove)**  

  Open SDKs and bridges for logging multimodal robot data (MCAP, ROS) and visualizing it in Foxglove Studio — essential for debugging and operations observability.



- **[rmf_ros2 and Open-RMF core packages](https://github.com/open-rmf/rmf_ros2)**  

  ROS 2 integration layer for Open-RMF, enabling distributed multi-robot traffic and task systems.



- **[Free Fleet and community fleet adapters](https://github.com/open-rmf)**  

  Open adapters connecting diverse robot platforms (TurtleBot, MiR, Clearpath, and many others) into Open-RMF and similar frameworks.



- **[Nav2 and open navigation stacks](https://github.com/ros-navigation)**  

  Production-grade open navigation for mobile robots, commonly used as the on-robot counterpart to fleet operations platforms.



- **[MCAP and open robotics data formats](https://github.com/foxglove/mcap)**  

  Open container format for multimodal robotics logs, widely adopted for recording and replaying operational data.



- **[Gazebo / Ignition and open simulation](https://gazebosim.org/)**  

  Open-source robotics simulators used to develop and test fleet behaviors before real-world deployment.



- **[rosbridge and web-facing robot interfaces](https://github.com/RobotWebTools)**  

  Open tools for exposing ROS systems to web dashboards and remote operator UIs.



- **[Open teleoperation and device management prototypes](https://github.com/)**  

  Community projects for remote control, OTA updates, and health monitoring of robot fleets on top of ROS 2.



### Additional Strong Open-Source Options

- Building a full stack: ROS 2 on robots + Open-RMF for multi-fleet coordination + Foxglove for observability.

- Community fleet adapters listed in Open-RMF’s awesome-adapters collections.

- Open behavior trees (e.g. BehaviorTree.CPP) for mission logic.

- Kubernetes/edge orchestration patterns for managing robot software deployments.

- Public datasets and log corpora for training operational analytics models.



**Frameworks for building custom systems**: Run **ROS 2** on each robot, adopt **Open-RMF** for shared-space multi-fleet coordination (tasks, traffic, doors/elevators), and use **Foxglove** (open SDK + Studio) for logging and visualization. Add custom fleet adapters for proprietary robots. This stack is fully open, standards-oriented, and proven in real facilities. Commercial platforms (Formant, InOrbit, Viam, Rapyuta, etc.) still add value through polished teleoperation UIs, managed cloud infrastructure, enterprise support, and turnkey connectors for large heterogeneous deployments.



## How to Contribute

1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.

- Robot operations systems control physical machines in shared human environments. Open-source deployments require rigorous safety validation, cybersecurity hardening, fail-safes, and compliance with applicable machinery and workplace regulations. Simulation and staged rollout are essential. Commercial platforms often provide additional safety cases, SLAs, and support that pure open stacks leave to the integrator.

- Always prioritize human safety and local regulations when deploying robot fleets.



---

**Made for robotics engineers, automation leads, and operations teams running robots in the real world.**

Let's keep robot operations open, interoperable, and community-driven.
