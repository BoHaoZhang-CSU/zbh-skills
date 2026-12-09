# A7Z 嵌入式服务器配置复现手册

面向负责配置新设备的 AI agent。参考环境为 Radxa Cubie A7Z、Debian 13 arm64、NetworkManager、systemd、KDE Plasma，以及使用 VS Code Remote‑SSH 和 Tailscale 的 Windows 客户端。

## 1. 目标与参数

下表与命令块中的网络标识均为示例。执行前替换成目标设备的实测值。

设备接电后自动联网并启动 SSH、系统代理、Tailscale 和 VNC。上述服务在无人登录或未接显示器时可用。接屏后可使用本机 KDE。VNC 提供独立的 KDE 虚拟桌面。

| 项目 | 示例值 | 新设备需重新确认 |
| --- | --- | --- |
| Linux SSH | radxa，TCP 22 | 登录用户、端口、主机公钥 |
| 家庭 Wi‑Fi | home-wifi，配置名 home-wifi-static | 已验证可自动连接的 Wi‑Fi |
| 静态 IPv4 | 192.168.50.20/24 | 未占用且已排除在 DHCP 分配范围外的地址 |
| 网关与 DNS | 192.168.50.1，DNS 搜索域 home.arpa | 目标网络的 DHCP 参数 |
| 手机热点 | phone-hotspot，DHCP，优先级 100 | SSID、加密方式与密码 |
| 无线网卡与家庭网段 | wlan0，192.168.50.0/24 | 网卡名和允许访问 VNC 的网段 |
| 系统代理 | http://127.0.0.1:7897 | 代理内核、有效上游配置与端口 |
| Clash Neo 桌面代理 | 127.0.0.1:17897 | 使用图形版时检查 |
| Tailscale | 节点 a7z-node，示例地址 100.64.0.10 | 新节点的独立身份和实际地址 |
| VNC | 回环 15901，LAN 与 Tailscale 入口均为 5901 | 端口占用、访问范围、桌面会话 |
| Windows SSH 别名 | a7z-lan、a7z-tailnet | 新别名及相应地址 |

密码、代理订阅、Tailscale 授权链接和私钥由用户单独提供。使用目标设备的实际参数，避免逐行盲跑。保留一条已验证的备用 SSH、串口或本机控制台。按阶段执行并核验，网络切换前安排自动回滚。

## 2. 开机与 SSH 基线

~~~bash
hostname
cat /etc/os-release
uname -m
ip -br address
ip -4 route show default
nmcli device status
systemctl get-default
systemctl --failed --no-pager
df -h /
timedatectl show -p NTPSynchronized
~~~

确认目标已经由 NetworkManager 管理，再启用 NetworkManager 和 SSH。若系统采用其他管理器，先确定迁移及恢复方案。保留 KDE 和显示管理器，默认启动目标使用 graphical.target。SSH 与代理等系统服务应能由 multi-user.target 拉起。

~~~bash
sudo apt install openssh-server
sudo systemctl enable --now NetworkManager.service ssh.service
systemctl list-dependencies --all --plain multi-user.target
~~~

从 Windows 验证公钥指纹和 SSH 登录。计划关闭密码登录时，先在独立连接中验证密钥可用，再执行 sshd -t 并重载服务。

如果家庭 Wi‑Fi 尚未配置，先在本机控制台使用 sudo nmcli --ask device wifi connect LAN_SSID ifname WIFI_DEVICE 交互接入。确认这是一份无人登录也能连接的系统级配置，然后再进行后续的远程切换。

## 3. 开机系统代理

复用可信来源提供的代理内核和用户已有的代理配置。原机的 Clash Neo 提供 /usr/bin/neo-proxy。其配置应在 127.0.0.1:7897 提供 HTTP 混合入口。原机桌面另有一个 17897 代理，由桌面应用启动。

将系统代理配置保存在 root 专用的 /etc/clash-neo-proxy/config.yaml。按实际路径创建 /etc/systemd/system/clash-neo-proxy.service。

