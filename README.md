# 🎬 Jianying Video Gen - 剪映视频生成

自动化操作剪映小云雀(xyq.jianying.com)，使用 Seedance 2.0 模型批量生成 AI 视频。

## 功能

- 🎥 文生视频 (T2V) - 输入文字描述，自动生成视频
- 🖼️ 图生视频 (I2V) - 上传参考图片，让图片动起来
- 🔄 参考视频生成 (V2V) - 上传参考视频，生成风格转换视频
- 📥 自动下载 - 通过 CDN 链接直接下载视频
- 🔐 Cookie 登录 - 免密登录

## 安装

```bash
pip install playwright
playwright install chromium

npx skills add https://github.com/cclank/lanshu-waytovideo
```

## 使用

### 准备 Cookies
1. 在浏览器中登录 [xyq.jianying.com](https://xyq.jianying.com)
2. 使用 EditThisCookie 导出 cookies
3. 保存为 `cookies.json`

### 命令行
```bash
# 文生视频
python3 scripts/jianying_worker.py \
  --prompt "巨龙从火山口腾空而起，熔岩四溅" \
  --duration 10s \
  --model "Seedance 2.0"

# 图生视频
python3 scripts/jianying_worker.py \
  --ref-image ./image.png \
  --prompt "让图片动起来" \
  --duration 10s
```

### OpenClaw 中使用
> "帮我生成一段赛博朋克风格的视频，10秒横屏。"

Agent 会自动完成所有操作并交付 MP4 文件。

## 文档

详细文档见 [skill.md](skill.md)

## 来源

https://github.com/cclank/lanshu-waytovideo
