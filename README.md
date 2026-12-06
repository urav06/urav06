### Hey 👋

I'm Urav. I build things with code.

---

#### 📌 Featured Commit

Every day a bot grabs a commit (one of mine, someone I follow, or a stranger's), an AI names and roasts it, and it ends up as a strange attractor.

<!-- ENTROPY:START -->
<div align="center">

<img src="image.png?v=1796556361" alt="Entropy" width="365">

### The XML Awakening

Chaos █░░░░░░░░░ 15 · Mood $\color{#2e8b57}{\blacksquare}$ #2e8b57

[palmier-io/palmier-pro](https://github.com/palmier-io/palmier-pro) by [@htin1](https://github.com/htin1) · [`2b62304`](https://github.com/palmier-io/palmier-pro/commit/2b62304f44d83e2b5dd3d5f1fe23fa4fa5b399ef)

~~~
[build] Publish v1.0.0 appcast
~~~

Ah, the sweet smell of a 1.0.0 release. It is touching that someone thinks macOS 26 will actually exist, or that updating an XML feed by hand is still acceptable in this economy.

<sub>captured 2026-12-06</sub>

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