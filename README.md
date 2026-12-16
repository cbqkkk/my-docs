# my-docs

《开源软件开发》实验七：GitHub Actions 自动部署静态文档

基于 MkDocs + Material 主题构建的技术文档站点，提交代码后由 GitHub Actions 自动构建并发布到 GitHub Pages。

- 文档源文件：docs/
- 站点配置：mkdocs.yml
- 工作流：.github/workflows/deploy.yml

## 本地预览

```bash
pip install mkdocs-material
mkdocs serve
```

浏览器访问 http://127.0.0.1:8000
