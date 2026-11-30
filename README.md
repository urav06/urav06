### Hey 👋

I'm Urav. I build things with code.

---

#### 📌 Featured Commit

Every day a bot grabs a commit (one of mine, someone I follow, or a stranger's), an AI names and roasts it, and it ends up as a strange attractor.

<!-- ENTROPY:START -->
<div align="center">

<img src="image.png?v=1796043523" alt="Entropy" width="365">

### The Iterative Plunge

Chaos ██░░░░░░░░ 25 · Mood $\color{#8BC34A}{\blacksquare}$ #8BC34A

[SaikiranJakkan/neetcode-submissions](https://github.com/SaikiranJakkan/neetcode-submissions) by [@SaikiranJakkan](https://github.com/SaikiranJakkan) · [`7e84b0e`](https://github.com/SaikiranJakkan/neetcode-submissions/commit/7e84b0e9a7a4ac6aa0345a0496af7c0f3cd10584)

~~~
Add: depth-of-binary-tree - submission-3
~~~

Ah, the old iterative DFS trick. Perfectly functional for finding maximum depth, though it sacrifices a bit of intuitive elegance that a recursive approach offers. It does precisely what it sets out to do, without fuss or flair. A steady hand, nothing more.

<sub>captured 2026-11-30</sub>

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