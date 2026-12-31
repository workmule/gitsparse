# gitsparse

[English](README.md) | **简体中文**

一个 Go 单二进制 CLI：从 Git 仓库中**只拉取指定目录或 glob 文件**，直接拷贝到任意 `-output` 目录，不下载完整历史。核心机制是 **shallow fetch（`--depth=1`）浅拉取** + 可选的 **cone sparse-checkout 稀疏检出**（`snip` 模式）+ 按 `repo|ref|mode` 复用的**本地缓存** + 路径拷贝；自带重试、超时与 Git LFS 支持。适合 CI/CD 流水线与大型 monorepo：只取构建需要的那部分，省带宽和时间。

```bash
go install github.com/workmule/gitsparse@latest
gitsparse -repo https://github.com/numpy/numpy.git -ref main -dirs numpy -output ./numpy
```

## 与原生 git 方案对比

| 方案 | 得到什么 |
|---|---|
| `git clone` / 下载 tarball | 整个仓库（含历史），不管你只需要几个目录 |
| `git sparse-checkout` | 需要自己 `init`/`set` 的稀疏工作区；没有独立输出目录、重试和缓存复用 |
| `git clone --filter=blob:none --sparse` | 依赖服务端 partial clone 支持与 Git 2.25+；拿到的仍是仓库而非纯文件目录 |
| `gitsparse` | 一条命令 → 指定目录/glob 文件拷贝到 `-output`；带缓存、重试、超时；`full` 模式 Git 2.0+ 即可 |

## 特性

- **浅拉取** — 使用 `fetch --depth=1`，不拉取完整历史
- **多种拉取模式** — `full`（全量浅检出，兼容性最好）与 `snip`（sparse-checkout cone，Git 2.25+）；`auto` 按本地 Git 版本自动选择
- **目录或 glob 文件** — `-dirs` 整目录拷贝，`-files` 按 glob 匹配并保留原目录结构
- **本地缓存复用** — 同一 `repo + ref + mode` 的 git 仓库缓存复用，二次拉取只需 `fetch + reset`，秒级完成
- **自动重试** — 网络步骤（fetch / LFS pull）失败或超时后自动重试，另有清理工作目录后的整体重试
- **超时控制** — 可为单条 git 命令与整次运行分别设置超时
- **Git LFS 支持** — 自动检测 LFS 文件并按需拉取大文件（仅指定路径）
- **缓存自动清理** — 超过 TTL 的缓存条目自动清理

## 拉取模式

| `-mode` | 行为 | Git 要求 |
|---|---|---|
| `full`（默认） | `git init` + `fetch --depth=1` + checkout，再拷贝指定路径到 `-output` | 2.0+ |
| `snip` | `sparse-checkout init --cone` + `set <dirs>`，只检出指定目录 | 2.25+ |
| `auto` | Git ≥ 2.25 选 `snip`，否则选 `full`；日志打印决策原因 | 两者皆可 |

## 适用场景

- CI/CD 流水线中只拉取构建所需的子目录
- 从大型 monorepo 中提取部分代码
- 快速查看大型仓库中某个目录的内容
- 网络带宽受限环境下按需拉取

## 安装

### 方式一：`go install`（推荐）

```bash
go install github.com/workmule/gitsparse@latest
```

安装后，二进制文件 `gitsparse` 会放在 `$GOPATH/bin`（或 `$GOBIN`）目录下，确保该目录已加入 `PATH`：

```bash
# 确认安装
gitsparse -h
```

### 方式二：从源码构建

```bash
git clone git@github.com:workmule/gitsparse.git
cd gitsparse
go build -o gitsparse .
```

### 方式三：`go run` 直接运行

无需安装，直接运行：

```bash
go run github.com/workmule/gitsparse@latest \
    -repo https://github.com/numpy/numpy.git \
    -ref main \
    -dirs numpy
```

### 前置依赖

