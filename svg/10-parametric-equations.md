# Parametric Equations

## Mental Model: Drawing with Time

Traditional equations: `y = f(x)` - "for each x, what's the y?"
Parametric equations: `x = f(t), y = g(t)` - "at time t, where are we?"

**Think of it like:** A pen moving over time, where t controls both x and y independently.

## Basic Concept

Instead of expressing y in terms of x, express both x and y in terms of a parameter (usually t):

```
x = f(t)
y = g(t)

where t typically ranges from 0 to 1 (or 0 to 2π)
```

### Example: Circle

**Standard equation:** `x² + y² = r²`
**Parametric form:**
```
x = r × cos(t)
y = r × sin(t)
where t ∈ [0, 2π]
```

```javascript
function circle(radius, centerX, centerY, steps = 100) {
  const points = [];

  for (let i = 0; i <= steps; i++) {
    const t = (i / steps) * 2 * Math.PI;
    const x = centerX + radius * Math.cos(t);
    const y = centerY + radius * Math.sin(t);
    points.push(`${x},${y}`);
  }

  return points.join(' ');
}
```

## Why Parametric Equations?

1. **Can represent curves that fail vertical line test** (like circles)
2. **Natural for animation** (t = time)
3. **Easy to control speed** along curve
4. **Can create complex shapes** impossible with y = f(x)
5. **Perfect for SVG paths**

## Classic Parametric Curves

### 1. Line Segment

```
x = x₁ + t(x₂ - x₁)
y = y₁ + t(y₂ - y₁)
where t ∈ [0, 1]
```

```javascript
function line(x1, y1, x2, y2, t) {
  return {
    x: x1 + t * (x2 - x1),
    y: y1 + t * (y2 - y1)
  };
}

// t = 0: Start point (x1, y1)
// t = 0.5: Midpoint
// t = 1: End point (x2, y2)
```

### 2. Ellipse

```
x = cx + a × cos(t)
y = cy + b × sin(t)
where t ∈ [0, 2π]
```

```javascript
function ellipse(cx, cy, radiusX, radiusY, rotation = 0, steps = 100) {
  const points = [];

  for (let i = 0; i <= steps; i++) {
    const t = (i / steps) * 2 * Math.PI;

    // Basic ellipse
    let x = radiusX * Math.cos(t);
    let y = radiusY * Math.sin(t);

    // Rotate
    const cos = Math.cos(rotation);
    const sin = Math.sin(rotation);
    const xRot = x * cos - y * sin;
    const yRot = x * sin + y * cos;

    points.push(`${cx + xRot},${cy + yRot}`);
  }

  return points.join(' ');
}
```

### 3. Spiral (Archimedean)

```
x = (a + b × t) × cos(t)
y = (a + b × t) × sin(t)
```

```javascript
function spiral(turns, spacing, centerX, centerY, steps = 500) {
  const points = [];
  const maxT = turns * 2 * Math.PI;

  for (let i = 0; i <= steps; i++) {
    const t = (i / steps) * maxT;
    const radius = spacing * t;

    const x = centerX + radius * Math.cos(t);
    const y = centerY + radius * Math.sin(t);
    points.push(`${x},${y}`);
  }

  return points.join(' ');
}
```

### 4. Logarithmic Spiral

```
x = a × e^(b×t) × cos(t)
y = a × e^(b×t) × sin(t)
```

```javascript
function logSpiral(a, b, turns, centerX, centerY, steps = 500) {
  const points = [];
  const maxT = turns * 2 * Math.PI;

  for (let i = 0; i <= steps; i++) {
    const t = (i / steps) * maxT;
    const radius = a * Math.exp(b * t);

    const x = centerX + radius * Math.cos(t);
    const y = centerY + radius * Math.sin(t);
    points.push(`${x},${y}`);
  }

  return points.join(' ');
}

// Golden spiral: b = ln(φ)/(π/2) ≈ 0.306
```

### 5. Lissajous Curves

```
x = A × sin(a × t + δ)
y = B × sin(b × t)
```

