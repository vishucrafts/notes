# Trigonometry for SVG

## Mental Model: The Circle and the Triangle

Trigonometry is fundamentally about relationships in right triangles and circular motion:
- **Circle**: All trig functions can be visualized on the unit circle
- **Triangle**: sine = opposite/hypotenuse, cosine = adjacent/hypotenuse
- **SVG Application**: Positions, rotations, waves, circular patterns - all use trig

## The Unit Circle - Foundation of Everything

```
          (0, 1)
             |
             |
(-1, 0) -----●----- (1, 0)
             |
             |
          (0, -1)

For any angle θ:
Point on circle = (cos(θ), sin(θ))
```

**Mental Model:** Walk around a circle of radius 1. Your x-position is cosine, y-position is sine.

### Degrees vs Radians

```
Radians = Degrees × (π / 180)
Degrees = Radians × (180 / π)

Common angles:
  0° = 0 rad
 30° = π/6 rad
 45° = π/4 rad
 60° = π/3 rad
 90° = π/2 rad
180° = π rad
270° = 3π/2 rad
360° = 2π rad
```

**JavaScript:**
```javascript
const toRadians = degrees => degrees * Math.PI / 180;
const toDegrees = radians => radians * 180 / Math.PI;
```

## Core Trig Functions

### Sine (sin)

**Definition:** Opposite / Hypotenuse (y-coordinate on unit circle)

```javascript
// Vertical position in circular motion
function circularY(angle, radius, centerY) {
  return centerY + radius * Math.sin(angle);
}

// Example: Bouncing ball
const time = performance.now() / 1000;
const y = 200 + 50 * Math.sin(time * 2); // Oscillates between 150-250
```

**Wave pattern:**
```javascript
const svg = document.querySelector('svg');
const points = [];

for (let x = 0; x <= 400; x += 2) {
  const angle = (x / 400) * Math.PI * 4; // 4 full cycles
  const y = 100 + 50 * Math.sin(angle);
  points.push(`${x},${y}`);
}

const polyline = document.createElementNS('http://www.w3.org/2000/svg', 'polyline');
polyline.setAttribute('points', points.join(' '));
polyline.setAttribute('fill', 'none');
polyline.setAttribute('stroke', 'blue');
svg.appendChild(polyline);
```

### Cosine (cos)

**Definition:** Adjacent / Hypotenuse (x-coordinate on unit circle)

```javascript
// Horizontal position in circular motion
function circularX(angle, radius, centerX) {
  return centerX + radius * Math.cos(angle);
}

// Example: Point moving in circle
function pointOnCircle(angle, radius, centerX, centerY) {
  return {
    x: centerX + radius * Math.cos(angle),
    y: centerY + radius * Math.sin(angle)
  };
}
```

**Phase relationship:** `cos(θ) = sin(θ + π/2)` (cosine is sine shifted 90°)

### Tangent (tan)

**Definition:** Opposite / Adjacent = sin(θ) / cos(θ)

```javascript
// Slope of line at angle
const angle = Math.PI / 4; // 45°
const slope = Math.tan(angle); // 1

// Use case: Aiming/targeting
function aimAt(fromX, fromY, toX, toY) {
  const dx = toX - fromX;
  const dy = toY - fromY;
  const angle = Math.atan2(dy, dx);
  return angle;
}
```

## Inverse Trig Functions

### atan2(y, x) - The Most Useful!

Returns angle from origin to point (x, y).

```javascript
// Rotate element to point at mouse
svg.addEventListener('mousemove', (e) => {
  const rect = svg.getBoundingClientRect();
  const mouseX = e.clientX - rect.left;
  const mouseY = e.clientY - rect.top;

  const centerX = 200, centerY = 200;
  const angle = Math.atan2(mouseY - centerY, mouseX - centerX);
  const degrees = angle * 180 / Math.PI;

  element.setAttribute('transform', `rotate(${degrees} ${centerX} ${centerY})`);
});
```

**Key difference from atan:**
- `atan(y/x)`: Returns -π/2 to π/2 (ambiguous)
- `atan2(y, x)`: Returns -π to π (full circle, handles all quadrants)

## Practical SVG Applications

### 1. Circular Positioning

