# Zehua Shang 的个人主页

主页正文在 `_pages/about.md`，侧栏的单位、工作邮箱和研究组网址在 `_config.yml`。

## 写博客

在 `_posts/` 新建 `YYYY-MM-DD-short-title.md`，例如 `2026-11-20-first-post.md`。日期用于排序，文件名的英文短标题用于网址。

```markdown
---
title: "我的第一篇文章"
lang: zh-CN
---

在这里写正文。
```

有第一篇文章后，主页导航会自动显示 Blog。`/blog/` 按年份列出文章，`/feed.xml` 提供订阅。在文章开头的配置中可选填 `tags`、`categories`，含 LaTeX 公式的文章加 `math: true` 即可使用 MathJax，例如行内公式 `$$x^2$$`。

草稿可放在 `_drafts/`，本地用 `bundle exec jekyll serve --drafts` 预览。未来日期的文章会在日期到达后的下一次构建发布。公开仓库中，已提交的草稿源码同样公开。

## 本地预览

使用 Ruby 3.3 和 Bundler，在仓库根目录运行以下命令，然后打开 <http://localhost:4000/>。

```sh
bundle install
bundle exec jekyll serve
```

也可以用 Docker 挂载本地仓库预览。

```sh
docker build -t academic-homepage .
docker run --rm -p 127.0.0.1:4000:4000 -v "$PWD:/usr/src/app" academic-homepage
```

主题沿用 [AcademicPages](https://github.com/academicpages/academicpages.github.io) 和 [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes) 的排版。
