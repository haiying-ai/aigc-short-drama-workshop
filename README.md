# AI Short Drama Studio · 短剧工坊

> 一个把「文资视剪」方法论固化为可执行工作流的 AI 短剧全流程专家包 —— 从一句话创意到分镜成片，从角色四视图到素材一致性管理。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![WorkBuddy Expert](https://img.shields.io/badge/WorkBuddy-Expert-green.svg)](https://www.workbuddy.cn)

## 为什么做这个

做 AI 短剧最大的难点不是生成单张图或单个镜头，而是**全流程一致性**：同一角色在第 3 集不能换脸，同一件道具不能在特写里消失，分镜里的 180 度轴线不能乱，角色四视图不能正面和背面是两个人。

这个项目把一条经过真实项目验证（8 集历史短剧 + 多部短视频）的生产流水线，拆成 6 个可复用能力模块，做成可以直接装进 WorkBuddy 的专家包。

## 核心能力

| 模块 | 做什么 |
|------|--------|
| `short-drama-pipeline` | 文资视剪主线：故事 → 资产 → 视频 → 剪辑；Harmon 8 步圆环分集、救猫咪 15 节拍、10-15 秒分段分镜 |
| `character-turnaround` | 三视图/四视图双路线：3D 半写实国漫走 17 模块结构骨架；真人写实/古风极繁走风格映射表 + 性别服饰适配 |
| `prompt-library` | 9 份提示词精华库：GPT-Image2、即梦词库、故事板、16 宫格分镜、Logo、HappyHorse、熙娱AI 高赞、科幻角色、古风角色 |
| `cinematic-video-prompt` | 电影感视频提示词，适配 Kling / Seedance / Veo / Sora / Runway / 即梦 / 熙娱AI；含风格模式库与好坏对照案例 |
| `vibe-creating-prompt` | 创意提纯：把模糊情绪描述转成有核心意象的可执行提示词 |
| `asset-manager` | 素材命名、目录结构、版本控制、一致性锚点表、跨镜头复核清单 |

## 四视图双路线：两套方案的整合决策

项目整合了两套来源不同、各有侧重的四视图方案。评估后判断为**互补关系，按场景路由**：

| 路线 | 来源 | 强项 | 适用风格 |
|------|------|------|---------|
| A · 结构骨架 | character-4view-prompt | 17 模块固定顺序、固定句式库、8 条样例锚点、语感高度一致、便于批量归档 | 3D 半写实国漫、BJD、萌娃、少年、国漫仙侠装造 |
| B · 风格映射 | Trae `.prompt` 角色框架 + 短剧要求 | 多风格映射表、性别身份服饰适配表、极繁服化道、光影系统、面部/配色/配饰颗粒度极细 | 真人写实短剧、古风仙侠、水墨、2D 日系、写实摄影 |

路由规则内置在 `character-turnaround/SKILL.md`：用户提到国漫/BJD/萌娃走 A；提到真人写实/古风极繁/水墨/2D 走 B；无倾向默认 A 并提示可切换；说“三视图”则去掉面部特写模块。

## 使用方式

### 在 WorkBuddy 中召唤

专家上架后，在 WorkBuddy 左侧「专家·技能·连接器 → 专家」搜索「短剧工坊」，点击「召唤专家」即可使用。如果拿到作者分享的专家链接，打开链接也能召唤一个副本。

仓库根目录的 `aigc-short-drama-workshop.zip` 是完整专家包源码，供开发者提交、二次分发或本地研究使用；普通使用者不需要自行上传。

### 本地源码

```bash
git clone https://github.com/haiying-ai/aigc-short-drama-workshop.git
```

全部提示词与工作流定义位于 `expert/` 目录。

## 目录结构

```
.
├── aigc-short-drama-workshop.zip   # 可直接上传 WorkBuddy 的专家包
├── expert/                         # 专家包源码
│   ├── agents/
│   ├── skills/                     # 6 个能力模块
│   ├── avatars/
│   ├── examples/
│   └── .codebuddy-plugin/
├── examples/                       # 真实案例产出（文本 + 精选图）
│   ├── guangwu-emperor/            # 《光武大帝》8 集短剧
│   ├── hua-tuo/                    # 《华佗·奇幻追星旅》
│   └── reverse-engineering/        # 提示词反推工作流
├── README.md
└── LICENSE
```

## 案例展示

### 《光武大帝》8 集 AI 短剧

完整跑通分集规划 → 角色多年龄版本 → 场景资产 → 8 集分镜 → 视频提示词。包含 80 集 ABCD 细化大纲、人物/场景/道具三套资产库、8 条角色年龄版本一致性标注。

**场景资产 · 大军围城**
![昆阳城·新莽大军围城](examples/guangwu-emperor/%E6%98%86%E9%98%B3%E5%9F%8E%C2%B7%E6%96%B0%E8%8E%BD%E5%A4%A7%E5%86%9B%E5%9B%B4%E5%9F%8E.jpg)

**场景资产 · 夜间突围**
![昆水河畔·十三骑突围](examples/guangwu-emperor/%E6%98%86%E6%B0%B4%E6%B2%B3%E7%95%94%C2%B7%E5%8D%81%E4%B8%89%E9%AA%91%E7%AA%81%E5%9B%B4.jpg)

**场景资产 · 长安街市**
![长安街市·执金吾仪仗](examples/guangwu-emperor/%E9%95%BF%E5%AE%89%E8%A1%97%E5%B8%82%C2%B7%E6%89%A7%E9%87%91%E5%90%BE%E4%BB%AA%E4%BB%97.jpg)

**角色入景 · 阴丽华**
![新野阴府后园·初见阴丽华](examples/guangwu-emperor/%E6%96%B0%E9%87%8E%E9%98%B4%E5%BA%9C%E5%90%8E%E5%9B%AD%C2%B7%E5%88%9D%E8%A7%81%E9%98%B4%E4%B8%BD%E5%8D%8E.jpg)

**角色四视图 · 年龄一致性**
![刘秀·帝王期](examples/guangwu-emperor/%E5%88%98%E7%A7%80-%E5%B8%9D%E7%8E%8B%E6%9C%9F.jpg)
![刘秀·书生期](examples/guangwu-emperor/%E5%88%98%E7%A7%80-%E4%B9%A6%E7%94%9F%E6%9C%9F.jpg)

### 《华佗·奇幻追星旅》

Q 版角色与场景资产，配套剧本与分镜脚本，验证脚本到视觉资产的快速落地。

![华佗封面海报](examples/hua-tuo/%E5%B0%81%E9%9D%A2%E6%B5%B7%E6%8A%A5.jpg)
![Q版华佗](examples/hua-tuo/Q%E7%89%88%E5%8D%8E%E4%BD%97.jpg)

### 提示词反推工作流

从成片反推提示词模式，沉淀哭戏、射箭、军阵、武侠感、真实感等风格模式，附 12 篇电影知识板。

![哭戏反推](examples/reverse-engineering/%E5%93%AD.jpg)

## 许可

MIT — 可自由使用、修改、分发，需保留版权声明。

## 致谢

感谢所有提示词框架的原始作者，以及在生产中反复验证这些流程的创作者。
