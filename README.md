# 拾光圣诞 · 3D 手势粒子圣诞树（christmas-tree-v17.6）

把回忆藏进一树星光。4800 颗星芒粒子组成的圣诞树，支持摄像头双手手势隔空互动，也可以直接用鼠标浏览。纯静态站点，所有渲染与手势识别都在浏览器本地完成，照片不会上传到任何服务器。

## 玩法

页面右上角点「开启手势」并允许摄像头，右下角会出现预览小窗。

- **右手伸指**：1 指圣诞树 / 2 指星光云 / 3 指花环 / 4 指爱心（拇指收在掌心）
- **右手五指张开**：推开并拖动星云
- **双掌拉开**：星光散开；**双手合十**：星尘聚回圣诞树
- **左手捏合**：按顺序放大浏览照片，松开归位

不开摄像头也能玩：鼠标拖动旋转、滚轮缩放、点击金色照片球查看照片。

## 目录结构

```
christmas-tree-v17.6/
├── index.html            # 页面入口
├── app.bundle.js         # 主程序（Three.js 场景）
├── hand-worker.bundle.js # 手势识别 Worker
├── christmas.css         # 样式
├── custom-config.json    # 本地配置 / 照片
├── public/models/        # 手势识别模型（hand_landmarker.task）
└── vendor/               # Three.js 与 MediaPipe WASM 运行时
```

## 在线访问

https://huaiju280.github.io/

## 本地预览

任意静态服务器均可，例如：

```bash
python3 -m http.server 8000
# 浏览器打开 http://127.0.0.1:8000/
```

> 说明：手势模型与 WASM 运行时随仓库一起托管，首次打开需要加载约 30MB 资源，之后走浏览器缓存。

## GitHub Pages 部署

本项目的运行库 / WASM / 模型路径按站点根目录（绝对路径）引用，因此需部署为 GitHub 主页仓库：

1. 新建仓库，命名为 `<用户名>.github.io`（本仓库为 `huaiju280.github.io`），把本目录内容推送到 `main` 分支根目录。
2. 仓库 **Settings → Pages**，Source 选择主分支（`main` / `root`），保存。
3. 等待站点发布后通过 `https://<用户名>.github.io/` 访问。

> 注意：不要发布到带子路径的普通仓库（如 `<用户名>.github.io/<repo>/`），否则根绝对路径的运行库、WASM 与模型会错位 404。

仓库已包含 `.nojekyll`，确保 GitHub Pages 不启用 Jekyll 处理，原生静态资源可直接访问。
