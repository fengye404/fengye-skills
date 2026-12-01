# 工具试用与验证

| 制作问题 | 先试的办法 | 用什么判断 |
| --- | --- | --- |
| 黑板画面推进单调 | 参考 HyperFrames Catalog、iart 讲解模板和 Emil Kowalski 的缓动建议。做板内对比、因果、时间变化组件，或借 TalkCraft 的逐词触发思路 | 同一段对白的横竖样片内好读，动画按讲解推进，最终状态能停留 |
| 有具体参考，想看表现力 | 用 OpenMotion 拆节奏和转场，再用项目自己的素材做可编辑小样 | 能放回现有板内安全区，修改时间点后重渲稳定 |
| 选题需要拆解复杂结构 | 按需试 Anatomy、img2threejs 或 Blender，优先核查比例、部件与运动关系 | 结构可复核，横竖两版都看得清，能导入或合成到现有时间轴 |
| 想快速定位静止或语速异常 | 先用本机对白时间码和导出检查定位，按需评估 Gemini 视频理解作补充，使用获准交给服务处理的素材 | 对照实际声音和画面核实标记，再据此调整 |
| Manim 渲染耗时 | 用同一短段对照 ManimGX，检查中文、公式、透明背景、接口和耗时 | 确认兼容和导入质量后再决定是否纳入 |

参考文档 [HyperFrames Catalog](https://hyperframes.heygen.com/catalog) · [iart 讲解动画](https://github.com/iart-ai/explainer-video-skills) · [Emil Kowalski Skills](https://github.com/emilkowalski/skills) · [TalkCraft](https://github.com/Vincentwei1021/video-talkcraft) · [OpenMotion](https://github.com/nexu-io/openmotion)。
