---
name: gazebo-verify-simulation
description: Verify a launched Gazebo session is itself trustworthy — spawn pose, physics, TF, and sensors behave as the scenario predicts — before any robot behavior test is allowed to run against it.
trigger: After gazebo-launch-session reports status live, before any behavior test; or any request to check, verify, or validate that the simulation/session is working correctly, independent of the robot's control code.
version: 0.1
depends_on: gazebo-launch-session
---

# $gazebo-verify-simulation — Sim-fidelity gate

This is the **sim-fidelity gate**: it checks whether Gazebo itself is doing
what the scenario says it should, with zero opinion about the robot's
control code. It exists as a separate skill from
`gazebo-test-robot-behavior` on purpose — if a downstream behavior test
fails, you need to already know the simulation layer was sound, otherwise
every failure has two possible causes and no way to tell them apart. See
`../resources/reference.md` for tool details and gotchas.

## Precondition

Refuse to run meaningfully if the session handle from `gazebo-launch-session`
isn't `status: live`. If the user invokes this skill directly without a live
session, launch-check first (`gazebo_get_simulation_status`) and stop with a
clear message if it's not live or is in mock mode — do not fabricate a
pass/fail report from mock data.

## Checks, in order

Every read below must be checked for the mock-mode note (`../resources/reference.md`
gotcha #1). A single mock-mode response anywhere invalidates the whole
report — mark the report `INVALID (mock mode detected)` and stop, don't mix
mock and real reads into one verdict.

1. **Entity exists** — `gazebo_list_models`, confirm the scenario's robot
   name is present.

2. **Sim time is actually advancing** — call `gazebo_get_simulation_time`
   twice, a couple seconds apart. If it hasn't advanced, physics isn't
   running even though the process is alive; stop here.

3. **Settle, then check spawn pose** — wait `settle_time_s` from the
   scenario (physics needs time to resolve collision geometry, wheels
   settling, joints initializing — checking immediately after spawn measures
   the wrong thing). Then `gazebo_get_model_state` and compare against
   `predictions.spawn_pose` in the scenario, using its tolerance. Record
   both the commanded pose and the observed pose explicitly in the report —
   never just "pose OK".

4. **TF exists (if the scenario has a ROS2 bridge)** — `gazebo_get_transform`
   for `odom` → the robot's base frame. A robot can be correctly placed in
   Gazebo's own frame while being wrong or absent in TF if the bridge or
   URDF frames are misconfigured — check both, don't assume one implies the
   other.

5. **Sensors are actually publishing** — for each entry in
   `predictions.sensors`, `gazebo_list_sensors` to confirm it exists, then
   `gazebo_get_sensor_data` and compare the reading against
   `expected_m`/tolerance. A sensor that's configured but silent (no data,
   or stale data) is a fidelity failure, not a behavior failure — report it
   here, not downstream.

6. **Joints present and stable** — `gazebo_get_joint_states`; for a
   differential-drive robot at rest post-settle, wheel velocities should be
   ~0. Non-zero here after settling suggests the robot is drifting or
   falling, which would otherwise be misdiagnosed as a controller bug later.

## Output: Structured Report

Never conclude with a vague "looks fine". Emit, e.g.:

```yaml
verify_simulation:
  scenario: <scenario_name>
  result: PASS   # or FAIL, or INVALID (mock mode detected)
  checks:
    entity_exists: {result: pass}
    sim_time_advancing: {result: pass, delta_s: 2.01}
    spawn_pose:
      result: pass
      expected: {xyz: [0.0, 0.0, 0.05], yaw: 0.0}
      observed: {xyz: [0.01, -0.02, 0.04], yaw: 0.01}
      tolerance: {position: 0.02, yaw: 0.03}
    tf_available: {result: pass, frames: [odom, base_link]}
    sensors:
      - topic: /scan
        result: pass
        expected_m: 2.0
        observed_m: 1.97
    joints_stable: {result: pass, max_wheel_velocity: 0.001}
```

If `result: FAIL`, state plainly that `gazebo-test-robot-behavior` should
not be run against this session until the failing check is fixed — running
a behavior test on top of an unverified simulation produces a result that
tells you nothing.
