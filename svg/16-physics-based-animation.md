# Physics-Based Animation

## Mental Model: Simulating Reality

Physics-based animation = **Calculating motion using real-world physics**

Instead of: "Move from A to B in 2 seconds"
Think: "Apply force, let gravity/friction/springs determine motion"

**Result:** Natural, believable, organic motion

## Core Physics Concepts

### Position, Velocity, Acceleration

```javascript
class PhysicsObject {
  constructor(x, y) {
    this.position = { x, y };
    this.velocity = { x: 0, y: 0 };
    this.acceleration = { x: 0, y: 0 };
    this.mass = 1;
  }

  applyForce(force) {
    // F = ma, so a = F/m
    this.acceleration.x += force.x / this.mass;
    this.acceleration.y += force.y / this.mass;
  }

  update(deltaTime) {
    // Velocity changes based on acceleration
    this.velocity.x += this.acceleration.x * deltaTime;
    this.velocity.y += this.acceleration.y * deltaTime;

    // Position changes based on velocity
    this.position.x += this.velocity.x * deltaTime;
    this.position.y += this.velocity.y * deltaTime;

    // Reset acceleration (forces must be reapplied each frame)
    this.acceleration.x = 0;
    this.acceleration.y = 0;
  }
}
```

**Mental Model:**
- **Acceleration:** How quickly velocity changes (m/s²)
- **Velocity:** How quickly position changes (m/s)
- **Position:** Where the object is (m)

### Forces

```javascript
// Gravity
const gravity = { x: 0, y: 9.8 };

// Wind
const wind = { x: 0.5, y: 0 };

// Friction (opposite to velocity)
function friction(velocity, coefficient = 0.01) {
  const speed = Math.sqrt(velocity.x ** 2 + velocity.y ** 2);
  if (speed === 0) return { x: 0, y: 0 };

  return {
    x: -(velocity.x / speed) * coefficient * speed,
    y: -(velocity.y / speed) * coefficient * speed
  };
}

// Drag (proportional to velocity squared)
function drag(velocity, coefficient = 0.01) {
  const speed = Math.sqrt(velocity.x ** 2 + velocity.y ** 2);
  if (speed === 0) return { x: 0, y: 0 };

  return {
    x: -(velocity.x / speed) * coefficient * speed * speed,
    y: -(velocity.y / speed) * coefficient * speed * speed
  };
}
```

## Gravity and Bouncing

### Basic Gravity

```javascript
class Ball {
  constructor(x, y, radius) {
    this.x = x;
    this.y = y;
    this.vx = 0;
    this.vy = 0;
    this.radius = radius;
    this.gravity = 0.5;
    this.bounce = 0.8; // Coefficient of restitution
    this.ground = 400;
  }

  update() {
    // Apply gravity
    this.vy += this.gravity;

    // Update position
    this.x += this.vx;
    this.y += this.vy;

    // Ground collision
    if (this.y + this.radius > this.ground) {
      this.y = this.ground - this.radius;
      this.vy *= -this.bounce; // Reverse and reduce velocity
    }

    // Walls
    if (this.x - this.radius < 0 || this.x + this.radius > 800) {
      this.vx *= -this.bounce;
      this.x = this.x < 400 ? this.radius : 800 - this.radius;
    }
  }

  draw(element) {
    element.setAttribute('cx', this.x);
    element.setAttribute('cy', this.y);
  }
}

// Animation loop
const ball = new Ball(400, 100, 20);

function animate() {
  ball.update();
  ball.draw(circleElement);
  requestAnimationFrame(animate);
}

animate();
```

### Energy Loss

```javascript
class RealisticBall extends Ball {
  update() {
    this.vy += this.gravity;

    this.x += this.vx;
    this.y += this.vy;

    // Ground collision with energy loss
    if (this.y + this.radius > this.ground) {
      this.y = this.ground - this.radius;
      this.vy *= -this.bounce;

      // Stop bouncing if energy too low
      if (Math.abs(this.vy) < 0.5) {
        this.vy = 0;
      }

      // Apply friction on ground
      this.vx *= 0.95;
    }
  }
}
```

## Springs

### Hooke's Law: F = -k × x

