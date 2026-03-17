# 🔧 GitHub 账号配置指南

**版本**: v1.0.0  
**创建时间**: 2026-03-17  
**用途**: 公众号运营技能中需要用到 GitHub 的功能及配置步骤

---

## 📋 需要 GitHub 的技能

根据 `skills/wechat-official/` 技能包分析，以下功能需要 GitHub 账号：

| 功能 | 用途 | 优先级 | 依赖程度 |
|------|------|--------|----------|
| **1. 文章/技能开源** | 将文章、技能发布到 GitHub，建立影响力 | 🔥 高 | 核心功能 |
| **2. 热点追踪** | 监控 GitHub Trending AI 项目 | 🔥 高 | 日常使用 |
| **3. 代码托管** | 教程中的示例代码托管 | 🔥 高 | 教程必备 |
| **4. 版本控制** | 文章版本管理、CHANGELOG | ⭐ 中 | 建议配置 |
| **5. GitHub Pages** | 文章 HTML 预览托管 | ⭐ 中 | 可选增强 |
| **6. Actions 自动化** | 自动发布、自动备份 | ⭐ 中 | 效率提升 |

---

## 🚀 配置步骤

### 前置准备

**需要的信息**:
- GitHub 用户名：`[待填写]`
- GitHub 邮箱：`[待填写]`
- 个人访问 Token (PAT)：`[待生成]`

---

### 步骤 1: 生成个人访问 Token (PAT)

**用途**: 让 OpenClaw 技能可以自动推送代码到 GitHub

**操作步骤**:

1. 登录 GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)

2. 点击 "Generate new token (classic)"

3. 填写信息:
   - **Note**: `OpenClaw-WeChat-Skill`
   - **Expiration**: `No expiration` (或 1 年)
   - **Scopes** (勾选以下权限):
     - ✅ `repo` (Full control of private repositories)
     - ✅ `workflow` (Update GitHub Action workflows)
     - ✅ `read:org` (Read org membership)
     - ✅ `gist` (Create gists)

4. 点击 "Generate token"

5. **立即复制 Token**（只显示一次！）: `ghp_xxxxxxxxxxxxxxxxxxxx`

**安全提示**:
- ⚠️ Token 只显示一次，立即复制保存
- ⚠️ 不要提交到代码库
- ⚠️ 如泄露，立即删除并重新生成

---

### 步骤 2: 配置本地 Git

```bash
# 配置 Git 用户信息
git config --global user.name "你的 GitHub 用户名"
git config --global user.email "你的 GitHub 邮箱"

# 验证配置
git config --global --list
```

---

### 步骤 3: 创建 GitHub 仓库

**仓库 1: 文章开源**
```bash
# 仓库名：wechat-articles
# 可见性：Public (开源吸引流量)
# 描述：AI 实战 Lab 公众号文章源码
# README: 勾选 "Add a README file"
# License: MIT
```

**仓库 2: 技能开源**
```bash
# 仓库名：wechat-skill
# 可见性：Public
# 描述：公众号运营技能（OpenClaw 技能包）
# README: 勾选 "Add a README file"
# License: MIT
```

**仓库 3: 示例代码**
```bash
# 仓库名：ai-workflow-examples
# 可见性：Public
# 描述：AI 工作流实战示例代码
# README: 勾选 "Add a README file"
# License: MIT
```

---

### 步骤 4: 初始化本地仓库并推送

#### 4.1 文章仓库
```bash
cd /home/admin/openclaw/workspace

# 初始化文章仓库
git init
git remote add origin https://github.com/你的用户名/wechat-articles.git

# 添加文章
git add skills/wechat-official/articles/
git add releases/

# 提交
git commit -m "initial: 公众号文章源码"

# 推送
git branch -M main
git push -u origin main
```

#### 4.2 技能仓库
```bash
cd /home/admin/openclaw/workspace

# 初始化技能仓库
git init
git remote add origin https://github.com/你的用户名/wechat-skill.git

# 添加技能
git add skills/wechat-official/

# 提交
git commit -m "initial: 公众号运营技能 v1.2.0"

# 推送
git branch -M main
git push -u origin main
```

---

### 步骤 5: 配置 GitHub Actions（可选）

**用途**: 自动发布、自动备份

**文件**: `.github/workflows/auto-publish.yml`

```yaml
name: Auto Publish Articles

on:
  push:
    paths:
      - 'releases/**'
      - 'skills/wechat-official/articles/**'

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Generate HTML Preview
        run: |
          # 将 Markdown 转换为 HTML
          # 添加到 GitHub Pages
      
      - name: Update README
        run: |
          # 自动更新文章列表
```

