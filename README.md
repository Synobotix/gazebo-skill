<!-- Improved compatibility of back to top link: See: https://github.com/othneildrew/Best-README-Template/pull/73 -->
<a id="readme-top"></a>



<!-- PROJECT SHIELDS -->
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![project_license][license-shield]][license-url]


<!-- PROJECT LOGO -->
<br />
<div align="center">
<h3 align="center">gazebo-skill</h3>

  <p align="center">
    A reusable Gazebo Sim / ROS2 simulation-testing method via gazebo-mcp — scenario authoring, session launch, a sim-fidelity gate, and a robot-behavior conformance test, each a separate stage with its own pass/fail report. Contains no project-specific data.
    <br />
    <a href="create-scenario/SKILL.md"><strong>Read the method »</strong></a>
    <br />
    <br />
    <a href="https://github.com/Synobotix/gazebo-skill/issues/new?labels=bug">Report Bug</a>
    &middot;
    <a href="https://github.com/Synobotix/gazebo-skill/issues/new?labels=enhancement">Request Feature</a>
  </p>
</div>



<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li>
      <a href="#usage">Usage</a>
      <ul>
        <li><a href="#how-it-works">How it works</a></li>
        <li><a href="#creating-a-scenario-for-a-new-test">Creating a scenario for a new test</a></li>
      </ul>
    </li>
    <li><a href="#versioning">Versioning</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>



<!-- ABOUT THE PROJECT -->
## About The Project

Without a shared method, every Gazebo session tends to reinvent its own
approach: a session launches Gazebo, spawns a robot, publishes a `/cmd_vel`,
and declares "it works" from one glance — conflating three different
questions (is the process alive? is the simulation itself trustworthy? does
the robot's control code do what it's supposed to?) into a single vibe
check. Worse, `gazebo-mcp` silently falls back to fabricated data when
Gazebo isn't actually reachable, so a naive check can report a full pass
against data nobody produced.

This skill fixes that by splitting simulation-based testing into four
separate stages, each with its own report:

- **Generic method** (this repo, `skills/gazebo/`) — how to author a
  scenario, launch and verify a session, and run a behavior-conformance
  test, plus the `gazebo-mcp` tool catalog and its gotchas
  (`resources/reference.md`). Versioned and shared across every project
  that uses this skill.
- **Project-specific data** (in the consuming project, not here) — actual
  world files, launch files, scenario specs, and logs for that project's
  robot and test scenarios.

The core invariant is the stage order: `gazebo-create-scenario` (author) →
`gazebo-launch-session` (start + confirm non-mock) →
`gazebo-verify-simulation` (is the sim itself trustworthy?) →
`gazebo-test-robot-behavior` (does the robot's control code do what it
should?). Sim-fidelity and behavior-conformance are kept as two separate
gates on purpose — if a behavior test fails on top of an unverified
simulation, the result tells you nothing, since it has two possible causes
and no way to tell them apart.

**Contents of this repo:**

- `create-scenario/SKILL.md` — turn a natural-language test description
  into a world, a ROS2 launch file, and a scenario spec with falsifiable
  predictions
- `launch-session/SKILL.md` — start the session (a Bash concern,
  `gazebo-mcp` has no launch tool) and confirm it's genuinely live, not
  mock mode
- `verify-simulation/SKILL.md` — the sim-fidelity gate: spawn pose,
  physics, TF, sensors, checked against the scenario's predictions
- `test-robot-behavior/SKILL.md` — the behavior-conformance test: apply a
  stimulus, compare observed trajectory/sensors against predictions,
  endpoint and trajectory shape both
- `_scenario-template.yaml` — template to duplicate in each consuming
  project, once per test scenario
- `resources/reference.md` — the full `gazebo-mcp` tool catalog (27 tools)
  and the three gotchas that break a naive test (mock mode, no launch
  tool, no deterministic step)
- `claude-md-snippet.md` — block to paste into a consuming project's
  `CLAUDE.md` (not `CLAUDE.local.md` — it must apply to every session on
  the project, not just a local override) so any session in that project
  knows the stage order and the mock-mode gotcha

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- GETTING STARTED -->
## Getting Started

### Prerequisites

