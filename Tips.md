- If you want to change the sample size for the minimum working example, do that in src/llama_recipes/configs/datasets.py, MJS 2024-08-18

- To upload files to wandb
  - rename: `mv ./wandb/offline-run-20240818_163602-dvfhjvi9/ ./wandb/20240818_1632_della_multigpu_peft_mwe_n40000`
  - upload: move to the right directory and then `wandb sync 20240818_1632_della_multigpu_peft_mwe_n40000` MJS 2024-08-18

- Monitor gpu usage: `watch -n 1 gpustat` MJS 2024-08-18

- If you want more CPUs (e.g., 2 per GPU): `salloc --nodes=1 --ntasks=1 --gres=gpu:4 --time=60:00 --mem=480G --cpus-per-task=8` MJS 2024-08-18