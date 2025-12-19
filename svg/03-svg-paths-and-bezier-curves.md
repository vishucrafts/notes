# SVG Paths and Bezier Curves

## Mental Model: Drawing with Instructions

Think of SVG paths like giving instructions to a pen plotter:
- **M**: Move the pen to a position (without drawing)
- **L**: Draw a straight line to a position
- **C**: Draw a smooth curve using control points
- **A**: Draw an arc (part of an ellipse)
- **Z**: Close the path (connect back to start)

The `d` attribute is your instruction manual: `d="M 10 10 L 100 100"`

## Path Syntax

### Basic Structure
```xml
<path d="[commands]" fill="..." stroke="..." />
```

### Command Types
- **Uppercase**: Absolute coordinates
- **Lowercase**: Relative coordinates (relative to current position)

```xml
<!-- Absolute: Always from origin -->
<path d="M 10 10 L 100 100" />

<!-- Relative: From current position -->
<path d="M 10 10 l 90 90" />
<!-- Both produce the same result! -->
```

## Path Commands Reference

### Move Command: M/m

**Syntax:** `M x y` or `m dx dy`

Moves the pen without drawing.

```xml
<!-- Jump to 50,50 and draw from there -->
<path d="M 50 50 L 100 100" stroke="black" />

<!-- Multiple moves create subpaths -->
<path d="M 10 10 L 50 10 M 10 30 L 50 30" stroke="blue" />
```

**Mental Model:** Lifting your pen and placing it at a new position.

### Line Commands: L/l, H/h, V/v

**Line to:** `L x y` or `l dx dy`
```xml
<path d="M 10 10 L 100 50 L 50 100" fill="none" stroke="red" />
```

**Horizontal line:** `H x` or `h dx`
```xml
<path d="M 10 50 H 100" stroke="blue" />
<!-- Same as: M 10 50 L 100 50 -->
```

**Vertical line:** `V y` or `v dy`
```xml
<path d="M 50 10 V 100" stroke="green" />
<!-- Same as: M 50 10 L 50 100 -->
```

**Combined example:**
```xml
<!-- Draw a square with H and V -->
<path d="M 10 10 H 60 V 60 H 10 Z" fill="yellow" stroke="black" />
```

### Close Path: Z/z

Draws a straight line back to the first point of the current subpath.

```xml
<!-- Without Z - not closed -->
<path d="M 10 10 L 50 10 L 30 40" fill="red" />

<!-- With Z - closed -->
<path d="M 100 10 L 140 10 L 120 40 Z" fill="blue" />
```

**Note:** `Z` and `z` are identical (no coordinates needed).

## Bezier Curves - The Heart of SVG

### Mental Model: Magnetic Control Points

Imagine the curve is a piece of wire that's being pulled toward invisible magnets (control points). The wire tries to go toward these magnets but stays anchored at the endpoints.

### Quadratic Bezier: Q/q

**Syntax:** `Q cx cy x y` or `q dcx dcy dx dy`

One control point influences the curve.

```xml
<path d="M 10 80 Q 52.5 10, 95 80"
      fill="none" stroke="blue" stroke-width="2" />

<!-- Visualize the control point -->
<circle cx="52.5" cy="10" r="3" fill="red" />
<line x1="10" y1="80" x2="52.5" y2="10" stroke="red" opacity="0.3" />
<line x1="95" y1="80" x2="52.5" y2="10" stroke="red" opacity="0.3" />
```

**The Math:**
```
B(t) = (1-t)²·P₀ + 2(1-t)t·P₁ + t²·P₂

Where:
- P₀ = start point
- P₁ = control point
- P₂ = end point
- t = 0 to 1 (parameter along curve)
```

**Mental Model:** The curve pulls toward the control point but doesn't reach it (unless control point is on the line between endpoints).

### Smooth Quadratic: T/t

**Syntax:** `T x y` or `t dx dy`

Continues a quadratic curve with mirrored control point.

```xml
<path d="M 10 80 Q 52.5 10, 95 80 T 180 80"
      fill="none" stroke="purple" stroke-width="2" />
<!-- The second curve's control point is auto-calculated -->
```

**Rule:** Control point = current_point + (current_point - previous_control_point)

### Cubic Bezier: C/c

**Syntax:** `C cx1 cy1 cx2 cy2 x y` or `c ...`

Two control points for more complex curves.

