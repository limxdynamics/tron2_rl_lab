# DASF_TRON2A flat-ground velocity task

**English** | [中文](README_zh-CN.md)

This directory only contains the MDP configuration for DASF_TRON2A, so that the environment behavior of SF_TRON2A/WF_TRON2A stays unchanged.

## Isolation boundaries

- DASF_TRON2A has its own scene, observation, event, curriculum and reward implementations and does not inherit
  the SF_TRON2A/WF_TRON2A environment configuration.
- The DASF_TRON2A task IDs use string entry points for lazy loading; importing the SF/WF tasks does not
  import the DASF_TRON2A asset, agent or environment configuration early.
- Observation normalization is implemented by the DASF_TRON2A-specific `EmpiricalNormalizedActorCritic` and
  `NormalizedPPO`. SF/WF keep using the original `ActorCritic`, `PPO` and the original
  checkpoint state structure.
- The SF/WF configuration, the shared MDP, the original actor-critic, the original PPO and the generic export functions all keep
  the repository's original implementation.

## File boundaries

### Files used only by DASF_TRON2A

The following files are currently loaded only by the DASF_TRON2A task; SF_TRON2A/WF_TRON2A do not import or
instantiate them.

| Path | Responsibility |
|---|---|
| `assets/config/dasf_tron2a_cfg.py` | Defines `DASF_TRON2A_CFG`, the initial pose, the default joint positions and 6 groups of actuator parameters, and points to the DASF_TRON2A USD. |
| `assets/usd/DASF_TRON2A/` | The standalone DASF_TRON2A robot asset directory. Training loads `usd/robot.usd` directly; the URDF, XML, xacro and meshes are the model sources and companion assets for this variant. |
| `tasks/locomotion/cfg/DASF_TRON2A/limx_base_env_cfg.py` | The core DASF_TRON2A environment: scene, commands, 20-dimensional actions, observations, events, rewards, terminations, curriculum and simulation rates. |
| `tasks/locomotion/cfg/DASF_TRON2A/mdp.py` | DASF_TRON2A-specific observation/event/curriculum helpers, including phase, encoder bias, foot material and mass/inertia randomization. |
| `tasks/locomotion/cfg/DASF_TRON2A/rewards.py` | DASF_TRON2A-specific reward terms, including velocity tracking, gait, arm swing, foot-arm coordination, clearance, slip, landing, posture and whole-body angular momentum. |
| `tasks/locomotion/robots/limx_dasf_tron2a_env_cfg.py` | Assembles the DASF_TRON2A asset into its standalone environment and defines the BlindFlat variants for training and Play. |
| `tasks/locomotion/agents/dasf_rsl_rl_ppo_cfg.py` | The DASF_TRON2A PPO, actor/critic, history encoder, normalization and training iteration configuration. |
| `rsl_rl/rsl_rl/modules/normalized_actor_critic.py` | The separate running mean/std normalization of the actor and critic used by DASF_TRON2A, and the JIT export that includes the actor normalizer. |
| `rsl_rl/rsl_rl/algorithm/normalized_ppo.py` | The PPO rollout path used by DASF_TRON2A, which updates the actor/critic normalization statistics while sampling. |

`tasks/locomotion/cfg/DASF_TRON2A/__init__.py` only exports this configuration package, and the
`README.md` and `README_zh-CN.md` in this directory are documentation only; neither contains any training logic.

### DASF_TRON2A hooks in shared files

The following files are still shared by SF/WF/DASF_TRON2A and must not be treated as DASF_TRON2A-only files;
they only gain DASF_TRON2A branches that are triggered by the task or the configuration.

