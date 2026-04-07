# OmniVoice - 多语言语音克隆Web界面

🎙️ 小米k2-fsa团队开源的多语言语音克隆TTS系统

## 🌟 功能特点

- 🎤 **语音克隆** - 从参考音频克隆声音
- 🎨 **语音设计** - 创建自定义声音
- 🌐 **多语言支持** - 支持 600+ 种语言
- ⚡ **极速推理** - 0.8B 参数，推理速度达实时 40 倍

## 📁 文件说明

| 文件 | 说明 |
|------|------|
| `index.html` | 首页入口 |
| `omnivoice.html` | 完整 Web 界面（官方版） |
| `omnivoice-mirror.html` | HF-Mirror 镜像加速版 |
| `omnivoice-spaces.html` | HuggingFace Spaces 集成版 |

## 🚀 部署指南

### 方式一：GitHub Pages（推荐）

1. 创建新仓库：`https://github.com/new`
   - 仓库名：`omnivoice-web`（或其他名称）
   - 设为 **Public**
   - 不要初始化 README

2. 上传所有 HTML 文件

3. 启用 GitHub Pages：
   - 进入仓库 **Settings** → **Pages**
   - Source 选择 `main` 分支和 `/ (root)`
   - 点击 **Save**

4. 等待 1-2 分钟，你的网站就上线了！
   - 访问：`https://你的用户名.github.io/omnivoice-web/`

### 方式二：Vercel（无需配置）

1. 访问 https://vercel.com
2. 用 GitHub 登录
3. 点击 "New Project" → "Import Git Repository"
4. 选择你的仓库
5. 直接 Deploy！

### 方式三：Netlify（拖拽部署）

1. 访问 https://app.netlify.com/drop
2. 直接拖拽文件夹到页面
3. 完成！获得一个临时链接

## 📝 使用说明

1. 打开 HTML 文件
2. 输入 HuggingFace API Token
3. 输入要合成的文本
4. 点击生成

### 获取 API Token

- https://hf-mirror.com/settings/tokens
- https://huggingface.co/settings/tokens

## 🔗 相关资源

- 🤗 **GitHub**: https://github.com/k2-fsa/OmniVoice
- 🤗 **模型**: https://huggingface.co/k2-fsa/OmniVoice
- 🌐 **在线 Demo**: https://huggingface.co/spaces/k2-fsa/OmniVoice
- 📄 **论文**: https://arxiv.org/abs/2604.00688

## 📜 许可证

本项目基于 Apache 2.0 许可证开源。
