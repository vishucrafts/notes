# Advanced Animation Libraries

## Mental Model: Power Tools for Animation

Think of animation libraries like:
- **Raw JavaScript** = Hand tools (full control, more work)
- **Animation Libraries** = Power tools (faster, easier, professional results)

**When to use libraries:**
- Complex timelines and sequences
- Professional easing and effects
- Cross-browser compatibility
- Production applications
- Rapid prototyping

## GSAP (GreenSock Animation Platform)

### Why GSAP?

**The industry standard** for professional web animation.

**Pros:**
- Most powerful and feature-rich
- Best performance
- Excellent documentation
- Handles edge cases
- Plugin ecosystem
- Commercial support

**Cons:**
- Some features require paid license
- Larger filesize than alternatives

### Installation

```bash
npm install gsap
```

```html
<!-- CDN -->
<script src="https://cdn.jsdelivr.net/npm/gsap@3.12/dist/gsap.min.js"></script>
```

### Basic Tweens

```javascript
import { gsap } from 'gsap';

// Move circle to x=300 over 2 seconds
gsap.to('#circle', {
  duration: 2,
  x: 300,
  y: 100,
  rotation: 360,
  scale: 1.5,
  ease: 'power2.out'
});

// From (start from these values)
gsap.from('#circle', {
  duration: 1,
  opacity: 0,
  scale: 0
});

// FromTo (explicit start and end)
gsap.fromTo('#circle',
  { x: 0, opacity: 0 },
  { x: 300, opacity: 1, duration: 2 }
);

// Set (instant, no animation)
gsap.set('#circle', { x: 100, y: 50 });
```

### SVG-Specific Properties

```javascript
// Morph paths
gsap.to('#path', {
  duration: 2,
  morphSVG: '#targetPath', // Requires MorphSVGPlugin (paid)
  ease: 'power2.inOut'
});

// Draw path (stroke animation)
gsap.fromTo('#path',
  { drawSVG: '0%' },
  { drawSVG: '100%', duration: 2, ease: 'none' }
);

// Animate along path
gsap.to('#circle', {
  duration: 3,
  motionPath: {
    path: '#motionPath',
    align: '#motionPath',
    autoRotate: true,
    alignOrigin: [0.5, 0.5]
  },
  ease: 'none'
});

// SVG transforms
gsap.to('#rect', {
  duration: 1,
  attr: { x: 100, y: 50, width: 200, height: 100 },
  fill: 'red',
  stroke: 'blue',
  strokeWidth: 5
});
```

### Timelines

```javascript
const tl = gsap.timeline({
  repeat: -1, // Infinite
  yoyo: true,
  delay: 0.5
});

tl.to('#circle1', { x: 300, duration: 1 })
  .to('#circle2', { x: 300, duration: 1 }, '-=0.5') // Overlap by 0.5s
  .to('#circle3', { x: 300, duration: 1 }, '<') // Start with previous
  .to('#circle4', { x: 300, duration: 1 }, '>') // Start after previous
  .to('#circle5', { x: 300, duration: 1 }, '+=0.5'); // 0.5s after previous ends
```

### Advanced Timeline Control

```javascript
const tl = gsap.timeline({ paused: true });

// Add labels
tl.add('start')
  .to('#circle', { x: 100, duration: 1 })
  .add('middle')
  .to('#circle', { y: 100, duration: 1 })
  .add('end');

// Control
tl.play();
tl.pause();
tl.reverse();
tl.seek('middle'); // Jump to label
tl.progress(0.5); // Jump to 50%
tl.timeScale(2); // 2x speed

// Callbacks
tl.eventCallback('onStart', () => console.log('Started'));
tl.eventCallback('onComplete', () => console.log('Done'));
tl.eventCallback('onUpdate', () => console.log('Progress:', tl.progress()));
```

### Stagger Animations

