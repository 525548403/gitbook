# 这个 GitBook 怎么维护

这个网站由 GitHub 仓库 `525548403/gitbook` 自动部署到 GitHub Pages：文件推到仓库后，GitHub Actions 用 HonKit（GitBook 的维护版）构建并发布，不用手动上传。

## 加一章

1. 新建一个文件夹，里面放 `README.md`，比如 `notes/README.md`。
2. 在根目录 `SUMMARY.md` 里加一行：`* [标题](notes/README.md)`。
3. 提交推送，等一两分钟，网站自动更新。

## 改内容

直接改对应章节的 Markdown 文件就行。首页是根目录 `README.md`，目录是 `SUMMARY.md`，书名和语言在 `book.json`。

## 本地预览

```bash
npm install
npm run serve
```

构建产物在 `_book/`，不用提交，`.gitignore` 已经忽略了。

## 注意

仓库是公开的，网站也是公开的。不要把密码、验证码、卡号、邮箱密码之类写进任何章节。
