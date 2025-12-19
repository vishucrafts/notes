# Motion Paths and Morphing

## Mental Model: Following and Transforming

**Motion Paths:** Like a train on tracks - element follows a predefined path
**Morphing:** Like shapeshifting - one shape gradually transforms into another

Both require understanding path data and interpolation.

## Motion Along Paths

### Basic SVG animateMotion

```xml
<path id="motionPath"
      d="M 50,100 Q 150,50 250,100 T 450,100"
      fill="none" stroke="gray" stroke-dasharray="5,5" />

<circle r="10" fill="red">
  <animateMotion dur="3s" repeatCount="indefinite">
    <mpath href="#motionPath" />
  </animateMotion>
</circle>
```

### Auto-Rotation

```xml
<rect width="20" height="10" fill="blue">
  <animateMotion
    dur="3s"
    repeatCount="indefinite"
    rotate="auto">
    <mpath href="#motionPath" />
  </animateMotion>
</rect>
```

**`rotate` values:**
- `auto`: Face direction of motion
- `auto-reverse`: Face opposite direction
- Number (degrees): Fixed rotation

### JavaScript Motion Along Path

```javascript
function animateAlongPath(element, path, duration, options = {}) {
  const {
    autoRotate = false,
    easing = t => t,
    onUpdate = null,
    onComplete = null
  } = options;

  const pathLength = path.getTotalLength();
  const startTime = performance.now();

  function animate(timestamp) {
    const elapsed = timestamp - startTime;
    const rawProgress = Math.min(elapsed / duration, 1);
    const progress = easing(rawProgress);

    const distance = progress * pathLength;
    const point = path.getPointAtLength(distance);

    if (autoRotate) {
      const prevPoint = path.getPointAtLength(Math.max(0, distance - 1));
      const angle = Math.atan2(point.y - prevPoint.y, point.x - prevPoint.x);
      const degrees = angle * 180 / Math.PI;

      element.setAttribute('transform',
        `translate(${point.x}, ${point.y}) rotate(${degrees})`);
    } else {
      element.setAttribute('transform', `translate(${point.x}, ${point.y})`);
    }

    if (onUpdate) onUpdate(point, progress);

    if (rawProgress < 1) {
      requestAnimationFrame(animate);
    } else if (onComplete) {
      onComplete();
    }
  }

  requestAnimationFrame(animate);
}

// Usage
const path = document.querySelector('#motionPath');
const circle = document.querySelector('#movingCircle');

animateAlongPath(circle, path, 3000, {
  autoRotate: true,
  easing: t => t * (2 - t), // ease-out
  onUpdate: (point, progress) => {
    console.log(`At ${point.x}, ${point.y} - ${progress * 100}% complete`);
  },
  onComplete: () => console.log('Animation complete!')
});
```

### Constant Speed (Arc-Length Parameterization)