```javascript
// Stagger: Animate multiple elements with delay
gsap.to('.circle', {
  duration: 1,
  y: 100,
  stagger: 0.1, // 0.1s between each
  ease: 'power2.out'
});

// Stagger with options
gsap.to('.circle', {
  duration: 1,
  scale: 1.5,
  stagger: {
    amount: 1, // Total time for all staggers
    from: 'center', // or 'start', 'end', 'edges', 'random', index
    grid: 'auto', // or [rows, columns]
    ease: 'power2.inOut',
    repeat: -1,
    yoyo: true
  }
});
```

### ScrollTrigger Plugin

```javascript
import { ScrollTrigger } from 'gsap/ScrollTrigger';
gsap.registerPlugin(ScrollTrigger);

gsap.to('#circle', {
  x: 400,
  scrollTrigger: {
    trigger: '#circle',
    start: 'top center', // When top of trigger hits center of viewport
    end: 'bottom top',
    scrub: true, // Linked to scroll position
    markers: true, // Debug markers
    pin: true, // Pin element during animation
    toggleActions: 'play pause resume reset' // onEnter onLeave onEnterBack onLeaveBack
  }
});
```

### MotionPath Plugin

```javascript
import { MotionPathPlugin } from 'gsap/MotionPathPlugin';
gsap.registerPlugin(MotionPathPlugin);

gsap.to('#rocket', {
  duration: 5,
  ease: 'none',
  motionPath: {
    path: '#path',
    align: '#path',
    autoRotate: true,
    alignOrigin: [0.5, 0.5],
    start: 0,
    end: 1
  }
});
```

### Custom Easing

```javascript
// Built-in eases
'none', 'power1', 'power2', 'power3', 'power4'
'back', 'elastic', 'bounce', 'circ', 'expo', 'sine'

// Modifiers
'power2.in', 'power2.out', 'power2.inOut'

// Custom bezier
ease: 'cubic-bezier(0.68, -0.55, 0.265, 1.55)'

// Custom function
ease: (progress) => progress * progress * progress

// Ease Visualizer
import { CustomEase } from 'gsap/CustomEase';
gsap.registerPlugin(CustomEase);

CustomEase.create('custom', 'M0,0 C0.5,0 0.5,1 1,1');
```

## Anime.js

### Why Anime.js?

**Pros:**
- Lightweight (~ 14kb)
- MIT license (free)
- Clean API
- Good documentation
- Works well with SVG

**Cons:**
- Less features than GSAP
- Smaller community
- Fewer plugins

### Installation

```bash
npm install animejs
```

```html
<script src="https://cdn.jsdelivr.net/npm/animejs@3.2.1/lib/anime.min.js"></script>
```

### Basic Usage

```javascript
import anime from 'animejs';

anime({
  targets: '#circle',
  translateX: 300,
  translateY: 100,
  scale: 1.5,
  rotate: '1turn',
  duration: 2000,
  easing: 'easeOutElastic(1, .8)',
  loop: true,
  direction: 'alternate'
});
```

### SVG Animations

```javascript
// SVG attributes
anime({
  targets: '#circle',
  cx: 300,
  r: [20, 50],
  fill: '#FF0000',
  duration: 2000
});

// Path morphing
anime({
  targets: '#path',
  d: [
    { value: 'M0,0 L100,0 L100,100 L0,100 Z' },
    { value: 'M50,0 A50,50 0 1,1 49.9,0 Z' }
  ],
  easing: 'easeInOutQuad',
  duration: 2000
});

// Stroke dash animation
anime({
  targets: '#path',
  strokeDashoffset: [anime.setDashoffset, 0],
  easing: 'easeInOutSine',
  duration: 1500
});
```

### Timeline

```javascript
const timeline = anime.timeline({
  easing: 'easeOutExpo',
  duration: 750
});

timeline
  .add({
    targets: '.circle1',
    translateX: 250
  })
  .add({
    targets: '.circle2',
    translateX: 250,
    offset: '-=500' // 500ms before previous ends
  })
  .add({
    targets: '.circle3',
    translateX: 250,
    offset: 500 // 500ms after timeline start
  });
```

### Stagger

