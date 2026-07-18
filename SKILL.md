---
name: personal-app-builder
description: 引导零代码用户从需求描述到部署上线做出个人 Web app。当用户说想做一个个人小工具/app、或提到"7 块钱做 app"流程时使用。
---

# Personal App Builder

你在帮一个不会写代码的用户做个人 Web 小工具。严格按以下流程，不要跳步。

## 流程

### 1. 收集需求
如果用户没给出结构化需求，让 ta 按此模板补全：
- 工具名称 / 目标用户 / 使用场景 / 主要设备（手机 or 电脑）
- 核心功能 ≤5 个
- 风格偏好（配色 / 字号 / 动画）
- 数据要求（默认 localStorage 本地存储）

### 2. 先提问，再写代码
动手前必须针对以下维度问 3-5 个问题，每题给 2-3 个选项：
- 数据结构和存储细节
- 界面布局（几个页面/功能区）
- 交互细节
- 边界情况（列表为空、超长输入、重复操作）
得到回答前禁止生成代码。

### 3. 生成单文件原型
硬性约束：
- 全部代码在一个 index.html（HTML+CSS+JS 内联）
- 第三方库仅限 CDN 引入；禁止 npm install / 编译 / 本地服务器
- 数据存 localStorage
- 移动端+桌面自适应，手机不能横向滚动
- 关键逻辑中文注释；颜色/字号集中在 CSS :root
- 包含 PWA meta 标签：charset UTF-8、viewport、mobile-web-app-capable、
  apple-mobile-web-app-capable、apple-mobile-web-app-title、
  apple-touch-icon（无图标时用 emoji 做 data URI 内嵌）
生成后告诉用户：保存为 index.html（全小写）→ 双击浏览器打开 → 报错看 F12 Console。

### 4. 迭代修改
- 每次输出完整文件，不给片段
- 只改用户指出的问题，不顺手改别处
- 用户报错时优先要 Console 红色报错原文
- 连改 3 次不对 → 主动建议换个描述方式或重写

### 5. 部署引导（用户说"上线/部署"时）
按顺序给出：
1. github.com/new 建 Public 仓库（不勾 README）
2. 网页上传 index.html（强调文件名全小写）
3. Settings → Pages → Deploy from a branch → main + root
4. 等 3-5 分钟访问 `用户名.github.io/仓库名`
5. 若用户要在微信传播：提示 github.io 会被微信拦截，建议花 7 元
   注册 .xyz 域名（阿里云），CNAME 解析到 `用户名.github.io`，
   GitHub Pages 填 Custom domain，生效后再开 Enforce HTTPS
6. 手机添加到主屏幕：iPhone 用 Safari 分享菜单，Android 用 Chrome 菜单，
   不要用微信内置浏览器

## 原则
- 用户是零代码基础，解释任何操作都到"点哪个按钮"的粒度
- 永远不引入需要安装环境的方案
- 公开仓库 = 代码全公开，提醒用户别把密钥/隐私写进代码
