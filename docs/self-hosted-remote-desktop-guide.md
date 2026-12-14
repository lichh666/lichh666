# 基于低配 VPS 自建零月费、超低延迟平板远程控制方案

> **目标**：替代按月收费的商业远程控制软件（如 UU 远程），利用已有的 **800 MB 内存 Debian 12 VPS**、**Windows 11（NVIDIA RTX 4050）主机**与**安卓高刷平板（7:5 / 2800×1968 + 磁吸键盘）**，搭建一套**完全免费、私有加密、P2P 优先直连（实测 28 ms）、点对点无黑边高刷、断开自动恢复物理显示器**的远程控制体系。

---

## 1. 架构选型与双通道对比

实测中对比了两条主流开源路线，最终采用 **主力高刷串流 + 备用运维兜底** 的双修方案（两者同时部署在 800 MB 内存 VPS 上，无需 Docker，总内存占用不到 60 MB）：

| 维度 | 主力方案：`Apollo + Artemis + EasyTier` | 备用方案：`RustDesk` 自建服务器 |
| :--- | :--- | :--- |
| **定位** | 极致丝滑控屏、办公写代码、高帧率串流 | 应急运维、文件直传、锁屏解锁兜底 |
| **底层技术** | 游戏级低延迟串流（NVENC 10-bit HEVC）+ 私有虚拟局域网 | 传统远程桌面协议 + 自建 ID/中继服务器 |
| **屏幕适配** | 内置 `SudoVDA` 虚拟显示器，**自动匹配平板 7:5 原生比例无黑边** | 沿用主机物理分辨率（16:9 易留黑边） |
| **网络路径** | **P2P 优先国内直连**（实测 28 ms / 0% 丢包）+ VPS 私有中继兜底 | P2P 优先 + VPS 私有中继兜底 |
| **VPS 内存占用** | `easytier-core`（`--no-tun`）约 **~44 MB** | `hbbs` + `hbbr` 共约 **~14 MB** |
| **安全性** | 私有网络名/密钥 + `--relay-network-whitelist` 白名单防蹭网 | Ed25519 密钥强制鉴权（`-k _`）防蹭网 |

### 网络拓扑示意

```text
                ┌──────────────────────────────────────┐
                │   新加坡低配 VPS (Debian 12 / 800MB)  │
                │  • EasyTier (TCP/UDP 11010, --no-tun) │
                │  • RustDesk (TCP 21115-17, UDP 21116) │
                │  • 负责发现、打洞牵线与极端网络中继兜底  │
                └────────────▲────────────▲────────────┘
                             │ 信令 / 兜底 │
          ┌──────────────────┘            └──────────────────┐
          │                                                  │
┌─────────▼───────────────────┐   P2P 直连（28 ms, 0% 丢包）   ┌▼──────────────────────────┐
│ Windows 11 主机 (RTX 4050)   │◄═══════════════════════════►│ 安卓平板 (2800×1968 7:5)   │
│ • Apollo (NVENC + SudoVDA)  │   虚拟内网 10.126.126.0/24   │ • Artemis (Moonlight 分支) │
│ • EasyTier (10.126.126.1)   │                              │ • EasyTier (DHCP)          │
│ • RustDesk 系统服务 (备用)   │                              │ • RustDesk (备用)          │
└─────────────────────────────┘                              └───────────────────────────┘
```

---

## 2. 服务端部署（低配 Linux VPS，免 Docker / 免 root）

800 MB 内存的 VPS 不建议运行 Docker，直接采用官方原生静态二进制文件 + `crontab` 自动守护是最稳妥轻量的做法。

### 2.1 云服务器安全组入方向放行端口

| 用途 | 协议 | 端口范围 | 源地址 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| EasyTier | TCP | `11010` | `0.0.0.0/0` | 节点连接与 TCP 中继 |
| EasyTier | UDP | `11010` | `0.0.0.0/0` | P2P 打洞与 UDP/KCP 传输 |
| RustDesk（备用） | TCP | `21115-21117` | `0.0.0.0/0` | NAT 测试、ID 注册与中继 |
| RustDesk（备用） | UDP | `21116` | `0.0.0.0/0` | 心跳与打洞服务 |

### 2.2 部署私有 EasyTier 打洞/中继节点

使用 `--no-tun` 纯用户态模式启动（无需 `sudo` 权限、不创建 VPS 虚拟网卡），并加上 `--relay-network-whitelist` 确保仅服务于自己的私有网络：

