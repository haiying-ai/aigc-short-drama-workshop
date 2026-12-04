# 短剧工坊 · AI Short Drama Studio

> 一套把「文资视剪」方法论固化下来的 AI 短剧生产工作流：从一句话创意，到可生成的分镜脚本与视觉资产，全程锁住角色、场景、道具的一致性。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![AIGC](https://img.shields.io/badge/AIGC-Prompt%20Engineering-blue.svg)](https://github.com/topics/prompt-engineering)

---

## 它解决什么问题

AI 短剧做不长、做不稳，通常不是卡在"生成一张好看的图"，而是卡在下面这五件事：

| 痛点 | 典型翻车现场 |
|------|------------|
| 角色一致性 | 同一角色第 1 集和第 3 集长成两个人；四视图的正面和背面不像同一个人 |
| 资产一致性 | 关键道具在特写里消失，场景陈设在跨镜头间对不上 |
| 分镜不可执行 | 剧本写得很热闹，但拆不出能直接喂给视频模型的镜头参数 |
| 提示词不可复现 | 靠灵感写提示词，换个模型、换个批次就失效 |
| 风格割裂 | 国漫、写实、古风、Q 版各有一套写法，无法批量生产 |

这套工作流把每一件事都变成**有固定输入、固定输出、可复核**的步骤。

## 怎么解决：文资视剪四步流水线

**故事 → 资产 → 视频 → 剪辑**，拆成 6 个可独立调用的能力模块：

| 模块 | 输入 → 输出 |
|------|------------|
| `short-drama-pipeline` | 一句话创意 → 分集大纲（Harmon 8 步圆环 / 救猫咪 15 节拍）+ 10–15 秒分段、每段 4–5 镜头、180 度轴线的分镜脚本 |
| `character-turnaround` | 角色设定 → 三视图/四视图提示词，双路线按风格自动路由，锁脸、锁服装、锁年龄版本 |
| `asset-manager` | 剧本 → 角色/场景/道具资产清单、命名规范、一致性锚点表、跨镜头复核清单 |
| `cinematic-video-prompt` | 分镜 → 电影感视频提示词，适配 Kling / Seedance / Veo / Sora / Runway / 即梦等主流模型 |
| `prompt-library` | 模糊风格需求 → 9 类提示词知识库支撑（GPT-Image2、故事板、16 宫格分镜、科幻/古风角色等） |
| `vibe-creating-prompt` | 一句情绪描述 → 有核心意象、可执行的结构化提示词 |

## 效果如何：真实项目跑出来的产出

这不是纸上方法论。以下三个案例的产出文件都在 `examples/`，可直接打开核对。

### 案例一：《光武大帝》8 集历史短剧

完整跑通「分集规划 → 角色多年龄版本 → 场景/道具资产 → 分镜 → 视频提示词」全链路：

- **967 行**精修版分集大纲（另含 80 集 ABCD 细化大纲）
- **913 行**逐镜头分镜脚本，每个镜头标注画面风格、主体、动作、光影、运镜与参考资产
- **812 行**角色提示词，主角刘秀按正史外貌写出 **6 个年龄版本**，同一张脸贯穿 20 岁书生到 31 岁帝王
- 人物 / 场景 / 道具三套独立资产库，统一写实质感与历史形制

**场景资产与角色入景**

<table>
  <tr>
    <td align="center"><img src="examples/guangwu-emperor/%E6%98%86%E9%98%B3%E5%9F%8E%C2%B7%E6%96%B0%E8%8E%BD%E5%A4%A7%E5%86%9B%E5%9B%B4%E5%9F%8E.jpg" width="100%"><br><sub>昆阳城 · 新莽大军围城</sub></td>
    <td align="center"><img src="examples/guangwu-emperor/%E6%98%86%E6%B0%B4%E6%B2%B3%E7%95%94%C2%B7%E5%8D%81%E4%B8%89%E9%AA%91%E7%AA%81%E5%9B%B4.jpg" width="100%"><br><sub>昆水河畔 · 十三骑突围</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="examples/guangwu-emperor/%E9%95%BF%E5%AE%89%E8%A1%97%E5%B8%82%C2%B7%E6%89%A7%E9%87%91%E5%90%BE%E4%BB%AA%E4%BB%97.jpg" width="100%"><br><sub>长安街市 · 执金吾仪仗</sub></td>
    <td align="center"><img src="examples/guangwu-emperor/%E6%96%B0%E9%87%8E%E9%98%B4%E5%BA%9C%E5%90%8E%E5%9B%AD%C2%B7%E5%88%9D%E8%A7%81%E9%98%B4%E4%B8%BD%E5%8D%8E.jpg" width="100%"><br><sub>新野阴府 · 初见阴丽华</sub></td>
  </tr>
</table>

**角色四视图 · 年龄一致性**

<table>
  <tr>
    <td align="center"><img src="examples/guangwu-emperor/%E5%88%98%E7%A7%80-%E5%B8%9D%E7%8E%8B%E6%9C%9F.jpg" width="100%"><br><sub>刘秀 · 帝王期（31 岁）</sub></td>
    <td align="center"><img src="examples/guangwu-emperor/%E5%88%98%E7%A7%80-%E4%B9%A6%E7%94%9F%E6%9C%9F.jpg" width="100%"><br><sub>刘秀 · 书生期（20 岁）</sub></td>
  </tr>
</table>

### 案例二：《华佗·奇幻追星旅》5 分钟喜剧短片

393 行剧本 + Q 版角色/场景资产 + 分镜脚本，验证同一套流程在小体量项目上也能快速落地。

<table>
  <tr>
    <td align="center"><img src="examples/hua-tuo/%E5%B0%81%E9%9D%A2%E6%B5%B7%E6%8A%A5.jpg" width="100%"><br><sub>封面海报</sub></td>
    <td align="center"><img src="examples/hua-tuo/Q%E7%89%88%E5%8D%8E%E4%BD%97.jpg" width="100%"><br><sub>Q 版角色资产</sub></td>
  </tr>
</table>

### 案例三：成片反推

从已发布成片反推提示词结构，沉淀哭戏、射箭、军阵、武侠感、真实感等可复用模式，附 12 篇电影知识板——把"别人拍得好看"变成"我能复现的参数"。

<img src="examples/reverse-engineering/%E5%93%AD.jpg" width="45%">

## 四视图双路线：按风格选骨架

角色一致性是短剧最容易翻车的一环。这里整合了两套互补方案，按场景自动路由：

| 路线 | 强项 | 适用风格 |
|------|------|---------|
| A · 结构骨架 | 17 模块固定顺序、固定句式库、8 条样例锚点，语感高度一致，便于批量归档 | 3D 半写实国漫、BJD、萌娃、少年、仙侠装造 |
| B · 风格映射 | 多风格映射表、性别身份服饰适配、极繁服化道、完整光影系统 | 真人写实短剧、古风仙侠、水墨、2D 日系、写实摄影 |

说"三视图"时自动去掉面部特写模块；没有明确风格倾向时默认 A 路线并提示可切换。

## 怎么用

```bash
git clone https://github.com/haiying-ai/aigc-short-drama-workshop.git
```

`expert/` 是完整的工作流定义（6 个能力模块、模板与知识库），可放进任何支持自定义指令/技能集的 AI 工具里复用；`examples/` 是上述三个案例的全部产出与精选图。

几个典型用法：

- 给它一句话创意 → 拿到有钩子、有反转的分集大纲
- 给它一段剧本 → 拿到可直接生成视频的逐镜头分镜
- 给它一个角色设定 → 拿到锁脸锁服装的三视图/四视图提示词
- 给它一条成片 → 反推出可复用的提示词模式

## 目录结构

```
.
├── expert/                         # 完整工作流定义
│   ├── agents/                     # 主控流程
│   ├── skills/                     # 6 个能力模块
│   ├── avatars/                    # 视觉标识
│   └── examples/                   # 案例索引
├── examples/                       # 真实案例产出（文本 + 精选图）
│   ├── guangwu-emperor/            # 《光武大帝》8 集短剧
│   ├── hua-tuo/                    # 《华佗·奇幻追星旅》
│   └── reverse-engineering/        # 成片反推工作流
├── aigc-short-drama-workshop.zip   # 完整源码打包
├── README.md
└── LICENSE
```

## 许可

MIT — 可自由使用、修改、分发，需保留版权声明。

如果这套流程帮你少踩了坑，欢迎 Star 关注后续更新。
