# 运行模式、能力矩阵与默认参数

运行模式入口：`设置 → 基础代理配置 → 运行模式`

> **核心原则**：不同模式使用**不同的内核和规则机制**，不能理解为"同一份配置换个名字"。当前模式决定哪些"其他代理配置"可用，**界面置灰的项表示当前模式不需要或不会启用它**。

---

## 一、六种模式

| 模式 | 机制 | 用哪个端口 | 适用核心 |
| --- | --- | --- | --- |
| **TUN** | 创建虚拟网卡，把设备流量导入核心处理 | 不用 TPROXY/REDIRECT 端口 | 全部 |
| **TPROXY** | iptables + 策略路由 + 透明代理端口，接管 TCP/UDP | TPROXY 端口 | 全部 |
| **eBPF** | 走核心的 eBPF 入站，由 BoxBPF/内核 eBPF 匹配转发，不走 TUN/REDIRECT/TPROXY 路径 | 不用上述端口 | **仅 mihomo / sing-box** |
| **Redirect** | NAT 表 `REDIRECT`，把 TCP 重定向到核心的 redirect 入站 | REDIRECT 端口 | 全部 |
| **Mixed** | TUN + REDIRECT 组合 | REDIRECT 端口 | 全部 |
| **Enhance** | REDIRECT + TPROXY 组合：TCP 走 REDIRECT，UDP 走 TPROXY | 两个端口都用 | 全部 |

### 各自的特点与限制

**TUN**
- 覆盖面最广，适合新手和常规整机代理，**建议首次使用选它**。
- 主要依赖核心自身的 TUN 配置，通常不使用 BoxProxy 的 REDIRECT/TPROXY 端口。
- 应用黑白名单、接口禁用和部分绕过规则在 TUN 下**可用性有限或不适用**。
- mihomo TUN 启用 CNIP 时，BoxProxy 会额外建立 CNIP 绕过所需的转发和策略路由，并强制把启动配置里的 `auto-route`、`auto-redirect` 设为 `false`。
- mihomo TUN **未启用 CNIP** 时不建立这套路径，**共享网络配置同时置灰**。
- sing-box TUN 的 CNIP 和共享网络**不会**由 BoxProxy 额外接管，相关设置置灰。

**TPROXY**
- 透明转发 TCP 和 UDP。
- 需要系统内核具备 TPROXY、策略路由和 iptables 能力。
- 可配置 TCP/UDP 是否进核心、DNS 劫持方式、QUIC 行为、黑白名单和性能模式。
- IPv6 TPROXY 或 IPv6 NAT 能力不足时，IPv6 规则可能被跳过或无法建立。

**eBPF**
- 由 BoxProxy 根据 TCP/UDP、应用 UID、共享网络和 IPv6 设置生成 eBPF 入站参数。
- **界面只允许 mihomo 和 Sing-Box 选择 eBPF**；Xray / V2Fly / Hysteria 不支持（选错会提示"eBPF 仅支持 Mihomo 或 Sing-Box"）。
- 官方 mihomo 不支持所需 eBPF 能力，需要特定分支核心（见 `cores.md`）。
- eBPF 模式下 CNIP、普通绕过规则、共享网络等的可用范围与其他模式不同，**置灰项不要强行配置**。
- 启动失败时依次确认：核心分支、架构、文件名、执行权限、内核 eBPF 能力，再看启动配置和日志。

**Redirect**
- 主要处理 **TCP**；UDP 不会像 TPROXY 那样透明转发。
- 需要有效的 REDIRECT 端口（默认 `9797`）。
- 支持基于应用、接口、CIDR 和 DNS 的部分规则。
- 使用 sing-box 时会生成或更新 `redirect` 类型 inbound。

**Mixed**
- 同时使用 TUN 和 REDIRECT 机制，适合需要 TUN 覆盖面又想保留部分 REDIRECT 能力的场景。
- 实际效果取决于核心配置与系统能力。
- sing-box 会使用 `tun` 和 `redirect` 类型入站；mihomo 会同步 TUN 及相关端口配置。

