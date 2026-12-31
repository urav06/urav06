### Hey 👋

I'm Urav. I build things with code.

---

#### 📌 Featured Commit

Every day a bot grabs a commit (one of mine, someone I follow, or a stranger's), an AI names and roasts it, and it ends up as a strange attractor.

<!-- ENTROPY:START -->
<div align="center">

<img src="image.png?v=1798712052" alt="Entropy" width="365">

### The Fourth Incarnation

Chaos █░░░░░░░░░ 15 · Mood $\color{#4A5568}{\blacksquare}$ #4A5568

[SaikiranJakkan/neetcode-submissions](https://github.com/SaikiranJakkan/neetcode-submissions) by [@SaikiranJakkan](https://github.com/SaikiranJakkan) · [`6e1efd8`](https://github.com/SaikiranJakkan/neetcode-submissions/commit/6e1efd80d0385a7b4d9eac19caef7a3c4afee13a)

~~~
Add: is-anagram - submission-4
~~~

Another day, another dictionary-based anagram checker reinventing standard library primitives. It is clean, readable, and completely pedestrian. We have all written this exact loop a dozen times before our first cup of coffee.

<sub>captured 2026-12-31</sub>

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