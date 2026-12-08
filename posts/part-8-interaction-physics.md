---
title: "Three.js from Scratch, Part 8: Grab, Throw, Collide"
date: 2026-12-08
part: 8
short: Grab, Throw, Collide
slug: part-8-interaction-physics
demo: demos/part-8/
tags: [three.js, raycaster, physics, rapier, interaction]
description: "The series finale: make three.js scenes you can touch. Pointer events and Raycaster picking with hover, click and layers, picking instances of an InstancedMesh by instanceId, dragging with DragControls and on a plane, Rapier physics with rigid bodies, colliders and mesh syncing, a fixed timestep with interpolation, grabbing and throwing bodies with the pointer, and what Part 7's performance lessons mean for physics. With a physics playground, diagrams, screenshots and a wrap-up of all eight parts."
image: /3d-tutorial/images/part-8/social-card.png
imageHeight: 675
---

For seven parts our scenes have been something to look at. You could orbit the camera, flip a switch in a panel, and that was it. The objects themselves did not care about you, and they did not care about each other either: a box could pass straight through a sphere and neither would notice.

This last part fixes both. First the **interaction**: find out which object is under the mouse pointer, highlight it, click it, and drag it around, including one instance out of the thousands in an `InstancedMesh`. Then the **physics**: we hand our objects to a real physics engine, Rapier, so that they fall, bounce, stack and knock each other over. We run that engine at a fixed rate that does not care about the display's refresh rate, and we draw it smoothly anyway. Finally, the two come together: you grab a body with the pointer and throw it. Here is where we end up, so try it now. Grab a box and throw it, or Shift+click to fire a cannonball at the tower:

<div class="demo">
  <iframe src="/3d-tutorial/demos/part-8/" title="Live demo: a physics playground. A tower of wooden-block style planks stands in a walled arena, surrounded by a pile of colourful boxes, balls and barrels. You can grab any object with the pointer and throw it, or Shift+click to fire a heavy ball. A panel spawns more shapes, makes it rain, builds a new tower, changes gravity, bounciness and time scale, and has explode and reset buttons. A status box shows the number of bodies, how many are awake, the physics time per step, the picking time and the draw calls." loading="lazy"></iframe>
</div>
<p class="demo-links"><a href="/3d-tutorial/demos/part-8/" target="_blank" rel="noopener">Open the demo full screen ↗</a> · <a href="https://github.com/iodiot/3d-tutorial/tree/main/demos/part-8" target="_blank" rel="noopener">Source on GitHub ↗</a></p>

> Everything uses Three.js **r186** (npm version `0.186.1`) and the classic `WebGLRenderer`, with the import map from Parts 1 to 4. For physics we add **Rapier 0.21.0**, the `@dimforge/rapier3d-compat` package from jsDelivr. As in Part 7, the timings in the screenshots come from a headless browser with a *software* GPU, so the frame rates are far lower than on your machine. Physics and picking run on the CPU, so their milliseconds are closer to real life, but they are still from my test machine, not yours.

## Step 1: pointer events and Raycaster

The screen is flat and the scene is not. To find out what is under the mouse, three.js does what a camera does in reverse: it shoots a **ray** from the camera through the pixel under the pointer, out into the scene, and lists every object that ray passes through. That is `Raycaster`.

It works in three steps. First, convert the pointer position from pixels into **normalized device coordinates** (NDC): x and y from −1 to +1, with +1 at the top. Use the canvas rectangle, not the window, because the canvas does not always fill the page (it does not on this site):

```js
const raycaster = new THREE.Raycaster();
const pointer = new THREE.Vector2();

function setPointer(event) {
  const rect = renderer.domElement.getBoundingClientRect();
  pointer.x = ((event.clientX - rect.left) / rect.width) * 2 - 1;
  pointer.y = -((event.clientY - rect.top) / rect.height) * 2 + 1;   // y is flipped: +1 is the top
}
```

Then build the ray from the camera through that point, and test objects against it:

```js
raycaster.setFromCamera(pointer, camera);
const hits = raycaster.intersectObjects(pickable, false);  // false: do not test the children
if (hits.length) {
  const hit = hits[0];        // the nearest one
  hit.object;                 // the Mesh
  hit.distance;               // from the camera, in world units
  hit.point;                  // where the ray hit, in world space
  hit.faceIndex;              // which triangle
  hit.normal;                 // the interpolated normal there, in the object's own space
  hit.uv;                     // the texture coordinate there
}
```

`intersectObjects` returns **every** hit along the ray, sorted nearest first, so `hits[0]` is what the user sees. A ray that goes through a sphere hits it twice, on the way in and on the way out, but only for double-sided materials. By default a ray only hits front faces, the same faces the renderer draws.

<figure>
  <img src="/3d-tutorial/images/part-8/picking.svg" alt="Diagram in three panels. 1, pointer to NDC: a screen rectangle with corners labelled minus one plus one and plus one minus one, a pointer arrow, and the two formulas for x and y using clientX, clientY, the canvas rectangle's left, top, width and height. 2, setFromCamera to a ray: a camera shoots a yellow ray through the near plane; it passes a glass pane on layer 1, which is skipped, then hits a red box, labelled hits zero, and a yellow sphere behind it, labelled hits one; an arrow marks the distance. 3, a hit: a card listing object, distance, point in world space, face and faceIndex, normal in local space, uv, instanceId for InstancedMesh and batchId for BatchedMesh. Footer: picking is a ray test on the CPU, so test only what can be picked, at most once per frame." width="900" height="440" loading="lazy">
</figure>

**Hover and click.** Hovering means picking on `pointermove`. Clicking is less obvious than it sounds, because `OrbitControls` also uses the left button: a click that ends an orbit drag should not select anything. So the demo counts a click only when the pointer moved less than five pixels between `pointerdown` and `pointerup`:

```js
let downAt = null;
canvas.addEventListener('pointerdown', (e) => { downAt = { x: e.clientX, y: e.clientY }; });
canvas.addEventListener('pointerup', (e) => {
  if (!downAt || Math.hypot(e.clientX - downAt.x, e.clientY - downAt.y) > 5) return;  // it was a drag
  setPointer(e);
  pick();
  if (hovered) hovered.material.color.setHSL(Math.random(), 0.75, 0.6);
});
```

Use **pointer events**, not mouse events. `pointerdown`, `pointermove` and `pointerup` fire for the mouse, a pen and a finger alike, so the same code works on phones. `OrbitControls` sets `touch-action: none` on the canvas, so the browser does not scroll the page under your finger.

**Pick once per frame.** A mouse can send more than a hundred `pointermove` events per second, more than the screen draws. Raycasting in the event handler wastes work, so the handler only stores the position and sets a flag, and the animation loop does the picking:

```js
canvas.addEventListener('pointermove', (e) => { setPointer(e); pointerDirty = true; });

renderer.setAnimationLoop(() => {
  if (controls.update() || pointerDirty) { pick(); pointerDirty = false; }  // the camera moved, or the pointer did
  renderer.render(scene, camera);
});
```

There is one trap here, and step 1 fell into it while I wrote it. `Raycaster` uses the objects' and the camera's `matrixWorld`, and those are only brought up to date by `renderer.render()`. Pick **before the first render**, or right after you moved something, and you test against stale matrices: nothing gets hit. So `pick()` updates them first. The camera is not part of the scene, so it needs a call of its own:

```js
function pick() {
  scene.updateMatrixWorld();
  camera.updateMatrixWorld();
  raycaster.setFromCamera(pointer, camera);
  // ...
}
```

**Layers.** Not everything that is visible should be pickable: glass, a particle effect, a helper, a big invisible trigger volume. Every `Object3D` has `layers`, a set of 32 on/off bits, and an object is drawn only if it shares a layer with the camera. The same rule holds for the ray: an object is tested only if it shares a layer with `raycaster.layers`. In step 1 the glass pane is on layer 1 only. The camera has layer 1 enabled, so it draws the glass. The raycaster is on layer 0 only, so the ray goes straight through to the shapes behind:

```js
glass.layers.set(1);          // only layer 1
camera.layers.enable(1);      // the camera draws layers 0 and 1
// raycaster.layers is layer 0 by default: the glass is skipped
raycaster.layers.enable(1);   // the "ray sees layer 1" checkbox: now the glass blocks the ray
```

