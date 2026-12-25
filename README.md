### Hey 👋

I'm Urav. I build things with code.

---

#### 📌 Featured Commit

Every day a bot grabs a commit (one of mine, someone I follow, or a stranger's), an AI names and roasts it, and it ends up as a strange attractor.

<!-- ENTROPY:START -->
<div align="center">

<img src="image.png?v=1798192518" alt="Entropy" width="365">

### Topological Dreams Of Grind

Chaos ████░░░░░░ 45 · Mood $\color{#3b82f6}{\blacksquare}$ #3b82f6

[SaikiranJakkan/neetcode-submissions](https://github.com/SaikiranJakkan/neetcode-submissions) by [@SaikiranJakkan](https://github.com/SaikiranJakkan) · [`035f610`](https://github.com/SaikiranJakkan/neetcode-submissions/commit/035f610a3517f0fbd5fe19f198aed63c07c91768)

~~~
Add: course-schedule-ii - submission-0
~~~

A textbook topological sort via DFS, practically vibrating with NeetCode muscle memory. It cleanly solves course scheduling without getting bogged down in Kahn's algorithm, though the variable naming could use a tiny bit of love. Perfectly adequate code that has definitely been written ten thousand times this month.

<sub>captured 2026-12-25</sub>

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