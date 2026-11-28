# ChatLink 独立静态应急页

这是聊天站的第二套静态入口，托管在 GitHub Pages，不和源站共用主机。源站出现 502/503 时，这个页面仍然可以打开。

## 工作方式

- 每 12 秒请求一次源站的 `health.php`，只做只读探测。
- 连续两次成功后，弹出“动态站已恢复，是否前往”的确认框；不会强制跳转。
- 点击“前往动态站”后回到原来的页面。
- 页面不会写数据库，也不会调用聊天接口。

## 换域名

编辑 `index.html` 里的：

```js
var DYNAMIC = 'https://chatlink8842.unaux.com';
```

改成实际域名即可。`health.php` 必须带 CORS 头，否则这个静态页无法跨域探测。

## 部署

这是纯静态单文件，直接把 `index.html` 推到 GitHub 仓库的 `main` 分支，Settings → Pages → Source 选 `main / (root)`。