~~~ini
[Unit]
Description=Local Clash Neo proxy for remote services
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
DynamicUser=yes
User=clash-neo-proxy
StateDirectory=clash-neo-proxy
LoadCredential=config.yaml:/etc/clash-neo-proxy/config.yaml
ExecStart=/usr/bin/neo-proxy -d /var/lib/clash-neo-proxy -f ${CREDENTIALS_DIRECTORY}/config.yaml
Restart=on-failure

[Install]
WantedBy=multi-user.target
~~~

~~~bash
sudo systemd-analyze verify /etc/systemd/system/clash-neo-proxy.service
sudo systemctl daemon-reload
sudo systemctl enable --now clash-neo-proxy.service
ss -ltn '( sport = :7897 )'
curl --noproxy '' --proxy http://127.0.0.1:7897 -fsS --max-time 10 \
  -o /dev/null -w 'CONNECT=%{http_connect} HTTPS=%{http_code}\n' \
  https://auth.openai.com/.well-known/openid-configuration
~~~

期望 CONNECT 和 HTTPS 均返回 200。无人值守期间使用系统代理入口 7897。

## 4. Tailscale 和 DERP

按官方说明添加对应 Linux 发行版的签名仓库并安装 Tailscale。先配置守护进程实际使用的代理，再重启 tailscaled。此阶段通过局域网 SSH 操作。

Debian 13（trixie）的安装示例。只有 Debian 版本匹配时才使用这些仓库地址。若拉取软件源需要代理，对 curl 使用 --proxy，对 APT 使用 Acquire::https::Proxy 设置。

~~~bash
(
    set -e
    tmpdir=$(mktemp -d)
    trap 'rm -f "$tmpdir/keyring.gpg" "$tmpdir/tailscale.list"; rmdir "$tmpdir"' EXIT
    curl -fsSL https://pkgs.tailscale.com/stable/debian/trixie.noarmor.gpg \
      -o "$tmpdir/keyring.gpg"
    curl -fsSL https://pkgs.tailscale.com/stable/debian/trixie.tailscale-keyring.list \
      -o "$tmpdir/tailscale.list"
    sudo install -m 0644 "$tmpdir/keyring.gpg" /usr/share/keyrings/tailscale-archive-keyring.gpg
    sudo install -m 0644 "$tmpdir/tailscale.list" /etc/apt/sources.list.d/tailscale.list
    sudo apt-get update
    sudo apt-get install tailscale
)
~~~

文件 /etc/systemd/system/tailscaled.service.d/90-clash-proxy.conf

~~~ini
[Unit]
Wants=clash-neo-proxy.service
After=clash-neo-proxy.service

[Service]
Environment="HTTP_PROXY=http://127.0.0.1:7897"
Environment="HTTPS_PROXY=http://127.0.0.1:7897"
Environment="NO_PROXY=localhost,127.0.0.1,::1"
~~~

~~~bash
sudo systemctl daemon-reload
sudo systemctl enable tailscaled.service
sudo systemctl restart tailscaled.service
sudo tailscale up --hostname NEW_HOSTNAME --accept-dns=false
tailscale ip -4
tailscale status
sudo ss -tnp '( dport = :7897 )'
~~~

由用户完成一次 Tailscale 设备授权。已有节点先检查当前偏好与 Serve 配置，再增量修改。每台设备独立注册，用 Tailscale IP 登录常规 SSH。验证两端守护进程的代理与中继能力，Windows 若已正常使用自己的代理，可沿用。

测试外网时，把 Windows 换到另一网络，运行 tailscale ping 并记录实际路径。如果显示 via DERP，再验证 SSH 登录和 VNC 画面。原机短时屏蔽 Tailscale 直连 UDP 后，经洛杉矶 DERP 实测通过 SSH 和 VNC，测试后恢复了自动选路并移除临时规则。

## 5. 切换家庭 IPv4

先确认候选地址没有被占用，也不会被 DHCP 租给其他设备。保存可用的原 Wi‑Fi 配置，通过克隆创建静态配置。为切换和恢复安排独立的 systemd 定时任务，使操作不依赖当前 SSH 是否断开。

~~~bash
old_uuid=$(nmcli -t -f UUID,DEVICE connection show --active |
  awk -F: '$2=="wlan0" {print $1}')
