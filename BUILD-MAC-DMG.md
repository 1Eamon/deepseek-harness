# DeepSeek Harness · macOS DMG 出包指南（GitHub Actions 云端出包）

适用读者：拿到（改造版）deepseek-harness 源码、需要打出 mac 安装包发给用户的人。

**全程免费，不需要 Mac 机器，不需要苹果开发者账号。**

## 原理（30 秒版）

GitHub 给每个免费账号提供云端 macOS 主机（Apple Silicon）。把仓库放在 GitHub 上，用一条流水线（`.github/workflows/build-mac-dmg.yml`）在云端完成编译打包，产出 DMG。你本地只需要：浏览器 + git（改代码时才需要）。

## 你会得到什么 / 限制

| 项 | 说明 |
| --- | --- |
| 产物 | 未签名 DMG，如 `deepseek-harness-0.3.0-rc.2-mac-arm64-unsigned.dmg`（约 270 MB） |
| 适用机器 | **Apple Silicon Mac**（M1/M2/M3/M4），**macOS 14 及以上**。Intel Mac 见附录 B |
| 首次打开 | 用户需在终端执行一条 `xattr` 命令（见第 6 步，直接把那段话发给用户） |
| 费用 | 免费。但 macOS 云主机按 **10 倍**扣分钟：免费额度每月约 200 实际分钟，每次出包约 15~25 分钟，**每月大约能出 10 次包**，省着用 |
| 想要「双击直接打开」 | 唯一途径是 Apple Developer Program（$99/年）做签名 + 公证，无其他捷径 |

---

## 第 1 步 · 注册 GitHub 账号

打开 <https://github.com/signup>，邮箱注册即可，选 **Free** 免费计划。

## 第 2 步 · Fork 仓库

1. 登录后打开改造版仓库：<https://github.com/1Eamon/deepseek-harness>
2. 点右上角 **Fork** → **Create fork**（名字保持默认即可）。
3. 打开你 fork 后仓库的 **Actions** 标签页。若出现黄色提示 "Workflows aren't being run on this forked repository"，点 **I understand my workflows, go ahead and enable them**。

> 仓库已自带出包流水线 `.github/workflows/build-mac-dmg.yml` 和本指南。
> 如果你 fork 的是官方版 `deepseek-ai/deepseek-harness`（没有这个流水线），按**附录 A**自己添加。

## 第 3 步 · 创建个人访问令牌（PAT）

令牌用于本地 `git push` 时当密码用（GitHub 已不接受账号密码推送）。

1. 右上角头像 → **Settings** → 左侧拉到最底 **Developer settings** → **Personal access tokens** → **Tokens (classic)** → **Generate new token (classic)**
2. Note 随便填（如 `dsh-build`）；Expiration 建议 90 天或自定义更长
3. 勾选两个权限：**repo**（整个 repo 组）和 **workflow**
4. 点 **Generate token**，**立刻复制**生成的 `ghp_` 开头字符串（页面只显示这一次）

## 第 4 步 · 本地克隆 + 改代码 + 推送

Windows 本地需先装 git（<https://git-scm.com>，一路默认）。

```bash
git clone https://github.com/<你的用户名>/deepseek-harness.git
cd deepseek-harness

# 修改源码（桌面端应用主要在 apps/desktop/ 下）

git add -A
git commit -m "feat: my modification"
git push
```

推送时 Git 会要求登录：

- **Username**：你的 GitHub 用户名
- **Password**：粘贴第 3 步的**令牌**（不是 GitHub 登录密码）

改代码注意：

- **根目录 `package.json` 与 `apps/desktop/package.json` 的 `version` 必须完全一致**，否则打包校验直接失败。改版本号时两边同步改。
- DMG 文件名里的版本号就来自这里（如 `deepseek-harness-0.3.0-rc.2-mac-…-unsigned.dmg`）。

push 常见报错：

- `403` 且提到 workflow：令牌没勾 **workflow** 权限（推 `.github/workflows/` 下的文件必须有它），重新生成令牌
- `403` 且提到 repository：令牌没勾 **repo** 权限

## 第 5 步 · 触发出包流水线

**网页方式（推荐）**

1. 你的仓库 → **Actions** 标签 → 左侧列表选 **Build macOS DMG (unsigned)**
2. 右侧点 **Run workflow** → Branch 选 `master` → 点绿色 **Run workflow**
3. 等约 **15~25 分钟**，出现绿色 ✓ 即成功

**API 方式（可选，适合写脚本）**

```bash
curl -X POST \
  -H "Authorization: Bearer <你的令牌>" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/<你的用户名>/deepseek-harness/actions/workflows/build-mac-dmg.yml/dispatches \
  -d '{"ref":"master"}'
```

返回 `204` 即触发成功。之后在 Actions 页面看进度。

