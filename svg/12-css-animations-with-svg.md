# CSS Animations with SVG

## Mental Model: CSS Keyframes Meet SVG

CSS animations on SVG work just like on HTML:
- **@keyframes**: Define animation timeline
- **animation**: Apply to SVG elements
- **transition**: Smooth property changes
- Bonus: CSS transforms are GPU-accelerated!

## CSS Transitions

### Basic Transitions

```css
.circle {
  transition: all 0.3s ease-in-out;
}

.circle:hover {
  fill: red;
  r: 50;
  transform: scale(1.2);
}
```

```xml
<svg viewBox="0 0 200 200">
  <circle class="circle" cx="100" cy="100" r="30" fill="blue" />
</svg>
```

### Transition Specific Properties

```css
.rect {
  fill: blue;
  transform: translateX(0);
  transition-property: fill, transform;
  transition-duration: 0.3s, 0.5s;
  transition-timing-function: ease, cubic-bezier(0.68, -0.55, 0.265, 1.55);
  transition-delay: 0s, 0.1s;
}

.rect:hover {
  fill: red;
  transform: translateX(100px);
}
```

**Shorthand:**
```css
transition: property duration timing-function delay;
```

### Timing Functions

```css
/* Built-in easing */
.ease { transition-timing-function: ease; }
.ease-in { transition-timing-function: ease-in; }
.ease-out { transition-timing-function: ease-out; }
.ease-in-out { transition-timing-function: ease-in-out; }
.linear { transition-timing-function: linear; }

/* Custom cubic bezier */
.custom { transition-timing-function: cubic-bezier(0.68, -0.55, 0.265, 1.55); }

/* Steps */
.steps { transition-timing-function: steps(4, end); }
```

## CSS Animations

### Basic @keyframes

```css
@keyframes pulse {
  0% {
    transform: scale(1);
    opacity: 1;
  }
  50% {
    transform: scale(1.2);
    opacity: 0.7;
  }
  100% {
    transform: scale(1);
    opacity: 1;
  }
}

.pulsing-circle {
  animation: pulse 1s ease-in-out infinite;
}
```

```xml
<circle class="pulsing-circle" cx="100" cy="100" r="30" fill="red" />
```

### Animation Properties

```css
.animated {
  animation-name: slideIn;
  animation-duration: 1s;
  animation-timing-function: ease-out;
  animation-delay: 0.5s;
  animation-iteration-count: 3;
  animation-direction: alternate;
  animation-fill-mode: forwards;
  animation-play-state: running;
}

/* Shorthand */
.animated {
  animation: slideIn 1s ease-out 0.5s 3 alternate forwards;
}
```

**`animation-iteration-count`:**
- Number (e.g., 3)
- `infinite`

**`animation-direction`:**
- `normal`: 0% → 100%
- `reverse`: 100% → 0%
- `alternate`: 0% → 100% → 0%
- `alternate-reverse`: 100% → 0% → 100%

**`animation-fill-mode`:**
- `none`: No styles before/after
- `forwards`: Keep final state
- `backwards`: Use first keyframe during delay
- `both`: Both forwards and backwards

**`animation-play-state`:**
- `running`
- `paused` (useful for JS control)

### Multiple Animations

```css
.complex {
  animation:
    spin 2s linear infinite,
    colorShift 3s ease-in-out infinite,
    pulse 1s ease-in-out infinite;
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

@keyframes colorShift {
  0% { fill: red; }
  33% { fill: yellow; }
  66% { fill: green; }
  100% { fill: red; }
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}
```

## SVG-Specific CSS Animations

### Animating SVG Presentation Attributes

```css
@keyframes colorChange {
  0% {
    fill: blue;
    stroke: black;
    stroke-width: 2;
  }
  50% {
    fill: red;
    stroke: yellow;
    stroke-width: 5;
  }
  100% {
    fill: blue;
    stroke: black;
    stroke-width: 2;
  }
}

.animated-shape {
  animation: colorChange 3s ease-in-out infinite;
}
```

### Stroke Dash Animations

**Path drawing effect:**

```css
.path {
  stroke-dasharray: 1000;
  stroke-dashoffset: 1000;
  animation: draw 3s ease-out forwards;
}

@keyframes draw {
  to {
    stroke-dashoffset: 0;
  }
}
```

```xml
<path class="path"
      d="M 10,50 Q 100,10 190,50"
      fill="none" stroke="blue" stroke-width="3" />
```

**Dynamic calculation:**

```javascript
const path = document.querySelector('.path');
const length = path.getTotalLength();

path.style.strokeDasharray = length;
path.style.strokeDashoffset = length;
```

**Marching ants:**

```css
.dashed {
  stroke-dasharray: 10 5;
  animation: march 0.5s linear infinite;
}

@keyframes march {
  to {
    stroke-dashoffset: -15;
  }
}
```

