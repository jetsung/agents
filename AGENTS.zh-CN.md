# 智能体约束

- 中文回复（所有回复与输出均须使用简体中文）
- 提交时不要添加 AI 共同作者标签
- 用中文编写 git 提交信息
- 你的每个推理过程必须完整地以简体中文呈现（包括所有分析步骤、决策原因和详细解释）。你只能始终用简体中文思考和输出，不得使用任何英文。
- 子智能体的工作目录必须位于工作区 `/home/jetsung/workspaces/RustroverProjects/atomcode` 内。委派子智能体时，其隔离/临时目录、检出目录以及任何 `git clone` 目标都必须位于该路径之下——绝不能放在工作区之外（如 `/tmp/<repo>`）；路径不存在时先创建，临时检出用完后清理。

# 环境与工具链

## 环境变量（懒加载）

- **默认不加载任何环境文件**：优先使用原环境（系统 PATH）直接查找和调用工具，避免多余的前置动作。
- **仅当原环境找不到对应软件时**，才在同一条命令里回退加载 mise 环境文件：`set -a; . "$HOME/.env" 2>/dev/null; set +a`，然后重试查找。原因：有些工具（含本 agent 的 Bash）并非交互式 CLI，不会加载 `~/.zshrc`，mise 等通过启动文件导出的 PATH 不在默认环境中；`$HOME/.env` 是它们的兜底来源。
- 回退加载不跨命令保留：下一条命令若仍找不到工具，需在命令内重新加载。

## 工具可用性判定与安装（强制决策树）

- **绝大多数工具已由 [mise](https://mise.jdx.dev) 管理**（`uv`、`node`、`python` 等）。原环境 `command -v <tool>` 找不到，往往只是 shim 目录不在 PATH 里，**绝不等于工具没安装**。
- 需要某个工具时，**严格按以下顺序判定，不得跳步**：
  1. 直接在原环境查找：`command -v <tool>`；找到即直接使用，无需加载任何环境文件。
  2. 原环境找不到 → **此时才**在同一命令里加载 `$HOME/.env` 后重试：`set -a; . "$HOME/.env" 2>/dev/null; set +a; command -v <tool>`。
  3. 仍找不到 → 查 mise shim：`ls -l ~/.local/share/mise/shims/<tool>`，或用绝对路径直接调用 `~/.local/share/mise/shims/<tool> --version` 验证。存在即用绝对路径调用（本 agent 的 PATH 通常不含 shims 目录）。
  4. shim 存在但版本不合适 → 用 `mise use <tool>@<版本>` / `mise exec` 切换；需要安装新工具 → 用 `mise install <tool>` 或 `mise use <tool>@<版本>`。
  5. **只有当确认 mise 完全不管理该工具时**，才考虑其它安装方式；安装前先查 `@CMD.md`，其中若有一行安装命令则优先使用。
- **绝对禁止**：用第三方独立安装脚本安装 mise 已能管理的工具。典型错误：`curl -LsSf https://astral.sh/uv/install.sh | sh`（uv 早已由 mise 管理，且 shim 一直可用）。这类操作会造成多套版本来源并存、PATH 优先级混乱。
- **反面案例（真实发生，引以为戒）**：本 agent 曾因 `command -v uv` 为空，未查 mise shim 就执行 astral 安装脚本，妄图装 uv 0.13.9；而 mise 已装 uv 0.13.8 且 shim 可用。幸被用户中断，事后清理了重复的独立二进制。教训：**PATH 里找不到 ≠ 没装；先查 shim，再谈安装。**

# Git 推送规则

- 除非特别说明，否则不得主动推送到 Git 托管平台。
- 在测试 GitHub Actions 时，若 `git remote` 中存在 github 地址（`github`），除非特别说明，否则默认执行 `git push github <branch>`。

# 网络规则（中国网络代理）

当环境变量 `IS_CHINA` 的值为 `1`（中国网络环境）时，在使用 WebFetch 等工具抓取网页或下载文件**之前**，必须先检查 `IS_CHINA` 的值：若为 `1` 且链接命中下方「代理域名清单」中的域名，先在其前面添加前缀 `https://filetas.asfd.cn`，**然后再执行**抓取。严禁先发起请求、失败后再补充代理前缀。

## 代理域名清单

| 域名 | 改写示例 |
| --- | --- |
| raw.githubusercontent.com | `https://filetas.asfd.cn/https://raw.githubusercontent.com/xxx` |
| github.com | `https://filetas.asfd.cn/https://github.com/xxx` |

后续发现其他需要走代理的域名，直接在上表末尾追加一行即可（仅填域名与示例）。

若访问未在清单中的域名或链接失败（如超时、连接被重置），可先按上述方式将该域名加入清单并加前缀 `https://filetas.asfd.cn` 后，重新抓取尝试。

## Docker 镜像拉取

在拉取 Docker 镜像（`docker pull`，以及 `docker run`、`docker compose up/pull` 等隐含的镜像拉取）时，**必须**先检查 `IS_CHINA` 的值：若为 `1`（中国网络环境），**不要**直接执行 `docker pull` 或 `docker compose pull`，改用 `docker-mtrans` CLI：

```bash
# 单个镜像：通过远程流水线先把镜像复制到目标注册表，再拉回本地并还原为源镜像名——两步一气呵成
docker mtrans spull <源镜像>

# Compose：从 compose 文件提取全部镜像并串行执行 spull（任一失败立即停止）
docker mtrans compose spull [-f <compose文件>...]
```

- 将 `docker pull <镜像>` 替换为 `docker mtrans spull <镜像>`；本地最终得到的镜像名不变。
- 凡由 compose 触发的拉取（`docker compose pull`，或 `docker compose up` 拉取缺失镜像），先用 `docker mtrans compose spull` 替代；待镜像全部就绪后，再正常执行 `docker compose up`。
- 若 `docker mtrans` 未安装，先执行安装：`curl -fsSL https://mtrans.gcli.cn/install.sh | bash`（文档：https://mtrans.gcli.cn）。
- 仅当 `IS_CHINA` 不为 `1`，或镜像已存在于本地时，才回退使用普通的 `docker pull`。

## Docker 镜像构建

在构建镜像（任何基于 `Dockerfile` 的构建，如 `docker build`、`docker compose build`）时，**必须**先确保基础镜像（以及 `FROM`、`COPY --from` 等引用到的所有镜像）在本地可用：逐一判断镜像是否已存在于本地（如 `docker image inspect <镜像>`），不存在时才用上述 `docker mtrans` 方式拉取（`docker mtrans spull <镜像>`），再执行构建。**不要**让 `docker build` / `docker compose build` 自行直接拉取镜像。

# 命令行工具清单
以下命令行工具已在当前环境收录（含安装脚本与短链），清单见：
@CMD.md
开发中可优先使用这些命令行工具（如 fd、ast-grep、yq 等）。若工具未安装，按 @CMD.md 中的一键安装命令（`TOOLS` 清单 + `curl -fsSL https://fx4.cn/<短码> | bash`）安装后再调用。
@RTK.md