- **Go** 1.22+（仅构建时需要）
- **Git** 2.0+ 可用 `full`；`snip` 需 2.25+（见 [Git 版本兼容性](#git-版本兼容性)）
- **Git LFS**（可选，仓库包含 LFS 文件时需要）

## 使用方法

### 基本用法

```bash
gitsparse -repo <仓库URL> -ref <分支/标签/commit> [-dirs <目录1,目录2,...>] [-files <pattern1,pattern2,...>]
```

`-dirs` 与 `-files` 至少给一个，也可组合使用。

### 参数说明

| 参数 | 默认值 | 说明 |
|---|---|---|
| `-repo` | （必填） | Git 仓库 URL |
| `-ref` | （必填） | Git 引用：分支名、标签名或 commit SHA |
| `-dirs` | （可选） | 要拉取的目录路径（整目录拷贝），多个用逗号分隔；与 `-files` 至少给一个 |
| `-files` | （可选） | 要拉取的文件路径或 glob 模式，如 `common/protocol/*.xml`，多个逗号分隔；输出保持原目录结构；匹配项位于 `-dirs` 目录内时跳过（整目录已覆盖） |
| `-mode` | `full` | 拉取模式：`full`、`snip`、`auto`（见[拉取模式](#拉取模式)） |
| `-output` | `.` | 输出目录 |
| `-timeout` | `1m` | 单条 git 命令的超时时间；`0` = 不限时 |
| `-total-timeout` | `0` | 整次运行的总超时；`0` = 不限时 |
| `-retries` | `3` | 网络步骤（fetch / LFS pull）失败后的重试次数 |
| `-fetch-retries` | `1` | FetchRepo 整体重试次数（清理工作目录后重跑）；`0` = 不整体重试 |
| `-cache-dir` | `$TMPDIR/gitsparse-cache` | 缓存根目录（通常为 `/tmp/gitsparse-cache`） |
| `-cache-ttl` | `24h` | 缓存 TTL；超过此时间的条目自动清理；`0` = 不清理 |
| `-no-cache` | `false` | 跳过缓存，强制重新拉取 |
| `-no-lfs` | `false` | 跳过 Git LFS 拉取（LFS 文件将保持为指针，非真实内容） |
| `-skip-missing-dirs` | `false` | `-dirs` 中仓库里不存在的目录跳过而不报错 |
| `-skip-missing-files` | `false` | `-files` 中无匹配文件的 pattern 跳过而不报错 |
| `-list-modes` | `false` | 打印可用拉取模式后退出 |
| `-version` | `false` | 打印版本号后退出 |

### 示例

拉取 NumPy 的 `numpy` 目录：

```bash
gitsparse \
    -repo https://github.com/numpy/numpy.git \
    -ref main \
    -dirs numpy \
    -output ./output
```

拉取多个目录：

```bash
gitsparse \
    -repo https://github.com/microsoft/vscode.git \
    -ref main \
    -dirs src/vs,build \
    -output ./vscode-src
```

按 glob 模糊匹配拉取文件（输出保持目录结构，仅拷贝匹配文件）：

```bash
gitsparse \
    -repo https://github.com/numpy/numpy.git \
    -ref main \
    -files "numpy/*.py,numpy/py.typed" \
    -output ./numpy-files
```

`-dirs` 与 `-files` 可组合使用：整目录 + 指定类型文件；匹配项落在 `-dirs` 目录内时自动去重不重复拷贝。

拉取特定 commit：

```bash
gitsparse \
    -repo https://github.com/pytorch/pytorch.git \
    -ref a1b2c3d4e5f6 \
    -dirs torch \
    -output ./torch
```

自动选择模式、跳过缓存、设置超时和重试：

```bash
gitsparse \
    -repo https://github.com/numpy/numpy.git \
    -ref main \
    -dirs numpy \
    -mode auto \
    -no-cache \
    -timeout 10m \
    -total-timeout 30m \
    -retries 5
```

### 使用 Makefile

项目附带 Makefile，方便快速测试：

```bash
# 使用默认配置测试（拉取 numpy）
make run

# 自定义参数
make run REPO=https://github.com/pytorch/pytorch.git REF=main DIRS=torch

# 构建二进制（先跑各项检查）
make build

# 清理输出
make clean

# 清理所有缓存
make clean-cache
```

## 工作流程

```
1. 缓存检测 + 拉取仓库   → 首次: git init + remote add + fetch --depth=1 --no-tags origin <ref>
                            + checkout FETCH_HEAD（snip 另加 sparse-checkout init --cone + set <dirs>）
                            缓存命中: fetch --depth=1 + reset --hard（snip 重新应用 sparse 配置）
2. LFS pull (检测到 LFS 文件) → git lfs pull --include=<dirs,globs>，仅拉取指定路径的大文件
3. 拷贝到输出目录          → 先整目录，再拷贝 glob 匹配文件（与 -dirs 去重）
4. 清理过期缓存            → 删除超过 TTL 的缓存条目
```

> **设计说明**：v2.0 起废弃 v1.x 手写 `sparse-checkout` 配置的脆弱做法，改为完整浅拉取到缓存目录、再拷贝指定子目录；`--depth=1` 只下载最新提交的对象，本地 checkout 不增加网络流量。v2.1 起在 Git 版本支持的环境提供 `snip` 模式，用 cone sparse-checkout 节省检出时间与磁盘占用。

## Git 版本兼容性

- **`full`** 只使用基础 git 命令（`init` / `remote` / `fetch` / `checkout` / `reset`），Git 2.0+ 完全支持
- **`snip`** 依赖 `git sparse-checkout init --cone`（Git 2.25+）；版本不足时报错并提示改用 `-mode full`
- **`auto`** 启动时解析 `git --version`：≥ 2.25 选 `snip`，否则（或版本串无法解析）保守选 `full`
- 启动日志会打印 Git 版本：`[git] git version x.y.z`，便于流水线环境排查。发行版可能裁剪特性，遇到这种情况显式指定 `-mode full` 即可绕过

## 缓存机制

- 缓存 key = `repo|ref|mode` 的 SHA-256 哈希前 12 位；模式参与 key 是因为 `full`（全量检出）与 `snip`（sparse 检出）的工作区互不兼容
- 缓存目录是一个完整的 git 仓库（含工作区）；`-dirs` 与 `-files` 共享同一份缓存
- 缓存命中时执行 `git fetch --depth=1 origin <ref>` + `git reset --hard` 更新；缓存缺失或损坏则重新拉取
- fetch 失败会按 `-retries`（子步骤）与 `-fetch-retries`（整体，清理工作目录后重跑）重试，用尽后本次运行失败
- 可通过 `-cache-ttl` 设置缓存过期时间，或 `-no-cache` 完全禁用缓存

## License

MIT
