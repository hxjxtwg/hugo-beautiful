---

title: "Termux之qBittorrent"

author: "xxsky"

type: "posts"

date: 2026-06-23T21:09:07+08:00

subtitle: ""

image: ""

tags:
  - 技术
  - 学习

---

# 摘要

<!--more-->

### 一、安装qBittorrent

1.安装 qBittorrent (无头版)
打开 Termux，先确保软件包列表是最新的，然后执行安装命令：
```
pkg update -y
pkg install qbittorrent -y
```
2.首次启动与获取临时密码

注意： 新版本的 qBittorrent 已经取消了默认的 adminadmin 密码，首次运行会在屏幕上生成一个随机临时密码。

2.1在 Termux 中直接输入以下命令进行首次启动：
```
qbittorrent-nox
```
2.2屏幕上会弹出一长串英文的免责声明。按下键盘上的 y 然后回车同意。

2.3接着，屏幕上会刷出几行日志，请仔细寻找包含以下字眼的两行：

The WebUI administrator username is: admin
The WebUI administrator password was set to: (这里会有一串随机字符)

2.4把这串随机字符复制下来，这就是你第一次登录网页端的密码。

注：此时 qBittorrent 已经在前台运行了，千万不要把这个 Termux 窗口关掉。

3.网页端登录与基础设置

3.1打开手机浏览器，访问：http://127.0.0.1:8080

3.2用户名输入 admin，密码粘贴你刚才复制的那串随机字符，点击 Login。

3.3改中文： 点击顶部的齿轮图标 (Options) -> 左侧选择 Web UI -> Language 选 简体中文 -> 划到最底部点击 Save。

3.4改密码： 网页变成中文后，再次进入 设置 -> Web UI -> 在“验证”栏目下，把临时的随机密码改成你自己容易记住的密码，再次点击底部 保存。

4.用 PM2 接管后台运行

现在我们已经配置好了，需要让它在后台默默运行，不占用我们 Termux 的前台窗口。

4.1回到 Termux 界面。

4.2按下 Ctrl + C（按住输入法栏上的 CTRL，再按 C），此时会提示进程已结束，停止刚才的前台运行。

4.3PM2 启动它：
```
pm2 start qbittorrent-nox --name "qbt"
```
4.4保存 PM2 的当前状态，确保下次 Termux 重启时它也能跟着启动：
```
pm2 save
```
5.安装报错解决方法

5.1这是一个非常经典的“包名陷阱”！别担心，你的网络和镜像源现在完全没问题（提示里已经明确写着 [*] https://mirrors... : ok）。

报错 Unable to locate package qbittorrent 的真正原因其实是包名没对上：

* 名字差了几个字母：在 Termux 这种纯命令行环境里，并不存在带桌面图形界面的普通版 qbittorrent。官方提供的是专门用于服务器后台挂机的无头版本，它的确切包名叫做 qbittorrent-nox（nox 代表 No X-server，即无图形环境）。

* 需要扩展软件源：因为这个软件底层依赖了一些 Qt 的核心库，而这些库通常存放在 Termux 的 X11 扩展仓库中。如果只在默认的基础仓库（main）里找，是找不到的。

请按顺序直接复制、粘贴这三行命令并执行，就能完美解决：
```
# 1. 安装 x11 扩展仓库（如果提示已安装则无视）
pkg install x11-repo -y

# 2. 刷新一下包列表，让系统读取到新仓库的内容
pkg update -y

# 3. 安装正确的包名
pkg install qbittorrent-nox -y
```

安装完成后，你就可以直接输入 qbittorrent-nox 进行首次启动并获取那个关键的随机密码了。

二、Termux程序与代理的问题

1.由于下载不需要代理，解决方法在flclash中把Termux排除在外也就termux绕行。然后需要代理的脚本通过下面方式启动，直接指向代理软件端口。比如：
```
http_proxy=http://127.0.0.1:7890 https_proxy=http://127.0.0.1:7890 no_proxy="localhost,127.0.0.1" pm2 start 你的脚本名.py --name "自动采集"
```
2.termux按需开启与关闭代理

终极解法：制作 proxy 和 unproxy 快捷开关
只要在 Termux 里配置一次，以后你只需要敲五个字母，就能随时切换网络。

第一步：打开配置文件
在 Termux 里输入以下命令，打开你的基础环境变量配置文件（使用内置的 nano 编辑器）：
```
nano ~/.bashrc
```
第二步：写入开关代码
在打开的界面最下面，粘贴下面这四行代码（假设你的 Flclash 本地端口是 7890，如果是别的请自己改一下数字）：

```
# 开启代理的快捷键
alias proxy="export http_proxy=http://127.0.0.1:7890 https_proxy=http://127.0.0.1:7890; echo '代理已开启 🟢'"

# 关闭代理的快捷键
alias unproxy="unset http_proxy https_proxy; echo '代理已关闭 🔴'"
```
第三步：保存并生效

2.1按 Ctrl + O（字母 O），然后按回车键保存。

2.2按 Ctrl + X 退出编辑器。

2.3输入 source ~/.bashrc 让刚才的修改立刻生效。

以后你怎么操作？（日常使用场景）
现在你的 Termux 已经拥有了魔法开关。平时它默认是直连的（qBittorrent 正常下 BT）。

场景 1：你需要安装国外的 Python 包或者用 Git 拉取国外的脚本代码
你只需要在敲安装命令前，先输入 proxy。
```
~ $ proxy
代理已开启 🟢
~ $ pip install you-get   # 此时安装走的是翻墙网络，速度飞快，且不影响后台的 qBT
```
场景 2：安装完脚本了，你想恢复原本的直连状态测试
你只需要输入 unproxy。
```
~ $ unproxy
代理已关闭 🔴
~ $ python test.py      # 此时又恢复了真实的局域网环境
```
为什么这招这么好用？
因为这种环境变量（export）的作用域是“仅限当前终端窗口”。
当你敲下 proxy 时，只有你当前正在操作的这个前台窗口翻墙了。你之前用 pm2 扔到后台挂机的 qBittorrent 属于另外独立的进程，它根本不知道你在这个窗口里开了代理，所以它依然在老老实实地用真实宽带下电影。

通过 PM2 控制后台自动化脚本走代理，通过 proxy 开关控制前台手动安装走代理，这套“内外隔离”的架构跑通后，你的 Termux 服务器网络环境就彻底毕业了。

3.把需要走代理的脚本通过传递--update-env参数达到开启代理端口的方法

“手动一个一个加”才是真正最牛、最安全的解法。因为你的 openlist、nginx、vscode、cloudflared、aria2 本来就跑得好好的，咱们根本不需要去动它们，更不需要删它们。

PM2 其实自带一个“无损注入”的神器参数：--update-env。它可以让你在不删除进程、不知道原先路径的情况下，直接把代理强行塞给指定的几个程序。

咱们现在就用你最踏实的手动一键注入法，只对需要代理的 4 个程序精准开刀：

第一步：在当前窗口拉起代理天网
先把代理变量在当前的黑框框里临时生效：
```
export http_proxy=http://127.0.0.1:7890 https_proxy=http://127.0.0.1:7890 no_proxy="localhost,127.0.0.1"
```
第二步：一个一个精准注入（无损重启）
直接利用 --update-env 参数，把刚才的代理变量强行灌进这 4 个需要翻墙的进程里。直接顺次执行这四行：
```
pm2 restart emby --update-env
pm2 restart tgms --update-env
pm2 restart auto189 --update-env
pm2 restart autotg --update-env
```
第三步：保存战果
```
pm2 save
```
为什么这个“手动注入法”最完美？
3.1绝对安全：你最担心的 openlist、nginx、vscode 还有下载器们，从头到尾连动都没动过，依然保持它们原本最完美的直连状态。

3.2免改路径：PM2 会在原地重启 emby 或 auto189，并把代理变量像打针一样注入进去，不需要你输入任何长串的绝对路径。

弄完之后，你可以敲一下 pm2 describe auto189，拉到最底下的 Environment variables 这一块，你会看到 http_proxy 已经带着 7890 稳稳当当地写进去了。

这次绝对不画饼了，这 5 行命令敲完，这套网络折腾就真正安全落地了！

3.3怎么看真正的代理软件端口？
要揪出它到底有没有成功带上 Flclash 的 7890 端口，不能看 describe 的这个小表格，得看它的完整环境报告。

请在终端里输入这句命令（5 是你 auto189 的进程 ID）：
```
pm2 env 5
```
这会打印出密密麻麻的一大篇底层信息。你直接往上翻，在里面找 http_proxy 和 https_proxy 这两行。

* 如果能看到 http://127.0.0.1:7890，说明它已经稳稳当当地带上 Flclash 的车票在跑了。

* 如果里面依然找不到，说明刚才的注入没生效。你就把刚才那三步（先 export，再 pm2 restart auto189 --update-env，最后 pm2 save）连着敲一遍，接着再用 pm2 env 5 就能亲眼看到它了。

### 更新脚本为超流切换帐号或家庭云

1. 查看账本里写了啥：
在底部的终端里输入并回车：
```
cat $PREFIX/tmp/189_mount_status.json
```
如果今天发生过超限切换，它会打印出类似 {"date": "2026-10-15", "index": 1} 这样的内容。如果跨天被清空了或者今天还没爆过，可能就提示找不到文件。

2. 强制撕毁账本（手动重置回主号）：
如果你改了天翼的密码，或者想强行测试主号，直接输入这行命令把它删掉就行：
```
rm $PREFIX/tmp/189_mount_status.json
```
所以别慌，它是在后台的系统目录里默默运转的“幽灵账本”，不跟你日常的代码文件抢地盘！

### 三、Web UI

1.一键搞定 VueTorrent 部署

```
pkg install wget unzip -y
cd ~
wget https://github.com/VueTorrent/VueTorrent/releases/latest/download/vuetorrent.zip
unzip -o vuetorrent.zip
rm vuetorrent.zip
echo "部署完成！你的备用 Web UI 路径是： /data/data/com.termux/files/home/vuetorrent"
```
2.在原版 qBT 网页中启用

用浏览器打开你现在的 qBT 网页端。

点击顶部的 工具 (Tools) -> 选项 (Options) -> Web UI。

往下划，勾选 “使用备用 Web UI (Use alternative Web UI)”。

在下面的“文件路径”框里，精准填入这串绝对路径：
/data/data/com.termux/files/home/vuetorrent

滑到最下面点击 保存 (Save)

### 四、qbt_delivery.py

```
pip install httpx
```

1.网页端bt的相关设置

1.1左边栏里的分类设置与autotg.py一样，也是分类目录映射关系。

如：国漫、华语剧、欧美剧、华语电影、欧美电影等。

1.2左边栏里的标签对应剧名文件夹里的版本号以区别

如：HDR、SDR、HQ、HFR、DV等。

1.3bt的设置选项修改

* 高级：

  libtorrent 相关
  * 验证 HTTPS tracker 证书： (?)	
  * 服务器端请求伪造（SSRF）攻击缓解： (?)

  取消勾选

* BitTorrent：

  隐私
  *  启用 DHT (去中心化网络) 以找到更多用户
  *  启用用户交换 (PeX) 以找到更多用户
  *  启用本地用户发现以找到更多用户

  取消勾选

* RSS：

  RSS Torrent 自动下载器

  勾选

1.4RSS订阅

* 在bitTorrent种子发布网站获取RSS链接
* 添加到RSS订阅里，这里会获取到Torrent列表
* 在右边的RSS下载器里添加下载规则

* 电视剧分集下载规则
  * 添加规则名称如莫离追更
  * 规则定义里勾选使用正则表达式
    
    必须包含：The First Jasmine.*E(3[1-9]|[4-9]\d)

    （剧名.E31-99）

    或者是：The First Jasmine.*E([3-9]\d)

    (这就代表 3 开头到 9 开头的所有两位数，也就是 30 到 99 集，把 30 也包进去了)。

    指定分类如华语剧

    添加标签如HFR

    对以下订阅源应用规则勾选订阅源
* 举例：
从头开始下最简单：   
```
The First Jasmine.*E\d+.*HDR
```
或：
```
The First Jasmine.*E(0[1-9]|[1-9]\d).*HDR
```
从某集开始下：
```
The First Jasmine.*E(0[5-9]|[1-9]\d).*HDR
```
从10多集-99开始下：
```
The First Jasmine.*E(1[5-9]|[2-9]\d).*HDR
```
注：如果剧集可能超过 100 集
```
The First Jasmine.*E(1[5-9]|[2-9]\d{3,}).*HDR
```
关于 \d 的含义

\d 在正则表达式中代表 0到9之间的任意一个单数字。

所以你的 [2-9]\d 意思就是“第一位是2到9，第二位是0到9”，正好完美覆盖了 20 到 99 集。

从第一集开始下载的正确写法
如果你写成 Xing Lai.*E([1-9]\d).*HDR 是不行的，它会直接漏掉第 1 到 9 集。因为绝大部分压制组会把第一集命名为 E01，它的首位数字是 0，不在你划定的 [1-9] 范围内。

如果一部剧你想从头开始全下，完全不需要去限制具体的数字范围，最简单粗暴的写法是直接用加号：
Xing Lai.*E\d+.*HDR

这里的 + 代表“至少出现一次”。

\d+ 连起来的意思就是“E 后面跟着的一个或多个数字”。无论它是 E1、E01、E15 还是 E40，只要 E 后面是纯数字就能通吃。既然要全下，就不需要去写括号做条件分支，用 \d+ 是最清爽的。

1.5配置 qBittorrent 接力开关

* 代码搞定后，去 qBittorrent 的网页端，只需要做这一个动作：

* 点击网页端顶部的 齿轮（选项卡）。

* 左侧点击 下载 (Downloads)，拉到页面最底下。

* 勾选 “Torrent 完成时运行外部程序”。

* 在文本框里，完整复制并粘贴这行命令（注意后面加入了 %G 标签参数）：
```
python /data/data/com.termux/files/home/189py/qbt_delivery.py "%N" "%F" "%L" "%G"
```
* 点击最下方的 “保存”。

1.6结束进程

