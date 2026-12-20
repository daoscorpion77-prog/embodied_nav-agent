# Embodied Navigation Agent (ROS 2 Jazzy + Verifier + SmolVLA Benchmark)

7-week engineering roadmap (2026-12-18 – 2027-02-05, 105h) focused on deterministic embodied task execution, physical terminal-state verification, fault injection, and reproducible evaluation.

## Environment & Scope

### 1. Target JD Calibration (2026-12-18)
- **样本数**：10 份（成都优先，补充深圳、上海、北京、杭州；详见 `docs/jd_calibration.md`）
- **高频硬技能 Top 5**：
  1. 评测 / 测试 / 效果验证与误差分析 (9/10)
  2. Python 编程与实验脚本 (8/10；另 C/C++ 6/10)
  3. Agent / LLM 任务规划与工具调用 (7/10)
  4. ROS / ROS 2 通信与基础栈 (5/10；Nav2 0/10，仅作导航执行载体)
  5. VLA / 机器人视觉 (5/10；明确提及 VLA 3/10)
- **对主线的微调点**：
  1. 弱化 Nav2 调参叙事，突出 ROS 2 Node/Topic/Service/Action/Launch 机制、任务编排与可复现仿真评测；
  2. 补齐 `pytest` 单元/集成测试与 GitHub Actions 最小 CI，对齐中间件与测试岗的自动化验证要求；
  3. 第 5 周试投按岗位拆双轨叙事：具身 Agent/仿真测试岗主推本项目，垂直工业大模型岗叠加可追溯异常核验经历。

### 2. Local & Server Hardware Baseline
- **Host & WSL2**：Windows + WSL2 (`6.6.87.2-microsoft-standard-WSL2`), `Ubuntu 24.04.4 LTS (noble)`
- **Local GPU**：NVIDIA GeForce RTX 4070 (8188 MiB VRAM, CUDA UMD 13.4, Linux 直通可用)
- **WSL2 Free Disk**：884 GB available on `/`
- **WSLg Status**：`DISPLAY=:0`, `/mnt/wslg` ready（若图形/仿真排障累计超 3h，立即触发无头仿真或模拟 Action 熔断降级）
- **Lab Server**：当前空闲，随时可用（用于重算力兜底及第 6 周 SmolVLA 显存备选）

### 3. Environment Isolation Strategy
- `ros2_ws/`：系统 `/usr/bin/python3` (Python 3.12.3) + ROS 2 Jazzy（禁止激活 conda）
- `agent_core/`：独立 `.venv`（Pydantic + LLM SDK + pytest）
- `vla_bench/`：独立 Miniconda 环境（PyTorch + LeRobot，第 6 周启用）

### 4. 7-Week Scope Boundary (2026.12.18 – 2027.02.05)
- **主线 (61h)**：ROS 2 Jazzy + Nav2 多站点具身导航 Agent（Pydantic 强校验 + 物理终态 Verifier + 中途取消抢占 + 6 场景×3 次回归测试 + 三方案消融对比）
- **辅线 (15h)**：LeRobot 框架下 SmolVLA 离线推理与延迟拆解（与底盘导航保持边界分离，共用日志规范）
- **开源 (12h)**：仅限 GitHub（`RobotecAI/rai` / `ros-navigation/navigation2` / `huggingface/lerobot`），目标 1 个实质性 PR
- **求职 (17h)**：第 5 周（1 月中下旬）启动首批 5–8 份精准试投，用市场反馈指导最后两周收尾
