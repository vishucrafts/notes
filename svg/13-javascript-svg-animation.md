# JavaScript SVG Animation

## Mental Model: Frame-by-Frame Control

JavaScript animation = **Full control** over every aspect:
- Calculate positions/values each frame
- Complex logic and interactions
- Physics simulations
- Data-driven animations

**Core Pattern:**
```javascript
function animate() {
  // 1. Update state
  // 2. Apply changes to DOM
  // 3. Request next frame
  requestAnimationFrame(animate);
}
```

## RequestAnimationFrame

### The Foundation

```javascript
let x = 0;

function animate(timestamp) {
  x += 2;

  circle.setAttribute('cx', x);

  if (x < 400) {
    requestAnimationFrame(animate);
  }
}

requestAnimationFrame(animate);
```

**Why requestAnimationFrame?**
- Syncs with browser's repaint (60fps)
- Pauses when tab inactive (saves battery)
- Provides high-precision timestamp
- Better performance than setInterval/setTimeout

### Timestamp and Delta Time

```javascript
let lastTime = 0;

function animate(timestamp) {
  const deltaTime = timestamp - lastTime;
  lastTime = timestamp;

  // Move at consistent speed regardless of frame rate
  const speed = 100; // pixels per second
  x += speed * (deltaTime / 1000);

  circle.setAttribute('cx', x);
  requestAnimationFrame(animate);
}

requestAnimationFrame(animate);
```

**Mental Model:** Delta time = time since last frame. Multiply by speed for frame-rate independent movement.

## Basic Animation Patterns

### Pattern 1: Linear Motion

```javascript
class LinearAnimation {
  constructor(element, property, from, to, duration) {
    this.element = element;
    this.property = property;
    this.from = from;
    this.to = to;
    this.duration = duration;
    this.startTime = null;
  }

  start() {
    this.startTime = null;

    const animate = (timestamp) => {
      if (!this.startTime) this.startTime = timestamp;

      const elapsed = timestamp - this.startTime;
      const progress = Math.min(elapsed / this.duration, 1);

      const value = this.from + (this.to - this.from) * progress;
      this.element.setAttribute(this.property, value);

      if (progress < 1) {
        requestAnimationFrame(animate);
      }
    };

    requestAnimationFrame(animate);
  }
}

// Usage
const anim = new LinearAnimation(circle, 'cx', 50, 350, 2000);
anim.start();
```

### Pattern 2: Eased Animation

```javascript
function easeInOutCubic(t) {
  return t < 0.5
    ? 4 * t * t * t
    : 1 - Math.pow(-2 * t + 2, 3) / 2;
}

class EasedAnimation {
  constructor(element, property, from, to, duration, easingFn) {
    this.element = element;
    this.property = property;
    this.from = from;
    this.to = to;
    this.duration = duration;
    this.easingFn = easingFn || ((t) => t);
    this.startTime = null;
  }

  start() {
    this.startTime = null;

    const animate = (timestamp) => {
      if (!this.startTime) this.startTime = timestamp;

      const elapsed = timestamp - this.startTime;
      const progress = Math.min(elapsed / this.duration, 1);
      const eased = this.easingFn(progress);

      const value = this.from + (this.to - this.from) * eased;
      this.element.setAttribute(this.property, value);

      if (progress < 1) {
        requestAnimationFrame(animate);
      }
    };

    requestAnimationFrame(animate);
  }
}

// Usage
const anim = new EasedAnimation(circle, 'cx', 50, 350, 2000, easeInOutCubic);
anim.start();
```

### Pattern 3: Keyframe Animation

