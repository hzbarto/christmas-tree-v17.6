# Christmas Tree v17.6

> 一棵由光、粒子与回忆组成的圣诞树。

一个**单文件、零依赖**的交互式粒子圣诞树网页。黑色与香槟金的配色、约 3000 颗发光装饰球、缓慢自转的 3D 树体、星芒、漂浮尘埃，以及可以真正“挂”到树上的照片。

![Christmas Tree v17.6](preview.jpg)

## 效果与交互

- **3D 粒子圣诞树**：上千颗带高光与暖色光晕的玻璃质感装饰球，按景深排序，自动缓慢旋转。
- **电影感开场**：粒子从星云中汇聚成树，标题与按钮依次浮现。
- **可交互**：
  - 拖动旋转视角
  - 滚轮 / 双指缩放
  - 点击树身“许愿”，出现金色光波与星芒闪动
  - 上传最多 **6 张照片**，变成金框记忆卡片漂浮在树旁
  - 点击照片全屏查看，点击任意位置关闭
  - `H` 隐藏界面，`Esc` 关闭照片
- **响应式**：桌面、超宽屏与手机均做了单独布局。
- **隐私友好**：照片只在本地浏览器内以 Object URL 读取，不会上传到任何服务器。

## 本地预览

不需要安装任何依赖，也不需要构建：

1. 下载或解压本目录。
2. 双击 `index.html`。

因为全部使用原生 Canvas 2D，**直接双击打开也能正常运行**，不需要本地服务器。

## 部署到 GitHub Pages

> 目标地址形如：`https://你的用户名.github.io/christmas-tree-v17.6/`

### 方式 A：自动部署（推荐，仓库已带 Actions 工作流）

> 快速新建仓库：<https://github.com/new?name=christmas-tree-v17.6&visibility=public>

1. 在 GitHub 新建一个 **Public** 仓库，例如 `christmas-tree-v17.6`。
2. 打开仓库的 **Settings → Pages**，在 **Build and deployment → Source** 中选择 **GitHub Actions**。  
   先设置 Source 再 push，可以避免第一次 workflow 因 Pages 尚未启用而失败。
3. 确认仓库默认分支是 `main`。
4. 把本目录里的文件上传/推送到仓库根目录（保留 `.github` 文件夹和 `.nojekyll`）。
5. 等 **Actions** 里的 `Deploy Christmas Tree to Pages` 变成绿色，回到 **Settings → Pages** 就能看到网址。

如果默认分支叫 `master`，把 `.github/workflows/pages.yml` 里的 `branches: [main]` 改成 `branches: [master]`。

> **网页上传注意**：不要直接拖 ZIP。先解压，再上传 `index.html`。`.nojekyll` 是 0 字节文件，网页上传时可能触发 `can't process that file`；请用 **Add file → Create new file** 新建 `.nojekyll`（内容留空或一个换行）来保留它。`.github/workflows/pages.yml` 也可以用同样方式新建。

### 方式 B：分支部署（最简单，不需要 Actions）

1. 新建 Public 仓库，上传 `index.html` 和 `.nojekyll` 到根目录。
2. 打开 **Settings → Pages**。
3. **Source** 选择 **Deploy from a branch**。
4. 分支选择 `main`，目录选择 `/(root)`，点击 **Save**。
5. 等待约 1 分钟，访问：
   - 仓库名是 `christmas-tree-v17.6`：`https://用户名.github.io/christmas-tree-v17.6/`
   - 仓库名是 `用户名.github.io`：`https://用户名.github.io/`

只需要网页效果时，**只上传 `index.html` 也完全够用**。

### 常见问题

- **404**：确认仓库是 Public、Pages 已开启、文件在根目录（不是多套了一层文件夹）。
- **页面空白**：确认上传的是 `index.html`，且浏览器没有禁用 JavaScript。
- **改了代码没更新**：Pages 有缓存，等 1–2 分钟；Actions 模式下确认最新 workflow 已成功。
- **照片刷新后消失**：这是刻意的本地隐私设计，照片只存在于当前页面会话，不会持久化。

## 自定义

大部分参数都在 `index.html` 的 `<script>` 顶部：

| 想改什么 | 位置 |
| --- | --- |
| 标题文字 | HTML 里的 `<h1>Merry Christmas</h1>` |
| 版本号 / 左上角文字 | `<p class="edition">` |
| 树高、底部半径、星星高度 | `const TREE = { H, R, BASE, STAR }` |
| 装饰球数量 | `buildTree()` 里的 `const count = ...` |
| 配色 | `const PALETTES = { ... }` |
| 最多几张照片 | 搜索 `6`（`handleFiles` 与界面文案） |
| 自动旋转速度 | `cam.yaw += dt * .042` |
| 树形层次 | `buildTree()` 里的 `tiers`、`branches` |

## 文件结构

```text
christmas-tree-v17.6/
├── index.html                  # 全部页面、样式与 Canvas 逻辑
├── preview.jpg                 # README 预览图
├── .nojekyll                   # 告诉 GitHub Pages 不做 Jekyll 处理
├── README.md
├── LICENSE
└── .github/
    └── workflows/
        └── pages.yml           # GitHub Pages 自动部署
```

## 兼容性

- Chrome / Edge / Firefox / Safari 的现代版本。
- 需要 Canvas 2D；无需 WebGL、无需 CDN、无需联网加载字体。
- 在低性能设备上会自动降低粒子数量与渲染分辨率。

## 说明

这是一个根据参考图重新实现的原创版本，视觉语言致敬“黑金 / 玻璃球 / 星芒”的节日装置感。代码可自由修改，祝使用愉快。

**Merry Christmas.**
