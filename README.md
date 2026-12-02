# 20260401-magicnetwork

代理客户端速查表（单页静态站）。

- 线上地址：https://leon7786.github.io/20260401-magicnetwork/
- 页面源文件：`index.html`（自包含，CSS / JS / 数据全部内联）
- 发布：push 到 `main` 触发 `.github/workflows/deploy-pages.yml`，只上传 `index.html`

## 页面说明

- 收录 Windows / macOS / Android / iOS 共 24 款代理客户端
- 顶部搜索、平台筛选，按当前设备自动过滤
- 下载链接：GitHub 资产走 `https://p.dlfrp.cn:10443/` 代理前缀，App Store / Google Play 直连
- 启动时向 GitHub API 查询最新 Release，按 `data` 中每条下载项的正则匹配新版本资产，并用 localStorage 缓存 6 小时

## 本地预览

直接用浏览器打开 `index.html`，或：

```bash
python3 -m http.server 8000
# http://127.0.0.1:8000/
```

## 更新内容

编辑 `index.html` 中的 `DATA` 数组（名称、平台、内核、热度、简介、下载链接与匹配正则），提交并 push 即可。
