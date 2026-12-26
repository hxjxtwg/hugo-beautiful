---

title: "Termux之casplay"

author: "xxsky"

type: "posts"

date: 2026-08-03T16:08:57+08:00

subtitle: ""

image: ""

tags:
  - 技术
  - 学习

---

秒传cas、189/139双端播放

<!--more-->
1.pm2管理
```
cd ~/189py && pm2 start auto189.py --name "auto189" --interpreter python

cd ~/189py && pm2 start casplay.py --name "casplay" --interpreter python

cd ~/189py && pm2 start autotg.py --name "autotg" --interpreter python

cd ~/189py && pm2 start cas_server.py --name "casplay" --interpreter python
```

2.脚本
```
pip install pycdlib
```
```
import base64, json, time, random, hashlib, hmac, urllib.parse, threading, uuid, os, requests, logging, subprocess, math
import socket, re, functools, sqlite3
import urllib3
import urllib.request, urllib.error, http.cookiejar, string
urllib3.util.connection.HAS_IPV6 = False
from collections import deque
from flask import Flask, request, redirect, render_template_string, jsonify, Response
from Crypto.Cipher import AES, PKCS1_v1_5
from Crypto.PublicKey import RSA
from Crypto.Util.Padding import pad
import io
import pycdlib
import requests

# ==========================================
# 🌐 共享片池默认域名配置 (可在后台【片池域名 / API Base URL】中随时修改覆盖)
# ==========================================
POOL_DEFAULT_DOMAIN = "https://caspool.339669.xyz"
POOL_DEFAULT_BASE_URL = f"{POOL_DEFAULT_DOMAIN.rstrip('/')}/api/v1"

def normalize_pool_base_url(raw_url):
    u = str(raw_url or "").strip().rstrip("/")
    if not u:
        u = POOL_DEFAULT_BASE_URL
    if not re.match(r'^https?://', u, re.IGNORECASE):
        u = "https://" + u
    parsed = urllib.parse.urlparse(u)
    if not parsed.path or parsed.path == "/":
        u = u.rstrip("/") + "/api/v1"
    return u.rstrip("/")

def get_iso_main_video_offset(iso_url, known_total_size=0):
    """军用级 X 光透视：只在 2048 扇区边界扫描，彻底杜绝假阳性偏移"""
    try:
        total_size = int(known_total_size)
        if total_size <= 0:
            head_r = requests.head(iso_url, allow_redirects=True, timeout=10)
            total_size = int(head_r.headers.get('content-length', 0))

        # 拉取前 16MB 目录区进行 X光透视
        r = requests.get(iso_url, headers={'Range': 'bytes=0-16777215', 'User-Agent': 'Mozilla/5.0'}, timeout=20)
        data = r.content
        if not data: return 0, total_size, "unknown"

        sector_size = 2048
        max_sectors = len(data) // sector_size

        for s in range(0, max_sectors):
            base = s * sector_size
            
            # 🔍 1. 严格在扇区起始处探测 MKV 签名 (杜绝 Invalid data 乱码碰撞)
            if data[base:base+4] == b'\x1A\x45\xDF\xA3':
                return base, total_size - base, "mkv"
                
            # 🔍 2. 严格在扇区起始处探测 MP4 签名 (ftyp)
            if base + 8 <= len(data) and data[base+4:base+8] == b'ftyp':
                return base, total_size - base, "mp4"
                
            # 🔍 3. 探测真正的蓝光 M2TS (0x47 间隔 192)
            # 光盘头部不可能小于 100KB，跳过前 50 个扇区防碰撞
            if s >= 50 and base + 960 <= len(data):
                if (data[base + 4] == 0x47 and data[base + 196] == 0x47 and 
                    data[base + 388] == 0x47 and data[base + 580] == 0x47):
                    return base, total_size - base, "m2ts"

        return 0, total_size, "unknown"
    except Exception as e:
        logger.error(f"[ISO解析] 异常: {e}")
        return 0, known_total_size, "unknown"

# ==========================================
# 🏠 局域网探针与辅助函数
# ==========================================
old_getaddrinfo = socket.getaddrinfo
def new_getaddrinfo(host, port, family=0, type=0, proto=0, flags=0):
    responses = old_getaddrinfo(host, port, family, type, proto, flags)
    if host == '::': return responses
    return [res for res in responses if res[0] == socket.AF_INET]
socket.getaddrinfo = new_getaddrinfo

def get_lan_server_ip(req):
    host = req.headers.get('X-Forwarded-Host', req.host).split(':')[0]
    if re.match(r'^(192\.168\.|10\.|172\.(1[6-9]|2[0-9]|3[0-1])\.|127\.0\.0\.1)', host):
        client_ip = req.headers.get('X-Forwarded-For', req.remote_addr)
        if client_ip:
            client_ip = client_ip.split(',')[0].strip()
            if not re.match(r'^(192\.168\.|10\.|172\.(1[6-9]|2[0-9]|3[0-1])\.|127\.0\.0\.1)', client_ip):
                return None 
        return host
    return None

def format_size(size_in_bytes):
    try:
        size = float(size_in_bytes)
        if size < 1024 * 1024 * 1024: return f"{size / (1024 * 1024):.2f} MB"
        else: return f"{size / (1024 * 1024 * 1024):.2f} GB"
    except: return "未知大小"

def truncate_url(url):
    return url[:80] + '...[已折叠]' if url and len(url) > 80 else url

def clean_show_name(raw_name):
    if not raw_name: return "未知剧集"
    # 1. 遇到年份(兼容中英文括号/方括号)，一刀斩断后面所有内容(含版本标签、[tmdbid-xxx]等)
    name = re.split(r'\s*[\(（\[\{](?:19\d{2}|20\d{2})[\)）\]\}]', str(raw_name))[0]
    # 2. 兜底清理无年份时的常见画质标签（严格双边界 \b，绝不再误切出残余字母）
    name = re.sub(r'(?i)\b(HDRVivid|HDR10\+|HDR10|HFR|HQ|IQ|HDR|SDR|DV|DoVi|HDV|HDDR|HHQ|Prue|4K|2160p|1080p|720p)\b', '', name)
    name = re.sub(r'[《》]', '', name).strip()
    return name or "未知剧集"
    
# ==========================================
# 🧩 终极 CAS 解析引擎 (严谨防错版：囊括所有老文件变体)
# ==========================================
def parse_cas_content(cas_str):
    if not cas_str: return {}
    try:
        # 第一步：解除 URL 编码，并暴烈剥离首尾的空格、换行以及不可见的 BOM 头
        cas_str = urllib.parse.unquote(cas_str).strip().lstrip('\ufeff')
        
        # 🚨 终极拦截：如果内容其实是个 HTML 报错网页（当初生成文件时网盘就死机了）
        if cas_str.startswith('<'):
            logger.error(f"❌ [数据拦截]: 发现死胎文件！这不是数据，而是一张网页报错单！截取: {cas_str[:80]}...")
            return {}
            
        # 第二步：【绝对真理判定】别管长啥样，先试着当 JSON 解码
        try:
            return json.loads(cas_str)
        except:
            pass # 如果不是 JSON，说明是老版本的 Base64 密文，继续往下走
        
        # 第三步：【情况 B - Base64 密文处理】
        # 1. 必须先把 URL 传输中丢失变成“空格”的加号还原！
        cas_b64 = cas_str.replace(' ', '+')
        # 2. 格式兼容：把 URL 安全模式的字符转回标准 Base64 字符
        cas_b64 = cas_b64.replace('-', '+').replace('_', '/')
        # 3. 精准杀毒：剔除所有混入的换行符(\n)、回车符(\r)等乱码杂质
        cas_b64 = re.sub(r'[^A-Za-z0-9+/=]', '', cas_b64)
        # 4. 完美补齐：靠严格的模运算自己把 '=' 补到完美倍数
        cas_b64 = cas_b64.rstrip('=')
        cas_b64 += "=" * ((4 - len(cas_b64) % 4) % 4)
        
        # 第四步：解密成 UTF-8 文本并读取为字典
        return json.loads(base64.b64decode(cas_b64).decode('utf-8'))
            
    except Exception as e:
        # 加上 repr()，让任何隐形导致崩溃的字符(如 \n, \r, \xe0)在日志里现出原形！
        logger.error(f"❌ [数据解析]: {e} | 异常数据原形: {repr(cas_str[:80])}")
        return {}
# ==========================================
# 🛡️ 智能防刷墙 (严格并发锁)
# ==========================================
anti_scan_history = {}
anti_scan_lock = threading.Lock()

def is_allowed_by_anti_scan(client_ip, f_md5):
    if not client_ip: return True
    now = time.time()
    with anti_scan_lock:
        if client_ip not in anti_scan_history: anti_scan_history[client_ip] = []
        history = [req for req in anti_scan_history[client_ip] if now - req[0] < 5]
        unique_md5s = set(req[1] for req in history)
        if f_md5 not in unique_md5s:
            if len(unique_md5s) >= 1:
                anti_scan_history[client_ip] = history
                return False 
            else: history.append((now, f_md5))
        else: history.append((now, f_md5))
        anti_scan_history[client_ip] = history
        return True

# ==========================================
# ⚙️ 默认系统配置 (主服务)
# ==========================================
DEFAULT_CONFIG = {
    "server_host": "https://play.363689.xyz",
    "delete_delay": 600,
    "shield_delay": 2700,
    "link_expire": 120,
    "upload_189_mode": "native",
    "upload_189_fallback_openlist": "true",
    "upload_189_threads": 4,
    "upload_139_mode": "native",
    "upload_139_fallback_openlist": "true",
    "cloud_strategy": "hash", 
    "force_mode_b": "false",
    "openlist_host": "http://127.0.0.1:5244",
    "openlist_token": "", 
    
    # === 🌟 V10 终极融合：4大统一战车卡槽 ===
    "accounts": [{}, {}, {}, {}],
    
    "mode_a_channel": "mix_f2p", 
    
    "local_cas_source_dir": "/storage/emulated/0/Download/cas_source",
    
    "network_cas_path": "/177/177-秒传",
    "local_strm_dir": "/storage/emulated/0/Download/cas_strm_modeA",
    
    "network_cas_path_native": "/177/177-原生直连",
    "local_strm_dir_native": "/storage/emulated/0/Download/cas_strm_modeB",
    
    "network_media_path": "/177/177-常规视频",
    "local_strm_dir_media": "/storage/emulated/0/Download/cas_strm_media",

    "network_cas_path_139": "/139/139-秒传",
    "local_strm_dir_139": "/storage/emulated/0/Download/cas_strm_139",
    "yun139_auth": "",
    "yun139_host": "https://caiyun.feixin.10086.cn:7071",
    "openlist_host_139": "http://127.0.0.1:5255",
    "openlist_token_139": "",
    "local_cas_source_dir_139": "/storage/emulated/0/Download/cas_source_139",
    "yun139_phone": "",
    "yun139_password": "",
    "yun139_token": "",
    "yun139_mail_cookie": "",
    "yun139_phone_2": "",
    "yun139_password_2": "",
    "yun139_token_2": "",
    "yun139_mail_cookie_2": "",  
    "local_strm_dir_139_native": "/storage/emulated/0/Download/cas_strm_139_native",
    "yun139_control_host": "https://personal-kd-njs.yun.139.com", 
    "yun139_link_expire": 7200, 
    "delete_delay_139": 14400,  
    "yun139_temp_folder_id": "",
    "yun139_temp_folder_id_2": "",
    "yun139_cas_folder_id": "",
    "yun139_cas_folder_id_2": "",
    "yun139_strategy": "slot1",  # 默认优先1号卡槽  
    "pushplus_token": "",
    "tg_bot_token": "",
    "tg_chat_id": "",
    "tg_proxy": "http://127.0.0.1:7890",
    "reg_enabled": "true",
    "reg_template_user": "",
    "reg_template_user_byoc": "",
    "reg_max_users": 20,
    "reg_stream_limit": 2,
    "reg_emby_url": "",
    "pool_enabled": "false",
    "pool_base_url": POOL_DEFAULT_BASE_URL,
    "pool_api_key": "",
    "pool_scope": "others",
    "pool_proxy": "",
    "pool_cas_dir": "/storage/emulated/0/Download/189cas_pool",
    "pool_strm_dir": "/storage/emulated/0/Download/cas_strm_pool",
    "pool_strm_mode": "mode_a_189",
    "pool_sync_interval": 60,
    "pool_refresh_sh": "/data/data/com.termux/files/home/refresh.sh",
    "redo_nodes": "本机手机=local\n# 电脑端=http://192.168.2.100:5099\n# 手机2=http://192.168.2.101:5099\n# 手机3=http://192.168.2.102:5099\n# 手机4=http://192.168.2.103:5099",
    "redo_agent_token": ""
}

EMBY_HOST = "http://127.0.0.1:8096"
API_KEY_LINUX = "751c095055f8493d8e63eb755369b9aa"

app_main = Flask('cas_server_5000')
app_302 = Flask('nginx_302_5001')

upload_cache = {}
active_cleanup_tasks = set()  # 👈 新增：记录正在倒计时的清理任务，防重复开线程
playback_tickets = {}  # 👈 新增：单集点播通行证 {item_id: expire_timestamp}
native_link_cache = {}
iso_meta_cache = {}     
iso_scan_locks = {}     
media_resolve_locks = {}  
cache_lock = threading.Lock()
print_throttle_cache = {} 
md5_play_meta = {}       # 记录 {f_md5: {'item_id': ..., 'orig_name': ...}} 供续命与重连刷缓存使用
cached_emby_api_key = "" # 自动从播放请求中捕获 Emby API Key，免硬编码

def _capture_emby_key_from_request():
    global cached_emby_api_key
    key = (
        request.args.get('api_key')
        or request.args.get('X-Emby-Token')
        or request.headers.get('X-Emby-Token')
        or request.headers.get('X-MediaBrowser-Token')
        or ''
    ).strip()
    if not key:
        auth_hdr = request.headers.get('X-Emby-Authorization') or request.headers.get('Authorization') or ''
        m = re.search(r'Token="([^"]+)"', auth_hdr, re.IGNORECASE)
        if m:
            key = m.group(1).strip()
    if key:
        cached_emby_api_key = key
    return key

def _get_any_emby_api_key():
    g = globals()
    for k in ('API_KEY_LINUX', 'EMBY_API_KEY', 'EMBY_LINUX_API_KEY', 'EMBY_KEY', 'EMBY_TOKEN'):
        if isinstance(g.get(k), str) and g[k].strip():
            return g[k].strip()
    if cached_emby_api_key:
        return cached_emby_api_key
    try:
        cfg = read_config()
        for k, v in cfg.items():
            if 'emby' in k.lower() and ('key' in k.lower() or 'token' in k.lower()) and isinstance(v, str) and v.strip():
                return v.strip()
    except:
        pass
    return ''

def is_emby_playing(item_id=None, match_name=None):
    """本地查询 Emby /Sessions，确认指定剧集是否仍在播放或暂停中"""
    api_key = _get_any_emby_api_key()
    if not api_key:
        return False
    try:
        sess = globals().get('emby_session', requests)
        res = sess.get(f"{EMBY_HOST}/emby/Sessions?api_key={api_key}", timeout=3)
        if res.status_code != 200:
            return False
        target_id = str(item_id).strip() if item_id else ''
        target_stem = os.path.splitext(str(match_name))[0].lower() if match_name else ''
        for s in res.json():
            np = s.get('NowPlayingItem')
            if not isinstance(np, dict):
                continue
            if target_id and str(np.get('Id', '')) == target_id:
                return True
            np_path = str(np.get('Path', '')).lower()
            if target_stem and len(target_stem) >= 6 and target_stem in np_path:
                return True
    except:
        pass
    return False

BASE_DIR = os.path.dirname(os.path.abspath(__file__))
DB_DIR = os.path.join(BASE_DIR, "db")
os.makedirs(DB_DIR, exist_ok=True)

def get_db_path(): return os.path.join(DB_DIR, "config.json")

# ==========================================
# 🔔 统一看板日志与推送系统 (严谨双屏版)
# ==========================================
log_buffer_sys = deque(maxlen=150)   # 上窗口：系统监控、生成、外部推送、洗码、巡逻
log_buffer_play = deque(maxlen=150)  # 下窗口：仅 139/189 真实播放取链、劫持放行、销毁

def dispatch_log(log_entry):
    msg = log_entry.get('msg', '')

    # 1. 严格锁定【播放链路专属动作】（下窗口）
    play_features = [
        "链路日志",
        "[播放放行]",
        "[劫持放行]",
        "[网络嗅探]",
        "[原生直通]",
        "[状态请求]",
        "文件复用]",
        "秒传成功]",
        "秒传就绪]",
        "开始调度]",
        "版权拦截]",
        "凭证失效]",
        "凭证更新]",
        "遭遇拦截]",
        "重试依然失败]",
        "[获取底层]",
        "嗅探完成]",
        "嗅探警告]",
        "[跳过探测]",
        "[虚空造物]",
        "[云盘容灾]",
        "[阵亡警报]",
        "清理预约]",
        "移入纸篓]",
        "空间释放]",
        "[脱壳直链]",
        "[防和谐扫]",
        "[透视成功]",
        "[伪装放行]",
        "[ISO",
        "[直链缓存]",
        "[自愈成功]",
        "[自愈启动]",
        "[自愈失败]",
        "[票据过期]",
        "[清理续命]",
        "[重连刷新]"
    ]

    # 2. 强行排除【STRM 生成与洗码操作】（防止被带进下窗口）
    exclude_features = [
        "生成 STRM",
        "接口调用",
        "洗码",
        "投递箱",
        "后续触发",
        "CAS嗅探启动",
        "无痕秒传"
    ]

    if any(k in msg for k in play_features) and not any(k in msg for k in exclude_features):
        log_buffer_play.append(log_entry)
    else:
        log_buffer_sys.append(log_entry)

class MemoryHandler(logging.Handler):
    def emit(self, record):
        msg = self.format(record)
        log_entry = {'time': time.strftime("%H:%M:%S"), 'level': record.levelname, 'msg': f"● {msg}"}
        dispatch_log(log_entry)

logger = logging.getLogger('CAS_Server')
logger.setLevel(logging.INFO)
mem_handler = MemoryHandler()
mem_handler.setFormatter(logging.Formatter('%(message)s'))
stream_handler = logging.StreamHandler()
stream_handler.setFormatter(logging.Formatter('%(asctime)s - %(levelname)s - %(message)s'))
logger.addHandler(mem_handler)
logger.addHandler(stream_handler)
logging.getLogger('werkzeug').setLevel(logging.ERROR)

@app_main.route('/api/remote_log', methods=['POST'])
def receive_remote_log():
    try:
        data = request.json
        msg_text = data.get('msg', '')
        log_entry = {'time': time.strftime("%H:%M:%S"), 'level': data.get('level', 'INFO'), 'msg': f"● [远程] {msg_text}"}
        dispatch_log(log_entry)
        return "OK", 200
    except: return "Error", 400

def send_push(title, content):
    def _do_push():
        cfg = read_config()
        if cfg.get('pushplus_token'):
            try: requests.get(f"http://www.pushplus.plus/send?token={cfg['pushplus_token']}&title={urllib.parse.quote(title)}&content={urllib.parse.quote(content)}&template=html", timeout=5)
            except: pass
        if cfg.get('tg_bot_token') and cfg.get('tg_chat_id'):
            tg_proxy = cfg.get('tg_proxy', '').strip()
            proxy_config = {"http": tg_proxy, "https": tg_proxy} if tg_proxy else None
            try: 
                tg_text = content.replace('<br>', '\n'); requests.post(f"https://api.telegram.org/bot{cfg['tg_bot_token']}/sendMessage", data={"chat_id": cfg['tg_chat_id'], "text": f"🚨 <b>{title}</b>\n\n{tg_text}", "parse_mode": "HTML"}, proxies=proxy_config, timeout=5)
            except Exception as e: 
                logger.error(f"❌ TG推送失败: {e} (当前代理: {tg_proxy or '直连'})")
    threading.Thread(target=_do_push, daemon=True).start()

# ==========================================
# 🔑 天翼云独立鉴权引擎 (统一双轨版)
# ==========================================
def rsaEncrpt(password, public_key):
    rsakey = RSA.importKey(public_key)
    cipher = PKCS1_v1_5.new(rsakey)
    return cipher.encrypt(password.encode()).hex()

def get_session_key_via_api(session_obj, source="未知来源"):
    try:
        url = "https://cloud.189.cn/v2/getUserBriefInfo.action"
        headers = {"Accept": "application/json;charset=UTF-8", "Referer": "https://cloud.189.cn/"}
        res = session_obj.get(url, headers=headers, timeout=10).json()
        sk = res.get("sessionKey")
        if sk: logger.info(f"[凭证更新] 成功获取 SESSION_KEY ({sk[-4:]})")
        return sk
    except Exception as e:
        logger.error(f"提取 sessionKey 失败: {e}")
        return None

class Cloud189AuthEngine:
    def __init__(self):
        self.session = requests.session()
        self.session.headers = {'User-Agent': "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36", "Accept": "application/json;charset=UTF-8"}

    def getEncrypt(self): return self.session.post("https://open.e.189.cn/api/logbox/config/encryptConf.do", data={'appId': 'cloud'}, timeout=15).json()['data']['pubKey']

    def getRedirectURL(self):
        rsp = self.session.get('https://cloud.189.cn/api/portal/loginUrl.action?redirectURL=https://cloud.189.cn/web/redirect.html?returnURL=/main.action', timeout=15)
        return urllib.parse.parse_qs(urllib.parse.urlparse(rsp.url).query)

    def do_login_and_get_key(self, username, password, slot_name="卡槽自愈"):
        encryptKey = self.getEncrypt()
        query = self.getRedirectURL()
        resData = self.session.post('https://open.e.189.cn/api/logbox/oauth2/appConf.do', data={"version": '2.0', "appKey": 'cloud'}, headers={"Referer": 'https://open.e.189.cn/', "lt": query["lt"][0], "REQID": query["reqId"][0]}, timeout=15).json()
        keyData = f"-----BEGIN PUBLIC KEY-----\n{encryptKey}\n-----END PUBLIC KEY-----"
        data = {"appKey": 'cloud', "version": '2.0', "accountType": '01', "mailSuffix": '@189.cn', "returnUrl": resData['data']['returnUrl'], "paramId": resData['data']['paramId'], "clientType": '1', "isOauth2": "false", "userName": f"{{NRP}}{rsaEncrpt(username, keyData)}", "password": f"{{NRP}}{rsaEncrpt(password, keyData)}"}
        result = self.session.post('https://open.e.189.cn/api/logbox/oauth2/loginSubmit.do', data=data, headers={'Referer': 'https://open.e.189.cn/', 'lt': query["lt"][0], 'REQID': query["reqId"][0]}, timeout=15).json()
        if result['result'] == 0:
            self.session.get(result['toUrl'], headers={"Host": 'cloud.189.cn'}, timeout=15)
            sk = get_session_key_via_api(self.session, slot_name)
            if sk: 
                cookie_map = {}
                sson_val = ""
                for c in self.session.cookies:
                    if c.name == 'SSON' and c.value:
                        sson_val = c.value
                    if 'cloud.189.cn' in (c.domain or '') or c.name not in cookie_map:
                        cookie_map[c.name] = c.value
                self.last_sson = sson_val
                cookie_str = "; ".join([f"{k}={v}" for k, v in cookie_map.items()])
                return sk, cookie_str
            else: raise Exception("接口未返回 sessionKey")
        else: raise Exception(result['msg'])

# 🌟 全局缓存：记录文件最后修改时间和凭证（支持卡槽 1~4 独立 cookies_X.json 及卡槽 4 兼容 cookies.json）
cookie_cache = {}
_189_login_cooldown = {}
_189_cooldown_lock = threading.Lock()
_189_qr_sessions = {}
_189_qr_lock = threading.Lock()

def parse_cookie_header_to_dict(cookie_str):
    cookies = {}
    if not cookie_str:
        return cookies
    raw = str(cookie_str).strip()
    if raw.startswith("{") and raw.endswith("}"):
        try:
            obj = json.loads(raw)
            if isinstance(obj, dict):
                return {str(k).strip(): str(v).strip() for k, v in obj.items() if str(k).strip()}
        except Exception:
            pass
    for part in raw.replace("\n", ";").split(";"):
        part = part.strip()
        if "=" in part:
            k, v = part.split("=", 1)
            k = k.strip()
            if k:
                cookies[k] = v.strip()
    return cookies

def refresh_189_via_sson(sson_val, source="SSON静默续期"):
    """利用 e.189.cn 的长效 SSON 根凭证重走 OAuth，在宽带换 IP 后免密换取新 Cookie 和 SESSION_KEY"""
    sson_clean = str(sson_val or "").strip()
    if not sson_clean:
        return "", "", ""
    sess = requests.Session()
    sess.headers = {
        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36',
        'Accept': 'application/json;charset=UTF-8'
    }
    for dom in ('.e.189.cn', 'e.189.cn', 'open.e.189.cn'):
        sess.cookies.set('SSON', sson_clean, domain=dom, path='/')
    try:
        sess.get(
            'https://cloud.189.cn/api/portal/loginUrl.action?redirectURL=https://cloud.189.cn/web/redirect.html?returnURL=/main.action',
            allow_redirects=True,
            timeout=15
        )
        sk = get_session_key_via_api(sess, source) or ""
        if sk:
            cookie_map = {}
            new_sson = sson_clean
            for c in sess.cookies:
                if c.name == 'SSON' and c.value:
                    new_sson = c.value
                if 'cloud.189.cn' in (c.domain or '') or c.name not in cookie_map:
                    cookie_map[c.name] = c.value
            cookie_str = "; ".join([f"{k}={v}" for k, v in cookie_map.items()])
            return sk, cookie_str, new_sson
    except Exception as e:
        logger.warning(f"⚠️ [{source}] SSON 静默换新失败: {e}")
    return "", "", ""

def _189_sign_params_md5(params_dict):
    """天翼云 api.cloud.189.cn Sign-Type:1 签名算法：按键名 ASCII 排序拼接后取小写 MD5"""
    items = sorted((str(k), str(v)) for k, v in params_dict.items())
    raw = "&".join(f"{k}={v}" for k, v in items)
    return hashlib.md5(raw.encode('utf-8')).hexdigest()

def _get_189_access_token(sk, cookie_str):
    """通过 sessionKey 换取 api.cloud.189.cn 专用的 accessToken"""
    ts = str(int(time.time() * 1000))
    app_key = "600100422"
    sig = _189_sign_params_md5({"AppKey": app_key, "Timestamp": ts, "sessionKey": sk})
    headers = {
        "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
        "Accept": "application/json;charset=UTF-8",
        "AppKey": app_key,
        "Timestamp": ts,
        "Sign-Type": "1",
        "Signature": sig,
        "Cookie": cookie_str or f"SESSION_KEY={sk}; cookieUserSession={sk}"
    }
    r = requests.get(
        "https://cloud.189.cn/api/open/oauth2/getAccessTokenBySsKey.action",
        params={"sessionKey": sk},
        headers=headers,
        timeout=12
    ).json()
    return str(r.get("accessToken") or "").strip(), r

def _call_189_api_signed(method, url, access_token, params=None, data=None):
    """调用 api.cloud.189.cn 接口（自动附带 AccessToken + Timestamp + Sign-Type:1 签名）"""
    ts = str(int(time.time() * 1000))
    sign_src = {"AccessToken": access_token, "Timestamp": ts}
    if params:
        sign_src.update(params)
    if data:
        sign_src.update(data)
    sig = _189_sign_params_md5(sign_src)
    headers = {
        "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
        "Accept": "application/json;charset=UTF-8",
        "AccessToken": access_token,
        "Timestamp": ts,
        "Sign-Type": "1",
        "Signature": sig,
    }
    if method.upper() == "POST":
        return requests.post(url, params=params, data=data, headers=headers, timeout=12).json()
    return requests.get(url, params=params, headers=headers, timeout=12).json()

def setup_byoc_189_folders(sk, cookie_str, folder_name="_cas_play_tmp"):
    """为自备 189 用户自动在个人云及默认家庭云根目录下查找或创建临时播放目录，用户零配置"""
    personal_folder_id = ""
    family_id = ""
    family_folder_id = ""

    # 1. 个人云根目录 (-11) 查找或创建 _cas_play_tmp
    per_headers = {
        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36',
        'Cookie': cookie_str,
        'Accept': 'application/json;charset=UTF-8',
        'Referer': 'https://cloud.189.cn/'
    }
    try:
        r_list = requests.get(
            "https://cloud.189.cn/api/open/file/listFiles.action?folderId=-11&pageNum=1&pageSize=1000",
            headers=per_headers, timeout=12
        ).json()
        for fd in (r_list.get('fileListAO') or {}).get('folderList') or []:
            if str(fd.get('name', '')) == folder_name and fd.get('id'):
                personal_folder_id = str(fd['id'])
                break
        if not personal_folder_id:
            r_cr = requests.post(
                "https://cloud.189.cn/api/open/file/createFolder.action",
                data={"parentFolderId": "-11", "folderName": folder_name},
                headers=per_headers, timeout=12
            ).json()
            if r_cr.get('id'):
                personal_folder_id = str(r_cr['id'])
    except Exception as e:
        logger.warning(f"⚠️ [自备189初始化] 个人云建临时目录异常: {e}")

    # 2. 自动发现用户的家庭云并建 _cas_play_tmp（核心走官方 api.cloud.189.cn + AccessToken 签名）
    access_token = ""
    fam_list = []
    last_fam_resp = ""
    try:
        access_token, tok_raw = _get_189_access_token(sk, cookie_str)
        if access_token:
            r_fam = _call_189_api_signed("GET", "https://api.cloud.189.cn/open/family/manage/getFamilyList.action", access_token)
            last_fam_resp = str(r_fam)[:160]
            raw_list = r_fam.get('familyInfoResp')
            if isinstance(raw_list, dict):
                raw_list = [raw_list]
            if isinstance(raw_list, list) and raw_list:
                fam_list = raw_list
        else:
            last_fam_resp = f"getAccessToken失败: {str(tok_raw)[:120]}"
    except Exception as e:
        last_fam_resp = f"api.cloud.189.cn异常: {str(e)[:120]}"

    fam_headers = {
        'User-Agent': 'ecloud/10.2.1 (Windows NT 10.0; Win64; x64)',
        'Cookie': f"SESSION_KEY={sk}; cookieUserSession={sk}",
        'Accept': 'application/json;charset=UTF-8',
        'clientType': 'TELEMAC'
    }

    if not fam_list:
        for req_url, req_params, req_headers in (
            ("https://cloud.189.cn/api/open/family/manage/getFamilyList.action", {"noCache": str(random.random())}, per_headers),
            ("https://cloud.189.cn/api/open/family/manage/getFamilyList.action", {"sessionKey": sk}, fam_headers),
        ):
            try:
                r_fam = requests.get(req_url, params=req_params, headers=req_headers, timeout=12).json()
                last_fam_resp = str(r_fam)[:160]
                raw_list = r_fam.get('familyInfoResp')
                if isinstance(raw_list, dict):
                    raw_list = [raw_list]
                if isinstance(raw_list, list) and raw_list:
                    fam_list = raw_list
                    break
            except Exception as e:
                last_fam_resp = str(e)[:160]

    if fam_list:
        # 优先选自己是主人的家庭云，其次选列表第一个可用家庭云
        fam_list_sorted = sorted(fam_list, key=lambda x: 0 if str(x.get('userRole')) == '1' else 1)
        family_id = str(fam_list_sorted[0].get('familyId') or '').strip()
        if family_id:
            def _find_fam_tmp():
                if access_token:
                    try:
                        r_fl = _call_189_api_signed(
                            "GET",
                            "https://api.cloud.189.cn/open/family/file/listFiles.action",
                            access_token,
                            params={"familyId": family_id, "folderId": "", "pageNum": "1", "pageSize": "100"}
                        )
                        for fd in (r_fl.get('fileListAO') or {}).get('folderList') or []:
                            if str(fd.get('name', '')) == folder_name and fd.get('id'):
                                return str(fd['id'])
                    except Exception:
                        pass
                for lh in (fam_headers, per_headers):
                    try:
                        r_fl = requests.get(
                            "https://cloud.189.cn/api/open/family/file/listFiles.action",
                            params={"familyId": family_id, "folderId": "", "pageSize": 100, "sessionKey": sk},
                            headers=lh, timeout=12
                        ).json()
                        for fd in (r_fl.get('fileListAO') or {}).get('folderList') or []:
                            if str(fd.get('name', '')) == folder_name and fd.get('id'):
                                return str(fd['id'])
                    except Exception:
                        pass
                return ""

            family_folder_id = _find_fam_tmp()
            if not family_folder_id:
                last_fc_resp = ""
                if access_token:
                    try:
                        r_fc = _call_189_api_signed(
                            "POST",
                            "https://api.cloud.189.cn/open/family/file/createFolder.action",
                            access_token,
                            data={"familyId": family_id, "parentId": "", "folderName": folder_name, "relativePath": ""}
                        )
                        last_fc_resp = str(r_fc)[:160]
                        fid_ret = r_fc.get('id') or (r_fc.get('folder') or {}).get('id')
                        if fid_ret:
                            family_folder_id = str(fid_ret)
                    except Exception as e:
                        last_fc_resp = str(e)[:160]
                if not family_folder_id:
                    for use_data, fh in ((False, fam_headers), (True, fam_headers), (True, per_headers)):
                        try:
                            payload = {"familyId": family_id, "parentId": "", "folderName": folder_name, "relativePath": "", "sessionKey": sk}
                            if use_data:
                                r_fc = requests.post("https://cloud.189.cn/api/open/family/file/createFolder.action", data=payload, headers=fh, timeout=12).json()
                            else:
                                r_fc = requests.post("https://cloud.189.cn/api/open/family/file/createFolder.action", params=payload, headers=fh, timeout=12).json()
                            last_fc_resp = str(r_fc)[:160]
                            fid_ret = r_fc.get('id') or (r_fc.get('folder') or {}).get('id')
                            if fid_ret:
                                family_folder_id = str(fid_ret)
                                break
                        except Exception as e:
                            last_fc_resp = str(e)[:160]
                if not family_folder_id:
                    family_folder_id = _find_fam_tmp()
                if not family_folder_id:
                    logger.warning(f"⚠️ [自备189初始化] 已发现家庭云({family_id})但建目录失败: {last_fc_resp}")
            if family_folder_id:
                logger.info(f"✅ [自备189初始化] 自动接入家庭云成功 (familyId={family_id} | folderId={family_folder_id})")
    else:
        logger.warning(f"⚠️ [自备189初始化] 未发现可用家庭云 (接口返回: {last_fam_resp})")

    return personal_folder_id, family_id, family_folder_id

def validate_189_cookie_and_get_sk(cookie_input, source="手动Cookie"):
    cookie_dict = parse_cookie_header_to_dict(cookie_input)
    if not cookie_dict:
        return "", ""
    session = requests.Session()
    session.headers = {'User-Agent': "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36", "Accept": "application/json;charset=UTF-8"}
    session.cookies.update(cookie_dict)
    sk = get_session_key_via_api(session, source) or ""
    if sk:
        merged = dict(cookie_dict)
        for c in session.cookies:
            merged[c.name] = c.value
        cookie_str = "; ".join([f"{k}={v}" for k, v in merged.items()])
        return sk, cookie_str
    return "", ""

def get_auto189_credentials(slot_idx=3):
    candidates = [os.path.join(DB_DIR, f"cookies_{slot_idx+1}.json")]
    if slot_idx == 3:
        candidates.append(os.path.join(DB_DIR, "cookies.json"))
    cookie_file = next((p for p in candidates if os.path.exists(p)), None)
    if not cookie_file:
        return "", ""
    
    current_mtime = os.path.getmtime(cookie_file)
    cached = cookie_cache.get(cookie_file)
    if cached and cached.get("mtime") == current_mtime and cached.get("sk"):
        return cached["sk"], cached["cookie_str"]
        
    session = requests.Session()
    try:
        with open(cookie_file, 'r', encoding='utf-8') as f:
            cookie_dict = json.load(f)
            session.cookies.update(cookie_dict)
            
        sk = get_session_key_via_api(session, f"外部同步卡槽{slot_idx+1}") or ""
        
        if sk:
            cookie_str = "; ".join([f"{k}={v}" for k, v in cookie_dict.items()])
            cookie_cache[cookie_file] = {"sk": sk, "cookie_str": cookie_str, "mtime": current_mtime}
            return sk, cookie_str
        else:
            if os.path.exists(cookie_file): os.remove(cookie_file)
            cookie_cache.pop(cookie_file, None)
            logger.warning(f"❌ [外部凭证] 卡槽 {slot_idx+1} Cookie 无效已被天翼云拒绝，已清理等待更新！")
            return "", ""
    except Exception as e: 
        logger.error(f"❌ [外部凭证] 读取异常: {e}")
        return "", ""

def save_config(cfg):
    cfg_path = get_db_path()
    with open(cfg_path, 'w', encoding='utf-8') as f: json.dump(cfg, f, ensure_ascii=False, indent=4)

def read_config():
    cfg_path = get_db_path()
    cfg = DEFAULT_CONFIG.copy()
    try:
        if os.path.exists(cfg_path):
            with open(cfg_path, 'r', encoding='utf-8') as f: cfg.update(json.load(f))
    except: pass
    return cfg

def is_189_auth_error(err_or_msg):
    """精准识别天翼云真正的鉴权/凭证失效，过滤掉报错里自带的 sessionKey=.../requestId=... 上下文参数，杜绝误判重登"""
    s = str(err_or_msg or "")
    low = s.lower()
    if "auth_fail" in low:
        return True
    # 剥离天翼云业务报错里常附带的追踪字段（如 sessionKey=xxx, requestId=xxx, parentId=xxx）
    cleaned = re.sub(r'(?:sessionkey|requestid|parentid|fileid|familyid)\s*=\s*[^,\s;}"\']+', '', low)
    auth_keywords = (
        "invalidsession", "invalid session", "session invalid", "session expired",
        "session timeout", "session is null", "no session", "sessionkey is invalid",
        "session失效", "会话失效", "会话过期",
        "notlogin", "not login", "unlogin", "userinvalidopen", "未登录",
        "privatekey", "check ip error", "cookiesip"
    )
    if any(k in cleaned for k in auth_keywords):
        return True
    if re.search(r'(?:res_code|code)["\']?\s*[:=]\s*["\']?111\b', cleaned):
        return True
    return False

def is_189_ip_mismatch_error(err_or_msg):
    low = str(err_or_msg or "").lower()
    return ("check ip error" in low) or ("cookiesip" in low)

def _calc_rsa_expire_ts(res):
    now = time.time()
    try:
        exp = float(res.get('expire', 0))
        if exp > 1e12:
            exp /= 1000.0
        if exp > now + 180:
            return exp - 120
    except Exception:
        pass
    return now + 1800

def _clear_slot_cooldown_and_rsa(slot_idx):
    with _189_cooldown_lock:
        _189_login_cooldown.pop(slot_idx, None)
    try:
        if 'family_client' in globals(): family_client.rsa_keys.clear()
    except: pass
    try:
        if 'personal_client' in globals(): personal_client.rsa_keys.clear()
    except: pass

def refresh_account_logic(slot_idx, cfg, force_relogin=False):
    if slot_idx < len(cfg.get('accounts', [])):
        acc = cfg['accounts'][slot_idx]
        user, pwd = acc.get('username'), acc.get('password')
        old_sk = (acc.get('session_key') or '').strip()
        saved_cookie = (acc.get('cookie') or '').strip()

        # 1. 优先尝试外部 cookies_X.json（卡槽 4 兼容原 cookies.json）
        ext_candidates = [os.path.join(DB_DIR, f"cookies_{slot_idx+1}.json")]
        if slot_idx == 3:
            ext_candidates.append(os.path.join(DB_DIR, "cookies.json"))
        ext_file = next((p for p in ext_candidates if os.path.exists(p)), None)
        if ext_file and not pwd:
            logger.info(f"[自愈启动] 卡槽 {slot_idx+1} 尝试从外部 Cookie 文件读取...")
            if force_relogin:
                cookie_cache.pop(ext_file, None)
            sk, cookie = get_auto189_credentials(slot_idx)
            if sk and cookie and not (force_relogin and old_sk and sk == old_sk):
                acc['session_key'] = sk
                acc['cookie'] = cookie
                save_config(cfg)
                _clear_slot_cooldown_and_rsa(slot_idx)
                logger.info(f"[自愈成功] 卡槽 {slot_idx+1} 满血复活！")
                send_push("✅ 外部凭证自愈成功", f"卡槽 {slot_idx+1} 成功从外部读取到最新 Cookie 凭证！")
                return sk, cookie
            else:
                if force_relogin and os.path.exists(ext_file):
                    try: os.remove(ext_file)
                    except: pass
                    cookie_cache.pop(ext_file, None)
                    logger.warning(f"🌐 [IP变更清理] 卡槽 {slot_idx+1} 外部 Cookie 绑定旧 IP，已自动粉碎等待外部脚本按新 IP 重建！")
                else:
                    logger.error(f"[自愈失败] 卡槽 {slot_idx+1} 外部 Cookie 提取失败！")
                send_push("❌ 外部凭证自愈失败", f"卡槽 {slot_idx+1} 外部 Cookie 提取失败或因宽带换 IP 失效，等待重建！")
                return None, None

        # 1.5 仅在非 IP 变更报错时，才尝试用已存长效 Cookie 免密换取新 SESSION_KEY；若返回与刚报错相同的旧 Key，必须继续走账号重登
        if saved_cookie and not force_relogin:
            logger.info(f"[自愈启动] 卡槽 {slot_idx+1} 优先尝试用已存长效 Cookie 免密刷新 SESSION_KEY...")
            new_sk, new_cookie = validate_189_cookie_and_get_sk(saved_cookie, f"卡槽{slot_idx+1}Cookie续期")
            if new_sk and new_cookie:
                if not old_sk or new_sk != old_sk:
                    acc['session_key'] = new_sk
                    acc['cookie'] = new_cookie
                    save_config(cfg)
                    _clear_slot_cooldown_and_rsa(slot_idx)
                    logger.info(f"✅ [自愈成功] 卡槽 {slot_idx+1} 通过长效 Cookie 免密换取新 SESSION_KEY (尾号 {new_sk[-4:]})！")
                    return new_sk, new_cookie
                else:
                    logger.warning(f"⚠️ [续期无效] 卡槽 {slot_idx+1} 长效 Cookie 仍返回已报错的旧 SESSION_KEY (尾号 {new_sk[-4:]})，跳过原地续期，改走账号密码重登...")
            else:
                logger.warning(f"⚠️ [Cookie失效] 卡槽 {slot_idx+1} 已存长效 Cookie 确实已过期，准备回退账号密码重登...")
        elif force_relogin:
            logger.warning(f"🌐 [IP变更重登] 卡槽 {slot_idx+1} 检测到宽带换 IP（check ip error），跳过旧 Cookie 续期，直接执行账号密码重登...")

        # 1.8 若存有长效 SSON 根凭证（即使宽带换 IP），优先尝试 SSON 静默换新，免触密码风控
        saved_sson = (acc.get('sson') or '').strip()
        if saved_sson:
            logger.info(f"[自愈启动] 卡槽 {slot_idx+1} 尝试使用 SSON 根凭证静默换新 Cookie/SESSION_KEY...")
            s_sk, s_ck, s_sson = refresh_189_via_sson(saved_sson, f"卡槽{slot_idx+1}SSON续期")
            if s_sk and s_ck and not (force_relogin and old_sk and s_sk == old_sk):
                acc['session_key'] = s_sk
                acc['cookie'] = s_ck
                if s_sson:
                    acc['sson'] = s_sson
                save_config(cfg)
                _clear_slot_cooldown_and_rsa(slot_idx)
                logger.info(f"✅ [自愈成功] 卡槽 {slot_idx+1} 通过 SSON 静默换新成功 (尾号 {s_sk[-4:]})！")
                return s_sk, s_ck

        # 2. 若长效 Cookie 也失效且配置了账号密码，先检查风控冷却锁，防止高频重登把号锁死
        if user and pwd:
            now_ts = time.time()
            with _189_cooldown_lock:
                cd_info = _189_login_cooldown.get(slot_idx)
                if cd_info and now_ts < cd_info['until']:
                    rem_min = max(1, int((cd_info['until'] - now_ts) // 60))
                    if now_ts - cd_info.get('last_log', 0) > 120:
                        cd_info['last_log'] = now_ts
                        logger.warning(f"🧊 [风控冷却] 卡槽 {slot_idx+1} 因「{cd_info['reason']}」冷却中（剩约 {rem_min} 分钟），已跳过密码重登！请去后台点击【📱扫码登录】或【🍪手动Cookie】立即恢复。")
                    return None, None

            logger.info(f"[自愈启动] 卡槽 {slot_idx+1} 开始账号重登...")
            send_push("🔄 双轨自愈启动", f"检测到卡槽 {slot_idx+1} 凭证失效，正在执行自动重登...")
            try:
                auth = Cloud189AuthEngine()
                sk, cookie = auth.do_login_and_get_key(user, pwd, f"卡槽{slot_idx+1}")
                if sk and cookie:
                    acc['session_key'] = sk
                    acc['cookie'] = cookie
                    if getattr(auth, 'last_sson', ''):
                        acc['sson'] = auth.last_sson
                    save_config(cfg)
                    _clear_slot_cooldown_and_rsa(slot_idx)
                    logger.info(f"[自愈成功] 卡槽 {slot_idx+1} 满血复活！")
                    send_push("✅ 自愈成功", f"统一卡槽 {slot_idx+1} 账号重登成功，双轨满血复活！")
                    return sk, cookie
            except Exception as e:
                err_msg = str(e)
                logger.error(f"[自愈失败] 卡槽 {slot_idx+1}: {err_msg}")
                is_risk_block = any(k in err_msg.lower() for k in ("验证码", "上限", "频繁", "锁定", "captcha", "limit"))
                cool_sec = 3600 if is_risk_block else 300
                with _189_cooldown_lock:
                    _189_login_cooldown[slot_idx] = {'until': time.time() + cool_sec, 'reason': err_msg[:40], 'last_log': time.time()}
                if is_risk_block:
                    logger.warning(f"🛡️ [熔断保护] 卡槽 {slot_idx+1} 触发天翼风控（{err_msg}），已冻结密码重登 60 分钟！请前往后台点击【📱扫码登录】绕过验证。")
                    send_push("🛡️ 触发天翼登录风控", f"卡槽 {slot_idx+1} 报错：{err_msg}<br>已自动熔断冷却 60 分钟防止封锁，请打开后台使用【📱扫码登录】或【🍪手动Cookie】恢复！")
                else:
                    send_push("❌ 自愈失败", f"统一卡槽 {slot_idx+1} 自动重登失败: {err_msg}")
    return None, None

# ==========================================
# 🧹 全量清空逻辑
# ==========================================
def force_clear_all_worker():
    logger.info("[全量清理] 🧹 开始彻底横扫 189 四核矩阵（临时目录 + 回收站双清）...")
    cfg = read_config()
    with cache_lock:
        upload_cache.clear()
        md5_play_meta.clear()

    for i, acc in enumerate(cfg.get('accounts', [])):
        fam_id = (acc.get('family_id') or '').strip()
        fold_id = (acc.get('family_folder_id') or '').strip()
        per_id = (acc.get('personal_folder_id') or '').strip()
        sk = (acc.get('session_key') or '').strip()
        cookie = (acc.get('cookie') or '').strip()

        # 跳过完全未配置的空卡槽
        has_cfg = bool(
            fam_id or fold_id or per_id or acc.get('username') or sk
            or (i == 3 and os.path.exists(os.path.join(DB_DIR, "cookies.json")))
        )
        if not has_cfg:
            continue

        if not sk or not cookie:
            new_sk, new_cookie = refresh_account_logic(i, cfg)
            sk = new_sk or sk
            cookie = new_cookie or cookie

        # === 1. 家庭云：清空临时目录 + 无论目录是否为空都强制清空回收站 ===
        if sk and fam_id:
            fam_del = 0
            try:
                if fold_id:
                    for _ in range(5):  # 兼容超过 60 个残留文件的分页清理
                        items = family_client.get_family_items(fam_id, fold_id, sk)
                        if not items:
                            break
                        batch_del = sum(1 for item in items if family_client.delete_item(fam_id, item['fileId'], sk))
                        fam_del += batch_del
                        if batch_del == 0 or len(items) < 60:
                            break
                    if fam_del > 0:
                        time.sleep(2)  # 等云端落入回收站后再彻底粉碎

                rec_ok = family_client.empty_family_recycle(fam_id, sk)
                if rec_ok:
                    logger.info(f"[全量清理] ✅ 卡槽 {i+1}(家庭云): 清理临时文件 {fam_del} 个，回收站已强制清空！")
                else:
                    logger.warning(f"[全量清理] ⚠️ 卡槽 {i+1}(家庭云): 已删临时文件 {fam_del} 个，但清空回收站未返回成功。")
            except Exception as e:
                logger.warning(f"[全量清理] ❌ 卡槽 {i+1}(家庭云) 清理异常: {e}")

        # === 2. 个人云：只要有登录凭证，先清临时目录(如已配)，再强制清空回收站 ===
        if sk and cookie:
            per_del = 0
            try:
                if per_id:
                    items = personal_client.get_personal_items(per_id, cookie)
                    per_del = sum(1 for item in items if personal_client.delete_item(item['fileId'], cookie))
                    if per_del > 0:
                        time.sleep(2)

                rec_ok = personal_client.empty_personal_recycle(sk, cookie)
                if rec_ok:
                    logger.info(f"[全量清理] ✅ 卡槽 {i+1}(个人云): 清理临时文件 {per_del} 个，回收站已强制清空！")
                else:
                    logger.warning(f"[全量清理] ⚠️ 卡槽 {i+1}(个人云): 已删临时文件 {per_del} 个，但清空回收站未返回成功。")
            except Exception as e:
                logger.warning(f"[全量清理] ❌ 卡槽 {i+1}(个人云) 清理异常: {e}")

    logger.info("[清理完毕] 💥 189 全区临时目录与回收站清理作业圆满完成！")

@app_main.route('/api/clear_all', methods=['POST'])
def api_clear_all():
    threading.Thread(target=force_clear_all_worker, daemon=True).start()
    return "✅ 清空指令下发成功", 200

@app_main.route('/api/clear_139', methods=['POST'])
def api_clear_139():
    threading.Thread(target=cloud139_native.empty_recycle_bin, daemon=True).start()
    return "✅ 139清空指令下发成功", 200

@app_main.route('/api/checkin_139', methods=['POST'])
def api_checkin_139():
    threading.Thread(target=cloud139_native.checkin_all_slots, args=(True,), daemon=True).start()
    return "✅ 139双号签到指令已下发", 200

@app_main.route('/api/189_qr/start', methods=['POST'])
def api_189_qr_start():
    try:
        data = request.json or {}
        slot_idx = int(data.get('slot', 0))
        if slot_idx < 0 or slot_idx > 3:
            return jsonify({"code": 400, "msg": "无效卡槽编号"}), 400

        sess = requests.Session()
        sess.headers = {
            'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36',
            'Accept': 'application/json;charset=UTF-8'
        }
        rsp = sess.get('https://cloud.189.cn/api/portal/loginUrl.action?redirectURL=https://cloud.189.cn/web/redirect.html?returnURL=/main.action', timeout=15)
        query = urllib.parse.parse_qs(urllib.parse.urlparse(rsp.url).query)
        lt = query.get('lt', [''])[0]
        req_id = query.get('reqId', [''])[0]
        app_id = query.get('appId', ['cloud'])[0] or 'cloud'
        if not lt or not req_id:
            return jsonify({"code": 500, "msg": "获取天翼登录会话参数(lt/reqId)失败"}), 500

        conf_headers = {
            'Origin': 'https://open.e.189.cn',
            'Referer': rsp.url or 'https://open.e.189.cn/',
            'X-Requested-With': 'XMLHttpRequest',
            'lt': lt,
            'REQID': req_id
        }
        conf_res = sess.post('https://open.e.189.cn/api/logbox/oauth2/appConf.do', data={'version': '2.0', 'appKey': 'cloud'}, headers=conf_headers, timeout=15).json()
        conf_data = conf_res.get('data') or {}
        return_url = conf_data.get('returnUrl', '')
        param_id = conf_data.get('paramId', '')
        client_type = str(conf_data.get('clientType') or '1')
        mail_suffix = conf_data.get('mailSuffix') or '@189.cn'
        if not return_url or not param_id:
            logger.warning(f"⚠️ [扫码登录] appConf.do 未返回完整参数: {conf_res}")
            return jsonify({"code": 500, "msg": f"获取登录配置失败(returnUrl/paramId为空): {str(conf_res)[:100]}"}), 500

        uuid_res = sess.post('https://open.e.189.cn/api/logbox/oauth2/getUUID.do', data={'appId': 'cloud'}, headers=conf_headers, timeout=15).json()
        qr_uuid = uuid_res.get('uuid', '')
        encry_uuid = uuid_res.get('encryuuid', '')
        encode_uuid = uuid_res.get('encodeuuid', '') or urllib.parse.quote(qr_uuid, safe='')
        if not qr_uuid or not encry_uuid:
            return jsonify({"code": 500, "msg": f"获取二维码 UUID 失败: {uuid_res}"}), 500

        # encodeuuid 已是官方 URL 编码后的值，绝不能再 quote 二次编码，否则 App 扫码无法识别为原生登录码
        img_url = f"https://open.e.189.cn/api/logbox/oauth2/image.do?reqId={urllib.parse.quote(req_id, safe='')}&uuid={encode_uuid}"
        img_resp = sess.get(img_url, headers={'Referer': rsp.url or 'https://open.e.189.cn/'}, timeout=15)
        if img_resp.status_code != 200 or not img_resp.content:
            return jsonify({"code": 500, "msg": f"拉取二维码图片失败 (HTTP {img_resp.status_code})"}), 500

        img_b64 = "data:image/png;base64," + base64.b64encode(img_resp.content).decode('utf-8')
        qr_token = str(uuid.uuid4())
        now_ts = time.time()
        with _189_qr_lock:
            for k in list(_189_qr_sessions.keys()):
                if now_ts - _189_qr_sessions[k]['created'] > 300:
                    del _189_qr_sessions[k]
            _189_qr_sessions[qr_token] = {
                'slot': slot_idx,
                'session': sess,
                'referer': rsp.url or 'https://open.e.189.cn/',
                'lt': lt,
                'req_id': req_id,
                'app_id': app_id,
                'client_type': client_type,
                'mail_suffix': mail_suffix,
                'return_url': return_url,
                'param_id': param_id,
                'uuid': qr_uuid,
                'encryuuid': encry_uuid,
                'created': now_ts
            }
        logger.info(f"[扫码登录] 已为卡槽 {slot_idx+1} 生成天翼云盘登录二维码 (clientType={client_type})，等待手机扫描...")
        return jsonify({"code": 200, "token": qr_token, "qr_img": img_b64}), 200
    except Exception as e:
        logger.error(f"[扫码登录] 生成二维码异常: {e}")
        return jsonify({"code": 500, "msg": str(e)}), 500

@app_main.route('/api/189_qr/poll', methods=['POST'])
def api_189_qr_poll():
    try:
        data = request.json or {}
        qr_token = str(data.get('token', '')).strip()
        with _189_qr_lock:
            st = _189_qr_sessions.get(qr_token)
        if not st:
            return jsonify({"code": 404, "status": "expired", "msg": "二维码会话已过期，请重新获取"}), 200

        sess = st['session']
        slot_idx = st['slot']
        poll_headers = {
            'Origin': 'https://open.e.189.cn',
            'Referer': st.get('referer', 'https://open.e.189.cn/'),
            'X-Requested-With': 'XMLHttpRequest',
            'lt': st['lt'],
            'REQID': st['req_id']
        }
        now_ms = str(int(time.time() * 1000))
        poll_data = {
            'appId': 'cloud',
            'encryuuid': st['encryuuid'],
            'date': time.strftime('%Y-%m-%d%H:%M:%S') + now_ms[-2:],
            'uuid': st['uuid'],
            'returnUrl': st['return_url'],
            'clientType': st.get('client_type', '1'),
            'timeStamp': now_ms,
            'cb_SaveName': '0',
            'isOauth2': 'true',
            'state': '',
            'paramId': st['param_id']
        }
        res = sess.post('https://open.e.189.cn/api/logbox/oauth2/qrcodeLoginState.do', data=poll_data, headers=poll_headers, timeout=15).json()
        raw_status = res.get('status')
        try:
            status_code = int(raw_status) if raw_status is not None else None
        except Exception:
            status_code = raw_status

        if status_code == -106:
            return jsonify({"code": 200, "status": "waiting", "msg": "请打开手机天翼云盘 App 扫描二维码..."}), 200
        elif status_code == -11002:
            return jsonify({"code": 200, "status": "scanned", "msg": "📱 已扫码，请在手机上点击【确认登录】..."}), 200
        elif status_code == 0 and res.get('redirectUrl'):
            sess.get(res['redirectUrl'], timeout=15)
            sk = get_session_key_via_api(sess, f"卡槽{slot_idx+1}扫码")
            if not sk:
                return jsonify({"code": 500, "status": "error", "msg": "扫码完成但未提取到 sessionKey，请重试"}), 200
            cookie_map = {}
            sson_val = ""
            for c in sess.cookies:
                if c.name == 'SSON' and c.value:
                    sson_val = c.value
                if 'cloud.189.cn' in (c.domain or '') or c.name not in cookie_map:
                    cookie_map[c.name] = c.value
            cookie_str = "; ".join([f"{k}={v}" for k, v in cookie_map.items()])

            cfg = read_config()
            while len(cfg.get('accounts', [])) < 4:
                cfg.setdefault('accounts', []).append({})
            cfg['accounts'][slot_idx]['session_key'] = sk
            cfg['accounts'][slot_idx]['cookie'] = cookie_str
            if sson_val:
                cfg['accounts'][slot_idx]['sson'] = sson_val
            save_config(cfg)
            _clear_slot_cooldown_and_rsa(slot_idx)
            with _189_qr_lock:
                _189_qr_sessions.pop(qr_token, None)

            logger.info(f"✅ [扫码登录] 卡槽 {slot_idx+1} 扫码授权成功！(尾号 {sk[-4:]})，风控冷却已解除！")
            return jsonify({"code": 200, "status": "success", "msg": f"卡槽 {slot_idx+1} 登录成功 (尾号 {sk[-4:]})！"}), 200
        else:
            logger.warning(f"⚠️ [扫码登录] 状态轮询异常返回: {res} | 检查参数: returnUrl={bool(st.get('return_url'))}, paramId={bool(st.get('param_id'))}, uuid={bool(st.get('uuid'))}, encryuuid={bool(st.get('encryuuid'))}, clientType={st.get('client_type')}")
            with _189_qr_lock:
                _189_qr_sessions.pop(qr_token, None)
            detail = res.get('msg') or str(res)[:100]
            return jsonify({"code": 200, "status": "expired", "msg": f"二维码已失效或异常 (status={status_code} | {detail})，请重新获取"}), 200
    except Exception as e:
        return jsonify({"code": 500, "status": "error", "msg": str(e)}), 200

@app_main.route('/api/189_cookie', methods=['POST'])
def api_189_import_cookie():
    try:
        data = request.json or {}
        slot_idx = int(data.get('slot', 0))
        raw_cookie = str(data.get('cookie', '')).strip()
        if slot_idx < 0 or slot_idx > 3:
            return jsonify({"code": 400, "msg": "无效卡槽编号"}), 400
        if not raw_cookie:
            return jsonify({"code": 400, "msg": "Cookie 不能为空"}), 400

        sk, cookie_str = validate_189_cookie_and_get_sk(raw_cookie, f"卡槽{slot_idx+1}手动Cookie")
        if not sk:
            return jsonify({"code": 400, "msg": "Cookie 无效或已过期，无法从天翼云提取 sessionKey"}), 400

        cfg = read_config()
        while len(cfg.get('accounts', [])) < 4:
            cfg.setdefault('accounts', []).append({})
        cfg['accounts'][slot_idx]['session_key'] = sk
        cfg['accounts'][slot_idx]['cookie'] = cookie_str
        save_config(cfg)
        _clear_slot_cooldown_and_rsa(slot_idx)
        logger.info(f"✅ [手动Cookie] 卡槽 {slot_idx+1} 导入成功！(尾号 {sk[-4:]})，风控冷却已解除！")
        return jsonify({"code": 200, "msg": f"卡槽 {slot_idx+1} 凭证已生效 (尾号 {sk[-4:]})！"}), 200
    except Exception as e:
        return jsonify({"code": 500, "msg": str(e)}), 500

def _probe_189_single(f_md5, s_md5, f_size, f_name, verbose_log=True):
    """核心无痕探测：仅查 checkTransSecond，不落盘、不占空间、不耗视频流量。返回 (ok, exists, slot, channel, err_msg)"""
    cfg = read_config()
    last_err = "无可用天翼卡槽"
    for c_type in ('family', 'personal'):
        for i, acc in enumerate(cfg.get('accounts', [])):
            fam_id, fam_fd = (acc.get('family_id') or '').strip(), (acc.get('family_folder_id') or '').strip()
            per_fd = (acc.get('personal_folder_id') or '').strip()
            if c_type == 'family' and not (fam_id and fam_fd):
                continue
            if c_type == 'personal' and not per_fd:
                continue

            sk = (acc.get('session_key') or '').strip()
            cookie = (acc.get('cookie') or '').strip()
            if not sk or (c_type == 'personal' and not cookie):
                sk, cookie = refresh_account_logic(i, cfg)
                if not sk:
                    continue

            for retry in range(2):
                try:
                    if c_type == 'family':
                        exists = family_client.check_exists(fam_id, fam_fd, f_md5, f_size, s_md5, f_name, sk)
                    else:
                        exists = personal_client.check_exists_personal(per_fd, f_md5, f_size, s_md5, f_name, sk, cookie)
                    if verbose_log:
                        logger.info(f"[189无痕探测] 卡槽{i+1}({'家庭' if c_type=='family' else '个人'}) 探测 `{f_name}` -> {'✅ 全网已有(免传)' if exists else '❌ 全网无货(需硬传)'}")
                    return True, bool(exists), i + 1, c_type, ""
                except Exception as e:
                    last_err = str(e)
                    if retry == 0 and is_189_auth_error(last_err):
                        logger.warning(f"⚠️ [189无痕探测] 卡槽{i+1}({'家庭' if c_type=='family' else '个人'}) 触发凭证刷新，原报错: {last_err}")
                        sk, cookie = refresh_account_logic(i, cfg, force_relogin=is_189_ip_mismatch_error(last_err))
                        if sk:
                            continue
                    break
    return False, False, 0, "", last_err

def _health_check_189_single(f_md5, s_md5, f_size, f_name):
    """
    零流量深度防黑名单体检：
    initMultiUpload -> checkTransSecond -> commitMultiUploadFile -> 立即删除临时 fileId。
    - 全程仅 JSON 接口交互，0 视频下载流量；
    - 精准捕获天翼版权黑名单 (black list / security check) 与全网无货/掉种；
    返回: (status, msg, cleanup_target_tuple_or_None)
      status: 'ok' | 'blacklist' | 'dead' | 'error'
    """
    cfg = read_config()
    last_err = "无可用天翼卡槽"
    ext = os.path.splitext(str(f_name or ""))[1]
    if not ext or len(ext) > 6:
        ext = ".mkv"
    tmp_name = f"__chk189_{f_md5[:10]}_{int(time.time() * 1000) % 100000}{ext}"

    for c_type in ('family', 'personal'):
        for i, acc in enumerate(cfg.get('accounts', [])):
            fam_id, fam_fd = (acc.get('family_id') or '').strip(), (acc.get('family_folder_id') or '').strip()
            per_fd = (acc.get('personal_folder_id') or '').strip()
            if c_type == 'family' and not (fam_id and fam_fd):
                continue
            if c_type == 'personal' and not per_fd:
                continue

            sk = (acc.get('session_key') or '').strip()
            cookie = (acc.get('cookie') or '').strip()
            if not sk or (c_type == 'personal' and not cookie):
                sk, cookie = refresh_account_logic(i, cfg)
                if not sk:
                    continue

            ch_label = f"卡槽{i+1}({'家庭' if c_type == 'family' else '个人'})"
            for retry in range(2):
                try:
                    if c_type == 'family':
                        fid = family_client.rapid_upload(fam_id, fam_fd, f_md5, f_size, s_md5, tmp_name, sk)
                        if fid:
                            family_client.delete_item(fam_id, fid, sk)
                            return "ok", f"{ch_label} 秒传落盘通过(无黑名单)", ("family", i, fam_id, sk, "")
                    else:
                        fid = personal_client.rapid_upload_personal(per_fd, f_md5, f_size, s_md5, tmp_name, sk, cookie, skip_existing_check=True)
                        if fid:
                            personal_client.delete_item(fid, cookie)
                            return "ok", f"{ch_label} 秒传落盘通过(无黑名单)", ("personal", i, "", sk, cookie)
                except Exception as e:
                    err_str = str(e)
                    low = err_str.lower()
                    # 1. 精准命中天翼版权黑名单 / 安全拦截（commit 阶段触发）
                    if any(k in low for k in ("black list", "blacklist", "security check", "illegal", "sensitive", "违规", "版权", "封禁")):
                        return "blacklist", f"{ch_label} 版权黑名单拦截 ({err_str[:80]})", None
                    # 2. 全网秒传池已彻底无货 / 掉种
                    if "云端无此文件" in err_str or "filedataexists" in low or "nosuchfile" in low:
                        return "dead", f"{ch_label} 全网秒传池已无此文件(已掉种)", None
                    # 3. 鉴权失效自动刷新重试一次
                    if retry == 0 and is_189_auth_error(err_str):
                        logger.warning(f"⚠️ [189黑名单体检] {ch_label} 触发凭证刷新: {err_str}")
                        sk, cookie = refresh_account_logic(i, cfg, force_relogin=is_189_ip_mismatch_error(err_str))
                        if sk:
                            continue
                    # 4. 其他卡槽级异常（如单号限额/临时抖动）顺延切下一个卡槽
                    last_err = f"{ch_label}: {err_str}"
                    break
    return "error", f"所有卡槽检测异常 ({last_err[:100]})", None

def _async_empty_recycle_once(recycle_target):
    if not recycle_target:
        return
    def _worker():
        try:
            time.sleep(1.5)
            c_type, _, fam_id, sk, ck = recycle_target
            if c_type == 'family':
                family_client.empty_family_recycle(fam_id, sk)
            else:
                personal_client.empty_personal_recycle(sk, ck)
        except Exception:
            pass
    threading.Thread(target=_worker, daemon=True).start()

@app_main.route('/api/probe_189', methods=['POST'])
def api_probe_189():
    """零流量防黑名单探测：完整执行 init + checkTransSecond + commit 验黑名单，命中后即删临时文件并异步清回收站"""
    try:
        data = request.json or {}
        f_md5 = str(data.get('md5', '')).strip().upper()
        s_md5 = str(data.get('sliceMd5', '')).strip().upper()
        f_size = data.get('size')
        f_name = str(data.get('name', 'probe.mkv')).strip() or 'probe.mkv'

        if not f_md5 or not s_md5 or not f_size:
            return jsonify({"code": 400, "exists": False, "blacklisted": False, "msg": "缺少 md5 / sliceMd5 / size 参数"}), 400

        status, msg, recycle_target = _health_check_189_single(f_md5, s_md5, f_size, f_name)
        if status == "ok":
            _async_empty_recycle_once(recycle_target)
            logger.info(f"[189无痕探测] ✅ 探测 `{f_name}` -> 全网已有且无黑名单 ({msg})")
            return jsonify({"code": 200, "exists": True, "blacklisted": False, "status": "ok", "msg": msg}), 200
        elif status == "blacklist":
            logger.warning(f"[189无痕探测] 🚫 探测 `{f_name}` -> 命中版权黑名单，通知上传机自动洗码 ({msg})")
            return jsonify({"code": 200, "exists": False, "blacklisted": True, "status": "blacklist", "msg": msg}), 200
        elif status == "dead":
            logger.info(f"[189无痕探测] ❌ 探测 `{f_name}` -> 全网无货(需硬传)")
            return jsonify({"code": 200, "exists": False, "blacklisted": False, "status": "dead", "msg": msg}), 200
        return jsonify({"code": 500, "exists": False, "blacklisted": False, "status": "error", "msg": msg}), 500
    except Exception as e:
        return jsonify({"code": 500, "exists": False, "blacklisted": False, "status": "error", "msg": str(e)}), 500

# ==========================================
# 🔍 189 剧集 / 电影 CAS 有效性无痕体检 & 跨目录 MD5 核验联动删除
# ==========================================
health189_lock = threading.Lock()
HEALTH189_SOURCES = ('strm', 'cas', 'pool_strm', 'pool_cas')
HEALTH189_IDLE_TTL_SEC = 300
health189_state = {
    "running": False,
    "stop_flag": False,
    "source": "strm",
    "rel_dir": "",
    "total": 0,
    "checked": 0,
    "ok_count": 0,
    "dead_count": 0,
    "blacklist_count": 0,
    "error_count": 0,
    "skipped_count": 0,
    "current_file": "",
    "finished_at": 0.0,
    "items": []
}

def _reset_health189_state_unlocked():
    health189_state.update({
        "running": False,
        "stop_flag": False,
        "source": "strm",
        "rel_dir": "",
        "total": 0,
        "checked": 0,
        "ok_count": 0,
        "dead_count": 0,
        "blacklist_count": 0,
        "error_count": 0,
        "skipped_count": 0,
        "current_file": "",
        "finished_at": 0.0,
        "items": []
    })

def _natural_sort_key(s):
    return [int(t) if t.isdigit() else t.lower() for t in re.split(r'(\d+)', str(s))]

def _get_health189_root(cfg, source):
    if source == 'cas':
        return (cfg.get('local_cas_source_dir') or '').strip()
    if source == 'pool_strm':
        return (cfg.get('pool_strm_dir') or '/storage/emulated/0/Download/cas_strm_pool').strip()
    if source == 'pool_cas':
        return (cfg.get('pool_cas_dir') or '/storage/emulated/0/Download/189cas_pool').strip()
    return (cfg.get('local_strm_dir') or '').strip()

def _is_path_within(path, root):
    if not path or not root:
        return False
    try:
        rp = os.path.realpath(path)
        rr = os.path.realpath(root)
        return rp == rr or rp.startswith(rr + os.sep)
    except Exception:
        return False

def _extract_189_cas_from_file(abs_path):
    """从本地 .strm 或 .cas 文件中提取 189 特征码信息"""
    try:
        with open(abs_path, 'r', encoding='utf-8', errors='ignore') as f:
            content = f.read().strip()
    except Exception as e:
        return None, f"读取文件失败: {e}"

    if not content:
        return None, "文件内容为空"

    if abs_path.lower().endswith('.strm'):
        parsed = urllib.parse.urlparse(content)
        qs = urllib.parse.parse_qs(parsed.query)
        cas_list = qs.get('cas')
        if not cas_list or not cas_list[0].strip():
            return None, "非 189 CAS 播放链接（无 cas 参数）"
        cas_str = cas_list[0].strip()
    else:
        cas_str = content

    j = parse_cas_content(cas_str)
    if not j:
        return None, "CAS 密文解析失败"

    f_md5 = str(j.get('md5') or j.get('fileMd5') or j.get('fileMD5') or '').strip().upper()
    s_md5 = str(j.get('slice_md5') or j.get('sliceMd5') or j.get('sliceMD5') or '').strip().upper()
    f_size = j.get('size') or j.get('fileSize')
    f_name = str(j.get('name') or j.get('fileName') or os.path.basename(abs_path)).strip()

    if not f_md5 or not s_md5 or not f_size:
        return None, "缺少 md5 / sliceMd5 / size 字段"
    return {"md5": f_md5, "sliceMd5": s_md5, "size": f_size, "name": f_name}, ""

def _base_video_name_from_media_file(filename):
    """去掉 .strm / -189B.strm / .cas 后缀，还原原始视频文件名"""
    fn = os.path.basename(filename)
    low = fn.lower()
    if low.endswith('.strm'):
        fn = fn[:-5]
        if fn.lower().endswith('-189b'):
            fn = fn[:-5]
    elif low.endswith('.cas'):
        fn = fn[:-4]
    return fn

def _health189_worker(source, rel_dir, target_dir):
    ext = '.cas' if source in ('cas', 'pool_cas') else '.strm'
    all_files = []
    for root, dirs, files in os.walk(target_dir):
        dirs.sort(key=_natural_sort_key)
        for fn in sorted(files, key=_natural_sort_key):
            if fn.lower().endswith(ext):
                all_files.append(os.path.join(root, fn))

    with health189_lock:
        health189_state["total"] = len(all_files)
        health189_state["checked"] = 0
        health189_state["ok_count"] = 0
        health189_state["dead_count"] = 0
        health189_state["blacklist_count"] = 0
        health189_state["error_count"] = 0
        health189_state["skipped_count"] = 0
        health189_state["items"] = []

    logger.info(f"[189无痕体检] 🔍 启动防黑名单体检: `{rel_dir}` (来源: {source.upper()} | 共 {len(all_files)} 个文件)")
    touched_recycles = {}  # {(c_type, slot_idx): (fam_id, sk, cookie)}

    try:
        for idx, abs_path in enumerate(all_files):
            with health189_lock:
                if health189_state["stop_flag"]:
                    logger.info(f"[189无痕体检] ⏹️ 收到停止指令，已中止体检 ({idx}/{len(all_files)})")
                    break
                health189_state["current_file"] = os.path.basename(abs_path)

            rel_file = os.path.relpath(abs_path, target_dir).replace('\\', '/')
            meta, parse_err = _extract_189_cas_from_file(abs_path)
            if not meta:
                item = {
                    "file": os.path.basename(abs_path),
                    "rel_path": rel_file,
                    "abs_path": abs_path,
                    "md5": "",
                    "size": 0,
                    "status": "skipped",
                    "msg": parse_err,
                    "deleted": False
                }
                with health189_lock:
                    health189_state["checked"] += 1
                    health189_state["skipped_count"] += 1
                    health189_state["items"].append(item)
                continue

            status, msg, recycle_target = _health_check_189_single(
                meta["md5"], meta["sliceMd5"], meta["size"], meta["name"]
            )
            if recycle_target:
                c_type, s_idx, fam_id, sk, ck = recycle_target
                touched_recycles[(c_type, s_idx)] = (fam_id, sk, ck)

            item = {
                "file": os.path.basename(abs_path),
                "rel_path": rel_file,
                "abs_path": abs_path,
                "md5": meta["md5"],
                "size": meta["size"],
                "size_str": format_size(meta["size"]),
                "status": status,
                "msg": msg,
                "deleted": False
            }
            with health189_lock:
                health189_state["checked"] += 1
                if status == "ok":
                    health189_state["ok_count"] += 1
                elif status == "blacklist":
                    health189_state["blacklist_count"] += 1
                    health189_state["dead_count"] += 1
                elif status == "dead":
                    health189_state["dead_count"] += 1
                else:
                    health189_state["error_count"] += 1
                health189_state["items"].append(item)

            if status == "blacklist":
                logger.warning(f"[189无痕体检] 🚫 发现黑名单拦截: `{rel_file}` (MD5: {meta['md5'][:8]})")
            elif status == "dead":
                logger.warning(f"[189无痕体检] ❌ 发现失效掉种: `{rel_file}` (MD5: {meta['md5'][:8]})")

            # 防风控限速：每集间隔 0.8 秒
            for _ in range(8):
                with health189_lock:
                    if health189_state["stop_flag"]:
                        break
                time.sleep(0.1)
    finally:
        # 体检完毕统一清空本次触碰过的卡槽回收站，确保零残留
        if touched_recycles:
            time.sleep(1.5)
            for (c_type, s_idx), (fam_id, sk, ck) in touched_recycles.items():
                try:
                    if c_type == 'family':
                        family_client.empty_family_recycle(fam_id, sk)
                    else:
                        personal_client.empty_personal_recycle(sk, ck)
                except Exception:
                    pass
            logger.info(f"[189无痕体检] ♻️ 已自动清空本次体检涉及的 {len(touched_recycles)} 个卡槽回收站，零空间残留。")

        with health189_lock:
            health189_state["running"] = False
            health189_state["current_file"] = ""
            health189_state["finished_at"] = time.time()
            st = dict(health189_state)
        logger.info(
            f"[189无痕体检] ✅ 体检完成 `{rel_dir}` -> 共 {st['checked']}/{st['total']} | "
            f"存活: {st['ok_count']} | 失效/黑名单: {st['dead_count']} (黑名单: {st.get('blacklist_count', 0)}) | 异常: {st['error_count']}"
        )

@app_main.route('/api/health189/search', methods=['GET'])
def api_health189_search():
    source = request.args.get('source', 'strm').strip().lower()
    if source not in HEALTH189_SOURCES:
        source = 'strm'
    q = request.args.get('q', '').strip().lower()
    cfg = read_config()
    root_dir = _get_health189_root(cfg, source)
    if not root_dir or not os.path.isdir(root_dir):
        return jsonify({"code": 400, "msg": f"配置的目录不存在: {root_dir}"}), 400

    ext = '.cas' if source in ('cas', 'pool_cas') else '.strm'
    dir_counts = {}
    # 一次遍历统计每个目录（含子目录）下的目标文件总数
    for cur_root, dirs, files in os.walk(root_dir):
        direct_cnt = sum(1 for fn in files if fn.lower().endswith(ext))
        rel = os.path.relpath(cur_root, root_dir).replace('\\', '/')
        if rel == '.':
            continue
        if direct_cnt > 0:
            parts = rel.split('/')
            for d_idx in range(1, len(parts) + 1):
                anc = '/'.join(parts[:d_idx])
                dir_counts[anc] = dir_counts.get(anc, 0) + direct_cnt

    matched = []
    for rel_dir, cnt in dir_counts.items():
        if q:
            if q in rel_dir.lower():
                matched.append({"rel_dir": rel_dir, "count": cnt})
        else:
            # 无关键词时默认列出层级 2~3 的剧集/电影目录，避免把整个顶层大类刷屏
            depth = rel_dir.count('/') + 1
            if 2 <= depth <= 3:
                matched.append({"rel_dir": rel_dir, "count": cnt})

    matched.sort(key=lambda x: (x["rel_dir"].count('/'), _natural_sort_key(x["rel_dir"])))
    return jsonify({"code": 200, "root": root_dir, "data": matched[:80]}), 200

@app_main.route('/api/health189/start', methods=['POST'])
def api_health189_start():
    data = request.json or {}
    source = str(data.get('source', 'strm')).strip().lower()
    if source not in HEALTH189_SOURCES:
        source = 'strm'
    rel_dir = str(data.get('rel_dir', '')).strip().lstrip('/\\')
    if not rel_dir:
        return jsonify({"code": 400, "msg": "请先选择要体检的剧集/电影目录"}), 400

    cfg = read_config()
    root_dir = _get_health189_root(cfg, source)
    target_dir = os.path.join(root_dir, rel_dir)
    if not _is_path_within(target_dir, root_dir) or not os.path.isdir(target_dir):
        return jsonify({"code": 400, "msg": "目录无效或不存在"}), 400

    with health189_lock:
        if health189_state["running"]:
            return jsonify({"code": 409, "msg": "当前已有体检任务正在运行，请先等待完成或点击停止"}), 409
        health189_state.update({
            "running": True,
            "stop_flag": False,
            "source": source,
            "rel_dir": rel_dir,
            "total": 0,
            "checked": 0,
            "ok_count": 0,
            "dead_count": 0,
            "blacklist_count": 0,
            "error_count": 0,
            "skipped_count": 0,
            "current_file": "正在扫描目录...",
            "finished_at": 0.0,
            "items": []
        })

    threading.Thread(target=_health189_worker, args=(source, rel_dir, target_dir), daemon=True).start()
    return jsonify({"code": 200, "msg": "体检已启动"}), 200

@app_main.route('/api/health189/stop', methods=['POST'])
def api_health189_stop():
    with health189_lock:
        health189_state["stop_flag"] = True
    return jsonify({"code": 200, "msg": "已下发停止指令"}), 200

@app_main.route('/api/health189/clear', methods=['POST'])
def api_health189_clear():
    with health189_lock:
        if health189_state["running"]:
            return jsonify({"code": 409, "msg": "当前体检正在运行，请先点击停止后再清空记录"}), 409
        _reset_health189_state_unlocked()
    return jsonify({"code": 200, "msg": "体检记录已清空"}), 200

@app_main.route('/api/health189/status', methods=['GET'])
def api_health189_status():
    with health189_lock:
        finished_at = float(health189_state.get("finished_at") or 0.0)
        if (not health189_state["running"] and finished_at > 0
                and (time.time() - finished_at > HEALTH189_IDLE_TTL_SEC)):
            _reset_health189_state_unlocked()
        snapshot = {k: v for k, v in health189_state.items() if k != "stop_flag"}
        snapshot["items"] = list(health189_state["items"])
    return jsonify({"code": 200, "data": snapshot}), 200

@app_main.route('/api/health189/delete', methods=['POST'])
def api_health189_delete():
    """跨目录联动删除失效的本地 .strm（含模式A/B）与同 MD5 的本地 .cas，严格校验 MD5 防误删新洗码文件"""
    data = request.json or {}
    req_items = data.get("items") or []
    if not req_items:
        return jsonify({"code": 400, "msg": "未指定要删除的条目"}), 400

    cfg = read_config()
    dir_strm_a = (cfg.get('local_strm_dir') or '').strip()
    dir_strm_b = (cfg.get('local_strm_dir_native') or '').strip()
    dir_cas = (cfg.get('local_cas_source_dir') or '').strip()
    dir_pool_strm = (cfg.get('pool_strm_dir') or '/storage/emulated/0/Download/cas_strm_pool').strip()
    dir_pool_cas = (cfg.get('pool_cas_dir') or '/storage/emulated/0/Download/189cas_pool').strip()
    all_scan_specs = (
        (dir_strm_a, False),
        (dir_strm_b, False),
        (dir_cas, True),
        (dir_pool_strm, False),
        (dir_pool_cas, True),
    )
    allowed_roots = [d for d, _ in all_scan_specs if d and os.path.isdir(d)]

    # 预先建立待查文件名集合，一次遍历定位跨目录同名文件（兼容日期归档等不同目录架构）
    targets_by_base = {}  # {base_video_name: set(md5s)}
    valid_targets = []
    for it in req_items:
        abs_p = str(it.get("abs_path") or "").strip()
        md5_val = str(it.get("md5") or "").strip().upper()
        if not abs_p or not md5_val:
            continue
        if not any(_is_path_within(abs_p, r) for r in allowed_roots):
            continue
        base_v = _base_video_name_from_media_file(abs_p)
        if not base_v:
            continue
        valid_targets.append((abs_p, md5_val, base_v))
        targets_by_base.setdefault(base_v, set()).add(md5_val)

    if not valid_targets:
        return jsonify({"code": 400, "msg": "没有可安全删除的有效目标"}), 400

    del_strm_cnt = 0
    del_cas_cnt = 0
    skip_mismatch_cnt = 0
    deleted_abs_set = set()
    marked_source_paths = set()

    def _verify_and_remove(fpath, expected_md5s, is_cas_file):
        nonlocal del_strm_cnt, del_cas_cnt, skip_mismatch_cnt
        rp = os.path.realpath(fpath)
        if rp in deleted_abs_set or not os.path.isfile(fpath):
            return False
        meta, _ = _extract_189_cas_from_file(fpath)
        if not meta or meta["md5"] not in expected_md5s:
            skip_mismatch_cnt += 1
            return False
        try:
            os.remove(fpath)
            deleted_abs_set.add(rp)
            if is_cas_file:
                del_cas_cnt += 1
            else:
                del_strm_cnt += 1
            return True
        except Exception as e:
            logger.warning(f"[189联动清理] 删除失败 `{fpath}`: {e}")
            return False

    # 1. 先核验并删除点击的源文件本身
    for abs_p, md5_val, base_v in valid_targets:
        is_c = abs_p.lower().endswith('.cas')
        if _verify_and_remove(abs_p, {md5_val}, is_c):
            marked_source_paths.add(os.path.realpath(abs_p))
        elif not os.path.exists(abs_p):
            marked_source_paths.add(os.path.realpath(abs_p))

    # 2. 跨目录扫描 local_strm_dir、local_strm_dir_native、local_cas_source_dir 清理所有同文件名且同 MD5 的关联文件
    want_strm_names = {}
    want_cas_names = {}
    for base_v, md5_set in targets_by_base.items():
        want_strm_names[f"{base_v}.strm".lower()] = md5_set
        want_strm_names[f"{base_v}-189b.strm".lower()] = md5_set
        want_cas_names[f"{base_v}.cas".lower()] = md5_set

    seen_scan_roots = set()
    for scan_dir, is_cas_dir in all_scan_specs:
        if not scan_dir or not os.path.isdir(scan_dir):
            continue
        rp_scan = os.path.realpath(scan_dir)
        if (rp_scan, is_cas_dir) in seen_scan_roots:
            continue
        seen_scan_roots.add((rp_scan, is_cas_dir))
        want_map = want_cas_names if is_cas_dir else want_strm_names
        for cur_root, _, files in os.walk(scan_dir):
            for fn in files:
                md5_set = want_map.get(fn.lower())
                if md5_set:
                    _verify_and_remove(os.path.join(cur_root, fn), md5_set, is_cas_dir)

    # 3. 更新当前体检状态中的已删标记
    with health189_lock:
        for it in health189_state["items"]:
            if it.get("abs_path") and os.path.realpath(it["abs_path"]) in (deleted_abs_set | marked_source_paths):
                it["deleted"] = True

    if del_strm_cnt > 0:
        strm_parent_dirs = set()
        for rp_item in deleted_abs_set:
            if rp_item.lower().endswith('.strm'):
                strm_parent_dirs.add(os.path.dirname(rp_item))
        for d in sorted(strm_parent_dirs):
            schedule_emby_refresh(d, delay_sec=2.0, tag="189体检清理刷新")

    summary = f"已联动清理 STRM {del_strm_cnt} 个、本地 CAS {del_cas_cnt} 个"
    if skip_mismatch_cnt > 0:
        summary += f"（自动跳过 {skip_mismatch_cnt} 个 MD5 不一致文件）"
    logger.info(f"[189联动清理] 🗑️ {summary}")
    return jsonify({
        "code": 200,
        "msg": summary,
        "deleted_strm": del_strm_cnt,
        "deleted_cas": del_cas_cnt,
        "skipped_mismatch": skip_mismatch_cnt
    }), 200

@app_main.route('/api/internal/upload_config', methods=['GET'])
def api_internal_upload_config():
    """仅限局域网内部调用：向各上传节点统一分发上传模式开关与 189 卡槽凭证（不含明文账号密码）"""
    if not _is_lan_admin_request():
        return jsonify({"code": 403, "msg": "Forbidden: LAN only"}), 403
    cfg = read_config()
    slots = []
    for i, acc in enumerate(cfg.get('accounts', [])):
        slots.append({
            "slot": i + 1,
            "session_key": (acc.get('session_key') or '').strip(),
            "cookie": (acc.get('cookie') or '').strip(),
            "family_id": (acc.get('family_id') or '').strip(),
            "family_folder_id": (acc.get('family_folder_id') or '').strip(),
            "personal_folder_id": (acc.get('personal_folder_id') or '').strip(),
            "cas_folder_id": (acc.get('cas_folder_id') or '').strip(),
            "has_auth": bool((acc.get('username') and acc.get('password')) or acc.get('cookie') or i == 3 or os.path.exists(os.path.join(DB_DIR, f"cookies_{i+1}.json")))
        })
    try:
        threads_189 = max(1, min(16, int(cfg.get('upload_189_threads', 4))))
    except Exception:
        threads_189 = 4
    y139_strategy = (cfg.get("yun139_strategy") or "slot1").strip().lower()
    if y139_strategy not in ("slot1", "slot2"):
        y139_strategy = "slot1"
    y139_accounts = _build_139_upload_slots(cfg)
    primary_139 = None
    pref_order = [2, 1] if y139_strategy == "slot2" else [1, 2]
    for s_no in pref_order:
        cand = next((x for x in y139_accounts if x["slot"] == s_no and x.get("auth")), None)
        if cand:
            primary_139 = cand
            break
    if not primary_139 and y139_accounts:
        primary_139 = y139_accounts[0]
    return jsonify({
        "code": 200,
        "upload_189_mode": str(cfg.get('upload_189_mode', 'native')).strip().lower() or 'native',
        "upload_189_fallback_openlist": str(cfg.get('upload_189_fallback_openlist', 'true')).strip().lower() == 'true',
        "upload_189_threads": threads_189,
        "upload_139_mode": str(cfg.get('upload_139_mode', 'native')).strip().lower() or 'native',
        "upload_139_fallback_openlist": str(cfg.get('upload_139_fallback_openlist', 'true')).strip().lower() == 'true',
        "yun139_strategy": y139_strategy,
        "yun139_accounts": y139_accounts,
        "yun139_auth": (primary_139 or {}).get("auth", ""),
        "yun139_slot": int((primary_139 or {}).get("slot", 0) or 0),
        "yun139_temp_folder_id": (primary_139 or {}).get("temp_folder_id", ""),
        "yun139_cas_folder_id": (primary_139 or {}).get("cas_folder_id", ""),
        "yun139_has_cookie": bool((primary_139 or {}).get("has_cookie", False)),
        "accounts": slots
    }), 200

def _is_139_slot_configured(cfg, slot):
    suffix = "" if slot == 1 else "_2"
    return bool(
        (cfg.get(f"yun139_token{suffix}") or "").strip()
        or (cfg.get(f"yun139_mail_cookie{suffix}") or "").strip()
        or ((cfg.get(f"yun139_phone{suffix}") or "").strip() and (cfg.get(f"yun139_password{suffix}") or "").strip())
    )

def _build_139_upload_slots(cfg=None):
    """构建主服已配置的全部 139 上传卡槽列表（卡槽 1 与 卡槽 2），供分机双槽调度与容灾滑点"""
    cfg = cfg or read_config()
    slots_139 = []
    for slot in (1, 2):
        if not _is_139_slot_configured(cfg, slot):
            continue
        suffix = "" if slot == 1 else "_2"
        has_cookie = bool((cfg.get(f"yun139_mail_cookie{suffix}") or "").strip())
        temp_fd = (cfg.get("yun139_temp_folder_id" if slot == 1 else "yun139_temp_folder_id_2") or "").strip()
        cas_fd = (cfg.get("yun139_cas_folder_id" if slot == 1 else "yun139_cas_folder_id_2") or "").strip()
        auth_val = ""
        try:
            auth_val = (cloud139_native.ensure_auth(slot, force_refresh=False) or "").strip()
        except Exception as e:
            logger.warning(f"⚠️ [139分发] 卡槽 {slot} 暂未就绪 ({e})，仍保留槽位供分机按需刷新")
        slots_139.append({
            "slot": slot,
            "auth": auth_val,
            "temp_folder_id": temp_fd,
            "cas_folder_id": cas_fd,
            "has_cookie": has_cookie,
            "has_auth": True
        })
    return slots_139

def _resolve_139_upload_credentials(cfg=None, slot_override=0, force_refresh=False, strict_slot=False):
    cfg = cfg or read_config()
    strategy = (cfg.get("yun139_strategy") or "slot1").strip().lower()
    if slot_override in (1, 2):
        order = [slot_override] if strict_slot else [slot_override, 2 if slot_override == 1 else 1]
    else:
        order = [2, 1] if strategy == "slot2" else [1, 2]
    last_err = ""
    for slot in order:
        if not _is_139_slot_configured(cfg, slot):
            continue
        suffix = "" if slot == 1 else "_2"
        has_cookie = bool((cfg.get(f"yun139_mail_cookie{suffix}") or "").strip())
        temp_fd = (cfg.get("yun139_temp_folder_id" if slot == 1 else "yun139_temp_folder_id_2") or "").strip()
        cas_fd = (cfg.get("yun139_cas_folder_id" if slot == 1 else "yun139_cas_folder_id_2") or "").strip()
        try:
            auth = cloud139_native.ensure_auth(slot, force_refresh=force_refresh)
            if auth:
                return auth.strip(), slot, temp_fd, cas_fd, has_cookie, ""
        except Exception as e:
            last_err = f"卡槽{slot}: {e}"
            continue
    return "", 0, "", "", False, last_err or "主服未配置可用 139 凭证"

@app_main.route('/api/internal/refresh_139', methods=['POST'])
def api_internal_refresh_139():
    """仅限局域网内部调用：由主服务器统一刷新指定 139 卡槽凭证并分发给各上传节点，避免多机互踢"""
    if not _is_lan_admin_request():
        return jsonify({"code": 403, "msg": "Forbidden: LAN only"}), 403
    try:
        data = request.json or {}
        slot_num = int(data.get('slot', 0) or 0)
        if slot_num not in (0, 1, 2):
            slot_num = 0
        cfg = read_config()
        auth, used_slot, temp_fd, cas_fd, has_cookie, err_msg = _resolve_139_upload_credentials(
            cfg, slot_override=slot_num, force_refresh=True, strict_slot=(slot_num in (1, 2))
        )
        if auth:
            return jsonify({
                "code": 200,
                "slot": used_slot,
                "auth": auth,
                "temp_folder_id": temp_fd,
                "cas_folder_id": cas_fd,
                "has_cookie": has_cookie
            }), 200
        return jsonify({"code": 500, "msg": err_msg or "139 凭证刷新失败"}), 500
    except Exception as e:
        return jsonify({"code": 500, "msg": str(e)}), 500

@app_main.route('/api/139_refresh_native', methods=['POST'])
def api_139_refresh_native():
    """后台测试/立即续期按钮：纯原生刷新并校验 139 凭证（不依赖 OpenList）"""
    try:
        data = request.json or {}
        slot_num = int(data.get('slot', 1) or 1)
        if slot_num not in (1, 2):
            return jsonify({"code": 400, "msg": "无效卡槽编号"}), 400
        force_ref = bool(data.get('force', True))
        auth = cloud139_native.ensure_auth(slot_num, force_refresh=force_ref)
        host = cloud139_native.get_personal_host(auth)
        info = cloud139_native._parse_token_info(auth)
        exp_txt = ""
        if info and info[3] > 0:
            rem_days = max(0, int((info[3] - time.time()) // 86400))
            exp_txt = f" | 到期 {time.strftime('%Y-%m-%d %H:%M', time.localtime(info[3]))} (剩{rem_days}天)"
        return jsonify({
            "code": 200,
            "msg": f"卡槽 {slot_num} 原生鉴权与路由通过 (尾号 {auth[-6:]}{exp_txt})",
            "host": host
        }), 200
    except Exception as e:
        return jsonify({"code": 500, "msg": f"卡槽 {slot_num} 原生刷新失败: {e}"}), 500

@app_main.route('/api/internal/refresh_slot', methods=['POST'])
def api_internal_refresh_slot():
    """仅限局域网内部调用：由主服务器统一刷新指定 189 卡槽凭证，避免多机并发重登互踢"""
    if not _is_lan_admin_request():
        return jsonify({"code": 403, "msg": "Forbidden: LAN only"}), 403
    try:
        data = request.json or {}
        slot_num = int(data.get('slot', 0))
        force_relogin = bool(data.get('force_relogin', False))
        if slot_num < 1 or slot_num > 4:
            return jsonify({"code": 400, "msg": "无效卡槽编号"}), 400
        cfg = read_config()
        sk, cookie = refresh_account_logic(slot_num - 1, cfg, force_relogin=force_relogin)
        if sk:
            return jsonify({"code": 200, "slot": slot_num, "session_key": sk, "cookie": cookie or ""}), 200
        return jsonify({"code": 500, "msg": f"卡槽 {slot_num} 凭证刷新失败或处于风控冷却中"}), 500
    except Exception as e:
        return jsonify({"code": 500, "msg": str(e)}), 500

# ==========================================
# 🖥️ ADMIN 界面与配置路由
# ==========================================
@app_main.route('/admin/config', methods=['POST'])
def update_global_config():
    old_cfg = read_config()
    cfg = DEFAULT_CONFIG.copy()
    for k, v in old_cfg.items(): cfg[k] = v
    
    accounts = []
    for i in range(4):
        user = request.form.get(f'acc_user_{i}', '').strip()
        pwd = request.form.get(f'acc_pwd_{i}', '').strip()
        fam_id = request.form.get(f'acc_fam_id_{i}', '').strip()
        fam_fd = request.form.get(f'acc_fam_fd_{i}', '').strip()
        per_fd = request.form.get(f'acc_per_fd_{i}', '').strip()
        cas_fd = request.form.get(f'acc_cas_fd_{i}', '').strip()
        
        old_acc = old_cfg.get('accounts', [{},{},{},{}])[i] if i < len(old_cfg.get('accounts', [])) else {}
        sk, cookie, sson_v = old_acc.get('session_key', ''), old_acc.get('cookie', ''), old_acc.get('sson', '')
        
        if (user and user != old_acc.get('username', '')) or (pwd and pwd != old_acc.get('password', '')):
            sk, cookie, sson_v = "", "", ""

        accounts.append({
            "username": user, "password": pwd, "family_id": fam_id, 
            "family_folder_id": fam_fd, "personal_folder_id": per_fd,
            "cas_folder_id": cas_fd,
            "session_key": sk, "cookie": cookie, "sson": sson_v
        })
            
    cfg['accounts'] = accounts
    cfg['cloud_strategy'] = request.form.get('cloud_strategy', 'hash')
    cfg['mode_a_channel'] = request.form.get('mode_a_channel', 'mix_f2p')
    cfg['force_mode_b'] = request.form.get('force_mode_b', 'false') 
    cfg['tg_proxy'] = request.form.get('tg_proxy', '').strip() 
    cfg['yun139_phone_2'] = request.form.get('yun139_phone_2', '').strip()
    cfg['yun139_password_2'] = request.form.get('yun139_password_2', '').strip()
    cfg['yun139_token_2'] = request.form.get('yun139_token_2', '').strip()
    cfg['yun139_mail_cookie_2'] = request.form.get('yun139_mail_cookie_2', '').strip()
    cfg['yun139_temp_folder_id_2'] = request.form.get('yun139_temp_folder_id_2', '').strip()  # 👈 新增保存
    cfg['yun139_cas_folder_id'] = request.form.get('yun139_cas_folder_id', '').strip()
    cfg['yun139_cas_folder_id_2'] = request.form.get('yun139_cas_folder_id_2', '').strip()
    cfg['yun139_strategy'] = request.form.get('yun139_strategy', 'slot1')
    cfg['upload_189_mode'] = request.form.get('upload_189_mode', 'native').strip() or 'native'
    cfg['upload_189_fallback_openlist'] = request.form.get('upload_189_fallback_openlist', 'false')
    try: cfg['upload_189_threads'] = max(1, min(16, int(request.form.get('upload_189_threads', 4))))
    except: cfg['upload_189_threads'] = 4
    cfg['upload_139_mode'] = request.form.get('upload_139_mode', 'native').strip() or 'native'
    cfg['upload_139_fallback_openlist'] = request.form.get('upload_139_fallback_openlist', 'false')
    cfg['reg_enabled'] = request.form.get('reg_enabled', 'false')
    cfg['reg_template_user'] = request.form.get('reg_template_user', '').strip()
    cfg['reg_template_user_byoc'] = request.form.get('reg_template_user_byoc', '').strip()
    cfg['reg_emby_url'] = request.form.get('reg_emby_url', '').strip()
    try: cfg['reg_max_users'] = max(1, int(request.form.get('reg_max_users', 20)))
    except: cfg['reg_max_users'] = 20
    try: cfg['reg_stream_limit'] = max(1, int(request.form.get('reg_stream_limit', 2)))
    except: cfg['reg_stream_limit'] = 2
    cfg['pool_enabled'] = request.form.get('pool_enabled', 'false')
    cfg['pool_base_url'] = normalize_pool_base_url(request.form.get('pool_base_url', ''))
    cfg['pool_api_key'] = request.form.get('pool_api_key', '').strip()
    cfg['pool_scope'] = request.form.get('pool_scope', 'others').strip() or 'others'
    cfg['pool_proxy'] = request.form.get('pool_proxy', '').strip()
    cfg['pool_cas_dir'] = request.form.get('pool_cas_dir', '/storage/emulated/0/Download/189cas_pool').strip()
    cfg['pool_strm_dir'] = request.form.get('pool_strm_dir', '/storage/emulated/0/Download/cas_strm_pool').strip()
    cfg['pool_strm_mode'] = request.form.get('pool_strm_mode', 'mode_a_189').strip() or 'mode_a_189'
    cfg['pool_refresh_sh'] = request.form.get('pool_refresh_sh', '/data/data/com.termux/files/home/refresh.sh').strip()
    try: cfg['pool_sync_interval'] = max(0, int(request.form.get('pool_sync_interval', 60)))
    except: cfg['pool_sync_interval'] = 60
    if 'redo_nodes' in request.form:
        cfg['redo_nodes'] = request.form.get('redo_nodes', '').replace('\r\n', '\n').strip()
    if 'redo_agent_token' in request.form:
        cfg['redo_agent_token'] = request.form.get('redo_agent_token', '').strip()

    skip_keys = ['accounts', 'cloud_strategy', 'mode_a_channel', 'force_mode_b', 'tg_proxy',
                 'upload_189_mode', 'upload_189_fallback_openlist', 'upload_189_threads',
                 'upload_139_mode', 'upload_139_fallback_openlist',
                 'reg_enabled', 'reg_template_user', 'reg_template_user_byoc', 'reg_emby_url', 'reg_max_users', 'reg_stream_limit',
                 'pool_enabled', 'pool_base_url', 'pool_api_key', 'pool_scope', 'pool_proxy',
                 'pool_cas_dir', 'pool_strm_dir', 'pool_strm_mode', 'pool_sync_interval', 'pool_refresh_sh',
                 'redo_nodes', 'redo_agent_token']
    for k in cfg.keys():
        if k not in skip_keys and k in request.form:
            val = request.form.get(k, '').strip()
            if k in ['delete_delay', 'shield_delay', 'link_expire', 'delete_delay_139', 'yun139_link_expire']:
                cfg[k] = int(val) if val else (120 if k == 'link_expire' else 600)
            else:
                cfg[k] = val
            
    save_config(cfg)
    
    try:
        if 'family_client' in globals():
            family_client.rsa_keys.clear() 
    except: pass
    
    try:
        if 'personal_client' in globals():
            personal_client.rsa_keys.clear()
    except: pass
    
    logger.info(f"[系统配置] V10 矩阵重组！四核心配置均已保存。")
    return redirect("/admin?msg=矩阵重组完成！配置实时生效")

ADMIN_HTML = r"""
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>追剧管家 V10.1</title>
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, viewport-fit=cover">
    <meta name="theme-color" content="#f4f6f9" id="metaThemeColor">
    <link rel="icon" href="/favicon.ico">
    <link rel="apple-touch-icon" href="/site_logo">
    <script>
        (function() {
            var saved = localStorage.getItem('cas_admin_theme');
            var dark = saved ? (saved === 'dark') : (window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches);
            if (dark) {
                document.documentElement.setAttribute('data-theme', 'dark');
                var m = document.getElementById('metaThemeColor');
                if (m) m.setAttribute('content', '#0b1120');
            }
            var ua = navigator.userAgent || '';
            var isWebView = /;\s*wv\)/i.test(ua) || /xxsky/i.test(ua) || (/Android/i.test(ua) && /Version\/\d+\.\d+\s+Chrome\//i.test(ua));
            if (isWebView) {
                document.documentElement.classList.add('in-webview');
            }
        })();
    </script>
    <style>
        :root {
            color-scheme: light;
            --bg: #f4f6f9;
            --surface: #ffffff;
            --surface-2: #f8fafc;
            --surface-3: #f1f5f9;
            --border: #e2e8f0;
            --border-strong: #cbd5e1;
            --text: #0f172a;
            --text-2: #475569;
            --text-3: #64748b;
            --primary: #2563eb;
            --primary-hover: #1d4ed8;
            --primary-soft: #eff6ff;
            --primary-border: #bfdbfe;
            --success: #10b981;
            --success-soft: #ecfdf5;
            --success-text: #047857;
            --warning: #f59e0b;
            --warning-soft: #fffbeb;
            --warning-text: #b45309;
            --danger: #ef4444;
            --danger-soft: #fef2f2;
            --danger-text: #b91c1c;
            --purple: #6366f1;
            --purple-soft: #eef2ff;
            --purple-text: #4338ca;
            --term-bg: #f8fafc;
            --term-bar: #f1f5f9;
            --term-border: #e2e8f0;
            --term-text: #1e293b;
            --term-muted: #64748b;
            --term-ctl-bg: rgba(15, 23, 42, 0.06);
            --term-ctl-hover: rgba(15, 23, 42, 0.11);
            --term-ctl-text: #334155;
            --term-pane-sub-bg: #f1f5f9;
            --log-time: #64748b;
            --log-info: #0369a1;
            --log-warn: #b45309;
            --log-err: #dc2626;
            --log-ok: #047857;
            --scroll-thumb: rgba(100, 116, 139, 0.28);
            --scroll-thumb-hover: rgba(100, 116, 139, 0.48);
            --shadow: 0 1px 3px rgba(15, 23, 42, 0.05), 0 4px 12px rgba(15, 23, 42, 0.03);
            --nav-bg: rgba(255, 255, 255, 0.88);
            --radius: 12px;
            --radius-sm: 8px;
            --topbar-h: 48px;
            --botnav-h: 56px;
            --safe-top: env(safe-area-inset-top, 0px);
        }
        [data-theme="dark"] {
            color-scheme: dark;
            --bg: #0b1120;
            --surface: #111827;
            --surface-2: #172033;
            --surface-3: #1e293b;
            --border: #1f2937;
            --border-strong: #334155;
            --text: #f1f5f9;
            --text-2: #cbd5e1;
            --text-3: #94a3b8;
            --primary: #3b82f6;
            --primary-hover: #2563eb;
            --primary-soft: rgba(59, 130, 246, 0.14);
            --primary-border: rgba(59, 130, 246, 0.35);
            --success: #10b981;
            --success-soft: rgba(16, 185, 129, 0.14);
            --success-text: #34d399;
            --warning: #f59e0b;
            --warning-soft: rgba(245, 158, 11, 0.14);
            --warning-text: #fbbf24;
            --danger: #ef4444;
            --danger-soft: rgba(239, 68, 68, 0.15);
            --danger-text: #f87171;
            --purple: #818cf8;
            --purple-soft: rgba(129, 140, 248, 0.14);
            --purple-text: #a5b4fc;
            --term-bg: #090e1a;
            --term-bar: #0f172a;
            --term-border: #1e293b;
            --term-text: #cbd5e1;
            --term-muted: #94a3b8;
            --term-ctl-bg: rgba(255, 255, 255, 0.07);
            --term-ctl-hover: rgba(255, 255, 255, 0.13);
            --term-ctl-text: #cbd5e1;
            --term-pane-sub-bg: rgba(255, 255, 255, 0.03);
            --log-time: #64748b;
            --log-info: #38bdf8;
            --log-warn: #fbbf24;
            --log-err: #f87171;
            --log-ok: #34d399;
            --scroll-thumb: rgba(148, 163, 184, 0.24);
            --scroll-thumb-hover: rgba(148, 163, 184, 0.44);
            --shadow: 0 2px 10px rgba(0, 0, 0, 0.32);
            --nav-bg: rgba(17, 24, 39, 0.88);
        }

        html.in-webview { --safe-top: max(env(safe-area-inset-top, 0px), 34px); }
        * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
        html, body {
            margin: 0; padding: 0;
            background: var(--bg); color: var(--text);
            font-family: -apple-system, BlinkMacSystemFont, 'SF Pro Text', 'Segoe UI', Roboto, 'PingFang SC', 'Microsoft YaHei', sans-serif;
            font-size: 13px; line-height: 1.45; font-weight: 400;
            min-height: 100vh;
            -webkit-font-smoothing: antialiased;
            -webkit-text-size-adjust: 100%;
        }
        a { color: var(--primary); text-decoration: none; }
        a:hover { text-decoration: underline; }
        code {
            font-family: 'SFMono-Regular', Consolas, 'Liberation Mono', Menlo, monospace;
            font-size: 12px; background: var(--surface-3); color: var(--text);
            padding: 2px 6px; border-radius: 5px;
        }

        /* ===== Sticky Top App Bar ===== */
        .topbar {
            position: sticky; top: 0; z-index: 100;
            background: var(--nav-bg);
            backdrop-filter: blur(14px); -webkit-backdrop-filter: blur(14px);
            border-bottom: 1px solid var(--border);
            padding-top: var(--safe-top);
        }
        .topbar-inner {
            max-width: 1080px; margin: 0 auto;
            height: var(--topbar-h); padding: 0 12px;
            display: flex; align-items: center; justify-content: space-between; gap: 8px;
        }
        .brand { display: flex; align-items: center; gap: 7px; min-width: 0; }
        .brand-logo {
            width: 24px; height: 24px; flex-shrink: 0;
            color: var(--primary); display: flex; align-items: center; justify-content: center;
        }
        .brand-custom-img {
            width: 24px; height: 24px; border-radius: 6px; object-fit: cover; flex-shrink: 0;
        }
        .brand-title { font-size: 14px; font-weight: 600; letter-spacing: 0.2px; color: var(--text); white-space: nowrap; }
        .brand-ver {
            font-size: 10px; font-weight: 500; color: var(--primary);
            background: var(--primary-soft); border: 1px solid var(--primary-border);
            padding: 1px 6px; border-radius: 99px; white-space: nowrap;
        }
        .online-pill {
            display: inline-flex; align-items: center; gap: 4px;
            font-size: 10.5px; font-weight: 500; color: var(--success-text);
            background: var(--success-soft); padding: 2px 7px; border-radius: 99px; white-space: nowrap;
        }
        .online-dot {
            width: 7px; height: 7px; border-radius: 50%; background: var(--success);
            box-shadow: 0 0 0 2px rgba(16, 185, 129, 0.25);
        }

        /* Desktop Top Tabs */
        .desktop-nav {
            display: none; align-items: center; gap: 4px;
            background: var(--surface-3); padding: 3px; border-radius: 10px; border: 1px solid var(--border);
        }
        .desktop-nav button {
            background: transparent; color: var(--text-2); border: none;
            padding: 6px 14px; border-radius: 7px; font-size: 13px; font-weight: 600;
            cursor: pointer; display: inline-flex; align-items: center; gap: 6px;
            transition: all 0.18s; white-space: nowrap;
        }
        .desktop-nav button:hover { color: var(--text); transform: none; background: transparent; }
        .desktop-nav button.active {
            background: var(--surface); color: var(--primary);
            box-shadow: 0 1px 3px rgba(0,0,0,0.08);
        }

        .top-actions { display: flex; align-items: center; gap: 6px; flex-shrink: 0; }
        .icon-btn {
            width: 32px; height: 32px; padding: 0; border-radius: 8px;
            background: var(--surface-2); color: var(--text-2);
            border: 1px solid var(--border); cursor: pointer;
            display: inline-flex; align-items: center; justify-content: center;
            transition: all 0.18s;
        }
        .icon-btn:hover { color: var(--primary); border-color: var(--primary-border); background: var(--primary-soft); transform: none; }

        /* ===== Main Container & Tab Panels ===== */
        .app-main {
            max-width: 1080px; margin: 0 auto;
            padding: 14px 12px calc(var(--botnav-h) + env(safe-area-inset-bottom, 0px) + 22px);
        }
        @media (max-width: 839px) {
            :root { --botnav-h: 50px; }
            body.tab-monitor-active { overflow: hidden; }
            body.tab-monitor-active .app-main {
                height: calc(100dvh - var(--topbar-h) - var(--safe-top) - var(--botnav-h) - env(safe-area-inset-bottom, 0px));
                padding: 10px 12px 10px;
                overflow: hidden;
                display: flex;
                flex-direction: column;
            }
            #tab-monitor.active {
                display: flex;
                flex-direction: column;
                flex: 1;
                min-height: 0;
            }
            #tab-monitor > .card {
                flex-shrink: 0;
                padding: 10px 11px;
                margin-bottom: 10px;
            }
            #tab-monitor .metric-grid { gap: 8px; margin-bottom: 8px; }
            #tab-monitor .metric-box { padding: 8px 11px; }
            #tab-monitor .metric-v { font-size: 16px; }
            #tab-monitor .slot-grid { gap: 6px; }
            #tab-monitor .slot-pill { padding: 7px 9px; }
            #tab-monitor .term-card:not(.fullscreen) {
                flex: 1;
                min-height: 0;
                display: flex;
                flex-direction: column;
                margin-bottom: 0;
            }
            #tab-monitor .term-card:not(.fullscreen) .term-body-wrap {
                flex: 1;
                min-height: 0;
                display: flex;
            }
            #tab-monitor .term-card:not(.fullscreen) .term-pane.show {
                flex: 1;
                min-height: 0;
                width: 100%;
            }
            #tab-monitor .term-card:not(.fullscreen) .console {
                height: auto;
                min-height: 0;
                max-height: none;
                flex: 1;
            }
        }
        .tab-panel { display: none; animation: fadeIn 0.18s ease; }
        .tab-panel.active { display: block; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(3px); } to { opacity: 1; transform: translateY(0); } }

        /* ===== Cards & Typography ===== */
        .card {
            background: var(--surface); border: 1px solid var(--border);
            border-radius: var(--radius); padding: 13px 14px;
            box-shadow: var(--shadow); margin-bottom: 12px;
        }
        .card-head {
            display: flex; align-items: center; justify-content: space-between;
            gap: 8px; flex-wrap: wrap;
            padding-bottom: 9px; margin-bottom: 11px;
            border-bottom: 1px solid var(--border);
        }
        .card-title {
            margin: 0; font-size: 13.5px; font-weight: 600; color: var(--text);
            display: flex; align-items: center; gap: 6px;
        }
        .card-sub { font-size: 11.5px; color: var(--text-3); margin: -5px 0 10px; line-height: 1.48; }

        /* ===== Form Controls ===== */
        label.field-label {
            display: block; font-size: 11.5px; font-weight: 500;
            color: var(--text-2); margin-bottom: 4px;
        }
        input[type="text"], input[type="password"], input[type="number"], select, textarea {
            width: 100%; padding: 8px 10px; margin-bottom: 10px;
            border: 1px solid var(--border-strong); border-radius: var(--radius-sm);
            background: var(--surface-2); color: var(--text);
            font-size: 13px; font-family: inherit; transition: border-color 0.18s, box-shadow 0.18s;
            appearance: auto;
        }
        input:focus, select:focus, textarea:focus {
            outline: none; border-color: var(--primary);
            box-shadow: 0 0 0 3px var(--primary-soft); background: var(--surface);
        }
        .mb-0 { margin-bottom: 0 !important; }

        /* ===== Buttons ===== */
        .btn {
            display: inline-flex; align-items: center; justify-content: center; gap: 5px;
            border: 1px solid transparent; border-radius: var(--radius-sm);
            padding: 8px 12px; font-size: 12px; font-weight: 500;
            cursor: pointer; transition: all 0.16s; white-space: nowrap;
            font-family: inherit; line-height: 1.2;
        }
        .btn:active { transform: scale(0.98); }
        .btn:disabled { opacity: 0.55; cursor: not-allowed; }
        .btn-primary { background: var(--primary); color: #fff; }
        .btn-primary:hover { background: var(--primary-hover); }
        .btn-success { background: var(--success); color: #fff; }
        .btn-success:hover { filter: brightness(0.93); }
        .btn-purple { background: var(--purple); color: #fff; }
        .btn-purple:hover { filter: brightness(0.93); }
        .btn-danger { background: var(--danger); color: #fff; }
        .btn-danger:hover { filter: brightness(0.93); }
        .btn-warning { background: var(--warning); color: #fff; }
        .btn-soft {
            background: var(--surface-3); color: var(--text-2); border-color: var(--border);
        }
        .btn-soft:hover { color: var(--text); border-color: var(--border-strong); }
        .btn-soft-primary {
            background: var(--primary-soft); color: var(--primary); border-color: var(--primary-border);
        }
        .btn-soft-danger {
            background: var(--danger-soft); color: var(--danger-text); border-color: rgba(239, 68, 68, 0.28);
        }
        .btn-soft-success {
            background: var(--success-soft); color: var(--success-text); border-color: rgba(16, 185, 129, 0.28);
        }
        .btn-sm { padding: 5px 10px; font-size: 11.5px; border-radius: 7px; }
        .btn-xs { padding: 3.5px 7.5px; font-size: 11px; border-radius: 6px; }
        .btn-block { width: 100%; }

        /* ===== Status & Badges ===== */
        .pill {
            display: inline-flex; align-items: center; gap: 4px;
            padding: 1.5px 7px; border-radius: 99px; font-size: 10.5px; font-weight: 500;
            white-space: nowrap; flex-shrink: 0;
        }
        .pill-ok { background: var(--success-soft); color: var(--success-text); }
        .pill-err { background: var(--danger-soft); color: var(--danger-text); }
        .pill-warn { background: var(--warning-soft); color: var(--warning-text); }
        .pill-info { background: var(--primary-soft); color: var(--primary); }
        .pill-purple { background: var(--purple-soft); color: var(--purple-text); }
        .pill-muted { background: var(--surface-3); color: var(--text-3); }

        /* ===== Monitor Tab: Metrics + Slots ===== */
        .metric-grid {
            display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; margin-bottom: 12px;
        }
        .metric-box {
            background: var(--surface-2); border: 1px solid var(--border);
            border-radius: 11px; padding: 12px 14px;
            display: flex; flex-direction: column; gap: 3px;
        }
        .metric-k { font-size: 11px; color: var(--text-3); font-weight: 500; }
        .metric-v { font-size: 18px; font-weight: 600; color: var(--text); display: flex; align-items: baseline; gap: 4px; }
        .metric-v small { font-size: 12px; font-weight: 500; color: var(--text-3); }

        .slot-grid {
            display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px;
        }
        .slot-pill {
            background: var(--surface-2); border: 1px solid var(--border);
            border-radius: 10px; padding: 9px 11px;
            display: flex; align-items: center; justify-content: space-between; gap: 6px;
            font-size: 12px;
        }
        .slot-pill-l { display: flex; align-items: center; gap: 6px; font-weight: 500; font-size: 11.5px; color: var(--text); white-space: nowrap; }
        .dot-s { width: 8px; height: 8px; border-radius: 50%; flex-shrink: 0; }
        .dot-ok { background: var(--success); }
        .dot-wait { background: var(--danger); }

        /* ===== Sleek Theme-Aware Scrollbars ===== */
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb {
            background: var(--scroll-thumb); border-radius: 99px;
        }
        ::-webkit-scrollbar-thumb:hover { background: var(--scroll-thumb-hover); }
        ::-webkit-scrollbar-corner { background: transparent; }
        @supports not selector(::-webkit-scrollbar) {
            * { scrollbar-width: thin; scrollbar-color: var(--scroll-thumb) transparent; }
        }

        /* ===== Terminal Card ===== */
        .term-card {
            background: var(--term-bg); border: 1px solid var(--term-border);
            border-radius: var(--radius); overflow: hidden;
            box-shadow: var(--shadow); margin-bottom: 14px;
        }
        .term-card.fullscreen {
            position: fixed; inset: 0; z-index: 900; border-radius: 0;
            margin: 0; display: flex; flex-direction: column;
            padding-top: var(--safe-top);
            padding-bottom: env(safe-area-inset-bottom, 0px);
        }
        .term-card.fullscreen .term-body-wrap { flex: 1; display: flex; min-height: 0; }
        .term-card.fullscreen .console { height: 100% !important; max-height: none; flex: 1; }
        .term-head {
            background: var(--term-bar); padding: 9px 12px;
            display: flex; align-items: center; justify-content: space-between; gap: 8px; flex-wrap: wrap;
            border-bottom: 1px solid var(--term-border);
        }
        .term-seg {
            display: inline-flex; background: var(--term-ctl-bg);
            padding: 3px; border-radius: 8px; gap: 2px;
        }
        .term-seg button {
            background: transparent; color: var(--term-muted); border: none;
            padding: 5px 10px; font-size: 12px; font-weight: 500;
            border-radius: 6px; cursor: pointer; white-space: nowrap;
            transition: background 0.16s, color 0.16s;
        }
        .term-seg button:hover { color: var(--text); }
        .term-seg button.active { background: var(--primary); color: #fff; font-weight: 600; }
        .term-seg button.btn-split { display: none; }
        .term-tools { display: flex; align-items: center; gap: 5px; }
        .term-tool-btn {
            background: var(--term-ctl-bg); color: var(--term-ctl-text); border: none;
            padding: 5px 8px; font-size: 11px; font-weight: 500;
            border-radius: 6px; cursor: pointer; white-space: nowrap;
            transition: background 0.16s;
        }
        .term-tool-btn:hover { background: var(--term-ctl-hover); }
        .term-tool-btn.active { background: var(--warning); color: #0f172a; font-weight: 600; }
        .term-body-wrap { display: grid; grid-template-columns: 1fr; }
        .term-body-wrap.split-mode { grid-template-columns: 1fr 1fr; }
        .term-pane { display: none; flex-direction: column; min-width: 0; position: relative; }
        .scroll-bottom-btn {
            position: absolute; right: 14px; bottom: 14px; z-index: 15;
            display: none; align-items: center; gap: 4px;
            padding: 6px 11px; border-radius: 99px; border: 1px solid var(--primary-border);
            background: var(--primary); color: #fff; font-size: 11.5px; font-weight: 600;
            box-shadow: 0 4px 14px rgba(37, 99, 235, 0.35); cursor: pointer;
            opacity: 0.94; transition: transform 0.15s, opacity 0.15s;
        }
        .scroll-bottom-btn:hover { opacity: 1; transform: translateY(-1px); }
        .scroll-bottom-btn.show { display: inline-flex; }

        /* ===== Monitor Collapsible Status Card ===== */
        .mon-head {
            display: flex; align-items: center; justify-content: space-between; gap: 8px;
            margin-bottom: 9px;
        }
        .mon-head-l {
            display: flex; align-items: center; gap: 6px; min-width: 0; flex-wrap: wrap;
            font-size: 12px; font-weight: 600; color: var(--text-2);
        }
        .mon-mini { display: none; align-items: center; gap: 6px; flex-wrap: wrap; }
        .mon-toggle-btn {
            background: var(--surface-3); color: var(--text-2); border: 1px solid var(--border);
            border-radius: 7px; padding: 3px 8px; font-size: 11px; font-weight: 500;
            cursor: pointer; display: inline-flex; align-items: center; gap: 3px; white-space: nowrap; flex-shrink: 0;
        }
        .mon-toggle-btn:hover { color: var(--primary); border-color: var(--primary-border); }
        #monitorStatusCard.collapsed .mon-body { display: none; }
        #monitorStatusCard.collapsed .mon-head { margin-bottom: 0; }
        #monitorStatusCard.collapsed .mon-mini { display: inline-flex; }
        #monitorStatusCard.collapsed .mon-title-txt { display: none; }
        #monitorStatusCard.collapsed .mon-chev { transform: rotate(180deg); }
        .mon-chev { transition: transform 0.18s; }

        /* ===== Redo Checkboxes ===== */
        .task-card.selected {
            border-color: var(--primary);
            background: var(--primary-soft);
        }
        .redo-chk {
            width: 17px; height: 17px; margin: 0; cursor: pointer;
            accent-color: var(--primary); flex-shrink: 0;
        }

        /* ===== Password Eye Toggle ===== */
        .pwd-wrap {
            position: relative; display: block; width: 100%; margin-bottom: 10px;
        }
        .pwd-wrap.mb-0 { margin-bottom: 0 !important; }
        .inline-group .pwd-wrap { flex: 1; min-width: 0; margin-bottom: 0; }
        .pwd-wrap > input { margin-bottom: 0 !important; padding-right: 36px !important; }
        .pwd-eye-btn {
            position: absolute; right: 6px; top: 50%; transform: translateY(-50%);
            width: 28px; height: 28px; padding: 0; border: none; border-radius: 6px;
            background: transparent; color: var(--text-3); cursor: pointer;
            display: inline-flex; align-items: center; justify-content: center;
        }
        .pwd-eye-btn:hover { color: var(--primary); background: var(--surface-3); }
        .term-pane.show { display: flex; }
        .term-body-wrap.split-mode .term-pane { display: flex; }
        .term-body-wrap.split-mode .term-pane:first-child { border-right: 1px solid var(--term-border); }
        .term-pane-sub {
            display: none; font-size: 11px; color: var(--term-muted); font-weight: 600;
            padding: 6px 12px; background: var(--term-pane-sub-bg);
            border-bottom: 1px solid var(--term-border);
        }
        .term-body-wrap.split-mode .term-pane-sub { display: block; }
        .console {
            background: var(--term-bg); color: var(--term-text);
            padding: 12px 10px 12px 12px; height: 52vh; min-height: 290px; max-height: 540px;
            overflow-y: auto; overflow-x: hidden;
            font-family: 'SFMono-Regular', Consolas, 'Courier New', monospace;
            font-size: 12px; line-height: 1.58;
            white-space: pre-wrap; word-break: break-all;
        }
        .log-line { margin-bottom: 3px; }
        .log-time { color: var(--log-time); margin-right: 6px; user-select: none; }
        .log-INFO { color: var(--log-info); }
        .log-WARNING { color: var(--log-warn); }
        .log-ERROR, .log-CRITICAL { color: var(--log-err); font-weight: 600; }
        .log-SUCCESS { color: var(--log-ok); font-weight: 600; }

        /* ===== Quick Actions Tile Grid ===== */
        .tile-grid {
            display: grid; grid-template-columns: repeat(2, 1fr); gap: 9px;
        }
        .tile-btn {
            background: var(--surface-2); border: 1px solid var(--border);
            border-radius: 10px; padding: 9px 10px; text-align: left;
            cursor: pointer; display: flex; align-items: center; gap: 9px;
            color: var(--text); transition: all 0.16s; font-family: inherit;
        }
        .tile-btn:hover { border-color: var(--primary-border); background: var(--primary-soft); }
        .tile-btn:active { transform: scale(0.98); }
        .tile-ico {
            width: 31px; height: 31px; border-radius: 8px; flex-shrink: 0;
            display: flex; align-items: center; justify-content: center;
            background: var(--primary-soft); color: var(--primary);
        }
        .tile-ico.ok { background: var(--success-soft); color: var(--success-text); }
        .tile-ico.warn { background: var(--warning-soft); color: var(--warning-text); }
        .tile-ico.err { background: var(--danger-soft); color: var(--danger-text); }
        .tile-ico.purple { background: var(--purple-soft); color: var(--purple-text); }
        .tile-meta { min-width: 0; }
        .tile-t { font-size: 12px; font-weight: 600; color: var(--text); line-height: 1.25; }
        .tile-d { font-size: 10.5px; color: var(--text-3); margin-top: 2px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }

        .sub-fold {
            margin-top: 12px; border: 1px solid var(--border);
            border-radius: 10px; background: var(--surface-2); overflow: hidden;
        }
        .sub-fold summary {
            padding: 10px 12px; font-size: 12px; font-weight: 600; color: var(--text-2);
            cursor: pointer; list-style: none; display: flex; align-items: center; justify-content: space-between;
        }
        .sub-fold summary::-webkit-details-marker { display: none; }
        .sub-fold summary::after { content: '展开'; font-size: 11px; color: var(--primary); }
        .sub-fold[open] summary::after { content: '收起'; }
        .sub-fold-body { padding: 0 12px 12px; display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px; }

        /* ===== Redo Center ===== */
        .node-tabs {
            display: flex; gap: 7px; overflow-x: auto; padding-bottom: 4px; margin-bottom: 10px;
            scrollbar-width: none;
        }
        .node-tabs::-webkit-scrollbar { display: none; }
        .node-chip {
            flex-shrink: 0; padding: 5px 10px; border-radius: 99px; font-size: 11.5px; font-weight: 500;
            border: 1px solid var(--border-strong); background: var(--surface-2); color: var(--text-2);
            cursor: pointer; display: inline-flex; align-items: center; gap: 5px; white-space: nowrap;
        }
        .node-chip.active { background: var(--primary); color: #fff; border-color: var(--primary); }
        .node-chip.offline { background: var(--danger-soft); color: var(--danger-text); border-color: rgba(239,68,68,0.3); }
        .node-bar {
            background: var(--surface-2); border: 1px solid var(--border);
            border-radius: 10px; padding: 10px 12px; margin-bottom: 12px;
            display: flex; flex-direction: column; gap: 8px;
        }
        .node-bar-actions { display: flex; gap: 6px; flex-wrap: wrap; }
        .task-card {
            border: 1px solid var(--border); border-radius: 11px;
            padding: 12px; margin-bottom: 10px; background: var(--surface-2);
        }
        .task-top { display: flex; justify-content: space-between; align-items: flex-start; gap: 8px; margin-bottom: 8px; }
        .task-name { font-size: 12.5px; font-weight: 600; color: var(--text); word-break: break-all; line-height: 1.4; }
        .task-path { font-size: 11px; color: var(--text-3); word-break: break-all; margin-top: 3px; }
        .task-inputs { display: grid; grid-template-columns: 1fr; gap: 8px; margin-bottom: 8px; }
        .tag-chips { display: flex; gap: 5px; flex-wrap: wrap; }
        .tag-chip {
            cursor: pointer; font-size: 11px; font-weight: 600; padding: 3px 8px;
            background: var(--surface-3); color: var(--text-2); border: 1px solid var(--border);
            border-radius: 6px; user-select: none;
        }
        .tag-chip:active { background: var(--primary-soft); color: var(--primary); }

        /* ===== Forms / Grids ===== */
        .row-2 { display: grid; grid-template-columns: 1fr; gap: 10px; }
        .row-2-always { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
        .inline-group { display: flex; gap: 8px; align-items: center; margin-bottom: 12px; }
        .inline-group input, .inline-group select { margin-bottom: 0; flex: 1; min-width: 0; }
        .check-row {
            display: flex; align-items: flex-start; gap: 9px; cursor: pointer;
            font-size: 13px; color: var(--text); line-height: 1.45; margin-bottom: 10px;
        }
        .check-row input[type="checkbox"] {
            width: 18px; height: 18px; margin: 2px 0 0; flex-shrink: 0; accent-color: var(--primary);
        }

        /* ===== List Items (Invites / Emby Users / Health) ===== */
        .list-item {
            display: flex; justify-content: space-between; align-items: center;
            gap: 10px; flex-wrap: wrap;
            padding: 10px 0; border-bottom: 1px solid var(--border);
        }
        .list-item:last-child { border-bottom: none; }
        .list-main { min-width: 0; flex: 1 1 200px; }
        .list-title-row { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
        .list-sub { font-size: 12px; color: var(--text-3); margin-top: 3px; word-break: break-all; }
        .list-actions { display: flex; gap: 6px; flex-wrap: wrap; flex-shrink: 0; }

        /* ===== Config Accordion ===== */
        .cfg-toolbar {
            display: flex; justify-content: space-between; align-items: center; gap: 8px;
            margin-bottom: 12px;
        }
        details.cfg-acc {
            background: var(--surface); border: 1px solid var(--border);
            border-radius: var(--radius); margin-bottom: 12px;
            box-shadow: var(--shadow); overflow: hidden;
        }
        details.cfg-acc > summary {
            padding: 12px 14px; font-size: 13px; font-weight: 600; color: var(--text);
            cursor: pointer; list-style: none;
            display: flex; align-items: center; justify-content: space-between; gap: 8px;
            user-select: none;
        }
        details.cfg-acc > summary::-webkit-details-marker { display: none; }
        details.cfg-acc > summary .acc-l { display: flex; align-items: center; gap: 8px; }
        details.cfg-acc > summary .acc-chev {
            color: var(--text-3); transition: transform 0.2s; flex-shrink: 0;
        }
        details.cfg-acc[open] > summary { border-bottom: 1px solid var(--border); background: var(--surface-2); }
        details.cfg-acc[open] > summary .acc-chev { transform: rotate(180deg); color: var(--primary); }
        .cfg-acc-body { padding: 15px; }
        .sub-card {
            background: var(--surface-2); border: 1px solid var(--border);
            border-radius: 11px; padding: 13px; margin-bottom: 12px;
        }
        .sub-card:last-child { margin-bottom: 0; }
        .sub-card-head {
            display: flex; justify-content: space-between; align-items: center;
            gap: 8px; flex-wrap: wrap; margin-bottom: 10px;
        }
        .sub-card-title { font-size: 12.5px; font-weight: 600; color: var(--text); }
        .cfg-save-bar {
            position: sticky; bottom: calc(var(--botnav-h) + env(safe-area-inset-bottom, 0px) + 8px);
            z-index: 60; margin-top: 14px;
            background: var(--nav-bg); backdrop-filter: blur(12px); -webkit-backdrop-filter: blur(12px);
            border: 1px solid var(--primary-border); border-radius: 12px;
            padding: 10px 12px; box-shadow: 0 8px 24px rgba(15, 23, 42, 0.14);
            display: flex; align-items: center; justify-content: space-between; gap: 10px;
        }
        .cfg-save-tip { font-size: 12px; color: var(--text-2); display: none; }

        /* ===== Bottom Navigation (Mobile) ===== */
        .bottom-nav {
            position: fixed; left: 0; right: 0; bottom: 0; z-index: 100;
            background: var(--nav-bg);
            backdrop-filter: blur(16px); -webkit-backdrop-filter: blur(16px);
            border-top: 1px solid var(--border);
            padding-bottom: env(safe-area-inset-bottom, 0px);
            display: grid; grid-template-columns: repeat(4, 1fr);
        }
        .bottom-nav button {
            height: var(--botnav-h); border: none; background: transparent;
            color: var(--text-3); cursor: pointer;
            display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 3px;
            font-size: 10.5px; font-weight: 500; font-family: inherit; padding: 0;
            position: relative;
        }
        .bottom-nav button.active { color: var(--primary); }
        .bottom-nav button.active::before {
            content: ''; position: absolute; top: 0; left: 25%; right: 25%; height: 2.5px;
            border-radius: 0 0 3px 3px; background: var(--primary);
        }
        .nav-badge {
            position: absolute; top: 7px; right: calc(50% - 20px);
            background: var(--danger); color: #fff; font-size: 10px; font-weight: 700;
            min-width: 16px; height: 16px; line-height: 16px; padding: 0 4px;
            border-radius: 99px; display: none; text-align: center;
        }

        /* ===== Toast Notification ===== */
        .toast-wrap {
            position: fixed; top: calc(var(--topbar-h) + var(--safe-top) + 10px);
            left: 50%; transform: translateX(-50%); z-index: 9999;
            display: flex; flex-direction: column; gap: 8px;
            width: min(92vw, 420px); pointer-events: none;
        }
        .toast {
            pointer-events: auto; padding: 11px 15px; border-radius: 11px;
            font-size: 13px; font-weight: 600; color: #fff;
            background: #1e293b; box-shadow: 0 10px 28px rgba(0,0,0,0.22);
            display: flex; align-items: center; justify-content: space-between; gap: 10px;
            animation: toastIn 0.2s ease;
        }
        .toast.ok { background: #059669; }
        .toast.err { background: #dc2626; }
        .toast.info { background: #2563eb; }
        @keyframes toastIn { from { opacity: 0; transform: translateY(-8px); } to { opacity: 1; transform: translateY(0); } }

        /* ===== Modals (Bottom Sheet on Mobile, Centered on Desktop) ===== */
        .modal-mask {
            display: none; position: fixed; inset: 0; z-index: 999;
            background: rgba(2, 6, 23, 0.65); backdrop-filter: blur(4px);
            align-items: flex-end; justify-content: center; padding: 0;
        }
        .modal-box {
            background: var(--surface); color: var(--text);
            border: 1px solid var(--border);
            width: 100%; max-width: 520px; max-height: 88vh; overflow-y: auto;
            border-radius: 18px 18px 0 0;
            padding: 18px 18px calc(18px + env(safe-area-inset-bottom, 0px));
            box-shadow: 0 -10px 30px rgba(0,0,0,0.25);
        }
        .modal-box.log-modal {
            max-width: 800px; background: var(--surface); color: var(--text); border-color: var(--term-border);
        }
        .modal-head {
            display: flex; justify-content: space-between; align-items: center; gap: 10px;
            padding-bottom: 11px; margin-bottom: 13px; border-bottom: 1px solid var(--border);
        }
        .modal-box.log-modal .modal-head { border-bottom-color: var(--term-border); }
        .modal-title { margin: 0; font-size: 15px; font-weight: 700; }

        /* ===== Desktop Responsive Upgrades (>= 840px) ===== */
        @media (min-width: 840px) {
            :root { --topbar-h: 56px; --radius: 14px; }
            html, body { font-size: 14px; }
            .brand-title { font-size: 15px; }
            .card-title { font-size: 14.5px; }
            .btn { font-size: 13px; padding: 8px 14px; }
            .tile-t { font-size: 13px; }
            .tile-d { font-size: 11px; }
            details.cfg-acc > summary { padding: 14px 16px; font-size: 14px; }
            .desktop-nav { display: inline-flex; }
            .bottom-nav { display: none; }
            .app-main { padding: 20px 20px 44px; }
            .card { padding: 20px 22px; }
            .slot-grid { grid-template-columns: repeat(4, 1fr); }
            .tile-grid { grid-template-columns: repeat(3, 1fr); }
            .sub-fold-body { grid-template-columns: repeat(5, 1fr); }
            .row-2 { grid-template-columns: 1fr 1fr; gap: 14px; }
            .task-inputs { grid-template-columns: 130px 1fr; }
            .node-bar { flex-direction: row; align-items: center; justify-content: space-between; }
            .term-seg button.btn-split { display: inline-block; }
            .console { height: 420px; max-height: 600px; font-size: 12.5px; }
            .cfg-save-bar { bottom: 16px; }
            .cfg-save-tip { display: block; }
            .modal-mask { align-items: center; padding: 20px; }
            .modal-box { border-radius: 14px; padding: 22px; }
        }
    </style>
</head>
<body>
    <!-- ================= Sticky Top App Bar ================= -->
    <header class="topbar">
        <div class="topbar-inner">
            <div class="brand">
                {% if has_custom_logo %}
                <img src="/site_logo" class="brand-custom-img" alt="Logo">
                {% else %}
                <div class="brand-logo" aria-hidden="true">
                    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.85" stroke-linecap="round" stroke-linejoin="round"><rect x="2.5" y="4" width="19" height="13" rx="2.5"></rect><polygon points="10 8 15 10.5 10 13 10 8"></polygon><line x1="8" y1="20" x2="16" y2="20"></line></svg>
                </div>
                {% endif %}
                <span class="brand-title">追剧管家</span>
                <span class="brand-ver">V10.1</span>
                <span class="online-pill"><span class="online-dot"></span>在线</span>
            </div>

            <nav class="desktop-nav" aria-label="主导航">
                <button type="button" data-tab="monitor" onclick="switchTab('monitor')" class="active">
                    <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"></polyline></svg>
                    监控
                </button>
                <button type="button" data-tab="ops" onclick="switchTab('ops')">
                    <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><polyline points="23 4 23 10 17 10"></polyline><path d="M20.49 15a9 9 0 1 1-2.12-9.36L23 10"></path></svg>
                    运维
                </button>
                <button type="button" data-tab="users" onclick="switchTab('users')">
                    <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"></path><circle cx="9" cy="7" r="4"></circle><path d="M23 21v-2a4 4 0 0 0-3-3.87"></path><path d="M16 3.13a4 4 0 0 1 0 7.75"></path></svg>
                    用户
                </button>
                <button type="button" data-tab="config" onclick="switchTab('config')">
                    <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><circle cx="12" cy="12" r="3"></circle><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 1 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 1 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 1 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9c.26.6.85 1 1.51 1H21a2 2 0 1 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"></path></svg>
                    配置
                </button>
            </nav>

            <div class="top-actions">
                <button type="button" class="icon-btn" onclick="toggleTheme()" title="切换浅色 / 暗黑主题" aria-label="切换主题">
                    <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="9"></circle><path d="M12 3a9 9 0 0 0 0 18z" fill="currentColor" stroke="none"></path></svg>
                </button>
                <button type="button" class="icon-btn" onclick="refreshActiveTab()" title="刷新当前页面数据" aria-label="刷新">
                    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"><polyline points="23 4 23 10 17 10"></polyline><path d="M20.49 15a9 9 0 1 1-2.12-9.36L23 10"></path></svg>
                </button>
            </div>
        </div>
    </header>

    <div class="toast-wrap" id="toastWrap"></div>

    <main class="app-main">
        <!-- ================================================================ -->
        <!-- 🟢 TAB 1: 实时监控 (状态概览 + 单/双屏终端日志) -->
        <!-- ================================================================ -->
        <section id="tab-monitor" class="tab-panel active">
            <div class="card" id="monitorStatusCard">
                <div class="mon-head">
                    <div class="mon-head-l">
                        <span class="mon-title-txt">运行状态概览</span>
                        <span class="mon-mini" id="monMiniSummary">
                            <span class="pill pill-info">缓存 <b id="miniCacheCount">{{ cache_count }}</b></span>
                            <span class="pill pill-ok" id="miniSlotCount">189 在线</span>
                            <span class="pill pill-ok" id="mini139Badge">139 就绪</span>
                        </span>
                    </div>
                    <button type="button" class="mon-toggle-btn" id="btnMonCollapse" onclick="toggleMonitorCard()">
                        <span id="monCollapseTxt">收起</span>
                        <svg class="mon-chev" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><polyline points="18 15 12 9 6 15"></polyline></svg>
                    </button>
                </div>
                <div class="mon-body">
                    <div class="metric-grid">
                        <div class="metric-box">
                            <span class="metric-k">189 秒传热缓存</span>
                            <span class="metric-v"><span id="metricCacheCount">{{ cache_count }}</span> <small>部剧集</small></span>
                        </div>
                        <div class="metric-box">
                            <span class="metric-k">139 移动云盘</span>
                            <span class="metric-v" id="metric139Status" style="font-size:15px; margin-top:4px;">
                                {% if cfg.openlist_host_139 or cfg.yun139_token or cfg.yun139_mail_cookie or cfg.yun139_phone %}<span class="pill pill-ok">● 原生/接口就绪</span>
                                {% else %}<span class="pill pill-err">● 未配置接口</span>{% endif %}
                            </span>
                        </div>
                    </div>
                    <div class="slot-grid" id="slotGrid189">
                        {% for i in range(4) %}
                            {% set acc = cfg.accounts[i] if cfg.get('accounts') and i < cfg.accounts|length else {} %}
                            {% set sk = acc.get('session_key', '') %}
                            <div class="slot-pill">
                                <span class="slot-pill-l"><span class="dot-s {% if sk %}dot-ok{% else %}dot-wait{% endif %}"></span>189 槽 {{ i+1 }}</span>
                                {% if sk %}<span class="pill pill-ok">{{ sk[-4:] }}</span>
                                {% else %}<span class="pill pill-err">待唤醒</span>{% endif %}
                            </div>
                        {% endfor %}
                    </div>
                </div>
            </div>

            <div class="term-card" id="termCard">
                <div class="term-head">
                    <div class="term-seg">
                        <button type="button" id="segSys" class="active" onclick="setTermMode('sys')">系统日志</button>
                        <button type="button" id="segPlay" onclick="setTermMode('play')">播放链路</button>
                        <button type="button" id="segSplit" class="btn-split" onclick="setTermMode('split')">双屏并排</button>
                    </div>
                    <div class="term-tools">
                        <button type="button" id="btnLogPause" class="term-tool-btn" onclick="toggleLogPause()">暂停</button>
                        <button type="button" class="term-tool-btn" onclick="clearConsoleLogs()">清空</button>
                        <button type="button" class="term-tool-btn" onclick="adjustTermFont(-1)">A-</button>
                        <button type="button" class="term-tool-btn" onclick="adjustTermFont(1)">A+</button>
                        <button type="button" id="btnTermFull" class="term-tool-btn" onclick="toggleTermFull()">全屏</button>
                    </div>
                </div>
                <div class="term-body-wrap" id="termBodyWrap">
                    <div class="term-pane show" id="paneSys">
                        <div class="term-pane-sub">系统与心跳控制台 (常规 / 上传 / 推送日志)</div>
                        <div class="console" id="logBoxSys">Loading system terminal...</div>
                        <button type="button" class="scroll-bottom-btn" id="scrollBtnSys" onclick="scrollConsoleToBottom('logBoxSys')">↓ 最新</button>
                    </div>
                    <div class="term-pane" id="panePlay">
                        <div class="term-pane-sub">播放链路解析台 (189 / 139 取链与销毁日志)</div>
                        <div class="console" id="logBoxPlay">Loading playback terminal...</div>
                        <button type="button" class="scroll-bottom-btn" id="scrollBtnPlay" onclick="scrollConsoleToBottom('logBoxPlay')">↓ 最新</button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================================================================ -->
        <!-- 🔵 TAB 2: 运维中心 (多端重推 + 快捷指令 + 189无痕体检 + 手动推池) -->
        <!-- ================================================================ -->
        <section id="tab-ops" class="tab-panel">
            <!-- 多端任务重推中心 -->
            <div class="card">
                <div class="card-head">
                    <h3 class="card-title">
                        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="var(--primary)" stroke-width="2"><polyline points="23 4 23 10 17 10"></polyline><path d="M20.49 15a9 9 0 1 1-2.12-9.36L23 10"></path></svg>
                        多端任务重推中心
                    </h3>
                    <button type="button" onclick="loadRedoNodes(true)" class="btn btn-soft-primary btn-sm">刷新节点</button>
                </div>
                <div class="card-sub">统一管理本机、独立手机与电脑端的待重推队列，支持在线修改标签与顺序全推。</div>
                <div id="redoNodeTabs" class="node-tabs">
                    <span style="font-size:12px; color:var(--text-3);">正在探测各节点在线状态...</span>
                </div>
                <div id="redoNodeBar" class="node-bar" style="display:none;">
                    <div id="redoNodeMeta" style="font-size:12px; color:var(--text-2);"></div>
                    <div class="node-bar-actions">
                        <button type="button" id="redoToggleAllBtn" onclick="toggleAllRedoSelect()" class="btn btn-soft-primary btn-sm">全选</button>
                        <button type="button" id="redoBatchPushBtn" onclick="repushBatchRedo()" class="btn btn-success btn-sm">一键顺序全推</button>
                        <button type="button" id="redoStopBatchBtn" onclick="stopBatchRedo()" class="btn btn-warning btn-sm" style="display:none;">停止队列</button>
                        <button type="button" onclick="loadRedoProcs(redoActiveNodeIdx, true)" class="btn btn-soft btn-sm">查进程</button>
                        <button type="button" onclick="openRedoLogModal()" class="btn btn-soft btn-sm">本地日志</button>
                        <button type="button" onclick="clearAllRedoTasks()" class="btn btn-soft-danger btn-sm">清空记录</button>
                    </div>
                </div>
                <div id="redoProcBar" class="sub-card" style="display:none; margin-bottom:10px; border-color:var(--warning); background:var(--warning-soft);">
                    <div style="display:flex; justify-content:space-between; align-items:center; gap:8px; flex-wrap:wrap; margin-bottom:6px;">
                        <span id="redoProcTitle" style="font-size:12px; font-weight:700; color:var(--warning-text);"></span>
                        <div style="display:flex; gap:6px;">
                            <button type="button" onclick="loadRedoProcs(redoActiveNodeIdx, true)" class="btn btn-soft btn-xs">刷新</button>
                            <button type="button" id="redoKillAllProcBtn" onclick="killRedoProc(0, true)" class="btn btn-danger btn-xs" style="display:none;">全杀释放</button>
                        </div>
                    </div>
                    <div id="redoProcList"></div>
                </div>
                <div id="redoTaskList" style="max-height:460px; overflow-y:auto;">请选择上方节点查看待重推任务...</div>
            </div>

            <!-- 快捷运维磁贴 -->
            <div class="card">
                <div class="card-head">
                    <h3 class="card-title">
                        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="var(--purple)" stroke-width="2"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"></polygon></svg>
                        快捷运维指令
                    </h3>
                </div>
                <div class="tile-grid">
                    <button type="button" class="tile-btn" onclick="pullSharePool()">
                        <span class="tile-ico purple"><svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"></circle><line x1="2" y1="12" x2="22" y2="12"></line><path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"></path></svg></span>
                        <span class="tile-meta"><div class="tile-t">拉取共享片池</div><div class="tile-d">增量对账去重</div></span>
                    </button>
                    <button type="button" class="tile-btn" onclick="checkin139()">
                        <span class="tile-ico ok"><svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect><line x1="16" y1="2" x2="16" y2="6"></line><line x1="8" y1="2" x2="8" y2="6"></line><line x1="3" y1="10" x2="21" y2="10"></line></svg></span>
                        <span class="tile-meta"><div class="tile-t">139 双号签到</div><div class="tile-d">领积分与日常任务</div></span>
                    </button>
                    <button type="button" class="tile-btn" onclick="clearAllCache()">
                        <span class="tile-ico err"><svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="3 6 5 6 21 6"></polyline><path d="M19 6l-1 14a2 2 0 0 1-2 2H8a2 2 0 0 1-2-2L5 6"></path><path d="M10 11v6M14 11v6"></path></svg></span>
                        <span class="tile-meta"><div class="tile-t">清空 189 回收站</div><div class="tile-d">家庭云 + 个人云双清</div></span>
                    </button>
                    <button type="button" class="tile-btn" onclick="clear139Recycle()">
                        <span class="tile-ico warn"><svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="3 6 5 6 21 6"></polyline><path d="M19 6l-1 14a2 2 0 0 1-2 2H8a2 2 0 0 1-2-2L5 6"></path></svg></span>
                        <span class="tile-meta"><div class="tile-t">清空 139 回收站</div><div class="tile-d">双槽临时文件粉碎</div></span>
                    </button>
                    <button type="button" class="tile-btn" onclick="cleanupPoolDuplicates()">
                        <span class="tile-ico purple"><svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"></path></svg></span>
                        <span class="tile-meta"><div class="tile-t">片池重复清理</div><div class="tile-d">仅清片池不改主库</div></span>
                    </button>
                    <button type="button" class="tile-btn" onclick="syncLocalCas()">
                        <span class="tile-ico"><svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 19a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h5l2 3h9a2 2 0 0 1 2 2z"></path></svg></span>
                        <span class="tile-meta"><div class="tile-t">扫描本地 CAS</div><div class="tile-d">批量生成双轨 STRM</div></span>
                    </button>
                </div>

                <details class="sub-fold">
                    <summary>更多 OpenList 云端同步指令 (5 项)</summary>
                    <div class="sub-fold-body">
                        <button type="button" onclick="syncOpenList('189', 'cas')" class="btn btn-soft btn-sm">189 模式A 秒传</button>
                        <button type="button" onclick="syncOpenList('189', 'cas_native')" class="btn btn-soft btn-sm">189 模式B 直通</button>
                        <button type="button" onclick="syncOpenList('139', 'cas')" class="btn btn-soft btn-sm">139 老模式同步</button>
                        <button type="button" onclick="syncOpenList('139', 'cas_native')" class="btn btn-soft btn-sm">139 原生直连</button>
                        <button type="button" onclick="syncOpenList('direct', 'media')" class="btn btn-soft btn-sm">常规真实视频</button>
                    </div>
                </details>
            </div>

            <!-- 189 无痕体检 -->
            <div class="card">
                <div class="card-head">
                    <h3 class="card-title">
                        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="var(--success)" stroke-width="2"><circle cx="11" cy="11" r="8"></circle><line x1="21" y1="21" x2="16.65" y2="16.65"></line></svg>
                        189 剧集 / 电影 CAS 无痕体检
                    </h3>
                </div>
                <div class="card-sub">零流量实测防版权黑名单，结束后自动清空回收站，支持按 MD5 跨目录联动清理失效 STRM + CAS。</div>
                <div class="row-2">
                    <div>
                        <label class="field-label">扫描数据源</label>
                        <select id="h189Source" onchange="onHealth189SourceChange()">
                            <option value="strm">主库 STRM 目录 (cas_strm)</option>
                            <option value="cas">主库 CAS 源目录</option>
                            <option value="pool_strm">共享片池 STRM 目录 (cas_strm_pool)</option>
                            <option value="pool_cas">共享片池 CAS 目录 (189cas_pool)</option>
                        </select>
                    </div>
                    <div>
                        <label class="field-label">剧名 / 电影关键词</label>
                        <div class="inline-group">
                            <input type="text" id="h189Query" placeholder="留空列出全部目录" onkeydown="if(event.key==='Enter'){event.preventDefault(); searchHealth189();}">
                            <button type="button" onclick="searchHealth189()" class="btn btn-primary">搜索</button>
                        </div>
                    </div>
                </div>
                <label class="field-label">选择体检目标目录</label>
                <div class="inline-group">
                    <select id="h189DirSelect">
                        <option value="">-- 请先搜索并选择要体检的剧集或电影 --</option>
                    </select>
                    <button type="button" id="h189StartBtn" onclick="startHealth189()" class="btn btn-success">开始体检</button>
                    <button type="button" id="h189StopBtn" onclick="stopHealth189()" class="btn btn-soft" style="display:none;">停止</button>
                </div>
                <div id="h189ProgressBox" class="sub-card" style="display:none; margin-top:6px;">
                    <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:8px; margin-bottom:8px;">
                        <div id="h189Summary" style="font-size:13px; font-weight:600; color:var(--text);"></div>
                        <div style="display:flex; gap:10px; align-items:center; flex-wrap:wrap;">
                            <label class="check-row mb-0" style="font-size:12px;">
                                <input type="checkbox" id="h189ShowAll" onchange="if(this.checked)_cancelH189AutoClear(); renderHealth189Items();"> 显示全部集数
                            </label>
                            <button type="button" id="h189DelAllBtn" onclick="deleteAllDeadHealth189()" class="btn btn-danger btn-xs" style="display:none;">一键联动删除失效项</button>
                            <button type="button" id="h189ClearBtn" onclick="clearHealth189(false)" class="btn btn-soft btn-xs" style="display:none;">清空记录</button>
                        </div>
                    </div>
                    <div id="h189Current" style="font-size:12px; color:var(--text-3); margin-bottom:6px;"></div>
                    <div id="h189List" style="font-size:12px; max-height:280px; overflow-y:auto; border-top:1px solid var(--border); padding-top:6px;"></div>
                </div>
            </div>

            <!-- 共享片池：手动推送本地 CAS 入池 -->
            <div class="card">
                <div class="card-head">
                    <h3 class="card-title">
                        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="var(--purple)" stroke-width="2"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="17 8 12 3 7 8"></polyline><line x1="12" y1="3" x2="12" y2="15"></line></svg>
                        共享片池：手动推送本地 CAS
                    </h3>
                </div>
                <div class="card-sub">用于存量补推或测试入池，自动提取剧名、年份与季集元数据，结果见监控页系统日志。</div>
                <label class="field-label">搜索本地 189cas 目录</label>
                <div class="inline-group">
                    <input type="text" id="poolPushQuery" placeholder="输入剧名 / 电影关键词（留空列出全部）" onkeydown="if(event.key==='Enter'){event.preventDefault(); searchPoolLocalCas();}">
                    <button type="button" onclick="searchPoolLocalCas()" class="btn btn-primary">搜索</button>
                </div>
                <label class="field-label">选择待推送目录</label>
                <select id="poolPushDirSelect" onchange="loadPoolLocalFiles()">
                    <option value="">-- 请先搜索并选择要推送的目录 --</option>
                </select>
                <div style="display:flex; justify-content:space-between; align-items:center; gap:10px; flex-wrap:wrap;">
                    <label class="check-row mb-0" style="font-size:13px;">
                        <input type="checkbox" id="poolPushRemux"> 标记为洗码资源 (is_remux)
                    </label>
                    <button type="button" onclick="pushSelectedPoolLocal()" class="btn btn-purple">推送所选文件入池</button>
                </div>
                <div id="poolPushFileBox" class="sub-card" style="display:none; margin-top:12px;">
                    <div class="inline-group" style="margin-bottom:8px;">
                        <input type="text" id="poolPushFileFilter" oninput="renderPoolLocalFiles()" placeholder="按制作组 / 画质 / 集数筛选（如 ADWeb、HQ、E01）">
                    </div>
                    <div style="display:flex; justify-content:space-between; align-items:center; gap:8px; margin-bottom:8px; flex-wrap:wrap;">
                        <div style="display:flex; gap:6px;">
                            <button type="button" onclick="togglePoolVisibleFiles(true)" class="btn btn-soft-primary btn-xs">全选可见</button>
                            <button type="button" onclick="togglePoolVisibleFiles(false)" class="btn btn-soft btn-xs">取消可见</button>
                            <button type="button" onclick="resetPoolPushForm()" class="btn btn-soft btn-xs">清空</button>
                        </div>
                        <span id="poolPushFileCount" style="font-size:12px; font-weight:600; color:var(--purple);"></span>
                    </div>
                    <div id="poolPushFileList" style="max-height:230px; overflow-y:auto; font-size:12px; border-top:1px solid var(--border); padding-top:6px;"></div>
                </div>
            </div>
        </section>

        <!-- ================================================================ -->
        <!-- 🟣 TAB 3: 用户管理 (邀请码 + Emby 用户与自备 189 路由) -->
        <!-- ================================================================ -->
        <section id="tab-users" class="tab-panel">
            <div class="card">
                <div class="card-head">
                    <h3 class="card-title">
                        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="var(--primary)" stroke-width="2"><path d="M20.59 13.41l-7.17 7.17a2 2 0 0 1-2.83 0L2 12V2h10l8.59 8.59a2 2 0 0 1 0 2.82z"></path><line x1="7" y1="7" x2="7.01" y2="7"></line></svg>
                        Emby 邀请码管理
                    </h3>
                    <a href="/register" target="_blank" class="btn btn-soft-primary btn-xs">打开注册页 ↗</a>
                </div>
                <div class="row-2">
                    <div>
                        <label class="field-label">邀请码账号类型</label>
                        <select id="invPlan">
                            <option value="byoc">☁️ 自备 189 网盘码</option>
                            <option value="main">👑 亲友直享主服码</option>
                        </select>
                    </div>
                    <div>
                        <label class="field-label">备注信息</label>
                        <input type="text" id="invNote" placeholder="例如：给张三">
                    </div>
                </div>
                <div class="row-2-always">
                    <div>
                        <label class="field-label">单码可用次数</label>
                        <input type="number" id="invMaxUses" value="1" min="1" max="50">
                    </div>
                    <div>
                        <label class="field-label">本次生成数量</label>
                        <input type="number" id="invCount" value="1" min="1" max="20">
                    </div>
                </div>
                <button type="button" onclick="createInvites()" class="btn btn-success btn-block" style="margin-bottom:14px;">+ 生成邀请码</button>
                <div id="inviteList" style="max-height:320px; overflow-y:auto;">加载中...</div>
            </div>

            <div class="card">
                <div class="card-head">
                    <h3 class="card-title">
                        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="var(--success)" stroke-width="2"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"></path><circle cx="9" cy="7" r="4"></circle><path d="M23 21v-2a4 4 0 0 0-3-3.87"></path><path d="M16 3.13a4 4 0 0 1 0 7.75"></path></svg>
                        Emby 用户与网盘路由
                    </h3>
                    <div style="display:flex; gap:6px;">
                        <a href="/my_cloud" target="_blank" class="btn btn-soft-primary btn-xs">绑盘页 ↗</a>
                        <button type="button" onclick="loadEmbyUsers()" class="btn btn-soft btn-xs">刷新</button>
                    </div>
                </div>
                <div id="embyUserList" style="max-height:420px; overflow-y:auto;">加载中...</div>
            </div>
        </section>

        <!-- ================================================================ -->
        <!-- ⚙️ TAB 4: 综合配置中心 (可折叠分组 + 吸底悬浮保存栏) -->
        <!-- ================================================================ -->
        <section id="tab-config" class="tab-panel">
            <div class="cfg-toolbar">
                <span style="font-size:13px; font-weight:700; color:var(--text-2);">分组配置中心（修改后点击底部保存）</span>
                <div style="display:flex; gap:6px;">
                    <button type="button" onclick="toggleAllConfigAcc(true)" class="btn btn-soft btn-xs">全部展开</button>
                    <button type="button" onclick="toggleAllConfigAcc(false)" class="btn btn-soft btn-xs">全部折叠</button>
                </div>
            </div>

            <form id="configForm" method="POST" action="/admin/config">
                <!-- 1. 播放与调度策略 -->
                <details class="cfg-acc" open>
                    <summary>
                        <span class="acc-l"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="var(--warning)" stroke-width="1.85" stroke-linecap="round" stroke-linejoin="round"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"></polygon></svg>播放路线与矩阵调度策略</span>
                        <svg class="acc-chev" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="6 9 12 15 18 9"></polyline></svg>
                    </summary>
                    <div class="cfg-acc-body">
                        <label class="field-label">模式 A：四核矩阵攻击队列 (容灾滑点)</label>
                        <select name="mode_a_channel">
                            <option value="mix_f2p" {% if cfg.get('mode_a_channel', 'mix_f2p') == 'mix_f2p' %}selected{% endif %}>混合双打：优先打空家庭云，无缝退守个人云</option>
                            <option value="mix_p2f" {% if cfg.get('mode_a_channel') == 'mix_p2f' %}selected{% endif %}>混合双打：优先打空个人云，无缝退守家庭云</option>
                            <option value="family" {% if cfg.get('mode_a_channel') == 'family' %}selected{% endif %}>纯净模式：仅在 4 个家庭云间穿梭</option>
                            <option value="personal" {% if cfg.get('mode_a_channel') == 'personal' %}selected{% endif %}>纯净模式：仅在 4 个个人云间穿梭</option>
                        </select>

                        <label class="field-label">首发节点分配策略 (Hash 推荐)</label>
                        <select name="cloud_strategy">
                            <option value="hash" {% if cfg.cloud_strategy == 'hash' %}selected{% endif %}>剧名哈希绑定 (多卡槽容灾滑点)</option>
                            <option value="random" {% if cfg.cloud_strategy == 'random' %}selected{% endif %}>完全随机散列 (多卡槽容灾滑点)</option>
                            <option value="slot1" {% if cfg.cloud_strategy == 'slot1' %}selected{% endif %}>优先【卡槽 1】(失败退守其他号)</option>
                            <option value="slot2" {% if cfg.cloud_strategy == 'slot2' %}selected{% endif %}>优先【卡槽 2】(失败退守其他号)</option>
                            <option value="slot3" {% if cfg.cloud_strategy == 'slot3' %}selected{% endif %}>优先【卡槽 3】(失败退守其他号)</option>
                            <option value="slot4" {% if cfg.cloud_strategy == 'slot4' %}selected{% endif %}>优先【卡槽 4 大号】(失败退守其他号)</option>
                        </select>

                        <label class="check-row mb-0">
                            <input type="checkbox" name="force_mode_b" value="true" {% if cfg.get('force_mode_b', '') | string | lower == 'true' %}checked{% endif %}>
                            <span><b>全局强制原生直通 (模式B)</b>：强行将所有 189 播放请求跃迁为 OpenList 虚空直连（关闭则遵循 STRM 参数）</span>
                        </label>
                    </div>
                </details>

                <!-- 2. 多机上传引擎调度 -->
                <details class="cfg-acc" open>
                    <summary>
                        <span class="acc-l"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="var(--success)" stroke-width="1.85" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="17 8 12 3 7 8"></polyline><line x1="12" y1="3" x2="12" y2="15"></line></svg>多机上传引擎调度中心</span>
                        <svg class="acc-chev" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="6 9 12 15 18 9"></polyline></svg>
                    </summary>
                    <div class="cfg-acc-body">
                        <div class="card-sub" style="margin-top:0;">各上传节点通过内网自动拉取此开关与卡槽凭证；单机主次顺序由各自脚本顶部 SLOT_189_PRIORITY 决定。</div>
                        <div class="row-2">
                            <div class="sub-card">
                                <div class="sub-card-head"><span class="sub-card-title">🔵 189 主盘上传方式</span></div>
                                <select name="upload_189_mode">
                                    <option value="native" {% if cfg.get('upload_189_mode', 'native') == 'native' %}selected{% endif %}>原生直传 (个人优先 / S3切家庭 / 200G切下槽)</option>
                                    <option value="openlist" {% if cfg.get('upload_189_mode') == 'openlist' %}selected{% endif %}>OpenList 5244 中转上传</option>
                                </select>
                                <label class="check-row">
                                    <input type="checkbox" name="upload_189_fallback_openlist" value="true" {% if cfg.get('upload_189_fallback_openlist', 'true') | string | lower == 'true' %}checked{% endif %}>
                                    <span>原生全部失败时自动回退 5244</span>
                                </label>
                                <label class="field-label">189 原生并发线程数 (1~16)</label>
                                <input type="number" name="upload_189_threads" value="{{ cfg.get('upload_189_threads', 4) }}" min="1" max="16" class="mb-0">
                            </div>

                            <div class="sub-card">
                                <div class="sub-card-head"><span class="sub-card-title">🟠 139 备盘上传方式</span></div>
                                <select name="upload_139_mode">
                                    <option value="native" {% if cfg.get('upload_139_mode', 'native') == 'native' %}selected{% endif %}>139 原生直传 (默认)</option>
                                    <option value="openlist" {% if cfg.get('upload_139_mode') == 'openlist' %}selected{% endif %}>OpenList 5255 中转上传</option>
                                </select>
                                <label class="check-row mb-0">
                                    <input type="checkbox" name="upload_139_fallback_openlist" value="true" {% if cfg.get('upload_139_fallback_openlist', 'true') | string | lower == 'true' %}checked{% endif %}>
                                    <span>139 原生失败时自动回退 5255</span>
                                </label>
                            </div>
                        </div>
                    </div>
                </details>

                <!-- 3. 多端远程重推节点 -->
                <details class="cfg-acc">
                    <summary>
                        <span class="acc-l"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="var(--primary)" stroke-width="1.85" stroke-linecap="round" stroke-linejoin="round"><polyline points="23 4 23 10 17 10"></polyline><path d="M20.49 15a9 9 0 1 1-2.12-9.36L23 10"></path></svg>多端远程重推节点配置</span>
                        <svg class="acc-chev" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="6 9 12 15 18 9"></polyline></svg>
                    </summary>
                    <div class="cfg-acc-body">
                        <div class="card-sub" style="margin-top:0;">每行一个节点：<code>节点名=local</code>（同台手机）、<code>节点名=local:/目录</code> 或 <code>节点名=http://局域网IP:5099</code>；<code>#</code> 开头行忽略。</div>
                        <label class="field-label">节点列表</label>
                        <textarea name="redo_nodes" rows="5" style="font-family:Consolas, monospace; font-size:13px;">{{ cfg.get('redo_nodes', '') }}</textarea>
                        <label class="field-label">可选通信密钥 (AGENT_TOKEN)</label>
                        <input type="password" name="redo_agent_token" value="{{ cfg.get('redo_agent_token', '') }}" placeholder="留空仅靠局域网限制；填写需与各机 redo_agent.py 一致" class="mb-0">
                    </div>
                </details>

                <!-- 4. 189 四核卡槽 -->
                <details class="cfg-acc">
                    <summary>
                        <span class="acc-l"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="var(--primary)" stroke-width="1.85" stroke-linecap="round" stroke-linejoin="round"><path d="M18 10h-1.26A8 8 0 1 0 9 20h9a5 5 0 0 0 0-10z"></path></svg>189 天翼云四核卡槽 (1~4)</span>
                        <svg class="acc-chev" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="6 9 12 15 18 9"></polyline></svg>
                    </summary>
                    <div class="cfg-acc-body">
                        {% for i in range(4) %}
                        {% set acc = cfg.accounts[i] if cfg.get('accounts') and i < cfg.accounts|length else {} %}
                        {% set sk = acc.get('session_key', '') %}
                        <div class="sub-card">
                            <div class="sub-card-head">
                                <span class="sub-card-title">
                                    卡槽 {{ i + 1 }} {% if i == 3 %}<span class="pill pill-info">支持外部Cookie</span>{% endif %}
                                    {% if sk %}<span class="pill pill-ok">尾号 {{ sk[-4:] }}</span>{% else %}<span class="pill pill-err">未登录</span>{% endif %}
                                </span>
                                <div style="display:flex; gap:6px;">
                                    <button type="button" onclick="open189QrModal({{ i }})" class="btn btn-soft-primary btn-xs">扫码登录</button>
                                    <button type="button" onclick="const b=document.getElementById('cookie_189_box_{{ i }}'); b.style.display=b.style.display==='none'?'block':'none';" class="btn btn-soft btn-xs">手动Cookie</button>
                                </div>
                            </div>
                            <div id="cookie_189_box_{{ i }}" style="display:none; background:var(--surface); border:1px dashed var(--primary-border); border-radius:8px; padding:10px; margin-bottom:12px;">
                                <textarea id="cookie_189_input_{{ i }}" rows="2" placeholder="粘贴浏览器抓取的 cloud.189.cn Cookie（含 COOKIE_LOGIN_USER）或 JSON" style="font-size:12px; margin-bottom:8px;"></textarea>
                                <button type="button" onclick="import189Cookie({{ i }})" class="btn btn-success btn-sm btn-block">验证并导入卡槽 {{ i + 1 }} 凭证</button>
                            </div>
                            <div class="row-2">
                                <div>
                                    <label class="field-label">天翼云账号 (扫码可留空)</label>
                                    <input type="text" name="acc_user_{{ i }}" value="{{ acc.get('username', '') }}" placeholder="账号">
                                </div>
                                <div>
                                    <label class="field-label">天翼云密码 (扫码建议留空)</label>
                                    <input type="password" name="acc_pwd_{{ i }}" value="{{ acc.get('password', '') }}" placeholder="密码">
                                </div>
                            </div>
                            <div class="row-2">
                                <div>
                                    <label class="field-label">家庭云 Family ID</label>
                                    <input type="text" name="acc_fam_id_{{ i }}" value="{{ acc.get('family_id', '') }}" placeholder="Family ID">
                                </div>
                                <div>
                                    <label class="field-label">家庭云临时目录 ID</label>
                                    <input type="text" name="acc_fam_fd_{{ i }}" value="{{ acc.get('family_folder_id', '') }}" placeholder="家庭云目录 ID">
                                </div>
                            </div>
                            <div class="row-2">
                                <div>
                                    <label class="field-label">个人云播放/临时目录 ID</label>
                                    <input type="text" name="acc_per_fd_{{ i }}" value="{{ acc.get('personal_folder_id', '') }}" placeholder="个人云临时目录 ID" class="mb-0">
                                </div>
                                <div>
                                    <label class="field-label">个人云 CAS 归档目录 ID (如 /189cas)</label>
                                    <input type="text" name="acc_cas_fd_{{ i }}" value="{{ acc.get('cas_folder_id', '') }}" placeholder="个人云 CAS 归档目录 ID" class="mb-0">
                                </div>
                            </div>
                            <input type="hidden" name="acc_sk_{{ i }}" value="{{ acc.get('session_key', '') }}">
                            <input type="hidden" name="acc_cookie_{{ i }}" value="{{ acc.get('cookie', '') }}">
                        </div>
                        {% endfor %}
                    </div>
                </details>

                <!-- 5. 139 移动云盘 -->
                <details class="cfg-acc">
                    <summary>
                        <span class="acc-l"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="var(--warning)" stroke-width="1.85" stroke-linecap="round" stroke-linejoin="round"><path d="M18 10h-1.26A8 8 0 1 0 9 20h9a5 5 0 0 0 0-10z"></path></svg>139 移动云盘与双号容灾</span>
                        <svg class="acc-chev" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="6 9 12 15 18 9"></polyline></svg>
                    </summary>
                    <div class="cfg-acc-body">
                        <label class="field-label">139 首发账号策略 (失败自动滑点兜底)</label>
                        <select name="yun139_strategy">
                            <option value="slot1" {% if cfg.get('yun139_strategy', 'slot1') == 'slot1' %}selected{% endif %}>优先【卡槽 1 主号】(报错自动切卡槽 2)</option>
                            <option value="slot2" {% if cfg.get('yun139_strategy', 'slot1') == 'slot2' %}selected{% endif %}>优先【卡槽 2 备用号】(报错自动切卡槽 1)</option>
                        </select>

                        <div class="row-2">
                            <div>
                                <label class="field-label">139 控制面网关域名</label>
                                <input type="text" name="yun139_control_host" value="{{ cfg.yun139_control_host }}" placeholder="https://personal-kd-njs.yun.139.com">
                            </div>
                            <div>
                                <label class="field-label">139 本地原始 CAS 目录</label>
                                <input type="text" name="local_cas_source_dir_139" value="{{ cfg.local_cas_source_dir_139 }}">
                            </div>
                        </div>
                        <div class="row-2-always">
                            <div>
                                <label class="field-label">物理销毁延时 (秒)</label>
                                <input type="number" name="delete_delay_139" value="{{ cfg.delete_delay_139 }}">
                            </div>
                            <div>
                                <label class="field-label">直链保鲜期 (秒)</label>
                                <input type="number" name="yun139_link_expire" value="{{ cfg.get('yun139_link_expire', 7200) }}">
                            </div>
                        </div>

                        <div class="sub-card">
                            <div class="sub-card-head">
                                <span class="sub-card-title">🥇 139 主账号 (卡槽 1)</span>
                                <div style="display:flex; gap:6px; flex-wrap:wrap;">
                                    <button type="button" onclick="testRefresh139Native(1)" class="btn btn-soft-primary btn-xs">原生续期/测通</button>
                                    <button type="button" onclick="const t=document.getElementById('cookie_textarea_1'); t.style.display=t.style.display==='none'?'block':'none';" class="btn btn-soft-success btn-xs">展开/折叠 Cookie</button>
                                </div>
                            </div>
                            <textarea id="cookie_textarea_1" name="yun139_mail_cookie" rows="3" placeholder="登录 mail.10086.cn 抓取的 Cookie (含 Os_SSo_Sid 和 RMKEY)" style="display:none; font-size:12px;">{{ cfg.yun139_mail_cookie }}</textarea>
                            <div class="row-2">
                                <div><label class="field-label">手机号</label><input type="text" name="yun139_phone" value="{{ cfg.yun139_phone }}" placeholder="主号手机号"></div>
                                <div><label class="field-label">密码</label><input type="password" name="yun139_password" value="{{ cfg.yun139_password }}" placeholder="主号密码"></div>
                            </div>
                            <div class="row-2">
                                <div><label class="field-label">Base64 Token (备用)</label><input type="password" name="yun139_token" value="{{ cfg.yun139_token }}" placeholder="留空即可"></div>
                                <div><label class="field-label">临时缓存目录 ID</label><input type="text" name="yun139_temp_folder_id" value="{{ cfg.yun139_temp_folder_id }}" placeholder="留空默认根目录"></div>
                            </div>
                            <label class="field-label">云端 CAS 归档目录 ID (如 /139cas，填后分机全原生写 .cas 脱离 5255)</label>
                            <input type="text" name="yun139_cas_folder_id" value="{{ cfg.get('yun139_cas_folder_id', '') }}" placeholder="留空则回退分机本地配置或 5255" class="mb-0">
                        </div>

                        <div class="sub-card">
                            <div class="sub-card-head">
                                <span class="sub-card-title">🥈 139 备用容灾号 (卡槽 2)</span>
                                <div style="display:flex; gap:6px; flex-wrap:wrap;">
                                    <button type="button" onclick="testRefresh139Native(2)" class="btn btn-soft-primary btn-xs">原生续期/测通</button>
                                    <button type="button" onclick="const t=document.getElementById('cookie_textarea_2'); t.style.display=t.style.display==='none'?'block':'none';" class="btn btn-soft btn-xs">展开/折叠 Cookie</button>
                                </div>
                            </div>
                            <textarea id="cookie_textarea_2" name="yun139_mail_cookie_2" rows="3" placeholder="备用号 Cookie (不启用可留空)" style="display:none; font-size:12px;">{{ cfg.get('yun139_mail_cookie_2', '') }}</textarea>
                            <div class="row-2">
                                <div><label class="field-label">手机号</label><input type="text" name="yun139_phone_2" value="{{ cfg.get('yun139_phone_2', '') }}" placeholder="备用号手机号"></div>
                                <div><label class="field-label">密码</label><input type="password" name="yun139_password_2" value="{{ cfg.get('yun139_password_2', '') }}" placeholder="备用号密码"></div>
                            </div>
                            <div class="row-2">
                                <div><label class="field-label">Base64 Token (备用)</label><input type="password" name="yun139_token_2" value="{{ cfg.get('yun139_token_2', '') }}" placeholder="留空即可"></div>
                                <div><label class="field-label">临时缓存目录 ID</label><input type="text" name="yun139_temp_folder_id_2" value="{{ cfg.get('yun139_temp_folder_id_2', '') }}" placeholder="留空默认根目录"></div>
                            </div>
                            <label class="field-label">云端 CAS 归档目录 ID (如 /139cas，留空时卡槽 2 传完会自动借卡槽 1 归档 .cas)</label>
                            <input type="text" name="yun139_cas_folder_id_2" value="{{ cfg.get('yun139_cas_folder_id_2', '') }}" placeholder="可选，留空不影响视频上传" class="mb-0">
                        </div>

                        <div class="sub-card">
                            <div class="sub-card-head"><span class="sub-card-title">139 STRM 目录与 OpenList 老模式</span></div>
                            <label class="field-label">139 原生直连本地 STRM 保存路径</label>
                            <input type="text" name="local_strm_dir_139_native" value="{{ cfg.local_strm_dir_139_native }}">
                            <div class="row-2">
                                <div><label class="field-label">139 OpenList 接口 (5255)</label><input type="text" name="openlist_host_139" value="{{ cfg.openlist_host_139 }}"></div>
                                <div><label class="field-label">139 OpenList Token</label><input type="password" name="openlist_token_139" value="{{ cfg.openlist_token_139 }}"></div>
                            </div>
                            <div class="row-2">
                                <div><label class="field-label">云端 139 CAS 扫描源目录</label><input type="text" name="network_cas_path_139" value="{{ cfg.network_cas_path_139 }}" class="mb-0"></div>
                                <div><label class="field-label">139 老模式本地 STRM 路径</label><input type="text" name="local_strm_dir_139" value="{{ cfg.local_strm_dir_139 }}" class="mb-0"></div>
                            </div>
                        </div>
                    </div>
                </details>

                <!-- 6. 共享 CAS 片池 -->
                <details class="cfg-acc">
                    <summary>
                        <span class="acc-l"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="var(--purple)" stroke-width="1.85" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"></circle><line x1="2" y1="12" x2="22" y2="12"></line><path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"></path></svg>共享 CAS 片池对接</span>
                        <svg class="acc-chev" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="6 9 12 15 18 9"></polyline></svg>
                    </summary>
                    <div class="cfg-acc-body">
                        <div class="row-2-always">
                            <div>
                                <label class="field-label">启用状态</label>
                                <select name="pool_enabled">
                                    <option value="true" {% if cfg.get('pool_enabled', 'false') | string | lower == 'true' %}selected{% endif %}>开启双向同步</option>
                                    <option value="false" {% if cfg.get('pool_enabled', 'false') | string | lower != 'true' %}selected{% endif %}>关闭</option>
                                </select>
                            </div>
                            <div>
                                <label class="field-label">定时拉取 (分钟，0=手动)</label>
                                <input type="number" name="pool_sync_interval" value="{{ cfg.get('pool_sync_interval', 60) }}" min="0">
                            </div>
                        </div>
                        <label class="field-label">片池域名 / API Base URL（仅填域名自动补 /api/v1，留空回退顶部变量）</label>
                        <input type="text" name="pool_base_url" value="{{ cfg.get('pool_base_url', default_pool_base_url) }}" placeholder="{{ default_pool_base_url }}">
                        <label class="field-label">片池 API Key（仅主服保存）</label>
                        <div class="inline-group">
                            <input type="password" name="pool_api_key" value="{{ cfg.get('pool_api_key', '') }}" placeholder="填入 sharer 或 admin 角色 Key">
                            <button type="button" onclick="testSharePool()" class="btn btn-purple">验证 Key</button>
                        </div>
                        <div class="row-2">
                            <div>
                                <label class="field-label">拉取范围 (scope)</label>
                                <select name="pool_scope">
                                    <option value="others" {% if cfg.get('pool_scope', 'others') == 'others' %}selected{% endif %}>others (仅拉他人分享，推荐)</option>
                                    <option value="all" {% if cfg.get('pool_scope') == 'all' %}selected{% endif %}>all (全池，含自己上传)</option>
                                </select>
                            </div>
                            <div>
                                <label class="field-label">片池 STRM 生成模式</label>
                                <select name="pool_strm_mode">
                                    <option value="mode_a_189" {% if cfg.get('pool_strm_mode', 'mode_a_189') == 'mode_a_189' %}selected{% endif %}>模式A (189 官方秒传)</option>
                                    <option value="mode_b_189" {% if cfg.get('pool_strm_mode') == 'mode_b_189' %}selected{% endif %}>模式B (189 原生直通)</option>
                                    <option value="both_189" {% if cfg.get('pool_strm_mode') == 'both_189' %}selected{% endif %}>双轨模式 (A + B)</option>
                                </select>
                            </div>
                        </div>
                        <div class="row-2">
                            <div><label class="field-label">片池独立 CAS 目录</label><input type="text" name="pool_cas_dir" value="{{ cfg.get('pool_cas_dir', '/storage/emulated/0/Download/189cas_pool') }}"></div>
                            <div><label class="field-label">片池独立 STRM 目录</label><input type="text" name="pool_strm_dir" value="{{ cfg.get('pool_strm_dir', '/storage/emulated/0/Download/cas_strm_pool') }}"></div>
                        </div>
                        <div class="row-2">
                            <div><label class="field-label">Emby 刷新脚本路径</label><input type="text" name="pool_refresh_sh" value="{{ cfg.get('pool_refresh_sh', '/data/data/com.termux/files/home/refresh.sh') }}" class="mb-0"></div>
                            <div><label class="field-label">片池代理地址 (直连留空)</label><input type="text" name="pool_proxy" value="{{ cfg.get('pool_proxy', '') }}" placeholder="留空直连" class="mb-0"></div>
                        </div>
                    </div>
                </details>

                <!-- 7. 路径映射与全局 API -->
                <details class="cfg-acc">
                    <summary>
                        <span class="acc-l"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="var(--text-2)" stroke-width="1.85" stroke-linecap="round" stroke-linejoin="round"><path d="M22 19a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h5l2 3h9a2 2 0 0 1 2 2z"></path></svg>189 路径映射与全局基础 API</span>
                        <svg class="acc-chev" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="6 9 12 15 18 9"></polyline></svg>
                    </summary>
                    <div class="cfg-acc-body">
                        <div class="sub-card">
                            <div class="sub-card-head"><span class="sub-card-title">🌐 全局域名与 OpenList 5244</span></div>
                            <label class="field-label">基础外网域名 (Server Host)</label>
                            <input type="text" name="server_host" value="{{ cfg.server_host }}" required>
                            <div class="row-2">
                                <div><label class="field-label">189 OpenList 接口 (5244)</label><input type="text" name="openlist_host" value="{{ cfg.openlist_host }}" required></div>
                                <div><label class="field-label">189 OpenList Token</label><input type="password" name="openlist_token" value="{{ cfg.openlist_token }}" placeholder="填入 Token"></div>
                            </div>
                            <div class="row-2-always">
                                <div><label class="field-label">销毁倒计时 (秒)</label><input type="number" name="delete_delay" value="{{ cfg.delete_delay }}" required></div>
                                <div><label class="field-label">预加载护盾 (秒)</label><input type="number" name="shield_delay" value="{{ cfg.shield_delay }}" required></div>
                            </div>
                            <label class="field-label">网关直链保鲜期 (秒)</label>
                            <input type="number" name="link_expire" value="{{ cfg.get('link_expire', 120) }}" class="mb-0">
                        </div>

                        <div class="sub-card">
                            <div class="sub-card-head"><span class="sub-card-title">📁 本地与云端目录映射</span></div>
                            <label class="field-label">本地原始 CAS 源目录</label>
                            <input type="text" name="local_cas_source_dir" value="{{ cfg.local_cas_source_dir }}" required>
                            <div class="row-2">
                                <div><label class="field-label">模式A 云端 CAS 目录</label><input type="text" name="network_cas_path" value="{{ cfg.network_cas_path }}" required></div>
                                <div><label class="field-label">模式A 本地 STRM 目录</label><input type="text" name="local_strm_dir" value="{{ cfg.local_strm_dir }}" required></div>
                            </div>
                            <div class="row-2">
                                <div><label class="field-label">模式B 云端临时挂载目录</label><input type="text" name="network_cas_path_native" value="{{ cfg.network_cas_path_native }}" required></div>
                                <div><label class="field-label">模式B 本地 STRM 目录</label><input type="text" name="local_strm_dir_native" value="{{ cfg.local_strm_dir_native }}" required></div>
                            </div>
                            <div class="row-2">
                                <div><label class="field-label">常规视频云端目录</label><input type="text" name="network_media_path" value="{{ cfg.network_media_path }}" required class="mb-0"></div>
                                <div><label class="field-label">常规视频本地 STRM 目录</label><input type="text" name="local_strm_dir_media" value="{{ cfg.local_strm_dir_media }}" required class="mb-0"></div>
                            </div>
                        </div>
                    </div>
                </details>

                <!-- 8. 消息推送与 Emby 注册设置 -->
                <details class="cfg-acc">
                    <summary>
                        <span class="acc-l"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="var(--success)" stroke-width="1.85" stroke-linecap="round" stroke-linejoin="round"><path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9"></path><path d="M13.73 21a2 2 0 0 1-3.46 0"></path></svg>消息推送与 Emby 自助注册设置</span>
                        <svg class="acc-chev" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="6 9 12 15 18 9"></polyline></svg>
                    </summary>
                    <div class="cfg-acc-body">
                        <div class="sub-card">
                            <div class="sub-card-head"><span class="sub-card-title">🔔 Telegram / PushPlus 推送</span></div>
                            <label class="field-label">PushPlus Token (微信推送，留空不推)</label>
                            <input type="text" name="pushplus_token" value="{{ cfg.pushplus_token }}" placeholder="留空则不推送">
                            <div class="row-2">
                                <div><label class="field-label">Telegram Bot Token</label><input type="text" name="tg_bot_token" value="{{ cfg.tg_bot_token }}"></div>
                                <div><label class="field-label">Telegram Chat ID</label><input type="text" name="tg_chat_id" value="{{ cfg.tg_chat_id }}"></div>
                            </div>
                            <label class="field-label">Telegram 代理地址 (留空直连)</label>
                            <input type="text" name="tg_proxy" value="{{ cfg.get('tg_proxy', '') }}" placeholder="http://127.0.0.1:7890" class="mb-0">
                        </div>

                        <div class="sub-card">
                            <div class="sub-card-head"><span class="sub-card-title">👥 Emby 自助注册参数</span></div>
                            <label class="field-label">是否开放邀请注册</label>
                            <select name="reg_enabled">
                                <option value="true" {% if cfg.get('reg_enabled', 'true') | string | lower == 'true' %}selected{% endif %}>开启（凭邀请码注册）</option>
                                <option value="false" {% if cfg.get('reg_enabled', 'true') | string | lower != 'true' %}selected{% endif %}>关闭（暂停新注册）</option>
                            </select>
                            <div class="row-2">
                                <div><label class="field-label">亲友直享模板账号名</label><input type="text" name="reg_template_user" value="{{ cfg.get('reg_template_user', '') }}" placeholder="template_user"></div>
                                <div><label class="field-label">自备 189 模板账号名</label><input type="text" name="reg_template_user_byoc" value="{{ cfg.get('reg_template_user_byoc', '') }}" placeholder="template_189_only"></div>
                            </div>
                            <div class="row-2-always">
                                <div><label class="field-label">总人数上限</label><input type="number" name="reg_max_users" value="{{ cfg.get('reg_max_users', 20) }}"></div>
                                <div><label class="field-label">单号同时播放数</label><input type="number" name="reg_stream_limit" value="{{ cfg.get('reg_stream_limit', 2) }}"></div>
                            </div>
                            <label class="field-label">展示给用户的 Emby 外网地址</label>
                            <input type="text" name="reg_emby_url" value="{{ cfg.get('reg_emby_url', '') }}" placeholder="https://emby.363689.xyz" class="mb-0">
                        </div>
                    </div>
                </details>

                <div class="cfg-save-bar">
                    <span class="cfg-save-tip">所有分组字段会一并保存，折叠项不受影响</span>
                    <button type="submit" class="btn btn-primary" style="flex:1; max-width:340px; padding:11px 18px; font-size:14px;">💾 保存全部配置并即时生效</button>
                </div>
            </form>
        </section>
    </main>

    <!-- ================= Bottom App Tab Bar (Mobile) ================= -->
    <nav class="bottom-nav" aria-label="底部导航">
        <button type="button" data-tab="monitor" onclick="switchTab('monitor')" class="active">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"></polyline></svg>
            <span>监控</span>
        </button>
        <button type="button" data-tab="ops" onclick="switchTab('ops')">
            <span class="nav-badge" id="redoTotalBadge"></span>
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"><polyline points="23 4 23 10 17 10"></polyline><path d="M20.49 15a9 9 0 1 1-2.12-9.36L23 10"></path></svg>
            <span>运维</span>
        </button>
        <button type="button" data-tab="users" onclick="switchTab('users')">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"></path><circle cx="9" cy="7" r="4"></circle><path d="M23 21v-2a4 4 0 0 0-3-3.87"></path><path d="M16 3.13a4 4 0 0 1 0 7.75"></path></svg>
            <span>用户</span>
        </button>
        <button type="button" data-tab="config" onclick="switchTab('config')">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="3"></circle><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 1 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 1 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 1 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9c.26.6.85 1 1.51 1H21a2 2 0 1 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"></path></svg>
            <span>配置</span>
        </button>
    </nav>

    <!-- ================= Modals ================= -->
    <div id="shareInviteModal" class="modal-mask" onclick="if(event.target===this) closeShareInviteModal();">
        <div class="modal-box">
            <div class="modal-head">
                <h3 id="shareInvTitle" class="modal-title">分享邀请链接</h3>
                <button type="button" onclick="closeShareInviteModal()" class="btn btn-soft btn-xs">关闭</button>
            </div>
            <label class="field-label">外网注册链接（推荐发给好友）</label>
            <div class="inline-group">
                <input type="text" id="shareExtUrl" readonly style="font-size:12px;">
                <button type="button" onclick="copyTextSilently(document.getElementById('shareExtUrl').value, this)" class="btn btn-primary btn-sm">复制</button>
            </div>
            <div id="shareLanRow">
                <label class="field-label">局域网注册链接（家里 Wi-Fi 用）</label>
                <div class="inline-group">
                    <input type="text" id="shareLanUrl" readonly style="font-size:12px;">
                    <button type="button" onclick="copyTextSilently(document.getElementById('shareLanUrl').value, this)" class="btn btn-soft btn-sm">复制</button>
                </div>
            </div>
            <label class="field-label">一键转发邀请文案（含注册 + 绑盘指引）</label>
            <textarea id="shareMsgText" rows="5" readonly style="font-size:12px; line-height:1.6;"></textarea>
            <button type="button" onclick="copyTextSilently(document.getElementById('shareMsgText').value, this)" class="btn btn-success btn-block">一键复制完整邀请文案</button>
        </div>
    </div>

    <div id="qr189Modal" class="modal-mask" onclick="if(event.target===this) close189QrModal();">
        <div class="modal-box" style="max-width:360px; text-align:center;">
            <div class="modal-head">
                <h3 id="qr189Title" class="modal-title">天翼云盘 App 扫码登录</h3>
                <button type="button" onclick="close189QrModal()" class="btn btn-soft btn-xs">关闭</button>
            </div>
            <img id="qr189Img" src="" alt="QR Code" style="width:210px; height:210px; margin:8px auto; border:1px solid var(--border); border-radius:10px; display:none; background:#fff; padding:6px;">
            <div id="qr189Status" style="font-size:13px; font-weight:600; margin:12px 0; min-height:20px;"></div>
            <button type="button" onclick="close189QrModal()" class="btn btn-soft btn-block">关闭窗口</button>
        </div>
    </div>

    <div id="redoLogModal" class="modal-mask" onclick="if(event.target===this) this.style.display='none';">
        <div class="modal-box log-modal">
            <div class="modal-head">
                <h3 id="redoLogTitle" class="modal-title">节点本地重推日志</h3>
                <div style="display:flex; gap:6px;">
                    <button type="button" onclick="openRedoLogModal()" class="btn btn-primary btn-xs">刷新</button>
                    <button type="button" onclick="document.getElementById('redoLogModal').style.display='none'" class="btn btn-soft btn-xs">关闭</button>
                </div>
            </div>
            <pre id="redoLogContent" style="margin:0; background:var(--term-bg); color:var(--term-text); border:1px solid var(--term-border); padding:12px; border-radius:9px; height:52vh; max-height:440px; overflow:auto; font-family:Consolas, monospace; font-size:12px; line-height:1.55; white-space:pre-wrap; word-break:break-all;"></pre>
        </div>
    </div>

    <script>
        const SERVER_HOST_EXT = "{{ cfg.get('server_host', '') | replace('"', '') }}".replace(/\/+$/, '');
        const EMBY_PUBLIC_URL = "{{ cfg.get('reg_emby_url', '') | replace('"', '') }}".replace(/\/+$/, '');
        const INITIAL_MSG = {{ (msg or '') | tojson }};

        function escHtml(s) {
            return String(s || '').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
        }

        /* ===== Toast Notification ===== */
        function showToast(text, type='info', duration=2800) {
            const wrap = document.getElementById('toastWrap');
            if (!wrap) return;
            const el = document.createElement('div');
            el.className = 'toast ' + type;
            el.innerHTML = `<span style="word-break:break-word;">${escHtml(text)}</span>`;
            wrap.appendChild(el);
            setTimeout(() => {
                el.style.opacity = '0';
                el.style.transition = 'opacity 0.25s';
                setTimeout(() => el.remove(), 260);
            }, duration);
        }

        /* ===== Theme Toggle ===== */
        function toggleTheme() {
            const cur = document.documentElement.getAttribute('data-theme') === 'dark' ? 'dark' : 'light';
            const next = cur === 'dark' ? 'light' : 'dark';
            if (next === 'dark') document.documentElement.setAttribute('data-theme', 'dark');
            else document.documentElement.removeAttribute('data-theme');
            localStorage.setItem('cas_admin_theme', next);
            const m = document.getElementById('metaThemeColor');
            if (m) m.setAttribute('content', next === 'dark' ? '#0b1120' : '#f4f6f9');
        }

        /* ===== Tab Navigation ===== */
        let currentTab = 'monitor';
        function switchTab(tabName) {
            currentTab = tabName;
            localStorage.setItem('cas_admin_tab', tabName);
            document.body.classList.toggle('tab-monitor-active', tabName === 'monitor');
            document.querySelectorAll('.tab-panel').forEach(p => p.classList.toggle('active', p.id === 'tab-' + tabName));
            document.querySelectorAll('[data-tab]').forEach(b => b.classList.toggle('active', b.getAttribute('data-tab') === tabName));
            window.scrollTo({top: 0, behavior: 'instant'});
        }

        function applyMonitorCardState(collapsed) {
            const card = document.getElementById('monitorStatusCard');
            const txt = document.getElementById('monCollapseTxt');
            if (!card) return;
            card.classList.toggle('collapsed', !!collapsed);
            if (txt) txt.textContent = collapsed ? '展开' : '收起';
        }
        function toggleMonitorCard() {
            const card = document.getElementById('monitorStatusCard');
            if (!card) return;
            const next = !card.classList.contains('collapsed');
            localStorage.setItem('cas_mon_collapsed', next ? '1' : '0');
            applyMonitorCardState(next);
        }

        function fetchMonitorStatus() {
            fetch('/admin/status').then(r => r.json()).then(d => {
                if (!d || typeof d.cache_count === 'undefined') return;
                const cEl = document.getElementById('metricCacheCount');
                if (cEl) cEl.textContent = String(d.cache_count);
                const mcEl = document.getElementById('miniCacheCount');
                if (mcEl) mcEl.textContent = String(d.cache_count);
                const s139 = document.getElementById('metric139Status');
                if (s139) {
                    s139.innerHTML = d.has_139
                        ? '<span class="pill pill-ok">● 原生/接口就绪</span>'
                        : '<span class="pill pill-err">● 未配置接口</span>';
                }
                const m139 = document.getElementById('mini139Badge');
                if (m139) {
                    m139.className = 'pill ' + (d.has_139 ? 'pill-ok' : 'pill-err');
                    m139.textContent = d.has_139 ? '139 就绪' : '139 未配';
                }
                const grid = document.getElementById('slotGrid189');
                if (grid && Array.isArray(d.slots)) {
                    const okCnt = d.slots.filter(s => !!s.sk_tail).length;
                    const msEl = document.getElementById('miniSlotCount');
                    if (msEl) {
                        msEl.className = 'pill ' + (okCnt > 0 ? 'pill-ok' : 'pill-err');
                        msEl.textContent = `189 ${okCnt}/${d.slots.length}`;
                    }
                    grid.innerHTML = d.slots.map(s => {
                        const ok = !!s.sk_tail;
                        return `<div class="slot-pill"><span class="slot-pill-l"><span class="dot-s ${ok ? 'dot-ok' : 'dot-wait'}"></span>189 槽 ${s.slot}</span>` +
                            (ok ? `<span class="pill pill-ok">${escHtml(s.sk_tail)}</span>` : '<span class="pill pill-err">待唤醒</span>') + '</div>';
                    }).join('');
                }
            }).catch(() => {});
        }

        function refreshActiveTab() {
            if (currentTab === 'monitor') {
                fetchLogs(true);
                fetchMonitorStatus();
                showToast('状态与日志已刷新', 'info', 1500);
            } else if (currentTab === 'ops') {
                loadRedoNodes(true);
                pollHealth189();
                showToast('运维节点状态已刷新', 'info', 1500);
            } else if (currentTab === 'users') {
                loadInvites();
                loadEmbyUsers();
                showToast('用户与邀请码列表已刷新', 'info', 1500);
            } else {
                window.location.reload();
            }
        }

        function toggleAllConfigAcc(open) {
            document.querySelectorAll('details.cfg-acc').forEach(d => { d.open = !!open; });
        }

        /* ===== Terminal Controls ===== */
        let logPaused = false;
        let termFontSize = parseFloat(localStorage.getItem('cas_term_fs') || (window.innerWidth < 840 ? '11.5' : '12.5'));
        let termMode = localStorage.getItem('cas_term_mode') || (window.innerWidth >= 840 ? 'split' : 'sys');

        function applyTermFont() {
            termFontSize = Math.max(10, Math.min(16, termFontSize));
            localStorage.setItem('cas_term_fs', String(termFontSize));
            document.querySelectorAll('.console').forEach(c => { c.style.fontSize = termFontSize + 'px'; });
        }
        function adjustTermFont(delta) { termFontSize += delta; applyTermFont(); }

        function setTermMode(mode) {
            if (mode === 'split' && window.innerWidth < 840) mode = 'sys';
            termMode = mode;
            localStorage.setItem('cas_term_mode', mode);
            const wrap = document.getElementById('termBodyWrap');
            const pSys = document.getElementById('paneSys');
            const pPlay = document.getElementById('panePlay');
            wrap.classList.toggle('split-mode', mode === 'split');
            pSys.classList.toggle('show', mode === 'sys' || mode === 'split');
            pPlay.classList.toggle('show', mode === 'play' || mode === 'split');
            document.getElementById('segSys').classList.toggle('active', mode === 'sys');
            document.getElementById('segPlay').classList.toggle('active', mode === 'play');
            document.getElementById('segSplit').classList.toggle('active', mode === 'split');
        }

        function toggleLogPause() {
            logPaused = !logPaused;
            const btn = document.getElementById('btnLogPause');
            btn.textContent = logPaused ? '继续' : '暂停';
            btn.classList.toggle('active', logPaused);
        }

        function toggleTermFull() {
            const card = document.getElementById('termCard');
            const isFull = card.classList.toggle('fullscreen');
            document.getElementById('btnTermFull').textContent = isFull ? '退出' : '全屏';
            document.body.style.overflow = isFull ? 'hidden' : '';
        }

        const consoleAutoFollow = { logBoxSys: true, logBoxPlay: true };
        function _getScrollBtnFor(boxId) {
            return document.getElementById(boxId === 'logBoxSys' ? 'scrollBtnSys' : 'scrollBtnPlay');
        }
        function _updateScrollBtn(boxId) {
            const box = document.getElementById(boxId);
            const btn = _getScrollBtnFor(boxId);
            if (!box || !btn) return;
            const dist = box.scrollHeight - box.clientHeight - box.scrollTop;
            const isNearBottom = dist < 40;
            consoleAutoFollow[boxId] = isNearBottom;
            btn.classList.toggle('show', !isNearBottom && box.scrollHeight > box.clientHeight + 40);
        }
        function scrollConsoleToBottom(boxId) {
            const box = document.getElementById(boxId);
            if (!box) return;
            consoleAutoFollow[boxId] = true;
            box.scrollTo({ top: box.scrollHeight, behavior: 'smooth' });
            const btn = _getScrollBtnFor(boxId);
            if (btn) btn.classList.remove('show');
        }
        function clearConsoleLogs() {
            const target = (termMode === 'split') ? 'all' : termMode;
            fetch('/admin/logs/clear', {
                method: 'POST',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({target})
            }).then(() => {
                if (target === 'sys' || target === 'all') {
                    const b = document.getElementById('logBoxSys');
                    if (b) b.innerHTML = '';
                    consoleAutoFollow.logBoxSys = true;
                    const sb = _getScrollBtnFor('logBoxSys');
                    if (sb) sb.classList.remove('show');
                }
                if (target === 'play' || target === 'all') {
                    const b = document.getElementById('logBoxPlay');
                    if (b) b.innerHTML = '';
                    consoleAutoFollow.logBoxPlay = true;
                    const sb = _getScrollBtnFor('logBoxPlay');
                    if (sb) sb.classList.remove('show');
                }
                showToast(target === 'all' ? '已清空双屏日志' : (target === 'sys' ? '已清空系统日志' : '已清空播放链路日志'), 'info', 1600);
            }).catch(() => {});
        }
        function initConsoleScrollListeners() {
            ['logBoxSys', 'logBoxPlay'].forEach(id => {
                const box = document.getElementById(id);
                if (!box) return;
                box.addEventListener('scroll', () => _updateScrollBtn(id), { passive: true });
            });
        }

        function renderConsoleBox(boxId, logs) {
            const box = document.getElementById(boxId);
            if (!box) return;
            const shouldFollow = consoleAutoFollow[boxId] !== false && ((box.scrollHeight - box.clientHeight - box.scrollTop) < 44 || box.scrollTop === 0);
            const oldTop = box.scrollTop;
            box.innerHTML = (logs || []).map(l => {
                const cls = l.msg && l.msg.includes('✅') ? 'log-SUCCESS' : ('log-' + (l.level || 'INFO'));
                return `<div class="log-line"><span class="log-time">[${escHtml(l.time)}]</span><span class="${cls}">${escHtml(l.msg)}</span></div>`;
            }).join('');
            if (shouldFollow) {
                box.scrollTop = box.scrollHeight;
                consoleAutoFollow[boxId] = true;
                const btn = _getScrollBtnFor(boxId);
                if (btn) btn.classList.remove('show');
            } else {
                box.scrollTop = oldTop;
                _updateScrollBtn(boxId);
            }
        }

        function fetchLogs(force=false) {
            if (logPaused && !force) return;
            fetch('/admin/logs').then(r => r.json()).then(logs => renderConsoleBox('logBoxSys', logs)).catch(() => {});
            fetch('/admin/logs_play').then(r => r.json()).then(logs => renderConsoleBox('logBoxPlay', logs)).catch(() => {});
        }

        /* ===== Quick Actions ===== */
        function syncOpenList(driveType, fileType='cas') {
            fetch('/api/sync?drive=' + driveType + '&type=' + fileType)
                .then(() => showToast('云端同步指令已下发，请到「监控」查看日志', 'ok'))
                .catch(e => showToast('请求异常: ' + e, 'err'));
        }
        function syncLocalCas() {
            if (confirm('将扫描本地配置的 CAS 目录并生成双轨 STRM，确认执行？')) {
                fetch('/api/sync_local')
                    .then(() => showToast('本地 CAS 扫描指令已下发', 'ok'))
                    .catch(e => showToast('请求异常: ' + e, 'err'));
            }
        }
        function clearAllCache() {
            if (confirm('确定要清空 189 家庭云与个人云回收站及临时目录吗？')) {
                fetch('/api/clear_all', {method: 'POST'})
                    .then(() => showToast('189 全量清理指令已下发', 'ok'))
                    .catch(e => showToast('请求异常: ' + e, 'err'));
            }
        }
        function clear139Recycle() {
            if (confirm('确定要清空 139 移动云盘回收站及临时文件吗？')) {
                fetch('/api/clear_139', {method: 'POST'})
                    .then(() => showToast('139 回收站清理指令已下发', 'ok'))
                    .catch(e => showToast('请求异常: ' + e, 'err'));
            }
        }
        function testRefresh139Native(slot) {
            showToast('正在原生刷新并校验 139 卡槽 ' + slot + ' 凭证...', 'info', 2200);
            fetch('/api/139_refresh_native', {
                method: 'POST', headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({slot: slot, force: true})
            }).then(r => r.json()).then(res => {
                showToast(res.msg || '操作完成', res.code === 200 ? 'ok' : 'err', 4500);
            }).catch(e => showToast('请求异常: ' + e, 'err'));
        }
        function checkin139() {
            fetch('/api/checkin_139', {method: 'POST'})
                .then(() => showToast('139 双号签到指令已下发', 'ok'))
                .catch(e => showToast('请求异常: ' + e, 'err'));
        }
        function pullSharePool() {
            fetch('/api/pool/pull', {method: 'POST'}).then(r => r.json()).then(res => {
                showToast(res.msg || '已下发片池拉取', res.code === 200 ? 'ok' : 'err');
            }).catch(e => showToast('请求异常: ' + e, 'err'));
        }
        function cleanupPoolDuplicates() {
            if (!confirm('确定执行片池去重清理？\n\n• 严格按 (MD5, sliceMd5) 比对，不同版本/洗码版会保留。\n• 仅删除片池独立目录中的重复文件及空目录，绝不动主库。')) return;
            fetch('/api/pool/cleanup_duplicates', {method: 'POST'}).then(r => r.json()).then(res => {
                showToast(res.msg || '已下发去重清理', res.code === 200 ? 'ok' : 'err');
            }).catch(e => showToast('请求异常: ' + e, 'err'));
        }
        function testSharePool() {
            fetch('/api/pool/test', {method: 'POST'}).then(r => r.json()).then(res => {
                showToast(res.msg || '测试失败', res.code === 200 ? 'ok' : 'err', 4000);
            }).catch(e => showToast('请求异常: ' + e, 'err'));
        }

        /* ===== Manual Pool Push ===== */
        let poolLocalFilesData = [];
        let poolSelectedFilesSet = new Set();

        function searchPoolLocalCas() {
            const q = document.getElementById('poolPushQuery').value.trim();
            const sel = document.getElementById('poolPushDirSelect');
            sel.innerHTML = '<option value="">正在扫描本地 189 CAS 目录...</option>';
            fetch('/api/pool/search_local?q=' + encodeURIComponent(q))
                .then(r => r.json()).then(res => {
                    if (res.code !== 200) {
                        sel.innerHTML = '<option value="">' + escHtml(res.msg || '扫描失败') + '</option>';
                        _hidePoolPushFileBox();
                        return;
                    }
                    const list = res.data || [];
                    if (list.length === 0) {
                        sel.innerHTML = '<option value="">未找到包含 .cas 的匹配目录</option>';
                        _hidePoolPushFileBox();
                        return;
                    }
                    sel.innerHTML = list.map(it =>
                        `<option value="${escHtml(it.rel_dir)}">${escHtml(it.rel_dir)} (${it.count} 个 .cas)</option>`
                    ).join('');
                    loadPoolLocalFiles();
                }).catch(e => {
                    sel.innerHTML = '<option value="">请求异常: ' + escHtml(e) + '</option>';
                });
        }

        function loadPoolLocalFiles() {
            const rel_dir = document.getElementById('poolPushDirSelect').value;
            const box = document.getElementById('poolPushFileBox');
            if (!rel_dir) {
                box.style.display = 'none';
                poolLocalFilesData = [];
                poolSelectedFilesSet.clear();
                return;
            }
            box.style.display = 'block';
            document.getElementById('poolPushFileFilter').value = '';
            document.getElementById('poolPushFileList').innerHTML = '<div style="color:var(--text-3); padding:6px;">正在读取目录内的 .cas 文件列表...</div>';
            fetch('/api/pool/list_local_files?rel_dir=' + encodeURIComponent(rel_dir))
                .then(r => r.json()).then(res => {
                    if (res.code !== 200) {
                        document.getElementById('poolPushFileList').innerHTML = '<div style="color:var(--danger-text); padding:6px;">' + escHtml(res.msg || '读取失败') + '</div>';
                        return;
                    }
                    poolLocalFilesData = res.data || [];
                    poolSelectedFilesSet = new Set(poolLocalFilesData.map(it => it.rel_file));
                    renderPoolLocalFiles();
                }).catch(e => {
                    document.getElementById('poolPushFileList').innerHTML = '<div style="color:var(--danger-text); padding:6px;">请求异常: ' + escHtml(e) + '</div>';
                });
        }

        function renderPoolLocalFiles() {
            const kw = (document.getElementById('poolPushFileFilter').value || '').trim().toLowerCase();
            const visible = kw ? poolLocalFilesData.filter(it => it.rel_file.toLowerCase().includes(kw)) : poolLocalFilesData;
            document.getElementById('poolPushFileCount').textContent = `已选 ${poolSelectedFilesSet.size} / ${poolLocalFilesData.length}`;
            const listEl = document.getElementById('poolPushFileList');
            if (visible.length === 0) {
                listEl.innerHTML = '<div style="color:var(--text-3); padding:6px;">当前筛选条件下无匹配文件</div>';
                return;
            }
            listEl.innerHTML = visible.map(it => {
                const checked = poolSelectedFilesSet.has(it.rel_file) ? 'checked' : '';
                return `<label class="check-row" style="padding:5px 2px; border-bottom:1px dashed var(--border); margin-bottom:0; font-size:12px;">
                    <input type="checkbox" ${checked} data-rf="${escHtml(it.rel_file)}" onchange="onPoolFileCheck(this)">
                    <span style="word-break:break-all;">${escHtml(it.rel_file)}</span>
                </label>`;
            }).join('');
        }

        function onPoolFileCheck(el) {
            const rf = el.getAttribute('data-rf');
            if (el.checked) poolSelectedFilesSet.add(rf);
            else poolSelectedFilesSet.delete(rf);
            document.getElementById('poolPushFileCount').textContent = `已选 ${poolSelectedFilesSet.size} / ${poolLocalFilesData.length}`;
        }

        function togglePoolVisibleFiles(selectAll) {
            const kw = (document.getElementById('poolPushFileFilter').value || '').trim().toLowerCase();
            const visible = kw ? poolLocalFilesData.filter(it => it.rel_file.toLowerCase().includes(kw)) : poolLocalFilesData;
            visible.forEach(it => {
                if (selectAll) poolSelectedFilesSet.add(it.rel_file);
                else poolSelectedFilesSet.delete(it.rel_file);
            });
            renderPoolLocalFiles();
        }

        function _hidePoolPushFileBox() {
            document.getElementById('poolPushFileFilter').value = '';
            document.getElementById('poolPushFileList').innerHTML = '';
            document.getElementById('poolPushFileCount').textContent = '';
            document.getElementById('poolPushFileBox').style.display = 'none';
            poolLocalFilesData = [];
            poolSelectedFilesSet.clear();
        }

        function resetPoolPushForm() {
            document.getElementById('poolPushQuery').value = '';
            document.getElementById('poolPushDirSelect').innerHTML = '<option value="">-- 请先搜索并选择要推送的目录 --</option>';
            document.getElementById('poolPushRemux').checked = false;
            _hidePoolPushFileBox();
        }

        function pushSelectedPoolLocal() {
            const rel_dir = document.getElementById('poolPushDirSelect').value;
            const is_remux = document.getElementById('poolPushRemux').checked;
            if (!rel_dir) { showToast('请先搜索并选择一个本地 CAS 目录', 'err'); return; }
            const files = Array.from(poolSelectedFilesSet);
            if (files.length === 0) { showToast('请至少勾选 1 个要推送的 .cas 文件', 'err'); return; }
            if (!confirm(`确定手动推送已勾选的 ${files.length} 个 .cas 到共享片池？\n\n目录: ${rel_dir}\n洗码标记: ${is_remux ? '是' : '否'}`)) return;
            fetch('/api/pool/push_local', {
                method: 'POST',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({rel_dir, is_remux, files})
            }).then(r => r.json()).then(res => {
                showToast(res.msg || '已提交推送', res.code === 200 ? 'ok' : 'err', 3500);
                if (res.code === 200) resetPoolPushForm();
            }).catch(e => showToast('请求异常: ' + e, 'err'));
        }

        /* ===== Invites & Emby Users ===== */
        function loadInvites() {
            fetch('/api/invites').then(r => r.json()).then(res => {
                const box = document.getElementById('inviteList');
                if (!res.data || res.data.length === 0) {
                    box.innerHTML = '<div style="color:var(--text-3); padding:8px 0; font-size:13px;">暂无邀请码，点击上方按钮即可生成。</div>';
                    return;
                }
                box.innerHTML = res.data.map(it => {
                    const exhausted = it.used_count >= it.max_uses;
                    const planBadge = it.plan === 'byoc'
                        ? '<span class="pill pill-info">自备189</span>'
                        : '<span class="pill pill-warn">直享主服</span>';
                    const statusBadge = exhausted
                        ? '<span class="pill pill-muted">已用完</span>'
                        : `<span class="pill pill-ok">可用 ${it.used_count}/${it.max_uses}</span>`;
                    const subParts = [];
                    if (it.note) subParts.push('备注: ' + it.note);
                    if (it.used_by && it.used_by.length) subParts.push('已注册: ' + it.used_by.join(', '));
                    return `<div class="list-item">
                        <div class="list-main">
                            <div class="list-title-row"><code>${escHtml(it.code)}</code> ${planBadge} ${statusBadge}</div>
                            ${subParts.length ? `<div class="list-sub">${escHtml(subParts.join(' · '))}</div>` : ''}
                        </div>
                        <div class="list-actions">
                            ${exhausted ? '' : `<button type="button" onclick="openShareInviteModal('${escHtml(it.code)}', '${escHtml(it.plan || 'main')}')" class="btn btn-soft-primary btn-xs">分享</button>`}
                            <button type="button" onclick="deleteInvite('${escHtml(it.code)}')" class="btn btn-soft-danger btn-xs">作废</button>
                        </div>
                    </div>`;
                }).join('');
            }).catch(() => {});
        }

        function createInvites() {
            const plan = document.getElementById('invPlan').value;
            const note = document.getElementById('invNote').value.trim();
            const max_uses = parseInt(document.getElementById('invMaxUses').value || '1', 10);
            const count = parseInt(document.getElementById('invCount').value || '1', 10);
            fetch('/api/invites/create', {
                method: 'POST',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({plan, note, max_uses, count})
            }).then(r => r.json()).then(res => {
                document.getElementById('invNote').value = '';
                loadInvites();
                showToast(`已生成 ${(res.codes || []).length || count} 个邀请码`, 'ok');
            }).catch(e => showToast('生成失败: ' + e, 'err'));
        }

        function deleteInvite(code) {
            if (!confirm('确定作废邀请码 ' + code + ' ？')) return;
            fetch('/api/invites/delete', {
                method: 'POST',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({code})
            }).then(() => { loadInvites(); showToast('邀请码已作废', 'info'); });
        }

        function loadEmbyUsers() {
            const box = document.getElementById('embyUserList');
            fetch('/api/emby_users').then(r => r.json()).then(res => {
                if (res.code !== 200 || !res.data) {
                    box.innerHTML = '<div style="color:var(--danger-text);">' + escHtml(res.msg || '获取用户列表失败') + '</div>';
                    return;
                }
                if (res.data.length === 0) {
                    box.innerHTML = '<div style="color:var(--text-3);">暂无 Emby 用户</div>';
                    return;
                }
                box.innerHTML = res.data.map(u => {
                    const roleTag = u.is_admin ? '<span class="pill pill-purple">管理员</span>' : '';
                    const disTag = u.is_disabled ? '<span class="pill pill-err">已禁用</span>' : '';
                    const modeTag = u.mode === 'byoc'
                        ? '<span class="pill pill-info">自备189</span>'
                        : '<span class="pill pill-warn">主服卡槽</span>';
                    let bindSub = '';
                    if (u.mode === 'byoc') {
                        bindSub = u.bound
                            ? `<div class="list-sub" style="color:var(--success-text);">已绑${u.auth_type==='password'?'账密':'扫码'} · 尾号 ${escHtml(u.sk_tail||'****')} · ${u.has_family?'家庭+个人':'个人'}</div>`
                            : '<div class="list-sub" style="color:var(--danger-text);">尚未绑定 189 网盘</div>';
                    }
                    const escName = String(u.name || '').replace(/\\/g, '\\\\').replace(/'/g, "\\'");
                    let btns = '';
                    if (!u.is_admin) {
                        const nextMode = u.mode === 'byoc' ? 'main' : 'byoc';
                        const nextTxt = u.mode === 'byoc' ? '切主服' : '切自备';
                        btns += `<button type="button" onclick="setEmbyUserMode('${escHtml(u.id)}','${escName}','${nextMode}')" class="btn btn-soft-primary btn-xs">${nextTxt}</button>`;
                        if (u.bound) {
                            btns += `<button type="button" onclick="refreshEmbyUser189('${escHtml(u.id)}')" class="btn btn-soft-success btn-xs">续期</button>`;
                            btns += `<button type="button" onclick="unbindEmbyUser189('${escHtml(u.id)}','${escName}')" class="btn btn-soft btn-xs">解绑</button>`;
                        }
                        btns += `<button type="button" onclick="toggleDisableEmbyUser('${escHtml(u.id)}',${!u.is_disabled},'${escName}')" class="btn ${u.is_disabled?'btn-soft-success':'btn-soft-danger'} btn-xs">${u.is_disabled?'启用':'禁用'}</button>`;
                    }
                    return `<div class="list-item">
                        <div class="list-main">
                            <div class="list-title-row"><b>${escHtml(u.name)}</b> ${roleTag} ${disTag} ${modeTag}</div>
                            ${bindSub}
                        </div>
                        <div class="list-actions">${btns}</div>
                    </div>`;
                }).join('');
            }).catch(e => { box.innerHTML = '<div style="color:var(--danger-text);">请求异常: ' + escHtml(e) + '</div>'; });
        }

        function setEmbyUserMode(id, name, mode) {
            fetch('/api/emby_users/set_mode', {method:'POST', headers:{'Content-Type':'application/json'}, body:JSON.stringify({id, name, mode})})
                .then(r => r.json()).then(() => { loadEmbyUsers(); showToast('已切换用户网盘路由', 'ok'); });
        }
        function refreshEmbyUser189(id) {
            fetch('/api/emby_users/refresh', {method:'POST', headers:{'Content-Type':'application/json'}, body:JSON.stringify({id})})
                .then(r => r.json()).then(res => { showToast(res.msg || '操作完成', res.code===200 ? 'ok' : 'err'); loadEmbyUsers(); });
        }
        function unbindEmbyUser189(id, name) {
            if (!confirm('确定解绑用户 ' + name + ' 的 189 网盘凭证？')) return;
            fetch('/api/emby_users/unbind', {method:'POST', headers:{'Content-Type':'application/json'}, body:JSON.stringify({id, name})})
                .then(r => r.json()).then(() => { loadEmbyUsers(); showToast('已解绑 189 凭证', 'info'); });
        }
        function toggleDisableEmbyUser(id, disable, name) {
            if (!confirm('确定' + (disable?'禁用':'启用') + ' Emby 用户 ' + name + ' ？')) return;
            fetch('/api/emby_users/toggle_disable', {method:'POST', headers:{'Content-Type':'application/json'}, body:JSON.stringify({id, disable})})
                .then(r => r.json()).then(res => {
                    if (res.code !== 200) showToast(res.msg || '操作失败', 'err');
                    else showToast((disable?'已禁用 ':'已启用 ') + name, 'ok');
                    loadEmbyUsers();
                });
        }

        /* ===== Copy & Share Modal ===== */
        function copyTextSilently(text, btnEl) {
            const done = () => {
                showToast('已复制到剪贴板', 'ok', 1600);
                if (btnEl) {
                    const old = btnEl.dataset.orig || btnEl.textContent;
                    btnEl.dataset.orig = old;
                    btnEl.textContent = '已复制';
                    setTimeout(() => { btnEl.textContent = old; }, 1400);
                }
            };
            if (navigator.clipboard && window.isSecureContext) {
                navigator.clipboard.writeText(text).then(done).catch(() => _fallbackCopy(text, done));
            } else {
                _fallbackCopy(text, done);
            }
        }
        function _fallbackCopy(text, onDone) {
            const ta = document.createElement('textarea');
            ta.value = text; ta.style.position = 'fixed'; ta.style.left = '-9999px';
            document.body.appendChild(ta); ta.focus(); ta.select();
            try { document.execCommand('copy'); onDone(); } catch (e) {}
            document.body.removeChild(ta);
        }
        function closeShareInviteModal() { document.getElementById('shareInviteModal').style.display = 'none'; }
        function openShareInviteModal(code, plan) {
            const extBase = SERVER_HOST_EXT || window.location.origin;
            const lanBase = window.location.origin;
            const extUrl = extBase + '/register?code=' + encodeURIComponent(code);
            const lanUrl = lanBase + '/register?code=' + encodeURIComponent(code);
            const bindUrl = extBase + '/my_cloud';
            let shareMsg = '';
            if (plan === 'byoc') {
                shareMsg = `🎬 邀请你加入私人 Emby 影库（自备 189 网盘版）\n` +
                    `1️⃣ 点击注册账号：${extUrl}\n` +
                    `2️⃣ 注册后绑定你的 189 网盘（支持扫码）：${bindUrl}\n` +
                    (EMBY_PUBLIC_URL ? `3️⃣ Emby 客户端地址：${EMBY_PUBLIC_URL}\n` : '') +
                    `💡 绑定后消耗你自己的天翼云流量，不限速畅看全库！`;
            } else {
                shareMsg = `🎬 邀请你加入私人 Emby 影库（亲友直享版）\n` +
                    `👉 点击开通账号：${extUrl}\n` +
                    (EMBY_PUBLIC_URL ? `📺 Emby 客户端地址：${EMBY_PUBLIC_URL}\n` : '') +
                    `💡 开通后直接登录 Emby 客户端即可观影。`;
            }
            document.getElementById('shareInvTitle').textContent = (plan === 'byoc' ? '自备189邀请码：' : '亲友直享码：') + code;
            document.getElementById('shareExtUrl').value = extUrl;
            document.getElementById('shareLanUrl').value = lanUrl;
            document.getElementById('shareMsgText').value = shareMsg;
            document.getElementById('shareLanRow').style.display = (extUrl === lanUrl) ? 'none' : 'block';
            document.getElementById('shareInviteModal').style.display = 'flex';
        }

        /* ===== 189 QR & Cookie Import ===== */
        let qrPollTimer = null;
        function close189QrModal() {
            if (qrPollTimer) { clearInterval(qrPollTimer); qrPollTimer = null; }
            document.getElementById('qr189Modal').style.display = 'none';
        }
        function open189QrModal(slotIdx) {
            close189QrModal();
            const modal = document.getElementById('qr189Modal');
            const title = document.getElementById('qr189Title');
            const img = document.getElementById('qr189Img');
            const status = document.getElementById('qr189Status');
            title.textContent = '天翼云盘扫码登录（卡槽 ' + (slotIdx + 1) + '）';
            img.style.display = 'none'; img.src = '';
            status.style.color = 'var(--primary)';
            status.textContent = '正在向天翼云申请登录二维码...';
            modal.style.display = 'flex';

            fetch('/api/189_qr/start', {
                method: 'POST', headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({slot: slotIdx})
            }).then(r => r.json()).then(res => {
                if (res.code !== 200 || !res.qr_img) {
                    status.style.color = 'var(--danger-text)';
                    status.textContent = '获取二维码失败：' + (res.msg || '未知错误');
                    return;
                }
                img.src = res.qr_img; img.style.display = 'block';
                status.textContent = '请打开手机天翼云盘 App 扫一扫确认登录...';
                const token = res.token;
                qrPollTimer = setInterval(() => {
                    fetch('/api/189_qr/poll', {
                        method: 'POST', headers: {'Content-Type': 'application/json'},
                        body: JSON.stringify({token: token})
                    }).then(r => r.json()).then(pr => {
                        if (pr.status === 'waiting') { status.style.color = 'var(--primary)'; status.textContent = pr.msg; }
                        else if (pr.status === 'scanned') { status.style.color = 'var(--warning-text)'; status.textContent = pr.msg; }
                        else if (pr.status === 'success') {
                            clearInterval(qrPollTimer); qrPollTimer = null;
                            status.style.color = 'var(--success-text)';
                            status.textContent = pr.msg + ' 正在刷新...';
                            setTimeout(() => { window.location.href = '/admin?msg=' + encodeURIComponent(pr.msg); }, 900);
                        } else {
                            clearInterval(qrPollTimer); qrPollTimer = null;
                            status.style.color = 'var(--danger-text)';
                            status.textContent = pr.msg || '二维码已失效';
                        }
                    }).catch(() => {});
                }, 2000);
            }).catch(err => {
                status.style.color = 'var(--danger-text)';
                status.textContent = '请求异常：' + err;
            });
        }
        function import189Cookie(slotIdx) {
            const el = document.getElementById('cookie_189_input_' + slotIdx);
            const raw = el.value.trim();
            if (!raw) { showToast('请先粘贴 Cookie 内容', 'err'); return; }
            fetch('/api/189_cookie', {
                method: 'POST', headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({slot: slotIdx, cookie: raw})
            }).then(r => r.json()).then(res => {
                if (res.code === 200) {
                    showToast(res.msg, 'ok');
                    setTimeout(() => { window.location.href = '/admin?msg=' + encodeURIComponent(res.msg); }, 700);
                } else {
                    showToast('导入失败：' + (res.msg || '未知错误'), 'err');
                }
            }).catch(e => showToast('请求异常：' + e, 'err'));
        }

        /* ===== 189 Health Check ===== */
        let h189PollTimer = null;
        let h189AutoClearTimer = null;
        let h189SeenRunning = false;
        let h189LastData = null;
        const H189_SOURCE_LABELS = {
            strm: '主库 STRM',
            cas: '主库 CAS',
            pool_strm: '片池 STRM',
            pool_cas: '片池 CAS'
        };

        function onHealth189SourceChange() {
            document.getElementById('h189DirSelect').innerHTML = '<option value="">-- 请先搜索并选择要体检的剧集或电影 --</option>';
        }

        function _cancelH189AutoClear() {
            if (h189AutoClearTimer) { clearTimeout(h189AutoClearTimer); h189AutoClearTimer = null; }
        }

        function resetHealth189Form() {
            _cancelH189AutoClear();
            h189SeenRunning = false;
            h189LastData = null;
            document.getElementById('h189Query').value = '';
            document.getElementById('h189DirSelect').innerHTML = '<option value="">-- 请先搜索并选择要体检的剧集或电影 --</option>';
            document.getElementById('h189ShowAll').checked = false;
            document.getElementById('h189Summary').innerHTML = '';
            document.getElementById('h189Current').textContent = '';
            document.getElementById('h189List').innerHTML = '';
            document.getElementById('h189ProgressBox').style.display = 'none';
            document.getElementById('h189StartBtn').disabled = false;
            document.getElementById('h189StopBtn').style.display = 'none';
            document.getElementById('h189ClearBtn').style.display = 'none';
            document.getElementById('h189DelAllBtn').style.display = 'none';
        }

        function clearHealth189(silent=false) {
            _cancelH189AutoClear();
            fetch('/api/health189/clear', {method: 'POST'})
                .then(r => r.json()).then(res => {
                    if (res.code !== 200) {
                        if (!silent) showToast(res.msg || '清空失败', 'err');
                        return;
                    }
                    resetHealth189Form();
                    if (!silent) showToast('体检记录已清空', 'info', 1800);
                }).catch(e => {
                    if (!silent) showToast('请求异常: ' + e, 'err');
                });
        }

        function searchHealth189() {
            const source = document.getElementById('h189Source').value;
            const q = document.getElementById('h189Query').value.trim();
            const sel = document.getElementById('h189DirSelect');
            sel.innerHTML = '<option value="">正在扫描目录...</option>';
            fetch('/api/health189/search?source=' + encodeURIComponent(source) + '&q=' + encodeURIComponent(q))
                .then(r => r.json()).then(res => {
                    if (res.code !== 200) { sel.innerHTML = '<option value="">' + escHtml(res.msg || '搜索失败') + '</option>'; return; }
                    const list = res.data || [];
                    if (list.length === 0) { sel.innerHTML = '<option value="">未找到匹配目录，请换个关键词</option>'; return; }
                    sel.innerHTML = list.map(it =>
                        `<option value="${escHtml(it.rel_dir)}">${escHtml(it.rel_dir)} (${it.count} 个文件)</option>`
                    ).join('');
                }).catch(e => { sel.innerHTML = '<option value="">请求异常: ' + escHtml(e) + '</option>'; });
        }

        function startHealth189() {
            const source = document.getElementById('h189Source').value;
            const rel_dir = document.getElementById('h189DirSelect').value;
            if (!rel_dir) { showToast('请先搜索并选择一个目录', 'err'); return; }
            fetch('/api/health189/start', {
                method: 'POST', headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({source, rel_dir})
            }).then(r => r.json()).then(res => {
                if (res.code !== 200) { showToast(res.msg || '启动失败', 'err'); return; }
                _cancelH189AutoClear();
                h189SeenRunning = true;
                showToast('无痕体检已启动', 'ok');
                pollHealth189();
                if (!h189PollTimer) h189PollTimer = setInterval(pollHealth189, 1500);
            }).catch(e => showToast('请求异常: ' + e, 'err'));
        }

        function stopHealth189() {
            fetch('/api/health189/stop', {method: 'POST'}).then(() => { pollHealth189(); showToast('已发送停止指令', 'info'); });
        }

        function pollHealth189() {
            fetch('/api/health189/status').then(r => r.json()).then(res => {
                if (res.code !== 200 || !res.data) return;
                const d = res.data;
                h189LastData = d;
                const box = document.getElementById('h189ProgressBox');
                const startBtn = document.getElementById('h189StartBtn');
                const stopBtn = document.getElementById('h189StopBtn');
                const clearBtn = document.getElementById('h189ClearBtn');
                if (!d.running && d.total === 0 && (!d.items || d.items.length === 0)) {
                    box.style.display = 'none';
                    startBtn.disabled = false;
                    stopBtn.style.display = 'none';
                    clearBtn.style.display = 'none';
                    h189LastData = null;
                    return;
                }
                if (d.running) {
                    _cancelH189AutoClear();
                    h189SeenRunning = true;
                }
                box.style.display = 'block';
                startBtn.disabled = !!d.running;
                stopBtn.style.display = d.running ? 'inline-flex' : 'none';
                clearBtn.style.display = d.running ? 'none' : 'inline-flex';
                const statusBadge = d.running
                    ? '<span class="pill pill-info">体检中</span>'
                    : '<span class="pill pill-ok">已结束</span>';
                const srcTag = `<span class="pill pill-muted">${escHtml(H189_SOURCE_LABELS[d.source] || d.source || '')}</span>`;
                document.getElementById('h189Summary').innerHTML =
                    `${statusBadge} ${srcTag} <code>${escHtml(d.rel_dir)}</code> · ${d.checked}/${d.total} · ` +
                    `<span style="color:var(--success-text);">存活 ${d.ok_count}</span> · ` +
                    `<span style="color:var(--danger-text);">失效 ${d.dead_count}</span>` +
                    (d.error_count ? ` · <span style="color:var(--warning-text);">异常 ${d.error_count}</span>` : '');
                document.getElementById('h189Current').textContent = d.running && d.current_file ? ('当前检测: ' + d.current_file) : '';
                renderHealth189Items();
                if (!d.running && h189PollTimer) { clearInterval(h189PollTimer); h189PollTimer = null; }
                if (!d.running && h189SeenRunning) {
                    h189SeenRunning = false;
                    const deadLeft = (d.items || []).filter(it => (it.status === 'dead' || it.status === 'blacklist') && !it.deleted).length;
                    if (deadLeft === 0 && !d.error_count && !d.skipped_count) {
                        showToast('体检完成，全部存活（20 秒后自动清空记录）', 'ok', 3500);
                        _cancelH189AutoClear();
                        h189AutoClearTimer = setTimeout(() => {
                            if (!document.getElementById('h189ShowAll').checked) {
                                clearHealth189(true);
                            }
                        }, 20000);
                    }
                }
            }).catch(() => {});
        }

        function renderHealth189Items() {
            if (!h189LastData) return;
            const items = h189LastData.items || [];
            const showAll = document.getElementById('h189ShowAll').checked;
            const deadUndeleted = items.filter(it => (it.status === 'dead' || it.status === 'blacklist') && !it.deleted);
            const delAllBtn = document.getElementById('h189DelAllBtn');
            delAllBtn.style.display = (!h189LastData.running && deadUndeleted.length > 0) ? 'inline-flex' : 'none';
            delAllBtn.textContent = `一键联动删除失效项 (${deadUndeleted.length})`;
            const visible = showAll ? items : items.filter(it => it.status !== 'ok');
            const listEl = document.getElementById('h189List');
            if (visible.length === 0) {
                listEl.innerHTML = h189LastData.running
                    ? '<div style="color:var(--text-3); padding:6px 0;">暂未发现失效文件，持续检测中...</div>'
                    : '<div style="color:var(--success-text); font-weight:600; padding:6px 0;">该目录下已检文件在 189 秒传池中全部存活！</div>';
                return;
            }
            listEl.innerHTML = visible.map((it) => {
                const idx = items.indexOf(it);
                let tag = '<span class="pill pill-ok">存活</span>';
                if (it.status === 'blacklist') tag = '<span class="pill pill-err">黑名单</span>';
                else if (it.status === 'dead') tag = '<span class="pill pill-err">已掉种</span>';
                else if (it.status === 'error') tag = '<span class="pill pill-warn">异常</span>';
                else if (it.status === 'skipped') tag = '<span class="pill pill-muted">跳过</span>';
                let actionBtn = '';
                if (it.status === 'dead' || it.status === 'blacklist') {
                    actionBtn = it.deleted
                        ? '<span class="pill pill-muted">已清理</span>'
                        : `<button type="button" onclick="deleteOneHealth189(${idx})" class="btn btn-soft-danger btn-xs">联动删除</button>`;
                }
                return `<div class="list-item" style="padding:7px 0;">
                    <div class="list-main">
                        <div class="list-title-row">${tag} <b style="word-break:break-all;">${escHtml(it.rel_path)}</b></div>
                        <div class="list-sub">${it.size_str ? escHtml(it.size_str) + ' · ' : ''}${escHtml(it.msg)}</div>
                    </div>
                    <div class="list-actions">${actionBtn}</div>
                </div>`;
            }).join('');
        }

        function deleteOneHealth189(idx) {
            if (!h189LastData || !h189LastData.items || !h189LastData.items[idx]) return;
            const it = h189LastData.items[idx];
            if (!confirm(`确定联动删除失效文件？\n\n${it.rel_path}\n\n将同时清理本地 STRM 与同 MD5 的本地 CAS。`)) return;
            _doDeleteHealth189([{abs_path: it.abs_path, md5: it.md5}]);
        }

        function deleteAllDeadHealth189() {
            if (!h189LastData || !h189LastData.items) return;
            const targets = h189LastData.items.filter(it => (it.status === 'dead' || it.status === 'blacklist') && !it.deleted)
                .map(it => ({abs_path: it.abs_path, md5: it.md5}));
            if (targets.length === 0) return;
            if (!confirm(`确定一键联动删除全部 ${targets.length} 个失效文件？`)) return;
            _doDeleteHealth189(targets);
        }

        function _doDeleteHealth189(itemsPayload) {
            fetch('/api/health189/delete', {
                method: 'POST', headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({items: itemsPayload})
            }).then(r => r.json()).then(res => {
                showToast(res.msg || '操作完成', res.code === 200 ? 'ok' : 'err', 3500);
                if (res.code === 200) {
                    pollHealth189();
                    fetch('/api/health189/status').then(sr => sr.json()).then(sres => {
                        if (sres.code !== 200 || !sres.data) return;
                        const d = sres.data;
                        const deadLeft = (d.items || []).filter(it => (it.status === 'dead' || it.status === 'blacklist') && !it.deleted).length;
                        if (!d.running && deadLeft === 0) {
                            _cancelH189AutoClear();
                            h189AutoClearTimer = setTimeout(() => clearHealth189(true), 1800);
                        }
                    }).catch(() => {});
                }
            }).catch(e => showToast('请求异常: ' + e, 'err'));
        }

        /* ===== Multi-Node Redo Center ===== */
        let redoNodesCache = [];
        let redoActiveNodeIdx = 0;
        let redoCurrentTasks = [];
        let redoSelectedSet = new Set();

        function updateRedoSelectUI() {
            const total = redoCurrentTasks.length;
            const selCnt = redoSelectedSet.size;
            const allBtn = document.getElementById('redoToggleAllBtn');
            const pushBtn = document.getElementById('redoBatchPushBtn');
            if (allBtn) {
                allBtn.style.display = total > 0 ? 'inline-flex' : 'none';
                allBtn.textContent = (selCnt > 0 && selCnt === total) ? '取消全选' : '全选';
            }
            if (pushBtn) {
                pushBtn.textContent = selCnt > 0 ? `重推已选 (${selCnt})` : '一键顺序全推';
            }
        }
        function toggleRedoSelect(idx, checked) {
            if (checked) redoSelectedSet.add(idx);
            else redoSelectedSet.delete(idx);
            const card = document.getElementById('redo_card_' + idx);
            if (card) card.classList.toggle('selected', !!checked);
            updateRedoSelectUI();
        }
        function toggleAllRedoSelect() {
            const total = redoCurrentTasks.length;
            if (total === 0) return;
            const selectAll = redoSelectedSet.size < total;
            redoSelectedSet.clear();
            for (let i = 0; i < total; i++) {
                if (selectAll) redoSelectedSet.add(i);
                const cb = document.getElementById('redo_chk_' + i);
                if (cb) cb.checked = selectAll;
                const card = document.getElementById('redo_card_' + i);
                if (card) card.classList.toggle('selected', selectAll);
            }
            updateRedoSelectUI();
        }

        function updateRedoBadge() {
            const total = redoNodesCache.reduce((acc, n) => acc + (n.online ? (n.count || 0) : 0), 0);
            const badge = document.getElementById('redoTotalBadge');
            if (!badge) return;
            if (total > 0) {
                badge.textContent = total > 99 ? '99+' : String(total);
                badge.style.display = 'inline-block';
            } else {
                badge.style.display = 'none';
            }
        }

        function loadRedoNodes(keepCurrent=false) {
            const tabsEl = document.getElementById('redoNodeTabs');
            if (!keepCurrent) tabsEl.innerHTML = '<span style="font-size:12px; color:var(--text-3);">正在探测各节点在线状态...</span>';
            fetch('/api/redo/nodes').then(r => r.json()).then(res => {
                if (res.code !== 200) {
                    tabsEl.innerHTML = '<span style="color:var(--danger-text); font-size:12px;">加载节点失败: ' + escHtml(res.msg) + '</span>';
                    return;
                }
                redoNodesCache = res.data || [];
                updateRedoBadge();
                if (redoNodesCache.length === 0) {
                    tabsEl.innerHTML = '<span style="color:var(--text-3); font-size:12px;">尚未配置重推节点，请到「配置」页填写并保存。</span>';
                    document.getElementById('redoNodeBar').style.display = 'none';
                    document.getElementById('redoTaskList').innerHTML = '';
                    return;
                }
                if (redoActiveNodeIdx >= redoNodesCache.length) redoActiveNodeIdx = 0;
                renderRedoNodeTabs();
                loadRedoTasks(redoActiveNodeIdx);
            }).catch(e => {
                tabsEl.innerHTML = '<span style="color:var(--danger-text); font-size:12px;">请求异常: ' + escHtml(e) + '</span>';
            });
        }

        function renderRedoNodeTabs() {
            const tabsEl = document.getElementById('redoNodeTabs');
            tabsEl.innerHTML = redoNodesCache.map((n, i) => {
                const active = (i === redoActiveNodeIdx);
                const cls = 'node-chip' + (active ? ' active' : (!n.online ? ' offline' : ''));
                const dot = `<span class="dot-s ${n.online ? 'dot-ok' : 'dot-wait'}"></span>`;
                const cntTxt = n.online ? `(${n.count})` : '(离线)';
                const qBadge = n.queue_running ? ' ⏳' : '';
                return `<button type="button" onclick="selectRedoNode(${i})" class="${cls}">${dot}${escHtml(n.name)} ${cntTxt}${qBadge}</button>`;
            }).join('');
        }

        function selectRedoNode(idx) {
            redoActiveNodeIdx = idx;
            renderRedoNodeTabs();
            loadRedoTasks(idx);
        }

        function loadRedoProcs(idx, notifyEmpty=false) {
            const box = document.getElementById('redoProcBar');
            const titleEl = document.getElementById('redoProcTitle');
            const listEl = document.getElementById('redoProcList');
            const killAllBtn = document.getElementById('redoKillAllProcBtn');
            if (!box) return;
            fetch('/api/redo/procs?node=' + idx).then(r => r.json()).then(res => {
                if (res.code !== 200) {
                    box.style.display = 'none';
                    if (notifyEmpty) showToast(res.msg || '该节点暂不支持查进程（请更新 redo_agent_v2.py）', 'err', 3200);
                    return;
                }
                const procs = res.data || [];
                if (procs.length === 0) {
                    box.style.display = 'none';
                    if (notifyEmpty) showToast('当前节点没有运行中的 qbt_delivery 上传进程', 'info', 2000);
                    return;
                }
                box.style.display = 'block';
                titleEl.textContent = `⚡ 运行中的上传进程 (${procs.length})`;
                killAllBtn.style.display = procs.length > 1 ? 'inline-flex' : 'none';
                listEl.innerHTML = procs.map(p => {
                    const catTag = p.category ? `<span class="pill pill-muted">${escHtml(p.category)}</span>` : '';
                    return `<div class="list-item" style="padding:6px 0; border-bottom:1px dashed var(--border);">
                        <div class="list-main">
                            <div class="list-title-row">
                                <span class="pill pill-warn">PID ${escHtml(p.pid)}</span> ${catTag}
                                <b style="font-size:12px; word-break:break-all;">${escHtml(p.torrent)}</b>
                            </div>
                        </div>
                        <div class="list-actions">
                            <button type="button" onclick="killRedoProc(${p.pid}, false)" class="btn btn-danger btn-xs">强杀释放通道</button>
                        </div>
                    </div>`;
                }).join('');
            }).catch(() => { box.style.display = 'none'; });
        }

        function killRedoProc(pid, killAll=false) {
            const tip = killAll
                ? '确定强杀当前节点所有运行中的 qbt_delivery 上传进程并释放通道？'
                : `确定强杀上传进程 PID ${pid} 并立即释放上传通道？\n（后续排队任务将在 5 秒内自动接管上传）`;
            if (!confirm(tip)) return;
            fetch('/api/redo/kill_proc', {
                method: 'POST', headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({node: redoActiveNodeIdx, pid: pid, kill_all: !!killAll})
            }).then(r => r.json()).then(res => {
                showToast(res.msg || '操作完成', res.code === 200 ? 'ok' : 'err', 3200);
                setTimeout(() => { loadRedoProcs(redoActiveNodeIdx); loadRedoTasks(redoActiveNodeIdx); }, 600);
            }).catch(e => showToast('请求异常: ' + e, 'err'));
        }

        function loadRedoTasks(idx) {
            loadRedoProcs(idx, false);
            const listEl = document.getElementById('redoTaskList');
            const barEl = document.getElementById('redoNodeBar');
            const metaEl = document.getElementById('redoNodeMeta');
            const stopBtn = document.getElementById('redoStopBatchBtn');
            listEl.innerHTML = '<div style="color:var(--text-3); padding:8px 0; font-size:13px;">正在读取该节点 task_history.json ...</div>';
            fetch('/api/redo/tasks?node=' + idx).then(r => r.json()).then(res => {
                if (res.code !== 200) {
                    barEl.style.display = 'none';
                    listEl.innerHTML = `<div class="sub-card" style="color:var(--danger-text); border-color:rgba(239,68,68,0.3);">无法连接节点：${escHtml(res.msg || '离线或未启动 redo_agent.py')}</div>`;
                    return;
                }
                const d = res.data || [];
                redoCurrentTasks = d;
                redoSelectedSet.clear();
                barEl.style.display = 'flex';
                updateRedoSelectUI();
                const scriptWarn = res.script_exists === false ? ' <span class="pill pill-err">缺 qbt_delivery.py</span>' : '';
                const qInfo = res.queue_running
                    ? ` · <span style="color:var(--warning-text); font-weight:600;">顺序全推中 (剩余 ${res.queue_remaining || 0})</span>`
                    : '';
                metaEl.innerHTML = `<b>${escHtml(res.node_name)}</b> <span style="color:var(--text-3);">[${escHtml(res.platform || '')}${res.hostname ? ' · ' + escHtml(res.hostname) : ''}]</span> · 待重推 <b>${d.length}</b> 项${scriptWarn}${qInfo}`;
                stopBtn.style.display = res.queue_running ? 'inline-flex' : 'none';

                if (redoNodesCache[idx]) {
                    redoNodesCache[idx].online = true;
                    redoNodesCache[idx].count = d.length;
                    redoNodesCache[idx].queue_running = !!res.queue_running;
                    renderRedoNodeTabs();
                    updateRedoBadge();
                }

                if (d.length === 0) {
                    listEl.innerHTML = '<div style="color:var(--success-text); font-weight:600; padding:12px 4px; font-size:13px;">当前节点没有积压的失败 / 待重推任务。</div>';
                    return;
                }
                const quickTags = ['剧名=', '季=1', '去组', '进池', '双传', '洗码', '走5244', '闲时'];
                listEl.innerHTML = d.map((it, i) => {
                    const pBadge = it.path_exists
                        ? '<span class="pill pill-ok">文件存在</span>'
                        : '<span class="pill pill-err">路径缺失</span>';
                    const chips = quickTags.map(qt =>
                        `<span onclick="appendRedoTag(${i}, '${qt}')" class="tag-chip">+${qt}</span>`
                    ).join('');
                    return `<div class="task-card" id="redo_card_${i}">
                        <div class="task-top">
                            <div style="min-width:0; flex:1;">
                                <div class="list-title-row" style="margin-bottom:4px;">
                                    <input type="checkbox" class="redo-chk" id="redo_chk_${i}" onchange="toggleRedoSelect(${i}, this.checked)">
                                    <span class="pill pill-info">#${i}</span> ${pBadge}
                                </div>
                                <div class="task-name">${escHtml(it.torrent)}</div>
                                <div class="task-path">${escHtml(it.path)}</div>
                            </div>
                            <div class="list-actions">
                                <button type="button" onclick="repushOneRedo(${i})" class="btn btn-primary btn-sm">重推</button>
                                <button type="button" onclick="deleteRedoTask(${i})" class="btn btn-soft-danger btn-sm">删</button>
                            </div>
                        </div>
                        <div class="task-inputs">
                            <input type="text" id="redo_cat_${i}" value="${escHtml(it.category)}" placeholder="分类" class="mb-0" style="padding:8px 10px; font-size:13px;">
                            <input type="text" id="redo_tag_${i}" value="${escHtml(it.tag)}" placeholder="标签 (如 剧名=xx,季=1,去组,进池)" class="mb-0" style="padding:8px 10px; font-size:13px;">
                        </div>
                        <div class="tag-chips">${chips}</div>
                    </div>`;
                }).join('');
            }).catch(e => {
                barEl.style.display = 'none';
                listEl.innerHTML = '<div style="color:var(--danger-text);">请求异常: ' + escHtml(e) + '</div>';
            });
        }

        function appendRedoTag(i, kw) {
            const el = document.getElementById('redo_tag_' + i);
            if (!el) return;
            const cur = el.value.trim();
            if (!kw.endsWith('=') && cur.split(/[,，\s]+/).includes(kw)) return;
            el.value = cur ? (cur + ',' + kw) : kw;
            el.focus();
        }

        function _collectEditedTask(i) {
            const orig = redoCurrentTasks[i];
            if (!orig) return null;
            const catEl = document.getElementById('redo_cat_' + i);
            const tagEl = document.getElementById('redo_tag_' + i);
            return {
                torrent: orig.torrent,
                path: orig.path,
                category: catEl ? catEl.value.trim() : orig.category,
                tag: tagEl ? tagEl.value.trim() : orig.tag
            };
        }

        function repushOneRedo(i) {
            const item = _collectEditedTask(i);
            if (!item) return;
            fetch('/api/redo/push', {
                method: 'POST', headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({node: redoActiveNodeIdx, mode: 'single', items: [item]})
            }).then(r => r.json()).then(res => {
                showToast(res.msg || '已下发重推', res.code === 200 ? 'ok' : 'err');
                if (res.code === 200) loadRedoTasks(redoActiveNodeIdx);
            }).catch(e => showToast('请求异常: ' + e, 'err'));
        }

        function repushBatchRedo() {
            if (!redoCurrentTasks || redoCurrentTasks.length === 0) { showToast('当前节点没有待重推任务', 'err'); return; }
            const useSelected = redoSelectedSet.size > 0;
            const indices = useSelected
                ? Array.from(redoSelectedSet).sort((a, b) => a - b)
                : redoCurrentTasks.map((_, i) => i);
            const items = indices.map(i => _collectEditedTask(i)).filter(Boolean);
            const label = useSelected ? `已勾选的 ${items.length} 个任务` : `全部 ${items.length} 个任务`;
            if (!confirm(`确定在当前节点启动后台顺序重推？\n\n将按顺序逐个重推${label}（包含已修改的标签）。`)) return;
            fetch('/api/redo/push', {
                method: 'POST', headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({node: redoActiveNodeIdx, mode: 'batch', items: items})
            }).then(r => r.json()).then(res => {
                showToast(res.msg || '已启动顺序重推', res.code === 200 ? 'ok' : 'err');
                loadRedoTasks(redoActiveNodeIdx);
            }).catch(e => showToast('请求异常: ' + e, 'err'));
        }

        function stopBatchRedo() {
            fetch('/api/redo/stop_batch', {
                method: 'POST', headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({node: redoActiveNodeIdx})
            }).then(r => r.json()).then(res => {
                showToast(res.msg || '已停止队列', res.code === 200 ? 'info' : 'err');
                loadRedoTasks(redoActiveNodeIdx);
            }).catch(e => showToast('请求异常: ' + e, 'err'));
        }

        function deleteRedoTask(i) {
            const orig = redoCurrentTasks[i];
            if (!orig) return;
            if (!confirm(`确定从待重推列表移除？\n\n${orig.torrent}\n（仅删除历史记录，绝不删本地视频文件）`)) return;
            fetch('/api/redo/delete', {
                method: 'POST', headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({node: redoActiveNodeIdx, torrent: orig.torrent, path: orig.path})
            }).then(r => r.json()).then(res => {
                showToast(res.msg || '已移除', res.code === 200 ? 'info' : 'err');
                loadRedoTasks(redoActiveNodeIdx);
            }).catch(e => showToast('请求异常: ' + e, 'err'));
        }

        function clearAllRedoTasks() {
            if (!confirm('确定清空当前节点的全部 task_history.json 记录？（仅清空记录，绝不删视频文件）')) return;
            fetch('/api/redo/delete', {
                method: 'POST', headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({node: redoActiveNodeIdx, clear_all: true})
            }).then(r => r.json()).then(res => {
                showToast(res.msg || '已清空', res.code === 200 ? 'info' : 'err');
                loadRedoTasks(redoActiveNodeIdx);
            }).catch(e => showToast('请求异常: ' + e, 'err'));
        }

        function openRedoLogModal() {
            const modal = document.getElementById('redoLogModal');
            const box = document.getElementById('redoLogContent');
            const title = document.getElementById('redoLogTitle');
            const node = redoNodesCache[redoActiveNodeIdx];
            title.textContent = '本地重推日志 (redo_bg.log) — ' + (node ? node.name : '');
            box.textContent = '正在拉取日志...';
            modal.style.display = 'flex';
            fetch('/api/redo/log?node=' + redoActiveNodeIdx + '&lines=100').then(r => r.json()).then(res => {
                box.textContent = res.code === 200 ? (res.log || '(暂无日志输出)') : ('获取失败: ' + (res.msg || ''));
                box.scrollTop = box.scrollHeight;
            }).catch(e => { box.textContent = '请求异常: ' + e; });
        }

        /* ===== Password Show/Hide Eye Toggles ===== */
        function initPasswordToggles() {
            const eyeOpen = '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"></path><circle cx="12" cy="12" r="3"></circle></svg>';
            const eyeOff = '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M17.94 17.94A10.07 10.07 0 0 1 12 20c-7 0-11-8-11-8a18.45 18.45 0 0 1 5.06-5.94M9.9 4.24A9.12 9.12 0 0 1 12 4c7 0 11 8 11 8a18.5 18.5 0 0 1-2.16 3.19m-6.72-1.07a3 3 0 1 1-4.24-4.24"></path><line x1="1" y1="1" x2="23" y2="23"></line></svg>';
            document.querySelectorAll('#configForm input[type="password"]').forEach(inp => {
                if (inp.parentElement && inp.parentElement.classList.contains('pwd-wrap')) return;
                const wrap = document.createElement('div');
                wrap.className = 'pwd-wrap' + (inp.classList.contains('mb-0') ? ' mb-0' : '');
                inp.parentNode.insertBefore(wrap, inp);
                wrap.appendChild(inp);
                const btn = document.createElement('button');
                btn.type = 'button';
                btn.className = 'pwd-eye-btn';
                btn.title = '显示 / 隐藏明文';
                btn.setAttribute('aria-label', '显示或隐藏密码');
                btn.innerHTML = eyeOpen;
                btn.addEventListener('click', () => {
                    const show = inp.type === 'password';
                    inp.type = show ? 'text' : 'password';
                    btn.innerHTML = show ? eyeOff : eyeOpen;
                });
                wrap.appendChild(btn);
            });
        }

        /* ===== Bootstrap ===== */
        applyTermFont();
        setTermMode(termMode);
        applyMonitorCardState(localStorage.getItem('cas_mon_collapsed') === '1');
        initConsoleScrollListeners();
        initPasswordToggles();
        const savedTab = localStorage.getItem('cas_admin_tab');
        if (savedTab && document.getElementById('tab-' + savedTab)) {
            switchTab(savedTab);
        } else {
            document.body.classList.add('tab-monitor-active');
        }
        if (INITIAL_MSG) {
            showToast(INITIAL_MSG, 'ok', 3500);
            if (window.history && window.history.replaceState) {
                window.history.replaceState({}, document.title, '/admin');
            }
        }
        loadRedoNodes();
        pollHealth189();
        loadInvites();
        loadEmbyUsers();
        setInterval(() => fetchLogs(false), 2000);
        setInterval(() => { if (!logPaused && currentTab === 'monitor') fetchMonitorStatus(); }, 4000);
        fetchLogs(true);
        fetchMonitorStatus();
    </script>
</body>
</html>
"""

_DEFAULT_FAVICON_SVG = (
    '<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">'
    '<rect width="64" height="64" rx="16" fill="#0f172a"/>'
    '<rect x="11" y="15" width="42" height="30" rx="6" fill="none" stroke="#38bdf8" stroke-width="3.6"/>'
    '<polygon points="28,23 40,30 28,37" fill="none" stroke="#38bdf8" stroke-width="3.4" stroke-linejoin="round"/>'
    '<line x1="23" y1="51" x2="41" y2="51" stroke="#38bdf8" stroke-width="3.6" stroke-linecap="round"/>'
    '</svg>'
)

def _find_custom_logo_path():
    for folder in (DB_DIR, BASE_DIR):
        for fname in ("logo.png", "logo.webp", "logo.svg", "logo.jpg", "logo.jpeg", "favicon.png", "favicon.ico"):
            p = os.path.join(folder, fname)
            if os.path.isfile(p):
                return p
    return None

def _serve_site_icon():
    p = _find_custom_logo_path()
    if p:
        ext = os.path.splitext(p)[1].lower()
        mime_map = {
            ".png": "image/png",
            ".webp": "image/webp",
            ".svg": "image/svg+xml",
            ".jpg": "image/jpeg",
            ".jpeg": "image/jpeg",
            ".ico": "image/x-icon",
        }
        try:
            with open(p, "rb") as rf:
                return Response(rf.read(), mimetype=mime_map.get(ext, "application/octet-stream"),
                                headers={"Cache-Control": "public, max-age=300"})
        except Exception:
            pass
    return Response(_DEFAULT_FAVICON_SVG, mimetype="image/svg+xml",
                    headers={"Cache-Control": "public, max-age=3600"})

@app_main.route('/favicon.ico')
@app_main.route('/site_logo')
def site_favicon_and_logo():
    return _serve_site_icon()

@app_main.route('/admin')
def admin_index():
    cfg = read_config()
    with cache_lock: count = len(upload_cache)
    return render_template_string(
        ADMIN_HTML,
        cfg=cfg,
        cache_count=count,
        msg=request.args.get('msg'),
        default_pool_base_url=POOL_DEFAULT_BASE_URL,
        has_custom_logo=bool(_find_custom_logo_path())
    )

@app_main.route('/admin/status')
def get_admin_status():
    cfg = read_config()
    with cache_lock:
        cnt = len(upload_cache)
    slots = []
    accs = cfg.get('accounts') or []
    for i in range(4):
        acc = accs[i] if i < len(accs) and isinstance(accs[i], dict) else {}
        sk = (acc.get('session_key') or '').strip()
        slots.append({"slot": i + 1, "sk_tail": sk[-4:] if sk else ""})
    has_139 = bool(
        (cfg.get('openlist_host_139') or '').strip()
        or (cfg.get('yun139_token') or '').strip()
        or (cfg.get('yun139_mail_cookie') or '').strip()
        or (cfg.get('yun139_phone') or '').strip()
    )
    return jsonify({"cache_count": cnt, "slots": slots, "has_139": has_139})

@app_main.route('/admin/logs')
def get_logs(): return jsonify(list(log_buffer_sys))

@app_main.route('/admin/logs_play')
def get_logs_play(): return jsonify(list(log_buffer_play))

@app_main.route('/admin/logs/clear', methods=['POST'])
def clear_admin_logs():
    data = request.json or {}
    target = str(data.get('target', 'all')).strip().lower()
    if target in ('sys', 'all'):
        log_buffer_sys.clear()
    if target in ('play', 'all'):
        log_buffer_play.clear()
    return jsonify({"code": 200, "msg": "OK"})

# ==========================================
# ☁️ 天翼云核心功能类 (家庭云)
# ==========================================
class TianyiFinalUploader:
    def __init__(self):
        self.rsa_keys = {}
        self.session = requests.Session()

    def get_base_headers(self, session_key):
        return {'User-Agent': 'ecloud/10.2.1 (Windows NT 10.0; Win64; x64)', 'Cookie': f"SESSION_KEY={session_key}; cookieUserSession={session_key}", 'Accept': 'application/json;charset=UTF-8', 'clientType': 'TELEMAC'}

    def _random_string(self, length=16): return ''.join(random.choices('0123456789abcdef', k=length))
    def _get_timestamp(self): return str(int(time.time() * 1000))

    def _get_slice_size(self, file_size):
        try: size = int(file_size)
        except: return '10485760'  
        D = 10485760
        if size > D * 2 * 999: return str(max(math.ceil(size / 1999 / D), 5) * D)
        elif size > D * 999: return str(D * 2)
        return str(D)

    def get_rsa_key(self, session_key):
        cached = self.rsa_keys.get(session_key)
        if cached and time.time() < cached.get('_cache_expire_ts', 0):
            return cached
        self.rsa_keys.pop(session_key, None)
        url = f"https://cloud.189.cn/api/security/generateRsaKey.action?sessionKey={urllib.parse.quote(session_key)}"
        for _ in range(3):
            try:
                res = self.session.get(url, headers=self.get_base_headers(session_key), timeout=10).json()
                if 'pubKey' in res:
                    res['_cache_expire_ts'] = _calc_rsa_expire_ts(res)
                    self.rsa_keys[session_key] = res
                    return res
                if str(res.get('res_code')) == '111' or is_189_auth_error(res): raise Exception(f"公钥获取拦截_AUTH_FAIL: {res}")
            except Exception as e: 
                if "AUTH_FAIL" in str(e): raise e
            time.sleep(2)
        raise Exception("无法获取公钥_AUTH_FAIL")

    def build_request(self, params, request_uri, req_id, session_key):
        rsa_key = self.get_rsa_key(session_key)
        uuid_key = self._random_string(16)
        ts = self._get_timestamp()
        p_str = '&'.join([f"{k}={v}" for k, v in params.items()])
        cipher = AES.new(uuid_key.encode('utf-8'), AES.MODE_ECB)
        enc_p = cipher.encrypt(pad(p_str.encode('utf-8'), 16)).hex().upper()
        rsa_cipher = PKCS1_v1_5.new(RSA.import_key(f"-----BEGIN PUBLIC KEY-----\n{rsa_key['pubKey']}\n-----END PUBLIC KEY-----"))
        enc_t = base64.b64encode(rsa_cipher.encrypt(uuid_key.encode('utf-8'))).decode('utf-8')
        sign = hmac.new(uuid_key.encode('utf-8'), f"SessionKey={session_key}&Operate=GET&RequestURI={request_uri}&Date={ts}&params={enc_p}".encode('utf-8'), hashlib.sha1).hexdigest().upper()
        h = self.get_base_headers(session_key)
        h.update({'X-Request-Date': ts, 'X-Request-ID': req_id, 'SessionKey': session_key, 'EncryptionText': enc_t, 'PkId': rsa_key['pkId'], 'Signature': sign})
        return f"https://upload.cloud.189.cn{request_uri}?params={enc_p}", h

    def get_family_items(self, family_id, folder_id, session_key):
        all_items = []
        params = {"familyId": family_id, "folderId": folder_id, "pageSize": 60, "sessionKey": session_key}
        res = self.session.get("https://cloud.189.cn/api/open/family/file/listFiles.action", params=params, headers=self.get_base_headers(session_key), timeout=10).json()
        if str(res.get('res_code')) == '111' or is_189_auth_error(res): raise Exception(f"接口返回111_AUTH_FAIL: {res}")
        for f in res.get('fileListAO', {}).get('fileList', []): all_items.append({'fileName': f['name'], 'fileId': f['id']})
        return all_items

    def delete_item(self, family_id, file_id, session_key):
        url = "https://cloud.189.cn/api/open/family/file/deleteFile.action"
        p = {"familyId": family_id, "fileId": file_id, "sessionKey": session_key}
        try: return self.session.post(url, params=p, headers=self.get_base_headers(session_key), timeout=10).status_code == 200
        except: return False

    def empty_family_recycle(self, family_id, session_key):
        url = "https://cloud.189.cn/api/open/batch/createBatchTask.action"
        payload = {"type": "EMPTY_RECYCLE", "taskInfos": "[]", "targetFolderId": "", "familyId": family_id, "sessionKey": session_key}
        try:
            res = self.session.post(url, data=payload, headers=self.get_base_headers(session_key), timeout=10).json()
            if str(res.get("res_code")) == "0": return True
        except: pass
        return False

    def check_exists(self, family_id, parent_folder_id, md5, size, smd5, safe_name, session_key):
        slice_size = self._get_slice_size(size)
        init_p = {'familyId': family_id, 'parentFolderId': parent_folder_id, 'fileName': urllib.parse.quote(safe_name), 'fileSize': str(size), 'sliceSize': slice_size, 'fileMd5': md5, 'sliceMd5': smd5, 'lazyCheck': '1', 'opertype': '3'}
        for _rsa_try in range(2):
            req_id = str(uuid.uuid4())
            url, h = self.build_request(init_p, '/family/initMultiUpload', req_id, session_key)
            res = self.session.get(url, headers=h, timeout=10).json()
            if res.get('code') != 'SUCCESS':
                msg_str = str(res.get('msg', ''))
                if _rsa_try == 0 and 'privatekey' in msg_str.lower():
                    self.rsa_keys.pop(session_key, None)
                    logger.info("[公钥刷新] 家庭云临时 RSA 公钥过期，已清空缓存并免重登直接重取...")
                    continue
                if is_189_auth_error(msg_str):
                    raise Exception(f"探测初始化拒绝_AUTH_FAIL: {msg_str}")
                raise Exception(f"探测初始化失败: {msg_str}")
            up_id = res['data']['uploadFileId']
            ck_p = {'familyId': family_id, 'fileMd5': md5, 'sliceMd5': smd5, 'uploadFileId': up_id}
            url, h = self.build_request(ck_p, '/family/checkTransSecond', req_id, session_key)
            ck_res = self.session.get(url, headers=h, timeout=10).json()
            if _rsa_try == 0 and 'privatekey' in str(ck_res).lower():
                self.rsa_keys.pop(session_key, None)
                logger.info("[公钥刷新] 家庭云临时 RSA 公钥过期，已清空缓存并免重登直接重取...")
                continue
            return bool(ck_res.get('data', {}).get('fileDataExists'))

    def rapid_upload(self, family_id, parent_folder_id, md5, size, smd5, safe_name, session_key):
        slice_size = self._get_slice_size(size)
        init_p = {'familyId': family_id, 'parentFolderId': parent_folder_id, 'fileName': urllib.parse.quote(safe_name), 'fileSize': str(size), 'sliceSize': slice_size, 'fileMd5': md5, 'sliceMd5': smd5, 'lazyCheck': '1', 'opertype': '3'}
        for _rsa_try in range(2):
            req_id = str(uuid.uuid4())
            url, h = self.build_request(init_p, '/family/initMultiUpload', req_id, session_key)
            res = self.session.get(url, headers=h).json()
            if res.get('code') != 'SUCCESS':
                msg_str = str(res.get('msg', ''))
                if _rsa_try == 0 and 'privatekey' in msg_str.lower():
                    self.rsa_keys.pop(session_key, None)
                    logger.info("[公钥刷新] 家庭云临时 RSA 公钥过期，已清空缓存并免重登直接重取...")
                    continue
                if is_189_auth_error(msg_str): raise Exception(f"秒传初始化拒绝_AUTH_FAIL: {msg_str}")
                raise Exception(f"秒传初始化失败: {msg_str}")

            up_id = res['data']['uploadFileId']
            ck_p = {'familyId': family_id, 'fileMd5': md5, 'sliceMd5': smd5, 'uploadFileId': up_id}
            url, h = self.build_request(ck_p, '/family/checkTransSecond', req_id, session_key)
            ck_res = self.session.get(url, headers=h).json()
            if _rsa_try == 0 and 'privatekey' in str(ck_res).lower():
                self.rsa_keys.pop(session_key, None)
                logger.info("[公钥刷新] 家庭云临时 RSA 公钥过期，已清空缓存并免重登直接重取...")
                continue
            if not ck_res.get('data', {}).get('fileDataExists'): raise Exception("云端无此文件")

            cm_p = {'familyId': family_id, 'uploadFileId': up_id, 'fileMd5': md5, 'sliceMd5': smd5, 'lazyCheck': '1', 'opertype': '3'}
            url, h = self.build_request(cm_p, '/family/commitMultiUploadFile', req_id, session_key)
            commit_res = self.session.get(url, headers=h).json()
            if _rsa_try == 0 and 'privatekey' in str(commit_res).lower():
                self.rsa_keys.pop(session_key, None)
                logger.info("[公钥刷新] 家庭云临时 RSA 公钥过期，已清空缓存并免重登直接重取...")
                continue
            file_info = commit_res.get('file')
            if not file_info: raise Exception(f"秒传确认失败: {commit_res.get('msg', '未知错误')}")
            return file_info['userFileId']

    def get_download_url(self, family_id, file_id, session_key, client_ua):
        url = "https://cloud.189.cn/api/open/family/file/getFileDownloadUrl.action"
        params = {"familyId": family_id, "fileId": file_id, "sessionKey": session_key}
        
        headers = {
            "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/118.0.0.0 Safari/537.36",
            "Cookie": f"SESSION_KEY={session_key}; cookieUserSession={session_key}",
            "Accept": "application/json;charset=UTF-8"
        }
        
        try:
            res = self.session.get(url, params=params, headers=headers, timeout=10).json()
            if 'fileDownloadUrl' in res:
                api_url = res['fileDownloadUrl'].replace('&amp;', '&')
                
                unwrap_headers = {
                    "User-Agent": client_ua if client_ua else headers["User-Agent"],
                    "Cookie": f"SESSION_KEY={session_key}; cookieUserSession={session_key}",
                    "Accept-Encoding": "identity"
                }
                
                unwrap_res = requests.get(api_url, headers=unwrap_headers, allow_redirects=False, timeout=10)
                status_code = unwrap_res.status_code
                
                if status_code in [301, 302, 303, 307, 308]: return unwrap_res.headers.get('Location')
                elif status_code == 200: return api_url
                else: raise Exception(f"底层破冰失败 (HTTP {status_code})")
                    
            raise Exception(f"提取网关链接失败: {res.get('msg', res)}")
        except Exception as e: raise e

family_client = TianyiFinalUploader()

# ==========================================
# 🛡️ 139 AES Crypto 底层 (对齐 139 官方加密)
# ==========================================
SBOX = (
0x63,0x7c,0x77,0x7b,0xf2,0x6b,0x6f,0xc5,0x30,0x01,0x67,0x2b,0xfe,0xd7,0xab,0x76,0xca,0x82,0xc9,0x7d,0xfa,0x59,0x47,0xf0,0xad,0xd4,0xa2,0xaf,0x9c,0xa4,0x72,0xc0,
0xb7,0xfd,0x93,0x26,0x36,0x3f,0xf7,0xcc,0x34,0xa5,0xe5,0xf1,0x71,0xd8,0x31,0x15,0x04,0xc7,0x23,0xc3,0x18,0x96,0x05,0x9a,0x07,0x12,0x80,0xe2,0xeb,0x27,0xb2,0x75,
0x09,0x83,0x2c,0x1a,0x1b,0x6e,0x5a,0xa0,0x52,0x3b,0xd6,0xb3,0x29,0xe3,0x2f,0x84,0x53,0xd1,0x00,0xed,0x20,0xfc,0xb1,0x5b,0x6a,0xcb,0xbe,0x39,0x4a,0x4c,0x58,0xcf,
0xd0,0xef,0xaa,0xfb,0x43,0x4d,0x33,0x85,0x45,0xf9,0x02,0x7f,0x50,0x3c,0x9f,0xa8,0x51,0xa3,0x40,0x8f,0x92,0x9d,0x38,0xf5,0xbc,0xb6,0xda,0x21,0x10,0xff,0xf3,0xd2,
0xcd,0x0c,0x13,0xec,0x5f,0x97,0x44,0x17,0xc4,0xa7,0x7e,0x3d,0x64,0x5d,0x19,0x73,0x60,0x81,0x4f,0xdc,0x22,0x2a,0x90,0x88,0x46,0xee,0xb8,0x14,0xde,0x5e,0x0b,0xdb,
0xe0,0x32,0x3a,0x0a,0x49,0x06,0x24,0x5c,0xc2,0xd3,0xac,0x62,0x91,0x95,0xe4,0x79,0xe7,0xc8,0x37,0x6d,0x8d,0xd5,0x4e,0xa9,0x6c,0x56,0xf4,0xea,0x65,0x7a,0xae,0x08,
0xba,0x78,0x25,0x2e,0x1c,0xa6,0xb4,0xc6,0xe8,0xdd,0x74,0x1f,0x4b,0xbd,0x8b,0x8a,0x70,0x3e,0xb5,0x66,0x48,0x03,0xf6,0x0e,0x61,0x35,0x57,0xb9,0x86,0xc1,0x1d,0x9e,
0xe1,0xf8,0x98,0x11,0x69,0xd9,0x8e,0x94,0x9b,0x1e,0x87,0xe9,0xce,0x55,0x28,0xdf,0x8c,0xa1,0x89,0x0d,0xbf,0xe6,0x42,0x68,0x41,0x99,0x2d,0x0f,0xb0,0x54,0xbb,0x16)
INV_SBOX = [0]*256
for _i, _v in enumerate(SBOX): INV_SBOX[_v] = _i
INV_SBOX = tuple(INV_SBOX)
RCON = (0x01,0x02,0x04,0x08,0x10,0x20,0x40,0x80,0x1b,0x36,0x6c,0xd8,0xab,0x4d)

def _xtime(a): return (((a << 1) ^ 0x1b) & 0xff) if (a & 0x80) else (a << 1)
def _mul(a, b):
    r = 0
    for _ in range(8):
        if b & 1: r ^= a
        a = _xtime(a)
        b >>= 1
    return r

def _expand_key(key):
    nk = len(key) // 4
    nr = nk + 6
    kc = [list(key[i:i+4]) for i in range(0, len(key), 4)]
    for i in range(nk, 4 * (nr + 1)):
        t = list(kc[i-1])
        if i % nk == 0:
            t = [SBOX[b] for b in (t[1:] + t[:1])]
            t[0] ^= RCON[i//nk - 1]
        elif nk > 6 and i % nk == 4:
            t = [SBOX[b] for b in t]
        kc.append([kc[i-nk][j] ^ t[j] for j in range(4)])
    return [sum(kc[r*4:(r+1)*4], []) for r in range(nr + 1)], nr

def _shift_rows(s):
    s[1],s[5],s[9],s[13] = s[5],s[9],s[13],s[1]
    s[2],s[6],s[10],s[14] = s[10],s[14],s[2],s[6]
    s[3],s[7],s[11],s[15] = s[15],s[3],s[7],s[11]

def _inv_shift_rows(s):
    s[1],s[5],s[9],s[13] = s[13],s[1],s[5],s[9]
    s[2],s[6],s[10],s[14] = s[10],s[14],s[2],s[6]
    s[3],s[7],s[11],s[15] = s[7],s[11],s[15],s[3]

def _mix_columns(s):
    for c in range(4):
        a = s[c*4:c*4+4]
        t = a[0]^a[1]^a[2]^a[3]
        u = a[0]
        s[c*4+0] ^= t ^ _xtime(a[0]^a[1])
        s[c*4+1] ^= t ^ _xtime(a[1]^a[2])
        s[c*4+2] ^= t ^ _xtime(a[2]^a[3])
        s[c*4+3] ^= t ^ _xtime(a[3]^u)

def _inv_mix_columns(s):
    for c in range(4):
        a = s[c*4:c*4+4]
        s[c*4+0] = _mul(a[0],14)^_mul(a[1],11)^_mul(a[2],13)^_mul(a[3],9)
        s[c*4+1] = _mul(a[0],9)^_mul(a[1],14)^_mul(a[2],11)^_mul(a[3],13)
        s[c*4+2] = _mul(a[0],13)^_mul(a[1],9)^_mul(a[2],14)^_mul(a[3],11)
        s[c*4+3] = _mul(a[0],11)^_mul(a[1],13)^_mul(a[2],9)^_mul(a[3],14)

def _aes_block(block, rks, nr, decrypt=False):
    s = list(block)
    if not decrypt:
        for i in range(16): s[i] ^= rks[0][i]
        for r in range(1, nr):
            for i in range(16): s[i] = SBOX[s[i]]
            _shift_rows(s); _mix_columns(s)
            for i in range(16): s[i] ^= rks[r][i]
        for i in range(16): s[i] = SBOX[s[i]]
        _shift_rows(s)
        for i in range(16): s[i] ^= rks[nr][i]
    else:
        for i in range(16): s[i] ^= rks[nr][i]
        for r in range(nr-1, 0, -1):
            _inv_shift_rows(s)
            for i in range(16): s[i] = INV_SBOX[s[i]]
            for i in range(16): s[i] ^= rks[r][i]
            _inv_mix_columns(s)
        _inv_shift_rows(s)
        for i in range(16): s[i] = INV_SBOX[s[i]]
        for i in range(16): s[i] ^= rks[0][i]
    return bytes(s)

def aes_cbc_encrypt(data, key, iv):
    rks, nr = _expand_key(key)
    pad_len = 16 - len(data) % 16
    data += bytes([pad_len]) * pad_len
    out = b""
    prev = iv
    for i in range(0, len(data), 16):
        blk = bytes(a ^ b for a, b in zip(data[i:i+16], prev))
        prev = _aes_block(blk, rks, nr)
        out += prev
    return out

def aes_cbc_decrypt(data, key, iv):
    rks, nr = _expand_key(key)
    out = b""
    prev = iv
    for i in range(0, len(data), 16):
        blk = _aes_block(data[i:i+16], rks, nr, decrypt=True)
        out += bytes(a ^ b for a, b in zip(blk, prev))
        prev = data[i:i+16]
    pad_len = out[-1]
    return out[:-pad_len]

def aes_ecb_decrypt(data, key):
    rks, nr = _expand_key(key)
    out = b"".join(_aes_block(data[i:i+16], rks, nr, decrypt=True) for i in range(0, len(data), 16))
    pad_len = out[-1]
    return out[:-pad_len]

class NoRedirect(urllib.request.HTTPRedirectHandler):
    def redirect_request(self, req, fp, code, msg, headers, newurl): return None

# ==========================================
# 🟠 移动云盘 139 原生直连引擎 (主备双槽容灾升级版)
# ==========================================
class Cloud139NativeEngine:
    KEY1 = bytes.fromhex("73634235495062495331515373756c734e7253306c673d3d")
    KEY2 = bytes.fromhex("7150714477323633586746674c337538")                
    CLIENT_KEY = "l3TryM&Q+X7@dzwk)qP"
    
    HEADERS_BASE = {
        "Accept": "application/json, text/plain, */*",
        "Cms-Device": "default",
        "mcloud-channel": "1000101",
        "mcloud-client": "10701",
        "mcloud-version": "7.14.0",
        "Origin": "https://yun.139.com",
        "Referer": "https://yun.139.com/w/",
        "x-DeviceInfo": "||9|7.14.0|chrome|120.0.0.0|||windows 10||zh-CN|||",
        "x-huawei-channelSrc": "10000034",
        "x-inner-ntwk": "2",
        "x-m4c-caller": "PC",
        "x-m4c-src": "10002",
        "x-SvcType": "1",
        "Inner-Hcy-Router-Https": "1",
    }

    PERSONAL_HEADERS = {
        "Caller": "web",
        "Mcloud-Route": "001",
        "X-Yun-Api-Version": "v1",
        "X-Yun-App-Channel": "10000034",
        "X-Yun-Channel-Source": "10000034",
        "X-Yun-Client-Info": "||9|7.14.0|chrome|120.0.0.0|||windows 10||zh-CN|||dW5kZWZpbmVk||",
        "X-Yun-Module-Type": "100",
        "X-Yun-SvcType": "1",
    }

    def __init__(self):
        self.url_cache = {}
        self._refresh_lock = threading.Lock()
        self._last_refresh_ts = {}
        # 磁盘持久化文件：记录未删除的临时文件 ID
        self.tracking_db_file = os.path.join(DB_DIR, ".139_active_fids.json")
    
    def _add_active_fid(self, slot_idx, fid):
        try:
            data = {1: [], 2: []}
            if os.path.exists(self.tracking_db_file):
                with open(self.tracking_db_file, 'r', encoding='utf-8') as f:
                    data = json.load(f)
            data_slot = data.get(str(slot_idx), [])
            if str(fid) not in data_slot:
                data_slot.append(str(fid))
            data[str(slot_idx)] = data_slot
            with open(self.tracking_db_file, 'w', encoding='utf-8') as f:
                json.dump(data, f)
        except Exception as e:
            logger.error(f"[139持久化] 记录 fid 失败: {e}")

    def _pop_active_fids(self, slot_idx):
        try:
            if not os.path.exists(self.tracking_db_file):
                return []
            with open(self.tracking_db_file, 'r', encoding='utf-8') as f:
                data = json.load(f)
            fids = data.get(str(slot_idx), [])
            # 取出后清空该卡槽的记录
            data[str(slot_idx)] = []
            with open(self.tracking_db_file, 'w', encoding='utf-8') as f:
                json.dump(data, f)
            return fids
        except:
            return []

    def _md5(self, s): return hashlib.md5(s.encode()).hexdigest()
    def _sha1_hex(self, s): return hashlib.sha1(s.encode()).hexdigest()
    def sorted_json(self, obj): return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)

    # 【新增】动态获取凭证保存路径，支持多卡槽
    def _get_token_cache_path(self, slot_idx):
        return os.path.join(DB_DIR, f".cas139_token_{slot_idx}.json")

    def cache_token(self, auth, account, slot_idx=1):
        try:
            with open(self._get_token_cache_path(slot_idx), "w") as f: 
                json.dump({"auth": auth, "account": account, "saved": int(time.time())}, f)
        except OSError: pass

    def load_cached_token(self, slot_idx=1):
        try:
            d = json.load(open(self._get_token_cache_path(slot_idx)))
            auth = d["auth"]
            decoded = base64.b64decode(auth).decode()
            parts = decoded.split(":")
            if len(parts) < 3: return None
            toks = parts[2].split("|")
            if len(toks) < 4: return None
            exp = int(toks[3]) // 1000
            if exp > time.time(): return auth
        except: pass
        return None

    def _parse_cookie_dict(self, cookie_str):
        out = {}
        for part in str(cookie_str or "").replace("\n", ";").split(";"):
            part = part.strip()
            if "=" in part:
                k, v = part.split("=", 1)
                k = k.strip()
                if k:
                    out[k] = v.strip()
        return out

    def _serialize_cookie_dict(self, cookie_dict):
        return "; ".join(f"{k}={v}" for k, v in cookie_dict.items())

    def _decode_login_phone_from_cookie(self, cookie_dict):
        raw_num = str((cookie_dict or {}).get("Login_UserNumber") or "").strip()
        if not raw_num:
            return ""
        try:
            padded = raw_num + "=" * ((4 - len(raw_num) % 4) % 4)
            decoded = base64.b64decode(padded).decode("utf-8", "ignore").strip()
            if re.match(r'^\d{11}$', decoded):
                return decoded
        except Exception:
            pass
        return ""

    def _parse_token_info(self, auth_str):
        """解析 Base64 Token -> (prefix, account, raw_token, exp_sec)，失败返回 None"""
        raw = str(auth_str or "").strip()
        if raw.lower().startswith("basic "):
            raw = raw[6:].strip()
        if not raw:
            return None
        try:
            padded = raw + "=" * ((4 - len(raw) % 4) % 4)
            decoded = base64.b64decode(padded).decode("utf-8", "replace")
            parts = decoded.split(":", 2)
            if len(parts) < 3 or not parts[1] or not parts[2]:
                return None
            tok_parts = parts[2].split("|")
            if len(tok_parts) < 4:
                return None
            exp_sec = int(tok_parts[3]) // 1000
            return parts[0], parts[1], parts[2], exp_sec
        except Exception:
            return None

    def _is_token_valid(self, auth_str, min_left_sec=600):
        info = self._parse_token_info(auth_str)
        if not info:
            return False
        return (info[3] - time.time()) > min_left_sec

    def _persist_slot_token(self, slot_idx, auth, account="", write_config=True):
        clean_auth = str(auth or "").strip()
        if clean_auth.lower().startswith("basic "):
            clean_auth = clean_auth[6:].strip()
        if not clean_auth:
            return
        if not account:
            info = self._parse_token_info(clean_auth)
            if info:
                account = info[1]
        self.cache_token(clean_auth, account, slot_idx)
        if write_config:
            try:
                cfg = read_config()
                suffix = "" if slot_idx == 1 else "_2"
                if (cfg.get(f"yun139_token{suffix}") or "").strip() != clean_auth:
                    cfg[f"yun139_token{suffix}"] = clean_auth
                    if account and not (cfg.get(f"yun139_phone{suffix}") or "").strip():
                        cfg[f"yun139_phone{suffix}"] = account
                    save_config(cfg)
            except Exception as e:
                logger.warning(f"[139凭证] 回写 Token 至 config.json 失败: {e}")

    def _persist_mail_cookie(self, slot_idx, cookie_dict, orig_cookie_str):
        if not cookie_dict:
            return
        if not (cookie_dict.get("RMKEY") and (cookie_dict.get("Os_SSo_Sid") or cookie_dict.get("Os_SSO_Sid"))):
            return
        merged_str = self._serialize_cookie_dict(cookie_dict)
        if merged_str and merged_str != (orig_cookie_str or "").strip():
            try:
                cfg = read_config()
                suffix = "" if slot_idx == 1 else "_2"
                cfg[f"yun139_mail_cookie{suffix}"] = merged_str
                save_config(cfg)
                logger.info(f"[139引擎] 🍪 已将最新邮箱 Cookie（含自动登录票据）持久化回写至 config.json (卡槽 {slot_idx})")
            except Exception as e:
                logger.warning(f"[139引擎] 回写更新后的 Cookie 失败: {e}")

    def refresh_token_with_old(self, old_auth, slot_idx=1):
        """原生以旧换新（直接调用 139 官方 authTokenRefresh.do，完全独立运行，不依赖 OpenList）"""
        info = self._parse_token_info(old_auth)
        if not info:
            raise Exception("旧 Token 格式异常，无法解析")
        _, account, raw_token, exp_sec = info
        if exp_sec <= time.time():
            raise Exception("旧 Token 已过期，需走邮箱 Cookie/密码重新登录")

        req_xml = f"<root><token>{raw_token}</token><account>{account}</account><clienttype>656</clienttype></root>"
        no_proxy = {"http": None, "https": None}
        r = requests.post(
            "https://aas.caiyun.feixin.10086.cn:443/tellin/authTokenRefresh.do",
            data=req_xml.encode("utf-8"),
            headers={
                "Content-Type": "application/xml; charset=utf-8",
                "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/120.0.0.0"
            },
            proxies=no_proxy,
            timeout=15
        )
        body_txt = r.text or ""
        m_ret = re.search(r"<return>\s*([^<]+?)\s*</return>", body_txt, re.IGNORECASE)
        m_tok = re.search(r"<token>\s*([^<]+?)\s*</token>", body_txt, re.IGNORECASE)
        m_desc = re.search(r"<desc>\s*([^<]*?)\s*</desc>", body_txt, re.IGNORECASE)
        ret_code = m_ret.group(1).strip() if m_ret else ""
        new_raw_tok = m_tok.group(1).strip() if m_tok else ""
        desc_txt = m_desc.group(1).strip() if m_desc else body_txt[:120]

        if ret_code != "0" or not new_raw_tok:
            raise Exception(f"authTokenRefresh.do 拒绝 (return={ret_code or 'empty'}, desc={desc_txt})")

        new_auth = base64.b64encode(f"pc:{account}:{new_raw_tok}".encode("utf-8")).decode("utf-8")
        # 立即用路由接口实测新 Token 可用，杜绝写入死 Token
        self.get_personal_host(new_auth)
        self._persist_slot_token(slot_idx, new_auth, account, write_config=True)
        new_info = self._parse_token_info(new_auth)
        exp_str = time.strftime("%Y-%m-%d %H:%M", time.localtime(new_info[3])) if new_info else "未知"
        logger.info(f"[139原生续期] ✅ 卡槽 {slot_idx} 通过旧 Token 无感以旧换新成功！(到期: {exp_str} | 尾号 {new_auth[-6:]})")
        return new_auth

    def login(self, account, password, cookie_str="", slot_idx=1):
        import requests
        cfg = read_config()
        suffix = "" if slot_idx == 1 else "_2"
        if not cookie_str:
            cookie_str = (cfg.get(f"yun139_mail_cookie{suffix}") or "").strip()
        orig_cookie_str = cookie_str
        cookie_dict = self._parse_cookie_dict(cookie_str)
        if not account:
            account = self._decode_login_phone_from_cookie(cookie_dict)

        logger.info(f"[139引擎] 开始执行 139 SSO 鉴权流程 (卡槽 {slot_idx} - 账号: {account or '未填'})...")

        no_proxy = {"http": None, "https": None}
        mail_ua = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/120.0.0.0"
        sess = requests.Session()
        sess.headers.update({"User-Agent": mail_ua})
        for k, v in cookie_dict.items():
            for dom in (".mail.10086.cn", "mail.10086.cn", "smsrebuild1.mail.10086.cn"):
                sess.cookies.set(k, v, domain=dom, path="/")

        def _sync_cookies_from_resp(resp_obj):
            if resp_obj is not None:
                for c in resp_obj.cookies:
                    if c.name and c.value:
                        cookie_dict[c.name] = c.value
            for c in sess.cookies:
                if c.name and c.value:
                    cookie_dict[c.name] = c.value

        def _extract_sid_rmkey():
            s_val = cookie_dict.get("Os_SSo_Sid") or cookie_dict.get("Os_SSO_Sid") or ""
            r_val = cookie_dict.get("RMKEY") or ""
            return s_val, r_val

        def _try_get_artifact(s_val):
            art_url = f"https://smsrebuild1.mail.10086.cn/setting/s?func={urllib.parse.quote('umc:getArtifact')}&sid={s_val}&cguid={str(int(time.time() * 1000))}"
            xml_body = b"<object><int name=\"appId\">16</int><int name=\"envAuth\">1</int></object>"
            art_resp = sess.post(
                art_url,
                data=xml_body,
                headers={
                    "Content-Type": "text/xml; charset=utf-8",
                    "Cookie": self._serialize_cookie_dict(cookie_dict),
                    "Origin": "https://mail.10086.cn",
                    "Referer": "https://mail.10086.cn/",
                    "User-Agent": mail_ua
                },
                proxies=no_proxy,
                timeout=15
            )
            _sync_cookies_from_resp(art_resp)
            art_body = art_resp.text
            mm = (
                re.search(r'"artifact"\s*:\s*"([^"]+)"', art_body)
                or re.search(r'artifact\s*[:=]\s*"([^"]+)"', art_body)
                or re.search(r'<string[^>]*name="artifact"[^>]*>\s*([^<]+)\s*</string>', art_body)
            )
            return mm.group(1).strip() if mm else ""

        def _try_refresh_mail_session_with_cookies():
            try:
                r_home = sess.get(
                    "https://mail.10086.cn/",
                    headers={"Cookie": self._serialize_cookie_dict(cookie_dict), "User-Agent": mail_ua},
                    proxies=no_proxy,
                    allow_redirects=True,
                    timeout=15
                )
                _sync_cookies_from_resp(r_home)
                m_sid = re.search(r'[?&]sid=([^&"\']+)', r_home.url or "")
                if m_sid and m_sid.group(1):
                    cookie_dict["Os_SSo_Sid"] = m_sid.group(1)
            except Exception:
                pass

        def _try_password_login():
            import http.cookiejar
            jar = http.cookiejar.CookieJar()
            for k, v in cookie_dict.items():
                jar.set_cookie(http.cookiejar.Cookie(
                    0, k, v, None, False, ".mail.10086.cn", True, True, "/", True, False, None, True, None, None, {}
                ))
            opener = urllib.request.build_opener(urllib.request.HTTPCookieProcessor(jar))
            b64_acc = base64.b64encode(account.encode()).decode()
            cguid = str(int(time.time() * 1000))
            default_page = f"https://mail.10086.cn/default.html?s=1&v=0&u={b64_acc}&m=1&ec=S001&resource=indexLogin&clientid=1003&auto=on&cguid={cguid}"
            try:
                opener.open(urllib.request.Request(default_page, headers={"User-Agent": mail_ua}), timeout=30).read()
            except Exception:
                pass
            for c in jar:
                if c.name and c.value:
                    cookie_dict[c.name] = c.value
            form_data = urllib.parse.urlencode({
                "UserName": account, "passOld": "", "auto": "on",
                "Password": self._sha1_hex("fetion.com.cn:" + password),
                "webIndexPagePwdLogin": "1", "pwdType": "1",
                "clientId": "1003", "authType": "2",
            })
            req = urllib.request.Request("https://mail.10086.cn/Login/Login.ashx", data=form_data.encode(), method="POST", headers={
                "Content-Type": "application/x-www-form-urlencoded",
                "Cookie": self._serialize_cookie_dict(cookie_dict), "Referer": default_page,
                "Origin": "https://mail.10086.cn", "User-Agent": mail_ua
            })
            no_redirect = urllib.request.build_opener(urllib.request.HTTPCookieProcessor(jar), NoRedirect())
            try:
                resp = no_redirect.open(req, timeout=30)
                location = resp.headers.get("Location", "")
            except urllib.error.HTTPError as e:
                location = e.headers.get("Location", "")
            for c in jar:
                if c.name and c.value:
                    cookie_dict[c.name] = c.value
                    sess.cookies.set(c.name, c.value, domain=".mail.10086.cn", path="/")
            sid_m = re.search(r"sid=([^&]+)", location)
            if sid_m and sid_m.group(1):
                cookie_dict["Os_SSo_Sid"] = sid_m.group(1)

        sid, rmkey = _extract_sid_rmkey()
        if sid and rmkey:
            logger.info(f"[139引擎] 🍪 成功从邮箱 Cookie 提取极速免签金牌 (含 {len(cookie_dict)} 项 Cookie)...")

        artifact = ""
        if sid and rmkey:
            try:
                artifact = _try_get_artifact(sid)
            except Exception as e:
                logger.warning(f"[139引擎] 首次获取 artifact 异常: {e}")

        # 若直接取 artifact 失败，先带完整 Cookie（含 a_l / a_l_2 长效自动登录票据）回访邮箱主页续期会话
        if not artifact and cookie_dict:
            logger.info(f"[139引擎] 尝试携带完整 Cookie (含长效自动登录字段) 刷新 mail.10086.cn 会话...")
            _try_refresh_mail_session_with_cookies()
            sid, rmkey = _extract_sid_rmkey()
            if sid and rmkey:
                try:
                    artifact = _try_get_artifact(sid)
                except Exception as e:
                    logger.warning(f"[139引擎] 刷新后重试 artifact 异常: {e}")

        # 若仍失败且填写了手机号+密码，回退邮箱账号密码直登（同时刷新 a_l / RMKEY / Os_SSo_Sid）
        if not artifact and account and password:
            logger.warning(f"[139引擎] ⚠️ Cookie 续期未拿到 artifact，尝试账号密码直登刷新邮箱会话...")
            _try_password_login()
            sid, rmkey = _extract_sid_rmkey()
            if not sid:
                raise Exception("密码登录被官方风控拦截。请去浏览器登录 mail.10086.cn 复制最新完整 Cookie！")
            if sid and rmkey:
                try:
                    artifact = _try_get_artifact(sid)
                except Exception as e:
                    raise Exception(f"获取 artifact 网络异常: {e}")

        if not sid or not rmkey:
            raise Exception("鉴权参数缺失：未获取到 sid 或 rmkey。")
        if not artifact:
            raise Exception("未取到 artifact，请检查邮箱 Cookie 是否已失效。")

        if not account:
            account = self._decode_login_phone_from_cookie(cookie_dict)
        if not account:
            raise Exception("未能识别 139 手机号，请在后台填写手机号或在 Cookie 中保留 Login_UserNumber。")

        body = {
            "clientkey_decrypt": self.CLIENT_KEY,
            "clienttype": "886",
            "cpid": "507",
            "dycpwd": artifact,
            "extInfo": {"ifOpenAccount": "0"},
            "loginMode": "0",
            "msisdn": str(account).strip(),
            "pintype": "13",
            "secinfo": self._sha1_hex("fetion.com.cn:" + artifact).upper(),
            "version": "20250901",
        }

        iv = os.urandom(16)
        payload = base64.b64encode(iv + aes_cbc_encrypt(self.sorted_json(body).encode(), self.KEY1, iv)).decode()

        final_resp = requests.post("https://user-njs.yun.139.com/user/thirdlogin", data=payload.encode(), headers={
            "hcy-cool-flag": "1",
            "x-huawei-channelSrc": "10246600",
            "x-sdk-channelSrc": "",
            "x-MM-Source": "0",
            "x-UserAgent": "android|23116PN5BC|android15|1.2.6|||1440x3200|10246600",
            "x-DeviceInfo": "4|127.0.0.1|5|1.2.6|Xiaomi|23116PN5BC||02-00-00-00-00-00|android 15|1440x3200|android|||",
            "Content-Type": "text/plain;charset=UTF-8",
            "Accept-Encoding": "gzip",
            "User-Agent": "okhttp/3.12.2"
        }, proxies=no_proxy, timeout=30)

        txt = final_resp.text.strip()
        if txt.startswith("{"):
            layer1 = json.loads(txt)
        else:
            blob = base64.b64decode(txt)
            layer1 = json.loads(aes_cbc_decrypt(blob[16:], self.KEY1, blob[:16]))

        if not layer1.get("data"):
            raise Exception(f"兑换凭证失败: {layer1.get('msg', layer1)}")

        inner = aes_ecb_decrypt(bytes.fromhex(layer1["data"]), self.KEY2)
        final_data = json.loads(inner)

        auth_token = final_data.get("authToken", "")
        if not auth_token:
            raise Exception("最后一步兑换 authToken 失败！")

        account_ret = str(final_data.get("account") or account).strip()
        auth = base64.b64encode(f"pc:{account_ret}:{auth_token}".encode()).decode()
        # 实测新 Token 可通路由后再落盘，彻底避免写入无效凭证
        self.get_personal_host(auth)
        self._persist_slot_token(slot_idx, auth, account_ret, write_config=True)
        self._persist_mail_cookie(slot_idx, cookie_dict, orig_cookie_str)
        logger.info(f"[139引擎] ✅ 鉴权圆满成功！(卡槽 {slot_idx} 已就绪 | 尾号 {auth[-6:]})")
        return auth

    def _pick_freshest_token(self, cfg, slot_idx):
        """比较 config.json 手动 Token 与 .cas139_token_{slot}.json 缓存，永远选中到期时间更晚的那条"""
        suffix = "" if slot_idx == 1 else "_2"
        candidates = []
        manual_tok = (cfg.get(f"yun139_token{suffix}") or "").strip()
        if manual_tok:
            info = self._parse_token_info(manual_tok)
            candidates.append((info[3] if info else 0, manual_tok))
        token_file = self._get_token_cache_path(slot_idx)
        if os.path.exists(token_file):
            try:
                with open(token_file, 'r', encoding='utf-8') as f:
                    d = json.load(f)
                cached_tok = (d.get("auth") or "").strip()
                if cached_tok:
                    info = self._parse_token_info(cached_tok)
                    candidates.append((info[3] if info else 0, cached_tok))
            except Exception:
                pass
        if not candidates:
            return "", 0
        candidates.sort(key=lambda x: x[0], reverse=True)
        return candidates[0][1], candidates[0][0]

    # 100%保留你原来的函数名，纯原生 139 永续架构（Token 剩 <15天自动 authTokenRefresh.do 以旧换新，彻底过期才回退邮箱 Cookie/密码）
    def ensure_auth(self, slot_idx=1, force_refresh=False):
        cfg = read_config()
        suffix = "" if slot_idx == 1 else "_2"
        acc = (cfg.get(f"yun139_phone{suffix}") or "").strip()
        pwd = (cfg.get(f"yun139_password{suffix}") or "").strip()
        cookie_str = (cfg.get(f"yun139_mail_cookie{suffix}") or "").strip()
        has_cookie_or_pwd = bool(cookie_str or (acc and pwd))
        token_file = self._get_token_cache_path(slot_idx)

        best_tok, best_exp = self._pick_freshest_token(cfg, slot_idx)
        now_ts = time.time()
        left_sec = best_exp - now_ts if best_exp > 0 else -1

        # 1. 非强制刷新且剩余有效期 >= 15 天：直接复用，0 额外请求
        if not force_refresh and best_tok and left_sec >= 15 * 86400:
            return best_tok

        # 2. 需要续期（强制刷新 / 剩 <15 天 / 已过期 / 无 Token），加锁防多机并发重登互踢
        with self._refresh_lock:
            now_ts = time.time()
            # 15 秒内其他分机或线程已刚刷新过，直接复用刚落盘的新 Token
            if now_ts - self._last_refresh_ts.get(slot_idx, 0) < 15:
                fresh_tok, fresh_exp = self._pick_freshest_token(read_config(), slot_idx)
                if fresh_tok and (fresh_exp - now_ts) > 120:
                    return fresh_tok

            cfg = read_config()
            best_tok, best_exp = self._pick_freshest_token(cfg, slot_idx)
            left_sec = best_exp - now_ts if best_exp > 0 else -1

            # 2a. 优先走官方 authTokenRefresh.do 以旧换新（只要旧 Token 还没彻底过期就能无感续命 30 天！）
            if best_tok and left_sec > 60:
                try:
                    new_auth = self.refresh_token_with_old(best_tok, slot_idx)
                    self._last_refresh_ts[slot_idx] = time.time()
                    return new_auth
                except Exception as ref_e:
                    logger.warning(f"⚠️ [139原生续期] 卡槽 {slot_idx} 以旧换新未通过 ({ref_e})，准备检查回退...")
                    # 若只是例行 <15 天提前续期失败，且旧 Token 仍剩余 >10 分钟，优先继续用旧 Token 不中断业务
                    if not force_refresh and left_sec > 600:
                        return best_tok

            # 2b. 旧 Token 已彻底过期或强刷验证失败，回退邮箱 Cookie / 密码重新登录
            if not has_cookie_or_pwd:
                if best_tok and left_sec > 0:
                    return best_tok
                raise Exception(f"139 卡槽 {slot_idx} Token 已失效且未配置邮箱 Cookie/密码，无法续期")

            if force_refresh and os.path.exists(token_file):
                try:
                    os.remove(token_file)
                except Exception:
                    pass

            logger.info(f"[139凭证] 卡槽 {slot_idx} {'触发强制重登' if force_refresh else '凭证已过期或不存在'}，执行邮箱 Cookie/密码鉴权...")
            new_auth = self.login(acc, pwd, cookie_str, slot_idx)
            self._last_refresh_ts[slot_idx] = time.time()
            return new_auth

    def proactive_keepalive_all(self):
        """后台巡逻调用：检查 139 双槽 Token，剩余 <15 天或已失效时自动原生续期，确保永不过期"""
        cfg = read_config()
        for slot in (1, 2):
            suffix = "" if slot == 1 else "_2"
            has_any = bool(
                (cfg.get(f"yun139_token{suffix}") or "").strip()
                or (cfg.get(f"yun139_mail_cookie{suffix}") or "").strip()
                or ((cfg.get(f"yun139_phone{suffix}") or "").strip() and (cfg.get(f"yun139_password{suffix}") or "").strip())
            )
            if not has_any:
                continue
            try:
                best_tok, best_exp = self._pick_freshest_token(cfg, slot)
                left_sec = best_exp - time.time() if best_exp > 0 else -1
                if not best_tok or left_sec < 15 * 86400:
                    rem_desc = f"剩 {max(0, int(left_sec // 86400))} 天" if left_sec > 0 else "已过期/缺失"
                    logger.info(f"📡 [139巡逻保活] 卡槽 {slot} 凭证{rem_desc}，触发原生静默续期...")
                    self.ensure_auth(slot, force_refresh=(left_sec <= 60))
            except Exception as e:
                logger.warning(f"⚠️ [139巡逻保活] 卡槽 {slot} 自动续期失败: {e}")
    def cal_sign(self, body, ts, rand_str):
        enc = urllib.parse.quote(body, safe="~!*'()-._")
        joined = "".join(sorted(enc))
        b64 = base64.b64encode(joined.encode()).decode()
        return self._md5(self._md5(b64) + self._md5(f"{ts}:{rand_str}")).upper()

    def get_account(self, auth):
        return base64.b64decode(auth).decode("utf-8", "replace").split(":")[1]

    def cloud_request(self, url, body_obj, auth, extra_headers=None, timeout=30):
        body = json.dumps(body_obj, separators=(",", ":"), ensure_ascii=False)
        ts = time.strftime("%Y-%m-%d %H:%M:%S")
        rand = "".join(random.choices(string.ascii_letters + string.digits, k=16))
        headers = dict(self.HEADERS_BASE)
        headers["Content-Type"] = "application/json;charset=UTF-8"
        
        auth_clean = auth.strip()
        headers["Authorization"] = auth_clean if auth_clean.startswith("Basic") else "Basic " + auth_clean
        headers["mcloud-sign"] = f"{ts},{rand},{self.cal_sign(body, ts, rand)}"
        
        if extra_headers: headers.update(extra_headers)
            
        req = urllib.request.Request(url, data=body.encode("utf-8"), headers=headers, method="POST")
        try:
            with urllib.request.urlopen(req, timeout=timeout) as r:
                resp = json.loads(r.read().decode("utf-8", "replace"))
        except urllib.error.HTTPError as e:
            raise Exception(f"HTTP {e.code}: {e.read().decode('utf-8', 'replace')[:300]}")
            
        if isinstance(resp, dict) and resp.get("success") is False:
            raise Exception(f"API返回失败: code={resp.get('code')} message={resp.get('message')}")
        return resp

    def get_personal_host(self, auth):
        resp = self.cloud_request("https://user-njs.yun.139.com/user/route/qryRoutePolicy", {
            "userInfo": {"userType": 1, "accountType": 1, "accountName": self.get_account(auth)},
            "modAddrType": 1}, auth)
        data = resp.get("data") or {}
        for pol in data.get("routePolicyList", []):
            if pol.get("modName") == "personal": return pol["httpsUrl"].rstrip("/")
        raise Exception(f"路由策略响应异常")

    def make_part_infos(self, size):
        part_size = 512 * 1024 * 1024 if size // (1024 ** 3) > 30 else 100 * 1024 * 1024
        n = (size + part_size - 1) // part_size
        return [{"partNumber": i + 1, "partSize": min(part_size, size - i * part_size), "parallelHashCtx": {"partOffset": i * part_size}} for i in range(min(n, 100))]

    def _async_delete(self, file_id, delay, name, auth=None):
        import time
        try:
            m, s = divmod(int(delay), 60)
            time_str = f"{m}分{s}秒" if m > 0 else f"{s}秒"
            
            logger.info(f"[清理预约] 139云盘：{name} 将在 {time_str}后 永久销毁")
            time.sleep(delay)

            # ⏳ 删前查 Emby：仍在播放则每次延后 15 分钟（最多顺延 12 次 / 3 小时）
            extend_cnt = 0
            while extend_cnt < 12 and is_emby_playing(match_name=name):
                extend_cnt += 1
                logger.info(f"⏳ [清理续命] 139云盘：检测到 Emby 仍在播放【{name}】，顺延 15 分钟销毁 ({extend_cnt}/12)")
                time.sleep(900)
            
            if not auth: auth = self.ensure_auth(1)
            
            cfg = read_config()
            control_host = cfg.get("yun139_control_host", "").strip() or "https://personal-kd-njs.yun.139.com"
            delete_url = control_host.rstrip('/') + "/hcy/file/batchDelete"
            
            body = {"fileIds": [str(file_id)]}
            resp = self.cloud_request(delete_url, body, auth, self.PERSONAL_HEADERS)
                
            if resp.get("success") or resp.get("code") == "0":
                logger.info(f"[空间释放] 💥 139云盘：{name} 已永久销毁，物理空间即时释放！")
            else:
                logger.warning(f"[销毁异常] 139云盘：{name} 失败: {resp}")
        except Exception as e:
            logger.error(f"[销毁报错] 139云盘：{name}: {e}")

    def _safe_json(self, resp, step_name):
        try:
            return resp.json()
        except Exception:
            raw_txt = re.sub(r"<[^>]+>", " ", resp.text or "")
            snippet = re.sub(r"\s+", " ", raw_txt).strip()[:120]
            raise Exception(f"{step_name} 返回非JSON (HTTP {resp.status_code}): {snippet or '空响应'}")

    def _get_caiyun_jwt(self, auth):
        account = self.get_account(auth)
        auth_clean = auth.strip()
        auth_val = auth_clean if auth_clean.startswith("Basic") else "Basic " + auth_clean
        no_proxy = {"http": None, "https": None}
        r1 = requests.post(
            "https://orches.yun.139.com/orchestration/auth-rebuild/token/v1.0/querySpecToken",
            json={"account": account, "toSourceId": "001005"},
            headers={
                "Authorization": auth_val,
                "Content-Type": "application/json",
                "Accept": "application/json, text/plain, */*",
                "Origin": "https://yun.139.com",
                "Referer": "https://yun.139.com/",
                "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/120.0.0.0"
            },
            proxies=no_proxy,
            timeout=15
        )
        spec_resp = self._safe_json(r1, "步骤1-querySpecToken")
        sso_token = (spec_resp.get("data") or {}).get("token", "")
        if not sso_token:
            raise Exception(f"换取 ssoToken 失败: {spec_resp.get('message', spec_resp)}")

        mcloud_ua = "Mozilla/5.0 (iPhone; CPU iPhone OS 15_3_1 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Mobile/15E148 MCloudApp/13.4.1 iPhone AppLanguage/zh-CN"
        # 1. 获取服务器时间戳（对齐前端 /ycloud/api/timestamp）
        ts_val = int(time.time() * 1000)
        try:
            r_ts = requests.get(
                "https://m.mcloud.139.com/ycloud/api/timestamp",
                headers={"User-Agent": mcloud_ua, "Referer": "https://m.mcloud.139.com/"},
                proxies=no_proxy,
                timeout=10
            )
            ts_json = r_ts.json()
            if ts_json and ts_json.get("result"):
                ts_val = ts_json["result"]
        except Exception:
            pass

        # 2. 按前端源码 1:1 计算 x-signature 防篡改签名
        sign_key = "sekaMdYYLIZfbCfm"
        req_id = str(uuid.uuid4())
        nonce = str(uuid.uuid4())
        sig = hashlib.md5(f"{sign_key}{req_id}{ts_val}{nonce}{sign_key}".encode("utf-8")).hexdigest()

        jwt_headers = {
            "Accept": "application/json, text/plain, */*",
            "Content-Type": "application/json;charset=UTF-8",
            "X-Requested-With": "XMLHttpRequest",
            "x-request-id": req_id,
            "x-timestamp": str(ts_val),
            "x-nonce": nonce,
            "x-signature": sig,
            "activityId": "sign_in_3",
            "appVersion": "13.4.1.0",
            "Origin": "https://m.mcloud.139.com",
            "Referer": f"https://m.mcloud.139.com/portal/mobilecloud/index.html?path=newsignin&sourceid=1097&enableShare=1&token={urllib.parse.quote(sso_token)}&targetSourceId=001005",
            "User-Agent": mcloud_ua
        }
        tyrz_payload = {
            "token": sso_token,
            "openAccount": 0,
            "marketName": "sign_in_3",
            "sourceId": "1097"
        }
        r2 = requests.post(
            "https://m.mcloud.139.com/ycloud/auth-service/auth/tyrzLogin",
            json=tyrz_payload,
            headers=jwt_headers,
            proxies=no_proxy,
            timeout=15
        )
        jwt_resp = self._safe_json(r2, "步骤2-tyrzLogin")
        res_obj = jwt_resp.get("result") if isinstance(jwt_resp.get("result"), dict) else {}
        data_obj = jwt_resp.get("data") if isinstance(jwt_resp.get("data"), dict) else {}
        jwt_token = (
            res_obj.get("token", "")
            or res_obj.get("jwtToken", "")
            or data_obj.get("token", "")
            or data_obj.get("jwtToken", "")
            or r2.cookies.get("jwtToken", "")
        )
        if not jwt_token:
            raise Exception(f"换取 jwtToken 失败: {jwt_resp}")
        return jwt_token, account

    def checkin_slot(self, slot_idx):
        auth = self.ensure_auth(slot_idx)
        try:
            jwt_token, account = self._get_caiyun_jwt(auth)
        except Exception:
            auth = self.ensure_auth(slot_idx, force_refresh=True)
            jwt_token, account = self._get_caiyun_jwt(auth)

        no_proxy = {"http": None, "https": None}
        mcloud_ua = "Mozilla/5.0 (iPhone; CPU iPhone OS 15_3_1 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Mobile/15E148 MCloudApp/13.4.1 iPhone AppLanguage/zh-CN"
        headers = {
            "jwtToken": jwt_token,
            "jwttoken": jwt_token,
            "Cookie": f"jwtToken={jwt_token}",
            "Accept": "*/*",
            "appversion": "13.4.1.0",
            "activityid": "sign_in_3",
            "Origin": "https://m.mcloud.139.com",
            "Referer": "https://m.mcloud.139.com/portal/mobilecloud/index.html?path=newsignin&sourceid=1097&enableShare=1&targetSourceId=001005",
            "User-Agent": mcloud_ua
        }
        acc_mask = f"{account[:3]}****{account[-4:]}" if len(account) >= 7 else account

        # 1. 新版每日签到状态查询 (infoV3)
        r_sign = requests.get(
            "https://m.mcloud.139.com/ycloud/signin/page/infoV3?client=app",
            headers=headers, proxies=no_proxy, timeout=15
        )
        sign_resp = self._safe_json(r_sign, "步骤3-infoV3")
        sign_res = sign_resp.get("result") or {}
        today_signed = bool(sign_res.get("todaySignIn"))

        # 2. 若今日未签，调用新版 startSignIn 触发签到
        if not today_signed:
            try:
                r_do = requests.get(
                    "https://m.mcloud.139.com/ycloud/signin/page/startSignIn?client=app",
                    headers=headers, proxies=no_proxy, timeout=15
                )
                do_resp = self._safe_json(r_do, "步骤3b-startSignIn")
                if do_resp.get("code") == 0 or do_resp.get("msg") == "success":
                    today_signed = True
                    # 刷新一次 infoV3 拿最新积分
                    r_sign2 = requests.get(
                        "https://m.mcloud.139.com/ycloud/signin/page/infoV3?client=app",
                        headers=headers, proxies=no_proxy, timeout=15
                    )
                    sign_res = (self._safe_json(r_sign2, "步骤3c-infoV3刷新").get("result")) or sign_res
            except Exception as se:
                logger.warning(f"[139签到] 卡槽 {slot_idx} startSignIn 提示: {se}")

        total_val = sign_res.get("total", sign_res.get("aiBean", "未知"))
        to_receive = sign_res.get("toReceive", 0)

        # 3. 领取待领签到奖励
        if to_receive == 1:
            try:
                requests.get("https://m.mcloud.139.com/ycloud/signin/page/receive", headers=headers, proxies=no_proxy, timeout=15)
            except:
                pass

        # 4. 新版日常小任务列表 (POST taskListV3，兼容数组与字典结构)
        done_tasks = []
        skip_kws = ("开通", "购买", "充值", "付费", "邀请", "好友", "订购", "会员", "分享", "备份", "通知", "绑定", "上传", "相机", "问卷")
        block_steps = {"nda", "interfacecallback", "wechatbinding", "reservationstep"}
        try:
            t_headers = dict(headers)
            t_headers["Content-Type"] = "application/json;charset=UTF-8"
            t_resp = requests.post(
                "https://m.mcloud.139.com/ycloud/signin/task/taskListV3",
                json={"marketname": "sign_in_3", "client": 1, "clientVersion": "13.4.1"},
                headers=t_headers, proxies=no_proxy, timeout=15
            ).json()
            t_res = t_resp.get("result")
            task_groups = []
            if isinstance(t_res, list):
                task_groups = t_res
            elif isinstance(t_res, dict):
                for gk in ("day", "new", "month"):
                    if isinstance(t_res.get(gk), list):
                        task_groups.extend(t_res[gk])

            for task in task_groups:
                if not isinstance(task, dict):
                    continue
                tid = task.get("id")
                tname = re.sub(r"<[^>]+>", "", str(task.get("name") or "")).strip()
                tstate = str(task.get("state") or "")
                tgroup = str(task.get("groupid") or "")
                step_set = set(task.get("stepTypeSet") or [])
                if not tid or tstate == "FINISH" or task.get("enable") == 0 or tgroup == "hidden":
                    continue
                if any(kw in tname for kw in skip_kws):
                    continue
                if step_set & block_steps:
                    continue
                can_click = (tstate == "WAIT_FINISH") or (tstate == "WAIT" and "click" in step_set and "sendcloud" in step_set)
                if can_click:
                    try:
                        c_resp = requests.get(
                            f"https://m.mcloud.139.com/ycloud/signin/task/click?key=task&id={tid}",
                            headers=headers, proxies=no_proxy, timeout=10
                        ).json()
                        if c_resp.get("code") == 0 or c_resp.get("msg") == "success":
                            done_tasks.append(tname or f"任务{tid}")
                        time.sleep(1)
                    except:
                        pass

            if done_tasks:
                try:
                    requests.get("https://m.mcloud.139.com/ycloud/signin/page/receive", headers=headers, proxies=no_proxy, timeout=15)
                    r_ref = requests.get("https://m.mcloud.139.com/ycloud/signin/page/infoV3?client=app", headers=headers, proxies=no_proxy, timeout=15)
                    ref_res = (self._safe_json(r_ref, "步骤4-领奖刷新").get("result")) or {}
                    if ref_res:
                        total_val = ref_res.get("total", ref_res.get("aiBean", total_val))
                except:
                    pass
        except Exception as te:
            logger.warning(f"[139签到] 卡槽 {slot_idx} 日常小任务列表获取跳过: {te}")

        sign_txt = "已签到" if today_signed else "签到未确认"
        task_txt = f"完成小任务 {len(done_tasks)} 项 ({', '.join(done_tasks[:3])})" if done_tasks else "无可自动完成的浏览任务"
        summary = f"卡槽 {slot_idx} ({acc_mask}): ✅ {sign_txt} | 当前AI豆/云朵: {total_val} | {task_txt}"
        logger.info(f"[139签到] {summary}")
        return summary

    def checkin_all_slots(self, manual=False):
        cfg = read_config()
        mode_tag = "手动触发" if manual else "每日定时"
        logger.info(f"[139签到] 📅 开始执行移动云盘双号签到 ({mode_tag})...")
        results = []
        for slot in [1, 2]:
            suffix = "" if slot == 1 else "_2"
            if (
                not cfg.get(f"yun139_phone{suffix}")
                and not cfg.get(f"yun139_mail_cookie{suffix}")
                and not cfg.get(f"yun139_token{suffix}")
            ):
                continue
            try:
                res_line = self.checkin_slot(slot)
                results.append(res_line)
            except Exception as e:
                err_line = f"卡槽 {slot}: ❌ 签到失败 ({e})"
                logger.error(f"[139签到] {err_line}")
                results.append(err_line)
            time.sleep(2)

        if results:
            send_push("📅 移动云盘双号签到报告", "<br>".join(results))
        else:
            logger.warning("[139签到] ⚠️ 未检测到任何已配置的 139 账号卡槽。")

    def empty_recycle_bin(self):
        cfg = read_config()
        control_host = cfg.get("yun139_control_host", "").strip() or "https://personal-kd-njs.yun.139.com"
        list_url = control_host.rstrip('/') + "/hcy/file/list"
        del_file_url = control_host.rstrip('/') + "/hcy/file/batchDelete"
        clear_url = control_host.rstrip('/') + "/hcy/recyclebin/clear"
        self.url_cache.clear()

        for slot in [1, 2]:
            suffix = "" if slot == 1 else "_2"
            if (
                not cfg.get(f"yun139_phone{suffix}")
                and not cfg.get(f"yun139_mail_cookie{suffix}")
                and not cfg.get(f"yun139_token{suffix}")
            ):
                continue

            try:
                auth = self.ensure_auth(slot)
                all_fids = []

                # 1. 收集持久化记录中的跨重启临时文件 fid
                tracked_fids = self._pop_active_fids(slot)
                for fid in tracked_fids:
                    if str(fid) not in all_fids:
                        all_fids.append(str(fid))

                # 2. 若配置了专属临时隔离目录（严防误扫根目录 /），直接在线扫描目录里的全部残留文件
                folder_key = "yun139_temp_folder_id" if slot == 1 else "yun139_temp_folder_id_2"
                custom_folder_id = cfg.get(folder_key, "").strip()
                if custom_folder_id and custom_folder_id not in ("/", "00019700101000000001"):
                    try:
                        cursor = ""
                        for _ in range(10):
                            list_body = {
                                "parentFileId": custom_folder_id,
                                "pageInfo": {"pageSize": 100, "pageCursor": cursor},
                                "orderBy": "updated_at",
                                "orderDirection": "DESC",
                            }
                            l_resp = self.cloud_request(list_url, list_body, auth, self.PERSONAL_HEADERS)
                            l_data = l_resp.get("data") or {}
                            for item in l_data.get("items") or []:
                                fid = item.get("fileId")
                                if fid and item.get("type") != "folder" and str(fid) not in all_fids:
                                    all_fids.append(str(fid))
                            cursor = l_data.get("nextPageCursor") or ""
                            if not cursor:
                                break
                    except Exception as scan_e:
                        logger.warning(f"[139全扫] ⚠️ 卡槽 {slot} 扫描临时目录跳过: {scan_e}")

                # 3. 分批移入回收站（单独捕获异常，防止已销毁的旧 fid 阻断后续清空回收站）
                if all_fids:
                    logger.info(f"[139全扫] 🧹 卡槽 {slot} 共发现 {len(all_fids)} 个临时/残留文件，正在移入回收站...")
                    for idx in range(0, len(all_fids), 50):
                        chunk = all_fids[idx:idx + 50]
                        try:
                            self.cloud_request(del_file_url, {"fileIds": chunk}, auth, self.PERSONAL_HEADERS)
                        except Exception as del_e:
                            logger.warning(f"[139全扫] ⚠️ 卡槽 {slot} 部分历史文件已不存在或删除跳过: {del_e}")
                    time.sleep(2)  # 等云端落入回收站后再彻底粉碎

                # 4. 无论临时目录是否为空，强制彻底清空回收站
                logger.info(f"[清理个人] 🟠 正在强制清空卡槽 {slot} 回收站...")
                resp = self.cloud_request(clear_url, {}, auth, self.PERSONAL_HEADERS)
                if resp.get("success") or resp.get("code") == "0":
                    logger.info(f"[清理个人] 💥 卡槽 {slot} 临时目录与回收站已全部清空，物理空间真实释放！")
                else:
                    logger.warning(f"[清理异常] 卡槽 {slot} 清空回收站失败: {resp}")
            except Exception as e:
                logger.error(f"[清理报错] 卡槽 {slot}: {e}")

    # ==========================
    # 🌟 核心：主备容灾切换逻辑 🌟
    # ==========================
    def get_direct_link(self, sha256_hash, file_size, file_name, parent_id="/"):
        import threading
        now = time.time()
        
        # 1. 查缓存
        if sha256_hash in self.url_cache:
            cached_url, exp = self.url_cache[sha256_hash]
            if now < exp:
                logger.info(f"[直链缓存] ⚡ 命中本地内存直链缓存，免查官方 API: {file_name}")
                return cached_url

        cfg = read_config()
        # 2. 读取后台策略：决定谁首发，谁兜底
        strategy = cfg.get("yun139_strategy", "slot1")
        first_slot = 2 if strategy == "slot2" else 1
        second_slot = 1 if first_slot == 2 else 2

        try:
            # 首发尝试
            return self._do_get_direct_link(first_slot, sha256_hash, file_size, file_name, parent_id, now)
        except Exception as e1:
            logger.warning(f"⚠️ [云盘容灾] 首发账号(卡槽{first_slot})获取失败: {e1}，正在无缝切换至卡槽{second_slot}...")
            try:
                # 兜底尝试
                return self._do_get_direct_link(second_slot, sha256_hash, file_size, file_name, parent_id, now)
            except Exception as e2:
                logger.error(f"❌ [阵亡警报] 两个卡槽均无法承载: {e2}")
                raise Exception(f"139所有卡槽均失效！首选({first_slot})错: {e1} | 备用({second_slot})错: {e2}")

    def _do_get_direct_link(self, slot_idx, sha256_hash, file_size, file_name, parent_id, now):
        cfg = read_config()
        
        try: delay_sec = int(cfg.get('delete_delay_139', 14400))
        except: delay_sec = 14400
        
        try: cache_ttl = int(cfg.get('yun139_link_expire', 7200))
        except: cache_ttl = 7200
        
        # 👈 智能判断：如果是1号槽取原ID，2号槽取专属ID
        folder_key = "yun139_temp_folder_id" if slot_idx == 1 else "yun139_temp_folder_id_2"
        custom_folder_id = cfg.get(folder_key, "").strip()
        if custom_folder_id:
            parent_id = custom_folder_id
            
        auth = self.ensure_auth(slot_idx)
        try: host = self.get_personal_host(auth)
        except Exception:
            # Token如果失效，走原生强刷（优先 authTokenRefresh.do，再回退邮箱 Cookie/密码）
            auth = self.ensure_auth(slot_idx, force_refresh=True)
            host = self.get_personal_host(auth)

        body = {
            "contentHash": sha256_hash, "contentHashAlgorithm": "SHA256", "contentType": "application/octet-stream", "parallelUpload": False,
            "partInfos": self.make_part_infos(file_size), "size": file_size, "parentFileId": parent_id, "name": file_name, "type": "file", "fileRenameMode": "auto_rename",
        }
        
        resp = self.cloud_request(host + "/file/create", body, auth, self.PERSONAL_HEADERS)
        data = resp.get("data", {})
        
        fid = ""
        if data.get("rapidUpload") and not data.get("partInfos"):
            fid = data.get("fileId", "")
        elif data.get("exist"):
            fid = data.get("fileId", "")
            if not fid: raise Exception("云端已存在该文件但未返回 fileId")
            
        if not fid: raise Exception("秒传未命中，CAS已失效或服务端要求真实切片上传")

        dl_resp = self.cloud_request(host + "/file/getDownloadUrl", {"fileId": str(fid)}, auth, self.PERSONAL_HEADERS)
        dl_data = dl_resp.get("data")
        final_url = ""
        
        if isinstance(dl_data, str) and dl_data.startswith("http"): final_url = dl_data
        elif isinstance(dl_data, dict):
            for k in ("downloadUrl", "downloadURL", "url", "fileUrl", "cdnUrl"):
                if dl_data.get(k): 
                    final_url = dl_data[k]
                    break
                    
        if not final_url: raise Exception("秒传成功，但无法解析下载链接")
        
        self.url_cache[sha256_hash] = (final_url, now + cache_ttl)
        self._add_active_fid(slot_idx, str(fid))
        
        # 将明确的 auth 传入异步销毁函数，避免它默认拿卡槽 1
        if delay_sec > 0:
            import threading
            threading.Thread(target=self._async_delete, args=(fid, delay_sec, file_name, auth), daemon=True).start()

        return final_url

cloud139_native = Cloud139NativeEngine()

# ==========================================
# ☁️ 天翼云核心功能类 (个人云专属)
# ==========================================
class TianyiPersonalUploader:
    def __init__(self):
        self.rsa_keys = {}
        self.session = requests.Session()
        self.app_key = '600100422'

    def _md5(self, text): return hashlib.md5(text.encode('utf-8')).hexdigest().upper()
    def _random_string(self, length=16): return ''.join(random.choices('0123456789abcdef', k=length))
    def _get_timestamp(self): return str(int(time.time() * 1000))
    def _encode_uri(self, text): return urllib.parse.quote(text, safe='~()*!.\'-_')
    def _get_slice_size(self, file_size):
        try: size = int(file_size)
        except: return '10485760'  
        D = 10485760
        if size > D * 2 * 999: return str(max(math.ceil(size / 1999 / D), 5) * D)
        elif size > D * 999: return str(D * 2)
        return str(D)

    def get_base_headers(self, cookie):
        return {'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36', 'Cookie': cookie, 'Accept': 'application/json;charset=UTF-8'}

    def get_rsa_key(self, session_key, cookie):
        cached = self.rsa_keys.get(session_key)
        if cached and time.time() < cached.get('_cache_expire_ts', 0):
            return cached
        self.rsa_keys.pop(session_key, None)
        ts = self._get_timestamp()
        sign = self._md5(f"AppKey={self.app_key}&Timestamp={ts}")
        url = f"https://cloud.189.cn/api/security/generateRsaKey.action?sessionKey={urllib.parse.quote(session_key)}"
        h = self.get_base_headers(cookie)
        h.update({'Sign-Type': '1', 'Signature': sign, 'Timestamp': ts, 'AppKey': self.app_key, 'SessionKey': session_key})
        try:
            res = self.session.get(url, headers=h, timeout=10).json()
            if 'pubKey' in res:
                res['_cache_expire_ts'] = _calc_rsa_expire_ts(res)
                self.rsa_keys[session_key] = res
                return res
            raise Exception(f"获取个人云公钥失败: {res}")
        except Exception as e:
            raise e

    def build_request(self, params, uri, req_id, session_key, cookie):
        rsa = self.get_rsa_key(session_key, cookie)
        ukey, ts = self._random_string(16), self._get_timestamp()
        p_str = '&'.join([f"{k}={v}" for k, v in params.items()])
        enc_p = AES.new(ukey.encode('utf-8'), AES.MODE_ECB).encrypt(pad(p_str.encode('utf-8'), 16)).hex().upper()
        rsa_c = PKCS1_v1_5.new(RSA.import_key(f"-----BEGIN PUBLIC KEY-----\n{rsa['pubKey']}\n-----END PUBLIC KEY-----"))
        enc_t = base64.b64encode(rsa_c.encrypt(ukey.encode('utf-8'))).decode('utf-8')
        sign = hmac.new(ukey.encode('utf-8'), f"SessionKey={session_key}&Operate=GET&RequestURI={uri}&Date={ts}&params={enc_p}".encode('utf-8'), hashlib.sha1).hexdigest().upper()
        h = self.get_base_headers(cookie)
        h.update({'X-Request-Date': ts, 'X-Request-ID': req_id, 'SessionKey': session_key, 'EncryptionText': enc_t, 'PkId': rsa['pkId'], 'Signature': sign})
        return f"https://upload.cloud.189.cn{uri}?params={enc_p}", h

    def get_personal_items(self, folder_id, cookie):
        url = f"https://cloud.189.cn/api/open/file/listFiles.action?folderId={folder_id}&pageNum=1&pageSize=1000"
        try:
            res = self.session.get(url, headers=self.get_base_headers(cookie), timeout=10).json()
            ao = res.get('fileListAO', {})
            return [{'fileName': f['name'], 'fileId': f['id'], 'isFolder': 'id' in f and 'fileId' not in f} for f in ao.get('folderList', []) + ao.get('fileList', [])]
        except: return []

    def delete_item(self, file_id, cookie):
        url = f"https://cloud.189.cn/api/open/file/deleteFile.action?fileId={file_id}"
        try: return self.session.get(url, headers=self.get_base_headers(cookie), timeout=10).status_code == 200
        except: return False
        
    def empty_personal_recycle(self, session_key, cookie):
        url = "https://cloud.189.cn/api/open/batch/createBatchTask.action"
        payload = {"type": "EMPTY_RECYCLE", "taskInfos": "[]", "targetFolderId": "", "sessionKey": session_key}
        try:
            res = self.session.post(url, data=payload, headers=self.get_base_headers(cookie), timeout=10).json()
            if str(res.get("res_code")) == "0": return True
        except: pass
        return False

    def check_exists_personal(self, folder_id, md5, size, smd5, safe_name, session_key, cookie):
        f_md5, s_md5 = str(md5).upper(), str(smd5).upper()
        slice_size = self._get_slice_size(size)
        init_p = {'parentFolderId': folder_id, 'fileName': self._encode_uri(safe_name), 'fileSize': str(size), 'sliceSize': slice_size, 'fileMd5': f_md5, 'sliceMd5': s_md5, 'lazyCheck': '1', 'opertype': '3'}
        for _rsa_try in range(2):
            req_id = str(uuid.uuid4())
            url, h = self.build_request(init_p, '/person/initMultiUpload', req_id, session_key, cookie)
            res = self.session.get(url, headers=h, timeout=10).json()
            if res.get('code') != 'SUCCESS':
                msg_str = str(res.get('msg', ''))
                if _rsa_try == 0 and 'privatekey' in msg_str.lower():
                    self.rsa_keys.pop(session_key, None)
                    logger.info("[公钥刷新] 个人云临时 RSA 公钥过期，已清空缓存并免重登直接重取...")
                    continue
                if is_189_auth_error(msg_str):
                    raise Exception(f"个人云探测拒绝_AUTH_FAIL: {msg_str}")
                raise Exception(f"个人云探测失败: {msg_str}")
            up_id = res['data']['uploadFileId']
            ck_p = {'fileMd5': f_md5, 'sliceMd5': s_md5, 'uploadFileId': up_id}
            url, h = self.build_request(ck_p, '/person/checkTransSecond', req_id, session_key, cookie)
            ck_res = self.session.get(url, headers=h, timeout=10).json()
            if _rsa_try == 0 and 'privatekey' in str(ck_res).lower():
                self.rsa_keys.pop(session_key, None)
                logger.info("[公钥刷新] 个人云临时 RSA 公钥过期，已清空缓存并免重登直接重取...")
                continue
            return bool(ck_res.get('data', {}).get('fileDataExists'))

    def rapid_upload_personal(self, folder_id, md5, size, smd5, safe_name, session_key, cookie, skip_existing_check=False):
        f_md5, s_md5 = str(md5).upper(), str(smd5).upper()
        if not skip_existing_check:
            items = self.get_personal_items(folder_id, cookie)
            for i in items:
                if i['fileName'] == safe_name or f_md5 in i['fileName']: return i['fileId']

        slice_size = self._get_slice_size(size)
        init_p = {'parentFolderId': folder_id, 'fileName': self._encode_uri(safe_name), 'fileSize': str(size), 'sliceSize': slice_size, 'fileMd5': f_md5, 'sliceMd5': s_md5, 'lazyCheck': '1', 'opertype': '3'}
        for _rsa_try in range(2):
            req_id = str(uuid.uuid4())
            url, h = self.build_request(init_p, '/person/initMultiUpload', req_id, session_key, cookie)
            res = self.session.get(url, headers=h, timeout=10).json()
            if _rsa_try == 0 and 'privatekey' in str(res).lower():
                self.rsa_keys.pop(session_key, None)
                logger.info("[公钥刷新] 个人云临时 RSA 公钥过期，已清空缓存并免重登直接重取...")
                continue

            if res.get('code') != 'SUCCESS':
                msg_str = str(res.get('msg') or res)
                if is_189_auth_error(msg_str):
                    raise Exception(f"个人云秒传初始化拒绝_AUTH_FAIL: {msg_str}")
                raise Exception(f"个人云秒传初始化失败: {msg_str}")

            up_id = res['data']['uploadFileId']
            ck_p = {'fileMd5': f_md5, 'sliceMd5': s_md5, 'uploadFileId': up_id}
            url, h = self.build_request(ck_p, '/person/checkTransSecond', req_id, session_key, cookie)
            ck_res = self.session.get(url, headers=h, timeout=10).json()
            if _rsa_try == 0 and 'privatekey' in str(ck_res).lower():
                self.rsa_keys.pop(session_key, None)
                logger.info("[公钥刷新] 个人云临时 RSA 公钥过期，已清空缓存并免重登直接重取...")
                continue
            if not ck_res.get('data', {}).get('fileDataExists'):
                raise Exception("云端无此文件")

            cm_p = {'uploadFileId': up_id, 'fileMd5': f_md5, 'sliceMd5': s_md5, 'lazyCheck': '1', 'opertype': '3'}
            url, h = self.build_request(cm_p, '/person/commitMultiUploadFile', req_id, session_key, cookie)
            cm_res = self.session.get(url, headers=h, timeout=10).json()
            if _rsa_try == 0 and 'privatekey' in str(cm_res).lower():
                self.rsa_keys.pop(session_key, None)
                logger.info("[公钥刷新] 个人云临时 RSA 公钥过期，已清空缓存并免重登直接重取...")
                continue
            fid = (cm_res.get('file') or {}).get('id') or (cm_res.get('file') or {}).get('userFileId')
            if fid:
                return fid
            raise Exception(f"个人云秒传确认失败: {cm_res.get('msg') or cm_res}")

    def get_direct_url(self, file_id, session_key, cookie, client_ua=""):
        url = "https://cloud.189.cn/api/portal/getFileInfo.action"
        params = {"fileId": str(file_id), "noCache": str(random.random())}
        headers = {
            "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
            "Cookie": cookie, "Accept": "application/json;charset=UTF-8", "Referer": "https://cloud.189.cn/"
        }
        
        try:
            res = self.session.get(url, params=params, headers=headers, timeout=10).json()
            down_url = res.get('downloadUrl') or res.get('fileDownloadUrl')
            
            if down_url:
                api_url = down_url.replace('&amp;', '&')
                if api_url.startswith('//'): api_url = 'https:' + api_url
                elif not api_url.startswith('http'): api_url = 'https://' + api_url
                
                unwrap_headers = {
                    "User-Agent": client_ua if client_ua else headers["User-Agent"],
                    "Cookie": cookie, "Accept-Encoding": "identity"
                }
                
                unwrap_res = requests.get(api_url, headers=unwrap_headers, allow_redirects=False, timeout=10)
                status_code = unwrap_res.status_code
                
                gateway_url = None
                if status_code in [301, 302, 303, 307, 308]: 
                    loc = unwrap_res.headers.get('Location')
                    if loc and loc.startswith("http://"): loc = loc.replace("http://", "https://", 1)
                    gateway_url = loc
                elif status_code == 200: 
                    if api_url.startswith("http://"): api_url = api_url.replace("http://", "https://", 1)
                    gateway_url = api_url
                else: raise Exception(f"底层破冰失败 (HTTP {status_code})")
                
                if gateway_url:
                    try:
                        probe_res = requests.get(gateway_url, headers=unwrap_headers, allow_redirects=False, timeout=5)
                        if probe_res.status_code in [301, 302, 303, 307, 308]:
                            deep_loc = probe_res.headers.get('Location')
                            if deep_loc: logger.info(f"[无痕探测] 个人云已分配物理节点: {urllib.parse.urlparse(deep_loc).netloc}")
                    except: pass
                
                return gateway_url
                    
            raise Exception(f"提取个人云直链失败(OpenList逻辑): {res}")
        except Exception as e: raise e

personal_client = TianyiPersonalUploader()

# ==========================================
# 🧹 虚空造物清理工
# ==========================================
def delayed_delete_openlist_file(host, token, dir_path, file_name, delay=120):
    time.sleep(delay)
    try:
        headers = {"Authorization": token} if token else {}
        payload = {"dir": dir_path, "names": [file_name]}
        requests.post(f"{host}/api/fs/remove", json=payload, headers=headers, timeout=10)
    except: pass

def cleanup_worker(name, f_md5, fam_id, fold_id, session_key, cache_key=None):
    ckey = cache_key or f_md5
    try:
        with cache_lock:
            if ckey not in upload_cache: return
            expire_time = upload_cache[ckey]['expire']
            
        expire_str = time.strftime("%H:%M:%S", time.localtime(expire_time))
        logger.info(f"[清理预约] 🕰️ 家庭云：预定于 {expire_str} 执行【{name}】清理任务。")
        
        extend_cnt = 0
        while True:
            with cache_lock:
                if ckey not in upload_cache: return
                expire_time = upload_cache[ckey]['expire']
                meta = md5_play_meta.get(ckey, {})
                
            now = time.time()
            if now >= expire_time:
                if extend_cnt < 12 and is_emby_playing(item_id=meta.get('item_id'), match_name=meta.get('orig_name') or name):
                    extend_cnt += 1
                    with cache_lock:
                        if ckey in upload_cache:
                            upload_cache[ckey]['expire'] = time.time() + 900
                    logger.info(f"⏳ [清理续命] 家庭云：检测到 Emby 仍在播放【{name}】，自动延后 15 分钟清理 ({extend_cnt}/12)")
                    continue
                break
            sleep_time = expire_time - now
            if sleep_time > 0: time.sleep(sleep_time + 1)

        try:
            items = family_client.get_family_items(fam_id, fold_id, session_key)
            real_fid = next((i['fileId'] for i in items if f_md5 in i['fileName'] or i['fileName'] == name), None)
            
            if real_fid and family_client.delete_item(fam_id, real_fid, session_key):
                logger.info(f"[移入纸篓] 🗑️ 家庭云：【{name}】已成功移入回收站。")
                time.sleep(2) 
                if family_client.empty_family_recycle(fam_id, session_key):
                    logger.info(f"[空间释放] ♻️ 家庭云：回收站已清空，物理空间真实释放！")
        except: pass
            
        with cache_lock:
            if ckey in upload_cache: del upload_cache[ckey]
            md5_play_meta.pop(ckey, None)
    finally:
        with cache_lock:
            active_cleanup_tasks.discard(('family', ckey))

def personal_cleanup_worker(file_id, session_key, cookie, f_md5, cache_key=None):
    ckey = cache_key or f_md5
    try:
        with cache_lock:
            if ckey not in upload_cache: return
            expire_time = upload_cache[ckey]['expire']
        
        expire_str = time.strftime("%H:%M:%S", time.localtime(expire_time))
        logger.info(f"[清理预约] 🕰️ 个人云：预定于 {expire_str} 执行文件销毁任务。")
        
        extend_cnt = 0
        while True:
            with cache_lock:
                if ckey not in upload_cache: return
                expire_time = upload_cache[ckey]['expire']
                meta = md5_play_meta.get(ckey, {})
            now = time.time()
            if now >= expire_time:
                if extend_cnt < 12 and is_emby_playing(item_id=meta.get('item_id'), match_name=meta.get('orig_name')):
                    extend_cnt += 1
                    with cache_lock:
                        if ckey in upload_cache:
                            upload_cache[ckey]['expire'] = time.time() + 900
                    logger.info(f"⏳ [清理续命] 个人云：检测到 Emby 仍在播放，自动延后 15 分钟销毁 ({extend_cnt}/12)")
                    continue
                break
            sleep_time = expire_time - now
            if sleep_time > 0: time.sleep(sleep_time + 1)
            
        try:
            if personal_client.delete_item(file_id, cookie):
                logger.info(f"[移入纸篓] 🗑️ 个人云：文件已成功移入回收站。")
                time.sleep(2)
                if personal_client.empty_personal_recycle(session_key, cookie): 
                    logger.info(f"[空间释放] ♻️ 个人云：回收站已清空，物理空间真实释放！")
        except: pass
        
        with cache_lock:
            if ckey in upload_cache: del upload_cache[ckey]
            md5_play_meta.pop(ckey, None)
    finally:
        with cache_lock:
            active_cleanup_tasks.discard(('personal', ckey))

def start_cleanup_once(c_type, f_md5, real_fid, safe_name, fam_id, fam_fd, target_sk, target_cookie, cache_key=None):
    """防重复启动清理线程：同一通道+同一隔离键仅允许存在一个倒计时线程"""
    ckey = cache_key or f_md5
    cleanup_key = (c_type, ckey)
    with cache_lock:
        if cleanup_key in active_cleanup_tasks:
            return
        active_cleanup_tasks.add(cleanup_key)
    if c_type == 'personal':
        threading.Thread(target=personal_cleanup_worker, args=(real_fid, target_sk, target_cookie, f_md5, ckey), daemon=True).start()
    else:
        threading.Thread(target=cleanup_worker, args=(safe_name, f_md5, fam_id, fam_fd, target_sk, ckey), daemon=True).start()

@app_main.route('/smart_proxy/<path:filename>', methods=['GET', 'HEAD'])
@app_302.route('/smart_proxy/<path:filename>', methods=['GET', 'HEAD'])
def smart_proxy(filename=""):
    """智能流代理：真蓝光底层清洗防花屏，假蓝光(MKV)原样透传防报错"""
    target_url = request.args.get('url')
    start_offset = int(request.args.get('offset', 0))
    raw_size = int(request.args.get('size', 0))
    vid_type = request.args.get('type', 'm2ts')

    if not target_url: return "Missing URL", 400

    is_m2ts = (vid_type == 'm2ts')
    if is_m2ts:
        ts_total_size = (raw_size // 192) * 188
        content_type = 'video/mp2t'
    else:
        ts_total_size = raw_size
        content_type = 'video/x-matroska' if vid_type == 'mkv' else 'video/mp4'

    range_header = request.headers.get('Range', None)
    if not range_header:
        req_start, req_end = 0, ts_total_size - 1
        status_code = 200
    else:
        byte_range = range_header.replace('bytes=', '').split('-')
        req_start = int(byte_range[0])
        req_end = int(byte_range[1]) if len(byte_range) > 1 and byte_range[1] else ts_total_size - 1
        status_code = 206

    req_start = max(0, min(req_start, ts_total_size - 1))
    req_end = max(req_start, min(req_end, ts_total_size - 1))
    content_len = req_end - req_start + 1
    resp_headers = {
        'Content-Type': content_type,
        'Accept-Ranges': 'bytes',
        'Content-Range': f'bytes {req_start}-{req_end}/{ts_total_size}',
        'Content-Length': str(content_len),
    }
    if request.method == 'HEAD':
        return Response(b'', status=status_code, headers=resp_headers)
    if is_m2ts:
        aligned_req_start = (req_start // 188) * 188
        packet_start_idx = aligned_req_start // 188
        packet_end_idx = req_end // 188
        upstream_start = start_offset + packet_start_idx * 192
        upstream_end = start_offset + (packet_end_idx + 1) * 192 - 1
        skip_bytes = req_start - aligned_req_start
    else:
        upstream_start = start_offset + req_start
        upstream_end = start_offset + req_end
        skip_bytes = 0

    upstream_resp = requests.get(
        target_url, 
        headers={'Range': f'bytes={upstream_start}-{upstream_end}', 'User-Agent': request.headers.get('User-Agent', 'Mozilla/5.0')}, 
        stream=True, timeout=25
    )

    def generate():
        bytes_sent = 0
        if is_m2ts:
            leftover = b""
            nonlocal skip_bytes
            for chunk in upstream_resp.iter_content(chunk_size=192 * 4096):
                if not chunk: continue
                chunk = leftover + chunk
                num_packets = len(chunk) // 192
                if num_packets > 0:
                    valid_len = num_packets * 192
                    block_data = chunk[:valid_len]
                    leftover = chunk[valid_len:]
                    
                    # 🚀 C 语言底层极速洗流：剥除 4 字节时间戳
                    out_bytes = b"".join(block_data[i+4:i+192] for i in range(0, valid_len, 192))
                    
                    if skip_bytes > 0:
                        if len(out_bytes) > skip_bytes:
                            out_bytes = out_bytes[skip_bytes:]
                            skip_bytes = 0
                        else:
                            skip_bytes -= len(out_bytes)
                            continue
                    
                    remaining = content_len - bytes_sent
                    if len(out_bytes) > remaining: out_bytes = out_bytes[:remaining]
                    if out_bytes:
                        bytes_sent += len(out_bytes)
                        yield out_bytes
                    if bytes_sent >= content_len: break
                else:
                    leftover = chunk
        else:
            # 🚀 假 ISO（真 MKV/MP4）：绝对原样透传
            for chunk in upstream_resp.iter_content(chunk_size=1024 * 1024):
                if not chunk: continue
                remaining = content_len - bytes_sent
                if len(chunk) > remaining: chunk = chunk[:remaining]
                if chunk:
                    bytes_sent += len(chunk)
                    yield chunk
                if bytes_sent >= content_len: break

    return Response(generate(), status=status_code, headers=resp_headers)

@app_main.route('/play', methods=['GET', 'HEAD'])
def play():
    global iso_meta_cache
    global iso_scan_locks
    global media_resolve_locks

    cas = request.args.get('cas')
    drive_type = request.args.get('drive', '189').strip()
    file_path_param = request.args.get('path', '').strip()
    show_name_from_url = request.args.get('show', '').strip()
    
    client_ua = request.headers.get('User-Agent', '')
    client_ip = request.headers.get('X-Forwarded-For', request.remote_addr)
    if client_ip: client_ip = client_ip.split(',')[0].strip()
    
    cfg = read_config()

    # ☁️ 校验自备 189 网盘用户的签名路由参数（由 5001 端口识别 Emby 用户后签发）
    byoc_uid = ""
    raw_byoc_uid = request.args.get('byoc_uid', '').strip()
    if raw_byoc_uid:
        if _verify_byoc_uid(raw_byoc_uid, request.args.get('byoc_ts', ''), request.args.get('byoc_sig', '')):
            byoc_uid = raw_byoc_uid
        else:
            logger.warning(f"[自备189] 无效或过期的用户路由签名 (uid={raw_byoc_uid})")
            return "播放路由签名无效或已过期，请返回 Emby 重新点播", 403

    if byoc_uid:
        if drive_type == '189_native' and cas:
            drive_type = '189'  # 自备用户强制走自己的 189 原生秒传，绝不走主服 5244
        elif drive_type in ('139', '139_native', 'direct'):
            return "当前账号为自备 189 网盘模式，暂不支持播放 139 或主服直连资源", 403
    elif str(cfg.get('force_mode_b', 'false')).lower() == 'true' and cas and drive_type == '189':
        drive_type = '189_native'

    pb_item = request.args.get('pb_item', '')
    if pb_item:
        with cache_lock:
            tk = playback_tickets.get(str(pb_item))
            if isinstance(tk, dict) and time.time() < tk.get('expire', 0):
                tk['expire'] = time.time() + 1500  # 合法拉流/拖动/重连，自动滑动续期 25 分钟

    range_header = request.headers.get('Range', '')
    if request.method == 'GET' and range_header and drive_type not in ['189_native', '139_native', '139', 'direct']:
        match = re.match(r'bytes=\d+-(\d+)', range_header)
        if match:
            end_byte = int(match.group(1))
            if 1 < end_byte < 2 * 1024 * 1024:
                is_already_cached = False
                if cas:
                    try:
                        _j_chk = parse_cas_content(cas)
                        _md5_chk = str(_j_chk.get('md5') or _j_chk.get('fileMd5') or _j_chk.get('fileMD5') or '').upper()
                        if _md5_chk:
                            with cache_lock:
                                is_already_cached = _md5_chk in upload_cache
                    except:
                        pass
                if not is_already_cached:
                    with cache_lock:
                        tk = playback_tickets.get(str(pb_item))
                        has_valid_ticket = isinstance(tk, dict) and time.time() < tk.get('expire', 0)
                    if not has_valid_ticket:
                        logger.warning(f"[防刷拦截] 无点播通行证，拒绝极小预读嗅探 (Range: {range_header} | UA: {client_ua[:40]})")
                        return "Sniff Blocked", 403

    # ==========================================
    # ⚡ 模式 B：189 原生虚空直连解析
    # ==========================================
    if drive_type == '189_native':
        if not cas: return "❌ 缺失 cas 核心代码", 400
        ol_host = cfg.get('openlist_host', 'http://127.0.0.1:5244').rstrip('/')
        ol_token = cfg.get('openlist_token', '')
        headers = {"Authorization": ol_token} if ol_token else {}
        
        try:
            j = parse_cas_content(cas)
            if not j: return "❌ CAS 解析失败", 400
                
            f_md5 = j.get('md5') or j.get('fileMd5') or j.get('fileMD5')
            safe_name = j.get('name') or j.get('fileName') or "unknown.mp4"
            cas_payload = base64.b64encode(json.dumps(j, ensure_ascii=False).encode('utf-8')).decode('utf-8')
            
            with cache_lock:
                if f_md5 not in media_resolve_locks:
                    media_resolve_locks[f_md5] = threading.Lock()
                file_lock = media_resolve_locks[f_md5]

            # 🚀 并发门卫：只放第一个请求进去造物，其余的在门外乖乖等直链！
            with file_lock:
                with cache_lock:
                    if f_md5 in native_link_cache:
                        cached_url, expire_time = native_link_cache[f_md5]
                        if time.time() < expire_time: 
                            now_t = time.time()
                            if now_t - print_throttle_cache.get(f"hit_{f_md5}", 0) > 10:
                                logger.info(f"⚡ [直链缓存] 极速下发 189_native 播放地址")
                                print_throttle_cache[f"hit_{f_md5}"] = now_t
                            return redirect(cached_url)
                        else: del native_link_cache[f_md5] 
            
                logger.info(f"========== 🕵️‍♂️ 189原生直连(模式B) 链路日志 START ==========")
                logger.info(f"[原生直通] 请求原生直通: {safe_name}")

                target_dir = cfg.get('network_cas_path_native', '/177/177-原生直连').rstrip('/')
                temp_file_name = f"temp_play_{f_md5}.cas"
                target_path = f"{target_dir}/{temp_file_name}"
                
                put_headers = headers.copy()
                put_headers.update({"File-Path": urllib.parse.quote(target_path, safe='/'), "Content-Length": str(len(cas_payload.encode('utf-8'))), "Content-Type": "application/octet-stream"})
                
                logger.info(f"[虚空造物] 正在向云端动态写入临时伪装凭证...")
                put_res = requests.put(f"{ol_host}/api/fs/put", data=cas_payload.encode('utf-8'), headers=put_headers, timeout=10)
                if put_res.status_code != 200:
                    logger.error(f"❌ [致命错误] OpenList 写入临时文件失败! 状态码: {put_res.status_code}, 响应: {put_res.text}")
                    return "写入OpenList失败", 500
                
                get_res = requests.post(f"{ol_host}/api/fs/get", json={"path": target_path, "password": ""}, headers=headers, timeout=10).json()
                data_obj = get_res.get('data')
                raw_url = data_obj.get('raw_url') if isinstance(data_obj, dict) else None
                
                if not raw_url:
                    logger.error(f"❌ OpenList 获取直链失败, 响应: {get_res}")
                    return "无 raw_url", 500
                
                logger.info(f"[获取底层] 成功获取底层 raw_url, 启动防风控嗅探...")
                unwrap_headers = {k: v for k, v in request.headers if k.lower() not in ['host', 'accept-encoding', 'authorization']}
                unwrap_headers['Accept-Encoding'] = 'identity'
                if ol_token: unwrap_headers["Authorization"] = ol_token
                if not any(k.lower() == 'range' for k in unwrap_headers): unwrap_headers["Range"] = "bytes=0-"
                
                try:
                    unwrap_res = requests.get(raw_url, headers=unwrap_headers, allow_redirects=False, timeout=15, stream=True)
                    status_code = unwrap_res.status_code
                    headers_dict = dict(unwrap_res.headers)
                    unwrap_res.close()

                    if status_code == 500:
                        logger.warning(f"[嗅探警告] 嗅探遇 500，去 Range 破冰...")
                        range_key = next((k for k in unwrap_headers if k.lower() == 'range'), None)
                        if range_key: del unwrap_headers[range_key]
                        unwrap_res = requests.get(raw_url, headers=unwrap_headers, allow_redirects=False, timeout=15, stream=True)
                        status_code = unwrap_res.status_code
                        headers_dict = dict(unwrap_res.headers)
                        unwrap_res.close()

                    logger.info(f"[嗅探完成] 状态码: {status_code}")

                    if not hasattr(delayed_delete_openlist_file, "last_trigger"): delayed_delete_openlist_file.last_trigger = {}
                    now_time = time.time()
                    if now_time - delayed_delete_openlist_file.last_trigger.get(temp_file_name, 0) > 120:
                        delayed_delete_openlist_file.last_trigger[temp_file_name] = now_time
                        threading.Thread(target=delayed_delete_openlist_file, args=(ol_host, ol_token, target_dir, temp_file_name, 120), daemon=True).start()

                    final_return_url = None
                    if status_code in [301, 302, 303, 307, 308]: final_return_url = headers_dict.get('Location')
                    elif status_code in [200, 206]: final_return_url = raw_url
                        
                    if final_return_url:
                        with cache_lock: native_link_cache[f_md5] = (final_return_url, time.time() + 7200)
                        logger.info(f"[脱壳直链] 拿到 189 官方直链！")
                        logger.info(f"[播放放行] 节点: {urllib.parse.urlparse(final_return_url).netloc} | 地址: {truncate_url(final_return_url)}")
                        logger.info(f"========== 🕵️‍♂️ 189原生直连(模式B) 链路日志 END ==========\n")
                        return redirect(final_return_url)
                    else: 
                        logger.error("❌ 原生直连获取直链异常，未找到有效的重定向地址")
                        return "获取直链异常", 500

                except Exception as unwrap_e: 
                    logger.error(f"❌ 原生直连嗅探异常: {unwrap_e}")
                    return "获取直链异常", 500
        except Exception as e: 
            logger.error(f"❌ 模式B 处理全局异常: {e}")
            return "处理异常", 500
            
    # ==========================================
    # 🟠 139 原生直连解析 (终极防断流 & 完美并发锁版)
    # ==========================================
    if drive_type == '139_native':
        sha256_hash = request.args.get('sha256')
        file_size = request.args.get('size')
        file_name = request.args.get('name')
        
        if not sha256_hash or not file_size: 
            return "❌ 缺失特征码参数", 400

        file_size = int(file_size)
        file_name = urllib.parse.unquote(file_name) if file_name else f"unknown_{sha256_hash[:8]}.mp4"

        # 💡 针对普通视频：MKV / MP4 保持极速 302 原生直连
        is_iso = file_name.lower().endswith('.iso')

        # 🚀 1. 终极并发锁：确保针对同一个特征码的并发请求，只有一个能去执行取链和扫描！
        with cache_lock:
            if sha256_hash not in iso_scan_locks:
                iso_scan_locks[sha256_hash] = threading.Lock()
            file_scan_lock = iso_scan_locks[sha256_hash]

        with file_scan_lock:
            # 🚀 2. 先查缓存（直链是否过期 + ISO偏移是否已算）
            cached_url = None
            if sha256_hash in native_link_cache:
                url, expire_time = native_link_cache[sha256_hash]
                if time.time() < expire_time:
                    cached_url = url
                else:
                    del native_link_cache[sha256_hash]

            # 🚨 3. 活体探测 (防断流 403)
            if cached_url:
                try:
                    test_r = requests.get(cached_url, headers={'Range': 'bytes=0-1', 'User-Agent': 'Mozilla/5.0'}, timeout=3)
                    if test_r.status_code in [401, 403, 404, 400]:
                        logger.warning(f"⚠️ [直链过期] 139 CDN 链接已失效(403)，正在重新提取新链接...")
                        cached_url = None
                        if sha256_hash in native_link_cache: del native_link_cache[sha256_hash]
                        # 既然链接断了，ISO 缓存的偏移可能也会因新链接变动，一并清空
                        if is_iso and sha256_hash in iso_meta_cache: del iso_meta_cache[sha256_hash]
                except:
                    cached_url = None

            # 🚀 4. 执行取链与扫盘 (仅限拿到锁的第一个请求，后面的请求全都是直接拿缓存！)
            if not cached_url:
                logger.info(f"=== 🕵️‍♂️ 139 连链路日志 START ===")
                logger.info(f"[状态请求] 139 原生直通: {file_name}")
                
                try:
                    dl_url = cloud139_native.get_direct_link(sha256_hash, file_size, file_name)
                    if dl_url:
                        native_link_cache[sha256_hash] = (dl_url, time.time() + 7200)
                        cached_url = dl_url
                        logger.info(f"[脱壳直链] 拿到全新 139 官方脱壳直链！")
                        logger.info(f"[播放放行] 节点: {urllib.parse.urlparse(cached_url).netloc} | 地址: {truncate_url(cached_url)}")
                        logger.info(f"=== 🕵️‍♂️ 139链路日志 END ===\n")
                    else:
                        logger.error("❌ 139 直连获取直链异常，链接为空")
                        return "获取直链异常", 500
                except Exception as e:
                    logger.error(f"❌ 139 原生直连异常: {e}")
                    return str(e), 500
            
            # --- 以下是 ISO 专属处理 ---
            if is_iso:
                if sha256_hash in iso_meta_cache:
                    start_byte, v_size, vid_type = iso_meta_cache[sha256_hash]
                    now_t = time.time()
                    if now_t - print_throttle_cache.get(f"iso_cache_{sha256_hash}", 0) > 10:
                        logger.info(f"[ISO缓存] 极速提取内嵌类型: {vid_type} | 偏移: {start_byte}")
                        print_throttle_cache[f"iso_cache_{sha256_hash}"] = now_t
                else:
                    logger.info(f"[防和谐扫] 正在透视 ISO 内部真实文件结构: {file_name}")
                    start_byte, v_size, vid_type = get_iso_main_video_offset(cached_url, file_size)
                    if v_size > 0:
                        iso_meta_cache[sha256_hash] = (start_byte, v_size, vid_type)
                    logger.info(f"[透视成功] 偏移位置: {start_byte} | 视频大小: {format_size(v_size)} | 内部类型: {vid_type}")

        # === 离开锁区域，各自放行 ===
        if not is_iso:
            return redirect(cached_url, code=302)

        if vid_type == "unknown":
            logger.warning(f"[伪装放行] 无法识别 ISO 内嵌格式，尝试强制原生直链放行...")
            return redirect(cached_url, code=302)

        lan_ip = get_lan_server_ip(request)
        host_prefix = f"http://{lan_ip}:5001" if lan_ip else cfg.get('server_host', '').rstrip('/')
        
        ext = ".ts" if vid_type == "m2ts" else f".{vid_type}"
        proxy_route = f"{host_prefix}/smart_proxy/play{ext}?url={urllib.parse.quote(cached_url)}&offset={start_byte}&size={v_size}&type={vid_type}"
        return redirect(proxy_route, code=302)

    # ==========================================
    # 🎬 常规媒体直通 / 🟠 移动云 139 通用跳转 (老模式)
    # ==========================================
    if drive_type in ['139', 'direct']:
        if not file_path_param: return "❌ 请求缺少 path 参数", 400

        with cache_lock:
            if file_path_param not in media_resolve_locks:
                media_resolve_locks[file_path_param] = threading.Lock()
            file_lock = media_resolve_locks[file_path_param]

        # 🚀 并发门卫：让第一个请求去 OpenList 走流程，其余的直接白嫖！
        with file_lock:
            with cache_lock:
                if file_path_param in native_link_cache:
                    cached_url, expire_time = native_link_cache[file_path_param]
                    if time.time() < expire_time: 
                        now_t = time.time()
                        if now_t - print_throttle_cache.get(f"hit_{file_path_param}", 0) > 10:
                            logger.info(f"[直链缓存] 极速下发常规媒体播放地址")
                            print_throttle_cache[f"hit_{file_path_param}"] = now_t
                        return redirect(cached_url)
                    else: del native_link_cache[file_path_param] 

            is_139 = (drive_type == '139')
            ol_host = cfg.get('openlist_host_139' if is_139 else 'openlist_host', 'http://127.0.0.1:5244').rstrip('/')
            ol_token = cfg.get('openlist_token_139' if is_139 else 'openlist_token', '')
            headers = {"Authorization": ol_token} if ol_token else {}
            
            log_tag = "139云盘" if is_139 else "常规真视频"
            logger.info(f"========== 🕵️‍♂️ {log_tag} 链路日志 START ==========")
            logger.info(f"[状态请求] 触发请求: {file_path_param}")

            try:
                get_res = requests.post(f"{ol_host}/api/fs/get", json={"path": file_path_param, "password": ""}, headers=headers, timeout=15)
                if get_res.status_code == 200:
                    data_obj = get_res.json().get('data')
                    raw_url = data_obj.get('raw_url') if isinstance(data_obj, dict) else None
                    if raw_url:
                        logger.info(f"[获取底层] 成功获取底层 raw_url...")
                        
                        unwrap_headers = {
                            "User-Agent": request.headers.get('User-Agent', 'Mozilla/5.0 (Windows NT 10.0; Win64; x64)'),
                            "Accept-Encoding": "identity"
                        }
                        if ol_token and ol_host in raw_url:
                            unwrap_headers["Authorization"] = ol_token
                            
                        client_range = request.headers.get('Range')
                        unwrap_headers["Range"] = client_range if client_range else "bytes=0-"
                        
                        try:
                            unwrap_res = requests.get(raw_url, headers=unwrap_headers, allow_redirects=False, timeout=15, stream=True)
                            status_code = unwrap_res.status_code
                            headers_dict = dict(unwrap_res.headers)
                            unwrap_res.close()

                            if status_code == 500:
                                range_key = next((k for k in unwrap_headers if k.lower() == 'range'), None)
                                if range_key: del unwrap_headers[range_key]
                                unwrap_res = requests.get(raw_url, headers=unwrap_headers, allow_redirects=False, timeout=15, stream=True)
                                status_code = unwrap_res.status_code
                                headers_dict = dict(unwrap_res.headers)
                                unwrap_res.close()
                            
                            logger.info(f"[嗅探完成] 状态码: {status_code}")
                            
                            if status_code in [301, 302, 303, 307, 308]:
                                final_cdn_url = headers_dict.get('Location')
                                if final_cdn_url:
                                    expire_sec = int(cfg.get('yun139_link_expire', 7200)) if is_139 else int(cfg.get('link_expire', 120))
                                    with cache_lock: native_link_cache[file_path_param] = (final_cdn_url, time.time() + expire_sec)
                                    logger.info(f"[播放放行] 节点: {urllib.parse.urlparse(final_cdn_url).netloc} | 地址: {truncate_url(final_cdn_url)}")
                                    logger.info(f"========== 🕵️‍♂️ {log_tag} 链路日志 END ==========\n")
                                    return redirect(final_cdn_url)
                                else: 
                                    logger.error(f"❌ {log_tag} 缺失直链跳转地址")
                                    return "缺失直链", 500
                            elif status_code in [200, 206]:
                                expire_sec = int(cfg.get('yun139_link_expire', 7200)) if is_139 else int(cfg.get('link_expire', 120))
                                with cache_lock: native_link_cache[file_path_param] = (raw_url, time.time() + expire_sec)
                                logger.info(f"[播放放行] 节点: {urllib.parse.urlparse(raw_url).netloc} | 地址: {truncate_url(raw_url)}")
                                logger.info(f"========== 🕵️‍♂️ {log_tag} 链路日志 END ==========\n")
                                return redirect(raw_url)
                            else: 
                                logger.error(f"❌ {log_tag} 状态码异常: {status_code}")
                                return "状态码异常", 500
                        except Exception as unwrap_e: 
                            logger.error(f"❌ {log_tag} 获取直链嗅探异常: {unwrap_e}")
                            return "获取直链异常", 500
                    else: 
                        logger.error(f"❌ {log_tag} 接口返回数据中没有 raw_url")
                        return "无 raw_url", 500
                else: 
                    logger.error(f"❌ {log_tag} 接口破冰失败，状态码: {get_res.status_code}")
                    return f"破冰失败", 500
            except Exception as e: 
                logger.error(f"❌ {log_tag} 接口通信全局异常: {e}")
                return "接口通信异常", 500

    # ==========================================
    # 🔵 模式 A：四核统一矩阵攻击队列 (容灾滑点)
    # ==========================================
    if cas:
        safe_name = "未知文件"
        try:
            j = parse_cas_content(cas)
            if not j: raise Exception("CAS 数据解析异常或为空")
            
            f_md5 = str(j.get('md5') or j.get('fileMd5') or j.get('fileMD5')).upper()
            
            if not is_allowed_by_anti_scan(client_ip, f_md5):
                logger.warning(f"[防刷拦截] 拒绝播放器密集并发嗅探！(MD5: {f_md5[:8]})")
                return "Sniff Blocked", 429
                
            s_md5 = str(j.get('slice_md5') or j.get('sliceMd5') or j.get('sliceMD5')).upper()
            raw_size = j.get('size') or j.get('fileSize')
            human_size = format_size(raw_size)
            name = j.get('name') or j.get('fileName')
            base_safe_name = "".join(x for x in name if x not in r'\/:*?"<>|')
            emby_item_id = request.args.get('emby_item') or request.args.get('pb_item') or ''
            cache_key = f"byoc:{byoc_uid}:{f_md5}" if byoc_uid else f_md5
            with cache_lock:
                prev_meta = md5_play_meta.get(cache_key, {})
                md5_play_meta[cache_key] = {
                    'item_id': str(emby_item_id) if emby_item_id else prev_meta.get('item_id', ''),
                    'orig_name': base_safe_name
                }
            
            # =========================================================
            # 🧼 终极洗名引擎：斩断年份后缀，提取 PT 核心元数据 (V10 专属)
            # =========================================================
            raw_name_for_show = show_name_from_url if show_name_from_url else base_safe_name
            
            # 1. 终极剧名切刀：以“年份(带括号或被点包围)”或“Sxx/Exx/第x集”为切割点，一刀斩断后面所有冗余(如 [tmdbid-xxx])
            split_pattern = r'(?i)(?:\s*[\(（\[\{](?:19\d{2}|20\d{2})[\)）\]\}]\s*|\.(?:19\d{2}|20\d{2})\.|\s*\.?S\d{1,2}E\d{1,3}\.?\s*|\s*\.?S\d{1,2}\.?\s*|\s*\.?E\d{1,3}\.?\s*|-第\d+集)'
            parts = re.split(split_pattern, raw_name_for_show)
            clean_show = parts[0].strip()
            
            # 2. 清理可能前置的画质标签，替换特殊符号，保证剧名绝对纯净
            show_identifier = re.sub(r'(?i)\b(HDRVivid|HDR10\+|HDR10|HFR|HQ|IQ|HDR|SDR|DV|DoVi|HDV|4K|2160p|1080p|720p|WEB-DL|Remux|BluRay)\b', '', clean_show)
            show_identifier = re.sub(r'[\._]', ' ', show_identifier).strip() # 点和下划线转为空格
            show_identifier = re.sub(r'\s{2,}', ' ', show_identifier) # 压缩多余空格
            show_identifier = show_identifier.replace(' ', '.') # 最终转换为标准的点号分隔
            
            bind_key = show_identifier.replace('.', ' ') # 用于哈希路由绑定的原始剧名
            
            ext = os.path.splitext(base_safe_name)[1]
            if not ext or len(ext) > 6: ext = ".mp4"

            # 3. 精准提取 S 季号、E 集号
            ep_num = None
            for p in [r'(?i)E(?:P)?\s*0*(\d+)', r'第\s*0*(\d+)\s*[集话期]', r'(?:\[|\()0*(\d+)(?:\]|\))', r'(?i)episode\s*0*(\d+)']:
                m = re.search(p, base_safe_name)
                if m: 
                    ep_num = int(m.group(1)); break
                    
            s_match = re.search(r'(?i)S0*(\d+)', base_safe_name)
            s_num = int(s_match.group(1)) if s_match else 1
            
            # 4. 精准提取年份 (防误伤 Blade Runner 2049 这种带有数字的剧名)
            year_str = ""
            year_m = re.search(r'[\(\[\{](19\d{2}|20\d{2})[\)\]\}]|\.(19\d{2}|20\d{2})\.', base_safe_name)
            if year_m:
                year_str = f".{year_m.group(1) or year_m.group(2)}"
            else:
                ym_fallback = re.findall(r'(?<!\d)(19\d{2}|20\d{2})(?!\d)', base_safe_name)
                if ym_fallback: year_str = f".{ym_fallback[-1]}"

            # 5. 组装最基础的文件名主体：Show.Name.S01E01.2026
            if show_identifier and ep_num is not None: 
                safe_name = f"{show_identifier}.S{s_num:02d}E{ep_num:02d}{year_str}"
            else: 
                safe_name = f"{show_identifier}{year_str}" if show_identifier else base_safe_name.replace(' ', '.')
                if safe_name.endswith(ext): safe_name = safe_name[:-len(ext)]

            # 6. 补充秒传关键信息 (视频/音频/压制组/媒介) —— 满足 PT 强迫症
            tags = []
            tag_pattern = r'(?i)\b(1080p|2160p|4K|8K|DV|DoVi|HQ|HDRVivid|HDR10\+|HDR10|HDR|SDR|IQ|HFR|10bit|8bit|WEB-DL|WEBRip|BluRay|BDRip|Remux|HDTV|AAC|EAC3|AC3|DDP|DTS-HD\s?MA|DTS-HD|DTS|TrueHD|Atmos|FLAC|APE|H\.?26[45]|x\.?26[45]|AVC|HEVC)\b'
            
            for t in re.findall(tag_pattern, base_safe_name + " " + show_name_from_url):
                t_u = t.upper().replace('.', '').replace(' ', '')
                if t_u == '1080P': t_u = '1080p'
                elif t_u == '2160P': t_u = '2160p'
                elif t_u in ['X264', 'H264', 'AVC']: t_u = 'H264'
                elif t_u in ['X265', 'H265', 'HEVC']: t_u = 'H265'
                elif t_u == 'DOVI': t_u = 'DV'
                elif t_u == 'HDRVIVID': t_u = 'HDRVivid'
                elif t_u == 'DTS-HDMA': t_u = 'DTS-HD.MA'
                elif t_u == 'TRUEHD': t_u = 'TrueHD'
                elif t_u == 'WEB-DL': t_u = 'WEB-DL'
                if t_u not in tags: tags.append(t_u)
                    
            tag_str = "." + ".".join(tags) if tags else ""
            
            # 7. 终极组合：剧名 + 标签 + 扩展名
            safe_name = safe_name + tag_str + ext
            
            # --- 冲突检测 ---
            with cache_lock:
                name_collided = any(v.get('fid') != 'processing' and cache_key != k and safe_name == (v.get('show_name') + ext if 'show_name' in v else "") for k, v in upload_cache.items())
                if name_collided:
                    size_tag = f".{human_size.replace(' ', '')}"
                    safe_name = safe_name[:-len(ext)] + size_tag + ext if safe_name.endswith(ext) else safe_name + size_tag + ext
            # =========================================================

            current_time = time.time()
            download_url = None
            is_processing_by_others = False
            
            with cache_lock:
                if cache_key in upload_cache:
                    cached_data = upload_cache[cache_key]
                    if cached_data.get('download_url'):
                        link_expire_sec = int(cfg.get('link_expire', 120))
                        if current_time - cached_data.get('url_time', 0) < link_expire_sec:
                            download_url = cached_data['download_url']
                        else:
                            logger.info(f"[票据过期] 距离上次获取已超 {link_expire_sec} 秒，强行作废，提取新鲜直链...")
                            upload_cache[cache_key]['download_url'] = None
                    else:
                        is_processing_by_others = True

            if is_processing_by_others and not download_url:
                for _ in range(50):
                    time.sleep(0.2)
                    with cache_lock:
                        if cache_key in upload_cache and upload_cache[cache_key].get('download_url'):
                            download_url = upload_cache[cache_key]['download_url']
                            break

            if not download_url and not is_processing_by_others:
                with cache_lock: upload_cache[cache_key] = {'fid': 'processing', 'expire': current_time + cfg.get('delete_delay', 600), 'download_url': None}
                
                search_sequence = []
                byoc_display_name = ""
                if byoc_uid:
                    u_rec = _get_user_cloud(byoc_uid)
                    byoc_display_name = (u_rec or {}).get('username') or byoc_uid[:8]
                    has_byoc_auth = bool(
                        u_rec and (
                            u_rec.get('session_key')
                            or u_rec.get('cookie')
                            or u_rec.get('sson')
                            or (u_rec.get('username_189') and u_rec.get('password_189'))
                        )
                    )
                    if not has_byoc_auth:
                        with cache_lock:
                            upload_cache.pop(cache_key, None)
                        logger.warning(f"⛔ [自备189拦截] 用户 `{byoc_display_name}` 尚未绑定个人 189 网盘，已拒绝播放（不消耗主服额度）")
                        return "尚未绑定个人 189 网盘，请打开服务器 /my_cloud 页面扫码或登录绑定后再播放", 403

                    # 优先尝试用户家庭云（若自动探测到），再回退用户个人云
                    if u_rec.get('family_id') and u_rec.get('family_folder_id'):
                        search_sequence.append(('family', -1, u_rec))
                    if u_rec.get('personal_folder_id'):
                        search_sequence.append(('personal', -1, u_rec))
                    if not search_sequence:
                        with cache_lock:
                            upload_cache.pop(cache_key, None)
                        return "个人 189 临时目录未初始化，请访问 /my_cloud 重新绑定一次", 403
                else:
                    valid_accs = []
                    for i, acc in enumerate(cfg.get('accounts', [])):
                        fam_valid = bool(acc.get('family_id') and acc.get('family_folder_id'))
                        per_valid = bool(acc.get('personal_folder_id'))
                        can_login = bool((acc.get('username') and acc.get('password')) or acc.get('sson') or i == 3 or os.path.exists(os.path.join(DB_DIR, f'cookies_{i+1}.json')))
                        if (fam_valid or per_valid) and (acc.get('session_key') or can_login):
                            valid_accs.append((i, acc))
                    
                    if not valid_accs:
                        with cache_lock:
                            upload_cache.pop(cache_key, None)
                        return "未配置任何有效网盘卡槽", 500

                    strategy = cfg.get('cloud_strategy', 'hash')
                    strategy_to_idx = {'slot1': 0, 'slot2': 1, 'slot3': 2, 'slot4': 3}
                    
                    if strategy in strategy_to_idx:
                        target_idx = strategy_to_idx[strategy]
                        vanguard = next((a for a in valid_accs if a[0] == target_idx), None)
                        if vanguard:
                            candidates = [vanguard] + [a for a in valid_accs if a[0] != target_idx]
                        else:
                            logger.warning(f"⚠️ [防死锁] 优先卡槽 {target_idx+1} 未就绪，退守全局哈希滑点调度！")
                            hash_idx = int(hashlib.md5(bind_key.encode('utf-8')).hexdigest(), 16) % len(valid_accs)
                            candidates = valid_accs[hash_idx:] + valid_accs[:hash_idx]
                    
                    elif strategy == 'hash':
                        hash_idx = int(hashlib.md5(bind_key.encode('utf-8')).hexdigest(), 16) % len(valid_accs)
                        candidates = valid_accs[hash_idx:] + valid_accs[:hash_idx]
                    else: 
                        candidates = valid_accs.copy()
                        random.shuffle(candidates)

                    mode_a_cfg = cfg.get('mode_a_channel', 'mix_f2p')
                    if mode_a_cfg == 'mix_f2p':
                        search_sequence = [('family', i, a) for i, a in candidates] + [('personal', i, a) for i, a in candidates]
                    elif mode_a_cfg == 'mix_p2f':
                        search_sequence = [('personal', i, a) for i, a in candidates] + [('family', i, a) for i, a in candidates]
                    elif mode_a_cfg == 'personal':
                        search_sequence = [('personal', i, a) for i, a in candidates]
                    else:
                        search_sequence = [('family', i, a) for i, a in candidates]

                final_channel_type = None
                
                for c_type, s_idx, acc in search_sequence:
                    fam_id, fam_fd = acc.get('family_id'), acc.get('family_folder_id')
                    per_fd = acc.get('personal_folder_id')

                    if c_type == 'family' and not (fam_id and fam_fd): continue
                    if c_type == 'personal' and not per_fd: continue

                    target_sk = acc.get('session_key')
                    target_cookie = acc.get('cookie')

                    if not target_sk or not target_cookie:
                        if byoc_uid:
                            target_sk, target_cookie = _refresh_byoc_user_189(byoc_uid, force_relogin=False)
                        else:
                            target_sk, target_cookie = refresh_account_logic(s_idx, cfg)
                        if not target_sk: continue

                    if byoc_uid:
                        log_tag = f"自备[{byoc_display_name}]({'个人' if c_type=='personal' else '家庭'})"
                    else:
                        log_tag = f"卡槽{s_idx+1}({'个人' if c_type=='personal' else '家庭'})"
                    logger.info(f"[{log_tag}开始调度] 开始处理: {safe_name}")

                    try:
                        if c_type == 'personal':
                            real_fid = personal_client.rapid_upload_personal(per_fd, f_md5, raw_size, s_md5, safe_name, target_sk, target_cookie)
                            download_url = personal_client.get_direct_url(real_fid, target_sk, target_cookie, client_ua)
                            logger.info(f"[{log_tag}秒传就绪] {safe_name} ({human_size})")
                        else:
                            items = family_client.get_family_items(fam_id, fam_fd, target_sk)
                            real_fid = next((i['fileId'] for i in items if f_md5 in i['fileName'] or i['fileName'] == safe_name), None)
                            
                            if not real_fid:
                                real_fid = family_client.rapid_upload(fam_id, fam_fd, f_md5, raw_size, s_md5, safe_name, target_sk)
                                logger.info(f"[{log_tag}秒传成功] {safe_name} ({human_size})")
                            else:
                                logger.info(f"[{log_tag}文件复用] {safe_name} ({human_size})")
                                
                            download_url = family_client.get_download_url(fam_id, real_fid, target_sk, client_ua)
                        
                        if download_url:
                            final_channel_type = c_type
                            with cache_lock:
                                upload_cache[cache_key]['fid'] = real_fid
                                upload_cache[cache_key]['download_url'] = download_url
                                upload_cache[cache_key]['url_time'] = current_time
                                upload_cache[cache_key]['is_personal'] = (c_type == 'personal')
                            start_cleanup_once(c_type, f_md5, real_fid, safe_name, fam_id, fam_fd, target_sk, target_cookie, cache_key=cache_key)
                            break

                    except Exception as e:
                        err_str = str(e).lower()
                        if "black list" in err_str or "security check" in err_str:
                            logger.error(f"[{log_tag}版权拦截] 黑名单限制，强制阻断！")
                            break 
                            
                        elif is_189_auth_error(e):
                            logger.warning(f"[{log_tag}凭证失效] 尝试执行自愈...")

                            if byoc_uid:
                                target_sk, target_cookie = _refresh_byoc_user_189(byoc_uid, force_relogin=is_189_ip_mismatch_error(e))
                            else:
                                target_sk, target_cookie = refresh_account_logic(s_idx, cfg, force_relogin=is_189_ip_mismatch_error(e))
                            if target_sk:
                                try: 
                                    if c_type == 'personal':
                                        real_fid = personal_client.rapid_upload_personal(per_fd, f_md5, raw_size, s_md5, safe_name, target_sk, target_cookie)
                                        download_url = personal_client.get_direct_url(real_fid, target_sk, target_cookie, client_ua)
                                        logger.info(f"[{log_tag}秒传就绪] {safe_name} ({human_size})")
                                    else:
                                        items = family_client.get_family_items(fam_id, fam_fd, target_sk)
                                        real_fid = next((i['fileId'] for i in items if f_md5 in i['fileName'] or i['fileName'] == safe_name), None)
                                        
                                        if not real_fid:
                                            real_fid = family_client.rapid_upload(fam_id, fam_fd, f_md5, raw_size, s_md5, safe_name, target_sk)
                                            logger.info(f"[{log_tag}秒传成功] {safe_name} ({human_size})")
                                        else:
                                            logger.info(f"[{log_tag}文件复用] {safe_name} ({human_size})")
                                            
                                        download_url = family_client.get_download_url(fam_id, real_fid, target_sk, client_ua)
                                        
                                    if download_url:
                                        final_channel_type = c_type
                                        with cache_lock:
                                            upload_cache[cache_key]['fid'] = real_fid
                                            upload_cache[cache_key]['download_url'] = download_url
                                            upload_cache[cache_key]['url_time'] = current_time
                                            upload_cache[cache_key]['is_personal'] = (c_type == 'personal')
                                        start_cleanup_once(c_type, f_md5, real_fid, safe_name, fam_id, fam_fd, target_sk, target_cookie, cache_key=cache_key)
                                        break
                                except Exception as e2:
                                    logger.error(f"[{log_tag}自愈后重试依然失败]: {e2}。切换至下一通道...")
                                    continue
                        else:
                            logger.warning(f"[{log_tag}遭遇拦截] 报错: {e}。🚨 触发队列滑点：无缝切换至下一个卡槽通道...")
                            continue

                if not download_url:
                    with cache_lock:
                        if cache_key in upload_cache: del upload_cache[cache_key]
                    if byoc_uid:
                        raise Exception(f"自备 189 账号({byoc_display_name})无法播放，请检查 /my_cloud 凭证是否过期")
                    raise Exception("攻击队列执行完毕，所有卡槽节点均无法承载该文件！")
            
            if download_url:                   
                parsed = urllib.parse.urlparse(download_url)
                is_p = False
                with cache_lock:
                    if cache_key in upload_cache: is_p = upload_cache[cache_key].get('is_personal', False)
                
                now_t = time.time()
                if now_t - print_throttle_cache.get(f"play_{cache_key}", 0) > 15:
                    owner_tag = f"自备:{byoc_display_name}/" if byoc_uid else ""
                    logger.info(f"[播放放行] 节点({owner_tag}{'个人云' if is_p else '家庭云'}): {parsed.netloc} | 地址: {truncate_url(download_url)}")
                    print_throttle_cache[f"play_{cache_key}"] = now_t
                    
                return redirect(download_url, code=302)

        except Exception as e:
            logger.error(f"❌ 模式A 处理异常: {e}")
            with cache_lock:
                if 'cache_key' in locals() and cache_key in upload_cache and upload_cache[cache_key].get('fid') == 'processing':
                    del upload_cache[cache_key]
            return f"错误: {e}", 500

def warm_up_parent(target_path, headers, api_host):
    if not target_path: return
    cfg = read_config()
    base_path = cfg.get('network_cas_path', '').rstrip('/')
    if target_path.startswith(base_path):
        rel_path = target_path[len(base_path):].strip('/')
        parts = rel_path.split('/')
        current_path = base_path
        for part in parts[:-1]:
            current_path = f"{current_path}/{part}"
            try: requests.post(f"{api_host}/api/fs/list", json={"path": current_path, "page": 1, "per_page": 1000, "refresh": True}, headers=headers, timeout=5)
            except: pass

def scan_openlist_recursive(current_path, headers, result_list, api_host, file_type='cas'):
    try:
        res = requests.post(f"{api_host}/api/fs/list", json={"path": current_path, "page": 1, "per_page": 1000, "refresh": True}, headers=headers, timeout=15).json()
        if res.get("code") != 200: return
        for f in res.get("data", {}).get("content", []):
            if f.get("is_dir"): scan_openlist_recursive(f"{current_path}/{f['name']}", headers, result_list, api_host, file_type)
            else:
                ext = f['name'].lower().split('.')[-1] if '.' in f['name'] else ''
                if file_type in ['cas', 'cas_native', 'cas_native_139'] and ext == 'cas': result_list.append(f"{current_path}/{f['name']}")
                elif file_type == 'media' and ext in ['mp4', 'mkv', 'ts', 'avi', 'mov', 'webm', 'flv', 'iso']: result_list.append(f"{current_path}/{f['name']}")
    except: pass

def generate_strm_from_openlist_to_local(target_path=None, drive_type='189', file_type='cas'):
    cfg = read_config()
    
    if drive_type == '139':
        scan_root = target_path if target_path else cfg.get('network_cas_path_139', '')
        base_cas_path = cfg.get('network_cas_path_139', '')
        local_strm_dir = cfg.get('local_strm_dir_139', '')
        local_strm_dir_native = cfg.get('local_strm_dir_139_native', '')
        api_host = cfg.get('openlist_host_139', 'http://127.0.0.1:5255').rstrip('/')
        api_token = cfg.get('openlist_token_139', '')
    else:
        api_host = cfg.get('openlist_host', 'http://127.0.0.1:5244').rstrip('/')
        api_token = cfg.get('openlist_token', '')
        if file_type == 'cas':
            scan_root = target_path if target_path else cfg.get('network_cas_path', '')
            base_cas_path = cfg.get('network_cas_path', '')
            local_strm_dir = cfg.get('local_strm_dir', '')
        elif file_type == 'cas_native':
            scan_root = target_path if target_path else cfg.get('network_cas_path', '')
            base_cas_path = cfg.get('network_cas_path', '')
            local_strm_dir = cfg.get('local_strm_dir_native', '')
        elif file_type == 'media':
            scan_root = target_path if target_path else cfg.get('network_media_path', '')
            base_cas_path = cfg.get('network_media_path', '')
            local_strm_dir = cfg.get('local_strm_dir_media', '')
        
    os.makedirs(local_strm_dir if local_strm_dir else '/tmp', exist_ok=True)
    headers = {"Authorization": api_token} if api_token else {}
    
    if target_path and drive_type != '139': warm_up_parent(target_path, headers, api_host)
    
    logger.info(f"[扫描启动] OpenList [{drive_type} / {file_type.upper()}] -> 区域: {scan_root}")
    cas_files = []
    search_type = 'cas' if file_type == 'both' else file_type
    scan_openlist_recursive(scan_root, headers, cas_files, api_host, search_type)
    if not cas_files: return logger.info(f"⚠️ 未找到目标文件")
        
    count = 0
    req_session = requests.Session() 
    
    for full_path in cas_files:
        try:
            if full_path.startswith(base_cas_path): rel_path = full_path[len(base_cas_path):].lstrip('/')
            else: rel_path = full_path.split('/')[-1]
            rel_dir = os.path.dirname(rel_path)
            dir_parts = [p for p in rel_dir.split('/') if p]
            show_name = ""
            for part in reversed(dir_parts):
                if not re.match(r'(?i)^(season\s*\d+|specials|电视剧|电影|动漫|纪录片|综艺)$', part):
                    show_name = part; break
            if not show_name and dir_parts: show_name = dir_parts[-1] 
            if not show_name: show_name = "未知剧集"
            
            show_name = clean_show_name(show_name)
            
            base_name = os.path.basename(rel_path).rsplit('.', 1)[0]
            
            # 🎬 常规媒体 (Media)
            if file_type == 'media':
                target_local_dir = os.path.join(local_strm_dir, rel_dir)
                os.makedirs(target_local_dir, exist_ok=True)
                strm_path = os.path.join(target_local_dir, f"{base_name}.strm")
                if not os.path.exists(strm_path):
                    with open(strm_path, "w", encoding="utf-8") as f: 
                        f.write(f"{cfg['server_host']}/play?drive=direct&path={urllib.parse.quote(full_path)}&show={urllib.parse.quote(show_name)}")
                    count += 1
                continue

            # ⬇️ 云端内容抓取
            get_res = req_session.post(f"{api_host}/api/fs/get", json={"path": full_path}, headers=headers, timeout=10).json()
            raw_url = get_res.get("data", {}).get("raw_url")
            if not raw_url: continue
            cas_content = req_session.get(raw_url, timeout=10).text.strip()
            # 🚨 终极防污染：如果下载下来的内容是 HTML 网页(说明网盘限流或死机)，绝不生成 STRM！
            if cas_content.startswith('<'):
                logger.warning(f"⚠️ [防污染拦截] OpenList 返回了网页报错，已跳过生成: {base_name}")
                continue
            
            # ================== 139 体系 ==================
            if drive_type == '139':
                # 🎯 【139 模式 B】: 老模式 (OpenList) -> -139B.strm
                if file_type in ['cas', 'both'] and local_strm_dir:
                    target_dir_b = os.path.join(local_strm_dir, rel_dir)
                    os.makedirs(target_dir_b, exist_ok=True)
                    strm_path_b = os.path.join(target_dir_b, f"{base_name}-139B.strm")
                    if not os.path.exists(strm_path_b):
                        fake_net_path = f"{net_cas_path_139}/{rel_path}".replace('\\', '/')
                        with open(strm_path_b, "w", encoding="utf-8") as f_old:
                            f_old.write(f"{cfg['server_host']}/play?drive=139&path={urllib.parse.quote(fake_net_path)}&show={urllib.parse.quote(show_name)}")
                        count += 1
                        
                # 🎯 【139 模式 A】: 官方原生直连 -> -139A.strm
                if file_type in ['cas_native', 'both'] and local_strm_dir_native:
                    try:
                        c_dict = parse_cas_content(cas_content)
                        c_sha = c_dict.get('sha256') or c_dict.get('hash') or c_dict.get('fileMd5') or c_dict.get('md5') or ''
                        c_size = c_dict.get('size') or c_dict.get('fileSize') or ''
                        c_name = c_dict.get('name') or c_dict.get('fileName') or base_name
                        if c_sha and str(c_size):
                            target_dir_a = os.path.join(local_strm_dir_native, rel_dir)
                            os.makedirs(target_dir_a, exist_ok=True)
                            strm_path_a = os.path.join(target_dir_a, f"{base_name}-139A.strm")
                            if not os.path.exists(strm_path_a):
                                strm_data_a = f"{cfg['server_host']}/play?drive=139_native&sha256={c_sha}&size={c_size}&name={urllib.parse.quote(c_name)}&show={urllib.parse.quote(show_name)}"
                                with open(strm_path_a, "w", encoding="utf-8") as f: f.write(strm_data_a)
                                count += 1
                    except Exception as e: 
                        logger.error(f"139解析异常: {e}")
                        
            # ================== 189 体系 ==================
            else:
                # 🎯 【189 模式 A】: 官方秒传 -> .strm (保持兼容无后缀)
                if file_type in ['cas', 'both'] and local_strm_dir:
                    target_dir_a = os.path.join(local_strm_dir, rel_dir)
                    os.makedirs(target_dir_a, exist_ok=True)
                    strm_path_a = os.path.join(target_dir_a, f"{base_name}.strm")
                    if not os.path.exists(strm_path_a):
                        strm_data_a = f"{cfg['server_host']}/play?cas={urllib.parse.quote(cas_content)}&show={urllib.parse.quote(show_name)}"
                        with open(strm_path_a, "w", encoding="utf-8") as f: f.write(strm_data_a)
                        count += 1
                        
                # 🎯 【189 模式 B】: OpenList中转虚空直通 -> -189B.strm
                if file_type in ['cas_native', 'both'] and local_strm_dir_native:
                    target_dir_b = os.path.join(local_strm_dir_native, rel_dir)
                    os.makedirs(target_dir_b, exist_ok=True)
                    strm_path_b = os.path.join(target_dir_b, f"{base_name}-189B.strm")
                    if not os.path.exists(strm_path_b):
                        strm_data_b = f"{cfg['server_host']}/play?drive=189_native&cas={urllib.parse.quote(cas_content)}&show={urllib.parse.quote(show_name)}"
                        with open(strm_path_b, "w", encoding="utf-8") as f: f.write(strm_data_b)
                        count += 1
                        
        except Exception as e: time.sleep(2)

    if count > 0: logger.info(f"[同步完毕] 成功归档 {count} 个 STRM 文件")

@app_main.route('/api/sync')
def trigger_sync():
    target_path = request.args.get('path') 
    drive_type = request.args.get('drive', '189')
    file_type = request.args.get('type', 'cas')
    threading.Thread(target=generate_strm_from_openlist_to_local, args=(target_path, drive_type, file_type), daemon=True).start()
    return "✅ 同步指令下发成功", 200

def local_cas_sync_worker():
    cfg = read_config()
    
    # === 1. 扫描 189 的本地源目录 ===
    source_dir_189 = cfg.get('local_cas_source_dir', '')
    base_dir_a = cfg.get('local_strm_dir', '')
    base_dir_b = cfg.get('local_strm_dir_native', '')
    count_189 = 0
    
    if source_dir_189 and os.path.exists(source_dir_189):
        logger.info(f"[本地扫描] 启动 189 CAS 扫描 -> 目录: {source_dir_189}")
        for root, dirs, files in os.walk(source_dir_189):
            for file in files:
                if file.endswith('.cas'):
                    full_path = os.path.join(root, file)
                    rel_path = full_path[len(source_dir_189):].lstrip('/\\')
                    rel_dir = os.path.dirname(rel_path)
                    
                    dir_parts = [p for p in rel_dir.split('/') if p]
                    show_name = "未知剧集"
                    for part in reversed(dir_parts):
                        if not re.match(r'(?i)^(season\s*\d+|specials|电视剧|电影|动漫|纪录片|综艺)$', part):
                            show_name = part; break
                    if show_name == "未知剧集" and dir_parts: show_name = dir_parts[-1]
                    
                    show_name = clean_show_name(show_name)
                    base_name = os.path.splitext(file)[0]
                    
                    try:
                        with open(full_path, 'r', encoding='utf-8') as f:
                            cas_content = f.read().strip()
                            
                        # 🎯 189 模式 A (官方秒传) -> .strm
                        if base_dir_a:
                            target_a = os.path.join(base_dir_a, rel_dir)
                            os.makedirs(target_a, exist_ok=True)
                            strm_a = os.path.join(target_a, f"{base_name}.strm")
                            if not os.path.exists(strm_a):
                                with open(strm_a, "w", encoding="utf-8") as fa:
                                    fa.write(f"{cfg['server_host']}/play?cas={urllib.parse.quote(cas_content)}&show={urllib.parse.quote(show_name)}")
                                count_189 += 1
                                
                        # 🎯 189 模式 B (OpenList直通) -> -189B.strm
                        if base_dir_b:
                            target_b = os.path.join(base_dir_b, rel_dir)
                            os.makedirs(target_b, exist_ok=True)
                            strm_b = os.path.join(target_b, f"{base_name}-189B.strm")
                            if not os.path.exists(strm_b):
                                with open(strm_b, "w", encoding="utf-8") as fb:
                                    fb.write(f"{cfg['server_host']}/play?drive=189_native&cas={urllib.parse.quote(cas_content)}&show={urllib.parse.quote(show_name)}")
                                count_189 += 1
                    except: pass

    # === 2. 扫描 139 的本地源目录 ===
    source_dir_139 = cfg.get('local_cas_source_dir_139', '')
    base_dir_139_old = cfg.get('local_strm_dir_139', '')
    base_dir_139_native = cfg.get('local_strm_dir_139_native', '')
    net_cas_path_139 = cfg.get('network_cas_path_139', '').rstrip('/')
    count_139 = 0
    
    if source_dir_139 and os.path.exists(source_dir_139):
        logger.info(f"[本地扫描] 启动 139 CAS 双轨扫描 -> 目录: {source_dir_139}")
        for root, dirs, files in os.walk(source_dir_139):
            for file in files:
                if file.endswith('.cas'):
                    full_path = os.path.join(root, file)
                    rel_path = full_path[len(source_dir_139):].lstrip('/\\')
                    rel_dir = os.path.dirname(rel_path)
                    
                    dir_parts = [p for p in rel_dir.split('/') if p]
                    show_name = "未知剧集"
                    for part in reversed(dir_parts):
                        if not re.match(r'(?i)^(season\s*\d+|specials|电视剧|电影|动漫|纪录片|综艺)$', part):
                            show_name = part; break
                    if show_name == "未知剧集" and dir_parts: show_name = dir_parts[-1]
                    
                    show_name = clean_show_name(show_name)
                    base_name = os.path.splitext(file)[0]
                    
                    try:
                        with open(full_path, 'r', encoding='utf-8') as f:
                            cas_content = f.read().strip()
                        
                        # 🎯 139 模式 B (老模式中转) -> -139B.strm
                        if base_dir_139_old:
                            target_139_old = os.path.join(base_dir_139_old, rel_dir)
                            os.makedirs(target_139_old, exist_ok=True)
                            strm_139_old = os.path.join(target_139_old, f"{base_name}-139B.strm")
                            if not os.path.exists(strm_139_old):
                                fake_net_path = f"{net_cas_path_139}/{rel_path}".replace('\\', '/')
                                with open(strm_139_old, "w", encoding="utf-8") as f_old:
                                    f_old.write(f"{cfg['server_host']}/play?drive=139&path={urllib.parse.quote(fake_net_path)}&show={urllib.parse.quote(show_name)}")
                                count_139 += 1
                                
                        # 🎯 139 模式 A (原生直连) -> -139A.strm
                        if base_dir_139_native:
                            target_139_native = os.path.join(base_dir_139_native, rel_dir)
                            os.makedirs(target_139_native, exist_ok=True)
                            strm_139_native = os.path.join(target_139_native, f"{base_name}-139A.strm")
                            if not os.path.exists(strm_139_native):
                                d = parse_cas_content(cas_content)
                                c_sha = d.get('sha256') or d.get('hash') or d.get('fileMd5') or d.get('md5') or ''
                                c_size = d.get('size') or d.get('fileSize') or ''
                                c_name = d.get('name') or d.get('fileName') or base_name
                                if c_sha and str(c_size):
                                    with open(strm_139_native, "w", encoding="utf-8") as f_native:
                                        f_native.write(f"{cfg['server_host']}/play?drive=139_native&sha256={c_sha}&size={c_size}&name={urllib.parse.quote(c_name)}&show={urllib.parse.quote(show_name)}")
                                    count_139 += 1
                    except: pass
                    
    if count_189 > 0 or count_139 > 0: 
        logger.info(f"[扫描完毕] 生成 189 STRM: {count_189} 个, 139 STRM: {count_139} 个")

@app_main.route('/api/sync_local')
def api_sync_local():
    threading.Thread(target=local_cas_sync_worker, daemon=True).start()
    return "✅ 本地扫描指令下发成功", 200

@app_main.route('/api/make_strm', methods=['POST'])
def api_make_strm():
    try:
        data = request.json
        source_cas_path = data.get('source_cas_path')    
        target_local_dir = data.get('target_local_dir') 
        strm_name = data.get('strm_name')                
        show_name = data.get('show_name')
        show_name = clean_show_name(show_name)                
        mode = data.get('mode', '').lower() 

        if not all([source_cas_path, strm_name, show_name, target_local_dir]): 
            return jsonify({"code": 400, "msg": "指令参数不全"}), 400
        if not os.path.exists(source_cas_path): 
            return jsonify({"code": 404, "msg": f"找不到源文件: {source_cas_path}"}), 404

        cfg = read_config()
        with open(source_cas_path, 'r', encoding='utf-8') as f: cas_content = f.read().strip()
        
        if cas_content.startswith('<'):
            return jsonify({"code": 500, "msg": "源 cas 文件已被污染成 HTML 网页，拒绝生成"}), 500
        
        base_name = os.path.splitext(strm_name)[0]
        
        os.makedirs(target_local_dir, exist_ok=True)
        cas_data = parse_cas_content(cas_content)

        # =======================================================
        # 👑 绝对统一：生成文件后缀标准
        # =======================================================

        # 🎯 【139 模式 A】: 官方原生直连 (139_native)
        if mode in ['mode_a_139', 'cas_139_native', '139_native', 'both_139']:
            c_sha = cas_data.get('sha256') or cas_data.get('hash') or cas_data.get('fileMd5') or cas_data.get('md5') or ''
            c_size = cas_data.get('size') or cas_data.get('fileSize') or ''
            c_name = cas_data.get('name') or cas_data.get('fileName') or base_name
            
            if c_sha and str(c_size):
                out_name = f"{base_name}-139A.strm" if 'both' in mode else strm_name
                strm_path = os.path.join(target_local_dir, out_name)
                strm_data = f"{cfg['server_host']}/play?drive=139_native&sha256={c_sha}&size={c_size}&name={urllib.parse.quote(c_name)}&show={urllib.parse.quote(show_name)}"
                with open(strm_path, "w", encoding="utf-8") as f: f.write(strm_data)
            else:
                if 'both' not in mode: return jsonify({"code": 500, "msg": "139模式A生成失败: 提取不到 sha256 或 size"}), 500

        # 🎯 【139 模式 B】: OpenList老模式 (139)
        if mode in ['mode_b_139', 'cas_139', '139_old', 'both_139']:
            cloud_path = data.get('cloud_cas_path', '')
            if cloud_path:
                out_name = f"{base_name}-139B.strm" if 'both' in mode else strm_name
                strm_path = os.path.join(target_local_dir, out_name)
                strm_data = f"{cfg['server_host']}/play?drive=139&path={urllib.parse.quote(cloud_path)}&show={urllib.parse.quote(show_name)}"
                with open(strm_path, "w", encoding="utf-8") as f: f.write(strm_data)
            else:
                if 'both' not in mode: return jsonify({"code": 400, "msg": "139模式B缺少 cloud_cas_path 参数"}), 400

        # 🎯 【189 模式 A】: 官方秒传直通 (189)
        if mode in ['mode_a_189', 'mode_a', 'cas', 'both', 'both_189']:
            out_name = f"{base_name}.strm" if 'both' in mode else strm_name
            strm_path = os.path.join(target_local_dir, out_name)
            strm_data = f"{cfg['server_host']}/play?cas={urllib.parse.quote(cas_content)}&show={urllib.parse.quote(show_name)}"
            with open(strm_path, "w", encoding="utf-8") as f: f.write(strm_data)

        # 🎯 【189 模式 B】: OpenList虚空直通 (189_native)
        if mode in ['mode_b_189', 'mode_b', 'cas_native', 'both', 'both_189']:
            out_name = f"{base_name}-189B.strm" if 'both' in mode else strm_name
            strm_path = os.path.join(target_local_dir, out_name)
            strm_data = f"{cfg['server_host']}/play?drive=189_native&cas={urllib.parse.quote(cas_content)}&show={urllib.parse.quote(show_name)}"
            with open(strm_path, "w", encoding="utf-8") as f: f.write(strm_data)

        logger.info(f"[接口调用] 成功生成 STRM: {strm_name} (策略: {mode})")
        return jsonify({"code": 200, "msg": "success"}), 200
        
    except Exception as e: 
        return jsonify({"code": 500, "msg": str(e)}), 500

emby_session = requests.Session()


_EMBY_FOLDER_MAP = [
    ("/storage/emulated/0/Download/cas_strm/电视剧/0-电视剧", "26376"),
    ("/storage/emulated/0/Download/cas_strm/电视剧/1-电视剧", "27048"),
    ("/storage/emulated/0/Download/cas_strm/电视剧/2-电视剧", "48444"),
    ("/storage/emulated/0/Download/cas_strm/短剧", "60079"),
    ("/storage/emulated/0/Download/cas_strm/电影/0-电影", "27347"),
    ("/storage/emulated/0/Download/cas_strm/电影/1-电影", "27530"),
    ("/storage/emulated/0/Download/cas_strm/电影/2-电影", "64413"),
    ("/storage/emulated/0/Download/cas_strm/动漫/0-动漫", "28965"),
    ("/storage/emulated/0/Download/cas_strm/动漫/1-动漫", "81181"),
    ("/storage/emulated/0/Download/cas_strm/纪录片", "42099"),
    ("/storage/emulated/0/Download/cas_strm/综艺", "64396"),
    ("/storage/emulated/0/Download/cas_strm/演唱会", "49317"),
    ("/storage/emulated/0/Download/139_strm/电视剧/0-电视剧", "142560"),
    ("/storage/emulated/0/Download/139_strm/短剧", "99557"),
    ("/storage/emulated/0/Download/139_strm/电视剧/1-电视剧", "215759"),
    ("/storage/emulated/0/Download/139_strm/电视剧/2-电视剧", "215652"),
    ("/storage/emulated/0/Download/139_strm/电影/0-电影", "176392"),
    ("/storage/emulated/0/Download/139_strm/电影/1-电影", "176393"),
    ("/storage/emulated/0/Download/139_strm/动漫/0-动漫", "142611"),
    ("/storage/emulated/0/Download/cas_strm_pool/电视剧", "232823"),
    ("/storage/emulated/0/Download/cas_strm_pool/电影", "232825"),
]
_EMBY_REFRESH_LOG = "/data/data/com.termux/files/home/refresh_log.txt"
_emby_refresh_cond = threading.Condition()
_emby_refresh_pending = {}   # {norm_path: (fire_ts, tag)}
_emby_refresh_cooldown = {}  # {item_id: last_fire_ts}
_emby_refresh_worker_started = False

def _append_emby_refresh_log(msg):
    try:
        if os.path.exists(_EMBY_REFRESH_LOG) and os.path.getsize(_EMBY_REFRESH_LOG) > 262144:
            with open(_EMBY_REFRESH_LOG, "r", encoding="utf-8", errors="ignore") as rf:
                tail_lines = rf.readlines()[-1000:]
            tmp_p = f"{_EMBY_REFRESH_LOG}.tmp.{os.getpid()}"
            with open(tmp_p, "w", encoding="utf-8") as wf:
                wf.writelines(tail_lines)
            os.replace(tmp_p, _EMBY_REFRESH_LOG)
        with open(_EMBY_REFRESH_LOG, "a", encoding="utf-8") as af:
            af.write(f"{time.strftime('%Y-%m-%d %H:%M:%S')} - {msg}\n")
    except Exception:
        pass

def _execute_emby_refresh_in_process(norm_path, tag, emby_url, api_key):
    """进程内直调 Emby API 极速刷新：0 子进程、0 僵尸进程、单线程串行防并发炸内存"""
    _append_emby_refresh_log(f"收到刷新指令({tag})，路径: {norm_path}")

    def _trigger_id(item_id, cooldown_sec):
        now = time.time()
        last_ts = _emby_refresh_cooldown.get(item_id, 0)
        if now - last_ts < cooldown_sec:
            _append_emby_refresh_log(f"防抖跳过 ItemId={item_id} (冷却 {cooldown_sec}s 内)")
            return True
        _emby_refresh_cooldown[item_id] = now
        ref_url = (
            f"{emby_url}/emby/Items/{item_id}/Refresh"
            f"?Recursive=true&ImageRefreshMode=Default&MetadataRefreshMode=Default"
            f"&ReplaceAllImages=false&ReplaceAllMetadata=false&api_key={api_key}"
        )
        r = requests.post(ref_url, timeout=8)
        _append_emby_refresh_log(f"Emby极速刷新 ItemId={item_id} -> HTTP {r.status_code}")
        logger.info(f"⚡ [{tag}] Emby 进程内极速刷新 ItemId={item_id} (HTTP {r.status_code}): {norm_path}")
        return r.status_code in (200, 204)

    base_name = os.path.basename(norm_path)
    if base_name.lower().startswith("season ") or base_name.lower() == "specials":
        show_path = os.path.dirname(norm_path)
    else:
        show_path = norm_path

    # 1. 已入库剧集/电影：直接查单剧 ItemId 刷新
    try:
        q_url = f"{emby_url}/emby/Items"
        r_q = requests.get(
            q_url,
            params={"Recursive": "true", "Path": show_path, "Fields": "Id", "api_key": api_key},
            timeout=6
        )
        if r_q.status_code == 200:
            items = (r_q.json() or {}).get("Items") or []
            if items and items[0].get("Id"):
                if _trigger_id(str(items[0]["Id"]), cooldown_sec=4):
                    return
    except Exception as e:
        _append_emby_refresh_log(f"查询单剧ID跳过: {e}")

    # 2. 新剧首次入库：按媒体库 FolderId 刷新（15s 冷却合并同库新剧）
    for prefix, folder_id in sorted(_EMBY_FOLDER_MAP, key=lambda x: len(x[0]), reverse=True):
        if norm_path == prefix or norm_path.startswith(prefix + "/"):
            try:
                if _trigger_id(folder_id, cooldown_sec=15):
                    return
            except Exception as e:
                logger.warning(f"⚠️ [{tag}] FolderId={folder_id} 刷新异常: {e}")
                return

    # 3. 兜底：未在映射表中的新路径走 /Library/Media/Updated
    try:
        fb_url = f"{emby_url}/Library/Media/Updated?api_key={api_key}"
        requests.post(fb_url, json={"Updates": [{"Path": norm_path, "UpdateType": "Created"}]}, timeout=8)
        _append_emby_refresh_log(f"兜底触发 /Library/Media/Updated: {norm_path}")
        logger.info(f"⚡ [{tag}] 兜底触发 Emby 刷新: {norm_path}")
    except Exception as e:
        logger.warning(f"⚠️ [{tag}] 兜底刷新 Emby 失败 ({norm_path}): {e}")

def _emby_refresh_worker_loop():
    while True:
        item = None
        with _emby_refresh_cond:
            while not _emby_refresh_pending:
                _emby_refresh_cond.wait()
            now = time.time()
            next_path, (next_ts, next_tag) = min(_emby_refresh_pending.items(), key=lambda kv: kv[1][0])
            wait_sec = next_ts - now
            if wait_sec > 0:
                _emby_refresh_cond.wait(timeout=wait_sec)
                continue
            _emby_refresh_pending.pop(next_path, None)
            item = (next_path, next_tag)
        if item:
            norm_path, tag = item
            try:
                _execute_emby_refresh_in_process(norm_path, tag, EMBY_HOST.rstrip("/"), API_KEY_LINUX)
            except Exception as e:
                logger.warning(f"⚠️ [{tag}] 进程内刷新 Emby 异常 ({norm_path}): {e}")
            time.sleep(1.5)

def schedule_emby_refresh(target_path, delay_sec=2.0, tag="Emby刷新"):
    """单线程串行防抖调度器：0 子进程、防并发齐射炸内存与 Android 32 进程限制"""
    global _emby_refresh_worker_started
    norm_path = str(target_path or "").strip().replace("\\", "/").rstrip("/")
    if not norm_path:
        return
    fire_ts = time.time() + max(0.5, float(delay_sec))
    with _emby_refresh_cond:
        _emby_refresh_pending[norm_path] = (fire_ts, tag)
        if not _emby_refresh_worker_started:
            _emby_refresh_worker_started = True
            threading.Thread(target=_emby_refresh_worker_loop, daemon=True, name="emby_refresh_worker").start()
        _emby_refresh_cond.notify()

@functools.lru_cache(maxsize=256)
def get_emby_item_path(item_id, media_source_id=None):
    clean_media_id = str(media_source_id).replace('mediasource_', '').strip() if media_source_id else None
    query_ids = f"{clean_media_id},{item_id}" if clean_media_id else item_id
    url = f"{EMBY_HOST}/emby/Items?Ids={query_ids}&Fields=Path,MediaSources&api_key={API_KEY_LINUX}"
    try:
        res = emby_session.get(url, timeout=3)
        if res.status_code == 200:
            items = res.json().get('Items', [])
            if clean_media_id:
                for item in items:
                    if str(item.get('Id')) == clean_media_id: return item.get('Path', ''), "精准匹配"
                    for source in item.get('MediaSources', []):
                        if str(source.get('Id')) == clean_media_id: return source.get('Path', item.get('Path', '')), "精准匹配"
            if items:
                sources = items[0].get('MediaSources', [])
                if sources: return sources[0].get('Path', ''), "默认版本"
                return items[0].get('Path', ''), "兜底主路径"
    except: pass
    return None, None

def handle_playback_info(item_id):
    """拦截未探测 .strm 的 PlaybackInfo，跳过 Emby 同步 ffprobe 阻塞，加速 VidHub 首次起播"""
    pb_hints = _extract_req_emby_hints()
    pb_user_holder = {"user": None}

    def _capture_pb_user_from_resp(resp_bytes):
        if not pb_user_holder["user"]:
            return
        try:
            rj = json.loads(resp_bytes.decode('utf-8', errors='ignore'))
            psid_r = str(rj.get('PlaySessionId') or '').strip() if isinstance(rj, dict) else ''
            _record_emby_user_hints(pb_user_holder["user"], pb_hints, item_id=item_id, play_session_id=psid_r)
        except Exception:
            pass

    def _proxy_raw_to_emby():
        target_url = f"{EMBY_HOST}{request.full_path.rstrip('?')}"
        fwd_headers = {k: v for k, v in request.headers if k.lower() not in ('host', 'content-length', 'accept-encoding')}
        fwd_headers['Accept-Encoding'] = 'identity'
        r = requests.request(method=request.method, url=target_url, headers=fwd_headers, data=request.get_data(), timeout=15)
        if r.status_code == 200:
            _capture_pb_user_from_resp(r.content)
        excluded = ('content-encoding', 'content-length', 'transfer-encoding', 'connection')
        resp_headers = [(k, v) for k, v in r.headers.items() if k.lower() not in excluded]
        return Response(r.content, status=r.status_code, headers=resp_headers)

    if request.method == 'OPTIONS':
        return _proxy_raw_to_emby()

    try:
        orig_args = list(request.args.items(multi=True))
        is_real_playback = any(k.lower() in ('isplayback', 'autoopenlivestream') and str(v).lower() == 'true' for k, v in orig_args)

        raw_body = request.get_data()
        skip_body = raw_body
        if request.method == 'POST' and raw_body:
            try:
                body_json = json.loads(raw_body.decode('utf-8'))
                if isinstance(body_json, dict):
                    for bk in list(body_json.keys()):
                        if bk.lower() in ('isplayback', 'autoopenlivestream'):
                            if str(body_json[bk]).lower() == 'true':
                                is_real_playback = True
                            body_json[bk] = False
                    skip_body = json.dumps(body_json).encode('utf-8')
            except:
                pass

        # 自动捕获 Emby API Key 供清理续命使用，并提前识别观影用户写入会话映射
        _capture_emby_key_from_request()
        pb_user_holder["user"] = _resolve_emby_user_from_request(item_id=item_id)
        if pb_user_holder["user"]:
            _record_emby_user_hints(pb_user_holder["user"], pb_hints, item_id=item_id)

        # 仅浏览详情页(非真实点播)时直接原样透传给 Emby
        if not is_real_playback:
            return _proxy_raw_to_emby()

        # 🎫 签发 25 分钟滑动通行证：同设备切下一集立即顶替作废上一集；间隔 >10s 重试时强刷旧直链缓存
        req_ip = (request.headers.get('X-Forwarded-For') or request.headers.get('X-Real-IP') or request.remote_addr or '').split(',')[0].strip()
        dev_hint = request.args.get('DeviceId') or request.headers.get('User-Agent', '')[:30]
        device_key = f"{req_ip}|{dev_hint}"

        with cache_lock:
            now_ts = time.time()
            # 清理过期票 + 同设备切集立即作废旧集通行证
            for k in list(playback_tickets.keys()):
                v = playback_tickets[k]
                if not isinstance(v, dict) or v.get('expire', 0) < now_ts:
                    del playback_tickets[k]
                elif k != str(item_id) and v.get('device') == device_key:
                    del playback_tickets[k]

            prev_tk = playback_tickets.get(str(item_id))
            prev_pb_time = prev_tk.get('pb_time', 0) if isinstance(prev_tk, dict) else 0
            playback_tickets[str(item_id)] = {
                'expire': now_ts + 1500,
                'device': device_key,
                'pb_time': now_ts
            }

            # 间隔超 10 秒再次点播/点重试，作废 120 秒旧直链缓存，强制提取新鲜 CDN 节点
            if now_ts - prev_pb_time > 10:
                for k_md5, meta in list(md5_play_meta.items()):
                    if meta.get('item_id') == str(item_id) and k_md5 in upload_cache:
                        c_entry = upload_cache[k_md5]
                        if c_entry.get('download_url') and (now_ts - c_entry.get('url_time', 0) > 10):
                            c_entry['url_time'] = 0
                            logger.info(f"[重连刷新] 检测到重新点播/重试，作废旧直链缓存，提取新鲜节点 (Item: {item_id})")

        # 1. 先用无探测参数向本地 Emby 拿基础 MediaSources（不触发 ffprobe，~10ms 返回）
        skip_params = [(k, v) for k, v in orig_args if k.lower() not in ('isplayback', 'autoopenlivestream')]
        skip_params.extend([('IsPlayback', 'false'), ('AutoOpenLiveStream', 'false')])

        fwd_headers = {k: v for k, v in request.headers if k.lower() not in ('host', 'content-length', 'accept-encoding')}
        fwd_headers['Accept-Encoding'] = 'identity'

        res = requests.request(
            method=request.method,
            url=f"{EMBY_HOST}{request.path}",
            params=skip_params,
            headers=fwd_headers,
            data=skip_body,
            timeout=10
        )
        if res.status_code != 200:
            return _proxy_raw_to_emby()

        data = res.json()
        media_sources = data.get('MediaSources', [])

        # 2. 检查是否存在“未探测过媒体信息”的 .strm
        has_unprobed_strm = any(
            (str(ms.get('Path', '')).lower().endswith('.strm') or str(ms.get('Container', '')).lower() == 'strm')
            and not ms.get('MediaStreams')
            for ms in media_sources
        )

        # 如果已经探测过，或者不是 .strm，走原版请求保证 100% 兼容
        if not has_unprobed_strm:
            return _proxy_raw_to_emby()

        # 3. 补全直连属性并剔除转码指令，让播放器直接拉流走 5001 -> 302
        play_session_id = data.get('PlaySessionId', '')
        if pb_user_holder["user"]:
            _record_emby_user_hints(pb_user_holder["user"], pb_hints, item_id=item_id, play_session_id=play_session_id)
        api_key = request.args.get('api_key') or request.args.get('X-Emby-Token') or ''

        for ms in media_sources:
            ms_path = str(ms.get('Path', ''))
            is_strm = ms_path.lower().endswith('.strm') or str(ms.get('Container', '')).lower() == 'strm'
            if is_strm and not ms.get('MediaStreams'):
                ext_m = re.search(r'\.(mkv|mp4|ts|m2ts|avi|mov|flv|webm|iso)(?:-[^./\\]+)?\.strm$', ms_path, re.IGNORECASE)
                container = ext_m.group(1).lower() if ext_m else 'mkv'
                if container in ('iso', 'm2ts'):
                    container = 'mkv'

                ms['Container'] = container
                ms['SupportsDirectPlay'] = True
                ms['SupportsDirectStream'] = True
                ms['SupportsTranscoding'] = False
                ms['IsInfiniteStream'] = False
                ms['RequiresOpening'] = False
                ms['RequiresClosing'] = False
                ms.pop('TranscodingUrl', None)
                ms.pop('TranscodingSubProtocol', None)
                ms.pop('TranscodingContainer', None)

                ds_url = ms.get('DirectStreamUrl', '')
                if ds_url:
                    ds_url = re.sub(r'\.strm\b', f'.{container}', ds_url, flags=re.IGNORECASE)
                else:
                    ms_id = ms.get('Id') or item_id
                    ds_url = f"/videos/{item_id}/stream.{container}?Static=true&MediaSourceId={ms_id}"
                    if play_session_id:
                        ds_url += f"&PlaySessionId={play_session_id}"
                    if api_key:
                        ds_url += f"&api_key={api_key}"
                ms['DirectStreamUrl'] = ds_url

        now_t = time.time()
        if now_t - print_throttle_cache.get(f"pb_skip_{item_id}", 0) > 10:
            logger.info(f"[跳过探测] 拦截首次 PlaybackInfo 阻塞，极速放行直链 (Item: {item_id})")
            print_throttle_cache[f"pb_skip_{item_id}"] = now_t

        out_headers = {k: v for k, v in res.headers.items() if k.lower().startswith('access-control-')}
        out_headers['Content-Type'] = 'application/json; charset=utf-8'
        return Response(json.dumps(data, ensure_ascii=False), status=200, headers=out_headers)
    except Exception as e:
        logger.warning(f"[跳过探测] 异常回退原版接口: {e}")
        return _proxy_raw_to_emby()

@app_302.route('/', defaults={'path': ''}, methods=['GET', 'HEAD', 'POST', 'OPTIONS'])
@app_302.route('/<path:full_path>', methods=['GET', 'HEAD', 'POST', 'OPTIONS'])
def catch_all_for_emby(full_path):
    # 🚨 终极死锁切断：交给新的 smart_proxy，绝不串台死循环！
    if request.path.startswith('/smart_proxy/'):
        filename = request.path.split('/smart_proxy/')[-1]
        return smart_proxy(filename)
    if request.path.startswith('/play'):
        return play()
    pb_match = re.search(r'/Items/(\d+)/PlaybackInfo', request.path, re.IGNORECASE)
    if pb_match:
        return handle_playback_info(pb_match.group(1))
    
    _capture_emby_key_from_request()
    match = re.search(r'/(?:videos|Items)/(\d+)/(?:stream|original|Download)', request.path, re.IGNORECASE)
    if not match: return redirect(f"{EMBY_HOST}{request.full_path}", code=302)
    
    item_id = match.group(1)
    media_source_id = request.args.get('MediaSourceId') or request.args.get('mediaSourceId') or request.args.get('mediasourceid')
    
    try:
        file_path, version = get_emby_item_path(item_id, media_source_id)
        if not file_path: return redirect(f"{EMBY_HOST}{request.full_path}", code=302)
        
        strm_url = None
        file_name = file_path.split('/')[-1] if file_path else "未知文件"

        if file_path.startswith('http://') or file_path.startswith('https://') or file_path.startswith('play?'):
            strm_url = file_path
        elif file_path.lower().endswith('.strm') and os.path.exists(file_path):
            with open(file_path, 'r', encoding='utf-8') as f: strm_url = f.read().strip()

        if strm_url:
            cfg = read_config()
            lan_ip = get_lan_server_ip(request)
            
            parsed_url = urllib.parse.urlparse(strm_url)
            query_params = urllib.parse.parse_qs(parsed_url.query)

            # 👤 识别当前观影的 Emby 用户，若属于「自备 189 网盘」模式，则签发隔离路由参数
            emby_user = _resolve_emby_user_from_request(item_id=item_id)
            is_byoc_user = False
            user_route_tag = "未识别(默认主服)"
            if emby_user:
                if emby_user.get('is_admin'):
                    user_route_tag = f"{emby_user['name']}(👑管理员)"
                else:
                    u_rec = _get_user_cloud(emby_user['id'])
                    if u_rec and u_rec.get('mode') == 'byoc':
                        is_byoc_user = True
                        user_route_tag = f"{emby_user['name']}(☁️自备189)"
                        ts_now = str(int(time.time()))
                        query_params['byoc_uid'] = [emby_user['id']]
                        query_params['byoc_ts'] = [ts_now]
                        query_params['byoc_sig'] = [_sign_byoc_uid(emby_user['id'], ts_now)]
                        if 'cas' in query_params and query_params.get('drive', [''])[0] == '189_native':
                            query_params.pop('drive', None)
                    else:
                        user_route_tag = f"{emby_user['name']}(👑主服)"

            if not is_byoc_user:
                is_direct = False
                if 'direct' in file_path.lower() or 'modeb' in file_path.lower(): is_direct = True
                if str(cfg.get('force_mode_b', 'false')).lower() == 'true': is_direct = True
                    
                if is_direct and 'cas' in query_params and 'drive' not in query_params:
                    query_params['drive'] = ['189_native']

            # 🎫 始终透传 emby_item 供在播续命匹配；仅当存在有效通行证时透传 pb_item 并同步滑动续期
            if 'play' in parsed_url.path.lower():
                query_params['emby_item'] = [str(item_id)]
                with cache_lock:
                    tk = playback_tickets.get(str(item_id))
                    if isinstance(tk, dict) and time.time() < tk.get('expire', 0):
                        tk['expire'] = time.time() + 1500
                        query_params['pb_item'] = [str(item_id)]

            new_query = urllib.parse.urlencode(query_params, doseq=True)
            path_str = parsed_url.path if parsed_url.path.startswith('/') else '/' + parsed_url.path
            
            if not parsed_url.netloc:
                host_base = f"http://{lan_ip}:5000" if lan_ip else cfg['server_host']
                strm_url = f"{host_base}{path_str}?{new_query}"
            else:
                if lan_ip: strm_url = f"http://{lan_ip}:5000{path_str}?{new_query}"
                else: strm_url = f"{parsed_url.scheme}://{parsed_url.netloc}{path_str}?{new_query}"
            
            now_t = time.time()
            if now_t - print_throttle_cache.get(f"hijack_{item_id}", 0) > 15:
                if lan_ip: logger.info(f"[网络嗅探] 识别为内网播放，下发路由重定向")
                logger.info(f"[劫持放行] {version} | 用户: {user_route_tag} -> {file_name}")
                print_throttle_cache[f"hijack_{item_id}"] = now_t
                
            return redirect(strm_url, code=302)
        else:
            return redirect(f"{EMBY_HOST}{request.full_path}", code=302)
    except:
        return redirect(f"{EMBY_HOST}{request.full_path}", code=302)

# ==========================================
# 👥 Emby 邀请码自助注册引擎 (小圈子安全版)
# ==========================================
import secrets

INVITE_DB_FILE = os.path.join(DB_DIR, "invites.json")
invite_lock = threading.Lock()
reg_fail_tracker = {}  # {ip: [fail_timestamps]}

def _load_invites():
    try:
        if os.path.exists(INVITE_DB_FILE):
            with open(INVITE_DB_FILE, 'r', encoding='utf-8') as f:
                data = json.load(f)
                if isinstance(data, dict):
                    return data
    except:
        pass
    return {}

def _save_invites(data):
    with open(INVITE_DB_FILE, 'w', encoding='utf-8') as f:
        json.dump(data, f, ensure_ascii=False, indent=2)

def _check_reg_rate_limit(ip):
    now = time.time()
    hist = [t for t in reg_fail_tracker.get(ip, []) if now - t < 600]
    reg_fail_tracker[ip] = hist
    return len(hist) < 5

def _record_reg_fail(ip):
    now = time.time()
    hist = [t for t in reg_fail_tracker.get(ip, []) if now - t < 600]
    hist.append(now)
    reg_fail_tracker[ip] = hist

def _emby_admin_request(method, path, json_body=None, timeout=8):
    """使用 Emby API Key 发起管理接口请求"""
    if not API_KEY_LINUX:
        raise Exception("未配置 Emby API Key")
    sep = '&' if '?' in path else '?'
    url = f"{EMBY_HOST}{path}{sep}api_key={API_KEY_LINUX}"
    r = emby_session.request(method, url, json=json_body, timeout=timeout)
    if r.status_code in (200, 204):
        return r
    raise Exception(f"HTTP {r.status_code}: {r.text[:120]}")

REGISTER_HTML = """
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>Emby 账号自助注册</title>
    <link rel="icon" href="/favicon.ico">
    <link rel="apple-touch-icon" href="/site_logo">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <style>
        body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; background: #0f172a; color: #e2e8f0; margin: 0; min-height: 100vh; display: flex; align-items: center; justify-content: center; padding: 20px; box-sizing: border-box; }
        .card { width: 100%; max-width: 400px; background: #1e293b; border: 1px solid #334155; border-radius: 14px; padding: 28px 24px; box-shadow: 0 20px 40px rgba(0,0,0,0.4); }
        h2 { margin: 0 0 6px; font-size: 1.35rem; color: #f8fafc; text-align: center; }
        .sub { text-align: center; font-size: 13px; color: #94a3b8; margin-bottom: 22px; }
        label { display: block; font-size: 13px; color: #cbd5e1; margin-bottom: 6px; font-weight: 600; }
        input { width: 100%; padding: 11px 12px; margin-bottom: 14px; border-radius: 8px; border: 1px solid #475569; background: #0f172a; color: #f8fafc; font-size: 14px; box-sizing: border-box; }
        input:focus { outline: none; border-color: #38bdf8; box-shadow: 0 0 0 3px rgba(56,189,248,0.18); }
        button { width: 100%; padding: 12px; border: none; border-radius: 8px; background: #2563eb; color: #fff; font-size: 15px; font-weight: bold; cursor: pointer; margin-top: 4px; }
        button:hover { background: #1d4ed8; }
        button:disabled { background: #475569; cursor: not-allowed; }
        .msg { margin-top: 16px; padding: 12px; border-radius: 8px; font-size: 13px; line-height: 1.6; display: none; word-break: break-all; }
        .msg.err { display: block; background: rgba(239,68,68,0.15); border: 1px solid #ef4444; color: #fca5a5; }
        .msg.ok { display: block; background: rgba(16,185,129,0.15); border: 1px solid #10b981; color: #6ee7b7; }
        .tips { margin-top: 18px; font-size: 12px; color: #64748b; line-height: 1.6; border-top: 1px dashed #334155; padding-top: 12px; }
    </style>
</head>
<body>
    <div class="card">
        <h2>🎬 私人影库自助注册</h2>
        <div class="sub">仅限受邀好友使用 · 凭邀请码开通</div>
        <form id="regForm">
            <label>邀请码</label>
            <input type="text" id="invite_code" value="{{ preset_code }}" placeholder="请输入邀请码" required autocomplete="off">
            <label>用户名（3～20位英文、数字或下划线）</label>
            <input type="text" id="username" placeholder="例如: xiaoming" required autocomplete="username">
            <label>登录密码（至少 6 位）</label>
            <input type="password" id="password" placeholder="请输入密码" required autocomplete="new-password">
            <label>确认密码</label>
            <input type="password" id="password2" placeholder="请再次输入密码" required autocomplete="new-password">
            <button type="submit" id="submitBtn">立即开通账号</button>
        </form>
        <div id="msgBox" class="msg"></div>
        <div class="tips">
            • 建议使用 Infuse / Hills / VidHub / WWPlayer / SenPlayer 等客户端直连播放。<br>
            • 请勿在客户端开启后台自动扫库或预加载下一集，请勿外借账号。
        </div>
    </div>
    <script>
        document.getElementById('regForm').addEventListener('submit', async function(e) {
            e.preventDefault();
            const btn = document.getElementById('submitBtn');
            const box = document.getElementById('msgBox');
            const code = document.getElementById('invite_code').value.trim();
            const username = document.getElementById('username').value.trim();
            const password = document.getElementById('password').value;
            const password2 = document.getElementById('password2').value;
            box.className = 'msg';
            if (password !== password2) {
                box.className = 'msg err';
                box.textContent = '两次输入的密码不一致';
                return;
            }
            btn.disabled = true;
            btn.textContent = '正在开通中...';
            try {
                const res = await fetch('/api/register', {
                    method: 'POST',
                    headers: {'Content-Type': 'application/json'},
                    body: JSON.stringify({invite_code: code, username: username, password: password})
                });
                const data = await res.json();
                if (res.ok && data.code === 200) {
                    box.className = 'msg ok';
                    let info = '✅ 账号开通成功！<br>用户名：<b>' + data.username + '</b>';
                    if (data.emby_url) info += '<br>服务器地址：<b>' + data.emby_url + '</b>';
                    if (data.plan === 'byoc') {
                        info += '<br><br>☁️ <b>最后一步：绑定你的 189 天翼云盘</b><br>本账号采用自备网盘模式，绑定后即可不限速畅看全库！<br><a href="/my_cloud" style="display:inline-block;margin-top:10px;padding:10px 18px;background:#10b981;color:#fff;border-radius:8px;text-decoration:none;font-weight:bold;">🔗 立即前往绑定 189 网盘</a>';
                    } else {
                        info += '<br>现在可以直接在 Emby 客户端登录观影。';
                    }
                    box.innerHTML = info;
                    document.getElementById('regForm').reset();
                } else {
                    box.className = 'msg err';
                    box.textContent = '❌ ' + (data.msg || '注册失败');
                }
            } catch (err) {
                box.className = 'msg err';
                box.textContent = '❌ 网络请求异常，请稍后重试';
            } finally {
                btn.disabled = false;
                btn.textContent = '立即开通账号';
            }
        });
    </script>
</body>
</html>
"""

@app_main.route('/register', methods=['GET'])
def emby_register_page():
    preset_code = request.args.get('code', '').strip()
    return render_template_string(REGISTER_HTML, preset_code=preset_code)

@app_main.route('/api/invites', methods=['GET'])
def api_list_invites():
    with invite_lock:
        invites = _load_invites()
    items = []
    for code, info in invites.items():
        items.append({
            "code": code,
            "plan": info.get("plan", "main"),
            "max_uses": info.get("max_uses", 1),
            "used_count": info.get("used_count", 0),
            "used_by": info.get("used_by", []),
            "note": info.get("note", ""),
            "created_at": info.get("created_at", 0)
        })
    items.sort(key=lambda x: x["created_at"], reverse=True)
    return jsonify({"code": 200, "data": items})

@app_main.route('/api/invites/create', methods=['POST'])
def api_create_invites():
    data = request.json or {}
    count = min(max(int(data.get("count", 1)), 1), 20)
    max_uses = min(max(int(data.get("max_uses", 1)), 1), 50)
    note = str(data.get("note", "")).strip()[:30]
    plan = str(data.get("plan", "byoc")).strip().lower()
    if plan not in ("main", "byoc"):
        plan = "byoc"
    created = []
    with invite_lock:
        invites = _load_invites()
        for _ in range(count):
            prefix = "BYOC-" if plan == "byoc" else "EMBY-"
            code = prefix + secrets.token_hex(4).upper()
            invites[code] = {
                "created_at": int(time.time()),
                "plan": plan,
                "max_uses": max_uses,
                "used_count": 0,
                "used_by": [],
                "note": note
            }
            created.append(code)
        _save_invites(invites)
    logger.info(f"[邀请码管理] 新增 {len(created)} 个邀请码 (备注: {note or '无'})")
    return jsonify({"code": 200, "codes": created})

@app_main.route('/api/invites/delete', methods=['POST'])
def api_delete_invite():
    code = str((request.json or {}).get("code", "")).strip()
    with invite_lock:
        invites = _load_invites()
        if code in invites:
            del invites[code]
            _save_invites(invites)
    return jsonify({"code": 200, "msg": "已作废"})

@app_main.route('/api/register', methods=['POST'])
def api_emby_register():
    cfg = read_config()
    if str(cfg.get('reg_enabled', 'true')).lower() != 'true':
        return jsonify({"code": 403, "msg": "当前已关闭自助注册"}), 403

    client_ip = (request.headers.get('X-Forwarded-For') or request.remote_addr or '').split(',')[0].strip()
    if not _check_reg_rate_limit(client_ip):
        return jsonify({"code": 429, "msg": "尝试次数过多，请 10 分钟后再试"}), 429

    body = request.json or {}
    invite_code = str(body.get('invite_code', '')).strip().upper()
    username = str(body.get('username', '')).strip()
    password = str(body.get('password', ''))

    if not re.match(r'^[A-Za-z0-9_]{3,20}$', username):
        return jsonify({"code": 400, "msg": "用户名需为 3～20 位英文、数字或下划线"}), 400
    if username.lower() in ('admin', 'administrator', 'root', 'emby', 'system', 'guest', 'test'):
        return jsonify({"code": 400, "msg": "该用户名不可用，请换一个"}), 400
    if len(password) < 6 or len(password) > 64:
        return jsonify({"code": 400, "msg": "密码长度需在 6～64 位之间"}), 400

    with invite_lock:
        invites = _load_invites()
        inv = invites.get(invite_code)
        if not inv or inv.get("used_count", 0) >= inv.get("max_uses", 1):
            _record_reg_fail(client_ip)
            return jsonify({"code": 400, "msg": "邀请码无效或已被使用"}), 400

        # 1. 拉取 Emby 现有用户：检查人数上限、重名与模板号
        try:
            users_resp = _emby_admin_request("GET", "/emby/Users")
            users = users_resp.json()
        except Exception as e:
            logger.error(f"[自助注册] 连接本地 Emby 失败: {e}")
            return jsonify({"code": 500, "msg": "媒体服务器暂不可用，请联系管理员"}), 500

        max_users = int(cfg.get('reg_max_users', 20))
        if len(users) >= max_users:
            return jsonify({"code": 403, "msg": "影库名额已满，暂不开放新注册"}), 403

        if any(str(u.get('Name', '')).lower() == username.lower() for u in users):
            return jsonify({"code": 409, "msg": "用户名已存在，请换一个"}), 409

        inv_plan = str(inv.get("plan", "main")).strip().lower()
        tpl_name_byoc = str(cfg.get('reg_template_user_byoc', '')).strip().lower()
        tpl_name_main = str(cfg.get('reg_template_user', '')).strip().lower()
        tpl_name = (tpl_name_byoc or tpl_name_main) if inv_plan == 'byoc' else tpl_name_main
        tpl_user = next((u for u in users if tpl_name and str(u.get('Name', '')).lower() == tpl_name), None)

        # 2. 创建新用户
        new_user_id = None
        try:
            create_resp = _emby_admin_request("POST", "/emby/Users/New", {"Name": username})
            new_user = create_resp.json()
            new_user_id = new_user.get("Id")
            if not new_user_id:
                raise Exception("Emby 未返回新用户 ID")

            # 3. 写入密码
            _emby_admin_request("POST", f"/emby/Users/{new_user_id}/Password", {
                "Id": new_user_id,
                "CurrentPw": "",
                "NewPw": password
            })

            # 4. 克隆模板权限并强制锁死安全策略（严禁转码/下载/删片）
            policy = dict((tpl_user or new_user).get("Policy") or {})
            stream_limit = int(cfg.get('reg_stream_limit', 2))
            policy.update({
                "IsAdministrator": False,
                "IsHidden": True,
                "IsDisabled": False,
                "EnableUserPreferenceAccess": True,
                "EnableRemoteControlOfOtherUsers": False,
                "EnableSharedDeviceControl": False,
                "EnableRemoteAccess": True,
                "EnableLiveTvManagement": False,
                "EnableLiveTvAccess": False,
                "EnableMediaPlayback": True,
                "EnableAudioPlaybackTranscoding": False,
                "EnableVideoPlaybackTranscoding": False,
                "EnablePlaybackRemuxing": False,
                "EnableContentDeletion": False,
                "EnableContentDownloading": False,
                "EnableSyncTranscoding": False,
                "EnableMediaConversion": False,
                "SimultaneousStreamLimit": stream_limit
            })
            _emby_admin_request("POST", f"/emby/Users/{new_user_id}/Policy", policy)

            # 5. 若存在模板账号，同步界面基础配置
            if tpl_user and isinstance(tpl_user.get("Configuration"), dict):
                try:
                    _emby_admin_request("POST", f"/emby/Users/{new_user_id}/Configuration", tpl_user["Configuration"])
                except:
                    pass

        except Exception as e:
            # 任一步失败立即回滚删号，杜绝无密码或越权半成品账号
            if new_user_id:
                try:
                    _emby_admin_request("DELETE", f"/emby/Users/{new_user_id}")
                except:
                    pass
            logger.error(f"[自助注册] 开通账号 {username} 失败(已回滚): {e}")
            return jsonify({"code": 500, "msg": "账号开通失败，请联系管理员"}), 500

        # 6. 核销邀请码并写入用户网盘路由模式
        inv["used_count"] = inv.get("used_count", 0) + 1
        inv.setdefault("used_by", []).append(f"{username} ({time.strftime('%m-%d %H:%M')})")
        _save_invites(invites)

    if inv_plan == "byoc":
        _upsert_user_cloud(str(new_user_id), {"username": username, "mode": "byoc"})

    plan_label = "☁️ 自备189网盘" if inv_plan == "byoc" else "👑 亲友直享主服"
    note_str = inv.get("note", "") or "无"
    logger.info(f"[自助注册] ✅ 新用户 {username} 开通成功 (类型: {plan_label} | 邀请码: {invite_code} | 备注: {note_str} | IP: {client_ip})")
    send_push(
        "🎉 Emby 新用户注册成功",
        f"用户名：<b>{username}</b><br>账号类型：{plan_label}<br>邀请码：{invite_code}（备注：{note_str}）<br>来源 IP：{client_ip}<br>当前总用户数：{len(users) + 1}/{max_users}"
    )

    return jsonify({
        "code": 200,
        "msg": "注册成功",
        "username": username,
        "plan": inv_plan,
        "bind_url": "/my_cloud" if inv_plan == "byoc" else "",
        "emby_url": cfg.get('reg_emby_url', '').strip()
    })

# ==========================================
# ☁️ Emby 多租户自备 189 网盘引擎 (/my_cloud & /api/emby_users)
# ==========================================
USER_CLOUDS_FILE = os.path.join(DB_DIR, "user_clouds.json")
user_cloud_lock = threading.Lock()
emby_token_user_cache = {}  # {token: (user_dict_or_None, expire_ts)}
emby_token_cache_lock = threading.Lock()
_byoc_qr_sessions = {}
_byoc_qr_lock = threading.Lock()

def _load_user_clouds():
    try:
        if os.path.exists(USER_CLOUDS_FILE):
            with open(USER_CLOUDS_FILE, 'r', encoding='utf-8') as f:
                d = json.load(f)
                if isinstance(d, dict):
                    return d
    except Exception:
        pass
    return {}

def _save_user_clouds(data):
    tmp = f"{USER_CLOUDS_FILE}.{os.getpid()}.tmp"
    with open(tmp, 'w', encoding='utf-8') as f:
        json.dump(data, f, ensure_ascii=False, indent=2)
    os.replace(tmp, USER_CLOUDS_FILE)

def _get_user_cloud(uid):
    if not uid:
        return None
    with user_cloud_lock:
        d = _load_user_clouds()
        rec = d.get(str(uid))
        return dict(rec) if isinstance(rec, dict) else None

def _upsert_user_cloud(uid, patch):
    uid_s = str(uid).strip()
    if not uid_s:
        return None
    with user_cloud_lock:
        d = _load_user_clouds()
        cur = dict(d.get(uid_s) or {})
        cur.update(patch)
        d[uid_s] = cur
        _save_user_clouds(d)
        return dict(cur)

def _byoc_secret_key():
    base = (globals().get('ADMIN_PASSWORD') or 'casplay_byoc_v10_secret').encode('utf-8')
    return hashlib.sha256(base + b':byoc_v10').digest()

def _sign_byoc_uid(uid, ts_str):
    return hmac.new(_byoc_secret_key(), f"play|{uid}|{ts_str}".encode('utf-8'), hashlib.sha256).hexdigest()[:24]

def _verify_byoc_uid(uid, ts_str, sig):
    if not uid or not ts_str or not sig:
        return False
    try:
        ts_val = int(ts_str)
        if abs(time.time() - ts_val) > 14400:
            return False
    except Exception:
        return False
    expected = _sign_byoc_uid(uid, ts_str)
    return hmac.compare_digest(str(sig), expected)

def _make_byoc_session_cookie(uid, username):
    ts = str(int(time.time()))
    payload = f"{uid}|{username}|{ts}"
    sig = hmac.new(_byoc_secret_key(), payload.encode('utf-8'), hashlib.sha256).hexdigest()[:24]
    return base64.urlsafe_b64encode(f"{payload}|{sig}".encode('utf-8')).decode('utf-8')

def _parse_byoc_session_cookie():
    raw = request.cookies.get('cas_byoc_user', '')
    if not raw:
        return None
    try:
        dec = base64.urlsafe_b64decode(raw.encode('utf-8')).decode('utf-8')
        uid, username, ts, sig = dec.rsplit('|', 3)
        if time.time() - int(ts) > 7 * 86400:
            return None
        expected = hmac.new(_byoc_secret_key(), f"{uid}|{username}|{ts}".encode('utf-8'), hashlib.sha256).hexdigest()[:24]
        if hmac.compare_digest(sig, expected):
            return {"id": uid, "name": username}
    except Exception:
        pass
    return None

emby_uid_info_cache = {}       # {uid: (user_dict, expire_ts)}
emby_device_user_cache = {}    # {device_id: (user_dict, expire_ts)}
emby_playsess_user_cache = {}  # {play_session_id: (user_dict, expire_ts)}
emby_item_ip_user_cache = {}   # {(client_ip, item_id): (user_dict, expire_ts)}

def _extract_req_emby_hints():
    args_ci = {k.lower(): v for k, v in request.args.items()}
    auth_hdr = request.headers.get('X-Emby-Authorization') or request.headers.get('Authorization') or ''

    tok = (
        args_ci.get('api_key')
        or args_ci.get('x-emby-token')
        or request.headers.get('X-Emby-Token')
        or request.headers.get('X-MediaBrowser-Token')
        or ''
    ).strip()
    if not tok and auth_hdr:
        m = re.search(r'Token="([^"]+)"', auth_hdr, re.IGNORECASE)
        if m:
            tok = m.group(1).strip()

    uid = (args_ci.get('userid') or '').strip()
    if not uid:
        m_path = re.search(r'/Users/([A-Za-z0-9\-]{8,})/', request.path, re.IGNORECASE)
        if m_path:
            uid = m_path.group(1).strip()
    if not uid and auth_hdr:
        m_u = re.search(r'UserId="([^"]+)"', auth_hdr, re.IGNORECASE)
        if m_u:
            uid = m_u.group(1).strip()

    dev_id = (args_ci.get('deviceid') or '').strip()
    if not dev_id and auth_hdr:
        m_d = re.search(r'DeviceId="([^"]+)"', auth_hdr, re.IGNORECASE)
        if m_d:
            dev_id = m_d.group(1).strip()

    play_sid = (args_ci.get('playsessionid') or '').strip()
    client_ip = (request.headers.get('X-Forwarded-For') or request.headers.get('X-Real-IP') or request.remote_addr or '').split(',')[0].strip()
    return {
        "token": tok,
        "user_id": uid,
        "device_id": dev_id,
        "play_session_id": play_sid,
        "client_ip": client_ip
    }

def _extract_req_emby_token():
    return _extract_req_emby_hints()["token"]

def _get_emby_user_by_id(uid):
    uid_s = str(uid or '').strip()
    if not uid_s:
        return None
    now = time.time()
    with emby_token_cache_lock:
        cached = emby_uid_info_cache.get(uid_s)
        if cached and now < cached[1]:
            return cached[0]
    try:
        r = _emby_admin_request("GET", f"/emby/Users/{uid_s}", timeout=3)
        d = r.json()
        u_info = {
            "id": str(d.get("Id") or uid_s),
            "name": str(d.get("Name") or ""),
            "is_admin": bool((d.get("Policy") or {}).get("IsAdministrator"))
        }
        with emby_token_cache_lock:
            emby_uid_info_cache[uid_s] = (u_info, now + 600)
        return u_info
    except Exception:
        return None

def _record_emby_user_hints(u_info, hints, item_id=None, play_session_id=None):
    if not u_info or not u_info.get("id"):
        return
    now = time.time()
    tok = (hints.get("token") or "").strip()
    dev_id = (hints.get("device_id") or "").strip()
    psid = (play_session_id or hints.get("play_session_id") or "").strip()
    cip = (hints.get("client_ip") or "").strip()
    with emby_token_cache_lock:
        if tok and tok != API_KEY_LINUX:
            emby_token_user_cache[tok] = (u_info, now + 600)
        if dev_id:
            emby_device_user_cache[dev_id] = (u_info, now + 600)
        if psid:
            emby_playsess_user_cache[psid] = (u_info, now + 1500)
        if cip and item_id:
            emby_item_ip_user_cache[(cip, str(item_id))] = (u_info, now + 1500)

def _resolve_emby_user_from_request(item_id=None):
    """兼容 Emby 4.x 的多级观影人识别（不依赖 Jellyfin 专属的 /Users/Me）"""
    hints = _extract_req_emby_hints()
    now = time.time()
    uid = hints["user_id"]
    tok = hints["token"]
    dev_id = hints["device_id"]
    psid = hints["play_session_id"]
    cip = hints["client_ip"]

    # 1. 直接带了 UserId（PlaybackInfo / Authorization 头）
    if uid:
        u_info = _get_emby_user_by_id(uid)
        if u_info:
            _record_emby_user_hints(u_info, hints, item_id=item_id)
            return u_info

    # 2. 命中 PlaySessionId 缓存（由 PlaybackInfo 阶段记录）
    if psid:
        with emby_token_cache_lock:
            c = emby_playsess_user_cache.get(psid)
            if c and now < c[1]:
                return c[0]

    # 3. 命中 Token 缓存，或用用户 Token 调 /emby/Users（Emby 非管理员仅返回自己 1 条）
    if tok and tok != API_KEY_LINUX:
        with emby_token_cache_lock:
            c = emby_token_user_cache.get(tok)
            if c and now < c[1] and c[0] is not None:
                return c[0]
        try:
            r = emby_session.get(f"{EMBY_HOST}/emby/Users", headers={"X-Emby-Token": tok}, timeout=3)
            if r.status_code == 200:
                arr = r.json()
                if isinstance(arr, list) and len(arr) == 1:
                    d = arr[0]
                    u_info = {
                        "id": str(d.get("Id") or ""),
                        "name": str(d.get("Name") or ""),
                        "is_admin": bool((d.get("Policy") or {}).get("IsAdministrator"))
                    }
                    if u_info["id"]:
                        _record_emby_user_hints(u_info, hints, item_id=item_id)
                        return u_info
        except Exception:
            pass

    # 4. 命中 DeviceId 缓存，或查 Emby /emby/Sessions?DeviceId=...
    if dev_id:
        with emby_token_cache_lock:
            c = emby_device_user_cache.get(dev_id)
            if c and now < c[1]:
                return c[0]
        try:
            r = _emby_admin_request("GET", f"/emby/Sessions?DeviceId={urllib.parse.quote(dev_id)}", timeout=3)
            sess_list = r.json()
            if isinstance(sess_list, list):
                for s in sess_list:
                    s_uid = str(s.get("UserId") or "").strip()
                    if s_uid:
                        u_info = _get_emby_user_by_id(s_uid)
                        if u_info:
                            _record_emby_user_hints(u_info, hints, item_id=item_id)
                            return u_info
        except Exception:
            pass

    # 5. 命中 (ClientIP, ItemId) 缓存（适配拉流时不带 Token/DeviceId 的播放器）
    if cip and item_id:
        with emby_token_cache_lock:
            c = emby_item_ip_user_cache.get((cip, str(item_id)))
            if c and now < c[1]:
                return c[0]

    # 6. 最终兜底：实时查询 /emby/Sessions 匹配 PlaySessionId 或正在播放的 ItemId
    if psid or item_id:
        try:
            r = _emby_admin_request("GET", "/emby/Sessions", timeout=3)
            sess_list = r.json()
            if isinstance(sess_list, list):
                # 6a. 精确匹配 PlaySessionId
                if psid:
                    for s in sess_list:
                        if str((s.get("PlayState") or {}).get("PlaySessionId") or "") == psid and s.get("UserId"):
                            u_info = _get_emby_user_by_id(s["UserId"])
                            if u_info:
                                _record_emby_user_hints(u_info, hints, item_id=item_id)
                                return u_info
                # 6b. 匹配正在播放的 ItemId（多设备同看时优先匹配同 IP）
                if item_id:
                    matched_sessions = [
                        s for s in sess_list
                        if str((s.get("NowPlayingItem") or {}).get("Id") or "") == str(item_id) and s.get("UserId")
                    ]
                    if matched_sessions:
                        chosen = next((s for s in matched_sessions if cip and cip in str(s.get("RemoteEndPoint") or "")), matched_sessions[0])
                        u_info = _get_emby_user_by_id(chosen["UserId"])
                        if u_info:
                            _record_emby_user_hints(u_info, hints, item_id=item_id)
                            return u_info
        except Exception:
            pass

    return None

def _refresh_byoc_user_189(uid, force_relogin=False):
    """自备 189 用户凭证自愈：优先 Cookie -> SSON 静默换新 -> 账号密码兜底（带风控冷却保护）"""
    rec = _get_user_cloud(uid)
    if not rec:
        return None, None
    u_label = rec.get('username') or str(uid)[:8]
    old_sk = (rec.get('session_key') or '').strip()
    saved_cookie = (rec.get('cookie') or '').strip()
    saved_sson = (rec.get('sson') or '').strip()

    # 1. 非 IP 变更时先试 Cookie 原地续期
    if saved_cookie and not force_relogin:
        new_sk, new_ck = validate_189_cookie_and_get_sk(saved_cookie, f"自备[{u_label}]Cookie续期")
        if new_sk and new_ck and (not old_sk or new_sk != old_sk):
            _upsert_user_cloud(uid, {"session_key": new_sk, "cookie": new_ck, "updated_at": int(time.time())})
            return new_sk, new_ck

    # 2. 尝试 SSON 根凭证静默换新（可应对家庭宽带换 IP）
    if saved_sson:
        s_sk, s_ck, s_sson = refresh_189_via_sson(saved_sson, f"自备[{u_label}]SSON续期")
        if s_sk and s_ck and not (force_relogin and old_sk and s_sk == old_sk):
            patch = {"session_key": s_sk, "cookie": s_ck, "updated_at": int(time.time()), "cooldown_until": 0}
            if s_sson:
                patch["sson"] = s_sson
            _upsert_user_cloud(uid, patch)
            logger.info(f"✅ [自备189自愈] 用户 `{u_label}` 通过 SSON 静默换新成功 (尾号 {s_sk[-4:]})")
            return s_sk, s_ck

    # 3. 若用户绑定了 189 账号密码，则密码兜底重登（带 60 分钟风控冷却锁）
    u189 = (rec.get('username_189') or '').strip()
    p189 = (rec.get('password_189') or '').strip()
    if u189 and p189:
        now_ts = time.time()
        cd_until = float(rec.get('cooldown_until') or 0)
        if now_ts < cd_until:
            logger.warning(f"🧊 [自备189冷却] 用户 `{u_label}` 密码重登冷却中，请前往 /my_cloud 扫码立即恢复")
            return None, None
        try:
            auth = Cloud189AuthEngine()
            sk, ck = auth.do_login_and_get_key(u189, p189, f"自备[{u_label}]")
            if sk and ck:
                patch = {"session_key": sk, "cookie": ck, "updated_at": int(time.time()), "cooldown_until": 0}
                if getattr(auth, 'last_sson', ''):
                    patch["sson"] = auth.last_sson
                if not rec.get('personal_folder_id'):
                    p_fd, f_id, f_fd = setup_byoc_189_folders(sk, ck)
                    if p_fd: patch["personal_folder_id"] = p_fd
                    if f_id and f_fd:
                        patch["family_id"] = f_id
                        patch["family_folder_id"] = f_fd
                _upsert_user_cloud(uid, patch)
                logger.info(f"✅ [自备189自愈] 用户 `{u_label}` 账号密码重登成功 (尾号 {sk[-4:]})")
                return sk, ck
        except Exception as e:
            err_msg = str(e)
            is_risk = any(k in err_msg.lower() for k in ("验证码", "上限", "频繁", "锁定", "captcha", "limit"))
            cool_sec = 3600 if is_risk else 300
            _upsert_user_cloud(uid, {"cooldown_until": int(time.time() + cool_sec), "last_error": err_msg[:80]})
            logger.error(f"❌ [自备189自愈失败] 用户 `{u_label}`: {err_msg}")
    return None, None

MY_CLOUD_HTML = """
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>个人 189 网盘自助绑定中心</title>
    <link rel="icon" href="/favicon.ico">
    <link rel="apple-touch-icon" href="/site_logo">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <style>
        body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; background: #0f172a; color: #e2e8f0; margin: 0; min-height: 100vh; display: flex; align-items: center; justify-content: center; padding: 20px; box-sizing: border-box; }
        .card { width: 100%; max-width: 440px; background: #1e293b; border: 1px solid #334155; border-radius: 14px; padding: 26px 22px; box-shadow: 0 20px 40px rgba(0,0,0,0.4); }
        h2 { margin: 0 0 6px; font-size: 1.3rem; color: #f8fafc; text-align: center; }
        .sub { text-align: center; font-size: 12px; color: #94a3b8; margin-bottom: 18px; }
        label { display: block; font-size: 13px; color: #cbd5e1; margin-bottom: 6px; font-weight: 600; }
        input { width: 100%; padding: 11px 12px; margin-bottom: 12px; border-radius: 8px; border: 1px solid #475569; background: #0f172a; color: #f8fafc; font-size: 14px; box-sizing: border-box; }
        input:focus { outline: none; border-color: #38bdf8; }
        button { width: 100%; padding: 11px; border: none; border-radius: 8px; background: #2563eb; color: #fff; font-size: 14px; font-weight: bold; cursor: pointer; margin-top: 4px; }
        button:hover { background: #1d4ed8; }
        button:disabled { background: #475569; cursor: not-allowed; }
        .tabs { display: flex; gap: 8px; margin-bottom: 14px; }
        .tab-btn { flex: 1; background: #0f172a; border: 1px solid #334155; color: #94a3b8; padding: 9px; font-size: 13px; }
        .tab-btn.active { background: #2563eb; border-color: #2563eb; color: #fff; }
        .status-box { background: #0f172a; border: 1px solid #334155; border-radius: 10px; padding: 12px 14px; margin-bottom: 16px; font-size: 13px; line-height: 1.7; }
        .msg { margin-top: 12px; padding: 10px 12px; border-radius: 8px; font-size: 13px; line-height: 1.5; display: none; word-break: break-all; }
        .msg.err { display: block; background: rgba(239,68,68,0.15); border: 1px solid #ef4444; color: #fca5a5; }
        .msg.ok { display: block; background: rgba(16,185,129,0.15); border: 1px solid #10b981; color: #6ee7b7; }
        .tip { font-size: 12px; color: #94a3b8; line-height: 1.6; margin-top: 10px; }
    </style>
</head>
<body>
    <div class="card">
        <h2>☁️ 个人 189 网盘绑定</h2>
        <div class="sub">使用自己的天翼云盘流量流畅观影 · 全程自动配置目录</div>

        {% if not user %}
        <form id="embyLoginForm">
            <label>Emby 用户名</label>
            <input type="text" id="embyUser" placeholder="请输入你的 Emby 用户名" required autocomplete="username">
            <label>Emby 密码</label>
            <input type="password" id="embyPwd" placeholder="请输入你的 Emby 密码" required autocomplete="current-password">
            <button type="submit" id="embyLoginBtn">登录验证身份</button>
        </form>
        <div id="loginMsg" class="msg"></div>
        <script>
            document.getElementById('embyLoginForm').addEventListener('submit', async function(e) {
                e.preventDefault();
                const btn = document.getElementById('embyLoginBtn');
                const box = document.getElementById('loginMsg');
                btn.disabled = true; btn.textContent = '验证中...'; box.className = 'msg';
                try {
                    const r = await fetch('/api/my_cloud/emby_login', {
                        method: 'POST', headers: {'Content-Type': 'application/json'},
                        body: JSON.stringify({username: document.getElementById('embyUser').value.trim(), password: document.getElementById('embyPwd').value})
                    });
                    const d = await r.json();
                    if (r.ok && d.code === 200) { window.location.reload(); }
                    else { box.className = 'msg err'; box.textContent = '❌ ' + (d.msg || '验证失败'); }
                } catch (err) {
                    box.className = 'msg err'; box.textContent = '❌ 网络异常';
                } finally { btn.disabled = false; btn.textContent = '登录验证身份'; }
            });
        </script>
        {% else %}
        <div class="status-box" id="statusBox">加载绑定状态中...</div>

        <div class="tabs">
            <button type="button" class="tab-btn active" id="tabQrBtn" onclick="switchTab('qr')">📱 扫码绑定 (推荐/临时)</button>
            <button type="button" class="tab-btn" id="tabPwdBtn" onclick="switchTab('pwd')">🔑 账密绑定 (长期自动)</button>
        </div>

        <div id="panelQr" style="text-align:center;">
            <button type="button" id="getQrBtn" onclick="startByocQr()" style="background:#0ea5e9;">📲 获取天翼云盘登录二维码</button>
            <img id="byocQrImg" src="" alt="QR" style="width:200px; height:200px; margin:14px auto 8px; border-radius:8px; border:1px solid #334155; display:none;">
            <div id="byocQrStatus" style="font-size:13px; color:#38bdf8; margin-top:8px;"></div>
            <div class="tip" style="text-align:left;">• 无需提供密码，打开手机「天翼云盘 App」扫一扫即可完成绑定。<br>• 若后续宽带换 IP 偶发过期，回到本页重新扫一次（10 秒）即可恢复。</div>
        </div>

        <div id="panelPwd" style="display:none;">
            <form id="pwdBindForm">
                <label>天翼云盘手机号 / 账号</label>
                <input type="text" id="c189User" placeholder="请输入 189 手机号" required>
                <label>天翼云盘密码</label>
                <input type="password" id="c189Pwd" placeholder="请输入密码" required>
                <button type="submit" id="pwdBindBtn" style="background:#10b981;">✅ 验证并绑定 189 账号</button>
            </form>
            <div class="tip">• 凭证失效或宽带换 IP 时服务器会自动续期，省去频繁重扫。<br>• 建议优先使用专门追剧的天翼云小号；若遇验证码风控可切回左侧扫码解除。</div>
        </div>

        <div id="opMsg" class="msg"></div>

        <div style="display:flex; gap:10px; margin-top:16px; border-top:1px dashed #334155; padding-top:14px;">
            <button type="button" onclick="unbindCloud()" style="background:#ef4444; flex:1; padding:9px; font-size:13px;">🗑️ 解绑 189</button>
            <button type="button" onclick="logoutByoc()" style="background:#475569; flex:1; padding:9px; font-size:13px;">退出登录</button>
        </div>

        <script>
            let byocQrTimer = null;
            function switchTab(t) {
                document.getElementById('panelQr').style.display = t === 'qr' ? 'block' : 'none';
                document.getElementById('panelPwd').style.display = t === 'pwd' ? 'block' : 'none';
                document.getElementById('tabQrBtn').className = 'tab-btn' + (t === 'qr' ? ' active' : '');
                document.getElementById('tabPwdBtn').className = 'tab-btn' + (t === 'pwd' ? ' active' : '');
            }
            async function loadStatus() {
                const r = await fetch('/api/my_cloud/status');
                const d = await r.json();
                if (d.code !== 200) return;
                const s = d.data;
                const modeTxt = s.mode === 'byoc' ? '<span style="color:#38bdf8;">☁️ 自备 189 网盘模式</span>' : '<span style="color:#fbbf24;">👑 主服直享模式</span>';
                const bindTxt = s.bound
                    ? `<span style="color:#10b981; font-weight:bold;">✅ 已绑定</span> (${s.auth_type === 'password' ? '账密自动续期' : '扫码登录'} · 尾号 ${s.sk_tail || '****'})<br>通道就绪：${s.has_family ? '家庭云 ✅ + ' : ''}个人云 ${s.has_personal ? '✅' : '⚠️'}`
                    : '<span style="color:#f87171; font-weight:bold;">❌ 未绑定（绑定后方可播放）</span>';
                document.getElementById('statusBox').innerHTML =
                    `当前 Emby 账号：<b>${s.username}</b><br>路由模式：${modeTxt}<br>189 状态：${bindTxt}`;
            }
            function startByocQr() {
                if (byocQrTimer) { clearInterval(byocQrTimer); byocQrTimer = null; }
                const st = document.getElementById('byocQrStatus');
                const img = document.getElementById('byocQrImg');
                st.style.color = '#38bdf8'; st.textContent = '正在获取二维码...'; img.style.display = 'none';
                fetch('/api/my_cloud/qr/start', {method: 'POST'}).then(r => r.json()).then(res => {
                    if (res.code !== 200) { st.style.color = '#f87171'; st.textContent = '❌ ' + (res.msg || '获取失败'); return; }
                    img.src = res.qr_img; img.style.display = 'block';
                    st.textContent = '请打开天翼云盘 App 扫一扫确认登录...';
                    const token = res.token;
                    byocQrTimer = setInterval(() => {
                        fetch('/api/my_cloud/qr/poll', {
                            method: 'POST', headers: {'Content-Type': 'application/json'},
                            body: JSON.stringify({token})
                        }).then(r => r.json()).then(pr => {
                            if (pr.status === 'waiting') { st.style.color = '#38bdf8'; st.textContent = pr.msg; }
                            else if (pr.status === 'scanned') { st.style.color = '#fbbf24'; st.textContent = pr.msg; }
                            else if (pr.status === 'success') {
                                clearInterval(byocQrTimer); byocQrTimer = null;
                                st.style.color = '#10b981'; st.textContent = '✅ ' + pr.msg;
                                img.style.display = 'none';
                                loadStatus();
                            } else {
                                clearInterval(byocQrTimer); byocQrTimer = null;
                                st.style.color = '#f87171'; st.textContent = '❌ ' + (pr.msg || '二维码已失效');
                            }
                        }).catch(() => {});
                    }, 2000);
                });
            }
            document.getElementById('pwdBindForm').addEventListener('submit', async function(e) {
                e.preventDefault();
                const btn = document.getElementById('pwdBindBtn');
                const box = document.getElementById('opMsg');
                btn.disabled = true; btn.textContent = '登录并初始化临时目录中...'; box.className = 'msg';
                try {
                    const r = await fetch('/api/my_cloud/login_pwd', {
                        method: 'POST', headers: {'Content-Type': 'application/json'},
                        body: JSON.stringify({username_189: document.getElementById('c189User').value.trim(), password_189: document.getElementById('c189Pwd').value})
                    });
                    const d = await r.json();
                    if (r.ok && d.code === 200) {
                        box.className = 'msg ok'; box.textContent = '✅ ' + d.msg;
                        document.getElementById('pwdBindForm').reset();
                        loadStatus();
                    } else {
                        box.className = 'msg err'; box.textContent = '❌ ' + (d.msg || '绑定失败');
                    }
                } catch (err) {
                    box.className = 'msg err'; box.textContent = '❌ 请求异常';
                } finally { btn.disabled = false; btn.textContent = '✅ 验证并绑定 189 账号'; }
            });
            async function unbindCloud() {
                if (!confirm('确定解绑你的 189 网盘凭证？')) return;
                const r = await fetch('/api/my_cloud/unbind', {method: 'POST'});
                const d = await r.json();
                const box = document.getElementById('opMsg');
                box.className = d.code === 200 ? 'msg ok' : 'msg err';
                box.textContent = (d.code === 200 ? '✅ ' : '❌ ') + d.msg;
                loadStatus();
            }
            async function logoutByoc() {
                await fetch('/api/my_cloud/logout', {method: 'POST'});
                window.location.reload();
            }
            loadStatus();
        </script>
        {% endif %}
    </div>
</body>
</html>
"""

@app_main.route('/my_cloud', methods=['GET'])
def my_cloud_page():
    user = _parse_byoc_session_cookie()
    return render_template_string(MY_CLOUD_HTML, user=user)

@app_main.route('/api/my_cloud/emby_login', methods=['POST'])
def api_my_cloud_emby_login():
    data = request.json or {}
    username = str(data.get('username', '')).strip()
    password = str(data.get('password', ''))
    if not username:
        return jsonify({"code": 400, "msg": "请输入 Emby 用户名"}), 400
    try:
        headers = {
            "X-Emby-Authorization": 'MediaBrowser Client="CasPlayPortal", Device="Web", DeviceId="casplay-mycloud", Version="1.0.0"',
            "Content-Type": "application/json"
        }
        r = emby_session.post(f"{EMBY_HOST}/emby/Users/AuthenticateByName", json={"Username": username, "Pw": password}, headers=headers, timeout=8)
        if r.status_code != 200:
            return jsonify({"code": 401, "msg": "Emby 用户名或密码错误"}), 401
        res = r.json()
        u = res.get("User") or {}
        uid = str(u.get("Id") or "")
        uname = str(u.get("Name") or username)
        if not uid:
            return jsonify({"code": 500, "msg": "Emby 未返回用户 ID"}), 500
        resp = jsonify({"code": 200, "msg": "验证通过"})
        resp.set_cookie("cas_byoc_user", _make_byoc_session_cookie(uid, uname), max_age=7 * 86400, httponly=True, samesite='Lax')
        return resp
    except Exception as e:
        return jsonify({"code": 500, "msg": f"连接 Emby 验证失败: {e}"}), 500

@app_main.route('/api/my_cloud/logout', methods=['POST'])
def api_my_cloud_logout():
    resp = jsonify({"code": 200, "msg": "已退出"})
    resp.delete_cookie("cas_byoc_user")
    return resp

@app_main.route('/api/my_cloud/status', methods=['GET'])
def api_my_cloud_status():
    user = _parse_byoc_session_cookie()
    if not user:
        return jsonify({"code": 401, "msg": "未登录"}), 401
    rec = _get_user_cloud(user['id']) or {}
    sk = (rec.get('session_key') or '').strip()
    return jsonify({
        "code": 200,
        "data": {
            "id": user['id'],
            "username": user['name'],
            "mode": rec.get('mode', 'main'),
            "bound": bool(sk or rec.get('sson')),
            "auth_type": rec.get('auth_type', 'qr'),
            "sk_tail": sk[-4:] if sk else "",
            "has_personal": bool(rec.get('personal_folder_id')),
            "has_family": bool(rec.get('family_id') and rec.get('family_folder_id'))
        }
    })

@app_main.route('/api/my_cloud/qr/start', methods=['POST'])
def api_my_cloud_qr_start():
    user = _parse_byoc_session_cookie()
    if not user:
        return jsonify({"code": 401, "msg": "请先登录 Emby 账号"}), 401
    try:
        sess = requests.Session()
        sess.headers = {
            'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36',
            'Accept': 'application/json;charset=UTF-8'
        }
        rsp = sess.get('https://cloud.189.cn/api/portal/loginUrl.action?redirectURL=https://cloud.189.cn/web/redirect.html?returnURL=/main.action', timeout=15)
        query = urllib.parse.parse_qs(urllib.parse.urlparse(rsp.url).query)
        lt = query.get('lt', [''])[0]
        req_id = query.get('reqId', [''])[0]
        if not lt or not req_id:
            return jsonify({"code": 500, "msg": "获取天翼登录会话参数失败"}), 500
        conf_headers = {'Origin': 'https://open.e.189.cn', 'Referer': rsp.url or 'https://open.e.189.cn/', 'X-Requested-With': 'XMLHttpRequest', 'lt': lt, 'REQID': req_id}
        conf_res = sess.post('https://open.e.189.cn/api/logbox/oauth2/appConf.do', data={'version': '2.0', 'appKey': 'cloud'}, headers=conf_headers, timeout=15).json()
        conf_data = conf_res.get('data') or {}
        return_url, param_id = conf_data.get('returnUrl', ''), conf_data.get('paramId', '')
        client_type = str(conf_data.get('clientType') or '1')
        if not return_url or not param_id:
            return jsonify({"code": 500, "msg": "获取天翼登录配置失败"}), 500
        uuid_res = sess.post('https://open.e.189.cn/api/logbox/oauth2/getUUID.do', data={'appId': 'cloud'}, headers=conf_headers, timeout=15).json()
        qr_uuid, encry_uuid = uuid_res.get('uuid', ''), uuid_res.get('encryuuid', '')
        encode_uuid = uuid_res.get('encodeuuid', '') or urllib.parse.quote(qr_uuid, safe='')
        if not qr_uuid or not encry_uuid:
            return jsonify({"code": 500, "msg": "获取二维码 UUID 失败"}), 500
        img_url = f"https://open.e.189.cn/api/logbox/oauth2/image.do?reqId={urllib.parse.quote(req_id, safe='')}&uuid={encode_uuid}"
        img_resp = sess.get(img_url, headers={'Referer': rsp.url or 'https://open.e.189.cn/'}, timeout=15)
        if img_resp.status_code != 200 or not img_resp.content:
            return jsonify({"code": 500, "msg": "拉取二维码图片失败"}), 500
        img_b64 = "data:image/png;base64," + base64.b64encode(img_resp.content).decode('utf-8')
        qr_token = str(uuid.uuid4())
        now_ts = time.time()
        with _byoc_qr_lock:
            for k in list(_byoc_qr_sessions.keys()):
                if now_ts - _byoc_qr_sessions[k]['created'] > 300:
                    del _byoc_qr_sessions[k]
            _byoc_qr_sessions[qr_token] = {
                'uid': user['id'], 'uname': user['name'], 'session': sess,
                'referer': rsp.url or 'https://open.e.189.cn/', 'lt': lt, 'req_id': req_id,
                'client_type': client_type, 'return_url': return_url, 'param_id': param_id,
                'uuid': qr_uuid, 'encryuuid': encry_uuid, 'created': now_ts
            }
        return jsonify({"code": 200, "token": qr_token, "qr_img": img_b64}), 200
    except Exception as e:
        return jsonify({"code": 500, "msg": str(e)}), 500

@app_main.route('/api/my_cloud/qr/poll', methods=['POST'])
def api_my_cloud_qr_poll():
    user = _parse_byoc_session_cookie()
    if not user:
        return jsonify({"code": 401, "status": "error", "msg": "登录已过期，请刷新页面"}), 200
    qr_token = str((request.json or {}).get('token', '')).strip()
    with _byoc_qr_lock:
        st = _byoc_qr_sessions.get(qr_token)
    if not st or st['uid'] != user['id']:
        return jsonify({"code": 404, "status": "expired", "msg": "二维码已过期，请重新获取"}), 200
    try:
        sess = st['session']
        poll_headers = {'Origin': 'https://open.e.189.cn', 'Referer': st['referer'], 'X-Requested-With': 'XMLHttpRequest', 'lt': st['lt'], 'REQID': st['req_id']}
        now_ms = str(int(time.time() * 1000))
        poll_data = {
            'appId': 'cloud', 'encryuuid': st['encryuuid'], 'date': time.strftime('%Y-%m-%d%H:%M:%S') + now_ms[-2:],
            'uuid': st['uuid'], 'returnUrl': st['return_url'], 'clientType': st['client_type'],
            'timeStamp': now_ms, 'cb_SaveName': '0', 'isOauth2': 'true', 'state': '', 'paramId': st['param_id']
        }
        res = sess.post('https://open.e.189.cn/api/logbox/oauth2/qrcodeLoginState.do', data=poll_data, headers=poll_headers, timeout=15).json()
        raw_status = res.get('status')
        try: status_code = int(raw_status) if raw_status is not None else None
        except Exception: status_code = raw_status

        if status_code == -106:
            return jsonify({"code": 200, "status": "waiting", "msg": "请打开天翼云盘 App 扫描二维码..."}), 200
        elif status_code == -11002:
            return jsonify({"code": 200, "status": "scanned", "msg": "📱 已扫码，请在手机上点击确认登录..."}), 200
        elif status_code == 0 and res.get('redirectUrl'):
            sess.get(res['redirectUrl'], timeout=15)
            sk = get_session_key_via_api(sess, f"自备[{user['name']}]扫码")
            if not sk:
                return jsonify({"code": 500, "status": "error", "msg": "未提取到 sessionKey，请重试"}), 200
            cookie_map = {}
            sson_val = ""
            for c in sess.cookies:
                if c.name == 'SSON' and c.value:
                    sson_val = c.value
                if 'cloud.189.cn' in (c.domain or '') or c.name not in cookie_map:
                    cookie_map[c.name] = c.value
            cookie_str = "; ".join([f"{k}={v}" for k, v in cookie_map.items()])
            per_fd, fam_id, fam_fd = setup_byoc_189_folders(sk, cookie_str)
            cur_rec = _get_user_cloud(user['id']) or {}
            _upsert_user_cloud(user['id'], {
                "username": user['name'],
                "mode": cur_rec.get("mode", "byoc"),
                "auth_type": "qr",
                "session_key": sk,
                "cookie": cookie_str,
                "sson": sson_val,
                "personal_folder_id": per_fd,
                "family_id": fam_id,
                "family_folder_id": fam_fd,
                "cooldown_until": 0,
                "updated_at": int(time.time())
            })
            with _byoc_qr_lock:
                _byoc_qr_sessions.pop(qr_token, None)
            logger.info(f"✅ [自备189绑定] 用户 `{user['name']}` 扫码绑定成功 (尾号 {sk[-4:]} | 家庭云: {'有' if fam_fd else '无'})")
            return jsonify({"code": 200, "status": "success", "msg": f"绑定成功 (尾号 {sk[-4:]})！现在可以回 Emby 畅看啦！"}), 200
        else:
            with _byoc_qr_lock:
                _byoc_qr_sessions.pop(qr_token, None)
            return jsonify({"code": 200, "status": "expired", "msg": "二维码已失效，请重新获取"}), 200
    except Exception as e:
        return jsonify({"code": 500, "status": "error", "msg": str(e)}), 200

@app_main.route('/api/my_cloud/login_pwd', methods=['POST'])
def api_my_cloud_login_pwd():
    user = _parse_byoc_session_cookie()
    if not user:
        return jsonify({"code": 401, "msg": "请先登录 Emby 账号"}), 401
    data = request.json or {}
    u189 = str(data.get('username_189', '')).strip()
    p189 = str(data.get('password_189', '')).strip()
    if not u189 or not p189:
        return jsonify({"code": 400, "msg": "请填写完整的 189 账号和密码"}), 400
    try:
        auth = Cloud189AuthEngine()
        sk, cookie_str = auth.do_login_and_get_key(u189, p189, f"自备[{user['name']}]账密")
        sson_val = getattr(auth, 'last_sson', '')
        per_fd, fam_id, fam_fd = setup_byoc_189_folders(sk, cookie_str)
        cur_rec = _get_user_cloud(user['id']) or {}
        _upsert_user_cloud(user['id'], {
            "username": user['name'],
            "mode": cur_rec.get("mode", "byoc"),
            "auth_type": "password",
            "username_189": u189,
            "password_189": p189,
            "session_key": sk,
            "cookie": cookie_str,
            "sson": sson_val,
            "personal_folder_id": per_fd,
            "family_id": fam_id,
            "family_folder_id": fam_fd,
            "cooldown_until": 0,
            "updated_at": int(time.time())
        })
        logger.info(f"✅ [自备189绑定] 用户 `{user['name']}` 账密绑定成功 (尾号 {sk[-4:]} | 家庭云: {'有' if fam_fd else '无'})")
        return jsonify({"code": 200, "msg": f"绑定成功 (尾号 {sk[-4:]})！已开启自动续期保护。"}), 200
    except Exception as e:
        return jsonify({"code": 400, "msg": f"189 登录失败：{e}（如遇验证码请切回扫码绑定）"}), 400

@app_main.route('/api/my_cloud/unbind', methods=['POST'])
def api_my_cloud_unbind():
    user = _parse_byoc_session_cookie()
    if not user:
        return jsonify({"code": 401, "msg": "请先登录"}), 401
    _upsert_user_cloud(user['id'], {
        "username": user['name'],
        "session_key": "", "cookie": "", "sson": "",
        "username_189": "", "password_189": "",
        "personal_folder_id": "", "family_id": "", "family_folder_id": "",
        "updated_at": int(time.time())
    })
    logger.info(f"[自备189解绑] 用户 `{user['name']}` 已主动解绑个人 189 凭证")
    return jsonify({"code": 200, "msg": "已清除你的 189 网盘凭证"}), 200

# ---------- 后台管理：Emby 用户与网盘路由管理 API ----------
@app_main.route('/api/emby_users', methods=['GET'])
def api_admin_list_emby_users():
    try:
        users = _emby_admin_request("GET", "/emby/Users").json()
    except Exception as e:
        return jsonify({"code": 500, "msg": f"连接 Emby 失败: {e}"}), 500
    with user_cloud_lock:
        clouds = _load_user_clouds()
    out = []
    for u in users:
        uid = str(u.get("Id") or "")
        pol = u.get("Policy") or {}
        rec = clouds.get(uid) or {}
        sk = (rec.get("session_key") or "").strip()
        is_adm = bool(pol.get("IsAdministrator"))
        out.append({
            "id": uid,
            "name": str(u.get("Name") or ""),
            "is_admin": is_adm,
            "is_disabled": bool(pol.get("IsDisabled")),
            "mode": "main" if is_adm else rec.get("mode", "main"),
            "bound": bool(sk or rec.get("sson")),
            "auth_type": rec.get("auth_type", ""),
            "sk_tail": sk[-4:] if sk else "",
            "has_family": bool(rec.get("family_id") and rec.get("family_folder_id")),
            "has_personal": bool(rec.get("personal_folder_id")),
            "updated_at": rec.get("updated_at", 0)
        })
    out.sort(key=lambda x: (0 if x["is_admin"] else 1, 0 if x["mode"] == "byoc" else 1, x["name"].lower()))
    return jsonify({"code": 200, "data": out})

@app_main.route('/api/emby_users/set_mode', methods=['POST'])
def api_admin_set_user_mode():
    data = request.json or {}
    uid = str(data.get("id", "")).strip()
    uname = str(data.get("name", "")).strip()
    mode = str(data.get("mode", "main")).strip().lower()
    if not uid or mode not in ("main", "byoc"):
        return jsonify({"code": 400, "msg": "参数无效"}), 400
    _upsert_user_cloud(uid, {"username": uname, "mode": mode})
    logger.info(f"[用户管理] 已将 Emby 用户 `{uname or uid}` 切换为 {'☁️ 自备189模式' if mode == 'byoc' else '👑 主服直享模式'}")
    return jsonify({"code": 200, "msg": "模式已更新"})

@app_main.route('/api/emby_users/unbind', methods=['POST'])
def api_admin_unbind_user():
    data = request.json or {}
    uid = str(data.get("id", "")).strip()
    uname = str(data.get("name", "")).strip()
    if not uid:
        return jsonify({"code": 400, "msg": "缺少用户 ID"}), 400
    _upsert_user_cloud(uid, {
        "username": uname, "session_key": "", "cookie": "", "sson": "",
        "username_189": "", "password_189": "",
        "personal_folder_id": "", "family_id": "", "family_folder_id": "",
        "updated_at": int(time.time())
    })
    logger.info(f"[用户管理] 管理员已解绑用户 `{uname or uid}` 的 189 凭证")
    return jsonify({"code": 200, "msg": "已解绑该用户 189 凭证"})

@app_main.route('/api/emby_users/refresh', methods=['POST'])
def api_admin_refresh_user():
    data = request.json or {}
    uid = str(data.get("id", "")).strip()
    if not uid:
        return jsonify({"code": 400, "msg": "缺少用户 ID"}), 400
    sk, ck = _refresh_byoc_user_189(uid, force_relogin=False)
    rec = _get_user_cloud(uid) or {}
    if not sk:
        # 若原凭证本身仍有效（Cookie续期返回了相同sk），直接复用现有凭证并补探家庭云目录
        cur_sk = (rec.get('session_key') or '').strip()
        cur_ck = (rec.get('cookie') or '').strip()
        if cur_sk and cur_ck:
            v_sk, v_ck = validate_189_cookie_and_get_sk(cur_ck, f"自备[{rec.get('username', uid[:8])}]复检")
            if v_sk:
                sk, ck = v_sk, v_ck
    if sk:
        patch = {"session_key": sk, "updated_at": int(time.time())}
        if ck:
            patch["cookie"] = ck
        if not (rec.get('family_id') and rec.get('family_folder_id')) or not rec.get('personal_folder_id'):
            p_fd, f_id, f_fd = setup_byoc_189_folders(sk, ck or rec.get('cookie', ''))
            if p_fd: patch["personal_folder_id"] = p_fd
            if f_id and f_fd:
                patch["family_id"] = f_id
                patch["family_folder_id"] = f_fd
        updated_rec = _upsert_user_cloud(uid, patch)
        fam_ok = bool(updated_rec.get('family_id') and updated_rec.get('family_folder_id'))
        return jsonify({"code": 200, "msg": f"刷新成功 (尾号 {sk[-4:]} | 家庭云: {'✅已就绪' if fam_ok else '❌未发现'})"})
    return jsonify({"code": 500, "msg": "刷新失败（该用户可能需重新扫码或处于冷却中）"}), 500

@app_main.route('/api/emby_users/toggle_disable', methods=['POST'])
def api_admin_toggle_disable():
    data = request.json or {}
    uid = str(data.get("id", "")).strip()
    disable = bool(data.get("disable", True))
    if not uid:
        return jsonify({"code": 400, "msg": "缺少用户 ID"}), 400
    try:
        u = _emby_admin_request("GET", f"/emby/Users/{uid}").json()
        pol = dict(u.get("Policy") or {})
        if pol.get("IsAdministrator"):
            return jsonify({"code": 400, "msg": "不能禁用管理员账号"}), 400
        pol["IsDisabled"] = disable
        _emby_admin_request("POST", f"/emby/Users/{uid}/Policy", pol)
        logger.info(f"[用户管理] 已{'禁用' if disable else '启用'} Emby 用户 `{u.get('Name', uid)}`")
        return jsonify({"code": 200, "msg": f"已{'禁用' if disable else '启用'}该账号"})
    except Exception as e:
        return jsonify({"code": 500, "msg": str(e)}), 500

# ==========================================
# 🔐 后台网页密码锁（内网免密 + 外网 30 天免重登，兼容套壳 App）
# ==========================================
ADMIN_PASSWORD = "xxsky1127"  # 👈 改这里！留空 "" 则关闭密码锁
admin_login_fails = {}

def _admin_cookie_token():
    return hmac.new(ADMIN_PASSWORD.encode('utf-8'), b'casplay_admin_v10_lock', hashlib.sha256).hexdigest()

def _is_lan_admin_request():
    if request.headers.get('CF-Connecting-IP'):
        return False
    host_only = request.host.split(':')[0].lower()
    lan_re = r'^(?:192\.168\.|10\.|172\.(?:1[6-9]|2[0-9]|3[0-1])\.|127\.0\.0\.1$|localhost$)'
    if not re.match(lan_re, host_only):
        return False
    xff = (request.headers.get('X-Forwarded-For') or '').split(',')[0].strip()
    ip = (xff or (request.remote_addr or '')).lower()
    if ip.startswith('::ffff:'):
        ip = ip[7:]
    return bool(re.match(lan_re, ip))

def _is_admin_authed():
    if not ADMIN_PASSWORD:
        return True
    if _is_lan_admin_request():
        return True
    cookie_val = request.cookies.get('cas_admin_auth', '')
    return bool(cookie_val) and hmac.compare_digest(cookie_val, _admin_cookie_token())

ADMIN_LOGIN_HTML = """
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>后台安全验证</title>
    <link rel="icon" href="/favicon.ico">
    <link rel="apple-touch-icon" href="/site_logo">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <style>
        body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; background: #0f172a; color: #e2e8f0; margin: 0; min-height: 100vh; display: flex; align-items: center; justify-content: center; padding: 20px; box-sizing: border-box; }
        .box { width: 100%; max-width: 340px; background: #1e293b; border: 1px solid #334155; border-radius: 14px; padding: 26px 22px; box-shadow: 0 18px 36px rgba(0,0,0,0.4); }
        h2 { margin: 0 0 6px; font-size: 1.25rem; text-align: center; color: #f8fafc; }
        .sub { text-align: center; font-size: 12px; color: #94a3b8; margin-bottom: 20px; }
        input { width: 100%; padding: 11px 12px; margin-bottom: 14px; border-radius: 8px; border: 1px solid #475569; background: #0f172a; color: #f8fafc; font-size: 15px; box-sizing: border-box; }
        input:focus { outline: none; border-color: #38bdf8; }
        button { width: 100%; padding: 11px; border: none; border-radius: 8px; background: #2563eb; color: #fff; font-size: 15px; font-weight: bold; cursor: pointer; }
        .err { margin-top: 12px; padding: 10px; border-radius: 8px; background: rgba(239,68,68,0.16); border: 1px solid #ef4444; color: #fca5a5; font-size: 13px; text-align: center; }
    </style>
</head>
<body>
    <div class="box">
        <h2>🔐 追剧管家后台</h2>
        <div class="sub">外网访问需验证密码（30 天内免重复输入）</div>
        <form method="POST" action="/admin/login">
            <input type="password" name="password" placeholder="请输入管理员密码" required autofocus>
            <button type="submit">进入控制台</button>
        </form>
        {% if err %}<div class="err">{{ err }}</div>{% endif %}
    </div>
</body>
</html>
"""

@app_main.before_request
def _protect_admin_routes():
    p = request.path
    protected_prefixes = (
        '/admin',
        '/api/invites',
        '/api/clear_all',
        '/api/clear_139',
        '/api/checkin_139',
        '/api/139_refresh_native',
        '/api/189_qr',
        '/api/189_cookie',
        '/api/sync',
        '/api/sync_local',
        '/api/health189',
        '/api/emby_users',
        '/api/pool',
        '/api/redo',
    )
    if not any(p == pref or p.startswith(pref + '/') for pref in protected_prefixes):
        return None
    if p in ('/admin/login', '/admin/logout'):
        return None
    if _is_admin_authed():
        return None
    if p.startswith('/api/') or p.startswith('/admin/logs'):
        return jsonify({"code": 401, "msg": "未登录后台"}), 401
    return redirect('/admin/login')

@app_main.route('/admin/login', methods=['GET', 'POST'])
def admin_login():
    if _is_admin_authed():
        return redirect('/admin')
    if request.method == 'GET':
        return render_template_string(ADMIN_LOGIN_HTML, err='')

    ip = (request.headers.get('X-Forwarded-For') or request.remote_addr or '').split(',')[0].strip()
    now = time.time()
    fails = [t for t in admin_login_fails.get(ip, []) if now - t < 600]
    if len(fails) >= 5:
        return render_template_string(ADMIN_LOGIN_HTML, err='输错次数过多，请 10 分钟后再试'), 429

    pwd = request.form.get('password', '')
    if hmac.compare_digest(pwd, ADMIN_PASSWORD):
        admin_login_fails.pop(ip, None)
        resp = app_main.make_response(redirect('/admin'))
        resp.set_cookie(
            'cas_admin_auth',
            _admin_cookie_token(),
            max_age=30 * 86400,
            httponly=True,
            samesite='Lax'
        )
        return resp

    fails.append(now)
    admin_login_fails[ip] = fails
    return render_template_string(ADMIN_LOGIN_HTML, err='密码错误'), 401

@app_main.route('/admin/logout')
def admin_logout():
    resp = app_main.make_response(redirect('/admin/login'))
    resp.delete_cookie('cas_admin_auth')
    return resp

def run_main(): app_main.run(host='0.0.0.0', port=5000, use_reloader=False)
def run_302(): app_302.run(host='0.0.0.0', port=5001, use_reloader=False)

def keep_alive_worker():
    time.sleep(60) 
    while True:
        try:
            cfg = read_config()
            has_checked = False
            
            for i, acc in enumerate(cfg.get('accounts', [])):
                fam_id, fold_id = acc.get('family_id'), acc.get('family_folder_id')
                per_id = acc.get('personal_folder_id')
                sk, cookie = acc.get('session_key'), acc.get('cookie')
                
                if not (sk or cookie or (acc.get('username') and acc.get('password')) or i == 3): continue
                
                if not has_checked:
                    logger.info("📡 [巡逻雷达] 正在对矩阵卡槽进行后台健康体检...")
                    has_checked = True
                
                is_alive = True
                ip_mismatch = False
                if (fam_id and fold_id and not sk) or (per_id and not cookie) or (i == 3 and not sk):
                    is_alive = False
                
                if is_alive and fam_id and fold_id and sk:
                    try: family_client.get_family_items(fam_id, fold_id, sk)
                    except Exception as e:
                        if is_189_auth_error(e):
                            logger.warning(f"⚠️ [巡逻细节] 卡槽 {i+1}(家庭云) 体检报错: {e}")
                            if is_189_ip_mismatch_error(e): ip_mismatch = True
                            is_alive = False 
                
                if is_alive and per_id and sk and cookie:
                    try: personal_client.get_personal_items(per_id, cookie)
                    except Exception as e:
                        if is_189_auth_error(e):
                            logger.warning(f"⚠️ [巡逻细节] 卡槽 {i+1}(个人云) 体检报错: {e}")
                            if is_189_ip_mismatch_error(e): ip_mismatch = True
                            is_alive = False
                
                if not is_alive: 
                    logger.warning(f"⚠️ [巡逻预警] 发现卡槽 {i+1} 凭证异常或为空，立即激活自愈程序！")
                    refresh_account_logic(i, cfg, force_relogin=ip_mismatch)
                
                time.sleep(random.randint(5, 10))
            
            # 同步巡逻保活「自备 189 网盘」用户凭证，减少闲置过期与换 IP 断连
            with user_cloud_lock:
                byoc_snapshot = {k: dict(v) for k, v in _load_user_clouds().items() if isinstance(v, dict) and v.get('mode') == 'byoc'}
            for b_uid, b_rec in byoc_snapshot.items():
                b_sk = (b_rec.get('session_key') or '').strip()
                b_ck = (b_rec.get('cookie') or '').strip()
                b_fam, b_ffd, b_pfd = b_rec.get('family_id'), b_rec.get('family_folder_id'), b_rec.get('personal_folder_id')
                if not (b_sk or b_rec.get('sson') or (b_rec.get('username_189') and b_rec.get('password_189'))):
                    continue
                b_alive = bool(b_sk and b_ck)
                b_ip_mis = False
                if b_alive and b_fam and b_ffd:
                    try: family_client.get_family_items(b_fam, b_ffd, b_sk)
                    except Exception as be:
                        if is_189_auth_error(be):
                            b_alive = False
                            if is_189_ip_mismatch_error(be): b_ip_mis = True
                if b_alive and b_pfd:
                    try: personal_client.get_personal_items(b_pfd, b_ck)
                    except Exception as be:
                        if is_189_auth_error(be):
                            b_alive = False
                            if is_189_ip_mismatch_error(be): b_ip_mis = True
                if not b_alive:
                    _refresh_byoc_user_189(b_uid, force_relogin=b_ip_mis)
                time.sleep(random.randint(3, 6))

            # 同步巡逻保活 139 移动云盘双槽凭证（剩 <15 天自动 authTokenRefresh.do 无感续命）
            try:
                cloud139_native.proactive_keepalive_all()
            except Exception as e139_ka:
                logger.warning(f"⚠️ [139巡逻异常]: {e139_ka}")

            if has_checked:
                logger.info("✅ [巡逻完毕] 本轮健康体检结束，所有卡槽运转正常。")
                
        except Exception as e: 
            logger.error(f"❌ [巡逻异常]: {e}")
            
        time.sleep(3600) 


# ==========================================
# 🌐 共享 CAS 片池中心引擎 (主服统一推拉 · 全库去重 · 独立隔离)
# ==========================================
POOL_LEGACY_LEDGER_FILE = os.path.join(DB_DIR, "pool_pushed_sha256.json")
POOL_DB_FILE = os.path.join(DB_DIR, "pool_ledger.db")
pool_push_lock = threading.Lock()
pool_pull_lock = threading.Lock()
pool_db_lock = threading.Lock()
POOL_MD5_RE = re.compile(r"^[0-9a-f]{32}$")

def _pool_headers(cfg):
    return {
        "Authorization": f"Bearer {(cfg.get('pool_api_key') or '').strip()}",
        "Content-Type": "application/json",
    }

def _pool_proxies(cfg):
    p = (cfg.get("pool_proxy") or "").strip()
    if p:
        return {"http": p, "https": p}
    return {"http": None, "https": None}

def _get_pool_db():
    conn = sqlite3.connect(POOL_DB_FILE, timeout=60.0)
    conn.execute("PRAGMA journal_mode=WAL")
    conn.execute("PRAGMA synchronous=NORMAL")
    conn.execute("""
        CREATE TABLE IF NOT EXISTS pushed_cas (
            sha256 TEXT PRIMARY KEY,
            filename TEXT DEFAULT '',
            created_at INTEGER DEFAULT 0
        )
    """)
    conn.execute("""
        CREATE TABLE IF NOT EXISTS local_cas_cache (
            file_path TEXT PRIMARY KEY,
            mtime REAL NOT NULL,
            file_size INTEGER NOT NULL,
            md5 TEXT DEFAULT '',
            slice_md5 TEXT DEFAULT ''
        )
    """)
    conn.execute("""
        CREATE TABLE IF NOT EXISTS pulled_entries (
            entry_id INTEGER PRIMARY KEY,
            cas_path TEXT DEFAULT '',
            md5 TEXT DEFAULT '',
            slice_md5 TEXT DEFAULT '',
            pulled_at INTEGER DEFAULT 0
        )
    """)
    # 兼容旧版数据库：若 pulled_entries 缺少 md5 / slice_md5 字段则自动平滑补齐
    _pe_cols = {row[1] for row in conn.execute("PRAGMA table_info(pulled_entries)")}
    if "md5" not in _pe_cols:
        conn.execute("ALTER TABLE pulled_entries ADD COLUMN md5 TEXT DEFAULT ''")
    if "slice_md5" not in _pe_cols:
        conn.execute("ALTER TABLE pulled_entries ADD COLUMN slice_md5 TEXT DEFAULT ''")
    # 自动将旧版 pool_pushed_sha256.json 无缝迁移进 SQLite 并清理旧文件
    if os.path.exists(POOL_LEGACY_LEDGER_FILE):
        try:
            with open(POOL_LEGACY_LEDGER_FILE, "r", encoding="utf-8") as f:
                old_list = json.load(f)
            if isinstance(old_list, list) and old_list:
                now_ts = int(time.time())
                conn.executemany(
                    "INSERT OR IGNORE INTO pushed_cas (sha256, filename, created_at) VALUES (?, '', ?)",
                    [(str(s), now_ts) for s in old_list if s]
                )
                conn.commit()
            os.remove(POOL_LEGACY_LEDGER_FILE)
            logger.info("♻️ [片池账本] 旧版 pool_pushed_sha256.json 已自动升级迁移至 SQLite (db/pool_ledger.db)！")
        except Exception as e:
            logger.warning(f"⚠️ [片池账本] 旧 JSON 迁移跳过: {e}")
    return conn

def _pool_has_pushed(conn, sha_hex):
    row = conn.execute("SELECT 1 FROM pushed_cas WHERE sha256 = ? LIMIT 1", (sha_hex,)).fetchone()
    return row is not None

def _pool_mark_pushed_batch(conn, rows):
    """rows: [(sha256, filename, created_at), ...]"""
    if not rows:
        return
    conn.executemany(
        "INSERT OR IGNORE INTO pushed_cas (sha256, filename, created_at) VALUES (?, ?, ?)",
        rows
    )
    conn.commit()

def _normalize_cas_b64_text(raw_text):
    """确保待推 .cas 为单行无换行 Base64，兼容已是 Base64 与明文 JSON，不重 dump 破坏 sha256 幂等键。"""
    raw_bytes = str(raw_text or "").strip().encode("utf-8")
    compact = b"".join(raw_bytes.split())
    try:
        decoded = base64.b64decode(compact, validate=True)
        obj = json.loads(decoded.decode("utf-8"))
        if isinstance(obj, dict) and obj.get("name") and obj.get("md5"):
            b64_str = compact.decode("ascii")
            if len(b64_str) <= 8192:
                return b64_str
            raise ValueError(f"cas 体积超 8KB 限制 ({len(b64_str)} chars)")
    except ValueError:
        raise
    except Exception:
        pass

    obj = json.loads(raw_bytes.decode("utf-8"))
    if isinstance(obj, dict) and obj.get("name") and obj.get("md5"):
        b64_str = base64.b64encode(raw_bytes).decode("ascii")
        if len(b64_str) <= 8192:
            return b64_str
        raise ValueError(f"cas 体积超 8KB 限制 ({len(b64_str)} chars)")
    raise ValueError("无效的 .cas 内容（缺少 name 或 md5）")

def _pick_pool_version_tag(item):
    """严格按 DV > HDR > HQ > HFR 优先级只取 1 个；普码/SDR 返回空字符串。"""
    hdr_val = str(item.get("hdr") or "").strip().lower()
    qual_val = str(item.get("quality") or "").strip().lower()
    var_val = str(item.get("variant") or "").strip().lower()
    fname_val = str(item.get("cas_filename") or "").strip().lower()
    combined = f" {hdr_val} {qual_val} {var_val} {fname_val} "

    if hdr_val in ("dv", "dovi") or re.search(r"(?<![a-z0-9])(dv|dovi|dolby[\s._-]*vision)(?![a-z0-9])", combined):
        return "DV"
    if "hdr" in hdr_val or re.search(r"(?<![a-z0-9])(hdr10\+|hdr10|hdrvivid|hdr)(?![a-z0-9])", combined):
        return "HDR"
    if qual_val in ("hq", "hhq") or re.search(r"(?<![a-z0-9])(hhq|hq)(?![a-z0-9])", combined):
        return "HQ"
    if re.search(r"(?<![a-z0-9])(hfr|60fps|120fps)(?![a-z0-9])", combined):
        return "HFR"
    return ""

def _sanitize_pool_path_seg(name):
    return re.sub(r'[\\/:*?"<>|]', " ", str(name or "Unknown")).strip()

def _extract_189_pair_from_file(fpath):
    """静默从 .cas 或 .strm 文件中提取严格小写 (md5, slice_md5)；缺 sliceMd5 直接跳过不顶替。"""
    try:
        with open(fpath, "r", encoding="utf-8", errors="ignore") as f:
            content = f.read().strip()
        if not content:
            return "", ""

        if fpath.lower().endswith(".strm"):
            parsed = urllib.parse.urlparse(content)
            qs = urllib.parse.parse_qs(parsed.query)
            cas_list = qs.get("cas")
            if not cas_list or not cas_list[0].strip():
                return "", ""
            cas_str = cas_list[0].strip()
        else:
            cas_str = content

        cas_str = urllib.parse.unquote(cas_str).strip().lstrip("\ufeff")
        if not cas_str or cas_str.startswith("<"):
            return "", ""

        obj = None
        try:
            obj = json.loads(cas_str)
        except Exception:
            cas_b64 = cas_str.replace(" ", "+").replace("-", "+").replace("_", "/")
            cas_b64 = re.sub(r"[^A-Za-z0-9+/=]", "", cas_b64).rstrip("=")
            cas_b64 += "=" * ((4 - len(cas_b64) % 4) % 4)
            obj = json.loads(base64.b64decode(cas_b64).decode("utf-8"))

        if not isinstance(obj, dict):
            return "", ""

        m_cand = str(obj.get("md5") or obj.get("fileMd5") or obj.get("fileMD5") or "").strip().lower()
        raw_slice = obj.get("sliceMd5") or obj.get("slice_md5") or obj.get("sliceMD5")
        if not raw_slice:
            return "", ""  # 本地缺分片摘要直接跳过，绝不拿 md5 顶替
        s_cand = str(raw_slice).strip().lower()
        if POOL_MD5_RE.match(m_cand) and POOL_MD5_RE.match(s_cand):
            return m_cand, s_cand
    except Exception:
        pass
    return "", ""

def _get_pool_isolated_dirs(cfg):
    pool_cas_raw = (cfg.get("pool_cas_dir") or "").strip()
    pool_strm_raw = (cfg.get("pool_strm_dir") or "").strip()
    pool_cas_rp = os.path.realpath(pool_cas_raw) if (pool_cas_raw and os.path.isdir(pool_cas_raw)) else ""
    pool_strm_rp = os.path.realpath(pool_strm_raw) if (pool_strm_raw and os.path.isdir(pool_strm_raw)) else ""
    return pool_cas_rp, pool_strm_rp

def _get_main_189_scan_specs(cfg):
    """获取主库需要参与 MD5 对账的所有目录（含本地 .cas 与主库 .strm），严格排除片池独立目录。"""
    pool_cas_rp, pool_strm_rp = _get_pool_isolated_dirs(cfg)
    pool_roots = [p for p in (pool_cas_rp, pool_strm_rp) if p]

    raw_specs = [
        ((cfg.get("local_cas_source_dir") or "").strip(), (".cas",)),
        ("/storage/emulated/0/Download/189cas", (".cas",)),
        ((cfg.get("local_strm_dir") or "").strip(), (".strm",)),
        ((cfg.get("local_strm_dir_native") or "").strip(), (".strm",)),
    ]
    specs = []
    seen = set()
    for d, exts in raw_specs:
        if not d or not os.path.isdir(d):
            continue
        rp = os.path.realpath(d)
        if any(_is_path_within(rp, pr) for pr in pool_roots):
            continue
        key = (rp, exts)
        if key not in seen:
            seen.add(key)
            specs.append(key)
    return specs

def _scan_189_pairs_cached(scan_specs, prune_stale=False):
    """基于 SQLite 增量缓存扫描指定目录列表中的 .cas / .strm 特征码。"""
    with pool_db_lock:
        conn = _get_pool_db()
        try:
            cached_map = {}
            for fp, mt, sz, m5, sm5 in conn.execute("SELECT file_path, mtime, file_size, md5, slice_md5 FROM local_cas_cache"):
                cached_map[fp] = (mt, sz, m5, sm5)

            pairs = set()
            seen_paths = set()
            to_upsert = []
            hit_cnt = 0
            parse_cnt = 0

            for root_dir, exts in scan_specs:
                for cur_root, _, files in os.walk(root_dir):
                    for fn in files:
                        low_fn = fn.lower()
                        if not any(low_fn.endswith(e) for e in exts):
                            continue
                        fpath = os.path.join(cur_root, fn)
                        seen_paths.add(fpath)
                        try:
                            st = os.stat(fpath)
                            mtime, fsize = st.st_mtime, st.st_size
                        except Exception:
                            continue

                        rec = cached_map.get(fpath)
                        if rec and rec[0] == mtime and rec[1] == fsize:
                            hit_cnt += 1
                            if rec[2] and rec[3]:
                                pairs.add((rec[2], rec[3]))
                            continue

                        parse_cnt += 1
                        md5_val, slice_val = _extract_189_pair_from_file(fpath)
                        if md5_val and slice_val:
                            pairs.add((md5_val, slice_val))
                        to_upsert.append((fpath, mtime, fsize, md5_val, slice_val))

            stale_paths = [(fp,) for fp in cached_map.keys() if fp not in seen_paths] if prune_stale else []
            if to_upsert:
                conn.executemany(
                    "INSERT OR REPLACE INTO local_cas_cache (file_path, mtime, file_size, md5, slice_md5) VALUES (?, ?, ?, ?, ?)",
                    to_upsert
                )
            if stale_paths:
                conn.executemany("DELETE FROM local_cas_cache WHERE file_path = ?", stale_paths)
            if to_upsert or stale_paths:
                conn.commit()
            logger.info(f"⚡ [片池缓存] SQLite 增量命中: {hit_cnt} 条 | 新增解析: {parse_cnt} 条 | 清理失效记录: {len(stale_paths)} 条")
        finally:
            conn.close()
    return pairs, [d for d, _ in scan_specs]

def _scan_all_local_189_cas_pairs(cfg):
    """扫描主库(.cas + .strm) + 片池独立目录(.cas + .strm)，收集全部本地已有 (md5, slice_md5) 小写二元组。"""
    scan_specs = list(_get_main_189_scan_specs(cfg))
    pool_cas_rp, pool_strm_rp = _get_pool_isolated_dirs(cfg)
    if pool_cas_rp and (pool_cas_rp, (".cas",)) not in scan_specs:
        scan_specs.append((pool_cas_rp, (".cas",)))
    if pool_strm_rp and (pool_strm_rp, (".strm",)) not in scan_specs:
        scan_specs.append((pool_strm_rp, (".strm",)))
    return _scan_189_pairs_cached(scan_specs, prune_stale=True)

def pool_push_entries_central(items, source_node="分机", allow_when_disabled=False):
    """主服集中推送：统一账本去重 + 串行排队限流，彻底解决多机并发撞 429 与账本割裂。"""
    cfg = read_config()
    summary = {"accepted": 0, "duplicated": 0, "staged": 0, "failed": 0, "skipped_local": 0}
    if not allow_when_disabled and str(cfg.get("pool_enabled", "false")).lower() != "true":
        return summary, "主服未启用共享片池开关"
    api_key = (cfg.get("pool_api_key") or "").strip()
    base_url = normalize_pool_base_url(cfg.get("pool_base_url"))
    if not api_key:
        return summary, "主服未配置片池 API Key"

    with pool_push_lock:
        with pool_db_lock:
            conn_push = _get_pool_db()
            existing_pushed = {row[0] for row in conn_push.execute("SELECT sha256 FROM pushed_cas")}
            conn_push.close()
        prepared = []

        for it in (items or []):
            fname = os.path.basename(str(it.get("filename") or "").strip())
            b64_raw = it.get("base64")
            if not b64_raw and it.get("cas_path") and os.path.isfile(it["cas_path"]):
                try:
                    with open(it["cas_path"], "r", encoding="utf-8", errors="ignore") as f:
                        b64_raw = f.read()
                    if not fname:
                        fname = os.path.basename(it["cas_path"])
                except Exception as e:
                    logger.warning(f"⚠️ [片池收件] 读取 `{it.get('cas_path')}` 失败: {e}")
                    summary["failed"] += 1
                    continue

            if not b64_raw or not fname:
                summary["failed"] += 1
                continue

            try:
                b64_str = _normalize_cas_b64_text(b64_raw)
            except Exception as e:
                logger.warning(f"⚠️ [片池收件] 校验 `{fname}` 失败: {e}")
                summary["failed"] += 1
                continue

            b64_sha = hashlib.sha256(b64_str.encode("utf-8")).hexdigest()
            if b64_sha in existing_pushed:
                summary["skipped_local"] += 1
                continue

            hint = {}
            raw_hint = it.get("hint") if isinstance(it.get("hint"), dict) else it
            if raw_hint.get("title"):
                hint["title"] = str(raw_hint["title"]).strip()[:200]
            if raw_hint.get("media_type") in ("tv", "movie"):
                hint["media_type"] = raw_hint["media_type"]
            try:
                y = int(raw_hint.get("year") or 0)
                if 1888 <= y <= 2100:
                    hint["year"] = y
            except Exception:
                pass
            if hint.get("media_type") == "tv":
                if raw_hint.get("season") is not None:
                    hint["season"] = max(0, min(100, int(raw_hint["season"])))
                if raw_hint.get("episode") is not None:
                    hint["episode"] = max(0, min(2000, int(raw_hint["episode"])))

            entry = {
                "base64": b64_str,
                "filename": fname,
                "is_remux": bool(it.get("is_remux", False)),
            }
            if hint:
                entry["hint"] = hint
            prepared.append((b64_sha, entry))

        if not prepared:
            if summary["skipped_local"] > 0:
                logger.info(f"⏭️ [片池推送] 来自 {source_node} 的 {summary['skipped_local']} 条均在主服已推账本中，自动跳过。")
            return summary, "OK"

        headers = _pool_headers(cfg)
        proxies = _pool_proxies(cfg)
        batch_size = 150

        for i in range(0, len(prepared), batch_size):
            chunk = prepared[i:i + batch_size]
            batch_id = f"cas-{int(time.time())}-{i // batch_size}"[:32]
            payload = {"batch_id": batch_id, "entries": [x[1] for x in chunk]}

            resp_data = None
            for attempt in range(5):
                try:
                    r = requests.post(
                        f"{base_url}/sync/entries",
                        json=payload,
                        headers=headers,
                        proxies=proxies,
                        timeout=60,
                    )
                    if r.status_code == 429:
                        wait_s = min(60, 2 ** (attempt + 1))
                        logger.warning(f"⏳ [片池限流] 触发 429，等待 {wait_s}s 后重发同一批 ({batch_id})...")
                        time.sleep(wait_s)
                        continue
                    r.raise_for_status()
                    resp_data = r.json()
                    break
                except Exception as e:
                    logger.warning(f"⚠️ [片池推送异常] 批次 {batch_id} 第 {attempt + 1} 次失败: {e}")
                    time.sleep(3)

            if not resp_data:
                summary["failed"] += len(chunk)
                continue

            summary["accepted"] += int(resp_data.get("accepted", 0))
            summary["duplicated"] += int(resp_data.get("duplicated", 0))
            summary["staged"] += int(resp_data.get("staged", 0))
            summary["failed"] += int(resp_data.get("failed", 0))

            failed_indices = set()
            for d in resp_data.get("details") or []:
                idx = d.get("index")
                if d.get("status") == "failed":
                    failed_indices.add(idx)
                    fn = chunk[idx][1]["filename"] if isinstance(idx, int) and idx < len(chunk) else "?"
                    logger.warning(f"❌ [片池拒绝] `{fn}` failed: {d.get('reason')}")

            now_ts = int(time.time())
            ok_rows = []
            for idx, (b64_sha, entry_obj) in enumerate(chunk):
                if idx not in failed_indices:
                    existing_pushed.add(b64_sha)
                    ok_rows.append((b64_sha, entry_obj.get("filename", ""), now_ts))

            if ok_rows:
                with pool_db_lock:
                    conn_w = _get_pool_db()
                    try:
                        _pool_mark_pushed_batch(conn_w, ok_rows)
                    finally:
                        conn_w.close()
            if i + batch_size < len(prepared):
                time.sleep(2.1)

        logger.info(
            f"📡 [片池推送完成] 来源:{source_node} | 入库:{summary['accepted']} 重复:{summary['duplicated']} "
            f"待认领:{summary['staged']} 失败:{summary['failed']} 本地跳过:{summary['skipped_local']}"
        )
        return summary, "OK"

def pool_pull_sync_worker(manual=False):
    """主服集中拉取：全集群 MD5 对账 -> 独立落盘 189cas_pool -> 直接写出 STRM 到 cas_strm_pool -> 刷 Emby。"""
    if not pool_pull_lock.acquire(blocking=False):
        if manual:
            logger.warning("⏳ [片池拉取] 当前已有片池拉取任务正在执行，已跳过重复触发。")
        return
    try:
        cfg = read_config()
        api_key = (cfg.get("pool_api_key") or "").strip()
        base_url = normalize_pool_base_url(cfg.get("pool_base_url"))
        scope = (cfg.get("pool_scope") or "others").strip() or "others"
        pool_cas_dir = (cfg.get("pool_cas_dir") or "/storage/emulated/0/Download/189cas_pool").strip()
        pool_strm_dir = (cfg.get("pool_strm_dir") or "/storage/emulated/0/Download/cas_strm_pool").strip()
        pool_strm_mode = (cfg.get("pool_strm_mode") or "mode_a_189").strip().lower()
        refresh_sh = (cfg.get("pool_refresh_sh") or "").strip()
        server_host = (cfg.get("server_host") or "").strip().rstrip("/")

        if not api_key:
            if manual:
                logger.warning("⚠️ [片池拉取] 未配置片池 API Key，无法拉取。")
            return

        mode_tag = "手动触发" if manual else "定时巡航"
        logger.info(f"🌐 [片池拉取] 启动共享片池增量对账 ({mode_tag} | scope={scope})...")
        local_pairs, scanned_dirs = _scan_all_local_189_cas_pairs(cfg)
        logger.info(f"📦 [片池对账] 已扫描 {len(scanned_dirs)} 个本地目录，收录有效 189 特征码 {len(local_pairs)} 条。")

        headers = _pool_headers(cfg)
        proxies = _pool_proxies(cfg)

        r_tree = requests.get(
            f"{base_url}/sync/tree",
            params={"scope": scope},
            headers=headers,
            proxies=proxies,
            timeout=60,
        )
        r_tree.raise_for_status()
        tree = r_tree.json()

        with pool_db_lock:
            conn_pulled = _get_pool_db()
            try:
                pulled_map = {
                    int(r[0]): (str(r[1] or ""), str(r[2] or "").strip().lower(), str(r[3] or "").strip().lower())
                    for r in conn_pulled.execute("SELECT entry_id, cas_path, md5, slice_md5 FROM pulled_entries")
                }
            finally:
                conn_pulled.close()

        missing_ids = []
        skipped_pulled = 0
        replaced_cnt = 0
        entry_tree_hashes = {}
        for s in tree.get("series") or []:
            for season in s.get("seasons") or []:
                for ep in season.get("episodes") or []:
                    for entry in ep.get("entries") or []:
                        key = (
                            str(entry.get("md5") or "").strip().lower(),
                            str(entry.get("slice_md5") or "").strip().lower(),
                        )
                        if key in local_pairs:
                            continue
                        eid = entry.get("entry_id")
                        if eid is not None:
                            eid_int = int(eid)
                            prev_rec = pulled_map.get(eid_int)
                            if prev_rec:
                                prev_cas, prev_md5, prev_slice = prev_rec
                                if prev_cas and os.path.isfile(prev_cas) and prev_md5 == key[0] and prev_slice == key[1]:
                                    skipped_pulled += 1
                                    continue
                                if prev_cas and (prev_md5 or prev_slice) and (prev_md5 != key[0] or prev_slice != key[1]):
                                    replaced_cnt += 1
                            entry_tree_hashes[eid_int] = key
                        missing_ids.append(eid)

        total_pool = int(tree.get("total_entries") or 0)
        replace_tip = f"（含特征码变更覆盖: {replaced_cnt} 条）" if replaced_cnt else ""
        logger.info(f"🎯 [片池对账] 池内共 {total_pool} 条，本次缺失需拉取: {len(missing_ids)} 条{replace_tip}。")
        if not missing_ids:
            return

        saved_count = 0
        strm_ok = 0
        skipped_same = 0
        updated_strm_dirs = set()
        pulled_records = []

        for i in range(0, len(missing_ids), 200):
            id_chunk = missing_ids[i:i + 200]
            id_param = ",".join(str(x) for x in id_chunk)
            r_exp = requests.get(
                f"{base_url}/sync/export",
                params={"scope": scope, "entry_ids": id_param, "include_cas": "true"},
                headers=headers,
                proxies=proxies,
                timeout=60,
            )
            r_exp.raise_for_status()
            items = r_exp.json().get("items") or []

            for it in items:
                cas_filename = _sanitize_pool_path_seg(it.get("cas_filename") or "")
                b64_content = str(it.get("base64") or "").strip()
                if not cas_filename or not b64_content or b64_content.startswith("<"):
                    continue

                media_type = it.get("media_type", "tv")
                cat_dir = "电影" if media_type == "movie" else "电视剧"
                title = _sanitize_pool_path_seg(it.get("title") or "未命名")
                year = it.get("year")
                base_folder = f"{title} ({year})" if year else title
                v_tag = _pick_pool_version_tag(it)
                show_folder = f"{base_folder} {v_tag}" if v_tag else base_folder

                if media_type == "movie":
                    rel_dir = os.path.join(cat_dir, show_folder)
                else:
                    season_num = int(it.get("season") or 1)
                    rel_dir = os.path.join(cat_dir, show_folder, f"Season {season_num}")

                # 1. 落盘 .cas 到独立片池目录（用 cas_filename，绝不改写内部 UUID name；内容未变则跳过写入防死循环刷 Emby）
                target_cas_dir = os.path.join(pool_cas_dir, rel_dir)
                os.makedirs(target_cas_dir, exist_ok=True)
                cas_file_path = os.path.join(target_cas_dir, cas_filename)
                cas_unchanged = False
                if os.path.isfile(cas_file_path):
                    try:
                        with open(cas_file_path, "r", encoding="utf-8", errors="ignore") as f_old:
                            if f_old.read().strip() == b64_content:
                                cas_unchanged = True
                    except Exception:
                        pass
                if not cas_unchanged:
                    tmp_cas = f"{cas_file_path}.{os.getpid()}.tmp"
                    with open(tmp_cas, "w", encoding="utf-8") as fc:
                        fc.write(b64_content)
                    os.replace(tmp_cas, cas_file_path)
                    saved_count += 1
                if it.get("entry_id") is not None:
                    eid_int = int(it["entry_id"])
                    t_md5, t_slice = entry_tree_hashes.get(
                        eid_int,
                        (str(it.get("md5") or "").strip().lower(), str(it.get("slice_md5") or "").strip().lower())
                    )
                    pulled_records.append((eid_int, cas_file_path, t_md5, t_slice, int(time.time())))

                # 2. 直接在主服写出 .strm 到独立片池 STRM 目录（已有同内容 .strm 则跳过）
                if pool_strm_dir and server_host:
                    target_strm_dir = os.path.join(pool_strm_dir, rel_dir).replace("\\", "/")
                    os.makedirs(target_strm_dir, exist_ok=True)
                    base_name = cas_filename[:-4] if cas_filename.lower().endswith(".cas") else cas_filename
                    show_clean = clean_show_name(title)
                    wrote_any = False

                    if pool_strm_mode in ("mode_a_189", "both_189"):
                        strm_a = os.path.join(target_strm_dir, f"{base_name}.strm")
                        url_a = f"{server_host}/play?cas={urllib.parse.quote(b64_content)}&show={urllib.parse.quote(show_clean)}"
                        need_a = True
                        if os.path.isfile(strm_a):
                            try:
                                with open(strm_a, "r", encoding="utf-8", errors="ignore") as fa_old:
                                    if fa_old.read().strip() == url_a:
                                        need_a = False
                            except Exception:
                                pass
                        if need_a:
                            with open(strm_a, "w", encoding="utf-8") as fa:
                                fa.write(url_a)
                            wrote_any = True

                    if pool_strm_mode in ("mode_b_189", "both_189"):
                        out_b = f"{base_name}-189B.strm" if pool_strm_mode == "both_189" else f"{base_name}.strm"
                        strm_b = os.path.join(target_strm_dir, out_b)
                        url_b = f"{server_host}/play?drive=189_native&cas={urllib.parse.quote(b64_content)}&show={urllib.parse.quote(show_clean)}"
                        need_b = True
                        if os.path.isfile(strm_b):
                            try:
                                with open(strm_b, "r", encoding="utf-8", errors="ignore") as fb_old:
                                    if fb_old.read().strip() == url_b:
                                        need_b = False
                            except Exception:
                                pass
                        if need_b:
                            with open(strm_b, "w", encoding="utf-8") as fb:
                                fb.write(url_b)
                            wrote_any = True

                    if wrote_any:
                        strm_ok += 1
                        updated_strm_dirs.add(target_strm_dir)
                    elif cas_unchanged:
                        skipped_same += 1
                elif cas_unchanged:
                    skipped_same += 1

        if pulled_records:
            with pool_db_lock:
                conn_rec = _get_pool_db()
                try:
                    conn_rec.executemany(
                        "INSERT OR REPLACE INTO pulled_entries (entry_id, cas_path, md5, slice_md5, pulled_at) VALUES (?, ?, ?, ?, ?)",
                        pulled_records
                    )
                    conn_rec.commit()
                finally:
                    conn_rec.close()

        if updated_strm_dirs:
            logger.info(f"⚡ [片池刷新] 已提交 {len(updated_strm_dirs)} 个目录至 Emby 极速防抖刷新队列...")
            for d in sorted(updated_strm_dirs):
                schedule_emby_refresh(d, delay_sec=2.0, tag="片池刷新")

        logger.info(f"✅ [片池拉取完毕] 落盘 CAS: {saved_count} | 生成 STRM: {strm_ok} | 跳过无变动: {skipped_same} | 刷新目录: {len(updated_strm_dirs)}")
    except Exception as e:
        logger.error(f"❌ [片池拉取异常] {e}")
    finally:
        pool_pull_lock.release()

@app_main.route('/api/internal/pool_push', methods=['POST'])
def api_internal_pool_push():
    """仅限局域网内分机 qbt_delivery.py 上报带 `进池` 标签的 189 CAS"""
    if not _is_lan_admin_request():
        return jsonify({"code": 403, "msg": "Forbidden: LAN only"}), 403
    try:
        data = request.json or {}
        items = data.get("items") or []
        source_node = str(data.get("source") or request.remote_addr or "分机").strip()[:40]
        if not items:
            return jsonify({"code": 400, "msg": "empty items"}), 400
        summary, msg = pool_push_entries_central(items, source_node=source_node)
        return jsonify({"code": 200, "msg": msg, "summary": summary}), 200
    except Exception as e:
        logger.error(f"❌ [片池收件异常] {e}")
        return jsonify({"code": 500, "msg": str(e)}), 500

@app_main.route('/api/pool/pull', methods=['POST'])
def api_admin_pool_pull():
    cfg = read_config()
    if not (cfg.get("pool_api_key") or "").strip():
        return jsonify({"code": 400, "msg": "请先在下方配置片池 API Key 并保存！"}), 400
    if pool_pull_lock.locked():
        return jsonify({"code": 409, "msg": "当前已有片池拉取任务正在运行，请查看控制台日志"}), 409
    threading.Thread(target=pool_pull_sync_worker, args=(True,), daemon=True).start()
    return jsonify({"code": 200, "msg": "片池增量拉取任务已下发！请查看上方系统控制台日志。"}), 200

def _prune_empty_subdirs_within(root_dir):
    """仅清理指定根目录内部的空子文件夹，绝不删除根目录自身。"""
    removed_dirs = 0
    if not root_dir or not os.path.isdir(root_dir):
        return 0
    root_rp = os.path.realpath(root_dir)
    for cur_root, dirs, files in os.walk(root_rp, topdown=False):
        cur_rp = os.path.realpath(cur_root)
        if cur_rp == root_rp or not _is_path_within(cur_rp, root_rp):
            continue
        try:
            if not os.listdir(cur_rp):
                os.rmdir(cur_rp)
                removed_dirs += 1
        except Exception:
            pass
    return removed_dirs

def pool_cleanup_duplicates_worker():
    """严格按 (md5, slice_md5) 清理片池独立目录中与主库重复的文件；硬拦截保护主库，绝不改动主库任何文件。"""
    if not pool_pull_lock.acquire(blocking=False):
        logger.warning("⏳ [片池去重清理] 当前有片池拉取或清理任务正在运行，已跳过重复触发。")
        return
    try:
        cfg = read_config()
        pool_cas_rp, pool_strm_rp = _get_pool_isolated_dirs(cfg)
        if not pool_cas_rp and not pool_strm_rp:
            logger.warning("⚠️ [片池去重清理] 片池独立 CAS/STRM 目录不存在，无需清理。")
            return

        # 🛡️ 硬核安全防线：核验片池目录与所有主库目录彻底物理隔离，杜绝任何误删主库的可能
        main_raw_dirs = [
            (cfg.get("local_cas_source_dir") or "").strip(),
            "/storage/emulated/0/Download/189cas",
            (cfg.get("local_strm_dir") or "").strip(),
            (cfg.get("local_strm_dir_native") or "").strip(),
        ]
        main_rps = [os.path.realpath(d) for d in main_raw_dirs if d and os.path.isdir(d)]
        for pr in (pool_cas_rp, pool_strm_rp):
            if not pr:
                continue
            for mr in main_rps:
                if pr == mr or _is_path_within(mr, pr):
                    logger.error(f"🛑 [安全熔断] 片池目录 `{pr}` 与主库目录 `{mr}` 存在重叠/包含关系，已强制中止清理以保护主库！")
                    return

        main_specs = _get_main_189_scan_specs(cfg)
        if not main_specs:
            logger.warning("⚠️ [片池去重清理] 未检测到有效的主库目录，中止清理。")
            return

        logger.info("🧹 [片池去重清理] 正在扫描主库 (.cas + .strm) 建立权威 MD5 基准集合（只读，绝不改动主库）...")
        main_pairs, main_scanned = _scan_189_pairs_cached(main_specs, prune_stale=False)
        logger.info(f"📦 [片池去重清理] 主库共扫描 {len(main_scanned)} 个目录，提取有效 189 特征码 {len(main_pairs)} 条。")
        if not main_pairs:
            logger.info("ℹ️ [片池去重清理] 主库未提取到有效 189 特征码，跳过清理。")
            return

        del_cas_cnt = 0
        del_strm_cnt = 0
        deleted_paths = []
        affected_strm_dirs = set()

        # 1. 仅清理片池 CAS 目录中与主库 MD5 完全一致的 .cas
        if pool_cas_rp:
            for cur_root, _, files in os.walk(pool_cas_rp):
                for fn in files:
                    if not fn.lower().endswith(".cas"):
                        continue
                    fpath = os.path.join(cur_root, fn)
                    if not _is_path_within(fpath, pool_cas_rp):
                        continue
                    m5, sm5 = _extract_189_pair_from_file(fpath)
                    if m5 and sm5 and (m5, sm5) in main_pairs:
                        try:
                            os.remove(fpath)
                            del_cas_cnt += 1
                            deleted_paths.append(fpath)
                        except Exception as e:
                            logger.warning(f"⚠️ [片池去重清理] 删除片池 CAS 失败 `{fpath}`: {e}")

        # 2. 仅清理片池 STRM 目录中与主库 MD5 完全一致的 .strm
        if pool_strm_rp:
            for cur_root, _, files in os.walk(pool_strm_rp):
                for fn in files:
                    if not fn.lower().endswith(".strm"):
                        continue
                    fpath = os.path.join(cur_root, fn)
                    if not _is_path_within(fpath, pool_strm_rp):
                        continue
                    m5, sm5 = _extract_189_pair_from_file(fpath)
                    if m5 and sm5 and (m5, sm5) in main_pairs:
                        try:
                            os.remove(fpath)
                            del_strm_cnt += 1
                            deleted_paths.append(fpath)
                            affected_strm_dirs.add(cur_root)
                        except Exception as e:
                            logger.warning(f"⚠️ [片池去重清理] 删除片池 STRM 失败 `{fpath}`: {e}")

        # 3. 同步从 SQLite 缓存中移除已删的片池记录
        if deleted_paths:
            with pool_db_lock:
                conn_del = _get_pool_db()
                try:
                    conn_del.executemany("DELETE FROM local_cas_cache WHERE file_path = ?", [(p,) for p in deleted_paths])
                    conn_del.commit()
                finally:
                    conn_del.close()

        # 4. 清理片池目录内产生的空文件夹
        rm_empty_cas = _prune_empty_subdirs_within(pool_cas_rp) if pool_cas_rp else 0
        rm_empty_strm = _prune_empty_subdirs_within(pool_strm_rp) if pool_strm_rp else 0
        rm_empty_total = rm_empty_cas + rm_empty_strm

        # 5. 若有片池 STRM 被删，按子库目录精准触发 Emby 极速刷新（直接命中 FolderId 跳过 90s 等待）
        refresh_sh = (cfg.get("pool_refresh_sh") or "").strip()
        if del_strm_cnt > 0 and pool_strm_rp:
            sub_targets = [os.path.join(pool_strm_rp, sub) for sub in ("电视剧", "电影") if os.path.isdir(os.path.join(pool_strm_rp, sub))]
            for t_dir in (sub_targets or [pool_strm_rp]):
                schedule_emby_refresh(t_dir, delay_sec=1.5, tag="片池去重刷新")

        logger.info(
            f"✅ [片池去重清理完毕] 仅清理片池（主库零改动）-> 删除重复 CAS: {del_cas_cnt} 个 | "
            f"删除重复 STRM: {del_strm_cnt} 个 | 清理空目录: {rm_empty_total} 个"
        )
    except Exception as e:
        logger.error(f"❌ [片池去重清理异常] {e}")
    finally:
        pool_pull_lock.release()

@app_main.route('/api/pool/cleanup_duplicates', methods=['POST'])
def api_admin_pool_cleanup_duplicates():
    if pool_pull_lock.locked():
        return jsonify({"code": 409, "msg": "当前已有片池拉取或清理任务正在运行，请稍后再试"}), 409
    threading.Thread(target=pool_cleanup_duplicates_worker, daemon=True).start()
    return jsonify({"code": 200, "msg": "片池去重清理任务已启动（仅清理片池，绝不改动主库），请查看上方系统控制台日志！"}), 200

@app_main.route('/api/pool/test', methods=['POST'])
def api_admin_pool_test():
    cfg = read_config()
    api_key = (cfg.get("pool_api_key") or "").strip()
    base_url = normalize_pool_base_url(cfg.get("pool_base_url"))
    if not api_key:
        return jsonify({"code": 400, "msg": "请先填入片池 API Key 并点击底部保存配置！"}), 400
    try:
        r = requests.get(f"{base_url}/auth/me", headers=_pool_headers(cfg), proxies=_pool_proxies(cfg), timeout=15)
        if r.status_code == 200:
            d = r.json()
            u = d.get("user") if isinstance(d.get("user"), dict) else d
            role = u.get("role", "未知")
            name = u.get("name", "未知")
            tip = "（支持直接入库与反向同步）" if role in ("admin", "sharer") else "（⚠️ consumer 角色不支持反向同步，请换 sharer/admin key）"
            return jsonify({"code": 200, "msg": f"连接成功！用户: {name} | 角色: {role} {tip}"}), 200
        return jsonify({"code": r.status_code, "msg": f"HTTP {r.status_code}: {r.text[:120]}"}), 400
    except Exception as e:
        return jsonify({"code": 500, "msg": f"连接异常: {e}"}), 500

def _get_pool_local_cas_root(cfg):
    cands = [
        (cfg.get("local_cas_source_dir") or "").strip(),
        "/storage/emulated/0/Download/189cas",
    ]
    for d in cands:
        if d and os.path.isdir(d):
            return d
    return cands[0] or "/storage/emulated/0/Download/189cas"

def _build_local_cas_pool_item(abs_path, root_dir, is_remux=False):
    rel_path = os.path.relpath(abs_path, root_dir).replace("\\", "/")
    parts = [p for p in rel_path.split("/") if p]
    fname = parts[-1]
    dir_parts = parts[:-1]

    is_movie = any(k in rel_path for k in ("电影", "演唱会"))
    season_num = 1
    show_folder = ""
    for part in reversed(dir_parts):
        m_s = re.match(r"(?i)^(?:season\s*|s)0*(\d+)$", part.strip())
        if m_s:
            season_num = int(m_s.group(1))
            continue
        show_folder = part.strip()
        break

    if not show_folder and dir_parts:
        show_folder = dir_parts[-1]

    year_val = ""
    m_y = re.search(r"[\(（\[\{](19\d{2}|20\d{2})[\)）\]\}]", show_folder) or re.search(r"(?<!\d)(19\d{2}|20\d{2})(?!\d)", fname)
    if m_y:
        year_val = m_y.group(1)

    title = clean_show_name(show_folder) if show_folder else ""
    if title == "未知剧集":
        title = ""

    ep_num = None
    if not is_movie:
        m_ep = re.search(r"(?i)E(?:P)?0*(\d+)", fname) or re.search(r"第\s*0*(\d+)\s*[集话期]", fname)
        if m_ep:
            ep_num = int(m_ep.group(1))
        m_sf = re.search(r"(?i)(?<![A-Za-z0-9])S0*(\d{1,2})(?=E|\b)", fname)
        if m_sf and not any(re.match(r"(?i)^(?:season\s*|s)0*\d+$", p.strip()) for p in dir_parts):
            season_num = int(m_sf.group(1))

    return {
        "cas_path": abs_path,
        "filename": fname,
        "is_remux": bool(is_remux),
        "title": title,
        "year": year_val,
        "media_type": "movie" if is_movie else "tv",
        "season": season_num if not is_movie else None,
        "episode": ep_num if not is_movie else None,
    }

@app_main.route('/api/pool/search_local', methods=['GET'])
def api_admin_pool_search_local():
    q = request.args.get("q", "").strip().lower()
    cfg = read_config()
    root_dir = _get_pool_local_cas_root(cfg)
    if not root_dir or not os.path.isdir(root_dir):
        return jsonify({"code": 400, "msg": f"本地 CAS 目录不存在: {root_dir}"}), 400

    dir_counts = {}
    for cur_root, dirs, files in os.walk(root_dir):
        direct_cnt = sum(1 for fn in files if fn.lower().endswith(".cas"))
        rel = os.path.relpath(cur_root, root_dir).replace("\\", "/")
        if rel == ".":
            continue
        if direct_cnt > 0:
            parts = rel.split("/")
            for d_idx in range(1, len(parts) + 1):
                anc = "/".join(parts[:d_idx])
                dir_counts[anc] = dir_counts.get(anc, 0) + direct_cnt

    matched = []
    for rel_dir, cnt in dir_counts.items():
        if q:
            if q in rel_dir.lower():
                matched.append({"rel_dir": rel_dir, "count": cnt})
        else:
            depth = rel_dir.count("/") + 1
            if 1 <= depth <= 3:
                matched.append({"rel_dir": rel_dir, "count": cnt})

    matched.sort(key=lambda x: (x["rel_dir"].count("/"), _natural_sort_key(x["rel_dir"])))
    return jsonify({"code": 200, "root": root_dir, "data": matched[:100]}), 200

@app_main.route('/api/pool/list_local_files', methods=['GET'])
def api_admin_pool_list_local_files():
    rel_dir = request.args.get("rel_dir", "").strip().lstrip("/\\")
    if not rel_dir:
        return jsonify({"code": 400, "msg": "缺少 rel_dir 参数"}), 400
    cfg = read_config()
    root_dir = _get_pool_local_cas_root(cfg)
    target_dir = os.path.join(root_dir, rel_dir)
    if not _is_path_within(target_dir, root_dir) or not os.path.isdir(target_dir):
        return jsonify({"code": 400, "msg": "所选目录无效或不存在"}), 400

    file_list = []
    for cur_root, dirs, files in os.walk(target_dir):
        dirs.sort(key=_natural_sort_key)
        for fn in sorted(files, key=_natural_sort_key):
            if fn.lower().endswith(".cas"):
                fp = os.path.join(cur_root, fn)
                rel_f = os.path.relpath(fp, target_dir).replace("\\", "/")
                file_list.append({"rel_file": rel_f, "name": fn})
    return jsonify({"code": 200, "data": file_list}), 200

@app_main.route('/api/pool/push_local', methods=['POST'])
def api_admin_pool_push_local():
    data = request.json or {}
    rel_dir = str(data.get("rel_dir", "")).strip().lstrip("/\\")
    is_remux = bool(data.get("is_remux", False))
    selected_files = data.get("files")
    if not rel_dir:
        return jsonify({"code": 400, "msg": "请先选择要推送的本地 CAS 目录"}), 400

    cfg = read_config()
    if not (cfg.get("pool_api_key") or "").strip():
        return jsonify({"code": 400, "msg": "请先在下方配置片池 API Key 并保存！"}), 400

    root_dir = _get_pool_local_cas_root(cfg)
    target_dir = os.path.join(root_dir, rel_dir)
    if not _is_path_within(target_dir, root_dir) or not os.path.isdir(target_dir):
        return jsonify({"code": 400, "msg": "所选目录无效或不存在"}), 400

    cas_files = []
    if isinstance(selected_files, list) and len(selected_files) > 0:
        for rf in selected_files:
            rf_clean = str(rf or "").strip().lstrip("/\\")
            if not rf_clean or not rf_clean.lower().endswith(".cas"):
                continue
            fp = os.path.join(target_dir, rf_clean)
            if _is_path_within(fp, target_dir) and os.path.isfile(fp):
                cas_files.append(fp)
    else:
        for cur_root, dirs, files in os.walk(target_dir):
            dirs.sort(key=_natural_sort_key)
            for fn in sorted(files, key=_natural_sort_key):
                if fn.lower().endswith(".cas"):
                    cas_files.append(os.path.join(cur_root, fn))

    if not cas_files:
        return jsonify({"code": 400, "msg": "未找到任何有效的 .cas 文件"}), 400

    items = [_build_local_cas_pool_item(fp, root_dir, is_remux=is_remux) for fp in cas_files]

    def _bg_manual_push():
        logger.info(f"📤 [手动推池] 开始推送本地目录 `{rel_dir}` (共 {len(items)} 条 | 洗码={is_remux})...")
        pool_push_entries_central(items, source_node=f"手动:{rel_dir[:24]}", allow_when_disabled=True)

    threading.Thread(target=_bg_manual_push, daemon=True).start()
    return jsonify({"code": 200, "msg": f"已提交 {len(items)} 个 .cas 到后台推送队列，请查看上方系统控制台日志！"}), 200

def pool_auto_pull_worker():
    last_pull_ts = 0
    time.sleep(90)
    while True:
        try:
            cfg = read_config()
            enabled = str(cfg.get("pool_enabled", "false")).lower() == "true"
            api_key = (cfg.get("pool_api_key") or "").strip()
            try:
                interval_min = int(cfg.get("pool_sync_interval", 60))
            except Exception:
                interval_min = 60
            if enabled and api_key and interval_min > 0:
                now_ts = time.time()
                if now_ts - last_pull_ts >= interval_min * 60:
                    last_pull_ts = now_ts
                    pool_pull_sync_worker(manual=False)
        except Exception as e:
            logger.error(f"[片池定时拉取] 异常: {e}")
        time.sleep(60)

def daily_checkin_139_worker():
    record_file = os.path.join(DB_DIR, ".139_last_checkin.txt")
    time.sleep(30)
    while True:
        try:
            now_t = time.localtime()
            today_str = time.strftime("%Y-%m-%d", now_t)
            # 每天 08:15 之后自动执行一次，并通过本地文件防重启重复签到
            if now_t.tm_hour > 8 or (now_t.tm_hour == 8 and now_t.tm_min >= 15):
                last_day = ""
                if os.path.exists(record_file):
                    try:
                        with open(record_file, "r", encoding="utf-8") as rf:
                            last_day = rf.read().strip()
                    except:
                        pass
                if last_day != today_str:
                    cloud139_native.checkin_all_slots(manual=False)
                    try:
                        with open(record_file, "w", encoding="utf-8") as wf:
                            wf.write(today_str)
                    except:
                        pass
        except Exception as e:
            logger.error(f"[139定时签到] 异常: {e}")
        time.sleep(60)

# ==========================================
# 🔁 多端统一重推中枢 (同机直操 + 远程 redo_agent 局域网代理)
# ==========================================
from concurrent.futures import ThreadPoolExecutor as _RedoPoolExecutor
import platform as _redo_platform

_local_redo_batch_lock = threading.Lock()
_local_redo_batches = {}  # {dir_path: {"queue": [], "running": False, "current": "", "stop_flag": False}}

def _parse_redo_nodes(cfg):
    raw = str(cfg.get("redo_nodes") or "").replace("\r\n", "\n")
    nodes = []
    for line in raw.splitlines():
        s = line.strip()
        if not s or s.startswith("#"):
            continue
        if "=" in s:
            name, target = s.split("=", 1)
        elif "：" in s:
            name, target = s.split("：", 1)
        else:
            name, target = s, s
        name = name.strip()
        target = target.strip()
        if not name or not target:
            continue
        low = target.lower()
        if low == "local" or low.startswith("local:") or target.startswith("/"):
            if low == "local":
                local_dir = BASE_DIR
            elif low.startswith("local:"):
                local_dir = target[6:].strip() or BASE_DIR
            else:
                local_dir = target
            nodes.append({"idx": len(nodes), "name": name, "kind": "local", "target": local_dir})
        else:
            url = target if re.match(r'^https?://', target, re.IGNORECASE) else f"http://{target}"
            nodes.append({"idx": len(nodes), "name": name, "kind": "remote", "target": url.rstrip("/")})
    return nodes

def _local_redo_with_lock(fn):
    try:
        import fcntl as _fcntl
        lock_path = os.path.join(
            os.environ.get("PREFIX", "/data/data/com.termux/files/usr"),
            "tmp",
            "task_history.lock"
        )
        os.makedirs(os.path.dirname(lock_path), exist_ok=True)
        with open(lock_path, "a+") as lf:
            _fcntl.flock(lf, _fcntl.LOCK_EX)
            try:
                return fn()
            finally:
                _fcntl.flock(lf, _fcntl.LOCK_UN)
    except Exception:
        return fn()

def _local_read_history(local_dir):
    h_file = os.path.join(local_dir, "task_history.json")
    def _do():
        if not os.path.isfile(h_file):
            return []
        try:
            with open(h_file, "r", encoding="utf-8") as f:
                d = json.load(f)
            return d if isinstance(d, list) else []
        except Exception:
            return []
    return _local_redo_with_lock(_do)

def _local_update_history(local_dir, torrent, path, category, tag):
    h_file = os.path.join(local_dir, "task_history.json")
    def _do():
        if not os.path.isfile(h_file):
            return
        try:
            with open(h_file, "r", encoding="utf-8") as f:
                data = json.load(f)
            if not isinstance(data, list):
                return
        except Exception:
            return
        changed = False
        for it in data:
            if it.get("torrent") == torrent and it.get("path") == path:
                it["category"] = category
                it["tag"] = tag
                changed = True
                break
        if changed:
            tmp = f"{h_file}.{os.getpid()}.tmp"
            with open(tmp, "w", encoding="utf-8") as wf:
                json.dump(data, wf, ensure_ascii=False, indent=2)
            os.replace(tmp, h_file)
    _local_redo_with_lock(_do)

def _local_delete_history(local_dir, torrent="", path="", clear_all=False):
    h_file = os.path.join(local_dir, "task_history.json")
    def _do():
        if clear_all:
            tmp = f"{h_file}.{os.getpid()}.tmp"
            with open(tmp, "w", encoding="utf-8") as wf:
                json.dump([], wf, ensure_ascii=False, indent=2)
            os.replace(tmp, h_file)
            return
        if not os.path.isfile(h_file):
            return
        try:
            with open(h_file, "r", encoding="utf-8") as f:
                data = json.load(f)
            if not isinstance(data, list):
                return
        except Exception:
            return
        new_data = [t for t in data if not (t.get("torrent") == torrent and t.get("path") == path)]
        tmp = f"{h_file}.{os.getpid()}.tmp"
        with open(tmp, "w", encoding="utf-8") as wf:
            json.dump(new_data, wf, ensure_ascii=False, indent=2)
        os.replace(tmp, h_file)
    _local_redo_with_lock(_do)

def _local_spawn_delivery(local_dir, item, wait_finish=False):
    script_path = os.path.join(local_dir, "qbt_delivery.py")
    log_path = os.path.join(local_dir, "redo_bg.log")
    if not os.path.isfile(script_path):
        raise FileNotFoundError(f"未找到上传脚本: {script_path}")
    torrent = str(item.get("torrent") or "").strip()
    t_path = str(item.get("path") or "").strip()
    category = str(item.get("category") or "").strip()
    tag = str(item.get("tag") or "").strip()
    if not torrent or not t_path or not category:
        raise ValueError("任务参数不完整")

    cmd = [os.sys.executable, script_path, torrent, t_path, category]
    if tag:
        cmd.append(tag)
    env = os.environ.copy()
    env["PYTHONIOENCODING"] = "utf-8"
    env["PYTHONUTF8"] = "1"
    log_f = open(log_path, "a", encoding="utf-8", errors="replace")
    try:
        log_f.write(f"[{time.strftime('%Y-%m-%d %H:%M:%S')}] 🚀 拉起重推: [{category}] {torrent} | 标签: {tag or '(无)'}\n")
        log_f.flush()
        kwargs = {"cwd": local_dir, "env": env, "stdin": subprocess.DEVNULL, "stdout": log_f, "stderr": log_f}
        if os.name == "nt":
            kwargs["creationflags"] = subprocess.CREATE_NEW_PROCESS_GROUP | getattr(subprocess, "CREATE_NO_WINDOW", 0x08000000)
        else:
            kwargs["start_new_session"] = True
        proc = subprocess.Popen(cmd, **kwargs)
    finally:
        try:
            log_f.close()
        except Exception:
            pass
    if wait_finish:
        return proc.wait()
    return proc.pid

def _local_batch_worker(local_dir):
    while True:
        with _local_redo_batch_lock:
            st = _local_redo_batches.get(local_dir)
            if not st or st["stop_flag"] or not st["queue"]:
                if st:
                    st["queue"].clear()
                    st["running"] = False
                    st["current"] = ""
                    st["stop_flag"] = False
                return
            item = st["queue"].pop(0)
            st["current"] = str(item.get("torrent") or "")
        try:
            _local_spawn_delivery(local_dir, item, wait_finish=True)
        except Exception as e:
            logger.error(f"❌ [本机顺序重推] 启动失败 ({item.get('torrent')}): {e}")
        time.sleep(1.5)

def _local_start_batch(local_dir, items):
    with _local_redo_batch_lock:
        st = _local_redo_batches.setdefault(local_dir, {"queue": [], "running": False, "current": "", "stop_flag": False})
        st["queue"].extend(items)
        st["stop_flag"] = False
        if not st["running"]:
            st["running"] = True
            threading.Thread(target=_local_batch_worker, args=(local_dir,), daemon=True).start()
        return len(st["queue"])

def _remote_agent_req(cfg, node, method, path, json_body=None, timeout=6):
    token = (cfg.get("redo_agent_token") or "").strip()
    headers = {"Content-Type": "application/json"}
    if token:
        headers["X-Agent-Token"] = token
    url = f"{node['target']}{path}"
    r = requests.request(
        method,
        url,
        json=json_body,
        headers=headers,
        proxies={"http": None, "https": None},
        timeout=timeout
    )
    return r.status_code, r.json()

def _get_redo_node_by_idx(cfg, idx_raw):
    nodes = _parse_redo_nodes(cfg)
    try:
        idx = int(idx_raw)
    except Exception:
        return None
    if 0 <= idx < len(nodes):
        return nodes[idx]
    return None

@app_main.route('/api/redo/nodes', methods=['GET'])
def api_redo_nodes():
    cfg = read_config()
    nodes = _parse_redo_nodes(cfg)

    def _probe(n):
        info = {
            "idx": n["idx"],
            "name": n["name"],
            "kind": n["kind"],
            "online": False,
            "count": 0,
            "queue_running": False,
            "platform": "",
            "hostname": ""
        }
        if n["kind"] == "local":
            d = n["target"]
            tasks = _local_read_history(d)
            with _local_redo_batch_lock:
                st = _local_redo_batches.get(d) or {}
                q_run = bool(st.get("running"))
            info.update({
                "online": os.path.isdir(d),
                "count": len(tasks),
                "queue_running": q_run,
                "platform": f"Local/{_redo_platform.system()}",
                "hostname": socket.gethostname()
            })
        else:
            try:
                code, res = _remote_agent_req(cfg, n, "GET", "/ping", timeout=3)
                if code == 200 and res.get("code") == 200:
                    info.update({
                        "online": True,
                        "count": int(res.get("count", 0)),
                        "queue_running": bool(res.get("queue_running")),
                        "platform": str(res.get("platform") or ""),
                        "hostname": str(res.get("hostname") or "")
                    })
            except Exception:
                pass
        return info

    if not nodes:
        return jsonify({"code": 200, "data": []}), 200
    with _RedoPoolExecutor(max_workers=min(8, len(nodes))) as ex:
        results = list(ex.map(_probe, nodes))
    return jsonify({"code": 200, "data": results}), 200

@app_main.route('/api/redo/tasks', methods=['GET'])
def api_redo_tasks():
    cfg = read_config()
    node = _get_redo_node_by_idx(cfg, request.args.get("node", "0"))
    if not node:
        return jsonify({"code": 404, "msg": "节点不存在"}), 404

    if node["kind"] == "local":
        d = node["target"]
        if not os.path.isdir(d):
            return jsonify({"code": 400, "msg": f"本地目录不存在: {d}"}), 400
        tasks = _local_read_history(d)
        enriched = [{
            "idx": i,
            "torrent": str(t.get("torrent") or ""),
            "path": str(t.get("path") or ""),
            "category": str(t.get("category") or ""),
            "tag": str(t.get("tag") or ""),
            "path_exists": bool(t.get("path") and os.path.exists(t.get("path")))
        } for i, t in enumerate(tasks)]
        with _local_redo_batch_lock:
            st = _local_redo_batches.get(d) or {}
            q_run = bool(st.get("running"))
            q_cur = str(st.get("current") or "")
            q_rem = len(st.get("queue") or [])
        return jsonify({
            "code": 200,
            "node_name": node["name"],
            "platform": f"Local/{_redo_platform.system()}",
            "hostname": socket.gethostname(),
            "script_exists": os.path.isfile(os.path.join(d, "qbt_delivery.py")),
            "queue_running": q_run,
            "queue_current": q_cur,
            "queue_remaining": q_rem,
            "data": enriched
        }), 200

    try:
        code, res = _remote_agent_req(cfg, node, "GET", "/tasks", timeout=6)
        if code == 200 and res.get("code") == 200:
            res["node_name"] = node["name"]
            return jsonify(res), 200
        return jsonify({"code": code, "msg": res.get("msg", f"HTTP {code}")}), 502
    except Exception as e:
        return jsonify({"code": 502, "msg": f"连接 {node['name']} ({node['target']}) 失败: {e}"}), 502

@app_main.route('/api/redo/push', methods=['POST'])
def api_redo_push():
    cfg = read_config()
    body = request.json or {}
    node = _get_redo_node_by_idx(cfg, body.get("node", 0))
    if not node:
        return jsonify({"code": 404, "msg": "节点不存在"}), 404
    mode = str(body.get("mode") or "single").strip().lower()
    items = body.get("items") or []

    if node["kind"] == "local":
        d = node["target"]
        if mode == "batch" and not items:
            items = _local_read_history(d)
        if not items:
            return jsonify({"code": 400, "msg": "没有可重推的任务"}), 400
        for it in items:
            _local_update_history(d, str(it.get("torrent") or ""), str(it.get("path") or ""), str(it.get("category") or ""), str(it.get("tag") or ""))
        if mode == "batch":
            total_q = _local_start_batch(d, items)
            logger.info(f"🔁 [远程重推] 已在节点【{node['name']}】启动后台顺序全推（共 {total_q} 项）")
            return jsonify({"code": 200, "msg": f"已在【{node['name']}】启动后台顺序全推（共 {total_q} 项）！"}), 200
        else:
            try:
                pid = _local_spawn_delivery(d, items[0], wait_finish=False)
                logger.info(f"🔁 [远程重推] 已在节点【{node['name']}】拉起单任务重推: {items[0].get('torrent')} (PID: {pid})")
                return jsonify({"code": 200, "msg": f"已在【{node['name']}】后台拉起重推 (PID: {pid})"}), 200
            except Exception as e:
                return jsonify({"code": 500, "msg": f"拉起失败: {e}"}), 500

    try:
        code, res = _remote_agent_req(cfg, node, "POST", "/repush", json_body={"mode": mode, "items": items}, timeout=10)
        if code == 200 and res.get("code") == 200:
            desc = f"顺序全推 ({len(items)}项)" if mode == "batch" else (items[0].get("torrent", "") if items else "")
            logger.info(f"🔁 [远程重推] 已向节点【{node['name']}】下发指令: {desc}")
            return jsonify(res), 200
        return jsonify({"code": code, "msg": res.get("msg", f"HTTP {code}")}), 502
    except Exception as e:
        return jsonify({"code": 502, "msg": f"连接 {node['name']} 失败: {e}"}), 502

@app_main.route('/api/redo/delete', methods=['POST'])
def api_redo_delete():
    cfg = read_config()
    body = request.json or {}
    node = _get_redo_node_by_idx(cfg, body.get("node", 0))
    if not node:
        return jsonify({"code": 404, "msg": "节点不存在"}), 404
    clear_all = bool(body.get("clear_all", False))
    torrent = str(body.get("torrent") or "")
    t_path = str(body.get("path") or "")

    if node["kind"] == "local":
        _local_delete_history(node["target"], torrent=torrent, path=t_path, clear_all=clear_all)
        return jsonify({"code": 200, "msg": "已清空记录" if clear_all else "已移除记录"}), 200
    try:
        code, res = _remote_agent_req(cfg, node, "POST", "/delete", json_body={"torrent": torrent, "path": t_path, "clear_all": clear_all}, timeout=6)
        return jsonify(res), (200 if code == 200 else 502)
    except Exception as e:
        return jsonify({"code": 502, "msg": f"连接 {node['name']} 失败: {e}"}), 502

@app_main.route('/api/redo/stop_batch', methods=['POST'])
def api_redo_stop_batch():
    cfg = read_config()
    body = request.json or {}
    node = _get_redo_node_by_idx(cfg, body.get("node", 0))
    if not node:
        return jsonify({"code": 404, "msg": "节点不存在"}), 404
    if node["kind"] == "local":
        with _local_redo_batch_lock:
            st = _local_redo_batches.get(node["target"])
            cleared = 0
            if st:
                st["stop_flag"] = True
                cleared = len(st["queue"])
                st["queue"].clear()
        return jsonify({"code": 200, "msg": f"已停止后续队列（取消待排 {cleared} 项）"}), 200
    try:
        code, res = _remote_agent_req(cfg, node, "POST", "/stop_batch", json_body={}, timeout=6)
        return jsonify(res), (200 if code == 200 else 502)
    except Exception as e:
        return jsonify({"code": 502, "msg": f"连接 {node['name']} 失败: {e}"}), 502

def _local_list_delivery_procs():
    my_pid = os.getpid()
    procs = []
    if os.name == "nt":
        ps_cmd = (
            "Get-CimInstance Win32_Process -Filter \"Name like 'python%.exe'\" "
            "| Where-Object { $_.CommandLine -like '*qbt_delivery*' } "
            "| Select-Object ProcessId, CommandLine | ConvertTo-Json -Compress"
        )
        try:
            r = subprocess.run(["powershell", "-NoProfile", "-Command", ps_cmd], capture_output=True, text=True, encoding="utf-8", errors="replace", timeout=8)
            raw = (r.stdout or "").strip()
            if raw:
                obj = json.loads(raw)
                items = obj if isinstance(obj, list) else [obj]
                for it in items:
                    pid = int(it.get("ProcessId") or 0)
                    cmd = str(it.get("CommandLine") or "")
                    if pid > 0 and pid != my_pid and "qbt_delivery" in cmd.lower():
                        procs.append({"pid": pid, "torrent": cmd[:140], "category": "", "tag": "", "cmdline": cmd[:260]})
        except Exception:
            pass
    else:
        if os.path.isdir("/proc"):
            try:
                for entry in os.listdir("/proc"):
                    if not entry.isdigit():
                        continue
                    pid = int(entry)
                    if pid == my_pid:
                        continue
                    try:
                        with open(f"/proc/{pid}/cmdline", "rb") as f:
                            raw_b = f.read()
                        if not raw_b:
                            continue
                        args = [a.decode("utf-8", "replace") for a in raw_b.split(b"\x00") if a]
                        cmd = " ".join(args)
                        idx = next((i for i, a in enumerate(args) if "qbt_delivery" in a.lower() and a.lower().endswith(".py")), -1)
                        if idx < 0:
                            continue
                        torrent = args[idx + 1] if len(args) > idx + 1 else cmd[:100]
                        cat = args[idx + 3] if len(args) > idx + 3 else ""
                        tag = args[idx + 4] if len(args) > idx + 4 else ""
                        procs.append({"pid": pid, "torrent": torrent, "category": cat, "tag": tag, "cmdline": cmd[:260]})
                    except Exception:
                        continue
            except Exception:
                pass
    procs.sort(key=lambda x: x["pid"])
    return procs

def _local_kill_delivery_procs(target_pid=0, kill_all=False):
    import signal as _sig
    running = {p["pid"]: p for p in _local_list_delivery_procs()}
    targets = list(running.keys()) if kill_all else ([int(target_pid)] if int(target_pid or 0) in running else [])
    if not targets:
        return [], f"PID {target_pid} 不存在或已结束"
    killed = []
    for pid in targets:
        try:
            if os.name == "nt":
                subprocess.run(["taskkill", "/F", "/T", "/PID", str(pid)], capture_output=True, timeout=8)
            else:
                os.kill(pid, _sig.SIGKILL)
            killed.append(pid)
        except Exception:
            pass
    return killed, ""

@app_main.route('/api/redo/procs', methods=['GET'])
def api_redo_procs():
    cfg = read_config()
    node = _get_redo_node_by_idx(cfg, request.args.get("node", "0"))
    if not node:
        return jsonify({"code": 404, "msg": "节点不存在"}), 404
    if node["kind"] == "local":
        return jsonify({"code": 200, "data": _local_list_delivery_procs()}), 200
    try:
        code, res = _remote_agent_req(cfg, node, "GET", "/procs", timeout=8)
        if code == 200 and res.get("code") == 200:
            return jsonify(res), 200
        return jsonify({"code": code, "msg": res.get("msg", f"HTTP {code}（请升级该节点的 redo_agent_v2.py）")}), 502
    except Exception as e:
        return jsonify({"code": 502, "msg": f"查询 {node['name']} 进程失败: {e}"}), 502

@app_main.route('/api/redo/kill_proc', methods=['POST'])
def api_redo_kill_proc():
    cfg = read_config()
    body = request.json or {}
    node = _get_redo_node_by_idx(cfg, body.get("node", 0))
    if not node:
        return jsonify({"code": 404, "msg": "节点不存在"}), 404
    pid = int(body.get("pid") or 0)
    kill_all = bool(body.get("kill_all", False))
    if node["kind"] == "local":
        killed, err = _local_kill_delivery_procs(target_pid=pid, kill_all=kill_all)
        if err and not killed:
            return jsonify({"code": 404, "msg": err}), 404
        logger.warning(f"🛑 [强杀进程] 已在本机节点【{node['name']}】强杀上传进程 PID: {killed}")
        return jsonify({"code": 200, "killed": killed, "msg": f"已强杀 {len(killed)} 个上传进程 (PID: {killed})，通道已释放！"}), 200
    try:
        code, res = _remote_agent_req(cfg, node, "POST", "/kill_proc", json_body={"pid": pid, "kill_all": kill_all}, timeout=10)
        if code == 200 and res.get("code") == 200:
            logger.warning(f"🛑 [强杀进程] 已在节点【{node['name']}】强杀上传进程: {res.get('killed')}")
            return jsonify(res), 200
        return jsonify({"code": code, "msg": res.get("msg", f"HTTP {code}")}), 502
    except Exception as e:
        return jsonify({"code": 502, "msg": f"强杀 {node['name']} 进程失败: {e}"}), 502

@app_main.route('/api/redo/log', methods=['GET'])
def api_redo_log():
    cfg = read_config()
    node = _get_redo_node_by_idx(cfg, request.args.get("node", "0"))
    if not node:
        return jsonify({"code": 404, "msg": "节点不存在"}), 404
    lines_n = request.args.get("lines", "100")
    if node["kind"] == "local":
        log_path = os.path.join(node["target"], "redo_bg.log")
        content = ""
        if os.path.isfile(log_path):
            try:
                n = max(10, min(300, int(lines_n)))
                with open(log_path, "r", encoding="utf-8", errors="replace") as f:
                    content = "".join(f.readlines()[-n:])
            except Exception as e:
                content = f"读取日志异常: {e}"
        return jsonify({"code": 200, "log": content}), 200
    try:
        code, res = _remote_agent_req(cfg, node, "GET", f"/log?lines={lines_n}", timeout=6)
        return jsonify(res), (200 if code == 200 else 502)
    except Exception as e:
        return jsonify({"code": 502, "msg": f"连接 {node['name']} 失败: {e}"}), 502

if __name__ == '__main__':
    logger.info("[管家启动] 双端引擎 V10.1 启动完毕！")
    threading.Thread(target=keep_alive_worker, daemon=True).start()
    threading.Thread(target=daily_checkin_139_worker, daemon=True).start()
    threading.Thread(target=pool_auto_pull_worker, daemon=True).start()
    t1 = threading.Thread(target=run_main)
    t2 = threading.Thread(target=run_302)
    t1.start()
    t2.start()
    t1.join()
    t2.join()
```