<figure>
  <img src="/3d-tutorial/images/part-8/step-1-picking.webp" alt="Screenshot of step 1: a red box, a yellow sphere, a green torus knot, a blue cone and a purple cylinder in a row on a dark floor, with a transparent glass pane with light blue edges standing in front of the first three. A small white dot sits on the sphere where the ray hit it. The status box shows the pointer in NDC, raycaster.layers 0 only, hits zero sphere at distance 10.29 with its point, faceIndex and normal, one hit, and zero clicks. A panel has a ray sees layer 1 checkbox." width="960" height="600" loading="lazy">
  <figcaption>Step 1: the pointer is over the sphere, behind the glass. The glass is on layer 1, so the ray ignores it. (<a href="/3d-tutorial/demos/part-8/step-1.html" target="_blank" rel="noopener">step-1.html</a>)</figcaption>
</figure>

The highlight itself is just `material.emissive.set(0x444444)` on the hovered mesh and back to black on the old one. That only works because each shape has its own material. If several meshes share one material, highlighting one would light up all of them.

## Step 2: picking instances

In Part 7 we drew thousands of objects with one `InstancedMesh`. To the raycaster, that is one object, but the hit still tells you **which copy** was hit: `hit.instanceId`. With a `BatchedMesh`, the same field is called `hit.batchId`. Step 2 is a field of 900 cubes in one draw call. Hover one and it turns pink and grows; click one and it pops:

```js
const hits = raycaster.intersectObject(mesh);   // mesh is an InstancedMesh
const id = hits.length ? hits[0].instanceId : -1;

if (hoveredId >= 0) mesh.setColorAt(hoveredId, baseColors[hoveredId]);   // un-highlight the old one
if (id >= 0) mesh.setColorAt(id, HIGHLIGHT);
mesh.instanceColor.needsUpdate = true;          // upload the colours again
hoveredId = id;
```

Everything we know from Part 7 about instances applies. The colour is changed with `setColorAt`, the size and position with `setMatrixAt`, and neither shows up until you set `needsUpdate` on `instanceColor` or `instanceMatrix`. To "pop" a cube, the demo shrinks its matrix to scale 0 and grows it back two seconds later. Nothing is deleted, so nothing is reallocated.

<figure>
  <img src="/3d-tutorial/images/part-8/step-2-instances.webp" alt="Screenshot of step 2: a field of 900 tall and short cubes in six colours, seen from above at an angle, like a tiny city. One cube near the centre is bright pink and taller than its neighbours. The status box says InstancedMesh, 900 cubes, 1 draw call, instanceId 585, its distance and point, and raycast 1.90 ms, tests every instance." width="960" height="600" loading="lazy">
  <figcaption>Step 2: one draw call, and the ray still knows that the pink cube is instance 585. (<a href="/3d-tutorial/demos/part-8/step-2.html" target="_blank" rel="noopener">step-2.html</a>)</figcaption>
</figure>

Look at the cost line. `InstancedMesh.raycast` first tests the bounding sphere around all the instances, and if the ray passes through it, it tests **every instance**, one by one, with its own matrix. Instancing saves draw calls, not raycasting work. On my test machine one ray against the field cost about 0.35 ms at 1,000 cubes, 0.76 ms at 10,000 and 3 ms at 40,000. Switch the panel to 40,000 cubes and move the mouse: the cost line grows with the count. Two ways out:

- **A spatial index.** The `three-mesh-bvh` library builds a bounding volume hierarchy for a geometry, so a ray only tests the few triangles near its path instead of all of them. That is the fix for big, detailed meshes.
- **Let the physics engine pick.** A physics engine already keeps every collider in a spatial index for its own collision checks. We will use that in step 6, and in the final demo it is hundreds of times cheaper than testing every instance.

Also remember the bounding sphere from Part 7: three.js computes it once and does not update it when instances move. That breaks raycasting as well as culling. If the instances moved outside the old sphere, call `mesh.computeBoundingSphere()` before you pick.

## Step 3: dragging

Dragging means: on `pointerdown`, pick an object; on `pointermove`, move it so that it stays under the pointer; on `pointerup`, let go. The question is *where* "under the pointer" is. The pointer is a ray, not a point, so we need a surface for the ray to hit: a **plane**. Which plane we choose decides how dragging feels.

**`DragControls`** from the addons does the whole thing for a list of objects. It picks on `pointerdown`, highlights on hover, and moves the object on a plane that **faces the camera** and passes through the object:

```js
import { DragControls } from 'three/addons/controls/DragControls.js';

const drag = new DragControls(crates, camera, renderer.domElement);
drag.addEventListener('hoveron', (e) => e.object.material.emissive.set(0x333333));
drag.addEventListener('hoveroff', (e) => e.object.material.emissive.set(0x000000));
drag.addEventListener('dragstart', () => { orbit.enabled = false; });   // do not orbit while dragging
drag.addEventListener('dragend', () => { orbit.enabled = true; });
drag.addEventListener('drag', (e) => {
  // the camera-facing plane goes through the floor too: keep the crate above it
  const half = e.object.geometry.parameters.height / 2;
  e.object.position.y = Math.max(half, e.object.position.y);
});
```

The other properties worth knowing are `drag.recursive` (pick children too, `true` by default), `drag.transformGroup` (move the whole group instead of the child that was hit), and `drag.enabled`. With the right mouse button, `DragControls` **rotates** the object instead of moving it, at `drag.rotateSpeed`.

The camera-facing plane is great for objects floating in space. On a floor it is odd: move the pointer down and the crate moves toward the camera *and down*, into the floor. That is why the `drag` handler above clamps `y`. For things that stand on a floor, a **horizontal plane** at the height where you grabbed is usually what people expect. It only takes a few lines to do it yourself:

```js
const plane = new THREE.Plane(new THREE.Vector3(0, 1, 0), 0);
const offset = new THREE.Vector3(), hitPoint = new THREE.Vector3();

canvas.addEventListener('pointerdown', (event) => {
  setPointer(event);
  raycaster.setFromCamera(pointer, camera);
  const hit = raycaster.intersectObjects(crates, false)[0];
  if (!hit) return;                               // empty space: let OrbitControls have it
  dragged = hit.object;
  plane.constant = -hit.point.y;                  // the plane y = hit.point.y
  offset.copy(dragged.position).sub(hit.point);   // so the crate does not jump to the pointer
  orbit.enabled = false;
  canvas.setPointerCapture(event.pointerId);      // keep getting moves outside the canvas
}, { capture: true });

canvas.addEventListener('pointermove', (event) => {
  if (!dragged) return;
  setPointer(event);
  raycaster.setFromCamera(pointer, camera);
  if (raycaster.ray.intersectPlane(plane, hitPoint)) {
    dragged.position.x = hitPoint.x + offset.x;
    dragged.position.z = hitPoint.z + offset.z;
  }
});
```

Three details matter here:

- **The offset.** Without it, the crate's centre jumps to the pointer when you grab it by a corner.
- **`setPointerCapture`.** Without it, you lose the crate when the pointer leaves the canvas during a fast drag.
- **`{ capture: true }`.** `OrbitControls` also listens to `pointerdown` on the canvas, and it was added first, so it would normally run first and start an orbit. A capturing listener on the same element runs before the non-capturing ones, so we can switch `orbit.enabled` off before `OrbitControls` sees the event.

<figure>
  <img src="/3d-tutorial/images/part-8/drag-plane.svg" alt="Diagram in two panels, both showing a camera, a pointer ray and a purple crate on a floor. Left, DragControls: the plane, dashed orange, stands perpendicular to the view direction through the crate. The ray meets that plane below the floor line, so the dragged crate sinks into the floor; the note says to clamp y in the drag event. Right, manual horizontal plane: a dashed green plane at the grab height, y equals hit.point.y, set on pointerdown. The ray meets it at a white dot and the crate slides there along the floor, position equals hit plus offset, where offset is the position minus the grab point, so it does not jump." width="900" height="400" loading="lazy">
</figure>

<figure>
  <img src="/3d-tutorial/images/part-8/step-3-drag.webp" alt="Screenshot of step 3: six coloured crates on a dark grid floor. The purple crate has been dragged toward the camera and to the left, and a yellow grid shows the horizontal drag plane at the height where it was grabbed. The status box says mode manual, ray intersects horizontal plane, dragging crate 5, its position, orbit off while dragging." width="960" height="600" loading="lazy">
  <figcaption>Step 3 in manual mode: the yellow grid is the drag plane, at the height where the crate was grabbed. Switch the mode to compare with DragControls. (<a href="/3d-tutorial/demos/part-8/step-3.html" target="_blank" rel="noopener">step-3.html</a>)</figcaption>
