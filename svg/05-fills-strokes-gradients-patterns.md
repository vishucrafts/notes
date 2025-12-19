# Fills, Strokes, Gradients, and Patterns

## Mental Model: Painting and Decorating

Think of SVG styling like interior design:
- **Fill**: The paint on the walls (interior color)
- **Stroke**: The border or trim around walls (outline)
- **Gradients**: Smooth color transitions (like sunset wallpaper)
- **Patterns**: Repeating textures (like patterned wallpaper)

## Fill Basics

### Solid Colors

```xml
<!-- Named colors -->
<rect fill="red" />

<!-- Hex colors -->
<rect fill="#FF0000" />
<rect fill="#F00" /> <!-- Shorthand -->

<!-- RGB -->
<rect fill="rgb(255, 0, 0)" />

<!-- RGBA (with opacity) -->
<rect fill="rgba(255, 0, 0, 0.5)" />

<!-- HSL -->
<rect fill="hsl(0, 100%, 50%)" />

<!-- No fill -->
<rect fill="none" />
```

### Fill Opacity

```xml
<!-- Separate opacity -->
<rect fill="red" fill-opacity="0.5" />

<!-- Combined in color -->
<rect fill="rgba(255, 0, 0, 0.5)" />
```

### Fill Rule

Determines what's "inside" complex paths (with self-intersections).

```xml
<!-- nonzero (default): Uses winding number -->
<path d="M 0,0 L 100,0 L 100,100 L 0,100 Z
         M 25,25 L 25,75 L 75,75 L 75,25 Z"
      fill="blue" fill-rule="nonzero" />

<!-- evenodd: Alternates fill/no-fill -->
<path d="M 0,0 L 100,0 L 100,100 L 0,100 Z
         M 25,25 L 25,75 L 75,75 L 75,25 Z"
      fill="red" fill-rule="evenodd" />
```

**Mental Model:**
- **nonzero**: Draw a ray from outside, count +1 for clockwise crossings, -1 for counter-clockwise. If result ≠ 0, fill it.
- **evenodd**: Count crossings. Odd = fill, even = no fill.

## Stroke Basics

### Stroke Width and Color

```xml
<line x1="10" y1="10" x2="200" y2="10"
      stroke="black" stroke-width="5" />

<!-- Percentage width (of viewBox) -->
<line x1="10" y1="30" x2="200" y2="30"
      stroke="blue" stroke-width="2%" />
```

### Stroke Opacity

```xml
<line stroke="red" stroke-opacity="0.5" stroke-width="10" />
```

### Line Caps

**`stroke-linecap`:** `butt` | `round` | `square`

```xml
<!-- butt: Flat end at exact endpoint (default) -->
<line x1="50" y1="50" x2="150" y2="50"
      stroke="black" stroke-width="20" stroke-linecap="butt" />

<!-- round: Rounded end, extends beyond endpoint -->
<line x1="50" y1="100" x2="150" y2="100"
      stroke="black" stroke-width="20" stroke-linecap="round" />

<!-- square: Square end, extends beyond endpoint -->
<line x1="50" y1="150" x2="150" y2="150"
      stroke="black" stroke-width="20" stroke-linecap="square" />
```

**Mental Model:**
- `butt`: Cut flush
- `round`: Add semicircle
- `square`: Add square half-width beyond

### Line Joins

**`stroke-linejoin`:** `miter` | `round` | `bevel`

```xml
<polyline points="50,50 100,100 150,50"
          fill="none" stroke="black" stroke-width="20"
          stroke-linejoin="miter" />

<polyline points="50,150 100,200 150,150"
          fill="none" stroke="black" stroke-width="20"
          stroke-linejoin="round" />

<polyline points="50,250 100,300 150,250"
          fill="none" stroke="black" stroke-width="20"
          stroke-linejoin="bevel" />
```

### Miter Limit

Prevents extremely long miter joins on acute angles.

```xml
<polyline points="50,50 100,100 102,50"
          fill="none" stroke="black" stroke-width="20"
          stroke-linejoin="miter" stroke-miterlimit="4" />
```

**Formula:** If miter length / stroke width > miterlimit, use bevel instead.

### Dashed and Dotted Lines

**`stroke-dasharray`:** Pattern of dashes and gaps

