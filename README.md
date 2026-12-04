# CANNBot · tilelang2ascendc-ops-generator（GitHub 镜像）

本仓库是 [cann/cannbot](https://gitcode.com/cann/cannbot) 的 GitHub 只读镜像。
当前 GitHub 侧**仅面向 OpenCode**，用于浏览、安装和验证
[`tilelang2ascendc-ops-generator`](plugins-community/tilelang2ascendc-ops-generator)
算子生成插件；仓内其他插件和内容随上游镜像存在，但不在 GitHub 提供支持。

- 上游开发、Issue、PR：[GitCode `cann/cannbot`](https://gitcode.com/cann/cannbot)
- 镜像差异与同步说明：[GITHUB_MIRROR.md](GITHUB_MIRROR.md)
- 插件详细说明（上游）：[quickstart.md](plugins-community/tilelang2ascendc-ops-generator/quickstart.md)
- 当前镜像版本：见 [Releases](https://github.com/xxzz1105/cannbot-opencode/releases)

> 请勿使用上游 README 中的 npm 安装命令：它会回源 GitCode，不适用于本镜像。
> GitHub 侧请使用下面的脚本安装方式。

## 插件能力

`tilelang2ascendc-ops-generator` 在 OpenCode 中按 7 个 Phase 自动完成 Ascend C
算子开发：

```text
Phase 0  参数确认 + 平台识别
Phase 1  环境准备 + 工程初始化
Phase 2  Case 精简
Phase 3  设计表达（TileLang / 直接调用）
Phase 4  AscendC 生成与验证
Phase 5  性能分析
Phase 6  全量验证
Phase 7  Trace 记录 + 知识演进
```

## 安装

### 前置条件

- 已安装 [OpenCode](https://opencode.ai)；
- `git`、`bash`、`python3`（知识安装要求 Python ≥ 3.10）；
- 生成、编译、运行算子需要 CANN Toolkit（建议 ≥ 9.0.0）与 NPU；
  **仅安装插件不需要 CANN**；
- 能访问 GitHub。安装过程不会访问 gitcode.com。

### 1. 克隆镜像（含子模块）

```bash
git clone --recurse-submodules --shallow-submodules \
  https://github.com/xxzz1105/cannbot-opencode.git ~/cannbot-opencode
```

### 2. 安装到算子工程

```bash
cd /path/to/your/operator-project
bash ~/cannbot-opencode/plugins-community/tilelang2ascendc-ops-generator/init.sh \
  project opencode
```

默认安装到当前目录；也可以显式指定目标：

```bash
bash ~/cannbot-opencode/plugins-community/tilelang2ascendc-ops-generator/init.sh \
  project opencode /path/to/your/operator-project
```

全局安装：

```bash
bash ~/cannbot-opencode/plugins-community/tilelang2ascendc-ops-generator/init.sh \
  global opencode
```

安装成功时健康检查输出 `All checks passed`。

### 3. 启动

```bash
cd /path/to/your/operator-project
opencode
```

输入示例：

```text
生成ascendC算子，npu=0，算子描述文件为 /path/to/op.py，输出到 /path/to/output/
```

## 知识库说明

默认安装固定知识库 `cannbot-knowledge`（从 GitHub 镜像克隆到
`~/cannbot-opencode/vendor/cannbot-knowledge`），并在本地构建检索索引。

GitHub 镜像使用**离线知识模式**：不恢复官方文档归档和固定 commit 源码快照
（该步骤会访问 GitCode / 华为 OBS）。知识检索、问答和 Phase 7 知识演进不受影响；
知识卡中的本地源码/文档链接不可用。

```bash
INIT=~/cannbot-opencode/plugins-community/tilelang2ascendc-ops-generator/init.sh

# 跳过知识安装
bash "$INIT" project opencode --no-knowledge

# 更新已有知识库（git pull --ff-only，并校验/重建索引）
bash "$INIT" project opencode --knowledge-update

# 使用已有的知识 checkout
bash "$INIT" project opencode --knowledge-root /path/to/cannbot-knowledge
```

需要完整源码/文档证据时，在能访问 GitCode / OBS 的环境执行：

```bash
bash ~/cannbot-opencode/vendor/cannbot-knowledge/get_resources.sh --all
```

## 安装产物

项目级安装会在目标工程生成：

```text
.opencode/
├── AGENTS.md
├── agents/
├── hooks/
├── knowledge/
├── plugin/
├── skills/
└── workflows/
```

同时把 `asc-devkit` 链接到工程根目录。

## 仓库关系

| 仓库 | 用途 |
|------|------|
| [`cannbot-opencode`](https://github.com/xxzz1105/cannbot-opencode) | 本仓，上游 `cann/cannbot` 的 GitHub 镜像 |
| [`cannbot-skills`](https://github.com/xxzz1105/cannbot-skills) | Skills 镜像（本仓子模块） |
| [`cannbot-knowledge`](https://github.com/xxzz1105/cannbot-knowledge) | 固定知识库镜像 |
| [`asc-devkit`](https://github.com/xxzz1105/asc-devkit) | Ascend C 开发套件镜像 |

## 只读镜像约定

- `master` 由同步脚本维护，请勿直接提交；
- GitHub 侧验证请使用 `validate/*` 分支；
- 开发与贡献请前往 GitCode 主仓；
- 同一上游版本下，镜像只修改了下载地址、子模块路径和 README，移除了评测语料子模块，
  并采用知识离线模式；插件生成逻辑与上游一致。

## 许可证

与上游一致，详见 [LICENSE](LICENSE)。