```xml
<path d="M 10 80 C 40 10, 65 10, 95 80"
      fill="none" stroke="green" stroke-width="2" />

<!-- Visualize control points -->
<circle cx="40" cy="10" r="3" fill="red" />
<circle cx="65" cy="10" r="3" fill="red" />
<line x1="10" y1="80" x2="40" y2="10" stroke="red" opacity="0.3" />
<line x1="95" y1="80" x2="65" y2="10" stroke="red" opacity="0.3" />
```

**The Math:**
```
B(t) = (1-t)³·P₀ + 3(1-t)²t·P₁ + 3(1-t)t²·P₂ + t³·P₃

Where:
- P₀ = start point
- P₁ = first control point
- P₂ = second control point
- P₃ = end point
- t = 0 to 1
```

**Mental Model:**
- First control point: Direction/velocity leaving the start point
- Second control point: Direction/velocity arriving at the end point
- More control = more complex curves possible

### Smooth Cubic: S/s

**Syntax:** `S cx2 cy2 x y` or `s ...`

Continues a cubic curve with first control point mirrored.

```xml
<path d="M 10 80 C 40 10, 65 10, 95 80 S 150 150, 180 80"
      fill="none" stroke="orange" stroke-width="2" />
```

**Use case:** Creating smooth, flowing curves (like handwriting).

## Arc Command: A/a

**Syntax:** `A rx ry rotation large-arc-flag sweep-flag x y`

Draws an elliptical arc.

```xml
<!-- Simple semicircle -->
<path d="M 10 80 A 40 40 0 0 1 90 80"
      fill="none" stroke="blue" stroke-width="2" />
```

### Arc Parameters Explained

1. **rx, ry**: Radii of the ellipse
2. **rotation**: Rotation of the ellipse (in degrees)
3. **large-arc-flag**: 0 = small arc, 1 = large arc
4. **sweep-flag**: 0 = counter-clockwise, 1 = clockwise
5. **x, y**: End point

### Mental Model: Four Possible Arcs

Given two points, there are 4 possible arcs connecting them:

```xml
<svg viewBox="0 0 200 200">
  <circle cx="50" cy="100" r="2" fill="red" />
  <circle cx="150" cy="100" r="2" fill="red" />

  <!-- large-arc=0, sweep=0 -->
  <path d="M 50 100 A 50 50 0 0 0 150 100"
        fill="none" stroke="blue" />

  <!-- large-arc=0, sweep=1 -->
  <path d="M 50 100 A 50 50 0 0 1 150 100"
        fill="none" stroke="green" />

  <!-- large-arc=1, sweep=0 -->
  <path d="M 50 100 A 50 50 0 1 0 150 100"
        fill="none" stroke="orange" />

  <!-- large-arc=1, sweep=1 -->
  <path d="M 50 100 A 50 50 0 1 1 150 100"
        fill="none" stroke="purple" />
</svg>
```

### Arc Rotation Example
```xml
<!-- rx ≠ ry, rotation matters -->
<path d="M 10 80 A 50 30 0 0 1 90 80"
      fill="none" stroke="blue" />

<path d="M 10 120 A 50 30 45 0 1 90 120"
      fill="none" stroke="red" />
```

## De Casteljau's Algorithm

Understanding how Bezier curves are actually calculated.

### For Quadratic Bezier

```javascript
function quadraticBezier(t, p0, p1, p2) {
  // Linear interpolation
  const lerp = (a, b, t) => a + (b - a) * t;

  // First stage: interpolate between each pair
  const q0 = { x: lerp(p0.x, p1.x, t), y: lerp(p0.y, p1.y, t) };
  const q1 = { x: lerp(p1.x, p2.x, t), y: lerp(p1.y, p2.y, t) };

  // Second stage: interpolate between results
  return {
    x: lerp(q0.x, q1.x, t),
    y: lerp(q0.y, q1.y, t)
  };
}

// Generate 50 points along the curve
const p0 = {x: 10, y: 80};
const p1 = {x: 52.5, y: 10};
const p2 = {x: 95, y: 80};

const points = [];
for (let i = 0; i <= 50; i++) {
  const t = i / 50;
  points.push(quadraticBezier(t, p0, p1, p2));
}
```

### For Cubic Bezier