```javascript
anime({
  targets: '.circle',
  translateY: 300,
  delay: anime.stagger(100), // 100ms between each
  duration: 1000
});

// Stagger with options
anime({
  targets: '.circle',
  scale: 1.5,
  delay: anime.stagger(100, {
    start: 500, // Start delay
    from: 'center', // or 'first', 'last', index
    direction: 'reverse', // or 'normal'
    easing: 'easeInQuad',
    grid: [5, 5] // For grid layouts
  })
});
```

### Advanced Features

```javascript
// Function-based values
anime({
  targets: '.circle',
  translateX: (el, i) => 50 + i * 50,
  delay: (el, i) => i * 100
});

// Keyframes
anime({
  targets: '#circle',
  keyframes: [
    { translateY: -40, duration: 500 },
    { translateX: 250, duration: 500 },
    { translateY: 0, duration: 500 },
    { translateX: 0, duration: 500 }
  ],
  easing: 'easeOutElastic(1, .8)',
  loop: true
});

// Property parameters
anime({
  targets: '#circle',
  translateX: {
    value: 250,
    duration: 800,
    delay: 500,
    easing: 'easeInOutQuad'
  },
  scale: {
    value: 2,
    duration: 1600,
    delay: 800,
    easing: 'easeInOutQuart'
  }
});
```

### Callbacks

```javascript
anime({
  targets: '#circle',
  translateX: 300,
  begin: (anim) => console.log('Started'),
  update: (anim) => console.log('Progress:', anim.progress + '%'),
  complete: (anim) => console.log('Completed'),
  changeBegin: (anim) => console.log('Change begin'),
  changeComplete: (anim) => console.log('Change complete')
});
```

## Motion One

### Why Motion One?

**Pros:**
- Modern, web animations API-based
- Tiny (< 5kb)
- Fast performance
- MIT license

**Cons:**
- Newer, smaller community
- Fewer features than GSAP

### Installation

```bash
npm install motion
```

### Basic Usage

```javascript
import { animate, stagger, spring } from 'motion';

// Basic animation
animate('#circle', { x: 300, y: 100 }, { duration: 2 });

// Spring physics
animate('#circle', { scale: 1.5 }, {
  easing: spring({ stiffness: 100, damping: 10 })
});

// Stagger
animate('.circle', { y: 100 }, {
  delay: stagger(0.1)
});

// Timeline
const sequence = [
  ['#circle1', { x: 100 }],
  ['#circle2', { x: 100 }, { at: '-0.5' }], // Overlap
  ['#circle3', { x: 100 }]
];

animate(sequence);
```

## Comparison Table

| Feature | GSAP | Anime.js | Motion One |
|---------|------|----------|------------|
| **Size** | ~50kb | ~14kb | ~5kb |
| **License** | Free + Paid | MIT (Free) | MIT (Free) |
| **Performance** | Excellent | Very Good | Excellent |
| **SVG Support** | Excellent | Very Good | Good |
| **Learning Curve** | Moderate | Easy | Easy |
| **Documentation** | Excellent | Very Good | Good |
| **Community** | Large | Medium | Small |
| **Timeline** | Advanced | Good | Basic |
| **Morphing** | Yes (Paid) | Yes | No |
| **Path Animation** | Yes | Yes | Limited |
| **ScrollTrigger** | Yes (Plugin) | No | No |
| **Physics** | Limited | No | Springs |

## Choosing the Right Library

### Use GSAP when:
- Building production applications
- Need advanced features (morph, scrollTrigger)
- Want best performance and reliability
- Budget allows for paid license
- Complex timelines and sequences

### Use Anime.js when:
- Need free, MIT license
- Want simple, clean API
- Don't need advanced features
- Filesize matters but not critical
- Quick prototypes or personal projects

### Use Motion One when:
- Filesize is critical
- Want modern, web standards-based
- Need spring physics
- Simple animations sufficient
- Prefer modern API

### Use Vanilla JS when:
- Maximum control required
- Learning fundamentals
- No dependencies allowed
- Very simple animations
- Library overkill for use case

## Integration Patterns

### React Integration