</figure>

So far, though, the crates are ghosts: drag one into another and they overlap. To make them push each other, fall and stack, we need physics.

## Step 4: a physics engine, Rapier

You could write gravity yourself in three lines: `velocity.y -= 9.81 * dt; position += velocity * dt`. Collisions are where it stops being three lines. You need to know which of a thousand objects touch, where exactly, how hard they push, and how a stack of boxes stays standing without jittering. That is a physics engine's job. The ones used most with three.js are **Rapier** (written in Rust, compiled to WebAssembly, fast and actively developed), cannon-es (pure JavaScript, small, easy to read) and Ammo.js (a port of Bullet). We use Rapier.

Rapier has a 2D and a 3D version, and each comes in two packages. `@dimforge/rapier3d` loads its `.wasm` file the way bundlers expect. `@dimforge/rapier3d-compat` has the WebAssembly **inlined** as base64, so it works from a CDN with just an import map, which is what we want. It is a bigger download, 4.3 MB raw and about 1.2 MB as the CDN compresses it, and you have to wait for it once:

```html
<script type="importmap">
  {
    "imports": {
      "three": "https://cdn.jsdelivr.net/npm/three@0.186.1/build/three.module.js",
      "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.186.1/examples/jsm/",
      "@dimforge/rapier3d-compat": "https://cdn.jsdelivr.net/npm/@dimforge/rapier3d-compat@0.21.0/dist/rapier.mjs"
    }
  }
</script>
```

```js
import RAPIER from '@dimforge/rapier3d-compat';
await RAPIER.init();          // compiles the WebAssembly; nothing else works before this
```

Rapier knows nothing about three.js. It has its own **world** with its own objects, and it never draws anything. A physics object is two things:

- a **rigid body**: where it is, how it is turned, how fast it moves and spins, its mass. A body is `dynamic` (moved by forces and collisions), `fixed` (never moves: floors, walls), or `kinematic` (moved by you, pushes dynamic bodies, but is not pushed back; more in step 5);
- one or more **colliders** attached to the body: the shape used for collisions, plus its surface: `friction`, `restitution` (bounciness, 0 to 1) and `density`, from which Rapier computes the mass.

```js
const world = new RAPIER.World({ x: 0, y: -9.81, z: 0 });   // gravity, metres per second squared

// the floor: a fixed body with a box collider
const floorBody = world.createRigidBody(RAPIER.RigidBodyDesc.fixed().setTranslation(0, -0.25, 0));
world.createCollider(RAPIER.ColliderDesc.cuboid(8, 0.25, 8), floorBody);   // HALF sizes: 16 × 0.5 × 16

// a falling box
const body = world.createRigidBody(
  RAPIER.RigidBodyDesc.dynamic()
    .setTranslation(0, 6, 0)
    .setRotation({ x: q.x, y: q.y, z: q.z, w: q.w })   // a quaternion; a THREE.Quaternion works too
    .setAngularDamping(0.4),
);
world.createCollider(RAPIER.ColliderDesc.cuboid(0.4, 0.4, 0.4).setRestitution(0.2).setDensity(1), body);
const mesh = new THREE.Mesh(new THREE.BoxGeometry(0.8, 0.8, 0.8), material);
```

Watch the sizes. Rapier's `cuboid(hx, hy, hz)` takes **half** extents, three.js's `BoxGeometry(w, h, d)` full ones. In the same way, `cylinder(halfHeight, radius)` matches `CylinderGeometry(radius, radius, 2 * halfHeight)`, and `ball(r)` matches `SphereGeometry(r)`. Get it wrong and objects float above the floor or sink into each other. Units are up to you, but the defaults assume **metres**: gravity of 9.81 and objects from a few centimetres to a few metres. A box 100 units wide is a 100-metre box, and it falls like one.

Then, every frame, step the world and copy each body's pose to its mesh. Rapier returns plain `{ x, y, z }` and `{ x, y, z, w }` objects, and `Vector3.copy` and `Quaternion.copy` accept them as they are:

```js
renderer.setAnimationLoop(() => {
  world.step();                                   // advance by world.timestep, 1/60 s by default
  for (const { body, mesh } of objects) {
    mesh.position.copy(body.translation());
    mesh.quaternion.copy(body.rotation());
  }
  renderer.render(scene, camera);
});
```

<figure>
  <img src="/3d-tutorial/images/part-8/two-worlds.svg" alt="Diagram: two big cards side by side. Left, Rapier World, simulates and draws nothing: a RigidBody box, dynamic, fixed or kinematic, with position, rotation, velocity, mass and sleeping; and a Collider box, attached to a body, with cuboid hx hy hz in half sizes, ball r, cylinder halfHeight r, friction, restitution and density. Right, three.js Scene, draws and knows nothing about physics: a Mesh box with mesh.position.copy t and mesh.quaternion.copy r; or an InstancedMesh box with matrix.compose, setMatrixAt and instanceMatrix.needsUpdate, one draw call per shape. A yellow arrow from Rapier to three.js is labelled translation and rotation, after every step. A green arrow back is labelled pointer input, setLinvel and applyImpulse. At the bottom, the loop in four boxes: input to forces, world.step, copy poses, renderer.render." width="900" height="430" loading="lazy">
</figure>

**Sleeping.** A body that has not moved for a while falls **asleep**: Rapier stops simulating it until something touches it or you wake it with `body.wakeUp()`, so a settled pile costs almost nothing. In step 4 sleeping bodies are drawn darker. Watch the pile go dark a second or two after it lands. Most of Rapier's setters take a `wakeUp` argument for this reason: `body.setLinvel(v, true)` gives a sleeping body a velocity *and* wakes it, while `false` would leave it asleep.

One more detail from step 4: `setAngularDamping(0.4)`. Rapier has friction, but no **rolling resistance**: a ball on a flat floor rolls forever. A little angular damping, which slows the spin by a fraction every second, lets balls come to rest.

<figure>
  <img src="/3d-tutorial/images/part-8/step-4-rapier.webp" alt="Screenshot of step 4: forty boxes, balls and barrels in six colours lie scattered on a dark floor after falling, some of them darker than the others. The status box says Rapier 0.21.0, world.step once per frame, 40 dynamic bodies plus 1 fixed floor, sleeping 17, step 0.17 ms. A panel has a restitution slider and drop 10 more and reset buttons." width="960" height="600" loading="lazy">
  <figcaption>Step 4: forty bodies after the fall. Almost half of them are already asleep and drawn darker. (<a href="/3d-tutorial/demos/part-8/step-4.html" target="_blank" rel="noopener">step-4.html</a>)</figcaption>
</figure>

## Step 5: a fixed timestep, and interpolation

Step 4 has a bug that you only see on some screens. `world.step()` advances the world by `world.timestep`, which is 1/60 of a second by default, and we call it once per frame. On a 60 Hz display that is right. On a 120 Hz display we step twice as often, and **everything falls twice as fast**. On a laptop that drops to 30 fps, everything moves in slow motion. Physics should not depend on the display.

The obvious fix is to pass the real frame time: `world.timestep = dt`. Do not do that. A physics solver is only stable and repeatable with a **constant** step. With a varying step, the same throw lands in different places, stacks start to jitter, and after a long frame (a tab switch, a garbage collection) objects tunnel through walls.

The standard answer is a **fixed timestep with an accumulator**. Keep a bank of real time. Each frame, add the frame's duration, then take as many fixed steps out of it as fit:

```js
const STEP = 1 / 60;
let accumulator = 0;

function update(frameDt) {
  accumulator += Math.min(frameDt, 0.25);         // a 10-second tab switch should not run 600 steps
  let steps = 0;
  while (accumulator >= STEP && steps < 5) {      // at most 5 steps per frame
    savePreviousPoses();
    world.step();                                 // world.timestep stays 1/60
    accumulator -= STEP;
    steps++;
  }
  if (steps === 5) accumulator = 0;               // we cannot catch up: drop the rest
  const alpha = accumulator / STEP;               // how far we are into the next step, 0..1
  drawInterpolated(alpha);
}
```

