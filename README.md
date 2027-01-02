### Hey 👋

I'm Urav. I build things with code.

---

#### 📌 Featured Commit

Every day a bot grabs a commit (one of mine, someone I follow, or a stranger's), an AI names and roasts it, and it ends up as a strange attractor.

<!-- ENTROPY:START -->
<div align="center">

<img src="image.png?v=1798883758" alt="Entropy" width="365">

### The Suffix Salvation

Chaos ███░░░░░░░ 35 · Mood $\color{#2e4057}{\blacksquare}$ #2e4057

[affaan-m/ECC](https://github.com/affaan-m/ECC) by [@hichembenamara](https://github.com/hichembenamara) · [`0c45ed8`](https://github.com/affaan-m/ECC/commit/0c45ed811ae58b3a2bd261a70ef96908d40ddf47)

~~~
fix(hooks): stop the dev server from killing the user's tmux session (#4560)

Before it runs `npm run dev` in tmux, the hook kills any session named
after the project folder. Anyone who keeps their own session under that
name lost everything running
…
~~~

Killing a user's manual tmux session just because it shares a project name is a great way to earn an immediate block. Appending a clean suffix fixes the arrogance of assuming ownership over the global namespace. It is the kind of basic defensive programming that should have happened before shipping.

<sub>captured 2027-01-02</sub>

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