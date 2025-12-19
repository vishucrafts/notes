# SVG Animation Fundamentals

## Mental Model: Animation is Change Over Time

Animation = changing properties over time + easing (how the change happens)

Three main approaches in SVG:
1. **SMIL** (Declarative, built-in SVG)
2. **CSS** (Familiar, performant)
3. **JavaScript** (Maximum control, complex logic)

## SMIL Animation (Synchronized Multimedia Integration Language)

### Basic Animate Element

```xml
<circle cx="50" cy="50" r="20" fill="blue">
  <animate
    attributeName="cx"
    from="50"
    to="350"
    dur="2s"
    repeatCount="indefinite" />
</circle>
```

**Key Attributes:**
- `attributeName`: What to animate
- `from`: Starting value
- `to`: Ending value
- `dur`: Duration
- `repeatCount`: Number of iterations or "indefinite"

### Values-Based Animation

```xml
<!-- Multiple keyframes -->
<circle cx="100" cy="100" r="30" fill="red">
  <animate
    attributeName="r"
    values="30; 50; 30"
    dur="2s"
    repeatCount="indefinite" />
</circle>

<!-- With timing control -->
<animate
  attributeName="fill"
  values="red; yellow; green; blue; red"
  keyTimes="0; 0.25; 0.5; 0.75; 1"
  dur="4s"
  repeatCount="indefinite" />
```

**Mental Model:** Like CSS keyframes - define states at specific times.

### Timing Attributes

```xml
<animate
  attributeName="opacity"
  from="1"
  to="0"
  dur="1s"
  begin="2s"          <!-- Start after 2s -->
  end="5s"            <!-- End at 5s -->
  repeatCount="3"     <!-- Repeat 3 times -->
  repeatDur="10s"     <!-- Or repeat for duration -->
  fill="freeze" />    <!-- Keep final value -->
```

**`fill` (not the same as fill color!):**
- `remove` (default): Return to original value
- `freeze`: Keep final value

**`begin` values:**
```xml
begin="2s"                    <!-- After 2 seconds -->
begin="click"                 <!-- On click -->
begin="mouseover"             <!-- On mouseover -->
begin="otherAnim.end"         <!-- When other animation ends -->
begin="otherAnim.begin + 2s"  <!-- 2s after other starts -->
begin="0s; 5s; 10s"           <!-- Multiple start times -->
```

### AnimateTransform

Animate transform attributes.

```xml
<!-- Rotation -->
<rect x="50" y="50" width="100" height="60" fill="purple">
  <animateTransform
    attributeName="transform"
    type="rotate"
    from="0 100 80"
    to="360 100 80"
    dur="3s"
    repeatCount="indefinite" />
</rect>

<!-- Translation -->
<circle cx="50" cy="100" r="20" fill="green">
  <animateTransform
    attributeName="transform"
    type="translate"
    from="0 0"
    to="300 0"
    dur="2s"
    repeatCount="indefinite" />
</circle>

<!-- Scale -->
<rect x="150" y="80" width="40" height="40" fill="orange">
  <animateTransform
    attributeName="transform"
    type="scale"
    from="1"
    to="2"
    dur="1s"
    repeatCount="indefinite"
    additive="sum" />  <!-- Combine with existing transforms -->
</rect>
```

**Transform types:** `translate`, `scale`, `rotate`, `skewX`, `skewY`

### Multiple Simultaneous Animations

```xml
<circle cx="100" cy="100" r="30">
  <!-- Animate position -->
  <animate
    attributeName="cx"
    values="100; 300; 100"
    dur="4s"
    repeatCount="indefinite" />

  <!-- Animate color -->
  <animate
    attributeName="fill"
    values="red; yellow; red"
    dur="4s"
    repeatCount="indefinite" />

  <!-- Animate size -->
  <animate
    attributeName="r"
    values="30; 50; 30"
    dur="4s"
    repeatCount="indefinite" />
</circle>
```

### AnimateMotion

Move element along a path.

```xml
<circle r="10" fill="red">
  <animateMotion
    dur="3s"
    repeatCount="indefinite"
    path="M 50,100 Q 150,50 250,100 T 450,100" />
</circle>

<!-- Auto-rotate to face direction of motion -->
<rect width="20" height="10" fill="blue">
  <animateMotion
    dur="3s"
    repeatCount="indefinite"
    rotate="auto"
    path="M 50,150 Q 150,100 250,150 T 450,150" />
</rect>

<!-- Use existing path -->
<path id="motionPath"
      d="M 50,200 C 150,150 250,250 350,200"
      fill="none" stroke="gray" />

<circle r="8" fill="green">
  <animateMotion dur="4s" repeatCount="indefinite">
    <mpath href="#motionPath" />
  </animateMotion>
</circle>
```