- A project repo with **Git submodules** support
- A **gazebo-mcp** server reachable from the Claude session (`kvgork/gazebo-mcp`,
  ROS2 Humble/Jazzy + Gazebo Harmonic "modern" backend, 27 tools) — this
  skill assumes simulation tool calls (model/sensor/world/sim-control/ROS2
  queries) are available via MCP, and that launching the actual process is
  a separate Bash step (see `resources/reference.md`, gotcha #2)
- ROS2 and Gazebo Sim installed and sourceable on the machine actually
  running the launch command

### Installation

1. Add this repo as a submodule in the consuming project:
   ```bash
   git submodule add <gazebo-skill-repo-url> skills/gazebo
   git submodule update --init --recursive
   ```
2. Paste the contents of `claude-md-snippet.md` into the project's
   `CLAUDE.md` (the shared, versioned one — not `CLAUDE.local.md`) so the
   method, the stage order, and the mock-mode gotcha are picked up
   automatically in every session on that project, rather than having to
   be re-explained each time.
3. Create the project-side folders that `create-scenario/SKILL.md`
   expects:
   ```
   gazebo-projects/<project-name>/
     worlds/
     launch/
     scenarios/
     logs/
   ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- USAGE EXAMPLES -->
## Usage

### How it works

1. **`gazebo-create-scenario`** — clarify the test intent, author the SDF
   world and ROS2 launch file, and write a scenario spec with
   `predictions` filled in *before* any behavior is tested against it
   (predictions-before-code — TDD applied to a physical system).
2. **`gazebo-launch-session`** — run the launch file (Bash, not MCP), then
   poll `gazebo-mcp` to confirm the bridge is actually live and not
   fabricating data, and spawn the robot.
3. **`gazebo-verify-simulation`** — with zero opinion about the robot's
   control code, check that the simulation itself matches the scenario's
   predictions: entity exists, sim time advances, spawn pose settles
   within tolerance, TF is present, sensors publish plausible values,
   joints are stable. Reports `PASS` / `FAIL` / `INVALID (mock mode
   detected)`.
4. **`gazebo-test-robot-behavior`** — refuses to run unless step 3 reported
   `PASS`. Applies a stimulus, samples the full trajectory (no
   deterministic step primitive exists), and reports endpoint *and*
   trajectory-shape conformance against the prediction, with evidence and
   a likely-cause heuristic, not a bare pass/fail.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Creating a scenario for a new test

A scenario spec is **project-specific** — it lives in the consuming
project, not in this skill.

1. Copy `_scenario-template.yaml` to
   `<project>/scenarios/<scenario_name>.yaml`.
2. Fill in `world`/`launch` paths, `robot` model and spawn pose.
3. Fill in `predictions.spawn_pose` and `predictions.sensors` with values
   derivable from the world geometry authored alongside it — each with an
   explicit tolerance, never a blank.
4. Leave `predictions.behavior` empty until a specific behavior test is
   written against this scenario (see `test-robot-behavior/SKILL.md`,
   Step 1) — it depends on the stimulus applied, not just the static
   world.

A scenario is ready to launch once every prediction has an explicit
tolerance and the world/launch files it references actually exist — only
then should `gazebo-launch-session` be run against it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- VERSIONING -->
## Versioning

Semantic tags (`v0.1.0`, `v0.2.0`...). A consuming project pins the
submodule to a specific tag rather than the main branch — a change to the
stage order or a tool gotcha here must never silently change the behavior
of an ongoing project. Updating the submodule = an explicit decision, not a
side effect of a `git pull`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- CONTRIBUTING -->
## Contributing

The main way this skill grows is through additions to
`resources/reference.md` as `gazebo-mcp` itself gains tools, or through a
new top-level reference file if a second MCP backend or simulator is ever
supported — co-written and validated against a real session, then committed
here so every consuming project benefits.

1. Fork the project
2. Create your branch (`git checkout -b feat/your-change`)
3. Update the relevant skill file(s) or `resources/reference.md`
4. Bump the version (see [Versioning](#versioning)) if the change affects
   consuming projects
5. Open a Pull Request targeting `main`

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Top contributors:

<a href="https://github.com/Synobotix/gazebo-skill/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Synobotix/gazebo-skill" alt="contrib.rocks image" />
</a>



<!-- LICENSE -->
## License

Distributed under the Creative Commons Attribution-ShareAlike 4.0
International License (CC BY-SA 4.0). See `LICENSE` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- CONTACT -->
## Contact

Rémi Boivin - remiboivin021@gmail.com

Project Link: [https://github.com/Synobotix/gazebo-skill](https://github.com/Synobotix/gazebo-skill)

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* [Best-README-Template](https://github.com/othneildrew/Best-README-Template)
* [`kvgork/gazebo-mcp`](https://github.com/kvgork/gazebo-mcp) — the MCP
  server this skill is built against
* [Gazebo Sim](https://gazebosim.org/) and ROS2

<p align="right">(<a href="#readme-top">back to top</a>)</p>


<!-- MARKDOWN LINKS & IMAGES -->
[stars-shield]: https://img.shields.io/github/stars/Synobotix/gazebo-skill.svg?style=for-the-badge
[stars-url]: https://github.com/Synobotix/gazebo-skill/stargazers
[issues-shield]: https://img.shields.io/github/issues/Synobotix/gazebo-skill.svg?style=for-the-badge
[issues-url]: https://github.com/Synobotix/gazebo-skill/issues
[license-shield]: https://img.shields.io/github/license/Synobotix/gazebo-skill.svg?style=for-the-badge
[license-url]: https://github.com/Synobotix/gazebo-skill/blob/main/LICENSE
