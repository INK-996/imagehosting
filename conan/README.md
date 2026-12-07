# 名侦探柯南（CONAN）角色图床资源包

生成时间：2026-12-07T16:45:11.104Z
收录角色：78 位（1A / 1B / 2A / 2B 全覆盖）

## 目录结构

- `avatar/<UID>.webp`：256×256 正方形头像（78 张，共 0.87 MB）
- `portrait/<UID>.webp`：日常半身立绘 WebP（78 张，共 4.54 MB）
- `manifest.json`：全角色 UID、姓名、分档与裁切元数据索引

总计：156 个 WebP 文件，约 5.41 MB。

## 推送到 GitHub 图床仓库（`INK-996/imagehosting`）

1. 将本目录作为 `conan/` 子目录放到 `INK-996/imagehosting` 仓库根目录（路径：`conan/avatar/*.webp`、`conan/portrait/*.webp`、`conan/manifest.json`）。
2. 推送至 `main` 分支后，四镜像自动生效：
   - Fastly jsDelivr（默认）：`https://fastly.jsdelivr.net/gh/INK-996/imagehosting@main/conan`
   - jsDelivr CDN：`https://cdn.jsdelivr.net/gh/INK-996/imagehosting@main/conan`
   - Raw 直连：`https://raw.githubusercontent.com/INK-996/imagehosting/main/conan`
   - GitHub Pages：`https://ink-996.github.io/imagehosting/conan`
