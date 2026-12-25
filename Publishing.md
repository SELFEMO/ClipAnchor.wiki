# Publishing · 构建与发布

[English](#english) | [简体中文](#简体中文)

```mermaid
flowchart TD
    A["Cargo.toml · product version"] --> B["Sync npm · 同步版本"]
    B --> C["Tauri desktop builds · 分平台构建"]
    C --> D["release/ · 汇总安装包"]
    D --> E["Upload and verify assets · 上传并核对安装包"]
    E --> F["GitHub Release · published"]
    F --> G{"Stable tag? · 正式标签？"}
    G -->|Yes| H{"Version and assets valid? · 版本与资产有效？"}
    H -->|Yes| K["Cask · Both DMGs required · 两份 DMG 齐备"]
    H -->|Yes| L["Formula · Pin each DEB separately · 分架构固定 DEB"]
    K --> I["One commit if changed · 有变更时一次提交"]
    L --> I
    H -->|No| M["Stop all writes · 终止整次写入"]
    G -->|No| J["Skip tap · 跳过分发"]
```

## English

> [!NOTE]
> This checklist uses `release-vX.Y.Z` for a stable release. Packaging is local. Publishing a release on GitHub is a separate step. For installation see [Download](Download#english).

### 1. Set the version

Set `[package].version` in `src-tauri/Cargo.toml` to `X.Y.Z` using three decimal numbers without leading zeros. Match the ClipAnchor entry in `src-tauri/Cargo.lock` and run `npm run version:sync` to sync both npm files. Tauri inherits Cargo’s version.

### 2. Build on the corresponding hosts

Use the same commit on every host. Prepare the [build environment](Development#english) first. These commands describe the source tree’s capabilities. Check [GitHub Releases](https://github.com/SELFEMO/ClipAnchor/releases) for actual assets. A build script alone does not establish hardware verification.

From the repository root, run these commands one line at a time (use `cmd.exe` on Windows). The last line builds only for the host. Cleaning removes dependencies and Rust outputs, preserving lockfiles and the existing `release/` directory.

```text
npm run clean
npm install --registry=https://registry.npmmirror.com
npm run desktop:build
```

For explicit targets, replace **only the last line**. Each `:all` script builds and collects the first architecture before starting the second and stops on failure. Clean and install once per batch.

| Host | x64 | ARM64 | Both in order |
|---|---|---|---|
| Windows | `npm run desktop:build:windows-x64` | `npm run desktop:build:windows-arm64` | `npm run desktop:build:windows:all` (x64 → ARM64) |
| macOS | `npm run desktop:build:macos-x64` | `npm run desktop:build:macos-arm64` | `npm run desktop:build:macos:all` (ARM64 → x64) |
| Linux | `npm run desktop:build:linux-x64` | `npm run desktop:build:linux-arm64` | `npm run desktop:build:linux:all` (x64 → ARM64) |

Tauri writes bundles under `src-tauri/target/release/bundle/` for the host or `src-tauri/target/<target-triple>/release/bundle/` for explicit targets. The collector puts the following files in `release/`. Replace `<arch>` with the lowercase architecture name.

- **Windows** produces three installers per architecture, `ClipAnchor_Windows_<arch>.exe` (NSIS), `ClipAnchor_Windows_<arch>_en-US.msi` and `ClipAnchor_Windows_<arch>_zh-CN.msi`. The dual build gives six files for `x64` and `arm64`. To include `x86`, append `npm run desktop:build:windows-x86` as a separate step for nine files in total.
- **macOS** requires `rustup target add aarch64-apple-darwin x86_64-apple-darwin` for both architectures. Expect `ClipAnchor_macOS_<arch>.app` and `ClipAnchor_macOS_<arch>.dmg` for each of `arm64` and `x64`. Distribute the DMG with **ClipAnchor.app** inside.
- **Linux** produces `ClipAnchor_Linux_<arch>.deb` and `ClipAnchor_Linux_<arch>.rpm` for each requested architecture (`x64`, `arm64`), four packages for both. For a dual build on Ubuntu amd64, first run `rustup target add x86_64-unknown-linux-gnu aarch64-unknown-linux-gnu` and `bash scripts/prepare-linux-arm64.sh` to prepare the GNU targets and ARM64 cross toolchain.

#### Portable directories

After a regular host build, run `node scripts/package-portable.mjs` to create `portable/ClipAnchor/`. Windows packaging requires that host build. Keep `ClipAnchor.portable` beside `clipanchor.exe`. Use a fresh output directory to keep existing data intact.

After an explicit Linux target build, run the matching line below before cleaning. The default outputs are `release/portable/ClipAnchor_Linux_x64/` and `release/portable/ClipAnchor_Linux_arm64/` respectively.

```bash
node scripts/package-portable.mjs --target x86_64-unknown-linux-gnu
node scripts/package-portable.mjs --target aarch64-unknown-linux-gnu
```

### 3. Check the artwork and DMG

- Edit `design/clipanchor-logo.svg` and export `clipanchor-logo-4k.png` at 4096 × 4096. Derive the platform PNG, ICO and ICNS assets, app and site icons from the same artwork. Check the tray size too.
- Edit `design/dmg-background.svg` and export `dmg-background-4k.png` at 4096 × 2560 with 460.8 DPI. Copy it to `src-tauri/macos/dmg-background.png`. Keep the 640 × 400 point window and icon centers (158, 125) and (482, 125) in `tauri.macos.conf.json` aligned with the arrow.
- Build in a logged-in Finder session. Allow Finder automation when prompted. Open the image, verify both versions, the icon, the link to `/Applications` and both instruction lines with the path bar visible. Eject the image. Developer ID signing and notarization are not configured.

### 4. Verify the release assets

1. Select only installers collected for this release. The `release/` directory can contain older files. Keep the SHA-256 printed for each Windows and Linux package in this build’s collection log.
2. Upload the selected installers to **one GitHub release draft**. Exclude unpacked `.app` directories, user data and old files. The current workflow requires no separate checksum manifest.
3. **In the draft**, check that each expected filename occurs once and its `state` is `uploaded`. The GitHub `digest` must be `sha256:` followed by 64 hexadecimal digits. Compare the hash with the local installer and the current Windows or Linux collection log where applicable. Resolve discrepancies before publishing.
4. **After publishing**, check that each asset’s final `browser_download_url` exactly matches `https://github.com/SELFEMO/ClipAnchor/releases/download/<tag>/<filename>` using the published stable tag and filename.

Mention in the release notes that ClipAnchor 1.0.2 still expects `SHA256SUMS`. For the first upgrade to a release without that manifest, users should install manually or upgrade through Homebrew if they installed with it. See [Updates](Updates#english).

### 5. Publish and check the tap

1. In [ClipAnchor’s Actions secrets](https://github.com/SELFEMO/ClipAnchor/settings/secrets/actions) set `HOMEBREW_TAP_TOKEN` separately. Use a fine-grained PAT limited to [SELFEMO/homebrew-tap](https://github.com/SELFEMO/homebrew-tap) with **Contents → Read and write**. The owner needs permission to push to the default branch. Keep the value out of documentation, commands and logs.
2. Tag the commit containing the [workflow](https://github.com/SELFEMO/ClipAnchor/blob/main/.github/workflows/homebrew.yml) and [templates](https://github.com/SELFEMO/ClipAnchor/tree/main/.github/homebrew). Use exactly `release-vX.Y.Z` for Cargo `X.Y.Z` and leave **Set as a pre-release** off. The `published` event triggers the workflow. Tags starting with `pre-release-v` and GitHub prereleases are skipped.
3. Check the tap commit against the rules below. The current workflow can update both recipes in a single commit. For an existing release, check the actual assets and tap recipes to see which architectures are available.
   - **macOS Cask** (`Casks/clipanchor.rb`) updates only when both `ClipAnchor_macOS_arm64.dmg` and `ClipAnchor_macOS_x64.dmg` are uploaded for the same version. Each has its own SHA-256. If either is missing or still uploading, the cask stays unchanged.
   - **Linux Formula** (`Formula/clipanchor.rb`) pins the version, URL and SHA-256 independently for `ClipAnchor_Linux_x64.deb` and `ClipAnchor_Linux_arm64.deb`. A missing or unfinished upload keeps that architecture’s previous record. Without a previous record, that architecture remains unavailable.
   - **Manual sync** for a published release or a newly added architecture uses [Actions → Publish ClipAnchor to Homebrew](https://github.com/SELFEMO/ClipAnchor/actions/workflows/homebrew.yml) → **Run workflow**. Select `main` and enter the original tag. This uses the current workflow and the tagged Cargo version.
4. Verify installation, upgrade, normal uninstall and old-tap migration on the supported systems. Check existing records and launch at login. Keep the old root recipes frozen until first acceptance. Record actual results before announcing availability.

| Outcome | Maintainer action |
|---|---|
| Duplicate expected asset name, or an uploaded asset with an incorrect URL or missing or malformed digest | The entire tap write stops. Resolve the discrepancy before syncing. |
| Older version or unchanged rerun | Sync skips downgrades for the cask and each Linux architecture independently. Identical recipes produce no commit. |
| A published package needs a fix | Keep the existing tag and its assets intact. Bump the patch version, rebuild and publish under a new `release-vX.Y.Z` tag. The tap rejects a changed digest for a package already pinned at that version. |
| Push rejected | Check token permissions and branch rules. If another project advanced the tap, rerun against the current branch. Never force-push. |

[Development](Development#english) · [Updates](Updates#english) · [Download](Download#english) · [Home](Home#english)

## 简体中文

> [!NOTE]
> 正式版标签格式为 `release-vX.Y.Z`。完成本地打包后，还需另行在 GitHub 发布。安装方法见[下载与安装](Download#简体中文)。

### 1. 确定版本

在 `src-tauri/Cargo.toml` 的 `[package].version` 中填写产品版本 `X.Y.Z`，三段十进制数字均不带前导零。同步 `src-tauri/Cargo.lock` 中 ClipAnchor 自身版本，再执行 `npm run version:sync` 同步两个 npm 文件。Tauri 继承 Cargo 版本。

### 2. 在对应主机上构建

各平台使用同一份源码提交，先准备[开发环境](Development#简体中文)。下表列出源码支持的构建方式，实际发布的安装包以 [GitHub Releases](https://github.com/SELFEMO/ClipAnchor/releases) 为准。存在脚本不代表目标平台已通过真机验收。

在仓库根目录逐行执行以下命令，Windows 使用 `cmd.exe`。最后一行默认只构建宿主架构。清理步骤移除依赖及 Rust 构建产物，保留锁文件和原有 `release/` 目录。

```text
npm run clean
npm install --registry=https://registry.npmmirror.com
npm run desktop:build
```

指定目标时，**只替换最后一行**。每批清理和安装依赖各一次。`:all` 按表中顺序构建并收集，首个架构成功后才处理第二个架构，中途不清理。

| 主机 | x64 | ARM64 | 双架构及顺序 |
|---|---|---|---|
| Windows | `npm run desktop:build:windows-x64` | `npm run desktop:build:windows-arm64` | `npm run desktop:build:windows:all` (x64 → ARM64) |
| macOS | `npm run desktop:build:macos-x64` | `npm run desktop:build:macos-arm64` | `npm run desktop:build:macos:all` (ARM64 → x64) |
| Linux | `npm run desktop:build:linux-x64` | `npm run desktop:build:linux-arm64` | `npm run desktop:build:linux:all` (x64 → ARM64) |

普通宿主构建将产物写入 `src-tauri/target/release/bundle/`，指定目标时写入 `src-tauri/target/<target-triple>/release/bundle/`。收集脚本将下列文件放入 `release/`，`<arch>` 替换为小写架构名。

- **Windows** 每个架构生成三个安装包，分别为 `ClipAnchor_Windows_<arch>.exe`（NSIS）、`ClipAnchor_Windows_<arch>_en-US.msi` 和 `ClipAnchor_Windows_<arch>_zh-CN.msi`。双架构构建包含 `x64`、`arm64` 共六包。如需 `x86`，单独追加 `npm run desktop:build:windows-x86`，共九包。
- **macOS** 首次构建双架构前执行 `rustup target add aarch64-apple-darwin x86_64-apple-darwin`。`arm64`、`x64` 各生成一套 `ClipAnchor_macOS_<arch>.app` 和 `ClipAnchor_macOS_<arch>.dmg`。对外分发 DMG，镜像内保留 **ClipAnchor.app**。
- **Linux** 按所选架构（`x64`、`arm64`）分别生成 `ClipAnchor_Linux_<arch>.deb` 和 `ClipAnchor_Linux_<arch>.rpm`，双架构共四包。在 Ubuntu amd64 上构建双架构前，执行 `rustup target add x86_64-unknown-linux-gnu aarch64-unknown-linux-gnu` 和 `bash scripts/prepare-linux-arm64.sh`，准备 GNU 目标和 ARM64 交叉工具链。

#### 便携目录

普通宿主构建完成后，执行 `node scripts/package-portable.mjs`，默认输出到 `portable/ClipAnchor/`。Windows 便携打包仅使用普通宿主构建产物，须保留与 `clipanchor.exe` 同目录的 `ClipAnchor.portable`。输出目录必须尚不存在，以免覆盖已有数据。

Linux 显式指定目标构建后，在清理前按架构执行下方对应命令。默认分别输出到 `release/portable/ClipAnchor_Linux_x64/` 和 `release/portable/ClipAnchor_Linux_arm64/`。

```bash
node scripts/package-portable.mjs --target x86_64-unknown-linux-gnu
node scripts/package-portable.mjs --target aarch64-unknown-linux-gnu
```

### 3. 核对图标和 DMG

- 编辑 `design/clipanchor-logo.svg`，导出 4096 × 4096 的 `clipanchor-logo-4k.png`。从同一原稿生成平台 PNG、ICO、ICNS，以及前端和官网图标，检查托盘小尺寸表现。
- 编辑 `design/dmg-background.svg`，导出 4096 × 2560、460.8 DPI 的 `dmg-background-4k.png`，复制到 `src-tauri/macos/dmg-background.png`。在 `tauri.macos.conf.json` 中保持 640 × 400 点窗口、图标中心 (158, 125) 与 (482, 125) 和箭头对齐。
- 在已登录的 Finder 桌面中构建，按提示允许自动化控制。打开镜像，核对两份应用的版本、图标及指向 `/Applications` 的快捷入口。在路径栏可见时确认两行说明均完整显示，随后推出镜像。当前流程未配置 Developer ID 签名和公证。

### 4. 核对发布资产

1. `release/` 可能保留旧文件，只选取本轮构建收集的安装包。保留本轮 Windows 和 Linux 收集日志中逐包输出的 SHA-256。
2. 将选定的安装包上传至**同一份 GitHub 发布草稿**。禁止上传散装 `.app` 目录、用户数据和旧文件。当前流程无需单独的校验清单。
3. **草稿阶段**逐一核对资产。每个预期文件名只能出现一次，`state` 必须为 `uploaded`。GitHub 的 `digest` 必须由 `sha256:` 和 64 位十六进制数字组成。将摘要与本地安装包核对，Windows 和 Linux 还要对照本轮收集日志。发现差异时先查清原因再发布。
4. **正式发布后**，用实际发布的正式版标签和文件名核对每个资产的最终 `browser_download_url`，确保与 `https://github.com/SELFEMO/ClipAnchor/releases/download/<标签>/<文件名>` 完全一致。

请在发布说明中提醒用户，ClipAnchor 1.0.2 仍依赖 `SHA256SUMS`。首次升级到不附该清单的版本时，请手动安装，原先通过 Homebrew 安装的用户请用 Homebrew 升级。详见[软件更新](Updates#简体中文)。

### 5. 发布并核对统一 Tap

1. 在 [ClipAnchor 的 Actions Secrets](https://github.com/SELFEMO/ClipAnchor/settings/secrets/actions) 中单独配置 `HOMEBREW_TAP_TOKEN`。细粒度 PAT 只授权 [SELFEMO/homebrew-tap](https://github.com/SELFEMO/homebrew-tap) 的 **Contents → Read and write**。令牌所属账号需要有权推送默认分支。密钥值不得出现在文档、命令或日志中。
2. 标签应指向包含[工作流](https://github.com/SELFEMO/ClipAnchor/blob/main/.github/workflows/homebrew.yml)和[模板](https://github.com/SELFEMO/ClipAnchor/tree/main/.github/homebrew)的提交。Cargo 为 `X.Y.Z` 时标签必须严格写成 `release-vX.Y.Z`，勿勾选预发布。工作流监听 `published` 事件，跳过 `pre-release-v` 前缀和 GitHub 预发布版。
3. 按以下规则核对 Tap 提交。当前工作流可在一次提交中更新两份配方。既有版本实际提供哪些架构，以该版本的发布资产和 Tap 配方为准。
   - **macOS Cask**（`Casks/clipanchor.rb`）要求同一版本的 `ClipAnchor_macOS_arm64.dmg` 和 `ClipAnchor_macOS_x64.dmg` 均已上传，各自记录 SHA-256。任一缺失或尚未上传完成，Cask 保持原样。
   - **Linux Formula**（`Formula/clipanchor.rb`）分别固定 `ClipAnchor_Linux_x64.deb` 和 `ClipAnchor_Linux_arm64.deb` 的版本、URL 与 SHA-256。某个架构缺包或尚未上传完成时保留该架构原有记录，首次没有记录则暂不提供该架构。
   - **手动补同步**既有版本或新增架构时，在 [Actions → Publish ClipAnchor to Homebrew](https://github.com/SELFEMO/ClipAnchor/actions/workflows/homebrew.yml) 中选择 **Run workflow**，分支选 `main`，填写原标签。工作流使用当前脚本和原标签的 Cargo 版本。
4. 在支持的平台上验收安装、升级、普通卸载和旧 Tap 切换，检查已有数据和自启动。首次验收前冻结主仓库根目录的旧配方。记录实际结果后再宣布可用。

| 结果 | 维护者操作 |
|---|---|
| 预期资产同名重复，或已上传资产 URL 错误、摘要缺失或格式无效 | 终止整次 Tap 写入，先查清原因再同步。 |
| 版本较旧或内容相同 | 补同步时，Cask 与 Linux 各架构分别跳过降级。配方无变化时不新增提交。 |
| 已发布的安装包需要修正 | 保留原标签和原安装包，提升补丁版本后重新构建，用新的 `release-vX.Y.Z` 标签发布。Tap 会拒绝同版本已记录安装包的摘要变更。 |
| 推送被拒绝 | 检查令牌权限与分支规则。若其他项目已更新 Tap，基于最新分支重新执行。禁止强制推送。 |

[开发指南](Development#简体中文) · [软件更新](Updates#简体中文) · [下载与安装](Download#简体中文) · [首页](Home#简体中文)
