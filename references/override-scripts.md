# 覆写脚本（mihomo / sing-box，JavaScript）

**先分清两个"脚本"**——用户说"脚本"时先确认是哪一种，它们完全无关：

| | 覆写脚本（本文） | `工具 → 脚本` |
| --- | --- | --- |
| 文件 | `.js`，放在各核心目录的 `scripts/` | `.sh`，放在 `box/scripts/` |
| 权限 | 沙箱内跑，**不能读写文件、不能联网** | 以 **root** 执行，可挂到服务启停 |
| 作用 | 改写交给核心的配置 | 执行系统命令 |
| 入口 | `设置 → 基础代理配置 → 覆写脚本` | `工具 → 脚本` |

> 覆写脚本是 **BoxProxy 自己的功能**，不是核心的能力：核心不认识 `.js`，是 BoxProxy 在生成最终启动配置时先跑脚本。**不要**拿核心官方文档解释它的行为。

---

## 一、它是什么、在哪

- 入口：`设置 → 基础代理配置 → 覆写脚本`。**只有当前核心是 mihomo 或 sing-box 时才出现**；换到 xray / v2fly / hysteria 就没有这个入口。
- 运行时机（每次生成最终启动配置时）：

  ```text
  读源配置 → 注入订阅 proxy-providers（仅 mihomo）→ 按顺序跑脚本 → 写 BoxProxy 管理的设置 → 写 run/state/config/startup-config
  ```

  也就是：**脚本先跑，BoxProxy 的设置后写**，被接管的字段以 BoxProxy 为准（见第五节）。
- 结果**只体现在启动配置里**，不会去改用户的源配置文件。想看结果：`设置 → 基础代理配置 → 查看启动配置`。
- 脚本目录与启用清单（都在运行根目录内）：

  | 核心 | 脚本目录 | 启用清单 |
  | --- | --- | --- |
  | mihomo | `mihomo/scripts/` | `run/state/config/mihomo-scripts.yaml` |
  | sing-box | `sing-box/scripts/` | `run/state/config/sing-box-scripts.yaml` |

  清单里列出的脚本才会运行，**列表顺序就是执行顺序**；不在清单里的 `.js` 等于"没勾选"。清单可手改（YAML 序列，`#` 开头是注释）。

---

## 二、怎么用（界面操作）

| 动作 | 怎么做 |
| --- | --- |
| 新建 | 覆写脚本页 `+` → **新建文件**，填名字（必须 `.js` 结尾），会得到一份空模板 |
| 导入 | `+` → **导入文件**，选设备上的 `.js`（上限 512 KiB） |
| 下载 | `+` → **下载**，填 URL 与文件名；下载过的脚本长按菜单里多一项"更新" |
| **启用 / 停用** | **单击脚本行**切换勾选——可以勾上，也可以取消勾选 |
| 编辑 | 长按 → **编辑**（内置编辑器，有 JS 语法高亮） |
| 更新 / 导出 / 重命名 / 删除 | 长按 → 对应项 |
| 看效果 | `设置 → 基础代理配置 → 查看启动配置` |

**执行顺序 = 文件名排序（A→Z，忽略大小写），不是勾选顺序。** 所以要按顺序编号：`01-prepend-rules.js`、`02-rebuild-groups.js`。

**勾选 / 取消勾选 / 改名 / 删除 / 导入 / 下载 / 在编辑器里保存之后，BoxProxy 会立刻重新生成启动配置**；服务在运行中时还会自动重启核心让新配置生效。所以"勾上之后还要手动点重新生成吗"——不用。

备份：脚本与清单都在备份范围内（脚本随核心配置目录、清单在 `run/state/`）。

---

## 三、脚本契约（写脚本时必须遵守）

```js
function main(config, profileName) {
  // config      当前核心配置解析出来的对象（可以原地修改）
  // profileName 当前配置文件的名字，例如 "config.yaml"；没选配置文件时是空字符串
  config.rules = ["DOMAIN,example.com,DIRECT"].concat(config.rules || []);
  return config;  // 返回一个对象
}
```

