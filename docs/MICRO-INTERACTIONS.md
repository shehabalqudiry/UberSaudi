# Micro-Interactions & Animation Specifications

## Motion Design Principles

### Core Philosophy
- **Purpose-driven**: Every animation should communicate or enhance UX
- **Responsive**: Animations should feel natural to user input
- **Performant**: 60 FPS target, GPU-accelerated
- **Consistent**: Follow the established easing and duration library
- **Accessible**: Respect `prefers-reduced-motion` setting

### Performance Guidelines
- Use `transform` and `opacity` for animations (GPU accelerated)
- Avoid animating `width`, `height`, `left`, `top` (triggers layout recalc)
- Use CSS animations/transitions when possible (lower CPU cost than JS)
- Throttle/debounce scroll and resize events
- Test on mid-range devices (iPhone XR, Galaxy A10)

---

## Button Interactions

### Primary Button Press (Tap/Click)
```
Timeline:
  0ms:   User presses button
         - Scale: 1 → 0.96
         - Opacity: 1 → 0.95
         - Duration: 60ms
         - Easing: ease-out
         - Haptic: Selection feedback

  60ms:  Release or sustained press
         - If released: Scale back to 1 over 120ms (ease-out-sine)
         - If sustained: Pulse effect (subtle breathing)

Animation:
  @keyframes buttonPress {
    0% { transform: scale(1); opacity: 1; }
    100% { transform: scale(0.96); opacity: 0.95; }
  }

CSS:
  .button:active {
    animation: buttonPress 60ms ease-out forwards;
  }
```

### Button Hover (Desktop)
```
Timeline:
  0ms:   Hover starts
         - Background color shift (via transition)
         - Shadow: increase from md to lg
         - Duration: 150ms
         - Easing: ease-out-sine

Animation:
  .button:hover {
    background-color: #0284C7; /* Darken primary */
    box-shadow: var(--shadow-lg);
    transition: all 150ms var(--easing-out-sine);
  }
```

### Button Loading State
```
Timeline:
  0ms:   Loading starts
         - Button disabled
         - Replace text with spinner icon
         - Fade out text (100ms)
         - Fade in spinner (100ms)

Spinner animation:
  @keyframes spin {
    0% { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
  }

CSS:
  .button.loading::after {
    content: '';
    display: inline-block;
    width: 16px;
    height: 16px;
    border: 2px solid rgba(255,255,255,0.3);
    border-top: 2px solid white;
    border-radius: 50%;
    animation: spin 1s linear infinite;
  }
```

### Button Success State
```
Timeline:
  On success:
  1. Button background turns green (#10B981)
  2. Text fades out (100ms)
  3. Checkmark icon fades in (100ms)
  4. Subtle pulse animation (400ms)
  5. Auto-dismiss or keep visible (depending on context)

Animation:
  @keyframes successPulse {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.1); }
  }

CSS:
  .button.success {
    background-color: #10B981;
  }

  .button.success::after {
    content: '✓';
    animation: successPulse 400ms ease-out-elastic;
  }
```

---

## Card Interactions

### Card Hover (Desktop)
```
Timeline:
  0ms:   Mouse enters card
         - Shadow: md → lg
         - Transform: translateY(0) → translateY(-4px)
         - Duration: 250ms
         - Easing: ease-out-sine

CSS:
  .card {
    transition: all 250ms var(--easing-out-sine);
  }

  .card:hover {
    box-shadow: var(--shadow-lg);
    transform: translateY(-4px);
  }
```

### Card Selection (Tap/Click)
```
Timeline:
  0ms:   Tap starts
         - Scale: 0.98 (quick tap feedback)
         - Duration: 100ms

  100ms: Tap complete
         - If selected: Border color to blue, scale to 1
         - Duration: 150ms
         - Easing: ease-out

CSS:
  .card:active {
    transform: scale(0.98);
  }

  .card.selected {
    border: 2px solid var(--color-primary);
    box-shadow: var(--shadow-lg);
    transform: scale(1);
    transition: all 150ms var(--easing-out);
  }
```

### Skeleton Loader (Card)
```
Animation: Shimmer effect (left to right)

@keyframes shimmer {
  0% {
    background-position: -1000px 0;
  }
  100% {
    background-position: 1000px 0;
  }
}

CSS:
  .skeleton {
    background: linear-gradient(
      90deg,
      #E5E7EB 0%,
      #F3F4F6 50%,
      #E5E7EB 100%
    );
    background-size: 1000px 100%;
    animation: shimmer 2s infinite;
  }
```

