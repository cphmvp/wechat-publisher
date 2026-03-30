# 📱 微信公众号发布助手

自动化发布内容到微信公众号的助手工具，支持图文排版、定时发布、素材管理等功能。

## 🎯 功能特点

- **自动排版**: 将 Markdown 转换为微信公众号友好的 HTML 格式
- **图文发布**: 一键发布图文消息到公众号
- **素材管理**: 自动上传图片到微信素材库
- **定时任务**: 支持定时群发消息
- **多账号支持**: 可配置多个公众号

## 🚀 快速开始

### 1. 克隆项目

```bash
git clone https://github.com/cphmvp/wechat-publisher.git
cd wechat-publisher
```

### 2. 安装依赖

```bash
# 需要 Python 3.9+ 和 Chrome/Chromium
pip install -r requirements.txt

# 安装 Playwright (浏览器自动化)
playwright install
```

### 3. 配置账号

```bash
# 复制配置模板
cp .env.example .env

# 编辑 .env 文件，填入公众号配置
# 需要：公众号账号、密码、CDP 端口
```

### 4. 运行发布

```bash
# 手动发布
python publish.py --content ./content/day1.md

# 定时发布
python scheduler.py
```

## 📁 目录结构

```
wechat-publisher/
├── content/           # 发布内容 (Markdown 格式)
├── images/            # 配图目录
├── templates/         # HTML 模板
├── publish.py         # 发布脚本
├── scheduler.py       # 定时任务
├── browser_profile.py # 浏览器配置
├── requirements.txt   # Python 依赖
├── .env.example       # 配置模板
└── README.md          # 本文件
```

## 📝 内容格式示例

```markdown
【标题】AI 助理帮你赚钱的 5 个技巧

正文内容... (纯文本，不用 Markdown)

✅ 技巧 1
✅ 技巧 2
✅ 技巧 3

👉 关注我，获取更多干货！
```

## ⚙️ 配置说明

| 配置项 | 说明 | 默认值 |
|--------|------|--------|
| `MP_EMAIL` | 公众号账号 (邮箱) | 必填 |
| `MP_PASSWORD` | 公众号密码 | 必填 |
| `CDP_PORT` | Chrome CDP 端口 | `18801` |
| `BROWSER_PROFILE` | 浏览器 Profile 名称 | `wechat-official` |

## 🔧 常见问题

### Q: 如何获取 CDP 端口？
A: 启动 Chrome 时添加参数 `--remote-debugging-port=18801`，然后在 `publish.py` 中连接。

### Q: 排版格式乱了怎么办？
A: 微信公众号不支持 Markdown，需在 `content/` 中使用纯文本 + emoji 排版。

### Q: 可以预览吗？
A: 可以，运行 `python publish.py --preview` 会在浏览器打开预览。

## 📊 发布记录

已发布系列内容：
- Day1: 164 阅读
- Day2-4: 系列持续更新中

## 📄 许可证

MIT License

## 👤 作者

老板的 AI 助理 - 龙虾姑娘 🦞

---

**最后更新**: 2026-03-30