| 事项 | 规则 |
| --- | --- |
| 入口函数 | 必须叫 `main`；两个参数依次是配置对象、配置文件名字 |
| `config` 是什么 | mihomo：源 YAML 解析成的对象（`proxies`、`proxy-groups`、`rules`、`proxy-providers`、`dns`、`tun`、`mixed-port`…）。sing-box：源 JSON / JSONC 解析成的对象（`inbounds`、`outbounds`、`route`、`outbound_providers`…）。顶层锚点模板（`&xxx`）已被展开并移除。**没选配置文件时是空对象 `{}`** |
| 返回值 | 返回对象 → 用返回值；返回 `undefined` / `null` / 字符串 / 数字 → **保留你改过的那个 `config`**（所以"原地改 + 不 return"也行）。返回值必须是对象（映射），不能是数组 |
| **不要用 `async` / 返回 Promise** | 沙箱没有事件循环，Promise 会被当成普通对象序列化成 `{}`，**等于把整份配置清空** |
| `console` | 只有 `log` / `info` / `warn` / `error` / `debug` / `table`，**每个只接收一个参数**（多写的参数会被丢掉）；对象自动转 JSON。输出进 `runs.log` 的 **DEBUG** 等级 |
| 沙箱里**没有** | `require`、`import`、`fetch`、`XMLHttpRequest`、`process`、`Buffer`、文件读写、`setTimeout` / `setInterval`、`localStorage`。**脚本不能联网、不能读文件**（要下载东西请用"下载"功能） |
| 语言 | QuickJS，ES2023 常用语法可用：箭头函数、模板串、解构、`?.`、`??`、`Array.map/filter/reduce`、`JSON`、`Math`、正则、`Map` / `Set`、`Date` |

**失败语义**（对用户解释"为什么没生效"时很关键）：

- 某个脚本失败（语法错、抛异常、超时、返回值不是对象…）→ **只丢这个脚本**：记一条 WARN，配置保持"上一个脚本跑完的样子"，后面的脚本继续跑。
- 脚本失败**永远不会**阻止启动配置生成。
- 脚本写出的配置如果核心不接受，生成仍然成功，但会在**配置检查阶段**失败并给出核心的报错原文（`配置检查失败: {core}, {detail}`）。

---

## 四、限制速查表

| 项 | 上限 |
| --- | --- |
| 单个脚本文件 | 512 KiB（界面导入时也会拦） |
| 同时启用 | 64 个（超出按顺序截断并记 WARN） |
| 单个脚本运行时间 | **5 秒**（墙钟；超时该脚本失败，其余继续） |
| 脚本内存 | 256 MiB |
| JS 栈 | 1 MiB |
| 配置大小 | 8 MiB |
| `console` 输出 | 1000 条 / 1 MiB，超过丢弃 |

---

## 五、脚本改不动的字段（"我改了没用"的头号原因）

`自动覆写` 开启时，BoxProxy 在**脚本之后**写它自己管理的字段，因此脚本对这些字段的修改会被覆盖：

- 端口：`mixed-port`、`redir-port`、`tproxy-port`
- `dns`、`tun`（含 eBPF listener）
- 运行参数：`mode`、`log-level`、`ipv6`、`allow-lan`、`external-controller` 及其 `secret`、`unified-delay` 等

给用户的正确说法：**这些字段请在界面里改**（`设置 → 基础代理配置` / DNS / 其他代理配置）；确实要让脚本说了算，就得**关闭"自动覆写"**——但那样 BoxProxy 也不再按当前核心与模式写端口、DNS、TUN，需要用户自己维护这些内容。

脚本本身**不受**"自动覆写"开关影响：跑不跑只看有没有勾选。

**订阅 provider 例外**：mihomo 的 `proxy-providers` 在脚本之前注入，所以脚本对 provider 的修改会保留（每次都按脚本的结果走）。

---

## 六、节点不在配置里（和 Clash Verge Rev / Party 最大的不同）

BoxProxy 用订阅 provider：**节点由核心运行时拉取，不在 `config.proxies` 里**（sing-box 同理，节点在 `outbound_providers` 指向的远程文件里）。

- 网上那种"遍历 `config.proxies` 剔除高倍率 / 广告节点"的脚本，在 BoxProxy 里**通常什么都不做**（`config.proxies` 基本是空的，或只有用户手写的少数节点）。
- 要过滤订阅节点，正确做法是给 provider 加 `filter` / `exclude-filter` / `override`（脚本里改 `config["proxy-providers"]`，或在配置/订阅里直接写）。
- 反过来，"按地区批量生成组"这类**组级**脚本完全可用——它们不依赖节点是否内联，配合 `include-all: true` + `filter` 正则即可。

