# xingyaotie.icu 打赏页

一个不依赖数据库、不依赖框架的单页打赏界面。「谢」字印章 + 香槟金宋体大标题 + 深色玻璃质感收款卡片；电脑和手机自适应。

## 文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 整个页面（样式、交互、可编辑配置都在里面） |
| `CNAME` | 已写好 `xingyaotie.icu`；GitHub Pages 识别它作为自定义域名 |
| `wechat-qr.jpg` | 微信收款二维码（你提供的图片，已确认可被扫码识别） |
| `SourceHanSerifSC-Heavy.ttf` | 标题用的思源宋体 Heavy，SIL OFL 1.1，可随页面分发 |
| `LICENSE-SourceHanSerif.txt` | 上述字体的 OFL 许可全文 |
| `favicon.svg` | 红色「谢」字小印章图标 |
| `.nojekyll` | 告诉 GitHub Pages 不要跑 Jekyll，原样发布静态文件 |

> 页面头部、二维码下方文案、三张小说明、底部链接都由 `index.html` 底部的 `DONATION_CONFIG` 一个对象控制；改字不用碰 CSS。

## 为什么之前图片显示不出来？

旧版本把二维码、字体、图标放在 `assets/` 子文件夹里；在 GitHub 网页上传时只选中了根目录的散文件，`assets/` 文件夹没有上传，所以页面找 `assets/wechat-qr.jpg` 时得到 404（字体和 favicon 也同样缺失）。

现在本文件夹已经改为**全部平铺在根目录**，不再依赖子文件夹：只要把这里的文件一起上传到仓库根目录，图片、字体和图标就会显示。

## 一、改成你的内容

用记事本 / VS Code 打开 `index.html`，拉到页面底部找到 `const DONATION_CONFIG = { ... };`：

| 配置项 | 作用 |
| --- | --- |
| `brand`、`brandSub` | 左上角名字与小字 |
| `eyebrow` | 标题上方那行小字 |
| `titleLine1`、`titleLine2` | 大标题的两行（`titleLine2` 自动金色渐变，句号是单独的装饰点） |
| `lead` | 标题下方的正文 |
| `signature`、`signatureNote` | 签名与签名下方小字 |
| `backUrl`、`backLabel` | 右上角「回到班级平台」按钮的链接与文字；**不要按钮就把 `backUrl` 改成空字符串 `''`** |
| `methodsTitle`、`badge`、`legal` | 收款卡片标题、右上角小徽标、底部说明 |
| `methods` | 打赏方式列表（见下） |
| `note1~3Title`、`note1~3Text` | 三张小说明 |
| `footerThanks`、`domain` | 页脚句子和域名 |

### 换微信收款码

直接**覆盖** `wechat-qr.jpg`（文件名不变）即可。页面会按 1:1 方形显示；建议上传清晰的正方形二维码，四周留一点白边。

现在页面里放的就是你提供的微信收款码；页面只有微信这一种打赏方式。

### 打赏方式（可选扩展）

当前只启用 `methods` 里的 `wechat` 这一项。以后如果想增加别的方式，往 `methods` 数组里追加同样格式的对象即可，页面会自动生成切换标签：

```js
{
  id: 'other',
  name: '其他方式',
  action: '扫码支持',
  image: 'other-qr.png',
  description: '说明文字。',
  enabled: true
}
```

如果某个方式 `enabled: false`，它就不会显示，也不会留空位。

### 改样式的入口

`index.html` 顶部的 `<style>` 里：

- 颜色变量在 `:root`（`--gold`、`--bg`、`--text`、`--seal` 等）
- 大标题用 `@font-face` 的 `XYT Serif`（思源宋体 Heavy）
- 手机断点在 `@media (max-width: 980px)`、`@media (max-width: 720px)`、`@media (max-width: 390px)`
- 想换成浅色或别的风格，只需改 `:root` 颜色变量与背景渐变；结构和交互不用动

## 二、把 xingyaotie.icu 上线（GitHub Pages）

### 1. 建仓库并上传