```javascript
function cubicBezier(t, p0, p1, p2, p3) {
  const lerp = (a, b, t) => a + (b - a) * t;

  // First stage
  const q0 = { x: lerp(p0.x, p1.x, t), y: lerp(p0.y, p1.y, t) };
  const q1 = { x: lerp(p1.x, p2.x, t), y: lerp(p1.y, p2.y, t) };
  const q2 = { x: lerp(p2.x, p3.x, t), y: lerp(p2.y, p3.y, t) };

  // Second stage
  const r0 = { x: lerp(q0.x, q1.x, t), y: lerp(q0.y, q1.y, t) };
  const r1 = { x: lerp(q1.x, q2.x, t), y: lerp(q1.y, q2.y, t) };

  // Third stage
  return {
    x: lerp(r0.x, r1.x, t),
    y: lerp(r0.y, r1.y, t)
  };
}
```

**Mental Model:** Recursive subdivision - keep dividing the control polygon until you get the curve.

## Practical Path Examples

### Heart Shape
```xml
<path d="M 100,120
         C 100,80 60,60 60,90
         C 60,110 100,130 100,150
         C 100,130 140,110 140,90
         C 140,60 100,80 100,120 Z"
      fill="red" />
```

### Star
```xml
<path d="M 100,10
         L 110,40 L 140,40 L 115,60 L 125,90
         L 100,70 L 75,90 L 85,60 L 60,40
         L 90,40 Z"
      fill="gold" stroke="orange" stroke-width="2" />
```

### Speech Bubble
```xml
<path d="M 20,50
         L 20,20 Q 20,10 30,10
         L 170,10 Q 180,10 180,20
         L 180,50 Q 180,60 170,60
         L 100,60 L 90,80 L 85,60
         L 30,60 Q 20,60 20,50 Z"
      fill="white" stroke="black" stroke-width="2" />
```

### Smooth Wave
```xml
<path d="M 0,50
         C 20,20 40,20 60,50
         S 100,80 120,50
         S 160,20 180,50
         S 220,80 240,50"
      fill="none" stroke="blue" stroke-width="2" />
```

### Pie Slice
```xml
<path d="M 100,100
         L 100,20
         A 80,80 0 0,1 180,100
         Z"
      fill="tomato" stroke="white" stroke-width="2" />
```

## Path Data Optimization

### Before Optimization
```xml
<path d="M 10.000 20.000 L 30.000 40.000 L 50.000 20.000" />
```

### After Optimization
```xml
<path d="M10 20L30 40 50 20" />
```