## 第 6 步 · 下载产物 + Mac 端安装

1. 进入完成的 run 详情页（Actions → Build macOS DMG (unsigned) → 点最新那条运行记录）
2. 页面底部 **Artifacts** 区域下载 `mac-arm64-unsigned-dmg-r*****`（约 270 MB），下载下来是个 **zip**
3. 解压 zip 得到 `.dmg` 文件，把它通过网盘/微信等发给你的用户
4. ⚠️ artifact 只保留 **14 天**，过期不用慌，重新跑一次流水线再生成即可

**Mac 用户安装步骤（把这段原样发给用户）**

```text
1. 双击 DMG 挂载，把「DeepSeek Harness」拖入 Applications 文件夹
2. 先不要双击打开！打开「终端」(Terminal)，粘贴执行：
   xattr -cr "/Applications/DeepSeek Harness.app"
   （可能要求输入一次开机密码）
3. 推出 DMG，回到 Applications 双击打开 App
4. 若系统仍提示「无法验证开发者」：
   系统设置 → 隐私与安全性 → 点「仍要打开」
```

## 以后每次出包

```
改代码 → git add/commit/push → Actions 点 Run workflow → 下载新 DMG
```

想 push 后**自动**出包：编辑 `.github/workflows/build-mac-dmg.yml`，把 `push:` 那两行注释放开（注意每次 push 都会消耗 macOS 分钟数）。

## 常见问题

| 问题 | 处理 |
| --- | --- |
| Run 失败（红 ✗） | 点进 run 看哪个 step 变红；打包失败时会额外上传 `macos-package-logs-*` 日志 artifact，下载后可定位失败阶段 |
| Actions 里没有 Run workflow 按钮 | 先按第 2 步第 3 点启用 Actions |
| 分钟额度用完 | 每月 1 号重置；平时别跑无关 workflow（本仓库已默认禁用会随 push 自动触发的上游 CI） |
| push 又误触发一堆 CI | Actions → 点对应 workflow → 右上 `⋯` → **Disable** |

## 附录 A · 给官方版仓库自建出包流水线

在仓库新建 `.github/workflows/build-mac-dmg.yml`，内容如下（提交推送即可，需令牌带 workflow 权限）：

```yaml
name: Build macOS DMG (unsigned)

on:
  workflow_dispatch:
  # push:
  #   branches: [master]

permissions:
  contents: read

concurrency:
  group: macos-dmg-unsigned
  cancel-in-progress: true

env:
  DSH_TELEMETRY_DISABLED: '1'

jobs:
  package-mac-arm64-unsigned:
    name: Package Desktop · macOS arm64 · unsigned
    runs-on: macos-latest
    timeout-minutes: 150
    defaults:
      run:
        shell: bash
    steps:
      - uses: actions/checkout@v7.0.1
        with:
          persist-credentials: false
      - uses: pnpm/action-setup@v5.0.0
      - uses: actions/setup-node@v7.0.0
        with:
          node-version: '^24.22.3'
          cache: 'pnpm'
      - name: Install locked dependencies
        run: pnpm install --frozen-lockfile
      - name: Build unsigned macOS DMG
        run: pnpm run package:desktop:mac:arm64:unsigned
      - name: Upload DMG
        if: ${{ !cancelled() }}
        uses: actions/upload-artifact@v7.0.1
        with:
          name: mac-arm64-unsigned-dmg-r${{ github.run_id }}
          path: apps/desktop/.desktop-build/targets/mac-arm64/unsigned-artifacts/*.dmg
          if-no-files-found: error
          retention-days: 14
      - name: Upload packaging logs
        if: ${{ failure() }}
        uses: actions/upload-artifact@v7.0.1
        with:
          name: macos-package-logs-${{ github.run_id }}-${{ github.run_attempt }}
          include-hidden-files: true
          path: apps/desktop/.desktop-build/packaging-runs/
          if-no-files-found: warn
          retention-days: 7
```

## 附录 B · Intel Mac（x64）出包

复制 workflow 里的 job，改三处：

- job 名 / artifact 名（如 `mac-x64-unsigned-dmg-r${{ github.run_id }}`）
- 打包命令：`pnpm run package:desktop:mac:x64:unsigned`
- 产物路径：`apps/desktop/.desktop-build/targets/mac-x64/unsigned-artifacts/*.dmg`

`runs-on: macos-latest`（arm64 主机）不用改——仓库脚本支持在 Apple Silicon 上通过 Rosetta 编译 x64 目标。

> 顺带：仓库也有 Windows 版脚本 `pnpm run package:desktop:win:x64:unsigned`，可仿照此 workflow 在 `windows-latest` runner 上出未签名 exe（Windows runner 按 2 倍扣分钟，比 macOS 便宜）。