```javascript
class Spring {
  constructor(k = 0.1, damping = 0.9) {
    this.k = k; // Stiffness
    this.damping = damping; // Damping (energy loss)
  }

  getForce(position, target) {
    // Displacement from target
    const dx = target.x - position.x;
    const dy = target.y - position.y;

    // F = -k × displacement
    return {
      x: dx * this.k,
      y: dy * this.k
    };
  }
}

class SpringObject {
  constructor(x, y) {
    this.position = { x, y };
    this.velocity = { x: 0, y: 0 };
    this.target = { x, y };
    this.spring = new Spring(0.1, 0.8);
  }

  update() {
    const force = this.spring.getForce(this.position, this.target);

    // Apply force
    this.velocity.x += force.x;
    this.velocity.y += force.y;

    // Apply damping
    this.velocity.x *= this.spring.damping;
    this.velocity.y *= this.spring.damping;

    // Update position
    this.position.x += this.velocity.x;
    this.position.y += this.velocity.y;
  }

  setTarget(x, y) {
    this.target.x = x;
    this.target.y = y;
  }
}

// Usage: Follow mouse with spring
const springObj = new SpringObject(400, 300);

svg.addEventListener('mousemove', (e) => {
  const rect = svg.getBoundingClientRect();
  springObj.setTarget(
    e.clientX - rect.left,
    e.clientY - rect.top
  );
});

function animate() {
  springObj.update();
  element.setAttribute('cx', springObj.position.x);
  element.setAttribute('cy', springObj.position.y);
  requestAnimationFrame(animate);
}
```

### Damped Spring (More Realistic)

```javascript
function dampedSpring(current, target, velocity, springConstant = 0.2, dampingRatio = 0.5, deltaTime = 1) {
  const displacement = target - current;
  const springForce = springConstant * displacement;
  const dampingForce = -2 * dampingRatio * Math.sqrt(springConstant) * velocity;

  const acceleration = springForce + dampingForce;
  velocity += acceleration * deltaTime;
  current += velocity * deltaTime;

  return { position: current, velocity };
}

// Usage
let x = 100;
let vx = 0;
const targetX = 500;

function animate() {
  const result = dampedSpring(x, targetX, vx, 0.2, 0.5);
  x = result.position;
  vx = result.velocity;

  element.setAttribute('cx', x);
  requestAnimationFrame(animate);
}
```

## Pendulum

### Simple Pendulum

```javascript
class Pendulum {
  constructor(originX, originY, length, angle = Math.PI / 4) {
    this.origin = { x: originX, y: originY };
    this.length = length;
    this.angle = angle;
    this.angularVelocity = 0;
    this.angularAcceleration = 0;
    this.gravity = 0.4;
    this.damping = 0.995; // Air resistance
  }

  update() {
    // Angular acceleration = -(g / L) × sin(θ)
    this.angularAcceleration = (-this.gravity / this.length) * Math.sin(this.angle);

    this.angularVelocity += this.angularAcceleration;
    this.angularVelocity *= this.damping;
    this.angle += this.angularVelocity;
  }

  getBobPosition() {
    return {
      x: this.origin.x + this.length * Math.sin(this.angle),
      y: this.origin.y + this.length * Math.cos(this.angle)
    };
  }

  draw(lineElement, circleElement) {
    const bob = this.getBobPosition();

    lineElement.setAttribute('x1', this.origin.x);
    lineElement.setAttribute('y1', this.origin.y);
    lineElement.setAttribute('x2', bob.x);
    lineElement.setAttribute('y2', bob.y);

    circleElement.setAttribute('cx', bob.x);
    circleElement.setAttribute('cy', bob.y);
  }
}

// Interactive pendulum
const pendulum = new Pendulum(400, 50, 200);

svg.addEventListener('click', (e) => {
  const rect = svg.getBoundingClientRect();
  const clickX = e.clientX - rect.left;
  const clickY = e.clientY - rect.top;

  const dx = clickX - pendulum.origin.x;
  const dy = clickY - pendulum.origin.y;

  pendulum.angle = Math.atan2(dx, dy);
  pendulum.angularVelocity = 0;
});

function animate() {
  pendulum.update();
  pendulum.draw(lineElement, circleElement);
  requestAnimationFrame(animate);
}
```

## Collision Detection

### Circle-Circle Collision

```javascript
function circleCollision(c1, c2) {
  const dx = c2.x - c1.x;
  const dy = c2.y - c1.y;
  const distance = Math.sqrt(dx * dx + dy * dy);
  const minDist = c1.radius + c2.radius;

  if (distance < minDist) {
    // Collision detected
    const overlap = minDist - distance;
    const nx = dx / distance; // Normal x
    const ny = dy / distance; // Normal y

    // Separate circles
    c1.x -= nx * overlap * 0.5;
    c1.y -= ny * overlap * 0.5;
    c2.x += nx * overlap * 0.5;
    c2.y += ny * overlap * 0.5;

    // Elastic collision response
    const relativeVelocityX = c2.vx - c1.vx;
    const relativeVelocityY = c2.vy - c1.vy;

    const speed = relativeVelocityX * nx + relativeVelocityY * ny;

    if (speed < 0) return; // Moving apart already

    const impulse = 2 * speed / (c1.mass + c2.mass);

    c1.vx += impulse * c2.mass * nx;
    c1.vy += impulse * c2.mass * ny;
    c2.vx -= impulse * c1.mass * nx;
    c2.vy -= impulse * c1.mass * ny;
  }
}
```

