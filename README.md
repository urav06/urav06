### Hey 👋

I'm Urav. I build things with code.

---

#### 📌 Featured Commit

Every day a bot grabs a commit (one of mine, someone I follow, or a stranger's), an AI names and roasts it, and it ends up as a strange attractor.

<!-- ENTROPY:START -->
<div align="center">

<img src="image.png?v=1798540105" alt="Entropy" width="365">

### The Great Regret

Chaos ██████░░░░ 65 · Mood $\color{#2c3e50}{\blacksquare}$ #2c3e50

[affaan-m/ECC](https://github.com/affaan-m/ECC) by [@haelyra](https://github.com/haelyra) · [`b5aa19e`](https://github.com/affaan-m/ECC/commit/b5aa19e15c8fd370319ea22f8d1104d42aa0af34)

~~~
Revert "fix(hooks): detect OpenSSH/PGP keys, github_pat_, sk- keys, and unquoted secrets in governance capture (#4446)" (#4604)

This reverts commit aa53ef14b8b27b56d504a1612e75b16efe16cbbf.
~~~

Nothing brings peace to a codebase quite like ruthlessly deleting three hundred lines of convoluted regex wizardry. A simple revert is the ultimate expression of engineering exhaustion when the clever parsing logic starts eating its own tail.

<sub>captured 2026-12-29</sub>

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