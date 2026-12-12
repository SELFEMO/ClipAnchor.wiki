# Publishing · 构建与发布

[English](#english) | [简体中文](#简体中文)

```mermaid
flowchart TD
    A["Cargo.toml · product version"] --> B["Sync npm · 同步版本"]
    B --> C["Tauri desktop builds · 分平台构建"]
    C --> D["release/ · 汇总安装包"]
    D --> E["SHA256SUMS · 完整清单"]
    E --> F["GitHub Release · published"]
    F --> G{"Stable tag? · 正式标签？"}
    G -->|Yes| H["Check version and digests · 核对版本与摘要"]
    H -->|Passed| I["Cask + Formula · 一次提交"]
    G -->|No| J["Skip tap · 跳过分发"]
```

## English

> [!NOTE]
> This checklist uses `release-v1.0.1` as an example. Packaging is local. Publishing a release on GitHub is a separate step. For installation see [Download](Download#english).

### 1. Set the version

Use `src-tauri/Cargo.toml` → `[package].version` as the product version. For `1.0.1`, keep the ClipAnchor package entry in `src-tauri/Cargo.lock` aligned and run `npm run version:sync` to sync both npm files. Tauri inherits Cargo’s version. Keep the tag prefix and rebuild suffix out of the product version.

### 2. Build on the corresponding hosts

Use the same source commit on every host. Check [prerequisites](Development#english) first. The standard clean build from the repository root removes dependencies and Rust build outputs, preserves lockfiles and leaves the existing `release/` directory in place.

```bash
npm run clean; npm install --registry=https://registry.npmmirror.com; npm run desktop:build
```

For a specific target, use the matching desktop script as the final build step after cleaning and installing dependencies. A script’s presence does not establish hardware verification.

| Target | Script | Collected artifacts |
|---|---|---|
| Windows x64 | `npm run desktop:build:windows-x64` | `ClipAnchor_Windows_x64.exe` (NSIS) and optional MSI files with locale suffixes |
| Apple Silicon | `npm run desktop:build:macos-arm64` | `ClipAnchor_macOS_arm64.app` and `ClipAnchor_macOS_arm64.dmg` |
| Intel Mac | `npm run desktop:build:macos-x64` | `ClipAnchor_macOS_x64.app` and `ClipAnchor_macOS_x64.dmg` if built |
| Linux x86_64 | `npm run desktop:build:linux-x64` | `ClipAnchor_Linux_x64.deb` and `ClipAnchor_Linux_x64.rpm` |

To build both Mac targets, install them once with `rustup target add aarch64-apple-darwin x86_64-apple-darwin`. Use `npm run desktop:build:macos:all` as the final step of the clean build above. It builds and collects ARM64 first, then x64 only if ARM64 succeeds. There is no intermediate clean. Expect both APP/DMG pairs listed above in `release/` and both DMGs in `SHA256SUMS`. The Homebrew cask still uses only the ARM64 DMG.

Tauri writes bundles under `src-tauri/target/release/bundle/` or `src-tauri/target/<target-triple>/release/bundle/` for a named target. The collector names the standalone app by architecture. Distribute the DMG with **ClipAnchor.app** inside and keep the regular Windows in-app update asset as the NSIS EXE.

### 3. Check the artwork and DMG

- Edit `design/clipanchor-logo.svg` and export `clipanchor-logo-4k.png` at 4096 × 4096. Derive the platform PNG, ICO and ICNS assets, app and site icons from the same artwork. Check the tray size too.
- Edit `design/dmg-background.svg` and export `dmg-background-4k.png` at 4096 × 2560 with 460.8 DPI. Copy it to `src-tauri/macos/dmg-background.png`. Keep the 640 × 400 point window and icon centers (158, 125) and (482, 125) in `tauri.macos.conf.json` aligned with the arrow.
- Build in a logged-in Finder session. Allow Finder automation when prompted. Open the image, verify both versions, the icon, the link to `/Applications` and both instruction lines with the path bar visible. Eject the image. Developer ID signing and notarization are not configured.

### 4. Assemble a single manifest

Each build hashes **all installer files currently in** `release/`. Collect only the current release’s EXE, MSI, DMG, DEB and RPM files there, separating unrelated or older files first. Regenerate the manifest from the root after aggregation.

```bash
node --input-type=module -e "import { writeChecksumManifest } from './scripts/release-checksums.mjs'; writeChecksumManifest('release')"
```

An unpacked `.app`, a portable archive and screenshots are outside the manifest. Check that each installer has one matching entry. For in-app automatic installation and the Windows installer script, upload those exact files and the final `SHA256SUMS` to **one draft** before publishing. Never substitute a per-host manifest or hashes from an earlier release.

### 5. Publish and check the tap

1. In [ClipAnchor’s Actions secrets](https://github.com/SELFEMO/ClipAnchor/settings/secrets/actions) set `HOMEBREW_TAP_TOKEN` separately. Use a fine-grained PAT limited to [SELFEMO/homebrew-tap](https://github.com/SELFEMO/homebrew-tap) with **Contents → Read and write**. The owner needs permission to push to the default branch. Keep the value out of documentation, commands and logs.
2. Tag the commit containing the [workflow](https://github.com/SELFEMO/ClipAnchor/blob/main/.github/workflows/homebrew.yml) and [templates](https://github.com/SELFEMO/ClipAnchor/tree/main/.github/homebrew). Use `release-v1.0.1` for Cargo `1.0.1` and leave **Set as a pre-release** off. The `published` event triggers the workflow. Tags starting with `pre-release-v` and GitHub prereleases are skipped.
3. Homebrew handles `ClipAnchor_macOS_arm64.dmg` and `ClipAnchor_Linux_x64.deb` independently. Each uploaded package needs a valid GitHub SHA-256 digest. If `SHA256SUMS` exists, each eligible package must have exactly one matching entry. Missing platforms stay untouched. An invalid digest or conflicting manifest stops the entire write. Check the single commit for changed recipes in `Casks/clipanchor.rb` and/or `Formula/clipanchor.rb`. To sync an existing release or add a platform later, open [Actions → Publish ClipAnchor to Homebrew](https://github.com/SELFEMO/ClipAnchor/actions/workflows/homebrew.yml) → **Run workflow**, select `main` and enter the original tag (e.g. `release-v1.0.2`). This uses the current workflow and the tagged Cargo version. Refresh any existing manifest before syncing.
4. Verify installation, upgrade, normal uninstall and old-tap migration on the supported systems. Check existing records and launch at login. Keep the old root recipes frozen until first acceptance. Record actual results before announcing availability.

| Outcome | Maintainer action |
|---|---|
| Platform missing or invalid digest | Skip absent platforms. If a digest fails, correct the discrepancy before syncing. Downgrade protection applies per platform. |
| Older version or unchanged rerun | Expect no new commit. A lower numeric version cannot replace a higher one. |
| Same tag, changed package | Publication stops. Use `release-v1.0.1-rebuild` for one rebuild with Cargo still at `1.0.1`. The cask becomes `1.0.1,1` and the formula adds `revision 1`. Bump the product version for the next change to reset the revision. |
| Push rejected | Check token permissions and branch rules. If another project advanced the tap, rerun against the current branch. Never force-push. |

[Development](Development#english) · [Updates](Updates#english) · [Download](Download#english) · [Home](Home#english)

## 简体中文

> [!NOTE]
> 本清单以 `release-v1.0.1` 为例。完成本地打包后，还需另行在 GitHub 发布。安装方法见[下载与安装](Download#简体中文)。

### 1. 确定版本

产品版本以 `src-tauri/Cargo.toml` 的 `[package].version` 为准。以 `1.0.1` 为例，同步 `src-tauri/Cargo.lock` 中 ClipAnchor 自身版本，再执行 `npm run version:sync` 同步两个 npm 文件。Tauri 继承 Cargo 版本。产品版本只写数字部分，不带标签前缀或重建后缀。

### 2. 在对应主机上构建

所有平台使用同一份源码提交，先准备[开发环境](Development#简体中文)。从仓库根目录执行标准完整构建。清理步骤移除依赖及 Rust 构建产物，保留锁文件和原有 `release/` 目录。

```bash
npm run clean; npm install --registry=https://registry.npmmirror.com; npm run desktop:build
```

指定目标时，保留清理与依赖安装步骤，最后一步使用对应的桌面构建脚本。存在脚本不代表目标平台已通过真机验收。

| 目标 | 脚本 | 收集的产物 |
|---|---|---|
| Windows x64 | `npm run desktop:build:windows-x64` | `ClipAnchor_Windows_x64.exe`（NSIS）及按语言区分的可选 MSI |
| Apple Silicon | `npm run desktop:build:macos-arm64` | `ClipAnchor_macOS_arm64.app` 和 `ClipAnchor_macOS_arm64.dmg` |
| Intel Mac | `npm run desktop:build:macos-x64` | 构建成功时生成 `ClipAnchor_macOS_x64.app` 和 `ClipAnchor_macOS_x64.dmg` |
| Linux x86_64 | `npm run desktop:build:linux-x64` | `ClipAnchor_Linux_x64.deb` 和 `ClipAnchor_Linux_x64.rpm` |

首次构建两个 Mac 架构时，执行 `rustup target add aarch64-apple-darwin x86_64-apple-darwin` 安装两个目标。将上方完整构建命令的最后一步换为 `npm run desktop:build:macos:all`。脚本先构建并收集 ARM64 产物，成功后才构建 x64，中途不清理。完成后，`release/` 应包含上表中的两套 APP 和 DMG，`SHA256SUMS` 应包含两份 DMG。Homebrew Cask 仍只使用 ARM64 DMG。

Tauri 将产物写入 `src-tauri/target/release/bundle/` 或 `src-tauri/target/<target-triple>/release/bundle/`。收集脚本为独立应用加上架构后缀。对外分发的 DMG 内保留 **ClipAnchor.app**，Windows 应用内更新继续使用 NSIS EXE。

### 3. 核对图标和 DMG

- 编辑 `design/clipanchor-logo.svg`，导出 4096 × 4096 的 `clipanchor-logo-4k.png`。从同一原稿生成平台 PNG、ICO、ICNS，以及前端和官网图标，检查托盘小尺寸表现。
- 编辑 `design/dmg-background.svg`，导出 4096 × 2560、460.8 DPI 的 `dmg-background-4k.png`，复制到 `src-tauri/macos/dmg-background.png`。在 `tauri.macos.conf.json` 中保持 640 × 400 点窗口、图标中心 (158, 125) 与 (482, 125) 和箭头对齐。
- 在已登录的 Finder 桌面中构建，按提示允许自动化控制。打开镜像，核对两份应用的版本、图标及指向 `/Applications` 的快捷入口。在路径栏可见时确认两行说明均完整显示，随后推出镜像。当前流程未配置 Developer ID 签名和公证。

### 4. 汇总一份校验清单

每次构建会处理 **`release/` 当前包含的全部安装包**。请先将其他版本和无关文件另行存放，再把本次发布的 EXE、MSI、DMG、DEB 和 RPM 汇总到该目录。从项目根目录重新生成清单。

```bash
node --input-type=module -e "import { writeChecksumManifest } from './scripts/release-checksums.mjs'; writeChecksumManifest('release')"
```

独立 `.app` 目录、便携压缩包和截图不在清单内。核对每个安装包只有一条对应记录。为了支持应用内自动安装和 Windows 安装脚本，发布前请将参与计算的原文件和最终的 `SHA256SUMS` 一起上传至**同一份发布草稿**。不要用某台主机的局部清单或历史版本摘要代替。

### 5. 发布并核对统一 Tap

1. 在 [ClipAnchor 的 Actions Secrets](https://github.com/SELFEMO/ClipAnchor/settings/secrets/actions) 中单独配置 `HOMEBREW_TAP_TOKEN`。细粒度 PAT 只授权 [SELFEMO/homebrew-tap](https://github.com/SELFEMO/homebrew-tap) 的 **Contents → Read and write**。令牌所属账号需要有权推送默认分支。密钥值不得出现在文档、命令或日志中。
2. 标签应指向包含[工作流](https://github.com/SELFEMO/ClipAnchor/blob/main/.github/workflows/homebrew.yml)和[模板](https://github.com/SELFEMO/ClipAnchor/tree/main/.github/homebrew)的提交。Cargo 为 `1.0.1` 时使用 `release-v1.0.1`，勿勾选预发布。工作流监听 `published` 事件，跳过 `pre-release-v` 前缀和 GitHub 预发布版。
3. Homebrew 分别处理 `ClipAnchor_macOS_arm64.dmg` 和 `ClipAnchor_Linux_x64.deb`。每个待更新包必须具有有效的 GitHub SHA-256 摘要。若存在 `SHA256SUMS`，每个待更新包必须有唯一且匹配的条目。缺包的平台保持原样，摘要无效或清单冲突时整次停止写入。 检查单次提交，变更范围限于 `Casks/clipanchor.rb` 和/或 `Formula/clipanchor.rb`。同步既有版本或后补平台时，在 [Actions → Publish ClipAnchor to Homebrew](https://github.com/SELFEMO/ClipAnchor/actions/workflows/homebrew.yml) 中选择 **Run workflow**，分支选 `main`，填写原标签（如 `release-v1.0.2`）。工作流使用当前脚本和原标签的 Cargo 版本。若已有清单，请先更新它。
4. 在支持的平台上验收安装、升级、普通卸载和旧 Tap 切换，检查已有数据和自启动。首次验收前冻结主仓库根目录的旧配方。记录实际结果后再宣布可用。

| 结果 | 维护者操作 |
|---|---|
| 平台缺包或摘要异常 | 缺包的平台跳过。摘要异常时先核对资产再同步。各平台分别防止降级。 |
| 版本较旧或内容相同 | 应无新增提交，数字版本较低的发布不能覆盖新版。 |
| 同一标签下更换安装包 | 工作流停止。同号重建一次可用 `release-v1.0.1-rebuild`，Cargo 仍为 `1.0.1`。Cask 版本为 `1.0.1,1`，Formula 添加 `revision 1`。后续变更提升产品版本并重置修订号。 |
| 推送被拒绝 | 检查令牌权限与分支规则。若其他项目已更新 Tap，基于最新分支重新执行。禁止强制推送。 |

[开发指南](Development#简体中文) · [软件更新](Updates#简体中文) · [下载与安装](Download#简体中文) · [首页](Home#简体中文)
