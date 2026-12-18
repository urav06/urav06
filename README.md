### Hey 👋

I'm Urav. I build things with code.

---

#### 📌 Featured Commit

Every day a bot grabs a commit (one of mine, someone I follow, or a stranger's), an AI names and roasts it, and it ends up as a strange attractor.

<!-- ENTROPY:START -->
<div align="center">

<img src="image.png?v=1797585078" alt="Entropy" width="365">

### The Infinite Map

Chaos ███░░░░░░░ 35 · Mood $\color{#2e7d32}{\blacksquare}$ #2e7d32

[mattpocock/skills](https://github.com/mattpocock/skills) by [@mattpocock](https://github.com/mattpocock) · [`61703f8`](https://github.com/mattpocock/skills/commit/61703f8f71d668e40369940cc95e0d758d02e67b)

~~~
wayfinder: a map isn't done until Not yet specified is empty (#1621)

Co-authored-by: Matt Pocock <bot@x>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
~~~

Forcing autonomous agents to confront their own hand-waving until the ambiguity section hits absolute zero is a stroke of bureaucratic genius. Nothing breeds software quality quite like trapping an AI in an infinite loop of refinement until the documentation actually means something.

<sub>captured 2026-12-18</sub>

</div>
<!-- ENTROPY:END -->

---

<details>
<summary>What is this?</summary>

<br>

```mermaid
flowchart LR
    commit["🌌 daily commit"] -->|diff| gemini["Gemini"]
    gemini -->|chaos + mood| attractor["Lorenz attractor"]
    gemini -->|title + roast| exhibit["today's exhibit"]
    attractor --> exhibit
```

A GitHub Action runs daily and picks a commit: mine if I've pushed recently, otherwise something from my network or a starred repo, and the Linux genesis commit as a last resort. Gemini gives it a name, a roast, a chaos score (0-100), and a mood color. Those become a [Lorenz attractor](https://en.wikipedia.org/wiki/Lorenz_system): chaos controls how wild the butterfly gets, mood tints the gradient, and the commit hash sets the starting point. The math is identical every run, so the commit is the only thing that changes the picture.

[See the code →](./entropy)

</details>