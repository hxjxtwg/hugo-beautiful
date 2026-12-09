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
import socket, re, functools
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
    "yun139_strategy": "slot1",  # 默认优先1号卡槽  
    "pushplus_token": "",
    "tg_bot_token": "",
    "tg_chat_id": "",
    "tg_proxy": "http://127.0.0.1:7890",
    "reg_enabled": "true",
    "reg_template_user": "",
    "reg_max_users": 20,
    "reg_stream_limit": 2,
    "reg_emby_url": ""
}

EMBY_HOST = "http://127.0.0.1:8096"
API_KEY_LINUX = "751c095055f8493d8e63eb755369b9aa"
API_KEY_APP = "66644805d4bc45ea91b2a5e5eca22105"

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
    for k in ('API_KEY_LINUX', 'API_KEY_APP', 'EMBY_API_KEY', 'EMBY_LINUX_API_KEY', 'EMBY_KEY', 'EMBY_TOKEN'):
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
                cookie_str = "; ".join([f"{c.name}={c.value}" for c in self.session.cookies])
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
            for c in sess.cookies:
                if 'cloud.189.cn' in (c.domain or '') or c.name not in cookie_map:
                    cookie_map[c.name] = c.value
            cookie_str = "; ".join([f"{k}={v}" for k, v in cookie_map.items()])

            cfg = read_config()
            while len(cfg.get('accounts', [])) < 4:
                cfg.setdefault('accounts', []).append({})
            cfg['accounts'][slot_idx]['session_key'] = sk
            cfg['accounts'][slot_idx]['cookie'] = cookie_str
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
    "items": []
}

def _natural_sort_key(s):
    return [int(t) if t.isdigit() else t.lower() for t in re.split(r'(\d+)', str(s))]

def _get_health189_root(cfg, source):
    if source == 'cas':
        return (cfg.get('local_cas_source_dir') or '').strip()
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
    ext = '.cas' if source == 'cas' else '.strm'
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
            st = dict(health189_state)
        logger.info(
            f"[189无痕体检] ✅ 体检完成 `{rel_dir}` -> 共 {st['checked']}/{st['total']} | "
            f"存活: {st['ok_count']} | 失效/黑名单: {st['dead_count']} (黑名单: {st.get('blacklist_count', 0)}) | 异常: {st['error_count']}"
        )

@app_main.route('/api/health189/search', methods=['GET'])
def api_health189_search():
    source = request.args.get('source', 'strm').strip().lower()
    if source not in ('strm', 'cas'):
        source = 'strm'
    q = request.args.get('q', '').strip().lower()
    cfg = read_config()
    root_dir = _get_health189_root(cfg, source)
    if not root_dir or not os.path.isdir(root_dir):
        return jsonify({"code": 400, "msg": f"配置的目录不存在: {root_dir}"}), 400

    ext = '.cas' if source == 'cas' else '.strm'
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
    if source not in ('strm', 'cas'):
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
            "items": []
        })

    threading.Thread(target=_health189_worker, args=(source, rel_dir, target_dir), daemon=True).start()
    return jsonify({"code": 200, "msg": "体检已启动"}), 200

@app_main.route('/api/health189/stop', methods=['POST'])
def api_health189_stop():
    with health189_lock:
        health189_state["stop_flag"] = True
    return jsonify({"code": 200, "msg": "已下发停止指令"}), 200