---

## Input Field Interactions

### Input Focus
```
Timeline:
  0ms:   User taps/clicks input
         - Border color: gray → blue (#0EA5E9)
         - Shadow: none → md
         - Background color: white → very subtle blue wash
         - Duration: 150ms
         - Easing: ease-out

CSS:
  input:focus {
    border-color: var(--color-primary);
    box-shadow: var(--shadow-md), 0 0 0 3px rgba(14, 165, 233, 0.1);
    background-color: rgba(14, 165, 233, 0.02);
    outline: none;
    transition: all 150ms var(--easing-out);
  }
```

### Input Error State
```
Timeline:
  0ms:   Error detected (usually on blur)
         - Border shakes (shake animation)
         - Border color: red (#EF4444)
         - Error message fades in below (100ms delay)

@keyframes shake {
  0%, 100% { transform: translateX(0); }
  10%, 30%, 50%, 70%, 90% { transform: translateX(-4px); }
  20%, 40%, 60%, 80% { transform: translateX(4px); }
}

CSS:
  input.error {
    border-color: var(--color-error);
    animation: shake 400ms var(--easing-in-out);
  }

  .error-message {
    color: var(--color-error);
    font-size: 12px;
    margin-top: 4px;
    animation: fadeIn 150ms ease-out 100ms both;
  }
```

### Input Value Change (Clear Button)
```
Timeline:
  User types:
  1. Clear (X) button appears (fade in, 100ms)
  2. Appears from right side (0.8 → 1.0 scale)

  User clears:
  1. Text disappears instantly
  2. Clear button disappears (fade out, 100ms)

CSS:
  .input-clear-button {
    opacity: 0;
    transition: opacity 100ms ease-out;
  }

  input:not(:placeholder-shown) ~ .input-clear-button {
    opacity: 1;
  }
```

---

## Bottom Sheet Interactions

### Bottom Sheet Entrance
```
Timeline:
  0ms:   Modal request → Bottom sheet opens
         - Backdrop fades in (250ms, opacity 0 → 0.4)
         - Sheet slides up from bottom (300ms)
         - Transform: translateY(100%) → translateY(0)
         - Easing: ease-out-sine

CSS:
  @keyframes slideUp {
    from { transform: translateY(100%); }
    to { transform: translateY(0); }
  }

  .bottom-sheet {
    animation: slideUp 300ms var(--easing-out-sine);
  }

  .backdrop {
    animation: fadeIn 250ms ease-out;
  }
```

### Bottom Sheet Swipe to Dismiss
```
Gesture: Pan/swipe down on handle bar

Timeline:
  During swipe:
  1. Sheet follows finger (translateY = finger position)
  2. Backdrop opacity follows: opacity = 1 - (position / maxHeight)

  On release:
  - If position > 30% of height: Snap to close (200ms)
  - If position < 30% of height: Snap back to open (200ms)

JS logic:
  let touchStart = 0;

  element.addEventListener('touchstart', (e) => {
    touchStart = e.touches[0].clientY;
  });

  element.addEventListener('touchmove', (e) => {
    let delta = e.touches[0].clientY - touchStart;
    if (delta > 0) {
      sheet.style.transform = `translateY(${delta}px)`;
      backdrop.style.opacity = 1 - (delta / height);
    }
  });

  element.addEventListener('touchend', (e) => {
    let delta = e.changedTouches[0].clientY - touchStart;
    if (delta > height * 0.3) {
      closeSheet(); // Snap to close
    } else {
      openSheet(); // Snap back to open
    }
  });
```

### Bottom Sheet Expansion (Swipe Up)
```
Timeline:
  0ms:   User swipes up on handle
         - Detects swipe gesture
         - Begins expansion animation

  As swiping:
         - Height animates to 80% or full height
         - Follow finger for responsive feel
         - Easing: ease-out (while dragging)

  On release:
         - If velocity high enough: Snap to full height
         - Otherwise: Snap to 50% height (peek position)
         - Duration: 300ms
         - Easing: ease-out-sine

Peek position example:
  - At 50% height, user can swipe again to expand
  - Or swipe down to collapse to original height
```

---

## Notification/Toast Interactions

