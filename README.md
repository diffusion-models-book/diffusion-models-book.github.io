<!--
  PLACEHOLDERS TO REPLACE BEFORE PUBLISHING
  YOUR-ORG        -> your GitHub organization or username (e.g. diffusion-models-book)
  YOUR-REPO       -> this repository's name (e.g. code)
  BOOK-EMAIL      -> the book's feedback address (e.g. diffusionmodelsbook@gmail.com)
  SPRINGER-LINK   -> the book's page on Springer
  WEBSITE-LINK    -> the book website, once it is live
  MANIFOLD-LINK / SIGMA-LINK -> links to Manifold and Sigma
-->

<div align="center">

# 🌫️ ➜ 🖼️ &nbsp; Diffusion Generative Models

### *Theory, Dynamics, and Scale*

**Bahman Moraffah** &nbsp;·&nbsp; Springer Nature

<br>

[![Publisher](https://img.shields.io/badge/Publisher-Springer%20Nature-1F4E79?style=for-the-badge)](SPRINGER-LINK)
[![Website](https://img.shields.io/badge/Website-coming%20soon-2C7A6B?style=for-the-badge)](WEBSITE-LINK)
[![Slides](https://img.shields.io/badge/Slides-for%20instructors-6B5B95?style=for-the-badge)](#-for-instructors)
[![Code](https://img.shields.io/badge/Code-per%20chapter-3F7355?style=for-the-badge&logo=python&logoColor=white)](#-code)
[![Errata](https://img.shields.io/badge/Errata-report%20an%20error-B5523B?style=for-the-badge)](#-errata-and-feedback)

<br>

*From Brownian motion and the Fokker–Planck equation to DDPM, score SDEs, latent diffusion, Schrödinger bridges, flow matching, and large-scale practice: one coherent path from first principles to implementation.*

</div>

---

> [!NOTE]
> **This repository is the companion to the book, not the book itself.**
> It holds lecture slides, code, notebooks, and errata. The book is available from [Springer Nature](SPRINGER-LINK).

> [!IMPORTANT]
> 🚧 **Under construction.** Slides and notebooks are being added chapter by chapter. ⭐ **Star** or 👁️ **Watch** this repository to be notified as new material lands.

---

## 📚 Contents

- [About the book](#-about-the-book)
- [Roadmap](#-roadmap)
- [Chapters](#-chapters)
- [For instructors](#-for-instructors)
- [Code](#-code)
- [Errata and feedback](#-errata-and-feedback)
- [Also by the author: Manifold and Sigma](#-also-by-the-author)
- [How to cite](#-how-to-cite)

---

## 📖 About the book

Diffusion generative models now form the foundation of modern probabilistic synthesis. They connect **stochastic processes**, **statistical inference**, and **neural networks** within a single framework that describes uncertainty through transformation.

The book follows three directions:

| | Direction | What it covers |
|:-:|---|---|
| 🧮 | **Mathematical groundwork** | Brownian motion, Itô SDEs, Fokker–Planck, score identities, the probability-flow ODE, thermodynamic and geometric views |
| ⚙️ | **Algorithms and computation** | Training objectives, solvers and schedulers, Hutchinson estimators, CNFs, guidance, distillation, consistency, flow matching, stochastic control |
| 🚀 | **Modeling at scale** | Architectures, conditioning, multimodal and compositional diffusion, evaluation, benchmarking, responsible release |

**Six parts · 17 chapters · 6 appendices**

---

## 🗺️ Roadmap

The book supports a full linear read, a **practice-oriented shortcut**, and an **advanced-theory route**.

```mermaid
flowchart LR
    subgraph P1["Part I · Foundations of Generative Modeling"]
        C1["Ch 1 · Generative Models as Inference"] --> C2["Ch 2 · Probabilistic Generative Modeling"]
    end
    subgraph P2["Part II · Mathematical Foundations"]
        C3["Ch 3 · Probability, Stochastic Processes & Diffusion"] --> C4["Ch 4 · Change of Measure & Reverse-Time Dynamics"] --> C5["Ch 5 · Score Functions, Tweedie & Information"]
    end
    subgraph P3["Part III · Learning Objectives"]
        C6["Ch 6 · Score Matching without Likelihoods"] --> C7["Ch 7 · Variational & Score-Theoretic Foundations"]
    end
    subgraph P4["Part IV · Theory and Dynamics"]
        C8["Ch 8 · Discrete-Time Diffusion"] --> C9["Ch 9 · Continuous-Time & Score-SDEs"] --> C10["Ch 10 · Latent Diffusion"] --> C11["Ch 11 · Beyond Gaussian Noise"]
    end
    subgraph P5["Part V · Geometry, Control & Structure"]
        C12["Ch 12 · Diffusion on Manifolds"] --> C13["Ch 13 · Schrödinger Bridges & OT"] --> C14["Ch 14 · Consistency & Flow Matching"]
    end
    subgraph P6["Part VI · From Practice to Scale"]
        C15["Ch 15 · Architectures"] --> C16["Ch 16 · Training, Sampling & Acceleration"] --> C17["Ch 17 · Applications & Open Problems"]
    end

    C2 --> C3
    C5 --> C6
    C7 --> C8
    C11 --> C12
    C14 --> C15
    C7 -. practice-oriented .-> C15
    C4 -. advanced theory .-> C12

    style P1 fill:#1F4E79,stroke:#1F4E79,color:#ffffff
    style P2 fill:#3D6C8F,stroke:#3D6C8F,color:#ffffff
    style P3 fill:#2C7A6B,stroke:#2C7A6B,color:#ffffff
    style P4 fill:#3F7355,stroke:#3F7355,color:#ffffff
    style P5 fill:#6B5B95,stroke:#6B5B95,color:#ffffff
    style P6 fill:#8B6A45,stroke:#8B6A45,color:#ffffff
```

<sub>Solid arrows: standard reading path. Dotted arrows: shortcut to practice after Ch 7, and the advanced-theory route from Ch 4 to Part V.</sub>

---

## 🧭 Chapters

Each chapter will get its own folder with **slides**, **code**, and **notebooks**. Status: ✅ available · 🛠️ in progress · ⏳ planned

<table>
<tr><th>Part</th><th>Chapter</th><th align="center">Slides</th><th align="center">Code</th></tr>

<tr><td rowspan="2"><img src="https://img.shields.io/badge/I-Foundations-1F4E79?style=flat-square"></td>
<td><b>1</b> · Generative Models as Inference</td><td align="center">⏳</td><td align="center">⏳</td></tr>
<tr><td><b>2</b> · Probabilistic Generative Modeling: Inference and Computation</td><td align="center">⏳</td><td align="center">⏳</td></tr>

<tr><td rowspan="3"><img src="https://img.shields.io/badge/II-Math%20Foundations-3D6C8F?style=flat-square"></td>
<td><b>3</b> · Probability, Stochastic Processes, and Diffusion</td><td align="center">⏳</td><td align="center">⏳</td></tr>
<tr><td><b>4</b> · Change of Measure and Reverse-Time Dynamics</td><td align="center">⏳</td><td align="center">⏳</td></tr>
<tr><td><b>5</b> · Score Functions, Tweedie Identities, and Information</td><td align="center">⏳</td><td align="center">⏳</td></tr>

<tr><td rowspan="2"><img src="https://img.shields.io/badge/III-Learning%20Objectives-2C7A6B?style=flat-square"></td>
<td><b>6</b> · Score Matching without Likelihoods</td><td align="center">⏳</td><td align="center">⏳</td></tr>
<tr><td><b>7</b> · Variational and Score-Theoretic Foundations</td><td align="center">⏳</td><td align="center">⏳</td></tr>

<tr><td rowspan="4"><img src="https://img.shields.io/badge/IV-Theory%20%26%20Dynamics-3F7355?style=flat-square"></td>
<td><b>8</b> · Discrete-Time Diffusion Models <sub>(DDPM, DDIM)</sub></td><td align="center">⏳</td><td align="center">⏳</td></tr>
<tr><td><b>9</b> · Continuous-Time Diffusion and Score-SDEs</td><td align="center">⏳</td><td align="center">⏳</td></tr>
<tr><td><b>10</b> · Latent Diffusion Models</td><td align="center">⏳</td><td align="center">⏳</td></tr>
<tr><td><b>11</b> · Beyond Gaussian Noise</td><td align="center">⏳</td><td align="center">⏳</td></tr>

<tr><td rowspan="3"><img src="https://img.shields.io/badge/V-Geometry%20%26%20Control-6B5B95?style=flat-square"></td>
<td><b>12</b> · Diffusion on Manifolds</td><td align="center">⏳</td><td align="center">⏳</td></tr>
<tr><td><b>13</b> · Schrödinger Bridges and Optimal Transport</td><td align="center">⏳</td><td align="center">⏳</td></tr>
<tr><td><b>14</b> · Consistency Models and Flow Matching</td><td align="center">⏳</td><td align="center">⏳</td></tr>

<tr><td rowspan="3"><img src="https://img.shields.io/badge/VI-Practice%20to%20Scale-8B6A45?style=flat-square"></td>
<td><b>15</b> · Architectures for Diffusion Models</td><td align="center">⏳</td><td align="center">⏳</td></tr>
<tr><td><b>16</b> · Training, Sampling, and Acceleration</td><td align="center">⏳</td><td align="center">⏳</td></tr>
<tr><td><b>17</b> · Applications and Open Problems</td><td align="center">⏳</td><td align="center">⏳</td></tr>
</table>

<details>
<summary><b>📎 Appendices</b></summary>
<br>

| | Appendix |
|:-:|---|
| **A** | Datasets and Benchmarks |
| **B** | Metrics for Training and Sampling |
| **C** | Summary of Techniques and Applications |
| **D** | Loss Functions |
| **E** | The Gumbel–Softmax Technique |
| **F** | Useful Theorems |

</details>

---

## 🎓 For instructors

Teaching a course on generative models or diffusion? This repository is built for you.

- 🖥️ **Lecture slides for every chapter**, as PDF plus editable source, free to adapt for your course
- 🗓️ **Sample syllabi** built on the book's reading paths, such as a full graduate semester, a short module on core diffusion (Parts III–IV), and a theory seminar (Parts II and V)
- 📝 **Exercise solutions** available to verified instructors on request: email **BOOK-EMAIL** from your institutional address

> [!TIP]
> Using the book in a course? Let us know at **BOOK-EMAIL** and we'll list your course here.

---

## 💻 Code

Runnable, from-scratch implementations that follow the book's notation, organized by chapter.

```bash
git clone https://github.com/YOUR-ORG/YOUR-REPO.git
cd YOUR-REPO
conda env create -f environment.yml
conda activate dgm-book
```

Planned highlights:

| Notebook | Chapter | What you'll build |
|---|:-:|---|
| 🌀 Brownian motion and the Fokker–Planck equation | 3 | Simulate SDEs and watch densities evolve |
| 🎯 Denoising score matching on 2D toys | 6 | Learn a score field and sample with Langevin dynamics |
| 🔁 DDPM and DDIM from scratch | 8 | Train a small DDPM; compare stochastic and deterministic samplers |
| 📈 Score-SDEs and the probability-flow ODE | 9 | Sample the same model with an SDE and an ODE |
| 🧊 Latent diffusion in miniature | 10 | An autoencoder plus diffusion in latent space |
| 🌐 Diffusion on the sphere | 12 | Score matching on a manifold |
| ⚡ Flow matching and consistency models | 14 | Few-step generation |

---

## ✍️ Errata and feedback

Found a typo, an error in a derivation, or a bug in the code? Thank you, it helps every future reader.

| How | Where |
|---|---|
| 📧 Email | **BOOK-EMAIL** |
| 🐞 GitHub | [Open an issue](https://github.com/YOUR-ORG/YOUR-REPO/issues/new) with the label `erratum` |

Please include the **chapter, section, page number**, and what you expected. Confirmed corrections will be listed in [`ERRATA.md`](ERRATA.md), with thanks to everyone who reports one.

---

## 🌟 Also by the author

<table>
<tr>
<td width="50%" valign="top">

### 🧭 Manifold
*One-line description of Manifold.*

[**Learn more →**](MANIFOLD-LINK)

</td>
<td width="50%" valign="top">

### Σ Sigma
*One-line description of Sigma.*

[**Learn more →**](SIGMA-LINK)

</td>
</tr>
</table>

---

## 📑 How to cite

```bibtex
@book{moraffah_diffusion_generative_models,
  author    = {Moraffah, Bahman},
  title     = {Diffusion Generative Models: Theory, Dynamics, and Scale},
  publisher = {Springer Nature},
  year      = {YEAR}
}
```

---

<div align="center">

**Made with care in Worcester, MA** &nbsp;·&nbsp; 📧 BOOK-EMAIL &nbsp;·&nbsp; 🌐 [Website](WEBSITE-LINK)

<sub>Slides and code © Bahman Moraffah. Book content © Springer Nature. This repository does not contain the book.</sub>

</div>
