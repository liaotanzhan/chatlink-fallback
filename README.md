# ChatLink 独立静态应急页

这是聊天站的第二套静态入口，托管在 GitHub Pages，不和源站共用主机。源站出现 502/503 时，这个页面仍然可以打开。

## 工作方式

- 每 5 分钟只读探测一次源站的 `health.php`。
- 连续两次成功后，弹出“动态站已恢复，是否前往”的确认框；不会强制跳转。
- 点击“前往动态站”后回到原来的页面；浏览器禁用 JavaScript 时，页面上的直链仍然可以点。
- 页面不写数据库，也不调用聊天接口。

## 换域名

编辑 `index.html` 里的：

```js
var DYNAMIC = 'https://chatlink8842.22web.org';
```

改成实际域名即可。`health.php` 必须带 CORS 头（`Access-Control-Allow-Origin: *`），否则这个静态页无法跨域探测。

## 部署

这是纯静态单文件，直接把 `index.html` 推到 GitHub 仓库的 `main` 分支，Settings → Pages → Source 选 `main / (root)`。

## 安全说明

- 线上 Pages 内容只来自本仓库 `main` 分支；陌生人不能在网页上直接改线上文件。
- 仓库为公开仓库：任何人可以浏览、fork、下载源码，但要合并修改需要仓库所有者同意。
- 不要在仓库或提交记录里放密码、数据库连接串、API token。
- 在 Settings → Collaborators 定期检查协作者，移除不认识的账号；建议给 `main` 开分支保护，禁止直接推送。