**Clock numbers:**
```javascript
function createClock() {
  const svg = document.querySelector('svg');
  const centerX = 200, centerY = 200, radius = 150;

  for (let i = 1; i <= 12; i++) {
    // 12 is at top (270° or -90°)
    const angle = (i * 30 - 90) * Math.PI / 180;
    const x = centerX + radius * Math.cos(angle);
    const y = centerY + radius * Math.sin(angle);

    const text = document.createElementNS('http://www.w3.org/2000/svg', 'text');
    text.setAttribute('x', x);
    text.setAttribute('y', y);
    text.setAttribute('text-anchor', 'middle');
    text.setAttribute('dy', '0.3em');
    text.textContent = i;
    svg.appendChild(text);
  }
}
```

**Radial menu:**
```javascript
function radialMenu(items, centerX, centerY, radius) {
  const angleStep = (2 * Math.PI) / items.length;
  const startAngle = -Math.PI / 2; // Start at top

  return items.map((item, i) => {
    const angle = startAngle + i * angleStep;
    return {
      x: centerX + radius * Math.cos(angle),
      y: centerY + radius * Math.sin(angle),
      angle: angle * 180 / Math.PI,
      label: item
    };
  });
}
```

### 2. Regular Polygons

```javascript
function regularPolygon(sides, centerX, centerY, radius) {
  const points = [];
  const angleStep = (2 * Math.PI) / sides;
  const startAngle = -Math.PI / 2; // Start at top

  for (let i = 0; i < sides; i++) {
    const angle = startAngle + i * angleStep;
    const x = centerX + radius * Math.cos(angle);
    const y = centerY + radius * Math.sin(angle);
    points.push(`${x},${y}`);
  }

  return points.join(' ');
}

// Pentagon
const pentagonPoints = regularPolygon(5, 200, 200, 80);

// Star (connect every 2nd point of pentagon)
function star(points, centerX, centerY, outerRadius, innerRadius) {
  const coords = [];
  const angleStep = Math.PI / points;
  const startAngle = -Math.PI / 2;

  for (let i = 0; i < points * 2; i++) {
    const radius = i % 2 === 0 ? outerRadius : innerRadius;
    const angle = startAngle + i * angleStep;
    const x = centerX + radius * Math.cos(angle);
    const y = centerY + radius * Math.sin(angle);
    coords.push(`${x},${y}`);
  }

  return coords.join(' ');
}
```

### 3. Spirals

**Archimedean spiral:** `r = a + b × θ`

```javascript
function spiral(turns, spacing, centerX, centerY) {
  const points = [];
  const totalAngle = turns * 2 * Math.PI;
  const steps = turns * 100;

  for (let i = 0; i <= steps; i++) {
    const angle = (i / steps) * totalAngle;
    const radius = spacing * angle;
    const x = centerX + radius * Math.cos(angle);
    const y = centerY + radius * Math.sin(angle);
    points.push(`${x},${y}`);
  }

  return points.join(' ');
}

// Golden spiral (Fibonacci)
function goldenSpiral(size, centerX, centerY) {
  const points = [];
  const phi = (1 + Math.sqrt(5)) / 2; // Golden ratio
  const angleStep = 2 * Math.PI / phi;

  for (let i = 0; i < 200; i++) {
    const angle = i * angleStep;
    const radius = size * Math.sqrt(i);
    const x = centerX + radius * Math.cos(angle);
    const y = centerY + radius * Math.sin(angle);
    points.push(`${x},${y}`);
  }

  return points.join(' ');
}
```

### 4. Wave Patterns

**Sine wave:**
```javascript
function sineWave(amplitude, frequency, phase, offset, width) {
  const points = [];

  for (let x = 0; x <= width; x += 2) {
    const angle = (x * frequency) + phase;
    const y = offset + amplitude * Math.sin(angle);
    points.push(`${x},${y}`);
  }

  return points.join(' ');
}

// Multiple waves
const wave1 = sineWave(30, 0.02, 0, 100, 400); // Low frequency
const wave2 = sineWave(15, 0.05, Math.PI/2, 100, 400); // High frequency, phase shifted
```