**`rotate` values:**
- `auto`: Face direction of motion
- `auto-reverse`: Face opposite of motion
- Angle (e.g., "45"): Fixed rotation

### Easing in SMIL

**`calcMode`:** Controls interpolation

```xml
<!-- Linear (default) -->
<animate calcMode="linear" ... />

<!-- Discrete (no interpolation, steps) -->
<animate calcMode="discrete" values="0; 100; 200; 300" ... />

<!-- Spline (cubic bezier) -->
<animate
  calcMode="spline"
  values="0; 100"
  keyTimes="0; 1"
  keySplines="0.42 0 0.58 1"
  dur="1s" />
```

**`keySplines`:** Cubic bezier control points
- Format: `cx1 cy1 cx2 cy2`
- For n values, need n-1 spline definitions

```xml
<!-- Ease-in-out on all segments -->
<animate
  values="0; 100; 0"
  keyTimes="0; 0.5; 1"
  keySplines="0.42 0 0.58 1; 0.42 0 0.58 1"
  dur="2s" />
```

### Set Element (Discrete Changes)

```xml
<!-- Change visibility at specific time -->
<rect width="100" height="100" fill="red">
  <set attributeName="visibility" to="hidden" begin="2s" />
</rect>

<!-- Toggle class -->
<circle cx="100" cy="100" r="50">
  <set attributeName="class" to="active" begin="click" />
</circle>
```

## Chaining Animations

### Sequential Animations

```xml
<circle cx="50" cy="100" r="20" fill="blue">
  <!-- First: Move right -->
  <animate id="moveRight"
    attributeName="cx"
    from="50" to="350"
    dur="2s"
    fill="freeze" />

  <!-- Then: Move down -->
  <animate
    attributeName="cy"
    from="100" to="300"
    dur="1s"
    begin="moveRight.end"
    fill="freeze" />
</circle>
```

### Synchronized Animations

```xml
<g id="group">
  <rect id="box" x="50" y="50" width="100" height="100" fill="purple" />
  <circle id="dot" cx="100" cy="100" r="10" fill="yellow" />

  <!-- Both start on click -->
  <animate
    href="#box"
    attributeName="x"
    from="50" to="350"
    dur="2s"
    begin="group.click" />

  <animate
    href="#dot"
    attributeName="cx"
    from="100" to="400"
    dur="2s"
    begin="group.click" />
</g>
```

## Interactive Animations

### Click to Animate

```xml
<circle cx="100" cy="100" r="30" fill="red">
  <animate
    attributeName="r"
    from="30" to="60"
    dur="0.3s"
    begin="click"
    fill="freeze" />
</circle>
```

### Hover Effects

```xml
<rect x="50" y="50" width="100" height="100" fill="blue">
  <animate
    attributeName="fill"
    to="red"
    dur="0.2s"
    begin="mouseover"
    end="mouseout"
    fill="freeze" />
</rect>
```

### Repeat on Event

```xml
<circle cx="100" cy="100" r="40" fill="green">
  <animate
    attributeName="r"
    values="40; 60; 40"
    dur="0.5s"
    begin="click"
    repeatCount="1" />
</circle>
```

## Practical Examples

### Example 1: Loading Spinner

```xml
<svg viewBox="0 0 100 100">
  <circle cx="50" cy="50" r="40"
          fill="none" stroke="blue" stroke-width="8"
          stroke-dasharray="63 189"
          stroke-linecap="round">
    <animateTransform
      attributeName="transform"
      type="rotate"
      from="0 50 50"
      to="360 50 50"
      dur="1s"
      repeatCount="indefinite" />
  </circle>
</svg>
```

### Example 2: Pulsing Heart

```xml
<svg viewBox="0 0 100 100">
  <path d="M50,90 C20,70 5,50 5,35 C5,20 15,10 25,10 C35,10 45,20 50,30 C55,20 65,10 75,10 C85,10 95,20 95,35 C95,50 80,70 50,90 Z"
        fill="red">
    <animateTransform
      attributeName="transform"
      type="scale"
      values="1; 1.2; 1"
      keyTimes="0; 0.5; 1"
      dur="0.8s"
      repeatCount="indefinite"
      additive="sum" />
  </path>
</svg>
```

### Example 3: Bouncing Ball

