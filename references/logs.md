# 日志：文件、读取方式与完整字典

---

## 一、日志文件

全部位于运行目录的 `run/` 下：

| 文件 | 内容 | 何时看 |
| --- | --- | --- |
| `runs.log` | **boxctl 主日志**：启动/停止、配置改写、规则创建、生命周期脚本、能力探测、错误 | 排查首选 |
| `mihomo.log` / `sing-box.log` / `xray.log` / `v2fly.log` / `hysteria.log` | 核心自身输出 | 核心崩溃、启动后立即退出时**必看** |
| `net.log` | 网络匹配 / 网络控制 / **规则组命中与动作**（**需先开启"启用网络控制日志"**） | 网络匹配、防回环问题 |
| `pre-start.log` / `post-stop.log` | 生命周期脚本（服务启动前 / 停止后）的**完整输出** | 挂的脚本没生效或报错 |
| `boot.log` | 开机自启脚本执行日志 | 开机没自动启动 |

**日志语言跟随 App 语言设置**（简体中文 / 繁体中文 / 英文 / 俄语）。中文界面的日志就是中文。

## 二、怎么让用户取日志

1. `工具 → 日志查看` —— 列出 `run/` 下日志，显示**末尾约 800 行**（需 Root）。
   - 页面支持：切换日志文件、**按等级过滤**（INFO / DEBUG / WARN / ERROR）、**关键字搜索**、排序、自动刷新（约 1.5 秒）、卡片视图；也能删除选中的日志文件（**属 L3，删了就没证据**）。
2. 用 Root 文件管理器打开 `/data/user/0/com.boxproxy.box/files/box/run/` 取完整文件。
3. 直接截图界面报错。

**脱敏**：`net.log` 含 Wi-Fi SSID、BSSID、接口名、本机 IP、运营商信息；`pre-start.log` / `post-stop.log` 是用户自己的脚本输出，**可能含路径、token 甚至账号**。转述或让用户外发前必须打码。

---

## 三、日志字典（中文界面原文）

### 启动 / 停止

| 日志行 | 含义 |
| --- | --- |
| `启动: 工作目录 {workdir}, 核心 {core}, 模式 {mode}, 配置 {config}, TUN {tun}, TPROXY {tproxy}, REDIRECT {redir}, DNS {dns_mode}:{dns_port}, IPv6 {ipv6}, CNIP {cnip}({cnip_mode})` | **一次启动的快照**，先看这行确认实际生效的参数 |
| `启动完成: 服务已启动, 入站规则已应用` | 启动成功 |
| `启动失败: {error}` | 启动失败，原因在 error |
| `停止: 清理入站规则并停止核心 {core}, 模式 {mode}` | 正在停止 |
| `停止完成: 入站规则已清理, 服务已停止` | 停止成功 |
| `重启: 核心 {core}, 模式 {mode}` | 正在重启 |
| `状态: 核心 {core}, 模式 {mode}, TUN {tun}, tproxy {tproxy}, redir {redir}, DNS {dns}, 性能模式 {performance}` | 状态汇总 |

### 核心与配置

