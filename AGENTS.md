# ErisPulse-1Panel 开发事项

你必须遵守以下规则：

## 协议与兼容
- 1. 1Panel 应用商店集成（v2 应用格式）：`apps/erispulse/`（data.yml + latest/）为商店条目，`appstore/` 为上游商店结构镜像；key 固定 `erispulse`，字段语义遵循 1Panel 应用规范
- 2. 应用版本与 SDK 发布版本、Docker 镜像 tag 同步递增；`latest/docker-compose.yml` 镜像为 `erispulse/erispulse`，支持 amd64/arm64；data.yml 多语言描述键不得缺语言
- 3. `scripts/install.sh` / `uninstall.sh` 幂等可重跑；Dashboard token 安装时设置，不硬编码凭据、不写入仓库；安装路径与端口参数化
- 4. `worker/` 为 Cloudflare Worker 安装引导页（wrangler 部署）：页内 GITHUB_RAW 指向本仓 main，引用的脚本/资源路径必须在该分支真实可达；文案多语言键表同步

## 代码与测试
- 5. 注释只写客观事实，不写设计缘由与历史叙事；行为参数（版本号/端口/镜像 tag）集中在 data.yml 与 compose 文件，不散落硬编码
- 6. 脚本改动须验证安装/卸载全流程；异常路径留痕，失败不静默；Worker 改动经 `wrangler dev` 本地验证

## 文档与发布
- 7. README 分语言（英 README.md + 中 README.zh-CN.md + 繁中/日/俄），简洁事实式；安装步骤与 worker 页文案、脚本行为一致
- 8. 用户可感知变更记净差异，不记过程；商店条目变更随 SDK 发版节奏提交，不提前引用未发布的镜像 tag

## 提交信息
- 9. 一行主题：Conventional Commits 类型前缀 + 中文概述；禁括号副标题、禁过程状态注记；细节归 CHANGELOG