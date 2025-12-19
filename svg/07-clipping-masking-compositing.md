# Clipping, Masking, and Compositing

## Mental Model: Layers and Cutouts

Think of these techniques like working with layered paper:
- **Clipping**: Cut out a shape with scissors - everything outside is removed (hard edges)
- **Masking**: Place translucent paper over your art - varies by opacity (soft edges)
- **Compositing**: How layers blend when stacked

## Clipping

### Basic Clip Path

```xml
<defs>
  <clipPath id="circleClip">
    <circle cx="100" cy="100" r="80" />
  </clipPath>
</defs>

<!-- Only the part of the rectangle inside the circle is visible -->
<rect x="0" y="0" width="200" height="200"
      fill="blue" clip-path="url(#circleClip)" />
```

**Mental Model:** Cookie cutter - the clipPath shape is your cutter, everything outside disappears.

**Key Points:**
- Only geometry (shape) matters, not fill/stroke
- Always binary - either visible or not (no soft edges)
- Multiple shapes in clipPath combine with union

### Complex Clip Paths

```xml
<!-- Text as clip path -->
<clipPath id="textClip">
  <text x="10" y="100" font-size="80" font-weight="bold">CLIP</text>
</clipPath>

<rect width="400" height="200" fill="url(#gradient)" clip-path="url(#textClip)" />
```

```xml
<!-- Path as clip path -->
<clipPath id="starClip">
  <path d="M 100,10 L 110,40 L 140,40 L 115,60 L 125,90 L 100,70 L 75,90 L 85,60 L 60,40 L 90,40 Z" />
</clipPath>
```

### Clip Path Units

**`clipPathUnits`:** `userSpaceOnUse` (default) | `objectBoundingBox`

```xml
<!-- Absolute coordinates -->
<clipPath id="absolute" clipPathUnits="userSpaceOnUse">
  <circle cx="100" cy="100" r="50" />
</clipPath>

<!-- Relative to bounding box (0-1 range) -->
<clipPath id="relative" clipPathUnits="objectBoundingBox">
  <circle cx="0.5" cy="0.5" r="0.4" />
  <!-- 0.5 = center, 0.4 = 40% of smaller dimension -->
</clipPath>
```

### CSS Clip Path

Modern alternative using CSS:

```css
.clipped {
  clip-path: circle(50% at 50% 50%);
}

.polygon-clip {
  clip-path: polygon(50% 0%, 100% 50%, 50% 100%, 0% 50%);
}

.svg-clip {
  clip-path: url(#myClipPath);
}
```

## Masking

### Basic Mask

```xml
<defs>
  <mask id="fadeMask">
    <!-- White = visible, Black = transparent, Gray = semi-transparent -->
    <rect x="0" y="0" width="200" height="200" fill="white" />
    <circle cx="100" cy="100" r="80" fill="black" />
  </mask>
</defs>

<rect width="200" height="200" fill="blue" mask="url(#fadeMask)" />
```

**Mental Model:**
- **White areas (luminance 100%)**: Fully visible
- **Black areas (luminance 0%)**: Fully transparent
- **Gray areas**: Partially transparent based on luminance

### Gradient Masks (Soft Edges)

```xml
<defs>
  <!-- Radial fade -->
  <radialGradient id="radialFade">
    <stop offset="0%" stop-color="white" />
    <stop offset="100%" stop-color="black" />
  </radialGradient>

  <mask id="radialMask">
    <rect width="200" height="200" fill="url(#radialFade)" />
  </mask>
</defs>

<image href="photo.jpg" width="200" height="200" mask="url(#radialMask)" />
```

```xml
<!-- Linear fade (vignette edge) -->
<linearGradient id="leftFade" x1="0%" x2="100%">
  <stop offset="0%" stop-color="black" />
  <stop offset="20%" stop-color="white" />
  <stop offset="80%" stop-color="white" />
  <stop offset="100%" stop-color="black" />
</linearGradient>

<mask id="vignettemask">
  <rect width="100%" height="100%" fill="url(#leftFade)" />
</mask>
```

### Alpha vs Luminance Masking

**`mask-type`:** `luminance` (default) | `alpha`

```xml
<!-- Luminance: Uses brightness of mask -->
<mask id="lumMask" mask-type="luminance">
  <rect fill="rgb(128,128,128)" /> <!-- 50% gray = 50% opacity -->
</mask>

<!-- Alpha: Uses alpha channel of mask -->
<mask id="alphaMask" mask-type="alpha">
  <rect fill="rgb(255,0,0)" fill-opacity="0.5" /> <!-- Red is ignored, 0.5 alpha used -->
</mask>
```