test -n "$old_uuid" || exit 1
sudo nmcli connection clone uuid "$old_uuid" home-wifi-static
new_uuid=$(nmcli -g connection.uuid connection show id home-wifi-static)
sudo nmcli connection modify uuid "$new_uuid" \
  connection.autoconnect no connection.autoconnect-priority 0 \
  ipv4.method manual ipv4.addresses 192.168.50.20/24 \
  ipv4.gateway 192.168.50.1 ipv4.dns 192.168.50.1 \
  ipv4.dns-search home.arpa ipv4.dad-timeout 3000 ipv4.may-fail no
sudo systemd-run --unit=a7z-ip-rollback --on-active=140s \
  --timer-property=AccuracySec=1s \
  /usr/bin/nmcli --wait 35 connection up uuid "$old_uuid" ifname wlan0
sudo systemd-run --unit=a7z-ip-switch --on-active=4s \
  --timer-property=AccuracySec=1s \
  /usr/bin/nmcli --wait 42 connection up uuid "$new_uuid" ifname wlan0
~~~

从 Windows 用新地址建立第二条 SSH 连接，核对主机公钥、地址、默认路由、DNS 和代理。成功后启用 home-wifi-static 的自动连接，关闭原 DHCP 配置的自动连接，并取消回滚定时器。若验证失败，等待定时器激活原 DHCP 配置。

~~~bash
nmcli -f GENERAL.CONNECTION,IP4.ADDRESS,IP4.GATEWAY,IP4.DNS device show wlan0
sudo nmcli connection modify id home-wifi-static connection.autoconnect yes
sudo nmcli connection modify uuid VERIFIED_OLD_UUID connection.autoconnect no
sudo systemctl stop a7z-ip-rollback.timer
~~~

保留旧 DHCP 配置供手动恢复。沿用原有 IPv6 设置。随后更新 Windows 的 LAN SSH 别名和 VNC 快捷方式。

## 6. 手机热点优先

为 phone-hotspot 单独创建 NetworkManager 系统连接，通过手机 DHCP 获取地址。通过可信输入将密钥保存到 NetworkManager，Wi‑Fi 密钥不出现在日志里。以下适用于 WPA2 或兼容的混合模式。

~~~bash
sudo nmcli connection add type wifi con-name phone-hotspot ifname wlan0 \
  ssid phone-hotspot connection.autoconnect no
sudo nmcli connection modify id phone-hotspot connection.autoconnect-priority 100 \
  connection.autoconnect-retries 1 ipv4.method auto ipv4.may-fail no \
  ipv6.method auto 802-11-wireless-security.key-mgmt wpa-psk
~~~

用 NetworkManager 编辑器保存 802-11-wireless-security.psk，或在热点出现时用 sudo nmcli --ask connection up id phone-hotspot 完成首次连接。密码已保存后，再启用该配置的自动连接。

NetworkManager 的优先级只在选择下一条自动连接时生效。要在已连接 home-wifi 时主动切换，在 /usr/local/sbin/a7z-prefer-phone-hotspot 安装下面的脚本，权限为 0755。

~~~sh
#!/bin/sh
set -eu
[ "$(nmcli -g GENERAL.CONNECTION device show wlan0)" = home-wifi-static ] || exit 0
retry_after=/run/a7z-phone-hotspot-retry-after
now=$(date +%s)
if [ -r "$retry_after" ] && [ "$now" -lt "$(cat "$retry_after")" ]; then
    exit 0
fi
networks=$(nmcli --wait 10 -t --escape no -f SSID device wifi list ifname wlan0 --rescan auto)
printf '%s\n' "$networks" | grep -Fxq phone-hotspot || exit 0
if nmcli --wait 22 connection up id phone-hotspot ifname wlan0; then
    exit 0
fi
printf '%s\n' "$(( $(date +%s) + 300 ))" > "$retry_after"
nmcli --wait 25 connection up id home-wifi-static ifname wlan0
~~~

创建 /etc/systemd/system/a7z-prefer-phone-hotspot.service。

~~~ini
[Unit]
Description=Prefer phone-hotspot when available
Requires=NetworkManager.service
After=NetworkManager.service

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/a7z-prefer-phone-hotspot
TimeoutStartSec=65
~~~

