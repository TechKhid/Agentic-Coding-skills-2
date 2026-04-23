# Implement The Solve Loop

Keep frame order explicit:

1. Advance input, physics, or authored animation.
2. Refresh world transforms.
3. Compute or update IK targets.
4. Solve IK.
5. Refresh world transforms again.
6. Render or hand off to the next system.

Call `updateMatrixWorld(true)` before reading world-space positions inside the solver and after writing the solved rotations.

## Keep Spaces Consistent

- Choose one working space per solve pass.
- Convert targets, joint positions, and bend-plane inputs into that space before iterating.
- Convert world-space delta rotations into joint-local space before multiplying into `joint.quaternion`.
- Avoid solving under non-uniform ancestor scale.

## Use Quaternion-First Updates

Use quaternions as the main state and clamp in local joint space after each update.

```js
function applyWorldDeltaAsLocal(joint, deltaWorld) {
  const parentWorld = new THREE.Quaternion();
  joint.parent?.getWorldQuaternion(parentWorld);

  const deltaLocal = parentWorld.clone().invert()
    .multiply(deltaWorld)
    .multiply(parentWorld);

  joint.quaternion.premultiply(deltaLocal).normalize();
}
```

Adapt the exact multiplication order to the project's existing conventions, but keep the frame conversion explicit.

## Use A CCD Skeleton

Use this structure for short chains when you want rotations directly:

```js
function solveCCD(chain, targetWorld, {
  iterations = 12,
  tolerance = 0.01,
  clampJoint,
} = {}) {
  chain.root.updateMatrixWorld(true);

  for (let iter = 0; iter < iterations; iter += 1) {
    for (let i = chain.joints.length - 1; i >= 0; i -= 1) {
      const joint = chain.joints[i];
      joint.updateMatrixWorld(true);

      const jointPos = new THREE.Vector3().setFromMatrixPosition(joint.matrixWorld);
      const effectorPos = new THREE.Vector3().setFromMatrixPosition(chain.effector.matrixWorld);

      const toEffector = effectorPos.sub(jointPos).normalize();
      const toTarget = targetWorld.clone().sub(jointPos).normalize();

      if (toEffector.lengthSq() === 0 || toTarget.lengthSq() === 0) {
        continue;
      }

      const deltaWorld = new THREE.Quaternion().setFromUnitVectors(toEffector, toTarget);
      applyWorldDeltaAsLocal(joint, deltaWorld);
      clampJoint?.(joint);
      chain.root.updateMatrixWorld(true);
    }

    const error = chain.effector.getWorldPosition(new THREE.Vector3())
      .distanceTo(targetWorld);

    if (error <= tolerance) {
      break;
    }
  }
}
```

Replace `clampJoint` with project-specific local-axis or swing-twist constraints.

## Use An Analytic Two-Bone Pattern

Use analytic two-bone when the chain is exactly root-mid-tip:

1. Measure upper and lower segment lengths from the rest pose.
2. Compute the target vector from root to target.
3. Clamp the target distance to `[abs(len1 - len2), len1 + len2]`.
4. Build a stable bend plane from a pole vector or preferred normal.
5. Solve joint angles with the law of cosines.
6. Convert the result back into the local joint frames used by the rig.

Prefer this path for arms and legs before reaching for an iterative solver.

## Reconstruct Rotations After FABRIK

If you solve positions first, rebuild each joint orientation by aligning the rest-pose bone direction to the solved child direction. Reapply any twist policy separately; direct look-at logic often produces unwanted roll if you do not constrain it.