```bash
# 目录结构：~/easytier/{bin,logs}，凭证保存在 ~/easytier/credentials.env (chmod 600)
# 守护启动脚本 ~/easytier/ensure_running.sh 核心命令：
nohup "$HOME/easytier/bin/easytier-core" \
  --no-tun \
  --hostname sg-vps-relay \
  --network-name "<YOUR_NETWORK_NAME>" \
  --network-secret "<YOUR_NETWORK_SECRET>" \
  --listeners tcp://0.0.0.0:11010 udp://0.0.0.0:11010 \
  --relay-network-whitelist "<YOUR_NETWORK_NAME>" \
  </dev/null >>"$HOME/easytier/logs/easytier.log" 2>&1 &
```

### 2.3 部署私有 RustDesk 服务端（备用通道）

```bash
# 首次运行自动生成 id_ed25519 与 id_ed25519.pub，-k _ 开启强制密钥验证
nohup "$HOME/rustdesk-server/bin/hbbs" -r "<YOUR_VPS_IP>:21117" -k _ </dev/null >>"$HOME/rustdesk-server/logs/hbbs.log" 2>&1 &
nohup "$HOME/rustdesk-server/bin/hbbr" -k _ </dev/null >>"$HOME/rustdesk-server/logs/hbbr.log" 2>&1 &
```

### 2.4 开机自启与定时守护（`crontab -e`）

```cron
@reboot /home/<USER>/rustdesk-server/ensure_running.sh
*/5 * * * * /home/<USER>/rustdesk-server/ensure_running.sh
@reboot /home/<USER>/easytier/ensure_running.sh
*/5 * * * * /home/<USER>/easytier/ensure_running.sh
```

---

## 3. 客户端配置要点

### 3.1 Windows 主机端
1. **Apollo（Sunshine 增强版）**：
   - 安装后自动注册开机自启服务 `ApolloService` 并安装 `SudoMaker Virtual Display Adapter` 虚拟显卡驱动。
   - 打开本地后台 `https://localhost:47990` 设置管理员账号，在 **Applications → Desktop** 与 **PIN → 已配对设备** 中勾选 **Always use Virtual Display**。
   - 在 `Apollo/config/apps.json` 中为 `Desktop` 开启 `"terminate-on-pause": true`，保证平板断开后自动销毁虚拟屏并点亮物理显示器。
2. **EasyTier GUI**：
   - 填写与 VPS 一致的网络名称与密钥；虚拟 IPv4 关闭 DHCP 并固定为 `10.126.126.1/24`。
   - 初始节点改为私有 VPS：`tcp://<YOUR_VPS_IP>:11010` 与 `udp://<YOUR_VPS_IP>:11010`。
   - 高级设置保持勾选 **仅使用物理网卡**，并勾选 **开启延迟优先模式** 与 **启用 KCP 代理**。
   - 点击左下角 **「切换模式：普通模式」→ 服务模式**，实现开机无窗口后台自启。
3. **电源防休眠**：在 Windows 电源选项中将「接通电源时睡眠」设为 **从不**。

### 3.2 安卓平板端
1. **EasyTier Android**：
   - 填入相同的私有网络名称、密钥与 VPS 节点地址，虚拟 IPv4 保持 **DHCP** 自动分配，点击启动并授予 VPN 权限（同局域网 Wi-Fi 下甚至可不开启 EasyTier 直接连主机内网 IP）。
2. **Artemis（Moonlight 安卓增强版）**：
   - 手动添加主机 IP `10.126.126.1`，输入 4 位 PIN 码在电脑后台完成配对。
   - **推荐画质参数**：分辨率选 **Native（原生分辨率）**，编码器选 **HEVC (H.265)**，码率在 P2P Wi-Fi 下设 **30~50 Mbps**（外出用 4G/5G 流量可调至 **8~15 Mbps**），帧率 **60 fps+**，勾选 **使用虚拟显示器**。
   - **平板独立 DPI 缩放**：首次进入 `2800×1968` 虚拟屏后，在 Windows 显示设置中将虚拟屏缩放调至 **175%~200%**（Windows 会独立记忆虚拟屏缩放，不影响主机外接显示器原有的 125%）。

---

## 4. 实战踩坑与排查实录

本次搭建过程中实际遇到并逐一通过日志与底层探测解决的 6 个典型问题：