创建 /etc/systemd/system/a7z-prefer-phone-hotspot.timer。

~~~ini
[Unit]
Description=Check for the preferred phone hotspot

[Timer]
OnBootSec=45s
OnUnitInactiveSec=60s
AccuracySec=5s

[Install]
WantedBy=timers.target
~~~

~~~bash
sudo nmcli connection modify id phone-hotspot connection.autoconnect yes
sudo systemctl daemon-reload
sudo systemctl enable --now a7z-prefer-phone-hotspot.timer
systemctl list-timers a7z-prefer-phone-hotspot.timer
~~~

让用户开启热点，确认设备检测后切换且 Tailscale 可重连，再关闭热点验证自动回到 home-wifi 和静态地址。热点连接失败应回到 home-wifi，五分钟后才再尝试。原机验证了配置和模拟回退，真实热点切换待验收。

## 7. 无头 KDE 与 VNC

Debian 13 上安装 tigervnc-standalone-server 和 tigervnc-tools。确认 /usr/share/xsessions/plasmax11.desktop 和 startplasma-x11 存在。另建 a7z-vnc 普通账户用于独立桌面，保持本机 KDE 账户和会话分开。

~~~bash
sudo apt install tigervnc-standalone-server tigervnc-tools
if ! id a7z-vnc >/dev/null 2>&1; then
    sudo useradd --create-home --shell /bin/bash a7z-vnc
fi
sudo chmod 0700 /home/a7z-vnc
sudo install -d -m 0700 -o a7z-vnc -g a7z-vnc /home/a7z-vnc/.config/tigervnc
sudo -H -u a7z-vnc tigervncpasswd /home/a7z-vnc/.config/tigervnc/passwd
~~~

账户尚不存在时才执行 useradd。在 /etc/tigervnc/vncserver.users 加入 :1=a7z-vnc，先确认显示号无冲突。交互设置独立 VNC 密码。传统 VncAuth 只使用密码的前八位，LAN 上的画面传输应限定在可信网段，异地访问通过 Tailscale。

文件 /home/a7z-vnc/.config/tigervnc/config，归该账户所有

~~~text
session=plasmax11
geometry=1600x900
localhost
securitytypes=VncAuth
rfbport=15901
~~~

原机的虚拟 KDE 需要软件渲染。在该用户的 .config/environment.d/90-vnc-rendering.conf 设置 LIBGL_ALWAYS_SOFTWARE=1 和 QT_QUICK_BACKEND=software。如 Plasma 没继承，在 .config/plasma-workspace/env/90-vnc-rendering.sh export 相同变量。原机还在该用户的 kwinrc 中将 Compositing 组的 Enabled 设为 false，并为用户服务 plasma-kwin_x11.service 配置如下 drop-in。

~~~ini
[Service]
UnsetEnvironment=KWIN_COMPOSE
~~~

原机的虚拟账户在 kscreenlockerrc 中禁用了自动锁屏和恢复时锁屏。若遇到 KDE 自动请求控制 NetworkManager 的权限弹窗，可在 polkit 只对 a7z-vnc 的 org.freedesktop.NetworkManager.network-control 返回 NO。其余权限保持设备原有策略。

该弹窗对应的可选规则文件为 /etc/polkit-1/rules.d/40-a7z-vnc-network-control.rules。

~~~javascript
polkit.addRule(function(action, subject) {
    if (subject.user === "a7z-vnc" &&
        action.id === "org.freedesktop.NetworkManager.network-control") {
        return polkit.Result.NO;
    }
});
~~~

~~~bash
sudo systemctl enable --now tigervncserver@:1.service
ss -ltn '( sport = :15901 )'
~~~

需要自动恢复时为该实例加 Restart=on-failure 和 RestartSec=5s。若重启误报显示号被占用，先看日志和监听端口。原机曾因 VNC 后端和 Tailscale 前端均选用 5901 而触发，分开后端 15901 与前端 5901 即可。

### Tailscale 入口

~~~bash
sudo tailscale serve --bg --tcp=5901 tcp://127.0.0.1:15901
tailscale serve status
~~~

