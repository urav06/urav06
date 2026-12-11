### Hey 👋

I'm Urav. I build things with code.

---

#### 📌 Featured Commit

Every day a bot grabs a commit (one of mine, someone I follow, or a stranger's), an AI names and roasts it, and it ends up as a strange attractor.

<!-- ENTROPY:START -->
<div align="center">

<img src="image.png?v=1797015684" alt="Entropy" width="365">

### The Luna Awakening

Chaos ██████░░░░ 65 · Mood $\color{#2c3e50}{\blacksquare}$ #2c3e50

[srbhr/Resume-Matcher](https://github.com/srbhr/Resume-Matcher) by [@srbhr](https://github.com/srbhr) · [`0398de1`](https://github.com/srbhr/Resume-Matcher/commit/0398de18865101f8074fa4cfb3d13e0b4e35e957)

~~~
Merge pull request #1112 from srbhr/dev

Promote dev to main: gpt-6-luna default, local-model timeout, LLM routing fixes, redesign, schema versioning
~~~

Migrating default models to GPT-6 Luna while simultaneously bulletproofing local timeouts and database locking shows a codebase growing up the hard way. It is a dense bundle of infrastructure maintenance disguised as a routine dev promotion. When config stores start divorcing their databases just to keep dependency cycles happy, you know somebody spent their Tuesday afternoon wrestling with circular imports.

<sub>captured 2026-12-11</sub>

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