### Toast Entrance
```
Timeline:
  0ms:   Toast appears
         - Slide in from top (200ms)
         - Opacity: 0 → 1 (200ms)
         - Transform: translateY(-100%) → translateY(0)
         - Easing: ease-out-sine

Animation:
  @keyframes slideInDown {
    from {
      transform: translateY(-100%);
      opacity: 0;
    }
    to {
      transform: translateY(0);
      opacity: 1;
    }
  }

CSS:
  .toast {
    animation: slideInDown 200ms var(--easing-out-sine);
  }
```

### Toast Auto-Dismiss
```
Timeline:
  0-4000ms: Toast visible
  4000ms:   Start dismiss animation
            - Slide out to top (200ms)
            - Opacity: 1 → 0 (200ms)
            - Easing: ease-out

  4200ms:   Remove from DOM

Animation:
  @keyframes slideOutUp {
    to {
      transform: translateY(-100%);
      opacity: 0;
    }
  }

CSS:
  .toast.dismissed {
    animation: slideOutUp 200ms var(--easing-out) forwards;
  }
```

### Toast Swipe to Dismiss
```
Gesture: Swipe up on toast

Timeline:
  During swipe:
         - Toast follows finger (translateY = finger position, capped at -100%)
         - Opacity reduces as position increases (0 → -100%)

  On release:
  - If velocity/position > threshold: Snap to dismiss
  - Else: Snap back to visible
  - Duration: 150ms
```

---

## Map Interactions

### Driver Location Update (Smooth)
```
Timeline:
  Location update received:
  1. Animate car marker to new location (not jump)
  2. Duration: 3000ms (time until next update)
  3. Easing: linear (realistic movement)
  4. Route line animates if updated

Animation:
  @keyframes moveToNewLocation {
    from { transform: translate(oldX, oldY); }
    to { transform: translate(newX, newY); }
  }

  .driver-marker {
    animation: moveToNewLocation 3s linear;
  }

Rotation (direction):
  - Also animate rotation smoothly
  - Rotate to match direction of travel
```

### Map Zoom (Pinch)
```
Gesture: Two-finger pinch or mouse wheel

Timeline:
  Smooth zoom in/out:
  - Each pinch increment zooms by 1 level
  - Duration: 300ms per zoom level
  - Easing: ease-out-sine
  - Center zoom on pinch center point

Animation:
  .map {
    transition: transform 300ms var(--easing-out-sine);
  }
```

### Map Pan (Drag)
```
Gesture: Single finger drag or mouse drag

Timeline:
  During drag:
         - Map follows finger (no delay)
         - Momentum tracking on release
         - Deceleration curve: ease-out

  After release (if momentum):
         - Map continues moving (friction animation)
         - Duration: 500-1000ms depending on velocity
         - Deceleration: exponential ease

Animation:
  .map {
    transition: transform 600ms var(--easing-out-sine);
  }
```

---

## Radar / Searching Animation (Driver App)

### Pulse Radar Effect (Incoming Request)
```
Multiple concentric circles expanding

@keyframes radarPulse1 {
  0% {
    transform: scale(0);
    opacity: 1;
  }
  100% {
    transform: scale(1);
    opacity: 0;
  }
}

CSS:
  .radar-circle:nth-child(1) {
    animation: radarPulse1 1.5s ease-out infinite;
  }

  .radar-circle:nth-child(2) {
    animation: radarPulse1 1.5s ease-out 0.5s infinite;
  }

  .radar-circle:nth-child(3) {
    animation: radarPulse1 1.5s ease-out 1s infinite;
  }
```

### Animated Car Entry (3D-like)
```
Timeline:
  0ms:   Car off-screen (right, RTL)
  200ms: Car enters screen (slides in)
  600ms: Car at center
  800ms: Car bounces (settle animation)

Transformation:
  - translateX: Full screen width → center (translateX(-50% relative to position))
  - Scale: 0.8 → 1.0
  - Shadow: grows as car approaches

@keyframes carEntry {
  0% {
    transform: translateX(100%) scaleX(0.8);
    opacity: 0;
  }
  50% {
    opacity: 1;
  }
  100% {
    transform: translateX(0) scaleX(1);
    opacity: 1;
  }
}

@keyframes carBounce {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-8px);
  }
}

CSS:
  .car-icon {
    animation: carEntry 600ms var(--easing-out-elastic),
               carBounce 400ms var(--easing-out-elastic) 600ms;
  }
```

