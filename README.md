# Balanced Population Evolution

静态研究展示网站，可直接发布到 GitHub Pages，无需安装依赖或构建。

## 目录

```text
web2-source/                  ← 把这里面的内容作为 GitHub 仓库根目录
├── index.html                # 主页面，原 balanced_population.html
├── html/                     # 页面中嵌入的交互动画 HTML
├── images/                   # 三张热力图
├── videos/
│   ├── q1/                   # Q1 比赛视频
│   ├── q1-skills/            # Q1 技能视频
│   ├── g1/                   # G1 比赛、技能、对比与课程视频
│   │   └── duplicates/       # 原 G1 目录中的三份重复视频，仅本地保留
│   └── unused/               # 未引用的 curriculum-simple.mp4，仅本地保留
├── .gitignore
├── .nojekyll                 # 直接发布静态文件
└── README.md
```

主页面只在根目录保留一份 `index.html`；其他 HTML 集中在 `html/`。
所有资源采用相对路径，支持 `用户名.github.io` 和 `用户名.github.io/仓库名/`。

## 本地预览

在本目录执行：

```bash
python3 -m http.server 8000
```

打开 <http://localhost:8000/>。按 `Ctrl+C` 停止服务。

## 上传并开启 GitHub Pages

1. 在 GitHub 新建一个空的公开仓库。若要使用 `https://用户名.github.io/`，仓库名必须是 `用户名.github.io`；其他仓库名会发布到 `https://用户名.github.io/仓库名/`。
2. 在下面命令中替换 `YOUR_USERNAME` 和 `YOUR_REPOSITORY`。新仓库不要预先生成 README，以便直接推送。

```bash
cd '/home/hairuo/projects/web2-source(1)/web2-source'
git init -b main
git add .
git commit -m "Organize website for GitHub Pages"
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

3. 在仓库的 **Settings → Pages** 中，将 Source 设为 **Deploy from a branch**，选择 **main** 和 **/(root)**，保存。
4. 等待部署完成，访问 Pages 设置页面显示的网址。

上传的是 `web2-source` **里面的文件**，使 `index.html` 直接位于仓库根目录。

## 视频与本地保留文件

当前发布资源约 636 MiB。`videos/unused/` 和 `videos/g1/duplicates/` 已由 `.gitignore` 排除，不影响页面；这些文件仍保留在本地。

- `curriculum-simple.mp4` 约 176 MiB，页面未引用。GitHub 普通 Git 推送会拒绝超过 100 MiB 的单个文件，因此不随站点上传。
- `videos/g1/duplicates/` 中的 `2v2.mp4`、`2v1-support.mp4`、`3v3-earlyturn.mp4` 与上一级同名文件内容完全相同，页面统一引用上一级文件。
- 多个视频超过 GitHub 网页上传的 25 MiB 限制，请使用上面的 Git 命令或 GitHub Desktop 上传。`.gitignore` 通过 Git 生效，网页拖拽上传时请自行排除本地保留目录。
- 若以后要发布 `curriculum-simple.mp4`，先压缩或改用外部视频托管，再更新引用。

本次整理修正了旧 `source/`、`web-ver/` 路径、SP 视频文件名大小写和 tackle 视频文件名；恢复了 `non-transitive.png`，来源为本机已有项目 `/home/hairuo/projects/html/source/non-transitive.png`。同时删除了重复的 Q1 轮播初始化，并使嵌入页面适配新首页路径。

GitHub 官方说明：[Pages 快速入门](https://docs.github.com/en/pages/quickstart)、[大文件限制](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)、[Pages 容量限制](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)。
