# Coordinate Systems and ViewBox

## Mental Model: The Canvas and the Camera

Think of SVG like filmmaking:
- **The Canvas** (`width` and `height`): The size of your screen/frame - how much physical space the SVG takes up in the browser
- **The ViewBox**: Your camera's lens - what portion of the infinite SVG coordinate space you're looking at
- **The Coordinate System**: The infinite grid where you place your shapes

### The Key Insight
SVG separates **presentation size** (how big it appears) from **coordinate space** (where things are positioned). This is what makes SVG truly scalable.

## SVG Coordinate System

### Default Behavior
```xml
<svg width="200" height="200">
  <circle cx="100" cy="100" r="50" fill="blue" />
</svg>
```

- Origin (0,0) is at top-left
- X-axis increases to the right
- Y-axis increases downward (opposite of mathematical convention!)
- Units are in pixels by default (but can be em, rem, %, etc.)

### Mental Model: The Infinite Grid
Imagine an infinite piece of graph paper. When you create an SVG, you're:
1. Deciding which portion of that paper to look at (viewBox)
2. Deciding how big to display it (width/height)

## The ViewBox Attribute

### Syntax
```xml
viewBox="min-x min-y width height"
```

### Example: Understanding the Mapping
```xml
<!-- Case 1: Direct 1:1 mapping -->
<svg width="200" height="200" viewBox="0 0 200 200">
  <circle cx="100" cy="100" r="50" fill="red" />
</svg>

<!-- Case 2: Zoomed in (2x magnification) -->
<svg width="200" height="200" viewBox="0 0 100 100">
  <circle cx="50" cy="50" r="25" fill="blue" />
</svg>

<!-- Case 3: Zoomed out (showing more area) -->
<svg width="200" height="200" viewBox="0 0 400 400">
  <circle cx="200" cy="200" r="100" fill="green" />
</svg>

<!-- Case 4: Offset origin (panning) -->
<svg width="200" height="200" viewBox="100 100 200 200">
  <circle cx="200" cy="200" r="50" fill="purple" />
</svg>
```

### Mental Model: The Window Analogy
- `viewBox="0 0 100 100"`: Your window starts at position (0,0) and shows a 100x100 area
- If your SVG canvas is 200x200, you're displaying that 100x100 area scaled up 2x
- It's like zooming in 2x on a map

## The Math Behind ViewBox Scaling

### Scaling Factor Formula
```
scaleX = svgWidth / viewBoxWidth
scaleY = svgHeight / viewBoxHeight
```

### Translation Formula
```
translateX = -viewBoxMinX * scaleX
translateY = -viewBoxMinY * scaleY
```

### Example Calculation
```xml
<svg width="400" height="300" viewBox="50 50 200 150">
```

```
scaleX = 400 / 200 = 2
scaleY = 300 / 150 = 2
translateX = -50 * 2 = -100
translateY = -50 * 2 = -100
```

This is equivalent to:
```css
transform: translate(-100px, -100px) scale(2, 2);
```

## PreserveAspectRatio

Controls what happens when viewBox aspect ratio doesn't match SVG aspect ratio.

### Syntax
```
preserveAspectRatio="<align> <meetOrSlice>"
```

### Align Values (9 positions)
```
xMinYMin  |  xMid YMin  |  xMax YMin
xMin YMid  |  xMid YMid  |  xMax YMid
xMin YMax  |  xMid YMax  |  xMax YMax
```

### Meet vs Slice
- **meet** (default): Scale to fit entirely (like CSS `contain`)
- **slice**: Scale to fill entirely (like CSS `cover`)

### Examples
```xml
<!-- Fit to container, centered (default) -->
<svg width="400" height="200" viewBox="0 0 100 100"
     preserveAspectRatio="xMidYMid meet">
  <circle cx="50" cy="50" r="40" fill="blue" />
</svg>

<!-- Fill container, centered (may crop) -->
<svg width="400" height="200" viewBox="0 0 100 100"
     preserveAspectRatio="xMidYMid slice">
  <circle cx="50" cy="50" r="40" fill="red" />
</svg>

<!-- Align to top-left, fit -->
<svg width="400" height="200" viewBox="0 0 100 100"
     preserveAspectRatio="xMinYMin meet">
  <circle cx="50" cy="50" r="40" fill="green" />
</svg>

<!-- Disable aspect ratio preservation (stretch) -->
<svg width="400" height="200" viewBox="0 0 100 100"
     preserveAspectRatio="none">
  <circle cx="50" cy="50" r="40" fill="purple" />
</svg>
```

## Nested Coordinate Systems

Each `<svg>` element establishes its own coordinate system!

```xml
<svg width="400" height="400" viewBox="0 0 400 400">
  <!-- Outer coordinate system -->
  <rect x="0" y="0" width="400" height="400" fill="lightgray" />

  <!-- Nested SVG with its own coordinate system -->
  <svg x="100" y="100" width="200" height="200" viewBox="0 0 100 100">
    <!-- This circle's cx/cy are relative to the nested SVG's viewBox -->
    <circle cx="50" cy="50" r="40" fill="blue" />
  </svg>
</svg>
```

## Practical Use Cases

### 1. Responsive SVG (Fluid)
```xml
<!-- Takes full width of container, maintains aspect ratio -->
<svg width="100%" height="100%" viewBox="0 0 800 600"
     preserveAspectRatio="xMidYMid meet">
  <!-- Your content here -->
</svg>
```

