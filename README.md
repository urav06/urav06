### Hey 👋

I'm Urav. I build things with code.

---

#### 📌 Featured Commit

Every day a bot grabs a commit (one of mine, someone I follow, or a stranger's), an AI names and roasts it, and it ends up as a strange attractor.

<!-- ENTROPY:START -->
<div align="center">

<img src="image.png?v=1797670482" alt="Entropy" width="365">

### Herding The Ghostly Reviewers

Chaos ███░░░░░░░ 35 · Mood $\color{#2a4365}{\blacksquare}$ #2a4365

[affaan-m/ECC](https://github.com/affaan-m/ECC) by [@haelyra](https://github.com/haelyra) · [`f3b439f`](https://github.com/affaan-m/ECC/commit/f3b439f4c137b8eaca6c733514e3b00314cdb05e)

~~~
fix(devin): refresh generated agent guidance (#4361)
~~~

A massive dump of prompt engineering tweaks for various specialized code reviewers. Watching developers try to herd AI agents through an infinite maze of git flags and edge cases is the new systems administration.

<sub>captured 2026-12-19</sub>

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