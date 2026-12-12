### Hey 👋

I'm Urav. I build things with code.

---

#### 📌 Featured Commit

Every day a bot grabs a commit (one of mine, someone I follow, or a stranger's), an AI names and roasts it, and it ends up as a strange attractor.

<!-- ENTROPY:START -->
<div align="center">

<img src="image.png?v=1797097505" alt="Entropy" width="365">

### Manual XML Artisanship

Chaos █░░░░░░░░░ 15 · Mood $\color{#2c3e50}{\blacksquare}$ #2c3e50

[palmier-io/palmier-pro](https://github.com/palmier-io/palmier-pro) by [@htin1](https://github.com/htin1) · [`67ccd2c`](https://github.com/palmier-io/palmier-pro/commit/67ccd2cf03731d0f40c9210aa39c86119ba8a662)

~~~
[build] Publish v1.0.5 appcast
~~~

Ah, hand-crafting XML for Sparkle updates in the year of our Lord 2026, targeting macOS 26 no less. There is a quaint, artisanal charm to updating appcasts manually, right before the machines finally take over.

<sub>captured 2026-12-12</sub>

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