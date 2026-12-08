# 上传到 GitHub

本目录 `nav2-docs-zh/` 已是可独立发布的文档仓库（图片走官网 CDN，体积约 1–2MB）。

## 1. 创建远程仓库

在 GitHub 新建空仓库，例如：`nav2-docs-zh`（不要勾选自动添加 README）。

## 2. 初始化并推送

```bash
cd nav2-docs-zh

git init
git add .
git commit -m "$(cat <<'EOF'
Initial commit: Nav2 Chinese reference documentation

EOF
)"

git branch -M main
git remote add origin https://github.com/santaSunRay/nav2-docs-zh.git
git push -u origin main
```

## 3. （可选）开启 GitHub Pages

```bash
pip install mkdocs-material mkdocs
# 先在 mkdocs.yml 填写 repo_url / site_url
mkdocs gh-deploy
```

## 4. 从译文源重新构建

```bash
python3 ../csdn_publish/build_github_repo.py
```

会重建整个目录；请先提交或备份未推送改动。