```
ps aux | grep qbt_delivery.py
```
```
kill -9 你的进程号
```
或者
```
pkill -f qbt_delivery.py
```

2.脚本之单天翼上传
```
import os
import re
import sys
import time
import json
import asyncio
from urllib.parse import quote
import httpx

# =================================================================
# ⚙️ 核心网关与路径映射配置
# =================================================================
OLIST_URL = "http://127.0.0.1:5244"
OLIST_TOKEN = "openlist-a87614da-32dd-4b80-9150-6447de823da8f33x53ymkrx0aPKG0HUcsFHmjFRYTKFhSADLRhoQLkXa7ogaiByhWRNEXCjpblp9"
STEWARD_BASE_URL = "http://127.0.0.1:5000" 
TMDB_API_KEY = "9c88e18e43543c8ff195c631aaa0d2fa"

STAGING_BASE_DIR = "/storage/emulated/0/Download/189cas"
TG_SETTINGS_DB = os.path.join(os.path.dirname(os.path.abspath(__file__)), "tg_settings.json")

# 🔔 【新增配置】独立推送网关与局部代理
PUSHPLUS_TOKEN = "" 
TG_BOT_TOKEN = "7548615667:AAHn0ls4aBPKBPI2-gpwykwVdEKd0ywOlsc"
TG_CHAT_ID = "-1002906711199"
# 🎯 局部代理：已为你修正为测试成功的 FlClash 端口 7890
PROXY_URL = "http://127.0.0.1:7890" 

def get_mount_root():
    if os.path.exists(TG_SETTINGS_DB):
        try:
            with open(TG_SETTINGS_DB, "r", encoding="utf-8") as f:
                return json.load(f).get("mount_root", "/f180/177_cas")
        except: pass
    return "/f180/177_cas"

async def notify_steward_log(msg, level="INFO"):
    """安全桥梁：走打更人本地Web中枢上报，规避SQLite数据库锁死"""
    print(f"[{level}] {msg}")
    try:
        # 本地汇报，绝对不走代理
        async with httpx.AsyncClient(timeout=2.0) as client:
            await client.post(f"{STEWARD_BASE_URL}/api/remote_log", json={"level": level, "msg": msg})
    except Exception: pass

async def send_push_notification(title, content):
    """独立的微信/TG消息推送通道，只推送核心成功/失败结果"""
    # 1. 微信 PushPlus 推送 (国内网络，无需代理)
    if PUSHPLUS_TOKEN:
        try:
            url = "http://www.pushplus.plus/send"
            data = {"token": PUSHPLUS_TOKEN, "title": title, "content": content, "template": "html"}
            async with httpx.AsyncClient(timeout=10.0) as client:
                await client.post(url, json=data)
        except: pass
        
    # 2. TG 推送 (需要翻墙，注入局部代理)
    if TG_BOT_TOKEN and TG_CHAT_ID:
        try:
            # 💡 核心修复：TG 的 HTML 模式不支持 <br> 标签，将其替换为标准的 \n 换行符
            tg_content = content.replace("<br>", "\n")
            url = f"https://api.telegram.org/bot{TG_BOT_TOKEN}/sendMessage"
            data = {"chat_id": TG_CHAT_ID, "text": f"{title}\n\n{tg_content}", "parse_mode": "HTML"}
            # 这里挂载代理，让 TG 消息强行穿过 FlClash 发出去
            async with httpx.AsyncClient(timeout=10.0, proxy=PROXY_URL if PROXY_URL else None) as client:
                resp = await client.post(url, json=data)
                if resp.status_code != 200:
                    await notify_steward_log(f"⚠️ [TG推送失败] 状态码: {resp.status_code}, 详情: {resp.text}", level="WARNING")
        except Exception as e:
            await notify_steward_log(f"⚠️ [TG推送异常] 网络或代理出错: {e}", level="WARNING")

# =================================================================
# 🧠 智能属性提取引擎
# =================================================================
def get_hdr_sdr_tag(torrent_name):
    t = torrent_name.upper()
    if re.search(r'(DV|DOVI|DOLBY VISION|HDR10\+|HDR10|HDR)', t): return "HDR"
    if re.search(r'(SDR)', t): return "SDR"
    return ""

def extract_pure_episode(text, drama_anchor=None):
    if drama_anchor:
        try: text = re.compile(re.escape(drama_anchor), re.IGNORECASE).sub(' ', text)
        except: pass
    m = re.search(r'(?i)E(?:P)?0*(\d+)', text)
    if m: return int(m.group(1))
    m = re.search(r'第\s*(\d+)\s*[集话期更]', text)
    if m: return int(m.group(1))
    return None

async def fetch_tmdb_year(title):
    if not TMDB_API_KEY: return time.strftime("%Y")
    clean_q = re.sub(r'S\d+$|\s+\d+$', '', title).strip()
    url = f"https://api.themoviedb.org/3/search/multi?api_key={TMDB_API_KEY}&language=zh-CN&query={quote(clean_q)}&page=1"
    try:
        # 🛡️ 这里也挂载局部代理，确保 TMDB 搜刮即使在直连失效时依然坚挺
        async with httpx.AsyncClient(timeout=5.0, proxy=PROXY_URL if PROXY_URL else None) as client:
            res = await client.get(url)
            results = res.json().get("results")
            if results:
                item = results[0]
                year = (item.get("first_air_date") or item.get("release_date") or "")[:4]
                if year: return year
    except: pass
    return time.strftime("%Y")

# =================================================================
# 🛡️ 猎犬级 CAS 强力镜像下发引擎 (死磕到底)
# =================================================================
async def bg_fetch_cas_task(cas_target_full, final_cas_path, sub_path, cas_file_name):
    await notify_steward_log(f"🔎 [CAS嗅探启动] 正在捕获云端特征码: `{cas_file_name}`")
    await asyncio.sleep(15) 
    get_info_url = f"{OLIST_URL}/api/fs/get"
    headers_get = {"Authorization": OLIST_TOKEN, "Content-Type": "application/json"}
    
    max_attempts = 45 
    cas_downloaded = False
    
    for attempt in range(max_attempts):
        try:
            # 本地获取 CAS，走直连
            async with httpx.AsyncClient(timeout=20.0, follow_redirects=True) as client:
                resp = await client.post(get_info_url, json={"path": cas_target_full}, headers=headers_get)
                resp_data = resp.json()
                
                if resp_data.get("code") == 200:
                    raw_url = resp_data["data"]["raw_url"]
                    resp_dl = await client.get(raw_url)
                    
                    if resp_dl.status_code == 200:
                        temp_cas_path = final_cas_path + ".tmp"
                        with open(temp_cas_path, "wb") as f:
                            f.write(resp_dl.content)
                        os.rename(temp_cas_path, final_cas_path)
                        
                        await notify_steward_log(f"🔗 [CAS镜像成功] ➔ `{sub_path}/{cas_file_name}` (耗时: {(attempt+1) * 10 + 15}秒)")
                        cas_downloaded = True
                        break
        except: pass
        await asyncio.sleep(10)
        
    if not cas_downloaded:
        await notify_steward_log(f"🚨🚨 [CAS拉取彻底失败] 降级放弃！目标: `{cas_file_name}`", level="CRITICAL")

# =================================================================
# 🚀 核心装卸接力赛
# =================================================================
async def main():
    if len(sys.argv) < 4:
        print("⚠️ 语法规范: python qbt_delivery.py [种子名] [保存路径] [分类] [可选:标签]")
        return

    torrent_name = sys.argv[1]
    save_path = sys.argv[2]
    category = sys.argv[3]
    custom_tag = sys.argv[4].strip() if len(sys.argv) > 4 else ""

    # 1. 基础剧名洗白 (修复剧名提取导致的空名字和非法空格Bug)
    pure_drama_name = re.sub(r'^\[.*?\]|\(.*?\)', '', torrent_name).strip()
    # 🔥 核心修复点：删掉残留的引导点，防止切分后变成空字符串
    pure_drama_name = pure_drama_name.lstrip('.').strip() 
    pure_drama_name = pure_drama_name.split('.')[0].split(' ')[0].strip()
    pure_drama_name = re.sub(r'第.*?季|S\d+', '', pure_drama_name, flags=re.IGNORECASE).strip()

    m_season = re.search(r'(?i)S(\d+)', torrent_name)
    folder_season = int(m_season.group(1)) if m_season else 1
    
    # =================================================================
    # 🎯 核心升级：优先从种子原名提取准确年份，防止 TMDB 同名误判
    # =================================================================
    year = ""
    # 找寻 19xx 或 20xx 这种标准的四位年份，并且排除掉分辨率(如1080没在这个正则里, 2160也不会被匹配)
    year_match = re.search(r'\b(19\d{2}|20\d{2})\b', torrent_name)
    
    if year_match:
        year = year_match.group(1)
    else:
        # 只有当种子名字里实在没有年份时，才去 TMDB 盲猜兜底
        year = await fetch_tmdb_year(pure_drama_name)
    current_mount = get_mount_root()
    is_movie = "电影" in category or category in ["演唱会", "纪录片"]

    # 2. 剧名文件夹标准化决策 (坚如磐石的地基 + 自定义后缀)
    # 增加双重保险，如果极特殊情况连 pure_drama_name 也没了，用年份或默认名兜底
    clean_base = pure_drama_name.replace(" ", ".") if pure_drama_name else "Unknown.Drama"
    base_folder = f"{clean_base} ({year})" if year else clean_base
    
    if custom_tag:
        folder_name = f"{base_folder} {custom_tag}"
    else:
        folder_name = base_folder

    # 3. 🎯 核心升级：扫描捕获所有的视频实体文件
    video_tasks = []
    if os.path.isdir(save_path):
        for root, dirs, files in os.walk(save_path):
            for f in files:
                if f.lower().endswith(('.mp4', '.mkv', '.ts', '.flv')):
                    video_tasks.append((os.path.join(root, f), f))
        # 排序：确保第1集先传
        video_tasks.sort(key=lambda x: x[1])
    else:
        if save_path.lower().endswith(('.mp4', '.mkv', '.ts', '.flv')):
            video_tasks.append((save_path, os.path.basename(save_path)))

    if not video_tasks:
        await notify_steward_log(f"⚠️ [交接终止] 未在路径 `{save_path}` 下发现任何有效视频文件。")
        return

    await notify_steward_log(f"📦 [大包交接启动] 监测到当前种子共包含 {len(video_tasks)} 个剧集文件，开启串行排队搬运...")

    # 4. 🔄 串行循环：一集一集扎实推进，稳过新手考核
    for actual_video_path, actual_video_name in video_tasks:
        if not os.path.exists(actual_video_path):
            continue
            
        total_bytes = os.path.getsize(actual_video_path)
        
        ep_num = extract_pure_episode(actual_video_name, drama_anchor=pure_drama_name)
        if ep_num is None:
            ep_num = extract_pure_episode(torrent_name, drama_anchor=pure_drama_name)

        if is_movie:
            target_dir = f"{current_mount}/{category}/{folder_name}"
        else:
            if ep_num is None:
                await notify_steward_log(f"⚠️ [单集跳过] 文件 `{actual_video_name}` 无法识别集数，做跳过处理。", level="WARNING")
                continue
            target_dir = f"{current_mount}/{category}/{folder_name}/Season {folder_season}"

        target_full = f"{target_dir}/{actual_video_name}".replace("//", "/")
        
        # ========================================================
        # 🛑 核心新增：智能查重，已传过的坚决跳过
        # ========================================================
        cas_file_name = f"{actual_video_name}.cas"
        cas_target_full = f"{target_full}.cas"
        sub_path = target_dir.replace(current_mount, "", 1)
        local_cas_dir = f"{STAGING_BASE_DIR}{sub_path}".replace("//", "/")
        final_cas_path = os.path.join(local_cas_dir, cas_file_name)
        
        if os.path.exists(final_cas_path):
            await notify_steward_log(f"⏭️ [智能跳过] 侦测到本地已存在镜像 `{cas_file_name}`，该集已上传过，执行跳过处理。")
            continue 
        # ========================================================

        await notify_steward_log(f"🚚 [队列流转] 正在原样运送: `{actual_video_name}` ➔ 云端")
        
        put_url = f"{OLIST_URL}/api/fs/put"
        headers = {
            "Authorization": OLIST_TOKEN,
            "File-Path": quote(target_full),
            "Content-Length": str(total_bytes),
            "Content-Type": "application/octet-stream"
        }

        # ========================================================
        # 🛡️ 核心新增：带推送的异步后台重试机制 (最多试5次)
        # ========================================================
        max_upload_retries = 5
        upload_success = False
        
        for attempt in range(max_upload_retries):
            try:
                with open(actual_video_path, "rb") as f_in:
                    async def file_iter():
                        while True:
                            chunk = f_in.read(2 * 1024 * 1024)
                            if not chunk: break
                            yield chunk

                    async with httpx.AsyncClient(timeout=httpx.Timeout(connect=10.0, read=1800.0, write=60.0, pool=None)) as client:
                        resp = await client.put(put_url, content=file_iter(), headers=headers)
                        
                if resp.json().get("code") == 200:
                    upload_success = True
                    os.makedirs(local_cas_dir, exist_ok=True)
                    
                    # 🎉 【关键修改】：使用 create_task 让推送在后台独立运行，绝不卡死主线程
                    success_msg = f"<b>{actual_video_name}</b><br>在第 {attempt + 1} 次尝试后成功传至云端！"
                    asyncio.create_task(send_push_notification("✅ PT入库成功", success_msg))
                    
                    # 就算上面的推送失败了，也绝对不影响下面拉取 CAS
                    await bg_fetch_cas_task(cas_target_full, final_cas_path, sub_path, cas_file_name)
                    break 
                else:
                    err_json = resp.json().get('message')
                    await notify_steward_log(f"⚠️ [上传遭拒] `{actual_video_name}` 第 {attempt+1} 次失败: {err_json}", level="WARNING")
                    
            except Exception as e:
                await notify_steward_log(f"⚠️ [网络异常] `{actual_video_name}` 第 {attempt+1} 次崩溃: {e}", level="WARNING")
                
            if attempt < max_upload_retries - 1:
                wait_sec = 2 ** (attempt + 1)
                await notify_steward_log(f"⏳ 正在后台打盹等待 {wait_sec} 秒后进行第 {attempt+2} 次重试...")
                await asyncio.sleep(wait_sec)

        if not upload_success:
            err_msg = f"<b>{actual_video_name}</b><br>经过 {max_upload_retries} 次重试依旧崩溃！请速查日志，疑似网盘断开或网络阻断。"
            await notify_steward_log(f"❌ [彻底失败] {err_msg}", level="ERROR")
            # 失败推送同样丢进后台
            asyncio.create_task(send_push_notification("🚨 PT入库彻底失败", err_msg))
        # ========================================================
            
    await notify_steward_log(f"🏁 [大包搬运完毕] 该种子的所有有效增量视频文件已全部完成云端接力！")

if __name__ == "__main__":
    asyncio.run(main())
```

