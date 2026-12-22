# 👋 Hi, I'm Apecool

Independent developer working on two tracks: **mathematical formalization** (locating concepts on four axes — axioms / analysis / algebra / logic — and letting the Lean 4 + Mathlib kernel check the proofs) and **AI-code verifiability** (an honest, reproducible study of what behavioral contracts can and cannot catch in AI-generated code) — plus a **playground** for casual model try-outs.

> "It compiles" does not mean "the proof is right" — the kernel is the final judge.

<details>
<summary>中文版 / Chinese</summary>

独立开发者，目前有两条主线：**数学形式化**（把数学概念在四条主线——公理化 / 分析 / 代数 / 逻辑——上定位，再用 Lean 4 + Mathlib 把证明交给内核检查）与 **AI 代码可验证性**（一项诚实、可复现的研究：行为契约在 AI 生成代码上能抓到什么、抓不到什么），另有一个 **playground 体验场**（模型与工具的轻松试用，成品说话）。

> 「能编译」不等于「证明对了」——内核是最终裁判。

</details>

## 🔧 Currently working on

| Project | Status | What it is |
|---|---|---|
| [math-journey](https://github.com/Apecool/math-journey) | 🚧 Started 2026-11 · track 1 | Mathematical vision × Lean formalization. Every new concept must answer "where does it sit on this map?". |
| [verifiability-lab](https://github.com/Apecool/verifiability-lab) | 📊 Published 2026-11 · track 2 · [live site](https://apecool.github.io/verifiability-lab/) | Reproducible experiment on AI-code verifiability: 168 behavioral contract cases, 2 genuine bugs, 7 checker errors — negatives included. |
| [knowledge-base-assistant](https://github.com/Apecool/knowledge-base-assistant) | 🔄 Ongoing | RAG knowledge app (FastAPI + Vue 3): multi-format document upload, semantic search, multi-turn chat, SSE streaming. |

## 🎮 Playground — casual model try-outs

One-shot, finished works front and center; quick verdicts.

| Entry | Status | What it is |
|---|---|---|
| [cogvideox3-benchmark](https://github.com/Apecool/cogvideox3-benchmark) · [live](https://apecool.github.io/cogvideox3-benchmark/) | ✅ Published 2026-12 · first entry | CogVideoX-3 paid video generation try-out: 18-task matrix, all 18 clips published (17 paid + free baseline) with one-line notes; prompts and full evidence chain in-repo. Paid mean 6.58/10 — a painter, not a director. |

<details>
<summary>中文版 / Chinese</summary>

体验场（模型与工具的轻松试用）：一次投入，成品说话，点评直给。

- **cogvideox3-benchmark**（[在线](https://apecool.github.io/cogvideox3-benchmark/) · [仓库](https://github.com/Apecool/cogvideox3-benchmark)）—— CogVideoX-3 视频生成试用：18 项任务矩阵，18 条成品全部公开（付费 17 + 免费基线 1），逐条点评；prompt 与完整证据链（full/）随仓库发布。付费均值 6.58/10——是画家，不是导演。

</details>

## 📐 Method & principles

- **Verification over claims**: the kernel is the final judge in formalization; the golden reference checks the checker in the verifiability study
- Math history → Lean statement → proof; slow is fine, "compiles but drifts" is not
- Long-term goals: merged PRs to mathlib; understanding how AI changes the way mathematics is produced

## 🗂 Older projects (2023–2024, unmaintained)

Early full-stack practice projects, archived for reference only:

- **Backend / auth**: `basicblog` (Express + Prisma + React), `basicphoto` (image annotation), `memberonly` (Passport + bcrypt), `fileuploader`, `messageboard`
- **Frontend**: `cvpage` (React + Vite)
- **AI app**: `deepseek-chat-app` (Flask + DeepSeek API)

## 📫 Contact

Open a **Pull Request** or [Discussions](https://github.com/Apecool/Apecool/discussions) to talk math, Lean, formalization, or verifiability.
