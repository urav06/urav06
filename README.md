### Hey 👋

I'm Urav. I build things with code.

---

#### 📌 Featured Commit

Every day a bot grabs a commit (one of mine, someone I follow, or a stranger's), an AI names and roasts it, and it ends up as a strange attractor.

<!-- ENTROPY:START -->
<div align="center">

<img src="image.png?v=1796924714" alt="Entropy" width="365">

### The Great Boundary Retreat

Chaos █░░░░░░░░░ 15 · Mood $\color{#2c3e50}{\blacksquare}$ #2c3e50

[mattpocock/skills](https://github.com/mattpocock/skills) by [@mattpocock](https://github.com/mattpocock) · [`de544d8`](https://github.com/mattpocock/skills/commit/de544d8daf3a6da0c6e55fee8b0c136bef0b1b8e)

~~~
Revert #1577; out-of-scope entry for when docs land relative to code (#1578)

* Revert "domain-modeling: commit an ADR with the code it explains"

When docs land relative to code is the user's flow to manage, as for glossaries, and some teams want an
…
~~~

A classic case of an author realizing that prescribing workflow dogma is a fast track to annoying half the user base. Recognizing that teams have entirely different branching strategies and politely showing the edge cases the door is a rare display of restraint.

<sub>captured 2026-12-10</sub>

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