```javascript
function lissajous(A, B, a, b, delta, centerX, centerY, steps = 1000) {
  const points = [];

  for (let i = 0; i <= steps; i++) {
    const t = (i / steps) * 2 * Math.PI;

    const x = centerX + A * Math.sin(a * t + delta);
    const y = centerY + B * Math.sin(b * t);
    points.push(`${x},${y}`);
  }

  return points.join(' ');
}

// Patterns:
// a=1, b=2: Figure-8
// a=3, b=2: Pretzel
// a=5, b=4: Star-like
// delta changes orientation
```

### 6. Hypotrochoid (Spirograph Inside)

```
x = (R - r) × cos(t) + d × cos((R - r)/r × t)
y = (R - r) × sin(t) - d × sin((R - r)/r × t)
```

```javascript
function hypotrochoid(R, r, d, centerX, centerY, steps = 2000) {
  const points = [];
  const maxT = 2 * Math.PI * r / gcd(R, r);

  for (let i = 0; i <= steps; i++) {
    const t = (i / steps) * maxT;

    const x = centerX + (R - r) * Math.cos(t) + d * Math.cos((R - r) / r * t);
    const y = centerY + (R - r) * Math.sin(t) - d * Math.sin((R - r) / r * t);
    points.push(`${x},${y}`);
  }

  return points.join(' ');
}

function gcd(a, b) {
  return b === 0 ? a : gcd(b, a % b);
}

// Example: Spirograph
// R = 100 (outer circle radius)
// r = 30 (rolling circle radius)
// d = 50 (pen distance from rolling circle center)
```

### 7. Epitrochoid (Spirograph Outside)

```
x = (R + r) × cos(t) - d × cos((R + r)/r × t)
y = (R + r) × sin(t) - d × sin((R + r)/r × t)
```

```javascript
function epitrochoid(R, r, d, centerX, centerY, steps = 2000) {
  const points = [];
  const maxT = 2 * Math.PI * r / gcd(R, r);

  for (let i = 0; i <= steps; i++) {
    const t = (i / steps) * maxT;

    const x = centerX + (R + r) * Math.cos(t) - d * Math.cos((R + r) / r * t);
    const y = centerY + (R + r) * Math.sin(t) - d * Math.sin((R + r) / r * t);
    points.push(`${x},${y}`);
  }

  return points.join(' ');
}
```

### 8. Rose Curves

```
r = a × cos(k × θ)  or  r = a × sin(k × θ)

In Cartesian:
x = r × cos(θ) = a × cos(k × θ) × cos(θ)
y = r × sin(θ) = a × cos(k × θ) × sin(θ)
```

```javascript
function rose(k, radius, centerX, centerY, steps = 1000) {
  const points = [];

  for (let i = 0; i <= steps; i++) {
    const t = (i / steps) * 2 * Math.PI;
    const r = radius * Math.cos(k * t);

    const x = centerX + r * Math.cos(t);
    const y = centerY + r * Math.sin(t);
    points.push(`${x},${y}`);
  }

  return points.join(' ');
}

// k = 1: Circle
// k = 2: 4 petals
// k = 3: 3 petals
// k = 4: 8 petals
// k = n/d: (n*d) petals if n and d coprime
```

### 9. Butterfly Curve

```
x = sin(t) × (e^cos(t) - 2cos(4t) - sin^5(t/12))
y = cos(t) × (e^cos(t) - 2cos(4t) - sin^5(t/12))
```

```javascript
function butterfly(scale, centerX, centerY, steps = 5000) {
  const points = [];

  for (let i = 0; i <= steps; i++) {
    const t = (i / steps) * 12 * Math.PI;

    const r = Math.exp(Math.cos(t)) - 2 * Math.cos(4 * t) - Math.pow(Math.sin(t / 12), 5);

    const x = centerX + scale * r * Math.sin(t);
    const y = centerY + scale * r * Math.cos(t);
    points.push(`${x},${y}`);
  }

  return points.join(' ');
}
```