```xml
<!-- 10px dash, 5px gap -->
<line stroke-dasharray="10 5" />

<!-- Complex pattern: 10px dash, 5px gap, 5px dash, 5px gap -->
<line stroke-dasharray="10 5 5 5" />

<!-- Dots (use round linecap) -->
<line stroke-dasharray="1 5" stroke-linecap="round" />
```

**`stroke-dashoffset`:** Offset the pattern (for animation!)

```xml
<line stroke-dasharray="10 5" stroke-dashoffset="15" />
```

**Example: Marching Ants Animation**
```xml
<rect x="10" y="10" width="100" height="100"
      fill="none" stroke="black" stroke-width="2"
      stroke-dasharray="5 5">
  <animate attributeName="stroke-dashoffset"
           from="0" to="10" dur="1s" repeatCount="indefinite" />
</rect>
```

## Linear Gradients

### Basic Linear Gradient

```xml
<defs>
  <linearGradient id="grad1">
    <stop offset="0%" stop-color="red" />
    <stop offset="100%" stop-color="blue" />
  </linearGradient>
</defs>

<rect width="200" height="100" fill="url(#grad1)" />
```

**Mental Model:** Color transition along a line.

### Gradient Direction

**Attributes:** `x1`, `y1`, `x2`, `y2` (coordinates of gradient vector)

```xml
<!-- Horizontal (default): left to right -->
<linearGradient id="h-grad" x1="0%" y1="0%" x2="100%" y2="0%">
  <stop offset="0%" stop-color="red" />
  <stop offset="100%" stop-color="blue" />
</linearGradient>

<!-- Vertical: top to bottom -->
<linearGradient id="v-grad" x1="0%" y1="0%" x2="0%" y2="100%">
  <stop offset="0%" stop-color="yellow" />
  <stop offset="100%" stop-color="green" />
</linearGradient>

<!-- Diagonal -->
<linearGradient id="d-grad" x1="0%" y1="0%" x2="100%" y2="100%">
  <stop offset="0%" stop-color="purple" />
  <stop offset="100%" stop-color="orange" />
</linearGradient>
```

### Multiple Color Stops

```xml
<linearGradient id="rainbow">
  <stop offset="0%" stop-color="red" />
  <stop offset="16.67%" stop-color="orange" />
  <stop offset="33.33%" stop-color="yellow" />
  <stop offset="50%" stop-color="green" />
  <stop offset="66.67%" stop-color="blue" />
  <stop offset="83.33%" stop-color="indigo" />
  <stop offset="100%" stop-color="violet" />
</linearGradient>
```

### Stop Opacity

```xml
<linearGradient id="fade">
  <stop offset="0%" stop-color="black" stop-opacity="1" />
  <stop offset="100%" stop-color="black" stop-opacity="0" />
</linearGradient>
```

### Gradient Units

**`gradientUnits`:** `objectBoundingBox` (default) | `userSpaceOnUse`

```xml
<!-- objectBoundingBox: Relative to element (0-1 or 0%-100%) -->
<linearGradient id="grad1" gradientUnits="objectBoundingBox"
                x1="0" y1="0" x2="1" y2="0">
  <!-- ... -->
</linearGradient>

<!-- userSpaceOnUse: Absolute coordinates -->
<linearGradient id="grad2" gradientUnits="userSpaceOnUse"
                x1="0" y1="0" x2="200" y2="0">
  <!-- ... -->
</linearGradient>
```

## Radial Gradients

### Basic Radial Gradient

```xml
<defs>
  <radialGradient id="radial1">
    <stop offset="0%" stop-color="white" />
    <stop offset="100%" stop-color="blue" />
  </radialGradient>
</defs>

<circle cx="100" cy="100" r="80" fill="url(#radial1)" />
```

**Mental Model:** Color radiates from center point.

### Positioning

**Attributes:**
- `cx`, `cy`: Center of gradient (outer circle)
- `r`: Radius of gradient
- `fx`, `fy`: Focal point (where 0% color starts)

