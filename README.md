# 智训引擎赛事提交源码

当前提交镜像为 `ite-contest-sdk:20261129-primary-metric-v3`。镜像使用官方 Harness SDK 1.0.2，通过 `contest.harness.workspace.v2` 运行。

| 交付项 | 版本 |
| --- | --- |
| 镜像归档 | `ite-contest-sdk-20261129-primary-metric-v3.tar`，319,150,080 字节 |
| 平台 | `linux/amd64` |
| 镜像源码提交 | `d21bbe8a0237600e6862097ad1565d1c0723055c` |
| 镜像 ID | `sha256:3b2f70f9e7d3f559b3db19dc2155629f2a337d58a6b1538cb130540fcfe3805c` |
| tar SHA-256 | `53409194352d7640c602ca49ce05504ff9585797a8fa5e737be8dab0bc85e495` |

A 按 Step 7 从官方父 MLP 续训，以 Macro-F1 选模。B 保留平台父模型。C 在官方 MLP 上使用原分布输出头和低 RUL 残差模块，以 RMSE 选模。A 和 C 的候选均须通过独立验证，提案读取当轮预算和新鲜验证 ID 容量。

最后一次企业赛试运行使用本镜像完成 A、B、C 各 10 轮。

## 源码与运行入口

源码 ZIP 包含与交付镜像匹配的运行模块、赛事入口和相关回归测试。源码清单记录 ZIP 的 SHA-256、逐文件校验值和镜像身份。该镜像此前已经过 `docker load` 及 SDK 入口核验，Windows 与断网 Linux 各通过 76 项回归。[下载源码 ZIP](source-snapshot.zip) · [源码与镜像校验清单](SOURCE_MANIFEST.json)

v3 的直接父镜像为 `ite-contest-sdk:20261129-a-proposal-context-v1`，摘要见校验清单。源码 ZIP 内的 `scripts/Dockerfile.platform` 提供完整平台镜像的构建入口。

容器入口为 `python3 /app/harness.py`，支持 `describe`、`train` 和 `predict`。根目录提供 SDK 入口和协议配置预览。[协议配置](contest-contract.json) · [历史 SDK 接入记录](SDK_FIX_RESULTS.md)