3.脚本之双端口双上传

5244、5255、189、139

```
import os
import re
import sys
import time
import json
import asyncio
import shutil
import random
import string
from urllib.parse import quote
import httpx
import fcntl
import datetime  # 💡 引入日期时间处理模块

# =================================================================
# ⚙️ 核心网关与路径映射配置 (📱 手机 Termux 完全体版)
# =================================================================
OLIST_URL = "http://127.0.0.1:5244"
OLIST_TOKEN = "openlist-143ed2f6-2c06-493b-8d80-8a8635e961f1RoiLWps29GzW7HgsoabUTbFxXPQOU6yLJegmOSSYYTpo9blJfOCWHEs7PagUNyFP"

FALLBACK_MOUNTS = [
    "/135/189cas",
    "/177/189cas",
    "/f135/189cas"
]

OLIST_139_URL = "http://127.0.0.1:5255"
OLIST_139_TOKEN = "openlist-61cf4ec0-9597-4c64-8cb2-21370d6d8584xInQYVvb0IaH4tIDe12R0AsHavCBSfBRuGHLNKLD64uYt1TxIPKvPy1NF3otDFsA"

STAGING_BASE_DIR = "/storage/emulated/0/Download/189cas"
MOBILE_MOUNT_ROOT = "/139/139cas"
MOBILE_STAGING_BASE_DIR = "/storage/emulated/0/Download/139cas"

# =================================================================
# 🔔 基础通知与推送网关
# =================================================================
STEWARD_BASE_URL = "http://192.168.2.199:5000" 
RELAY_BASE_URL = "http://192.168.2.199:5555" 
TMDB_API_KEY = "9c88e18e43543c8ff195c631aaa0d2fa"

TG_SETTINGS_DB = os.path.join(os.path.dirname(os.path.abspath(__file__)), "tg_settings.json")

PUSHPLUS_TOKEN = "" 
TG_BOT_TOKEN = "7548615667:AAHn0ls4aBPKBPI2-gpwykwVdEKd0ywOlsc"
TG_CHAT_ID = "-1002906711199"
PROXY_URL = "http://127.0.0.1:7890" 

def get_mount_root():
    if os.path.exists(TG_SETTINGS_DB):
        try:
            with open(TG_SETTINGS_DB, "r", encoding="utf-8") as f:
                return json.load(f).get("mount_root", "/173/189cas").rstrip("/")
        except: pass
    return "/173/189cas"

def is_in_idle_window(now_dt, start_hm, end_hm):
    now_m = now_dt.hour * 60 + now_dt.minute
    start_m = start_hm[0] * 60 + start_hm[1]
    end_m = end_hm[0] * 60 + end_hm[1]
    if start_m == end_m:
        return True
    if start_m < end_m:
        return start_m <= now_m < end_m
    return now_m >= start_m or now_m < end_m

def get_next_idle_start(now_dt, start_hm, end_hm):
    target = now_dt.replace(hour=start_hm[0], minute=start_hm[1], second=0, microsecond=0)
    if target <= now_dt:
        target += datetime.timedelta(days=1)
    return target

async def notify_steward_log(msg, level="INFO"):
    print(f"[{level}] {msg}")
    try:
        async with httpx.AsyncClient(timeout=2.0) as client:
            await client.post(f"{STEWARD_BASE_URL}/api/remote_log", json={"level": level, "msg": msg})
    except Exception: pass

async def send_push_notification(title, content):
    if PUSHPLUS_TOKEN:
        try:
            url = "http://www.pushplus.plus/send"
            data = {"token": PUSHPLUS_TOKEN, "title": title, "content": content, "template": "html"}
            async with httpx.AsyncClient(timeout=10.0) as client:
                await client.post(url, json=data)
        except: pass
        
    if TG_BOT_TOKEN and TG_CHAT_ID:
        try:
            tg_content = content.replace("<br>", "\n")
            url = f"https://api.telegram.org/bot{TG_BOT_TOKEN}/sendMessage"
            data = {"chat_id": TG_CHAT_ID, "text": f"{title}\n\n{tg_content}", "parse_mode": "HTML"}
            async with httpx.AsyncClient(timeout=10.0, proxy=PROXY_URL if PROXY_URL else None) as client:
                resp = await client.post(url, json=data)
                if resp.status_code != 200:
                    await notify_steward_log(f"⚠️ [TG推送失败] 状态码: {resp.status_code}, 详情: {resp.text}", level="WARNING")
        except Exception as e:
            await notify_steward_log(f"⚠️ [TG推送异常] 网络出错: {e}", level="WARNING")

async def trigger_strm_sync(drive, folder_path):
    url = f"{RELAY_BASE_URL}/api/trigger_139"
    params = {"path": folder_path}
    try:
        async with httpx.AsyncClient(timeout=10.0) as client:
            resp = await client.get(url, params=params)
            if resp.status_code == 200:
                await notify_steward_log(f"🚀 [139后续触发] 成功通知接管目录: `{folder_path}`")
            else:
                await notify_steward_log(f"⚠️ [139后续触发异常] HTTP {resp.status_code}", level="WARNING")
    except Exception as e:
        await notify_steward_log(f"⚠️ [139后续触发失败]: {e}", level="WARNING")

async def trigger_189_local_script(folder_path):
    url = f"{RELAY_BASE_URL}/force_harvest"
    params = {"path": folder_path}
    try:
        async with httpx.AsyncClient(timeout=10.0) as client:
            resp = await client.get(url, params=params)
            if resp.status_code == 200:
                await notify_steward_log(f"🚀 [189后续触发] 成功通知接管目录: `{folder_path}`")
            else:
                await notify_steward_log(f"⚠️ [189后续触发异常] HTTP {resp.status_code}", level="WARNING")
    except Exception as e:
        await notify_steward_log(f"⚠️ [189后续触发失败]: {e}", level="WARNING")

def extract_pure_episode(text, drama_anchor=None):
    if drama_anchor:
        try: text = re.compile(re.escape(drama_anchor).replace(r'\ ', r'[\s._\-]+'), re.IGNORECASE).sub(' ', text)
        except: pass
    m = re.search(r'(?i)E(?:P)?0*(\d+)', text)
    if m: return int(m.group(1))
    m = re.search(r'第\s*(\d+)\s*[集话期更]', text)
    if m: return int(m.group(1))
    return None

def parse_torrent_info(torrent_name):
    raw = torrent_name.strip()
    raw = re.sub(r'(?i)\.(mp4|mkv|ts|flv|avi|mov|wmv|rmvb)$', '', raw)

    # 1. 提取季数（严格防误伤 DTS5.1 / Atmos7.1，同时兼容中文“第X季”）
    folder_season = 1
    m_season = re.search(r'(?i)(?<![A-Za-z0-9])(?:S|Season[\s._\-]*)0*(\d{1,2})(?=$|[\s._\-\]\)）】E])', raw)
    if m_season:
        folder_season = int(m_season.group(1))
    else:
        m_cn_season = re.search(r'第\s*([0-9一二三四五六七八九十]+)\s*季', raw)
        if m_cn_season:
            s_val = m_cn_season.group(1)
            cn_map = {'一': 1, '二': 2, '三': 3, '四': 4, '五': 5, '六': 6, '七': 7, '八': 8, '九': 9, '十': 10}
            if s_val.isdigit():
                folder_season = int(s_val)
            elif s_val in cn_map:
                folder_season = cn_map[s_val]
            elif len(s_val) == 2 and s_val.startswith('十') and s_val[1] in cn_map:
                folder_season = 10 + cn_map[s_val[1]]
            elif len(s_val) == 2 and s_val.endswith('十') and s_val[0] in cn_map:
                folder_season = cn_map[s_val[0]] * 10
            elif len(s_val) == 3 and s_val[1] == '十' and s_val[0] in cn_map and s_val[2] in cn_map:
                folder_season = cn_map[s_val[0]] * 10 + cn_map[s_val[2]]

    max_valid_year = datetime.date.today().year + 1
    year_pat = r'(?:^|[\s._\-\[\(（【])(19\d{2}|20\d{2})(?=$|[\s._\-\]\)）】])'

    def find_valid_years(text):
        return [m for m in re.finditer(year_pat, text) if 1900 <= int(m.group(1)) <= max_valid_year]

    cut_pattern = (
        r'(?i)(?:'
        r'(?<![A-Za-z0-9])(?:S\d{1,2}(?:E\d{1,4}(?:[\-~]E?\d{1,4})?)?|Season[\s._\-]*\d{1,2}|EP?\d{1,4}(?:[\-~]E?P?\d{1,4})?)(?=$|[\s._\-\]\)）】])|'
        r'第\s*[0-9一二三四五六七八九十]+\s*[季集话期更]|'
        r'全\s*\d+\s*[集话期]|'
        r'更(?:新至?|至)\s*\d+|'
        r'(?:^|[\s._\-\[\(（【])(?:'
        r'(?:19|20)\d{6}|'
        r'Complete|2160p|1080p|1080i|720p|480p|4K|8K|UHD|'
        r'WEB[\-\.]?DL|WEBRip|Blu[\-\.]?Ray|BDRip|REMUX|HDTV|DVDRip|'
        r'HDR\d*|DoVi|DV|SDR|HQ|HFR|60fps|120fps|'
        r'H\.?26[45]|x26[45]|HEVC|AVC|AV1|10bit|8bit|'
        r'AAC(?:\.?[0-9]\.[0-9])?|DDP(?:\.?[0-9]\.[0-9])?|DTS(?:\.?[0-9]\.[0-9])?|Atmos|TrueHD|FLAC|AC3|'
        r'国语|粤语|国粤|中字|简繁|双语|多音轨'
        r')(?=$|[\s._\-\]\)）】])'
        r')'
    )

    def is_junk_bracket(content):
        c = content.strip()
        if not c:
            return True
        if not re.search(r'[\u4e00-\u9fa5]', c):
            return True

        t = c
        t = re.sub(r'第\s*[0-9一二三四五六七八九十百千\-~至到]+\s*[季集话期部更]', '', t)
        t = re.sub(r'全\s*\d+\s*[季集话期部]?', '', t)
        t = re.sub(r'更(?:新至?|至)\s*第?\s*\d+\s*[集话期]?', '', t)
        t = re.sub(r'[\u4e00-\u9fa5A-Za-z0-9]{1,12}(?:字幕组|字幕社|压制组|制作组|官组|翻译组|汉化组|动漫组|影视组|资源网|剧集网|电影网)', '', t)
        t = re.sub(r'人人影视|梦幻天堂|弯弯字幕|冰冰字幕|诸神字幕|澄空学园|华盟字幕|漫游字幕|喵萌奶茶屋|樱都字幕|幻樱字幕', '', t)
        junk_cn_words = (
            r'华语剧|欧美剧|国产剧|大陆剧|内地剧|港台剧|日韩剧|'
            r'剧集|电影|动漫|国漫|日漫|番剧|综艺|纪录片|演唱会|短剧|'
            r'美剧|英剧|日剧|韩剧|港剧|台剧|泰剧|动画|番外|特别篇|剧场版|'
            r'更新中|已完结|连载中|更新|完结|连载|合集|全集|打包|整季|单集|'
            r'首发|原创|自购|自压|自录|官种|禁转|限时|免费|热播|最新|高码|'
            r'高清制作|高清|超清|蓝光|原盘|重制|修复|精校|精译|纯净版?|无水印|无台标|'
            r'未删减版?|删减版?|导剪版?|导演剪辑版?|加长版?|典藏版?|收藏版?|重映版?|'
            r'臻彩|杜比视界|杜比|全景声|高帧率|高帧|制作|出品|搬运|整理|分享|专属|'
            r'国粤双语|国英双语|中英双字|中日双字|中韩双字|简繁中字|简繁字幕|官方中字|特效字幕|'
            r'国语|粤语|台语|闽南语|英语|日语|韩语|法语|德语|俄语|泰语|外语|原声|原音|配音|'
            r'双语|三语|多语|多音轨|国粤|国英|中英|中日|中韩|中字|字幕|简繁|简体|繁体|双字|'
            r'内封|内嵌|外挂|硬字幕?|软字幕?|特效|官方|官译|简中|繁中'
        )
        t = re.sub(junk_cn_words, '', t)
        return not bool(re.search(r'[\u4e00-\u9fa5]', t))

    # 2. 逐个检查开头括号：剥离废名/站点/规格标签，保留真正的中文剧名括号
    s = raw
    prefix_skipped = ""
    bracket_title = ""
    bracket_rest = ""
    leading_bracket_pat = re.compile(r'^\s*(?:\[([^\]]*)\]|【([^】]*)】|\(([^\)]*)\)|（([^）]*)）)\s*')

    while True:
        m_b = leading_bracket_pat.match(s)
        if not m_b:
            break
        content = next((g for g in m_b.groups() if g is not None), "").strip()
        after = s[m_b.end():].lstrip('._- ')
        if not after:
            bracket_title = content
            break

        if is_junk_bracket(content):
            if not re.search(r'[\u4e00-\u9fa5]', content) and re.search(r'[A-Za-z0-9]', content):
                m_after_cut = re.search(cut_pattern, after)
                after_head = after[:m_after_cut.start()].strip(' ._-') if m_after_cut else after
                after_head_no_year = re.sub(year_pat, '', after_head).strip(' ._-')
                if not after_head_no_year:
                    bracket_title = content
                    bracket_rest = after
                    break
            prefix_skipped += " " + m_b.group(0)
            s = after
            continue
        else:
            bracket_title = content
            bracket_rest = after
            break

    if bracket_title:
        s = bracket_title
    else:
        s = s.lstrip('._- ')

    # 3. 遇到明确的技术参数、季集标识、8位播映日期时，向右一刀切掉尾巴
    tail = ""
    m_cut = re.search(cut_pattern, s)
    if m_cut and m_cut.start() > 0:
        tail = s[m_cut.start():]
        s = s[:m_cut.start()].rstrip(' ._-([（【').strip(' ._-')

    # 4. 从右往左提取有效发行年份（保护 1921 / 请回答1988 / 银翼杀手2099 等片名数字）
    extracted_year = ""
    year_matches = find_valid_years(s)
    if year_matches:
        last_ym = year_matches[-1]
        left_part = s[:last_ym.start()].rstrip(' ._-([（【').strip(' ._-')
        if left_part:
            extracted_year = last_ym.group(1)
            s = left_part

    if not extracted_year:
        for src in (tail, bracket_rest, prefix_skipped):
            if not src:
                continue
            src_years = find_valid_years(src)
            if not src_years:
                continue
            if len(src_years) == 1:
                cand = src_years[0]
                cand_y = cand.group(1)
                if cand_y in s and re.search(r'[A-Za-z]', src[:cand.start()]):
                    continue
                extracted_year = cand_y
                break
            else:
                extracted_year = src_years[-1].group(1)
                break

    # 5. 中英混排处理：只切掉分隔符后面的英文副标题
    if re.search(r'[\u4e00-\u9fa5]', s):
        last_cn = None
        for m in re.finditer(r'[\u4e00-\u9fa5][^\s._\-\[\(（【]*', s):
            last_cn = m
        if last_cn:
            end_pos = last_cn.end()
            after_cn = s[end_pos:]
            if after_cn and re.match(r'^[\s._\-]+', after_cn) and re.search(r'[A-Za-z]', after_cn):
                m_seq = re.match(r'^([\s._\-]+\d{1,4})(?=[\s._\-]+[A-Za-z])', after_cn)
                if m_seq:
                    s = s[:end_pos] + m_seq.group(1)
                else:
                    s = s[:end_pos]

    # 6. 将残留的 . 和 _ 还原为空格（保留小数点如 3.14）
    s = re.sub(r'(?<!\d)[._]+|[._]+(?!\d)', ' ', s)
    pure_drama_name = re.sub(r'\s+', ' ', s).strip(' -')
    return pure_drama_name, folder_season, extracted_year

async def fetch_tmdb_year(title):
    if not TMDB_API_KEY: return time.strftime("%Y")
    clean_q = re.sub(r'(?i)(?:S\d+|第.+季)$', '', title).strip()
    url = f"https://api.themoviedb.org/3/search/multi?api_key={TMDB_API_KEY}&language=zh-CN&query={quote(clean_q)}&page=1"
    try:
        async with httpx.AsyncClient(timeout=5.0, proxy=PROXY_URL if PROXY_URL else None) as client:
            res = await client.get(url)
            results = res.json().get("results")
            if results:
                item = results[0]
                year = (item.get("first_air_date") or item.get("release_date") or "")[:4]
                if year: return year
    except: pass
    return time.strftime("%Y")

async def bg_fetch_cas_task(cas_target_full, final_cas_path, sub_path, cas_file_name, olist_url, olist_token, disk_name):
    await notify_steward_log(f"🔎 [CAS嗅探启动-{disk_name}] 正在捕获云端特征码: `{cas_file_name}`")
    await asyncio.sleep(15) 
    get_info_url = f"{olist_url}/api/fs/get"
    list_url = f"{olist_url}/api/fs/list"
    parent_cloud_dir = os.path.dirname(cas_target_full)
    headers_get = {"Authorization": olist_token, "Content-Type": "application/json"}
    
    max_attempts = 18 
    cas_downloaded = False
    
    for attempt in range(max_attempts):
        try:
            async with httpx.AsyncClient(timeout=20.0, follow_redirects=True) as client:
                if attempt % 3 == 0:
                    try:
                        await client.post(list_url, json={"path": parent_cloud_dir, "refresh": True, "page": 1, "per_page": 0}, headers=headers_get)
                    except: pass

                resp = await client.post(get_info_url, json={"path": cas_target_full}, headers=headers_get)
                resp_data = resp.json()
                
                if resp_data.get("code") == 200:
                    raw_url = resp_data["data"]["raw_url"]
                    resp_dl = await client.get(raw_url)
                    
                    if resp_dl.status_code == 200:
                        temp_cas_path = f"{final_cas_path}.{os.getpid()}.tmp"
                        with open(temp_cas_path, "wb") as f:
                            f.write(resp_dl.content)
                        os.replace(temp_cas_path, final_cas_path)
                        
                        await notify_steward_log(f"🔗 [CAS镜像成功-{disk_name}] ➔ `{sub_path}/{cas_file_name}` (耗时: {(attempt+1) * 10 + 15}秒)")
                        cas_downloaded = True
                        break
        except: pass
        await asyncio.sleep(10)
        
    if not cas_downloaded:
        await notify_steward_log(f"🚨🚨 [CAS拉取彻底失败-{disk_name}] 降级放弃！目标: `{cas_file_name}`", level="CRITICAL")
        
    return cas_downloaded

# =================================================================
# 📌 任务历史记录读写与核销辅助函数 (防并发覆盖、支持分集独立记录与成功核销)
# =================================================================
HISTORY_FILE = os.path.join(os.path.dirname(os.path.abspath(__file__)), "task_history.json")
HISTORY_LOCK_FILE = os.path.join(os.environ.get("PREFIX", "/data/data/com.termux/files/usr"), "tmp", "task_history.lock")

def add_task_history(torrent_name, save_path, category, raw_tag_arg):
    os.makedirs(os.path.dirname(HISTORY_LOCK_FILE), exist_ok=True)
    try:
        with open(HISTORY_LOCK_FILE, "a+") as lf:
            fcntl.flock(lf, fcntl.LOCK_EX)
            history_data = []
            if os.path.exists(HISTORY_FILE):
                try:
                    with open(HISTORY_FILE, "r", encoding="utf-8") as hf:
                        history_data = json.load(hf)
                except:
                    history_data = []
            
            current_task = {
                "torrent": torrent_name,
                "path": save_path,
                "category": category,
                "tag": raw_tag_arg
            }
            history_data = [
                t for t in history_data 
                if not (t.get("torrent") == torrent_name and t.get("path") == save_path)
            ]
            history_data.insert(0, current_task)
            history_data = history_data[:50]
            
            tmp_hist = f"{HISTORY_FILE}.{os.getpid()}.tmp"
            with open(tmp_hist, "w", encoding="utf-8") as hf:
                json.dump(history_data, hf, ensure_ascii=False, indent=2)
            os.replace(tmp_hist, HISTORY_FILE)
            fcntl.flock(lf, fcntl.LOCK_UN)
    except: pass

def remove_task_history(torrent_name, save_path):
    os.makedirs(os.path.dirname(HISTORY_LOCK_FILE), exist_ok=True)
    try:
        with open(HISTORY_LOCK_FILE, "a+") as lf:
            fcntl.flock(lf, fcntl.LOCK_EX)
            if os.path.exists(HISTORY_FILE):
                try:
                    with open(HISTORY_FILE, "r", encoding="utf-8") as hf:
                        history_data = json.load(hf)
                    new_data = [
                        t for t in history_data 
                        if not (t.get("torrent") == torrent_name and t.get("path") == save_path)
                    ]
                    tmp_hist = f"{HISTORY_FILE}.{os.getpid()}.tmp"
                    with open(tmp_hist, "w", encoding="utf-8") as hf:
                        json.dump(new_data, hf, ensure_ascii=False, indent=2)
                    os.replace(tmp_hist, HISTORY_FILE)
                except: pass
            fcntl.flock(lf, fcntl.LOCK_UN)
    except: pass

# =================================================================
# 🚀 核心装卸接力赛
# =================================================================
async def main():
    if len(sys.argv) < 4:
        print("⚠️ 语法规范: python qbt_delivery.py [种子名] [保存路径] [分类] [可选:标签]")
        return

    torrent_name = sys.argv[1]
    save_path = sys.argv[2]
    category = sys.argv[3]
    raw_tag_original = sys.argv[4] if len(sys.argv) > 4 else ""
    raw_tag = raw_tag_original.strip()

    bg_tasks = []

    # ========================================================
    # 🚦 标签精细拆解：双传、洗码、闲时窗口、剧名覆盖、附加属性
    # ========================================================
    is_skip_upload = False
    for skip_kw in ["不上传", "练号"]:
        if skip_kw in raw_tag:
            is_skip_upload = True
            raw_tag = raw_tag.replace(skip_kw, "")
            
    is_only_139 = False
    if "只传139" in raw_tag:
        is_only_139 = True
        raw_tag = raw_tag.replace("只传139", "")

    is_double_upload = False
    if "双传" in raw_tag:
        is_double_upload = True
        raw_tag = raw_tag.replace("双传", "")

    is_wash_file = False
    if "洗码" in raw_tag:
        is_wash_file = True
        raw_tag = raw_tag.replace("洗码", "")

    # 🌙 闲时窗口解析：默认 01:30-10:30，支持自定义 闲时=HH:MM-HH:MM
    is_idle_mode = False
    idle_start = (1, 30)
    idle_end = (10, 30)
    idle_match = re.search(r'闲时[=：:](\d{1,2})[:：](\d{2})\s*[\-~至到]\s*(\d{1,2})[:：](\d{2})', raw_tag)
    if idle_match:
        sh, sm, eh, em = map(int, idle_match.groups())
        if 0 <= sh <= 23 and 0 <= sm <= 59 and 0 <= eh <= 23 and 0 <= em <= 59:
            is_idle_mode = True
            idle_start = (sh, sm)
            idle_end = (eh, em)
        raw_tag = raw_tag.replace(idle_match.group(0), "")
    elif "闲时" in raw_tag:
        is_idle_mode = True
        raw_tag = raw_tag.replace("闲时", "")
    idle_window_str = f"{idle_start[0]:02d}:{idle_start[1]:02d}-{idle_end[0]:02d}:{idle_end[1]:02d}"

    delay_seconds = 0
    delay_reason = ""
    
    delay_match = re.search(r'延时[=：:](\d+(?:\.\d+)?)', raw_tag)
    if delay_match:
        hours = float(delay_match.group(1))
        delay_seconds = int(hours * 3600)
        delay_reason = f"延时 {hours} 小时"
        raw_tag = raw_tag.replace(delay_match.group(0), "")
        
    schedule_match = re.search(r'定时[=：:](\d{1,2}:\d{2})', raw_tag)
    if schedule_match:
        time_str = schedule_match.group(1)
        now = datetime.datetime.now()
        try:
            target_time = datetime.datetime.strptime(time_str, "%H:%M").time()
            target_dt = now.replace(hour=target_time.hour, minute=target_time.minute, second=0, microsecond=0)
            if target_dt <= now:
                target_dt += datetime.timedelta(days=1)
            delay_seconds = (target_dt - now).total_seconds()
            delay_reason = f"定时至 {time_str}"
            raw_tag = raw_tag.replace(schedule_match.group(0), "")
        except: pass

    custom_drama_name = ""
    name_match = re.search(r'(?:剧名|片名|名)[=：:]([^,，\s]+)', raw_tag)
    if name_match:
        custom_drama_name = name_match.group(1).strip()
        raw_tag = raw_tag.replace(name_match.group(0), "")

    custom_year = ""
    year_match_tag = re.search(r'(?:年份|年)[=：:](19\d{2}|20\d{2})', raw_tag)
    if year_match_tag:
        custom_year = year_match_tag.group(1).strip()
        raw_tag = raw_tag.replace(year_match_tag.group(0), "")

    remaining_tags = raw_tag.replace(",", " ").replace("，", " ")
    remaining_tags = " ".join(remaining_tags.split()).strip()
    
    if is_skip_upload:
        await notify_steward_log(f"🛑 [白嫖保号] `{torrent_name}` 命中练号/不上传指令，该任务仅做种不入库，直接结束交接！")
        return

    recorded_save_path = save_path
    if os.path.isdir(save_path):
        potential_file = os.path.join(save_path, torrent_name)
        if os.path.isfile(potential_file) and potential_file.lower().endswith(('.mp4', '.mkv', '.ts', '.flv')):
            recorded_save_path = potential_file
        else:
            for ext in ('.mkv', '.mp4', '.ts', '.flv'):
                if os.path.isfile(potential_file + ext):
                    recorded_save_path = potential_file + ext
                    break

    add_task_history(torrent_name, recorded_save_path, category, raw_tag_original)
    
    parsed_name, folder_season, parsed_year = parse_torrent_info(torrent_name)

    if custom_drama_name:
        pure_drama_name = custom_drama_name
    else:
        pure_drama_name = parsed_name

    if custom_year:
        year = custom_year
    elif parsed_year:
        year = parsed_year
    else:
        year = await fetch_tmdb_year(pure_drama_name)
        
    is_movie = "电影" in category or category in ["演唱会"]

    status_file = os.path.join(os.environ.get("PREFIX", "/data/data/com.termux/files/usr"), "tmp", "189_mount_status.json")
    global_lock_path = os.path.join(os.environ.get("PREFIX", "/data/data/com.termux/files/usr"), "tmp", "global_qbt_delivery.lock")

    CLOUD_MOUNTS = [get_mount_root()] + FALLBACK_MOUNTS
    current_mount_index = 0
    today_str = datetime.date.today().isoformat()
    current_mount = CLOUD_MOUNTS[0]
    lock_fd = None
    lock_held = False

    clean_base = pure_drama_name if pure_drama_name else "Unknown Drama"
    base_folder = f"{clean_base} ({year})" if year else clean_base
    
    if remaining_tags:
        folder_name = f"{base_folder} {remaining_tags}"
    else:
        folder_name = base_folder

    def refresh_189_mount_state(log_switch=False):
        nonlocal CLOUD_MOUNTS, current_mount_index, current_mount, today_str
        tg_primary_mount = get_mount_root()
        CLOUD_MOUNTS = [tg_primary_mount] + FALLBACK_MOUNTS
        current_mount_index = 0
        today_str = datetime.date.today().isoformat()
        if os.path.exists(status_file):
            try:
                with open(status_file, 'r') as f:
                    status = json.load(f)
                    if status.get("date") == today_str:
                        current_mount_index = status.get("index", 0)
            except: pass
        if current_mount_index >= len(CLOUD_MOUNTS):
            current_mount_index = 0
        current_mount = CLOUD_MOUNTS[current_mount_index]
        return log_switch and current_mount_index > 0

    async def acquire_global_lock(reason_prefix=""):
        nonlocal lock_fd, lock_held
        if lock_held:
            return
        os.makedirs(os.path.dirname(global_lock_path), exist_ok=True)
        if lock_fd is None or lock_fd.closed:
            lock_fd = open(global_lock_path, "a+")
        is_waiting_logged = False
        while True:
            try:
                fcntl.flock(lock_fd, fcntl.LOCK_EX | fcntl.LOCK_NB)
                lock_held = True
                break
            except (BlockingIOError, IOError, OSError):
                if not is_waiting_logged:
                    await notify_steward_log(f"⏳ [全局排队] {reason_prefix}当前已有其他视频占用上传通道，任务 `{folder_name}` 进入静默等候...")
                    is_waiting_logged = True
                await asyncio.sleep(5)
        if is_waiting_logged:
            await notify_steward_log(f"🟢 [排队放行] 全局通道已空闲，任务 `{folder_name}` 正式接管上传！")

    def release_global_lock(close_fd=False):
        nonlocal lock_fd, lock_held
        if lock_fd is not None and not lock_fd.closed:
            if lock_held:
                try:
                    fcntl.flock(lock_fd, fcntl.LOCK_UN)
                except: pass
                lock_held = False
            if close_fd:
                try:
                    lock_fd.close()
                except: pass
                lock_fd = None

    async def ensure_idle_window_and_lock(stage_label=""):
        if not is_idle_mode:
            return
        while True:
            now_dt = datetime.datetime.now()
            if is_in_idle_window(now_dt, idle_start, idle_end):
                if not lock_held:
                    await acquire_global_lock(reason_prefix="[闲时唤醒] ")
                    if not is_in_idle_window(datetime.datetime.now(), idle_start, idle_end):
                        continue
                    if refresh_189_mount_state(log_switch=True):
                        await notify_steward_log(f"🔄 [矩阵调度] 经实时核验前置通道已满，本任务路由至备用通道: {current_mount}")
                return

            next_start = get_next_idle_start(now_dt, idle_start, idle_end)
            wait_sec = max(1, (next_start - now_dt).total_seconds() + 2)
            w_h = int(wait_sec // 3600)
            w_m = int((wait_sec % 3600) // 60)
            if lock_held:
                release_global_lock(close_fd=True)
                await notify_steward_log(
                    f"🌙 [闲时让道{stage_label}] 已超出闲时窗口 ({idle_window_str})，`{folder_name}` 主动释放上传锁让道其他任务，休眠至 {next_start.strftime('%m-%d %H:%M')} ({w_h}小时{w_m}分钟后) 自动续传..."
                )
            else:
                await notify_steward_log(
                    f"🌙 [闲时等候{stage_label}] 当前不在闲时窗口 ({idle_window_str})，`{folder_name}` 静默休眠至 {next_start.strftime('%m-%d %H:%M')} ({w_h}小时{w_m}分钟后) 再排队上传..."
                )
            await asyncio.sleep(wait_sec)
            await notify_steward_log(f"🌅 [闲时唤醒{stage_label}] 已进入闲时窗口 ({idle_window_str})，`{folder_name}` 准备重新排队接管上传！")

    async def sleep_until_quota_reset(stage_label=""):
        now_dt = datetime.datetime.now()
        base_wakeup = (now_dt + datetime.timedelta(days=1)).replace(hour=0, minute=5, second=0, microsecond=0)
        if is_idle_mode and not is_in_idle_window(base_wakeup, idle_start, idle_end):
            wakeup_dt = get_next_idle_start(base_wakeup, idle_start, idle_end)
        else:
            wakeup_dt = base_wakeup
        wait_sec = max(1, (wakeup_dt - now_dt).total_seconds() + 2)
        w_h = int(wait_sec // 3600)
        w_m = int((wait_sec % 3600) // 60)
        release_global_lock(close_fd=True)
        await notify_steward_log(
            f"💤 [满额休眠{stage_label}] 所有 {len(CLOUD_MOUNTS)} 条天翼通道今日额度已耗尽，`{folder_name}` 主动释放上传锁，休眠至 {wakeup_dt.strftime('%m-%d %H:%M')} ({w_h}小时{w_m}分钟后) 自动续传...",
            level="WARNING"
        )
        await asyncio.sleep(wait_sec)
        await notify_steward_log(f"🌅 [满额唤醒{stage_label}] 次日额度已重置，`{folder_name}` 准备重新排队接管上传！")
        if is_idle_mode:
            await ensure_idle_window_and_lock(stage_label)
        else:
            await acquire_global_lock(reason_prefix="[满额唤醒] ")
            refresh_189_mount_state()

    if refresh_189_mount_state(log_switch=True):
        await notify_steward_log(f"🔄 [矩阵调度] 前置通道今日已满，本任务直接继承路由至备用通道: {current_mount}")

    if delay_seconds > 0:
        sleep_hours = int(delay_seconds // 3600)
        sleep_mins = int((delay_seconds % 3600) // 60)
        await notify_steward_log(f"⏰ [避峰调度] `{folder_name}` 触发闲时策略 ({delay_reason})，脚本进入深度休眠，将在 {sleep_hours}小时{sleep_mins}分钟 后唤醒...")
        await asyncio.sleep(delay_seconds) 
        await notify_steward_log(f"🌅 [调度唤醒] `{folder_name}` 休眠结束，正式加入上传队列！")

    # ========================================================
    # 🚦 全局单行道排队锁 (支持闲时窗口自动解锁让道)
    # ========================================================
    try:
        if is_idle_mode:
            await ensure_idle_window_and_lock()
        else:
            await acquire_global_lock()
            if refresh_189_mount_state(log_switch=True):
                await notify_steward_log(f"🔄 [矩阵调度] 经实时核验前置通道已满，本任务直接路由至备用通道: {current_mount}")

        video_tasks = []
        subtitle_tasks = [] 
        
        if os.path.isdir(save_path):
            for root, dirs, files in os.walk(save_path):
                for f in files:
                    ext = f.lower()
                    if ext.endswith('.!qb'):
                        continue
                    if ext.endswith(('.mp4', '.mkv', '.ts', '.flv')):
                        video_tasks.append((os.path.join(root, f), f))
                    elif ext.endswith(('.srt', '.ass', '.ssa', '.sup', '.vtt')): 
                        subtitle_tasks.append((os.path.join(root, f), f))
            video_tasks.sort(key=lambda x: x[1])
        else:
            if not save_path.lower().endswith('.!qb') and save_path.lower().endswith(('.mp4', '.mkv', '.ts', '.flv')):
                video_tasks.append((save_path, os.path.basename(save_path)))

        if subtitle_tasks:
            await notify_steward_log(f"📝 [字幕直通] 发现 {len(subtitle_tasks)} 个外挂字幕，正在直接提取至本地归档目录...")
            for sub_path_item, sub_name in subtitle_tasks:
                sub_name_clean = sub_name.replace("'", "")
                
                ep_num = extract_pure_episode(sub_name_clean, drama_anchor=pure_drama_name)
                if ep_num is None:
                    ep_num = extract_pure_episode(torrent_name, drama_anchor=pure_drama_name)
                    
                rel_sub_dir = f"{category}/{folder_name}" if is_movie else f"{category}/{folder_name}/Season {folder_season}"
                    
                if not is_only_139:
                    local_cas_dir_189 = f"{STAGING_BASE_DIR}/{rel_sub_dir}".replace("//", "/")
                    os.makedirs(local_cas_dir_189, exist_ok=True)
                    shutil.copy2(sub_path_item, os.path.join(local_cas_dir_189, sub_name_clean))
                
                if is_double_upload or is_only_139:
                    m_local_cas_dir_139 = f"{MOBILE_STAGING_BASE_DIR}/{rel_sub_dir}".replace("//", "/")
                    os.makedirs(m_local_cas_dir_139, exist_ok=True)
                    shutil.copy2(sub_path_item, os.path.join(m_local_cas_dir_139, sub_name_clean))

        if not video_tasks:
            await notify_steward_log(f"⚠️ [交接终止] 未在路径 `{save_path}` 下发现任何有效视频文件。")
            return

        all_189_cas_ok = True
        all_139_cas_ok = True

        # ========================================================
        # 🏁 阶段一：全力保障天翼主盘 (极速串行，不受其他盘干扰)
        # ========================================================
        if not is_only_139:
            await notify_steward_log(f"📦 [主盘交接启动] 共 {len(video_tasks)} 个视频，优先全力送入天翼...")

            for actual_video_path, actual_video_name in video_tasks:
                actual_video_name = actual_video_name.replace("'", "")
                if not os.path.exists(actual_video_path):
                    all_189_cas_ok = False
                    continue
                    
                total_bytes = os.path.getsize(actual_video_path)
                
                if total_bytes < 1024 * 1024: 
                    await notify_steward_log(f"⚠️ [空壳拦截] `{actual_video_name}` 体积极度异常 ({total_bytes} bytes)，疑似下载器预分配的空壳，跳过上传！", level="WARNING")
                    all_189_cas_ok = False
                    continue
                    
                ep_num = extract_pure_episode(actual_video_name, drama_anchor=pure_drama_name)
                if ep_num is None:
                    ep_num = extract_pure_episode(torrent_name, drama_anchor=pure_drama_name)

                if is_movie:
                    rel_sub_dir = f"{category}/{folder_name}"
                else:
                    if ep_num is None:
                        await notify_steward_log(f"⚠️ [单集跳过] 文件 `{actual_video_name}` 无法识别集数。", level="WARNING")
                        all_189_cas_ok = False
                        continue
                    rel_sub_dir = f"{category}/{folder_name}/Season {folder_season}"

                cas_file_name = f"{actual_video_name}.cas"
                sub_path = f"/{rel_sub_dir}"
                local_cas_dir = f"{STAGING_BASE_DIR}{sub_path}".replace("//", "/")
                final_cas_path = os.path.join(local_cas_dir, cas_file_name)
                
                if os.path.exists(final_cas_path):
                    await notify_steward_log(f"⏭️ [天翼跳过] 侦测到本地已存在镜像 `{cas_file_name}`，执行跳过处理。")
                    await trigger_189_local_script(final_cas_path) 
                    continue

                # 🌙 开传当前集前核验闲时窗口（超时主动解锁让道，醒来重抢锁并刷新通道）
                await ensure_idle_window_and_lock("-189")
                if os.path.exists(final_cas_path):
                    await trigger_189_local_script(final_cas_path)
                    continue

                target_dir = f"{current_mount}/{rel_sub_dir}"
                target_full = f"{target_dir}/{actual_video_name}".replace("//", "/")
                cas_target_full = f"{target_full}.cas"

                if is_wash_file:
                    junk_data = ''.join(random.choices(string.ascii_letters + string.digits, k=16)).encode('utf-8')
                    target_total_bytes = total_bytes + len(junk_data)
                    await notify_steward_log(f"🕵️ [洗码触发] 正在对 `{actual_video_name}` 注入随机特征码，伪装发往天翼云端...")
                else:
                    junk_data = b''
                    target_total_bytes = total_bytes
                    await notify_steward_log(f"🚚 [主盘流转] 正在原样运送: `{actual_video_name}` ➔ {current_mount}")
                
                put_url = f"{OLIST_URL}/api/fs/put"
                headers = {
                    "Authorization": OLIST_TOKEN,
                    "File-Path": quote(target_full),
                    "Content-Length": str(target_total_bytes), 
                    "Content-Type": "application/octet-stream"
                }

                max_upload_retries = 4
                retry_waits_189 = [120, 300, 480]
                upload_success = False
                attempt = 0
                
                while attempt < max_upload_retries:
                    if attempt > 0 and is_idle_mode:
                        await ensure_idle_window_and_lock("-189")
                        target_dir = f"{current_mount}/{rel_sub_dir}"
                        target_full = f"{target_dir}/{actual_video_name}".replace("//", "/")
                        cas_target_full = f"{target_full}.cas"
                        headers["File-Path"] = quote(target_full)

                    if os.path.exists(final_cas_path):
                        upload_success = True
                        break

                    try:
                        last_touch = time.time()
                        with open(actual_video_path, "rb") as f_in:
                            async def file_iter():
                                nonlocal last_touch
                                while True:
                                    chunk = f_in.read(2 * 1024 * 1024)
                                    if not chunk: 
                                        if is_wash_file:
                                            yield junk_data
                                        break
                                    
                                    if time.time() - last_touch > 600:
                                        last_touch = time.time()
                                        try:
                                            if os.path.exists(global_lock_path):
                                                os.utime(global_lock_path, None)
                                        except: pass
                                    
                                    yield chunk

                            async with httpx.AsyncClient(timeout=httpx.Timeout(connect=10.0, read=600.0, write=300.0, pool=None)) as client:
                                resp = await client.put(put_url, content=file_iter(), headers=headers)
                                
                        if resp.json().get("code") == 200:
                            upload_success = True
                            os.makedirs(local_cas_dir, exist_ok=True)
                            
                            success_msg = f"<b>{actual_video_name}</b><br>在第 {attempt + 1} 次尝试后成功传至云端！"
                            bg_tasks.append(asyncio.create_task(send_push_notification("✅ PT入库成功", success_msg)))
                            
                            cas_ok = await bg_fetch_cas_task(cas_target_full, final_cas_path, sub_path, cas_file_name, OLIST_URL, OLIST_TOKEN, "天翼")
                            if not cas_ok:
                                all_189_cas_ok = False
                            
                            await trigger_189_local_script(final_cas_path)
                            break 
                        else:
                            err_json = resp.json().get('message', '')
                            
                            if err_json and "UserDayFlowOverLimited" in str(err_json):
                                await notify_steward_log(f"🚨 [额度熔断] 当前通道 ({current_mount}) 200G流量已耗尽！", level="WARNING")
                                
                                current_mount_index += 1
                                
                                if current_mount_index >= len(CLOUD_MOUNTS):
                                    try:
                                        with open(status_file, 'w') as f:
                                            json.dump({"date": today_str, "index": current_mount_index}, f)
                                    except: pass
                                    if is_idle_mode:
                                        await sleep_until_quota_reset("-189")
                                        target_dir = f"{current_mount}/{rel_sub_dir}"
                                        target_full = f"{target_dir}/{actual_video_name}".replace("//", "/")
                                        cas_target_full = f"{target_full}.cas"
                                        headers["File-Path"] = quote(target_full)
                                        attempt = 0
                                        continue
                                    await notify_steward_log(f"💀 [彻底断粮] 矩阵内所有 {len(CLOUD_MOUNTS)} 个通道今日额度全灭！进入强制休眠...", level="ERROR")
                                    break 
                                    
                                current_mount = CLOUD_MOUNTS[current_mount_index]
                                await notify_steward_log(f"🚀 [主从倒换] 已无缝切换至下一个通道: {current_mount}，准备重新发车！", level="INFO")
                                
                                try:
                                    with open(status_file, 'w') as f:
                                        json.dump({"date": today_str, "index": current_mount_index}, f)
                                except: pass
                                    
                                target_dir = f"{current_mount}/{rel_sub_dir}"
                                target_full = f"{target_dir}/{actual_video_name}".replace("//", "/")
                                cas_target_full = f"{target_full}.cas"
                                headers["File-Path"] = quote(target_full)
                                
                                await asyncio.sleep(2)
                                continue 
                            
                            await notify_steward_log(f"⚠️ [天翼遭拒] `{actual_video_name}` 第 {attempt+1} 次失败: {err_json}", level="WARNING")
                            
                    except Exception as e:
                        await notify_steward_log(f"⚠️ [网络异常] `{actual_video_name}` 第 {attempt+1} 次崩溃: {e}", level="WARNING")
                        
                    if attempt < max_upload_retries - 1:
                        wait_sec = retry_waits_189[attempt]
                        await notify_steward_log(f"⏳ [防风控保护] 天翼通道后台打盹 {wait_sec // 60} 分钟后重试...")
                        await asyncio.sleep(wait_sec)
                    attempt += 1

                if not upload_success:
                    all_189_cas_ok = False
                    err_msg = f"<b>{actual_video_name}</b><br>天翼主盘经过 {max_upload_retries} 次尝试依旧崩溃！"
                    await notify_steward_log(f"❌ [彻底失败] {err_msg}", level="ERROR")
                    bg_tasks.append(asyncio.create_task(send_push_notification("🚨 PT入库彻底失败", err_msg)))

        else:
            await notify_steward_log(f"⏭️ [主盘跳过] 命中 `只传139` 指令，天翼 189 主盘交接已跳过！")

        if not is_only_139:
            await notify_steward_log(f"🏁 [天翼主盘完毕] 该种子的所有有效增量视频文件已全部完成天翼入库！")


        # ========================================================
        # 🏁 阶段二：移动备盘 (As-Task 后台任务队列流)
        # ========================================================
        if is_double_upload or is_only_139:
            if not OLIST_139_TOKEN:
                await notify_steward_log(f"❌ [配置错误] 未填写 OLIST_139_TOKEN，无法启动 139 上传逻辑！", level="ERROR")
                return
                
            await notify_steward_log(f"🚀 [备盘战术启动] 启动 OpenList 内部 139 任务级排队序列...")

            async def process_139_episode(video_path, video_name):
                m_target_dir = f"{MOBILE_MOUNT_ROOT}/{category}/{folder_name}" if is_movie else f"{MOBILE_MOUNT_ROOT}/{category}/{folder_name}/Season {folder_season}"
                m_target_full = f"{m_target_dir}/{video_name}".replace("//", "/")
                cas_file_name = f"{video_name}.cas"
                m_sub_path = m_target_dir.replace(MOBILE_MOUNT_ROOT, "", 1).lstrip("/")
                m_local_cas_dir = f"{MOBILE_STAGING_BASE_DIR}/{m_sub_path}".replace("//", "/")
                m_final_cas_path = os.path.join(m_local_cas_dir, cas_file_name)
                
                if os.path.exists(m_final_cas_path):
                    await notify_steward_log(f"⏭️ [移动跳过] 侦测到已存在镜像 `{cas_file_name}`。")
                    await trigger_strm_sync("139", m_target_dir)
                    return True

                total_bytes = os.path.getsize(video_path)
                retry_count = 0
                
                while True:
                    await ensure_idle_window_and_lock("-139")
                    if os.path.exists(m_final_cas_path):
                        return True

                    try:
                        already_queued = False
                        try:
                            async with httpx.AsyncClient(timeout=10.0) as h:
                                u_resp = await h.get(f"{OLIST_139_URL}/api/admin/task/upload/undone", headers={"Authorization": OLIST_139_TOKEN})
                                if u_resp.status_code == 200 and u_resp.json().get("code") == 200:
                                    for t in u_resp.json().get("data", []):
                                        if video_name in t.get("name", ""):
                                            already_queued = True
                                            break
                        except: pass

                        if not already_queued:
                            if is_wash_file:
                                junk_data_139 = ''.join(random.choices(string.ascii_letters + string.digits, k=16)).encode('utf-8')
                                target_total_bytes_139 = total_bytes + len(junk_data_139)
                                await notify_steward_log(f"🕵️ [洗码触发] 正在对 `{video_name}` 注入随机特征码，伪装提交139云端队列...")
                            else:
                                junk_data_139 = b''
                                target_total_bytes_139 = total_bytes
                                await notify_steward_log(f"🚚 [139战术] 正在提交 `{video_name}` 到云端上传队列...")

                            put_url = f"{OLIST_139_URL}/api/fs/put"
                            headers = {
                                "Authorization": OLIST_139_TOKEN, 
                                "File-Path": quote(m_target_full), 
                                "Content-Length": str(target_total_bytes_139), 
                                "Content-Type": "application/octet-stream",
                                "As-Task": "true" 
                            }
                            
                            last_touch_139 = time.time()
                            with open(video_path, "rb") as f_upload:
                                async def file_iter_139():
                                    nonlocal last_touch_139
                                    chunk_size = 1024 * 1024
                                    while True:
                                        chunk = f_upload.read(chunk_size)
                                        if not chunk: 
                                            if is_wash_file:
                                                yield junk_data_139
                                            break
                                        
                                        if time.time() - last_touch_139 > 600:
                                            last_touch_139 = time.time()
                                            try:
                                                if os.path.exists(global_lock_path):
                                                    os.utime(global_lock_path, None)
                                            except: pass
                                        
                                        yield chunk
                                
                                async with httpx.AsyncClient(timeout=httpx.Timeout(connect=10.0, read=600.0, write=300.0, pool=None)) as h:
                                    resp = await h.put(put_url, content=file_iter_139(), headers=headers)
                            
                            if resp.status_code != 200:
                                raise Exception(f"HTTP状态码异常: {resp.status_code}")
                            resp_data = resp.json()
                            if resp_data.get("code") != 200:
                                raise Exception(f"API报错: {resp_data.get('message', '未知错误')}")
                        else:
                            await notify_steward_log(f"🔄 [139接管] 云端已有任务 `{video_name}`，直接接管监控...")

                        upload_undone_url = f"{OLIST_139_URL}/api/admin/task/upload/undone"
                        poll_fs_url = f"{OLIST_139_URL}/api/fs/get"
                        poll_list_url = f"{OLIST_139_URL}/api/fs/list"
                        poll_fs_path = f"{m_target_full}.cas"
                        poll_parent_dir = os.path.dirname(poll_fs_path)
                        clear_done_url = f"{OLIST_139_URL}/api/admin/task/upload/clear_done"
                        
                        cloud_start_time = time.time()
                        
                        while True:
                            await asyncio.sleep(5.0)
                            task_in_undone = False
                            
                            try:
                                async with httpx.AsyncClient(timeout=10.0) as h:
                                    undone_resp = await h.get(upload_undone_url, headers={"Authorization": OLIST_139_TOKEN})
                                    if undone_resp.status_code == 200 and undone_resp.json().get("code") == 200:
                                        tasks = undone_resp.json().get("data", [])
                                        for t in tasks:
                                            if video_name in t.get("name", ""):
                                                task_in_undone = True
                                                break
                            except: pass
                                
                            if task_in_undone:
                                if time.time() - cloud_start_time > 14400:
                                    raise Exception("139云端上传任务执行超时！")
                                continue
                                
                            cas_exists = False
                            for check_idx in range(18): 
                                try:
                                    async with httpx.AsyncClient(timeout=10.0) as h:
                                        if check_idx % 3 == 0:
                                            try:
                                                await h.post(poll_list_url, json={"path": poll_parent_dir, "refresh": True, "page": 1, "per_page": 0}, headers={"Authorization": OLIST_139_TOKEN, "Content-Type": "application/json"})
                                            except: pass
                                        fs_resp = await h.post(poll_fs_url, json={"path": poll_fs_path}, headers={"Authorization": OLIST_139_TOKEN, "Content-Type": "application/json"})
                                        fs_data = fs_resp.json()
                                        if fs_data.get("code") == 200:
                                            cas_exists = True
                                            break 
                                except Exception: pass
                                
                                if not cas_exists and check_idx < 17:
                                    await notify_steward_log(f"🔄 [防误判等候] 任务已结束，等待云端目录数据同步中...({check_idx+1}/18)")
                                    await asyncio.sleep(10.0)

                            if not cas_exists:
                                raise Exception("上传任务已消失，且多次核验后139云端仍无CAS文件，判定任务彻底失败")
                            break
                            
                        try:
                            async with httpx.AsyncClient(timeout=5.0) as h:
                                await h.post(clear_done_url, headers={"Authorization": OLIST_139_TOKEN})
                        except: pass

                        os.makedirs(m_local_cas_dir, exist_ok=True)
                        
                        success_msg_139 = f"<b>{video_name}</b><br>成功传至移动 139 备盘云端！"
                        bg_tasks.append(asyncio.create_task(send_push_notification("✅ 139备盘入库成功", success_msg_139)))
                        
                        cas_139_ok = await bg_fetch_cas_task(
                            cas_target_full=poll_fs_path, 
                            final_cas_path=m_final_cas_path, 
                            sub_path=m_sub_path, 
                            cas_file_name=cas_file_name, 
                            olist_url=OLIST_139_URL, 
                            olist_token=OLIST_139_TOKEN, 
                            disk_name="139"
                        )
                        if not cas_139_ok:
                            return False
                        
                        await trigger_strm_sync("139", m_target_dir)
                        await notify_steward_log(f"✅ [139战术完毕] `{video_name}` 特征码拉取成功！")
                        
                        return True
                        
                    except Exception as e:
                        retry_count += 1
                        if retry_count >= 4:
                            err_msg_139 = f"<b>{video_name}</b><br>139备盘经过 4 次尝试依旧崩溃！"
                            await notify_steward_log(f"❌ [139彻底挂起] {err_msg_139}", level="ERROR")
                            bg_tasks.append(asyncio.create_task(send_push_notification("🚨 139备盘入库彻底失败", err_msg_139)))
                            return False

                        delay = 120 if retry_count == 1 else (300 if retry_count == 2 else 480)
                        await notify_steward_log(f"⚠️ [139上传重试] `{video_name}` 报错: {str(e)[:100]}, 等待 {delay}s ({retry_count}/3)", level="WARNING")
                        await asyncio.sleep(delay)

            CONCURRENT_LIMIT = 1
            semaphore = asyncio.Semaphore(CONCURRENT_LIMIT)

            async def run_with_sem(path, name):
                async with semaphore:
                    return await process_139_episode(path, name)

            await notify_steward_log(f"🚄 [多发引擎启动] 已开启 {CONCURRENT_LIMIT} 线程并发模式处理139备盘！")
            tasks = [run_with_sem(path, name) for path, name in video_tasks]
            results_139 = await asyncio.gather(*tasks)
            if not all(results_139):
                all_139_cas_ok = False
            
            await notify_steward_log(f"🏁 [移动备盘完毕] 所有 139 增量任务全量清空入库！")

        # ========================================================
        # 🧹 任务成功核销：仅当本任务所需云盘全部拿到 CAS 后，才从 task_history.json 中移除
        # ========================================================
        if all_189_cas_ok and all_139_cas_ok:
            remove_task_history(torrent_name, recorded_save_path)
            await notify_steward_log(f"🧹 [记录核销] `{torrent_name}` 所有 CAS 均已落盘，已从待重推历史列表中清除！")
        else:
            await notify_steward_log(f"📌 [记录保留] `{torrent_name}` 存在未完成的上传或 CAS 拉取，已保留在 task_history.json 供随时重推！", level="WARNING")

    finally:
        if bg_tasks:
            try:
                await asyncio.wait(bg_tasks, timeout=10.0)
            except: pass
        was_held = lock_held
        release_global_lock(close_fd=True)
        if was_held:
            await notify_steward_log(f"🔓 [排队释放] 当前任务执行完毕，释放通道供下一个任务进入！")

if __name__ == "__main__":
    asyncio.run(main())
```

