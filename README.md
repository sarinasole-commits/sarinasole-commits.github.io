# sarinasole-commits.github.io

个人小站，GitHub Pages 托管，地址：https://sarinasole-commits.github.io/

## 结构

| 路径 | 内容 |
| --- | --- |
| `/` | 首页导航 |
| `/puzzle/` | 拼图小游戏（上传照片生成打散拼图） |
| `/2048/` | 2048 小游戏 |
| `/tutorial/` | Muse 新手教程（阅读优化与内容补充版） |
| `/404.html` | 404 页（`noindex`，不进搜索引擎索引） |
| `/robots.txt` | 爬虫规则，指向 sitemap |
| `/sitemap.xml` | 站点地图（4 个内容页） |
| `/favicon.svg` | 站点图标（各页以 `<link rel="icon">` 引用，同时作 `og:image`） |

## 约定

- 全部单文件页面，无外部依赖（无 Google Fonts、无外部脚本），国内网络和微信内均可打开。
- 新增页面时在对应目录下放 `index.html`，并在首页导航里加一卡。

## 发布流程


1. 改本地源 `~/workspace/gh-pages-site/`（只放公开内容，不放私人文件/凭据）。
2. 同步推送到 GitHub 仓库 `sarinasole-commits/sarinasole-commits.github.io` 的 `main` 分支（GitHub Pages 自动部署，Deploy from a branch）。
3. 更新 `sitemap.xml` 里改动页的 `<lastmod>` 为发布日期。
4. 验证：逐页打开线上地址确认 200，`favicon.svg` 200，新内容已在线上 HTML 中出现；本地与线上内容一致后再算发布完成。
