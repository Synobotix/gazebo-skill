## Gazebo (gazebo-mcp)

This project uses the `gazebo-create-scenario` / `gazebo-launch-session` /
`gazebo-verify-simulation` / `gazebo-test-robot-behavior` skill (submodule
at `skills/gazebo`) for any Gazebo Sim / ROS2 simulation work.

- Before any Gazebo task: read the four `skills/gazebo/<stage>/SKILL.md`
  files in full (`create-scenario`, `launch-session`, `verify-simulation`,
  `test-robot-behavior`), plus `skills/gazebo/resources/reference.md` —
  they define the method, the folder layout (`worlds/`, `launch/`,
  `scenarios/`, `logs/`), and the tool gotchas.
- **Pipeline order is mandatory, not advisory**: `gazebo-create-scenario` →
  `gazebo-launch-session` → `gazebo-verify-simulation` →
  `gazebo-test-robot-behavior`. Never run a later stage on a session that
  hasn't cleared the stage before it (in particular: never run a behavior
  test on a session `gazebo-verify-simulation` hasn't reported `PASS` for —
  a failure there has two possible causes and no way to tell them apart).
- **Mock mode is a hard failure, not a data point.** Every gazebo-mcp tool
  falls back to fabricated data when Gazebo/ROS2 isn't reachable and still
  returns a normal-looking success response with a buried
  `"note": "Mock mode - Gazebo not available"` field. Any skill that reads
  state must check for this note on every call — its presence invalidates
  the whole report, never just one field.
- **There is no launch tool and no deterministic step-N-ticks tool** in
  gazebo-mcp — launching is a Bash concern (`ros2 launch ...`), and time
  advances by unpausing for a wall-clock duration, not by stepping exact
  ticks. Use tolerances wide enough to account for that.
- Scenario specs are project-specific — duplicate
  `skills/gazebo/_scenario-template.yaml` into
  `scenarios/<scenario_name>.yaml`, one per test scenario, never edited in
  the skill itself.