### Circle-Rectangle Collision

```javascript
function circleRectCollision(circle, rect) {
  // Find closest point on rectangle to circle
  const closestX = Math.max(rect.x, Math.min(circle.x, rect.x + rect.width));
  const closestY = Math.max(rect.y, Math.min(circle.y, rect.y + rect.height));

  const dx = circle.x - closestX;
  const dy = circle.y - closestY;

  const distance = Math.sqrt(dx * dx + dy * dy);

  if (distance < circle.radius) {
    // Collision detected
    const overlap = circle.radius - distance;

    if (distance === 0) {
      // Circle center inside rectangle
      circle.y = rect.y - circle.radius;
      circle.vy *= -0.8;
    } else {
      const nx = dx / distance;
      const ny = dy / distance;

      circle.x += nx * overlap;
      circle.y += ny * overlap;

      // Reflect velocity
      const dot = circle.vx * nx + circle.vy * ny;
      circle.vx -= 2 * dot * nx;
      circle.vy -= 2 * dot * ny;

      circle.vx *= 0.8;
      circle.vy *= 0.8;
    }
  }
}
```

## Verlet Integration

More stable than Euler integration for constraints.

```javascript
class VerletPoint {
  constructor(x, y, pinned = false) {
    this.x = x;
    this.y = y;
    this.oldX = x;
    this.oldY = y;
    this.pinned = pinned;
  }

  update(deltaTime = 1) {
    if (this.pinned) return;

    const vx = this.x - this.oldX;
    const vy = this.y - this.oldY;

    this.oldX = this.x;
    this.oldY = this.y;

    // Add gravity
    this.x += vx;
    this.y += vy + 0.5 * deltaTime * deltaTime; // gravity
  }

  constrain(minX, minY, maxX, maxY) {
    if (this.x < minX) this.x = minX;
    if (this.x > maxX) this.x = maxX;
    if (this.y < minY) this.y = minY;
    if (this.y > maxY) this.y = maxY;
  }
}

class VerletStick {
  constructor(p1, p2) {
    this.p1 = p1;
    this.p2 = p2;
    const dx = p2.x - p1.x;
    const dy = p2.y - p1.y;
    this.length = Math.sqrt(dx * dx + dy * dy);
  }

  constrain() {
    const dx = this.p2.x - this.p1.x;
    const dy = this.p2.y - this.p1.y;
    const distance = Math.sqrt(dx * dx + dy * dy);

    if (distance === 0) return;

    const diff = (this.length - distance) / distance;

    const offsetX = dx * diff * 0.5;
    const offsetY = dy * diff * 0.5;

    if (!this.p1.pinned) {
      this.p1.x -= offsetX;
      this.p1.y -= offsetY;
    }

    if (!this.p2.pinned) {
      this.p2.x += offsetX;
      this.p2.y += offsetY;
    }
  }
}

// Cloth/Rope simulation
class Cloth {
  constructor(width, height, spacing) {
    this.points = [];
    this.sticks = [];

    // Create points grid
    for (let y = 0; y <= height; y++) {
      for (let x = 0; x <= width; x++) {
        const pinned = y === 0; // Pin top row
        this.points.push(new VerletPoint(x * spacing, y * spacing, pinned));
      }
    }

    // Create constraints (horizontal, vertical, diagonal)
    for (let y = 0; y <= height; y++) {
      for (let x = 0; x <= width; x++) {
        const i = y * (width + 1) + x;

        if (x < width) {
          // Horizontal
          this.sticks.push(new VerletStick(this.points[i], this.points[i + 1]));
        }

        if (y < height) {
          // Vertical
          this.sticks.push(new VerletStick(this.points[i], this.points[i + width + 1]));
        }
      }
    }
  }

  update(iterations = 5) {
    // Update points
    this.points.forEach(p => {
      p.update();
      p.constrain(0, 0, 800, 600);
    });

    // Satisfy constraints (multiple iterations for stability)
    for (let i = 0; i < iterations; i++) {
      this.sticks.forEach(s => s.constrain());
    }
  }
}
```

## Particle Systems

