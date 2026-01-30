# Unveil China 网站提升指南

> 适用场景：当前网站只有单页、部分图片失效、希望丰富模块与功能。

## 1) 让网站从单页变成多页（“变厚”）

如果你使用的是**纯静态 HTML**，最简单的方式是新增多个 HTML 文件，并用导航链接跳转：

**推荐页面结构**

- `index.html`：首页（品牌介绍、亮点、入口）
- `tours.html`：线路/产品列表
- `about.html`：公司介绍
- `contact.html`：联系我们
- `blog.html`：游记/攻略/资讯

**示例导航链接**

```html
<nav>
  <a href="/index.html">首页</a>
  <a href="/tours.html">线路</a>
  <a href="/about.html">关于我们</a>
  <a href="/contact.html">联系</a>
  <a href="/blog.html">攻略</a>
</nav>
```

如果你使用的是**前端框架（如 Next.js、React、Vue）**，则可以：

- 按路由创建页面：例如 `/tours`、`/about`
- 在导航里用 `<Link>` 或路由组件跳转
- 使用 `pages/` 或 `app/` 目录来组织页面

**部署提示**

- 静态站点：新增 `*.html` 文件后重新上传/发布。
- 框架站点：新增页面后重新构建并发布。

---

## 2) 解决图片失效与更换图片

图片问题通常来自路径错误或图片未上传，按以下步骤排查：

1. **确认图片文件存在**
   - 例如：`/assets/images/banner.jpg` 是否真的存在
2. **检查路径是否正确**
   - 区分相对路径（`./images/a.jpg`）和绝对路径（`/images/a.jpg`）
3. **大小写敏感**
   - Linux 服务器下 `Banner.jpg` 与 `banner.jpg` 是不同文件

**更换图片的做法**

1. 将新图片上传到统一目录，例如：`/assets/images/`
2. 找到对应模块里的 `<img>` 或背景图样式
3. 替换 `src` 或 `background-image` 地址

**示例**

```html
<img src="/assets/images/guilin-hero.jpg" alt="桂林山水">
```

**背景图示例**

```css
.hero {
  background-image: url("/assets/images/hero.jpg");
}
```

**实用建议**

- 统一图片命名风格（英文小写、短横线连接）
- 使用压缩后的图片提升加载速度（如 WebP）
- 给每张图设置 `alt` 文本，提升 SEO

---

## 3) 如何丰富模块与功能（提升转化与内容深度）

下面是适合中国旅游网站的功能与模块清单：

### 内容模块（页面结构）

- **热门线路模块**：突出经典路线（如北京-西安-成都）
- **主题游模块**：文化/美食/自然/亲子/深度游
- **精选城市模块**：为每个城市建立独立页面
- **游客评价/案例**：包含真实反馈与图文
- **公司优势模块**：中文导游/本地资源/安全保障
- **常见问题 FAQ**
- **媒体报道/合作伙伴**

### 功能模块（提升询单转化）

- **一键咨询按钮**（浮动 WhatsApp/微信/邮件）
- **行程定制表单**（人数、预算、天数、偏好）
- **价格与行程对比**（对比不同线路）
- **行程 PDF 下载**
- **地图互动模块**（地图上展示线路）

### 内容生态（长期增长）

- **攻略/博客**：关键词覆盖与 SEO 提升
- **视频模块**：YouTube/Bilibili 嵌入
- **社交媒体入口**：Instagram/小红书/抖音等

---

## 推荐实施顺序（优先级建议）

1. **先做多页结构**（首页 + 线路 + 联系）
2. **修复图片与统一素材风格**
3. **补充内容模块与咨询入口**
4. **逐步加博客/FAQ/案例**

---

## 4) React + TypeScript + Netlify 场景下的源码准备与获取

你提到当前是 **React + TypeScript（TSX）**，入口在 `index.html` 中挂载 `#root` 并通过 `<script type="module" src="./index.tsx">` 加载，这更像是 **Vite** 或类似的纯前端构建项目（而不是 WordPress）。

### 4.1 我需要哪些源码文件/目录？

**最少需要（必备）**

- `index.html`（确认入口与挂载点）
- `index.tsx` 或 `src/main.tsx`（入口文件）
- `src/`（页面、组件、路由等）
- `package.json`（依赖与脚本）
- `tsconfig.json`（TS 配置）
- `index.css` 或 `src/index.css`（全局样式）

**建议同时提供（更利于排查/优化）**

- `vite.config.ts` 或 `webpack`/`parcel` 配置
- `tailwind.config.js`（如果有）
- `public/`（静态资源）
- `assets/` / `images/`（图片目录）

### 4.2 只有 Netlify 后台，如何拿到完整源码？

一般来说，**Netlify 的 Deploys -> Download deploy 只下载构建后的静态文件**，不是源码。

如果你是通过 GitHub/GitLab 连接部署：

1. 打开 Netlify 对应站点
2. 进入 **Site settings → Build & deploy → Repository**
3. 点击仓库链接去 GitHub/GitLab

如果你直接把**公开的 GitHub 仓库链接**发给我，也可以让我直接查看源码结构；若链接无法访问（例如提示 403），请改为提供 zip 源码包。

如果你是手动上传的 ZIP：

- 本地电脑应该还保留了原始项目文件
- 如果只剩下 Netlify 的构建产物，通常需要重新整理源码（难度高）

### 4.3 如果我找到本地项目文件夹/或 GitHub 仓库，打包哪些路径给你？

**推荐直接打包整个项目根目录（不含 `node_modules/`）**

根目录一般包含：

```
index.html
package.json
tsconfig.json
src/
public/
index.css
vite.config.ts
```

如果只能提供部分文件，优先级如下：

1. `src/` + `index.html`
2. `package.json`
3. `tsconfig.json`
4. `vite.config.ts`（或相关构建配置）

---

如果你愿意，我可以根据你提供的源码结构进一步给出：
- 如何拆分成多页面
- 如何修复和替换图片
- 如何增加模块和功能

---

## 5) 如何把文件打包给我（最简单的做法）

**推荐方式：打包整个项目根目录（不含 `node_modules/`）**

### Mac / Linux

1. 进入项目根目录的上一级
2. 运行下面命令：

```bash
zip -r unveilchina-source.zip <项目根目录名> -x "**/node_modules/**" "**/.git/**"
```

### Windows（PowerShell）

在项目根目录的上一级，运行：

```powershell
Compress-Archive -Path <项目根目录名> -DestinationPath unveilchina-source.zip
```

然后**删除压缩包里的 `node_modules` 和 `.git`**（如果存在）。

---

**如果你只愿意提供部分文件（最少必备）**

- `index.html`
- `src/`
- `package.json`
- `tsconfig.json`
- `index.css` 或 `src/index.css`

把这些文件放进一个文件夹后再压缩成 zip 即可。
 