**Combining waves (interference):**
```javascript
function combinedWaves(amplitudes, frequencies, phases, offset, width) {
  const points = [];

  for (let x = 0; x <= width; x += 2) {
    let y = offset;

    for (let i = 0; i < amplitudes.length; i++) {
      y += amplitudes[i] * Math.sin(x * frequencies[i] + phases[i]);
    }

    points.push(`${x},${y}`);
  }

  return points.join(' ');
}
```

### 5. Rotating Elements

```javascript
// Orbit animation
function orbit(element, centerX, centerY, radius, speed) {
  let angle = 0;

  function animate() {
    angle += speed;
    const x = centerX + radius * Math.cos(angle);
    const y = centerY + radius * Math.sin(angle);

    element.setAttribute('cx', x);
    element.setAttribute('cy', y);

    requestAnimationFrame(animate);
  }

  animate();
}

// Elliptical orbit
function ellipticalOrbit(element, centerX, centerY, radiusX, radiusY, speed) {
  let angle = 0;

  function animate() {
    angle += speed;
    const x = centerX + radiusX * Math.cos(angle);
    const y = centerY + radiusY * Math.sin(angle);

    element.setAttribute('cx', x);
    element.setAttribute('cy', y);

    requestAnimationFrame(animate);
  }

  animate();
}
```

## Advanced Patterns

### 1. Lissajous Curves

Parametric curves: `x = A sin(at + δ)`, `y = B sin(bt)`

```javascript
function lissajous(A, B, a, b, delta, steps, centerX, centerY) {
  const points = [];

  for (let i = 0; i <= steps; i++) {
    const t = (i / steps) * 2 * Math.PI;
    const x = centerX + A * Math.sin(a * t + delta);
    const y = centerY + B * Math.sin(b * t);
    points.push(`${x},${y}`);
  }

  return points.join(' ');
}

// Examples:
// a=1, b=2: Figure-8
// a=3, b=4: Complex knot
// delta=π/2: Changes orientation
```

### 2. Rose Curves

`r = a cos(kθ)` or `r = a sin(kθ)`

```javascript
function roseCurve(petals, radius, centerX, centerY) {
  const points = [];
  const k = petals; // Number of petals (if k even: 2k petals, if odd: k petals)
  const steps = 1000;

  for (let i = 0; i <= steps; i++) {
    const theta = (i / steps) * 2 * Math.PI;
    const r = radius * Math.cos(k * theta);
    const x = centerX + r * Math.cos(theta);
    const y = centerY + r * Math.sin(theta);
    points.push(`${x},${y}`);
  }

  return points.join(' ');
}
```

### 3. Epicycloids (Spirograph)

Circle rolling around outside of another circle.

```javascript
function epicycloid(R, r, steps, centerX, centerY) {
  const points = [];

  for (let i = 0; i <= steps; i++) {
    const t = (i / steps) * 2 * Math.PI * Math.ceil(r / gcd(R, r));
    const x = centerX + (R + r) * Math.cos(t) - r * Math.cos(((R + r) / r) * t);
    const y = centerY + (R + r) * Math.sin(t) - r * Math.sin(((R + r) / r) * t);
    points.push(`${x},${y}`);
  }

  return points.join(' ');
}

function gcd(a, b) {
  return b === 0 ? a : gcd(b, a % b);
}
```

### 4. Polar Rose Patterns

```javascript
function polarPattern(centerX, centerY, radius, petals, rotations) {
  const svg = document.querySelector('svg');
  const angleStep = (2 * Math.PI) / petals;

  for (let i = 0; i < petals; i++) {
    const angle = i * angleStep;
    const x = centerX + radius * Math.cos(angle);
    const y = centerY + radius * Math.sin(angle);

    const circle = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
    circle.setAttribute('cx', x);
    circle.setAttribute('cy', y);
    circle.setAttribute('r', 20);
    circle.setAttribute('fill', `hsl(${i * 360 / petals}, 70%, 50%)`);
    svg.appendChild(circle);
  }
}
```

## Practical Animation Examples

### Example 1: Pendulum

