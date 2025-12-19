# SVG Filters

## Mental Model: Instagram for SVG

Think of SVG filters like photo editing software:
- Each filter primitive is a processing layer
- Filters chain together to create complex effects
- Input/output connections form a processing pipeline
- Combine primitives to create any visual effect imaginable

## Filter Basics

### Basic Filter Structure

```xml
<defs>
  <filter id="myFilter">
    <!-- Filter primitives go here -->
    <feGaussianBlur stdDeviation="5" />
  </filter>
</defs>

<rect width="200" height="100" fill="blue" filter="url(#myFilter)" />
```

### Filter Region

**Attributes:**
- `x`, `y`: Filter region position (default: -10%)
- `width`, `height`: Filter region size (default: 120%)
- `filterUnits`: `userSpaceOnUse` | `objectBoundingBox` (default)

```xml
<filter id="extended" x="-50%" y="-50%" width="200%" height="200%">
  <!-- Larger region for effects that expand beyond element bounds -->
</filter>
```

**Why extend beyond 100%?** Effects like blur and drop shadow need extra space!

## Essential Filter Primitives

### 1. feGaussianBlur

Blurs the input.

```xml
<filter id="blur">
  <feGaussianBlur in="SourceGraphic" stdDeviation="5" />
</filter>

<!-- Blur only horizontally -->
<filter id="blur-h">
  <feGaussianBlur stdDeviation="10 0" />
</filter>

<!-- Blur only vertically -->
<filter id="blur-v">
  <feGaussianBlur stdDeviation="0 10" />
</filter>
```

**`stdDeviation`:** Blur radius (larger = blurrier)
- Single value: Same blur in both directions
- Two values: `stdDeviation="x y"`

### 2. feOffset

Shifts the input image.

```xml
<filter id="offset">
  <feOffset in="SourceGraphic" dx="10" dy="10" />
</filter>
```

**Use case:** Creating drop shadows, 3D effects

### 3. feBlend

Combines two inputs using blend modes.

```xml
<filter id="blend-example">
  <feGaussianBlur in="SourceGraphic" stdDeviation="5" result="blurred" />
  <feBlend in="SourceGraphic" in2="blurred" mode="multiply" />
</filter>
```

**Blend modes:** `normal`, `multiply`, `screen`, `darken`, `lighten`, `overlay`, `color-dodge`, `color-burn`, `hard-light`, `soft-light`, `difference`, `exclusion`, `hue`, `saturation`, `color`, `luminosity`

### 4. feColorMatrix

Color transformations via matrix multiplication.

```xml
<!-- Grayscale -->
<filter id="grayscale">
  <feColorMatrix type="saturate" values="0" />
</filter>

<!-- Sepia -->
<filter id="sepia">
  <feColorMatrix type="matrix"
    values="0.393 0.769 0.189 0 0
            0.349 0.686 0.168 0 0
            0.272 0.534 0.131 0 0
            0     0     0     1 0" />
</filter>

<!-- Increase contrast -->
<filter id="contrast">
  <feColorMatrix type="matrix"
    values="1.5 0   0   0   -0.25
            0   1.5 0   0   -0.25
            0   0   1.5 0   -0.25
            0   0   0   1   0" />
</filter>

<!-- Hue rotation -->
<filter id="hue">
  <feColorMatrix type="hueRotate" values="90" />
</filter>
```

**Types:**
- `saturate`: Saturation (0 = grayscale, 1 = normal, >1 = super saturated)
- `hueRotate`: Rotate hue (0-360 degrees)
- `luminanceToAlpha`: Convert luminance to alpha
- `matrix`: 5x4 matrix transformation