The cap matters. If one step costs more time than it simulates, every frame owes more steps than the last, and the app spirals into a freeze, the **"spiral of death"**. With a cap, a slow machine runs the physics in slow motion instead of freezing.

Now the world runs at 60 steps per second on any screen. But look at what a 120 Hz screen gets: one frame with a step, one frame without, so objects move every second frame. On 144 Hz it is uneven, and that **judders**. The fix is **interpolation**. Keep the pose from before the last step as well as the current one, and draw each object between the two, `alpha` of the way:

```js
for (const m of movers) {
  m.mesh.position.lerpVectors(m.prevPos, m.pos, alpha);
  m.mesh.quaternion.slerpQuaternions(m.prevRot, m.rot, alpha);
}
```

That draws the world up to one step (16.7 ms) in the past, which nobody notices, and the motion is smooth at any refresh rate. Quaternions are interpolated with `slerp`, not `lerp`, so the rotation stays a rotation.

<figure>
  <img src="/3d-tutorial/images/part-8/fixed-timestep.svg" alt="Diagram of a time axis. Top row, frames: blue boxes of different widths, whenever the browser draws, including a pink 31 ms hitch. Bottom row, physics: orange boxes, all exactly one sixtieth of a second, 16.7 ms, labelled step. Dashed lines drop from each frame's end to show how many steps it ran: 0, 1, 0, 2 after the hitch, 1, 1. A zoom on one frame shows now between the last step and the next step, with alpha equals accumulator divided by step, about 0.3. Text: accumulator plus equals frame time; while accumulator is at least step, world.step and subtract step; draw lerp of previous and current by alpha. Footer: the simulation runs at the same rate on a 60 Hz laptop, a 120 Hz phone and through a hitch, and the picture is drawn one step behind, smoothly." width="900" height="400" loading="lazy">
</figure>

Step 5 lets you see all of this. A white paddle sweeps forty balls around a round arena. Set the **physics rate** to 10 Hz and switch between the modes. "One step per frame" runs too fast. "Fixed" keeps the right speed but moves in visible jumps, ten per second. "Fixed + interpolation" is smooth, even at 10 Hz. "Show physics poses" draws the real physics positions as yellow wireframes, so you can see the drawn balls trailing them.

<figure>
  <img src="/3d-tutorial/images/part-8/step-5-interpolation.webp" alt="Screenshot of step 5: a round arena with a ring of dark blue wall segments and a long white paddle across the middle, with coloured balls bunched against both sides of the paddle. Every ball has a yellow wireframe copy slightly ahead of it. The status box says fixed plus interpolation, physics 10 Hz, step 100 ms, display 21 fps, 0 steps this frame, 9 per second, alpha 0.44." width="960" height="600" loading="lazy">
  <figcaption>Step 5 at a 10 Hz physics rate: the wireframes are the physics poses after the last step, and the solid balls are drawn 44% of the way there. (<a href="/3d-tutorial/demos/part-8/step-5.html" target="_blank" rel="noopener">step-5.html</a>)</figcaption>
</figure>

**Kinematic bodies.** The paddle is the third kind of body. A kinematic body is moved by you, not by forces, but it still pushes dynamic bodies out of its way, the way a door or a moving platform does. There are two flavours, `kinematicPositionBased()` and `kinematicVelocityBased()`. For a position-based one, you set where it should be at the **end** of the next step, and Rapier works out the velocity it needs to get there, so collisions with it are correct:

```js
const paddle = world.createRigidBody(RAPIER.RigidBodyDesc.kinematicPositionBased());
world.createCollider(RAPIER.ColliderDesc.cuboid(4.7, 0.35, 0.15), paddle);

// before every world.step():
physicsTime += STEP;
q.setFromAxisAngle(Y, physicsTime * 1.2);
paddle.setNextKinematicRotation(q);               // or setNextKinematicTranslation(v)
```

Drive it from **physics time**, the number of steps times `STEP`, not from the clock. Then it moves exactly the same at any frame rate. Calling `setTranslation` on a body teleports it instead, and anything it lands on gets shoved out with no velocity.

## Step 6: grab and throw

Now the two halves meet. Picking a physics object could use three.js's `Raycaster`, as in step 1, but the physics world can answer the same question faster. Rapier keeps all colliders in its broad phase, a spatial index it already maintains to find collisions, and `world.castRay` uses it. We let three.js build the ray from the camera and hand it to Rapier:

```js
const ray = new RAPIER.Ray({ x: 0, y: 0, z: 0 }, { x: 0, y: 0, z: -1 });

function castFromPointer() {
  raycaster.setFromCamera(pointer, camera);
  ray.origin = raycaster.ray.origin;              // a Vector3 is an { x, y, z }
  ray.dir = raycaster.ray.direction;
  // max distance 100; solid: a ray that starts inside a shape hits it at 0; ONLY_DYNAMIC skips the floor
  const hit = world.castRay(ray, 100, true, RAPIER.QueryFilterFlags.ONLY_DYNAMIC);
  if (!hit) return null;
  return {
    object: hit.collider.parent().userData,       // the body we hit, and our own data on it
    point: new THREE.Vector3().copy(ray.pointAt(hit.timeOfImpact)),
  };
}
```

The hit gives you the **collider**, and `collider.parent()` gives you its body. To get from there to your mesh, the demos keep a map, or put it in `body.userData`, a field Rapier leaves for you. Note the name `timeOfImpact`, the distance along the ray: older tutorials call it `toi`, which Rapier has since renamed. `castRayAndGetNormal` also returns the surface normal, and `intersectionsWithRay` calls you back for every hit.

**Holding.** How do you move a body that the physics engine is simulating? Setting its position every frame teleports it: it passes through walls, and when you let go it drops dead, because its velocity is zero. Making it kinematic while you hold it works better, but a kinematic body pushes everything and nothing pushes back, so you can shove it straight through a stack. The nicest option is the simplest one: keep the body **dynamic** and give it, every step, the **velocity** that would carry it to the pointer:

```js
// on pointerdown: a plane facing the camera through the grab point, like DragControls
plane.setFromNormalAndCoplanarPoint(camera.getWorldDirection(tmp).negate(), hit.point);
grabOffset.copy(held.body.translation()).sub(hit.point);
held.body.setAngularDamping(6);                   // no wild spinning while held

// on pointermove: where should it be?
raycaster.ray.intersectPlane(plane, target);

// before every world.step(): a spring made of velocity
v.copy(target).add(grabOffset).sub(held.body.translation()).multiplyScalar(stiffness);
if (v.length() > maxSpeed) v.setLength(maxSpeed);
held.body.setLinvel(v, true);
```

The body still collides on the way, so you can drag a box into the tower and push blocks out. And **throwing comes for free**. When you let go, we simply stop setting the velocity, and the body keeps the one it had, which is the pointer's speed. Swing and release. A real *joint* between the body and an invisible kinematic body at the pointer (`RAPIER.JointData.spherical` or `spring`) gives an even more physical feel, at the cost of tuning it.

**Fast objects.** At 25 m/s a body moves 42 cm per step, more than the thickness of a block. With bad luck it is in front of a thin wall in one step and behind it in the next, and never touches it. That is **tunnelling**. `RigidBodyDesc.setCcdEnabled(true)` turns on **continuous collision detection** for that body: Rapier sweeps its shape along the path between steps. It costs more, so turn it on only for things that move fast: thrown objects and bullets.

<figure>
  <img src="/3d-tutorial/images/part-8/step-6-throw.webp" alt="Screenshot of step 6: a tall tower of coloured planks, stacked in alternating directions like a wooden block game, stands on a dark floor next to a few loose cubes. One light blue cube is held up in the air, with a small yellow dot at the pointer. The status box says world.castRay ONLY_DYNAMIC, hover body 33, holding body 33 at 0.0 metres per second, last throw 0.0." width="960" height="600" loading="lazy">
  <figcaption>Step 6: a cube held up by a velocity spring, ready to be thrown at the tower. (<a href="/3d-tutorial/demos/part-8/step-6.html" target="_blank" rel="noopener">step-6.html</a>)</figcaption>
</figure>

## The final demo: a physics playground

The demo at the top puts it all together:

- **Grab and throw** anything, as in step 6. Hovered objects get lighter and the one you hold turns yellow.
- **Shift+click**, or set "click to" to "shoot balls", to fire a heavy ball from the camera along the pointer ray: `setDensity(6)` and CCD.
- **Spawn 25**, **make it rain** and **build a tower**, in boxes, balls, barrels or a mix.
- **World**: gravity (try a little above zero), restitution for every collider, a time scale for slow motion, interpolation on and off, and "tint sleeping" to see which bodies Rapier is skipping.
- **💥 explode** gives every body an impulse away from the centre with `body.applyImpulse()`. **Reset** builds the starting scene again.

<figure>
  <img src="/3d-tutorial/images/part-8/final-playground.webp" alt="Screenshot of the final demo: a walled arena with a grid floor, a tall tower of coloured planks in the middle and a pile of boxes, balls and barrels in front of it. One ball under the pointer is lighter. The status box says physics playground, Rapier 0.21.0, 76 bodies, 36 awake, physics 0.34 ms per step, picking 0.400 ms with world.castRay, 18 draw calls. The lil-gui panel at the top right has Spawn and World folders, click to, explode and reset." width="960" height="600" loading="lazy">
  <figcaption>The playground: 76 bodies and 18 draw calls. The panel on the right spawns, rains, builds and explodes.</figcaption>
</figure>

<figure>
  <img src="/3d-tutorial/images/part-8/final-cannon.webp" alt="Screenshot of the final demo a moment after three heavy balls were fired at the tower: blocks from its lower half are knocked out to the left, two balls are stuck in the gap, and the top of the tower still stands above them. The status box says 79 bodies, 72 awake." width="960" height="600" loading="lazy">
  <figcaption>Three cannonballs into the tower: the lower blocks fly out, the top still stands. For now.</figcaption>
</figure>

<figure>
  <img src="/3d-tutorial/images/part-8/final-explode.webp" alt="Screenshot of the final demo just after the explode button, with extra shapes rained in: planks from the tower fly up and outward in a cloud, boxes, balls and barrels are scattered across the arena, some in the air. The status box says 113 bodies, 113 awake, 0.37 ms per step, 18 draw calls." width="960" height="600" loading="lazy">
  <figcaption>Explode: 113 bodies awake at once, still 18 draw calls.</figcaption>
</figure>

Under the hood, the playground uses one `InstancedMesh` per shape, four in total, and each body is an **item** that knows its instance and its two poses for interpolation:

```js
const item = {
  kind, body, index: kind.items.length,           // instance number in kind.mesh
  pos, rot, prevPos, prevRot,                     // after and before the last step
  color,
};
body.userData = item;                             // castRay → collider → body → item
kind.items.push(item);
kind.mesh.count = kind.items.length;              // draw only the instances in use
```

Removing a body (it fell off the arena) must not leave a hole in the instance list. So the last item moves into the gap, takes over its instance number, and `mesh.count` goes down by one. That is a "swap remove", with no reallocation and no shifting of thousands of matrices:

```js
function remove(item) {
  const { kind } = item;
  world.removeRigidBody(item.body);               // also removes its colliders
  const last = kind.items.pop();
  if (last !== item) { kind.items[item.index] = last; last.index = item.index; }
  kind.mesh.count = kind.items.length;
}
```

Every frame, after the fixed steps, each item's interpolated pose becomes its instance matrix:

```js
p.lerpVectors(item.prevPos, item.pos, alpha);
r.slerpQuaternions(item.prevRot, item.rot, alpha);
mesh.setMatrixAt(i, matrix.compose(p, r, one));
// after the loop:
mesh.instanceMatrix.needsUpdate = true;
```

<figure>
  <img src="/3d-tutorial/images/part-8/demo.gif" alt="Animation of the playground: a box is grabbed from the pile, lifted and thrown; heavy balls are fired into the base of the tower, which collapses; shapes rain down into the arena; then everything explodes outward in slow motion. Captions name each part." width="480" height="270" loading="lazy">
  <figcaption>Grab and throw, cannonballs, rain, and an explosion in slow motion. Recorded frame by frame on a software GPU.</figcaption>
</figure>

There is a 16-second video version too: <a href="/3d-tutorial/images/part-8/playground.mp4" target="_blank" rel="noopener">playground.mp4</a> (1280 × 720).

## Performance: Part 7, applied to physics

Everything from Part 7 still holds. Physics simply adds a second big job to every frame, and it runs on the same main thread.

**Draw calls stay flat.** The playground has 18 draw calls whether it shows 80 bodies or 3,000. That is four instanced meshes, the floor, the grid and four walls, plus the shadow pass for the instances and the walls. Bodies never get their own `Mesh`. Steps 4 to 6 use a mesh per body to keep the code short, and that is fine for a few dozen objects, but not for a few thousand.

**Instances move, so culling and bounds go stale.** Instanced bodies fly all over the arena, far outside the bounding sphere three.js computed once. As in Part 7, the playground sets `frustumCulled = false` on each instanced mesh. Since picking goes through Rapier, the stale bounding sphere cannot break it.

**Pick through the physics world.** The CPU cost of picking, on my test machine:

| bodies | `Raycaster` against an `InstancedMesh` | `world.castRay` |
|---|---|---|
| 1,000 | 0.35 ms | 0.03 ms |
| 10,000 | 0.76 ms | 0.005 ms |
| 40,000 | 3.0 ms | 0.006 ms |

The Rapier column hardly grows, because its broad phase only looks at colliders near the ray. And pick once per frame, not on every `pointermove`.

**Physics has a budget too.** One step of 10,000 boxes resting on each other, all awake, took about **22 ms** on the same machine. That alone breaks the 16.7 ms frame. Four seconds later, with all of them asleep, the same step took **1.6 ms**. So:

- **Let bodies sleep.** Do not wake everything every frame, for example by calling `setLinvel(v, true)` on bodies that do not need it. Wake them on purpose, as the gravity slider does with `world.forEachRigidBody((b) => b.wakeUp())`.
- **Use simple colliders.** Balls, cuboids, capsules and cylinders are cheap. A `convexHull` of a few dozen points is fine. A `trimesh`, an exact copy of a render mesh, is for **fixed** level geometry only: it is slow for moving bodies, and has no inside, so things get stuck in it.
- **Clean up.** Remove bodies that leave the world. The playground removes anything below y = −20, the physics version of Part 7's `dispose()`.
- **CCD only where needed**, as in step 6.
- **Keep the step at 60 Hz** and the cap at a few steps per frame. A slow machine then runs the physics in slow motion instead of freezing.
- **Measure it.** The playground times `world.step()` with `performance.now()`, next to `renderer.info.render.calls`. That shows you whether a slow frame is physics, JavaScript or the GPU.

When a scene really needs tens of thousands of active bodies, the next step is to run Rapier in a **Web Worker** and send the poses to the main thread in a typed array each step. Three.js then only copies matrices, and physics never blocks rendering.

## When it goes wrong: common pitfalls

**Picking**

- **The ray never hits anything.** You pick before the first `render()`, or right after moving objects, and the matrices are stale. Call `scene.updateMatrixWorld()` and `camera.updateMatrixWorld()` first. Also check that the pointer is converted with the canvas's `getBoundingClientRect()`, and that y is flipped.
- **The hit is off by a little, more toward the edges.** The canvas's CSS size differs from its drawing size, or you used `innerWidth` for a canvas that does not fill the window. Use the rectangle.
- **Clicking through a transparent object, or not.** Rays hit every visible mesh in the list, transparent or not, invisible ones included if you pass them. Leave them out of the list, or use layers.
- **The whole `InstancedMesh` stops being pickable.** Its bounding sphere is from the first frame. Call `computeBoundingSphere()` after moving instances.
- **Hovering is slow with a big model.** Every triangle is tested. Pick against a simple proxy mesh, or use `three-mesh-bvh`, or the physics world.

**Dragging**

- **Grabbing an object also orbits the camera.** `OrbitControls` saw the `pointerdown` first. Disable it in a capturing listener, or in `DragControls`' `dragstart`.
- **The object jumps to the pointer when grabbed.** You forgot the offset between the grab point and the object's position.
- **Dragging stops when the pointer leaves the canvas.** Call `setPointerCapture(event.pointerId)` on `pointerdown`.

**Physics**

