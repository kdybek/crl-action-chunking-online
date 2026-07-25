# Online Action-Chunked Contrastive RL

<p align="center">
TODO: links
</p>

Official code for "Three Steps at a Time: Action Chunking Improves Contrastive Reinforcement Learning". Our work builds on top of [JAXGCRL](https://github.com/MichalBortkiewicz/JaxGCRL).

# Installation

```sh
pip install -e .
```


# Running experiments

## Main results

To replicate the main results, run the following command:

```sh
python run.py \
    --env <ENV> \
    --action_chunk_length <ACL> \
    --seed <SEED> \
    --total_env_steps 60000000 \
    --num_envs 512 \
    --num_eval_envs 512 \
    --num_evals 65 \
    --unroll_length 62 \
    --min_replay_size 1000 \
    --max_replay_size 10000 \
    --batch_size 256 \
    --n_hidden 2 \
    --discounting 0.99 \
    --contrastive_loss_fn fwd_infonce \
    --energy_fn norm
```

The available environments are `ant`, `ant_u_maze`, `ant_big_maze`, `ant_hardest_maze`, `ant_ball`, `ant_push`, `humanoid`, `humanoid_u_maze`, `humanoid_big_maze`, `humanoid_hardest_maze`, and `cheetah`. Standard CRL is equivalent to CRL + AC with `action_chunk_length` set to 1.

>[!NOTE]
>If you would like the experiments to be logged to wandb, you should add the following flags: `--log_wandb`, `--wandb_entity <WANDB_ENTITY>`, `--wandb_project_name <WANDB_PROJECT_NAME>`, `--wandb_group <WANDB_GROUP>`.

## Depth scaling ablation

Add the following flags to use the network depth scaling ablation architecture: `--use_ln`, `--skip_connections 4`, `--n_hidden <N_HIDDEN_LAYERS>`. Remember that to replicate this ablation you will also need to incease the `batch_size` to 512 and the `total_env_steps` to 100K or 400K, depending on the environment.

## Replanning ablation

The evaluation metrics for both full chunk execution ($H_{\text{exec}}{=}H$) and replanning frequency equal to 1 ($H_{\text{exec}}{=}1$) are automatically logged with prefixes `eval/full_chunk/` and `eval/rf1/` respectively.

# Citing
```bibtex
TODO
```