**Matrix format:**
```
| R'|   | a00 a01 a02 a03 a04 |   | R |
| G'|   | a10 a11 a12 a13 a14 |   | G |
| B'| = | a20 a21 a22 a23 a24 | × | B |
| A'|   | a30 a31 a32 a33 a34 |   | A |
| 1 |   | 0   0   0   0   1   |   | 1 |

R' = a00*R + a01*G + a02*B + a03*A + a04
G' = a10*R + a11*G + a12*B + a13*A + a14
B' = a20*R + a21*G + a22*B + a23*A + a24
A' = a30*R + a31*G + a32*B + a33*A + a34
```

### 5. feComponentTransfer

Per-channel color transformations.

```xml
<!-- Invert colors -->
<filter id="invert">
  <feComponentTransfer>
    <feFuncR type="table" tableValues="1 0" />
    <feFuncG type="table" tableValues="1 0" />
    <feFuncB type="table" tableValues="1 0" />
  </feComponentTransfer>
</filter>

<!-- Brightness/Contrast using linear function -->
<filter id="brightness">
  <feComponentTransfer>
    <feFuncR type="linear" slope="1.5" intercept="0.1" />
    <feFuncG type="linear" slope="1.5" intercept="0.1" />
    <feFuncB type="linear" slope="1.5" intercept="0.1" />
  </feComponentTransfer>
</filter>

<!-- Gamma correction -->
<filter id="gamma">
  <feComponentTransfer>
    <feFuncR type="gamma" amplitude="1" exponent="0.5" offset="0" />
    <feFuncG type="gamma" amplitude="1" exponent="0.5" offset="0" />
    <feFuncB type="gamma" amplitude="1" exponent="0.5" offset="0" />
  </feComponentTransfer>
</filter>
```

**Function types:**
- `identity`: No change
- `table`: Lookup table
- `discrete`: Stepped lookup
- `linear`: `slope * input + intercept`
- `gamma`: `amplitude * pow(input, exponent) + offset`

### 6. feComposite

Combines images using Porter-Duff operations.

```xml
<filter id="composite-example">
  <feGaussianBlur in="SourceGraphic" stdDeviation="5" result="blur" />
  <feComposite in="SourceGraphic" in2="blur" operator="over" />
</filter>
```

**Operators:**
- `over`: A over B (default)
- `in`: A inside B
- `out`: A outside B
- `atop`: A atop B
- `xor`: A xor B
- `arithmetic`: `k1*A*B + k2*A + k3*B + k4`

### 7. feMorphology

Erode or dilate the image.

```xml
<!-- Dilate (expand) -->
<filter id="dilate">
  <feMorphology operator="dilate" radius="2" />
</filter>

<!-- Erode (shrink) -->
<filter id="erode">
  <feMorphology operator="erode" radius="2" />
</filter>
```

**Use case:** Making outlines thicker/thinner, creating glows

### 8. feConvolveMatrix

Applies convolution matrix (advanced image processing).

```xml
<!-- Sharpen -->
<filter id="sharpen">
  <feConvolveMatrix
    order="3"
    kernelMatrix="0 -1  0
                  -1  5 -1
                   0 -1  0" />
</filter>

<!-- Edge detection -->
<filter id="edges">
  <feConvolveMatrix
    order="3"
    kernelMatrix="-1 -1 -1
                  -1  8 -1
                  -1 -1 -1" />
</filter>

<!-- Emboss -->
<filter id="emboss">
  <feConvolveMatrix
    order="3"
    kernelMatrix="-2 -1  0
                  -1  1  1
                   0  1  2" />
</filter>
```

### 9. feTurbulence

Generates Perlin noise.

```xml
<!-- Clouds -->
<filter id="clouds">
  <feTurbulence type="fractalNoise" baseFrequency="0.01"
                numOctaves="4" seed="0" />
</filter>

<!-- Marble texture -->
<filter id="marble">
  <feTurbulence type="turbulence" baseFrequency="0.05"
                numOctaves="8" />
  <feColorMatrix type="hueRotate" values="180" />
</filter>
```