Windows Viewer 使用新设备的 TAILSCALE_IP::5901。Serve 状态应显示 tailnet only。

### 家庭局域网入口

文件 /etc/systemd/system/a7z-vnc-lan.socket

~~~ini
[Unit]
Description=VNC listener for the home LAN

[Socket]
ListenStream=0.0.0.0:5901
BindToDevice=wlan0
IPAddressAllow=192.168.50.0/24
IPAddressDeny=any

[Install]
WantedBy=multi-user.target
~~~

文件 /etc/systemd/system/a7z-vnc-lan.service

~~~ini
[Unit]
Description=Forward home LAN connections to TigerVNC
Requires=tigervncserver@:1.service
After=tigervncserver@:1.service

[Service]
ExecStart=/usr/lib/systemd/systemd-socket-proxyd 127.0.0.1:15901
DynamicUser=yes
~~~

~~~bash
sudo systemd-analyze verify /etc/systemd/system/a7z-vnc-lan.socket /etc/systemd/system/a7z-vnc-lan.service
sudo systemctl daemon-reload
sudo systemctl enable --now a7z-vnc-lan.socket
ss -ltn '( sport = :5901 or sport = :15901 )'
~~~

核对 systemd 的网段过滤在目标内核上生效。分别从 Windows 用 192.168.50.20::5901 和 Tailscale 地址验证口令和真实画面。停用 LAN 入口时禁用 a7z-vnc-lan.socket，停用 Tailscale 入口时运行 tailscale serve --tcp=5901 off。

## 8. Windows、VS Code 和 Codex

Windows 的 ~/.ssh/config 示例。新设备使用其真实地址和已验证的主机公钥，迁移地址时确认新旧地址确属同一主机。

~~~sshconfig
Host a7z-lan
    HostName 192.168.50.20
    User radxa

Host a7z-tailnet
    HostName 100.64.0.10
    User radxa
    HostKeyAlias 192.168.50.20
~~~

从 Windows 先验证两个 SSH 别名，再用 VS Code Remote‑SSH。换地址时同步更新 LAN VNC Viewer 快捷方式，格式为 LAN_IP::5901。设备连接手机热点时，优先用 Tailscale 别名和 Tailscale VNC 地址。

远端登录环境可设置 HTTP_PROXY 和 HTTPS_PROXY 为 http://127.0.0.1:7897，NO_PROXY 包含 localhost、127.0.0.1 和 ::1。VS Code 中也可在 Remote 设置页明确设置 http.proxy，按需关闭 http.useLocalProxyConfiguration。核对远端 Codex app-server 的实际代理变量及外网连接。检查时只输出相关代理变量，避免打印完整进程环境。

对于 Bash，下面这段可放入远端账户实际读取的登录配置，或在需要对所有登录用户生效时放到 /etc/profile.d/a7z-proxy.sh。遇到早退的 .bashrc 时，检查变量是否确实被新 SSH 登录环境读取。

~~~sh
export HTTP_PROXY=http://127.0.0.1:7897
export HTTPS_PROXY=http://127.0.0.1:7897
export NO_PROXY=localhost,127.0.0.1,::1
export http_proxy="$HTTP_PROXY" https_proxy="$HTTPS_PROXY" no_proxy="$NO_PROXY"
~~~

### 本机遇到过的故障

- **卡在初始化 VS Code Server。** 先看 Windows 的 Remote - SSH 输出。原机换 IP 时旧窗口仍连旧地址，新窗口改用新地址后正常初始化。只清理明确属于失败尝试的临时脚本。
- **Codex 显示已在另一个应用中打开。** 在新扩展日志中定位 thread/resume 的 active writer 错误和对话 ID，然后用 ~/.codex/thread-writer-locks、/proc/locks 和 /proc/PID/fd 核对锁的持有者。若确为断开的旧 app-server 且当前任务已经结束，只向该 PID 发 TERM。保留对话文件，在新窗口点「重试」，再检查写入锁归属。
- **看到 1455。** 分别看 A7Z 和 Windows 的实际监听。Codex 浏览器登录可能临时用 1455 接收回调。原机巡检时 A7Z 的 1455 无监听。

## 9. 温度命令

