---

title: "Termux之mihomo"

author: "xxsky"

type: "posts"

date: 2026-09-04T17:59:22+08:00

subtitle: ""

image: ""

tags:
  - 技术
  - 学习

---

mihomo内核安装、配置、使用

<!--more-->

### 一、在 Termux 中原生部署内核，我们将直接获取官方的 ARM64 架构文件，并将其接入你现有的 PM2 守护体系中。

1.下载与解压内核

环境准备
```
# 呼出你之前写好的快捷指令，接通代理网络
proxy

mkdir -p ~/.config/mihomo && cd ~/.config/mihomo

# 自动抓取官方最新版本号 (例如 v1.18.9)
VERSION=$(curl -s https://api.github.com/repos/MetaCubeX/mihomo/releases/latest | grep '"tag_name":' | head -n 1 | awk -F '"' '{print $4}')
echo "获取到最新内核版本: $VERSION"

# 下载最新版内核包
curl -L -o mihomo.gz "https://github.com/MetaCubeX/mihomo/releases/download/${VERSION}/mihomo-linux-arm64-${VERSION}.gz"

# 解压、赋予权限并验证
gunzip -c mihomo.gz > mihomo
chmod +x mihomo
rm mihomo.gz
./mihomo -v
```
如果最后一步正确输出了包含 Mihomo 和版本号的信息，说明核心准备完毕。

2.拉取并修改配置文件

准备鉴权参数

2.1由于你目前终端依然挂着代理，直接通过命令将云端的订阅配置拉取下来：
```
# 将引号内的链接替换为你的真实订阅链接
curl -A "Clash/1.0" -o config.yaml "https://sub.hxjx.hidns.co/xu"

# 进入编辑器修改配置
nano config.yaml
```
在文件的最顶端（如果已有同名参数则覆盖），强行写入这两行网络安全控制端点：
```
# 面板控制与鉴权
external-controller: '0.0.0.0:9090'
secret: '你的复杂密码'

# 开启物理隔离多端口
listeners:
  - name: bt-port
    type: mixed
    port: 7892
```
按 Ctrl + O 保存，回车确认，按 Ctrl + X 退出。

2.2可以直接脚本自动拉取与更新订阅并配置好

每次覆盖更新都会导致本地安全配置丢失。在完全脱离了图形客户端的 Linux 环境中，解决这个问题的标准做法是编写一个自动化拼接脚本，让机器代替你完成“下载 -> 注入 -> 重启”的全套流程。

