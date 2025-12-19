# Easing Functions

## Mental Model: The "Feel" of Motion

Easing = **How** something moves, not just **what** it moves to.

Think of it like:
- **Linear**: Robot (constant speed, no personality)
- **Ease-out**: Car braking (fast start, gentle stop)
- **Ease-in**: Car accelerating (slow start, fast end)
- **Ease-in-out**: Natural movement (slow start, fast middle, slow end)

**Formula:** `value = from + (to - from) × easing(progress)`

Where `progress` ∈ [0, 1]

## Linear (No Easing)

```javascript
function linear(t) {
  return t;
}
```

**When to use:** Mechanical motion, constant rotation, scrolling ticker

## Standard Easing Functions

### Quadratic (Power of 2)

```javascript
function easeInQuad(t) {
  return t * t;
}

function easeOutQuad(t) {
  return t * (2 - t);
}

function easeInOutQuad(t) {
  return t < 0.5
    ? 2 * t * t
    : -1 + (4 - 2 * t) * t;
}
```

**Feel:** Gentle acceleration/deceleration

### Cubic (Power of 3)

```javascript
function easeInCubic(t) {
  return t * t * t;
}

function easeOutCubic(t) {
  return (--t) * t * t + 1;
}

function easeInOutCubic(t) {
  return t < 0.5
    ? 4 * t * t * t
    : (t - 1) * (2 * t - 2) * (2 * t - 2) + 1;
}
```

**Feel:** More pronounced than quadratic

### Quartic (Power of 4)

```javascript
function easeInQuart(t) {
  return t * t * t * t;
}

function easeOutQuart(t) {
  return 1 - (--t) * t * t * t;
}

function easeInOutQuart(t) {
  return t < 0.5
    ? 8 * t * t * t * t
    : 1 - 8 * (--t) * t * t * t;
}
```

**Feel:** Strong acceleration/deceleration

### Quintic (Power of 5)

```javascript
function easeInQuint(t) {
  return t * t * t * t * t;
}

function easeOutQuint(t) {
  return 1 + (--t) * t * t * t * t;
}

function easeInOutQuint(t) {
  return t < 0.5
    ? 16 * t * t * t * t * t
    : 1 + 16 * (--t) * t * t * t * t;
}
```

**Feel:** Very strong

## Specialized Easing Functions

### Sine Wave

```javascript
function easeInSine(t) {
  return 1 - Math.cos((t * Math.PI) / 2);
}

function easeOutSine(t) {
  return Math.sin((t * Math.PI) / 2);
}

function easeInOutSine(t) {
  return -(Math.cos(Math.PI * t) - 1) / 2;
}
```

**Feel:** Very smooth, organic

**When to use:** Natural objects, UI transitions

### Exponential

```javascript
function easeInExpo(t) {
  return t === 0 ? 0 : Math.pow(2, 10 * t - 10);
}

function easeOutExpo(t) {
  return t === 1 ? 1 : 1 - Math.pow(2, -10 * t);
}

function easeInOutExpo(t) {
  return t === 0
    ? 0
    : t === 1
    ? 1
    : t < 0.5
    ? Math.pow(2, 20 * t - 10) / 2
    : (2 - Math.pow(2, -20 * t + 10)) / 2;
}
```

**Feel:** Very dramatic change at end

**When to use:** Dramatic effects, explosions

### Circular

```javascript
function easeInCirc(t) {
  return 1 - Math.sqrt(1 - Math.pow(t, 2));
}

function easeOutCirc(t) {
  return Math.sqrt(1 - Math.pow(t - 1, 2));
}

function easeInOutCirc(t) {
  return t < 0.5
    ? (1 - Math.sqrt(1 - Math.pow(2 * t, 2))) / 2
    : (Math.sqrt(1 - Math.pow(-2 * t + 2, 2)) + 1) / 2;
}
```

**Feel:** Smooth acceleration, follows circular arc

## Back (Overshoot)

```javascript
function easeInBack(t) {
  const c1 = 1.70158;
  const c3 = c1 + 1;
  return c3 * t * t * t - c1 * t * t;
}

function easeOutBack(t) {
  const c1 = 1.70158;
  const c3 = c1 + 1;
  return 1 + c3 * Math.pow(t - 1, 3) + c1 * Math.pow(t - 1, 2);
}

function easeInOutBack(t) {
  const c1 = 1.70158;
  const c2 = c1 * 1.525;

  return t < 0.5
    ? (Math.pow(2 * t, 2) * ((c2 + 1) * 2 * t - c2)) / 2
    : (Math.pow(2 * t - 2, 2) * ((c2 + 1) * (t * 2 - 2) + c2) + 2) / 2;
}
```

