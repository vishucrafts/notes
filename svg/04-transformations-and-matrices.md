# Transformations and Matrices

## Mental Model: Layers of Transformation

Think of transformations like transparent sheets stacked on top of each other:
- Each transformation is a new sheet that modifies how you see elements through it
- Multiple transformations combine (multiply) to create the final view
- Order matters - rotating then moving ≠ moving then rotating

## Basic Transformations

### Translate (Move)

**Syntax:** `transform="translate(x [y])"`

If `y` is omitted, it defaults to 0.

```xml
<!-- Move 50 pixels right, 30 pixels down -->
<rect x="0" y="0" width="40" height="40"
      fill="red" transform="translate(50, 30)" />

<!-- Same as positioning at x="50" y="30" -->
<rect x="50" y="30" width="40" height="40" fill="blue" opacity="0.5" />
```

**Mental Model:** Pick up the shape and place it elsewhere on the canvas.

**When to Use:**
- Moving shapes without changing their internal coordinates
- Centering elements
- Animation (continuous movement)

### Scale

**Syntax:** `transform="scale(x [y])"`

If `y` is omitted, uniform scaling (x = y).

```xml
<!-- Scale 2x (double size) -->
<rect x="10" y="10" width="40" height="40"
      fill="green" transform="scale(2)" />
<!-- Results in 80x80 rect at position 20,20 -->

<!-- Non-uniform scaling (stretch) -->
<rect x="100" y="10" width="40" height="40"
      fill="purple" transform="scale(1.5, 0.5)" />
```

**Critical Understanding:** Scale affects EVERYTHING, including position!

```xml
<!-- Position is also scaled! -->
<rect x="50" y="50" width="20" height="20"
      fill="red" transform="scale(2)" />
<!-- Actual position: (100, 100), size: (40, 40) -->
```

**Mental Model:** Zooming in/out from the origin (0,0), not from the shape's center.

**The Transform-Origin Problem:**
```xml
<!-- Wrong: Scales from top-left origin -->
<rect x="100" y="100" width="40" height="40"
      fill="red" transform="scale(2)" />
<!-- Shape moves to (200,200)! -->

<!-- Right: Translate to origin, scale, translate back -->
<rect x="100" y="100" width="40" height="40"
      fill="blue" transform="translate(100,100) scale(2) translate(-100,-100)" />
<!-- Alternative: -->
<rect x="100" y="100" width="40" height="40"
      fill="green" transform="translate(100,100) scale(2) translate(-20,-20)" />
```

### Rotate

**Syntax:**
- `transform="rotate(angle)"`
- `transform="rotate(angle cx cy)"`

Angle in degrees. If `cx cy` provided, rotates around that point.

```xml
<!-- Rotate 45° around origin (0,0) -->
<rect x="50" y="50" width="40" height="40"
      fill="red" transform="rotate(45)" />

<!-- Rotate around center of rectangle -->
<rect x="50" y="50" width="40" height="40"
      fill="blue" transform="rotate(45 70 70)" />
<!-- 70 = 50 + 40/2 (center point) -->
```

**Mental Model:** Pin the shape at a point and spin it.

**Conversion:**
- Degrees to radians: `radians = degrees × π / 180`
- Radians to degrees: `degrees = radians × 180 / π`

### SkewX and SkewY

**Syntax:**
- `transform="skewX(angle)"`
- `transform="skewY(angle)"`

```xml
<!-- Skew horizontally -->
<rect x="10" y="10" width="40" height="40"
      fill="orange" transform="skewX(20)" />

<!-- Skew vertically -->
<rect x="70" y="10" width="40" height="40"
      fill="pink" transform="skewY(20)" />
```

**Mental Model:** Push the top/side of a shape while keeping the bottom/other side fixed.

**The Math:**
- `skewX(a)`: Move x-coordinate by `y × tan(a)`
- `skewY(a)`: Move y-coordinate by `x × tan(a)`

## Combining Transformations

### Order Matters!

```xml
<!-- Translate then rotate -->
<rect width="40" height="40" fill="red"
      transform="translate(100,50) rotate(45)" />

<!-- Rotate then translate -->
<rect width="40" height="40" fill="blue"
      transform="rotate(45) translate(100,50)" />
<!-- These produce DIFFERENT results! -->
```

**Mental Model:** Read transformations right-to-left (like function composition).

