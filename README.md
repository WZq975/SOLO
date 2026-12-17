<div align="center">

# One Rollout Is All You Get:<br>Fully Test-Time Adaptation for GUI Agents

[![ICLR 2027](https://img.shields.io/badge/ICLR-2027-brightgreen.svg)](https://iclr.cc/Conferences/2027)
[![arXiv](https://img.shields.io/badge/arXiv-2609.34321-b31b1b.svg?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2609.34321)
[![PDF](https://img.shields.io/badge/Paper-PDF-blue.svg)](https://arxiv.org/pdf/2609.34321)
[![Code](https://img.shields.io/badge/Code-coming%20soon-lightgrey.svg)](#code)

</div>

<p align="center">
  <img src="assets/teaser.webp" width="95%" alt="Fully test-time adaptation for GUI agents, and SOLO">
</p>

**TL;DR.** A deployed GUI agent gets one attempt per task and never sees ground truth. **SOLO** lets it keep improving its own weights anyway: auxiliary models read each episode to decide *what* to learn from, and a small LoRA adapter is updated by top-K self-distillation on the agent's own predictions.

## News

- **2026-12**: Accepted to **ICLR 2027**.
- **2026-09**: Paper released on [arXiv](https://arxiv.org/abs/2609.34321).

## The Setting

GUI actions can be irreversible: an email sent is sent, a purchase placed is placed. A deployed agent therefore gets **one attempt per task occurrence, in arrival order, and every attempt counts**. Following Tent, we define *fully test-time adaptation for GUI agents* by what deployment withholds:

| Withheld | Permitted |
| :-- | :-- |
| **Ground truth**: no labels, rewards, demonstrations or human feedback | Any signal that automated models compute from the agent's own episodes |
| **Extra rollouts**: no retries, samples, branching, resets or practice runs | Any state that persists across the stream, external memory or weights |
| **Other learning phases**: an off-the-shelf checkpoint, no training other than deployment | |

## Method: SOLO

- **Judge.** Reads the instruction, screens and actions of each episode and decides whether the task was completed, selecting the episodes to learn from.
- **Hindsight relabeling.** For a judged failure, a proposer names a subtask that a prefix of the episode completed; an independent verifier checks the claim against the screen before the prefix is admitted.
- **Anchored sliding window.** Admitted episodes enter a window of the most recent admissions; an update fires only while the window holds at least one judged success.
- **Top-K self-distillation.** Each admission triggers one gradient step whose targets are the policy's own top-K predictions, so executed tokens are never imitated outright.
- **Small adapter.** A zero-initialized LoRA (about 0.2% of the backbone) is the only state carried across tasks besides the window.

None of the auxiliary models generates an action or a token target: they only decide which of the agent's own episodes to learn from, and under which instruction.

## Main Results

Recurring task streams built from **WebArena**, **VisualWebArena** and **MobileWorld**, each visited over three rounds. Success rate (%) under each benchmark's own evaluator; mean ± std over three runs. AWM-online and DMS are in-setting memory baselines run on the identical streams.

<table>
  <thead>
    <tr>
      <th rowspan="2">Method</th>
      <th colspan="2">WebArena</th>
      <th colspan="2">VisualWebArena</th>
      <th colspan="2">MobileWorld</th>
    </tr>
    <tr>
      <th>UI-TARS-7B</th><th>Qwen3-VL-8B</th>
      <th>UI-TARS-7B</th><th>Qwen3-VL-8B</th>
      <th>UI-TARS-7B</th><th>Qwen3-VL-8B</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Frozen agent</td><td>20.8 ± 0.6</td><td>20.1 ± 0.8</td><td>16.7 ± 1.4</td><td>14.8 ± 0.6</td><td>6.1 ± 1.0</td><td>9.7 ± 1.0</td></tr>
    <tr><td>AWM-online</td><td>22.7 ± 1.2</td><td>18.7 ± 1.6</td><td>16.3 ± 1.3</td><td>14.7 ± 1.2</td><td><b>9.7 ± 1.0</b></td><td>10.8 ± 1.7</td></tr>
    <tr><td>DMS</td><td>22.4 ± 0.6</td><td>19.2 ± 0.5</td><td>17.0 ± 0.9</td><td>15.7 ± 0.9</td><td>7.5 ± 0.8</td><td>9.7 ± 0.5</td></tr>
    <tr><td><b>SOLO (ours)</b></td><td><b>25.8 ± 1.6</b></td><td><b>24.9 ± 0.9</b></td><td><b>20.0 ± 0.8</b></td><td><b>20.9 ± 1.9</b></td><td>9.2 ± 0.8</td><td><b>13.3 ± 2.2</b></td></tr>
  </tbody>
</table>

SOLO improves on the frozen agent by three to six points on every stream with both agents, and exceeds both memory methods on the web streams.

## Code

- [x] Paper
- [ ] Code release

## Citation

```bibtex
@inproceedings{wang2027solo,
  title     = {One Rollout Is All You Get: Fully Test-Time Adaptation for {GUI} Agents},
  author    = {Wang, Ziqiang and Gu, Li and Chi, Zhixiang and Jiang, Linlian and Jiang, Zihuan and Guo, Linqiang and Reid, Siobhan and Liu, Zhi and Wang, Yang},
  booktitle = {The Fifteenth International Conference on Learning Representations},
  year      = {2027}
}
```

## Contact

Ziqiang Wang (ziqiang.wang@mail.concordia.ca)
