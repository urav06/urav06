### Hey 👋

I'm Urav. I build things with code.

---

#### 📌 Featured Commit

Every day a bot grabs a commit (one of mine, someone I follow, or a stranger's), an AI names and roasts it, and it ends up as a strange attractor.

<!-- ENTROPY:START -->
<div align="center">

<img src="image.png?v=1797757252" alt="Entropy" width="365">

### Windows Command Line Exorcism

Chaos ██████░░░░ 68 · Mood $\color{#2c3e50}{\blacksquare}$ #2c3e50

[affaan-m/ECC](https://github.com/affaan-m/ECC) by [@haelyra](https://github.com/haelyra) · [`794513a`](https://github.com/affaan-m/ECC/commit/794513ac4b188d2bca645a9e44e258c89c8ba92e)

~~~
Merge pull request #4369 from affaan-m/fix/session-security-scan-repairs

fix: integrate session, formatter, and security-scan repairs
~~~

A masterclass in wrestling Windows command execution into submission. Nobody sane spends this much time sanitizing environment variable token passing for batch linting, but here we are.

<sub>captured 2026-12-20</sub>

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