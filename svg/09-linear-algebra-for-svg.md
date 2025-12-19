# Linear Algebra for SVG

## Mental Model: Vectors and Transformations

Think of linear algebra as the mathematics of space and movement:
- **Vectors**: Arrows showing direction and magnitude (position, velocity, force)
- **Matrices**: Recipes for transforming space (rotate, scale, skew)
- **Linear Transformations**: Rules that preserve lines and origin

## Vectors

### Vector Basics

A vector represents a point or direction in space.

```javascript
// 2D Vector
class Vector2 {
  constructor(x, y) {
    this.x = x;
    this.y = y;
  }

  // Vector addition: v1 + v2
  add(v) {
    return new Vector2(this.x + v.x, this.y + v.y);
  }

  // Vector subtraction: v1 - v2
  subtract(v) {
    return new Vector2(this.x - v.x, this.y - v.y);
  }

  // Scalar multiplication: k × v
  multiply(scalar) {
    return new Vector2(this.x * scalar, this.y * scalar);
  }

  // Vector length (magnitude)
  length() {
    return Math.sqrt(this.x * this.x + this.y * this.y);
  }

  // Normalize: unit vector in same direction
  normalize() {
    const len = this.length();
    return len > 0 ? new Vector2(this.x / len, this.y / len) : new Vector2(0, 0);
  }

  // Dot product: v1 · v2
  dot(v) {
    return this.x * v.x + this.y * v.y;
  }

  // Distance to another vector
  distanceTo(v) {
    return this.subtract(v).length();
  }

  // Angle to another vector
  angleTo(v) {
    return Math.atan2(v.y - this.y, v.x - this.x);
  }
}
```

### Mental Models for Vector Operations

**Addition:** "Head-to-tail" - place second vector's tail at first vector's head
```javascript
const position = new Vector2(100, 100);
const velocity = new Vector2(10, -5);
const newPosition = position.add(velocity);
// Move 10 right, 5 up
```

**Subtraction:** Vector from point A to point B
```javascript
const target = new Vector2(200, 150);
const current = new Vector2(100, 100);
const direction = target.subtract(current);
// Points from current to target
```

**Scalar Multiplication:** Scale the magnitude
```javascript
const velocity = new Vector2(3, 4); // Length: 5
const doubled = velocity.multiply(2); // Length: 10, same direction
```

### Dot Product - Measuring Alignment

```javascript
// Dot product: a · b = |a| × |b| × cos(θ)
// Where θ is angle between vectors

const a = new Vector2(1, 0);
const b = new Vector2(1, 1);
const dot = a.dot(b); // 1

// Applications:
// 1. If dot > 0: Vectors point in similar direction
// 2. If dot = 0: Vectors perpendicular
// 3. If dot < 0: Vectors point in opposite directions
```

**Projection:** How much of vector A is in direction of B
```javascript
function project(a, b) {
  const bNorm = b.normalize();
  const scalar = a.dot(bNorm);
  return bNorm.multiply(scalar);
}

// Example: Shadow on wall
const light = new Vector2(10, -5);
const wall = new Vector2(1, 0); // Horizontal wall
const shadow = project(light, wall); // (10, 0)
```

## Matrices

### 2D Transformation Matrix

In SVG, transformations are 3×3 matrices (homogeneous coordinates):

```
| a  c  e |   | x |   | ax + cy + e |
| b  d  f | × | y | = | bx + dy + f |
| 0  0  1 |   | 1 |   |      1      |
```

Stored as: `[a, b, c, d, e, f]`

### Matrix Class