### 10. Heart Curve

```
x = 16 × sin³(t)
y = 13cos(t) - 5cos(2t) - 2cos(3t) - cos(4t)
```

```javascript
function heart(scale, centerX, centerY, steps = 200) {
  const points = [];

  for (let i = 0; i <= steps; i++) {
    const t = (i / steps) * 2 * Math.PI;

    const x = 16 * Math.pow(Math.sin(t), 3);
    const y = 13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t);

    points.push(`${centerX + x * scale},${centerY - y * scale}`);
  }

  return points.join(' ');
}
```

## Animation Along Parametric Curves

### Basic Animation

```javascript
class CurveAnimation {
  constructor(curve, duration) {
    this.curve = curve; // Function that takes t ∈ [0, 1]
    this.duration = duration;
    this.startTime = null;
  }

  start(element) {
    this.startTime = performance.now();

    const animate = (currentTime) => {
      const elapsed = currentTime - this.startTime;
      const t = Math.min(elapsed / this.duration, 1);

      const pos = this.curve(t);
      element.setAttribute('cx', pos.x);
      element.setAttribute('cy', pos.y);

      if (t < 1) {
        requestAnimationFrame(animate);
      }
    };

    requestAnimationFrame(animate);
  }
}

// Usage:
const curve = (t) => ({
  x: 200 + 150 * Math.cos(t * 2 * Math.PI),
  y: 200 + 150 * Math.sin(t * 2 * Math.PI)
});

const animation = new CurveAnimation(curve, 2000);
animation.start(circle);
```

### Constant Speed Animation

Problem: Parametric equations don't guarantee constant speed!

```javascript
class ConstantSpeedCurve {
  constructor(curve, samples = 1000) {
    this.curve = curve;
    this.arcLengths = [0];

    // Sample curve and build arc length table
    let totalLength = 0;
    let prevPoint = curve(0);

    for (let i = 1; i <= samples; i++) {
      const t = i / samples;
      const point = curve(t);

      const dx = point.x - prevPoint.x;
      const dy = point.y - prevPoint.y;
      const dist = Math.sqrt(dx * dx + dy * dy);

      totalLength += dist;
      this.arcLengths.push(totalLength);
      prevPoint = point;
    }

    this.totalLength = totalLength;
  }

  // Get point at specific arc length
  getPointAtDistance(distance) {
    distance = Math.max(0, Math.min(distance, this.totalLength));

    // Binary search for t value
    let low = 0;
    let high = this.arcLengths.length - 1;

    while (low < high) {
      const mid = Math.floor((low + high) / 2);
      if (this.arcLengths[mid] < distance) {
        low = mid + 1;
      } else {
        high = mid;
      }
    }

    // Interpolate
    const t = low / (this.arcLengths.length - 1);
    return this.curve(t);
  }

  // Get point at percentage of total length
  getPointAtPercent(percent) {
    return this.getPointAtDistance(percent * this.totalLength);
  }
}
```

## Curve Derivatives (Tangent and Normal)

### Tangent Vector

```javascript
function tangent(curve, t, dt = 0.001) {
  const p1 = curve(t - dt);
  const p2 = curve(t + dt);

  const dx = p2.x - p1.x;
  const dy = p2.y - p1.y;
  const len = Math.sqrt(dx * dx + dy * dy);

  return {
    x: dx / len,
    y: dy / len
  };
}

// Use case: Orient object along curve
function animateAlongCurve(element, curve, t) {
  const pos = curve(t);
  const tan = tangent(curve, t);
  const angle = Math.atan2(tan.y, tan.x) * 180 / Math.PI;

  element.setAttribute('transform',
    `translate(${pos.x}, ${pos.y}) rotate(${angle})`);
}
```

### Normal Vector (Perpendicular to Tangent)

```javascript
function normal(curve, t, dt = 0.001) {
  const tan = tangent(curve, t, dt);

  // Rotate tangent 90° clockwise
  return {
    x: tan.y,
    y: -tan.x
  };
}
```

## Practical Examples

