# 最简单网页部署流程

本项目只有一个 `index.html` 文件，属于静态网页。当前 GitHub 仓库是：

```text
https://github.com/GH17784048421/my-first-page.git
```

最推荐的上线方式是 GitHub Pages，因为你已经有 GitHub 仓库。也可以使用 Netlify Drop 或 Vercel。

## 方式一：Netlify Drop，最快

1. 打开 https://app.netlify.com/drop
2. 登录或注册 Netlify 账号。
3. 把整个项目文件夹拖到页面里的上传区域。
4. 等待几十秒，Netlify 会生成一个公开网址，例如 `https://xxxx.netlify.app`。
5. 打开生成的网址，看到网页就表示部署成功。

更新网页时，修改本地 `index.html`，然后重新拖拽上传一次即可。

## 方式二：GitHub Pages，适合长期维护

1. 安装 Git：https://git-scm.com/downloads
2. 注册或登录 GitHub：https://github.com
3. 在 GitHub 新建一个仓库，例如 `my-first-page`。你现在已经有这个仓库，可以直接使用。
4. 在本项目目录执行：

```bash
git init
git add .
git commit -m "Create first page"
git branch -M main
git remote add origin https://github.com/GH17784048421/my-first-page.git
git push -u origin main
```

5. 进入 GitHub 仓库页面，打开 `Settings` -> `Pages`。
6. 在 `Build and deployment` 里选择 `Deploy from a branch`。
7. `Branch` 选择 `main`，目录选择 `/ (root)`，点击 `Save`。
8. 等待 1 到 3 分钟，GitHub 会生成访问地址，通常是：

```text
https://gh17784048421.github.io/my-first-page/
```

以后更新时：

```bash
git add .
git commit -m "Update page"
git push
```

如果当前终端推送 GitHub 时出现 `Connection was reset`，说明是网络链路问题。可以换网络、打开代理，或直接在 GitHub 仓库页面点击 `Add file` -> `Upload files`，上传 `.gitignore`、`DEPLOY.md`、`index.html` 这三个文件后再开启 Pages。

## 方式三：Vercel，适合以后扩展成前端项目

1. 打开 https://vercel.com
2. 登录或注册账号。
3. 点击 `Add New...` -> `Project`。
4. 导入 GitHub 仓库，或者通过 Vercel CLI 部署。
5. 如果使用 CLI，先安装 Node.js：https://nodejs.org
6. 在项目目录执行：

```bash
npx vercel
```

7. 按提示登录并确认项目设置。
8. 需要发布正式网址时执行：

```bash
npx vercel --prod
```

## 本地预览

直接双击 `index.html` 就能在浏览器打开。也可以在项目目录启动一个本地服务器：

```bash
npx serve .
```

然后访问命令行显示的本地地址。

## 官方文档

- Netlify Drop：https://docs.netlify.com/start/choose-your-path/
- GitHub Pages：https://docs.github.com/pages/quickstart
- Vercel CLI：https://vercel.com/docs/cli
