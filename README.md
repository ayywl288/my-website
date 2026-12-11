# 啊咿呀哇嘞 · 个人网站

静态网站，不需要构建、安装依赖或启动后端。

**在线预览：** [主站 · ayywl.top](https://ayywl.top/) ｜ [副站 · Cloudflare](https://ayywl.ayywl2828.workers.dev/)

- `index.html`：个人主页，包含开发项目、游戏、音乐、剪辑作品四个独立区块。游戏轮播的顺序和图片维护在首页的 `game-shots` 清单中；剪辑封面存放在 `images/edits/`，点击作品进入 B 站原视频。
- `delveforge/index.html`：DelveForge 独立产品页。展示真实测试工作区截图，并用 Agent 实际生成的任务清单演示打开预览、添加、编辑、勾选和删除任务。

## 本机预览

在此目录打开 PowerShell，运行：

```powershell
py -m http.server 8080 --bind 127.0.0.1
```

浏览器访问 [个人首页](http://127.0.0.1:8080/) 或 [DelveForge](http://127.0.0.1:8080/delveforge/)。也可以双击 `index.html` 查看；内部链接使用相对路径。

## 部署

将 `index.html`、`site.css`、`music-sleeves.css`、`music-sleeves.js`、`yena-stack.css`、`yena-stack.js`、`delveforge/` 和首页引用的 `images/` 图片按原相对路径复制到静态站点的文档根目录。主站由腾讯云服务器上的 Nginx 提供服务，副站部署在 Cloudflare Workers。本机预览和本地提交不会更新线上版本。

## 本地版本记录

最早的本地提交是重建的旧版界面基线，用于对照或回退。后续改版先检查桌面和手机排版，再新增本地提交；提交不等于部署。

## 图片与浏览器缓存

首页游戏轮播的 game-shots 为每张图保留原图（点击「查看原图」才打开）及带内容版本的 WebP。网页默认只取优化图；换图时保留新的版本名，不覆盖旧的版本化文件。同步时先发布 images/optimized/，再发布新首页与样式。不要覆盖主站独立的 media/ 视频和 GIF。

Cloudflare Workers 静态资源读取仓库根目录的 _headers。Nginx 可在现有 HTTPS 站点的 server 块内加下面这个独立位置规则；只缓存带版本的优化图，不把主页或原图设成长缓存。先运行 nginx -t，通过后再重新加载。

```nginx
location ^~ /images/optimized/ {
    try_files $uri =404;
    expires 1y;
}
```