```xml
<!-- Centered gradient -->
<radialGradient id="centered" cx="50%" cy="50%" r="50%">
  <stop offset="0%" stop-color="yellow" />
  <stop offset="100%" stop-color="red" />
</radialGradient>

<!-- Off-center focal point (creates highlight effect) -->
<radialGradient id="highlight" cx="50%" cy="50%" r="50%"
                fx="30%" fy="30%">
  <stop offset="0%" stop-color="white" />
  <stop offset="100%" stop-color="darkblue" />
</radialGradient>
```

### Elliptical Gradients

Use `transform` on the gradient element!

```xml
<radialGradient id="ellipse" cx="50%" cy="50%" r="50%"
                gradientTransform="scale(2, 1)">
  <stop offset="0%" stop-color="pink" />
  <stop offset="100%" stop-color="purple" />
</radialGradient>
```

## Patterns

### Basic Pattern

```xml
<defs>
  <pattern id="dots" x="0" y="0" width="20" height="20"
           patternUnits="userSpaceOnUse">
    <circle cx="10" cy="10" r="5" fill="red" />
  </pattern>
</defs>

<rect width="200" height="200" fill="url(#dots)" />
```

**Mental Model:** Stamp repeating across surface.

### Pattern Attributes

- `width`, `height`: Size of pattern tile
- `x`, `y`: Offset of pattern
- `patternUnits`: `userSpaceOnUse` | `objectBoundingBox`
- `patternContentUnits`: `userSpaceOnUse` | `objectBoundingBox`
- `patternTransform`: Transform applied to pattern

### Checkerboard Pattern

```xml
<pattern id="checkerboard" x="0" y="0" width="40" height="40"
         patternUnits="userSpaceOnUse">
  <rect x="0" y="0" width="20" height="20" fill="black" />
  <rect x="20" y="0" width="20" height="20" fill="white" />
  <rect x="0" y="20" width="20" height="20" fill="white" />
  <rect x="20" y="20" width="20" height="20" fill="black" />
</pattern>
```

### Diagonal Stripes Pattern

```xml
<pattern id="stripes" x="0" y="0" width="10" height="10"
         patternUnits="userSpaceOnUse"
         patternTransform="rotate(45)">
  <rect x="0" y="0" width="5" height="10" fill="navy" />
  <rect x="5" y="0" width="5" height="10" fill="lightblue" />
</pattern>
```

### Image Pattern

```xml
<pattern id="img-pattern" x="0" y="0" width="100" height="100"
         patternUnits="userSpaceOnUse">
  <image href="texture.jpg" width="100" height="100" />
</pattern>
```

### Nested Patterns

```xml
<defs>
  <pattern id="inner" width="10" height="10" patternUnits="userSpaceOnUse">
    <circle cx="5" cy="5" r="2" fill="red" />
  </pattern>

  <pattern id="outer" width="50" height="50" patternUnits="userSpaceOnUse">
    <rect width="50" height="50" fill="url(#inner)" />
    <circle cx="25" cy="25" r="10" fill="blue" />
  </pattern>
</defs>

<rect width="200" height="200" fill="url(#outer)" />
```

## Advanced Techniques

### Gradient on Stroke

```xml
<linearGradient id="stroke-grad">
  <stop offset="0%" stop-color="red" />
  <stop offset="100%" stop-color="blue" />
</linearGradient>

<circle cx="100" cy="100" r="50"
        fill="none"
        stroke="url(#stroke-grad)"
        stroke-width="10" />
```

### Animated Gradients

```xml
<radialGradient id="animated-grad">
  <stop offset="0%" stop-color="yellow" />
  <stop offset="100%" stop-color="red">
    <animate attributeName="offset"
             values="100%;0%;100%"
             dur="3s" repeatCount="indefinite" />
  </stop>
</radialGradient>
```

### Reusing Gradients with Transforms

```xml
<defs>
  <linearGradient id="base-grad">
    <stop offset="0%" stop-color="red" />
    <stop offset="100%" stop-color="blue" />
  </linearGradient>

  <linearGradient id="rotated-grad"
                  href="#base-grad"
                  gradientTransform="rotate(90 0.5 0.5)" />
</defs>
```

### Gradient Spread Method

**`spreadMethod`:** `pad` (default) | `reflect` | `repeat`

