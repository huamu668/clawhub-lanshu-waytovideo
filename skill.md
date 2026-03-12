---
name: lanshu-waytovideo
description: 剪映视频生成 AI Agent Skill - 自动化操作剪映小云雀(xyq.jianying.com)，使用 Seedance 2.0 模型批量生成 AI 视频。支持文生视频(T2V)、图生视频(I2V)、参考视频生成(V2V)，自动下载生成的视频。
metadata:
  version: "1.0.0"
  engine: jianying
  model: Seedance 2.0
  features:
    - t2v
    - i2v
    - v2v
---

# 🎬 Jianying Video Gen - 剪映视频生成 AI Agent Skill

主打 AI Agent 自动化操作 **剪映小云雀 (xyq.jianying.com)**，使用 **Seedance 2.0** 模型批量生成 AI 视频。

## ✨ 功能特性

| 功能 | 描述 |
|------|------|
| 🎥 **文生视频 (T2V)** | 输入文字描述，自动生成视频 |
| 🖼️ **图生视频 (I2V)** | 上传参考图片 + 文字描述，让图片动起来 |
| 🔄 **参考视频生成 (V2V)** | 上传参考视频 + 风格描述，生成风格转换视频 |
| 📥 **自动下载** | 通过 thread_id 详情页提取 CDN 链接，curl 直接下载 |
| 🔐 **Cookie 登录** | 免密登录，支持自定义 cookies 路径 |
| 🧪 **Dry-Run 调试** | 填写表单但不提交，生成截图供检查 |
| 🤖 **AI Agent Skill** | 标准 Skill 格式，完美兼容 OpenClaw、Claude Code 等 Agent 框架 |

## 🚀 快速开始

### 1. 准备 Cookies

由于剪映网页版需要登录，你需要先在本地浏览器获取登录状态：

