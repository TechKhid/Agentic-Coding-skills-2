---
name: threejs-inverse-kinematics
description: Plan, implement, tune, and debug inverse kinematics for Three.js simulations, articulated rigs, robot arms, creatures, and avatar limbs. Use when Codex needs to add or repair IK chains, choose a solver such as analytic two-bone, CCD, or FABRIK, wire IK updates into a Three.js render or animation loop, enforce joint limits, or diagnose unstable target-following behavior in JavaScript or TypeScript scenes built on Three.js.
---

# Three.js Inverse Kinematics

## Overview

Implement and debug IK for Three.js by keeping chain ownership, transform spaces, and frame timing explicit. Favor the simplest solver that matches the rig: analytic two-bone for limbs, CCD for short constrained chains, and FABRIK for longer reach-oriented chains.

## Quick Start

1. Inspect the rig and identify the root, ordered joints, end effector, and target.
2. Decide whether the chain is a plain `Object3D` hierarchy, a `Bone` hierarchy in a `Skeleton`, or a simulation model mirrored into Three.js.
3. Choose the solver:
   - Use analytic two-bone for elbows, knees, and other fixed-length limb pairs.
   - Use CCD for short chains when per-joint limits matter.
   - Use FABRIK for longer chains that need smoother reach behavior.
4. Normalize the math to one space before solving. Treat world-vs-local confusion as the default failure mode.
5. Apply the solution, clamp constraints, then call `updateMatrixWorld(true)` before measuring the result again.

## Workflow

### Build Context

- Find rig and animation code that touches `Bone`, `Skeleton`, `SkinnedMesh`, `Object3D`, `Quaternion`, `Euler`, `AnimationMixer`, `lookAt`, or `updateMatrixWorld`.
- Record joint order, rest lengths, local rotation axes, end effector offset, and hard limits.
- Identify every system that writes to the same joints, including authored animation, physics, user input, and procedural aiming.

### Choose the Solver

- Read [references/solver-selection.md](references/solver-selection.md) before implementing a new solver.
- Use analytic two-bone when the chain has exactly two rotating segments and a stable bend plane.
- Use CCD when the chain is short, rotations are the primary output, and per-joint clamping is important.
- Use FABRIK when the chain is longer and positional convergence matters more than exact rotational modeling.
- Escalate carefully when the request implies closed chains, many simultaneous contacts, or full-body balance. Note that plain Three.js IK may be insufficient without a physics or optimization layer.

### Implement the Solve Loop

- Read [references/implementation-patterns.md](references/implementation-patterns.md) when writing or repairing code.
- Store rest data once instead of recomputing bone lengths from a deformed pose every frame.
- Treat quaternions and vectors as source of truth. Convert to Euler only for UI, serialization, or axis-limited clamping.
- Transform targets into a consistent frame before solving. Prefer root-local or world space, but do not mix both inside one iteration.
- Clamp after each joint update instead of only once at the end.
- Stop when the end effector error drops under tolerance or the iteration cap is reached.

### Stabilize the Result

- Read [references/debugging-checklist.md](references/debugging-checklist.md) when the chain jitters, flips, or stretches.
- Blend toward the solved pose or damp target motion when snapping appears.
- Recompute world matrices before reading effector error or pole-vector geometry.
- Verify the end effector attachment point. Many apparent solver bugs are incorrect tip offsets.

## Implementation Rules

- Prefer the existing project style and math helpers unless they are the source of the bug.
- Keep one clear owner per frame for each joint. Document the order if animation, physics, and IK all contribute.
- Preserve segment lengths unless the user explicitly wants stretch IK.
- Mutate the actual `Bone` transforms for `SkinnedMesh` rigs unless the project already maintains a mirrored control rig.
- Clamp axis limits in the joint's local frame, not in world space.
- Avoid solving under non-uniform parent scale. Normalize or isolate the rig first if scaling is involved.
- Define fallback behavior for singularities such as fully extended limbs or a target passing directly through the root-effector line.

## Deliverables

When implementing or fixing IK, usually provide:

- solver or integration code
- a short note explaining the solver choice and frame order
- explicit assumptions about spaces, limits, and target ownership
- a quick verification path with both reachable and unreachable targets

## References

- Read [references/solver-selection.md](references/solver-selection.md) for solver tradeoffs.
- Read [references/implementation-patterns.md](references/implementation-patterns.md) for code skeletons and frame-order guidance.
- Read [references/debugging-checklist.md](references/debugging-checklist.md) for failure modes and verification steps.
