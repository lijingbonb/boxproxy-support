# BoxProxy 目录与文件全图

**正式版包名**：`com.boxproxy.box`
**运行根目录**：`/data/user/0/com.boxproxy.box/files/box/`

该目录属于应用私有数据，**需要 root 才能访问**。让用户探索路径的三条路：

1. `工具 → 文件管理`（应用内置，实际上以 root 操作）
2. Root 文件管理器直接打开上面路径
3. `工具 → 日志查看` 看 `run/` 下的日志

---

## 目录树

```text
/data/user/0/com.boxproxy.box/files/box/
├── box.db                      # 运行时配置数据库：核心、模式、开关等界面选项都存在这里
├── bin/                        # 可执行文件目录
│   ├── boxctl                  # 控制程序（随 APK 内置，应用启动时部署）
│   ├── boxbpf                  # eBPF 匹配器（随 APK 内置）
│   └── mihomo / sing-box / xray / v2fly / hysteria   # 核心二进制
├── mihomo/                     # 核心工作目录（mihomo 的 -d）
│   ├── config.yaml             # 内置极简模板（首次准备运行目录时复制）
│   ├── proxy_provider/         # 订阅 provider 落地
│   ├── rule_provider/          # 规则集缓存
│   ├── scripts/                # ★ 覆写脚本目录（.js，mihomo 用）
│   └── dashboard/              # WebUI 资源（内置配置里 external-ui: ./dashboard）
├── sing-box/                   # 核心工作目录（覆写脚本在同名 scripts/ 下）
├── xray/                       # 核心工作目录（xray 的 -confdir）
├── v2fly/                      # 核心工作目录（v2fly 的 -d）
├── hysteria/                   # 核心工作目录
├── scripts/                    # 用户脚本目录（.sh，经 root shell 执行）
└── run/                        # 运行状态与日志
    ├── box.pid                 # 核心进程 PID
    ├── box.identity            # 核心身份：开机标识、进程启动时间及核心名称
    ├── runs.log                # ★ boxctl 主日志（排查首选）
    ├── mihomo.log              # 核心自身输出（文件名随当前核心变化）
    ├── sing-box.log
    ├── xray.log / v2fly.log / hysteria.log
    ├── net.log                 # 网络匹配 / 网络控制日志（含 SSID/BSSID/IP）
    ├── pre-start.log           # 生命周期脚本「服务启动前」的输出（由 boxctl 写）
    ├── post-stop.log           # 生命周期脚本「服务停止后」的输出（由 boxctl 写）
    ├── boot.log                # 开机自启脚本执行日志
    ├── clashapi-history.sock   # Clash API 历史采集的控制 socket
    └── state/                  # 状态目录，按用途分子目录
        ├── config/             # 配置产物
        │   ├── startup-config      # ★ 最终启动配置
        │   ├── mihomo-scripts.yaml # ★ 覆写脚本启用清单（列出的才运行，顺序即执行顺序）
        │   ├── sing-box-scripts.yaml
        │   └── mihomo-proxy-providers.yaml  # 订阅注入的 proxy-providers 覆写
        ├── history/            # Clash API 历史数据库
        │   └── clashapi_history.db
        ├── runtime/            # 运行时产物
        │   ├── clashapi-history.sock
        │   ├── runtime.iptables.json
        │   └── ebpf/
        ├── locks/              # 进程锁
        │   ├── control.lock
        │   └── network_monitor.pid
        ├── cache/              # 能力探测缓存
        │   ├── iptables.cap.cache
        │   ├── local_ip_refresh.key
        │   └── <核心名>.config-check.stamp / .permission.stamp
        ├── monitor/            # 网络匹配状态
        │   └── network_match_state.json
        ├── cn_ip.txt           # CNIP IPv4 数据
        └── cn_ipv6.txt         # CNIP IPv6 数据
```

`mihomo/` 下的 `proxy_provider/`、`rule_provider/`、`dashboard/` 由 mihomo 自身按配置里的相对路径创建，不同配置可能不同。

---

## 系统其他位置

| 路径 | 说明 |
| --- | --- |
| `/data/adb/service.d/boxproxy-box.sh` | **开机自启脚本**。启用「开机自启」时写入，关闭时删除。开机后执行 `boxctl boot` |
| `/data/adb/modules/sub_store` | Sub-Store 模块目录。应用**只做检测**，检测到才显示入口，不负责安装 |
| `/data/local/sub_store/scripts/sub_store.env` | Sub-Store 的环境文件。应用读取它来定位 Sub-Store 本地面板地址 |

> 除了 `boxproxy-box.sh`，BoxProxy 不往 `/data/adb/` 写任何东西。用户在 `/data/adb/modules/` 下看到的其他内容都属于别的模块。

---

## 关键文件逐个说明

### `run/state/config/startup-config` — 最终启动配置

mihomo / sing-box 的**实际启动依据**。应用（"自动覆写"开启时）会根据当前核心、模式、端口、DNS、IPv6、应用列表等改写它。

