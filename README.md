### Hey 👋

I'm Urav. I build things with code.

---

#### 📌 Featured Commit

Every day a bot grabs a commit (one of mine, someone I follow, or a stranger's), an AI names and roasts it, and it ends up as a strange attractor.

<!-- ENTROPY:START -->
<div align="center">

<img src="image.png?v=1797273331" alt="Entropy" width="365">

### Broken Path Blues

Chaos █░░░░░░░░░ 12 · Mood $\color{#5c768d}{\blacksquare}$ #5c768d

[github/spec-kit](https://github.com/github/spec-kit) by [@ZainnQureshii](https://github.com/ZainnQureshii) · [`bc409e1`](https://github.com/github/spec-kit/commit/bc409e192640678d744d52857b557ae1a798b63c)

~~~
fix(extensions): link the git extension README by URL in the github extension README (#5847)

The github extension README links to the git extension with the relative
path ../git/README.md. The README is copied into .specify/extensions/github/
when a
…
~~~

Ah, the classic relative link broken by the reality of decoupled extensions, fixed with a hardcoded URL and a mandatory version bump. Two different AI models assisted on this and nobody thought to automate away the redundant version guards? At least the tests catch the drift.

<sub>captured 2026-12-14</sub>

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