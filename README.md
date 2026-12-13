<!-- PAI-SG-LINKS:BEGIN -->
## Project Links

- [Project Portal](https://statera-library.github.io/#repo-07_vol_15_perception_and_sensor_architecture)
- [Statera Library Portal](https://statera-library.github.io/)
<!-- PAI-SG-LINKS:END -->

# Perception and Sensor Architecture

## About This Volume

**Perception and Sensor Architecture** explores how autonomous mobile robots, industrial vehicles, and embodied Physical AI systems observe the world and convert measurements into reliable spatial and operational knowledge. Across eleven chapters, the volume examines monocular, stereo, and depth cameras; two-dimensional, three-dimensional, and solid-state LiDAR; radar; inertial measurement units; satellite navigation; multi-sensor fusion; and timing infrastructure. It treats sensor selection as a system architecture decision rather than a simple comparison of specifications. Each sensing modality has distinct observability, precision, field-of-view, environmental, bandwidth, electrical, compute, calibration, and lifecycle requirements. A robust perception platform must account for the limitations of every device and the interactions among them.

**Chapter 01 — Mono Camera** introduces image-based sensing with a single camera. It examines optical configuration, focal length, resolution, field of view, shutter behavior, exposure, dynamic range, distortion, and the effects of lighting and motion. The chapter connects camera hardware to object detection, semantic perception, feature tracking, visual odometry, and monocular depth inference. It also considers mounting, lens selection, image transport, processing latency, and the limitations of recovering absolute scale from a single unassisted viewpoint. Repeatable calibration and representative operating conditions are essential when images become inputs to navigation or robot control.

**Chapter 02 — Stereo Camera** examines depth estimation from paired views. It considers stereo baseline, rectification, disparity, triangulation, epipolar geometry, and the relationships among depth uncertainty, image texture, camera resolution, and distance. The chapter addresses synchronized capture, rolling versus global shutters, intrinsic and extrinsic calibration, and the computational demands of dense stereo matching. It highlights challenging scenes such as low-texture surfaces, repetitive patterns, occlusion, reflective materials, and poorly illuminated environments. Stereo systems can contribute three-dimensional information, but their effective operating range and error characteristics must be measured for the intended task.

**Chapter 03 — Depth Camera** introduces active and passive depth-sensing approaches used for close-range geometry, manipulation, human interaction, and indoor mapping. It discusses representative technologies such as structured light, time-of-flight measurement, and stereo-based depth systems without assuming identical behavior across products. Topics include measurement range, spatial resolution, multipath effects, surface reflectance, ambient-light sensitivity, missing-depth regions, and depth-to-color registration. The chapter also considers USB or Ethernet connectivity, power requirements, frame timing, thermal behavior, and mounting constraints when a depth camera operates on a moving robot or manipulator.

**Chapter 04 — 2D LiDAR** investigates planar laser scanning for obstacle detection, indoor localization, mapping, and protective or operational monitoring. It describes scan angle, angular resolution, range precision, update frequency, return intensity, and the consequences of placing a scanning plane at a particular height. The chapter discusses occlusion, transparent or dark surfaces, contamination, vibration, and motion distortion. A two-dimensional scanner can support reliable planar measurements while missing obstacles outside its scan plane. Devices used for safety functions require separate assessment of their actual safety ratings, protective fields, installation geometry, and response-time requirements.

**Chapter 05 — 3D LiDAR** extends laser ranging to volumetric point clouds used in localization, scene reconstruction, terrain analysis, and outdoor autonomy. The discussion covers channel or beam arrangements, horizontal and vertical coverage, point density, range uncertainty, multi-return data, and scan patterns. It connects LiDAR installation to vehicle body occlusion, vibration isolation, environmental protection, power distribution, high-rate network transport, and onboard point-cloud processing. The chapter also considers motion compensation, coordinate transforms, point-cloud registration, and the integration of LiDAR measurements into mapping and perception pipelines. Sensor datasheet range alone does not establish localization accuracy in a particular environment.

**Chapter 06 — Solid State LiDAR** considers non-mechanical and hybrid beam-steering approaches, including architectures with different scanning or illumination mechanisms. It discusses compact packaging, power consumption, field-of-view constraints, point distribution, thermal behavior, and possible tradeoffs relative to spinning sensors. The chapter examines how a sensor's angular coverage and scanning geometry affect blind spots, object detection, mapping completeness, and installation requirements. Product categories labeled solid-state can have significantly different measurement properties, so design decisions must rely on the verified capabilities of the specific device rather than the category name alone.

**Chapter 07 — Radar** examines radio-frequency sensing for range, radial velocity, and angle estimation in mobile robotics and intelligent vehicles. Topics include frequency-modulated continuous-wave principles, antenna configuration, Doppler measurement, angular resolution, and the role of signal processing in detection and tracking. The chapter discusses reflections, clutter, multipath propagation, interference, and the differences between radar point detections and optically derived scene geometry. Radar can contribute valuable complementary observations under some visibility conditions, yet interpretation of its measurements requires careful calibration, sensor modeling, association, and validation. It also introduces electrical interfaces, electromagnetic compatibility, and mechanical placement considerations.

**Chapter 08 — IMU** introduces accelerometers and gyroscopes as high-rate motion sensors for estimating rotation, specific force, and short-term changes in state. It examines bias, scale factor, axis misalignment, temperature sensitivity, stochastic noise, and accumulated integration drift. The chapter connects inertial measurements to attitude estimation, dead reckoning, visual-inertial odometry, LiDAR-inertial methods, and motion compensation. Accurate use of an IMU requires alignment of coordinate frames, appropriate noise models, calibration records, and reliable timestamps. An IMU cannot independently provide drift-free long-term position, and its capabilities must be evaluated with the external observations available to the overall navigation system.

**Chapter 09 — GNSS** examines satellite-based positioning and its integration with robotic navigation. It introduces positioning observables, antenna selection, multipath, satellite visibility, correction services, differential and real-time kinematic techniques, and the relationship between accuracy, availability, and integrity. The chapter considers indoor and outdoor transitions, urban or tree-covered environments, antenna placement, timing signals, and the use of GNSS with inertial and local perception systems. High-precision positioning depends on correction quality and operating conditions, not simply on the receiver's advertised capability. For systems with degraded satellite reception, the architecture should define how localization quality is monitored and which other sensors provide fallback information.

**Chapter 10 — Sensor Fusion Architecture** brings together camera imagery, LiDAR geometry, radar detections, inertial motion, GNSS positioning, and robot odometry into a coherent estimation and perception framework. It explores reference-frame conventions, intrinsic and extrinsic calibration, measurement uncertainty, state-estimation architectures, filtering and optimization, data association, confidence management, and sensor health monitoring. The chapter considers loosely and tightly coupled estimation, complementary sensing capabilities, degraded-sensor operation, and the distinction between algorithmic performance and measured system-level robustness. It also addresses data contracts, middleware transport, bandwidth limits, resource allocation, and validation datasets. Fusion must make uncertainty visible rather than conceal inconsistent measurements behind a single output.

**Chapter 11 — Time Synchronization** investigates the timing infrastructure that allows measurements from physically distributed sensors to describe a consistent state of the world. It discusses hardware triggering, timestamp provenance, oscillator drift, clock offset, network delay, NTP, PTP, and GNSS-derived timing references where appropriate. The chapter examines sensor-specific latency, exposure timing, rolling-shutter effects, LiDAR scan duration, temporal calibration, packet jitter, and the impact of synchronization error on motion compensation and multi-sensor registration. A common timestamp format alone does not establish synchronized acquisition; timing quality must be measured at the devices and through the end-to-end data path.

Taken together, these chapters support a structured engineering workflow for perception hardware selection and integration. The architecture begins with mission-specific requirements for detection range, localization precision, spatial coverage, environmental exposure, failover behavior, and acceptable latency. Those requirements are then translated into sensor positions, optical and electrical interfaces, power budgets, network topology, calibration plans, coordinate transforms, compute resources, and verification procedures. Physical protection, grounding, EMC, thermal design, connector robustness, maintenance access, and test reproducibility remain important even for sophisticated learning-based perception software. A reliable sensor suite should be evaluated in representative conditions, including difficult lighting, occlusion, rain or dust where relevant, motion, vibration, and partial subsystem failure.

Within the **Statera Library** and the **Physical AI Spider Grid (PAI-SG)**, this volume provides the perception interface between the physical environment and embodied intelligence. **Edge AI** supports onboard acquisition, perception inference, localization, and time-sensitive control. **On-Premise AI** supports sensor calibration, simulation, dataset preparation, fusion development, and system validation. **Cloud AI** may support distributed research knowledge, fleet analytics, and long-term improvement. These layers depend on trustworthy measurements and documented quality indicators. The material defines an engineering and educational scope; it does not claim that the repository's proposed architectures have achieved specific certified performance or completed field validation.

---

## Chapter Directory

- [Chapter 01 — Mono Camera](Chapter_01_Mono_Camera/)
- [Chapter 02 — Stereo Camera](Chapter_02_Stereo_Camera/)
- [Chapter 03 — Depth Camera](Chapter_03_Depth_Camera/)
- [Chapter 04 — 2D LiDAR](Chapter_04_2D_LiDAR/)
- [Chapter 05 — 3D LiDAR](Chapter_05_3D_LiDAR/)
- [Chapter 06 — Solid State LiDAR](Chapter_06_Solid_State_LiDAR/)
- [Chapter 07 — Radar](Chapter_07_Radar/)
- [Chapter 08 — IMU](Chapter_08_IMU/)
- [Chapter 09 — GNSS](Chapter_09_GNSS/)
- [Chapter 10 — Sensor Fusion Architecture](Chapter_10_Sensor_Fusion_Architecture/)
- [Chapter 11 — Time Synchronization](Chapter_11_Time_Synchronization/)

---

# Statera Working Group — Physical AI Knowledge Initiative

## About This Working Group

The **Statera Working Group** is an open technical knowledge initiative dedicated to developing systematic knowledge around **Physical AI, autonomous robotics, embodied intelligence, robot software, AI infrastructure, and intelligent mobility systems**.

Its repositories contain technical manuscripts, reference architectures, and engineering studies connecting foundational research with practical robotics development. Coordinated by **Richard Minsoo Go**, the initiative supports technical education, reproducible experimentation, and interdisciplinary collaboration.

---

## Physical AI Spider Grid (PAI-SG)

![Physical AI Spider Grid](assets/Spider_Grid.png)

The **Physical AI Spider Grid (PAI-SG)** connects autonomous machines with **Edge AI**, **On-Premise AI**, and **Cloud AI** in an integrated engineering and knowledge ecosystem. Edge AI supports onboard multimodal sensing and physical execution. On-Premise AI supports calibration, simulation, perception engineering, and system validation. Cloud AI supports distributed knowledge and lifecycle analytics. Perception and sensor architecture links these intelligence layers to real-world measurements, coordinated reference frames, verified timestamps, and trustworthy robotic decisions.

---

## Global Collaboration

The Statera Working Group welcomes researchers, robotics engineers, sensor specialists, embedded developers, universities, and organizations interested in interdisciplinary Physical AI engineering and knowledge exchange.

---

## Research, Contribution, and Donation

These repositories support engineering education, research experimentation, and technical collaboration. Research partnerships, technical contributions, sponsorship, and donations supporting the initiative are welcome.

---

## Contact

**Richard Minsoo Go**  
Statera Working Group

**Personal / Research Contact:**  
[gominsoo888@gmail.com](mailto:gominsoo888@gmail.com)

**Professional / Business Contact (Hills Robotics):**  
[minsoo.go@hillslogis.com](mailto:minsoo.go@hillslogis.com)

**LinkedIn:**  
[Richard Minsoo Go](https://www.linkedin.com/in/ACoAAE9zpOEBysVwMVitPiTSBZFTYakIHHJ9yEo)

---

**Physical AI Spider Grid (PAI-SG)**  
*Connecting Physical Intelligence — From Edge to Collective Intelligence — For a Smarter Real World*

**Many Robots · One Intelligence · A Smarter Tomorrow**