| 日志行 | 含义 |
| --- | --- |
| `核心配置读取: {status}, 配置 {config}, TPROXY {tproxy}({tproxy_source}), REDIRECT {redir}({redir_source}), DNS 端口 {dns_port}({dns_port_source}), TUN {tun}({tun_source}), Fake-IP IPv4 {fake4}({fake4_source}), Fake-IP IPv6 {fake6}({fake6_source})` | **各参数的实际来源**：括号里的 `_source` 标明取自核心配置还是用默认值 |
| `核心配置覆写: 已关闭` | 自动覆写没开 |
| `核心启动配置: {core} 不支持生成` | Xray/V2Fly/Hysteria 的**预期行为** |
| `核心启动配置: {core}, 模式 {mode}, 配置 {config}` | 正在生成最终启动配置 |
| `核心启动配置: {core} 已更新` / `{core} 无需更新` | 生成结果 |
| `核心检查: bin {bin}, 配置 {config}` | 启动前检查 |
| `配置检查: {core}` / `配置检查: {core} 无需检查` | 检查开始（hysteria 无需检查） |
| `配置检查缓存命中: {config}` | 复用上次结论 |
| `配置检查通过: {core}` | 配置没问题 |
| `配置检查失败: {core}, {detail}` | **配置有语法或语义错误**，detail 是原因 |
| `服务启动: 核心 {core}, 工作目录 {workdir}, 配置 {config}` | |
| `服务启动命令: {command}` | **实际执行的命令行**，排障很有用 |
| `服务已启动: {core} PID {pid}` | |
| `核心 {core} 启动后立即退出, 最近日志: {detail}` | **核心自己崩了** → 看 `run/<核心名>.log` |
| `{core} 已在运行, 先停止旧进程` | |
| `服务停止: 核心 {core}, PID 文件 {pid_file}` / `服务停止: {core} PID {pid} 发送 SIGTERM` / `服务停止: SIGTERM 后仍在运行, 执行强制停止` / `服务已停止: {core}` | 停止流程 |
| `服务未运行: {core}` / `{core} 未运行` / `{core} 正在运行: PID {pid}` | 状态判断 |
| `服务状态: 核心 {core}, PID 文件 {pid_file}` | |
| `预览完成, 未启动服务: {core}` | 只做了校验 |
| `服务启动失败: {error}` | |
| `{core} 覆写脚本: 已启用 {enabled} 个, 已应用 {applied} 个, 失败 {failed} 个` | **每次生成启动配置的汇总行**（INFO）。脚本问题先看它，没有这行说明这次没走脚本流程 |
| `{core} 覆写脚本: 已启用 {count} 个, 清单 {manifest}` | 实际读到的清单与路径（DEBUG） |
| `已应用 {core} 覆写脚本: {script}` | 单个脚本执行成功（DEBUG） |
| `{core} 覆写脚本 {script}: changed: {keys}` / `changed: none` | 该脚本改动了哪些**顶层键**；`none` = 它什么都没改（DEBUG） |
| `{core} 覆写脚本 {script}: {output}` | 脚本里 `console` 的输出，最多 20 行（DEBUG） |
| `{core} 覆写脚本执行失败: {script}: {error}` | 脚本失败（WARN），**冒号后是原因原文** |
| `mihomo 代理组 {group} 引用了未定义的 {target}, 已从组内移除` | 脚本删/改组后留下的悬空引用，写入前已兜底剔除（WARN） |
| `sing-box 出站 {outbound} 引用了未定义的 {target}, 已从出站中移除` | 同上，sing-box 版（WARN） |
| `未选择配置文件: 启动配置仅由覆写脚本与自动覆写设置生成` | mihomo / sing-box 允许不选配置文件 |

### 权限与目录

| 日志行 | 含义 |
| --- | --- |
| `目录已检查: {path}` | |
| `核心权限无需更新: {path}` | setuid/setgid 已正确 |
| `核心权限已检查: {path}` | 刚设置完 6755 权限 |
| `核心权限更新失败 ({failed}): {path}, 核心可能缺少 setuid/setgid` | **权限没设上**，核心可能起不来或行为异常 |
| `状态缓存清理: 删除失败 {path}: {error}` | 陈旧状态没清掉，可能影响状态判断 |

### 前置校验（失败即起不来）

| 日志行 | 含义 |
| --- | --- |
| `未选择配置文件` | 还没选当前配置 |
| `未检测到核心: {path}` | 核心文件不存在 |
| `未检测到源配置文件: {path}` | 源配置不存在 |
| `未知核心: {core}` / `未知网络模式: {mode}` | 配置里写了不认识的值 |
| `运行时启动配置未生成: {path}` | 最终启动配置缺失 |
| `代理模式 {mode} 无效, 按全局代理处理` | 代理范围值无效，退化为全局 |

### 规则创建与入站

| 日志行 | 含义 |
| --- | --- |
| `入站规则已应用: 模式 {mode}, 核心 {core}` / `清理入站规则: 模式 {mode}, 核心 {core}` / `入站规则已清理` | 规则生命周期 |
| `{mode}: 创建透明代理规则` | 规则类模式开始建规则 |
| `TUN: 设备 {device}` | TUN 模式建规则 |
| `规则上下文: 模式 {mode}, 核心 {core}, TCP {tcp}, UDP {udp}, QUIC {quic}, DNS {dns_mode} TCP {dns_tcp} UDP {dns_udp}, CNIP {cnip}({cnip_mode}), owner {uid}:{gid}, UID {uid_count} 个, GID {gid_count} 个, CNIP 强制 UID {force_uid_count} 个, TPROXY {tproxy4}/{tproxy6}, ipset {ipset}, ip6 NAT {ip6_nat}` | **一屏看全所有开关的实际取值**，判断"某个开关到底有没有生效"就靠它 |
| `{family} {kind} 规则已创建` | 正常 |
| `{family} {kind} 规则创建失败: {error}` / `{family} {kind} 已跳过: {error}` | 部分规则没建起来 |
| `iptables 插入规则失败: {error}` | 常与内核、SELinux、模块缺失有关 |
| `ip6tables NAT 不可用, 跳过 IPv6 {target}` | **内核不支持 IPv6 NAT**，IPv6 会失败 |
| `{family} QUIC 阻断规则失败 (UDP 端口 {ports}), QUIC 可能未被阻断` | QUIC 没被拦住 |
| `{family} 性能旁路: addrtype 不可用, 回退到显式回环` | 性能模式回退 |
| `性能模式: 已启用, {detail}` / `性能模式: 已关闭` | |
| `厂商防火墙清理: {summary}` | 执行了厂商防火墙清理 |

