# Christmas Tree v17.6

纯前端单文件圣诞树动画，无任何依赖。

- 6 条螺旋粒子枝干构成旋转的圆锥树体
- 彩色灯串呼吸闪烁、树尖星形灯旋转脉冲
- 星空、飘雪、地面暖光、暗角
- 鼠标移动时视角轻微跟随，移动端自适应
- 单文件自包含，CSS/JS 全内联

## 在线预览

直接用浏览器打开 `index.html` 即可，无需构建。

## 部署到 GitHub Pages

授权一次后会自动建仓库、上传文件、开启 Pages，地址形如
`https://<用户名>.github.io/<仓库名>/`。

```powershell
./deploy.ps1 -Token "ghp_xxx" -RepoName "christmas-tree"
```

Token 在 GitHub → Settings → Developer settings → Personal access tokens 生成，
Fine-grained token 勾选目标仓库的 `Contents: Read and write` 与 `Pages: Read and write` 即可。