| Path | How DASF_TRON2A hooks in |
|---|---|
| `tasks/locomotion/robots/__init__.py` | The shared Gym registry. The two DASF_TRON2A task IDs use string entry points to lazily load the DASF-only env and agent. |
| `rsl_rl/rsl_rl/runner/on_policy_runner.py` | The shared runner. It selects `EmpiricalNormalizedActorCritic` only when `empirical_normalization=True`, and `NormalizedPPO` only when `class_name="NormalizedPPO"`; SF/WF keep selecting the original implementations. |
| `scripts/rsl_rl/play.py` | The shared Play/export entry point. It exports the DASF_TRON2A actor with its normalizer only when the actor-critic provides `get_inference_actor()`. |

The following base capabilities are explicitly shared with SF/WF:

- `DelayedImplicitActuatorCfg` and the delayed actuator implementation under `actuators/`;
- `EncoderCfg`, the PPO configuration and the export tools in `utils/wrappers/rsl_rl/rl_mlp_cfg.py`;
- `rsl_rl/rsl_rl/modules/mlp_encoder.py`, the base `ActorCritic`, the base `PPO`,
  storage and the generic training entry point `scripts/rsl_rl/train.py`.

### Load chain

```text
DASF_TRON2A Task ID
├── tasks/locomotion/robots/__init__.py                 # shared registry
├── tasks/locomotion/robots/limx_dasf_tron2a_env_cfg.py # DASF only
│   ├── tasks/locomotion/cfg/DASF_TRON2A/               # DASF-only env/MDP/reward
│   └── assets/config/dasf_tron2a_cfg.py                # DASF-only asset cfg
│       └── assets/usd/DASF_TRON2A/usd/robot.usd        # DASF-only USD entry
└── tasks/locomotion/agents/dasf_rsl_rl_ppo_cfg.py      # DASF-only agent cfg
    └── rsl_rl/rsl_rl/runner/on_policy_runner.py        # shared runner
        ├── modules/normalized_actor_critic.py           # DASF-only normalization
        └── algorithm/normalized_ppo.py                  # DASF-only PPO path
```

## Task IDs

- Training: `Isaac-Limx-DASF-TRON2A-Blind-Flat-v0`
- Inference: `Isaac-Limx-DASF-TRON2A-Blind-Flat-Play-v0`

## Order of the 20 action dimensions

The action is the concatenation of two position action terms, in this order.

Lower body, 10 dimensions:

1. `proximal_pitch_L_Joint`
2. `proximal_roll_L_Joint`
3. `proximal_yaw_L_Joint`
4. `knee_L_Joint`
5. `ankle_pitch_L_Joint`
6. `proximal_pitch_R_Joint`
7. `proximal_roll_R_Joint`
8. `proximal_yaw_R_Joint`
9. `knee_R_Joint`
10. `ankle_pitch_R_Joint`

Upper body, 10 dimensions:

1. `proximal_pitch_L_U_Joint`
2. `proximal_roll_L_U_Joint`
3. `proximal_yaw_L_U_Joint`
4. `elbow_L_U_Joint`
5. `wrist_roll_L_U_Joint`
6. `proximal_pitch_R_U_Joint`
7. `proximal_roll_R_U_Joint`
8. `proximal_yaw_R_U_Joint`
9. `elbow_R_U_Joint`
10. `wrist_roll_R_U_Joint`

The following 6 joints are not part of the policy action; position PD holds them at their default positions:

- `wrist_yaw_[LR]_U_Joint`
- `wrist_pitch_[LR]_U_Joint`
- `head_yaw_Joint`
- `head_pitch_Joint`

## Commands

```bash
python scripts/rsl_rl/train.py \
  --task Isaac-Limx-DASF-TRON2A-Blind-Flat-v0 \
  --num_envs 4096 \
  --headless

python scripts/rsl_rl/play.py \
  --task Isaac-Limx-DASF-TRON2A-Blind-Flat-Play-v0 \
  --num_envs 32
```

When deploying on the real robot you must keep the action order documented on this page, and separately align the observation order, joint zeros, joint signs, coordinate frames,
control rate, PD parameters and safety limits.
