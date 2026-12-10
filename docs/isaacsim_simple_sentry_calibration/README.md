# Isaac Sim 简化哨兵相机 / MID-360 标定资料

本目录整理自 2026-12-09 的 Isaac Sim 简化哨兵（方块载体）实验上传包，包含相机内参、相机—雷达仿真外参、合并标定矩阵、轻量 USD rig、状态和实验交接报告。

## 快速查看
- [相机内参](config/source_intrinsics.yaml)
- [相机—雷达外参](config/source_extrinsics.yaml)
- [完整矩阵与载体参数](config/calibration_truth.json)
- [简化哨兵传感器 USD rig](scenes/simple_sentry_rig.usda)
- [实验状态](STATUS.json)
- [工程交接报告](reports/ENGINEERING_REPORT.md)

## 关键参数摘要
- 相机分辨率：1440 × 1080
- 相机模型：理想针孔模型，畸变系数为零
- fx = fy = 1100.275297150387；cx = 720；cy = 540
- 外参方向：mid360_link → camera_optical_frame
- 平移（m）：[-0.000001811646, -0.076214075921, -0.129212788449]

## 重要边界
这些数值属于 Isaac Sim / USD 组合中的仿真真值或配置值，不是实物相机与 Livox MID-360 的独立标定结果。雷达是 32 线旋转工程近似，不等同于真实 Livox 扫描模式。实验报告记录了已验证项目和未验证项目，请勿将仿真验证表述为硬件标定验收。

## 场景文件说明
本目录当前提交轻量文本 USD：`scenes/simple_sentry_rig.usda`。上传包中的完整场景 `scene_with_field.usd` 是二进制 USDC 快照，未在本次文本文件提交中包含；如需完整场景，应另行通过 Git LFS 或 GitHub Release 上传，避免把大二进制资产误当作普通文本文件。

原始上传包还含运行快照、NPZ采集数据、PNG投影图和排障历史；本次先将核心标定配置和可读工程资料整理进仓库，未覆盖原仓库已有内容。
