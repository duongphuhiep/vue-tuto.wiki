# Optimize animation loop
Use [d3-timer](https://github.com/d3/d3-timer) to perform the animation loop: 

https://blog.envylabs.com/loops-d3-timer-2c5f4313588

```
// Before
requestAnimationFrame(loop);

// After
d3.timer(loop);
```

With `d3.timer()`, we gain a painless method for combining any scattered animations across our codebase. Alongside the primary functionality, it provides:

* A polyfill for `requestAnimationFrame`
* Access to the elapsed time since the timer began
* The ability to delay the timer’s start

# Smooth animation

[vuejs suggests](https://vuejs.org/v2/guide/transitioning-state.html) the [tweenjs](https://github.com/tweenjs/tween.js) for smooth value transition == smooth motion
