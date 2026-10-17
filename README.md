# Kunzhi Wang 的个人主页

网站：<https://wkzcode.github.io/>

本站使用 Hexo 和仓库内的 Academia 主题，源码在 `main` 分支维护。

## 本地预览

在本仓库目录中执行：

```sh
npm ci
npm run server -- --ip 127.0.0.1 --port 4000
```

打开 <http://127.0.0.1:4000/>。按 `Ctrl+C` 停止预览。
修改站点配置或主题配置后，重启预览服务。
GitHub Actions 使用 Node.js 20；排查环境差异时可与其保持一致。

## 内容与样式入口

| 文件或目录 | 用途 |
| --- | --- |
| `source/_posts/home.md` | 首页简介、动态、论文、实习和学术服务 |
| `source/_data/theme.yml` | 导航、头像、社交链接及主题设置 |
| `source/css/override.css` | 网站定制样式 |
| `source/img/` | 头像、网站图标等图片 |
| `_config.yml` | 站点标题、网址、语言等 Hexo 设置 |
| `themes/Academia/layout/` | 页面结构和模板 |
| `.github/workflows/deploy-pages.yml` | 构建与发布流程 |

论文列表依据 [Google Scholar](https://scholar.google.com/citations?user=Pbs6x4QAAAAJ) 维护，
题名、作者顺序和发表信息可使用 DOI 与出版社记录核对。
Biography、Recent News、Internship 和 Services 目前仅保留标题，待补充真实内容。
头像及侧栏简介目前留空；补充资料后在主题配置中设置。

## 更新与发布

开始修改前，确认工作区状态并同步远程更新：

```sh
git status
git pull --ff-only
```

完成修改后，在本地构建并预览：

```sh
npm run clean
npm run build
npm run server -- --ip 127.0.0.1 --port 4000
```

确认页面后，选择要提交的源码文件，提交并推送到 `main`。
GitHub Actions 的 `Deploy Pages` 工作流会自动构建和发布；
可在仓库 Actions 页面查看发布结果。

`public/`、`node_modules/` 和 `db.json` 是本地产物，已由 `.gitignore` 排除。
当前未配置 Hexo deploy，发布使用 GitHub Actions。