请按照以下步骤，在内核目录创建一个智能更新脚本：
第一步：一键生成更新脚本
在终端直接复制并运行以下整段代码（必须先把 你的复杂密码 换成你真实设置的密码）。这会在内核目录下生成一个名为 upsub.sh 的脚本文件。
```
cat << 'EOF' > ~/.config/mihomo/upsub.sh
#!/bin/bash
cd ~/.config/mihomo || exit 1

# 定时任务自动错峰 0~60 秒，避免 4 台同时拉取；手动运行不等待
[ ! -t 1 ] && sleep $((RANDOM % 60))

rm -f temp_sub.yaml config.yaml.new pt_rules.txt

echo "1. 正在拉取订阅..."
curl --connect-timeout 5 --max-time 20 --retry 3 --retry-delay 3 -s -A "clash.meta" -o temp_sub.yaml "https://sub.hxjx.hidns.co/xu"

# 关键拦截：必须包含你 mini.ini 里的专属组，防止回退成 📲 电报信息 默认模板
if [ ! -s temp_sub.yaml ] || ! grep -q "proxies:" temp_sub.yaml || ! grep -q "🔮 专用选择" temp_sub.yaml || ! grep -q "🔯 电报选择" temp_sub.yaml; then
    echo "❌ 订阅异常或已回退为默认模板，已拦截！保留原配置继续运行。"
    rm -f temp_sub.yaml
    exit 1
fi

sed -i '/^external-controller:/d' temp_sub.yaml
sed -i '/^secret:/d' temp_sub.yaml

cat << 'INJECT' > config.yaml.new
external-controller: '0.0.0.0:9090'
secret: 'xxsky1127'
sniffer:
  enable: true
  override-destination: true
  sniff:
    HTTP:
      ports: [80, 8080-8880]
      override-destination: true
    TLS:
      ports: [443, 8443]
listeners:
  - name: bt-port
    type: mixed
    port: 7892
INJECT

# 如第 1 步有你新加的其他 PT 站，补在下面即可
cat << 'PTRULES' > pt_rules.txt
  - DOMAIN-KEYWORD,tracker,DIRECT
  - DOMAIN-KEYWORD,m-team,DIRECT
  - DOMAIN-KEYWORD,longpt,DIRECT
  - DOMAIN-KEYWORD,baozi,DIRECT
  - DOMAIN-KEYWORD,btschool,DIRECT
  - DOMAIN-KEYWORD,zmpt,DIRECT
  - DOMAIN-KEYWORD,cspt,DIRECT
  - DOMAIN-KEYWORD,tangpt,DIRECT
  - DOMAIN-KEYWORD,carpt,DIRECT
  - DOMAIN-KEYWORD,colapt,DIRECT
  - DOMAIN-KEYWORD,audiences,DIRECT
  - DOMAIN-KEYWORD,cinefiles,DIRECT
  - AND,((IN-NAME,bt-port),(DST-PORT,80)),DIRECT
  - AND,((IN-NAME,bt-port),(DST-PORT,443)),DIRECT
  - AND,((IN-NAME,bt-port),(DST-PORT,2710)),DIRECT
  - IN-NAME,bt-port,🔮 专用选择
PTRULES

sed -i '/^rules:/r pt_rules.txt' temp_sub.yaml
rm -f pt_rules.txt

cat temp_sub.yaml >> config.yaml.new
rm -f temp_sub.yaml

MIHOMO_BIN=$(command -v mihomo || echo "$HOME/.config/mihomo/mihomo")
if [ -x "$MIHOMO_BIN" ]; then
    if ! "$MIHOMO_BIN" -t -d ~/.config/mihomo -f config.yaml.new > /dev/null 2>&1; then
        echo "❌ Mihomo 预检失败，已拦截！保留原配置继续运行。"
        rm -f config.yaml.new
        exit 1
    fi
fi

mv -f config.yaml.new config.yaml
pm2 restart mihomo-core
echo "🎉 预检通过，更新成功！"
EOF
bash ~/.config/mihomo/upsub.sh
```
第二步：赋予脚本执行权限
刚才只是把剧本写好了，现在需要给它运行的权利。执行一次这行命令：
```
chmod +x ~/.config/mihomo/upsub.sh
```
第三步：以后如何更新？
从现在开始，无论你以后在云端的 mini.ini 怎么折腾节点、怎么改规则，只要你想让挂机手机同步最新配置，你只需要在终端敲这一行命令：
```
~/.config/mihomo/upsub.sh
```
脚本会在一秒钟内，自动去云端把最新的节点拉下来，把原配置里可能会冲突的参数删掉，强制把你专属的 7892 端口和控制面板密码“钉”在文件最顶端，最后自动让 PM2 重启内核。你再也不需要手动去 nano 任何东西了。

