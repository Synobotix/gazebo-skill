---
name: gazebo-test-robot-behavior
description: Test the robot controller under development by publishing a stimulus in a verified Gazebo session and comparing observed trajectory/sensor behavior against the scenario's predicted behavior.
trigger: Any request to test, validate, or check whether the robot's actual behavior in simulation matches the expected/predicted behavior — only once gazebo-verify-simulation has reported PASS for the session.
version: 0.1
depends_on: gazebo-verify-simulation
---

# $gazebo-test-robot-behavior — Behavior-conformance test

This is the **behavior-conformance test**: given a session already confirmed
sound by `gazebo-verify-simulation`, drive the robot and check whether its
control code does what it's supposed to. It never re-checks simulation
fidelity itself — that's a precondition, not part of this skill's job. See
`../resources/reference.md` for tool details and gotchas.

## Precondition — do not skip

Refuse to run if `gazebo-verify-simulation` hasn't reported `PASS` for this
session. If it hasn't been run, say so and suggest running it first — do not
silently run it as a side effect (the user should see fidelity and behavior
as two separate, separately-reported steps), and do not proceed on a session
that reported FAIL or was never checked. If any read during this test itself
returns mock-mode, stop immediately and mark the whole test `INVALID` — a
behavior result built on fabricated sensor/pose data is worse than no result,
since it looks like a real pass or fail.

## Step 1: Define the Stimulus and Prediction

If the scenario's `predictions.behavior` is empty (see
`../create-scenario/SKILL.md`), define it now, before running anything —
duplicate the `behavior` entry shape from `../_scenario-template.yaml`:

```yaml
predictions:
  behavior:
    - name: forward_velocity_tracking
      stimulus:
        tool: gazebo_publish_twist
        linear_x: 0.5
        angular_z: 0.0
        duration_s: 4.0
      expect:
        final_pose: {x: 2.0, y: 0.0, yaw: 0.0}
        tolerance: {position: 0.2, yaw: 0.05}
        max_lateral_drift: 0.12
```

Writing this down first is the point — it's a falsifiable prediction, not a
target to be adjusted after seeing the result.

## Step 2: Reset to a Known Baseline

Before applying the stimulus, confirm you're starting from the verified
spawn state: re-check `gazebo_get_model_state` against
`predictions.spawn_pose` (cheap re-check, catches drift between verify and
test if time has passed) and `gazebo_get_simulation_time` as t0.

## Step 3: Apply the Stimulus and Poll (No Deterministic Step Exists)

Publish via `gazebo_publish_twist` (or `gazebo_apply_force` for a
disturbance-style test) for the stimulus's `duration_s`. Since gazebo-mcp has
no step-N-ticks primitive, sample state at a fixed wall-clock interval (e.g.
every 0.5s) for the duration:

- `gazebo_get_model_state` (pose)
- `gazebo_get_transform` (odom → base_link, if bridged)
- `gazebo_get_joint_states` (wheel velocities, if relevant)
- any sensor named in `predictions.sensors`

Keep every sample, not just the last one — this is the record-then-analyze
pattern: you need the full trajectory to diagnose *why* something failed,
not just *that* it failed.

## Step 4: Compare Endpoint AND Trajectory Shape

Don't only check the final pose. A robot that arrives at the right
`(x, y, yaw)` via a spiral has a different bug than one that drove straight
there — check both:

- **Endpoint conformance**: final pose vs `expect.final_pose` within
  `tolerance`.
- **Trajectory-shape conformance**: max lateral drift from the straight-line
  path (or whatever path shape the stimulus implies) vs
  `expect.max_lateral_drift`; monotonic progress in the commanded direction;
  no unexpected stops or reversals in the sampled series.

## Step 5: Report, With Evidence — Never Just Pass/Fail

```yaml
test_robot_behavior:
  scenario: <scenario_name>
  test: forward_velocity_tracking
  result: FAIL
  expected:
    final_pose: {x: 2.0, y: 0.0, yaw: 0.0}
    tolerance: {position: 0.2}
  observed:
    final_pose: {x: 1.42, y: 0.03, yaw: 0.01}
  evidence:
    mean_commanded_vx: 0.50
    mean_observed_vx: 0.36
    max_lateral_drift: 0.04
    sample_count: 8
  likely_cause: "mean observed vx is 72% of commanded — check wheel radius or diff-drive plugin gain, not a navigation/planning bug"
  artifacts:
    - logs/<scenario_name>/behavior_<test_name>_<timestamp>.yaml   # full sampled trajectory
```

## Step 6: On Failure, Write the Debug Bundle

Dump to `logs/<scenario_name>/`: the scenario spec used, the full sampled
trajectory from Step 3, the expected-vs-observed table, and the one-line
`likely_cause` heuristic. This is what makes a failing run debuggable in a
follow-up session instead of requiring a re-run from scratch.