4.脚本之单端口双上传

```
import os
import re
import sys
import time
import json
import asyncio
import shutil
from urllib.parse import quote
import httpx

# =================================================================
# ⚙️ 核心网关与路径映射配置 (统一 5244 端口)
# =================================================================
OLIST_URL = "http://127.0.0.1:5244"
OLIST_TOKEN = "openlist-a87614da-32dd-4b80-9150-6447de823da8f33x53ymkrx0aPKG0HUcsFHmjFRYTKFhSADLRhoQLkXa7ogaiByhWRNEXCjpblp9"

# 天翼主盘物理归档特征码存放地
STAGING_BASE_DIR = "/storage/emulated/0/Download/189cas"

# 移动备盘独立配置 (路径依然保留，上传统一走 5244 端口进行 140 占位调度)
MOBILE_MOUNT_ROOT = "/139/139cas"
MOBILE_STAGING_BASE_DIR = "/storage/emulated/0/Download/139cas"

# =================================================================
# 🔔 基础通知与推送网关
# =================================================================
STEWARD_BASE_URL = "http://127.0.0.1:5000" 
RELAY_BASE_URL = "http://127.0.0.1:5555"  # 🌟 新增：远端 5555 中继器地址 (如果不在这台机器请自行修改 IP)
TMDB_API_KEY = "9c88e18e43543c8ff195c631aaa0d2fa"

TG_SETTINGS_DB = os.path.join(os.path.dirname(os.path.abspath(__file__)), "tg_settings.json")

PUSHPLUS_TOKEN = "" 
TG_BOT_TOKEN = "7548615667:AAHn0ls4aBPKBPI2-gpwykwVdEKd0ywOlsc"
TG_CHAT_ID = "-1002906711199"
PROXY_URL = "http://127.0.0.1:7890" 

def get_mount_root():
    if os.path.exists(TG_SETTINGS_DB):
        try:
            with open(TG_SETTINGS_DB, "r", encoding="utf-8") as f:
                return json.load(f).get("mount_root", "/135/189cas")
        except: pass
    return "/135/189cas"

async def notify_steward_log(msg, level="INFO"):
    """安全桥梁：走打更人本地Web中枢上报，规避SQLite数据库锁死"""
    print(f"[{level}] {msg}")
    try:
        async with httpx.AsyncClient(timeout=2.0) as client:
            await client.post(f"{STEWARD_BASE_URL}/api/remote_log", json={"level": level, "msg": msg})
    except Exception: pass

async def send_push_notification(title, content):
    """独立的微信/TG消息推送通道，只推送核心成功/失败结果"""
    if PUSHPLUS_TOKEN:
        try:
            url = "http://www.pushplus.plus/send"
            data = {"token": PUSHPLUS_TOKEN, "title": title, "content": content, "template": "html"}
            async with httpx.AsyncClient(timeout=10.0) as client:
                await client.post(url, json=data)
        except: pass
        
    if TG_BOT_TOKEN and TG_CHAT_ID:
        try:
            tg_content = content.replace("<br>", "\n")
            url = f"https://api.telegram.org/bot{TG_BOT_TOKEN}/sendMessage"
            data = {"chat_id": TG_CHAT_ID, "text": f"{title}\n\n{tg_content}", "parse_mode": "HTML"}
            async with httpx.AsyncClient(timeout=10.0, proxy=PROXY_URL if PROXY_URL else None) as client:
                resp = await client.post(url, json=data)
                if resp.status_code != 200:
                    await notify_steward_log(f"⚠️ [TG推送失败] 状态码: {resp.status_code}, 详情: {resp.text}", level="WARNING")
        except Exception as e:
            await notify_steward_log(f"⚠️ [TG推送异常] 网络或代理出错: {e}", level="WARNING")

async def trigger_strm_sync(drive, folder_path):
    """通知管家 (5000端口) 局部扫描并生成 STRM"""
    url = f"{STEWARD_BASE_URL}/api/sync"
    params = {"drive": str(drive), "path": folder_path}
    try:
        async with httpx.AsyncClient(timeout=15.0) as client:
            resp = await client.get(url, params=params)
            if resp.status_code == 200:
                await notify_steward_log(f"🎬 [STRM同步成功-{drive}] 目录: `{folder_path}`")
            else:
                await notify_steward_log(f"⚠️ [STRM同步异常-{drive}] HTTP {resp.status_code}", level="WARNING")
    except Exception as e:
        await notify_steward_log(f"⚠️ [STRM同步失败-{drive}]: {e}", level="WARNING")

async def trigger_189_local_script(folder_path):
    """🌟 修正：通知远端 5555 端口中继器去接管 189 盘后续工作"""
    url = f"{RELAY_BASE_URL}/force_harvest"
    params = {"path": folder_path}
    try:
        # 🛡️ 核心修复：增加 proxy=None 和 trust_env=False，绝对防止请求被翻墙软件劫持
        async with httpx.AsyncClient(timeout=10.0, proxy=None, trust_env=False) as client:
            resp = await client.get(url, params=params)
            if resp.status_code == 200:
                await notify_steward_log(f"🚀 [189后续触发] 成功通知 5555 中继器接管目录: `{folder_path}`")
            else:
                await notify_steward_log(f"⚠️ [189后续触发异常] HTTP {resp.status_code}", level="WARNING")
    except Exception as e:
        await notify_steward_log(f"⚠️ [189后续触发失败]: {e}", level="WARNING")

# =================================================================
# 🧠 智能属性提取引擎
# =================================================================
def get_hdr_sdr_tag(torrent_name):
    t = torrent_name.upper()
    if re.search(r'(DV|DOVI|DOLBY VISION|HDR10\+|HDR10|HDR)', t): return "HDR"
    if re.search(r'(SDR)', t): return "SDR"
    return ""

def extract_pure_episode(text, drama_anchor=None):
    if drama_anchor:
        try: text = re.compile(re.escape(drama_anchor), re.IGNORECASE).sub(' ', text)
        except: pass
    m = re.search(r'(?i)E(?:P)?0*(\d+)', text)
    if m: return int(m.group(1))
    m = re.search(r'第\s*(\d+)\s*[集话期更]', text)
    if m: return int(m.group(1))
    return None

async def fetch_tmdb_year(title):
    if not TMDB_API_KEY: return time.strftime("%Y")
    clean_q = re.sub(r'S\d+$|\s+\d+$', '', title).strip()
    url = f"https://api.themoviedb.org/3/search/multi?api_key={TMDB_API_KEY}&language=zh-CN&query={quote(clean_q)}&page=1"
    try:
        async with httpx.AsyncClient(timeout=5.0, proxy=PROXY_URL if PROXY_URL else None) as client:
            res = await client.get(url)
            results = res.json().get("results")
            if results:
                item = results[0]
                year = (item.get("first_air_date") or item.get("release_date") or "")[:4]
                if year: return year
    except: pass
    return time.strftime("%Y")

# =================================================================
# 🛡️ 猎犬级 CAS 强力镜像下发引擎 (仅用于天翼主盘同步拉取)
# =================================================================
async def bg_fetch_cas_task(cas_target_full, final_cas_path, sub_path, cas_file_name, olist_url, olist_token, disk_name):
    await notify_steward_log(f"🔎 [CAS嗅探启动-{disk_name}] 正在捕获云端特征码: `{cas_file_name}`")
    await asyncio.sleep(15) 
    get_info_url = f"{olist_url}/api/fs/get"
    headers_get = {"Authorization": olist_token, "Content-Type": "application/json"}
    
    max_attempts = 45 
    cas_downloaded = False
    
    for attempt in range(max_attempts):
        try:
            async with httpx.AsyncClient(timeout=20.0, follow_redirects=True) as client:
                resp = await client.post(get_info_url, json={"path": cas_target_full}, headers=headers_get)
                resp_data = resp.json()
                
                if resp_data.get("code") == 200:
                    raw_url = resp_data["data"]["raw_url"]
                    resp_dl = await client.get(raw_url)
                    
                    if resp_dl.status_code == 200:
                        temp_cas_path = final_cas_path + ".tmp"
                        with open(temp_cas_path, "wb") as f:
                            f.write(resp_dl.content)
                        os.rename(temp_cas_path, final_cas_path)
                        
                        await notify_steward_log(f"🔗 [CAS镜像成功-{disk_name}] ➔ `{sub_path}/{cas_file_name}` (耗时: {(attempt+1) * 10 + 15}秒)")
                        cas_downloaded = True
                        break
        except: pass
        await asyncio.sleep(10)
        
    if not cas_downloaded:
        await notify_steward_log(f"🚨🚨 [CAS拉取彻底失败-{disk_name}] 降级放弃！目标: `{cas_file_name}`", level="CRITICAL")

# =================================================================
# 🚀 核心装卸接力赛
# =================================================================
async def main():
    if len(sys.argv) < 4:
        print("⚠️ 语法规范: python qbt_delivery.py [种子名] [保存路径] [分类] [可选:标签]")
        return

    torrent_name = sys.argv[1]
    save_path = sys.argv[2]
    category = sys.argv[3]
    custom_tag = sys.argv[4].strip() if len(sys.argv) > 4 else ""

    # ========================================================
    # 🚦 双传暗号拦截与逗号深度清洗机制
    # ========================================================
    is_double_upload = False
    if "双传" in custom_tag:
        is_double_upload = True
        custom_tag = custom_tag.replace("双传", "")
        
    custom_tag = custom_tag.replace(",", " ").replace("，", " ")
    custom_tag = " ".join(custom_tag.split())

    # ========================================================
    # 🎯 提取优化：有中文只用中文，没中文才保留英文
    # ========================================================
    cleaned_search = re.sub(r'\[剧集\]|【剧集】|\[更新\]|【更新】|\[高清.*?\]|【高清制作.*?】', '', torrent_name)
    cn_match = re.search(r'([\u4e00-\u9fa5][\u4e00-\u9fa50-9：·！，—、\s]*)', cleaned_search)
    
    if cn_match and cn_match.group(1).strip():
        pure_drama_name = cn_match.group(1).strip()
    else:
        clean_name = re.sub(r'^\[.*?\]|【.*?】|\(.*?\)', '', torrent_name).strip().lstrip('.')
        pure_drama_name = clean_name.split('.')[0].strip()
        
    pure_drama_name = re.sub(r'第.*?季|S\d+|Season\s*\d+', '', pure_drama_name, flags=re.IGNORECASE).strip()

    m_season = re.search(r'(?i)S(\d+)', torrent_name)
    folder_season = int(m_season.group(1)) if m_season else 1
    
    year = ""
    year_match = re.search(r'\b(19\d{2}|20\d{2})\b', torrent_name)
    if year_match:
        year = year_match.group(1)
    else:
        year = await fetch_tmdb_year(pure_drama_name)
        
    current_mount = get_mount_root()
    is_movie = "电影" in category or category in ["演唱会", "纪录片"]

    # 2. 剧名文件夹标准化决策
    clean_base = pure_drama_name.replace(" ", ".") if pure_drama_name else "Unknown.Drama"
    base_folder = f"{clean_base} ({year})" if year else clean_base
    
    if custom_tag:
        folder_name = f"{base_folder} {custom_tag}"
    else:
        folder_name = base_folder

    # 3. 扫描捕获视频实体文件
    video_tasks = []
    if os.path.isdir(save_path):
        for root, dirs, files in os.walk(save_path):
            for f in files:
                if f.lower().endswith(('.mp4', '.mkv', '.ts', '.flv')):
                    video_tasks.append((os.path.join(root, f), f))
        video_tasks.sort(key=lambda x: x[1])
    else:
        if save_path.lower().endswith(('.mp4', '.mkv', '.ts', '.flv')):
            video_tasks.append((save_path, os.path.basename(save_path)))

    if not video_tasks:
        await notify_steward_log(f"⚠️ [交接终止] 未在路径 `{save_path}` 下发现任何有效视频文件。")
        return

    # ========================================================
    # 🏁 阶段一：全力保障天翼主盘 (极速串行，不受其他盘干扰)
    # ========================================================
    await notify_steward_log(f"📦 [主盘交接启动] 共 {len(video_tasks)} 个视频，优先全力送入天翼...")

    for actual_video_path, actual_video_name in video_tasks:
        if not os.path.exists(actual_video_path):
            continue
            
        total_bytes = os.path.getsize(actual_video_path)
        ep_num = extract_pure_episode(actual_video_name, drama_anchor=pure_drama_name)
        if ep_num is None:
            ep_num = extract_pure_episode(torrent_name, drama_anchor=pure_drama_name)

        if is_movie:
            target_dir = f"{current_mount}/{category}/{folder_name}"
        else:
            if ep_num is None:
                await notify_steward_log(f"⚠️ [单集跳过] 文件 `{actual_video_name}` 无法识别集数。", level="WARNING")
                continue
            target_dir = f"{current_mount}/{category}/{folder_name}/Season {folder_season}"

        target_full = f"{target_dir}/{actual_video_name}".replace("//", "/")
        
        # [天翼盘] 本地 CAS 检查
        cas_file_name = f"{actual_video_name}.cas"
        cas_target_full = f"{target_full}.cas"
        sub_path = target_dir.replace(current_mount, "", 1)
        local_cas_dir = f"{STAGING_BASE_DIR}{sub_path}".replace("//", "/")
        final_cas_path = os.path.join(local_cas_dir, cas_file_name)
        
        if os.path.exists(final_cas_path):
            await notify_steward_log(f"⏭️ [天翼跳过] 侦测到本地已存在镜像 `{cas_file_name}`，执行跳过处理。")
            # 💡 补丁：即使跳过上传，也要强制去拉响 5555 管家的警报！
            await trigger_189_local_script(local_cas_dir)
            continue 

        await notify_steward_log(f"🚚 [主盘流转] 正在原样运送: `{actual_video_name}` ➔ 天翼云端 (5244)")
        
        put_url = f"{OLIST_URL}/api/fs/put"
        headers = {
            "Authorization": OLIST_TOKEN,
            "File-Path": quote(target_full),
            "Content-Length": str(total_bytes),
            "Content-Type": "application/octet-stream"
        }

        max_upload_retries = 5
        upload_success = False
        
        for attempt in range(max_upload_retries):
            try:
                with open(actual_video_path, "rb") as f_in:
                    async def file_iter():
                        while True:
                            chunk = f_in.read(2 * 1024 * 1024)
                            if not chunk: break
                            yield chunk

                    async with httpx.AsyncClient(timeout=httpx.Timeout(connect=10.0, read=None, write=120.0, pool=None)) as client:
                        resp = await client.put(put_url, content=file_iter(), headers=headers)
                        
                if resp.json().get("code") == 200:
                    upload_success = True
                    os.makedirs(local_cas_dir, exist_ok=True)
                    
                    success_msg = f"<b>{actual_video_name}</b><br>在第 {attempt + 1} 次尝试后成功传至云端！"
                    asyncio.create_task(send_push_notification("✅ PT入库成功", success_msg))
                    
                    await bg_fetch_cas_task(cas_target_full, final_cas_path, sub_path, cas_file_name, OLIST_URL, OLIST_TOKEN, "天翼")
                    
                    # 🌟 修正：传完并拿到 CAS 后，把本地真实的 CAS 文件夹路径喂给 5555 脚本
                    await trigger_189_local_script(local_cas_dir)
                    
                    break 
                else:
                    err_json = resp.json().get('message')
                    await notify_steward_log(f"⚠️ [天翼遭拒] `{actual_video_name}` 第 {attempt+1} 次失败: {err_json}", level="WARNING")
                    
            except Exception as e:
                await notify_steward_log(f"⚠️ [网络异常] `{actual_video_name}` 第 {attempt+1} 次崩溃: {e}", level="WARNING")
                
            if attempt < max_upload_retries - 1:
                wait_sec = 300 * (attempt + 1)
                await notify_steward_log(f"⏳ [防风控保护] 天翼通道后台打盹 {wait_sec // 60} 分钟后重试...")
                await asyncio.sleep(wait_sec)

        if not upload_success:
            err_msg = f"<b>{actual_video_name}</b><br>天翼主盘经过 {max_upload_retries} 次重试依旧崩溃！"
            await notify_steward_log(f"❌ [彻底失败] {err_msg}", level="ERROR")
            asyncio.create_task(send_push_notification("🚨 PT入库彻底失败", err_msg))

    await notify_steward_log(f"🏁 [天翼主盘完毕] 该种子的所有有效增量视频文件已全部完成天翼入库！")


    # ========================================================
    # 🏁 阶段二：移动备盘独立双传队列 (140占位 + 本地CAS秒算 + 狸猫换太子)
    # ========================================================
    if is_double_upload:
        await notify_steward_log(f"🚀 [备盘战术启动] 拦截到双传信号，启动140极速占位及骤死级分步重试流...")
        
        for actual_video_path, actual_video_name in video_tasks:
            if not os.path.exists(actual_video_path):
                continue
                
            total_bytes = os.path.getsize(actual_video_path)
            ep_num = extract_pure_episode(actual_video_name, drama_anchor=pure_drama_name)
            if ep_num is None:
                ep_num = extract_pure_episode(torrent_name, drama_anchor=pure_drama_name)

            if is_movie:
                m_target_dir = f"{MOBILE_MOUNT_ROOT}/{category}/{folder_name}"
            else:
                if ep_num is None:
                    continue 
                m_target_dir = f"{MOBILE_MOUNT_ROOT}/{category}/{folder_name}/Season {folder_season}"

            m_target_full = f"{m_target_dir}/{actual_video_name}".replace("//", "/")
            
            # 本地 139cas 特征码真实落盘路径
            cas_file_name = f"{actual_video_name}.cas"
            m_cas_target_full = f"{m_target_full}.cas"
            m_sub_path = m_target_dir.replace(MOBILE_MOUNT_ROOT, "", 1).lstrip("/")
            m_local_cas_dir = f"{MOBILE_STAGING_BASE_DIR}/{m_sub_path}".replace("//", "/")
            m_final_cas_path = os.path.join(m_local_cas_dir, cas_file_name)
            
            # 查重：若本地已存该集移动指纹，代表双传已圆满，直接跳过
            if os.path.exists(m_final_cas_path):
                await notify_steward_log(f"⏭️ [移动跳过] 侦测到本地已存在移动镜像 `{cas_file_name}`，不再重复生成。")
                # 💡 补丁：即使跳过移动双传，也要强制去拉响 5000 管家的警报！
                await trigger_strm_sync("139", m_target_dir)
                continue

            # ========================================================
            # 🚦 独立五轨级步骤链与就地重试状态机
            # ========================================================
            step_139 = 1
            max_step_retries = 5
            step_retry_count = 0
            
            while step_139 <= 5:
                try:
                    # ----------------------------------------------------
                    # Step 1: 140 极速占位大文件上传 (走5244主端口)
                    # ----------------------------------------------------
                    if step_139 == 1:
                        await notify_steward_log(f"🚚 [139战术-步骤1] 正在原样运送大包 ➔ 140占位目录...")
                        temp_cloud_dir = "/140/139cas"
                        temp_cloud_path = f"{temp_cloud_dir}/{actual_video_name}".replace("//", "/")
                        
                        put_url = f"{OLIST_URL}/api/fs/put"
                        m_headers = {
                            "Authorization": OLIST_TOKEN,
                            "File-Path": quote(temp_cloud_path),
                            "Content-Length": str(total_bytes),
                            "Content-Type": "application/octet-stream"
                        }
                        
                        with open(actual_video_path, "rb") as f_in_m:
                            async def file_iter_m():
                                while True:
                                    chunk_m = f_in_m.read(2 * 1024 * 1024)
                                    if not chunk_m: break
                                    yield chunk_m
                                    
                            async with httpx.AsyncClient(timeout=httpx.Timeout(connect=10.0, read=None, write=120.0, pool=None)) as m_client:
                                m_resp = await m_client.put(put_url, content=file_iter_m(), headers=m_headers)
                                
                        if m_resp.json().get("code") == 200:
                            await notify_steward_log(f"✅ [139战术-步骤1] 140占位大包落盘成功！")
                            step_139 = 2
                            step_retry_count = 0  # 步进成功，清空重试计数
                        else:
                            m_err_json = m_resp.json().get('message')
                            raise Exception(f"140占位区因接口问题拒收: {m_err_json}")

                    # ----------------------------------------------------
                    # Step 2: 唤醒本地子进程，计算秒级指纹 (.cas)
                    # ----------------------------------------------------
                    elif step_139 == 2:
                        await notify_steward_log(f"⚙️ [139战术-步骤2] 呼叫本地 cas_server.py 提取微型指纹...")
                        
                        cas_script_path = os.path.join(os.path.dirname(os.path.abspath(__file__)), "cas_server.py")
                        cmd_cas = [
                            "python3", cas_script_path,
                            "--cli", "--file", actual_video_path,
                            "--cloud", "139", "--category", m_sub_path
                        ]
                        
                        proc_cas = await asyncio.create_subprocess_exec(*cmd_cas, stdout=asyncio.subprocess.PIPE, stderr=asyncio.subprocess.PIPE)
                        stdout_data, stderr_data = await proc_cas.communicate()
                        
                        out_log = stdout_data.decode('utf-8', errors='ignore').strip()
                        err_log = stderr_data.decode('utf-8', errors='ignore').strip()
                        
                        if err_log or "error" in out_log.lower() or "failed" in out_log.lower():
                            raise Exception(f"本地哈希碰撞服务器报错: {err_log or out_log}")
                            
                        await notify_steward_log(f"✅ [139战术-步骤2] 本地特征码全量解析完毕！")
                        step_139 = 3
                        step_retry_count = 0

                    # ----------------------------------------------------
                    # Step 3: 上传微型特征码到 139 真正归档路径 (5244端口)
                    # ----------------------------------------------------
                    elif step_139 == 3:
                        await notify_steward_log(f"📤 [139战术-步骤3] 正在投递微型特征指纹 ➔ 139真实归档区...")
                        
                        # 兼容多重可能的输出地址，确保提取到生成的 .cas
                        local_cas_final_path = m_final_cas_path
                        if not os.path.exists(local_cas_final_path):
                            alt_path = actual_video_path + ".cas"
                            if os.path.exists(alt_path):
                                local_cas_final_path = alt_path
                            else:
                                alt_path_2 = os.path.splitext(actual_video_path)[0] + ".cas"
                                if os.path.exists(alt_path_2):
                                    local_cas_final_path = alt_path_2
                                else:
                                    raise Exception("本地CAS散列文件不存在，指纹疑似被系统吞掉")
                                    
                        cas_bytes = os.path.getsize(local_cas_final_path)
                        put_url = f"{OLIST_URL}/api/fs/put"
                        headers_cas = {
                            "Authorization": OLIST_TOKEN,
                            "File-Path": quote(m_cas_target_full),
                            "Content-Length": str(cas_bytes),
                            "Content-Type": "application/octet-stream"
                        }
                        
                        async with httpx.AsyncClient(timeout=30.0) as h:
                            with open(local_cas_final_path, "rb") as f_cas:
                                cas_resp = await h.put(put_url, content=f_cas.read(), headers=headers_cas)
                                
                        if cas_resp.status_code == 200 and cas_resp.json().get("code") == 200:
                            # 补充落盘迁移，确保本地检查文件不丢失
                            if local_cas_final_path != m_final_cas_path:
                                os.makedirs(os.path.dirname(m_final_cas_path), exist_ok=True)
                                shutil.copy(local_cas_final_path, m_final_cas_path)
                                
                            await notify_steward_log(f"✅ [139战术-步骤3] 微型特征码落盘，移动端成功秒传挂载！")
                            step_139 = 4
                            step_retry_count = 0
                        else:
                            raise Exception(f"云端拒绝接收指纹包: {cas_resp.json().get('message')}")

                    # ----------------------------------------------------
                    # Step 4: 毁灭占位资产（大包无缝斩杀，过河拆桥）
                    # ----------------------------------------------------
                    elif step_139 == 4:
                        await notify_steward_log(f"🗑️ [139战术-步骤4] 狸猫换太子完成！正在斩杀 140 占位大包...")
                        
                        remove_url = f"{OLIST_URL}/api/fs/remove"
                        remove_payload = {"names": [actual_video_name], "dir": "/140/139cas"}
                        
                        async with httpx.AsyncClient(timeout=30.0) as h:
                            rem_resp = await h.post(remove_url, json=remove_payload, headers={"Authorization": OLIST_TOKEN, "Content-Type": "application/json"})
                            
                        if rem_resp.status_code == 200 and rem_resp.json().get("code") == 200:
                            await notify_steward_log(f"✅ [139战术-步骤4] 140 空间白嫖成功，占位数据已全部抹除。")
                            step_139 = 5
                            step_retry_count = 0
                        else:
                            raise Exception(f"占位删除请求失效: {rem_resp.text}")

                    # ----------------------------------------------------
                    # Step 5: 吹哨调度打更人管家更新本地 STRM
                    # ----------------------------------------------------
                    elif step_139 == 5:
                        await notify_steward_log(f"🎬 [139战术-步骤5] 正在发起管家局部刷新，请求生成本地strm...")
                        await trigger_strm_sync("139", m_target_dir)
                        step_139 = 6  # 突破循环，全线大圆满

                except Exception as step_error:
                    step_retry_count += 1
                    await notify_steward_log(f"⚠️ [139战术-故障] 步骤 {step_139} 遭遇突发异常: {step_error}", level="WARNING")
                    
                    if step_retry_count >= max_step_retries:
                        await notify_steward_log(f"❌ [139战术-终止] 步骤 {step_139} 达到重试上限，放弃该视频所有后续流转！", level="ERROR")
                        break  # 跳出当前视频的 step 循环
                        
                    wait_sec = 300 * step_retry_count
                    await notify_steward_log(f"⏳ [步骤级防御保护] 阻断 139 全盘重跑，在后台打盹 {wait_sec // 60} 分钟后，仅从【步骤 {step_139}】继续就地死磕...")
                    await asyncio.sleep(wait_sec)

        await notify_steward_log(f"🏁 [移动备盘完毕] 该种子的所有有效备份增量也已通过140无缝入库！")

if __name__ == "__main__":
    asyncio.run(main())
```