2.3 tg_switch.py，支持纯英文参数 day / night 与带时间戳的日志记录
```
cat << 'EOF' > ~/.config/mihomo/tg_switch.py
#!/usr/bin/env python3
import datetime
import json
import sys
import urllib.parse
import urllib.request

API = "http://127.0.0.1:9090"
SECRET = "xxsky1127"
TOP_GROUP = "🔯 电报选择"
CHILD_SCHEDULE_GROUP = "⏰ 定时切换池"
DAY_POOL = "白天电报池"
NIGHT_POOL = "晚间电报池"
PRESETS = {
    "day": DAY_POOL,
    "night": NIGHT_POOL,
}

opener = urllib.request.build_opener(urllib.request.ProxyHandler({}))
HEADERS = {
    "Authorization": f"Bearer {SECRET}",
    "Content-Type": "application/json",
}

def ts():
    return datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")

def expected_pool():
    hour = datetime.datetime.now().hour
    return DAY_POOL if 6 <= hour < 20 else NIGHT_POOL

def req(method, path, data=None):
    body = json.dumps(data).encode("utf-8") if data is not None else None
    r = urllib.request.Request(f"{API}{path}", data=body, headers=HEADERS, method=method)
    with opener.open(r, timeout=5) as resp:
        raw = resp.read().decode("utf-8")
        return json.loads(raw) if raw else {}

def resolve_leaf_node(proxies, group_name):
    cur = group_name
    visited = set()
    while cur in proxies and "now" in proxies[cur] and cur not in visited:
        visited.add(cur)
        nxt = proxies[cur]["now"]
        if not nxt:
            break
        cur = nxt
    return cur

def main():
    proxies = req("GET", "/proxies").get("proxies", {})
    if TOP_GROUP not in proxies:
        print(f"[{ts()}] ❌ 未找到策略组: {TOP_GROUP}")
        return

    arg = sys.argv[1] if len(sys.argv) > 1 else "sync"
    switched = False

    if arg != "sync":
        target_pool = PRESETS.get(arg, arg)
        target_group = CHILD_SCHEDULE_GROUP if CHILD_SCHEDULE_GROUP in proxies else TOP_GROUP
        encoded = urllib.parse.quote(target_group, safe="")
        req("PUT", f"/proxies/{encoded}", {"name": target_pool})
        print(f"[{ts()}] 🔄 已将 [{target_group}] 切换为: {target_pool}")
        switched = True
        proxies = req("GET", "/proxies").get("proxies", {})
    elif CHILD_SCHEDULE_GROUP in proxies:
        want = expected_pool()
        cur_pool = proxies[CHILD_SCHEDULE_GROUP].get("now")
        if cur_pool != want:
            encoded = urllib.parse.quote(CHILD_SCHEDULE_GROUP, safe="")
            req("PUT", f"/proxies/{encoded}", {"name": want})
            print(f"[{ts()}] ⏰ 巡检自纠偏：[{CHILD_SCHEDULE_GROUP}] 从 {cur_pool} 切回 {want}")
            switched = True
            proxies = req("GET", "/proxies").get("proxies", {})

    target_node = resolve_leaf_node(proxies, TOP_GROUP)
    conns = req("GET", "/connections").get("connections") or []
    closed = 0
    for c in conns:
        chains = c.get("chains") or []
        if TOP_GROUP in chains and target_node not in chains:
            cid = c.get("id")
            if cid:
                try:
                    req("DELETE", f"/connections/{cid}")
                    closed += 1
                except Exception:
                    pass

    if switched or closed > 0 or sys.stdout.isatty():
        print(f"[{ts()}] ✅ TG 当前目标节点: {target_node} | 精准断开旧 TG 长连接: {closed} 条")

if __name__ == "__main__":
    try:
        main()
    except Exception as e:
        print(f"[{ts()}] ❌ 执行异常: {e}")
EOF
```
验证： 执行 python3 ~/.config/mihomo/tg_switch.py day，终端应打印带时间戳的 🔄 已将 [⏰ 定时切换池] 切换为: 白天电报池 与目标节点信息。

检查当前时间、定时任务内容，并手动切回白天池
```
date
crontab -l
python3 ~/.config/mihomo/tg_switch.py 白天电报池
```

验证： 运行 crontab -l 确认顶部已包含 PATH=、HOME=、LANG=en_US.UTF-8 三行；再手动敲一次 python3 ~/.config/mihomo/tg_switch.py night，等 2 分钟执行 tail -n 5 ~/.config/mihomo/tg_switch.log，看到自动打印 ⏰ 巡检自纠偏 切回 白天电报池 即彻底到位。

3.斩断旧代理并无缝移交 PM2：

后台守护启动

