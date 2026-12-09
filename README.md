# Obedience Adara

**Aerospace Engineering undergraduate | Computational Engineering · Flight Dynamics · Autonomous Systems**

I build and investigate computational tools for physical systems: mathematical models, numerical simulations, engineering analysis, and research prototypes for aerospace and autonomy.

[Portfolio](https://obedienceadara.vercel.app) · [Engineering Work](https://obedienceadara.vercel.app/projects) · [Research](https://obedienceadara.vercel.app/research) · [Lab](https://obedienceadara.vercel.app/lab) · [CAD & Design](https://obedienceadara.vercel.app/cad) · [LinkedIn](https://linkedin.com/in/obedienceadara) · [X](https://x.com/ObedienceAdara)

---

## Technical direction

My work sits at the intersection of:

- **Computational engineering** — scientific programming, numerical methods, mathematical modelling, data analysis, and reproducible computation.
- **Flight dynamics and simulation** — nonlinear aircraft dynamics, rigid-body mechanics, mission analysis, numerical integration, and model verification.
- **Control and autonomous systems** — feedback control, robotics simulation, UAV software-in-the-loop testing, and learning-based control research.
- **Aerodynamics and scientific machine learning** — compressible-flow modelling, CFD workflows, PDEs, and physics-informed learning.

The workflow connecting these areas is:

**Model → Simulate → Control → Learn → Verify**

I focus on making assumptions explicit, measuring behaviour, investigating discrepancies, and keeping the limits of each result visible.

## Selected engineering work

These are the four projects currently presented as formal engineering case studies on my portfolio.

### 1. [Aircraft 6-DOF Flight Dynamics Simulator](https://github.com/ObedienceAdara/nonlinear-aircraft-flight-dynamics-simulator)

A from-scratch Python implementation of a nonlinear, 13-state rigid-body aircraft model.

- Translational and rotational equations of motion.
- Quaternion attitude propagation and body/NED transformations.
- Aerodynamic force and moment build-up, propulsion, atmosphere, wind, and gust models.
- RK4 integration, finite-rate actuators, numerical trim, local linearization, and modal analysis.
- Diagnostic studies, automated tests, and a documented JSBSim comparison workflow.

**Evidence boundary:** the aircraft is generic and uses representative model parameters. Software verification and reference comparisons do not establish aircraft-specific physical validation; no flight-test or wind-tunnel validation is claimed.

### 2. [Flight Dynamics Toolkit — FLIGHTv2 Reproduction](https://github.com/ObedienceAdara/flight-dynamics-toolkit)

A modular, configuration-driven MATLAB/GNU Octave restructuring of Robert F. Stengel's FLIGHTv2 simulation.

- Replaces extensive global state with explicit components and data flow.
- Uses JSON scenarios to separate flight conditions from execution.
- Preserves the original model's documented numerical behaviour.
- Compares original and refactored implementations using matched inputs, including documented trim and end-to-end trajectory cases.

**Evidence boundary:** the work demonstrates numerical equivalence for the documented cases. It does not independently validate the underlying physical model.

### 3. [Apogee — Rocket Mission Simulation & Verification](https://github.com/ObedienceAdara/apogee_v)

A RocketPy-based mission-analysis pipeline connecting environment checks, motor selection, stability assessment, six-degree-of-freedom Monte Carlo dispersion, recovery trade studies, and flight-readiness reporting.

- Typed stage interfaces using Pydantic.
- Seeded uncertainty inputs and parallel Monte Carlo runs.
- Recovery-system Pareto analysis and confirmation runs.
- Machine-readable results and generated technical reports.

**Evidence boundary:** the published demonstration uses synthetic motor and flight-log data. It is a simulation and analysis project, not a certified flight simulator, launch authorization system, or physically validated rocket.

### 4. [Physics-Informed Neural Network](https://github.com/ObedienceAdara/pinn)

A PyTorch implementation that extends a 1D heat-equation PINN into a reusable framework for multiple PDEs and problem configurations.

- Reusable PDE, domain, and boundary-condition abstractions.
- Uniform, Latin Hypercube, Sobol, and adaptive residual sampling.
- Hard constraints, loss weighting, causal training, and Adam/L-BFGS optimization.
- Heat, Poisson, and Burgers equation examples with reference-based error measurements.

The recorded results are configuration-specific experiments, not general claims that PINNs outperform conventional numerical methods.

---

## Research in progress

These investigations are active work. Their status is reported as it stands rather than promoted as completed results.

### [Communication-Aware, Simulation-Aided Safe Learning Control for Cooperative Autonomous Aerial Vehicles Under Model Uncertainty](https://obedienceadara.vercel.app/research/communication-aware-cooperative-flight)

Research framing around cooperative aerial vehicles operating with uncertain dynamics and imperfect inter-agent communication. The planned work includes communication-delay and packet-loss models, conventional control baselines, learning-based coordination, explicit safety constraints, and controlled simulation studies.

**Current stage:** problem definition and methodology scoping.

### [CFD-Informed Reinforcement Learning for Active Flow Separation Control over an Airfoil](https://obedienceadara.vercel.app/research/cfd-informed-rl-flow-separation)

An investigation using a NACA 0012 airfoil to study whether active flow control can delay separation while maintaining or improving aerodynamic efficiency.

The current workflow connects FreeCAD geometry, Gmsh meshing, OpenFOAM Foundation 14, force-coefficient monitoring, and ParaView post-processing.

**Current stage:** the baseline CFD workflow has been exercised, but the first steady-state run did not establish convergence. Mesh-quality issues and unexpected force histories remain under investigation. No actuator or RL controller has yet been implemented.

### [Autonomous Waypoint Tracking Using Proportional Feedback Control](https://obedienceadara.vercel.app/research/ros2-gazebo-differential-drive)

A ROS 2 Jazzy and Gazebo investigation using a differential-drive robot to study waypoint tracking with proportional feedback control.

**Current stage:** the ROS 2–Gazebo command and odometry path has been exercised. The waypoint controller, gain study, tracking metrics, and controller evaluation are still to be implemented.

---

## Lab and design records

- **[Lab — Experiments & Simulation](https://obedienceadara.vercel.app/lab):** recorded tabular and deep reinforcement-learning exercises, plus a PX4/Gazebo software-in-the-loop session. The records retain weak results and open evaluation gaps rather than presenting demonstrations as validated controllers.
- **[CAD & Design](https://obedienceadara.vercel.app/cad):** selected Formula-style race-car, turbofan-engine, and quadcopter UAV CAD studies. These records document geometry and design intent; they do not claim aerodynamic, structural, propulsion, manufacturing, or flight validation.

The [RL learning log](https://github.com/ObedienceAdara/rl-learning-log) contains implementation notes and experiment artefacts.

## Tools and methods

**Scientific programming:** Python, NumPy, SciPy, PyTorch

**Engineering computation:** MATLAB, GNU Octave, numerical integration, ODE/PDE methods, parameter studies, and data visualisation

**Aerospace and simulation:** RocketPy, PX4 SITL, Gazebo, ROS 2 Jazzy

**Aerodynamics and visualisation:** OpenFOAM Foundation 14, Gmsh, ParaView

These tools appear across projects at different levels of maturity; a tool's presence in my workflow is not a claim of professional-level mastery.

## Engineering principles

- State the physical model, assumptions, units, frames, and operating conditions.
- Make experiments repeatable through recorded configurations and inputs.
- Test numerical behaviour and compare against suitable references.
- Distinguish software correctness, numerical verification, and physical validation.
- Preserve unresolved discrepancies and limitations instead of hiding them.
- Prefer inspectable evidence over unsupported performance claims.

## Contact

For technical discussion, research exchange, or engineering collaboration:

- **Portfolio:** https://obedienceadara.vercel.app
- **LinkedIn:** https://linkedin.com/in/obedienceadara
- **X:** https://x.com/ObedienceAdara
- **Email:** obedienceadara@gmail.com
