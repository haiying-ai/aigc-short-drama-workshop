---
name: prompt-library
description: 提示词精华库索引，覆盖图像/视频/Logo/角色设计/故事板/剧本等各类提示词模板。当用户要生成图片提示词、视频提示词、Logo提示词、16宫格分镜或需要某类风格模板时调用，按场景加载对应知识库文件。
---

# 提示词精华库

根据用户场景选择对应知识库文件作为主参考，必要时叠加第二份。

## 知识库索引

| 文件 | 适用场景 |
|------|---------|
| `references/gpt-image-2.md` | 通用图像、UI 界面、海报、商品电商、品牌、建筑空间、摄影写实、插画、人物角色、场景叙事、历史古风 |
| `references/prompt-essence.md` | 人像写真、场景建筑、街拍、Vlog 视频、视频版权规避 |
| `references/storyboard-guide.md` | 故事板海报、8 格分镜、皮克斯风格动画视频 |
| `references/16shot-guide.md` | 舞蹈表演、16 宫格分镜、图片→视频衔接 |
| `references/logo-guide.md` | Logo 设计、字标、品牌视觉方案 |
| `references/happyhorse.md` | HappyHorse 视频生成模型专用提示词 |
| `references/xiyu-ai.md` | 高赞 AI 绘画提示词、真人写真、二次元插画、创意概念、日常氛围 |
| `references/scifi-character.md` | 科幻 / 赛博朋克 / 太空歌剧角色设计 |
| `references/guochao-character.md` | 东方仙侠 / 古风角色设计、电影故事板（完整框架见 `character-turnaround` B 路线） |

## 选择规则

- 通用图片 → `gpt-image-2.md` + `prompt-essence.md`
- 人像写真 → `prompt-essence.md` + `xiyu-ai.md`
- Logo → `logo-guide.md`
- 故事板海报 → `storyboard-guide.md`
- 16 分镜舞蹈视频 → `16shot-guide.md`
- HappyHorse 视频 → `happyhorse.md`
- 科幻角色 → `scifi-character.md`
- 古风/仙侠角色 → `guochao-character.md`，或直接转 `character-turnaround`
- 剧本创作 → 转 `short-drama-pipeline` 的 `references/story-framework.md`

## 通用结构速查

图片：`[主体描述] + [环境背景] + [光线色彩] + [风格方向] + [技术规格] + [情绪氛围] + [负面约束]`

视频：`【整体定位】→【场景设定】→【人物设定】→【动作/镜头序列】→【灯光要求】→【技术参数】→【禁止项】`

## 输出要求

1. 直接输出完整提示词，无需解释过程。
2. 结构化、可复用，含技术参数（分辨率、比例、画质）。
3. 含负面约束。
4. 视频提示词含镜头语言和动作序列。
5. 与知识库模板风格保持一致。