**Tools:**
- [SVGOMG](https://jakearchibald.github.io/svgomg/)
- [svgo](https://github.com/svg/svgo) (Node.js)

### Manual Optimization Tips
1. Remove unnecessary spaces and commas
2. Use relative commands when shorter
3. Remove trailing zeros
4. Use shorthand commands (H, V, T, S)

## Advanced Path Techniques

### Path Stroking for Effects

```xml
<!-- Dashed path -->
<path d="M 10 10 L 200 10"
      stroke="black" stroke-width="4"
      stroke-dasharray="10 5" />

<!-- Dotted path -->
<path d="M 10 30 L 200 30"
      stroke="black" stroke-width="4"
      stroke-dasharray="1 5"
      stroke-linecap="round" />

<!-- Animated dash offset (preview of animation) -->
<path d="M 10 50 Q 105 0, 200 50"
      stroke="blue" stroke-width="3" fill="none"
      stroke-dasharray="500"
      stroke-dashoffset="500">
  <animate attributeName="stroke-dashoffset"
           from="500" to="0" dur="2s" />
</path>
```

### Path Length and Point Sampling

```javascript
const path = document.querySelector('path');

// Get total length
const length = path.getTotalLength();

// Get point at specific distance
const point = path.getPointAtLength(length / 2); // Midpoint
console.log(point); // {x: ..., y: ...}

// Sample points along path
const samplePoints = (path, numSamples) => {
  const length = path.getTotalLength();
  const points = [];
  for (let i = 0; i <= numSamples; i++) {
    const distance = (i / numSamples) * length;
    points.push(path.getPointAtLength(distance));
  }
  return points;
};
```

### Path to Polyline Conversion

```javascript
function pathToPolyline(path, precision = 100) {
  const length = path.getTotalLength();
  const points = [];

  for (let i = 0; i <= precision; i++) {
    const point = path.getPointAtLength((i / precision) * length);
    points.push(`${point.x},${point.y}`);
  }

  return `<polyline points="${points.join(' ')}" />`;
}
```

## Common Patterns and Shapes

### Rounded Rectangle (Path Version)
```xml
<path d="M 20,10
         L 80,10 Q 90,10 90,20
         L 90,80 Q 90,90 80,90
         L 20,90 Q 10,90 10,80
         L 10,20 Q 10,10 20,10 Z"
      fill="lightblue" />
```

### Arrow
```xml
<path d="M 10,50 L 80,50 M 60,30 L 80,50 L 60,70"
      fill="none" stroke="black" stroke-width="3"
      stroke-linejoin="round" stroke-linecap="round" />
```

### Infinity Symbol
```xml
<path d="M 50,50
         C 30,30 10,30 10,50
         C 10,70 30,70 50,50
         C 70,30 90,30 90,50
         C 90,70 70,70 50,50"
      fill="none" stroke="purple" stroke-width="3" />
```

## Debugging Paths

### Visualize Control Points

```javascript
function debugPath(pathElement) {
  const pathData = pathElement.getAttribute('d');
  const commands = pathData.match(/[MCLQTSAZmlcqtsaz][^MCLQTSAZmlcqtsaz]*/g);

  const svg = pathElement.ownerSVGElement;
  let currentX = 0, currentY = 0;

  commands.forEach(cmd => {
    const type = cmd[0];
    const coords = cmd.slice(1).trim().split(/[\s,]+/).map(Number);

    if (type === 'C' || type === 'c') {
      // Draw control points for cubic bezier
      const cp1 = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
      cp1.setAttribute('cx', coords[0]);
      cp1.setAttribute('cy', coords[1]);
      cp1.setAttribute('r', 3);
      cp1.setAttribute('fill', 'red');
      svg.appendChild(cp1);

      const cp2 = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
      cp2.setAttribute('cx', coords[2]);
      cp2.setAttribute('cy', coords[3]);
      cp2.setAttribute('r', 3);
      cp2.setAttribute('fill', 'blue');
      svg.appendChild(cp2);
    }
  });
}
```

### Path Editor Tools
- [Yqnn SVG Path Editor](https://yqnn.github.io/svg-path-editor/)
- [SVG Path Visualizer](https://svg-path-visualizer.netlify.app/)

## Exercises

1. **Bezier Playground**: Create interactive controls to manipulate bezier curve control points

2. **Custom Shapes**: Create these using only path commands:
   - Hexagon
   - Cloud
   - Lightning bolt
   - Gear

3. **Arc Master**: Create a pie chart using arc commands

4. **Path Animation**: Draw a path that "writes itself" using stroke-dasharray animation

5. **Signature Pad**: Capture mouse/touch input and convert to smooth path

6. **Path Morphing**: Create two different shapes and morph between them

## Resources

### Videos
- [The Bezier Game](https://bezier.method.ac/) - Interactive tutorial
- [SVG Path - The Ultimate Guide - DesignCourse](https://www.youtube.com/watch?v=GYH7axMp0pY)
- [Understanding Bezier Curves - Freya Holmér](https://www.youtube.com/watch?v=aVwxzDHniEw)
- [The Beauty of Bezier Curves - Computerphile](https://www.youtube.com/watch?v=aVwxzDHniEw)

### Articles
- [SVG Path - MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths)
- [A Primer on Bezier Curves](https://pomax.github.io/bezierinfo/)
- [Mastering SVG Path](https://www.nan.fyi/svg-paths)
- [Understanding SVG Paths - CSS-Tricks](https://css-tricks.com/svg-path-syntax-illustrated-guide/)

### Tools
- [SVG Path Editor](https://yqnn.github.io/svg-path-editor/)
- [The Bezier Game](https://bezier.method.ac/)
- [Cubic Bezier Generator](https://cubic-bezier.com/)

## Key Takeaways

1. Paths use command-based drawing instructions
2. Uppercase = absolute, lowercase = relative coordinates
3. Quadratic bezier = 1 control point, Cubic = 2 control points
4. Control points define curve direction and intensity, not points on the curve
5. Arcs have 4 possible variations between two points
6. De Casteljau's algorithm explains how beziers are calculated
7. `getTotalLength()` and `getPointAtLength()` enable path-based animations
8. Use path editors for complex shapes, code for simple ones

## Next Steps
Continue to [04-transformations-and-matrices.md](./04-transformations-and-matrices.md) to learn how to manipulate paths and shapes with transformations.