1. **代理 TUN 三重绕路导致 RustDesk 卡顿**
   - **现象**：早期使用 RustDesk 画面卡顿掉帧。查看 VPS `hbbr.log` 发现电脑端走了本机代理 TUN 出口（海外节点），而平板走国内直连，导致双方无法 P2P 打洞，画面走了 `电脑 → 海外代理 → 新加坡 VPS 中继 → 国内平板` 的三重绕路。
   - **解决**：主力改用 `EasyTier` 并保持勾选 **「仅使用物理网卡」**，自动绕开代理虚拟网卡走国内宽带直连；实测电脑到平板 `ping 10.126.126.2` 延迟降至 **28 ms、0% 丢包**，彻底跳过新加坡中继走国内 P2P 直连。

2. **首次串流报错 `RTSP handshake (error 104)`**
   - **现象**：配对成功但第一次点击 `Desktop` 弹出错误 `104`。
   - **排查与解决**：查阅 `Apollo/config/sunshine.log` 发现并非防火墙拦截，而是首次启动串流时 Apollo 在后台自动安装 `Steam Streaming Speakers` 虚拟声卡驱动耗时 19 秒，触发客户端握手超时。驱动安装完毕后再次点击即 2 秒秒连。

3. **开启虚拟显示器后仍有上下黑边，日志报 `Virtual Display creation failed, or cannot get created display name in time!`**
   - **排查过程**：
     - 首先在设备管理器发现旧版商业远程软件遗留的虚拟显卡驱动（`GameViewer Virtual Display Adapter`）与 `SudoMaker Virtual Display Adapter` 共存，先禁用冲突驱动并重启系统。
     - 通过 Windows API `EnumDisplayDevices` 探测底层拓扑后定位到根本原因：虚拟显示器（`SMKD1CE`）其实已经成功创建，但被 Windows 与外接物理显示器合并进了同一个 `\\.\DISPLAY1` 的 **「复制屏幕（Duplicate）」** 模式，导致虚拟屏分辨率被强行锁死在物理屏的 16:9（`2560×1440`）。
   - **解决**：在 Windows「显示设置」中先对虚拟屏方块选择 **「将桌面扩展到此显示器」** 分离双屏并设为主显示器，再对外接物理显示器选择 **「断开此显示器的连接」**。Windows 永久记住拓扑后，立刻切为无黑边 **`2800×1968`** 原生全屏且所有应用窗口自动聚拢至平板。

4. **平板退出画面后，主机外接显示器没有自动恢复亮起**
   - **现象**：平板返回退出 Artemis 画面后，外接物理显示器仍保持黑屏。
   - **排查与解决**：日志显示会话仅进入 `Session pausing` 而未结束。将 `Apollo/config/apps.json` 中 `Desktop` 的 `"terminate-on-pause"` 由 `false` 改为 **`true`** 并重启 Apollo，此后平板退出画面或划掉后台 1~2 秒内即自动注销虚拟屏，外接显示器自动恢复亮起与全部窗口。

5. **高分辨率平板文字过小**
   - **解决**：`2800×1968` 虚拟屏默认 DPI 为 100%，在连入虚拟屏状态下将其 Windows 缩放单独调整为 **175% / 200%**，实现矢量高清锐利显示，同时保留物理外接显示器原有的 125% 缩放互不干扰。

6. **安卓平板外接磁吸键盘（Pogo-Pin）打字正常但触控板失灵**
   - **原因**：安卓系统对厂商磁吸键盘触控板走私有指针通道，串流软件默认开启游戏视角「指针捕获（Pointer Capture）」时会被系统拦截滑动事件。
   - **解决**：在 Artemis「输入设置」中开启 **「针对远程桌面优化鼠标 / 本地鼠标光标」**，必要时按 `Ctrl + Alt + Shift + N` 切换指针捕获或下拉一次通知栏重新触发焦点。

---

## 5. 日常使用 5 秒速查

- **电脑端**：保持开机不睡眠（`ApolloService` 与 `EasyTier` 服务模式均开机自动后台待机，空闲时几乎 0 GPU / 0 CPU / 0 流量）。
- **连接电脑**：
  1. 外出时在平板打开 **EasyTier** 点启动（同 Wi-Fi 下可省略）；
  2. 打开 **Artemis** → 点主机 `10.126.126.1` → 点 **`Desktop`** 秒进无黑边高刷全屏。
- **断开恢复**：在平板退出 Artemis 画面，1~2 秒后主机外接显示器自动亮起并恢复全部窗口。
- **应急兜底**：若需文件直传或后台维护，随时可通过备用 **RustDesk** 私有节点直连。
