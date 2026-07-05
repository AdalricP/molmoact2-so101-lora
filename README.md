# 🦾 MolmoAct2-SO101-PickPlace-LoRA

LoRA fine-tune of [`allenai/MolmoAct2-SO100_101`](https://huggingface.co/allenai/MolmoAct2-SO100_101) (Ai2's 5B vision-language-action model) on the public [`lerobot/svla_so101_pickplace`](https://huggingface.co/datasets/lerobot/svla_so101_pickplace) dataset. Trains on a single 48 GB GPU.

## Results

Flow-matching loss converged by ~step 840:

| step | 100 | 500 | 840 | 1000 |
|---|---|---|---|---|
| loss | 0.204 | 0.060 | 0.044 | 0.045 |

## Recipe

LoRA on the VLM (action expert fully trained) · bf16 · batch 16 · mean/std norm · 1× NVIDIA A40 (~24 GB peak) · [LeRobot](https://github.com/huggingface/lerobot) `molmoact2` policy. Full command in [`scripts/train_so101.sh`](scripts/train_so101.sh).

## Weights

🤗 **[AdalricP/molmoact2-so101-pickplace-lora](https://huggingface.co/AdalricP/molmoact2-so101-pickplace-lora)** (full merged model, ~11.5 GB)

## Use

```bash
lerobot-rollout --policy.path=AdalricP/molmoact2-so101-pickplace-lora \
  --robot.type=so101_follower --robot.port=/dev/ttyACM0 \
  --task="pick up the cube" --duration=30
```

> SO-100/101 on LeRobot ≥ 0.5.0 needs `joint_signs=[1,-1,1,1,1,1]`, `joint_offsets=[0,90,90,0,0,0]` or the arm moves the wrong way.

## Reproduce

```bash
# set your dataset in configs/so101_lora.env
FULL=1 bash scripts/run_all.sh   # provisions GPU, trains, self-cleans
```

## License

Apache 2.0, following the base model. Thanks to [Ai2](https://allenai.org/blog/molmoact2) and [LeRobot](https://github.com/huggingface/lerobot). Fine-tune on a public demo dataset — a learning project, not a production policy.