现在所有的“原材料”已经全部部署在你的 .config/mihomo 目录下了。在终端执行 unproxy 关闭终端的环境变量。最关键的一步： 在手机后台彻底划掉/强制停止 Flclash，释放被霸占的 9090 端口。将原生的无头内核挂载到你的自动化常驻体系中：
```
pm2 start ./mihomo --name "mihomo-core" -- -d ~/.config/mihomo
pm2 save
pm2 logs mihomo-core
```
当你看到日志中输出 RESTful API listening at 0.0.0.0:9090，说明这台设备已经完成向完美无头服务器的终极进化了。在同一局域网的浏览器访问 [https://yacd.haishan.me](https://yacd.haishan.me) 即可接管后台。

### 二、mini.ini文件

```
[custom]
; --- 1. 策略组定义 ---
custom_proxy_group=✔️ 节点选择`select`[]♻️ 自动选择`[]DIRECT`.*
custom_proxy_group=♻️ 自动选择`url-test`.*`http://www.gstatic.com/generate_204`600,,50

; 【修正：补齐反引号】
custom_proxy_group=⚡ 专用自动`url-test`(专用X)`http://www.gstatic.com/generate_204`1800,,50
custom_proxy_group=🔮 专用选择`select`[]⚡ 专用自动`(专用X)

custom_proxy_group=白天电报池`url-test`(TS)`http://www.gstatic.com/generate_204`600,,100
custom_proxy_group=晚间电报池`url-test`(XHTTP)`http://www.gstatic.com/generate_204`600,,100

; 【新增子组】这个组纯粹是给 crontab 当作自动“拨动开关”用的
custom_proxy_group=⏰ 定时切换池`select`[]白天电报池`[]晚间电报池

; 【修改父组】顶层真正接管 TG 流量的组。它包含“定时开关”以及所有的“具体节点 (.*)”
custom_proxy_group=🔯 电报选择`select`[]⏰ 定时切换池`.*

; --- 2. 常规直连与分流规则 ---
ruleset=🔯 电报选择,https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/Telegram.list
ruleset=DIRECT,https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/LocalAreaNetwork.list
ruleset=DIRECT,https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/ChinaDomain.list
ruleset=DIRECT,https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/ChinaCompanyIp.list

ruleset=✔️ 节点选择,https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/YouTube.list
ruleset=✔️ 节点选择,https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/Google.list
ruleset=✔️ 节点选择,https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/ProxyMedia.list
ruleset=✔️ 节点选择,https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/ProxyLite.list

ruleset=✔️ 节点选择,[]FINAL

enable_rule_generator=true
overwrite_original_rules=true
```

### 三、附定时任务
```
cat << 'EOF' | crontab -
# 1. 每天凌晨 05:30 拉取云端统一下发订阅并重启内核
30 5 * * * bash ~/.config/mihomo/upsub.sh > /dev/null 2>&1

# 2. 每天早上 06:00 准时将【子组】恢复为白天池，并强制断开旧连接
0 6 * * * curl --noproxy "*" -s -X PUT "http://127.0.0.1:9090/proxies/⏰\%20定时切换池" -H "Authorization: Bearer xxsky1127" -H "Content-Type: application/json" -d '{"name": "白天电报池"}' > /dev/null && curl --noproxy "*" -s -X DELETE "http://127.0.0.1:9090/connections" -H "Authorization: Bearer xxsky1127" > /dev/null

# 3. 每天晚上 20:00 准时将【子组】切换到夜间池，并强制断开旧连接
0 20 * * * curl --noproxy "*" -s -X PUT "http://127.0.0.1:9090/proxies/⏰\%20定时切换池" -H "Authorization: Bearer xxsky1127" -H "Content-Type: application/json" -d '{"name": "晚间电报池"}' > /dev/null && curl --noproxy "*" -s -X DELETE "http://127.0.0.1:9090/connections" -H "Authorization: Bearer xxsky1127" > /dev/null
EOF
```
```
cat << 'EOF' | crontab -
# 1. 每周日凌晨 05:30 拉取一次订阅（内置随机错峰、专属组校验与内核预检）
30 5 * * 0 bash ~/.config/mihomo/upsub.sh > /dev/null 2>&1

# 2. 每天早上 06:00 切白天电报池，并精准断开旧 TG 长连接
0 6 * * * python3 ~/.config/mihomo/tg_switch.py 白天电报池 > /dev/null 2>&1

# 3. 每天晚上 20:00 切晚间电报池，并精准断开旧 TG 长连接
0 20 * * * python3 ~/.config/mihomo/tg_switch.py 晚间电报池 > /dev/null 2>&1

# 4. 每 2 分钟巡检一次，确保测速自动切换或手动换节点后 TG 长连接自动切到新节点
*/2 * * * * python3 ~/.config/mihomo/tg_switch.py sync > /dev/null 2>&1
EOF
```
验证： 运行 crontab -l，确认第一条任务的时间表达式已变为 30 5 * * 0 且其余三条切换与同步任务完整无误。以后如果临时在云端改了节点或 mini.ini，随时手动敲一次 bash ~/.config/mihomo/upsub.sh 立刻生效即可
在 4 台机器上直接覆盖下面的 crontab（这里设为每周日凌晨 05:30 更新，如果想改周一就把开头的 0 改成 1）

重写 crontab，全部改为绝对路径 + 纯英文参数 + 输出到日志文件
```
PY_BIN=$(command -v python3)
BASH_BIN=$(command -v bash)
cat << EOF | crontab -
PATH=$PATH
HOME=$HOME
LANG=en_US.UTF-8
30 5 * * 1 $BASH_BIN $HOME/.config/mihomo/upsub.sh >> $HOME/.config/mihomo/upsub.log 2>&1
0 6 * * * $PY_BIN $HOME/.config/mihomo/tg_switch.py day >> $HOME/.config/mihomo/tg_switch.log 2>&1
0 20 * * * $PY_BIN $HOME/.config/mihomo/tg_switch.py night >> $HOME/.config/mihomo/tg_switch.log 2>&1
*/2 * * * * $PY_BIN $HOME/.config/mihomo/tg_switch.py sync >> $HOME/.config/mihomo/tg_switch.log 2>&1
EOF
```

在 Linux 的 crontab 定时任务中，时间格式是 分钟 小时 日 月 星期。

你要把 5:00 改成 5:30，只需要把第一行的时间设置从 0 5 * * * 改成 30 5 * * * 即可。

执行完毕后，你可以输入 crontab -l 检查一下。如果终端输出了这三行任务，就说明系统已经完美接管了。

至此，这两台设备已经彻底化身为免维护的智能网络中枢：

* 7890 端口负责家里的普通手机、电脑，全自动分流且支持手动接管。

* 7892 端口负责死磕 qBittorrent 专属流量，物理隔离保护 Cloudflare 节点。

它们会在每天你熟睡时自己更新配置，并在早晚准点切换最高效的 Telegram 线路。你只需把它们插在充电器上，以后再也不用管了。

查看当前id=4的进程环境代理
```
pm2 env 4 | grep -i proxy
```
### 四、高频调试一触发就撞锁解决办法
彻底根治方法（只改 1 行 ~/.bashrc，不动 PM2）
不需要删掉自启功能，只需给 ~/.bashrc 第 2 行的 pm2 resurrect 加上一把“防重复检测”：只有后台真没检测到 PM2 运行时才执行恢复，已经在跑就直接跳过。

1.给第 2 行加上防重判断
```
sed -i 's/^pm2 resurrect$/pgrep -f "PM2.*God Daemon" >\/dev\/null || pm2 resurrect/' ~/.bashrc
```
验证： 运行 head -n 5 ~/.bashrc，确认第 2 行已变成：
```
pgrep -f "PM2.*God Daemon" >/dev/null || pm2 resurrect
```
（如果那 4 台 Termux 手机的 ~/.bashrc 都是同一套配置，另外 3 台也可以顺手执行这一句，一劳永逸。）

2.（可选）把重启计数器清零，方便以后观察
这条命令不会重启、也不会删除任何服务，只是把 pm2 list 里那几个刺眼的 2165、111... 重启次数归零
```
pm2 reset all
```
验证： 之后再开新的 VSCode 终端或重连 SSH，敲 pm2 list 观察，所有服务的重启次数（↺）都会稳稳保持在 0，不再反复抽风。