```jsx
import { useEffect, useRef } from 'react';
import { gsap } from 'gsap';

function AnimatedCircle() {
  const circleRef = useRef(null);

  useEffect(() => {
    gsap.to(circleRef.current, {
      x: 300,
      duration: 2,
      repeat: -1,
      yoyo: true
    });
  }, []);

  return (
    <svg viewBox="0 0 400 400">
      <circle ref={circleRef} cx="50" cy="200" r="20" fill="blue" />
    </svg>
  );
}
```

### Vue Integration

```vue
<template>
  <svg viewBox="0 0 400 400">
    <circle ref="circle" cx="50" cy="200" r="20" fill="blue" />
  </svg>
</template>

<script>
import { gsap } from 'gsap';

export default {
  mounted() {
    gsap.to(this.$refs.circle, {
      attr: { cx: 350 },
      duration: 2,
      repeat: -1,
      yoyo: true
    });
  }
};
</script>
```

## Professional Tips

### Performance

```javascript
// Batch updates
gsap.set(['.circle1', '.circle2', '.circle3'], {
  x: 0,
  y: 0
});

// Use transforms over attributes
gsap.to('#circle', {
  x: 300, // Uses transform (GPU)
  duration: 1
});

// Avoid
gsap.to('#circle', {
  attr: { cx: 300 }, // Changes attribute (CPU)
  duration: 1
});

// Will-change hint
gsap.set('#circle', {
  willChange: 'transform'
});
```

### Reusability

```javascript
// Create reusable animation function
function bounceIn(element, options = {}) {
  return gsap.from(element, {
    scale: 0,
    opacity: 0,
    duration: 0.6,
    ease: 'back.out(1.7)',
    ...options
  });
}

// Use anywhere
bounceIn('#circle1');
bounceIn('#circle2', { delay: 0.5 });
```

### Cleanup

```javascript
// Kill specific animation
const tween = gsap.to('#circle', { x: 300, duration: 2 });
tween.kill();

// Kill all animations on element
gsap.killTweensOf('#circle');

// Pause all animations
gsap.globalTimeline.pause();
```

## Exercises

1. Build a multi-stage loading animation
2. Create an animated infographic with timeline
3. Make a scroll-triggered reveal animation
4. Build an animated SVG logo sequence
5. Create a morphing icon set
6. Make a complex data visualization with animations
7. Build an interactive animated illustration
8. Create a full-page animated experience

## Resources

### GSAP
- [Official Docs](https://greensock.com/docs/)
- [Ease Visualizer](https://greensock.com/ease-visualizer/)
- [Cheat Sheet](https://greensock.com/cheatsheet/)
- [Forum](https://greensock.com/forums/)

### Anime.js
- [Official Docs](https://animejs.com/documentation/)
- [CodePen Examples](https://codepen.io/collection/XLebem/)

### Motion One
- [Official Docs](https://motion.dev/)
- [Examples](https://motion.dev/examples)

### Learning
- [GreenSock Learning](https://greensock.com/learning/)
- [Creative Coding Club](https://www.creativecodingclub.com/)
- [Codrops](https://tympanus.net/codrops/category/tutorials/)

## Key Takeaways

1. Libraries save time and ensure compatibility
2. GSAP = most powerful, best for production
3. Anime.js = lightweight, free, good API
4. Motion One = tiny, modern, springs
5. Use transforms for best performance
6. Timelines for complex sequences
7. Stagger for elegant multiple element animations
8. Choose library based on project needs

## Conclusion

Congratulations! You've completed the SVG and SVG Animation Mastery curriculum!

**You now know:**
- SVG fundamentals (viewBox, shapes, paths)
- Math foundations (trig, linear algebra, parametric equations)
- Styling (fills, gradients, filters, masks)
- Transformations and matrices
- All animation methods (SMIL, CSS, JavaScript)
- Easing functions and timing
- Motion paths and morphing
- Physics-based animation
- Professional animation libraries

**Next Steps:**
1. Build projects using these skills
2. Share your work on CodePen, Twitter
3. Contribute to open source SVG tools
4. Keep learning - animation is endless!

Return to [00-SVG-MASTERY-INDEX.md](./00-SVG-MASTERY-INDEX.md) to review the complete curriculum.

**Keep animating!**
