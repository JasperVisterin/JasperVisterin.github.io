---
title: 'Finding Limits in the Wild, a Guide for Engineers'
date: 2025-11-14
permalink: /posts/wild_limits
tags:
  - Calculus
---

<style>
  /* Scoped to .lp-* classes so nothing else on the site is affected. */
  .lp-figure { margin: 1.8em auto; text-align: center; }
  .lp-figure img { max-width: 100%; height: auto; border-radius: 10px; box-shadow: 0 4px 10px rgba(0, 0, 0, 0.15); }
  .lp-figure figcaption { margin-top: 0.7em; font-size: 0.95em; line-height: 1.45; }
  .lp-credit { display: block; margin-top: 0.3em; font-size: 0.75em; opacity: 0.7; }
  .lp-crop { display: inline-block; width: 250px; height: 250px; overflow: hidden; border-radius: 10px; box-shadow: 0 4px 10px rgba(0, 0, 0, 0.15); }
  .lp-crop img { max-width: none; width: 500px; height: auto; border-radius: 0; box-shadow: none; }
  .lp-gallery { display: flex; flex-wrap: wrap; justify-content: center; align-items: flex-start; gap: 1.5em; margin: 1.8em 0; }
  .lp-gallery .lp-figure { margin: 0; flex: 1 1 260px; max-width: 400px; }
  .lp-video { position: relative; width: 100%; max-width: 560px; margin: 1.2em auto; aspect-ratio: 16 / 9; border-radius: 10px; overflow: hidden; box-shadow: 0 4px 10px rgba(0, 0, 0, 0.15); }
  .lp-video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }
  .lp-quote {
    position: relative; margin: 1.4em 0; padding: 1em 1.4em 1em 3.2em;
    border-radius: 10px; font-size: 1.08em; font-style: italic; line-height: 1.55;
    background: linear-gradient(135deg, rgba(47, 127, 147, 0.12), rgba(47, 127, 147, 0.03));
  }
  .lp-quote::before {
    content: "\201C"; position: absolute; left: 0.35em; top: -0.05em;
    font-size: 3.4em; font-style: normal; line-height: 1; color: rgba(47, 127, 147, 0.45);
  }
  .lp-quote p { margin: 0; }
  .lp-quote p + p { margin-top: 0.4em; }
</style>

When teaching calculus, students often ask why they need to learn about limits and all these messy rules like L'Hôpital's and Taylor series. For instance, they are skeptical whether they will ever decide if a bridge collapses by calculating a limit. This is fair. After all, in the real world, you usually won't sit down and compute

$$
\lim _{x \rightarrow 0} \frac{\sin x-x}{x^{3}}.
$$

But this mindset misses one thing. You couldn't even write the equations that predict whether a bridge breaks without the idea of a limit. Many equations in structural mechanics are based on the idea of a limit. For instance, when you analyze a very small part of a structure, you're effectively taking the limit as that part's size goes to zero. This is done A LOT in structural mechanics. Many things in science start by saying,

<div class="lp-quote" markdown="1">

What if we consider a small part of something?

Or: what if we give something a very little push?

</div>

Nature can actually be quite sneaky. Everything around you is made of a discrete number of particles: atoms, electrons, digital pixels. However, everything looks smooth. A river looks like a continuous flow. Why? Because when billions of tiny things act together, everything blurs into a continuous flow. That blur is what limits formalize.

So, okay, limits are apparently important, but you are still not convinced. Let me give you a short tour to show why limits matter and are actually one of the deepest ideas in all of mathematics and engineering.

## Limits are the foundation of calculus

Why do we care? Well, when you sit down and list every important concept in calculus, it turns out that EVERY SINGLE ONE OF THEM is based on a limit.

Let's consider the first large pillar of calculus: derivatives. The derivative of a function $$f$$ is the instantaneous rate of change at a given point of the curve of that function $$f$$.

