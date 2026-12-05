### Hey 👋

I'm Urav. I build things with code.

---

#### 📌 Featured Commit

Every day a bot grabs a commit (one of mine, someone I follow, or a stranger's), an AI names and roasts it, and it ends up as a strange attractor.

<!-- ENTROPY:START -->
<div align="center">

<img src="image.png?v=1796470265" alt="Entropy" width="365">

### Sticky Notes For Ghosts

Chaos █░░░░░░░░░ 15 · Mood $\color{#2c3e50}{\blacksquare}$ #2c3e50

[mattpocock/skills](https://github.com/mattpocock/skills) by [@mattpocock](https://github.com/mattpocock) · [`4536c43`](https://github.com/mattpocock/skills/commit/4536c43243015826ff5a107fa6379f3f2419ae6c)

~~~
handoff: date the document and warn that its claims may be stale (#1554)

Co-authored-by: Matt Pocock <bot@x>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
~~~

Teaching LLMs temporal awareness is like teaching a goldfish about architecture, but adding a timestamp to agent handoffs is a surprisingly pragmatic band-aid. Eventually we will realize we are just writing sticky notes for ghosts, but until then, timestamps feel professional.

<sub>captured 2026-12-05</sub>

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