**Feel:** Pulls back before moving forward (or overshoots)

**When to use:** Playful UI, attention-grabbing

**Customization:**
```javascript
function easeOutBackCustom(t, overshoot = 1.70158) {
  const c = overshoot + 1;
  return 1 + c * Math.pow(t - 1, 3) + overshoot * Math.pow(t - 1, 2);
}
```

## Elastic (Bounce/Spring)

```javascript
function easeInElastic(t) {
  const c4 = (2 * Math.PI) / 3;

  return t === 0
    ? 0
    : t === 1
    ? 1
    : -Math.pow(2, 10 * t - 10) * Math.sin((t * 10 - 10.75) * c4);
}

function easeOutElastic(t) {
  const c4 = (2 * Math.PI) / 3;

  return t === 0
    ? 0
    : t === 1
    ? 1
    : Math.pow(2, -10 * t) * Math.sin((t * 10 - 0.75) * c4) + 1;
}

function easeInOutElastic(t) {
  const c5 = (2 * Math.PI) / 4.5;

  return t === 0
    ? 0
    : t === 1
    ? 1
    : t < 0.5
    ? -(Math.pow(2, 20 * t - 10) * Math.sin((20 * t - 11.125) * c5)) / 2
    : (Math.pow(2, -20 * t + 10) * Math.sin((20 * t - 11.125) * c5)) / 2 + 1;
}
```

**Feel:** Spring/rubber band effect

**When to use:** Playful animations, notifications

**Customization:**
```javascript
function easeOutElasticCustom(t, amplitude = 1, period = 0.3) {
  if (t === 0 || t === 1) return t;

  const s = period / 4;
  return (
    amplitude * Math.pow(2, -10 * t) * Math.sin((t - s) * (2 * Math.PI) / period) + 1
  );
}
```

## Bounce

```javascript
function easeOutBounce(t) {
  const n1 = 7.5625;
  const d1 = 2.75;

  if (t < 1 / d1) {
    return n1 * t * t;
  } else if (t < 2 / d1) {
    return n1 * (t -= 1.5 / d1) * t + 0.75;
  } else if (t < 2.5 / d1) {
    return n1 * (t -= 2.25 / d1) * t + 0.9375;
  } else {
    return n1 * (t -= 2.625 / d1) * t + 0.984375;
  }
}

function easeInBounce(t) {
  return 1 - easeOutBounce(1 - t);
}

function easeInOutBounce(t) {
  return t < 0.5
    ? (1 - easeOutBounce(1 - 2 * t)) / 2
    : (1 + easeOutBounce(2 * t - 1)) / 2;
}
```

**Feel:** Like a bouncing ball

**When to use:** Playful effects, physical simulations

## Cubic Bezier (Custom Curves)

```javascript
function cubicBezier(p1x, p1y, p2x, p2y) {
  // Newton-Raphson iteration for finding t
  function sampleCurveX(t) {
    return ((1 - 3 * p2x + 3 * p1x) * t * t * t +
            (3 * p2x - 6 * p1x) * t * t +
            (3 * p1x) * t);
  }

  function sampleCurveY(t) {
    return ((1 - 3 * p2y + 3 * p1y) * t * t * t +
            (3 * p2y - 6 * p1y) * t * t +
            (3 * p1y) * t);
  }

  function solveCurveX(x) {
    let t = x;
    for (let i = 0; i < 8; i++) {
      const x2 = sampleCurveX(t) - x;
      if (Math.abs(x2) < 0.001) break;

      const d = (3 * (1 - 3 * p2x + 3 * p1x) * t * t +
                 2 * (3 * p2x - 6 * p1x) * t +
                 (3 * p1x));

      if (Math.abs(d) < 0.000001) break;
      t -= x2 / d;
    }
    return t;
  }

  return function(t) {
    if (t === 0 || t === 1) return t;
    return sampleCurveY(solveCurveX(t));
  };
}

// CSS ease equivalents
const ease = cubicBezier(0.25, 0.1, 0.25, 1);
const easeIn = cubicBezier(0.42, 0, 1, 1);
const easeOut = cubicBezier(0, 0, 0.58, 1);
const easeInOut = cubicBezier(0.42, 0, 0.58, 1);

// Custom curves
const customCurve = cubicBezier(0.68, -0.55, 0.265, 1.55); // Anticipation
```

**When to use:** Precise control, matching CSS animations

