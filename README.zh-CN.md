# DockRelay

<img src="Assets/DockRelay.svg" alt="DockRelay" width="96" align="right">

DockRelay 是一款轻量的 macOS 菜单栏工具，用于缓解切换桌面空间后程序坞放大和悬停卡住的问题。它支持登录时启动。

[English](README.md)

## macOS 27.2 的程序坞 Bug

**macOS 27.3** 已修复切换桌面空间后程序坞图标卡在放大状态的问题。 [相关讨论](https://www.reddit.com/r/MacOS/comments/1ximiva/comment/19u5n5962vj7m/)

开启程序坞放大后，从 Dock 点击一个窗口位于其他桌面空间（Space）的 App，并在切换动画中迅速移开光标。在 macOS 27.2 上，光标离开后，图标有时仍保持放大。如果光标一直留在程序坞内并横移到另一个 App，旧图标也可能短暂维持悬停或放大状态。

还有一种相关表现是切换到全屏 App 后，即使光标已远离程序坞，程序坞仍留在画面上，挡住窗口底部。 [原始复现报告](https://www.v2ex.com/t/1254190)。

DockRelay 检测到这些残留状态时，会尝试向程序坞补发遗漏的鼠标离开或移动事件。跨 Space 后的放大和悬停问题已在搭载 Apple 芯片的 Mac 上用 macOS 27.2（26B123）实测，放大动画仍可能偶尔停顿。

## 安装

从 [最新 Release](https://github.com/linxitian/DockRelay/releases/latest) 下载 macOS 通用 ZIP，解压后将 `DockRelay.app` 移到「应用程序」。发布包采用 ad-hoc 签名，首次打开时 macOS 可能要求手动批准。可参照 [Apple 的应用打开说明](https://support.apple.com/zh-cn/102445)。

也可以安装 Xcode 命令行工具或 Xcode，在源码目录运行以下命令。

```sh
./build.sh
open build/DockRelay.app
```

## 授权和使用

1. 在 **系统设置 → 隐私与安全** 中开启 **DockRelay**。macOS 27.2 的中文权限页叫「设备控制和数据访问」，旧版系统一般叫「辅助功能」。授权后打开 DockRelay 的菜单刷新状态。菜单提示需要输入监控时，再按系统提示授权并重新打开应用。
2. 从 Dock 点击位于另一桌面空间的 App，在切换动画中快速移开鼠标，查看菜单中的「观察到恢复」。DockRelay 补发事件后观察到 Dock 恢复，计数才会增加。
3. 日常使用时，把应用放到固定的应用程序目录再授权，并在菜单中勾选「登录时启动」。外置盘上的应用需要该磁盘在登录时可用。

构建目标为 macOS 13 及以上，应用同时包含 Apple 芯片和 Intel 版本。临时签名的本地构建重新编译后可能要再次授权。如果开关已打开但应用仍提示未授权，在同一个权限页移除旧条目，再添加当前应用。卸载时关闭「登录时启动」、退出、删除应用，并从系统设置移除授权条目。

## 工作方式

DockRelay 只监听系统送给 Dock 进程的鼠标进入、离开和移动事件。切换期间，光标离开最近一次测到的图标范围时，真实移动可以把下一次检查提前最多 18 毫秒。切换时没有收到移动事件的情况仍由定时检查处理。离开事件明明发生在 Dock 内部时，可以在 Space 通知前检查。只有当前光标已离开、图标仍处于悬停状态，才尝试提前补发一次。事件靠近 Dock 内边缘时，需要连续两次观察到残留悬停。

收到 Space 切换通知后，它会确认附近确实发生过一次离开，再在独立队列上通过辅助功能接口检查 Dock。如果原事件发生在 Dock 范围内，且检查到图标仍处于悬停状态，一次检查即可触发补发。证据较弱时，再检查一次确认。补发前会读取最新光标位置，确认它仍在 Dock 和放大图标之外。切换通知到达后立即检查，随后拉开间隔。如果切换通知后的首次补发没有带动悬停图标，连续两次确认图标的尺寸和位置都没变后，可以提早重试。图标已经开始收回时，继续等待动画完成。新一轮 Space 切换会取消旧检查。

如果鼠标仍在 Dock 内，程序会检查光标下的 App 图标。切换过程中，如果离开事件发生在原图标内、光标已到另一个 App 图标上，旧图标仍被选中或已经观察到的悬停突然消失时，可以向 Dock 补发一次鼠标移动。收到 Space 通知后，则需要连续两次看到同一个目标图标仍未获得悬停。

位置判断使用当前各显示器的 Quartz 坐标和 Dock 的停靠边，覆盖底部、左侧、右侧。空闲时没有定时轮询。运行时无网络请求和第三方依赖，事件只保存在内存里。本地日志记录监听、补发和恢复状态，以及从原始离开事件和 Space 通知到观察到恢复的时间。悬停日志也会分别记录移动进入目标图标、观察到选中和尺寸变化的时间。日志记录状态和时间，不保存光标坐标。辅助功能采样时间包含两次检查之间的间隔。

```sh
log stream --style compact --predicate 'subsystem == "io.github.linxitian.dockrelay"'
```

## 验证范围

`./test.sh` 检查三个停靠方向、带偏移的显示器、隐藏 Dock 落在邻屏坐标范围的情况，以及正常、卡住和交互中的判断。已在 Apple 芯片 Mac 的 macOS 27.2（26B123）上启动并验证一次日常跨 Space 恢复，使用者看到 Dock 自行恢复，菜单中的恢复计数大于零。Intel、较早 macOS、实体多屏和全屏不隐藏仍需要实际复测。

同一台 Mac 上，0.8.0 在 13 次提前补发移动后的 13–33 毫秒内观察到正确图标被选中。这个时间来自辅助功能状态，实测仍能看到偶发的放大动画停顿。

工具通过公开 API 在用户会话中补发事件，依赖 Dock 当前使用的跟踪事件格式和辅助功能结构。系统实现变化时可能需要适配。Dock 自身的永久修复需要 Apple 更新系统。

如需让分发包默认通过 Gatekeeper 验证，可在构建时通过 `SIGN_IDENTITY` 选择 Developer ID Application 证书，并完成 Apple 公证。参见 [Apple 公证文档](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution)。

## 致谢

事件序列和补发思路来自 [LLP2333/dockUnstick](https://github.com/LLP2333/dockUnstick/tree/3e323de2116deca69a3bb8b7280c182f670b317a)。DockRelay 独立实现了监听流程、几何判断和菜单。项目采用 [MIT 许可证](LICENSE)。