```javascript
class ConstantSpeedPath {
  constructor(path, samples = 1000) {
    this.path = path;
    this.pathLength = path.getTotalLength();
    this.arcLengths = [0];

    let totalLength = 0;
    let prevPoint = path.getPointAtLength(0);

    for (let i = 1; i <= samples; i++) {
      const distance = (i / samples) * this.pathLength;
      const point = path.getPointAtLength(distance);

      const dx = point.x - prevPoint.x;
      const dy = point.y - prevPoint.y;
      const segmentLength = Math.sqrt(dx * dx + dy * dy);

      totalLength += segmentLength;
      this.arcLengths.push(totalLength);
      prevPoint = point;
    }

    this.totalArcLength = totalLength;
  }

  getPointAtPercent(percent) {
    const targetLength = percent * this.totalArcLength;

    // Binary search
    let low = 0;
    let high = this.arcLengths.length - 1;

    while (low < high) {
      const mid = Math.floor((low + high) / 2);
      if (this.arcLengths[mid] < targetLength) {
        low = mid + 1;
      } else {
        high = mid;
      }
    }

    const distance = (low / (this.arcLengths.length - 1)) * this.pathLength;
    return this.path.getPointAtLength(distance);
  }

  getTangentAtPercent(percent, delta = 0.001) {
    const p1 = this.getPointAtPercent(Math.max(0, percent - delta));
    const p2 = this.getPointAtPercent(Math.min(1, percent + delta));

    const dx = p2.x - p1.x;
    const dy = p2.y - p1.y;
    const length = Math.sqrt(dx * dx + dy * dy);

    return {
      x: dx / length,
      y: dy / length,
      angle: Math.atan2(dy, dx)
    };
  }
}

// Usage: Object moves at constant visual speed
const constantPath = new ConstantSpeedPath(path);

function animateConstantSpeed(element, constantPath, duration) {
  const startTime = performance.now();

  function animate(timestamp) {
    const elapsed = timestamp - startTime;
    const progress = Math.min(elapsed / duration, 1);

    const point = constantPath.getPointAtPercent(progress);
    const tangent = constantPath.getTangentAtPercent(progress);

    element.setAttribute('transform',
      `translate(${point.x}, ${point.y}) rotate(${tangent.angle * 180 / Math.PI})`);

    if (progress < 1) {
      requestAnimationFrame(animate);
    }
  }

  requestAnimationFrame(animate);
}
```

### Following Curved Paths

```javascript
// Generate circular path
function createCirclePath(cx, cy, radius) {
  return `M ${cx + radius},${cy}
          A ${radius},${radius} 0 1,1 ${cx + radius},${cy - 0.001}
          Z`;
}

// Generate figure-8 path
function createFigure8Path(cx, cy, size) {
  return `M ${cx},${cy - size}
          C ${cx + size * 2},${cy - size} ${cx + size * 2},${cy + size} ${cx},${cy + size}
          C ${cx - size * 2},${cy + size} ${cx - size * 2},${cy - size} ${cx},${cy - size}
          Z`;
}

// Generate sine wave path
function createSineWavePath(startX, startY, wavelength, amplitude, cycles, width) {
  const points = [];
  const steps = cycles * 50;

  for (let i = 0; i <= steps; i++) {
    const x = startX + (i / steps) * width;
    const angle = (i / steps) * cycles * 2 * Math.PI;
    const y = startY + Math.sin(angle) * amplitude;

    points.push(i === 0 ? `M ${x},${y}` : `L ${x},${y}`);
  }

  return points.join(' ');
}
```

## Path Morphing

### Understanding the Problem

To morph smoothly between paths, they must have:
1. **Same number of commands**
2. **Same command types in same order**
3. **Same number of points**

### Simple Morphing (Same Structure)

```javascript
function morphPath(pathElement, targetD, duration) {
  const startD = pathElement.getAttribute('d');

  // Parse both paths (simplified parser)
  const startPoints = parsePathSimple(startD);
  const endPoints = parsePathSimple(targetD);

  if (startPoints.length !== endPoints.length) {
    console.error('Paths must have same number of points');
    return;
  }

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

    const newD = pointsToPathSimple(currentPoints);
    pathElement.setAttribute('d', newD);

    if (progress < 1) {
      requestAnimationFrame(animate);
    }
  }

  requestAnimationFrame(animate);
}

// Simplified parser (only works with M and L commands)
function parsePathSimple(d) {
  const points = [];
  const commands = d.match(/[ML][\d\s,.-]+/g);

  commands.forEach(cmd => {
    const type = cmd[0];
    const coords = cmd.slice(1).trim().split(/[\s,]+/).map(Number);

    for (let i = 0; i < coords.length; i += 2) {
      points.push({ x: coords[i], y: coords[i + 1] });
    }
  });

  return points;
}

function pointsToPathSimple(points) {
  if (points.length === 0) return '';

  let path = `M ${points[0].x},${points[0].y}`;
  for (let i = 1; i < points.length; i++) {
    path += ` L ${points[i].x},${points[i].y}`;
  }

  return path;
}
```

