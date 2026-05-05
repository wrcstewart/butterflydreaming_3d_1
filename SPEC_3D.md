# ButterflyDreaming 3D Visual Module — Specification v0.1

## Overview

This document is the source of truth for the 3D visual media module for the
ButterflyDreaming platform. It describes two HTML files — a harness (index.html)
and a 3D visual module (visual_3d_module.html) — that together demonstrate the
BD media module protocol for three-dimensional L-system rendering.

Claude Code should read this document in full before writing any code and refer
back to it throughout. This spec is a companion to VISUAL_MODULE_SPEC.md and
MUSIC_MODULE_SPEC.md. The BD protocol (postMessage, %%bd_ directives, parseBD
parser) is identical across all modules.

---

## Context

ButterflyDreaming is a dyadic encounter platform documented at butterflydreaming.info.
This module extends the 2D kolam L-system renderer (butterflydreaming_visual_1)
into three dimensions using Three.js. The same L-system grammar drives a 3D
turtle that moves through space, producing volumetric branching structures,
3D mandalas, and spatial sacred geometry.

The same grammar may drive both the 2D and 3D modules simultaneously — the
2D module rendering the flat projection while the 3D module renders the
volumetric version, one as a shadow of the other.

---

## Project Structure

```
butterflydreaming_3d_1/
  SPEC_3D.md                  ← this file
  VISUAL_MODULE_SPEC.md       ← copy from butterflydreaming_visual_1 for reference
  MUSIC_MODULE_SPEC.md        ← copy from butterflydreaming_music_1 for reference
  visual_index_reference.html ← copy of 2D index.html for reference
  visual_module_reference.html← copy of 2D visual_module.html for reference
  index.html                  ← harness (to be created)
  visual_3d_module.html       ← the 3D visual media module (to be created)
```

No sample files required — all rendering is done in JavaScript via Three.js.

---

## Libraries

Both HTML files load all libraries from CDN — no npm, no build step.

| Library        | Purpose                              | CDN |
|----------------|--------------------------------------|-----|
| Three.js       | 3D rendering engine                  | https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js |
| OrbitControls  | Camera drag/zoom/rotate              | https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js |
| lindenmayer    | L-System rewriting engine            | https://cdn.jsdelivr.net/npm/lindenmayer/dist/lindenmayer.browser.js |

Note: Three.js r128 is used as it is reliably available on cdnjs. Do not use
THREE.CapsuleGeometry as it was introduced after r128. Use CylinderGeometry,
SphereGeometry or TubeGeometry instead.

---

## The BD Directive Syntax

Identical to all other BD modules. For reference:

- Single-line directive: terminated by newline
- Multi-line directive: opened by [ on same line, closed by %%bd_] on its own line
- %%bd_module appears once at the top
- Modules interpret directives they understand and silently ignore the rest

---

## The %%bd_ Directives for This Module

### Required
```
%%bd_module visual_3d_module.html
```

### Rendering Directives

| Directive              | Type    | Default    | Description |
|------------------------|---------|------------|-------------|
| %%bd_depth             | integer | 4          | L-system rewriting iterations (1-6) |
| %%bd_step              | number  | 3          | Turtle step length in 3D units |
| %%bd_angle             | number  | 25         | Turtle turn angle in degrees |
| %%bd_angle_minutes     | integer | 0          | Fine angle adjustment 0-59 arc minutes |
| %%bd_background        | color   | #0a0a0f    | Scene background colour (hex) |
| %%bd_tube_radius       | number  | 0.08       | Radius of tube geometry for path |
| %%bd_tube_segments     | integer | 4          | Radial segments of tube (3=triangular, 4=square, 8=round) |
| %%bd_symmetry_3d       | integer | 1          | N-fold rotational symmetry around Y axis (1=none) |
| %%bd_saturation        | integer | 100        | HSL saturation 0-100 |
| %%bd_lightness         | integer | 65         | HSL lightness 0-100 |
| %%bd_colour_speed      | number  | 4          | Colour cycle speed (same formula as 2D module) |

### The Score Directive

Identical to the 2D module. The score block contains axiom and production rules:

```
%%bd_score [
axiom: X
X: F+[[X]-X]-F[-FX]+X
F: FF
%%bd_]
```

### Extended 3D Turtle Alphabet

The 3D turtle extends the 2D alphabet with pitch and roll symbols:

| Symbol | Meaning |
|--------|---------|
| F      | Move forward drawing a tube segment |
| f      | Move forward without drawing |
| +      | Turn left (yaw) by %%bd_angle degrees |
| -      | Turn right (yaw) by %%bd_angle degrees |
| ^      | Pitch up by %%bd_angle degrees |
| &      | Pitch down by %%bd_angle degrees |
| \      | Roll left by %%bd_angle degrees |
| /      | Roll right by %%bd_angle degrees |
| [      | Push current position, direction and orientation to stack |
| ]      | Pop position, direction and orientation from stack |
| \|     | Turn 180 degrees (yaw) |

All other symbols are silently ignored — they are treated as rewriting
placeholders only.

---

## Default L-System Score

The default score is a 3D branching plant — Prusinkiewicz's classic
fractal plant which immediately demonstrates the Z-axis capability:

```
%%bd_module visual_3d_module.html
%%bd_depth 4
%%bd_step 3
%%bd_angle 25
%%bd_angle_minutes 0
%%bd_background #0a0a0f
%%bd_tube_radius 0.08
%%bd_tube_segments 4
%%bd_symmetry_3d 1
%%bd_saturation 100
%%bd_lightness 65
%%bd_colour_speed 4
%%bd_score [
axiom: X
X: F+[[X]-X]-F[-FX]+X
F: FF
%%bd_]
```

This grammar produces a recognisable fractal plant with genuine branching
in 3D space. The turtle starts at the bottom centre of the scene pointing
upward (Y axis) so the plant grows naturally upward.

---

## The postMessage Protocol

Identical to all other BD modules.

### Harness → Module
```javascript
{ type: "BD_INIT", payload: { text: "...full node text..." } }
{ type: "BD_STOP" }
```

### Module → Harness
```javascript
{ type: "BD_READY" }
{ type: "BD_UPDATE", payload: { text: "...updated node text..." } }
{ type: "BD_ERROR", payload: { message: "description" } }
```

During development use origin "*". Note in code that production should
use "https://butterflydreaming.info".

---

## File 1: index.html

### Purpose
Simulates the main ButterflyDreaming platform for development and testing.

### Explanatory Header
Add an explanatory section at the top, in calm understated style, smaller
than main UI elements, off-white at reduced opacity (0.6), separated from
controls by a thin horizontal rule. Text:

---

BUTTERFLY DREAMING - SIMPLE EXAMPLE OF TEXT TO MEDIA (3D L-SYSTEM)

This page demonstrates how a text node from the ButterflyDreaming graph can
drive a three-dimensional visual media module. The L-system rules and %%bd_
directives shown below would be found in a graph node, discovered and edited
collaboratively by two anonymous users during a dyadic encounter.

The same L-system grammar that drives this 3D module can simultaneously drive
the 2D kolam module — the flat projection and the volumetric form as two
expressions of the same symbolic content.

L-systems were originally developed by biologist Aristid Lindenmayer to model
plant growth. In three dimensions they produce branching structures, spatial
mandalas, and forms that echo the self-similar geometry found throughout nature.

---

### Layout
Two-column layout:

**Left column — Controls:**
- Label: EXTENDED L-SYSTEM NOTATION
- Textarea (id: ls-input) pre-populated with the default score
- Button: "Send to Player"
- Status area showing last message received from module

**Right column — Player:**
- iframe (id: visual-3d-module) pointing to visual_3d_module.html
- Square iframe filling available width — same pattern as 2D module

### Behaviour
1. On page load textarea pre-populated with default score
2. Wait for BD_READY from module then send BD_INIT automatically
3. When "Send to Player" clicked: read textarea, post BD_INIT to iframe
4. Listen for postMessage events:
   - BD_READY → send initial BD_INIT, status: "Module ready"
   - BD_UPDATE → update textarea with payload.text, status: "Received update"
   - BD_ERROR → status: "Error: [message]"