```javascript
class Matrix {
  constructor(a, b, c, d, e, f) {
    this.a = a; // Scale X
    this.b = b; // Skew Y
    this.c = c; // Skew X
    this.d = d; // Scale Y
    this.e = e; // Translate X
    this.f = f; // Translate Y
  }

  // Identity matrix (no transformation)
  static identity() {
    return new Matrix(1, 0, 0, 1, 0, 0);
  }

  // Multiply two matrices (combine transformations)
  multiply(m) {
    return new Matrix(
      this.a * m.a + this.c * m.b,
      this.b * m.a + this.d * m.b,
      this.a * m.c + this.c * m.d,
      this.b * m.c + this.d * m.d,
      this.a * m.e + this.c * m.f + this.e,
      this.b * m.e + this.d * m.f + this.f
    );
  }

  // Transform a point
  transformPoint(x, y) {
    return {
      x: this.a * x + this.c * y + this.e,
      y: this.b * x + this.d * y + this.f
    };
  }

  // Inverse matrix (undo transformation)
  inverse() {
    const det = this.a * this.d - this.b * this.c;
    if (Math.abs(det) < 1e-10) return null; // Singular matrix

    return new Matrix(
      this.d / det,
      -this.b / det,
      -this.c / det,
      this.a / det,
      (this.c * this.f - this.d * this.e) / det,
      (this.b * this.e - this.a * this.f) / det
    );
  }

  // Decompose into scale, rotation, translation
  decompose() {
    const scaleX = Math.sqrt(this.a * this.a + this.b * this.b);
    const scaleY = Math.sqrt(this.c * this.c + this.d * this.d);
    const rotation = Math.atan2(this.b, this.a);

    return {
      scaleX,
      scaleY,
      rotation: rotation * 180 / Math.PI,
      translateX: this.e,
      translateY: this.f,
      skew: Math.atan2(this.c, this.d) - rotation
    };
  }

  // Convert to SVG transform attribute
  toSVG() {
    return `matrix(${this.a} ${this.b} ${this.c} ${this.d} ${this.e} ${this.f})`;
  }
}
```

### Common Transformation Matrices

**Translation:**
```javascript
Matrix.translate = (tx, ty) => new Matrix(1, 0, 0, 1, tx, ty);

// | 1  0  tx |
// | 0  1  ty |
// | 0  0  1  |
```

**Scale:**
```javascript
Matrix.scale = (sx, sy = sx) => new Matrix(sx, 0, 0, sy, 0, 0);

// | sx  0  0 |
// | 0  sy  0 |
// | 0   0  1 |
```

**Rotation:**
```javascript
Matrix.rotate = (angle) => {
  const c = Math.cos(angle);
  const s = Math.sin(angle);
  return new Matrix(c, s, -s, c, 0, 0);
};

// | cos  -sin  0 |
// | sin   cos  0 |
// |  0     0   1 |
```

**Skew X:**
```javascript
Matrix.skewX = (angle) => {
  const t = Math.tan(angle);
  return new Matrix(1, 0, t, 1, 0, 0);
};

// | 1  tan  0 |
// | 0   1   0 |
// | 0   0   1 |
```

**Skew Y:**
```javascript
Matrix.skewY = (angle) => {
  const t = Math.tan(angle);
  return new Matrix(1, t, 0, 1, 0, 0);
};

// | 1   0  0 |
// | tan 1  0 |
// | 0   0  1 |
```

## Combining Transformations

### Order Matters!

```javascript
// Rotate then translate
const m1 = Matrix.translate(100, 50).multiply(Matrix.rotate(Math.PI / 4));

// Translate then rotate (different result!)
const m2 = Matrix.rotate(Math.PI / 4).multiply(Matrix.translate(100, 50));
```

**Mental Model:** Read right-to-left (like function composition).

```javascript
// transform="translate(100, 50) rotate(45)"
// Means: First rotate(45), THEN translate(100, 50)

const result = Matrix.translate(100, 50).multiply(Matrix.rotate(45 * Math.PI / 180));
```

### Rotate Around Arbitrary Point

```javascript
function rotateAround(angle, cx, cy) {
  return Matrix.translate(cx, cy)
    .multiply(Matrix.rotate(angle))
    .multiply(Matrix.translate(-cx, -cy));
}

// Usage:
const matrix = rotateAround(Math.PI / 4, 100, 100);
```

### Scale from Center

```javascript
function scaleFrom(sx, sy, cx, cy) {
  return Matrix.translate(cx, cy)
    .multiply(Matrix.scale(sx, sy))
    .multiply(Matrix.translate(-cx, -cy));
}
```