**Tool:** [cubic-bezier.com](https://cubic-bezier.com/)

## Applying Easing Functions

### Basic Application

```javascript
function animate(element, property, from, to, duration, easingFn) {
  const startTime = performance.now();

  function update(timestamp) {
    const elapsed = timestamp - startTime;
    const progress = Math.min(elapsed / duration, 1);
    const eased = easingFn(progress);

    const value = from + (to - from) * eased;
    element.setAttribute(property, value);

    if (progress < 1) {
      requestAnimationFrame(update);
    }
  }

  requestAnimationFrame(update);
}

// Usage
animate(circle, 'cx', 50, 350, 2000, easeOutBounce);
```

### Multiple Properties

```javascript
function animateMultiple(element, animations, duration, easingFn) {
  const startTime = performance.now();

  function update(timestamp) {
    const elapsed = timestamp - startTime;
    const progress = Math.min(elapsed / duration, 1);
    const eased = easingFn(progress);

    animations.forEach(({ property, from, to }) => {
      const value = from + (to - from) * eased;
      element.setAttribute(property, value);
    });

    if (progress < 1) {
      requestAnimationFrame(update);
    }
  }

  requestAnimationFrame(update);
}

// Usage
animateMultiple(circle, [
  { property: 'cx', from: 50, to: 350 },
  { property: 'cy', from: 100, to: 300 },
  { property: 'r', from: 20, to: 50 }
], 2000, easeInOutQuart);
```

### Different Easing Per Property

```javascript
function animateComplex(element, animations, duration) {
  const startTime = performance.now();

  function update(timestamp) {
    const elapsed = timestamp - startTime;
    const progress = Math.min(elapsed / duration, 1);

    animations.forEach(({ property, from, to, easing }) => {
      const eased = easing(progress);
      const value = from + (to - from) * eased;
      element.setAttribute(property, value);
    });

    if (progress < 1) {
      requestAnimationFrame(update);
    }
  }

  requestAnimationFrame(update);
}

// Usage
animateComplex(circle, [
  { property: 'cx', from: 50, to: 350, easing: easeInOutCubic },
  { property: 'cy', from: 100, to: 300, easing: easeOutBounce },
  { property: 'r', from: 20, to: 50, easing: linear }
], 2000);
```

## Easing Composition

### Sequential Easing

```javascript
function easingSequence(...easings) {
  return function(t) {
    const step = 1 / easings.length;
    const index = Math.min(Math.floor(t / step), easings.length - 1);
    const localT = (t - index * step) / step;
    return (index + easings[index](localT)) / easings.length;
  };
}

// Three-phase animation
const phased = easingSequence(easeInQuad, linear, easeOutQuad);
```

### Reverse Easing

```javascript
function reverse(easingFn) {
  return function(t) {
    return 1 - easingFn(1 - t);
  };
}

// Create ease-in from ease-out
const easeInFromOut = reverse(easeOutQuad);
```

### Mirror Easing

```javascript
function mirror(easingFn) {
  return function(t) {
    return t < 0.5
      ? easingFn(t * 2) / 2
      : 1 - easingFn((1 - t) * 2) / 2;
  };
}

// Create ease-in-out from ease-in
const easeInOutFromIn = mirror(easeInQuad);
```

## Practical Examples

### Staggered Animations

```javascript
function staggerAnimation(elements, property, from, to, duration, delay, easingFn) {
  elements.forEach((element, index) => {
    setTimeout(() => {
      animate(element, property, from, to, duration, easingFn);
    }, index * delay);
  });
}

// Usage
const circles = document.querySelectorAll('.circle');
staggerAnimation(circles, 'cy', 100, 300, 1000, 100, easeOutQuart);
```

### Chained Different Easings

```javascript
function chainEasings(element, property, values, easings, durations) {
  let currentIndex = 0;

  function animateNext() {
    if (currentIndex >= values.length - 1) return;

    const from = values[currentIndex];
    const to = values[currentIndex + 1];
    const duration = durations[currentIndex];
    const easing = easings[currentIndex];

    const startTime = performance.now();

    function update(timestamp) {
      const elapsed = timestamp - startTime;
      const progress = Math.min(elapsed / duration, 1);
      const eased = easing(progress);

      const value = from + (to - from) * eased;
      element.setAttribute(property, value);

      if (progress < 1) {
        requestAnimationFrame(update);
      } else {
        currentIndex++;
        animateNext();
      }
    }

    requestAnimationFrame(update);
  }

  animateNext();
}

// Usage: Different easing for each segment
chainEasings(
  circle,
  'cx',
  [50, 200, 150, 350],
  [easeInQuad, easeOutBounce, easeInOutCubic],
  [1000, 1500, 1000]
);
```

### Spring Physics

```javascript
function spring(damping = 10, stiffness = 100, mass = 1) {
  return function(t) {
    const omega = Math.sqrt(stiffness / mass);
    const zeta = damping / (2 * Math.sqrt(stiffness * mass));

    if (zeta < 1) {
      // Under-damped
      const omegaD = omega * Math.sqrt(1 - zeta * zeta);
      return 1 - Math.exp(-zeta * omega * t) *
        (Math.cos(omegaD * t) + (zeta * omega / omegaD) * Math.sin(omegaD * t));
    } else {
      // Over-damped or critically damped
      return 1 - Math.exp(-omega * t) * (1 + omega * t);
    }
  };
}

// Usage
const bouncySpring = spring(5, 100, 1); // Low damping = bouncy
const softSpring = spring(20, 100, 1);  // High damping = soft
```

## CSS Integration

### Using in CSS Animations

```css
/* Cubic bezier in CSS */
@keyframes slide {
  to { transform: translateX(100px); }
}

.element {
  animation: slide 1s cubic-bezier(0.68, -0.55, 0.265, 1.55);
}
```

### CSS Variables + JS Easing

```javascript
function animateWithCSS(element, property, from, to, duration, easingFn) {
  element.style.setProperty('--from', from);

  const startTime = performance.now();

  function update(timestamp) {
    const elapsed = timestamp - startTime;
    const progress = Math.min(elapsed / duration, 1);
    const eased = easingFn(progress);
    const value = from + (to - from) * eased;

    element.style.setProperty('--value', value);

    if (progress < 1) {
      requestAnimationFrame(update);
    }
  }

  requestAnimationFrame(update);
}
```

```css
.element {
  transform: translateX(calc(var(--value) * 1px));
}
```

## Visualizing Easing Functions

```javascript
function visualizeEasing(svg, easingFn, name) {
  const points = [];
  const steps = 100;

  for (let i = 0; i <= steps; i++) {
    const t = i / steps;
    const value = easingFn(t);

    const x = 10 + t * 380;
    const y = 290 - value * 280; // Flip Y

    points.push(`${x},${y}`);
  }

  const path = document.createElementNS('http://www.w3.org/2000/svg', 'polyline');
  path.setAttribute('points', points.join(' '));
  path.setAttribute('fill', 'none');
  path.setAttribute('stroke', 'blue');
  path.setAttribute('stroke-width', '2');

  svg.appendChild(path);

  // Add label
  const text = document.createElementNS('http://www.w3.org/2000/svg', 'text');
  text.setAttribute('x', '200');
  text.setAttribute('y', '20');
  text.setAttribute('text-anchor', 'middle');
  text.textContent = name;
  svg.appendChild(text);
}

// Visualize all easings
visualizeEasing(svg1, linear, 'Linear');
visualizeEasing(svg2, easeInQuad, 'Ease In Quad');
visualizeEasing(svg3, easeOutBounce, 'Ease Out Bounce');
```

## Exercises

1. Create an easing function visualizer
2. Build a comparison tool for different easings
3. Make a bouncing ball with perfect physics
4. Create custom spring physics
5. Build a menu with staggered easing
6. Make a morphing animation with different easings
7. Create a pendulum with realistic easing
8. Build an interactive easing playground

## Resources

### Tools
- [Cubic Bezier Generator](https://cubic-bezier.com/)
- [Easing Functions Cheat Sheet](https://easings.net/)
- [Ceaser - CSS Easing Animation Tool](https://matthewlein.com/tools/ceaser)

### Articles
- [Easing Functions - MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/easing-function)
- [Understanding Easing](https://css-tricks.com/ease-y-breezy-a-primer-on-easing-functions/)
- [The Art of Easing](https://medium.com/@dtinth/ease-in-out-the-sigmoid-factory-c5116d8abce9)

### Libraries
- [Tween.js](https://github.com/tweenjs/tween.js) - Classic tweening
- [GSAP Ease Visualizer](https://greensock.com/ease-visualizer/) - Interactive tool

## Key Takeaways

1. Easing determines the "feel" of animation
2. Linear = constant speed (boring)
3. Ease-out = natural stop (most common)
4. Ease-in = acceleration (dramatic starts)
5. Bounce/elastic = playful, attention-grabbing
6. Back = anticipation/overshoot
7. Cubic bezier = precise custom curves
8. Different properties can have different easings
9. Spring physics for natural motion
10. Visualize easings to understand them

## Next Steps
Continue to [15-motion-paths-and-morph.md](./15-motion-paths-and-morph.md) to learn about path-based animations.