---

## File 2: visual_3d_module.html

### Purpose
The 3D visual media module. Receives L-system notation via postMessage,
renders a three-dimensional structure using Three.js with orbit controls
allowing the user to rotate, zoom and pan the scene.

### Layout
- Three.js canvas filling the full module area
- Overlay controls panel — semi-transparent, positioned at bottom of canvas
- "Send Back" button
- Status line

### Three.js Scene Setup

```javascript
const scene = new THREE.Scene()
const camera = new THREE.PerspectiveCamera(60, width/height, 0.1, 10000)
const renderer = new THREE.WebGLRenderer({ antialias: true })
const controls = new THREE.OrbitControls(camera, renderer.domElement)

// Lighting
const ambientLight = new THREE.AmbientLight(0xffffff, 0.4)
const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8)
directionalLight.position.set(1, 2, 1)
scene.add(ambientLight, directionalLight)

// Camera initial position — looking at origin from slightly above and in front
camera.position.set(0, 30, 80)
controls.target.set(0, 20, 0)
```

### Initialisation Sequence
1. Set up Three.js scene, camera, renderer, orbit controls
2. Start animation loop
3. Post BD_READY to parent
4. Listen for postMessage events

### BD_INIT Handling
1. Parse node text using parseBD()
2. Parse score block using parseScore()
3. Apply directives to rendering parameters
4. Clear existing geometry from scene
5. Run L-system rewriting using lindenmayer
6. Run 3D turtle interpreter to produce array of path segments
7. Convert path segments to Three.js TubeGeometry objects
8. Apply colour to each tube segment based on angle-tracked hue
9. Apply %%bd_symmetry_3d rotational copies around Y axis if > 1
10. Add all geometry to scene
11. Reset camera to default position
12. Update status

### BD_STOP Handling
Clear all geometry from scene, update status to "Stopped".

---

## The parseBD() and parseScore() Functions

Identical to the 2D module. Copy exactly from visual_module_reference.html.

---

## The 3D Turtle Interpreter

### Turtle State
The 3D turtle uses a coordinate frame with three orthogonal vectors:

```javascript
let state = {
  position: new THREE.Vector3(0, 0, 0),
  heading:  new THREE.Vector3(0, 1, 0),  // points up (Y) initially
  left:     new THREE.Vector3(-1, 0, 0), // points left (X)
  up:       new THREE.Vector3(0, 0, 1),  // points forward (Z)
  stack:    [],
  angle:    0   // cumulative angle for colour tracking
}
```

The turtle starts pointing upward so plants grow naturally from the bottom.

### Rotation Operations
Use THREE.Matrix4 for rotations to avoid gimbal lock:

```javascript
// Turn left/right (yaw around 'up' vector)
function turnLeft(state, angleDeg) {
  const m = new THREE.Matrix4().makeRotationAxis(state.up, angleRad)
  state.heading.applyMatrix4(m)
  state.left.applyMatrix4(m)
}

// Pitch up/down (rotate around 'left' vector)
function pitchUp(state, angleDeg) {
  const m = new THREE.Matrix4().makeRotationAxis(state.left, angleRad)
  state.heading.applyMatrix4(m)
  state.up.applyMatrix4(m)
}

// Roll (rotate around 'heading' vector)
function rollLeft(state, angleDeg) {
  const m = new THREE.Matrix4().makeRotationAxis(state.heading, angleRad)
  state.left.applyMatrix4(m)
  state.up.applyMatrix4(m)
}
```

### Path Collection
Rather than drawing directly, collect path segments as arrays of points:

```javascript
const segments = []  // array of { points: [Vector3...], colour: hsl string }
let currentPoints = [state.position.clone()]
let currentColour = getHueColour(state.angle, saturation, lightness, colourSpeed)
```

On each F move:
1. Calculate new position
2. If colour has changed since last point, close current segment and start new one
3. Add new position to current segment points

On `[` push: close current segment, push state copy to stack
On `]` pop: close current segment, pop state from stack, start new segment