@app_main.route('/api/health189/status', methods=['GET'])
def api_health189_status():
    with health189_lock:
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
    allowed_roots = [d for d in (dir_strm_a, dir_strm_b, dir_cas) if d and os.path.isdir(d)]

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

    for scan_dir, is_cas_dir in ((dir_strm_a, False), (dir_strm_b, False), (dir_cas, True)):
        if not scan_dir or not os.path.isdir(scan_dir):
            continue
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
    return jsonify({
        "code": 200,
        "upload_189_mode": str(cfg.get('upload_189_mode', 'native')).strip().lower() or 'native',
        "upload_189_fallback_openlist": str(cfg.get('upload_189_fallback_openlist', 'true')).strip().lower() == 'true',
        "upload_189_threads": threads_189,
        "upload_139_mode": str(cfg.get('upload_139_mode', 'native')).strip().lower() or 'native',
        "upload_139_fallback_openlist": str(cfg.get('upload_139_fallback_openlist', 'true')).strip().lower() == 'true',
        "accounts": slots
    }), 200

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
        sk, cookie = old_acc.get('session_key', ''), old_acc.get('cookie', '')
        
        if (user and user != old_acc.get('username', '')) or (pwd and pwd != old_acc.get('password', '')):
            sk, cookie = "", ""

        accounts.append({
            "username": user, "password": pwd, "family_id": fam_id, 
            "family_folder_id": fam_fd, "personal_folder_id": per_fd,
            "cas_folder_id": cas_fd,
            "session_key": sk, "cookie": cookie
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
    cfg['yun139_strategy'] = request.form.get('yun139_strategy', 'slot1')
    cfg['upload_189_mode'] = request.form.get('upload_189_mode', 'native').strip() or 'native'
    cfg['upload_189_fallback_openlist'] = request.form.get('upload_189_fallback_openlist', 'false')
    try: cfg['upload_189_threads'] = max(1, min(16, int(request.form.get('upload_189_threads', 4))))
    except: cfg['upload_189_threads'] = 4
    cfg['upload_139_mode'] = request.form.get('upload_139_mode', 'native').strip() or 'native'
    cfg['upload_139_fallback_openlist'] = request.form.get('upload_139_fallback_openlist', 'false')
    cfg['reg_enabled'] = request.form.get('reg_enabled', 'false')
    cfg['reg_template_user'] = request.form.get('reg_template_user', '').strip()
    cfg['reg_emby_url'] = request.form.get('reg_emby_url', '').strip()
    try: cfg['reg_max_users'] = max(1, int(request.form.get('reg_max_users', 20)))
    except: cfg['reg_max_users'] = 20
    try: cfg['reg_stream_limit'] = max(1, int(request.form.get('reg_stream_limit', 2)))
    except: cfg['reg_stream_limit'] = 2

    skip_keys = ['accounts', 'cloud_strategy', 'mode_a_channel', 'force_mode_b', 'tg_proxy',
                 'upload_189_mode', 'upload_189_fallback_openlist', 'upload_189_threads',
                 'upload_139_mode', 'upload_139_fallback_openlist',
                 'reg_enabled', 'reg_template_user', 'reg_emby_url', 'reg_max_users', 'reg_stream_limit']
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

ADMIN_HTML = """
<!DOCTYPE html>
<html>
<head>
    <title>💖 追剧管家 V10.1 (双端版)</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: #f4f6f9; margin: 0; padding: 20px; color: #333; }
        .container { max-width: 950px; margin: 0 auto; }
        .header { background: #fff; padding: 20px; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.03); margin-bottom: 20px; display: flex; justify-content: space-between; align-items: center; border-left: 5px solid #2563eb; }
        .card { background: #fff; padding: 25px; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.03); margin-bottom: 20px; }
        h2 { margin: 0; color: #1e293b; } h3 { margin-top: 0; color: #334155; font-size: 1.1rem; border-bottom: 1px solid #e2e8f0; padding-bottom: 10px; margin-bottom: 15px; }
        h4 { color: #475569; margin-bottom: 10px; padding-bottom: 5px; border-bottom: 1px dashed #cbd5e1; }
        .badge { background: #2563eb; color: white; padding: 5px 12px; border-radius: 20px; font-size: 12px; font-weight: bold; letter-spacing: 1px; }
        label { display: block; margin-bottom: 6px; font-weight: 600; color: #64748b; font-size: 12px; }
        input, select { width: 100%; padding: 10px; margin-bottom: 15px; border: 1px solid #cbd5e1; border-radius: 6px; box-sizing: border-box; background: #f8fafc; transition: all 0.3s; font-size: 13px; }
        input:focus, select:focus { border-color: #2563eb; outline: none; box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1); background: #fff; }
        button { background: #2563eb; color: white; border: none; padding: 10px 18px; border-radius: 6px; cursor: pointer; font-weight: bold; transition: 0.2s; }
        button:hover { background: #1d4ed8; transform: translateY(-1px); }
        .btn-purple { background: #8b5cf6; width: 100%; } .btn-purple:hover { background: #7c3aed; }
        .btn-green { background: #10b981; width: 100%; } .btn-green:hover { background: #059669; }
        .btn-blue { background: #0ea5e9; width: 100%; } .btn-blue:hover { background: #0284c7; }
        .btn-orange { background: #f97316; width: 100%; } .btn-orange:hover { background: #ea580c; }
        .grid { display: grid; grid-template-columns: 1.1fr 0.9fr; gap: 20px; }
        .status-grid { display: grid; grid-template-columns: 0.8fr 1.2fr 1fr; gap: 20px; align-items: center; }
        .status-msg { padding: 12px; border-radius: 6px; margin-bottom: 20px; background: #d1fae5; color: #065f46; border: 1px solid #a7f3d0; text-align: center; font-weight: bold; }
        .cloud-box { border: 1px solid #bfdbfe; padding: 15px; border-radius: 8px; margin-bottom: 15px; background: #eff6ff;}
        .cloud-title { font-size: 13px; font-weight: bold; color: #2563eb; margin-bottom: 10px;}
        .path-box { background: #f1f5f9; padding: 15px; border-radius: 8px; margin-bottom: 15px; border: 1px solid #e2e8f0; }
        .mac-window { background: #1e293b; border-radius: 10px; box-shadow: 0 10px 30px rgba(0,0,0,0.2); overflow: hidden; margin-bottom: 20px; }
        .mac-header { background: #0f172a; padding: 10px 15px; display: flex; gap: 8px; align-items: center; }
        .mac-btn { width: 12px; height: 12px; border-radius: 50%; }
        .btn-close { background: #ef4444; } .btn-min { background: #f59e0b; } .btn-max { background: #10b981; }
        .mac-title { color: #64748b; font-size: 12px; margin-left: 10px; font-weight: bold; letter-spacing: 1px; }
        .console { background: #1e293b; color: #cbd5e1; padding: 15px; height: 350px; overflow-y: auto; overflow-x: hidden; font-family: 'Consolas', 'Courier New', monospace; font-size: 13px; line-height: 1.6; white-space: pre-wrap; word-break: break-all; }
        .log-time { color: #64748b; margin-right: 8px; display: inline-block; vertical-align: top; }
        .log-msg { display: inline; }
        .log-INFO { color: #34d399; } .log-WARNING { color: #fbbf24; } .log-ERROR { color: #f87171; font-weight: bold; }
        .log-SUCCESS { color: #10b981; font-weight: bold; }
        @media (max-width: 768px) { .grid { grid-template-columns: 1fr; } .status-grid { grid-template-columns: 1fr; gap: 15px; } }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h2>💖 追剧管家 V10.1 <span style="font-size:12px; color:#2563eb;">双端版</span></h2>
            <span class="badge">SYSTEM ONLINE</span>
        </div>
        {% if msg %}<div class="status-msg">{{ msg }}</div>{% endif %}
        <!-- ================= 上方：系统主控台 ================= -->
        <div class="mac-window" style="margin-bottom: 20px;">
            <div class="mac-header">
                <div class="mac-btn btn-close"></div><div class="mac-btn btn-min"></div><div class="mac-btn btn-max"></div>
                <div class="mac-title">系统与心跳控制台 (常规日志)</div>
            </div>
            <div class="console" id="logBoxSys" style="height: 260px;">Loading system terminal...</div>
        </div>

        <!-- ================= 下方：播放分流台 ================= -->
        <div class="mac-window" style="margin-bottom: 25px;">
            <div class="mac-header">
                <div class="mac-btn btn-close" style="background: #8b5cf6;"></div><div class="mac-btn btn-min" style="background: #10b981;"></div><div class="mac-btn btn-max" style="background: #0ea5e9;"></div>
                <div class="mac-title">播放链路解析台 (专属日志)</div>
            </div>
            <div class="console" id="logBoxPlay" style="height: 320px;">Loading playback terminal...</div>
        </div>
        <div class="card">
            <h3>📊 核心控制 & 凭证监控</h3>
            <div class="status-grid">
                <p style="color:#64748b; margin:0;">秒传库：<br><b style="color:#1e293b; font-size:1.8rem;">{{ cache_count }}</b> <span style="font-size:12px;">部剧集</span></p>
                <div style="color:#64748b; margin:0; font-size: 13px; line-height: 1.8; border-left: 2px solid #e2e8f0; padding-left: 15px;">
                    <b>🔑 四核驱动引擎凭证状态：</b><br>
                    {% for i in range(4) %}
                        {% set acc = cfg.accounts[i] if cfg.get('accounts') and i < cfg.accounts|length else {} %}
                        {% set sk = acc.get('session_key', '') %}
                        统一卡槽 {{ i+1 }}: 
                        {% if sk %}<span style="color:#10b981; font-weight:bold;">已就绪 (尾号{{ sk[-4:] }})</span>
                        {% else %}<span style="color:#f43f5e; font-weight:bold;">等待唤醒...</span>{% endif %}<br>
                    {% endfor %}
                    <br>
                    <b>🟠 移动云139:</b>
                    {% if cfg.openlist_host_139 %}<span style="color:#10b981; font-weight:bold;">配置已连接</span>
                    {% else %}<span style="color:#f43f5e; font-weight:bold;">未配置接口</span>{% endif %}
                </div>
                <div style="display:flex; flex-direction:column; gap:8px;">
                    <button type="button" onclick="syncOpenList('189', 'cas')" class="btn-purple" style="height:38px;">🔄 云端同步 (模式A: 稳健秒传)</button>
                    <button type="button" onclick="syncOpenList('189', 'cas_native')" class="btn-green" style="height:38px;">⚡ 云端同步 (模式B: 虚空直通)</button>
                    <button type="button" onclick="syncOpenList('139', 'cas')" class="btn-orange" style="height:38px;">🟠 云端同步 (移动云139 老模式)</button>
                    <button type="button" onclick="syncOpenList('139', 'cas_native')" style="background:#f59e0b; color:white; border:none; border-radius:6px; height:38px; cursor:pointer; font-weight:bold; transition: 0.2s;">🟠 云端同步 (139 原生直连)</button>
                    <button type="button" onclick="syncOpenList('direct', 'media')" class="btn-blue" style="height:38px;">🎬 云端同步 (常规真实视频)</button>
                    <button type="button" onclick="syncLocalCas()" style="background:#8b5cf6; color:white; border:none; border-radius:6px; height:38px; cursor:pointer; font-weight:bold; transition: 0.2s;" onmouseover="this.style.background='#7c3aed'" onmouseout="this.style.background='#8b5cf6'">🗂️ 批量扫描本地 CAS</button>
                    <button type="button" onclick="clearAllCache()" style="background:#ef4444; color:white; border:none; border-radius:6px; height:38px; cursor:pointer; font-weight:bold; transition: 0.2s;">🗑️ 一键清空189家庭/个人回收站</button>
                    <button type="button" onclick="clear139Recycle()" style="background:#ea580c; color:white; border:none; border-radius:6px; height:38px; cursor:pointer; font-weight:bold; transition: 0.2s; margin-top:5px;">🟠 一键清空139回收站</button>
                    <button type="button" onclick="checkin139()" style="background:#0d9488; color:white; border:none; border-radius:6px; height:38px; cursor:pointer; font-weight:bold; transition: 0.2s; margin-top:5px;">📅 立即执行 139 双号签到</button>
                </div>
            </div>
        </div>
        <div class="card">
            <h3>🔍 189 剧集 / 电影 CAS 有效性无痕体检 <span style="font-size:12px; color:#64748b; font-weight:normal;">(零流量 · 秒传实测防黑名单 · 完事自动清回收站 · 支持跨目录联动删 STRM + CAS)</span></h3>
            <div style="display:flex; gap:10px; flex-wrap:wrap; align-items:center; margin-bottom:12px;">
                <select id="h189Source" style="width:185px; margin-bottom:0;">
                    <option value="strm">📂 本地 STRM 目录 (推荐/全量)</option>
                    <option value="cas">📦 本地 CAS 源目录</option>
                </select>
                <input type="text" id="h189Query" placeholder="输入剧名或电影关键词（留空列出全部剧集目录）" style="flex:2; min-width:180px; margin-bottom:0;" onkeydown="if(event.key==='Enter'){event.preventDefault(); searchHealth189();}">
                <button type="button" onclick="searchHealth189()" class="btn-blue" style="width:auto; padding:10px 16px;">🔎 搜索目录</button>
            </div>
            <div style="display:flex; gap:10px; flex-wrap:wrap; align-items:center; margin-bottom:12px;">
                <select id="h189DirSelect" style="flex:1; min-width:220px; margin-bottom:0;">
                    <option value="">-- 请先点击「搜索目录」选择要体检的剧集或电影 --</option>
                </select>
                <button type="button" id="h189StartBtn" onclick="startHealth189()" class="btn-green" style="width:auto; padding:10px 16px;">⚡ 开始无痕体检</button>
                <button type="button" id="h189StopBtn" onclick="stopHealth189()" style="width:auto; padding:10px 14px; background:#64748b; display:none;">⏹️ 停止</button>
            </div>
            <div id="h189ProgressBox" style="display:none; background:#f8fafc; border:1px solid #e2e8f0; border-radius:8px; padding:12px;">
                <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:8px; margin-bottom:8px;">
                    <div id="h189Summary" style="font-size:13px; font-weight:600; color:#1e293b;"></div>
                    <div style="display:flex; gap:8px; align-items:center;">
                        <label style="display:flex; align-items:center; gap:4px; margin:0; font-size:12px; cursor:pointer; font-weight:normal;">
                            <input type="checkbox" id="h189ShowAll" onchange="renderHealth189Items()" style="width:14px; height:14px; margin:0;"> 显示全部集数
                        </label>
                        <button type="button" id="h189DelAllBtn" onclick="deleteAllDeadHealth189()" style="display:none; padding:5px 10px; font-size:12px; background:#ef4444;">🗑️ 一键联动删除全部失效项</button>
                    </div>
                </div>
                <div id="h189Current" style="font-size:12px; color:#64748b; margin-bottom:8px;"></div>
                <div id="h189List" style="font-size:12px; max-height:260px; overflow-y:auto; border-top:1px solid #e2e8f0; padding-top:6px;"></div>
            </div>
        </div>
        <div class="card">
         <h3>👥 Emby 邀请码管理（注册页：<a href="/register" target="_blank" style="color:#2563eb;">/register</a>）</h3>
         <div style="display:flex; gap:10px; flex-wrap:wrap; align-items:center; margin-bottom:12px;">
             <input type="text" id="invNote" placeholder="备注（如：给张三）" style="flex:2; min-width:140px; margin-bottom:0;">
             <input type="number" id="invMaxUses" value="1" min="1" max="50" title="单个码可用次数" style="width:85px; margin-bottom:0;">
             <input type="number" id="invCount" value="1" min="1" max="20" title="生成数量" style="width:85px; margin-bottom:0;">
             <button type="button" onclick="createInvites()" class="btn-green" style="width:auto; padding:10px 16px;">➕ 生成邀请码</button>
         </div>
         <div id="inviteList" style="font-size:13px; color:#475569; max-height:220px; overflow-y:auto;">加载中...</div>
        </div>
        <div class="card">
            <h3>⚙️ 综合配置中心</h3>
            <form method="POST" action="/admin/config">
            
                <div style="margin-bottom: 20px; padding: 15px; background: #fffbeb; border: 1px solid #fde68a; border-radius: 8px;">
                    <h4 style="color:#d97706; margin-top:0; border-bottom:none;">⚡ 模式 A：四核矩阵攻击队列 (容灾滑点)</h4>
                    <p style="font-size:12px; color:#b45309; margin-top:0; margin-bottom:10px;">当某个账号家庭云报错(如流量超标/null)，系统将根据此队列无缝退守至下一个可用云盘！</p>
                    <select name="mode_a_channel" style="border-color:#fcd34d;">
                        <option value="mix_f2p" {% if cfg.get('mode_a_channel', 'mix_f2p') == 'mix_f2p' %}selected{% endif %}>🔵🟣 混合双打：优先打空所有家庭云，无缝退守个人云</option>
                        <option value="mix_p2f" {% if cfg.get('mode_a_channel') == 'mix_p2f' %}selected{% endif %}>🟣🔵 混合双打：优先打空所有个人云，无缝退守家庭云</option>
                        <option value="family" {% if cfg.get('mode_a_channel') == 'family' %}selected{% endif %}>🔵 纯净模式：仅在 4 个家庭云间穿梭</option>
                        <option value="personal" {% if cfg.get('mode_a_channel') == 'personal' %}selected{% endif %}>🟣 纯净模式：仅在 4 个个人云间穿梭</option>
                    </select>
                </div>

                <div style="margin-bottom: 20px; padding: 15px; background: #f0f9ff; border: 1px solid #bae6fd; border-radius: 8px;">
                    <h4 style="color:#0369a1; margin-top:0; border-bottom:none;">⚡ 全局强制原生直通 (无视播放器选择)</h4>
                    <label style="display:flex; align-items:center; font-size:14px; color:#0c4a6e; cursor:pointer;">
                        <input type="checkbox" name="force_mode_b" value="true" {% if cfg.get('force_mode_b', '') | string | lower == 'true' %}checked{% endif %} style="width:20px; height:20px; margin-right:10px; margin-bottom:0;">
                        勾选此项，强行将所有189播放请求跃迁为原生直连 (模式B)！(关闭则遵循STRM参数)
                    </label>
                </div>

                <div style="margin-bottom: 20px; padding: 15px; background: #ecfdf5; border: 1px solid #a7f3d0; border-radius: 8px;">
                    <h4 style="color:#047857; margin-top:0; border-bottom:none;">🚀 多机上传引擎调度中心 (统一控制所有下载节点)</h4>
                    <p style="font-size:12px; color:#065f46; margin-top:0; margin-bottom:12px;">各下载/上传节点会自动通过内网拉取此开关与卡槽凭证；每台机器的 189 账号主次顺序可在各自脚本顶部 SLOT_189_PRIORITY 独立指定。</p>
                    <div style="display:grid; grid-template-columns: 1fr 1fr; gap:12px;">
                        <div>
                            <label>🔵 189 主盘上传方式</label>
                            <select name="upload_189_mode" style="border-color:#6ee7b7; margin-bottom:8px;">
                                <option value="native" {% if cfg.get('upload_189_mode', 'native') == 'native' %}selected{% endif %}>⚡ 原生直传 (默认：个人云优先，S3切家庭云，200G切下个个人云)</option>
                                <option value="openlist" {% if cfg.get('upload_189_mode') == 'openlist' %}selected{% endif %}>📦 OpenList 5244 中转上传</option>
                            </select>
                            <div style="display:flex; gap:10px; align-items:center;">
                                <label style="display:flex; align-items:center; font-size:12px; color:#065f46; cursor:pointer; margin-bottom:0; flex:1;">
                                    <input type="checkbox" name="upload_189_fallback_openlist" value="true" {% if cfg.get('upload_189_fallback_openlist', 'true') | string | lower == 'true' %}checked{% endif %} style="width:16px; height:16px; margin-right:6px; margin-bottom:0;">
                                    原生全部失败时回退 5244
                                </label>
                                <div style="display:flex; align-items:center; gap:5px;">
                                    <span style="font-size:12px; color:#065f46; font-weight:600;">线程:</span>
                                    <input type="number" name="upload_189_threads" value="{{ cfg.get('upload_189_threads', 4) }}" min="1" max="16" style="width:60px; padding:5px; margin-bottom:0;">
                                </div>
                            </div>
                        </div>
                        <div>
                            <label>🟠 139 备盘上传方式</label>
                            <select name="upload_139_mode" style="border-color:#6ee7b7; margin-bottom:8px;">
                                <option value="native" {% if cfg.get('upload_139_mode', 'native') == 'native' %}selected{% endif %}>⚡ 139 原生多线程直传 (默认)</option>
                                <option value="openlist" {% if cfg.get('upload_139_mode') == 'openlist' %}selected{% endif %}>📦 OpenList 5255 中转上传</option>
                            </select>
                            <label style="display:flex; align-items:center; font-size:12px; color:#065f46; cursor:pointer; margin-bottom:0;">
                                <input type="checkbox" name="upload_139_fallback_openlist" value="true" {% if cfg.get('upload_139_fallback_openlist', 'true') | string | lower == 'true' %}checked{% endif %} style="width:16px; height:16px; margin-right:6px; margin-bottom:0;">
                                139 原生失败时自动回退 5255
                            </label>
                        </div>
                    </div>
                </div>
                
                <div style="margin-bottom: 20px;">
                    <label>首发节点分配策略 (Hash推荐)</label>
                    <select name="cloud_strategy">
                        <option value="hash" {% if cfg.cloud_strategy == 'hash' %}selected{% endif %}>🔗 剧名哈希绑定 (多卡槽容灾滑点)</option>
                        <option value="random" {% if cfg.cloud_strategy == 'random' %}selected{% endif %}>🎲 完全随机散列 (多卡槽容灾滑点)</option>
                        <option value="slot1" {% if cfg.cloud_strategy == 'slot1' %}selected{% endif %}>🥇 优先【卡槽 1】(失败无缝退守其他号)</option>
                        <option value="slot2" {% if cfg.cloud_strategy == 'slot2' %}selected{% endif %}>🥈 优先【卡槽 2】(失败无缝退守其他号)</option>
                        <option value="slot3" {% if cfg.cloud_strategy == 'slot3' %}selected{% endif %}>🥉 优先【卡槽 3】(失败无缝退守其他号)</option>
                        <option value="slot4" {% if cfg.cloud_strategy == 'slot4' %}selected{% endif %}>💎 优先【卡槽 4 大号】(失败无缝退守其他号)</option>
                    </select>
                </div>

                <div class="grid">
                    <!-- ================= 左侧栏 ================= -->
                    <div>
                        <h3 style="margin-top:0; border:none;">❇️ 189卡槽区</h3>
                        {% for i in range(4) %}
                        {% set acc = cfg.accounts[i] if cfg.get('accounts') and i < cfg.accounts|length else {} %}
                        <div class="cloud-box">
                            <div style="display:flex; justify-content:space-between; align-items:center; gap:8px; margin-bottom:10px; flex-wrap:wrap;">
                                <div class="cloud-title" style="margin-bottom:0;">📌 核心装甲槽位 {{ i + 1 }} {% if i == 3 %}(支持外部Cookie免密注入){% endif %}</div>
                                <div style="display:flex; gap:6px;">
                                    <button type="button" onclick="open189QrModal({{ i }})" style="padding:4px 10px; font-size:12px; background:#0ea5e9;">📱 扫码登录</button>
                                    <button type="button" onclick="const b=document.getElementById('cookie_189_box_{{ i }}'); b.style.display=b.style.display==='none'?'block':'none';" style="padding:4px 10px; font-size:12px; background:#64748b;">🍪 手动Cookie</button>
                                </div>
                            </div>
                            <div id="cookie_189_box_{{ i }}" style="display:none; background:#fff; border:1px dashed #93c5fd; border-radius:6px; padding:10px; margin-bottom:12px;">
                                <textarea id="cookie_189_input_{{ i }}" rows="2" placeholder="粘贴浏览器抓取的 cloud.189.cn Cookie（含 COOKIE_LOGIN_USER）或 JSON，无需填密码" style="width:100%; padding:8px; border:1px solid #cbd5e1; border-radius:6px; box-sizing:border-box; font-size:12px; margin-bottom:8px; resize:vertical;"></textarea>
                                <button type="button" onclick="import189Cookie({{ i }})" style="padding:6px 12px; font-size:12px; background:#10b981; width:100%;">✅ 立即验证并导入卡槽 {{ i + 1 }} 凭证</button>
                            </div>
                            <div style="display:flex; gap:10px;">
                                <input type="text" name="acc_user_{{ i }}" value="{{ acc.get('username', '') }}" placeholder="天翼云账号 (扫码/Cookie模式可留空)">
                                <input type="password" name="acc_pwd_{{ i }}" value="{{ acc.get('password', '') }}" placeholder="天翼云密码 (扫码/Cookie模式建议留空)">
                            </div>
                            <div style="display:flex; gap:10px;">
                                <input type="text" name="acc_fam_id_{{ i }}" value="{{ acc.get('family_id', '') }}" placeholder="家庭云 Family ID">
                                <input type="text" name="acc_fam_fd_{{ i }}" value="{{ acc.get('family_folder_id', '') }}" placeholder="家庭云 目标目录 ID">
                            </div>
                            <div style="display:flex; gap:10px;">
                                <input type="text" name="acc_per_fd_{{ i }}" value="{{ acc.get('personal_folder_id', '') }}" placeholder="个人云 播放/临时目录 ID" style="margin-bottom:0;">
                                <input type="text" name="acc_cas_fd_{{ i }}" value="{{ acc.get('cas_folder_id', '') }}" placeholder="个人云 CAS 归档目录 ID (如 /189cas)" style="margin-bottom:0; border-color:#6ee7b7;">
                            </div>
                            <input type="hidden" name="acc_sk_{{ i }}" value="{{ acc.get('session_key', '') }}">
                            <input type="hidden" name="acc_cookie_{{ i }}" value="{{ acc.get('cookie', '') }}">
                        </div>
                        {% endfor %}

                        <h3 style="margin-top:20px; border:none;">📁 绝对物理隔离路径设置</h3>
                        
                        <div class="path-box" style="background:#fffbeb; border-color:#fde68a;">
                            <h4 style="color:#d97706;">📁 本地原始 CAS 库 (其他脚本下载存放处)</h4>
                            <label>本地 CAS 源目录</label>
                            <input type="text" name="local_cas_source_dir" value="{{ cfg.local_cas_source_dir }}" required style="margin-bottom:0;">
                        </div>

                        <div class="path-box" style="background:#f0fdf4; border-color:#bbf7d0;">
                            <h4 style="color:#166534;">🌐 189 模式A (家庭云稳健秒传)</h4>
                            <label>云端 CAS 库扫描源目录</label>
                            <input type="text" name="network_cas_path" value="{{ cfg.network_cas_path }}" required>
                            <label>模式A 本地 STRM 独立保存路径</label>
                            <input type="text" name="local_strm_dir" value="{{ cfg.local_strm_dir }}" required style="margin-bottom:0;">
                        </div>

                        <div class="path-box" style="border-color: #10b981; background: #ecfdf5;">
                            <h4 style="color:#059669;">⚡ 189 模式B (极速虚空直通)</h4>
                            <label>云端临时挂载目录 (虚空造物目标路径)</label>
                            <input type="text" name="network_cas_path_native" value="{{ cfg.network_cas_path_native }}" required>
                            <label>模式B 本地 STRM 独立保存路径</label>
                            <input type="text" name="local_strm_dir_native" value="{{ cfg.local_strm_dir_native }}" required style="margin-bottom:0;">
                        </div>

                        <div class="path-box" style="border-color: #0ea5e9; background: #f0f9ff;">
                            <h4 style="color:#0284c7;">🎬 189 常规媒体 (真实视频解析)</h4>
                            <label>云端常规视频库 扫描源目录</label>
                            <input type="text" name="network_media_path" value="{{ cfg.network_media_path }}" required>
                            <label>常规媒体 本地 STRM 独立保存路径</label>
                            <input type="text" name="local_strm_dir_media" value="{{ cfg.local_strm_dir_media }}" required style="margin-bottom:0;">
                        </div>

                        <!-- 💡 【移到左侧】全局基础与 API -->
                        <h3 style="margin-top:20px; border:none;">🌐 全局基础与 API</h3>
                        <div class="path-box">
                            <label>基础外网域名 (Server Host)</label>
                            <input type="text" name="server_host" value="{{ cfg.server_host }}" required>
                            <label>189 OpenList 接口地址 (例如 5244)</label>
                            <input type="text" name="openlist_host" value="{{ cfg.openlist_host }}" required>
                            <label>189 OpenList 授权 Token</label>
                            <input type="password" name="openlist_token" value="{{ cfg.openlist_token }}" placeholder="填入189 OpenList Token">
                            <div style="display: flex; gap: 10px; margin-bottom: 15px;">
                                <div style="flex: 1;"><label>绝对销毁倒计时 (秒)</label><input type="number" name="delete_delay" value="{{ cfg.delete_delay }}" style="margin-bottom:0;" required></div>
                                <div style="flex: 1;"><label>预加载长效护盾 (秒)</label><input type="number" name="shield_delay" value="{{ cfg.shield_delay }}" style="margin-bottom:0;" required></div>
                            </div>
                            <div style="margin-bottom: 0;">
                                <label style="display:inline-block; font-weight:bold;">🛡️ 网关直链保鲜期 (秒):</label>
                                <input type="number" name="link_expire" value="{{ cfg.get('link_expire', 120) }}" style="width:80px; padding:3px;">
                            </div>
                        </div>
                    </div>

                    <!-- ================= 右侧栏 ================= -->
                    <div>
                        <!-- 💡 139 移动云盘顶到最上面 -->
                        <h3 style="margin-top:0; border:none;"><span style="color:#ea580c;">🟠</span> 139 移动云盘设置</h3>
                        <div class="path-box" style="border-color: #f97316; background: #fff7ed;">
                            <label style="color:#2563eb;"><b>【139 独立原生直连】</b></label>
                            
                            <!-- 👇 下面这块是新增的下拉选择框，缩进完全对齐 👇 -->
                            <div style="margin-top: 10px; margin-bottom: 15px; padding: 10px; background: #fff; border: 1px solid #fdba74; border-radius: 6px;">
                                <label style="color:#ea580c; font-weight:bold; margin-bottom: 6px;">🎯 139 首发账号分配策略 (失败自动滑点兜底)</label>
                                <select name="yun139_strategy" style="border-color:#f97316; margin-bottom: 0;">
                                    <option value="slot1" {% if cfg.get('yun139_strategy', 'slot1') == 'slot1' %}selected{% endif %}>🥇 优先【卡槽 1 主号】(报错自动切换到卡槽 2)</option>
                                    <option value="slot2" {% if cfg.get('yun139_strategy', 'slot1') == 'slot2' %}selected{% endif %}>🥈 优先【卡槽 2 备用号】(直接测试2号 / 报错自动切回1号)</option>
                                </select>
                            </div>

                            <label>🌐 139 控制面网关域名 (用于彻底删除/清空回收站)</label>
                            <input type="text" name="yun139_control_host" value="{{ cfg.yun139_control_host }}" placeholder="例如: https://personal-kd-njs.yun.139.com" style="margin-bottom:10px; border: 1px solid #f97316;">
                            
                            <label>139 本地原始 CAS 库 (上游下载的 cas 存放处)</label>
                            <input type="text" name="local_cas_source_dir_139" value="{{ cfg.local_cas_source_dir_139 }}" style="margin-bottom:10px; border: 1px solid #f59e0b;">
                            
                            <label>💣 139 后台物理销毁延时 (秒，默认 14400)</label>
                            <input type="number" name="delete_delay_139" value="{{ cfg.delete_delay_139 }}" placeholder="例如：14400" style="margin-bottom:10px; border: 1px solid #ef4444;">
                            
                            <label>🛡️ 139 直链保鲜期 (秒，原生与老模式通用)</label>
                            <input type="number" name="yun139_link_expire" value="{{ cfg.get('yun139_link_expire', 7200) }}" placeholder="例如：7200" style="margin-bottom:10px; border: 1px solid #10b981;">
                            
                            <!-- ================= 🥇 卡槽 1 (主号) ================= -->
                            <div style="background: #f8fafc; border: 1px solid #e2e8f0; border-radius: 8px; padding: 15px; margin-bottom: 15px;">
                                <label style="color:#10b981; font-size:14px; border-bottom:1px solid #10b981; padding-bottom:5px; margin-bottom:10px;">🥇 139 主账号 (卡槽 1)</label>
                                
                                <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 5px;">
                                    <label style="margin-bottom: 0; color: #475569;">🍪 主号邮箱 Cookie</label>
                                    <span onclick="const t = document.getElementById('cookie_textarea_1'); t.style.display = t.style.display === 'none' ? 'block' : 'none';" style="cursor: pointer; color: #10b981; font-size: 12px; font-weight: bold; padding: 3px 8px; background: #d1fae5; border: 1px solid #6ee7b7; border-radius: 4px; transition: 0.2s;">[ 展开 / 折叠 ]</span>
                                </div>
                                <span style="font-size:12px; color:#666; display:block; margin-bottom:5px;">登录 mail.10086.cn 后抓取 (包含 Os_SSo_Sid 和 RMKEY)</span>
                                <textarea id="cookie_textarea_1" name="yun139_mail_cookie" rows="3" placeholder="主号 Cookie: key1=value1;" style="width:100%; padding:10px; border: 1px solid #10b981; border-radius:6px; margin-bottom:10px; box-sizing:border-box; resize: vertical; display: none;">{{ cfg.yun139_mail_cookie }}</textarea>
                                
                                <input type="text" name="yun139_phone" value="{{ cfg.yun139_phone }}" placeholder="主号 139 手机号" style="border-color:#10b981;">
                                <input type="password" name="yun139_password" value="{{ cfg.yun139_password }}" placeholder="主号 139 密码" style="border-color:#10b981;">
                                <input type="password" name="yun139_token" value="{{ cfg.yun139_token }}" placeholder="139 Base64 Token (老版授权备用，留空即可)" style="border-color:#10b981;">
                                
                                <!-- 👈 移到这里的专属目录 ID -->
                                <label style="color:#10b981; font-size:12px;">📁 主号专属临时缓存隔离目录 ID</label>
                                <input type="text" name="yun139_temp_folder_id" value="{{ cfg.yun139_temp_folder_id }}" placeholder="留空则默认存放根目录" style="border-color:#10b981; margin-bottom:0;">
                            </div>

                            <!-- ================= 🥈 卡槽 2 (备用号) ================= -->
                            <div style="background: #f5f3ff; border: 1px solid #ede9fe; border-radius: 8px; padding: 15px; margin-bottom: 10px;">
                                <label style="color:#8b5cf6; font-size:14px; border-bottom:1px solid #8b5cf6; padding-bottom:5px; margin-bottom:10px;">🥈 139 备用容灾号 (卡槽 2 - 主号报错时无缝接管)</label>
                                
                                <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 5px;">
                                    <label style="margin-bottom: 0; color: #475569;">🍪 备用号邮箱 Cookie</label>
                                    <span onclick="const t = document.getElementById('cookie_textarea_2'); t.style.display = t.style.display === 'none' ? 'block' : 'none';" style="cursor: pointer; color: #8b5cf6; font-size: 12px; font-weight: bold; padding: 3px 8px; background: #ede9fe; border: 1px solid #c4b5fd; border-radius: 4px; transition: 0.2s;">[ 展开 / 折叠 ]</span>
                                </div>
                                <span style="font-size:12px; color:#666; display:block; margin-bottom:5px;">如不启用容灾则直接留空即可</span>
                                <textarea id="cookie_textarea_2" name="yun139_mail_cookie_2" rows="3" placeholder="备用号 Cookie: key1=value1;" style="width:100%; padding:10px; border: 1px solid #8b5cf6; border-radius:6px; margin-bottom:10px; box-sizing:border-box; resize: vertical; display: none;">{{ cfg.get('yun139_mail_cookie_2', '') }}</textarea>
                                
                                <input type="text" name="yun139_phone_2" value="{{ cfg.get('yun139_phone_2', '') }}" placeholder="备用号 139 手机号" style="border-color:#8b5cf6;">
                                <input type="password" name="yun139_password_2" value="{{ cfg.get('yun139_password_2', '') }}" placeholder="备用号 139 密码" style="border-color:#8b5cf6;">
                                <input type="password" name="yun139_token_2" value="{{ cfg.get('yun139_token_2', '') }}" placeholder="备用号 139 Base64 Token (备用，留空即可)" style="border-color:#8b5cf6;">
                                
                                <!-- 👈 备用号的专属目录 ID -->
                                <label style="color:#8b5cf6; font-size:12px;">📁 备用号专属临时缓存隔离目录 ID</label>
                                <input type="text" name="yun139_temp_folder_id_2" value="{{ cfg.get('yun139_temp_folder_id_2', '') }}" placeholder="留空则默认存放根目录" style="border-color:#8b5cf6; margin-bottom:0;">
                            </div>
                            
                            <label>139 原生直连本地 STRM 独立保存路径</label>
                            <input type="text" name="local_strm_dir_139_native" value="{{ cfg.local_strm_dir_139_native }}" style="margin-bottom:15px; border: 1px solid #f59e0b;">
                            
                            <hr style="border:0; border-top:1px dashed #fdba74; margin-bottom:15px;">
                            
                            <label>139 OpenList 接口 (老模式用)</label>
                            <input type="text" name="openlist_host_139" value="{{ cfg.openlist_host_139 }}">
                            <label>139 OpenList 授权 Token</label>
                            <input type="password" name="openlist_token_139" value="{{ cfg.openlist_token_139 }}">
                            <label>云端 139 CAS 扫描源目录</label>
                            <input type="text" name="network_cas_path_139" value="{{ cfg.network_cas_path_139 }}">
                            <label>139 老模式本地 STRM 独立保存路径</label>
                            <input type="text" name="local_strm_dir_139" value="{{ cfg.local_strm_dir_139 }}" style="margin-bottom:0;">
                        </div>

                        <h3 style="margin-top:20px; border:none;">👥 Emby 自助注册设置</h3>
                        <div class="path-box" style="border-color:#93c5fd; background:#eff6ff;">
                            <label>是否开放邀请注册</label>
                            <select name="reg_enabled">
                                <option value="true" {% if cfg.get('reg_enabled', 'true') | string | lower == 'true' %}selected{% endif %}>✅ 开启（凭邀请码注册）</option>
                                <option value="false" {% if cfg.get('reg_enabled', 'true') | string | lower != 'true' %}selected{% endif %}>⛔ 关闭（暂停一切新注册）</option>
                            </select>
                            <label>权限模板账号名（在 Emby 建一个普通号配好媒体库，留空则默认全库）</label>
                            <input type="text" name="reg_template_user" value="{{ cfg.get('reg_template_user', '') }}" placeholder="例如: template_user">
                            <div style="display:flex; gap:10px;">
                                <div style="flex:1;"><label>Emby 总人数上限</label><input type="number" name="reg_max_users" value="{{ cfg.get('reg_max_users', 20) }}"></div>
                                <div style="flex:1;"><label>单号同时播放数</label><input type="number" name="reg_stream_limit" value="{{ cfg.get('reg_stream_limit', 2) }}"></div>
                            </div>
                            <label>注册成功后展示给用户的 Emby 连接地址</label>
                            <input type="text" name="reg_emby_url" value="{{ cfg.get('reg_emby_url', '') }}" placeholder="例如: https://emby.363689.xyz" style="margin-bottom:0;">
                        </div>

                        <!-- 💡 【移到右侧底部】消息推送 -->
                        <h3 style="margin-top:20px; border:none;">📱 消息推送</h3>
                        <div class="path-box">
                            <label>PushPlus Token (微信推送)</label><input type="text" name="pushplus_token" value="{{ cfg.pushplus_token }}" placeholder="留空则不推送">
                            <label>Telegram Bot Token</label><input type="text" name="tg_bot_token" value="{{ cfg.tg_bot_token }}">
                            <label>Telegram Chat ID</label><input type="text" name="tg_chat_id" value="{{ cfg.tg_chat_id }}">
                            <label>Telegram 代理地址 (Nekobox / Clash 等)</label><input type="text" name="tg_proxy" value="{{ cfg.get('tg_proxy', '') }}" placeholder="例如: http://127.0.0.1:7890 (留空则直连)" style="margin-bottom:0;">
                        </div>
                    </div>
                </div>
                <button type="submit" style="width:100%; margin-top:15px; font-size:16px;">💾 写入配置并重启双端引擎</button>
            </form>
        </div><div style="height: 40px;"></div>
    </div>
    <script>
        function syncOpenList(driveType, fileType='cas') { 
            let url = '/api/sync?drive=' + driveType + '&type=' + fileType;
            fetch(url).then(r => alert('同步指令已下发！请看上方日志。')); 
        }
        function syncLocalCas() { 
            if(confirm("将扫描本地配置的 CAS 目录，生成双轨 STRM，确认执行？")) {
                fetch('/api/sync_local').then(r => alert('本地扫描指令已下发！请看上方日志。')); 
            }
        }
        function clear139Recycle() { 
            if(confirm('⚠️ 确定要清空 139 移动云盘回收站吗？')) { 
                fetch('/api/clear_139', {method: 'POST'}).then(r => alert('🟠 139 回收站清理指令已下发！请看上方日志。')); 
            } 
        }
        function checkin139() {
            fetch('/api/checkin_139', {method: 'POST'}).then(r => alert('📅 139 双号签到指令已下发！请看上方系统控制台日志。'));
        }
        function clearAllCache() { if(confirm('⚠️ 确定要清空吗？')) { fetch('/api/clear_all', {method: 'POST'}).then(r => alert('🚀 核弹已发射！')); } }
        function fetchLogs() {
            fetch('/admin/logs').then(r => r.json()).then(logs => {
                const box = document.getElementById('logBoxSys');
                const oldScrollTop = box.scrollTop, oldScrollHeight = box.scrollHeight, clientHeight = box.clientHeight;
                box.innerHTML = logs.map(l => `<span class="log-time">[${l.time}]</span><span class="log-msg ${l.msg.includes('✅') ? 'log-SUCCESS' : 'log-' + l.level}">${l.msg}</span><br>`).join('');
                if (oldScrollHeight - clientHeight - oldScrollTop < 30) { box.scrollTop = box.scrollHeight; } else { box.scrollTop = oldScrollTop; }
            });
            fetch('/admin/logs_play').then(r => r.json()).then(logs => {
                const box = document.getElementById('logBoxPlay');
                const oldScrollTop = box.scrollTop, oldScrollHeight = box.scrollHeight, clientHeight = box.clientHeight;
                box.innerHTML = logs.map(l => `<span class="log-time">[${l.time}]</span><span class="log-msg ${l.msg.includes('✅') ? 'log-SUCCESS' : 'log-' + l.level}">${l.msg}</span><br>`).join('');
                if (oldScrollHeight - clientHeight - oldScrollTop < 30) { box.scrollTop = box.scrollHeight; } else { box.scrollTop = oldScrollTop; }
            });
        }
        function loadInvites() {
            fetch('/api/invites').then(r => r.json()).then(res => {
                const box = document.getElementById('inviteList');
                if (!res.data || res.data.length === 0) {
                    box.innerHTML = '<div style="color:#94a3b8; padding:8px 0;">暂无邀请码，点击上方按钮即可生成。</div>';
                    return;
                }
                box.innerHTML = res.data.map(it => {
                    const exhausted = it.used_count >= it.max_uses;
                    const badge = exhausted
                        ? '<span style="color:#94a3b8;">[已用完]</span>'
                        : `<span style="color:#10b981; font-weight:bold;">[可用 ${it.used_count}/${it.max_uses}]</span>`;
                    const users = it.used_by.length ? ` | 已注册: ${it.used_by.join(', ')}` : '';
                    return `<div style="display:flex; justify-content:space-between; align-items:center; padding:8px 6px; border-bottom:1px solid #e2e8f0; gap:8px;">
                        <div style="word-break:break-all;"><code>${it.code}</code> ${badge} <span style="color:#64748b;">${it.note ? '('+it.note+')' : ''}${users}</span></div>
                        <div style="display:flex; gap:6px; flex-shrink:0;">
                            ${exhausted ? '' : `<button type="button" onclick="copyInviteLink('${it.code}')" style="padding:4px 8px; font-size:12px; background:#0ea5e9;">复制链接</button>`}
                            <button type="button" onclick="deleteInvite('${it.code}')" style="padding:4px 8px; font-size:12px; background:#ef4444;">作废</button>
                        </div>
                    </div>`;
                }).join('');
            });
        }
        function createInvites() {
            const note = document.getElementById('invNote').value.trim();
            const max_uses = parseInt(document.getElementById('invMaxUses').value || '1');
            const count = parseInt(document.getElementById('invCount').value || '1');
            fetch('/api/invites/create', {
                method: 'POST',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({note, max_uses, count})
            }).then(r => r.json()).then(() => { document.getElementById('invNote').value = ''; loadInvites(); });
        }
        function deleteInvite(code) {
            if (!confirm('确定作废邀请码 ' + code + ' ？')) return;
            fetch('/api/invites/delete', {
                method: 'POST',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({code})
            }).then(() => loadInvites());
        }
        function copyInviteLink(code) {
            const url = window.location.origin + '/register?code=' + encodeURIComponent(code);
            if (navigator.clipboard) {
                navigator.clipboard.writeText(url).then(() => alert('已复制专属注册链接： ' + url));
            } else {
                prompt('请手动复制以下注册链接：', url);
            }
        }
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
            title.textContent = '📱 天翼云盘 App 扫码登录（卡槽 ' + (slotIdx + 1) + '）';
            img.style.display = 'none';
            img.src = '';
            status.style.color = '#2563eb';
            status.textContent = '正在向天翼云申请登录二维码...';
            modal.style.display = 'flex';

            fetch('/api/189_qr/start', {
                method: 'POST',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({slot: slotIdx})
            }).then(r => r.json()).then(res => {
                if (res.code !== 200 || !res.qr_img) {
                    status.style.color = '#ef4444';
                    status.textContent = '❌ 获取二维码失败：' + (res.msg || '未知错误');
                    return;
                }
                img.src = res.qr_img;
                img.style.display = 'block';
                status.textContent = '请打开手机天翼云盘 App 扫一扫确认登录...';
                const token = res.token;
                qrPollTimer = setInterval(() => {
                    fetch('/api/189_qr/poll', {
                        method: 'POST',
                        headers: {'Content-Type': 'application/json'},
                        body: JSON.stringify({token: token})
                    }).then(r => r.json()).then(pr => {
                        if (pr.status === 'waiting') {
                            status.style.color = '#2563eb';
                            status.textContent = pr.msg;
                        } else if (pr.status === 'scanned') {
                            status.style.color = '#d97706';
                            status.textContent = pr.msg;
                        } else if (pr.status === 'success') {
                            clearInterval(qrPollTimer); qrPollTimer = null;
                            status.style.color = '#10b981';
                            status.textContent = '✅ ' + pr.msg + ' 正在刷新页面...';
                            setTimeout(() => { window.location.href = '/admin?msg=' + encodeURIComponent(pr.msg); }, 1000);
                        } else {
                            clearInterval(qrPollTimer); qrPollTimer = null;
                            status.style.color = '#ef4444';
                            status.textContent = '❌ ' + (pr.msg || '二维码已失效');
                        }
                    }).catch(() => {});
                }, 2000);
            }).catch(err => {
                status.style.color = '#ef4444';
                status.textContent = '❌ 请求异常：' + err;
            });
        }
        function import189Cookie(slotIdx) {
            const el = document.getElementById('cookie_189_input_' + slotIdx);
            const raw = el.value.trim();
            if (!raw) { alert('请先粘贴 Cookie 内容！'); return; }
            fetch('/api/189_cookie', {
                method: 'POST',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({slot: slotIdx, cookie: raw})
            }).then(r => r.json()).then(res => {
                if (res.code === 200) {
                    alert('✅ ' + res.msg);
                    window.location.href = '/admin?msg=' + encodeURIComponent(res.msg);
                } else {
                    alert('❌ 导入失败：' + (res.msg || '未知错误'));
                }
            }).catch(e => alert('❌ 请求异常：' + e));
        }
        let h189PollTimer = null;
        let h189LastData = null;

        function searchHealth189() {
            const source = document.getElementById('h189Source').value;
            const q = document.getElementById('h189Query').value.trim();
            const sel = document.getElementById('h189DirSelect');
            sel.innerHTML = '<option value="">正在扫描目录...</option>';
            fetch('/api/health189/search?source=' + encodeURIComponent(source) + '&q=' + encodeURIComponent(q))
                .then(r => r.json()).then(res => {
                    if (res.code !== 200) {
                        sel.innerHTML = '<option value="">❌ ' + (res.msg || '搜索失败') + '</option>';
                        return;
                    }
                    const list = res.data || [];
                    if (list.length === 0) {
                        sel.innerHTML = '<option value="">未找到匹配目录，请换个关键词</option>';
                        return;
                    }
                    sel.innerHTML = list.map(it =>
                        `<option value="${it.rel_dir.replace(/"/g, '&quot;')}">${it.rel_dir} (${it.count} 个文件)</option>`
                    ).join('');
                }).catch(e => {
                    sel.innerHTML = '<option value="">❌ 请求异常: ' + e + '</option>';
                });
        }

        function startHealth189() {
            const source = document.getElementById('h189Source').value;
            const rel_dir = document.getElementById('h189DirSelect').value;
            if (!rel_dir) { alert('请先搜索并选择一个剧集或电影目录！'); return; }
            fetch('/api/health189/start', {
                method: 'POST',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({source, rel_dir})
            }).then(r => r.json()).then(res => {
                if (res.code !== 200) { alert('❌ ' + (res.msg || '启动失败')); return; }
                pollHealth189();
                if (!h189PollTimer) h189PollTimer = setInterval(pollHealth189, 1500);
            }).catch(e => alert('❌ 请求异常: ' + e));
        }

        function stopHealth189() {
            fetch('/api/health189/stop', {method: 'POST'}).then(() => pollHealth189());
        }

        function pollHealth189() {
            fetch('/api/health189/status').then(r => r.json()).then(res => {
                if (res.code !== 200 || !res.data) return;
                const d = res.data;
                h189LastData = d;
                const box = document.getElementById('h189ProgressBox');
                const startBtn = document.getElementById('h189StartBtn');
                const stopBtn = document.getElementById('h189StopBtn');

                if (!d.running && d.total === 0 && (!d.items || d.items.length === 0)) {
                    box.style.display = 'none';
                    return;
                }
                box.style.display = 'block';
                startBtn.disabled = !!d.running;
                stopBtn.style.display = d.running ? 'inline-block' : 'none';

                const statusBadge = d.running
                    ? '<span style="color:#2563eb;">⏳ 体检中</span>'
                    : '<span style="color:#10b981;">✅ 已结束</span>';
                document.getElementById('h189Summary').innerHTML =
                    `${statusBadge} <code>${d.rel_dir}</code> | 进度: ${d.checked}/${d.total} | ` +
                    `<span style="color:#10b981;">存活 ${d.ok_count}</span> · ` +
                    `<span style="color:#ef4444;">失效 ${d.dead_count}</span>` +
                    (d.error_count ? ` · <span style="color:#d97706;">异常 ${d.error_count}</span>` : '');
                document.getElementById('h189Current').textContent =
                    d.running && d.current_file ? ('当前检测: ' + d.current_file) : '';

                renderHealth189Items();

                if (!d.running && h189PollTimer) {
                    clearInterval(h189PollTimer);
                    h189PollTimer = null;
                }
            }).catch(() => {});
        }

        function renderHealth189Items() {
            if (!h189LastData) return;
            const items = h189LastData.items || [];
            const showAll = document.getElementById('h189ShowAll').checked;
            const deadUndeleted = items.filter(it => (it.status === 'dead' || it.status === 'blacklist') && !it.deleted);
            const delAllBtn = document.getElementById('h189DelAllBtn');
            delAllBtn.style.display = (!h189LastData.running && deadUndeleted.length > 0) ? 'inline-block' : 'none';
            delAllBtn.textContent = `🗑️ 一键联动删除全部失效项 (${deadUndeleted.length})`;

            const visible = showAll ? items : items.filter(it => it.status !== 'ok');
            const listEl = document.getElementById('h189List');
            if (visible.length === 0) {
                listEl.innerHTML = h189LastData.running
                    ? '<div style="color:#64748b; padding:6px 0;">暂未发现失效文件，持续检测中...</div>'
                    : '<div style="color:#10b981; font-weight:bold; padding:6px 0;">🎉 太棒了！该目录下已检文件在 189 秒传池中全部存活！</div>';
                return;
            }
            listEl.innerHTML = visible.map((it) => {
                const idx = items.indexOf(it);
                let tag = '<span style="color:#10b981; font-weight:bold;">[存活]</span>';
                if (it.status === 'blacklist') tag = '<span style="color:#dc2626; font-weight:bold;">[🚫黑名单]</span>';
                else if (it.status === 'dead') tag = '<span style="color:#ef4444; font-weight:bold;">[❌已掉种]</span>';
                else if (it.status === 'error') tag = '<span style="color:#d97706; font-weight:bold;">[异常]</span>';
                else if (it.status === 'skipped') tag = '<span style="color:#94a3b8;">[跳过]</span>';

                let actionBtn = '';
                if (it.status === 'dead' || it.status === 'blacklist') {
                    actionBtn = it.deleted
                        ? '<span style="color:#94a3b8; font-size:12px;">已清理</span>'
                        : `<button type="button" onclick="deleteOneHealth189(${idx})" style="padding:3px 8px; font-size:11px; background:#ef4444; flex-shrink:0;">🗑️ 联动删除</button>`;
                }
                return `<div style="display:flex; justify-content:space-between; align-items:center; gap:8px; padding:6px 4px; border-bottom:1px dashed #e2e8f0;">
                    <div style="word-break:break-all;">${tag} <b>${it.rel_path}</b> ${it.size_str ? '(' + it.size_str + ')' : ''} <span style="color:#64748b;">— ${it.msg}</span></div>
                    ${actionBtn}
                </div>`;
            }).join('');
        }

        function deleteOneHealth189(idx) {
            if (!h189LastData || !h189LastData.items || !h189LastData.items[idx]) return;
            const it = h189LastData.items[idx];
            if (!confirm(`确定联动删除失效文件？\n\n文件: ${it.rel_path}\n\n将同时清理本地模式A/B STRM 及同 MD5 的本地 CAS（不误删已重传的新洗码文件）。`)) return;
            _doDeleteHealth189([{abs_path: it.abs_path, md5: it.md5}]);
        }

        function deleteAllDeadHealth189() {
            if (!h189LastData || !h189LastData.items) return;
            const targets = h189LastData.items.filter(it => (it.status === 'dead' || it.status === 'blacklist') && !it.deleted)
                .map(it => ({abs_path: it.abs_path, md5: it.md5}));
            if (targets.length === 0) return;
            if (!confirm(`确定一键联动删除全部 ${targets.length} 个失效文件？\n\n将同时清理对应的本地 STRM（含模式A/B）及同 MD5 的本地 CAS。`)) return;
            _doDeleteHealth189(targets);
        }

        function _doDeleteHealth189(itemsPayload) {
            fetch('/api/health189/delete', {
                method: 'POST',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({items: itemsPayload})
            }).then(r => r.json()).then(res => {
                if (res.code === 200) {
                    alert('✅ ' + res.msg);
                    pollHealth189();
                } else {
                    alert('❌ ' + (res.msg || '删除失败'));
                }
            }).catch(e => alert('❌ 请求异常: ' + e));
        }

        pollHealth189();
        loadInvites();
        setInterval(fetchLogs, 2000); fetchLogs();
    </script>
    <div id="qr189Modal" style="display:none; position:fixed; inset:0; background:rgba(15,23,42,0.65); z-index:9999; align-items:center; justify-content:center; padding:16px;">
        <div style="background:#fff; border-radius:12px; max-width:340px; width:100%; padding:22px; text-align:center; box-shadow:0 20px 40px rgba(0,0,0,0.3);">
            <h3 id="qr189Title" style="margin:0 0 12px; font-size:15px; border:none; padding:0;">📱 天翼云盘扫码登录</h3>
            <img id="qr189Img" src="" alt="QR Code" style="width:210px; height:210px; margin:10px auto; border:1px solid #e2e8f0; border-radius:8px; display:none;">
            <div id="qr189Status" style="font-size:13px; font-weight:600; margin:12px 0; min-height:20px;"></div>
            <button type="button" onclick="close189QrModal()" style="background:#64748b; width:100%;">关闭窗口</button>
        </div>
    </div>
</body>
</html>
"""

@app_main.route('/admin')
def admin_index():
    cfg = read_config()
    with cache_lock: count = len(upload_cache)
    return render_template_string(ADMIN_HTML, cfg=cfg, cache_count=count, msg=request.args.get('msg'))

@app_main.route('/admin/logs')
def get_logs(): return jsonify(list(log_buffer_sys))

@app_main.route('/admin/logs_play')
def get_logs_play(): return jsonify(list(log_buffer_play))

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

    def login(self, account, password, cookie_str="", slot_idx=1):
        import requests
        logger.info(f"[139引擎] 开始执行 139 SSO 鉴权流程 (卡槽 {slot_idx} - 账号: {account})...")
        
        cfg = read_config()
        if not cookie_str: 
            suffix = "" if slot_idx == 1 else "_2"
            cookie_str = cfg.get(f"yun139_mail_cookie{suffix}", "").strip()

        sid = ""
        rmkey = ""
        
        if cookie_str:
            for part in cookie_str.split(";"):
                part = part.strip()
                if part.startswith("Os_SSo_Sid=") or part.startswith("Os_SSO_Sid="): sid = part[11:]
                elif part.startswith("RMKEY="): rmkey = part[6:]
            if sid and rmkey:
                logger.info(f"[139引擎] 🍪 成功从邮箱 Cookie 提取极速免签金牌...")

        if not sid or not rmkey:
            logger.warning(f"[139引擎] ⚠️ 未提取到完整 Cookie，尝试账号密码直登 (此方式极易触发滑块拦截)...")
            import http.cookiejar
            jar = http.cookiejar.CookieJar()
            opener = urllib.request.build_opener(urllib.request.HTTPCookieProcessor(jar))
            b64_acc = base64.b64encode(account.encode()).decode()
            cguid = str(int(time.time() * 1000))
            default_page = f"https://mail.10086.cn/default.html?s=1&v=0&u={b64_acc}&m=1&ec=S001&resource=indexLogin&clientid=1003&auto=on&cguid={cguid}"
            
            try: opener.open(urllib.request.Request(default_page, headers={"User-Agent": "Mozilla/5.0"}), timeout=30).read()
            except: pass
            
            mail_cookies = "; ".join(f"{c.name}={c.value}" for c in jar)
            form_data = urllib.parse.urlencode({
                "UserName": account, "passOld": "", "auto": "on",
                "Password": self._sha1_hex("fetion.com.cn:" + password),
                "webIndexPagePwdLogin": "1", "pwdType": "1",
                "clientId": "1003", "authType": "2",
            })
            
            req = urllib.request.Request("https://mail.10086.cn/Login/Login.ashx", data=form_data.encode(), method="POST", headers={
                "Content-Type": "application/x-www-form-urlencoded",
                "Cookie": mail_cookies, "Referer": default_page,
                "Origin": "https://mail.10086.cn", "User-Agent": "Mozilla/5.0"
            })
            
            class NoRedirect(urllib.request.HTTPRedirectHandler):
                def redirect_request(self, req, fp, code, msg, headers, newurl): return None
            no_redirect = urllib.request.build_opener(urllib.request.HTTPCookieProcessor(jar), NoRedirect())
            try:
                resp = no_redirect.open(req, timeout=30)
                location = resp.headers.get("Location", "")
            except urllib.error.HTTPError as e:
                location = e.headers.get("Location", "")
                
            sid_m = re.search(r"sid=([^&]+)", location)
            sid = sid_m.group(1) if sid_m else ""
            if not sid:
                for c in jar:
                    if c.name in ("Os_SSo_Sid", "Os_SSO_Sid"): sid = c.value
            if not sid: raise Exception("密码登录被官方风控拦截。请去浏览器抓取最新 Cookie！")
            
            for c in jar:
                if c.name == "RMKEY": rmkey = c.value

        if not sid or not rmkey: raise Exception("鉴权参数缺失：未获取到 sid 或 rmkey。")

        art_url = f"https://smsrebuild1.mail.10086.cn/setting/s?func={urllib.parse.quote('umc:getArtifact')}&sid={sid}&cguid={str(int(time.time() * 1000))}"
        xml_body = b"<object><int name=\"appId\">16</int><int name=\"envAuth\">1</int></object>"

        try:
            art_resp = requests.post(art_url, data=xml_body, headers={
                "Content-Type": "application/xml",
                "Cookie": f"RMKEY={rmkey}",
                "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/120.0.0.0"
            }, timeout=15)
            art_body = art_resp.text
        except Exception as e:
            raise Exception(f"获取 artifact 网络异常: {e}")

        m = re.search(r'"artifact"\s*:\s*"([^"]+)"', art_body) or \
            re.search(r'artifact\s*[:=]\s*"([^"]+)"', art_body) or \
            re.search(r'<string[^>]*name="artifact"[^>]*>\s*([^<]+)\s*</string>', art_body)

        if not m: raise Exception("未取到 artifact，请检查日志。")
        artifact = m.group(1).strip()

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
        }, timeout=30)

        txt = final_resp.text.strip()
        if txt.startswith("{"):
            layer1 = json.loads(txt)
        else:
            blob = base64.b64decode(txt)
            layer1 = json.loads(aes_cbc_decrypt(blob[16:], self.KEY1, blob[:16]))
            
        if not layer1.get("data"): raise Exception(f"兑换凭证失败: {layer1.get('msg', layer1)}")

        inner = aes_ecb_decrypt(bytes.fromhex(layer1["data"]), self.KEY2)
        final_data = json.loads(inner)

        auth_token = final_data.get("authToken", "")
        if not auth_token: raise Exception("最后一步兑换 authToken 失败！")

        account_ret = final_data.get("account", account)
        auth = base64.b64encode(f"pc:{account_ret}:{auth_token}".encode()).decode()
        self.cache_token(auth, account_ret, slot_idx)
        logger.info(f"[139引擎] ✅ 鉴权圆满成功！(卡槽 {slot_idx} 已就绪)")
        return auth

    # 100%保留你原来的函数名，外接老接口不出错
    def ensure_auth(self, slot_idx=1):
        cfg = read_config()
        # 1. 优先检查手动 Token
        if slot_idx == 1 and cfg.get("yun139_token"): return cfg["yun139_token"].strip()
        if slot_idx == 2 and cfg.get("yun139_token_2"): return cfg["yun139_token_2"].strip()
        
        token_file = self._get_token_cache_path(slot_idx)
        
        # 2. 检查本地缓存：只要距离过期还有 10 分钟以上，直接复用！
        if os.path.exists(token_file):
            try:
                with open(token_file, 'r', encoding='utf-8') as f:
                    d = json.load(f)
                auth = d.get("auth", "")
                if auth:
                    decoded = base64.b64decode(auth).decode()
                    exp = int(decoded.split(":")[2].split("|")[3]) // 1000
                    if exp - time.time() > 600:
                        return auth
            except:
                pass
        
        # 3. 确实没缓存或真过期了，才发起登录
        suffix = "" if slot_idx == 1 else "_2"
        acc = cfg.get(f"yun139_phone{suffix}")
        pwd = cfg.get(f"yun139_password{suffix}")
        cookie_str = cfg.get(f"yun139_mail_cookie{suffix}")
        
        if not acc and not cookie_str: 
            raise Exception(f"未配置 139 卡槽 {slot_idx}")
            
        logger.info(f"[139凭证] 卡槽 {slot_idx} 凭证已过期或不存在，执行登录...")
        return self.login(acc, pwd, cookie_str, slot_idx)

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
            token_file = self._get_token_cache_path(slot_idx)
            if os.path.exists(token_file):
                os.remove(token_file)
            auth = self.ensure_auth(slot_idx)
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
        except:
            # Token如果失效，删掉重取
            token_file = self._get_token_cache_path(slot_idx)
            os.path.exists(token_file) and os.remove(token_file)
            auth = self.ensure_auth(slot_idx)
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