```
transform="translate(100,50) rotate(45)"
1. First: rotate(45)
2. Then: translate(100,50) in the rotated coordinate system
```

### Common Patterns

**Pattern 1: Rotate Around Center**
```xml
<rect x="50" y="50" width="40" height="40" fill="red"
      transform="translate(70,70) rotate(45) translate(-70,-70)" />
<!-- Or use the shorthand: -->
<rect x="50" y="50" width="40" height="40" fill="blue"
      transform="rotate(45 70 70)" />
```

**Pattern 2: Scale from Center**
```xml
<rect x="50" y="50" width="40" height="40" fill="green"
      transform="translate(70,70) scale(2) translate(-70,-70)" />
```

**Pattern 3: Create a "Local" Coordinate System**
```xml
<!-- Move to position, then work in local coordinates -->
<g transform="translate(200,100) rotate(30)">
  <!-- Everything here is in a rotated coordinate system -->
  <circle cx="0" cy="0" r="20" fill="red" />
  <rect x="-10" y="30" width="20" height="40" fill="blue" />
</g>
```

## Transformation Matrices

### The Ultimate Power: Matrix Transform

**Syntax:** `transform="matrix(a b c d e f)"`

All transformations can be expressed as a 3x3 matrix:

```
| a  c  e |   | x |   | ax + cy + e |
| b  d  f | × | y | = | bx + dy + f |
| 0  0  1 |   | 1 |   |      1      |
```

**Matrix Components:**
- `a`: Horizontal scaling
- `b`: Vertical skewing
- `c`: Horizontal skewing
- `d`: Vertical scaling
- `e`: Horizontal translation
- `f`: Vertical translation

### Identity Matrix (No Transform)
```xml
<rect transform="matrix(1 0 0 1 0 0)" />
<!-- a=1, b=0, c=0, d=1, e=0, f=0 -->
```

### Translation Matrix
```
translate(tx, ty) = matrix(1, 0, 0, 1, tx, ty)
```

```xml
<rect transform="translate(50, 30)" />
<!-- Same as: -->
<rect transform="matrix(1 0 0 1 50 30)" />
```

### Scale Matrix
```
scale(sx, sy) = matrix(sx, 0, 0, sy, 0, 0)
```

```xml
<rect transform="scale(2, 3)" />
<!-- Same as: -->
<rect transform="matrix(2 0 0 3 0 0)" />
```

### Rotation Matrix
```
rotate(θ) = matrix(cos(θ), sin(θ), -sin(θ), cos(θ), 0, 0)
```

```javascript
function rotateMatrix(degrees) {
  const radians = degrees * Math.PI / 180;
  const cos = Math.cos(radians);
  const sin = Math.sin(radians);
  return `matrix(${cos} ${sin} ${-sin} ${cos} 0 0)`;
}

// 45° rotation
// matrix(0.707 0.707 -0.707 0.707 0 0)
```

### SkewX Matrix
```
skewX(θ) = matrix(1, 0, tan(θ), 1, 0, 0)
```

### SkewY Matrix
```
skewY(θ) = matrix(1, tan(θ), 0, 1, 0, 0)
```

## Matrix Multiplication (Combining Transforms)

When you combine transformations, matrices multiply:

```javascript
function multiplyMatrices(m1, m2) {
  // m = [a, b, c, d, e, f]
  return [
    m1[0]*m2[0] + m1[2]*m2[1],                    // a
    m1[1]*m2[0] + m1[3]*m2[1],                    // b
    m1[0]*m2[2] + m1[2]*m2[3],                    // c
    m1[1]*m2[2] + m1[3]*m2[3],                    // d
    m1[0]*m2[4] + m1[2]*m2[5] + m1[4],           // e
    m1[1]*m2[4] + m1[3]*m2[5] + m1[5]            // f
  ];
}

// Example: translate(50, 30) then rotate(45°)
const translate = [1, 0, 0, 1, 50, 30];
const rotate = [0.707, 0.707, -0.707, 0.707, 0, 0];
const combined = multiplyMatrices(translate, rotate);
```

**Mental Model:** Each transformation is a lens. Stacking lenses = multiplying their effects.

## Getting Transformation Matrices in JavaScript

