# SVG Basic Shapes

## Mental Model: Building Blocks

Think of SVG shapes like LEGO blocks:
- Each shape has specific properties that define its size and position
- Shapes can be combined to create complex graphics
- Understanding these primitives is essential before creating custom paths

## The Seven Basic Shapes

SVG provides seven primitive shapes. Master these before moving to complex paths.

### 1. Rectangle `<rect>`

The workhorse shape for boxes, bars, and backgrounds.

```xml
<rect x="10" y="10" width="100" height="50"
      fill="blue" stroke="black" stroke-width="2" />

<!-- Rounded corners -->
<rect x="10" y="80" width="100" height="50"
      rx="10" ry="5" fill="green" />

<!-- Circle-like corners (rx = ry = half of smaller dimension) -->
<rect x="10" y="150" width="100" height="50"
      rx="25" fill="red" />
```

**Attributes:**
- `x`, `y`: Top-left corner position
- `width`, `height`: Dimensions
- `rx`, `ry`: Corner radius (x and y axis)

**Mental Model:** Think of `rx` and `ry` as the radii of invisible ellipses at each corner.

**Corner Radius Formula:**
```
If rx > width/2, rx is clamped to width/2
If ry > height/2, ry is clamped to height/2
If only rx specified, ry = rx
```

### 2. Circle `<circle>`

Perfect circles, defined by center and radius.

```xml
<circle cx="100" cy="100" r="50" fill="purple" />

<!-- Semi-transparent circle -->
<circle cx="150" cy="100" r="40" fill="orange" opacity="0.5" />
```

**Attributes:**
- `cx`, `cy`: Center coordinates
- `r`: Radius

**Mental Model:** Pizza at a coordinate. Center point + how far the crust extends.

### 3. Ellipse `<ellipse>`

Stretched circles, perfect for ovals.

```xml
<ellipse cx="100" cy="100" rx="80" ry="40" fill="teal" />

<!-- Vertical ellipse -->
<ellipse cx="200" cy="100" rx="30" ry="70" fill="pink" />
```

**Attributes:**
- `cx`, `cy`: Center coordinates
- `rx`: Horizontal radius
- `ry`: Vertical radius

**Mental Model:** A circle that's been squashed or stretched along one or both axes.

**Math Connection:**
The ellipse equation: `(x-cx)²/rx² + (y-cy)²/ry² = 1`

### 4. Line `<line>`

Straight line between two points.

```xml
<line x1="10" y1="10" x2="200" y2="100"
      stroke="black" stroke-width="2" />

<!-- Dashed line -->
<line x1="10" y1="50" x2="200" y2="50"
      stroke="red" stroke-width="3"
      stroke-dasharray="5,5" />
```

**Attributes:**
- `x1`, `y1`: Start point
- `x2`, `y2`: End point

**Important:** Lines have no fill, only stroke!

**Mental Model:** Connect the dots. Two points determine a line.

**Math Connection:**
Line length: `√((x2-x1)² + (y2-y1)²)`
Angle: `atan2(y2-y1, x2-x1)`

### 5. Polyline `<polyline>`

Connected line segments (open path).

```xml
<polyline points="10,10 50,50 80,30 120,80 150,40"
          fill="none" stroke="blue" stroke-width="2" />

<!-- Filled polyline (creates unclosed shape) -->
<polyline points="200,10 250,50 280,30 320,80"
          fill="yellow" stroke="black" stroke-width="2" />
```

**Attributes:**
- `points`: Space or comma-separated list of x,y coordinates

**Mental Model:** Drawing without lifting your pen, but not closing the shape.

**Points Format:**
```xml
<!-- All these are valid -->
<polyline points="0,0 10,10 20,0" />
<polyline points="0 0 10 10 20 0" />
<polyline points="0 0, 10 10, 20 0" />
```

### 6. Polygon `<polygon>`

Connected line segments (closed path).

