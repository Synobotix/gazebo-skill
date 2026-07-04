# gazebo-mcp tool reference

Shared reference for all `gazebo-*` skills in this repo. Points here
instead of duplicating the tool catalog across skill files. Source:
`kvgork/gazebo-mcp` (ROS2 Humble/Jazzy + Gazebo Harmonic, "modern" backend,
27 tools).

## Three things that will silently break a naive test

1. **Mock mode is silent.** Every tool falls back to fabricated data when
   Gazebo/ROS2 isn't actually reachable, and still returns a normal-looking
   success response — just with a `"note": "Mock mode - Gazebo not
   available"` field somewhere in the payload. **Every skill that reads
   state from gazebo-mcp must check for this note on every call and treat
   its presence as a hard failure**, never as a real observation. Do not
   average it away, do not proceed "just this once."
2. **There is no "launch simulation" tool.** All 27 tools assume Gazebo is
   already running. Starting the actual process is a Bash concern
   (`ros2 launch ...` / `gz sim world.sdf -r`), not an MCP call. Confirm
   liveness by polling `gazebo_get_simulation_status` / `gazebo_list_topics`
   after launch — process-alive is not the same as bridge-connected.
3. **There is no deterministic step-N-ticks tool.** Time control is
   `gazebo_pause_simulation` / `gazebo_unpause_simulation` /
   `gazebo_reset_simulation` / `gazebo_set_simulation_speed` only — the last
   one just returns instructions, it doesn't actually change speed. Behavior
   tests advance time by unpausing for a wall-clock duration and polling
   `gazebo_get_simulation_time`, not by stepping exact ticks. Use wider
   tolerances than an idealized deterministic harness would need.

Also note: `gazebo_load_world`, `gazebo_save_world`, and
`gazebo_set_world_property` only "provide instructions" — they validate and
tell you what to do, they don't mutate a running world. Author world files
directly (Write tool) and load them via the external launch command, not by
trusting these three to do it.

## Model Management (6 tools)

| Tool | Purpose |
|---|---|
| `gazebo_list_models` | List all models. Supports `response_format: "summary"` for ~95% token savings on large scenes. |
| `gazebo_spawn_model` | Spawn from a URDF/SDF file path or XML string, with initial pose. |
| `gazebo_delete_model` | Remove a model. |
| `gazebo_get_model_state` | Query pose + velocity for one model. |
| `gazebo_set_model_state` | Teleport a model's pose and/or set its velocity directly. |
| `gazebo_apply_force` | Apply force/torque to a model — useful for physics probing (e.g. disturbance-rejection tests). |

## Sensor Tools (3 tools)

| Tool | Purpose |
|---|---|
| `gazebo_list_sensors` | List sensors, optionally filtered by model/type. |
| `gazebo_get_sensor_data` | Latest reading for one sensor (camera, lidar, IMU, GPS, contact, etc.). |
| `gazebo_subscribe_sensor_stream` | Subscribe + cache a sensor topic for repeated reads. |

Supported sensor types: camera, depth_camera, rgbd_camera, imu, lidar, ray,
gps, contact, force_torque, magnetometer, altimeter, sonar.

## World Tools (5 tools)

| Tool | Purpose |
|---|---|
| `gazebo_load_world` | Validates a world file and returns loading instructions — does not load it for you. |
| `gazebo_save_world` | Returns instructions for saving — does not save for you. |
| `gazebo_get_world_properties` | Query physics settings, gravity, scene properties. |
| `gazebo_set_world_property` | Returns instructions for updating a property — does not mutate live state. |
| `gazebo_set_gravity` | Actually sets the gravity vector (Earth, Moon, zero-g, custom). |

## Simulation Control (7 tools)

| Tool | Purpose |
|---|---|
| `gazebo_pause_simulation` | Pause physics. |
| `gazebo_unpause_simulation` | Resume physics. |
| `gazebo_reset_simulation` | Reset to initial state. |
| `gazebo_set_simulation_speed` | Returns instructions only — not automated. |
| `gazebo_get_simulation_time` | Query sim time + performance metrics. Poll twice to confirm time is advancing. |
| `gazebo_get_simulation_status` | Comprehensive status — the main liveness/mock check. |
| `gazebo_list_worlds` | List active worlds. |

## ROS2 Tools (6 tools)

| Tool | Purpose |
|---|---|
| `gazebo_list_topics` | Active ROS2 topics with types. |
| `gazebo_get_topic_info` | Detail on one topic. |
| `gazebo_publish_twist` | Publish a velocity command (`/cmd_vel`-style) to drive a robot. |
| `gazebo_get_transform` | Look up a TF transform between two frames. |
| `gazebo_spawn_sdf` | Spawn from a complete inline SDF/URDF XML string. |
| `gazebo_get_joint_states` | Current joint positions/velocities. |

## Token efficiency

Prefer `response_format: "summary"` on list-heavy tools
(`gazebo_list_models`, etc.) over pulling full payloads — this MCP server
implements local filtering for ~95%+ savings on large scenes.
