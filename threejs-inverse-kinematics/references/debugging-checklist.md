# Debug IK Failures

Start with the assumption that transform spaces or frame order are wrong.

## Check Common Symptoms

- If the chain moves away from the target, inspect world-vs-local conversions and quaternion multiplication order.
- If the end effector lags one frame behind the target, call `updateMatrixWorld(true)` before measuring positions and after solving.
- If the elbow or knee flips, stabilize the bend plane or pole vector and define a fallback for near-straight poses.
- If the chain spirals or twists, separate swing from twist or constrain roll around the bone axis.
- If segment lengths appear to change, stop recomputing lengths from the animated pose and inspect parent scaling.
- If the chain jitters around an unreachable target, clamp target distance, cap iterations, and blend the result.
- If helpers move correctly but the skinned mesh does not, verify that the actual `Bone` hierarchy receives the solved transforms.
- If the solver works until animation starts, identify which system writes last and make ownership explicit.

## Verify The Rig

- Draw axes for the root, each joint, and the end effector.
- Draw line segments for the current chain and a marker for the target.
- Log rest lengths once and confirm they stay constant.
- Confirm the end effector offset. A misplaced socket or tool mount can look like solver drift.

## Verify Edge Cases

Test at least these cases:

- a reachable target inside the normal workspace
- an unreachable target beyond maximum reach
- a near-singular target aligned with the root-effector line
- a fast-moving target that stresses damping and iteration limits

## Apply Safe Fixes First

- Add damping before raising iteration counts.
- Fix space conversions before tuning tolerances.
- Clamp locally before introducing more solver complexity.
- Remove non-uniform scale from the rig path before rewriting math.
