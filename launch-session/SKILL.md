---
name: gazebo-launch-session
description: Launch a Gazebo Sim + ROS2 session for a scenario authored by gazebo-create-scenario, and confirm the gazebo-mcp bridge is genuinely connected (not mock mode) before handing off to verification or behavior tests.
trigger: Any request to launch, start, or bring up a Gazebo simulation session, given an existing scenario (from gazebo-create-scenario) or an existing world.
version: 0.1
depends_on: gazebo-create-scenario
---

# $gazebo-launch-session — Launch a verified Gazebo session

Starts the actual simulation process and produces a session handle that
`gazebo-verify-simulation` and `gazebo-test-robot-behavior` build on. See
`../resources/reference.md` for the tool catalog and gotchas.

## Critical constraint

gazebo-mcp has **no launch tool**. It only talks to an already-running
Gazebo/ROS2 stack. This skill's actual "launch" step is a Bash command, not
an MCP call — the MCP is only used afterward, to confirm the launch worked.

## Step 1: Resolve the Scenario

Read `scenarios/<scenario_name>.yaml` (from `gazebo-create-scenario`) to get
the launch file path, world path, and robot spawn pose. If the user pointed
at a raw world file with no scenario spec, note that spawn-pose verification
in the next skill will have nothing to check against — flag this rather than
silently skipping it.

## Step 2: Launch Headless by Default

Run the launch file in the background:

```bash
source /opt/ros/<distro>/setup.bash
ros2 launch <scenario_launch_file> headless:=true &
```

Default to headless. Only pass a `--gui`-equivalent launch arg if the user
explicitly asked to watch the session (authoring/debugging), per the
headless-for-CI / GUI-for-debugging split — GUI runs are not meant to be
asserted against programmatically (nondeterministic frame timing can mask
race conditions).

Capture and record: the background process PID, the world name (from the
scenario or SDF `<world name="...">`), and a log file path
(`redirect stdout/stderr` to a file under `logs/<scenario_name>/`).

## Step 3: Confirm Real Liveness, Not Just Process-Alive

A running process is not the same as a connected bridge. Poll, with a
timeout (e.g. 30s, retrying every 1-2s):

1. `gazebo_get_simulation_status` — must report a live world, not an error.
2. Check the response for the mock-mode note (see `../resources/reference.md`
   gotcha #1). **If mock mode is present, stop here and report failure** —
   do not proceed to spawn or verify anything as if this were a real
   session.
3. `gazebo_list_topics` — confirm the topics the scenario's launch file
   should have brought up (at minimum `/clock`, `/cmd_vel`, `/odom`) are
   actually present.

If the timeout is hit without a clean, non-mock status, stop and surface the
log file contents (tail the log) rather than guessing at the cause.

## Step 4: Spawn the Robot

Using the scenario's `robot.spawn` pose, call `gazebo_spawn_model` (from a
file) or `gazebo_spawn_sdf` (inline XML) as appropriate. Confirm the spawn
call itself doesn't report mock mode.

Do not treat spawn success as pose-correctness — that verification, plus the
settle-time wait, belongs to `gazebo-verify-simulation`, not here. This
skill's job ends at "the robot exists in a live, non-mock session."

## Step 5: Report the Session Handle

Output, for reuse by later skills:

```yaml
session:
  scenario: <scenario_name>
  world_name: <world_name>
  pid: <pid>
  log_file: logs/<scenario_name>/<timestamp>.log
  status: live   # or mock_detected / launch_failed / timeout
```

If status is anything other than `live`, say so plainly and do not imply the
session is ready for testing.
