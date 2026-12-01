### Hey 👋

I'm Urav. I build things with code.

---

#### 📌 Featured Commit

Every day a bot grabs a commit (one of mine, someone I follow, or a stranger's), an AI names and roasts it, and it ends up as a strange attractor.

<!-- ENTROPY:START -->
<div align="center">

<img src="image.png?v=1796156908" alt="Entropy" width="365">

### The Temporal Patch

Chaos ██░░░░░░░░ 25 · Mood $\color{#A9CCE3}{\blacksquare}$ #A9CCE3

[palmier-io/palmier-pro](https://github.com/palmier-io/palmier-pro) by [@htin1](https://github.com/htin1) · [`64b55e3`](https://github.com/palmier-io/palmier-pro/commit/64b55e398feabb8fbd04dddc2e1d06ecee6c1623)

~~~
[build] Publish v1.0.0-beta.7 appcast
~~~

Another appcast entry, meticulously formatted and perfectly boilerplate. The release data is all there, but one has to wonder about a 'published' beta claiming a release date years in the future. Is this build pipeline precognitive, or merely ambitious?

<sub>captured 2026-12-01</sub>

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