### Transform Animations

```css
@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-50px); }
}

@keyframes scaleUp {
  from { transform: scale(1); }
  to { transform: scale(1.5); }
}

/* Combine transforms */
@keyframes complex {
  0% { transform: translate(0, 0) rotate(0deg) scale(1); }
  100% { transform: translate(100px, 50px) rotate(360deg) scale(1.5); }
}
```

**Transform Origin:**

```css
.rotating {
  transform-origin: center;  /* or 50% 50% */
  animation: spin 2s linear infinite;
}

.rotating-corner {
  transform-origin: top left;
  animation: spin 2s linear infinite;
}
```

### Gradient Animations

**Note:** Can't directly animate gradients, but can animate elements using gradients or animate gradient stops:

```css
/* Animate gradient offset */
.gradient-bg {
  background: linear-gradient(90deg, red, blue);
  background-size: 200% 100%;
  animation: gradientSlide 3s ease infinite;
}

@keyframes gradientSlide {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}
```

```xml
<!-- Animated gradient stop -->
<defs>
  <linearGradient id="animGrad">
    <stop offset="0%" stop-color="red">
      <animate attributeName="stop-color"
               values="red; yellow; red"
               dur="3s" repeatCount="indefinite" />
    </stop>
    <stop offset="100%" stop-color="blue" />
  </linearGradient>
</defs>

<rect fill="url(#animGrad)" width="200" height="100" />
```

## Practical Examples

### Example 1: Loading Spinner

```css
.spinner {
  transform-origin: center;
  animation: rotate 1s linear infinite;
}

@keyframes rotate {
  to { transform: rotate(360deg); }
}

.spinner-path {
  stroke-dasharray: 90, 150;
  stroke-dashoffset: 0;
  stroke-linecap: round;
  animation: dash 1.5s ease-in-out infinite;
}

@keyframes dash {
  0% {
    stroke-dasharray: 1, 150;
    stroke-dashoffset: 0;
  }
  50% {
    stroke-dasharray: 90, 150;
    stroke-dashoffset: -35;
  }
  100% {
    stroke-dasharray: 90, 150;
    stroke-dashoffset: -124;
  }
}
```

```xml
<svg viewBox="0 0 50 50" class="spinner">
  <circle class="spinner-path" cx="25" cy="25" r="20"
          fill="none" stroke="#3498db" stroke-width="4" />
</svg>
```

### Example 2: Morphing Button

```css
.button-bg {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.button:hover .button-bg {
  fill: #2ecc71;
  transform: scale(1.05);
}

.button-text {
  transition: transform 0.3s ease;
}

.button:hover .button-text {
  transform: translateY(-2px);
}
```

```xml
<svg viewBox="0 0 200 60" class="button">
  <rect class="button-bg" x="10" y="10" width="180" height="40"
        rx="20" fill="#3498db" />
  <text class="button-text" x="100" y="35"
        text-anchor="middle" fill="white" font-size="16">
    Click Me
  </text>
</svg>
```

### Example 3: Animated Logo Reveal

```css
@keyframes drawPath {
  to {
    stroke-dashoffset: 0;
  }
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: scale(0.9);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

.logo-path {
  stroke-dasharray: 1000;
  stroke-dashoffset: 1000;
  animation: drawPath 2s ease-out forwards;
}

.logo-fill {
  opacity: 0;
  animation: fadeIn 0.5s ease-out 2s forwards;
}
```

### Example 4: Pulsing Notification Badge

```css
@keyframes pulse {
  0% {
    transform: scale(1);
    opacity: 1;
  }
  50% {
    transform: scale(1.2);
    opacity: 0.8;
  }
  100% {
    transform: scale(1);
    opacity: 1;
  }
}

@keyframes ring {
  0% {
    transform: scale(1);
    opacity: 1;
  }
  100% {
    transform: scale(1.5);
    opacity: 0;
  }
}

.badge {
  animation: pulse 2s ease-in-out infinite;
}

.badge-ring {
  animation: ring 2s ease-out infinite;
}
```

### Example 5: Floating Animation

```css
@keyframes float {
  0%, 100% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(-20px);
  }
}

@keyframes sway {
  0%, 100% {
    transform: translateX(0px);
  }
  50% {
    transform: translateX(10px);
  }
}

.floating-icon {
  animation:
    float 3s ease-in-out infinite,
    sway 4s ease-in-out infinite;
}
```

### Example 6: Glitch Effect

```css
@keyframes glitch {
  0%, 100% {
    transform: translate(0);
  }
  33% {
    transform: translate(-5px, 5px);
  }
  66% {
    transform: translate(5px, -5px);
  }
}

@keyframes glitchColor {
  0%, 100% {
    filter: none;
  }
  33% {
    filter: hue-rotate(90deg);
  }
  66% {
    filter: hue-rotate(-90deg);
  }
}

.glitch {
  animation:
    glitch 0.3s infinite,
    glitchColor 0.3s infinite;
}
```

