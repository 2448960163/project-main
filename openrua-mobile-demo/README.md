# Mobile demo 复现

本项目的历史实验包括 Panda-Omron 底盘小角度旋转，以及双目 RGB-D 局部点云采集。下面的命令从 `/home/lbc/projects-main` 执行。ROS 2 Humble、MuJoCo、Panda-Omron 模型、相机标定、机器人分割掩码和 RViz 显示配置已接入本机环境。

## 1. 启动仿真并查看相机

```bash
./openrua-sim mobile --suite CloseBlenderLid --seed 0
```

已有仿真时直接使用该实例。需要固定起始状态时，先停止已有实例，再运行上面的命令。当前预设使用 RoboCasa365 `target` split，布局和样式均为 `6`。队友的记录没有保存任务名和种子，原始厨房的外观和初始底盘位置与本机预设有差异。每次实验会保存实际使用的 `task-info.json` 和 `machine.yaml`。

实时画面在 [OpenRUA 相机界面](http://127.0.0.1:8794/)。右侧下拉菜单可以切换左、右和腕部相机。若浏览器服务已停止，可在另一个终端启动它。

```bash
./openrua-sim mobile shell python3 scripts/openrua_camera_view.py
```

## 2. 采集双目点云并查看

```bash
./openrua-mobile-demo/reproduce.sh capture
./openrua-mobile-demo/reproduce.sh view
```

`capture` 收集同一仿真时间的左右 RGB、深度、CameraInfo 和 TF，生成 `world` 坐标系下的原始点云及掩码去机器人点云。两份 PLY 都生成 1 cm 体素版本，输入 PLY 的 SHA-256 会在处理前后核对。双目仅覆盖当前视野。

`view` 自动打开 RViz 并显示最新采集的去机器人点云。已预设 `world`、`/openrua/local_cloud`、RGB 颜色和观察位置，可用鼠标旋转视角。也可以运行 `./openrua-mobile-demo/reproduce.sh view /path/to/cloud.ply` 查看指定结果。

要看队友保存的原始厨房点云，可打开其去机器人、1 cm 体素版本。已用历史 PLY 重算降采样，原始版 `44,090` 点、去机器人版 `40,696` 点，两个输出的 SHA-256 均与历史文件一致。

```bash
./openrua-mobile-demo/reproduce.sh view \
  openrua-mobile-demo/observations/robot_mask_first/left_right_local_world_no_robot_voxel_1cm.ply
```

## 3. 复测底盘旋转

在单独终端执行。相机页面可以同时观察运动。

```bash
./openrua-mobile-demo/reproduce.sh motion
```

脚本先保存初始双目帧，再发布逐条零速指令，等待关节和夹爪稳定。刚启动时前 5 个样本只从漂移趋势判断中排除，所有样本都检查原有位移、角度、关节和力矩阈值。稳定后发送最多 60 个底盘控制周期，目标为逆时针 `5°`，最大角速度 `0.10 rad/s`，线速度设为零。每步使用同一仿真时刻的里程计、关节状态和腕部力矩决定是否继续。停止后保存双目帧，实际转角、平移和停止原因写入 `rotation.json`。如果旋转阶段未执行，查看 `zero_steps.json`。

历史实验用了同样的转角和指令上限，60 步实测旋转 `+1.251°`、平移 `4.643 mm`，触及步数上限。复现时应记录实测结果和停止原因。旋转脚本达到目标才返回 `0`，达到步数或其他停止条件时会返回非零。一次旋转实验之后可再次运行 `capture`，保存运动结束后的点云。 [历史底盘实验](observations/20261212T041955Z/README.md) · [历史配对指令实验](observations/20261212T043054Z/README.md)

本机从初始状态实测，零速阶段在 11 步后收敛。旋转在第 7 步因平移超过 5 mm 停止，实测 `+1.425°`、`5.197 mm`。运动后的去机器人点云有 `520,112` 点，1 cm 体素处理后为 `51,586` 点。

## 4. 核对输出

每次命令都打印 UTC 时间命名的运行目录，保存于 `.openrua/runs/mobile-demo/`。`latest` 指向最近一次完成的点云采集。

| 文件 | 应核对的内容 |
| --- | --- |
| `raw/metadata.json`、`filtered/metadata.json` | 左右相机的共同时间戳、内参、TF、深度有效值和掩码点数 |
| `*/voxel_1cm_metadata.json` | 体素尺寸 `0.01 m`、点数、输入和输出校验值 |
| `zero_steps.json` | 零速阶段的收敛状态和每步变化 |
| `rotation.json` | 实测角度、平移、停止原因和控制周期数 |

环境重建步骤见 [OpenRUA 本机仿真说明](../仿真启动.md)。

## 补采厨房其他区域

补采脚本使用现有 RoboCasa365 仿真的 `/cmd_vel` 和 `/odom`，沿通道去十个新位姿采集。开始前将底盘放在预设起点附近。脚本已按 `CloseBlenderLid`、种子 `0`、布局和样式 `6` 的厨房配置，路线在 MuJoCo 中做过静态碰撞检查。到站后发送零速并重新测量底盘位姿，再采集同步双目 RGB-D 和掩码。底盘转向时也通过里程计修正平移，低速命令用经实测能克服静摩擦的下限。

```bash
run="$PWD/openrua-mobile-demo/.openrua/runs/mobile-demo/$(date -u +%Y%m%dT%H%M%SZ)-scan"
./openrua-sim mobile shell python3 -u openrua-mobile-demo/scripts/scan_mobile_cloud.py \
  --output-dir "$run"
./openrua-sim mobile shell bash openrua-mobile-demo/scripts/view_local_cloud.sh \
  "$run/mobile_expanded_world_1cm.ply" 1 openrua-mobile-demo/mobile-scan.rviz /openrua/mobile_scan
```

`mobile_expanded_world_1cm.ply` 包含起点和新视角，`mobile_new_coverage_1cm.ply` 只包含起点点云未覆盖的体素。`scan.json` 保存每站实际位姿、时间戳和点数，`drive.jsonl` 保存逐步指令和反馈。停止的扫描可以在同一仿真实例中用原命令加 `--resume` 接续已经完成的站点。

本机补采完成十个新位姿，覆盖台面两端、水槽、灶台、冰箱一侧和中央通道地面。融合结果有 587,374 个 1 cm 体素，其中 535,788 个在起点点云之外。起点 PLY 的 SHA-256 与补采前最后一次采集完全一致。 [查看补采数据](observations/20261212T111022Z/README.md)
