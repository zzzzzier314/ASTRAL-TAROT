# Astral Tarot - 星界塔罗 App

## 手机安装方法

### 方法一：PWA安装（推荐）

1. 将整个 `tarol-app` 文件夹上传到任意网页空间（如 GitHub Pages、Vercel、Netlify）
2. 用手机浏览器打开网址
3. 点击浏览器菜单，选择"添加到主屏幕"或"安装App"

### 方法二：本地使用

1. 需要使用本地服务器运行（因为 Service Worker 需要 HTTP 服务）
2. 可以使用 VS Code 的 Live Server 插件
3. 或使用 Python：`python -m http.server 8080`
4. 手机和电脑连同一WiFi，用手机浏览器访问电脑IP

## 文件结构

```
tarol-app/
├── index.html      # 主应用
├── manifest.json   # PWA配置
├── sw.js           # Service Worker离线支持
├── icon.svg        # 应用图标
└── tarot-cards/    # 塔罗牌图片（需要从上级目录复制）
```

## 塔罗牌图片

将 `tarot-cards` 文件夹（0.jpg - 77.jpg）复制到 `tarol-app` 目录下。
