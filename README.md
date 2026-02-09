# 📦 Box 模块

本项目深受 [CHIZI-0618/box4magisk](https://github.com/CHIZI-0618/box4magisk) 和 [taamarin/box_for_magisk](https://github.com/taamarin/box_for_magisk) 的启发和影响，在此向原作者们表示衷心的感谢！

---

## 📋 目录

- [目录结构](#-目录结构)
- [必要依赖](#-必要依赖)
- [下载、安装与配置](#-下载安装与配置)
- [核心脚本指令](#-核心脚本指令)
- [网络模式详解](#-网络模式详解-network_mode)
- [配套管理APP](#-配套管理app)
- [致谢](#-致谢)

---

## 📁 目录结构

模块刷入后，主要工作目录位于 `/data/adb/box/`。结构如下：

```
/data/adb/box/
├── bin/                # 存放 clash, sing-box 等代理核心的可执行文件
│
├── hysteria/           # Hysteria 核心的配置文件目录 (e.g., config.yaml)
├── mihomo/             # Mihomo 核心的配置文件目录 (e.g., config.yaml)
├── sing-box/           # Sing-box 核心的配置文件目录 (e.g., config.json)
├── v2fly/              # V2Fly 核心的配置文件目录 (e.g., config.json)
├── xray/               # Xray 核心的配置文件目录 (e.g., config.json)
│
├── scripts/            # 存放模块的核心脚本
│   ├── box.service     # 主要服务管理脚本
│   ├── box.iptables    # 防火墙规则管理脚本
│   └── box.tool        # 实用工具箱脚本
│
├── run/                # 运行时目录，用于存放日志、PID等临时文件
│
├── ap.list.cfg         # [可配置] 应用列表配置
├── crontab.cfg         # [可配置] 定时任务配置
├── package.list.cfg    # [可配置] 包列表配置
└── settings.ini        # [重要] 模块总配置文件，你的主要配置区域！
```

> **注意**: `run/` 目录可能在模块首次运行时自动创建。

---

## 🔧 必要依赖

为了确保模块所有功能正常运行，系统环境中必须包含以下两个组件：

- **`yq`**: 一个轻量级的命令行 YAML, JSON, XML 处理器，用于解析和修改配置文件。
- **`curl`**: 一个强大的网络数据传输工具，用于下载订阅、更新资源等。

> **请注意**: 缺少以上任一依赖都可能导致模块无法启动或功能异常。

---

## 🚀 下载、安装与配置

有关详细的下载、安装和配置指南，请参阅：
➡️ **[Wiki](https://github.com/boxproxy/box/wiki)**

---

## ⚙️ 核心脚本指令

可使用 `su` 获取 root 权限后执行以下命令，来管理模块的运行状态。

### `box.service`

模块的主服务控制脚本，用于管理代理核心的生命周期和定时任务。

```bash
# 用法: su -c /data/adb/box/scripts/box.service {start|stop|restart|status|cron|kcron}
```

### `box.iptables`

专门用于管理透明代理所依赖的 `iptables` 防火墙规则。

```bash
# 用法: su -c /data/adb/box/scripts/box.iptables {enable|disable|renew}
```

### `box.tool`

一个多功能的工具箱，集成了多种实用功能，如更新订阅、检查配置、下载核心等。

```bash
# 用法: su -c /data/adb/box/scripts/box.tool {check|memcg|cpuset|blkio|geosub|geox|subs|upkernel [name]|upkernels [name...]|upgeox_all|upxui|upyq|upcurl|reload|webroot|bond0|bond1|all}
```

---

## 📱 配套管理APP

可通过图形化界面轻松完成切换代理、查看日志、修改配置等操作。

**获取方式**:
请访问以下 Telegram 频道获取最新版本的APP：
➡️ **[RE](https://t.me/zero_o0)**

---

## 🌐 网络模式详解 (network_mode)

本模块支持五种网络模式，可在 `settings.ini` 中通过 `network_mode` 参数配置。以下是各模式的详细说明：

### 1. TUN 模式 (`network_mode="tun"`)

- **工作原理**：创建虚拟 TUN 网卡设备（如 `meta` 或 `tun0`），将所有流量通过该虚拟网卡转发到代理内核
- **协议支持**：TCP + UDP 全代理
- **实现方式**：由代理内核自身通过 `auto-route`、`auto-redirect` 等参数在用户态处理路由，几乎不创建 iptables 规则
- **优点**：配置简单、性能好、兼容性强
- **缺点**：需要内核支持 TUN 设备，无法进行精细的 UID/GID 分流（依赖代理内核自身规则）
- **适用场景**：🌟 **默认推荐**，适合大多数用户

### 2. TProxy 模式 (`network_mode="tproxy"`)

- **工作原理**：使用 Linux 内核的 TPROXY（透明代理）功能，通过 iptables mangle 表配合策略路由实现
- **协议支持**：TCP + UDP 全代理
- **实现方式**：
  ```bash
  ip rule add fwmark "16777216/16777216" table "2024"
  iptables -t mangle -A BOX_EXTERNAL -p tcp/udp -j TPROXY --on-port ${tproxy_port}
  ```
- **优点**：支持精细的 UID/GID/包名分流控制，完整支持 TCP 和 UDP
- **缺点**：需要内核支持 TPROXY 模块，配置较复杂
- **适用场景**：需要精细分流控制的用户

### 3. Redirect 模式 (`network_mode="redirect"`)

- **工作原理**：使用 iptables NAT 表 REDIRECT 目标，将 TCP 流量重定向到代理端口
- **协议支持**：**仅 TCP**（UDP 直连不代理）
- **实现方式**：
  ```bash
  iptables -t nat -A BOX_EXTERNAL -p tcp -j REDIRECT --to-ports ${redir_port}
  ```
- **优点**：兼容性最好，配置简单，支持精细分流
- **缺点**：❌ **不支持 UDP**，UDP 流量直连
- **适用场景**：仅需代理 TCP 流量的场景

### 4. Mixed 模式 (`network_mode="mixed"`)

- **工作原理**：混合使用 Redirect 和 TUN 两种模式
  - **TCP**: Redirect 方式（NAT 表）
  - **UDP**: TUN 设备处理
- **协议支持**：TCP (redirect) + UDP (tun)
- **优点**：结合两种模式优点，TCP 可精细分流，UDP 走 TUN 保证兼容性
- **缺点**：需要同时支持 NAT 和 TUN
- **适用场景**：需要 TCP 精细分流 + UDP 完整代理的用户

### 5. Enhance 模式 (`network_mode="enhance"`) ⭐

- **工作原理**：增强模式，混合使用 Redirect 和 TProxy 两种模式
  - **TCP**: Redirect 方式（NAT 表）
  - **UDP**: TProxy 方式（mangle 表）
- **协议支持**：TCP (redirect) + UDP (tproxy)
- **实现方式**：
  ```bash
  # TCP 走 redirect
  start_redirect  # NAT 规则处理 TCP
  # UDP 走 tproxy（脚本中 TCP 规则会被跳过）
  start_tproxy    # mangle 规则仅处理 UDP
  ```
- **核心特点**：
  1. 在 tproxy 规则创建时，TCP 相关规则会被跳过（通过 `[ ${network_mode} = "enhance" ] ||` 条件判断）
  2. TCP 流量完全由 redirect 规则处理
  3. UDP 流量完全由 tproxy 规则处理
  4. **不需要 TUN 设备**，纯 iptables 实现
- **优点**：
  - ✅ 不需要 TUN 设备支持
  - ✅ 完整支持 TCP + UDP 代理
  - ✅ 支持精细的 UID/GID/包名分流控制
  - ✅ 兼容性好，适合不支持 TUN 的设备
- **缺点**：需要内核同时支持 NAT 和 TPROXY 模块，规则较多
- **适用场景**：🌟 **推荐给不支持 TUN 设备但需要完整代理的用户**

### 📊 模式对比表

| 模式 | TCP 处理 | UDP 处理 | 需要 TUN | 需要 TPROXY | 精细分流 | 推荐场景 |
|------|---------|---------|----------|------------|---------|---------|
| **tun** | TUN | TUN | ✅ | ❌ | ⚠️¹ | 默认推荐 |
| **tproxy** | TPROXY | TPROXY | ❌ | ✅ | ✅ | 精细控制 |
| **redirect** | Redirect | 直连❌ | ❌ | ❌ | ✅ | 仅TCP代理 |
| **mixed** | Redirect | TUN | ✅ | ❌ | ⚠️² | TCP分流+UDP兼容 |
| **enhance** | Redirect | TPROXY | ❌ | ✅ | ✅ | 无TUN支持时 |

> ¹ TUN 模式的分流控制依赖代理内核自身的规则配置，而非 iptables 的 UID/GID 规则  
> ² Mixed 模式仅 TCP 流量支持 iptables 级别的精细分流

### 📋 各内核支持情况

| 内核 | tun | tproxy | redirect | mixed | enhance |
|------|:---:|:------:|:--------:|:-----:|:-------:|
| **mihomo** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **sing-box** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **hysteria** | ❌ | ✅ | ✅ | ❌ | ✅ |
| **xray** | ❌ | ✅ | ❌ | ❌ | ❌ |
| **v2fly** | ❌ | ✅ | ❌ | ❌ | ❌ |

> **提示**：如果使用不支持的模式，脚本会自动切换回 `tproxy` 模式并记录警告日志。

---

## 🙏 致谢

本项目的诞生离不开以下优秀项目的启发和参考，它们为 `Box for Android` 提供了坚实的基础和宝贵的灵感。

- **[CHIZI-0618/box4magisk](https://github.com/CHIZI-0618/box4magisk)**: 一个功能全面的 Magisk 代理模块，提供了诸多核心功能的实现思路。
- **[taamarin/box_for_magisk](https://github.com/taamarin/box_for_magisk)**: 同样是一个优秀的代理模块项目，为本项目提供了重要的参考。