```xml
<!-- Triangle -->
<polygon points="100,10 150,90 50,90" fill="green" />

<!-- Pentagon -->
<polygon points="200,50 225,90 212,120 187,120 175,90"
         fill="orange" stroke="black" stroke-width="2" />

<!-- Star -->
<polygon points="300,10 310,40 340,40 315,60 325,90 300,70 275,90 285,60 260,40 290,40"
         fill="gold" stroke="red" stroke-width="2" />
```

**Attributes:**
- `points`: Same as polyline

**Mental Model:** Like polyline, but automatically connects last point back to first.

**Difference from Polyline:**
```xml
<!-- Polyline: open -->
<polyline points="0,0 100,0 100,100 0,100" fill="red" />
<!-- Missing the connection from (0,100) to (0,0) -->

<!-- Polygon: closed -->
<polygon points="0,0 100,0 100,100 0,100" fill="blue" />
<!-- Automatically connects back to start -->
```

### 7. Path `<path>`

The most powerful shape - can create anything. (Covered in depth in next chapter)

```xml
<!-- Simple line (same as <line>) -->
<path d="M 10 10 L 100 100" stroke="black" />

<!-- Curve -->
<path d="M 10 80 Q 52.5 10, 95 80" fill="none" stroke="red" />
```

## Creating Regular Polygons with Math

### Formula for Regular Polygon Points

```javascript
function regularPolygon(sides, centerX, centerY, radius, rotation = 0) {
  const points = [];
  const angleStep = (Math.PI * 2) / sides;

  for (let i = 0; i < sides; i++) {
    const angle = angleStep * i + rotation;
    const x = centerX + radius * Math.cos(angle);
    const y = centerY + radius * Math.sin(angle);
    points.push(`${x},${y}`);
  }

  return points.join(' ');
}

// Pentagon
const pentagon = regularPolygon(5, 100, 100, 50, -Math.PI / 2);
// <polygon points="100,50 145,69 131,119 69,119 55,69" />

// Hexagon
const hexagon = regularPolygon(6, 100, 100, 50, 0);
```

### Creating a Star

```javascript
function star(points, centerX, centerY, outerRadius, innerRadius) {
  const coords = [];
  const angleStep = Math.PI / points;

  for (let i = 0; i < points * 2; i++) {
    const radius = i % 2 === 0 ? outerRadius : innerRadius;
    const angle = angleStep * i - Math.PI / 2;
    const x = centerX + radius * Math.cos(angle);
    const y = centerY + radius * Math.sin(angle);
    coords.push(`${x},${y}`);
  }

  return coords.join(' ');
}

// 5-pointed star
const starPoints = star(5, 100, 100, 50, 20);
```

## Shape Comparison Table

| Shape | When to Use | Key Feature | Can't Do |
|-------|-------------|-------------|----------|
| `<rect>` | Boxes, bars, borders | Rounded corners | Unequal corner radii per corner |
| `<circle>` | Dots, wheels, buttons | Perfect symmetry | Oval shapes |
| `<ellipse>` | Ovals, stretched circles | Two radii | Rotated ovals* |
| `<line>` | Connectors, axes, rules | Simplest stroke | Fill (has no area) |
| `<polyline>` | Charts, signatures, open paths | Multi-segment | Auto-close |
| `<polygon>` | Triangles, stars, custom shapes | Auto-closes | Curves |
| `<path>` | Everything else | Ultimate flexibility | Nothing! |

*Use `<ellipse>` with `transform="rotate()"` for rotated ovals

## Common Patterns and Techniques

### Pattern 1: Concentric Circles (Bullseye)
```xml
<svg viewBox="0 0 200 200">
  <circle cx="100" cy="100" r="80" fill="red" />
  <circle cx="100" cy="100" r="60" fill="white" />
  <circle cx="100" cy="100" r="40" fill="red" />
  <circle cx="100" cy="100" r="20" fill="white" />
</svg>
```

