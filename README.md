# 星露谷存档转换器 · 落地页（已去豆包水印）

来源：`https://4mnyyjaw87syc.doubao.link/app/app_17kde6t3rfs`
（豆包「妙搭」生成的托管页，右下角带平台徽标）

## 水印是什么

不是页面模板里的元素，而是豆包运行时注入的一个全屏 iframe：

```html
<iframe id="miaoda-html-comment" src="https://comment.doubao.link/iframe"
        style="position:fixed;inset:0;width:100%;height:100%;border:0;
               background:transparent;z-index:2147482000;
               clip-path:path('M 1224 813 H 1425 V 900 H 1224 Z')"></iframe>
```

`clip-path` 把它裁成屏幕右下角 `200×87` 的小块 —— 就是看到的那个「豆包」徽标。
另有一个 `div[data-miaoda-overlay]`（z-index 1e7）陪着它。

## 本目录做了什么

| 动作 | 说明 |
|---|---|
| 删除静态 iframe | `index.html` 末尾那段 `<iframe id="miaoda-html-comment">` 整段移除 |
| 删除运行时 | 内联的 `MiaodaRuntime`（26.8 KB，负责插入徽标、登录、埋点）整段移除 |
| 删除埋点 | `lf3-short.ibytedapm.com/slardar`、`bytescm.com` collect 脚本移除 |
| 删除源映射 | `#__srcmap`（65 KB，豆包编辑器调试数据）移除 |
| 修正 base | `<base href="/app/app_17kde6t3rfs/">` → `<base href="./">`，本地/任意域名可直接跑 |
| 兜底守卫 | 注入 `#wm-clean` 样式 + `MutationObserver`，万一残留也隐藏/移除 |

体积：218,652 → 130,187 字符（省 91 KB）。

## 线上地址

GitHub Pages（仓库 `2648602408/stardew-site`，分支 `main` 根目录）：

- https://2648602408.github.io/stardew-site/
- 仓库：https://github.com/2648602408/stardew-site

更新方式：改本目录文件 → `git add -A; git commit -m "..."` → `git push`，约 30 秒后自动重新发布。

## 怎么用

**方式一（最简单）**：双击 `index.html`。

**方式二（推荐，行为和线上一致）**：在本目录起静态服务

```powershell
& 'D:\nodejs\node.exe' 'D:\工作区1\_probe\doubao_watermark\serve.mjs' 'D:\工作区1\doubao-page-clean' 8901
# 浏览器打开 http://127.0.0.1:8901/
```

**方式三（部署）**：把 `index.html` + `hero-farm.jpg` + `hero-app.png` + `app.ico`
四个文件丢到任意静态托管即可（Nginx / GitHub Pages / Cloudflare Pages / 你的服务器）。

## 已知差异（与线上原页相比）

1. **留言板**：页面里的「留言」读了 `https://stardew-save-converter.app.workbuddy.host/.cloud/database/...`，
   该服务只对 `doubao.link` 放行 CORS，换域名后留言列表会显示「加载失败」。
   纯展示不受影响；要恢复留言功能，需要在该后端把新域名加入允许来源，或改成自己的接口。
2. 「获取安装包」仍旧指向原服务器 `http://47.97.47.207:8080/`，下载链路不受影响。
3. 原页的 `data-inspector-id` / `data-src-ver` 属性保留未动（豆包编辑器标记，不影响浏览）。

## 想直接对线上原页临时去水印

在浏览器控制台（F12）执行一行，立刻生效、刷新即恢复：

```js
document.querySelectorAll('#miaoda-html-comment,[data-miaoda-overlay]').forEach(function(n){n.remove()});
```

## 文件

- `index.html` —— 成品（无水印、无豆包运行时）
- `index.minimal.html` —— 只删 iframe + 加守卫的「最小改动版」备份（保留豆包运行时）
- `hero-farm.jpg` / `hero-app.png` / `app.ico` —— 页面本地资源
- 处理脚本：`D:\工作区1\_probe\doubao_watermark\clean.mjs`、`strip.mjs`（可复用）