```javascript
class KeyframeAnimation {
  constructor(element, property, keyframes, duration) {
    this.element = element;
    this.property = property;
    this.keyframes = keyframes; // [{time: 0, value: 0}, {time: 0.5, value: 100}, ...]
    this.duration = duration;
    this.startTime = null;
  }

  interpolate(progress) {
    // Find surrounding keyframes
    let prev = this.keyframes[0];
    let next = this.keyframes[this.keyframes.length - 1];

    for (let i = 0; i < this.keyframes.length - 1; i++) {
      if (progress >= this.keyframes[i].time && progress <= this.keyframes[i + 1].time) {
        prev = this.keyframes[i];
        next = this.keyframes[i + 1];
        break;
      }
    }

    // Interpolate between prev and next
    const localProgress = (progress - prev.time) / (next.time - prev.time);
    return prev.value + (next.value - prev.value) * localProgress;
  }

  start() {
    this.startTime = null;

    const animate = (timestamp) => {
      if (!this.startTime) this.startTime = timestamp;

      const elapsed = timestamp - this.startTime;
      const progress = Math.min(elapsed / this.duration, 1);

      const value = this.interpolate(progress);
      this.element.setAttribute(this.property, value);

      if (progress < 1) {
        requestAnimationFrame(animate);
      }
    };

    requestAnimationFrame(animate);
  }
}

// Usage
const keyframes = [
  { time: 0, value: 50 },
  { time: 0.3, value: 200 },
  { time: 0.7, value: 150 },
  { time: 1, value: 350 }
];

const anim = new KeyframeAnimation(circle, 'cx', keyframes, 3000);
anim.start();
```

## Advanced Techniques

### Parallel Animations

```javascript
class AnimationGroup {
  constructor(animations) {
    this.animations = animations;
  }

  start() {
    this.animations.forEach(anim => anim.start());
  }

  pause() {
    // Implementation depends on animation class
  }
}

// Usage
const group = new AnimationGroup([
  new LinearAnimation(circle, 'cx', 50, 350, 2000),
  new LinearAnimation(circle, 'cy', 100, 300, 2000),
  new LinearAnimation(circle, 'r', 20, 50, 2000)
]);

group.start();
```

### Chained Animations

```javascript
class AnimationSequence {
  constructor(animations) {
    this.animations = animations;
    this.currentIndex = 0;
  }

  start() {
    if (this.currentIndex >= this.animations.length) {
      return;
    }

    const current = this.animations[this.currentIndex];

    const originalStart = current.start.bind(current);
    current.start = () => {
      const startTime = performance.now();

      const checkComplete = (timestamp) => {
        if (timestamp - startTime >= current.duration) {
          this.currentIndex++;
          this.start(); // Start next animation
        } else {
          requestAnimationFrame(checkComplete);
        }
      };

      originalStart();
      requestAnimationFrame(checkComplete);
    };

    current.start();
  }
}

// Usage
const sequence = new AnimationSequence([
  new LinearAnimation(circle, 'cx', 50, 200, 1000),
  new LinearAnimation(circle, 'cy', 100, 250, 1000),
  new LinearAnimation(circle, 'cx', 200, 350, 1000)
]);

sequence.start();
```

### Loop and Repeat

```javascript
class LoopAnimation {
  constructor(animation, iterations = Infinity) {
    this.animation = animation;
    this.iterations = iterations;
    this.currentIteration = 0;
  }

  start() {
    const runIteration = () => {
      if (this.currentIteration >= this.iterations) {
        return;
      }

      this.animation.start();
      this.currentIteration++;

      setTimeout(() => {
        runIteration();
      }, this.animation.duration);
    };

    runIteration();
  }
}
```

## Web Animations API

Modern JavaScript animation API (better than manual RAF).

### Basic Usage

```javascript
const circle = document.querySelector('#circle');

const animation = circle.animate([
  // Keyframes
  { cx: 50, fill: 'red' },
  { cx: 200, fill: 'yellow', offset: 0.5 },
  { cx: 350, fill: 'green' }
], {
  // Options
  duration: 2000,
  iterations: Infinity,
  direction: 'alternate',
  easing: 'ease-in-out'
});
```

### Controlling Playback

```javascript
const animation = element.animate(keyframes, options);

// Control
animation.pause();
animation.play();
animation.reverse();
animation.cancel();

// Timing
animation.playbackRate = 2; // 2x speed
animation.currentTime = 1000; // Jump to 1s

// Events
animation.onfinish = () => console.log('Done!');
animation.oncancel = () => console.log('Cancelled');
```

### Advanced Options

```javascript
element.animate([
  { transform: 'translateX(0px)' },
  { transform: 'translateX(100px)' }
], {
  duration: 1000,
  delay: 500,
  endDelay: 200,
  iterations: 3,
  iterationStart: 0.5,
  direction: 'alternate',
  easing: 'cubic-bezier(0.42, 0, 0.58, 1)',
  fill: 'forwards',
  composite: 'add' // or 'replace', 'accumulate'
});
```