```javascript
function pendulum(element, pivotX, pivotY, length, maxAngle) {
  let angle = maxAngle;
  let angularVelocity = 0;
  const gravity = 0.001;

  function animate() {
    // Physics: angular acceleration = -g/L * sin(θ)
    const angularAcceleration = (-gravity / length) * Math.sin(angle);
    angularVelocity += angularAcceleration;
    angularVelocity *= 0.999; // Damping
    angle += angularVelocity;

    const x = pivotX + length * Math.sin(angle);
    const y = pivotY + length * Math.cos(angle);

    element.setAttribute('cx', x);
    element.setAttribute('cy', y);

    requestAnimationFrame(animate);
  }

  animate();
}
```

### Example 2: Circular Wave

```javascript
function circularWave(centerX, centerY, baseRadius, waveCount) {
  const points = [];
  const numPoints = 100;
  const time = performance.now() / 1000;

  for (let i = 0; i <= numPoints; i++) {
    const angle = (i / numPoints) * 2 * Math.PI;
    const wave = Math.sin(angle * waveCount + time * 2) * 20;
    const radius = baseRadius + wave;

    const x = centerX + radius * Math.cos(angle);
    const y = centerY + radius * Math.sin(angle);
    points.push(`${x},${y}`);
  }

  return points.join(' ');
}
```

### Example 3: DNA Helix

```javascript
function dnaHelix() {
  const svg = document.querySelector('svg');
  const time = performance.now() / 1000;

  for (let i = 0; i <= 100; i++) {
    const y = i * 4;
    const angle = (i / 20) * 2 * Math.PI + time;

    // First strand
    const x1 = 200 + 50 * Math.cos(angle);
    const circle1 = createCircle(x1, y, 5, 'blue');

    // Second strand (180° out of phase)
    const x2 = 200 + 50 * Math.cos(angle + Math.PI);
    const circle2 = createCircle(x2, y, 5, 'red');

    // Connecting lines (at peaks)
    if (Math.abs(Math.sin(angle)) < 0.1) {
      const line = createLine(x1, y, x2, y);
      svg.appendChild(line);
    }

    svg.appendChild(circle1);
    svg.appendChild(circle2);
  }
}
```

## Trigonometric Identities (Useful for Optimization)

```javascript
// Pythagorean identity
// sin²(θ) + cos²(θ) = 1

// Double angle formulas
sin(2θ) = 2 * sin(θ) * cos(θ)
cos(2θ) = cos²(θ) - sin²(θ)

// Phase shift
cos(θ) = sin(θ + π/2)
sin(θ) = cos(θ - π/2)

// Useful for avoiding redundant calculations
const s = Math.sin(angle);
const c = Math.cos(angle);
const c2 = c * c - s * s; // cos(2*angle)
const s2 = 2 * s * c;      // sin(2*angle)
```

## Exercises

1. Create a clock with moving hands
2. Build a circular progress indicator
3. Make a spirograph pattern generator
4. Create a radar sweep animation
5. Build a sound visualizer (circular bars)
6. Make a planetary orbit system
7. Create ripple effect on click
8. Build a kaleidoscope pattern

## Resources

### Videos
- [Essence of Trigonometry - 3Blue1Brown](https://www.youtube.com/watch?v=yBw67Fb31Cs)
- [Trigonometry for Game Programming](https://www.youtube.com/watch?v=MOYiVLEnhrw)
- [Unit Circle Explained](https://www.youtube.com/watch?v=ShhPg41g1D0)

### Interactive Tools
- [Unit Circle Explorer](https://www.mathsisfun.com/algebra/trig-interactive-unit-circle.html)
- [Desmos Graphing Calculator](https://www.desmos.com/calculator)
- [Trig Visualization](https://www.geogebra.org/m/FJCXvBps)

### Articles
- [Trigonometry in JavaScript - MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math)
- [Circular Motion Math](https://www.khanacademy.org/math/precalculus/x9e81a4f98389efdf:trig)

## Key Takeaways

1. Unit circle: (cos θ, sin θ) gives point at angle θ
2. Radians are standard in programming (2π = full circle)
3. atan2(y, x) for angle from point
4. cos/sin for circular positioning
5. Regular polygons: divide 2π by number of sides
6. Waves: amplitude, frequency, phase
7. Combine trig functions for complex patterns
8. Spirals: radius changes with angle

## Next Steps
Continue to [09-linear-algebra-for-svg.md](./09-linear-algebra-for-svg.md) to learn about vectors and matrix transformations.