**Enhance**
- 同时建立 REDIRECT 和 TPROXY 路径，功能最复杂。
- 需要同时满足 NAT、TPROXY、策略路由和核心入站配置要求。
- 对内核、厂商改动和配置正确性要求更高，**不建议作为第一次运行的模式**。

---

## 二、能力矩阵（解释"为什么置灰"）

| 设置项 | 可用条件 |
| --- | --- |
| 其他代理配置（引导类设置） | **服务运行中不可改**，需先停止服务 |
| CNIP 设置 | 非 eBPF 模式；并且 **sing-box + TUN 下不可用** |
| 绕过规则 | 非 eBPF 模式 |
| 共享网络 | 非 TUN 模式；TUN 下**仅"mihomo 且开启 CNIP"**可用；**sing-box TUN 恒不可用** |
| 性能模式 | Redirect / TPROXY / Mixed / Enhance |
| QUIC 控制 | TPROXY / Enhance（**Mixed 不可用**） |
| mihomo DNS 转发 | 核心为 mihomo，且模式为 Redirect / TPROXY / Mixed / Enhance |
| 代理 TCP 开关 | Redirect / TPROXY；eBPF 下仅 sing-box；TUN / Mixed / Enhance 不可用 |
| 代理 UDP 开关 | TPROXY / Enhance；eBPF 下仅 sing-box；TUN / Redirect / Mixed 不可用 |
| DNS 劫持 | Redirect / TPROXY / Mixed / Enhance |

**给支持人员的提示**：用户问"为什么这个选项是灰的"，直接查上表回答。**绝不要为了让灰项变亮而建议用户换模式**——那会连带改掉整套规则。

---

## 三、默认参数

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| TPROXY 端口 | `9898` | 用于 TPROXY、Enhance |
| REDIRECT 端口 | `9797` | 用于 Redirect、Mixed、Enhance |
| mihomo DNS 端口 | `1053` | 仅 mihomo |
| TUN 设备名 | `meta` | |
| Fake-IP 段 | `198.18.0.1/16` | 内置模板中的值 |
| 内置模板 mixed-port | `7890` | 内置 mihomo 模板中的值 |

> **端口从哪里来**：这些端口**优先读取当前核心配置里已有的值**，读不到才用默认值。启动日志的 `核心配置读取:` 一行会写明每个值的来源。**界面上没有端口输入框**——要改端口得改核心配置。

---

## 四、代理范围（应用黑白名单）

入口：`工具 → 应用管理`，三个页签：

| 范围 | 含义 |
| --- | --- |
| **黑名单** | 选中的应用**绕过**代理，其余走代理 |
| **白名单** | 选中的应用**走**代理，其余绕过 |
| **核心** | 全部流量交核心处理，不受黑白名单控制（**不等于"所有应用加白名单"**） |

可按 UID/GID、工作资料、分身用户筛选，支持搜索、排序、智能选择、全选、反选。GID 规则在"更多"里，一行一个数字。

### 两个反直觉的行为（必须主动提醒用户）

**1. 白名单留空 ≠ 谁都不走代理。**
实测两条链行为不同：

- **非 TUN 的规则模式**下，白名单为空会把代理规则套用到**全部**本地流量；
- **TUN 模式**下则不加任何按应用的标记规则，等于**不做**按应用过滤。

两种结果都与"留空"的直觉相反。**不要用空列表表达意图**：想表达"某应用走代理"，就把该应用加进白名单；想表达"只有个别应用不走"，用黑名单。

**2. 不同模式下黑白名单效果不完全一致。**
TUN 下部分过滤由核心的 TUN UID 规则决定；Redirect / TPROXY / Mixed / Enhance 等模式下，BoxProxy 还会根据 iptables、UID/GID 或 eBPF 匹配能力生成规则。**不要假设六种模式下的黑白名单效果完全一致。**

---

## 五、IPv6

`设置 → 基础代理配置 → IPv6`，三种取值：

| 选项 | 含义 |
| --- | --- |
| **启用 IPv6** | 让核心和 BoxProxy 处理 IPv6 |
| **IPv6 不进核心** | 绕过核心处理 |
| **禁用系统 IPv6** | 尝试关闭系统 IPv6 |

IPv6 是否真正生效还取决于核心配置、系统内核、iptables IPv6 NAT 和网络环境。

