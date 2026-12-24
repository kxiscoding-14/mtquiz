# 大学生心理健康刷题（错题本版）

单文件静态网页，不需要后端、不需要构建。整个网站就是 `index.html` 一个文件。

## 部署到 GitHub Pages

1. 新建 GitHub 仓库（例如 `mental-health-quiz`）。
2. 把本文件夹里的 `index.html` 上传到仓库**根目录**。
3. 仓库 `Settings` → `Pages` → `Build and deployment`：
   - `Source` 选 `Deploy from a branch`
   - `Branch` 选 `main`，目录选 `/ (root)`
   - 点 `Save`
4. 等 1–3 分钟，打开：
   - 仓库名不是 `用户名.github.io` 时：`https://用户名.github.io/仓库名/`
   - 仓库名是 `用户名.github.io` 时：`https://用户名.github.io/`
5. iPhone Safari 打开后，分享 → 添加到主屏幕。

## 功能

- 402 题：单选 240、多选 69、判断 78、填空 15；简答/论述 12 题没有收录。
- 默认只做 **321 道未刷题**；第一轮已刷的 81 题在“全部”里。
- 错题自动记录在浏览器本机，顶部“错题本”可查看、只做错题、清空。
- 做题后（尤其是答错时）显示：课本/重点梳理章节出处 + 完整知识点。
- 进度、错题本都保存在浏览器 `localStorage`。

## 注意

- 本网页默认是公开网页；题库内容会随仓库公开。
- 从 Oray 换成 GitHub Pages 是换了一个域名，浏览器本机保存的旧进度、旧错题本不会自动跟过去。
- 题库和知识点已经内嵌在 `index.html` 里，不需要其他文件。
