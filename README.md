# Lottie Web Vue3 (Vite)

这是将原始静态 Lottie 演示迁移到 Vue 3 + Vite 的最小骨架。

快速开始（Windows PowerShell）:

```powershell
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建
npm run build

# 预览构建产物
npm run preview
```

项目说明：
- `public/json/animation.json`：动画资源（从原项目复制）
- `legacy/js/`：原始的 `js` 目录备份
- `src/components/LottiePlayer.vue`：Lottie Vue 组件，使用 `lottie-web` 动态导入并播放给定路径的动画