### 2. Icon System (Fixed ViewBox)
```xml
<!-- Always use same viewBox for consistent icon system -->
<svg width="24" height="24" viewBox="0 0 24 24">
  <path d="M12 2L2 7v10c0 5.5 3.8 10.7 10 12 6.2-1.3 10-6.5 10-12V7l-10-5z"/>
</svg>
```

### 3. Zoom and Pan
```javascript
// Dynamically adjust viewBox to zoom/pan
const svg = document.querySelector('svg');
let zoom = 1;
let panX = 0, panY = 0;

function updateViewBox() {
  const width = 800 / zoom;
  const height = 600 / zoom;
  svg.setAttribute('viewBox', `${panX} ${panY} ${width} ${height}`);
}
```

### 4. Chart with Margins
```xml
<!-- ViewBox creates margins automatically -->
<svg width="600" height="400" viewBox="-50 -50 700 500">
  <!-- Drawing area is 0,0 to 600,400 -->
  <!-- But we have 50px margin on all sides -->
  <rect x="0" y="0" width="600" height="400" fill="none" stroke="black" />
</svg>
```

## Common Patterns and Tricks

### Pattern 1: Centered Origin (Cartesian-like)
```xml
<!-- Origin at center, x: -100 to 100, y: -100 to 100 -->
<svg width="400" height="400" viewBox="-100 -100 200 200">
  <circle cx="0" cy="0" r="50" fill="red" />
  <!-- Much easier for symmetric shapes! -->
</svg>
```

### Pattern 2: Percentage-Based Coordinates
```xml
<!-- Work in 0-100 range, scales to any size -->
<svg width="800" height="600" viewBox="0 0 100 100">
  <circle cx="50" cy="50" r="25" fill="blue" />
  <!-- 50,50 is always center regardless of actual size -->
</svg>
```

### Pattern 3: High-Precision Drawing
```xml
<!-- Use large viewBox for sub-pixel precision -->
<svg width="100" height="100" viewBox="0 0 10000 10000">
  <circle cx="5000" cy="5000" r="2500.5" />
  <!-- Can position things with 0.01px precision -->
</svg>
```

## Debugging Tips

### Visualize the ViewBox
```xml
<svg width="400" height="400" viewBox="0 0 200 200">
  <!-- Draw a border to see viewBox bounds -->
  <rect x="0" y="0" width="200" height="200"
        fill="none" stroke="red" stroke-width="2" />

  <!-- Draw axes -->
  <line x1="0" y1="0" x2="200" y2="0" stroke="blue" />
  <line x1="0" y1="0" x2="0" y2="200" stroke="green" />

  <!-- Your actual content -->
  <circle cx="100" cy="100" r="50" fill="purple" />
</svg>
```

### Browser DevTools
```javascript
// Get current viewBox
const svg = document.querySelector('svg');
console.log(svg.viewBox.baseVal); // SVGRect object

// Get computed transform from viewBox
const CTM = svg.getScreenCTM(); // Current Transformation Matrix
console.log(CTM); // {a: scaleX, d: scaleY, e: translateX, f: translateY}
```

## Exercises

1. **Zoom Effect**: Create an SVG with three nested rectangles. Use viewBox to zoom in on the innermost rectangle.

2. **Aspect Ratio Playground**: Create a square viewBox (100x100) but different width/heights (400x200, 200x400). Test all preserveAspectRatio combinations.

3. **Coordinate Converter**: Write a function that converts screen coordinates (mouse position) to SVG coordinate space.

4. **Responsive Dashboard**: Create a data visualization that works at any size using viewBox.

## Resources

### Videos
- [SVG ViewBox and PreserveAspectRatio - Sara Soueidan](https://www.youtube.com/watch?v=TBYJ2V1jAlA)
- [Understanding SVG Coordinate Systems - Kevin Powell](https://www.youtube.com/watch?v=kBT90nwUb_o)
- [SVG Viewport and ViewBox Tutorial - Traversy Media](https://www.youtube.com/watch?v=lPJVi797Uy0)

### Articles
- [Understanding SVG Coordinate Systems (Part 1) - Sara Soueidan](https://www.sarasoueidan.com/blog/svg-coordinate-systems/)
- [The SVG viewBox - CSS-Tricks](https://css-tricks.com/scale-svg/)
- [SVG ViewBox Tutorial - MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/viewBox)

### Interactive Tools
- [ViewBox Visualizer](https://yoksel.github.io/svg-coordinates/)
- [SVG Coordinate Systems Explorer](https://www.sarasoueidan.com/demos/interactive-svg-coordinate-system/)

## Key Takeaways

1. ViewBox separates coordinate space from presentation size
2. Origin is top-left, Y increases downward
3. viewBox format: `min-x min-y width height`
4. Scaling factor = canvas size / viewBox size
5. preserveAspectRatio controls aspect ratio mismatch behavior
6. Each `<svg>` element creates a new coordinate system
7. Use centered viewBox for symmetric designs
8. Use percentage-based viewBox (0-100) for responsive designs

## Next Steps
Continue to [02-svg-basic-shapes.md](./02-svg-basic-shapes.md) to learn about SVG shapes you'll position using these coordinate systems.