## Practical Applications

### 1. Mouse Following

```javascript
function followMouse(element, speed = 0.1) {
  const position = new Vector2(200, 200);
  const velocity = new Vector2(0, 0);

  svg.addEventListener('mousemove', (e) => {
    const rect = svg.getBoundingClientRect();
    const mouse = new Vector2(
      e.clientX - rect.left,
      e.clientY - rect.top
    );

    const desired = mouse.subtract(position);
    const steer = desired.multiply(speed);
    velocity.x = steer.x;
    velocity.y = steer.y;
  });

  function update() {
    position.x += velocity.x;
    position.y += velocity.y;

    element.setAttribute('cx', position.x);
    element.setAttribute('cy', position.y);

    requestAnimationFrame(update);
  }

  update();
}
```

### 2. Boids (Flocking) Simulation

```javascript
class Boid {
  constructor(x, y) {
    this.position = new Vector2(x, y);
    this.velocity = new Vector2(Math.random() - 0.5, Math.random() - 0.5);
    this.acceleration = new Vector2(0, 0);
  }

  // Alignment: Steer towards average heading
  align(boids, radius) {
    let avg = new Vector2(0, 0);
    let count = 0;

    for (let other of boids) {
      const dist = this.position.distanceTo(other.position);
      if (other !== this && dist < radius) {
        avg = avg.add(other.velocity);
        count++;
      }
    }

    if (count > 0) {
      avg = avg.multiply(1 / count);
      avg = avg.normalize();
      return avg.subtract(this.velocity);
    }

    return new Vector2(0, 0);
  }

  // Cohesion: Steer towards average position
  cohesion(boids, radius) {
    let avg = new Vector2(0, 0);
    let count = 0;

    for (let other of boids) {
      const dist = this.position.distanceTo(other.position);
      if (other !== this && dist < radius) {
        avg = avg.add(other.position);
        count++;
      }
    }

    if (count > 0) {
      avg = avg.multiply(1 / count);
      return avg.subtract(this.position);
    }

    return new Vector2(0, 0);
  }

  // Separation: Avoid crowding
  separation(boids, radius) {
    let avg = new Vector2(0, 0);
    let count = 0;

    for (let other of boids) {
      const dist = this.position.distanceTo(other.position);
      if (other !== this && dist < radius && dist > 0) {
        const diff = this.position.subtract(other.position);
        avg = avg.add(diff.multiply(1 / dist));
        count++;
      }
    }

    if (count > 0) {
      avg = avg.multiply(1 / count);
    }

    return avg;
  }

  update(boids) {
    const alignment = this.align(boids, 50).multiply(0.05);
    const cohesion = this.cohesion(boids, 50).multiply(0.01);
    const separation = this.separation(boids, 25).multiply(0.05);

    this.acceleration = alignment.add(cohesion).add(separation);
    this.velocity = this.velocity.add(this.acceleration).multiply(0.95);
    this.position = this.position.add(this.velocity);

    // Wrap around edges
    if (this.position.x < 0) this.position.x = 800;
    if (this.position.x > 800) this.position.x = 0;
    if (this.position.y < 0) this.position.y = 600;
    if (this.position.y > 600) this.position.y = 0;
  }
}
```

### 3. Camera/Viewport Transformation

```javascript
class Camera {
  constructor(x, y, zoom = 1) {
    this.position = new Vector2(x, y);
    this.zoom = zoom;
  }

  getMatrix(viewportWidth, viewportHeight) {
    // Center viewport
    const centerTranslate = Matrix.translate(viewportWidth / 2, viewportHeight / 2);

    // Apply zoom
    const scale = Matrix.scale(this.zoom);

    // Apply camera position (negative to move world opposite direction)
    const cameraTranslate = Matrix.translate(-this.position.x, -this.position.y);

    return centerTranslate.multiply(scale).multiply(cameraTranslate);
  }

  // Convert screen coordinates to world coordinates
  screenToWorld(screenX, screenY, viewportWidth, viewportHeight) {
    const matrix = this.getMatrix(viewportWidth, viewportHeight);
    const inverse = matrix.inverse();
    return inverse.transformPoint(screenX, screenY);
  }

  // Convert world coordinates to screen coordinates
  worldToScreen(worldX, worldY, viewportWidth, viewportHeight) {
    const matrix = this.getMatrix(viewportWidth, viewportHeight);
    return matrix.transformPoint(worldX, worldY);
  }
}
```

