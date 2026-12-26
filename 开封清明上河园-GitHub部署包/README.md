# 东京梦华 · 开封清明上河园（沉浸式数字长卷导览）

基于最新版《开封清明上河园_沉浸式导览》整理而成的 **GitHub Pages 直接部署版**。已将原本 8.9 MB 单文件内嵌的 Base64 图片、视频与音频拆解为标准静态资源目录，大幅提升首屏打开速度，并原生支持视频/音频流式拖动播放。

## 目录结构

```text
qingming-shangheyuan-pages/
├── index.html               # 网站首页入口（约 104 KB）
├── .nojekyll                # 禁用 Jekyll 解析，直接发布静态页面
├── README.md                # 部署说明
└── assets/
    ├── images/
    │   ├── scene-1.jpg      # 辰时 · 迎宾入卷
    │   ├── scene-2.jpg      # 巳时 · 汴水虹桥（兼宣传片封面）
    │   ├── scene-3.jpg      # 午时 · 上善市井
    │   ├── scene-4.jpg      # 申时 · 拂云御苑
    │   └── scene-5.jpg      # 戌时 · 景龙夜宴
    └── media/
        ├── promo.mp4        # 高清宣传片（约 4.0 MB）
        └── guide.mp3        # 导游讲解语音（约 1.0 MB）
```

## 直接拖到 GitHub 部署网页（3 步完成）

1. **新建公开仓库**
   - 登录 GitHub，点击右上角 **`+` → `New repository`**。
   - 填写仓库名（如 `qingming-shangheyuan`），选择 **Public**，点击 **Create repository**。
2. **拖拽上传全部文件**
   - 在新建的空仓库页面，点击 **`uploading an existing file`**（如果仓库已有文件，则点 **`Add file` → `Upload files`**）。
   - 打开本文件夹 `qingming-shangheyuan-pages`，**全选里面的所有内容**（`index.html`、`assets` 文件夹、`.nojekyll`、`README.md`），一起拖进 GitHub 上传区域。
   - 等待文件上传完成，在下方点击绿色按钮 **`Commit changes`**。
3. **开启 GitHub Pages**
   - 进入仓库顶部的 **`Settings`** → 左侧栏 **`Pages`**。
   - 在 **Build and deployment → Branch** 下，选择 **`main`** 分支和 **`/ (root)`**，点击 **`Save`**。
   - 等待约 1–2 分钟刷新页面，顶部即会出现可公网访问的网址：
     `https://<你的GitHub用户名>.github.io/<仓库名>/`