```javascript
const element = document.querySelector('rect');

// Get Current Transformation Matrix (CTM)
const matrix = element.getCTM();
console.log(matrix);
// DOMMatrix {a, b, c, d, e, f, ...}

// Transform a point
const point = svg.createSVGPoint();
point.x = 10;
point.y = 20;
const transformedPoint = point.matrixTransform(matrix);
```

## Practical Examples

### Example 1: Clock Hand

```xml
<svg viewBox="0 0 200 200">
  <!-- Clock face -->
  <circle cx="100" cy="100" r="90" fill="white" stroke="black" stroke-width="2" />

  <!-- Hour hand (rotates) -->
  <line x1="100" y1="100" x2="100" y2="50"
        stroke="black" stroke-width="4" stroke-linecap="round"
        transform="rotate(90 100 100)" />

  <!-- Minute hand (rotates faster) -->
  <line x1="100" y1="100" x2="100" y2="30"
        stroke="black" stroke-width="2" stroke-linecap="round"
        transform="rotate(180 100 100)" />

  <!-- Center dot -->
  <circle cx="100" cy="100" r="5" fill="black" />
</svg>
```

```javascript
// Animate clock hands
function updateClock() {
  const now = new Date();
  const hours = now.getHours() % 12;
  const minutes = now.getMinutes();
  const seconds = now.getSeconds();

  const hourAngle = (hours * 30) + (minutes * 0.5); // 30° per hour
  const minuteAngle = minutes * 6; // 6° per minute

  hourHand.setAttribute('transform', `rotate(${hourAngle} 100 100)`);
  minuteHand.setAttribute('transform', `rotate(${minuteAngle} 100 100)`);
}
```

### Example 2: Spiral Pattern

```javascript
const svg = document.querySelector('svg');
const numCircles = 50;

for (let i = 0; i < numCircles; i++) {
  const angle = i * 137.5; // Golden angle
  const distance = i * 3;
  const size = 5;

  const circle = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
  circle.setAttribute('cx', 0);
  circle.setAttribute('cy', 0);
  circle.setAttribute('r', size);
  circle.setAttribute('fill', `hsl(${i * 7}, 70%, 50%)`);
  circle.setAttribute('transform', `translate(200,200) rotate(${angle}) translate(${distance},0)`);

  svg.appendChild(circle);
}
```

### Example 3: Radial Menu

```javascript
function createRadialMenu(items, radius) {
  const svg = document.querySelector('svg');
  const angleStep = (2 * Math.PI) / items.length;

  items.forEach((item, i) => {
    const angle = angleStep * i - Math.PI / 2; // Start at top
    const x = Math.cos(angle) * radius;
    const y = Math.sin(angle) * radius;

    const g = document.createElementNS('http://www.w3.org/2000/svg', 'g');
    g.setAttribute('transform', `translate(${200 + x}, ${200 + y})`);

    // Button
    const circle = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
    circle.setAttribute('r', 30);
    circle.setAttribute('fill', 'steelblue');

    // Label
    const text = document.createElementNS('http://www.w3.org/2000/svg', 'text');
    text.setAttribute('text-anchor', 'middle');
    text.setAttribute('dy', '0.3em');
    text.setAttribute('fill', 'white');
    text.textContent = item;

    g.appendChild(circle);
    g.appendChild(text);
    svg.appendChild(g);
  });
}

createRadialMenu(['Home', 'Profile', 'Settings', 'Help', 'Logout'], 100);
```

### Example 4: Perspective Transform (Fake 3D)

```xml
<!-- Isometric projection using skew and scale -->
<g transform="scale(1, 0.866) rotate(-45)">
  <!-- Cube faces -->
  <rect x="0" y="0" width="100" height="100" fill="red" />
  <rect x="100" y="0" width="100" height="100" fill="darkred"
        transform="skewY(30)" />
  <rect x="0" y="0" width="100" height="100" fill="firebrick"
        transform="skewX(30)" />
</g>
```

## Transform Origin in CSS (Modern Browsers)

SVG now supports CSS `transform-origin`:

```css
.my-rect {
  transform: rotate(45deg);
  transform-origin: center; /* or 50% 50% */
}
```

```xml
<rect class="my-rect" x="50" y="50" width="40" height="40" fill="red" />
```

**Origin Values:**
- `center` = `50% 50%`
- `top left` = `0% 0%`
- `bottom right` = `100% 100%`
- Absolute: `100px 50px`

## Transformation Performance Tips

