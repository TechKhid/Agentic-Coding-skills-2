# Choose A Solver

Use the simplest solver that satisfies the rig.

## Prefer Analytic Two-Bone

Use analytic two-bone when the chain is a classic limb with two rotating segments, such as shoulder-elbow-wrist or hip-knee-ankle.

Choose it when you need:

- exact, fast solutions
- stable performance every frame
- explicit bend-plane control through a pole vector or preferred plane

Avoid stretching unless the request explicitly asks for it. Clamp the target distance to the reachable range before solving.

## Prefer CCD

Use cyclic coordinate descent when the chain is short, joint limits matter, and you want a straightforward iterative solver that outputs rotations directly.

Choose it when you need:

- 3 to 8 joints
- per-joint clamping after every update
- easy integration into an existing `Object3D` or `Bone` hierarchy

Expect these tradeoffs:

- converge quickly on short chains
- jitter near singularities or unreachable targets unless you damp or blend
- become sensitive to world/local space mistakes

## Prefer FABRIK

Use FABRIK when the chain is longer and reach stability matters more than directly updating rotations.

Choose it when you need:

- smoother convergence on longer chains
- good behavior for tails, tentacles, ropes, or multi-link robot arms
- a positional pass followed by reconstruction of joint rotations

Expect these tradeoffs:

- require extra work to reconstruct rotations cleanly
- make angular limits harder than CCD
- still need special handling for unreachable targets

## Escalate Beyond Basic IK

Pause and set expectations when the request includes:

- closed kinematic loops
- multiple contact constraints
- full-body balance
- feet, hands, or tools that must remain locked while the whole body adapts

In those cases, explain that pure Three.js scene-graph IK may not be enough and that a physics, robotics, or optimization layer may be more appropriate.