Imagine you're hiking up a mountain, where the height of the mountain at point $$x$$ is described by $$f(x)$$. Over some horizontal distance, you can compute your average rate of climb. In other words, you can determine the average height increase $$\Delta y$$ over a horizontal distance $$\Delta x$$. For a height of $$f(x)$$, the average rate of change between the points $$x_{1}$$ and $$x_{2}$$ is:

$$
r=\frac{\Delta y}{\Delta x}=\frac{f\left(x_{2}\right)-f\left(x_{1}\right)}{x_{2}-x_{1}}=\frac{f\left(x_{2}\right)-f\left(x_{1}\right)}{\Delta x}.
$$

Here $$\Delta y$$ is the vertical increase in height when walking a horizontal distance $$\Delta x$$. However, how can you correctly define the rate of increase when you stand at a specific point like $$x_{0}$$?

Now, we do not want the average over a walked horizontal distance $$\Delta x$$, but the rate of change at one specific point. How can we actually do this? The trick is to make $$\Delta x$$ very small. Consequently, we need a limit, and that limit is

<div class="notice--info" markdown="1">

$$
f^{\prime}\left(x_{0}\right)=\lim_{\Delta x \rightarrow 0} \frac{f\left(x_{0}+\Delta x\right)-f\left(x_{0}\right)}{x_{0}+\Delta x-x_{0}}=\lim_{\Delta x \rightarrow 0} \frac{f\left(x_{0}+\Delta x\right)-f\left(x_{0}\right)}{\Delta x}.
$$

</div>

That’s the moment calculus was born. Someone, somewhere, asked:

<div class="lp-quote" markdown="1">

What if I shrink my step $$\Delta x$$ until it disappears?

</div>

**WAIT A MINUTE!** We make $$\Delta x$$ very small, so don't we divide by zero then? And we know for a fact that dividing by zero is not defined. Well, assuming that you are not walking on a mountain with a vertical slope, you are okay. In that case, the change of $$f$$ for a small step $$\Delta x$$ will also be very small. This means that you get a $$0/0$$ indeterminate form, because you have a zero in both the numerator and the denominator. Usually, these zeros will cancel out as long as your mountain does not have any vertical slopes or sharp edges.

<figure class="lp-figure" style="max-width: 420px;">
  <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Tangent_animation.gif" alt="Animation of a secant line turning into the tangent line as the step size goes to zero" loading="lazy">
  <figcaption>As \(\Delta x \to 0\), the secant line becomes the tangent line.
    <span class="lp-credit"><a href="https://commons.wikimedia.org/wiki/File:Tangent_animation.gif">Brnbrnz</a>, <a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a>, via Wikimedia Commons</span>
  </figcaption>
</figure>

To properly say what we mean by a derivative, we need to use limits. We cannot say:

<div class="lp-quote" markdown="1">

Trust me bro, we make $$\Delta x$$ arbitrarily small.

</div>

We need to actually say properly what we are doing, and we can do so by using a limit.

Do you know what else uses limits? It is the other thing you discuss in calculus, and it is usually everyone's favourite. **CORRECT: integrals!** Suppose that you want to estimate the area under a curve $$f$$. Then you can just go for the engineering approach: slice the area into different intervals and approximate the actual area by a bunch of rectangles.

<figure class="lp-figure" style="max-width: 600px;">
  <img src="https://upload.wikimedia.org/wikipedia/commons/c/c3/Riemann_sum_%28middlebox%29.gif" alt="Animation of a Riemann sum with more and more rectangles approaching the area under a curve" loading="lazy">
  <figcaption>More rectangles, better area.
    <span class="lp-credit"><a href="https://commons.wikimedia.org/wiki/File:Riemann_sum_(middlebox).gif">09glasgow09</a>, <a href="https://creativecommons.org/licenses/by-sa/3.0/">CC BY-SA 3.0</a>, via Wikimedia Commons</span>
  </figcaption>
</figure>

In other words, the more rectangles we take, the closer we get to the actual area. In formulas, this looks like:

<div class="notice--info" markdown="1">

$$
A=\int_{a}^{b} f(x)\, d x=\lim_{N \rightarrow \infty} \sum_{i=1}^{N} f\left(x_{i}\right) \Delta x,
$$

$$
x_{i}=a+\left(i-\tfrac{1}{2}\right)\Delta x, \quad i=1, \ldots, N, \qquad \Delta x=\frac{b-a}{N}.
$$

</div>

Again, we simply need a limit to properly describe what we are doing.

A small disclaimer: when actually computing integrals in practice, we often use more sophisticated methods. But the Riemann sum is the conceptual foundation of the integral, and it is crucial in calculus.

So in essence, literally everything we do in calculus is built on the notion of a limit. Without limits, we couldn't define what it means for something to change smoothly, become very small, very large, ...

Before the concept of a limit was formalized, approaching a value was just intuition. If you think that this concept of a limit is weird, don't worry. The ancient Greeks also struggled with the idea of something becoming arbitrarily small or large. Democritus reasoned that if you repeatedly divide a substance, you must eventually reach a point where it can no longer be divided. Zeno's paradox, which is something for a future post, is another illustration of the Greeks struggling with limits. However, to discover new concepts you sometimes need to go against the current ideas. As limits are essential to everything in modern math, it is tempting to say that if the ancient Greeks had already understood limits, current math would be much more advanced.

## Bridge between the discrete and the continuous

Matter is made of atoms, signals are transmitted by electrons, and computers handle numbers one step at a time. So in essence, everything is guided by many discrete things. But models in science and engineering are continuous. A beam bends smoothly, a fluid flows continuously, a voltage varies over time. When many discrete components act together, their combined behaviour appears continuous.

The best example I have seen of this is a large number of billiard balls moving at a constant speed and colliding with each other. If you make the number of billiard balls very large, you get to see very continuous behaviour, like the diffusion of particles in a space. Another example is the world of finance, where a large number of discrete actors make the market look like a continuously moving thing.

<div class="lp-video">
  <iframe src="https://www.youtube.com/embed/8JRyqFkX95k" title="YouTube video: many colliding particles behaving like a continuum" loading="lazy" allowfullscreen></iframe>
</div>

<div class="lp-video">
  <iframe src="https://www.youtube.com/embed/h8XfHq9Kwgw" title="YouTube video: discrete actors producing continuous behaviour" loading="lazy" allowfullscreen></iframe>
</div>

By adding up many discrete effects, you end up with something that behaves continuously. It's actually similar to plotting a curve $$f(x)$$ on a computer: what you see are discrete sampled points that appear smooth.

But then, how do we justify replacing the discrete with the continuous? By taking a limit, we can go from a discrete world to a continuous one. Just as increasing the number of billiard balls gives us a continuous flow, a sum becomes an integral:

$$
\int_{a}^{b} f(x)\, d x=\lim_{N \rightarrow \infty} \sum_{i=1}^{N} f\left(x_{i}\right) \Delta x.
$$

A finite difference between two function values becomes a derivative:

$$
\lim _{h \rightarrow 0} \frac{f(x+h)-f(x)}{h}=f^{\prime}(x).
$$

Going from the discrete to the continuous world is one of the great conceptual steps in all of science, and it's powered entirely by the idea of a limit. In engineering, we simply need limits, as they turn that intuition into a mathematical statement. Some things commonly said in engineering are:

<div class="lp-gallery">
  <figure class="lp-figure">
    <span class="lp-crop">
      <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/0/00/Fixed_Points.gif/500px-Fixed_Points.gif" alt="Animation of trajectories spiralling into a stable fixed point" loading="lazy">
    </span>
    <figcaption>“As time goes to infinity, the system stabilizes.”
      <span class="lp-credit">Cropped from <a href="https://commons.wikimedia.org/wiki/File:Fixed_Points.gif">Jacopo Bertolotti</a>, <a href="https://creativecommons.org/publicdomain/zero/1.0/">CC0</a>, via Wikimedia Commons</span>
    </figcaption>
  </figure>
  <figure class="lp-figure">
    <img src="https://tikz.net/files/small_angle_approximation-001.png" alt="Plot of sin x and tan x compared with x near zero" loading="lazy" style="max-width: 400px; width: 100%;">
    <figcaption>“\(\sin x\) and \(\tan x\) can be accurately approximated by \(x\) around \(x = 0\).”
      <span class="lp-credit"><a href="https://tikz.net/small_angle_approximation/">TikZ.net</a>, <a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a></span>
    </figcaption>
  </figure>
</div>

Each of these statements is really about a limit: the tool that lets us reason about behaviour that is almost at a value, or infinitesimally close to it. The idea is at the heart of every approximation we make.

## Limits are the language of approximation

Something engineers love is building an approximation of a complex model. Usually this is done by linearizing a system or neglecting small terms. Again, a limit is at the base of this idea. The most famous example is the so-called small-angle approximation, which states that $$\sin (\theta) \approx \theta$$ as $$\theta \rightarrow 0$$.

If you know your limits, then this is just the same as saying that

$$
\lim _{\theta \rightarrow 0} \frac{\sin (\theta)}{\theta}=1.
$$

This approximation only holds around $$\theta=0$$ and can only work when your angle $$\theta$$ is small. I must say **THAT FOR THE LOVE OF GOD**, you should not use this approximation for $$\theta=50$$ radians, because this value is far away from zero and the approximation will be **BAD**. Unless you enjoy exploding bridges and deeply disappointed physics teachers. However, if you want to fool around with non-engineers, I always invite you to casually state that $$e=\pi = \sqrt{g}$$.

This is all to say that techniques to compute limits, like Taylor series, L'Hôpital's rule and other tools, are not arbitrary tricks. They provide the foundation for approximating behaviour near a point, giving us the power to turn difficult problems into manageable ones.

## How to find limits in the wild?

Ok, this is very nice and all, but limits sound like something theoretical. Why should an engineer care about them? Imagine you're studying something like an electric car motor.

With limits, you can explore how the motor behaves in extreme situations. For example, what happens if a certain setting becomes very large or very small? You can also use limits to see how the motor reacts over time: how quickly it reaches its top speed, or how it settles down to a desired speed. And if you slightly change one of the motor's parameters, limits help you predict how that small change affects the overall behaviour.

<figure class="lp-figure" style="max-width: 400px;">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/a9/Rotterdam_Ahoy_Europort_2011_%2814%29.JPG/330px-Rotterdam_Ahoy_Europort_2011_%2814%29.JPG" alt="Cutaway of an electric motor showing the rotor and stator" loading="lazy" style="width: 100%;">
  <figcaption>When studying an electric motor, you can still apply the principles of limits to make your life as an engineer easier.
    <span class="lp-credit"><a href="https://commons.wikimedia.org/wiki/File:Rotterdam_Ahoy_Europort_2011_(14).JPG">S.J. de Waard</a>, <a href="https://creativecommons.org/licenses/by-sa/3.0/">CC BY-SA 3.0</a>, via Wikimedia Commons</span>
  </figcaption>
</figure>

However, it doesn't stop here. To make your life as an engineer easier, you can approximate the complicated motor model around a preferred operating point, like a preferred motor speed, so that you have a simplified model which mimics the original model. Then limits help you to determine which terms matter and which can be ignored. Essentially, you can apply this idea to anything: a self-driving car, a chemical reactor, an autonomous robot, a rocket ship ... This mindset is everywhere in engineering.

<div class="notice--primary" markdown="1">

Limits are not about calculating. They're about understanding behaviour: how things change, approach, and stabilize. If calculus is the language of change, then limits are its grammar. They hide in the shadows, but you actually use them daily, every time you build, design, or explain how something changes.

</div>
