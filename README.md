# Simple Git Sync Obsidian Plugin Prototype

这是一个 Obsidian 插件原型，功能目标和当前 Python 桌面 App 接近：

- 固定使用 `master` 分支。
- Git 用户名和邮箱固定为 `1`。
- 设置里只需要填写远程仓库 URL。
- 支持初始化仓库、Pull、Commit + Push、一键同步。
- 支持打开 Obsidian 时自动同步一次。
- 支持自动同步，间隔单位为 10 秒；输入 `1` 表示 10 秒，输入 `6` 表示 60 秒。
- 自动同步可以关闭通知，避免频繁弹窗。
- “更多”里提供强制覆盖远程、强制拉取覆盖本地、详细日志、清空日志、手动 Git 命令。
- 启动时检测系统 Git 是否可用。
- 支持 Cloudflare Workers 授权：手机号 + 授权码验证通过后才允许同步。
- 支持移动端 `isomorphic-git` 技术验证：不调用系统 Git，执行 `init` 和 `statusMatrix`。

当前版本已经允许移动端加载，`manifest.json` 里设置了：

```json
"isDesktopOnly": false
```

也就是说：Windows/macOS 桌面端继续调用系统 Git；iOS/iPadOS/Android 当前先提供 `isomorphic-git` 技术验证，完整移动端 push/pull 后续继续做。

## 开发运行

安装依赖：

```powershell
cd C:\Users\32539\Documents\Codex\Git\obsidian_git_sync_plugin
npm.cmd install
```

构建：

```powershell
npm.cmd run build
```

构建成功后，插件目录里会出现：

```text
main.js
manifest.json
styles.css
```

同时会生成一个可直接复制的目录：

```text
dist\simple-git-sync
```

## 安装到 Obsidian 测试

假设你的 Vault 路径是：

```text
D:\MyVault
```

那么创建插件目录：

```text
D:\MyVault\.obsidian\plugins\simple-git-sync
```

把这三个文件复制进去：

```text
main.js
manifest.json
styles.css
```

也可以直接把整个目录复制过去：

```text
C:\Users\32539\Documents\Codex\Git\obsidian_git_sync_plugin\dist\simple-git-sync
```

然后在 Obsidian 里：

1. 打开 Settings。
2. 进入 Community plugins。
3. 关闭 Safe mode / Restricted mode。
4. 启用 Simple Git Sync。
5. 在插件设置里填写手机号和授权码。
6. 点击“验证授权”。
7. 在插件设置里填写远程仓库 URL。
8. 按需开启“自动同步”。
9. 点击“一键同步”。

## 授权

默认授权服务器：

```text
https://simple-git-sync-license.goodsync.workers.dev
```

插件会保存：

- 授权服务器 URL
- 手机号
- 授权码
- 设备 ID
- 最近一次授权状态

授权通过后会缓存 12 小时，避免自动同步时频繁请求服务器。

同步前会检查授权。如果授权未通过，插件会停止同步。

## 自动同步

插件设置里有四个自动同步选项：

- 打开 Obsidian 时自动同步一次：默认开启。
- 自动同步：开启后按固定间隔执行一键同步。
- 同步间隔：最小单位是 10 秒。输入 `1` 表示 10 秒，输入 `6` 表示 60 秒。
- 自动同步时显示通知：默认关闭，避免频繁弹窗；状态栏和详细日志仍会更新。

为了避免 Git 操作重叠，插件会跳过正在执行中的重复同步。

## 移动端技术验证

在插件设置里点击：

```text
更多 -> iOS/iPadOS Git 技术验证 -> 运行验证
```

它会在当前 Vault 里使用 `isomorphic-git` 执行：

```text
git.init(defaultBranch = master)
git.setConfig(user.name = 1)
git.setConfig(user.email = 1)
git.statusMatrix()
```

如果成功，说明移动端插件可以通过 Obsidian adapter 写入 `.git` 并扫描仓库状态。

## 当前限制

- Windows/macOS 桌面端依赖系统 Git，所以需要提前安装 Git。
- iOS/iPadOS/Android 当前只完成 `isomorphic-git` 本地技术验证，还没有完整远程 push/pull。
- 移动端完整同步后续需要继续接入 `isomorphic-git` 的 pull/push、HTTP 认证和冲突处理。