**Parameters:**
- `type`: `fractalNoise` | `turbulence`
- `baseFrequency`: Noise scale (lower = larger features)
- `numOctaves`: Detail level (more = more detail)
- `seed`: Random seed for reproducibility

### 10. feDisplacementMap

Distorts image based on another image.

```xml
<filter id="displace">
  <feTurbulence type="turbulence" baseFrequency="0.05"
                numOctaves="2" result="turbulence" />
  <feDisplacementMap in="SourceGraphic" in2="turbulence"
                     scale="50" xChannelSelector="R" yChannelSelector="G" />
</filter>
```

**Use case:** Wavy/ripple effects, realistic distortions

## Complex Filter Examples

### Drop Shadow

```xml
<filter id="drop-shadow">
  <!-- Create shadow -->
  <feGaussianBlur in="SourceAlpha" stdDeviation="3" result="blur" />
  <feOffset in="blur" dx="4" dy="4" result="offsetBlur" />

  <!-- Optional: Darken shadow -->
  <feComponentTransfer in="offsetBlur" result="shadow">
    <feFuncA type="linear" slope="0.5" />
  </feComponentTransfer>

  <!-- Composite shadow and original -->
  <feMerge>
    <feMergeNode in="shadow" />
    <feMergeNode in="SourceGraphic" />
  </feMerge>
</filter>
```

**Modern alternative:**
```xml
<!-- CSS filter (simpler, limited control) -->
<rect style="filter: drop-shadow(4px 4px 3px rgba(0,0,0,0.5))" />
```

### Inner Shadow/Glow

```xml
<filter id="inner-shadow">
  <!-- Invert the alpha -->
  <feFlood flood-color="black" result="flood" />
  <feComposite in="flood" in2="SourceAlpha" operator="out" result="inverse" />

  <!-- Blur and offset -->
  <feGaussianBlur in="inverse" stdDeviation="3" result="blur" />
  <feOffset in="blur" dx="2" dy="2" result="offset" />

  <!-- Composite inside original -->
  <feComposite in="offset" in2="SourceAlpha" operator="in" result="shadow" />

  <!-- Merge with original -->
  <feMerge>
    <feMergeNode in="shadow" />
    <feMergeNode in="SourceGraphic" />
  </feMerge>
</filter>
```

### Outline/Stroke Effect

```xml
<filter id="outline">
  <!-- Dilate to create outline -->
  <feMorphology operator="dilate" radius="2" in="SourceAlpha" result="dilated" />

  <!-- Color the outline -->
  <feFlood flood-color="red" result="flood" />
  <feComposite in="flood" in2="dilated" operator="in" result="outline" />

  <!-- Combine with original -->
  <feMerge>
    <feMergeNode in="outline" />
    <feMergeNode in="SourceGraphic" />
  </feMerge>
</filter>
```

### Glow Effect

```xml
<filter id="glow">
  <!-- Colored glow -->
  <feGaussianBlur stdDeviation="4" result="coloredBlur" />
  <feMerge>
    <feMergeNode in="coloredBlur" />
    <feMergeNode in="coloredBlur" />
    <feMergeNode in="coloredBlur" />
    <feMergeNode in="SourceGraphic" />
  </feMerge>
</filter>
```

### Bevel/Emboss

```xml
<filter id="bevel">
  <!-- Create two offset copies -->
  <feGaussianBlur in="SourceAlpha" stdDeviation="2" result="blur" />
  <feOffset in="blur" dx="-1" dy="-1" result="highlight" />
  <feOffset in="blur" dx="1" dy="1" result="shadow" />

  <!-- Color them -->
  <feFlood flood-color="white" result="white" />
  <feComposite in="white" in2="highlight" operator="in" result="highlightColored" />

  <feFlood flood-color="black" result="black" />
  <feComposite in="black" in2="shadow" operator="in" result="shadowColored" />

  <!-- Combine -->
  <feMerge>
    <feMergeNode in="shadowColored" />
    <feMergeNode in="highlightColored" />
    <feMergeNode in="SourceGraphic" />
  </feMerge>
</filter>
```