### Mask Units

**`maskUnits`:** `objectBoundingBox` (default) | `userSpaceOnUse`
**`maskContentUnits`:** `userSpaceOnUse` (default) | `objectBoundingBox`

```xml
<!-- Mask region relative to element -->
<mask id="mask1" maskUnits="objectBoundingBox"
      x="0" y="0" width="1" height="1">
  <!-- Mask content in absolute units -->
  <rect x="0" y="0" width="200" height="200" fill="white" />
</mask>

<!-- Everything in bounding box units (0-1) -->
<mask id="mask2"
      maskUnits="objectBoundingBox"
      maskContentUnits="objectBoundingBox">
  <rect x="0" y="0" width="1" height="1" fill="white" />
  <circle cx="0.5" cy="0.5" r="0.4" fill="black" />
</mask>
```

## Clipping vs Masking Comparison

| Feature | Clipping | Masking |
|---------|----------|---------|
| **Edges** | Hard (binary) | Soft (grayscale) |
| **Alpha** | No | Yes |
| **Performance** | Faster | Slower |
| **Gradients** | No effect | Creates fades |
| **Use case** | Precise cuts | Soft blends |

```xml
<!-- Clipping: Sharp edge -->
<clipPath id="hard">
  <circle cx="100" cy="100" r="80" />
</clipPath>

<!-- Masking: Soft edge using gradient -->
<mask id="soft">
  <radialGradient id="softFade" cx="50%" cy="50%" r="50%">
    <stop offset="80%" stop-color="white" />
    <stop offset="100%" stop-color="black" />
  </radialGradient>
  <rect width="200" height="200" fill="url(#softFade)" />
</mask>
```

## Practical Examples

### Example 1: Spotlight Effect

```xml
<defs>
  <radialGradient id="spotlight">
    <stop offset="0%" stop-color="white" />
    <stop offset="50%" stop-color="white" />
    <stop offset="100%" stop-color="black" />
  </radialGradient>

  <mask id="spotlightMask">
    <rect width="100%" height="100%" fill="url(#spotlight)" />
  </mask>
</defs>

<image href="stage.jpg" width="800" height="600" mask="url(#spotlightMask)" />
```

### Example 2: Text Knockout

```xml
<defs>
  <mask id="textKnockout">
    <rect width="100%" height="100%" fill="white" />
    <text x="50" y="150" font-size="120" font-weight="bold"
          fill="black">KNOCKOUT</text>
  </mask>
</defs>

<rect width="800" height="300" fill="url(#gradient)" mask="url(#textKnockout)" />
```

### Example 3: Image in Text

```xml
<defs>
  <clipPath id="textShape">
    <text x="50" y="150" font-size="120" font-weight="bold">PHOTO</text>
  </clipPath>
</defs>

<image href="sunset.jpg" width="600" height="200"
       clip-path="url(#textShape)" />
```

### Example 4: Torn Paper Edge

```xml
<defs>
  <filter id="turbulence">
    <feTurbulence type="fractalNoise" baseFrequency="0.02" numOctaves="3" />
    <feComponentTransfer>
      <feFuncA type="discrete" tableValues="0 1" />
    </feComponentTransfer>
  </filter>

  <mask id="tornEdge">
    <rect width="100%" height="90%" fill="white" />
    <rect y="90%" width="100%" height="10%" fill="white" filter="url(#turbulence)" />
  </mask>
</defs>

<rect width="400" height="300" fill="antiquewhite" mask="url(#tornEdge)" />
```

### Example 5: Frosted Glass Effect

```xml
<defs>
  <filter id="blur">
    <feGaussianBlur stdDeviation="8" />
  </filter>

  <mask id="glassShape">
    <rect x="100" y="100" width="200" height="150" rx="10"
          fill="white" fill-opacity="0.8" />
  </mask>
</defs>

<!-- Background image -->
<image href="background.jpg" width="400" height="400" />

<!-- Blurred section -->
<image href="background.jpg" width="400" height="400"
       filter="url(#blur)" mask="url(#glassShape)" />

<!-- Glass border -->
<rect x="100" y="100" width="200" height="150" rx="10"
      fill="none" stroke="white" stroke-width="2" opacity="0.5" />
```

## Nested Clipping and Masking

