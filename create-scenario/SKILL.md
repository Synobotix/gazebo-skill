---
name: gazebo-create-scenario
description: Author a reproducible Gazebo Sim world, ROS2 launch file, and scenario spec (with falsifiable predictions) for a robot test.
trigger: Any request to create, author, or set up a new Gazebo simulation scenario, world, or test environment; or a physical layout described in natural language (room dimensions, obstacles, walls, ramps) that needs to become a testable simulation.
version: 0.1
---

# $gazebo-create-scenario — Author a Gazebo test scenario

## Principle

The skill is the method, reusable from one project to another. The
resulting artifacts (worlds, launch files, scenario specs, logs) are
specific to each project and live alongside it, not inside the skill.

## Recommended folder structure

```
gazebo-projects/
  <project-name>/
    worlds/<scenario_name>.sdf
    launch/<scenario_name>.launch.py
    scenarios/<scenario_name>.yaml   # duplicated from _scenario-template.yaml
    logs/<scenario_name>/...

skills/gazebo/                      # this skill, as a submodule
  resources/
    reference.md                    # gazebo-mcp tool catalog + gotchas
```

Turn a natural-language description of a test situation into three
reproducible artifacts: an SDF world, a ROS2 launch file, and a scenario
spec YAML that a later behavior test can be checked against. See
`../resources/reference.md` for the full gazebo-mcp tool catalog and its
gotchas (mock mode, no launch tool, no deterministic step).

## Core principle: predictions before code

Write the `predictions` section of the scenario spec **before** any
controller behavior is tested against it. If the expected pose/sensor values
aren't nailed down at authoring time, there's nothing to falsify later and
tolerances end up tuned post-hoc to whatever the robot happened to do. This
is TDD applied to a physical system: the scenario is the failing test, the
controller is the implementation.

## Step 1: Clarify Scenario Intent

Extract from the user's description (ask only if genuinely ambiguous):
- Room/world dimensions and floor type.
- Obstacles: type (wall, box, ramp, cylinder), exact pose, dimensions.
- Robot model (default: TurtleBot3 — Burger/Waffle/Waffle Pi, matching
  gazebo-mcp's primary support) and its spawn pose.
- What the test is meant to exercise (e.g. "drive straight 2m", "detect wall
  at known range", "avoid an obstacle").

## Step 2: Author the SDF World File

Write to `worlds/<scenario_name>.sdf`. Use Gazebo Sim (modern) SDF syntax —
`<world>` with `<physics>`, `<plugin>` entries for the modern System
plugins (not classic WorldPlugin), and explicit obstacle geometry so
expected sensor values can be derived analytically in Step 4.

Keep physics deterministic and named explicitly:

```xml
<sdf version="1.9">
  <world name="<scenario_name>">
    <physics name="default_physics" type="ode">
      <max_step_size>0.001</max_step_size>
      <real_time_factor>1.0</real_time_factor>
    </physics>
    <plugin filename="gz-sim-physics-system" name="gz::sim::systems::Physics"/>
    <plugin filename="gz-sim-sensors-system" name="gz::sim::systems::Sensors"/>
    <plugin filename="gz-sim-scene-broadcaster-system" name="gz::sim::systems::SceneBroadcaster"/>
    <include>
      <uri>model://ground_plane</uri>
    </include>
    <light type="directional" name="sun">
      <cast_shadows>true</cast_shadows>
      <pose>0 0 10 0 0 0</pose>
      <direction>-0.5 0.1 -0.9</direction>
    </light>
    <!-- obstacles go here, each with an explicit <pose> -->
  </world>
</sdf>
```

## Step 3: Author the ROS2 Launch File

Write to `launch/<scenario_name>.launch.py`. Must bring up, in order: the
world (`ros_gz_sim` `gz_sim.launch.py` with the SDF from Step 2), the robot
spawn (`ros_gz_sim create` or the TurtleBot3 spawn launch), and a
`ros_gz_bridge` node mapping at minimum `/cmd_vel`, `/odom`, `/tf`, and any
sensor topics named in Step 4's predictions. This is the file
`gazebo-launch-session` will actually execute — the MCP does not launch
anything itself (see `../resources/reference.md`, gotcha #2).

## Step 4: Author the Scenario Spec

Duplicate `../_scenario-template.yaml` to `scenarios/<scenario_name>.yaml`.
Fill in:
- `world` / `launch`: the paths written in Steps 2-3.
- `robot`: model and spawn pose.
- `predictions.spawn_pose` / `predictions.sensors`: values derivable from
  the world geometry, each with an explicit tolerance.

Leave `predictions.behavior` empty (or delete the template's example
entry) — it's populated per-test by whoever writes the specific behavior
test (see `../test-robot-behavior/SKILL.md`), since it depends on the
stimulus being applied, not just the static world.

## Step 5: Sanity Checklist Before Reporting Done

- [ ] Every obstacle in the SDF has an explicit `<pose>` — no implicit
      defaults, since sensor predictions in Step 4 depend on exact geometry.
- [ ] `predictions.spawn_pose` matches `robot.spawn` exactly (the point is to
      verify the robot ends up where it was told to, not to describe
      something else).
- [ ] The launch file references the SDF file actually written in Step 2 (no
      stale path from a copied template).
- [ ] Report the three file paths created and one sentence on what the
      scenario is meant to test.