---

## 七、跑完之后的兜底

脚本删掉 / 改掉组名、出站 tag 之后，BoxProxy 在写盘前会把**指向不存在目标的引用**剔掉，并记一条 WARN：

- mihomo：`mihomo 代理组 {group} 引用了未定义的 {target}, 已从组内移除`
- sing-box：`sing-box 出站 {outbound} 引用了未定义的 {target}, 已从出站中移除`

注意：这只兜底"引用已消失的目标"，**不会把被删掉的组补回来**。看到这类 WARN，说明脚本的删除/改名影响了别处的引用，应回去检查脚本。

---

## 八、脚本怎么写（给 AI 与用户的写作指南）

### 写作纪律

1. **先问清三件事**：核心是 mihomo 还是 sing-box；要改配置的哪一块；现在那份配置长什么样（让用户贴相关片段，或看"查看启动配置"）。
2. 只写"读配置对象 → 改 → 返回"的脚本，**不要试图做 IO**（下载、读写文件、联网一律做不到）。
3. 用固定骨架，原地改并 `return config`：

   ```js
   function main(config, profileName) {
     // ...改动...
     return config;
   }
   ```

4. **不要**写 `return { ... }` 这种"新建对象"的返回（会丢掉 `proxies`、`proxy-providers`、运行参数等一切没写进去的东西）。确实要新建对象时必须展开：`return { ...config, mode: "rule" }`。
5. 改之前先判断存在性，别假设字段一定在：`config.rules = [...].concat(config.rules ?? [])`、`Array.isArray(x)`、`(config["proxy-groups"] ?? [])`。
6. **不要删你不理解的键**，不要用 `delete` 做"清理"；一次脚本只干一件事，需要多步就拆成 `01-`、`02-` 多个脚本（顺序按文件名）。
7. 不要在脚本里写用户的凭据、订阅链接或 token（脚本会被备份、导出、分享）。
8. 能在源配置里直接写清楚的东西，就不要用脚本——脚本适合"必须计算"或"每次订阅更新后都要重新加工"的场景。
9. 给用户的验证步骤固定三步：**勾选 → 看"查看启动配置" → 看日志**（`INFO` 汇总行、`DEBUG` 逐脚本、`WARN` 失败）。

### 常用模式

**① 加规则（最常用，顺序敏感）**

```js
function main(config, profileName) {
  const prepend = [
    "DOMAIN,ads.example.com,REJECT",
    "DOMAIN-SUFFIX,example.org,DIRECT"
  ];
  config.rules = prepend.concat(config.rules || []);
  return config;
}
```

**② 按地区批量生成代理组**（组级，和节点在不在配置里无关）

```js
function main(config, profileName) {
  const regions = [
    { name: "HK", filter: "(?i)香港|HK|Hong" },
    { name: "JP", filter: "(?i)日本|JP|Japan" }
  ];
  const base = { type: "url-test", interval: 300, tolerance: 50, lazy: true,
                 "include-all": true };
  const groups = (config["proxy-groups"] || []).filter(
    (group) => !regions.some((region) => region.name === group.name)
  );
  for (const region of regions) {
    groups.push({ ...base, name: region.name, "exclude-filter": region.filter });
  }
  config["proxy-groups"] = groups;
  return config;
}
```

**③ 调订阅 provider 的过滤（节点级需求的正确出口）**

```js
function main(config, profileName) {
  const providers = config["proxy-providers"] || {};
  for (const name of Object.keys(providers)) {
    providers[name] = {
      ...providers[name],
      "exclude-filter": "(?i)官网|流量|到期|重置|订阅"
    };
  }
  config["proxy-providers"] = providers;
  return config;
}
```

**④ sing-box：改路由规则、清理 selector**

```js
function main(config, profileName) {
  const route = config.route || {};
  route.rules = [{ domain_suffix: ["example.com"], outbound: "direct" }]
    .concat(route.rules || []);
  config.route = route;

  // 指向不存在 tag 的条目会被核心拒绝启动，顺手剔掉
  const tags = new Set((config.outbounds || []).map((outbound) => outbound.tag));
  config.outbounds = (config.outbounds || []).map((outbound) => {
    if (!Array.isArray(outbound.outbounds)) return outbound;
    return { ...outbound, outbounds: outbound.outbounds.filter((tag) => tags.has(tag)) };
  });
  return config;
}
```

