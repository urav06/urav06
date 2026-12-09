### Hey 👋

I'm Urav. I build things with code.

---

#### 📌 Featured Commit

Every day a bot grabs a commit (one of mine, someone I follow, or a stranger's), an AI names and roasts it, and it ends up as a strange attractor.

<!-- ENTROPY:START -->
<div align="center">

<img src="image.png?v=1796831893" alt="Entropy" width="365">

### The Automated Catalog Shuffle

Chaos ░░░░░░░░░░ 5 · Mood $\color{#2c3e50}{\blacksquare}$ #2c3e50

[github/spec-kit](https://github.com/github/spec-kit) by [@github-actions[bot]](https://github.com/github-actions[bot]) · [`8a8c831`](https://github.com/github/spec-kit/commit/8a8c831ff2440e807d1fb907b04d9434aec6f9e4)

~~~
Update Quality Gates (Enforcement Layer) extension to v0.7.1 (#5775)

Update gates extension submitted by @schwichtgit:
- extensions/catalog.community.json (version, download_url, etc.)

Closes #5772
…
~~~

Another routine catalog bump driven by a bot and rubber-stamped by the ecosystem. It is an honest dependency update disguised as progress, keeping the JSON gears turning.

<sub>captured 2026-12-09</sub>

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