---

## Loading States

### Skeleton Loading (Shimmer)
```
Already described above - use for:
- Text lines
- Avatar placeholders
- Card containers
- Map loading
```

### Progress Bar (Deterministic)
```
@keyframes progress {
  from { width: 0%; }
  to { width: 100%; }
}

CSS:
  .progress-bar {
    animation: progress 5s linear; /* Adjust duration based on actual progress */
  }

Indeterminate (unknown duration):
  @keyframes indeterminateProgress {
    0% { width: 0%; }
    50% { width: 75%; }
    100% { width: 100%; }
  }

  CSS:
    .progress-bar.indeterminate {
      animation: indeterminateProgress 1.5s ease-in-out infinite;
    }
```

### Loading Spinner
```
Already described above
- Used for generic loading
- Replace button content during submissions
- Show in loading screens
```

---

## Accessibility Considerations

### Respect Prefers-Reduced-Motion
```
CSS:
  @media (prefers-reduced-motion: reduce) {
    * {
      animation-duration: 0.01ms !important;
      animation-iteration-count: 1 !important;
      transition-duration: 0.01ms !important;
    }

    /* Or disable specific animations */
    .card {
      transition: none;
    }

    button:active {
      animation: none;
      transform: none;
    }
  }
```

### Focus Indicators
```
Always visible and high contrast:

CSS:
  button:focus,
  input:focus {
    outline: 2px solid var(--color-primary);
    outline-offset: 2px;
  }

  /* Don't remove focus on click */
  button:focus:not(:focus-visible) {
    outline: 2px solid var(--color-primary);
  }
```

### Touch Targets
- Minimum 48px × 48px
- Padding between targets: 8px
- Animation scale should not reduce hit area significantly

### Color + Motion
- Don't rely on color alone to communicate status
- Use animations in addition to color changes
- Example: Success not just "turn green", but "turn green + checkmark animation + haptic"

---

## Device-Specific Haptics

### iOS (Haptic Feedback)
```
JavaScript:
  // Light impact
  if (window.navigator && window.navigator.vibrate) {
    window.navigator.vibrate(10);
  }

  // Multiple taps (success)
  window.navigator.vibrate([20, 10, 20]);

  // Heavy feedback (error)
  window.navigator.vibrate(50);
```

### Android (Haptic Feedback)
```
Similar to iOS using Vibration API:
  - Short: 15ms
  - Medium: 30ms
  - Long: 50ms
  - Pattern: [delay, vibrate, delay, vibrate, ...]

Use cases:
  - Button press: 10ms
  - Success: [10, 5, 10] (double tap feel)
  - Error: [50, 20, 50] (heavy feedback)
  - Selection: 5ms (light)
```

---

## Performance Optimization Tips

### GPU Acceleration
```
Use transform and opacity (GPU accelerated):
  ✓ transform: translate, scale, rotate
  ✓ opacity

Don't animate:
  ✗ width, height (layout recalc)
  ✗ left, top, bottom, right
  ✗ padding, margin
  ✗ box-shadow (expensive)

Exception: box-shadow can be GPU accelerated with:
  will-change: box-shadow;
```

### will-change Property
```
Use sparingly (signals to browser to optimize):

CSS:
  .interactive-element {
    will-change: transform, opacity;
  }

  /* Remove after animation completes */
  .interactive-element:not(:hover) {
    will-change: auto;
  }
```

### Throttling/Debouncing Events
```
JavaScript:
  // Throttle scroll events (for map updates)
  let lastUpdate = 0;
  window.addEventListener('scroll', () => {
    const now = Date.now();
    if (now - lastUpdate > 100) {
      updateMap();
      lastUpdate = now;
    }
  });

  // Debounce resize events
  let resizeTimeout;
  window.addEventListener('resize', () => {
    clearTimeout(resizeTimeout);
    resizeTimeout = setTimeout(() => {
      recalculateLayout();
    }, 250);
  });
```

### Request Animation Frame
```
Use requestAnimationFrame for smooth animations:

JavaScript:
  let position = 0;
  function animate() {
    position += 2;
    element.style.transform = `translateX(${position}px)`;

    if (position < targetPosition) {
      requestAnimationFrame(animate);
    }
  }

  animate();
```
