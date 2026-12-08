# flyricの小破站

这里是 **flyric** 的个人小站源码仓库，线上地址：[flyric.github.io](https://flyric.github.io)。

用来记录学习、思考与折腾的日常，内容慢慢积累，更新节奏不固定。

## 找到我

- 博客：[flyric.github.io](https://flyric.github.io)
- GitHub：[github.com/flyric](https://github.com/flyric)
- B站：[space.bilibili.com/1372646703](https://space.bilibili.com/1372646703)

## 技术栈

本站基于 [Astro](https://astro.build) 构建，主题使用 [Fuwari](https://github.com/saicaca/fuwari)，以简洁、快速和良好的阅读体验为目标。

## 本地开发

```bash
pnpm install     # 安装依赖
pnpm dev         # 本地预览
pnpm build       # 构建产物
```

推送到 `main` 分支后，GitHub Actions 会自动构建并部署到 GitHub Pages。

## 内容在哪里改

- 站点标题、头像、横幅、社交链接：`src/config.ts`
- 文章：`src/content/posts/`（Markdown，frontmatter 含 title / published / tags / category）
- 关于页：`src/content/spec/about.md`

## 许可

主题 Fuwari 以 MIT 许可发布（见 `LICENSE`，版权归原作者 saicaca 所有）；本站原创内容归 flyric 所有。