---

### 步骤 6: 配置 GitHub Pages（可选）

**用途**: 托管文章 HTML 预览，生成可分享链接

**操作步骤**:

1. 仓库 → Settings → Pages

2. Source 选择: `Deploy from a branch`

3. Branch 选择: `main` / `docs`

4. 保存后等待部署完成

5. 访问: `https://你的用户名.github.io/仓库名/`

---

### 步骤 7: 热点追踪配置

**用途**: 监控 GitHub Trending AI 项目

**技能文件**: `skills/wechat-official/skills/hot-topic-tracker.md`

**配置**:
```markdown
### GitHub Trending AI
- 监控频率：每天早上 7:00
- 筛选条件：24h Stars > 500
- 记录位置：memory/热点简报.md
```

**自动化脚本** (可选):
```bash
# 每天自动获取 GitHub Trending
curl -s "https://github.com/trending?since=daily&spoken_language_code=zh" | \
  grep -oP 'href="[^"]*"' | head -20
```

---

## 📁 推荐仓库结构

### wechat-articles 仓库
```
wechat-articles/
├── README.md              # 文章列表 + 公众号二维码
├── articles/
│   ├── Day1-技能开源.md
│   ├── Day2-NemoClaw 热点.md
│   └── ...
├── releases/
│   ├── 2026-03-17_Day1/
│   ├── 2026-03-17_Day2/
│   └── ...
└── assets/
    └── covers/            # 封面图归档
```

### wechat-skill 仓库
```
wechat-skill/
├── README.md              # 技能说明 + 安装指南
├── SKILL.md
├── CHANGELOG.md
├── templates/
├── workflows/
├── skills/
└── assets/
```

### ai-workflow-examples 仓库
```
ai-workflow-examples/
├── README.md              # 示例说明
├── openclaw-skills/       # OpenClaw 技能示例
├── automation/            # 自动化脚本
└── tutorials/             # 教程配套代码
```

---

## 🔐 安全最佳实践

### Token 管理
1. ✅ 使用环境变量存储 Token
   ```bash
   export GITHUB_TOKEN="ghp_xxxxxxxxxxxx"
   ```

2. ✅ 在 `.gitignore` 中排除敏感文件
   ```
   .env
   *.token
   secrets/
   ```

3. ✅ 定期轮换 Token（每 6 个月）

4. ❌ 不要硬编码 Token 到代码中

### 仓库权限
1. ✅ 文章/技能仓库设为 Public（开源引流）
2. ✅ 私人配置设为 Private
3. ✅ 启用 Branch Protection（保护 main 分支）

---

## 📊 使用场景

### 场景 1: 文章开源引流
```
1. 写完文章后推送到 GitHub
2. README 中添加公众号二维码
3. 读者通过 GitHub 发现 → 关注公众号
```

### 场景 2: 教程代码托管
```
1. 教程中的示例代码放到 ai-workflow-examples
2. 文章中附 GitHub 链接
3. 读者可以 Fork/Star/Issue 互动
```

### 场景 3: 技能开源建立影响力
```
1. 将 wechat-skill 开源
2. 其他 OpenClaw 用户可以安装使用
3. 建立个人品牌和技术影响力
```

### 场景 4: 热点追踪
```
1. 每天早上自动获取 GitHub Trending AI
2. 筛选有价值的项目
3. 转化为选题或直接写解读文章
```

---

## 🎯 配置检查清单

- [ ] GitHub 账号已注册
- [ ] PAT Token 已生成并安全保存
- [ ] Git 用户信息已配置
- [ ] wechat-articles 仓库已创建
- [ ] wechat-skill 仓库已创建
- [ ] ai-workflow-examples 仓库已创建
- [ ] 本地仓库已初始化并推送
- [ ] GitHub Pages 已配置（可选）
- [ ] GitHub Actions 已配置（可选）
- [ ] .gitignore 已配置
- [ ] Token 已添加到环境变量

---

## 📞 后续支持

**遇到问题**:
1. Token 失效 → 重新生成
2. 推送失败 → 检查网络和权限
3. Pages 不更新 → 检查 Actions 日志

**优化建议**:
- 配置 SSH Key（比 Token 更方便）
- 使用 GitHub CLI (`gh`) 简化操作
- 集成 CI/CD 自动化发布

---

**状态**: 📝 待配置  
**GitHub 用户名**: `[待填写]`  
**配置日期**: `[待填写]`
