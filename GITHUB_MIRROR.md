# GitHub 镜像安装说明

本仓库是 `cann/cannbot` 的 GitHub 只读镜像，用于从 GitHub 完成 OpenCode 插件安装。
开发与贡献请前往 GitCode 主仓。

## 安装

```bash
git clone --recurse-submodules https://github.com/xxzz1105/cannbot-opencode.git ~/cannbot-opencode
cd /path/to/your/operator-project
bash ~/cannbot-opencode/plugins-community/tilelang2ascendc-ops-generator/init.sh project opencode
```

## 说明

- `cannbot-skills` / `cannbot-knowledge` / `asc-devkit` 均已镜像到同一 GitHub 账号；
- 安装过程不会访问 gitcode.com；
- 知识安装使用离线模式（`--skip-resources`）：只克隆知识仓并在本地构建检索索引，
  不恢复固定 commit 的源码快照与官方文档归档（该步骤会访问 gitcode.com）；
  检索与问答不受影响，但知识卡片中的本地源码/文档链接不可用；
- 本仓库的 `master` 由同步脚本维护，请勿直接提交；验证请使用 `validate/*` 分支。