### Morphing with Bezier Curves

```javascript
function morphBezierPath(pathElement, targetD, duration) {
  const startD = pathElement.getAttribute('d');

  const startSegments = parseFullPath(startD);
  const endSegments = parseFullPath(targetD);

  if (startSegments.length !== endSegments.length) {
    console.error('Paths must have same structure');
    return;
  }

  const startTime = performance.now();

  function animate(timestamp) {
    const elapsed = timestamp - startTime;
    const progress = Math.min(elapsed / duration, 1);

    const morphedSegments = startSegments.map((start, i) => {
      const end = endSegments[i];
      const morphed = { ...start };

      // Interpolate all numeric values
      Object.keys(start).forEach(key => {
        if (typeof start[key] === 'number') {
          morphed[key] = start[key] + (end[key] - start[key]) * progress;
        }
      });

      return morphed;
    });

    const newD = segmentsToPath(morphedSegments);
    pathElement.setAttribute('d', newD);

    if (progress < 1) {
      requestAnimationFrame(animate);
    }
  }

  requestAnimationFrame(animate);
}

// Full path parser (handles M, L, C, Q, etc.)
function parseFullPath(d) {
  // Implementation would be complex
  // Use a library like path-data-parser or svg-path-properties
  return [];
}

function segmentsToPath(segments) {
  // Convert segments back to path string
  return '';
}
```

### Using Libraries for Complex Morphing

**Flubber (Recommended for morphing):**

```javascript
import { interpolate } from 'flubber';

const pathElement = document.querySelector('#morphPath');

const shape1 = 'M25,50 L75,50 L75,100 L25,100 Z'; // Square
const shape2 = 'M50,25 A25,25 0 1,1 50,24.9 Z';   // Circle

const interpolator = interpolate(shape1, shape2);

function animateMorph(duration) {
  const startTime = performance.now();

  function animate(timestamp) {
    const elapsed = timestamp - startTime;
    const progress = Math.min(elapsed / duration, 1);

    const morphed = interpolator(progress);
    pathElement.setAttribute('d', morphed);

    if (progress < 1) {
      requestAnimationFrame(animate);
    }
  }

  requestAnimationFrame(animate);
}

animateMorph(2000);
```

**GSAP MorphSVG Plugin:**

```javascript
import { gsap } from 'gsap';
import { MorphSVGPlugin } from 'gsap/MorphSVGPlugin';

gsap.registerPlugin(MorphSVGPlugin);

gsap.to('#morphPath', {
  duration: 2,
  morphSVG: '#targetShape',
  ease: 'power2.inOut'
});
```

### Normalizing Paths

To morph between different structures, normalize them:

```javascript
function normalizePath(pathString, targetPointCount) {
  const path = document.createElementNS('http://www.w3.org/2000/svg', 'path');
  path.setAttribute('d', pathString);

  const length = path.getTotalLength();
  const points = [];

  for (let i = 0; i <= targetPointCount; i++) {
    const distance = (i / targetPointCount) * length;
    const point = path.getPointAtLength(distance);
    points.push(point);
  }

  // Convert to path data
  let newPath = `M ${points[0].x},${points[0].y}`;
  for (let i = 1; i < points.length; i++) {
    newPath += ` L ${points[i].x},${points[i].y}`;
  }

  return newPath;
}

// Morph between any two paths
function morphAnyPaths(pathElement, targetD, duration, pointCount = 100) {
  const startD = pathElement.getAttribute('d');

  const normalizedStart = normalizePath(startD, pointCount);
  const normalizedEnd = normalizePath(targetD, pointCount);

  morphPath(pathElement, normalizedEnd, duration);
}
```

## Practical Examples

### Example 1: Play/Pause Button Morph