### 回环与绕过

| 日志行 | 含义 |
| --- | --- |
| `TUN 核心进程绕过失败, 可能出现流量回环` | TUN 下有回环风险 |
| `核心 owner 绕过失败, 回退到 mark 绕过` | 已自动回退 |
| `{target} 核心进程绕过失败: owner 匹配不可用, 可能出现 DNS 回环` | DNS 可能回环 |
| `本地 IP 防回环已刷新: {summary}` / `本地 IP 防回环更新失败: {error}` | 本地 IP 防回环状态 |
| `已禁用系统 IPv6` | IPv6 选了"禁用系统 IPv6" |

### TUN 设备

| 日志行 | 含义 |
| --- | --- |
| `TUN 设备已检测到: {device}` | 正常 |
| `TUN 设备 {device} 12 秒内未检测到, 仍继续应用规则` | 设备没及时出现，**后续可能不通** |
| `核心 {core} 未配置 TUN 设备, 跳过 TUN 规则` | 核心配置里没有 TUN 段 |

### eBPF

| 日志行 | 含义 |
| --- | --- |
| `eBPF 规则匹配不可用: {reason}. 此设备请切换为标准规则/ipset` | **eBPF 用不了**，按提示改标准规则或 ipset |
| `eBPF map 已热更新` / `eBPF map 热更新失败, 重新加载匹配器: {error}` | 热更新状态 |

### CNIP

| 日志行 | 含义 |
| --- | --- |
| `CNIP 绕过未启用, 跳过 ipset` | 没开 CNIP 或 IPv4/IPv6 都没启用 |
| `CNIP 使用 eBPF 匹配, 跳过 ipset 导入` | 正常，走 eBPF 匹配 |
| `CNIP 模式为 {mode}, 跳过 ipset 导入` | 按匹配方式跳过 |
| `ipset 不可用, 跳过 CNIP 绕过` | 内核缺 ipset → 改 eBPF |
| `CNIP ipset 已刷新` / `CNIP eBPF 匹配器已刷新` | 数据已更新 |
| `CNIP eBPF 匹配器已加载` | 正常，CNIP 生效 |
| `CNIP 文件不存在, 跳过 {name}: {path}` | 数据文件缺失 → 重新下载 |
| `{name} 未变化, 跳过导入` | 无变更 |
| `CNIP 已导入: {name}` | 导入成功 |
| `保留 CNIP ipset, 供下次启动复用` | 正常 |

### 共享网络

| 日志行 | 含义 |
| --- | --- |
| `共享网络 MAC 白名单为空, 跳过以下接口代理: {ifaces}` | **白名单为空 ⇒ 这些接口不被代理**，热点不生效的典型原因 |

### 资源限制

| 日志行 | 含义 |
| --- | --- |
| `资源限制: 已关闭` | 没启用 |
| `资源限制已应用: PID {pid}, {applied}` | 成功 |
| `资源限制部分失败: PID {pid}, 已应用 {applied}, 失败 {failed}` | 部分生效 |
| `跳过 CPU 绑定: {error}, 不使用 taskset 启动核心` | 绑定失败但**不影响启动** |
| `CPU 掩码已调整: {requested} → {effective}, 可用 {available}` | 掩码自动收敛 |

### 网络匹配 / 网络控制（写入 `net.log`）