### Example 1: Animated Path Drawing

```javascript
function animatePathDrawing(pathElement, duration) {
  const length = pathElement.getTotalLength();

  // Set up dash array
  pathElement.style.strokeDasharray = length;
  pathElement.style.strokeDashoffset = length;

  const startTime = performance.now();

  function animate(currentTime) {
    const elapsed = currentTime - startTime;
    const t = Math.min(elapsed / duration, 1);

    pathElement.style.strokeDashoffset = length * (1 - t);

    if (t < 1) {
      requestAnimationFrame(animate);
    }
  }

  requestAnimationFrame(animate);
}
```

### Example 2: Morphing Shapes

```javascript
function morph(curve1, curve2, t) {
  return (s) => {
    const p1 = curve1(s);
    const p2 = curve2(s);

    return {
      x: p1.x + t * (p2.x - p1.x),
      y: p1.y + t * (p2.y - p1.y)
    };
  };
}

// Morph circle to square
const circle = (t) => ({
  x: 200 + 100 * Math.cos(t * 2 * Math.PI),
  y: 200 + 100 * Math.sin(t * 2 * Math.PI)
});

const square = (t) => {
  // Parameterize square perimeter
  const s = t * 4;
  if (s < 1) return { x: 100 + s * 200, y: 100 };
  if (s < 2) return { x: 300, y: 100 + (s - 1) * 200 };
  if (s < 3) return { x: 300 - (s - 2) * 200, y: 300 };
  return { x: 100, y: 300 - (s - 3) * 200 };
};

const morphed = morph(circle, square, 0.5); // 50% morphed
```

### Example 3: Offset Curves

```javascript
function offsetCurve(curve, distance) {
  return (t) => {
    const point = curve(t);
    const norm = normal(curve, t);

    return {
      x: point.x + norm.x * distance,
      y: point.y + norm.y * distance
    };
  };
}

// Create parallel curves
const original = (t) => ({
  x: 200 + 150 * Math.cos(t * 2 * Math.PI),
  y: 200 + 150 * Math.sin(t * 2 * Math.PI)
});

const inner = offsetCurve(original, -20);
const outer = offsetCurve(original, 20);
```

## Exercises

1. Create an interactive Spirograph generator
2. Build a parametric curve explorer with sliders
3. Make objects follow complex paths at constant speed
4. Create morphing animations between different curves
5. Build a generative art piece using parametric equations
6. Make a logo reveal animation along a curve
7. Create a particle system that flows along curves
8. Build a mathematical art gallery of parametric curves

## Resources

### Videos
- [Parametric Equations - 3Blue1Brown](https://www.youtube.com/watch?v=1PMBSJBbTWc)
- [Spirograph Mathematics](https://www.youtube.com/watch?v=i9eRhRvJhXA)
- [Beautiful Mathematics of Curves](https://www.youtube.com/watch?v=4EJAYl2d8Fs)

### Interactive Tools
- [Desmos Parametric Curves](https://www.desmos.com/calculator)
- [GeoGebra Parametric Curves](https://www.geogebra.org/m/C8eCAQua)
- [Spirograph Simulator](https://nathanfriend.io/inspiral-web/)

### Articles
- [Parametric Equations - Math is Fun](https://www.mathsisfun.com/algebra/parametric-equations.html)
- [Famous Curves Index](https://mathcurve.com/)
- [Parametric Equation Gallery](https://en.wikipedia.org/wiki/List_of_curves)

## Key Takeaways

1. Parametric: x = f(t), y = g(t) - both in terms of parameter
2. Natural for animation (t = time)
3. Can represent any curve (even fails vertical line test)
4. Speed along curve varies unless arc-length parameterized
5. Tangent = derivative, Normal = perpendicular to tangent
6. Combine simple functions to create complex shapes
7. Perfect for SVG path animation
8. Arc-length parameterization for constant speed

## Next Steps
Continue to [11-svg-animation-fundamentals.md](./11-svg-animation-fundamentals.md) to start learning animation techniques.
