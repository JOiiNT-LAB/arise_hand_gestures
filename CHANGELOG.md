# Changelog

## Unreleased (arise-v2)

- Repository of its own, extracted with its history from
  [`ros2_arise_vulcanexus`](https://github.com/JOiiNT-LAB/ros2_arise_vulcanexus) (`ros2_ws/src/hand_gestures`).
- Package renamed `hand_gestures` → `arise_hand_gestures` (Python module, launch `package=`, install paths).
  Node, topic, launch-file and config-file names are unchanged.
- The skill action type is now `arise_llm_app_msgs/action/LlmApp` (package renamed in `arise_llm_app`);
  the action name `/skill/llm_app` is unchanged.

## 0.1.0 (2026-12-19, v1)

The package as it is in ARISE v1 (`main`, tag `v1.0.0`), still named `hand_gestures`.

- Free-hand gestures from a camera (MediaPipe) turned into `llm_app` intents through a YAML mapping,
  with arm-and-confirm for risky commands.
- `sunrise_commander`: the same commander driven by Sunrise's own messages (`sunrise_msgs`).
