# Installation and upgrades / 安装与升级

[Download v2.2.0-beta.1 · 下载本版](https://github.com/qy70/qy-workspace/releases/tag/v2.2.0-beta.1) · [Upgrading or rolling back? / 升级和回退](#upgrade)

## Compatibility / 兼容范围

Apple Silicon (`arm64`) only. The app targets macOS 13 or later. Physical testing covers macOS 26.6 on Apple Silicon. Other macOS versions and third-party Macs remain unverified. The package includes CPython 3.11.18. No separate Python installation is needed.

仅提供 Apple Silicon Mac 版。构建目标最低为 macOS 13，实机验证范围为 macOS 26.6（arm64）。其他系统版本和外部电脑尚待验证。应用内置 Python，使用离线示例无需安装其他工具。

## Verify the download / 校验下载

Save both files from the [same GitHub release](https://github.com/qy70/qy-workspace/releases/tag/v2.2.0-beta.1) in a new folder. From that folder, run the command below.

从同一发行页下载 `QY-Workspace-2.2.0-beta.1-arm64.dmg` 和 `SHA256SUMS.txt`，放入同一个空文件夹。在这个文件夹中打开终端执行校验。

```bash
shasum -a 256 -c SHA256SUMS.txt
```

Expected output / 预期输出

```text
QY-Workspace-2.2.0-beta.1-arm64.dmg: OK
```

If the filename differs or verification fails, stop and download both files again. 如果文件名不同或校验失败，请暂停安装，重新下载两份文件。

<a id="upgrade"></a>

## Upgrading from v2.1.0-beta.2 / 从上版升级

1. Let tasks, exams and chat turns finish. Save open drafts and quit the app. Background services can keep running after the window closes. In Terminal, use the existing installation’s helper to stop them. If it reports active work or an error, resolve it before continuing.

   等待任务、考试和对话结束，保存草稿并退出应用。关闭窗口后，后台服务可能仍在运行。使用旧版安装时生成的命令停止服务。若提示仍在忙碌或命令失败，请先解决再继续。

   ```bash
   "$HOME/Library/Application Support/QY Workspace/bin/qy-hub" stop-services
   ```

2. Copy the previous **QY Workspace.app**, the **entire** `~/Library/Application Support/QY Workspace/` folder and every external folder bound to a project to a separate, private backup location. In Finder use **Go → Go to Folder** (⇧⌘G). Check that you can open the copies. If you use a custom data location, back up the actual directory.

   把旧的 **QY Workspace.app**、**整个** `~/Library/Application Support/QY Workspace/` 及绑定的外部项目目录另存到安全位置。访达按 ⇧⌘G 可输入路径。自定义过数据位置的用户请备份实际目录。核对副本后再更换应用。

3. Follow the installation steps below. After the first launch, check your projects, settings, workflows and a previous task before starting new work. Existing projects keep their selected workflows. The launcher refreshes `bin/qy-hub` for the installed app location.

   按下文安装。启动后检查项目、设置、工作流和历史任务，确认无误后再派新单。已有项目沿用原来的流程。应用会按新的安装位置更新 `bin/qy-hub`。

## Install and open / 安装与首次打开

1. Mount the verified DMG. Drag **QY Workspace.app** into Applications. Open the installed copy.

   打开校验通过的 DMG，将 **QY Workspace.app** 拖入「应用程序」，再从「应用程序」打开。
2. The beta uses an ad-hoc signature and lacks Apple notarization. If macOS cannot verify the developer, dismiss the warning. After checking the source and checksum, use **System Settings → Privacy & Security → Open Anyway** for this app only. Keep Gatekeeper enabled.

   公测版采用本地临时签名，未经 Apple 公证。若 macOS 无法验证开发者，请先关闭提示。确认来源与校验结果后，在「系统设置 → 隐私与安全性」中为此应用选择「仍要打开」。保留系统安全防护。
3. Use **体验离线示例** for a [practice run](quick-start.md). License notices are in the mounted DMG and `QY Workspace.app/Contents/Resources/LICENSES/`.

   点击 **体验离线示例** [练习一次](quick-start.md)。许可文件可在挂载的 DMG 和应用包的上述目录中查看。

## Rollback / 回退

Stop services as above. Keep a separate copy of everything created or changed after upgrading. Restore the old app, full data folder and corresponding external project files together from the same backup. Restore into an empty location at the original path to avoid merging two database versions. Open the old app and verify a previous task. Changes since that backup will remain in the separate copy.

先按上文停服，另存升级后新增或修改的数据。将新版目录移到别处，从同一备份恢复旧版应用、完整数据目录和相关项目文件到原位置，避免把两版数据库混在一起。打开旧版核对历史任务。备份之后的改动保留在另存的副本中。