1. 在浏览器中登录 [xyq.jianying.com](https://xyq.jianying.com)
2. 使用 [EditThisCookie](https://chrome.google.com/webstore/detail/editthiscookie) 等扩展导出 cookies
3. 将文件保存为 `cookies.json` 放置在 Agent 运行目录下

**cookies.json 格式示例**：

```json
[
  {
    "name": "session_id",
    "value": "your-session-id",
    "domain": ".jianying.com"
  },
  {
    "name": "user_id",
    "value": "your-user-id",
    "domain": ".jianying.com"
  }
]
```

### 2. 安装依赖

```bash
pip install playwright
playwright install chromium
```

### 3. 作为 AI Agent Skill 安装

#### 标准安装：

```bash
npx skills add https://github.com/cclank/lanshu-waytovideo --skill jianying-video-gen
```

#### OpenClaw 安装：

在对话中：

> "请帮我安装该 skill：https://github.com/cclank/lanshu-waytovideo/tree/main/jianying-video-gen ，并指导我进行初始化配置"

### 4. 开始自动生成

安装完成后，向 Agent 下达自然语言指令：

> "帮我生成一段赛博朋克风格的视频，10秒横屏。"

Agent 会自动：
1. 分析意图
2. 命中 `jianying-video-gen` 技能
3. 隐式调用后台脚本与 Playwright 操作
4. 交付已下载好的 MP4 文件

## 💻 命令行手动调用

### ▶️ 文生视频 (T2V)

```bash
python3 jianying-video-gen/scripts/jianying_worker.py \
  --prompt "巨龙从火山口腾空而起，熔岩四溅，电影级航拍" \
  --duration 10s \
  --model "Seedance 2.0"
```

### 🖼️ 图生视频 (I2V)

```bash
python3 jianying-video-gen/scripts/jianying_worker.py \
  --ref-image ./test_image.png \
  --prompt "将这张图片变成动画，镜头从左向右缓慢平移" \
  --duration 10s \
  --model "Seedance 2.0 Fast"
```

### 🔄 参考视频生成 (V2V)

```bash
python3 jianying-video-gen/scripts/jianying_worker.py \
  --ref-video ./reference.mp4 \
  --prompt "画风改成宫崎骏风格，其他不变" \
  --duration 10s \
  --model "Seedance 2.0"
```

## 📋 参数说明

| 参数 | 默认值 | 可选值 | 说明 |
|:-----|:-------|:-------|:-----|
| `--prompt` | `"一个美女在跳舞"` | 任意文本 | 视频描述 (必填) |
| `--duration` | `10s` | `5s` `10s` `15s` | 视频时长 |
| `--ratio` | `横屏` | `横屏` `竖屏` `方屏` | 画面比例 |
| `--model` | `Seedance 2.0` | `Seedance 2.0` `Seedance 2.0 Fast` | 模型选择 |
| `--ref-image` | — | 本地图片文件路径 | 参考图片 (I2V 模式) |
| `--ref-video` | — | 本地视频文件路径 | 参考视频 (V2V 模式) |
| `--cookies` | `cookies.json` | 文件路径 | 登录凭证路径 |
| `--output-dir` | `.` | 目录路径 | 视频输出目录 |
| `--dry-run` | `false` | — | 仅填表不提交 |

## 💰 模型与积分

| 模型 | 积分/秒 | 5s | 10s | 15s | 推荐场景 |
|:-----|:--------|:----|:-----|:-----|:---------|
| **Seedance 2.0 Fast** | 3 | 15 | 30 | 45 | 测试、快速预览 |
| **Seedance 2.0** | 5 | 25 | 50 | 75 | 正式出片 |

## ⚙️ 自动化流程

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ 🔐 Cookie登录 │ -> │ 📝 新建项目  │ -> │ 🎬 沉浸式短片│
└─────────────┘    └─────────────┘    └─────────────┘
                                              |
                                              v
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ 📥 curl下载  │ <- │ ⏳ 轮询视频  │ <- │ 📄 详情页   │
│   MP4        │    │              │    │             │
└─────────────┘    └─────────────┘    └─────────────┘
       ^                                      |
       └──────────────────────────────────────┘
                   🎯 拦截 thread_id
```

## 🎨 提示词示例

### 🎬 运动 & 动作

```
一位武术大师在雨中练太极，慢动作，水滴飞溅，电影级光影
三个街舞少年在霓虹灯下的篮球场battle，地面反光，烟雾弥漫
```

### 🌊 自然 & 特效

```
一朵玫瑰从花苞到盛开的延时摄影，露珠滚落花瓣，背景虚化，4K微距
巨龙从火山口腾空而起，熔岩四溅，暴风雨中闪电照亮整个天空，电影级航拍
```

### 🔥 风格化 & 超现实

```
赛博朋克风格的长安城，飞行汽车穿梭在霓虹灯笼之间，古代宫殿与全息投影交融
一座中国古城从海底缓缓升起，鲸鱼在宫殿之间游过，阳光穿透海水照亮金色琉璃瓦
```

### 🔄 V2V 风格转换

```
参考视频，画风改成宫崎骏风格的画风，其他不变
赛博朋克风格，霓虹灯光照射下的机械舞者，金属质感皮肤
三只穿着华丽晚礼服的猫咪在舞会上优雅起舞，迪士尼动画风格
```

## 📁 项目结构

```
lanshu-waytovideo/
├── cookies.json                    # 登录凭证 (需自行导出，勿提交)
├── README.md                       # 使用说明
└── jianying-video-gen/             # AI Agent Skill 主目录
    ├── SKILL.md                    # Agent 识别用的技能说明文档
    ├── requirements.txt            # Python 依赖
    ├── scripts/
    │   └── jianying_worker.py      # 核心自动化脚本
    └── docs/
        └── examples.md             # 更多示例
```

## 🔧 环境要求

- Python 3.9+
- Playwright
- Chromium 浏览器
- 剪映小云雀账号（需提前充值积分）

## 📝 在 OpenClaw 中使用

### 安装

```bash
npx skills add https://github.com/cclank/lanshu-waytovideo
```

### 使用示例

在 OpenClaw 对话中：

> "帮我生成一个赛博朋克风格的 10 秒视频，描述是未来城市夜景"

Agent 会自动：
1. 调用 `jianying_worker.py`
2. 选择文生视频模式
3. 设置 10 秒时长
4. 提交生成任务
5. 等待生成完成
6. 自动下载视频

> "把这张图片变成动画，让风吹动头发"

Agent 会自动：
1. 识别为图生视频模式
2. 上传参考图片
3. 添加动画描述
4. 生成并下载

## ⚠️ 注意事项

1. **Cookies 有效期**：定期更新 cookies.json 文件
2. **积分余额**：确保剪映账号有足够积分
3. **生成时间**：视频生成需要时间，请耐心等待
4. **网络稳定**：保持网络连接稳定
5. **文件路径**：使用绝对路径避免错误

## 🔗 相关链接

- GitHub: https://github.com/cclank/lanshu-waytovideo
- 剪映小云雀: https://xyq.jianying.com
- Playwright: https://playwright.dev

## 💡 使用场景

1. **内容创作**：批量生成短视频素材
2. **广告制作**：快速生成产品展示视频
3. **社交媒体**：为小红书、抖音生成内容
4. **原型设计**：快速验证视频创意
5. **自动化工作流**：集成到 CI/CD 流程

---

*Jianying Video Gen - 让 AI 为你制作视频* 🎬
