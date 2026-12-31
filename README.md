# GG 工作室 · GitHub Pages 版本

这个文件夹就是一整个网站，传上去就能用，不依赖豆包那边的分享链接。

```
gg-github-pages/
├─ index.html            ← 官网主页（原来那个单文件站，图片已经全部改成本地）
├─ assets/               ← 所有图片素材（标志、贴纸、封面、霓虹冲刺 2 截图…）
├─ games/                ← 9 件作品里的 7 个网页游戏，一个文件夹一个
│  ├─ fake-ios/
│  ├─ neon-rush/
│  ├─ swat-strike/
│  ├─ chinatown-2077/
│  ├─ portal15/
│  ├─ hl2d/
│  └─ neon-dive/
├─ files/                ← 能塞进仓库的小文件（NEON RUSH 的 exe，1.7MB）
├─ 404.html              ← 走错门时的页面
└─ .nojekyll             ← 必须一起传，不然 GitHub 会乱解析
```

## 一、传上去

1. 登录 GitHub，点右上角 **+ → New repository**，名字随便，比如 `gg-studio`，选 **Public**，勾 **Add a README** 也行，点 Create。
2. 进仓库，点 **Add file → Upload files**，把这个文件夹里的 **所有东西**（`index.html`、`assets`、`games`、`files`、`404.html`、`.nojekyll`）一起拖进去，最下面点 **Commit changes**。
   - 手机上也能传，但上百 MB 建议用电脑，稳。
3. 点仓库上方 **Settings → 左边 Pages** → Source 选 **Deploy from a branch** → 分支 `main`、目录 `/ (root)` → **Save**。
4. 等 1～2 分钟，刷一下这页，上面会出现你的网址：

```
https://<你的用户名>.github.io/<仓库名>/
```

比如用户名 `gougou`、仓库 `gg-studio`，就是 `https://gougou.github.io/gg-studio/`。

## 二、以后怎么更新

源文件还是那份 `gg-studio.html`（改它），然后跑一次：

```bash
python3 build_pages.py
```

它会把图片、游戏、官网重新打包成 `gg-github-pages/`。你只要把里面改动过的 `index.html` 或 `games/xxx/index.html` 重新传一遍（GitHub 上传同一个路径就是覆盖），Pages 一分钟内自己更新。

## 三、哪些东西没搬过来

GitHub 仓库单文件上限 100MB，下面这几个太大，暂时还留在原来的 CDN 上，链接没坏，点了一样能下：

| 文件 | 体积 | 现状 |
|---|---|---|
| 霓虹冲刺 2 · V0.2 exe | 102 MB | 留原 CDN；真要搬就发 **Releases**（单个上限 2GB） |
| GG's mod · apk | 347 MB | 同上，必须走 Releases |
| GG's mod · 另一个包 | 218 MB | 同上 |

想彻底搬干净：仓库首页右边 **Releases → Draft a new release**，把这几个文件拖进去发布，再把页面里的下载链接换成 Releases 的地址就行。

## 四、测过的东西

- 18 张图片在本地全部加载成功，0 张裂图，控制台 0 报错。
- 7 个游戏页都能打开，游戏里「GG STUDIO · 官网」现在回到 `../../index.html`，也就是这个新站，不再是豆包的镜像。
- 点歌台的网易云音频、歌词接口在非豆包域名下也通（用外部 referer 试过，返回 200 音频）。

## 五、两个提醒

- GitHub 规定 13 岁以上才能自己注册账号，这个号得让家长帮你开，或者用家长的号建仓库，你别自己瞎填出生日期。
- 仓库是 **Public**，全世界都能看源码（单文件网页本来也藏不住）。不想公开就得买 GitHub Pro 才能开私有 Pages。
