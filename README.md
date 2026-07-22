# Three Steps at a Time: Action-Chunked Contrastive Reinforcement Learning - online setting

<p align="center">
TODO: links
</p>

Our work builds on top of [JAXGCRL](https://github.com/MichalBortkiewicz/JaxGCRL).

# Installation

```sh
pip install -e .
```


# Running experiments

```sh
python run.py --env <ENV> --total_env_steps 60000000 --num_envs 512 --num_eval_envs 512 --num_evals 64 --unroll_length 62 --min_replay_size 1000 --max_replay_size 10000 --batch_size 256 --n_hidden 2 --discounting 0.99 --contrastive_loss_fn fwd_infonce --energy_fn norm
```

>[!NOTE]
>If you would like the experiments to be logged to wandb, you should add the following flags: `--log_wandb`, `--wandb_entity <WANDB_ENTITY>`, `--wandb_project_name <WANDB_PROJECT_NAME>`, `--wandb_group <WANDB_GROUP>`.

Add the following flags to use the network depth scaling ablation architecture: `--use_ln`, `--skip_connections 4`, `--n_hidden <N_HIDDEN LAYERS>`.

# Citing
```bibtex
TODO
```