### 四、redo.py

```
import os
import json
import time
import subprocess

history_file = os.path.join(os.path.dirname(os.path.abspath(__file__)), "task_history.json")
script_path = os.path.join(os.path.dirname(os.path.abspath(__file__)), "qbt_delivery.py")

if not os.path.exists(history_file):
    print("❌ 还没有任何历史任务记录！")
    exit()

with open(history_file, "r", encoding="utf-8") as f:
    tasks = json.load(f)

if not tasks:
    print("✅ 当前历史任务列表为空（所有任务均已成功核销）！")
    exit()

print("="*50)
print("📋 最近执行的任务列表（输入编号直接重推）：")
print("="*50)
print("[0] 🔥 全部重推 (一键后台静默排队重推所有任务)")
for idx, t in enumerate(tasks):
    print(f"[{idx+1}] 剧名/种子: {t['torrent'][:50]}...")
    print(f"    分类: {t['category']} | 标签: {t['tag']}")
print("="*50)

choice = input("👉 请输入要重推的任务编号 (0为全部重推，直接回车退出): ").strip()
if choice == "0":
    print(f"\n🚀 正在一键自动重推全部 {len(tasks)} 个任务（每隔1秒依次入列排队）...")
    for selected in reversed(tasks):
        cmd = [
            "python", script_path,
            selected["torrent"],
            selected["path"],
            selected["category"],
            selected["tag"]
        ]
        subprocess.Popen(cmd, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL, start_new_session=True)
        print(f"✅ 已送入排队队列: {selected['torrent']}")
        time.sleep(2)
    print("\n🎉 全部任务已入列！底层排队锁会保证它们一个接一个依次上传，日志实时推送至服务器。")
elif choice.isdigit() and 1 <= int(choice) <= len(tasks):
    selected = tasks[int(choice) - 1]
    cmd = [
        "python", script_path,
        selected["torrent"],
        selected["path"],
        selected["category"],
        selected["tag"]
    ]
    print(f"\n🚀 正在启动重推: {selected['torrent']}")
    subprocess.Popen(cmd, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL, start_new_session=True)
    print("✅ 已在后台启动并上报服务器日志！")
else:
    print("已取消。")
```
执行：
```
cd 189py && python redo.py
```