## Interactive Animations

### Hover Effects

```css
.interactive-circle {
  fill: blue;
  transform: scale(1);
  transition: all 0.3s cubic-bezier(0.68, -0.55, 0.265, 1.55);
}

.interactive-circle:hover {
  fill: red;
  transform: scale(1.3);
  filter: drop-shadow(0 0 10px rgba(255, 0, 0, 0.7));
}
```

### Click Animations

```css
.clickable {
  cursor: pointer;
  transition: transform 0.1s ease;
}

.clickable:active {
  transform: scale(0.95);
}

/* Add with JavaScript */
.clicked {
  animation: clickPulse 0.4s ease-out;
}

@keyframes clickPulse {
  0% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.2);
  }
  100% {
    transform: scale(1);
  }
}
```

```javascript
element.addEventListener('click', () => {
  element.classList.add('clicked');
  setTimeout(() => element.classList.remove('clicked'), 400);
});
```

### State-Based Animations

```css
.toggle {
  transition: transform 0.3s ease;
}

.toggle.on {
  transform: translateX(40px);
  fill: green;
}

.toggle.off {
  transform: translateX(0);
  fill: gray;
}
```

## Performance Optimization

### Will-Change Hint

```css
.animated {
  will-change: transform, opacity;
  /* Remove after animation completes */
}

.animated.done {
  will-change: auto;
}
```

### GPU Acceleration

**Fast (GPU-accelerated):**
- `transform: translate(), rotate(), scale()`
- `opacity`
- `filter` (some)

**Slow (CPU-rendered):**
- `x`, `y`, `width`, `height` attributes
- `cx`, `cy`, `r`
- Layout properties

```css
/* Slow */
@keyframes moveSlow {
  to { x: 100; }
}

/* Fast */
@keyframes moveFast {
  to { transform: translateX(100px); }
}
```

### Reduce Paint Operations

```css
/* Force layer creation */
.optimized {
  transform: translateZ(0);
  /* or */
  will-change: transform;
}
```

## Animation Libraries Integration

### Animate.css with SVG

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css"/>

<svg viewBox="0 0 200 200">
  <circle class="animate__animated animate__bounce animate__infinite"
          cx="100" cy="100" r="30" fill="red" />
</svg>
```

## Debugging Animations

### Chrome DevTools

```javascript
// Slow down all animations
document.documentElement.style.animationDuration = '5s';
document.documentElement.style.transitionDuration = '5s';

// Pause all animations
document.getAnimations().forEach(anim => anim.pause());

// Resume
document.getAnimations().forEach(anim => anim.play());
```

### Animation Events

```javascript
element.addEventListener('animationstart', (e) => {
  console.log('Animation started:', e.animationName);
});

element.addEventListener('animationiteration', (e) => {
  console.log('Animation iteration');
});

element.addEventListener('animationend', (e) => {
  console.log('Animation ended');
  // Clean up or trigger next animation
});

element.addEventListener('transitionend', (e) => {
  console.log('Transition ended:', e.propertyName);
});
```

## Exercises

1. Create a loading spinner with custom easing
2. Build an animated menu icon (hamburger → X)
3. Make a typing text effect
4. Create a wave/ripple effect on click
5. Build an animated chart/graph reveal
6. Make a morphing shapes demo
7. Create a particle burst effect
8. Build an animated SVG illustration

## Resources

### Videos
- [CSS Animations Tutorial - Web Dev Simplified](https://www.youtube.com/watch?v=HZHHBwzmJLk)
- [SVG CSS Animation - DesignCourse](https://www.youtube.com/watch?v=UTHgr6NLeEw)

### Articles
- [CSS Animation - MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Animations)
- [Animating SVG with CSS - CSS-Tricks](https://css-tricks.com/animating-svg-css/)
- [High Performance Animations](https://www.html5rocks.com/en/tutorials/speed/high-performance-animations/)

### Tools
- [Cubic Bezier Generator](https://cubic-bezier.com/)
- [Keyframes App](https://keyframes.app/)
- [Animista](https://animista.net/)

## Key Takeaways

1. CSS animations work on SVG elements
2. Use `@keyframes` to define animation timeline
3. `transform` and `opacity` are GPU-accelerated
4. `stroke-dasharray` + `stroke-dashoffset` for path drawing
5. `will-change` hints browser about animations
6. Avoid animating layout properties (x, y, width, height)
7. Use `transform-origin` to control rotation point
8. Animation events for sequencing and cleanup

## Next Steps
Continue to [13-javascript-svg-animation.md](./13-javascript-svg-animation.md) for maximum control over animations.
