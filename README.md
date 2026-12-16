<div align="center">

<a href="https://sage-physicalai.github.io/sage-dexman.github.io/"><img src="docs/media/teaser_chain.gif" width="100%" alt="Sage-DexMan links video, 3D point flow, hand topology and action in one physically grounded chain."/></a>

<h1>Sage-DexMan</h1>

<h3>Grounding Dexterous World Action Models in Physical Representations</h3>

<p>
<a href="https://arxiv.org/abs/2612.24998"><img alt="Paper" src="https://img.shields.io/badge/arXiv-2612.24998-b31b1b?style=flat-square"/></a>
<a href="https://sage-physicalai.github.io/sage-dexman.github.io/"><img alt="Project page" src="https://img.shields.io/badge/Project-page-0b0d10?style=flat-square"/></a>
<a href="docs/media/sage_dexman_overview_720p.mp4"><img alt="Video" src="https://img.shields.io/badge/Video-720p-2b6cb0?style=flat-square"/></a>
<img alt="Code" src="https://img.shields.io/badge/Code-coming%20Jan%202027-lightgrey?style=flat-square"/>
</p>

<b>A world action model for dexterous hands that predicts video, 3D point flow, hand topology and actions together,<br/>
and ties them into one chain checked by projection, local motion and kinematics.</b>

</div>

> [!NOTE]
> The code is being prepared for release. We plan to open-source it at the **end of January 2027**. Watch or star this repository to be notified.

## Overview video

<p align="center">
<a href="docs/media/sage_dexman_overview_720p.mp4"><img src="docs/media/overview_poster.jpg" width="80%" alt="Overview video: click to play the 720p version."/></a>
<br/><sub>Overview video (720p, 46 s). Click the frame to open it; the <a href="https://sage-physicalai.github.io/sage-dexman.github.io/">project page</a> plays it inline.</sub>
</p>

## Why grounding

World action models (WAMs) learn robot policies from the physical priors of video generators by predicting future videos and actions together. The link between the two is left to be learned implicitly.

That works for parallel grippers, whose actions show up almost directly as visible motion. It fails for dexterous hands. Pixels reflect a hand's action only through **hand–object interaction** and **finger articulation**, and images show both only partly. A fine-tuned WAM then predicts plausible futures paired with wrong actions.

Our key insight: this correspondence can be **factorized physically** instead of inferred from underdetermined pixels.

<p align="center">
<img src="docs/media/why_grounding.png" width="100%" alt="Left: a naive WAM couples video and action only implicitly, so a plausible predicted future can come with a wrong executed action. Right: Sage-DexMan links video, 3D point flow, hand topology and action through photometric, geometric and kinematic consistency, so the predicted future matches the executed outcome."/>
<br/><sub><b>(a)</b> A naive WAM must read the action from a small, occluded image region; its predicted video looks right while the executed action drops the pipette. <b>(b)</b> Sage-DexMan routes the same link through 3D point flow and hand topology, and every step is checked by projection, local motion or kinematics.</sub>
</p>

## Method

Sage-DexMan builds on a pretrained 4B Cosmos video backbone and jointly generates four modalities: video, 3D point flow, hand topology and actions. It is obtained by post-training alone: the video tokenizer is not retrained and no separate dynamics model is learned.

<p align="center">
<img src="docs/media/method_v2.png" width="100%" alt="Sage-DexMan architecture: modality encoders, joint attention, and decoders with physical-chain consistency losses."/>
</p>

At inference all four modalities are generated and only the action chunk is executed. The three modules are:

### ① Interaction–articulation modality incorporation

Adds **3D point flow** for hand–object contact and **hand topology** from forward kinematics, defined even under occlusion.

<p align="center"><img src="docs/media/module1.png" width="72%" alt="Module 1: dense 3D tracks are grouped into hand-guided clusters by a Sonata PTv3 encoder; robot joint states give FK keypoints; both become geometry and motion tokens next to the existing video and action tokens."/></p>

### ② Visual-aligned geometric encoding

Each geometric token reuses the RoPE position `(t,h,w)` of the video patch it projects onto, linking a fingertip to its pixels.

<p align="center"><img src="docs/media/module2.png" width="72%" alt="Module 2: video, point flow and hand topology share one patch grid over three time steps, so a fingertip token and the pixels showing it carry the same position."/></p>

### ③ Physical chain consistency learning

Photometric, geometric and kinematic losses make adjacent predictions on the chain agree.

<p align="center"><img src="docs/media/module3.png" width="72%" alt="Module 3: projected 3D points must land on matching pixels; flow on the hand must follow the keypoints; FK of the predicted joints must reproduce the predicted hand topology."/></p>

## Results

Average success rate (%). Baselines are fine-tuned on the same demonstrations and evaluated under the same protocol.

| Method | Bench2Dex (sim, 22 tasks) | Real world (6 bimanual tasks) |
| :-- | :--: | :--: |
| LingBot-VA | 20.0 | 16.7 |
| π<sub>0.5</sub> | 32.0 | 19.2 |
| Fast-WAM | 43.5 | 28.3 |
| Cosmos 3 | 47.6 | 45.8 |
| **Sage-DexMan** | **53.2** | **62.5** |

Simulation: 200 rollouts per task. Real world: Tianji arms with Wuji five-fingered hands, 100 demonstrations and 20 trials per task. Per-task results, ablations and videos are on the [project page](https://sage-physicalai.github.io/sage-dexman.github.io/).

## Release plan

- [x] Paper ([arXiv 2612.24998](https://arxiv.org/abs/2612.24998))
- [x] [Project page](https://sage-physicalai.github.io/sage-dexman.github.io/)
- [ ] Code (planned for the end of January 2027)
  - [ ] Training code
  - [ ] Inference and evaluation code
  - [ ] Pretrained checkpoints
  - [ ] Data processing for 3D point flow and hand topology

## Citation

If Sage-DexMan is useful in your work, please cite:

```bibtex
@misc{shi2026groundingdexterousworldaction,
      title={Grounding Dexterous World Action Models in Physical Representations}, 
      author={Chaojian Shi and Xulan Qiu and Hangxu Liu and Kaipeng Fang and Xuekun Jiang and Jinghao Yan and Jiafei Cao and Zhaoyang Lyu and Jiarong Xu and Yunsong Zhou},
      year={2026},
      eprint={2612.24998},
      archivePrefix={arXiv},
      primaryClass={cs.RO},
      url={https://arxiv.org/abs/2612.24998}, 
}
```