### 4. Physics: Verlet Integration

```javascript
class VerletPoint {
  constructor(x, y, pinned = false) {
    this.position = new Vector2(x, y);
    this.oldPosition = new Vector2(x, y);
    this.acceleration = new Vector2(0, 0);
    this.pinned = pinned;
  }

  update(dt) {
    if (this.pinned) return;

    const velocity = this.position.subtract(this.oldPosition);
    this.oldPosition = this.position;

    this.position = this.position
      .add(velocity)
      .add(this.acceleration.multiply(dt * dt));

    this.acceleration = new Vector2(0, 0);
  }

  applyForce(force) {
    this.acceleration = this.acceleration.add(force);
  }
}

class VerletStick {
  constructor(p1, p2) {
    this.p1 = p1;
    this.p2 = p2;
    this.length = p1.position.distanceTo(p2.position);
  }

  constrain() {
    const delta = this.p2.position.subtract(this.p1.position);
    const currentLength = delta.length();
    const diff = (currentLength - this.length) / currentLength;

    const offset = delta.multiply(diff * 0.5);

    if (!this.p1.pinned) this.p1.position = this.p1.position.add(offset);
    if (!this.p2.pinned) this.p2.position = this.p2.position.subtract(offset);
  }
}
```

## Advanced Matrix Operations

### Determinant

```javascript
function determinant(matrix) {
  return matrix.a * matrix.d - matrix.b * matrix.c;
}

// If det = 0: Matrix is singular (non-invertible)
// If det > 0: Orientation preserved
// If det < 0: Orientation flipped (mirrored)
// |det| = area scale factor
```

### Eigenvalues and Eigenvectors (Conceptual)

**Eigenvector:** Direction that only gets scaled by transformation (not rotated)
**Eigenvalue:** Scale factor in that direction

```javascript
// For SVG transformations, useful for understanding:
// - Primary scaling directions
// - Symmetry axes
// - Principle components of deformation
```

## Exercises

1. Build a particle system with vector forces (gravity, wind, attraction)
2. Create a cloth simulation using Verlet integration
3. Make a steering behaviors demo (seek, flee, pursue, evade)
4. Build a camera system with pan and zoom
5. Create a vector field visualizer
6. Make a constraint-based rope/chain
7. Build a 2D collision detection system
8. Create morphing shapes using matrix interpolation

## Resources

### Videos
- [Essence of Linear Algebra - 3Blue1Brown](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)
- [Matrix Transformations - Khan Academy](https://www.khanacademy.org/math/linear-algebra/matrix-transformations)
- [Coding Math: Vectors](https://www.youtube.com/watch?v=x4B7-4xVRkA)

### Articles
- [Transformation Matrix - MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform)
- [Understanding Matrix Transforms](https://www.useragentman.com/blog/2011/01/07/css3-matrix-transform-for-the-mathematically-challenged/)

### Interactive Tools
- [Matrix Visualizer](http://matrixmultiplication.xyz/)
- [Linear Transformation Visualizer](https://www.geogebra.org/m/HYEMfcSp)

## Key Takeaways

1. Vectors represent positions and directions
2. Dot product measures alignment/projection
3. Matrices encode linear transformations
4. Matrix multiplication combines transformations (right-to-left)
5. Inverse matrix undoes transformation
6. Determinant = area scaling factor
7. Transform order matters: translate→rotate ≠ rotate→translate
8. Use vector math for physics and movement

## Next Steps
Continue to [10-parametric-equations.md](./10-parametric-equations.md) to learn about creating complex curves and paths.
