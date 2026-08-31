# Seedance 日本 TikTok 营销视频 Skill

这是一个用于 Codex 的 Skill：根据产品名和产品图，生成适用于 Seedance 2.0 的日本 TikTok 原生 UGC 带货视频方案。

它适合：

- 日本 TikTok Shop 商品视频前期策划
- 产品图或九宫格多视角产品板的图生视频准备
- 15 秒 UGC 分镜、英文画面提示词和日语口播
- 需要保持商品外观连续性的 Seedance 2.0 工作流

## 核心特点

### 先确认，再生成

Skill 收到产品名和产品图后，会先复述图片识别结果，标出不确定信息，并请用户确认。确认前不会生成正式拆解或脚本。

为了保持产品一致性，建议先准备一张九宫格多视角产品板，最好包含：

正面、背面、左右侧、顶部、45 度角、核心细节、包装和手持比例。九个格子必须是同一款 SKU。

### 产品板与故事版分工

- 产品板锁定商品身份：外形、颜色、比例、材质、Logo、按钮、接口、包装和配件。
- 故事版锁定叙事状态：人物或手部、地点、机位、光线、道具位置、使用动作和结果状态。

内部会把故事组织为连续链路：

`hook → 冲突/痛点 → 产品自然进入 → 卖点证明 → 结果与 payoff/CTA`

默认不自动生成产品图、故事版图片或关键词包。只有用户明确要求时，才生成或替换图片；已确认的故事版会成为后续视频提示词的视觉真值。

### 固定 15 秒结构

输出采用连续的两段时间轴：

- `0.0s–7.0s`：冲突爆发与痛点引入
- `7.0s–15.0s`：反转展示、产品证明与紧迫 CTA

默认画幅为 `9:16 vertical`。每段最多安排三个清晰节拍，每个节拍只承担一个主要动作。

## 视觉硬规则

两段 Seedance 英文画面提示词都会要求：

- `first-person POV` 或 `objective third-person view`
- `handheld smartphone footage`
- `natural lighting`
- `authentic UGC`
- `non-advertising feel`
- `4K high definition`
- `realistic textures`

并明确禁止：

- 镜子自拍、镜面拍摄或镜中出现拍摄者
- 字幕、横幅、漂浮文字、贴纸、水印和图形特效
- 合成购物界面、价格 UI、按钮或弹窗
- 产品变形、变色、Logo 改变或凭空增加配件
- 棚拍广告感、完美 packshot、塑料皮肤和不可能的产品效果

## 输出内容

确认后默认输出两大部分：

### 一、产品多维度爆款拆解

- 目标人群
- 抓马痛点
- 核心卖点
- 营销钩子及事实依据

### 二、Seedance 2.0 剧情分镜脚本

每段包含：

- 可直接复制的英文画面提示词
- 按镜头距离、机位、人物/手部和产品动作编排的画面动作
- 自然的日本 TikTok 日语台词
- 中文意译

价格漏洞、官方标错价、限量清仓、马上断货等说法，只有在用户提供依据时才会作为事实写入；没有依据时使用不虚构具体数字的主观或条件式表达。

## 使用方式

将 Skill 安装到 Codex 的 Skills 目录后，可使用类似请求：

```text
使用 $seedance-jp-tiktok-video。
产品名：便携式迷你加湿器
我已上传产品图，请先确认你识别到的产品信息，再生成日本 TikTok 的 15 秒 Seedance 2.0 脚本。
```

确认阶段可以回复：

```text
确认生成脚本
```

如果识别有误，直接说明需要更正的产品信息；如果想先做多视角参考图，可以回复：

```text
先生成产品板
```

## 仓库结构

```text
seedance-jp-tiktok-video/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── README.md
```

仓库地址：[github.com/boxfoonk/seedance-jp-tiktok-video](https://github.com/boxfoonk/seedance-jp-tiktok-video)
