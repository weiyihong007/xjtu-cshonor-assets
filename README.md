# xjtu-cshonor-assets

This folder is the standalone asset repository upload root.

Contents:

- 492 preview/download files
- About 1405.81 MB total
- `.nojekyll` keeps GitHub Pages from filtering paths
- `FILES.txt` lists all copied public paths

Recommended repository name:

```powershell
xjtu-cshonor-assets
```

Upload with SSH:

```powershell
cd "D:\2025秋季\计学组\计学组主页\xjtu-cshonor-assets-upload"
git init
git branch -M main
git add .
git commit -m "Add static assets"
git remote add origin git@github.com:weiyihong007/xjtu-cshonor-assets.git
git push -u origin main
```

Enable GitHub Pages:

- Repository Settings -> Pages
- Source: Deploy from a branch
- Branch: `main`
- Folder: `/root`

Public URL pattern:

```text
https://weiyihong007.github.io/xjtu-cshonor-assets/<path-from-FILES.txt>
```

Example:

```html
<iframe src="https://weiyihong007.github.io/xjtu-cshonor-assets/utils/xjtu-cshonor-utils/课内资料/大二/电子技术基础/电子技术电工学2_12622225.pdf" width="100%" height="650"></iframe>
```

Credentials needed:

- If using SSH: GitHub account + this machine's public SSH key added to GitHub.
- If using HTTPS: GitHub username + personal access token with repository contents write permission.
- If creating the repo in browser: normal GitHub login is enough.

Notes:

- PDF and images can be iframe-previewed from GitHub Pages.
- Office files and zip files should be download links only.
- Files over 50 MiB may warn on push; files over 100 MiB would be blocked. Current largest copied file is about 88.28 MiB.
