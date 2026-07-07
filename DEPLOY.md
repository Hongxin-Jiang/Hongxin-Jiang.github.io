# 部署指南 — Hongxin Jiang 学术主页

基于 [AcadHomepage](https://github.com/RayeRen/acad-homepage.github.io) 模板，部署后访问地址：

**https://hongxin-jiang.github.io/**

## 第一步：创建 GitHub 仓库

1. 登录 GitHub，点击 **New repository**
2. 仓库名必须为：`Hongxin-Jiang.github.io`（与用户名完全一致）
3. 设为 **Public**
4. 不要勾选 "Add a README"（保持空仓库）

## 第二步：推送代码

在本目录 `acad-homepage/` 下执行：

```bash
cd acad-homepage
git init
git add .
git commit -m "Initial commit: academic homepage for Hongxin Jiang"
git branch -M main
git remote add origin https://github.com/Hongxin-Jiang/Hongxin-Jiang.github.io.git
git push -u origin main
```

## 第三步：启用 GitHub Pages

1. 打开仓库 **Settings → Pages**
2. **Build and deployment → Source** 选择 **Deploy from a branch**
3. **Branch** 选 `main`，文件夹选 `/ (root)`
4. 点击 **Save**

等待 1–3 分钟后访问：https://hongxin-jiang.github.io/

## 第四步（可选）：Google Scholar 自动更新

若你有 Google Scholar 主页：

1. 在 `_config.yml` 的 `author.googlescholar` 填入你的 Scholar URL
2. 在仓库 **Settings → Secrets → Actions** 添加 `GOOGLE_SCHOLAR_ID`
3. 在 **Actions** 标签页启用 workflows

## 注册表单填写

在 Semantic Scholar 等平台的「个人链接」中填写：

```
https://hongxin-jiang.github.io/
```

页面侧边栏和正文均包含姓名 **Hongxin Jiang** 与邮箱 **hongxinjiangcs@gmail.com**，满足身份验证要求。

## 后续更新

编辑 `_pages/about.md` 或 `_config.yml` 后：

```bash
git add .
git commit -m "Update homepage content"
git push
```
