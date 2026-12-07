# 3DGS → UltraShape 1.0 (512³) 魔改可打印 4K 工作流技术站

**在线阅读（GitHub Pages）**：`https://qmoliang.github.io/ultrashape-3dgs-guide/`

本站仿照 `ur5-cabinet-experiments` 的学术交互网站风格构建，系统讲解从 **3D Gaussian Splatting (3DGS)** 与 **Fast-PGSR** 底层数学原理，到 **UltraShape 1.0 (Dec 2025)** 两阶段体素条件扩散论文机制，以及我们在真实全彩 3D 打印落地中完成的 **7 项工程魔改** 与 **3 场景实测审计**（兔女郎手办、Sona 电玩女神、红掌盆栽）。

## 站点结构
- `docs/index.html`：交互式 6 阶段架构与魔改浏览器、3 场景高清视觉对比工作台（支持全屏放大）、全维度定量审计表与技术综述。
- `docs/tutorial.html`：6 章完整数学推导与魔改深潜教程（带左侧目录导航与 MathJax 3 公式渲染）。
- `docs/assets/`：兔女郎 Top-3 盲测、护脸净底消融、Sona Mask 雕刻前后、红掌超薄花瓣边界等 10 张真实实验高清对照图。

## 本地预览
```bash
python -m http.server 8090 --directory docs
# 浏览器打开 http://127.0.0.1:8090/
```

## 部署到 GitHub Pages
在 GitHub 上新建仓库 `Qmoliang/ultrashape-3dgs-guide` 后执行：
```bash
git remote add origin https://github.com/Qmoliang/ultrashape-3dgs-guide.git
git push -u origin main
```
在仓库 **Settings → Pages → Source** 中选择 **GitHub Actions**（或 `main` 分支 `/docs` 目录）即可自动上线。
