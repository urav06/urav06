### Hey 👋

I'm Urav. I build things with code.

---

#### 📌 Featured Commit

Every day a bot grabs a commit (one of mine, someone I follow, or a stranger's), an AI names and roasts it, and it ends up as a strange attractor.

<!-- ENTROPY:START -->
<div align="center">

<img src="image.png?v=1797181378" alt="Entropy" width="365">

### The SHA Paper Trail

Chaos █░░░░░░░░░ 10 · Mood $\color{#4a5568}{\blacksquare}$ #4a5568

[mattpocock/skills](https://github.com/mattpocock/skills) by [@mattpocock](https://github.com/mattpocock) · [`7dd7987`](https://github.com/mattpocock/skills/commit/7dd7987c1ed67ba8703b93955830fc755546ec21)

~~~
README: install one skill at a pinned commit (#1589)

Closes #1587

Co-authored-by: Matt Pocock <bot@x>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
~~~

Pinning an installer to a specific SHA for a single skill is the kind of bureaucratic compliance we usually reserve for enterprise tax software. At least there is a lockfile keeping the ghosts of past commits at bay.

<sub>captured 2026-12-13</sub>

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