```xml
<defs>
  <clipPath id="outer">
    <circle cx="150" cy="150" r="100" />
  </clipPath>

  <mask id="inner">
    <rect width="300" height="300" fill="white" />
    <circle cx="150" cy="150" r="60" fill="black" />
  </mask>
</defs>

<!-- Clipped AND masked -->
<rect width="300" height="300" fill="blue"
      clip-path="url(#outer)"
      mask="url(#inner)" />
```

## Compositing with mix-blend-mode

Controls how elements blend with layers below.

```css
.blend-multiply {
  mix-blend-mode: multiply;
}
```

**Blend modes:**
- `normal` (default)
- `multiply`: Darkens
- `screen`: Lightens
- `overlay`: Combination of multiply and screen
- `darken`, `lighten`: Comparison-based
- `color-dodge`, `color-burn`: High contrast
- `hard-light`, `soft-light`: Lighting effects
- `difference`, `exclusion`: Inversion
- `hue`, `saturation`, `color`, `luminosity`: Color component blending

### Example: Duotone with Blend Modes

```xml
<svg viewBox="0 0 400 300">
  <image href="photo.jpg" width="400" height="300" />

  <!-- Cyan overlay -->
  <rect width="400" height="300" fill="cyan"
        style="mix-blend-mode: multiply;" opacity="0.5" />

  <!-- Yellow overlay -->
  <rect width="400" height="300" fill="yellow"
        style="mix-blend-mode: screen;" opacity="0.5" />
</svg>
```

## Isolation and Stacking Context

**`isolation`:** Creates a new stacking context for blend modes.

```css
.isolated-group {
  isolation: isolate;
}
```

**Use case:** Prevent blend modes from affecting elements outside a group.

```xml
<g style="isolation: isolate;">
  <rect fill="red" />
  <rect fill="blue" style="mix-blend-mode: multiply;" />
  <!-- Multiply only affects elements inside this group -->
</g>
```

## Performance Considerations

1. **Clipping is faster** than masking
2. **CSS clip-path** is often faster than SVG clipPath
3. **Reuse definitions**: Don't create multiple identical masks/clips
4. **Simplify masks**: Complex gradients are slower than simple shapes
5. **Hardware acceleration**: Some blend modes GPU-accelerated

## Debugging Tips

### Visualize Mask

```javascript
// Temporarily apply mask content as fill to see it
const mask = document.querySelector('#myMask');
const maskContent = mask.cloneNode(true);
maskContent.setAttribute('id', 'debugMask');

// Remove from defs and display directly
document.querySelector('svg').appendChild(maskContent);
```

### Show Bounding Box

```javascript
const element = document.querySelector('.masked');
const bbox = element.getBBox();

const debugRect = document.createElementNS('http://www.w3.org/2000/svg', 'rect');
debugRect.setAttribute('x', bbox.x);
debugRect.setAttribute('y', bbox.y);
debugRect.setAttribute('width', bbox.width);
debugRect.setAttribute('height', bbox.height);
debugRect.setAttribute('fill', 'none');
debugRect.setAttribute('stroke', 'red');
```

## Exercises

1. Create a magnifying glass effect using masks
2. Build a transition effect between two images using animated masks
3. Make a "scratch-off" lottery card effect
4. Create text with a gradient outline (not fill)
5. Build a kaleidoscope effect using clip paths
6. Make a progress reveal animation using masks
7. Create glowing edges on complex shapes

## Resources

### Videos
- [SVG Masking and Clipping](https://www.youtube.com/watch?v=IB6yNMpQyN0)
- [Blend Modes Explained](https://www.youtube.com/watch?v=WzZWQY8zsqI)

### Articles
- [Clipping in SVG - MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Clipping_and_masking)
- [Masking vs Clipping - CSS-Tricks](https://css-tricks.com/masking-vs-clipping-use/)
- [Blend Modes - MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/mix-blend-mode)

### Tools
- [CSS Clip Path Maker](https://bennettfeely.com/clippy/)
- [Blend Mode Explorer](https://bl.ocks.org/mattdesl/68c89e60de663fbd48859ad04eb1cee6)

## Key Takeaways

1. Clipping = hard edges (binary), Masking = soft edges (grayscale)
2. White = visible, Black = transparent in masks
3. CSS clip-path is often more performant
4. Blend modes control layer blending
5. Use isolation to create blend mode groups
6. Gradients in masks create smooth fades
7. Both clipping and masking can be applied simultaneously

## Next Steps
Continue to [08-trigonometry-for-svg.md](./08-trigonometry-for-svg.md) to learn the math foundations for creating dynamic patterns and animations.