| 日志行 | 含义 |
| --- | --- |
| `{observation}, 暂不切换服务` | 条件命中但策略是不切换 |
| `{observation}, {policy}, {action}, 目标配置: {target_config}` | 策略已应用 |
| `{observation}, {policy}, 目标配置: {target_config}, 执行失败: {error}` | 策略执行失败 |
| `{observation}, {policy}, 配置已切换: {from_config} -> {target_config}, {action}` | 配置切换成功 |
| `{observation}, {policy}, 配置已是目标配置: {target_config}, {action}` | 无需切换 |
| `{observation}, 配置切换失败: {from_config} -> {target_config}: {error}` | 切换失败 |
| `{observation}, {policy}, 脚本已执行: {script}, 退出码 {exit_code}` | 脚本动作成功 |
| `{observation}, {policy}, 脚本执行失败: {script}: {error}` | 脚本动作失败 |
| `网络监控事件监听异常，正在重试: {error}` | 监听重试中，**不致命** |
| `网络状态重算失败: {error}` | |
| `读取运行配置失败, 继续使用当前配置: {error}` | 沿用旧配置 |

> `{observation}` 会展开成网络观测内容，例如 Wi-Fi 名称、BSSID、接口、IP。**转述前脱敏。**

### 网络匹配规则组（写入 `net.log`）

| 日志行 | 含义 |
| --- | --- |
| `{observation}, 规则组已命中: {group}` | 该组条件成立 |
| `{observation}, 没有规则组命中` | 所有组都没命中，按未匹配策略处理 |
| `{observation}, 规则组 {group} 已命中, 第 {step} 步, {action}` | 执行了某一步动作（动作无目标时是这种形式） |
| `{observation}, 规则组 {group} 已命中, 第 {step} 步, {action}: {target}` | 同上，带目标（配置名或脚本名） |
| `{observation}, 规则组 {group} 已命中, 第 {step} 步, {action}, 执行失败: {error}` | 该步失败；勾了"失败时继续"才会继续后面的步骤 |
| `{observation}, 规则组 {group}, 条件表达式无法解析, 按未命中处理: {expression}` | 表达式非法，整组被跳过 |

### 生命周期脚本（写入 `runs.log`，输出另存 `pre-start.log` / `post-stop.log`）

| 日志行 | 含义 |
| --- | --- |
| `生命周期脚本 {event}: 执行 {script}` | 开始在启停链路里跑脚本（`{event}` 是 `pre-start` / `post-stop`） |
| `生命周期脚本 {event}: 已完成 {script}` | 执行成功 |
| `生命周期脚本 {event} 失败: {error}` | 失败（超时、非 0 退出、脚本不存在等），**服务启停可能仍继续** |
| `无法保存脚本执行记录: {error}` | 结果没写进数据库，界面上的"上次运行"会不准 |

> 手动运行不走 boxctl，所以**不会有这几行**；手动结果直接显示在界面上。

### Clash API 历史采集

| 日志行 | 含义 |
| --- | --- |
| `Clash API 历史采集异常，正在重试: {error}` | 采集重试中 |

### 监控

| 日志行 | 含义 |
| --- | --- |
| `监控: 运行={running}, 锁持有={lock_held}, 身份校验={identity_verified}, PID {pid}` | 后台监控健康状态 |

### 命令失败详情

| 日志行 | 含义 |
| --- | --- |
| `{stage}: {command}, stdout: {stdout}, stderr: {stderr}` | 某条命令失败时的完整上下文，**常能直接看出根因** |

### 开机自启（App 侧提示，非 boxctl 日志）

| 提示 | 含义 |
| --- | --- |
| `开机自启：准备启动服务` | 开机时开始处理 |
| `开机自启：服务启动命令已完成` | 执行完成 |
| `开机自启：运行文件尚未就绪` | 运行文件没准备好，本次跳过 |
| `开机自启配置保存失败` | 开关状态没存上 |
| `开机脚本安装失败` / `开机脚本移除失败` | 写入/删除 `/data/adb/service.d/boxproxy-box.sh` 失败 |

---

## 四、日志排查小抄

**"为什么某个开关没生效？"** → 看 `规则上下文:` 那一行，它把 TCP/UDP/QUIC/DNS/CNIP/owner/UID/GID/端口/ipset/ip6 NAT 的实际取值全列出来了。

**"端口到底是多少？"** → 看 `核心配置读取:` 的 `({..._source})`，能区分是取自核心配置还是默认值。

**"核心为什么起不来？"** → 先看 `配置检查失败:`，再看 `核心 {core} 启动后立即退出, 最近日志: {detail}`，然后去 `run/<核心名>.log`。

**"规则建成功了吗？"** → 搜索 `规则已创建` / `规则创建失败` / `已跳过` / `iptables 插入规则失败`。

**"是不是回环了？"** → 搜索 `回环` / `绕过失败`。
