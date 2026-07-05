<div align="center">

# 🦾 MolmoAct2-SO101-PickPlace-LoRA

**A little robot brain that learned to pick things up and put them down.**

*A LoRA fine-tune of [MolmoAct2-SO100/101](https://huggingface.co/allenai/MolmoAct2-SO100_101) — Ai2's 5B open vision-language-action model — on the public SO-101 pick-and-place dataset.*

[![Base Model](https://img.shields.io/badge/base-MolmoAct2--SO100__101-blue)](https://huggingface.co/allenai/MolmoAct2-SO100_101)
[![License](https://img.shields.io/badge/license-Apache--2.0-green)](LICENSE)
[![Framework](https://img.shields.io/badge/framework-LeRobot-orange)](https://github.com/huggingface/lerobot)

</div>

---

## 👋 What is this?

MolmoAct2 is a **5-billion-parameter vision-language-action (VLA) model**: you show it camera frames + a task in plain English ("pick up the red cube"), and it outputs robot joint actions. This repo is a **LoRA fine-tune** of the SO-100/101 checkpoint on a real pick-and-place dataset, trained end-to-end on a single GPU.

It's small in the ways that matter — LoRA adapters on the vision-language backbone, with the flow-matching action expert kept fully trainable — so it trains on **one 48 GB GPU** instead of a cluster.

## 📈 Did it work?

Yep. The flow-matching training loss converged fast and cleanly:

| step | loss  |
|-----:|:------|
| 100  | 0.204 |
| 500  | 0.060 |
| 840  | 0.044 |
| 1000 | 0.045 |

Loss plateaued around **0.044 by ~step 840** — the model had learned the task. Trained with batch size 16 on an NVIDIA A40, peaking at ~24 GB of VRAM.

## 🧠 Training recipe

| | |
|---|---|
| **Base model** | `allenai/MolmoAct2-SO100_101` (5B params) |
| **Dataset** | [`lerobot/svla_so101_pickplace`](https://huggingface.co/datasets/lerobot/svla_so101_pickplace) — 50 episodes, SO-101 arm, 2 cameras |
| **Method** | LoRA on the VLM, action expert fully trained |
| **Normalization** | mean/std over state & action |
| **Precision** | bfloat16 |
| **Hardware** | 1× NVIDIA A40 (48 GB), ~$0.44/hr |
| **Framework** | [LeRobot](https://github.com/huggingface/lerobot) `molmoact2` policy |

Full training command lives in [`scripts/train_so101.sh`](scripts/train_so101.sh).

## 🏋️ Weights

The fine-tuned weights (~11.5 GB, full merged model) live on the HuggingFace Hub:

> **🤗 `<HF_REPO_LINK_HERE>`** *(pushed once weights are uploaded)*

## 🚀 Use it

```bash
# install LeRobot with the molmoact2 extra (Python 3.12)
git clone https://github.com/huggingface/lerobot && cd lerobot
uv sync --locked --python 3.12 --extra molmoact2 --extra training

# run on an SO-101 arm (cameras map to the checkpoint's cam0/cam1)
lerobot-rollout \
  --policy.path=<HF_REPO_LINK_HERE> \
  --robot.type=so101_follower --robot.port=/dev/ttyACM0 \
  --task="pick up the cube" --duration=30
```

> ⚠️ **Heads up (SO-100/101 joint calibration):** the base checkpoint uses the pre-0.5.0 LeRobot joint convention. On LeRobot ≥ 0.5.0 you need `joint_signs=[1,-1,1,1,1,1]` and `joint_offsets=[0,90,90,0,0,0]`, or the arm moves the wrong way.

## 🔁 Reproduce it

The whole thing was trained on a rented GPU with a one-command pipeline. The [`scripts/`](scripts/) folder has it all — provisioning, setup, training, and cleanup:

```bash
# set your dataset in configs/so101_lora.env, then:
FULL=1 bash scripts/run_all.sh
```

It spins up the GPU, caches the model on a persistent volume, trains, and self-cleans. See [`scripts/run_all.sh`](scripts/run_all.sh).

## 📜 License & credits

Apache 2.0, following the base model. Huge thanks to:
- **[Allen Institute for AI](https://allenai.org/)** for [MolmoAct2](https://allenai.org/blog/molmoact2) 🙏
- **[HuggingFace LeRobot](https://github.com/huggingface/lerobot)** for the training stack 🤗

*This is a fine-tune on a public demo dataset — a learning/portfolio project, not a production robot policy. Use responsibly per [Ai2's guidelines](https://allenai.org/responsible-use).*
