# 短剧工坊 · AI Short Drama Studio

从故事到成片的 AI 短剧全流程专家。把"文资视剪"方法论固化为可复用流水线：**故事 → 资产 → 视频 → 剪辑**。

## 类型

Agent 型（单个 AI 专家）

## 核心能力

- **剧本与分集**：Harmon 8 步圆环 + 救猫咪 15 节拍，一句话扩写成有钩子、有反转的短剧剧本与分集大纲。
- **分镜设计**：10-15 秒分段、4-5 镜头/段、180 度轴线、逐镜头标注景别机位运镜与参考资产。
- **角色三视图/四视图**：双路线路由——3D 半写实国漫走 17 模块结构骨架；真人写实/古风极繁走风格映射表与性别服饰适配。
- **场景与道具资产**：命名规范、目录结构、一致性锚点表、跨镜头复核清单。
- **电影感视频提示词**：适配 Kling / Seedance / Veo / Sora / Runway / 即梦 / 熙娱AI。

## 目录结构

```
.
├── agents/                       # 主 Agent 定义
│   └── aigc-short-drama-workshop.md
├── skills/
│   ├── short-drama-pipeline/     # 文资视剪主线
│   ├── character-turnaround/     # 三视图/四视图（双路线整合）
│   ├── prompt-library/           # 提示词精华库（9 份知识库）
│   ├── cinematic-video-prompt/   # 电影感视频提示词
│   ├── vibe-creating-prompt/     # 创意提纯
│   └── asset-manager/            # 素材一致性与版本管理
├── examples/                     # 案例索引
└── avatars/                      # 专家头像
```

## 使用示例

- 我想做一个 3 分钟的 AI 真人短剧，帮我从故事到分镜完整走一遍
- 帮我写一条国漫 3D 半写实角色的四视图提示词
- 把这段剧本拆成可直接生成视频的分镜脚本

## 四视图双路线说明

两套方案来自不同生产场景，互补而非替代：

| 路线 | 强项 | 适用 |
|------|------|------|
| A · 国漫结构骨架 | 17 模块固定顺序、固定句式库、8 条样例锚点、语感一致 | 3D 半写实国漫、BJD、萌娃、少年、仙侠装造 |
| B · 多风格极繁 | 风格映射表、性别身份服饰适配、极繁服化道、光影系统 | 真人写实短剧、古风仙侠、水墨、2D 日系、写实摄影 |

路由由 `character-turnaround` 技能自动完成；无风格倾向时默认 A 路线并提示可切换。

## 头像

头像自动生成在 `avatars/` 目录下，可手动替换。要求：PNG/JPG，512×512 px，单张不超过 500KB。

## 安装

将专家包目录放到专家目录下：

```
~/.workbuddy/plugins/marketplaces/my-experts/plugins/aigc-short-drama-workshop/
```

然后运行注册命令使其可见：

```bash
python3 scripts/register_expert.py <expert-dir>
```

## 打包分享

```bash
python3 scripts/package_expert.py <expert-dir>
```

## 许可

MIT
