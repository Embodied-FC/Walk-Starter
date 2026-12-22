# Walk Starter · 第一次训练

用 EFC Studio 为 T2 训练第一个行走修正技能。本项目包含可编辑的训练任务 `tasks/walk.py`。导出技能时，Lab 会生成策略、球队绑定和蓝图。

先按 EFC Studio 的 Lab 后端说明准备 Python 环境，在同一环境安装球队提供的兼容 `t2-motion`，并准备含 Git LFS 模型资产的 EFC Arena 源码。这里的任务使用基础 T2 步态，这些运控和资产需要另行取得。Arena 不在同级 `arena` 时，设置 `EFC_ARENA_ROOT` 为其源码目录。

## 在 Studio 训练

在 VS Code 中打开本目录，从左侧 **EFC Studio → Team Project** 进入训练中心。需要指定 Lab 环境时，在本地 VS Code 设置中把 `brainStudio.skillPython` 指向该环境的 Python。

1. 在「任务蓝图」选择 `tasks/walk.py`，查看 `forward_progress`、`velocity_tracking` 和 `fall` 奖励。
2. 点「配置训练」，选本机、CPU、4 个并行环境、2 个线程、4096 步、种子 0，再点「开始训练」。
3. 训练结束后点「Lab 评估」，设 20 回合；再点「Arena 评估」运行 5 秒。
4. 选「导出技能」，用新名字保存。到「球队技能」选择导出时生成的 `team.json`，运行试赛。

## 在终端训练

激活 Lab 的 Python 环境，在本目录运行。以下示例将训练、技能和回放写入 `runs/`；重复运行时使用新的输出目录。

```bash
python -I -m efc_lab.cli lab train tasks/walk.py --device cpu --num-envs 4 --workers 2 --steps 4096 --seed 0 --output runs/walk-01
python -I -m efc_lab.cli lab evaluate runs/walk-01 --episodes 20
python -I -m efc_lab.cli lab evaluate runs/walk-01 --target arena --scenario walking-test
mkdir -p runs/walk-team
python -I -m efc_lab.cli lab export runs/walk-01 --name FirstWalk --project runs/walk-team
python -I -m efc_lab.cli lab match runs/walk-team/team.json --seconds 5 --output runs/match.json --record runs/replay
```

## 看懂结果

PPO 从头训练一个修正策略。`walk_residual` 在已有 T2 步态上叠加 31 维关节修正；`scale=0` 时机器人仍使用基础步态。Lab 评估中的 `zero_residual` 是不加修正的对照。比较相同场景的成功率、倒地率和到达时间。若两边都成功 20/20，单凭成功率无法判断修正是否有帮助。

下一轮可以把 `tasks/walk.py` 中 `velocity_tracking` 的权重从 0.015 改为 0.03，保持步数和种子一致。改了奖励权重后，两次总奖励的计算方式不同，应比较上述行为指标。

## 许可证

本仓库自有的训练任务代码、配置和文档采用 [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)（`LicenseRef-MITNC-1.0`）。EFC Lab、T2 模型、基础步态权重、训练产出的模型权重及其他第三方材料不因本声明获得授权。
