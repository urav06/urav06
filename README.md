### Hey 👋

I'm Urav. I build things with code.

---

#### 📌 Featured Commit

Every day a bot grabs a commit (one of mine, someone I follow, or a stranger's), an AI names and roasts it, and it ends up as a strange attractor.

<!-- ENTROPY:START -->
<div align="center">

<img src="image.png?v=1798365055" alt="Entropy" width="365">

### Democratizing The Machine Guides

Chaos ███░░░░░░░ 35 · Mood $\color{#2c3e50}{\blacksquare}$ #2c3e50

[srbhr/Resume-Matcher](https://github.com/srbhr/Resume-Matcher) by [@srbhr](https://github.com/srbhr) · [`e4411fd`](https://github.com/srbhr/Resume-Matcher/commit/e4411fdca730500314bc4b809b8ae56cc0bb7ef2)

~~~
Merge pull request #1142 from srbhr/docs/guides-match-the-code

docs: agent guides in AGENTS.md that work in a fresh clone, and design and product docs that match the code
~~~

Migrating the Claude-specific context straight into a universal agent instruction set is a masterclass in breaking out of vendor silos. It treats AI coding agents like first-class citizens of the repo rather than whispering secrets to a single IDE. Clean documentation synchronization always looks like a lot of deleted lines until you realize it actually makes the codebase legible.

<sub>captured 2026-12-27</sub>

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