### Keyframe Formats

```javascript
// Array format
[
  { opacity: 0, offset: 0 },
  { opacity: 1, offset: 0.3 },
  { opacity: 0, offset: 1 }
]

// Object format
{
  opacity: [0, 1, 0],
  offset: [0, 0.3, 1]
}

// Without explicit offsets (distributed evenly)
[
  { opacity: 0 },
  { opacity: 1 },
  { opacity: 0 }
]
```

## SVG-Specific Animations

### Path Morphing

```javascript
function morphPath(path, targetD, duration) {
  const startD = path.getAttribute('d');

  // Simple morphing (same number of points required)
  const startPoints = parsePath(startD);
  const endPoints = parsePath(targetD);

  const startTime = performance.now();

  function animate(timestamp) {
    const elapsed = timestamp - startTime;
    const progress = Math.min(elapsed / duration, 1);

    const currentPoints = startPoints.map((start, i) => {
      const end = endPoints[i];
      return {
        x: start.x + (end.x - start.x) * progress,
        y: start.y + (end.y - start.y) * progress
      };
    });

    const newD = pointsToPath(currentPoints);
    path.setAttribute('d', newD);

    if (progress < 1) {
      requestAnimationFrame(animate);
    }
  }

  requestAnimationFrame(animate);
}

// Helper functions (simplified)
function parsePath(d) {
  // Parse path data into points
  // This is simplified - real implementation more complex
  return []; // Array of {x, y}
}

function pointsToPath(points) {
  // Convert points back to path data
  return 'M' + points.map(p => `${p.x},${p.y}`).join(' L');
}
```

