# 独显静默（OpenRevo 插件）

一个 Slint 原生插件：查看独立显卡型号、当前显卡模式与占用情况，一键静默 / 强制静默 / 恢复。

## 安装

把整个 `dgpu-silence` 目录放到插件根目录：

```
%APPDATA%\OpenRevo\plugins\dgpu-silence\
├── manifest.json
├── ui\
│   ├── main.slint      标签页界面
│   └── widget.slint    桌面挂件
├── tools\
│   ├── dgpu-tool.ps1   实际执行静默/恢复的脚本（需管理员）
│   └── menu.ps1        同一套脚本的交互菜单（可选）
└── README.md
```

重启 OpenRevo 后，在「插件」页启用即可看到「独显静默」标签页与桌面挂件。

## 界面结构（按需求）

**第一行**（状态）

| 元素 | 说明 |
|---|---|
| 显卡型号 | 例：`NVIDIA GeForce RTX 4060 Laptop GPU` |
| 显卡模式 | 胶囊：混合模式 / 独显直连 / 仅核显 / 未知 |
| 独显活动状态 | `独显使用中` / `独显空闲`，**点击展开占用程序列表** |

**第二行**（动作）

| 按钮 | 行为 | 是否需要固件支持 |
|---|---|---|
| **静默独显**（默认） | 只禁用驱动，不断电、不结束任何进程 | 不需要 |
| **强制静默独显** | 结束占用独显的进程后再禁用（保护名单除外） | 不需要 |
| **恢复独显** | 上电 → 重新扫描 → 启用设备 → 启动 NV 服务 | — |

底部一行小字提示两者差异。

## 宿主接口契约（manifest 之外的部分）

插件通过两个宿主回调与外界交互，宿主需要注入 6 个属性和 2 个回调：

| 名称 | 类型 | 方向 | 说明 |
|---|---|---|---|
| `gpu_model` | string | 宿主 → 界面 | 显卡型号 |
| `gpu_mode` | string | 宿主 → 界面 | `hybrid` / `direct` / `igpu` / `unknown` |
| `gpu_active` | bool | 宿主 → 界面 | 当前是否有程序在使用独显 |
| `gpu_occupants` | string | 宿主 → 界面 | 每行一个占用程序（`名称 (PID)`） |
| `busy` | bool | 宿主 → 界面 | 动作执行中，按钮禁用 |
| `status_text` | string | 宿主 → 界面 | 最近一次结果 |
| `gpu_action(int)` | callback | 界面 → 宿主 | `0`=静默 `1`=强制静默 `2`=恢复 |
| `gpu_refresh()` | callback | 界面 → 宿主 | 请求刷新状态 |

宿主侧实现见 `src-tauri/crates/openrevo-widget/src/lib.rs` 中的 `bind_dgpu_silence_callbacks()`。

## 为什么需要宿主补丁

现有插件 SDK 暴露给 Slint 插件的硬件回调只有：

```
raw_ec_read / raw_ec_write / set_fan_boost / set_power_mode
set_battery_health / get_raw_ec_capabilities / get_hardware_status
get_sensor_value / set_click_through / get_click_through / toggle_click_through
```

**没有 GPU 静默相关能力**（WebView2 那边也只有 MUX 切换 `set_gpu_mode`，与"静默"不是一回事）。
所以插件本身可以完全合规，但功能要落地必须在宿主导出一组新回调——这不是插件越权，是 SDK 扩展。

## 安全边界

- 插件界面不直接执行命令，全部经宿主回调
- 强制静默会结束进程，宿主要在回调里做保护名单过滤（桌面/登录/服务宿主/NV 容器）
- 静默与恢复都需要管理员权限，宿主应以提权方式调用 `tools\dgpu-tool.ps1`

## 参考实现

- `bind_dgpu_silence_callbacks()`：`src-tauri/crates/openrevo-widget/src/lib.rs`
- 执行脚本：插件目录 `tools/dgpu-tool.ps1`（Action 为 `Silence` / `ForceSilence` / `Restore`）
- 两个 `.slint` 均已用 `slint-viewer` 编译通过
