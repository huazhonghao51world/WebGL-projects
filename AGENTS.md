# Agent 须知

修改本仓库（尤其是 `src/views/xy_factory/`、`tools/deploy/`、`scripts/`）前，先读：

- [docs/XY工厂-开发到国产化部署流程规范.md](docs/XY工厂-开发到国产化部署流程规范.md)：仓库分工、发布流程、一体机更新、检查清单。

要点：

1. **代码提交 ≠ 现场生效**。交付端改动提交后，必须执行
   `powershell -File tools\deploy\kylin\publish-kylin.ps1 -Note "说明" -Only dengta`，一体机 `bash xy.sh upgrade` 才能查到更新。
2. 场景包先发测试场景，正式场景切换须用户确认。
3. 数据包是本机平台全量快照，开发电脑与一体机版本要求不同时，先确认再打包。
4. 工作区里不认识的未提交改动，先问用户。
5. 汇报写清楚做到了哪一步、一体机要执行什么命令。