**Better approach:** Use libraries like [Flubber](https://github.com/veltman/flubber) or GSAP's MorphSVGPlugin.

### Following a Path

```javascript
function animateAlongPath(element, path, duration) {
  const pathLength = path.getTotalLength();
  const startTime = performance.now();

  function animate(timestamp) {
    const elapsed = timestamp - startTime;
    const progress = Math.min(elapsed / duration, 1);

    const distance = progress * pathLength;
    const point = path.getPointAtLength(distance);

    // Get tangent for rotation
    const prevPoint = path.getPointAtLength(Math.max(0, distance - 1));
    const angle = Math.atan2(point.y - prevPoint.y, point.x - prevPoint.x);
    const degrees = angle * 180 / Math.PI;

    element.setAttribute('transform',
      `translate(${point.x}, ${point.y}) rotate(${degrees})`);

    if (progress < 1) {
      requestAnimationFrame(animate);
    }
  }

  requestAnimationFrame(animate);
}
```

### Particle Systems

```javascript
class Particle {
  constructor(x, y) {
    this.x = x;
    this.y = y;
    this.vx = (Math.random() - 0.5) * 4;
    this.vy = (Math.random() - 0.5) * 4;
    this.life = 1.0;
    this.decay = 0.01;

    this.element = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
    this.element.setAttribute('r', 3);
    this.element.setAttribute('fill', 'orange');
    svg.appendChild(this.element);
  }

  update() {
    this.x += this.vx;
    this.y += this.vy;
    this.vy += 0.1; // Gravity
    this.life -= this.decay;

    this.element.setAttribute('cx', this.x);
    this.element.setAttribute('cy', this.y);
    this.element.setAttribute('opacity', this.life);
  }

  isDead() {
    return this.life <= 0;
  }

  remove() {
    svg.removeChild(this.element);
  }
}

class ParticleSystem {
  constructor() {
    this.particles = [];
  }

  emit(x, y, count) {
    for (let i = 0; i < count; i++) {
      this.particles.push(new Particle(x, y));
    }
  }

  update() {
    for (let i = this.particles.length - 1; i >= 0; i--) {
      const particle = this.particles[i];
      particle.update();

      if (particle.isDead()) {
        particle.remove();
        this.particles.splice(i, 1);
      }
    }
  }

  animate() {
    this.update();
    requestAnimationFrame(() => this.animate());
  }
}

// Usage
const ps = new ParticleSystem();
ps.animate();

svg.addEventListener('click', (e) => {
  const rect = svg.getBoundingClientRect();
  const x = e.clientX - rect.left;
  const y = e.clientY - rect.top;
  ps.emit(x, y, 20);
});
```

## Performance Optimization

### Object Pooling

```javascript
class ObjectPool {
  constructor(createFn, initialSize = 10) {
    this.createFn = createFn;
    this.available = [];
    this.inUse = [];

    for (let i = 0; i < initialSize; i++) {
      this.available.push(createFn());
    }
  }

  acquire() {
    if (this.available.length === 0) {
      this.available.push(this.createFn());
    }

    const obj = this.available.pop();
    this.inUse.push(obj);
    return obj;
  }

  release(obj) {
    const index = this.inUse.indexOf(obj);
    if (index !== -1) {
      this.inUse.splice(index, 1);
      this.available.push(obj);
    }
  }
}

// Usage
const circlePool = new ObjectPool(() => {
  const circle = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
  circle.setAttribute('r', 5);
  return circle;
});
```

### Batch DOM Updates

```javascript
// Bad: Multiple reflows
for (let i = 0; i < 100; i++) {
  const circle = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
  circle.setAttribute('cx', i * 10);
  svg.appendChild(circle); // Reflow each time
}

// Good: Build fragment, then append once
const fragment = document.createDocumentFragment();
for (let i = 0; i < 100; i++) {
  const circle = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
  circle.setAttribute('cx', i * 10);
  fragment.appendChild(circle);
}
svg.appendChild(fragment); // Single reflow
```

### Use Transforms Over Attributes

```javascript
// Slow (triggers layout)
circle.setAttribute('cx', newX);
circle.setAttribute('cy', newY);

// Fast (GPU accelerated)
circle.style.transform = `translate(${newX}px, ${newY}px)`;
```

## Debugging Techniques

### Performance Monitoring

```javascript
const stats = {
  fps: 0,
  frameTime: 0,
  frames: 0,
  lastTime: performance.now()
};

function animate(timestamp) {
  stats.frames++;

  const delta = timestamp - stats.lastTime;
  stats.frameTime = delta;

  if (delta >= 1000) {
    stats.fps = Math.round((stats.frames * 1000) / delta);
    stats.frames = 0;
    stats.lastTime = timestamp;

    console.log(`FPS: ${stats.fps}, Frame time: ${stats.frameTime.toFixed(2)}ms`);
  }

  // Your animation code...

  requestAnimationFrame(animate);
}

requestAnimationFrame(animate);
```

### Animation Inspector

```javascript
// Get all running animations
const animations = document.getAnimations();

console.log('Running animations:', animations.length);

animations.forEach((anim, i) => {
  console.log(`Animation ${i}:`, {
    playState: anim.playState,
    currentTime: anim.currentTime,
    playbackRate: anim.playbackRate
  });
});

// Pause all
animations.forEach(anim => anim.pause());
```

## Exercises

1. Create a fireworks animation
2. Build a physics-based bouncing balls simulation
3. Make a flocking/swarming animation (boids)
4. Create a drawing/paint application
5. Build an animated data visualization
6. Make a game (simple platformer or shooter)
7. Create a morphing logo animation
8. Build an interactive particle system

## Resources

### Videos
- [JavaScript Animation Tutorial - Fun Fun Function](https://www.youtube.com/watch?v=8aGhZQkoFbQ)
- [RequestAnimationFrame - Chrome Developers](https://www.youtube.com/watch?v=6tZMMxgfhBo)

### Articles
- [Web Animations API - MDN](https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API)
- [RequestAnimationFrame Guide](https://css-tricks.com/using-requestanimationframe/)
- [High Performance Animations](https://www.html5rocks.com/en/tutorials/speed/animations/)

### Libraries
- [GSAP](https://greensock.com/gsap/) - Most powerful
- [Anime.js](https://animejs.com/) - Lightweight
- [Popmotion](https://popmotion.io/) - Functional
- [Motion One](https://motion.dev/) - Modern, lightweight

## Key Takeaways

1. requestAnimationFrame for smooth animations
2. Use delta time for frame-rate independence
3. Web Animations API for declarative control
4. Prefer transforms over position attributes
5. Batch DOM updates to minimize reflows
6. Object pooling for many objects
7. Monitor FPS and frame time
8. Libraries provide easier syntax and more features

## Next Steps
Continue to [14-easing-functions.md](./14-easing-functions.md) to master animation timing and feel.