### Tube Geometry Construction
Convert each collected segment into a TubeGeometry:

```javascript
segments.forEach(seg => {
  if (seg.points.length < 2) return
  const curve = new THREE.CatmullRomCurve3(seg.points)
  const geometry = new THREE.TubeGeometry(
    curve,
    seg.points.length * 2,  // tubular segments
    tubeRadius,
    tubeSegments,
    false
  )
  const material = new THREE.MeshLambertMaterial({ color: seg.colour })
  scene.add(new THREE.Mesh(geometry, material))
})
```

CatmullRomCurve3 produces smooth curves through the points — equivalent
to the bezier curves used in the 2D module for the kolam aesthetic.

---

## Colour System

Identical formula to the 2D module:

```javascript
function getHueColour(cumulativeAngle, S, L, speed) {
  const hue = ((cumulativeAngle % (360 * speed)) + (360 * speed)) % (360 * speed) / speed
  return `hsl(${hue}, ${S}%, ${L}%)`
}
```

Colour changes are tracked by cumulative angle exactly as in the 2D module.
A new tube segment is started whenever the colour changes significantly
(suggest threshold of 5° of hue change to avoid creating too many segments).

---

## The 3D Symmetry Wrapper

%%bd_symmetry_3d controls N-fold rotational symmetry around the Y axis.
When > 1, duplicate the entire geometry N times by rotating around Y:

```javascript
if (symmetry3d > 1) {
  const sectorAngle = (2 * Math.PI) / symmetry3d
  const originalObjects = [...scene.children.filter(c => c.isMesh)]
  for (let i = 1; i < symmetry3d; i++) {
    originalObjects.forEach(obj => {
      const clone = obj.clone()
      clone.rotateY(sectorAngle * i)
      scene.add(clone)
    })
  }
}
```

Default is 1 (no symmetry) for the plant grammar. Set to higher values
for mandala-type grammars.

---

## Sliders and Controls

Following the same pattern as the 2D module — all controls in a panel
below or overlaid on the 3D canvas. All sliders set from incoming %%bd_
directives on BD_INIT, trigger immediate re-render on change, and are
included in BD_UPDATE when Send Back is pressed.

### Controls

**Depth** — dropdown 1 to 6, default 4
**Angle** — slider 5 to 90 degrees, default 25
**Angle Fine** — slider 0 to 59 arc minutes, default 0
**Step** — slider 0.5 to 10, default 3
**Tube Radius** — slider 0.02 to 0.5, default 0.08
**Tube Segments** — dropdown: 3 (triangular), 4 (square), 8 (round), default 4
**3D Symmetry** — dropdown: 1, 2, 3, 4, 6, 8, default 1
**Saturation** — slider 0 to 100, default 100
**Lightness** — slider 0 to 100, default 65
**Colour Speed** — logarithmic slider -2 to 4 (2^x), default position 2 (=4x)

All labels in capitals. Display current numeric value adjacent to each slider.

### Camera Reset Button
Add a "Reset Camera" button that returns the camera to its default position.
Useful after zooming or rotating to an awkward angle.

---

## Performance Considerations

3D rendering is significantly more expensive than 2D canvas. The following
guidelines apply:

- Cap depth at 6 — depth 5 with the default plant grammar produces
  several thousand tube segments which renders smoothly. Depth 6 may
  be slow on some devices.
- Use MeshLambertMaterial rather than MeshPhongMaterial or
  MeshStandardMaterial — it is significantly faster and still responds
  to lighting.
- Dispose of geometry and materials when clearing the scene to prevent
  memory leaks:

```javascript
scene.children.filter(c => c.isMesh).forEach(mesh => {
  mesh.geometry.dispose()
  mesh.material.dispose()
  scene.remove(mesh)
})
```

- The animation loop should only re-render when controls have changed
  (use controls.addEventListener('change', render)) rather than
  running continuously at 60fps when nothing is moving.

---

## Visual Design

Consistent with all BD modules:

- Background: %%bd_background (default #0a0a0f — near black)
- Controls panel: dark semi-transparent overlay (#0a0a0f at 0.85 opacity)
- Status text: off-white (#e8e8e0) at 0.7 opacity
- Send Back and Reset Camera buttons: dark background, teal border (#4a9b8e)
- Font: Georgia or system-ui serif
- The Three.js canvas is the visual focus — keep UI minimal

A brief comment at the top of each file:
"ButterflyDreaming 3D Visual Module — [filename] — BD Protocol v0.1"

---

## Error Handling

- If %%bd_score missing: post BD_ERROR "No score found in node text"
- If axiom missing: post BD_ERROR "No axiom found in score"
- If L-system produces empty string: post BD_ERROR "L-system produced no output"
- If WebGL not supported: post BD_ERROR "WebGL not supported in this browser"
- If TubeGeometry fails (degenerate curve): catch and skip that segment silently
- Wrap all postMessage handlers in try/catch

---

## Testing Checklist

- [ ] BD_READY posted after Three.js scene initialises
- [ ] BD_INIT received → 3D plant renders in scene
- [ ] Orbit controls work — drag rotates, scroll zooms, right-drag pans
- [ ] Reset Camera returns to default view
- [ ] All sliders update rendering in real time
- [ ] Colour speed slider produces visible colour gradient change
- [ ] %%bd_symmetry_3d 4 produces 4-fold symmetric mandala
- [ ] Send Back posts BD_UPDATE with all current directive values
- [ ] Harness textarea updates on receiving BD_UPDATE
- [ ] BD_STOP clears scene
- [ ] No memory leaks — geometry disposed on scene clear
- [ ] Renders in Chrome, Firefox and Safari

---

## What This Exemplar Demonstrates

1. The BD protocol is dimension-agnostic — 2D and 3D modules use identical postMessage API
2. The same L-system grammar drives both 2D and 3D renderers
3. Three.js integration via CDN with no build step
4. Tube geometry as a 3D equivalent of bezier curves
5. Proper geometry disposal to prevent memory leaks
6. Orbit controls for user navigation of 3D space
7. The %%bd_ directive system scaling naturally to new rendering domains

---

## Notes for Claude Code

- Do not use any framework — vanilla HTML, CSS and JavaScript only
- Do not use npm or any build tool — CDN only
- Three.js r128 is specified — do not use features introduced after r128
- Do not use THREE.CapsuleGeometry — not available in r128
- OrbitControls in r128 is loaded separately as an example file — it attaches
  to THREE.OrbitControls not as an ES module import
- Use MeshLambertMaterial for performance — not MeshStandardMaterial
- The animation loop must dispose geometry on scene clear to prevent memory leaks
- The turtle starts pointing up (Y axis) so plants grow naturally upward
- Use THREE.Matrix4 for rotations to avoid gimbal lock — not Euler angles
- CatmullRomCurve3 for smooth tube paths — collect points per segment first
- The colour threshold for starting a new tube segment should be 5° of hue
  to balance colour resolution against geometry count
- Copy parseBD() and parseScore() exactly from visual_module_reference.html
- Add clear comments explaining the coordinate frame, rotation operations,
  and segment collection approach

---

*ButterflyDreaming — a reflective ecosystem — 3D Visual Module Spec v0.1*

**3D PLAYER — AMENDMENT 1**

**1.1 — index.html — responsive layout and container height fix**

Make the following three CSS changes to index.html:

First, add a media query immediately after the existing `.layout` rule so the two-column layout stacks to a single column on narrow viewports:

```css
@media (max-width: 700px) {
  .layout {
    grid-template-columns: 1fr;
  }
}
```

Second, find the `#module-container` CSS rule and replace it entirely with:

```css
#module-container {
  border: 1px solid #2a2a3a;
  width: 100%;
  min-height: 700px;
  height: auto;
}
```

Third, find the `#module-container iframe` CSS rule and replace it entirely with:

```css
#module-container iframe {
  border: none;
  display: block;
  width: 100%;
  height: 100%;
  min-height: 700px;
}
```

These changes remove the rigid `aspect-ratio: 1 / 1` constraint that was clipping the slider panel and add responsive stacking for narrow viewports. No other changes to index.html.