> sing-box 的 `outbound` / `action` 字段在 1.10 / 1.11 之间有过变化，写规则前先确认用户核心版本，或让用户以核心报错为准。

---

## 九、日志里怎么认

| 日志行（中文界面） | 等级 | 含义 |
| --- | --- | --- |
| `{core} 覆写脚本: 已启用 {enabled} 个, 已应用 {applied} 个, 失败 {failed} 个` | INFO | **每次生成配置的汇总行**。没有这一行 ⇒ 这次没走脚本流程 |
| `{core} 覆写脚本: 已启用 {count} 个, 清单 {manifest}` | DEBUG | 实际读到的清单与路径 |
| `已应用 {core} 覆写脚本: {script}` | DEBUG | 单个脚本跑成功 |
| `{core} 覆写脚本 {script}: changed: key1, key2` | DEBUG | 该脚本改动了哪些**顶层键**；`changed: none` 表示它什么都没改 |
| `{core} 覆写脚本 {script}: log: ...` | DEBUG | 脚本里 `console` 的输出（最多 20 行） |
| `{core} 覆写脚本执行失败: {script}: {error}` | WARN | 脚本失败，后面还有原因原文 |
| `mihomo 代理组 {group} 引用了未定义的 {target}, 已从组内移除` | WARN | 脚本删/改了组，别处还在引用（已兜底） |
| `sing-box 出站 {outbound} 引用了未定义的 {target}, 已从出站中移除` | WARN | 同上（sing-box） |

日志页默认只显示 `DEBUG` 及以上；看不到逐脚本行时先确认日志等级。

---

## 十、故障排查

| 现象 | 原因 | 怎么办 |
| --- | --- | --- |
| 勾选了但启动配置没变化 | ① 脚本没改到任何东西 ② 改的是被接管的字段 ③ 脚本失败 ④ 没重新生成 / 核心没重启 | 先看日志汇总行与 `changed:`；`changed: none` 说明脚本逻辑没命中目标；再对照第五节 |
| 日志里只有 `覆写脚本执行失败` | 脚本报错 | 按 WARN 里的原因改脚本；常见是语法错、字段名写错、超时 |
| `script execution failed: ...` | 语法 / 运行错误 | 报错行号是**拼接后程序**的行号（大致 = 脚本行号 + 前缀行数）；只说最后一行通常是括号没闭合 |
| `script error: ...` | 脚本自己抛了异常 | 按信息里的原文改；注意 `config.x.y` 在 `x` 不存在时会抛错 |
| 超时（5 秒） | 死循环、超大数组、超大字符串拼接 | 缩小处理范围；把大工作拆到多个脚本 |
| `script result must be a configuration mapping` | 返回了数组 / 字符串 / 数字 | 返回对象（`return config`） |
| **启动配置被清空 / 少了一大块** | 脚本 `return { ... }` 新建对象却没带 `...config` | 改成原地改 + `return config`，或补 `...config` |
| 代理组报 `'X' not found` / 组消失 | 脚本删了组或改了组名，别处还引用 | 看 WARN 的"引用了未定义的…"；让脚本同时修正引用，或不要删这个组 |
| 改了端口 / DNS / TUN 没生效 | 这些字段由 BoxProxy 接管 | 改界面设置，或关闭"自动覆写"（见第五节） |
| 核心起不来 | 脚本产出的配置核心不接受 | 看 `配置检查失败: {core}, {detail}`；先取消勾选脚本确认因果 |
| 脚本在列表里但没运行 | 没在清单里（未勾选），或清单里名字与文件不一致 | 单击行确认勾选状态；或看 `run/state/config/<核心名>-scripts.yaml` |
| 脚本没跑完就被跳过 | 超过 64 个启用脚本 | 精简启用数量（超出的会被截断并记 WARN） |

**给用户的通用排查顺序**：`工具 → 日志查看` 搜 `覆写脚本` → 看 INFO 汇总行有没有"已应用/失败" → 打开 `设置 → 基础代理配置 → 查看启动配置` 搜脚本要改的关键字 → 需要时临时只留一个脚本，二分定位。
