# Mobile demo 厨房补采

Panda-Omron 在 RoboCasa365 `CloseBlenderLid` 场景中沿厨房通道移动，采集了起点和十个新位姿的同步双目 RGB-D。融合使用 `world` 坐标系和 1 cm 体素。场景使用种子 `0`，布局和样式均为 `6`。

| 文件 | 内容 |
| --- | --- |
| [合并点云](mobile_expanded_world_1cm.ply) | 587,374 个体素，包含起点和新视角 |
| [新增区域](mobile_new_coverage_1cm.ply) | 起点点云之外的 535,788 个体素 |
| [采集记录](scan.json) | 每站的实测位姿、仿真时间戳和点数 |
| [底盘反馈](drive.jsonl) | 每个控制周期的指令、里程计、关节状态和腕部力矩 |
| [RViz 预览](rviz_overview.png) | 融合点云俯视图 |

启动和补采命令见 [Mobile demo 复现说明](../../README.md)。