```javascript
const playPath = 'M 10,10 L 10,90 L 80,50 Z';
const pausePath = 'M 15,10 L 15,90 L 35,90 L 35,10 Z M 65,10 L 65,90 L 85,90 L 85,10 Z';

let isPlaying = false;
const button = document.querySelector('#playPauseButton');
const path = button.querySelector('path');

button.addEventListener('click', () => {
  const target = isPlaying ? playPath : pausePath;
  morphPath(path, target, 300);
  isPlaying = !isPlaying;
});
```

### Example 2: Menu Icon Animation

```javascript
const hamburger = 'M 20,30 L 80,30 M 20,50 L 80,50 M 20,70 L 80,70';
const closeX = 'M 25,25 L 75,75 M 75,25 L 25,75 M 50,50 L 50,50';

let isOpen = false;
const menuIcon = document.querySelector('#menuIcon');

menuIcon.addEventListener('click', () => {
  const target = isOpen ? hamburger : closeX;
  morphPath(menuIcon, target, 300);
  isOpen = !isOpen;
});
```

### Example 3: Loading Spinner

```javascript
function createSpinnerMorph() {
  const shapes = [
    'M 50,10 A 40,40 0 0,1 90,50', // Quarter circle
    'M 50,10 A 40,40 0 1,1 50,90', // Three-quarter circle
    'M 50,10 A 40,40 0 0,1 50,90', // Half circle
    'M 50,10 A 40,40 0 1,0 90,50'  // Different quarter
  ];

  const spinner = document.querySelector('#spinner');
  let currentIndex = 0;

  function morphNext() {
    currentIndex = (currentIndex + 1) % shapes.length;
    morphPath(spinner, shapes[currentIndex], 200);
    setTimeout(morphNext, 300);
  }

  morphNext();
}
```

### Example 4: Progress Bar Fill

```javascript
function animateProgress(targetPercent, duration) {
  const progressBar = document.querySelector('#progressBar');

  const startPercent = 0;

  const startTime = performance.now();

  function animate(timestamp) {
    const elapsed = timestamp - startTime;
    const progress = Math.min(elapsed / duration, 1);

    const currentPercent = startPercent + (targetPercent - startPercent) * progress;

    const barPath = `M 0,0 L ${currentPercent},0 L ${currentPercent},20 L 0,20 Z`;
    progressBar.setAttribute('d', barPath);

    if (progress < 1) {
      requestAnimationFrame(animate);
    }
  }

  requestAnimationFrame(animate);
}

// Usage
animateProgress(75, 2000); // Animate to 75% over 2 seconds
```

### Example 5: Blob Morphing

```javascript
function generateBlob(cx, cy, radius, points = 8, randomness = 0.3) {
  const angleStep = (2 * Math.PI) / points;
  const pathData = [];

  for (let i = 0; i <= points; i++) {
    const angle = i * angleStep;
    const r = radius * (1 + (Math.random() - 0.5) * randomness);

    const x = cx + r * Math.cos(angle);
    const y = cy + r * Math.sin(angle);

    if (i === 0) {
      pathData.push(`M ${x},${y}`);
    } else {
      const prevAngle = (i - 1) * angleStep;
      const prevR = radius * (1 + (Math.random() - 0.5) * randomness);
      const cp1x = cx + prevR * 1.2 * Math.cos(prevAngle + angleStep / 3);
      const cp1y = cy + prevR * 1.2 * Math.sin(prevAngle + angleStep / 3);
      const cp2x = cx + r * 1.2 * Math.cos(angle - angleStep / 3);
      const cp2y = cy + r * 1.2 * Math.sin(angle - angleStep / 3);

      pathData.push(`C ${cp1x},${cp1y} ${cp2x},${cp2y} ${x},${y}`);
    }
  }

  return pathData.join(' ') + ' Z';
}

function animateBlobMorph(pathElement, cx, cy, radius, interval = 2000) {
  function morphToNewBlob() {
    const newBlob = generateBlob(cx, cy, radius);
    morphPath(pathElement, newBlob, interval * 0.8);
    setTimeout(morphToNewBlob, interval);
  }

  morphToNewBlob();
}

// Usage
animateBlobMorph(document.querySelector('#blob'), 200, 200, 100);
```