```xml
<!-- pad: Extend first/last color -->
<linearGradient id="pad" x1="20%" y1="0%" x2="80%" y2="0%"
                spreadMethod="pad">
  <stop offset="0%" stop-color="red" />
  <stop offset="100%" stop-color="blue" />
</linearGradient>

<!-- reflect: Mirror the gradient -->
<linearGradient id="reflect" x1="20%" y1="0%" x2="80%" y2="0%"
                spreadMethod="reflect">
  <stop offset="0%" stop-color="red" />
  <stop offset="100%" stop-color="blue" />
</linearGradient>

<!-- repeat: Repeat the gradient -->
<linearGradient id="repeat" x1="20%" y1="0%" x2="80%" y2="0%"
                spreadMethod="repeat">
  <stop offset="0%" stop-color="red" />
  <stop offset="100%" stop-color="blue" />
</linearGradient>
```

## Practical Examples

### Glossy Button

```xml
<defs>
  <linearGradient id="button-grad" x1="0%" y1="0%" x2="0%" y2="100%">
    <stop offset="0%" stop-color="#6eb4ff" />
    <stop offset="50%" stop-color="#1e88e5" />
    <stop offset="50%" stop-color="#0d47a1" />
    <stop offset="100%" stop-color="#1565c0" />
  </linearGradient>

  <radialGradient id="shine" cx="50%" cy="20%" r="60%">
    <stop offset="0%" stop-color="white" stop-opacity="0.6" />
    <stop offset="100%" stop-color="white" stop-opacity="0" />
  </radialGradient>
</defs>

<rect x="50" y="50" width="200" height="60" rx="30"
      fill="url(#button-grad)" />
<ellipse cx="150" cy="65" rx="100" ry="20"
         fill="url(#shine)" />
```

### Metallic Effect

```xml
<linearGradient id="metal" x1="0%" y1="0%" x2="0%" y2="100%">
  <stop offset="0%" stop-color="#f0f0f0" />
  <stop offset="25%" stop-color="#666" />
  <stop offset="50%" stop-color="#ccc" />
  <stop offset="75%" stop-color="#444" />
  <stop offset="100%" stop-color="#aaa" />
</linearGradient>
```

### Neon Glow

```xml
<defs>
  <filter id="glow">
    <feGaussianBlur stdDeviation="4" result="coloredBlur" />
    <feMerge>
      <feMergeNode in="coloredBlur" />
      <feMergeNode in="SourceGraphic" />
    </feMerge>
  </filter>
</defs>

<text x="50" y="100" font-size="60" fill="#00ff00"
      filter="url(#glow)">NEON</text>
```

## Performance Considerations

1. **Reuse gradients**: Define once, use many times
2. **Simplify stops**: Fewer stops = faster rendering
3. **Patterns vs Repeated Elements**: Patterns are more efficient
4. **Gradient caching**: Browsers cache gradient calculations

## Exercises

1. Create a sunset gradient (multiple color stops)
2. Build a polka dot pattern
3. Make a realistic 3D sphere using radial gradients
4. Create an animated rainbow text
5. Design a wood grain pattern
6. Build a progress bar with gradient fill
7. Create a hatching pattern (cross-hatch lines)

## Resources

### Videos
- [SVG Gradients Tutorial](https://www.youtube.com/watch?v=bky_k0i6R_A)
- [SVG Patterns Explained](https://www.youtube.com/watch?v=rXuquMAeZr4)

### Articles
- [SVG Gradients - MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Gradients)
- [SVG Patterns - CSS-Tricks](https://css-tricks.com/svg-patterns/)
- [Hero Patterns](https://heropatterns.com/) - Free SVG patterns

### Tools
- [Gradient Generator](https://cssgradient.io/)
- [Pattern Generator](https://pattern.monster/)
- [SVG Pattern Gallery](http://www.svgbackgrounds.com/)

## Key Takeaways

1. Fill and stroke are independent properties
2. Gradients defined in `<defs>`, referenced with `url(#id)`
3. Linear gradients: direction vector
4. Radial gradients: center + focal point
5. Patterns: repeating tiles
6. `fill-rule`: evenodd vs nonzero
7. Stroke properties: width, cap, join, dash
8. Gradients can be transformed and animated

## Next Steps
Continue to [06-svg-filters.md](./06-svg-filters.md) to learn about advanced visual effects.