### Pattern 2: Grid with Rectangles
```xml
<svg viewBox="0 0 300 300">
  <g id="grid">
    <!-- Use JavaScript or templating to generate -->
    <rect x="0" y="0" width="50" height="50" fill="lightgray" stroke="white" />
    <rect x="50" y="0" width="50" height="50" fill="darkgray" stroke="white" />
    <!-- ... repeat pattern ... -->
  </g>
</svg>
```

```javascript
// Generate grid programmatically
const svg = document.querySelector('svg');
const gridSize = 50;
const rows = 6, cols = 6;

for (let row = 0; row < rows; row++) {
  for (let col = 0; col < cols; col++) {
    const rect = document.createElementNS('http://www.w3.org/2000/svg', 'rect');
    rect.setAttribute('x', col * gridSize);
    rect.setAttribute('y', row * gridSize);
    rect.setAttribute('width', gridSize);
    rect.setAttribute('height', gridSize);
    rect.setAttribute('fill', (row + col) % 2 ? 'lightgray' : 'darkgray');
    svg.appendChild(rect);
  }
}
```

### Pattern 3: Pie Chart with Paths (Preview)
```xml
<!-- Using path for complex shapes - we'll learn this syntax later -->
<svg viewBox="0 0 200 200">
  <path d="M 100,100 L 100,20 A 80,80 0 0,1 180,100 Z" fill="red" />
  <path d="M 100,100 L 180,100 A 80,80 0 0,1 100,180 Z" fill="blue" />
  <path d="M 100,100 L 100,180 A 80,80 0 0,1 20,100 Z" fill="green" />
  <path d="M 100,100 L 20,100 A 80,80 0 0,1 100,20 Z" fill="yellow" />
</svg>
```

### Pattern 4: Progress Ring
```xml
<svg viewBox="0 0 200 200">
  <!-- Background ring -->
  <circle cx="100" cy="100" r="80"
          fill="none" stroke="lightgray" stroke-width="20" />

  <!-- Progress ring (75% complete) -->
  <circle cx="100" cy="100" r="80"
          fill="none" stroke="blue" stroke-width="20"
          stroke-dasharray="377 503"
          transform="rotate(-90 100 100)" />
  <!--
    Circumference = 2πr = 2π(80) ≈ 503
    75% of 503 ≈ 377
  -->
</svg>
```

## Practical Examples

### Example 1: Traffic Light
```xml
<svg viewBox="0 0 100 300">
  <!-- Housing -->
  <rect x="25" y="0" width="50" height="300" rx="10" fill="black" />

  <!-- Lights -->
  <circle cx="50" cy="50" r="20" fill="red" />
  <circle cx="50" cy="150" r="20" fill="yellow" opacity="0.3" />
  <circle cx="50" cy="250" r="20" fill="green" opacity="0.3" />
</svg>
```

### Example 2: Bar Chart
```xml
<svg viewBox="0 0 400 300">
  <!-- Axes -->
  <line x1="50" y1="250" x2="350" y2="250" stroke="black" stroke-width="2" />
  <line x1="50" y1="250" x2="50" y2="50" stroke="black" stroke-width="2" />

  <!-- Bars -->
  <rect x="80" y="150" width="40" height="100" fill="steelblue" />
  <rect x="150" y="100" width="40" height="150" fill="steelblue" />
  <rect x="220" y="180" width="40" height="70" fill="steelblue" />
  <rect x="290" y="120" width="40" height="130" fill="steelblue" />
</svg>
```

### Example 3: Simple Face
```xml
<svg viewBox="0 0 200 200">
  <!-- Face -->
  <circle cx="100" cy="100" r="80" fill="yellow" stroke="orange" stroke-width="3" />

  <!-- Eyes -->
  <circle cx="75" cy="85" r="8" fill="black" />
  <circle cx="125" cy="85" r="8" fill="black" />

  <!-- Smile (using path - preview) -->
  <path d="M 70 120 Q 100 140 130 120"
        fill="none" stroke="black" stroke-width="3" stroke-linecap="round" />
</svg>
```

