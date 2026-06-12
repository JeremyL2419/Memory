# Trace · 追忆 — Prototypes

Trace 家族记忆产品的交互 HTML 原型，可直接部署到 Vercel。

## 页面

| 路径 | 说明 |
|------|------|
| `/` | 原型导航首页 |
| `/mobile` | 移动端 App 原型 |
| `/storyteller` | 长辈讲述端（录音流程） |
| `/workspace` | 家人工作台（桌面端） |

## 本地预览

```bash
npm run dev
```

或直接用浏览器打开 `index.html`。

## 部署到 Vercel

### 方式一：Git 连接（推荐）

1. 将仓库推送到 GitHub
2. 打开 [vercel.com/new](https://vercel.com/new)，导入该仓库
3. 保持默认设置即可（Framework Preset: **Other**，无需 Build Command）
4. 点击 Deploy

### 方式二：Vercel CLI

```bash
npm i -g vercel
vercel
```

按提示完成即可。生产环境：

```bash
vercel --prod
```

## 项目结构

```
index.html          # 导航首页
mobile/index.html   # 移动端原型
storyteller/index.html
workspace/index.html
vercel.json         # Vercel 静态站点配置
package.json
```