**遇到"IPv4 正常、IPv6 失败"**：同时检查这里的选择、源配置、最终启动配置；若日志出现 `ip6tables NAT 不可用, 跳过 IPv6 …`，那是**设备内核能力不足**，不是配置能解决的。

---

## 六、其他代理配置（各组开关）

入口：`设置 → 其他代理配置`

**代理能力**
- 性能模式（仅规则类模式可用）
- QUIC（仅 TPROXY / Enhance 可用）
- mihomo DNS 转发（仅 mihomo + 规则类模式）
- 代理 TCP / 代理 UDP（可用范围见能力矩阵）

**DNS 劫持**
- DNS TCP 劫持、DNS UDP 劫持开关
- 劫持策略：**关闭 / TPROXY / Redirect**

这些选项只在当前模式和核心能够使用时启用。例如 Redirect 本身主要处理 TCP，TUN/Mixed 的 TCP/UDP 接管通常由 TUN 配置决定，因此对应的独立开关可能置灰。

**资源限制**
- CPU 绑定（对应允许的 CPU 列表）
- cgroup 内存上限
- cgroup blkio 权重

绑定失败时应用会**跳过绑定**（日志写 `跳过 CPU 绑定: …, 不使用 taskset 启动核心`），不会因此拒绝启动；绑定的 CPU 超出可用范围时会自动收敛并写 `CPU 掩码已调整:`。

**厂商防火墙**
- "启动时清理"：在适用的**非 TUN 模式**启动时，尝试清理 ColorOS 或 ZTE 相关防火墙规则，用于缓解部分欧加真、红魔等设备上 Play 商店 / Google 服务联网异常。
- **不保证所有系统版本都能修复**，且可能影响厂商原有网络策略。**建议前要说明这一点，不要当成万能解法。**

---

## 七、自动覆写与最终启动配置

`设置 → 基础代理配置 → 自动覆写` 开启后，BoxProxy 会根据当前核心、运行模式、端口、DNS、IPv6、应用列表和接口规则**改写最终启动配置**。

- mihomo：读取 YAML，按模式写入或更新 TUN、端口、DNS 和 eBPF listener 等内容。
- sing-box：读取 JSON/JSONC/YAML，生成最终运行配置；必要时写入 `inbounds`、DNS、FakeIP 和路由设置。
- Xray / V2Fly / Hysteria：**不会**自动生成完整运行配置，主要由用户自行维护。

**生成顺序**：源配置 → 注入订阅 provider（仅 mihomo）→ **覆写脚本**（若勾选了）→ 上面这些自动覆写设置 → 写入 `run/state/config/startup-config`。也就是**脚本先跑、BoxProxy 的设置后写**，被接管的字段（端口 / DNS / TUN / 模式 / 日志级别 / IPv6 / allow-lan / external-controller）以 BoxProxy 为准——脚本改不动它们，详见 `override-scripts.md` 第五节。

**强制的例外**：mihomo TUN 启用 CNIP 时，`auto-route` 和 `auto-redirect` 会被**强制设为 `false`**，由 BoxProxy 负责 CNIP 的策略路由，避免重复接管。用户看到这两项被改掉属**正常行为**，不要当成 bug。

最终启动配置位于 `run/state/config/startup-config`。**出现核心启动失败、配置格式错误、端口冲突、订阅展开异常或模式参数不符预期时，优先检查它，而不是只看源配置。**

---

## 八、怎么给用户推荐模式

| 用户情况 | 建议 |
| --- | --- |
| 第一次用 | **TUN** + mihomo + 内置极简配置 |
| 需要按应用分流 | TUN 下能力有限；如需精细控制可考虑 TPROXY / Redirect，但要接受更复杂的配置要求 |
| 需要 UDP 透明转发 | TPROXY（或 Enhance） |
| 只需要 TCP | Redirect |
| 明确要 eBPF | 先准备兼容分支核心并导入，再切模式 |
| 想要最省心 | 留在 TUN，不要去动能力更复杂的模式 |

**切模式后必须提醒**：重新生成/确认最终启动配置，并重新验证应用黑白名单是否仍按预期生效。
