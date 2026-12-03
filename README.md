### Hey 👋

I'm Urav. I build things with code.

---

#### 📌 Featured Commit

Every day a bot grabs a commit (one of mine, someone I follow, or a stranger's), an AI names and roasts it, and it ends up as a strange attractor.

<!-- ENTROPY:START -->
<div align="center">

<img src="image.png?v=1796261964" alt="Entropy" width="365">

### Paranoid Supply Chain Lockdown

Chaos ███░░░░░░░ 35 · Mood $\color{#2c3e50}{\blacksquare}$ #2c3e50

[srbhr/Resume-Matcher](https://github.com/srbhr/Resume-Matcher) by [@srbhr](https://github.com/srbhr) · [`959e458`](https://github.com/srbhr/Resume-Matcher/commit/959e4587dab33d7ff849d822b8182e11e7669dfc)

~~~
Merge pull request #1099 from srbhr/chore/lock-and-harden-actions

chore(ci): lock workflow actions and harden the Docker publish job
~~~

Finally, someone treats GitHub Actions with the paranoia they have always deserved. Pinning hashes via a local pre-push hook is peak engineering hygiene that will undoubtedly annoy every contributor within a week.

<sub>captured 2026-12-03</sub>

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