- **`RAPIER.World is not a constructor`, or a WebAssembly error.** You used Rapier before `await RAPIER.init()` finished, or imported `@dimforge/rapier3d` (no `-compat`) without a bundler.
- **Objects float above the floor, or sink into it.** Rapier sizes are half sizes: `cuboid(0.5, 0.5, 0.5)` is a 1 × 1 × 1 box.
- **Everything is too fast on one computer and too slow on another.** You step once per frame. Use a fixed step and an accumulator.
- **Motion judders although the frame rate is high.** Fixed steps without interpolation. Lerp and slerp between the last two poses.
- **A changed setting does nothing to a pile.** The bodies are asleep. Wake them (`wakeUp()`, or pass `true` as the `wakeUp` argument).
- **Fast objects pass through walls.** Enable CCD on them, or make the walls thicker.
- **A stack jitters and creeps.** Very different masses resting on each other, colliders that overlap at the start, or a step that varies. Start bodies slightly apart, keep mass ratios moderate, and keep the step fixed.
- **A body moved with `setTranslation` sends others flying.** That is a teleport into them. Move held bodies with velocity, and kinematic bodies with `setNextKinematicTranslation`.
- **Memory grows as you spawn and remove.** Every body you create must eventually go through `world.removeRigidBody()`. When the whole world goes, `world.free()` releases its WebAssembly memory.

## The full code

