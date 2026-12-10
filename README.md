# 部署到 GitHub Pages（只要 1 个文件）

## 你遇到的问题

打开网址显示的是「项目介绍」文字，不是抽签页面。

原因：**GitHub Pages 打开的是 `README.md`，不是你的 `index.html`。**

常见三种情况：

1. 仓库根目录只有 README.md，没有 index.html
2. 有 index.html，但 Settings → Pages 的目录选成了 `/docs`，而 docs 里没有 index.html
3. 上传时只拖了 README.md（或拖的时候文件被改名了）

## 正确做法：只传 index.html

需要的文件只有一个：

```
index.html
```

就这一个。不要带 README.md。

---

## 方法一：网页拖拽（最简单，不需要命令行）

1. 打开 https://github.com/new
2. 仓库名填 `gift-draw`，选 **Public**，点 Create repository
3. 点页面上的 **uploading an existing file**
4. **只把 `docs/index.html` 这一个文件拖进去**（不要拖 README，不要拖整个文件夹）
5. 点 Commit changes
6. 进入 Settings → 左侧 **Pages**
7. **Source** 选 `Deploy from a branch`
8. **Branch** 选 `main`，目录选 `/ (root)`，点 Save
9. 等 1~2 分钟，刷新页面，顶部会出现网址

**你的两个网址就是：**

```
抽签页（发给大家）：  https://<你的用户名>.github.io/gift-draw/
后台（你自己的）：    https://<你的用户名>.github.io/gift-draw/?admin=1
```

> 关键：`index.html` 必须放在**仓库根目录**，不能套一层文件夹。
> 如果拖进去变成了 `gift-draw/index.html`（多一层目录），首页会 404。

---

## 方法二：命令行（更稳）

```bash
# 在一个空目录里，只要 index.html
mkdir gift-draw && cd gift-draw
cp /Users/mac/Desktop/study/gift-draw/index.html .

git init
git add index.html
git commit -m "gift draw"
git branch -M main
git remote add origin https://github.com/<你的用户名>/gift-draw.git
git push -u origin main
```

推送后同样去 Settings → Pages 设置 `main` / `/ (root)`。

---

## 验收：怎么确认传对了

打开 `https://<用户名>.github.io/gift-draw/`，应该看到：

- 深紫色背景
- 标题「交换礼物 · 惊喜抽签」
- 如果还没填名单，会先跳到「名单 · 礼物名」的后台页

**如果看到的是大段文字介绍**（README），说明 index.html 没在根目录，或者 Pages 配置指向了别的目录。

**如果看到 404**，等 2 分钟再刷；还是 404 就检查文件名是不是 `index.html`（大小写、后缀必须是 .html，不能是 .htm 或 .HTML.txt）。

---

## 为什么不用拆成多文件

`index.html` 已经是纯单文件：

- CSS 写在 `<style>` 里
- JS 写在 `<script>` 里
- 零外部依赖、零构建步骤
- 双击本地打开也能用

所以「效果不咋好」不是文件结构的问题，而是**部署时打开错了文件**。拆文件反而会让上传更容易出错。

---

## 如果以后想每人用自己的手机看

现在的结果存在**各自浏览器**里，只有一台设备串着看时结果才对。

要让每人手机各自看，需要后端（比如 Vercel + 数据库存一份结果），成本会高一个量级。真要的话再说。