def cleanup_worker(name, f_md5, fam_id, fold_id, session_key):
    try:
        with cache_lock:
            if f_md5 not in upload_cache: return
            expire_time = upload_cache[f_md5]['expire']
            
        expire_str = time.strftime("%H:%M:%S", time.localtime(expire_time))
        logger.info(f"[清理预约] 🕰️ 家庭云：预定于 {expire_str} 执行【{name}】清理任务。")
        
        extend_cnt = 0
        while True:
            with cache_lock:
                if f_md5 not in upload_cache: return
                expire_time = upload_cache[f_md5]['expire']
                meta = md5_play_meta.get(f_md5, {})
                
            now = time.time()
            if now >= expire_time:
                if extend_cnt < 12 and is_emby_playing(item_id=meta.get('item_id'), match_name=meta.get('orig_name') or name):
                    extend_cnt += 1
                    with cache_lock:
                        if f_md5 in upload_cache:
                            upload_cache[f_md5]['expire'] = time.time() + 900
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
            if f_md5 in upload_cache: del upload_cache[f_md5]
            md5_play_meta.pop(f_md5, None)
    finally:
        with cache_lock:
            active_cleanup_tasks.discard(('family', f_md5))

def personal_cleanup_worker(file_id, session_key, cookie, f_md5):
    try:
        with cache_lock:
            if f_md5 not in upload_cache: return
            expire_time = upload_cache[f_md5]['expire']
        
        expire_str = time.strftime("%H:%M:%S", time.localtime(expire_time))
        logger.info(f"[清理预约] 🕰️ 个人云：预定于 {expire_str} 执行文件销毁任务。")
        
        extend_cnt = 0
        while True:
            with cache_lock:
                if f_md5 not in upload_cache: return
                expire_time = upload_cache[f_md5]['expire']
                meta = md5_play_meta.get(f_md5, {})
            now = time.time()
            if now >= expire_time:
                if extend_cnt < 12 and is_emby_playing(item_id=meta.get('item_id'), match_name=meta.get('orig_name')):
                    extend_cnt += 1
                    with cache_lock:
                        if f_md5 in upload_cache:
                            upload_cache[f_md5]['expire'] = time.time() + 900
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
            if f_md5 in upload_cache: del upload_cache[f_md5]
            md5_play_meta.pop(f_md5, None)
    finally:
        with cache_lock:
            active_cleanup_tasks.discard(('personal', f_md5))