1. **Use `transform` instead of `x`/`y` for animations**
   ```javascript
   // Slow (triggers layout)
   element.setAttribute('x', newX);

   // Fast (uses compositing)
   element.style.transform = `translateX(${newX}px)`;
   ```

2. **Group static transforms**
   ```xml
   <!-- Better -->
   <g transform="translate(100,100) rotate(45)">
     <rect x="0" y="0" width="50" height="50" />
     <circle cx="25" cy="25" r="10" />
   </g>
   ```

3. **Use CSS transforms for animations**
   ```css
   @keyframes spin {
     from { transform: rotate(0deg); }
     to { transform: rotate(360deg); }
   }

   .spinner { animation: spin 2s linear infinite; }
   ```

## Debugging Transformations

### Visualize Coordinate System

```xml
<g id="debug-axes" transform="translate(100,100) rotate(45)">
  <!-- X-axis (red) -->
  <line x1="0" y1="0" x2="50" y2="0" stroke="red" stroke-width="2" />
  <polygon points="50,0 45,-3 45,3" fill="red" />

  <!-- Y-axis (green) -->
  <line x1="0" y1="0" x2="0" y2="50" stroke="green" stroke-width="2" />
  <polygon points="0,50 -3,45 3,45" fill="green" />

  <!-- Origin -->
  <circle cx="0" cy="0" r="3" fill="blue" />
</g>
```

### Log Transformation Matrix

```javascript
function logTransform(element) {
  const matrix = element.getCTM();
  console.log(`
    Matrix: [${matrix.a.toFixed(3)}, ${matrix.b.toFixed(3)},
             ${matrix.c.toFixed(3)}, ${matrix.d.toFixed(3)},
             ${matrix.e.toFixed(3)}, ${matrix.f.toFixed(3)}]
  `);

  // Decompose matrix
  const scaleX = Math.sqrt(matrix.a * matrix.a + matrix.b * matrix.b);
  const scaleY = Math.sqrt(matrix.c * matrix.c + matrix.d * matrix.d);
  const rotation = Math.atan2(matrix.b, matrix.a) * 180 / Math.PI;

  console.log(`
    Scale: (${scaleX.toFixed(2)}, ${scaleY.toFixed(2)})
    Rotation: ${rotation.toFixed(2)}°
    Translation: (${matrix.e.toFixed(2)}, ${matrix.f.toFixed(2)})
  `);
}
```

## Exercises

1. **Solar System**: Create orbiting planets using nested rotation transforms

2. **Kaleidoscope**: Use rotational symmetry (multiple rotated copies) to create patterns

3. **Matrix Calculator**: Build a tool that visualizes matrix multiplication

4. **Transform Decomposition**: Write code to extract scale, rotation, and translation from any matrix

5. **Perspective Grid**: Create a grid that appears to recede into the distance

6. **Interactive Transform**: Make an element draggable, rotatable, and scalable

## Resources

### Videos
- [Linear Transformations - 3Blue1Brown](https://www.youtube.com/watch?v=kYB8IZa5AuE)
- [Matrix Multiplication - Khan Academy](https://www.youtube.com/watch?v=OMA2Mwo0aZg)
- [SVG Transforms Explained - Kevin Powell](https://www.youtube.com/watch?v=Aif5KXjO6SE)

### Articles
- [Understanding SVG Transforms - MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform)
- [Transform Matrix - CSS-Tricks](https://css-tricks.com/transforms-on-svg-elements/)
- [Matrix Construction Kit](http://www.useragentman.com/matrix/)

### Interactive Tools
- [Matrix Transform Visualizer](https://meyerweb.com/eric/tools/matrix/)
- [Transform Playground](https://www.stefanjudis.com/blog/understanding-svg-transform-origin/)

## Key Takeaways

1. Transformations modify the coordinate system, not just the element
2. Order matters: A→B ≠ B→A
3. All transforms can be expressed as matrices
4. Scale and rotate from origin (0,0) unless specified otherwise
5. Use `translate` to move transform origin
6. Matrix multiplication combines transformations
7. CSS `transform-origin` simplifies center-based transforms
8. Use transforms for smooth animations (GPU accelerated)

## Next Steps
Continue to [05-fills-strokes-gradients-patterns.md](./05-fills-strokes-gradients-patterns.md) to learn about styling your transformed shapes.
