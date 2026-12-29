# Coding Skills

从个人 Codex 开发记录中提炼的中文技能集。按现象选择技能入口，再从整个系统的目标、关键路径和共享资源判断优先优化哪里。每个目录都包含可独立使用的 `SKILL.md`。

| 遇到的问题 | 使用的技能 | 验收示例 |
| --- | --- | --- |
| 给现有工程加功能、适配设备、修 Bug，或评估是否更换框架 | [coding-skills](skills/coding-skills/SKILL.md) | 用同一条已有巡检路线验证改名前后的加载行为，并据此比较兼容方案 |
| 定位跳变、导航停顿，需要从日志和录包找原因 | [rosbag-diagnosis](skills/rosbag-diagnosis/SKILL.md) | 同一录包对比修复前后，指出首次异常和恢复时刻 |
| Web 刷新丢地图、多端不同步、预览或进度反馈异常 | [web-control-state](skills/web-control-state/SKILL.md) | 手机接续桌面状态，刷新时没有控制请求 |
| 点云出现伪影，或网格指标改善但家具仍难辨认 | [point-cloud-review](skills/point-cloud-review/SKILL.md) | 关闭颜色后，从多个视角仍能辨认椅子的轮廓 |

## 使用

将需要的技能目录放入项目已有的 Codex 技能目录，在请求中用 `$技能名` 指定。也可以直接阅读对应文件，将其中的验收方法用于代码审查。

例如：`用 $rosbag-diagnosis 分析这次导航停顿。对齐录包和日志，找到最先出现异常的环节，再用同一片段验证修复。`

继续已有任务时，可以说“用 $coding-skills 继续适配设备网关”。技能会引导助手复用已确认的决定，先完成可独立验证的工作，只在必要步骤受阻时集中提问。
