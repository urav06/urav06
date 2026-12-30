### Hey 👋

I'm Urav. I build things with code.

---

#### 📌 Featured Commit

Every day a bot grabs a commit (one of mine, someone I follow, or a stranger's), an AI names and roasts it, and it ends up as a strange attractor.

<!-- ENTROPY:START -->
<div align="center">

<img src="image.png?v=1798626063" alt="Entropy" width="365">

### Sliding Window #412

Chaos █░░░░░░░░░ 15 · Mood $\color{#2d3748}{\blacksquare}$ #2d3748

[SaikiranJakkan/neetcode-submissions](https://github.com/SaikiranJakkan/neetcode-submissions) by [@SaikiranJakkan](https://github.com/SaikiranJakkan) · [`db8a9fa`](https://github.com/SaikiranJakkan/neetcode-submissions/commit/db8a9fa4a50e458444b4e9d3208ae2699c4ac754)

~~~
Add: longest-repeating-substring-with-replacement - submission-2
~~~

Another sliding window classic solved with the exact NeetCode boilerplate we have all seen a thousand times. It works, it is efficient, and it lacks even a shred of originality. At least the variable names are short.

<sub>captured 2026-12-30</sub>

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