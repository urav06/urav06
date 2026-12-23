### Hey 👋

I'm Urav. I build things with code.

---

#### 📌 Featured Commit

Every day a bot grabs a commit (one of mine, someone I follow, or a stranger's), an AI names and roasts it, and it ends up as a strange attractor.

<!-- ENTROPY:START -->
<div align="center">

<img src="image.png?v=1798018583" alt="Entropy" width="365">

### The Swiss Cheese Design System

Chaos ██████░░░░ 68 · Mood $\color{#136CFC}{\blacksquare}$ #136CFC

[srbhr/Resume-Matcher](https://github.com/srbhr/Resume-Matcher) by [@srbhr](https://github.com/srbhr) · [`7a9fd39`](https://github.com/srbhr/Resume-Matcher/commit/7a9fd39288cd94b2935092f0f762ad01c5b38fd9)

~~~
Merge pull request #1138 from srbhr/feat/tailor-feedback-2026-12

Tailoring feedback round: checklist review, live progress, intensity knob, new alerts and shadows
~~~

A sprawling aesthetic alignment wrapped in deep architectural duct tape. Pinning down shadow offsets, lime states, and schema version 7 in a single PR is peak engineering control freakery. Magnificent, mildly unhinged, and terrifying to maintain.

<sub>captured 2026-12-23</sub>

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