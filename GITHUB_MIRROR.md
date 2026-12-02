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
- 本仓库的 `master` 由同步脚本维护，请勿直接提交；验证请使用 `validate/*` 分支。
