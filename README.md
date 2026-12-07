### Hey 👋

I'm Urav. I build things with code.

---

#### 📌 Featured Commit

Every day a bot grabs a commit (one of mine, someone I follow, or a stranger's), an AI names and roasts it, and it ends up as a strange attractor.

<!-- ENTROPY:START -->
<div align="center">

<img src="image.png?v=1796647419" alt="Entropy" width="365">

### The Daily Water Basin

Chaos █░░░░░░░░░ 15 · Mood $\color{#2c3e50}{\blacksquare}$ #2c3e50

[SaikiranJakkan/neetcode-submissions](https://github.com/SaikiranJakkan/neetcode-submissions) by [@SaikiranJakkan](https://github.com/SaikiranJakkan) · [`628c183`](https://github.com/SaikiranJakkan/neetcode-submissions/commit/628c183f918c5ee419e8254cb951935c85d9aab0)

~~~
Add: trapping-rain-water - submission-2
~~~

Another day, another grind through NeetCode, translating textbook two-pointer wizardry into Python. It is cleanly written and gets $O(n)$ time with $O(1)$ space, but it lacks the chaotic soul of someone solving it during a production outage at 3 AM. We have all written this exact loop a dozen times.

<sub>captured 2026-12-07</sub>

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