This is the final demo, `demos/part-8/index.html`, in one file:

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Part 8 · Physics playground</title>
  <style>
    html, body { margin: 0; height: 100%; background: #0d1017; overflow: hidden; }
    canvas { display: block; }
    .panel { position: absolute; left: 12px; top: 12px; max-width: calc(100% - 48px); font: 400 12px/1.45 ui-monospace, Menlo, Consolas, monospace; color: #e7eaf0; background: rgba(18, 21, 29, .85); border: 1px solid #3a4258; border-radius: 8px; padding: 8px 11px; white-space: pre; overflow: hidden; pointer-events: none; }
    .panel b { color: #ffd166; font-weight: 600; }
    .hint { position: absolute; left: 12px; bottom: 12px; max-width: calc(100% - 120px); font: 400 12px/1.45 ui-monospace, Menlo, Consolas, monospace; color: #9aa3b5; pointer-events: none; background: rgba(13, 16, 23, .75); padding: 2px 7px; border-radius: 5px; }
  </style>
  <script type="importmap">
    {
      "imports": {
        "three": "https://cdn.jsdelivr.net/npm/three@0.186.1/build/three.module.js",
        "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.186.1/examples/jsm/",
        "@dimforge/rapier3d-compat": "https://cdn.jsdelivr.net/npm/@dimforge/rapier3d-compat@0.21.0/dist/rapier.mjs"
      }
    }
  </script>
</head>
<body>
  <div id="status" class="panel">Loading Rapier…</div>
  <div class="hint">Grab anything and throw it · drag empty space to orbit · Shift+click (or "click to: shoot") fires a ball</div>
  <script type="module">
    import * as THREE from 'three';
    import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
    import { GUI } from 'three/addons/libs/lil-gui.module.min.js';
    import RAPIER from '@dimforge/rapier3d-compat';

    await RAPIER.init();

    // ---------- renderer, scene, camera ----------
    const status = document.getElementById('status');
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
    renderer.setSize(innerWidth, innerHeight);
    renderer.toneMapping = THREE.ACESFilmicToneMapping;
    renderer.shadowMap.enabled = true;
    document.body.appendChild(renderer.domElement);

    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x0d1017);
    scene.fog = new THREE.Fog(0x0d1017, 35, 70);
    const camera = new THREE.PerspectiveCamera(45, innerWidth / innerHeight, 0.1, 150);
    camera.position.set(-9, 9, 17);
    const controls = new OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;
    controls.target.set(0, 1.8, 0);
    controls.maxPolarAngle = Math.PI * 0.48;      // stay above the floor

    scene.add(new THREE.HemisphereLight(0xc4d6ff, 0x2a2420, 1.4));
    const sun = new THREE.DirectionalLight(0xffffff, 2.6);
    sun.position.set(8, 16, 6);
    sun.castShadow = true;
    sun.shadow.mapSize.set(2048, 2048);
    sun.shadow.camera.left = sun.shadow.camera.bottom = -13;
    sun.shadow.camera.right = sun.shadow.camera.top = 13;
    sun.shadow.camera.far = 50;
    sun.shadow.bias = -0.0004;
    scene.add(sun);

    // ---------- the physics world and the arena ----------
    const world = new RAPIER.World({ x: 0, y: -9.81, z: 0 });
    const SIZE = 11;                              // half the arena width
    const arena = world.createRigidBody(RAPIER.RigidBodyDesc.fixed());
    world.createCollider(RAPIER.ColliderDesc.cuboid(SIZE, 0.25, SIZE).setTranslation(0, -0.25, 0).setFriction(0.8), arena);
    const floor = new THREE.Mesh(new THREE.BoxGeometry(SIZE * 2, 0.5, SIZE * 2), new THREE.MeshStandardMaterial({ color: 0x1b202b, roughness: 1 }));
    floor.position.y = -0.25;
    floor.receiveShadow = true;
    scene.add(floor);
    const grid = new THREE.GridHelper(SIZE * 2, SIZE * 2, 0x2c3344, 0x222837);
    grid.position.y = 0.002;
    scene.add(grid);
    const wallMaterial = new THREE.MeshStandardMaterial({ color: 0x3a4258, roughness: 0.8 });
    for (const [x, z, hx, hz] of [[0, -SIZE, SIZE, 0.2], [0, SIZE, SIZE, 0.2], [-SIZE, 0, 0.2, SIZE], [SIZE, 0, 0.2, SIZE]]) {
      world.createCollider(RAPIER.ColliderDesc.cuboid(hx, 0.5, hz).setTranslation(x, 0.5, z), arena);
      const wall = new THREE.Mesh(new THREE.BoxGeometry(hx * 2, 1, hz * 2), wallMaterial);
      wall.position.set(x, 0.5, z);
      wall.castShadow = wall.receiveShadow = true;
      scene.add(wall);
    }

    // ---------- shapes: one InstancedMesh per shape, so 4 draw calls for any number of bodies ----------
    const MAX = 1500;                             // per shape
    const KINDS = {
      box: { geometry: new THREE.BoxGeometry(0.8, 0.8, 0.8), collider: () => RAPIER.ColliderDesc.cuboid(0.4, 0.4, 0.4) },
      ball: { geometry: new THREE.SphereGeometry(0.42, 24, 12), collider: () => RAPIER.ColliderDesc.ball(0.42) },
      barrel: { geometry: new THREE.CylinderGeometry(0.34, 0.34, 0.9, 20), collider: () => RAPIER.ColliderDesc.cylinder(0.45, 0.34) },
      block: { geometry: new THREE.BoxGeometry(2.1, 0.42, 0.7), collider: () => RAPIER.ColliderDesc.cuboid(1.05, 0.21, 0.35) },
    };
    const PALETTE = [0xff6b6b, 0xffd166, 0x06d6a0, 0x4cc9f0, 0x9b8cff, 0xf4a261].map((c) => new THREE.Color(c));
    const material = new THREE.MeshStandardMaterial({ roughness: 0.45 });
    for (const [name, kind] of Object.entries(KINDS)) {
      kind.name = name;
      kind.items = [];                            // item i is drawn by instance i
      kind.mesh = new THREE.InstancedMesh(kind.geometry, material, MAX);
      kind.mesh.instanceMatrix.setUsage(THREE.DynamicDrawUsage);
      kind.mesh.setColorAt(0, PALETTE[0]);       // creates instanceColor
      kind.mesh.instanceColor.setUsage(THREE.DynamicDrawUsage);
      kind.mesh.count = 0;
      kind.mesh.castShadow = kind.mesh.receiveShadow = true;
      kind.mesh.frustumCulled = false;            // instances move everywhere: see Part 7, InstancedMesh and culling
      scene.add(kind.mesh);
    }
    let bodyCount = 0;

    const params = {
      shape: 'mix', clickTo: 'grab and throw', rain: false,
      gravity: -9.81, bounciness: 0.25, timeScale: 1, interpolate: true, showSleeping: false,
      spawn25() { for (let i = 0; i < 25; i++) spawn(pickKind(), randomDrop()); },
      tower() { buildTower(0, 0); },
      explode, reset,
    };

    function pickKind() {
      return params.shape === 'mix' ? ['box', 'ball', 'barrel', 'box', 'ball'][Math.floor(Math.random() * 5)] : params.shape;
    }
    const randomDrop = () => new THREE.Vector3((Math.random() - 0.5) * SIZE * 1.4, 8 + Math.random() * 6, (Math.random() - 0.5) * SIZE * 1.4);
    const _q = new THREE.Quaternion(), _e = new THREE.Euler();

    // A body is a Rapier rigid body + collider, and an item that remembers its instance and two poses.
    function spawn(name, position, rotation = _q.setFromEuler(_e.set(Math.random() * 6, Math.random() * 6, Math.random() * 6)), velocity = null, density = 1) {
      const kind = KINDS[name];
      if (kind.items.length >= MAX) return null;
      const desc = RAPIER.RigidBodyDesc.dynamic()
        .setTranslation(position.x, position.y, position.z)
        .setRotation({ x: rotation.x, y: rotation.y, z: rotation.z, w: rotation.w })
        .setAngularDamping(0.3);
      if (velocity) desc.setLinvel(velocity.x, velocity.y, velocity.z).setCcdEnabled(true);
      const body = world.createRigidBody(desc);
      world.createCollider(kind.collider().setRestitution(params.bounciness).setFriction(0.7).setDensity(density), body);
      const item = {
        kind, body, index: kind.items.length,
        color: PALETTE[Math.floor(Math.random() * PALETTE.length)],
        pos: new THREE.Vector3().copy(position), rot: new THREE.Quaternion().copy(rotation),
        prevPos: new THREE.Vector3().copy(position), prevRot: new THREE.Quaternion().copy(rotation),
      };
      body.userData = item;                       // so a ray hit on a collider leads back to the item
      kind.items.push(item);
      kind.mesh.count = kind.items.length;
      bodyCount++;
      return item;
    }

    // Remove by swapping the last item into the hole: instances stay packed, no reallocation.
    function remove(item) {
      const { kind } = item;
      if (held === item) release();
      if (hovered === item) hovered = null;
      world.removeRigidBody(item.body);
      const last = kind.items.pop();
      if (last !== item) { kind.items[item.index] = last; last.index = item.index; }
      kind.mesh.count = kind.items.length;
      bodyCount--;
    }

    function buildTower(x, z) {
      for (let layer = 0; layer < 12; layer++) for (let i = 0; i < 3; i++) {
        const a = (i - 1) * 0.72, y = 0.21 + layer * 0.42 + 0.002 * layer;
        const turned = layer % 2 === 1;
        _q.setFromAxisAngle(THREE.Object3D.DEFAULT_UP, turned ? Math.PI / 2 : 0);
        const item = spawn('block', new THREE.Vector3(turned ? x + a : x, y, turned ? z : z + a), _q);
        if (item) item.color = PALETTE[(layer + i) % PALETTE.length];
      }
    }

    function explode() {
      const center = new THREE.Vector3(0, -1, 0), d = new THREE.Vector3();
      for (const kind of Object.values(KINDS)) for (const item of kind.items) {
        d.copy(item.body.translation()).sub(center);
        const strength = 14 / (1 + d.length() * 0.35);
        d.normalize().multiplyScalar(strength * item.body.mass());
        d.y += 4 * item.body.mass();
        item.body.applyImpulse(d, true);
      }
    }

    function reset() {
      for (const kind of Object.values(KINDS)) while (kind.items.length) remove(kind.items[kind.items.length - 1]);
      buildTower(0, 0);
      for (let i = 0; i < 40; i++) spawn(pickKind(), new THREE.Vector3(-6 + (i % 8) * 1.1 + Math.random() * 0.2, 0.6 + Math.floor(i / 8) * 1.1, 4 + (i % 3) * 1.4));
    }

    // ---------- pointer: hover, grab and throw, shoot ----------
    const raycaster = new THREE.Raycaster();
    const pointer = new THREE.Vector2();
    const ray = new RAPIER.Ray({ x: 0, y: 0, z: 0 }, { x: 0, y: 0, z: -1 });
    let hovered = null, held = null, pointerOver = false, pointerDirty = false, pickMs = 0;
    const plane = new THREE.Plane(), target = new THREE.Vector3(), grabOffset = new THREE.Vector3(), tmp = new THREE.Vector3();

    function setPointer(event) {
      const rect = renderer.domElement.getBoundingClientRect();
      pointer.set(((event.clientX - rect.left) / rect.width) * 2 - 1, -((event.clientY - rect.top) / rect.height) * 2 + 1);
      raycaster.setFromCamera(pointer, camera);
    }
    function castPointer() {                      // Rapier's ray cast uses its broad phase: cheap for any count
      const t0 = performance.now();
      ray.origin = raycaster.ray.origin;
      ray.dir = raycaster.ray.direction;
      const hit = world.castRay(ray, 200, true, RAPIER.QueryFilterFlags.ONLY_DYNAMIC);
      pickMs = performance.now() - t0;
      return hit ? { item: hit.collider.parent().userData, point: new THREE.Vector3().copy(ray.pointAt(hit.timeOfImpact)) } : null;
    }

    function shoot() {
      const dir = raycaster.ray.direction;
      const start = tmp.copy(camera.position).addScaledVector(dir, 1.5);
      spawn('ball', start, new THREE.Quaternion(), dir.clone().multiplyScalar(32), 6);   // a heavy cannonball
    }

    renderer.domElement.addEventListener('pointerdown', (event) => {
      setPointer(event);
      if (params.clickTo === 'shoot balls' || event.shiftKey) { shoot(); controls.enabled = false; return; }
      const hit = castPointer();
      if (!hit) return;                           // empty space: OrbitControls takes it
      held = hit.item;
      plane.setFromNormalAndCoplanarPoint(camera.getWorldDirection(tmp).negate(), hit.point);
      grabOffset.copy(held.body.translation()).sub(hit.point);
      target.copy(hit.point);
      held.body.setAngularDamping(6);
      controls.enabled = false;
      renderer.domElement.setPointerCapture(event.pointerId);
    }, { capture: true });                        // runs before OrbitControls' own pointerdown

    renderer.domElement.addEventListener('pointermove', (event) => {
      setPointer(event);
      pointerOver = true;
      if (held) raycaster.ray.intersectPlane(plane, target);
      else pointerDirty = true;                   // hover test once per frame, not per event
    });
    renderer.domElement.addEventListener('pointerleave', () => { pointerOver = false; pointerDirty = true; });

    function release() {
      if (held) held.body.setAngularDamping(0.3);   // keeps its velocity: that is the throw
      held = null;
      controls.enabled = true;
    }
    renderer.domElement.addEventListener('pointerup', release);
    renderer.domElement.addEventListener('pointercancel', release);

    function driveHeld() {
      if (!held) return;
      tmp.copy(target).add(grabOffset).sub(held.body.translation()).multiplyScalar(14);
      if (tmp.length() > 25) tmp.setLength(25);
      held.body.setLinvel(tmp, true);
    }

    // ---------- GUI ----------
    const gui = new GUI({ title: 'Physics playground' });
    const fSpawn = gui.addFolder('Spawn');
    fSpawn.add(params, 'shape', ['mix', 'box', 'ball', 'barrel']);
    fSpawn.add(params, 'spawn25').name('spawn 25');
    fSpawn.add(params, 'rain').name('make it rain');
    fSpawn.add(params, 'tower').name('build a tower');
    gui.add(params, 'clickTo', ['grab and throw', 'shoot balls']).name('click to');
    const fWorld = gui.addFolder('World');
    fWorld.add(params, 'gravity', -20, 5, 0.1).onChange((g) => {
      world.gravity = { x: 0, y: g, z: 0 };
      world.forEachRigidBody((b) => b.wakeUp());  // sleeping bodies would not notice
    });
    fWorld.add(params, 'bounciness', 0, 1, 0.05).name('restitution').onChange((r) => world.forEachCollider((c) => c.setRestitution(r)));
    fWorld.add(params, 'timeScale', 0.1, 1, 0.05).name('time scale');
    fWorld.add(params, 'interpolate').name('interpolation');
    fWorld.add(params, 'showSleeping').name('tint sleeping');
    if (innerWidth < 700) { fWorld.close(); fSpawn.close(); }
    gui.add(params, 'explode').name('💥 explode');
    gui.add(params, 'reset');

    // ---------- the loop: fixed steps, interpolated drawing ----------
    const STEP = 1 / 60;
    let accumulator = 0, steps = 0, stepMs = 0, rainTimer = 0;
    const matrix = new THREE.Matrix4(), one = new THREE.Vector3(1, 1, 1), p = new THREE.Vector3(), r = new THREE.Quaternion();
    const HOVER = new THREE.Color(0xffffff), HELD = new THREE.Color(0xffd166), color = new THREE.Color();

    function physicsStep() {
      for (const kind of Object.values(KINDS)) for (const item of kind.items) { item.prevPos.copy(item.pos); item.prevRot.copy(item.rot); }
      driveHeld();
      const t0 = performance.now();
      world.step();
      stepMs = stepMs * 0.95 + (performance.now() - t0) * 0.05;
      for (const kind of Object.values(KINDS)) {
        for (let i = kind.items.length - 1; i >= 0; i--) {
          const item = kind.items[i];
          item.pos.copy(item.body.translation());
          item.rot.copy(item.body.rotation());
          if (item.pos.y < -20) remove(item);     // fell out of the arena
        }
      }
    }

    function frame(dt) {
      accumulator += Math.min(dt, 0.1) * params.timeScale;
      steps = 0;
      while (accumulator >= STEP && steps < 4) { physicsStep(); accumulator -= STEP; steps++; }
      if (steps === 4) accumulator = 0;
      const alpha = params.interpolate ? accumulator / STEP : 1;

      if (params.rain && (rainTimer += dt) > 0.06) { rainTimer = 0; spawn(pickKind(), randomDrop()); }
      if (pointerDirty && !held) { hovered = pointerOver ? castPointer()?.item || null : null; pointerDirty = false; }
      renderer.domElement.style.cursor = held ? 'grabbing' : hovered ? 'grab' : 'auto';

      let awake = 0;
      for (const kind of Object.values(KINDS)) {
        const { mesh, items } = kind;
        for (let i = 0; i < items.length; i++) {
          const item = items[i];
          p.lerpVectors(item.prevPos, item.pos, alpha);
          r.slerpQuaternions(item.prevRot, item.rot, alpha);
          mesh.setMatrixAt(i, matrix.compose(p, r, one));
          const sleeping = item.body.isSleeping();
          if (!sleeping) awake++;
          if (item === held) color.copy(HELD);
          else if (item === hovered) color.copy(item.color).lerp(HOVER, 0.55);
          else if (params.showSleeping && sleeping) color.copy(item.color).multiplyScalar(0.3);
          else color.copy(item.color);
          mesh.setColorAt(i, color);
        }
        mesh.instanceMatrix.needsUpdate = true;
        mesh.instanceColor.needsUpdate = true;
      }

      controls.update();
      renderer.render(scene, camera);
      status.innerHTML =
        `<b>Physics playground</b>  Rapier ${RAPIER.version()}\n` +
        `bodies     ${bodyCount}  (${awake} awake)\n` +
        `physics    ${stepMs.toFixed(2)} ms per step, ${steps} step${steps === 1 ? '' : 's'} this frame\n` +
        `picking    ${pickMs.toFixed(3)} ms (world.castRay)\n` +
        `draw calls ${renderer.info.render.calls}`;
    }

    addEventListener('resize', () => {
      camera.aspect = innerWidth / innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(innerWidth, innerHeight);
    });

    reset();
    const timer = new THREE.Timer();
    timer.connect(document);
    renderer.setAnimationLoop((time) => {
      timer.update(time);
      frame(timer.getDelta());
    });
  </script>
</body>
</html>
```

The step-by-step versions are in the repo too: [step-1.html](/3d-tutorial/demos/part-8/step-1.html) (Raycaster, hover, click and layers), [step-2.html](/3d-tutorial/demos/part-8/step-2.html) (instanceId), [step-3.html](/3d-tutorial/demos/part-8/step-3.html) (DragControls and a manual drag), [step-4.html](/3d-tutorial/demos/part-8/step-4.html) (a Rapier world), [step-5.html](/3d-tutorial/demos/part-8/step-5.html) (fixed timestep and interpolation) and [step-6.html](/3d-tutorial/demos/part-8/step-6.html) (grab and throw).

## A few things to try

- In step 1, double-click to select instead of single-click, and add a `dblclick` listener that flies the camera to the hit object: animate `controls.target` toward `hit.object.position`.
- In step 2, switch to 40,000 cubes, then pick against a plain `BoxGeometry` proxy the size of the whole field first, and only raycast the instances when the proxy is hit.
- In step 3, snap the dragged crate to the grid: `Math.round(x)` on release.
- In step 4, give every collider `.setActiveEvents(RAPIER.ActiveEvents.COLLISION_EVENTS)`, create `const events = new RAPIER.EventQueue(true)`, call `world.step(events)`, and play a sound in `events.drainCollisionEvents((h1, h2, started) => …)` when two bodies start touching.
- In step 5, set the physics rate to 120 Hz and the time scale to 0.1. How many steps does a frame run now?
- In step 6, replace the velocity spring with a `RAPIER.JointData.spring` between the held body and a kinematic body that follows the pointer, and compare the feel.
- In the playground, set gravity to +1 and watch the pile float up to... nothing. Then build a ceiling.
- Make it rain until the "physics" line passes 10 ms, and watch the "awake" count fall as the pile settles.

## The series, wrapped up

That is the end of "Three.js from Scratch". Eight parts ago we had a black canvas. Here is the whole road:

1. [Your First Scene](/3d-tutorial/part-1-first-scene/): scene, camera, renderer, lights, the animation loop and `OrbitControls`. The skeleton of every demo since.
2. [Geometry, Materials and Textures](/3d-tutorial/part-2-geometry-materials-textures/): what is inside a `BufferGeometry`, how physically based materials turn light into colour, UVs, colour spaces and texture maps.
3. [Models, Light and Shadows](/3d-tutorial/part-3-models-shadows-environment/): loading glTF models, animation, HDR environment light, tone mapping and shadow maps.
4. [Your First Shaders](/3d-tutorial/part-4-shaders/): `ShaderMaterial`, GLSL, uniforms and varyings, displacement, noise and a fresnel rim.
5. [WebGPU and TSL](/3d-tutorial/part-5-webgpu-tsl/): `WebGPURenderer`, node materials, the TSL shading language and compute shaders with 40,000 particles.
6. [Post-Processing and Bloom](/3d-tutorial/part-6-post-processing/): render targets, `EffectComposer`, bloom, anti-aliasing, and the same chain as TSL nodes.
7. [Faster Frames](/3d-tutorial/part-7-performance/): measuring a frame, draw calls, `InstancedMesh` and `BatchedMesh`, LOD, budgets, `dispose()` and render on demand.
8. **Grab, Throw, Collide** (this part): picking, instances, dragging, Rapier physics, a fixed timestep and throwing things.

If you followed along, you now know what every line of a typical three.js app does, why it is there, and what to look at when it is slow or wrong. That was the point: from "it renders" to "I know why it renders like that".

**What to learn next.** A few directions, depending on what you want to build:

- **The official examples and docs.** [threejs.org/examples](https://threejs.org/examples/) has hundreds of small, readable demos, and with this series behind you, you can read their source. Pick one a week and take it apart.
- **React.** If your app is in React, [React Three Fiber](https://r3f.docs.pmnd.rs/) puts the scene graph in JSX, and `@react-three/rapier` wraps everything from steps 4 to 6 in components.
- **Assets.** Real projects live or die by their models. Learn Blender's glTF export and [glTF-Transform](https://gltf-transform.dev/) to compress meshes and textures (Draco, meshopt, KTX2, all from Parts 3 and 7).
- **Shaders, deeper.** [The Book of Shaders](https://thebookofshaders.com/) for fragment-shader art, and TSL from Part 5 for anything that should run on WebGPU and WebGL.
- **Fast picking and collisions.** [three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh) for raycasting and spatial queries against big meshes.
- **XR.** `renderer.xr` and the WebXR examples: everything here works in a headset, and the controllers are just more rays.
- **Physics, deeper.** The [Rapier docs](https://rapier.rs/docs/) cover joints, character controllers, vehicles and collision groups.

**Thank you.** Thank you for reading, for trying the demos, and for every question and comment along the way. One reader's question on X shaped the WebGPU part. The code is MIT-licensed and on [GitHub](https://github.com/iodiot/3d-tutorial), so take the demos and build something with them. If you do, I would love to see it.

Build something you can throw. See you around.