- 排查"核心启动失败/配置格式错误/端口冲突/订阅展开异常/模式参数不符预期"时，**优先看这份，而不是只看源配置**。
- 界面入口：`设置 → 基础代理配置 → 查看启动配置`，旁边有"重新生成启动配置"。
- 源配置（用户在"配置选择"里选的那份）与它是**两个文件**：改源配置后需要重新生成/启动才会同步过来。
- Xray / V2Fly / Hysteria **不会**生成这份文件（界面提示"当前核心不支持生成启动配置"）。

### `box.db` — 运行时配置数据库

存当前生效的 core / mode / IPv6 / DNS 劫持 / 资源限制 / 应用名单等。**界面上的开关基本都落在它里面**（还包含生命周期脚本的挂载、脚本上次运行结果、网络匹配规则组等结构化数据）。删除它会丢配置（属 L4 禁止项）。**勾了「应用设置」的备份会包含它**，恢复时随之覆盖。

### `run/runs.log` — boxctl 主日志

记录启动/停止、配置改写、规则创建、生命周期脚本、各项能力探测与错误。**排查第一现场**。日志语言跟随 App 语言设置。

### `run/<核心名>.log` — 核心自身输出

例如 `mihomo.log`。核心崩溃的原因常常只在这里（主日志会引用它："核心 X 启动后立即退出, 最近日志: …"）。

### `run/net.log` — 网络匹配日志

只有开启"启用网络控制日志"后才会写入。含 `Wi-Fi 已连接: SSID …, BSSID …, 接口 …, IP …` 之类内容，**转述前必须让用户打码**。规则组的命中与动作执行也写在这里。

### `run/pre-start.log` / `run/post-stop.log` — 生命周期脚本输出

`工具 → 脚本` 里设为「服务启动前」/「服务停止后」的那个 `.sh`，由 **`boxctl`** 在启停链路里执行，**输出写进这两个文件**（同名事件覆盖）。单次执行上限 **30 秒**。脚本失败时 `runs.log` 会有 `生命周期脚本 pre-start 失败: {error}`。

### `run/box.pid`

核心 PID。读取时会核对真实核心进程身份，不会仅凭文件存在判断运行状态。

### `run/box.identity`

记录核心 PID、开机标识、进程启动时间和核心名称，与 `box.pid` 一起校验，排除重启残留和 PID 复用。旧版没有该文件时，通过进程身份和启动时间校验兼容。

### `scripts/` 与 `run/` 的关系

脚本放在 `scripts/`，执行时工作目录切到该目录，并注入一组 `BOX_*` 环境变量（`BOX_CONFIG`、`BOX_HOME`、`BOX_CORE`、`BOX_CORE_PATH`、`BOX_CONFIG_PATH`、`BOX_STARTUP_CONFIG_PATH`、`BOX_MODE`、`BOX_PROXY_MODE`、`BOX_SCRIPTS_DIR`、`BOX_RUN_DIR`、`BOX_STATE_DIR`、`BOX_EVENT`）。可在 `工具 → 脚本 → 脚本环境` 查看，并按场景（手动 / 启动前 / 停止后）分别列出。

**谁执行**：

- 手动运行：由 App 以 root shell 执行，结果直接显示在界面上。
- **服务启动前 / 服务停止后**：由 **`boxctl`** 在启停链路里执行（上限 30 秒），输出写 `run/pre-start.log` / `run/post-stop.log`；App 只负责把脚本名存进 `box.db`。

**别和"覆写脚本"混淆**：这里的 `scripts/` 放的是 `.sh`（`工具 → 脚本`，root shell，能改系统）；**覆写脚本**是 `.js`，放在**各核心目录**的 `scripts/` 下（`mihomo/scripts/`、`sing-box/scripts/`），只在生成启动配置时于沙箱内改配置内容，详见 `override-scripts.md`。

---

## 常见"路径类"问题速答

| 用户问 | 答 |
| --- | --- |
| 配置在哪 | `<核心名>/` 下，例如 `mihomo/config.yaml`。界面入口 `设置 → 基础代理配置 → 配置选择` |
| 覆写脚本在哪 | 各核心目录下的 `scripts/`，例如 `mihomo/scripts/`、`sing-box/scripts/`；启用清单在 `run/state/config/<核心名>-scripts.yaml` |
| 核心装在哪 | `bin/` 下，文件名就是 `mihomo`、`sing-box` 等 |
| 日志在哪 | `run/` 下，主日志是 `runs.log`；生命周期脚本输出在 `run/pre-start.log`、`run/post-stop.log` |
| 连接过滤规则存哪 | 应用偏好（`connection_preferences`），不是 `run/` 下的文件；换设备要靠「应用设置」备份带走 |
| 备份都含什么 | 四类可选：应用设置（含 `box.db`）/ 运行数据（核心配置目录、启动配置、CNIP 数据）/ 用户脚本 / 核心程序。**日志与历史库不在内**，见 `settings.md` |
| 为什么文件管理器能改这些 | 它是 root 文件管理器，改动即时生效且**不可恢复** |
| 卸载应用后这些还在吗 | 应用私有目录随卸载清除；但**开机脚本在 `/data/adb/`，不会随之消失**（见下） |
| 卸载前要注意什么 | 若开过「开机自启」，**先关闭该开关再卸载**。应用未提供卸载时自动清理该脚本的机制，关闭开关才会由应用主动移除 |