1. GitHub 新建一个仓库，比如 `donate` 或 `support`（Public / Private 都行，Private 需要你的套餐支持 Pages）。
2. 把这个文件夹里的**全部内容**上传到仓库根目录：  
   `index.html`、`CNAME`、`.nojekyll`、`wechat-qr.jpg`、`SourceHanSerifSC-Heavy.ttf`、`favicon.svg`、`LICENSE-SourceHanSerif.txt` 全部放在仓库根目录，不要再放进子文件夹。
3. 提交到 `main` 分支。

### 2. 开 Pages

1. 仓库 → **Settings → Pages**
2. **Build and deployment**：Source 选 `Deploy from a branch`
3. Branch 选 `main`，目录选 `/ (root)` → **Save**
4. 回到 **Settings → Pages**，在 **Custom domain** 里填 `xingyaotie.icu` → **Save**。  
   仓库根目录的 `CNAME` 已经写好这个域名，正常会自动带出来。
5. 等 1–2 分钟，页面会显示 DNS 检查结果；证书一般几分钟内签发，成功后打开 **Enforce HTTPS**。

### 3. 到域名注册商 / DNS 服务商配 DNS

给 `xingyaotie.icu`（主机记录通常写作 `@` 或直接填域名）添加 4 条 A 记录：

| 主机记录 | 类型 | 记录值 |
| --- | --- | --- |
| `@` | A | `185.199.108.153` |
| `@` | A | `185.199.109.153` |
| `@` | A | `185.199.110.153` |
| `@` | A | `185.199.111.153` |

如果还想用 `www.xingyaotie.icu`：

| 主机记录 | 类型 | 记录值 |
| --- | --- | --- |
| `www` | CNAME | `你的GitHub用户名.github.io` |

补充：

- 如果 DNS 服务商把这四行叫做 `@` / 根域名 / 空白主机记录，都填同一个地方；不要填 `www`。
- 如果开启了 Cloudflare 等代理（橙色云朵），先把代理关掉（变成 **DNS only / 仅 DNS**），等 GitHub Pages 验证通过、证书签发后再考虑是否开回。
- GitHub Pages 的 A 记录是固定 IP；DNS 生效可能需要几分钟到 24 小时，可以先把 TTL 设短一点（如 600）。
- GitHub Pages 设置里验证通过后，在浏览器打开 `https://xingyaotie.icu` 检查是否显示打赏页。  
  如果访问 `http://xingyaotie.icu` 自动跳 https，就表示证书和 Enforce HTTPS 都生效了。
- 原来域名如果注册商有默认的停放页、A 记录或 CNAME，先删掉冲突记录；只保留上面 GitHub Pages 的记录。

> 注意：这个仓库和班级平台源码仓库是分开的两个 GitHub Pages 站点。把 `xingyaotie.icu` 用在这个仓库后，原来的 `xingyaotie.cn` 继续属于班级平台，不受影响。

## 三、上线前检查

- [ ] 打开 `https://xingyaotie.icu`，微信二维码能正常显示，用微信扫一扫能识别到你的收款页面。
- [ ] 页面标题、文案、底部链接都换成了你想要的。
- [ ] 右上角「回到班级平台」如果暂时不想显示，`backUrl` 已经改成 `''`。
- [ ] 手机打开：标题没有横向滚动条，保存按钮可用。
- [ ] 收款码是**你自己的**；不要把这个二维码文件放进公开的班级平台源码仓库（本仓库是单独的）。

## 四、日常更新

- 改字：编辑 `index.html` 底部 `DONATION_CONFIG` → 提交推送 → GitHub Pages 自动更新。
- 改收款码：覆盖 `wechat-qr.jpg`（文件名不变）。
- 页面没有 Service Worker，不需要清缓存；如果 CDN 缓存了旧图片，等一两分钟或换一个文件名（同时改 `methods.image`）。

---

页面没有后端，不收集访客信息，不发起任何网络请求（除了加载本仓库里的字体、样式和收款码）。打赏是自愿赠与。