def start_cleanup_once(c_type, f_md5, real_fid, safe_name, fam_id, fam_fd, target_sk, target_cookie):
    """防重复启动清理线程：同一通道+同一文件仅允许存在一个倒计时线程"""
    cleanup_key = (c_type, f_md5)
    with cache_lock:
        if cleanup_key in active_cleanup_tasks:
            return
        active_cleanup_tasks.add(cleanup_key)
    if c_type == 'personal':
        threading.Thread(target=personal_cleanup_worker, args=(real_fid, target_sk, target_cookie, f_md5), daemon=True).start()
    else:
        threading.Thread(target=cleanup_worker, args=(safe_name, f_md5, fam_id, fam_fd, target_sk), daemon=True).start()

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
    
    if str(cfg.get('force_mode_b', 'false')).lower() == 'true' and cas and drive_type == '189':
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
            with cache_lock:
                prev_meta = md5_play_meta.get(f_md5, {})
                md5_play_meta[f_md5] = {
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
            # 👈 正则中加入了 HDRVivid
            tag_pattern = r'(?i)\b(1080p|2160p|4K|8K|DV|DoVi|HQ|HDRVivid|HDR10\+|HDR10|HDR|SDR|IQ|HFR|10bit|8bit|WEB-DL|WEBRip|BluRay|BDRip|Remux|HDTV|AAC|EAC3|AC3|DDP|DTS-HD\s?MA|DTS-HD|DTS|TrueHD|Atmos|FLAC|APE|H\.?26[45]|x\.?26[45]|AVC|HEVC)\b'
            
            for t in re.findall(tag_pattern, base_safe_name + " " + show_name_from_url):
                t_u = t.upper().replace('.', '').replace(' ', '')
                # 归一化标准名
                if t_u == '1080P': t_u = '1080p'
                elif t_u == '2160P': t_u = '2160p'
                elif t_u in ['X264', 'H264', 'AVC']: t_u = 'H264'
                elif t_u in ['X265', 'H265', 'HEVC']: t_u = 'H265'
                elif t_u == 'DOVI': t_u = 'DV'
                elif t_u == 'HDRVIVID': t_u = 'HDRVivid'  # 👈 新增 HDRVivid 大小写规范化
                elif t_u == 'DTS-HDMA': t_u = 'DTS-HD.MA'
                elif t_u == 'TRUEHD': t_u = 'TrueHD'
                elif t_u == 'WEB-DL': t_u = 'WEB-DL'
                if t_u not in tags: tags.append(t_u)
                    
            tag_str = "." + ".".join(tags) if tags else ""
            
            # 7. 终极组合：剧名 + 标签 + 扩展名
            safe_name = safe_name + tag_str + ext
            
            # --- 冲突检测（保留原逻辑） ---
            with cache_lock:
                name_collided = any(v.get('fid') != 'processing' and f_md5 != k and safe_name == (v.get('show_name') + ext if 'show_name' in v else "") for k, v in upload_cache.items())
                if name_collided:
                    size_tag = f".{human_size.replace(' ', '')}"
                    safe_name = safe_name[:-len(ext)] + size_tag + ext if safe_name.endswith(ext) else safe_name + size_tag + ext
            # =========================================================

            current_time = time.time()
            download_url = None
            is_processing_by_others = False
            
            with cache_lock:
                if f_md5 in upload_cache:
                    cached_data = upload_cache[f_md5]
                    if cached_data.get('download_url'):
                        link_expire_sec = int(cfg.get('link_expire', 120))
                        if current_time - cached_data.get('url_time', 0) < link_expire_sec:
                            download_url = cached_data['download_url']
                        else:
                            logger.info(f"[票据过期] 距离上次获取已超 {link_expire_sec} 秒，强行作废，提取新鲜直链...")
                            upload_cache[f_md5]['download_url'] = None
                    else:
                        is_processing_by_others = True

            if is_processing_by_others and not download_url:
                for _ in range(50):
                    time.sleep(0.2)
                    with cache_lock:
                        if f_md5 in upload_cache and upload_cache[f_md5].get('download_url'):
                            download_url = upload_cache[f_md5]['download_url']
                            break

            if not download_url and not is_processing_by_others:
                with cache_lock: upload_cache[f_md5] = {'fid': 'processing', 'expire': current_time + cfg.get('delete_delay', 600), 'download_url': None}
                
                valid_accs = []
                for i, acc in enumerate(cfg.get('accounts', [])):
                    fam_valid = bool(acc.get('family_id') and acc.get('family_folder_id'))
                    per_valid = bool(acc.get('personal_folder_id'))
                    can_login = bool((acc.get('username') and acc.get('password')) or i == 3 or os.path.exists(os.path.join(DB_DIR, f'cookies_{i+1}.json')))
                    if (fam_valid or per_valid) and (acc.get('session_key') or can_login):
                        valid_accs.append((i, acc))
                
                if not valid_accs: return "未配置任何有效网盘卡槽", 500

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
                search_sequence = []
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
                        target_sk, target_cookie = refresh_account_logic(s_idx, cfg)
                        if not target_sk: continue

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
                                upload_cache[f_md5]['fid'] = real_fid
                                upload_cache[f_md5]['download_url'] = download_url
                                upload_cache[f_md5]['url_time'] = current_time
                                upload_cache[f_md5]['is_personal'] = (c_type == 'personal')
                            start_cleanup_once(c_type, f_md5, real_fid, safe_name, fam_id, fam_fd, target_sk, target_cookie)
                            break

                    except Exception as e:
                        err_str = str(e).lower()
                        if "black list" in err_str or "security check" in err_str:
                            logger.error(f"[{log_tag}版权拦截] 黑名单限制，强制阻断！")
                            break 
                            
                        elif is_189_auth_error(e):
                            logger.warning(f"[{log_tag}凭证失效] 尝试执行自愈...")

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
                                            upload_cache[f_md5]['fid'] = real_fid
                                            upload_cache[f_md5]['download_url'] = download_url
                                            upload_cache[f_md5]['url_time'] = current_time
                                            upload_cache[f_md5]['is_personal'] = (c_type == 'personal')
                                        start_cleanup_once(c_type, f_md5, real_fid, safe_name, fam_id, fam_fd, target_sk, target_cookie)
                                        break
                                except Exception as e2:
                                    logger.error(f"[{log_tag}自愈后重试依然失败]: {e2}。切换至下一通道...")
                                    continue
                        else:
                            logger.warning(f"[{log_tag}遭遇拦截] 报错: {e}。🚨 触发队列滑点：无缝切换至下一个卡槽通道...")
                            continue

                if not download_url:
                    with cache_lock:
                        if f_md5 in upload_cache: del upload_cache[f_md5]
                    raise Exception("攻击队列执行完毕，所有卡槽节点均无法承载该文件！")
            
            if download_url:                   
                parsed = urllib.parse.urlparse(download_url)
                is_p = False
                with cache_lock:
                    if f_md5 in upload_cache: is_p = upload_cache[f_md5].get('is_personal', False)
                
                now_t = time.time()
                if now_t - print_throttle_cache.get(f"play_{f_md5}", 0) > 15:
                    logger.info(f"[播放放行] 节点({'个人云' if is_p else '家庭云'}): {parsed.netloc} | 地址: {truncate_url(download_url)}")
                    print_throttle_cache[f"play_{f_md5}"] = now_t
                    
                return redirect(download_url, code=302)

        except Exception as e:
            logger.error(f"❌ 模式A 处理异常: {e}")
            with cache_lock:
                if 'f_md5' in locals() and f_md5 in upload_cache and upload_cache[f_md5].get('fid') == 'processing':
                    del upload_cache[f_md5]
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

@functools.lru_cache(maxsize=256)
def get_emby_item_path(item_id, media_source_id=None):
    clean_media_id = str(media_source_id).replace('mediasource_', '').strip() if media_source_id else None
    query_ids = f"{clean_media_id},{item_id}" if clean_media_id else item_id
    
    def _extract_path(api_key, desc):
        url = f"{EMBY_HOST}/emby/Items?Ids={query_ids}&Fields=Path,MediaSources&api_key={api_key}"
        try:
            res = emby_session.get(url, timeout=3)
            if res.status_code == 200:
                items = res.json().get('Items', [])
                if clean_media_id:
                    for item in items:
                        if str(item.get('Id')) == clean_media_id: return item.get('Path', ''), f"{desc}-精准匹配"
                        for source in item.get('MediaSources', []):
                            if str(source.get('Id')) == clean_media_id: return source.get('Path', item.get('Path', '')), f"{desc}-精准匹配"
                if items:
                    sources = items[0].get('MediaSources', [])
                    if sources: return sources[0].get('Path', ''), f"{desc}-默认版本"
                    return items[0].get('Path', ''), f"{desc}-兜底主路径"
        except: pass
        return None, None

    res_path, res_desc = _extract_path(API_KEY_LINUX, "Linux(主力)")
    if res_path: return res_path, res_desc
    return _extract_path(API_KEY_APP, "APP(备用)")

def handle_playback_info(item_id):
    """拦截未探测 .strm 的 PlaybackInfo，跳过 Emby 同步 ffprobe 阻塞，加速 VidHub 首次起播"""
    def _proxy_raw_to_emby():
        target_url = f"{EMBY_HOST}{request.full_path.rstrip('?')}"
        fwd_headers = {k: v for k, v in request.headers if k.lower() not in ('host', 'content-length', 'accept-encoding')}
        fwd_headers['Accept-Encoding'] = 'identity'
        r = requests.request(method=request.method, url=target_url, headers=fwd_headers, data=request.get_data(), timeout=15)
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

        # 自动捕获 Emby API Key 供清理续命使用
        _capture_emby_key_from_request()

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
                logger.info(f"[劫持放行] {version} -> {file_name}")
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
    """优先使用主力 Linux API Key，失败自动回退备用 Key"""
    keys = [k for k in (API_KEY_LINUX, API_KEY_APP) if k]
    last_err = "未配置 Emby API Key"
    for k in keys:
        try:
            sep = '&' if '?' in path else '?'
            url = f"{EMBY_HOST}{path}{sep}api_key={k}"
            r = emby_session.request(method, url, json=json_body, timeout=timeout)
            if r.status_code in (200, 204):
                return r
            last_err = f"HTTP {r.status_code}: {r.text[:120]}"
        except Exception as e:
            last_err = str(e)
    raise Exception(last_err)

REGISTER_HTML = """
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>Emby 账号自助注册</title>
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
                    info += '<br>现在可以直接在 Emby 客户端登录观影。';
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
    created = []
    with invite_lock:
        invites = _load_invites()
        for _ in range(count):
            code = "EMBY-" + secrets.token_hex(4).upper()
            invites[code] = {
                "created_at": int(time.time()),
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

        tpl_name = str(cfg.get('reg_template_user', '')).strip().lower()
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

        # 6. 核销邀请码并保存
        inv["used_count"] = inv.get("used_count", 0) + 1
        inv.setdefault("used_by", []).append(f"{username} ({time.strftime('%m-%d %H:%M')})")
        _save_invites(invites)

    note_str = inv.get("note", "") or "无"
    logger.info(f"[自助注册] ✅ 新用户 {username} 开通成功 (邀请码: {invite_code} | 备注: {note_str} | IP: {client_ip})")
    send_push(
        "🎉 Emby 新用户注册成功",
        f"用户名：<b>{username}</b><br>邀请码：{invite_code}（备注：{note_str}）<br>来源 IP：{client_ip}<br>当前总用户数：{len(users) + 1}/{max_users}"
    )

    return jsonify({
        "code": 200,
        "msg": "注册成功",
        "username": username,
        "emby_url": cfg.get('reg_emby_url', '').strip()
    })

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
        '/api/189_qr',
        '/api/189_cookie',
        '/api/sync',
        '/api/sync_local',
        '/api/health189',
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
            
            if has_checked:
                logger.info("✅ [巡逻完毕] 本轮健康体检结束，所有卡槽运转正常。")
                
        except Exception as e: 
            logger.error(f"❌ [巡逻异常]: {e}")
            
        time.sleep(3600) 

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

if __name__ == '__main__':
    logger.info("[管家启动] 双端引擎 V10.1 启动完毕！")
    threading.Thread(target=keep_alive_worker, daemon=True).start()
    threading.Thread(target=daily_checkin_139_worker, daemon=True).start()
    t1 = threading.Thread(target=run_main)
    t2 = threading.Thread(target=run_302)
    t1.start()
    t2.start()
    t1.join()
    t2.join()
```