```xml
<svg viewBox="0 0 400 400">
  <circle cx="200" cy="50" r="20" fill="red">
    <animate
      attributeName="cy"
      values="50; 350; 50"
      keyTimes="0; 0.5; 1"
      keySplines="0.5 0 0.5 1; 0.5 0 0.5 1"
      calcMode="spline"
      dur="2s"
      repeatCount="indefinite" />

    <!-- Squash on impact -->
    <animateTransform
      attributeName="transform"
      type="scale"
      values="1 1; 1.3 0.7; 1 1"
      keyTimes="0; 0.5; 1"
      dur="2s"
      repeatCount="indefinite"
      additive="sum" />
  </circle>
</svg>
```

### Example 4: Path Drawing Animation

```xml
<svg viewBox="0 0 400 200">
  <path id="signature"
        d="M 50,100 Q 100,50 150,100 T 250,100 Q 300,50 350,100"
        fill="none" stroke="blue" stroke-width="3"
        stroke-dasharray="1000"
        stroke-dashoffset="1000">
    <animate
      attributeName="stroke-dashoffset"
      from="1000" to="0"
      dur="3s"
      fill="freeze" />
  </path>
</svg>
```

### Example 5: SVG Morphing

```xml
<svg viewBox="0 0 200 200">
  <path fill="blue">
    <!-- Circle to square -->
    <animate
      attributeName="d"
      dur="2s"
      repeatCount="indefinite"
      values="
        M 100,50 A 50,50 0 1,1 100,49.9 Z;
        M 50,50 L 150,50 L 150,150 L 50,150 Z;
        M 100,50 A 50,50 0 1,1 100,49.9 Z
      " />
  </path>
</svg>
```

## Animation Performance

### Best Practices

1. **Use CSS transforms when possible** (GPU accelerated)
2. **Minimize simultaneous animations**
3. **Use `will-change`** to hint browser
4. **Avoid animating layout properties** (x, y, width, height)
5. **Prefer transform over position changes**

```xml
<!-- Slow: Changes position -->
<animate attributeName="cx" ... />

<!-- Fast: Uses transform (can be GPU accelerated) -->
<animateTransform attributeName="transform" type="translate" ... />
```

### RequestAnimationFrame for Smooth Animations

```javascript
function smoothAnimate(element, property, from, to, duration) {
  const startTime = performance.now();

  function update(currentTime) {
    const elapsed = currentTime - startTime;
    const progress = Math.min(elapsed / duration, 1);

    const value = from + (to - from) * progress;
    element.setAttribute(property, value);

    if (progress < 1) {
      requestAnimationFrame(update);
    }
  }

  requestAnimationFrame(update);
}
```

## Browser Support Notes

**SMIL Status:**
- Supported in all modern browsers
- Was deprecated in Chrome but support restored
- Works in Firefox, Safari, Edge
- IE11: No support (use CSS or JS instead)

**Fallback strategy:**
```javascript
if (!document.createElementNS('http://www.w3.org/2000/svg', 'animate').beginElement) {
  // SMIL not supported, use CSS/JS
}
```

## Exercises

1. Create a traffic light animation sequence
2. Build a rocket launch animation
3. Make an animated logo reveal
4. Create a typing text effect
5. Build a morphing shapes animation
6. Make an animated chart/graph
7. Create a physics-based pendulum
8. Build an interactive game sprite animation

## Resources

### Videos
- [SVG Animation Tutorial - Fireship](https://www.youtube.com/watch?v=UTHgr6NLeEw)
- [SMIL Animation - Sara Soueidan](https://www.youtube.com/watch?v=R7VbQf-uTjo)
- [SVG Path Animation](https://www.youtube.com/watch?v=gWai7fYp9PY)

### Articles
- [SVG Animation - MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/SVG_animation_with_SMIL)
- [Guide to SVG Animations - CSS-Tricks](https://css-tricks.com/guide-svg-animations-smil/)
- [Animating SVG - Sara Soueidan](https://www.sarasoueidan.com/blog/svg-animation/)

### Tools
- [SVGOMG - Optimizer](https://jakearchibald.github.io/svgomg/)
- [SVG Artista - Animation Tool](https://svgartista.net/)

## Key Takeaways

1. Three animation methods: SMIL, CSS, JavaScript
2. `<animate>` for attributes, `<animateTransform>` for transforms
3. `<animateMotion>` for path-based movement
4. Use `begin` and `end` for timing control
5. Chain animations with id.begin/id.end
6. `fill="freeze"` to keep final state
7. `calcMode="spline"` with `keySplines` for easing
8. Interactive triggers: click, mouseover, mouseout

## Next Steps
Continue to [12-css-animations-with-svg.md](./12-css-animations-with-svg.md) to learn modern CSS-based animation techniques.