### Example 4: Loading Spinner (Static)
```xml
<svg viewBox="0 0 100 100">
  <!-- We'll animate this later! -->
  <circle cx="50" cy="50" r="40"
          fill="none" stroke="lightgray" stroke-width="8" />
  <circle cx="50" cy="50" r="40"
          fill="none" stroke="blue" stroke-width="8"
          stroke-dasharray="63 189"
          stroke-linecap="round" />
  <!-- Quarter of circumference (2πr/4) ≈ 63 -->
</svg>
```

## Performance Considerations

### Shape Complexity
```
Render Cost (Low to High):
<rect> < <circle> < <ellipse> < <polygon> < <path>
```

### Optimization Tips
1. **Use simplest shape possible**: Don't use `<path>` when `<rect>` will do
2. **Reduce points**: For polygons/polylines, use minimum points needed
3. **Reuse with `<use>`**: Define once, reference many times
4. **Group similar shapes**: Use `<g>` to apply common attributes

## Debugging and Inspection

### Visualize Shape Centers
```xml
<svg viewBox="0 0 200 200">
  <circle cx="100" cy="100" r="50" fill="blue" opacity="0.5" />

  <!-- Debug: Show center point -->
  <circle cx="100" cy="100" r="2" fill="red" />
  <text x="105" y="105" font-size="12">cx,cy</text>
</svg>
```

### Bounding Box
```javascript
const shape = document.querySelector('circle');
const bbox = shape.getBBox();
console.log(bbox); // {x, y, width, height}

// Draw bounding box for debugging
const rect = document.createElementNS('http://www.w3.org/2000/svg', 'rect');
rect.setAttribute('x', bbox.x);
rect.setAttribute('y', bbox.y);
rect.setAttribute('width', bbox.width);
rect.setAttribute('height', bbox.height);
rect.setAttribute('fill', 'none');
rect.setAttribute('stroke', 'red');
```

## Exercises

1. **Shape Collection**: Create one example of each shape type in a single SVG

2. **House Icon**: Build a simple house using only rect, polygon, and circle

3. **Regular Polygons**: Write a function to generate 3-12 sided regular polygons

4. **Olympic Rings**: Recreate the Olympic rings using circles

5. **Pattern Generator**: Create a function that generates a repeating geometric pattern

6. **Chart Builder**: Build a simple bar chart from an array of numbers

## Resources

### Videos
- [SVG Basic Shapes Tutorial - Web Dev Simplified](https://www.youtube.com/watch?v=HxfBsnNwABc)
- [Drawing with SVG - Fireship](https://www.youtube.com/watch?v=kBT90nwUb_o)
- [SVG Tutorial for Beginners - freeCodeCamp](https://www.youtube.com/watch?v=kJT0O69HArY)

### Articles
- [SVG Basic Shapes - MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Basic_Shapes)
- [A Complete Guide to SVG - CSS-Tricks](https://css-tricks.com/lodge/svg/)
- [SVG Shapes - W3Schools](https://www.w3schools.com/graphics/svg_intro.asp)

### Interactive Tools
- [SVG Shape Generator](https://www.rapidtables.com/web/tools/svg-generator.html)
- [SVG Editor - Boxy SVG](https://boxy-svg.com/)
- [CodePen - SVG Shapes](https://codepen.io/search/pens?q=svg+shapes)

## Key Takeaways

1. Seven basic shapes: rect, circle, ellipse, line, polyline, polygon, path
2. Each shape has specific attributes for position and dimensions
3. Lines have no fill, only stroke
4. Polygons auto-close, polylines don't
5. Use the simplest shape for best performance
6. Regular polygons can be generated with trigonometry
7. Path is the most powerful but most complex shape
8. Combine simple shapes to create complex graphics

## Next Steps
Continue to [03-svg-paths-and-bezier-curves.md](./03-svg-paths-and-bezier-curves.md) to master the most powerful SVG shape: paths.