## Advanced Techniques

### Path Reversal

```javascript
function reversePath(pathString) {
  const path = document.createElementNS('http://www.w3.org/2000/svg', 'path');
  path.setAttribute('d', pathString);

  const length = path.getTotalLength();
  const points = [];

  for (let i = 0; i <= 100; i++) {
    const distance = length - (i / 100) * length; // Reverse
    points.push(path.getPointAtLength(distance));
  }

  let reversed = `M ${points[0].x},${points[0].y}`;
  for (let i = 1; i < points.length; i++) {
    reversed += ` L ${points[i].x},${points[i].y}`;
  }

  return reversed;
}
```

### Offset Paths (Parallel Curves)

```javascript
function offsetPath(pathElement, distance, samples = 100) {
  const path = pathElement;
  const length = path.getTotalLength();
  const points = [];

  for (let i = 0; i <= samples; i++) {
    const dist = (i / samples) * length;
    const point = path.getPointAtLength(dist);

    // Get normal
    const prevDist = Math.max(0, dist - 1);
    const nextDist = Math.min(length, dist + 1);
    const prev = path.getPointAtLength(prevDist);
    const next = path.getPointAtLength(nextDist);

    const dx = next.x - prev.x;
    const dy = next.y - prev.y;
    const len = Math.sqrt(dx * dx + dy * dy);

    const normalX = -dy / len;
    const normalY = dx / len;

    points.push({
      x: point.x + normalX * distance,
      y: point.y + normalY * distance
    });
  }

  return pointsToPathSimple(points);
}
```

## Performance Optimization

```javascript
// Cache path calculations
class PathCache {
  constructor(path, samples = 100) {
    this.samples = [];
    const length = path.getTotalLength();

    for (let i = 0; i <= samples; i++) {
      const distance = (i / samples) * length;
      this.samples.push(path.getPointAtLength(distance));
    }
  }

  getPointAtPercent(percent) {
    const index = percent * (this.samples.length - 1);
    const low = Math.floor(index);
    const high = Math.ceil(index);
    const frac = index - low;

    if (low === high) return this.samples[low];

    const p1 = this.samples[low];
    const p2 = this.samples[high];

    return {
      x: p1.x + (p2.x - p1.x) * frac,
      y: p1.y + (p2.y - p1.y) * frac
    };
  }
}
```

## Exercises

1. Create a shape-shifting logo
2. Build an animated navigation menu
3. Make a drawing reveal animation
4. Create a blob generator with smooth morphing
5. Build a loading animation with path morphing
6. Make a car following a winding road
7. Create an animated signature effect
8. Build a game where objects follow paths

## Resources

### Libraries
- [Flubber](https://github.com/veltman/flubber) - Shape morphing
- [GSAP MorphSVG](https://greensock.com/morphsvg/) - Professional morphing
- [SVG Path Properties](https://github.com/rveciana/svg-path-properties) - Path calculations

### Articles
- [SVG Path Animation](https://css-tricks.com/svg-path-animations/)
- [Shape Morphing Techniques](https://www.smashingmagazine.com/2019/03/svg-path-animations/)

### Tools
- [SVG Path Editor](https://yqnn.github.io/svg-path-editor/)
- [SVG Path Visualizer](https://svg-path-visualizer.netlify.app/)

## Key Takeaways

1. Motion paths use `getPointAtLength()` for positioning
2. Auto-rotation requires tangent calculation (atan2)
3. Constant speed needs arc-length parameterization
4. Morphing requires same path structure
5. Normalize paths to morph between different structures
6. Use libraries (Flubber, GSAP) for complex morphing
7. Cache calculations for better performance
8. Path reversal and offsetting for advanced effects

## Next Steps
Continue to [16-physics-based-animation.md](./16-physics-based-animation.md) to add realistic physics to your animations.