### Duotone Effect

```xml
<filter id="duotone">
  <!-- Convert to grayscale -->
  <feColorMatrix type="saturate" values="0" result="grayscale" />

  <!-- Map to two colors -->
  <feComponentTransfer in="grayscale" result="duotone">
    <feFuncR type="table" tableValues="0.1 0.9" />
    <feFuncG type="table" tableValues="0.2 0.3" />
    <feFuncB type="table" tableValues="0.8 0.2" />
  </feComponentTransfer>
</filter>
```

### Frosted Glass

```xml
<filter id="frosted-glass">
  <feTurbulence type="fractalNoise" baseFrequency="0.05"
                numOctaves="3" result="noise" />
  <feDisplacementMap in="SourceGraphic" in2="noise"
                     scale="10" xChannelSelector="R" yChannelSelector="G"
                     result="displaced" />
  <feGaussianBlur in="displaced" stdDeviation="2" />
</filter>
```

## Input Keywords

- **SourceGraphic**: Original element
- **SourceAlpha**: Alpha channel of original
- **BackgroundImage**: Everything behind the element
- **BackgroundAlpha**: Alpha of background
- **FillPaint**: Fill color of element
- **StrokePaint**: Stroke color of element
- **result**: Name output for use in next primitive

## Filter Optimization

### Performance Tips

1. **Minimize filter region**: Don't use larger regions than necessary
2. **Reduce blur radius**: Large blurs are expensive
3. **Combine primitives**: Fewer primitives = faster
4. **Reuse filters**: Define once, apply to many elements
5. **Hardware acceleration**: Some filters GPU-accelerated (blur, color)

### Will-Change Hint

```css
.filtered-element {
  will-change: filter;
}
```

## Animated Filters

```xml
<filter id="animated-blur">
  <feGaussianBlur stdDeviation="0">
    <animate attributeName="stdDeviation"
             from="0" to="10" dur="2s"
             repeatCount="indefinite" />
  </feGaussianBlur>
</filter>

<filter id="animated-turbulence">
  <feTurbulence baseFrequency="0.05" seed="0">
    <animate attributeName="seed"
             from="0" to="100" dur="5s"
             repeatCount="indefinite" />
  </feTurbulence>
</filter>
```

## Exercises

1. Create a realistic neon sign effect
2. Build a VHS/glitch effect filter
3. Make a water ripple animation
4. Create a sketch/pencil drawing filter
5. Build an X-ray vision filter
6. Make realistic lighting effects (spotlight, ambient occlusion)
7. Create a comic book/halftone effect

## Resources

### Videos
- [SVG Filters Tutorial - Sara Soueidan](https://www.youtube.com/watch?v=Xt1Cw4qM3Ec)
- [Advanced SVG Effects](https://www.youtube.com/watch?v=Ew_3WHVo8Zc)

### Articles
- [SVG Filters - MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Filter_effects)
- [SVG Filters 101](https://tympanus.net/codrops/2019/01/15/svg-filters-101/)
- [Filter Primitives Guide](https://www.smashingmagazine.com/2015/05/why-the-svg-filter-is-awesome/)

### Tools
- [SVG Filter Builder](https://svgfilters.com/)
- [Filter Editor](https://yoksel.github.io/svg-filters/)

## Key Takeaways

1. Filters are processing pipelines of primitives
2. Each primitive has input(s) and output
3. `result` names outputs for reuse
4. Filters need extended regions for blur/shadow effects
5. feColorMatrix for color manipulations
6. feTurbulence for procedural textures
7. Combine primitives to create complex effects
8. Some filters are GPU-accelerated

## Next Steps
Continue to [07-clipping-masking-compositing.md](./07-clipping-masking-compositing.md) to learn about advanced layering techniques.