先检查 sensors -u、/sys/class/hwmon 和 /sys/class/thermal。原机的 sunxi-thermal 将 8 个温区发布到 thermal_zone*/temp，数值单位为毫摄氏度。

目标设备缺少 sensors 时，Debian 可安装 lm-sensors 软件包。

文件 /usr/local/bin/temps，权限 0755

~~~sh
#!/bin/sh
found=0
for zone in /sys/class/thermal/thermal_zone*; do
    [ -r "$zone/type" ] && [ -r "$zone/temp" ] || continue
    IFS= read -r name < "$zone/type" || continue
    if LC_ALL=C awk -v name="$name" '
      $1 ~ /^-?[0-9]+$/ {printf "%-22s %6.1f °C\n", name, $1/1000; found=1}
      END {if (!found) exit 1}
    ' "$zone/temp"; then
        found=1
    fi
done
if [ "$found" -eq 0 ]; then
    printf 'No readable thermal zones found.\n' >&2
    exit 1
fi
~~~

如需保留直接输入 sensors 的习惯，在确认无路径冲突且原程序位于 /usr/bin/sensors 后，安装 /usr/local/bin/sensors，权限 0755。只有带终端且无参数时追加温区。

~~~sh
#!/bin/sh
if [ "$#" -ne 0 ] || [ ! -t 1 ]; then
    exec /usr/bin/sensors "$@"
fi
/usr/bin/sensors
status=$?
printf '\nA7Z thermal zones\n'
/usr/local/bin/temps
exit "$status"
~~~

用普通用户验证 temps、交互式 sensors、sensors -u 和 sensors -j。已打开的 Bash 如果仍调用旧路径，运行一次 hash -r。

## 10. 验收清单

- [ ] 核对设备身份、静态 IP、网关、DNS 与 Windows 主机公钥。
- [ ] 验证无显示器冷启动后，未在本机登录也能访问。接屏后 KDE 可用。
- [ ] Windows 从 LAN 和 Tailscale 均可登录 SSH、打开 VNC 画面。
- [ ] 在不同网络或受控的无直连环境测试 DERP，记录中继路径及真实 SSH/VNC 结果。
- [ ] 打开手机热点后设备会优先连接，关闭后能回到家庭静态地址。
- [ ] VS Code 正常初始化，Codex 走远端系统代理，能恢复原对话。
- [ ] 普通用户能读取温度，原始 sensors 参数格式仍可用。
- [ ] 记录 Tailscale 授权到期日、安全更新策略及加密的设备外备份位置。

原机已验证静态地址、LAN 和 Tailscale 的 SSH/VNC、实际 DERP 中继、系统代理、VS Code 与温度读取。完全拔屏冷启动与真实手机热点切换待验收。原机巡检时仍接受 SSH 密码、有待安装的安全更新，也未发现定期设备外备份。备份 Wi‑Fi、VNC 和代理凭据时使用加密存储。新设备单独生成 SSH 主机密钥、Tailscale 身份及 VNC 密码。

## 参考资料

- [Radxa Cubie A7Z 快速入门](https://docs.radxa.com/en/cubie/a7z/getting-started/quickly-start)
- [NetworkManager nmcli](https://networkmanager.dev/docs/api/latest/nmcli.html)
- [Tailscale Linux 安装](https://tailscale.com/docs/install/linux)
- [Tailscale Serve](https://tailscale.com/docs/reference/tailscale-cli/serve)
- [Tailscale DERP 排障](https://tailscale.com/docs/reference/troubleshooting/network-configuration/derp-routing)
- [Debian 13 TigerVNC 会话说明](https://manpages.debian.org/trixie/tigervnc-standalone-server/tigervncsession.8.en.html)
- [systemd socket 激活代理](https://www.freedesktop.org/software/systemd/man/latest/systemd-socket-proxyd.html)
- [VS Code Remote Development 排障](https://code.visualstudio.com/docs/remote/troubleshooting)
- [Codex Remote‑SSH 旧会话写入锁](https://github.com/openai/codex/issues/41849)
- [Linux thermal sysfs 接口](https://www.kernel.org/doc/html/latest/driver-api/thermal/sysfs-api.html)