```javascript
class Particle {
  constructor(x, y) {
    this.x = x;
    this.y = y;
    this.vx = (Math.random() - 0.5) * 5;
    this.vy = (Math.random() - 0.5) * 5;
    this.life = 1.0;
    this.decay = 0.01 + Math.random() * 0.01;
    this.size = 3 + Math.random() * 3;
    this.gravity = 0.1;
  }

  update() {
    this.vy += this.gravity;
    this.x += this.vx;
    this.y += this.vy;
    this.life -= this.decay;
  }

  isDead() {
    return this.life <= 0;
  }
}

class ParticleEmitter {
  constructor(x, y, rate = 5) {
    this.x = x;
    this.y = y;
    this.rate = rate;
    this.particles = [];
  }

  emit() {
    for (let i = 0; i < this.rate; i++) {
      this.particles.push(new Particle(this.x, this.y));
    }
  }

  update() {
    // Update all particles
    for (let i = this.particles.length - 1; i >= 0; i--) {
      this.particles[i].update();

      if (this.particles[i].isDead()) {
        this.particles.splice(i, 1);
      }
    }
  }

  draw(svg) {
    // Remove old particles
    svg.querySelectorAll('.particle').forEach(p => p.remove());

    // Draw new particles
    this.particles.forEach(p => {
      const circle = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
      circle.classList.add('particle');
      circle.setAttribute('cx', p.x);
      circle.setAttribute('cy', p.y);
      circle.setAttribute('r', p.size);
      circle.setAttribute('fill', `hsla(30, 100%, 50%, ${p.life})`);
      svg.appendChild(circle);
    });
  }
}

// Firework example
const emitter = new ParticleEmitter(400, 300);

function animate() {
  emitter.emit();
  emitter.update();
  emitter.draw(svg);
  requestAnimationFrame(animate);
}
```

## Attraction and Repulsion

```javascript
function attract(obj1, obj2, strength = 0.1) {
  const dx = obj2.x - obj1.x;
  const dy = obj2.y - obj1.y;
  const distSq = dx * dx + dy * dy;
  const dist = Math.sqrt(distSq);

  if (dist < 1) return { x: 0, y: 0 };

  const force = strength / distSq; // Inverse square law

  return {
    x: (dx / dist) * force,
    y: (dy / dist) * force
  };
}

function repel(obj1, obj2, strength = 100) {
  const force = attract(obj1, obj2, -strength);
  return force;
}

// Gravitational system
class GravitySystem {
  constructor() {
    this.objects = [];
  }

  add(x, y, mass) {
    this.objects.push({
      x, y,
      vx: 0, vy: 0,
      mass
    });
  }

  update() {
    // Apply forces between all pairs
    for (let i = 0; i < this.objects.length; i++) {
      for (let j = i + 1; j < this.objects.length; j++) {
        const force = attract(this.objects[i], this.objects[j], 10);

        this.objects[i].vx += force.x;
        this.objects[i].vy += force.y;
        this.objects[j].vx -= force.x;
        this.objects[j].vy -= force.y;
      }
    }

    // Update positions
    this.objects.forEach(obj => {
      obj.x += obj.vx;
      obj.y += obj.vy;
      obj.vx *= 0.99; // Slight damping
      obj.vy *= 0.99;
    });
  }
}
```

## Exercises

1. Create a bouncing balls simulation with gravity and collisions
2. Build an interactive pendulum that responds to drag
3. Make a cloth/rope simulation with Verlet integration
4. Create a particle explosion on click
5. Build a planetary orbit system with gravity
6. Make a spring-based menu animation
7. Create a physics-based character controller
8. Build a chain/ragdoll physics demo

## Resources

### Videos
- [Coding Math Series - Keith Peters](https://www.youtube.com/user/codingmath)
- [The Nature of Code - Daniel Shiffman](https://www.youtube.com/user/shiffman)

### Books
- "The Nature of Code" by Daniel Shiffman
- "Physics for JavaScript Games" by Dev Ramtal

### Articles
- [Game Physics - Wikipedia](https://en.wikipedia.org/wiki/Game_physics)
- [Verlet Integration](https://www.algorithm-archive.org/contents/verlet_integration/verlet_integration.html)

## Key Takeaways

1. Physics = position, velocity, acceleration
2. F = ma (force = mass × acceleration)
3. Springs: F = -k × displacement
4. Damping prevents infinite oscillation
5. Verlet integration for constraints
6. Collision detection + response
7. Particle systems for effects
8. Attraction/repulsion for organic movement

## Next Steps
Continue to [17-advanced-animation-libraries.md](./17-advanced-animation-libraries.md) to learn professional animation tools.
