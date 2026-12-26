---

title: "Termux之AutoTG.py"

author: "xxsky"

type: "posts"

date: 2026-05-12T19:31:24+08:00

subtitle: ""

image: ""

tags:
  - 技术
  - 学习

---

咱们利用 Python 的 Pyrogram 库作为接头人伪装成 TG 客户端（或 Bot），直接从 TG 服务器实时拉取视频流数据块（Chunk），拿到一块就立刻通过异步管道通过 PUT 请求直接灌入 Openlist 的上传接口 (/api/fs/put)。

<!--more-->
### 一、安装环境
在 Termux 里安装所需的现代异步网络库：
```
pip install pyrogram tgcrypto httpx
```

### 二、Telegram 的 API_ID 和 API_HASH

手把手拿下 Telegram 的 API_ID 和 API_HASH

Telegram 官方要求任何第三方自动化脚本（无论是普通客户端还是 Bot）必须绑定一组开发者身份凭证。申请过程完全免费，但必须走官方开发者后台。

📝 极简申请步骤

1.准备高稳定全局网络：打开你的代理软件（务必开启全局路由模式，避开频繁抖动的免费 CDN 节点，确保访问顺畅）。

2.进入官方后台：浏览器直接打开开发者门户网址 👉 [my.telegram.org](https://my.telegram.org/auth)

3.安全登录：

* 在输入框填入你绑定的 Telegram 手机号（务必带上国际区号，例如中国大陆号码填 +86138xxxx）。

* 点击 Next 后，千万别等短信，直接打开你的 Telegram 客户端，官方服务号（Service Notifications）会实时发给你一串长文本验证码。复制粘贴回网页完成登录。

4.进入开发配置：登录成功后，点击页面核心菜单里的 API development tools。

5.填写应用表单（首次进入需创建应用）：

* App title：随便起个名字（比如 AutoLeecherPro）。

* Short name：必须全网唯一，且只能用纯英文字母和数字（比如 mytermuxleecher2026）。

* URL：直接留空不管。

* Platform：下拉选择 Desktop 或 Android 均可。

* Description：留空，直接点击底部的 Create application 提交。

6.提取终极密钥：

* 提交成功后，页面当场刷新，显示出你的 App api_id（一串纯数字）和 App api_hash（一串极长的混合字符）。

* ⚠️ 铁律：直接把这两个值复制贴进咱们脚本的配置项里。绝对绝不泄露给任何人，这是你账号操控权的底层凭证。

### 三、autotg.py

1.脚本：
```
import os
import re
import time
import json
import math
import hmac
import uuid
import socket
import asyncio
import datetime
from urllib.parse import quote, urlparse
import httpx
import random
import string
import hashlib
import base64
import threading
from concurrent.futures import ThreadPoolExecutor

# 强制 IPv4，避免优先走 IPv6 连接天翼上传节点出现静默卡死
_orig_getaddrinfo = socket.getaddrinfo
def _ipv4_getaddrinfo(host, port, family=0, type=0, proto=0, flags=0):
    res = _orig_getaddrinfo(host, port, family, type, proto, flags)
    v4 = [r for r in res if r[0] == socket.AF_INET]
    return v4 if v4 else res
socket.getaddrinfo = _ipv4_getaddrinfo

# 🔥 必须放在导入 pyrogram 之前！修复 Python 3.12+ 兼容性问题
try:
    asyncio.get_running_loop()
except RuntimeError:
    asyncio.set_event_loop(asyncio.new_event_loop())

from pyrogram import Client, filters, enums, idle
import logging
import shutil

# =================================================================
# ⚙️ 核心网关、路径与凭证配置区域 (对齐 casplay + qbt_delivery 架构)
# =================================================================
API_ID = 33349348
API_HASH = "44bde7f01d2b6001589c28cea93716af"

COMMAND_CENTER_CHAT = "@xxskyemby_bot"

# --- 189 配置 (端口 5244，作为原生直传兜底回退) ---
OLIST_URL = "http://127.0.0.1:5244"
OLIST_TOKEN = "openlist-a87614da-32dd-4b80-9150-6447de823da8f33x53ymkrx0aPKG0HUcsFHmjFRYTKFhSADLRhoQLkXa7ogaiByhWRNEXCjpblp9"

# --- 139 配置 (端口 5255，作为原生直传兜底回退) ---
OLIST_139_URL = "http://127.0.0.1:5255"
OLIST_139_TOKEN = "openlist-f5178f57-0d47-4d4a-8031-81fdd386cdc0FRIGOBWFTT8aGBl37PJAgdbhVXpxnvI4O2bnsTvR3cL09O5h6cRqgeJhDo48kYQt"
CLOUD_DIR_139 = "/139/139cas"

# --- 139 原生多线程直传配置 (留空则自动回退 5255 OpenList) ---
YUN139_PHONE = ""
YUN139_MAIL_COOKIE = ""
YUN139_TOKEN = "cGM6MTczMDczNzM3MDA6dXlGS0l1bHF8MXxSQ1N8MTc5ODcxMjc2NjUwM3xRblRVZ2FpQmxxVURBcl8xeGhkdDRTYmpQRkluTmpjWnEuekxBNkFFUDVldEVFa0pzREh0VmQ2dG5QSjFuWHRrVnBHZ2xiVWcyT3JXY2l4U2dwZ0FHVDVpTlpyT3hFZGhwWmNXOU1tWVhsOWEzOVhPcEk1MHFYd1FfUTdteHhXVkxTOUFxVG96STNPUmNDZEFYWkFkeUtndXNsTVd1MTIudlhROFJiVUNRcnMt"
YUN139_TEMP_FOLDER_ID = ""
YUN139_CAS_FOLDER_ID = "FrlgXmTNbFU39fNw6V7NPSbWwhdmpWzLN"
YUN139_UPLOAD_THREADS = 1

# --- 189 原生直传与多机主次调度配置 (连上主服 5000 时开关以主服后台为准) ---
UPLOAD_189_MODE = "native"
UPLOAD_189_FALLBACK_OPENLIST = True
UPLOAD_189_THREADS = 4
SLOT_189_PRIORITY = [4, 1, 2, 3]

# --- 139 上传模式兜底默认值 ---
UPLOAD_139_MODE = "native"
UPLOAD_139_FALLBACK_OPENLIST = True

# 🔥 端口严格分流：5000 负责配置/探测/片池/日志，5555 负责 189/139 本地刮削与刷新
STEWARD_BASE_URL = "http://127.0.0.1:5000"
HARVEST_BASE_URL = "http://127.0.0.1:5555"

BASE_DIR = os.path.dirname(os.path.abspath(__file__))
TG_ROUTE_DB = os.path.join(BASE_DIR, "tg_manual_routes.json")
LOCAL_TEMP_DIR = os.path.join(BASE_DIR, "tg_temp")
TG_LISTENER_DB = os.path.join(BASE_DIR, "tg_listener_config.json")
TG_HISTORY_DB = os.path.join(BASE_DIR, "tg_download_history.json")
os.makedirs(LOCAL_TEMP_DIR, exist_ok=True)

TMDB_API_KEY = "9c88e18e43543c8ff195c631aaa0d2fa"
START_TIME = time.time()

TG_SETTINGS_DB = os.path.join(BASE_DIR, "tg_settings.json")

# ----------------------- 你的代理 -----------------------
TG_PROXY = {
    "scheme": "http",
    "hostname": "127.0.0.1",
    "port": 7890
}

def get_mount_root():
    if os.path.exists(TG_SETTINGS_DB):
        try:
            with open(TG_SETTINGS_DB, "r", encoding="utf-8") as f:
                return json.load(f).get("mount_root", "/177/189cas").rstrip("/")
        except: pass
    return "/177/189cas"

def set_mount_root(path):
    settings = {}
    if os.path.exists(TG_SETTINGS_DB):
        try:
            with open(TG_SETTINGS_DB, "r", encoding="utf-8") as f:
                settings = json.load(f)
        except: pass
    settings["mount_root"] = path.rstrip("/")
    with open(TG_SETTINGS_DB, "w", encoding="utf-8") as f:
        json.dump(settings, f, ensure_ascii=False, indent=2)

# =================================================================
# 🟠 139 移动云盘原生多线程直传引擎
# =================================================================
_139_SBOX = (
0x63,0x7c,0x77,0x7b,0xf2,0x6b,0x6f,0xc5,0x30,0x01,0x67,0x2b,0xfe,0xd7,0xab,0x76,0xca,0x82,0xc9,0x7d,0xfa,0x59,0x47,0xf0,0xad,0xd4,0xa2,0xaf,0x9c,0xa4,0x72,0xc0,
0xb7,0xfd,0x93,0x26,0x36,0x3f,0xf7,0xcc,0x34,0xa5,0xe5,0xf1,0x71,0xd8,0x31,0x15,0x04,0xc7,0x23,0xc3,0x18,0x96,0x05,0x9a,0x07,0x12,0x80,0xe2,0xeb,0x27,0xb2,0x75,
0x09,0x83,0x2c,0x1a,0x1b,0x6e,0x5a,0xa0,0x52,0x3b,0xd6,0xb3,0x29,0xe3,0x2f,0x84,0x53,0xd1,0x00,0xed,0x20,0xfc,0xb1,0x5b,0x6a,0xcb,0xbe,0x39,0x4a,0x4c,0x58,0xcf,
0xd0,0xef,0xaa,0xfb,0x43,0x4d,0x33,0x85,0x45,0xf9,0x02,0x7f,0x50,0x3c,0x9f,0xa8,0x51,0xa3,0x40,0x8f,0x92,0x9d,0x38,0xf5,0xbc,0xb6,0xda,0x21,0x10,0xff,0xf3,0xd2,
0xcd,0x0c,0x13,0xec,0x5f,0x97,0x44,0x17,0xc4,0xa7,0x7e,0x3d,0x64,0x5d,0x19,0x73,0x60,0x81,0x4f,0xdc,0x22,0x2a,0x90,0x88,0x46,0xee,0xb8,0x14,0xde,0x5e,0x0b,0xdb,
0xe0,0x32,0x3a,0x0a,0x49,0x06,0x24,0x5c,0xc2,0xd3,0xac,0x62,0x91,0x95,0xe4,0x79,0xe7,0xc8,0x37,0x6d,0x8d,0xd5,0x4e,0xa9,0x6c,0x56,0xf4,0xea,0x65,0x7a,0xae,0x08,
0xba,0x78,0x25,0x2e,0x1c,0xa6,0xb4,0xc6,0xe8,0xdd,0x74,0x1f,0x4b,0xbd,0x8b,0x8a,0x70,0x3e,0xb5,0x66,0x48,0x03,0xf6,0x0e,0x61,0x35,0x57,0xb9,0x86,0xc1,0x1d,0x9e,
0xe1,0xf8,0x98,0x11,0x69,0xd9,0x8e,0x94,0x9b,0x1e,0x87,0xe9,0xce,0x55,0x28,0xdf,0x8c,0xa1,0x89,0x0d,0xbf,0xe6,0x42,0x68,0x41,0x99,0x2d,0x0f,0xb0,0x54,0xbb,0x16)
_139_INV_SBOX = [0] * 256
for _i139, _v139 in enumerate(_139_SBOX):
    _139_INV_SBOX[_v139] = _i139
_139_INV_SBOX = tuple(_139_INV_SBOX)
_139_RCON = (0x01,0x02,0x04,0x08,0x10,0x20,0x40,0x80,0x1b,0x36,0x6c,0xd8,0xab,0x4d)

def _139_xtime(a): return (((a << 1) ^ 0x1b) & 0xff) if (a & 0x80) else (a << 1)
def _139_mul(a, b):
    r = 0
    for _ in range(8):
        if b & 1: r ^= a
        a = _139_xtime(a)
        b >>= 1
    return r

def _139_expand_key(key):
    nk = len(key) // 4
    nr = nk + 6
    kc = [list(key[i:i+4]) for i in range(0, len(key), 4)]
    for i in range(nk, 4 * (nr + 1)):
        t = list(kc[i-1])
        if i % nk == 0:
            t = [_139_SBOX[b] for b in (t[1:] + t[:1])]
            t[0] ^= _139_RCON[i // nk - 1]
        elif nk > 6 and i % nk == 4:
            t = [_139_SBOX[b] for b in t]
        kc.append([kc[i-nk][j] ^ t[j] for j in range(4)])
    return [sum(kc[r*4:(r+1)*4], []) for r in range(nr + 1)], nr

def _139_shift_rows(s):
    s[1],s[5],s[9],s[13] = s[5],s[9],s[13],s[1]
    s[2],s[6],s[10],s[14] = s[10],s[14],s[2],s[6]
    s[3],s[7],s[11],s[15] = s[15],s[3],s[7],s[11]

def _139_inv_shift_rows(s):
    s[1],s[5],s[9],s[13] = s[13],s[1],s[5],s[9]
    s[2],s[6],s[10],s[14] = s[10],s[14],s[2],s[6]
    s[3],s[7],s[11],s[15] = s[7],s[11],s[15],s[3]

def _139_mix_columns(s):
    for c in range(4):
        a = s[c*4:c*4+4]
        t = a[0]^a[1]^a[2]^a[3]
        u = a[0]
        s[c*4+0] ^= t ^ _139_xtime(a[0]^a[1])
        s[c*4+1] ^= t ^ _139_xtime(a[1]^a[2])
        s[c*4+2] ^= t ^ _139_xtime(a[2]^a[3])
        s[c*4+3] ^= t ^ _139_xtime(a[3]^u)

def _139_inv_mix_columns(s):
    for c in range(4):
        a = s[c*4:c*4+4]
        s[c*4+0] = _139_mul(a[0],14)^_139_mul(a[1],11)^_139_mul(a[2],13)^_139_mul(a[3],9)
        s[c*4+1] = _139_mul(a[0],9)^_139_mul(a[1],14)^_139_mul(a[2],11)^_139_mul(a[3],13)
        s[c*4+2] = _139_mul(a[0],13)^_139_mul(a[1],9)^_139_mul(a[2],14)^_139_mul(a[3],11)
        s[c*4+3] = _139_mul(a[0],11)^_139_mul(a[1],13)^_139_mul(a[2],9)^_139_mul(a[3],14)

def _139_aes_block(block, rks, nr, decrypt=False):
    s = list(block)
    if not decrypt:
        for i in range(16): s[i] ^= rks[0][i]
        for r in range(1, nr):
            for i in range(16): s[i] = _139_SBOX[s[i]]
            _139_shift_rows(s); _139_mix_columns(s)
            for i in range(16): s[i] ^= rks[r][i]
        for i in range(16): s[i] = _139_SBOX[s[i]]
        _139_shift_rows(s)
        for i in range(16): s[i] ^= rks[nr][i]
    else:
        for i in range(16): s[i] ^= rks[nr][i]
        for r in range(nr-1, 0, -1):
            _139_inv_shift_rows(s)
            for i in range(16): s[i] = _139_INV_SBOX[s[i]]
            for i in range(16): s[i] ^= rks[r][i]
            _139_inv_mix_columns(s)
        _139_inv_shift_rows(s)
        for i in range(16): s[i] = _139_INV_SBOX[s[i]]
        for i in range(16): s[i] ^= rks[0][i]
    return bytes(s)

def _139_aes_cbc_encrypt(data, key, iv):
    rks, nr = _139_expand_key(key)
    pad_len = 16 - len(data) % 16
    data += bytes([pad_len]) * pad_len
    out = b""
    prev = iv
    for i in range(0, len(data), 16):
        blk = bytes(a ^ b for a, b in zip(data[i:i+16], prev))
        prev = _139_aes_block(blk, rks, nr)
        out += prev
    return out

def _139_aes_cbc_decrypt(data, key, iv):
    rks, nr = _139_expand_key(key)
    out = b""
    prev = iv
    for i in range(0, len(data), 16):
        blk = _139_aes_block(data[i:i+16], rks, nr, decrypt=True)
        out += bytes(a ^ b for a, b in zip(blk, prev))
        prev = data[i:i+16]
    return out[:-out[-1]]

def _139_aes_ecb_decrypt(data, key):
    rks, nr = _139_expand_key(key)
    out = b"".join(_139_aes_block(data[i:i+16], rks, nr, decrypt=True) for i in range(0, len(data), 16))
    return out[:-out[-1]]

class Direct139Uploader:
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
        "Accept": "*/*",
        "Connection": "keep-alive",
        "x-yun-api-version": "v1",
        "x-yun-app-channel": "10200153",
        "x-yun-client-info": "||11|8.10.0.20261124|Apple Inc.|MacBookPro11,5|EF2320FCD80BB3BFD675A33B71B9B947-ENDIN||Windows 11 (10.0.22621.4387)|2880X1728|Q2hpbmVzZSAoU2ltcGxpZmllZCk=|||QXBwbGUgSW5jLkRFU0tUT1AtNFNKUVJGOA==|",
        "x-yun-device-id": "EF2320FCD80BB3BFD675A33B71B9B947-ENDIN",
        "x-yun-market-source": "000",
        "x-yun-module-type": "100",
        "x-yun-op-type": "1",
        "x-yun-svc-type": "1",
        "x-yun-url-type": "3",
        "Accept-Language": "zh-CN,en,*",
        "User-Agent": "Mozilla/5.0",
    }

    def __init__(self):
        self.token_cache_file = os.path.join(os.path.dirname(os.path.abspath(__file__)), ".139_upload_token.json")
        self.folder_cache = {}

    def is_configured(self):
        return bool(YUN139_TOKEN.strip() or (YUN139_PHONE.strip() and YUN139_MAIL_COOKIE.strip()))

    def _md5(self, s): return hashlib.md5(s.encode()).hexdigest()
    def _sha1_hex(self, s): return hashlib.sha1(s.encode()).hexdigest()
    def _sorted_json(self, obj): return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)

    def cal_sign(self, body, ts, rand_str):
        enc = quote(body, safe="~!*'()-._")
        joined = "".join(sorted(enc))
        b64 = base64.b64encode(joined.encode()).decode()
        return self._md5(self._md5(b64) + self._md5(f"{ts}:{rand_str}")).upper()

    def get_account(self, auth):
        return base64.b64decode(auth).decode("utf-8", "replace").split(":")[1]

    def _login_with_cookie(self):
        account = YUN139_PHONE.strip()
        cookie_str = YUN139_MAIL_COOKIE.strip()
        sid, rmkey = "", ""
        for part in cookie_str.split(";"):
            part = part.strip()
            if part.startswith("Os_SSo_Sid=") or part.startswith("Os_SSO_Sid="):
                sid = part[11:]
            elif part.startswith("RMKEY="):
                rmkey = part[6:]
        if not sid or not rmkey:
            raise Exception("YUN139_MAIL_COOKIE 缺少 Os_SSo_Sid 或 RMKEY")

        art_url = f"https://smsrebuild1.mail.10086.cn/setting/s?func={quote('umc:getArtifact')}&sid={sid}&cguid={int(time.time()*1000)}"
        xml_body = b'<object><int name="appId">16</int><int name="envAuth">1</int></object>'
        with httpx.Client(timeout=15.0, trust_env=False, proxy=None) as c:
            art_resp = c.post(art_url, content=xml_body, headers={
                "Content-Type": "application/xml",
                "Cookie": f"RMKEY={rmkey}",
                "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/120.0.0.0"
            })
            art_body = art_resp.text
            m = (re.search(r'"artifact"\s*:\s*"([^"]+)"', art_body) or
                 re.search(r'artifact\s*[:=]\s*"([^"]+)"', art_body) or
                 re.search(r'<string[^>]*name="artifact"[^>]*>\s*([^<]+)\s*</string>', art_body))
            if not m:
                raise Exception("Cookie 换取 artifact 失败，请检查 139 邮箱 Cookie 是否过期")
            artifact = m.group(1).strip()

            body = {
                "clientkey_decrypt": self.CLIENT_KEY,
                "clienttype": "886",
                "cpid": "507",
                "dycpwd": artifact,
                "extInfo": {"ifOpenAccount": "0"},
                "loginMode": "0",
                "msisdn": account,
                "pintype": "13",
                "secinfo": self._sha1_hex("fetion.com.cn:" + artifact).upper(),
                "version": "20250901",
            }
            iv = os.urandom(16)
            payload = base64.b64encode(iv + _139_aes_cbc_encrypt(self._sorted_json(body).encode(), self.KEY1, iv)).decode()
            final_resp = c.post("https://user-njs.yun.139.com/user/thirdlogin", content=payload.encode(), headers={
                "hcy-cool-flag": "1",
                "x-huawei-channelSrc": "10246600",
                "x-sdk-channelSrc": "",
                "x-MM-Source": "0",
                "x-UserAgent": "android|23116PN5BC|android15|1.2.6|||1440x3200|10246600",
                "x-DeviceInfo": "4|127.0.0.1|5|1.2.6|Xiaomi|23116PN5BC||02-00-00-00-00-00|android 15|1440x3200|android|||",
                "Content-Type": "text/plain;charset=UTF-8",
                "User-Agent": "okhttp/3.12.2"
            })
            txt = final_resp.text.strip()
            if txt.startswith("{"):
                layer1 = json.loads(txt)
            else:
                blob = base64.b64decode(txt)
                layer1 = json.loads(_139_aes_cbc_decrypt(blob[16:], self.KEY1, blob[:16]))
            if not layer1.get("data"):
                raise Exception(f"139 兑换凭证失败: {layer1.get('msg', layer1)}")
            inner = _139_aes_ecb_decrypt(bytes.fromhex(layer1["data"]), self.KEY2)
            final_data = json.loads(inner)
            auth_token = final_data.get("authToken", "")
            if not auth_token:
                raise Exception("139 兑换 authToken 失败")
            account_ret = final_data.get("account", account)
            auth = base64.b64encode(f"pc:{account_ret}:{auth_token}".encode()).decode()
            try:
                with open(self.token_cache_file, "w", encoding="utf-8") as f:
                    json.dump({"auth": auth, "account": account_ret, "saved": int(time.time())}, f)
            except:
                pass
            return auth

    def ensure_auth(self, force_refresh=False):
        if YUN139_TOKEN.strip():
            return YUN139_TOKEN.strip()
        if not force_refresh and os.path.exists(self.token_cache_file):
            try:
                with open(self.token_cache_file, "r", encoding="utf-8") as f:
                    d = json.load(f)
                auth = d.get("auth", "")
                if auth:
                    decoded = base64.b64decode(auth).decode()
                    exp = int(decoded.split(":")[2].split("|")[3]) // 1000
                    if exp - time.time() > 600:
                        return auth
            except:
                pass
        return self._login_with_cookie()

    def cloud_request(self, url, body_obj, auth, extra_headers=None, timeout=30.0, use_pc_headers=False):
        body = json.dumps(body_obj, separators=(",", ":"), ensure_ascii=False)
        auth_clean = auth.strip()
        auth_val = auth_clean if auth_clean.startswith("Basic") else "Basic " + auth_clean
        if use_pc_headers:
            headers = dict(self.PERSONAL_HEADERS)
            headers["Content-Type"] = "application/json"
            headers["Authorization"] = auth_val
        else:
            ts = time.strftime("%Y-%m-%d %H:%M:%S")
            rand = "".join(random.choices(string.ascii_letters + string.digits, k=16))
            headers = dict(self.HEADERS_BASE)
            headers["Content-Type"] = "application/json;charset=UTF-8"
            headers["Authorization"] = auth_val
            headers["mcloud-sign"] = f"{ts},{rand},{self.cal_sign(body, ts, rand)}"
            if extra_headers:
                headers.update(extra_headers)
        with httpx.Client(timeout=timeout, trust_env=False, proxy=None) as c:
            r = c.post(url, content=body.encode("utf-8"), headers=headers)
            if r.status_code != 200:
                raise Exception(f"HTTP {r.status_code}: {r.text[:200]}")
            resp = r.json()
        if isinstance(resp, dict) and resp.get("success") is False:
            raise Exception(f"API报错: code={resp.get('code')} message={resp.get('message')}")
        return resp

    def get_personal_host(self, auth):
        resp = self.cloud_request("https://user-njs.yun.139.com/user/route/qryRoutePolicy", {
            "userInfo": {"userType": 1, "accountType": 1, "accountName": self.get_account(auth)},
            "modAddrType": 1
        }, auth)
        for pol in (resp.get("data") or {}).get("routePolicyList", []):
            if pol.get("modName") == "personal":
                return pol["httpsUrl"].rstrip("/")
        raise Exception("139 路由策略响应异常")

    def make_part_infos(self, size):
        if size <= 10 * 1024 ** 3:
            part_size = 100 * 1024 * 1024
        elif size <= 20 * 1024 ** 3:
            part_size = 200 * 1024 * 1024
        else:
            part_size = 512 * 1024 * 1024
        n = max(1, (size + part_size - 1) // part_size)
        return part_size, [
            {"partNumber": i + 1, "partSize": min(part_size, size - i * part_size), "parallelHashCtx": {"partOffset": i * part_size}}
            for i in range(n)
        ]

    def _delete_temp_file(self, fid, auth):
        if not fid:
            return
        try:
            del_url = "https://personal-kd-njs.yun.139.com/hcy/file/batchDelete"
            self.cloud_request(del_url, {"fileIds": [str(fid)]}, auth, timeout=15.0, use_pc_headers=True)
        except:
            pass

    def upload_and_get_cas(self, video_path, video_name, junk_data=b"", progress_cb=None):
        """返回 (is_rapid, sha256_hex, target_total_bytes, cas_b64_bytes)"""
        raw_size = os.path.getsize(video_path)
        target_total_bytes = raw_size + len(junk_data)

        # 1. 计算最终文件 SHA256
        h_sha = hashlib.sha256()
        with open(video_path, "rb") as f:
            while True:
                buf = f.read(4 * 1024 * 1024)
                if not buf:
                    break
                h_sha.update(buf)
        if junk_data:
            h_sha.update(junk_data)
        sha256_hex = h_sha.hexdigest().lower()

        # 2. 鉴权 + 路由（缓存失效时自动重登）
        auth = self.ensure_auth(force_refresh=False)
        try:
            host = self.get_personal_host(auth)
        except Exception:
            auth = self.ensure_auth(force_refresh=True)
            host = self.get_personal_host(auth)

        parent_id = YUN139_TEMP_FOLDER_ID.strip() or "/"
        part_size, part_infos_req = self.make_part_infos(target_total_bytes)
        create_body = {
            "contentHash": sha256_hex,
            "contentHashAlgorithm": "SHA256",
            "contentType": "application/octet-stream",
            "parallelUpload": False,
            "partInfos": part_infos_req,
            "size": target_total_bytes,
            "parentFileId": parent_id,
            "name": video_name,
            "type": "file",
            "fileRenameMode": "auto_rename",
        }
        resp = self.cloud_request(host + "/file/create", create_body, auth, use_pc_headers=True)
        data = resp.get("data") or {}
        fid = data.get("fileId", "")
        upload_id = data.get("uploadId", "")

        is_rapid = bool((data.get("rapidUpload") and not data.get("partInfos")) or data.get("exist"))
        if is_rapid:
            if data.get("rapidUpload") and fid:
                self._delete_temp_file(fid, auth)
        else:
            resp_parts = data.get("partInfos") or []
            if not resp_parts or not upload_id:
                raise Exception(f"139 创建分片上传任务失败: {data}")

            progress_lock = threading.Lock()
            uploaded_bytes = 0

            def _upload_one_part(p_info):
                nonlocal uploaded_bytes
                p_num = int(p_info["partNumber"])
                p_url = p_info["uploadUrl"]
                offset = (p_num - 1) * part_size
                expected_len = min(part_size, target_total_bytes - offset)

                if offset < raw_size:
                    read_from_file = min(expected_len, raw_size - offset)
                    with open(video_path, "rb") as fp:
                        fp.seek(offset)
                        chunk_bytes = fp.read(read_from_file)
                    if read_from_file < expected_len and junk_data:
                        chunk_bytes += junk_data[:expected_len - read_from_file]
                else:
                    j_off = offset - raw_size
                    chunk_bytes = junk_data[j_off:j_off + expected_len]

                last_err = None
                for _ in range(3):
                    part_sent = 0
                    try:
                        def _part_stream():
                            nonlocal uploaded_bytes, part_sent
                            step = 1024 * 1024  # 每 1MB 上报一次进度
                            view = memoryview(chunk_bytes)
                            for i in range(0, len(chunk_bytes), step):
                                sub = bytes(view[i:i + step])
                                yield sub
                                part_sent += len(sub)
                                with progress_lock:
                                    uploaded_bytes += len(sub)
                                    cur = uploaded_bytes
                                if progress_cb:
                                    progress_cb(cur, target_total_bytes)

                        with httpx.Client(timeout=httpx.Timeout(connect=15.0, read=120.0, write=300.0, pool=30.0), trust_env=False, proxy=None) as c:
                            pr = c.put(p_url, content=_part_stream(), headers={
                                "Accept": "*/*",
                                "Accept-Language": "zh-CN,zh;q=0.9,en;q=0.8",
                                "Connection": "keep-alive",
                                "Content-Type": "application/octet-stream",
                                "Content-Length": str(len(chunk_bytes)),
                                "User-Agent": "Mozilla/5.0"
                            })
                            if pr.status_code in (200, 201, 204):
                                return True
                            last_err = f"HTTP {pr.status_code}: {pr.text[:100]}"
                    except Exception as pe:
                        last_err = str(pe)

                    # 当前分片重试前，回退本轮已累加的字节数，防止进度超过 100%
                    if part_sent > 0:
                        with progress_lock:
                            uploaded_bytes = max(0, uploaded_bytes - part_sent)
                    time.sleep(2)
                raise Exception(f"分片 #{p_num} 上传失败: {last_err}")

            max_workers = max(1, min(int(YUN139_UPLOAD_THREADS), len(resp_parts)))
            with ThreadPoolExecutor(max_workers=max_workers) as pool:
                futs = [pool.submit(_upload_one_part, p) for p in resp_parts]
                for fut in futs:
                    fut.result()

            self.cloud_request(host + "/file/complete", {
                "contentHash": sha256_hex,
                "contentHashAlgorithm": "SHA256",
                "fileId": str(fid),
                "uploadId": str(upload_id),
            }, auth, use_pc_headers=True)

            self._delete_temp_file(fid, auth)

        cas_payload = {
            "name": video_name,
            "size": target_total_bytes,
            "md5": "",
            "sliceMd5": "",
            "sha256": sha256_hex,
            "create_time": str(int(time.time()))
        }
        cas_b64_bytes = base64.b64encode(json.dumps(cas_payload, ensure_ascii=False, separators=(",", ":")).encode("utf-8"))
        return is_rapid, sha256_hex, target_total_bytes, cas_b64_bytes


    def _find_subfolder_id(self, auth, host, parent_id, folder_name):
        cursor = ""
        for _ in range(10):
            resp = self.cloud_request(host + "/file/list", {
                "parentFileId": str(parent_id),
                "pageInfo": {"pageSize": 100, "pageCursor": cursor},
                "orderBy": "updated_at",
                "orderDirection": "DESC",
            }, auth, use_pc_headers=True)
            data = resp.get("data") or {}
            for item in data.get("items") or []:
                if item.get("type") == "folder" and item.get("name") == folder_name:
                    return str(item.get("fileId") or "")
            cursor = data.get("nextPageCursor") or ""
            if not cursor:
                break
        return ""

    def ensure_folder_path(self, auth, host, root_folder_id, rel_sub_dir):
        cur_parent = str(root_folder_id).strip() or "/"
        parts = [p.strip() for p in str(rel_sub_dir or "").replace("\\", "/").split("/") if p.strip()]
        for seg in parts:
            ck = (cur_parent, seg)
            if ck in self.folder_cache:
                cur_parent = self.folder_cache[ck]
                continue
            fid = self._find_subfolder_id(auth, host, cur_parent, seg)
            if not fid:
                try:
                    c_resp = self.cloud_request(host + "/file/create", {
                        "parentFileId": cur_parent,
                        "name": seg,
                        "type": "folder",
                        "fileRenameMode": "refuse",
                    }, auth, use_pc_headers=True)
                    fid = str((c_resp.get("data") or {}).get("fileId") or "")
                except Exception:
                    fid = self._find_subfolder_id(auth, host, cur_parent, seg)
            if not fid:
                raise Exception(f"139 原生创建目录 `{seg}` 失败")
            self.folder_cache[ck] = fid
            cur_parent = fid
        return cur_parent

    def upload_small_bytes(self, root_folder_id, rel_sub_dir, file_name, data_bytes):
        """原生直传小文件（如 .cas）到 139 云端指定目录，不删除，彻底脱离 OpenList 5255"""
        auth = self.ensure_auth(force_refresh=False)
        try:
            host = self.get_personal_host(auth)
        except Exception:
            auth = self.ensure_auth(force_refresh=True)
            host = self.get_personal_host(auth)

        target_dir_id = self.ensure_folder_path(auth, host, root_folder_id, rel_sub_dir)
        size = len(data_bytes)
        sha256_hex = hashlib.sha256(data_bytes).hexdigest().lower()

        create_body = {
            "contentHash": sha256_hex,
            "contentHashAlgorithm": "SHA256",
            "contentType": "application/octet-stream",
            "parallelUpload": False,
            "partInfos": [{"partNumber": 1, "partSize": size, "parallelHashCtx": {"partOffset": 0}}],
            "size": size,
            "parentFileId": target_dir_id,
            "name": file_name,
            "type": "file",
            "fileRenameMode": "auto_rename",
        }
        resp = self.cloud_request(host + "/file/create", create_body, auth, use_pc_headers=True)
        data = resp.get("data") or {}
        fid = data.get("fileId", "")
        upload_id = data.get("uploadId", "")
        is_rapid = bool((data.get("rapidUpload") and not data.get("partInfos")) or data.get("exist"))
        if is_rapid:
            return True

        resp_parts = data.get("partInfos") or []
        if not resp_parts or not upload_id:
            raise Exception(f"139 原生创建 .cas 任务失败: {data}")
        p_url = resp_parts[0]["uploadUrl"]
        with httpx.Client(timeout=30.0, trust_env=False, proxy=None) as c:
            pr = c.put(p_url, content=data_bytes, headers={
                "Accept": "*/*",
                "Connection": "keep-alive",
                "Content-Type": "application/octet-stream",
                "Content-Length": str(size),
                "User-Agent": "Mozilla/5.0"
            })
            if pr.status_code not in (200, 201, 204):
                raise Exception(f"139 原生上传 .cas PUT 失败: HTTP {pr.status_code}")
        self.cloud_request(host + "/file/complete", {
            "contentHash": sha256_hex,
            "contentHashAlgorithm": "SHA256",
            "fileId": str(fid),
            "uploadId": str(upload_id),
        }, auth, use_pc_headers=True)
        return True


direct_139_uploader = Direct139Uploader()

class Direct189Error(Exception):
    def __init__(self, kind, message):
        super().__init__(message)
        self.kind = kind  # 'quota' | 's3' | 'auth' | 'ip_mismatch' | 'other'

def _classify_189_error(err_msg):
    s = str(err_msg or "")
    low = s.lower()
    if any(k in low for k in ("userdayflowoverlimited", "dayflowover", "overlimited", "流量超限", "超出每日", "flow over")):
        return "quota"
    if "check ip error" in low or "cookiesip" in low:
        return "ip_mismatch"
    if any(k in low for k in ("s3clientexception", "signaturedoesnotmatch", "timed out", "timeout", "connecttimeout", "nosuchupload", "inner service error", "remoteprotocolerror", "connecterror", "readerror", "writeerror", "broken pipe", "connection reset", "http 500", "http 502", "http 503", "http 504")):
        return "s3"
    cleaned = re.sub(r'(?:sessionkey|requestid|parentid|fileid|familyid)\s*=\s*[^,\s;}"\']+', '', low)
    if any(k in cleaned for k in ("invalidsession", "invalid session", "session invalid", "session expired", "notlogin", "not login", "userinvalidopen", "auth_fail")) or re.search(r'(?:res_code|code)["\']?\s*[:=]\s*["\']?111\b', cleaned):
        return "auth"
    return "other"

class Direct189Uploader:
    APP_KEY = "600100422"

    def __init__(self):
        self.rsa_keys = {}  # {(channel, session_key): {pubKey, pkId, _exp}}
        self.https_preferred_hosts = set()  # 记住 80 端口超时的节点，后续分片直接走 HTTPS 免等待
        self.folder_cache = {}  # {(slot_num, parent_id, name): folder_id}
        self._lock = threading.Lock()
        self.quota_file = os.path.join(os.environ.get("PREFIX", "/data/data/com.termux/files/usr"), "tmp", "189_native_quota.json")

    def _load_quota_state(self):
        today = datetime.date.today().isoformat()
        if os.path.exists(self.quota_file):
            try:
                with open(self.quota_file, "r", encoding="utf-8") as f:
                    d = json.load(f)
                if d.get("date") == today:
                    return set(d.get("personal", [])), set(d.get("family", []))
            except Exception:
                pass
        return set(), set()

    def _mark_quota_exhausted(self, channel, slot_num):
        today = datetime.date.today().isoformat()
        ex_p, ex_f = self._load_quota_state()
        if channel == "personal":
            ex_p.add(int(slot_num))
        else:
            ex_f.add(int(slot_num))
        try:
            os.makedirs(os.path.dirname(self.quota_file), exist_ok=True)
            with open(self.quota_file, "w", encoding="utf-8") as f:
                json.dump({"date": today, "personal": sorted(ex_p), "family": sorted(ex_f)}, f)
        except Exception:
            pass

    def _get_base_headers(self, channel, session_key, cookie):
        if channel == "family":
            return {
                "User-Agent": "ecloud/10.2.1 (Windows NT 10.0; Win64; x64)",
                "Cookie": f"SESSION_KEY={session_key}; cookieUserSession={session_key}",
                "Accept": "application/json;charset=UTF-8",
                "clientType": "TELEMAC"
            }
        return {
            "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
            "Cookie": cookie,
            "Accept": "application/json;charset=UTF-8"
        }

    def _calc_rsa_exp(self, res):
        now = time.time()
        try:
            exp = float(res.get("expire", 0))
            if exp > 1e12:
                exp /= 1000.0
            if exp > now + 180:
                return exp - 120
        except Exception:
            pass
        return now + 1800

    def get_rsa_key(self, channel, session_key, cookie):
        k = (channel, session_key)
        cached = self.rsa_keys.get(k)
        if cached and time.time() < cached.get("_exp", 0):
            return cached
        self.rsa_keys.pop(k, None)
        url = f"https://cloud.189.cn/api/security/generateRsaKey.action?sessionKey={quote(session_key)}"
        h = self._get_base_headers(channel, session_key, cookie)
        if channel == "personal":
            ts = str(int(time.time() * 1000))
            sign = hashlib.md5(f"AppKey={self.APP_KEY}&Timestamp={ts}".encode("utf-8")).hexdigest().upper()
            h.update({"Sign-Type": "1", "Signature": sign, "Timestamp": ts, "AppKey": self.APP_KEY, "SessionKey": session_key})
        with httpx.Client(timeout=15.0, trust_env=False, proxy=None) as c:
            res = c.get(url, headers=h).json()
        if "pubKey" in res:
            res["_exp"] = self._calc_rsa_exp(res)
            self.rsa_keys[k] = res
            return res
        raise Direct189Error(_classify_189_error(res), f"获取{channel}公钥失败: {res}")

    def _build_request(self, channel, params, uri, req_id, session_key, cookie):
        try:
            from Crypto.Cipher import AES, PKCS1_v1_5
            from Crypto.PublicKey import RSA
            from Crypto.Util.Padding import pad
        except ImportError:
            raise Direct189Error("other", "缺少 pycryptodome 库，请安装: pip install pycryptodome")
        rsa = self.get_rsa_key(channel, session_key, cookie)
        ukey = "".join(random.choices("0123456789abcdef", k=16))
        ts = str(int(time.time() * 1000))
        p_str = "&".join([f"{k}={v}" for k, v in params.items()])
        enc_p = AES.new(ukey.encode("utf-8"), AES.MODE_ECB).encrypt(pad(p_str.encode("utf-8"), 16)).hex().upper()
        rsa_c = PKCS1_v1_5.new(RSA.import_key(f"-----BEGIN PUBLIC KEY-----\n{rsa['pubKey']}\n-----END PUBLIC KEY-----"))
        enc_t = base64.b64encode(rsa_c.encrypt(ukey.encode("utf-8"))).decode("utf-8")
        sign = hmac.new(
            ukey.encode("utf-8"),
            f"SessionKey={session_key}&Operate=GET&RequestURI={uri}&Date={ts}&params={enc_p}".encode("utf-8"),
            hashlib.sha1
        ).hexdigest().upper()
        h = self._get_base_headers(channel, session_key, cookie)
        h.update({
            "X-Request-Date": ts,
            "X-Request-ID": req_id,
            "SessionKey": session_key,
            "EncryptionText": enc_t,
            "PkId": rsa["pkId"],
            "Signature": sign
        })
        return f"https://upload.cloud.189.cn{uri}?params={enc_p}", h

    def _api_get(self, channel, params, uri, req_id, session_key, cookie, timeout=20.0, client=None):
        for rsa_try in range(2):
            url, h = self._build_request(channel, params, uri, req_id, session_key, cookie)
            try:
                if client is not None:
                    r = client.get(url, headers=h, timeout=timeout)
                else:
                    with httpx.Client(timeout=timeout, trust_env=False, proxy=None) as c:
                        r = c.get(url, headers=h)
                if r.status_code != 200:
                    raise Direct189Error(_classify_189_error(f"HTTP {r.status_code} {r.text[:200]}"), f"HTTP {r.status_code}: {r.text[:150]}")
                res = r.json()
            except Direct189Error:
                raise
            except Exception as e:
                raise Direct189Error(_classify_189_error(e), f"请求 {uri} 网络异常: {e}")

            if rsa_try == 0 and "privatekey" in str(res).lower():
                self.rsa_keys.pop((channel, session_key), None)
                continue
            return res
        return res

    def _delete_temp_file(self, channel, fid, session_key, cookie, family_id=""):
        if not fid:
            return
        try:
            h = self._get_base_headers(channel, session_key, cookie)
            with httpx.Client(timeout=12.0, trust_env=False, proxy=None) as c:
                if channel == "family":
                    c.post("https://cloud.189.cn/api/open/family/file/deleteFile.action",
                           params={"familyId": family_id, "fileId": str(fid), "sessionKey": session_key}, headers=h)
                    time.sleep(1)
                    c.post("https://cloud.189.cn/api/open/batch/createBatchTask.action",
                           data={"type": "EMPTY_RECYCLE", "taskInfos": "[]", "targetFolderId": "", "familyId": family_id, "sessionKey": session_key}, headers=h)
                else:
                    c.get(f"https://cloud.189.cn/api/open/file/deleteFile.action?fileId={fid}", headers=h)
                    time.sleep(1)
                    c.post("https://cloud.189.cn/api/open/batch/createBatchTask.action",
                           data={"type": "EMPTY_RECYCLE", "taskInfos": "[]", "targetFolderId": "", "sessionKey": session_key}, headers=h)
        except Exception:
            pass

    def _parse_req_headers(self, raw_header_str):
        headers = {}
        if not raw_header_str:
            return headers
        for part in str(raw_header_str).split("&"):
            if "=" in part:
                k, v = part.split("=", 1)
                k = k.strip()
                if k:
                    headers[k] = v.strip()
        return headers

    def upload_via_channel(self, channel, slot_info, video_path, video_name, full_md5, slice_md5, target_total_bytes, junk_data=b"", max_threads=4, progress_cb=None):
        """使用指定卡槽的 personal 或 family 通道完成秒传或多线程分片直传，返回 (is_rapid, fid)"""
        sk = (slot_info.get("session_key") or "").strip()
        cookie = (slot_info.get("cookie") or "").strip()
        fam_id = (slot_info.get("family_id") or "").strip()
        folder_id = (slot_info.get("family_folder_id") if channel == "family" else slot_info.get("personal_folder_id")) or ""
        folder_id = folder_id.strip()

        if not sk or (channel == "personal" and not cookie):
            raise Direct189Error("auth", f"卡槽{slot_info.get('slot')}缺少凭证")
        if not folder_id or (channel == "family" and not fam_id):
            raise Direct189Error("other", f"卡槽{slot_info.get('slot')}未配置{channel}目录")

        prefix = "/family" if channel == "family" else "/person"
        slice_size = get_dynamic_slice_size(target_total_bytes)
        raw_size = os.path.getsize(video_path)
        req_id = str(uuid.uuid4())

        # 1. initMultiUpload
        init_p = {
            "parentFolderId": folder_id,
            "fileName": quote(video_name, safe="~()*!.\'-_"),
            "fileSize": str(target_total_bytes),
            "sliceSize": str(slice_size),
            "fileMd5": full_md5,
            "sliceMd5": slice_md5,
            "lazyCheck": "1",
            "opertype": "3",
        }
        if channel == "family":
            init_p = {"familyId": fam_id, **init_p}

        init_res = self._api_get(channel, init_p, f"{prefix}/initMultiUpload", req_id, sk, cookie)
        if init_res.get("code") != "SUCCESS":
            msg = str(init_res.get("msg") or init_res)
            raise Direct189Error(_classify_189_error(msg), f"initMultiUpload失败: {msg}")

        init_data = init_res.get("data") or {}
        upload_file_id = init_data.get("uploadFileId")
        if not upload_file_id:
            raise Direct189Error("other", f"initMultiUpload未返回uploadFileId: {init_res}")

        # 2. checkTransSecond (若命中秒传则 0 流量直出)
        ck_p = {"fileMd5": full_md5, "sliceMd5": slice_md5, "uploadFileId": upload_file_id}
        if channel == "family":
            ck_p = {"familyId": fam_id, **ck_p}
        ck_res = self._api_get(channel, ck_p, f"{prefix}/checkTransSecond", req_id, sk, cookie)
        if ck_res.get("data", {}).get("fileDataExists"):
            return True, ""

        # 3. 多线程分片上传（256KB 流式分块写入 + 大片自动降并发 + 单片4次重试 + 活跃进度看门狗）
        num_parts = max(1, math.ceil(target_total_bytes / slice_size))
        eff_threads = int(max_threads)
        if slice_size >= 20 * 1024 * 1024:
            # 超过 10GB 的大电影分片为 20MB/50MB，自动收敛到最多 2 线程，避免与多机/大包互抢上行触发写超时
            eff_threads = min(eff_threads, 2)
        workers = max(1, min(eff_threads, num_parts))
        pool_limits = httpx.Limits(max_connections=8, max_keepalive_connections=4)
        io_timeout_sec = 60.0 if slice_size <= 10 * 1024 * 1024 else 90.0

        cancel_event = threading.Event()
        tls_state = threading.local()
        created_clients = []
        clients_lock = threading.Lock()
        progress_state = {"done": 0, "sent_bytes": 0, "last_ts": time.time(), "last_log_ts": time.time()}

        def _get_thread_clients(reset_put=False):
            api_c = getattr(tls_state, "api_client", None)
            put_c = getattr(tls_state, "put_client", None)
            if api_c is None:
                api_c = httpx.Client(timeout=20.0, limits=pool_limits, trust_env=False, proxy=None)
                tls_state.api_client = api_c
                with clients_lock:
                    created_clients.append(api_c)
            if put_c is None or reset_put:
                if put_c is not None:
                    try:
                        put_c.close()
                    except Exception:
                        pass
                put_c = httpx.Client(
                    timeout=httpx.Timeout(connect=10.0, read=io_timeout_sec, write=io_timeout_sec, pool=20.0),
                    limits=pool_limits, trust_env=False, proxy=None
                )
                tls_state.put_client = put_c
                with clients_lock:
                    created_clients.append(put_c)
            return api_c, put_c

        def _upload_one_part(part_num):
            if cancel_event.is_set():
                return False
            api_client, put_client = _get_thread_clients()
            offset = (part_num - 1) * slice_size
            expected_len = min(slice_size, target_total_bytes - offset)
            if offset < raw_size:
                read_from_file = min(expected_len, raw_size - offset)
                with open(video_path, "rb") as fp:
                    fp.seek(offset)
                    chunk_bytes = fp.read(read_from_file)
                if read_from_file < expected_len and junk_data:
                    chunk_bytes += junk_data[:expected_len - read_from_file]
            else:
                j_off = offset - raw_size
                chunk_bytes = junk_data[j_off:j_off + expected_len]

            part_md5_b64 = base64.b64encode(hashlib.md5(chunk_bytes).digest()).decode("utf-8")
            # 关键：params 会整体做 AES-ECB 加密，partInfo 必须传原始 Base64，不能再 quote() 导致服务端签名错位
            part_info_val = f"{part_num}-{part_md5_b64}"
            url_p = {"partInfo": part_info_val, "uploadFileId": upload_file_id}
            if channel == "family":
                url_p = {"familyId": fam_id, **url_p}

            def _iter_part_stream():
                view = memoryview(chunk_bytes)
                blk = 262144  # 256KB 逐块流式写入，保留精确 Content-Length，杜绝大包单次 write 超时
                sent_since_beat = 0
                for pos in range(0, len(view), blk):
                    if cancel_event.is_set():
                        return
                    piece = bytes(view[pos:pos + blk])
                    yield piece
                    sent_since_beat += len(piece)
                    if sent_since_beat >= 1 * 1024 * 1024:
                        delta_b = sent_since_beat
                        sent_since_beat = 0
                        with self._lock:
                            progress_state["last_ts"] = time.time()
                            progress_state["sent_bytes"] = min(target_total_bytes, progress_state["sent_bytes"] + delta_b)
                            cur_sent = progress_state["sent_bytes"]
                        if progress_cb:
                            try:
                                progress_cb(cur_sent, target_total_bytes)
                            except Exception:
                                pass

            last_err = None
            for attempt in range(4):
                if cancel_event.is_set():
                    return False
                if attempt > 0:
                    # 重试时重建当前线程的 PUT 连接，避免复用已拥塞/半开的旧 TLS 套接字
                    api_client, put_client = _get_thread_clients(reset_put=True)
                try:
                    u_res = self._api_get(channel, url_p, f"{prefix}/getMultiUploadUrls", req_id, sk, cookie, client=api_client)
                except Exception:
                    cancel_event.set()
                    raise
                if u_res.get("code") != "SUCCESS":
                    cancel_event.set()
                    msg = str(u_res.get("msg") or u_res)
                    raise Direct189Error(_classify_189_error(msg), f"getMultiUploadUrls失败: {msg}")
                u_map = u_res.get("uploadUrls") or {}
                p_obj = u_map.get(f"partNumber_{part_num}") or (next(iter(u_map.values())) if u_map else None)
                if not p_obj or not p_obj.get("requestURL"):
                    cancel_event.set()
                    raise Direct189Error("s3", f"分片#{part_num}未返回uploadUrl: {u_res}")

                req_url = p_obj["requestURL"]
                req_headers = self._parse_req_headers(p_obj.get("requestHeader", ""))
                req_headers["Content-Length"] = str(len(chunk_bytes))

                host_name = (urlparse(req_url).hostname or "").lower()
                is_http = req_url.startswith("http://")
                https_url = ""
                if is_http:
                    https_url = "https://" + req_url[len("http://"):].replace(":80/", "/", 1)
                    if https_url.endswith(":80"):
                        https_url = https_url[:-3]

                with self._lock:
                    prefer_https = bool(is_http and host_name in self.https_preferred_hosts)

                if prefer_https:
                    candidates = [(https_url, True), (req_url, False)]
                elif is_http:
                    candidates = [(req_url, False), (https_url, True)]
                else:
                    candidates = [(req_url, False)]

                first_timeout_err = ""
                https_sig_rejected = False
                for cand_idx, (target_u, is_https_upgrade) in enumerate(candidates):
                    if cancel_event.is_set():
                        return False
                    put_h = dict(req_headers)
                    if is_https_upgrade:
                        for hk in list(put_h.keys()):
                            if hk.lower() == "host" and put_h[hk].endswith(":80"):
                                put_h[hk] = put_h[hk][:-3]
                    put_timeout = httpx.Timeout(
                        connect=3.5 if (is_http and not is_https_upgrade and not prefer_https) else 10.0,
                        read=io_timeout_sec, write=io_timeout_sec, pool=20.0
                    )
                    try:
                        pr = put_client.put(target_u, content=_iter_part_stream(), headers=put_h, timeout=put_timeout)
                        if pr.status_code in (200, 201, 204):
                            if is_https_upgrade and host_name:
                                with self._lock:
                                    self.https_preferred_hosts.add(host_name)
                            with self._lock:
                                progress_state["done"] += 1
                                progress_state["last_ts"] = time.time()
                            return True
                        clean_body = re.sub(r"<[^>]+>", " ", pr.text or "")
                        clean_body = re.sub(r"\s+", " ", clean_body).strip()[:120]
                        err_text = f"HTTP {pr.status_code}: {clean_body}"
                        if is_https_upgrade and pr.status_code in (403, 400):
                            https_sig_rejected = True
                            last_err = f"80端口超时且HTTPS签名不兼容 ({first_timeout_err or err_text})"
                            break
                        last_err = err_text
                    except Exception as pe:
                        last_err = str(pe)
                        if cand_idx == 0 and len(candidates) > 1 and any(k in last_err.lower() for k in ("timed out", "timeout", "connect")):
                            first_timeout_err = last_err
                            continue
                        break
                if https_sig_rejected:
                    break
                time.sleep(min(2 * (attempt + 1), 6))

            cancel_event.set()
            raise Direct189Error(_classify_189_error(last_err or "S3ClientException"), f"分片#{part_num}上传失败: {last_err}")

        pool = ThreadPoolExecutor(max_workers=workers)
        try:
            futs = [pool.submit(_upload_one_part, pn) for pn in range(1, num_parts + 1)]
            pending = set(futs)
            stall_limit = 240 if slice_size >= 20 * 1024 * 1024 else 180  # 长时间无流式发送进度即判定静默卡死并强制熔断
            while pending:
                done_now = {f for f in pending if f.done()}
                if done_now:
                    pending -= done_now
                    for f in done_now:
                        f.result()
                else:
                    if time.time() - progress_state["last_ts"] > stall_limit:
                        cancel_event.set()
                        raise Direct189Error("s3", f"分片上传静默卡死(已完成 {progress_state['done']}/{num_parts}，超{stall_limit}秒无进度)")
                    time.sleep(0.5)
        except Exception:
            cancel_event.set()
            pool.shutdown(wait=False, cancel_futures=True)
            raise
        else:
            pool.shutdown(wait=True)
        finally:
            for c_obj in created_clients:
                try:
                    c_obj.close()
                except Exception:
                    pass

        # 4. commitMultiUploadFile
        cm_p = {"uploadFileId": upload_file_id, "fileMd5": full_md5, "sliceMd5": slice_md5, "lazyCheck": "1", "opertype": "3"}
        if channel == "family":
            cm_p = {"familyId": fam_id, **cm_p}
        cm_res = self._api_get(channel, cm_p, f"{prefix}/commitMultiUploadFile", req_id, sk, cookie, timeout=30.0)
        file_obj = cm_res.get("file") or {}
        fid = file_obj.get("userFileId") or file_obj.get("id") or ""
        if not fid:
            msg = str(cm_res.get("msg") or cm_res)
            raise Direct189Error(_classify_189_error(msg), f"commitMultiUploadFile失败: {msg}")

        # 5. 传完立即删除临时实体文件并清空回收站，不占空间
        self._delete_temp_file(channel, fid, sk, cookie, fam_id)
        return False, fid

    def _list_personal_folders(self, parent_id, cookie):
        url = f"https://cloud.189.cn/api/open/file/listFiles.action?folderId={parent_id}&pageNum=1&pageSize=1000"
        h = self._get_base_headers("personal", "", cookie)
        with httpx.Client(timeout=15.0, trust_env=False, proxy=None) as c:
            res = c.get(url, headers=h).json()
        if str(res.get("res_code")) == "111" or _classify_189_error(res) in ("auth", "ip_mismatch"):
            raise Direct189Error(_classify_189_error(res), f"列目录鉴权失败: {res}")
        folders = (res.get("fileListAO") or {}).get("folderList") or []
        return {str(f.get("name")): str(f.get("id")) for f in folders if f.get("name") and f.get("id")}

    def ensure_personal_folder_path(self, slot_info, root_folder_id, rel_sub_dir):
        slot_num = int(slot_info.get("slot") or 0)
        cookie = (slot_info.get("cookie") or "").strip()
        cur_parent = str(root_folder_id).strip()
        if not cur_parent:
            raise Direct189Error("other", f"卡槽{slot_num}未配置个人云 CAS 归档目录 ID")
        parts = [p.strip() for p in str(rel_sub_dir or "").replace("\\", "/").split("/") if p.strip()]
        h = self._get_base_headers("personal", "", cookie)

        for seg in parts:
            ck = (slot_num, cur_parent, seg)
            with self._lock:
                cached_fid = self.folder_cache.get(ck)
            if cached_fid:
                cur_parent = cached_fid
                continue

            sub_map = self._list_personal_folders(cur_parent, cookie)
            fid = sub_map.get(seg, "")
            if not fid:
                with httpx.Client(timeout=15.0, trust_env=False, proxy=None) as c:
                    cr = c.post(
                        "https://cloud.189.cn/api/open/file/createFolder.action",
                        data={"parentFolderId": cur_parent, "folderName": seg},
                        headers=h
                    ).json()
                if str(cr.get("res_code")) == "111" or _classify_189_error(cr) in ("auth", "ip_mismatch"):
                    raise Direct189Error(_classify_189_error(cr), f"建目录鉴权失败: {cr}")
                fid = str(cr.get("id") or "")
                if not fid:
                    # 兼容多机并发建同名目录
                    sub_map = self._list_personal_folders(cur_parent, cookie)
                    fid = sub_map.get(seg, "")
            if not fid:
                raise Direct189Error("other", f"卡槽{slot_num}个人云创建目录 `{seg}` 失败")
            with self._lock:
                self.folder_cache[ck] = fid
            cur_parent = fid
        return cur_parent

    def upload_small_bytes_personal(self, slot_info, root_folder_id, rel_sub_dir, file_name, data_bytes):
        """原生直传小文件（如 .cas）到 189 个人云归档目录，不删除，彻底脱离 OpenList 5244"""
        sk = (slot_info.get("session_key") or "").strip()
        cookie = (slot_info.get("cookie") or "").strip()
        if not sk or not cookie:
            raise Direct189Error("auth", f"卡槽{slot_info.get('slot')}缺少个人云凭证")

        target_folder_id = self.ensure_personal_folder_path(slot_info, root_folder_id, rel_sub_dir)
        size = len(data_bytes)
        f_md5 = hashlib.md5(data_bytes).hexdigest().upper()
        part_md5_b64 = base64.b64encode(hashlib.md5(data_bytes).digest()).decode("utf-8")
        req_id = str(uuid.uuid4())

        init_p = {
            "parentFolderId": target_folder_id,
            "fileName": quote(file_name, safe="~()*!.'-_"),
            "fileSize": str(size),
            "sliceSize": "10485760",
            "fileMd5": f_md5,
            "sliceMd5": f_md5,
            "lazyCheck": "1",
            "opertype": "3",
        }
        init_res = self._api_get("personal", init_p, "/person/initMultiUpload", req_id, sk, cookie)
        if init_res.get("code") != "SUCCESS":
            msg = str(init_res.get("msg") or init_res)
            raise Direct189Error(_classify_189_error(msg), f".cas initMultiUpload失败: {msg}")
        up_id = (init_res.get("data") or {}).get("uploadFileId")
        if not up_id:
            raise Direct189Error("other", f".cas initMultiUpload未返回uploadFileId: {init_res}")

        ck_res = self._api_get("personal", {"fileMd5": f_md5, "sliceMd5": f_md5, "uploadFileId": up_id}, "/person/checkTransSecond", req_id, sk, cookie)
        if not ck_res.get("data", {}).get("fileDataExists"):
            u_res = self._api_get("personal", {"partInfo": f"1-{part_md5_b64}", "uploadFileId": up_id}, "/person/getMultiUploadUrls", req_id, sk, cookie)
            if u_res.get("code") != "SUCCESS":
                msg = str(u_res.get("msg") or u_res)
                raise Direct189Error(_classify_189_error(msg), f".cas getMultiUploadUrls失败: {msg}")
            u_map = u_res.get("uploadUrls") or {}
            p_obj = u_map.get("partNumber_1") or (next(iter(u_map.values())) if u_map else None)
            if not p_obj or not p_obj.get("requestURL"):
                raise Direct189Error("s3", f".cas 未返回uploadUrl: {u_res}")
            req_url = p_obj["requestURL"]
            req_headers = self._parse_req_headers(p_obj.get("requestHeader", ""))
            req_headers["Content-Length"] = str(size)
            with httpx.Client(timeout=20.0, trust_env=False, proxy=None) as c:
                pr = c.put(req_url, content=data_bytes, headers=req_headers)
            if pr.status_code not in (200, 201, 204):
                clean_body = re.sub(r"<[^>]+>", " ", pr.text or "")
                clean_body = re.sub(r"\s+", " ", clean_body).strip()[:120]
                raise Direct189Error(_classify_189_error(f"HTTP {pr.status_code} {clean_body}"), f".cas PUT失败: HTTP {pr.status_code}: {clean_body}")

        cm_res = self._api_get("personal", {"uploadFileId": up_id, "fileMd5": f_md5, "sliceMd5": f_md5, "lazyCheck": "1", "opertype": "3"}, "/person/commitMultiUploadFile", req_id, sk, cookie, timeout=20.0)
        file_obj = cm_res.get("file") or {}
        if not (file_obj.get("userFileId") or file_obj.get("id")):
            msg = str(cm_res.get("msg") or cm_res)
            raise Direct189Error(_classify_189_error(msg), f".cas commit失败: {msg}")
        return True

direct_189_uploader = Direct189Uploader()

STEWARD_CACHE_FILE = os.path.join(os.path.dirname(os.path.abspath(__file__)), ".steward_upload_cache.json")

def _save_steward_cache(cfg_data):
    try:
        payload = {
            "upload_189_mode": cfg_data.get("upload_189_mode", UPLOAD_189_MODE),
            "upload_189_fallback_openlist": bool(cfg_data.get("upload_189_fallback_openlist", UPLOAD_189_FALLBACK_OPENLIST)),
            "upload_189_threads": int(cfg_data.get("upload_189_threads", UPLOAD_189_THREADS)),
            "upload_139_mode": cfg_data.get("upload_139_mode", UPLOAD_139_MODE),
            "upload_139_fallback_openlist": bool(cfg_data.get("upload_139_fallback_openlist", UPLOAD_139_FALLBACK_OPENLIST)),
            "accounts": cfg_data.get("accounts", []),
            "saved_at": int(time.time())
        }
        tmp_path = f"{STEWARD_CACHE_FILE}.{os.getpid()}.tmp"
        with open(tmp_path, "w", encoding="utf-8") as f:
            json.dump(payload, f, ensure_ascii=False, indent=2)
        os.replace(tmp_path, STEWARD_CACHE_FILE)
    except Exception:
        pass

def _load_steward_cache():
    if os.path.exists(STEWARD_CACHE_FILE):
        try:
            with open(STEWARD_CACHE_FILE, "r", encoding="utf-8") as f:
                d = json.load(f)
            if isinstance(d, dict) and d.get("accounts"):
                return d
        except Exception:
            pass
    return None

def _update_steward_cache_slot(slot_num, new_sk, new_cookie):
    cached = _load_steward_cache()
    if not cached:
        return
    updated = False
    for acc in cached.get("accounts", []):
        if int(acc.get("slot") or 0) == int(slot_num):
            acc["session_key"] = new_sk
            if new_cookie:
                acc["cookie"] = new_cookie
            updated = True
            break
    if updated:
        _save_steward_cache(cached)

async def fetch_steward_upload_config():
    """从主服务器内网拉取统一上传开关与 189 卡槽凭证（主服失联时自动回退本地缓存，支持完全脱离 OpenList 独立运行）"""
    defaults = {
        "upload_189_mode": UPLOAD_189_MODE,
        "upload_189_fallback_openlist": UPLOAD_189_FALLBACK_OPENLIST,
        "upload_189_threads": UPLOAD_189_THREADS,
        "upload_139_mode": UPLOAD_139_MODE,
        "upload_139_fallback_openlist": UPLOAD_139_FALLBACK_OPENLIST,
        "accounts": [],
        "_fetch_error": "",
        "_from_cache": False
    }
    try:
        async with httpx.AsyncClient(timeout=5.0, trust_env=False, proxy=None) as client:
            r = await client.get(f"{STEWARD_BASE_URL}/api/internal/upload_config")
            if r.status_code == 200:
                d = r.json()
                if d.get("code") == 200:
                    defaults.update({
                        "upload_189_mode": d.get("upload_189_mode", UPLOAD_189_MODE),
                        "upload_189_fallback_openlist": bool(d.get("upload_189_fallback_openlist", UPLOAD_189_FALLBACK_OPENLIST)),
                        "upload_189_threads": int(d.get("upload_189_threads", UPLOAD_189_THREADS)),
                        "upload_139_mode": d.get("upload_139_mode", UPLOAD_139_MODE),
                        "upload_139_fallback_openlist": bool(d.get("upload_139_fallback_openlist", UPLOAD_139_FALLBACK_OPENLIST)),
                        "accounts": d.get("accounts", []),
                        "_fetch_error": "",
                        "_from_cache": False
                    })
                    if defaults["accounts"]:
                        _save_steward_cache(defaults)
                    return defaults
                else:
                    defaults["_fetch_error"] = f"API返回异常: {d.get('msg', d)}"
            else:
                defaults["_fetch_error"] = f"HTTP {r.status_code}: {r.text[:100]}"
    except Exception as e:
        defaults["_fetch_error"] = str(e)

    # 主服务器失联或返回异常时，自动加载本地缓存的最近一次有效凭证与开关
    cached = _load_steward_cache()
    if cached:
        defaults.update({
            "upload_189_mode": cached.get("upload_189_mode", UPLOAD_189_MODE),
            "upload_189_fallback_openlist": bool(cached.get("upload_189_fallback_openlist", UPLOAD_189_FALLBACK_OPENLIST)),
            "upload_189_threads": int(cached.get("upload_189_threads", UPLOAD_189_THREADS)),
            "upload_139_mode": cached.get("upload_139_mode", UPLOAD_139_MODE),
            "upload_139_fallback_openlist": bool(cached.get("upload_139_fallback_openlist", UPLOAD_139_FALLBACK_OPENLIST)),
            "accounts": cached.get("accounts", []),
            "_from_cache": True
        })
    return defaults

async def request_steward_refresh_slot(slot_num, force_relogin=False):
    try:
        async with httpx.AsyncClient(timeout=25.0, trust_env=False, proxy=None) as client:
            r = await client.post(
                f"{STEWARD_BASE_URL}/api/internal/refresh_slot",
                json={"slot": int(slot_num), "force_relogin": bool(force_relogin)}
            )
            if r.status_code == 200:
                d = r.json()
                if d.get("code") == 200 and d.get("session_key"):
                    new_sk = d.get("session_key")
                    new_ck = d.get("cookie", "")
                    _update_steward_cache_slot(slot_num, new_sk, new_ck)
                    return new_sk, new_ck
    except Exception:
        pass
    return "", ""

def calc_file_hash(file_path, algo="sha256"):
    h = hashlib.new(algo)
    with open(file_path, "rb") as f:
        while True:
            chunk = f.read(4 * 1024 * 1024)
            if not chunk:
                break
            h.update(chunk)
    return h.hexdigest()

def get_dynamic_slice_size(file_size):
    """对齐天翼云官方与 casplay.py 的分片大小计算公式，保证原生直传与 .cas 秒传 100% 匹配"""
    D = 10485760  # 10MB
    if file_size > D * 2 * 999:
        return max(math.ceil(file_size / 1999 / D), 5) * D
    elif file_size > D * 999:
        return D * 2
    return D

def calc_189_cas_info(file_path, display_name, junk_data=b""):
    raw_size = os.path.getsize(file_path)
    file_size = raw_size + len(junk_data)
    current_slice_size = get_dynamic_slice_size(file_size)
    chunk_size = 4 * 1024 * 1024

    full_md5_compressor = hashlib.md5()
    slice_md5_hexs = []
    slice_md5_compressor = hashlib.md5()
    slice_bytes_acc = 0

    def _feed(data):
        nonlocal slice_md5_compressor, slice_bytes_acc
        view = memoryview(data)
        pos = 0
        total = len(view)
        while pos < total:
            need = current_slice_size - slice_bytes_acc
            take = min(need, total - pos)
            part = view[pos:pos + take]
            full_md5_compressor.update(part)
            slice_md5_compressor.update(part)
            slice_bytes_acc += take
            pos += take
            if slice_bytes_acc == current_slice_size:
                slice_md5_hexs.append(slice_md5_compressor.hexdigest().upper())
                slice_md5_compressor = hashlib.md5()
                slice_bytes_acc = 0

    with open(file_path, "rb") as f:
        while True:
            chunk = f.read(chunk_size)
            if not chunk:
                break
            _feed(chunk)
    if junk_data:
        _feed(junk_data)
    if slice_bytes_acc > 0:
        slice_md5_hexs.append(slice_md5_compressor.hexdigest().upper())

    full_md5 = full_md5_compressor.hexdigest().upper()
    if file_size > current_slice_size:
        joined_text = "\n".join(slice_md5_hexs)
        slice_md5 = hashlib.md5(joined_text.encode("utf-8")).hexdigest().upper()
    else:
        slice_md5 = full_md5

    cas_payload = {
        "name": display_name,
        "size": file_size,
        "md5": full_md5,
        "sliceMd5": slice_md5,
        "create_time": str(int(time.time()))
    }
    json_str = json.dumps(cas_payload, ensure_ascii=False, separators=(",", ":"))
    cas_b64_bytes = base64.b64encode(json_str.encode("utf-8"))
    return full_md5, slice_md5, cas_b64_bytes



# =================================================================
# 🤫 日志与全局状态
# =================================================================
logging.basicConfig(level=logging.INFO, format='[%(asctime)s] %(message)s', datefmt='%H:%M:%S')
logging.getLogger("pyrogram").setLevel(logging.WARNING)
logging.getLogger("httpx").setLevel(logging.WARNING)
logger = logging.getLogger("TGEngine")

app = Client(
    "tg_robust_leecher_v15",
    api_id=API_ID,
    api_hash=API_HASH,
    proxy=TG_PROXY
)

# 🚦 全局大盘与锁
GLOBAL_ROUTE_CACHE = {
    "folder_name": "", "category": "", "folder_season": 1, "file_season": 1,
    "year": "", "version": "", "file_version": "", "expire_time": 0,
    "manual_ep": None, "enable_139": False, "enable_xm": False, "enable_pool": False
}
GLOBAL_ACTIVE_LOCKS = set()
GLOBAL_MEDIA_GROUPS = {}
GLOBAL_CANCEL_TASKS = set()
GLOBAL_PAUSE_EVENT = asyncio.Event()
GLOBAL_PAUSE_EVENT.set()

# 🔥 完全独立的双轨锁 (互不阻塞)
GLOBAL_TRANSFER_LOCK = asyncio.Semaphore(1)   # TG 下载专属锁
GLOBAL_UPLOAD_LOCK = asyncio.Semaphore(1)     # 189 高速上传锁
GLOBAL_139_UPLOAD_LOCK = asyncio.Semaphore(1) # 139 上传独立锁
ACTIVE_JOB_COUNT = 0                          # 精确活跃任务计数器（覆盖下载、洗码、189/139上传与/reup）

def _is_engine_busy():
    return (
        ACTIVE_JOB_COUNT > 0
        or GLOBAL_TRANSFER_LOCK.locked()
        or GLOBAL_UPLOAD_LOCK.locked()
        or GLOBAL_139_UPLOAD_LOCK.locked()
    )

GLOBAL_STOP_SWEEP = False

async def notify_steward_log(msg, level="INFO"):
    logger.info(f"[{level}] {msg}")
    try:
        async with httpx.AsyncClient(timeout=2.0, trust_env=False, proxy=None) as client:
            await client.post(f"{STEWARD_BASE_URL}/api/remote_log", json={"level": level, "msg": msg})
    except Exception:
        pass

async def probe_189_exists(full_md5, slice_md5, file_size, display_name):
    """返回 (exists: bool, blacklisted: bool, err_msg: str)"""
    url = f"{STEWARD_BASE_URL}/api/probe_189"
    payload = {"md5": full_md5, "sliceMd5": slice_md5, "size": file_size, "name": display_name}
    try:
        async with httpx.AsyncClient(timeout=20.0, trust_env=False, proxy=None) as client:
            resp = await client.post(url, json=payload)
            if resp.status_code == 200:
                data = resp.json()
                if data.get("code") == 200:
                    return bool(data.get("exists", False)), bool(data.get("blacklisted", False)), ""
            return False, False, f"HTTP {resp.status_code}: {resp.text[:100]}"
    except Exception as e:
        return False, False, str(e)

async def push_pool_to_steward(cas_path, remux_flag, title, year, is_movie, folder_season, ep_val):
    """将带 `入池/进池` 标签的 189 CAS 直接上报主服 5000 统一入池"""
    if not cas_path or not os.path.isfile(cas_path):
        return
    try:
        with open(cas_path, "r", encoding="utf-8", errors="ignore") as fc:
            raw_b64 = "".join(fc.read().strip().split())
        if not raw_b64:
            return
    except Exception:
        return

    item = {
        "base64": raw_b64,
        "filename": os.path.basename(cas_path),
        "is_remux": bool(remux_flag),
        "title": title,
        "year": year,
        "media_type": "movie" if is_movie else "tv",
        "season": folder_season if not is_movie else None,
        "episode": ep_val if not is_movie else None,
    }
    url = f"{STEWARD_BASE_URL}/api/internal/pool_push"
    payload = {"source": f"autotg:{socket.gethostname()}", "items": [item]}
    try:
        async with httpx.AsyncClient(timeout=90.0, trust_env=False, proxy=None) as client:
            resp = await client.post(url, json=payload)
            if resp.status_code == 200:
                d = resp.json()
                s = d.get("summary") or {}
                if d.get("msg") and d.get("msg") != "OK":
                    await notify_steward_log(f"⏭️ [片池上报] 主服提示: {d.get('msg')}")
                else:
                    await notify_steward_log(
                        f"📡 [片池上报完成] `{os.path.basename(cas_path)}` -> 入库:{s.get('accepted', 0)} 重复:{s.get('duplicated', 0)} "
                        f"待认领:{s.get('staged', 0)} 失败:{s.get('failed', 0)} 跳过:{s.get('skipped_local', 0)}"
                    )
            else:
                await notify_steward_log(f"⚠️ [片池上报异常] 主服返回 HTTP {resp.status_code}: {resp.text[:120]}", level="WARNING")
    except Exception as e:
        await notify_steward_log(f"⚠️ [片池上报失败] 连接主服 5000 异常: {e}", level="WARNING")

async def ensure_189_cas_dual_write(cas_target_full, final_cas_path, sub_path, cas_file_name, cas_b64_bytes, olist_url, olist_token):
    os.makedirs(os.path.dirname(final_cas_path), exist_ok=True)
    temp_cas_path = f"{final_cas_path}.{os.getpid()}.tmp"
    with open(temp_cas_path, "wb") as f:
        f.write(cas_b64_bytes)
    os.replace(temp_cas_path, final_cas_path)

    if not olist_token:
        return True
    get_info_url = f"{olist_url}/api/fs/get"
    list_url = f"{olist_url}/api/fs/list"
    put_url = f"{olist_url}/api/fs/put"
    parent_cloud_dir = os.path.dirname(cas_target_full.replace("\\", "/"))
    headers_get = {"Authorization": olist_token, "Content-Type": "application/json"}
    try:
        async with httpx.AsyncClient(timeout=20.0, trust_env=False, proxy=None) as client:
            await asyncio.sleep(2)
            try:
                await client.post(list_url, json={"path": parent_cloud_dir, "refresh": True, "page": 1, "per_page": 0}, headers=headers_get)
            except Exception:
                pass
            resp = await client.post(get_info_url, json={"path": cas_target_full}, headers=headers_get)
            if resp.json().get("code") == 200:
                await notify_steward_log(f"🔗 [CAS双端就绪-天翼] `{sub_path}/{cas_file_name}`")
            else:
                put_headers = {
                    "Authorization": olist_token,
                    "File-Path": quote(cas_target_full),
                    "Content-Length": str(len(cas_b64_bytes)),
                    "Content-Type": "application/octet-stream"
                }
                put_resp = await client.put(put_url, content=cas_b64_bytes, headers=put_headers)
                if put_resp.status_code == 200 and put_resp.json().get("code") == 200:
                    await notify_steward_log(f"🔗 [CAS双端补齐-天翼] `{sub_path}/{cas_file_name}`")
                else:
                    await notify_steward_log(f"⚠️ [CAS云端补传失败-天翼] 本地已落盘，云端返回: {put_resp.text[:120]}", level="WARNING")
    except Exception as e:
        await notify_steward_log(f"⚠️ [CAS云端补传异常-天翼] 本地已落盘，云端同步出错: {e}", level="WARNING")
    return True

def clean_orphan_temp_files(max_age_hours=24):
    if os.path.exists(LOCAL_TEMP_DIR):
        now = time.time()
        for f in os.listdir(LOCAL_TEMP_DIR):
            file_path = os.path.join(LOCAL_TEMP_DIR, f)
            try:
                if os.path.isfile(file_path) and (now - os.path.getmtime(file_path)) > (max_age_hours * 3600):
                    os.remove(file_path)
            except Exception:
                pass

def load_listener_config():
    if not os.path.exists(TG_LISTENER_DB):
        dummy = {"trusted_channels": {}}
        with open(TG_LISTENER_DB, "w", encoding="utf-8") as f:
            json.dump(dummy, f, ensure_ascii=False, indent=4)
        return dummy
    try:
        with open(TG_LISTENER_DB, "r", encoding="utf-8") as f:
            return json.load(f)
    except Exception:
        return {"trusted_channels": {}}

def load_history():
    if os.path.exists(TG_HISTORY_DB):
        try:
            with open(TG_HISTORY_DB, 'r', encoding='utf-8') as f:
                return json.load(f)
        except Exception:
            pass
    return {}

def check_history(drama, file_season, ep, version=""):
    history = load_history()
    ver_tag = f".{version}" if version else ""
    base_name = drama.rstrip(".").replace(" ", ".")
    key = f"{base_name}.S{file_season:02d}E{ep:02d}{ver_tag}"
    if key in history:
        return True
    prefix = f"{base_name}.S{file_season:02d}E{ep:02d}"
    current_tags = set(t.lower() for t in version.split('.') if t)
    for hist_key in history:
        if hist_key.startswith(prefix):
            hist_version = hist_key[len(prefix):].strip(".")
            hist_tags = set(t.lower() for t in hist_version.split('.') if t)
            if current_tags == hist_tags:
                return True
    return False

def record_history(drama, file_season, ep, version=""):
    history = load_history()
    ver_tag = f".{version}" if version else ""
    base_name = drama.rstrip(".").replace(" ", ".")
    key = f"{base_name}.S{file_season:02d}E{ep:02d}{ver_tag}"
    if key not in history:
        history[key] = int(time.time())
        try:
            with open(TG_HISTORY_DB, 'w', encoding='utf-8') as f:
                json.dump(history, f, ensure_ascii=False, indent=2)
        except Exception:
            pass

def load_tg_routes():
    if os.path.exists(TG_ROUTE_DB):
        try:
            with open(TG_ROUTE_DB, 'r', encoding='utf-8') as f:
                return json.load(f)
        except Exception:
            pass
    return {}

def save_tg_routes(data):
    try:
        with open(TG_ROUTE_DB, 'w', encoding='utf-8') as f:
            json.dump(data, f, ensure_ascii=False, indent=2)
    except Exception:
        pass

async def fetch_tmdb_details(cn_title):
    if not TMDB_API_KEY:
        return datetime.datetime.now().strftime("%Y"), 9999
    clean_q = re.sub(r'S\d+$|\s+\d+$', '', cn_title).strip()
    url = f"https://api.themoviedb.org/3/search/multi?api_key={TMDB_API_KEY}&language=zh-CN&query={quote(clean_q)}&page=1"
    try:
        proxy_url = f"http://{TG_PROXY['hostname']}:{TG_PROXY['port']}"
        try:
            client = httpx.AsyncClient(proxy=proxy_url, timeout=8.0)
        except TypeError:
            client = httpx.AsyncClient(proxies=proxy_url, timeout=8.0)
        async with client:
            res = await client.get(url)
            results = res.json().get("results")
            if results:
                item = results[0]
                year = (item.get("first_air_date") or item.get("release_date") or "")[:4]
                if not year:
                    year = datetime.datetime.now().strftime("%Y")
                tmdb_id = item.get("id")
                media_type = item.get("media_type", "tv")
                total_eps = 9999
                if media_type == "tv" and tmdb_id:
                    det_url = f"https://api.themoviedb.org/3/tv/{tmdb_id}?api_key={TMDB_API_KEY}&language=zh-CN"
                    det_res = await client.get(det_url)
                    total_eps = det_res.json().get("number_of_episodes", 9999)
                return year, total_eps
    except Exception as e:
        logger.warning(f"⚠️ TMDB 查询异常 [{cn_title}]: {e}")
    return datetime.datetime.now().strftime("%Y"), 9999

def extract_pure_season(search_text):
    m = re.search(r'(?i)(?<![a-zA-Z0-9])(?:S|Season[\s._\-]*)0*(\d{1,2})(?=$|[\s._\-\]\)）】E])', search_text)
    if m: return int(m.group(1))
    m_cn = re.search(r'第\s*([0-9一二三四五六七八九十]+)\s*[季部]', search_text)
    if m_cn:
        val = m_cn.group(1)
        cn_map = {"一": 1, "二": 2, "三": 3, "四": 4, "五": 5, "六": 6, "七": 7, "八": 8, "九": 9, "十": 10}
        if val.isdigit(): return int(val)
        if val in cn_map: return cn_map[val]
        if val.startswith("十") and len(val) == 2: return 10 + cn_map.get(val[1], 0)
        if val.endswith("十") and len(val) == 2: return cn_map.get(val[0], 0) * 10
        if len(val) == 3 and val[1] == "十": return cn_map.get(val[0], 0) * 10 + cn_map.get(val[2], 0)
    return None

def extract_pure_episode(search_text, drama_anchor=None):
    text = search_text
    if drama_anchor:
        try: text = re.compile(re.escape(drama_anchor), re.IGNORECASE).sub(' ', text)
        except: pass
    m = re.search(r'(?i)E(?:P)?0*(\d+)', text)
    if m: return int(m.group(1))
    m = re.search(r'第\d+[季部].*?第\s*(\d+)\s*[集话期更]', text)
    if m: return int(m.group(1))
    m = re.search(r'第\s*(\d+)\s*[集话期更]', text)
    if m: return int(m.group(1))
    m = re.search(r'(?<![第\d])\s*(\d+)\s*[集话期更]', text)
    if m: return int(m.group(1))
    m_cn = re.search(r'第\s*([一二三四五六七八九十零百]+)\s*[集话期更]', text)
    if m_cn:
        cn_str = m_cn.group(1)
        cn_map = {"一":1, "二":2, "三":3, "四":4, "五":5, "六":6, "七":7, "八":8, "九":9, "十":10}
        if cn_str in cn_map: return cn_map[cn_str]
        if cn_str.startswith("十") and len(cn_str) == 2: return 10 + cn_map.get(cn_str[1], 0)
        if len(cn_str) == 3 and cn_str[1] == "十": return cn_map.get(cn_str[0],0)*10 + cn_map.get(cn_str[2],0)
        if cn_str.endswith("十") and len(cn_str) == 2: return cn_map.get(cn_str[0],0)*10
    clean_text = re.sub(r'(?i)(h264|h265|x264|x265|720p|1080p|2160p|4k|8k|web-dl|webrip)', '', text)
    m_trail = re.search(r'(?<!\d)0*(\d{1,3})(?!\d)', clean_text)
    if m_trail and not (1900 < int(m_trail.group(1)) < 2100): return int(m_trail.group(1))
    return None

def extract_split_part(search_text):
    m1 = re.search(r'(?i)\b(?:cd|part|pt|部分)[\s_.-]*(\d{1,2})\b', search_text)
    if m1: return f"pt{m1.group(1)}"
    m2 = re.search(r'第\s*(\d{1,2})\s*部分', search_text)
    if m2: return f"pt{m2.group(1)}"
    m_cn = re.search(r'[(（【\[]\s*(上|中|下)\s*[)）】\]]|(上|中|下)(?:篇|部|卷)', search_text)
    if m_cn:
        val = m_cn.group(1) or m_cn.group(2)
        return {"上": "pt1", "中": "pt2", "下": "pt3"}.get(val, "")
    return ""

def extract_media_tags(search_text):
    text = search_text.upper()
    tags = []
    if re.search(r'(2160P|4K)', text): tags.append("2160p")
    elif re.search(r'(1080P)', text): tags.append("1080p")
    elif re.search(r'(720P)', text): tags.append("720p")
    if re.search(r'(DV|DOVI|DOLBY VISION)', text): tags.append("DV")
    if re.search(r'(HDR10\+|HDR10|HDR)', text): tags.append("HDR")
    if re.search(r'(SDR)', text): tags.append("SDR")
    if re.search(r'(HQ|HIGH QUALITY)', text): tags.append("HQ")
    if re.search(r'(IQ)', text): tags.append("IQ")
    if re.search(r'(60FPS)', text): tags.append("60fps")
    return ".".join(tags)

def alter_file_hash(file_path):
    """零耗时极速洗码：在文件末尾追加 32~128 字节随机数据，彻底改变 MD5/SHA256"""
    try:
        if os.path.exists(file_path):
            with open(file_path, "a+b") as f:
                f.write(os.urandom(random.randint(32, 128)))
            return True
    except Exception:
        pass
    return False

async def trigger_strm_sync(url, file_name, drive_name):
    try:
        await asyncio.sleep(5)
        async with httpx.AsyncClient(timeout=15.0, trust_env=False, proxy=None) as client:
            resp = await client.get(url)
            if resp.status_code == 200:
                await notify_steward_log(f"🎬 [触发同步-{drive_name}] `{file_name}`")
            else:
                await notify_steward_log(f"⚠️ [同步异常-{drive_name}] HTTP {resp.status_code}", level="WARNING")
    except Exception as e:
        await notify_steward_log(f"⚠️ [同步失败-{drive_name}]: {e}", level="WARNING")

async def bg_fetch_cas_task(cas_target_full, final_cas_path, sub_path, cas_file_name, status_msg=None, olist_url=OLIST_URL, olist_token=OLIST_TOKEN, drive_name="189", sync_url=None, pool_meta=None):
    try:
        await asyncio.sleep(10)
        get_info_url = f"{olist_url}/api/fs/get"
        headers_get = {"Authorization": olist_token, "Content-Type": "application/json"}
        cas_downloaded = False

        for _ in range(30):
            try:
                async with httpx.AsyncClient(timeout=20.0, follow_redirects=True, trust_env=False, proxy=None) as client_get:
                    resp = await client_get.post(get_info_url, json={"path": cas_target_full}, headers=headers_get)
                    resp_data = resp.json()
                    if resp_data.get("code") == 200:
                        raw_url = resp_data["data"]["raw_url"]
                        resp_dl = await client_get.get(raw_url)
                        if resp_dl.status_code == 200 and len(resp_dl.content) > 0:
                            os.makedirs(os.path.dirname(final_cas_path), exist_ok=True)
                            temp_cas_path = final_cas_path + ".tmp"
                            with open(temp_cas_path, "wb") as f_cas:
                                f_cas.write(resp_dl.content)
                            os.replace(temp_cas_path, final_cas_path)
                            await notify_steward_log(f"🔗 [CAS镜像成功-{drive_name}] `{sub_path}/{cas_file_name}`")

                            if status_msg:
                                try: await status_msg.edit_text(f"🔗 **[{drive_name} CAS Ready]**\n📥 `{cas_file_name}`\n✅ 镜像完毕，等待接管！")
                                except: pass

                            if sync_url:
                                asyncio.create_task(trigger_strm_sync(sync_url, cas_file_name, drive_name))
                            else:
                                trigger_url = f"{HARVEST_BASE_URL}/force_harvest?path={quote(final_cas_path)}"
                                asyncio.create_task(trigger_strm_sync(trigger_url, cas_file_name, drive_name))

                            if pool_meta and pool_meta.get("enable_pool"):
                                asyncio.create_task(push_pool_to_steward(
                                    final_cas_path, pool_meta["remux"], pool_meta["title"],
                                    pool_meta["year"], pool_meta["is_movie"], pool_meta["folder_season"], pool_meta["ep_val"]
                                ))

                            cas_downloaded = True
                            break
            except Exception:
                pass
            if not cas_downloaded:
                await asyncio.sleep(10)

        if not cas_downloaded:
            if status_msg:
                try: await status_msg.edit_text(f"⚠️ **[{drive_name} CAS Fail]**\n❌ `{cas_file_name}`\n云端未生成或直链被拦截。")
                except: pass
    except Exception as e:
        await notify_steward_log(f"⚠️ [{drive_name} 派发失败]: {e}", level="WARNING")


# =================================================================
# 🟠 【统一引擎】139 直推接力 (服从主服开关 + 原生 .cas 归档，失败按开关回退 5255)
# =================================================================
async def upload_to_139_pipeline(local_path, cat, folder_name, folder_season, total_bytes, is_movie, standard_name, status_msg=None):
    rel_category_path = f"{cat}/{folder_name}" if is_movie else f"{cat}/{folder_name}/Season {folder_season}"
    final_cloud_dir_139 = f"{CLOUD_DIR_139}/{rel_category_path}"
    target_full_139 = f"{final_cloud_dir_139}/{standard_name}".replace("//", "/")

    msg_chat_id = status_msg.chat.id if status_msg else COMMAND_CENTER_CHAT
    msg_139 = None
    if status_msg:
        try: msg_139 = await app.send_message(msg_chat_id, f"🚀 **[139 Queue]** `{standard_name}`\n🚦 正在排队，等待前面任务执行完毕...")
        except: pass

    STAGING_BASE_DIR_139 = "/storage/emulated/0/Download/139cas"
    sub_path_139 = f"/{rel_category_path}"
    local_cas_dir_139 = f"{STAGING_BASE_DIR_139}{sub_path_139}"
    final_cas_path_139 = os.path.join(local_cas_dir_139, f"{standard_name}.cas")
    sync_url_139 = f"{HARVEST_BASE_URL}/api/trigger_139?path={quote(final_cloud_dir_139)}"

    async with GLOBAL_139_UPLOAD_LOCK:
        retry_count = 0
        while os.path.exists(local_path):
            try:
                await GLOBAL_PAUSE_EVENT.wait()
                sc = await fetch_steward_upload_config()
                eff_139_mode = sc.get("upload_139_mode", UPLOAD_139_MODE)
                eff_139_fallback = bool(sc.get("upload_139_fallback_openlist", UPLOAD_139_FALLBACK_OPENLIST))

                if eff_139_mode == "native" and direct_139_uploader.is_configured():
                    try:
                        if msg_139:
                            try: await msg_139.edit_text(f"🚀 **[139 Native]** `{standard_name}`\n⚡ 正在计算 SHA256 并执行秒传探测...")
                            except: pass

                        loop = asyncio.get_running_loop()
                        up_start_time = time.time()
                        last_ui_time = up_start_time
                        last_ui_bytes = 0

                        async def _edit_139_ui(text):
                            if msg_139:
                                try: await msg_139.edit_text(text)
                                except: pass

                        def _on_139_progress(sent, total):
                            nonlocal last_ui_time, last_ui_bytes
                            now = time.time()
                            duration = now - last_ui_time
                            if duration >= 8.0 or sent >= total:
                                bytes_diff = max(0, sent - last_ui_bytes)
                                speed_bps = bytes_diff / duration if duration > 0 else 0
                                speed_mb = speed_bps / (1024 * 1024)
                                pct = min(100, int(sent * 100 / total)) if total > 0 else 0
                                rem_bytes = max(0, total - sent)
                                eta_sec = rem_bytes / speed_bps if speed_bps > 0 else 0
                                eta_txt = f"{int(eta_sec // 60)}分{int(eta_sec % 60)}秒" if eta_sec > 60 else f"{int(eta_sec)}秒"

                                last_ui_time = now
                                last_ui_bytes = sent
                                ui_text = (
                                    f"🚀 **[139 Native Upload]** `{standard_name}`\n"
                                    f"🚄 线程: **{YUN139_UPLOAD_THREADS}** | 📈 速度: **{speed_mb:.2f} MB/s**\n"
                                    f"⏳ 进度: **{pct}%** | 剩余: **{eta_txt}**"
                                )
                                asyncio.run_coroutine_threadsafe(_edit_139_ui(ui_text), loop)

                        is_rapid_139, sha256_139, _, cas_b64_139 = await loop.run_in_executor(
                            None, direct_139_uploader.upload_and_get_cas, local_path, standard_name, b"", _on_139_progress
                        )

                        os.makedirs(local_cas_dir_139, exist_ok=True)
                        tmp_cas = f"{final_cas_path_139}.{os.getpid()}.tmp"
                        with open(tmp_cas, "wb") as fc:
                            fc.write(cas_b64_139)
                        os.replace(tmp_cas, final_cas_path_139)

                        cas_139_cloud_ok = False
                        if YUN139_CAS_FOLDER_ID.strip():
                            try:
                                await loop.run_in_executor(
                                    None,
                                    direct_139_uploader.upload_small_bytes,
                                    YUN139_CAS_FOLDER_ID.strip(), rel_category_path, f"{standard_name}.cas", cas_b64_139
                                )
                                cas_139_cloud_ok = True
                                await notify_steward_log(f"🔗 [CAS原生双端就绪-139] 本地落盘 + 云端原生归档: `/{rel_category_path}/{standard_name}.cas`")
                            except Exception as c139_e:
                                await notify_steward_log(f"⚠️ [CAS原生补传失败-139] {str(c139_e)[:100]}", level="WARNING")

                        if not cas_139_cloud_ok and OLIST_139_TOKEN and (not YUN139_CAS_FOLDER_ID.strip() or eff_139_fallback):
                            try:
                                async with httpx.AsyncClient(timeout=20.0, trust_env=False, proxy=None) as h_cas:
                                    await h_cas.put(
                                        f"{OLIST_139_URL}/api/fs/put",
                                        content=cas_b64_139,
                                        headers={
                                            "Authorization": OLIST_139_TOKEN,
                                            "File-Path": quote(f"{target_full_139}.cas"),
                                            "Content-Length": str(len(cas_b64_139)),
                                            "Content-Type": "application/octet-stream"
                                        }
                                    )
                            except Exception:
                                pass

                        mode_desc = "⚡ 秒传命中 (0流量)" if is_rapid_139 else f"🚄 {YUN139_UPLOAD_THREADS}线程原生直传"
                        await notify_steward_log(f"✅ [139原生完毕] `{standard_name}` ({mode_desc}) SHA256: {sha256_139[:8]}...")
                        if msg_139:
                            try: await msg_139.edit_text(f"🔗 **[139 CAS Ready]**\n📥 `{standard_name}.cas`\n✅ {mode_desc}，双端 CAS 已就绪！")
                            except: pass

                        asyncio.create_task(trigger_strm_sync(sync_url_139, f"{standard_name}.cas", "139"))
                        break
                    except Exception as nat139_e:
                        if eff_139_fallback and OLIST_139_TOKEN:
                            await notify_steward_log(f"⚠️ [139原生回退] 原生直传报错 ({str(nat139_e)[:100]})，自动回退 5255 队列...", level="WARNING")
                        else:
                            raise nat139_e

                put_url = f"{OLIST_139_URL}/api/fs/put"
                headers = {
                    "Authorization": OLIST_139_TOKEN,
                    "File-Path": quote(target_full_139),
                    "Content-Length": str(total_bytes),
                    "Content-Type": "application/octet-stream",
                    "As-Task": "true"
                }

                start_time = time.time()
                last_ui_time = start_time
                last_ui_bytes = 0

                already_queued = False
                try:
                    async with httpx.AsyncClient(timeout=10.0, trust_env=False, proxy=None) as h:
                        u_resp = await h.get(f"{OLIST_139_URL}/api/admin/task/upload/undone", headers={"Authorization": OLIST_139_TOKEN})
                        if u_resp.status_code == 200 and u_resp.json().get("code") == 200:
                            for t in u_resp.json().get("data", []):
                                if standard_name in t.get("name", ""):
                                    already_queued = True
                                    break
                except: pass

                if not already_queued:
                    with open(local_path, "rb") as f_upload:
                        async def file_iter_139():
                            nonlocal last_ui_time, last_ui_bytes
                            sent = 0
                            chunk_size = 1024 * 1024
                            while True:
                                await GLOBAL_PAUSE_EVENT.wait()
                                chunk = f_upload.read(chunk_size)
                                if not chunk: break
                                sent += len(chunk)
                                pct = int(sent * 100 / total_bytes)
                                now = time.time()
                                duration = now - last_ui_time
                                if duration >= 8.0 or sent == total_bytes:
                                    bytes_diff = sent - last_ui_bytes
                                    speed_bps = bytes_diff / duration if duration > 0 else 0
                                    speed_mb = speed_bps / (1024 * 1024)
                                    last_ui_time = now
                                    last_ui_bytes = sent
                                    if msg_139:
                                        try: await msg_139.edit_text(f"🚀 **[139 Local Cache]** `{standard_name}`\n📥 缓冲中... 速度: **{speed_mb:.2f} MB/s**\n⏳ 进度: **{pct}%**")
                                        except: pass
                                yield chunk

                        async with httpx.AsyncClient(timeout=httpx.Timeout(connect=10.0, read=None, write=None, pool=None), trust_env=False, proxy=None) as h:
                            resp = await h.put(put_url, content=file_iter_139(), headers=headers)

                    if resp.status_code != 200:
                        raise Exception(f"HTTP状态码异常: {resp.status_code}")
                    resp_data = resp.json()
                    if resp_data.get("code") != 200:
                        raise Exception(f"API报错: {resp_data.get('message', '未知错误')}")

                upload_undone_url = f"{OLIST_139_URL}/api/admin/task/upload/undone"
                clear_done_url = f"{OLIST_139_URL}/api/admin/task/upload/clear_done"
                poll_fs_url = f"{OLIST_139_URL}/api/fs/get"
                poll_fs_path = f"{target_full_139}.cas"
                state_map = {0: "排队中", 1: "运行中", 2: "已完成", 3: "取消中", 4: "已取消", 5: "失败"}

                cloud_start_time = time.time()
                last_cloud_ui_time = cloud_start_time
                last_cloud_bytes = 0

                while True:
                    await asyncio.sleep(5.0)
                    task_in_undone = False
                    task_progress = 0.0
                    raw_state = 1
                    try:
                        async with httpx.AsyncClient(timeout=10.0, trust_env=False, proxy=None) as h:
                            undone_resp = await h.get(upload_undone_url, headers={"Authorization": OLIST_139_TOKEN})
                            if undone_resp.status_code == 200 and undone_resp.json().get("code") == 200:
                                for t in undone_resp.json().get("data", []):
                                    if standard_name in t.get("name", ""):
                                        task_in_undone = True
                                        task_progress = t.get("progress", 0)
                                        raw_state = t.get("state", 1)
                                        break
                    except: pass

                    if task_in_undone:
                        now = time.time()
                        duration = now - last_cloud_ui_time
                        if duration >= 8.0:
                            task_state = state_map.get(raw_state, f"未知({raw_state})")
                            current_bytes = total_bytes * (task_progress / 100.0)
                            bytes_diff = current_bytes - last_cloud_bytes
                            speed_bps = bytes_diff / duration if duration > 0 else 0
                            speed_mb = speed_bps / (1024 * 1024)
                            rem_bytes = total_bytes - current_bytes
                            eta_sec = rem_bytes / speed_bps if speed_bps > 0 else 0
                            eta_txt = f"{int(eta_sec // 60)}分{int(eta_sec % 60)}秒" if eta_sec > 60 else f"{int(eta_sec)}秒"
                            last_cloud_ui_time = now
                            last_cloud_bytes = current_bytes
                            if msg_139:
                                try: await msg_139.edit_text(f"☁️ **[139 Cloud Task]** `{standard_name}`\n🚥 状态: **{task_state}**\n📈 云端网速: **{speed_mb:.2f} MB/s**\n⏳ 进度: **{task_progress:.1f}%** | 剩余: **{eta_txt}**")
                                except: pass
                        if time.time() - cloud_start_time > 14400:
                            raise Exception("139云端上传任务执行超时！")
                        continue

                    try:
                        async with httpx.AsyncClient(timeout=10.0, trust_env=False, proxy=None) as h:
                            fs_resp = await h.post(poll_fs_url, json={"path": poll_fs_path}, headers={"Authorization": OLIST_139_TOKEN, "Content-Type": "application/json"})
                            if fs_resp.json().get("code") != 200:
                                raise Exception("上传任务已消失，且139云端无CAS文件，上传彻底失败")
                    except Exception as e:
                        if "彻底失败" in str(e): raise e
                        raise Exception(f"校验139云端CAS文件异常: {e}")
                    break

                try:
                    async with httpx.AsyncClient(timeout=5.0, trust_env=False, proxy=None) as h:
                        await h.post(clear_done_url, headers={"Authorization": OLIST_139_TOKEN})
                except: pass

                os.makedirs(local_cas_dir_139, exist_ok=True)
                asyncio.create_task(bg_fetch_cas_task(
                    cas_target_full=poll_fs_path,
                    final_cas_path=final_cas_path_139,
                    sub_path=sub_path_139,
                    cas_file_name=f"{standard_name}.cas",
                    status_msg=msg_139,
                    olist_url=OLIST_139_URL,
                    olist_token=OLIST_139_TOKEN,
                    drive_name="139",
                    sync_url=sync_url_139
                ))
                break

            except Exception as e:
                retry_count += 1
                delay = 120 if retry_count == 1 else (300 if retry_count == 2 else (600 if retry_count == 3 else (900 if retry_count == 4 else 1800)))
                if msg_139 and retry_count < 5:
                    try: await msg_139.edit_text(f"⚠️ **[139 Error]** `{standard_name}`\n❌ 报错: `{str(e)[:50]}`\n⏳ 等待重试 ({retry_count}/5)...")
                    except: pass
                await notify_steward_log(f"⚠️ [139上传重试] {standard_name}: {str(e)[:100]}, 等待 {delay}s", level="WARNING")
                await asyncio.sleep(delay)

# =================================================================
# 🚀 【统一上传管道】189 无痕探测/原生直传/容灾/入池 + 139 接力
# =================================================================
async def unified_upload_pipeline(
    local_path, target_dir_189, cat, folder_name, folder_season, total_bytes,
    clean_base, file_season, ep_num, is_movie, standard_name, year="",
    history_tags="", status_msg=None, enable_139=False, skip_189=False,
    enable_xm=False, enable_pool=False
):
    global ACTIVE_JOB_COUNT
    ep_str_safe = f"{ep_num:02d}" if ep_num is not None else "00"
    ver_tag_norm = f".{history_tags.lstrip('.')}" if history_tags else ""
    task_lock_key = f"{clean_base}.S{file_season:02d}E{ep_str_safe}{ver_tag_norm}" if not is_movie else f"{clean_base}{ver_tag_norm}"
    msg_189 = status_msg
    pure_title = clean_base.replace(".", " ")
    rel_sub_dir = f"{cat}/{folder_name}" if is_movie else f"{cat}/{folder_name}/Season {folder_season}"
    STAGING_BASE_DIR_189 = "/storage/emulated/0/Download/189cas"
    sub_path_189 = f"/{rel_sub_dir}"
    local_cas_dir_189 = f"{STAGING_BASE_DIR_189}{sub_path_189}"
    cas_file_name_189 = f"{standard_name}.cas"
    final_cas_path_189 = os.path.join(local_cas_dir_189, cas_file_name_189)
    target_full_189 = f"{target_dir_189}/{standard_name}".replace("//", "/")
    cas_target_full_189 = f"{target_full_189}.cas"
    was_remux = bool(enable_xm)
    ACTIVE_JOB_COUNT += 1
    try:
        if not skip_189 and os.path.exists(local_path):
            await GLOBAL_PAUSE_EVENT.wait()
            sc = await fetch_steward_upload_config()
            eff_189_mode = sc.get("upload_189_mode", UPLOAD_189_MODE)
            eff_189_fallback = bool(sc.get("upload_189_fallback_openlist", UPLOAD_189_FALLBACK_OPENLIST))
            eff_189_threads = int(sc.get("upload_189_threads", UPLOAD_189_THREADS))
            steward_slots_map = {int(a["slot"]): dict(a) for a in sc.get("accounts", []) if a.get("slot")}

            async def _write_189_cas_native_or_fallback(preferred_slot_num, cas_b64_bytes):
                os.makedirs(os.path.dirname(final_cas_path_189), exist_ok=True)
                tmp_p = f"{final_cas_path_189}.{os.getpid()}.tmp"
                with open(tmp_p, "wb") as fc:
                    fc.write(cas_b64_bytes)
                os.replace(tmp_p, final_cas_path_189)

                if eff_189_mode == "native" and steward_slots_map:
                    candidate_slots = []
                    if preferred_slot_num in steward_slots_map:
                        candidate_slots.append(int(preferred_slot_num))
                    for s in SLOT_189_PRIORITY:
                        if s in steward_slots_map and s not in candidate_slots:
                            candidate_slots.append(int(s))
                    for s in sorted(steward_slots_map.keys()):
                        if s not in candidate_slots:
                            candidate_slots.append(int(s))

                    slots_with_cas = [s for s in candidate_slots if (steward_slots_map[s].get("cas_folder_id") or "").strip()]
                    if slots_with_cas:
                        ex_personal, _ = direct_189_uploader._load_quota_state()
                        last_cas_err = ""
                        for s_num in slots_with_cas:
                            if s_num in ex_personal:
                                continue
                            slot_obj = steward_slots_map[s_num]
                            cas_root_id = (slot_obj.get("cas_folder_id") or "").strip()
                            if not slot_obj.get("session_key") or not slot_obj.get("cookie"):
                                new_sk, new_ck = await request_steward_refresh_slot(s_num, force_relogin=False)
                                if new_sk:
                                    slot_obj["session_key"] = new_sk
                                    slot_obj["cookie"] = new_ck
                            for auth_try in range(2):
                                try:
                                    await asyncio.get_running_loop().run_in_executor(
                                        None,
                                        direct_189_uploader.upload_small_bytes_personal,
                                        slot_obj, cas_root_id, rel_sub_dir, cas_file_name_189, cas_b64_bytes
                                    )
                                    await notify_steward_log(f"🔗 [CAS原生双端就绪-天翼] 本地落盘 + 卡槽{s_num}(个人云): `{sub_path_189}/{cas_file_name_189}`")
                                    return True
                                except Direct189Error as de:
                                    last_cas_err = str(de)
                                    if auth_try == 0 and de.kind in ("auth", "ip_mismatch"):
                                        new_sk, new_ck = await request_steward_refresh_slot(s_num, force_relogin=(de.kind == "ip_mismatch"))
                                        if new_sk:
                                            slot_obj["session_key"] = new_sk
                                            slot_obj["cookie"] = new_ck
                                            continue
                                    if de.kind == "quota":
                                        direct_189_uploader._mark_quota_exhausted("personal", s_num)
                                        ex_personal.add(s_num)
                                    break
                                except Exception as e:
                                    last_cas_err = str(e)
                                    break
                        if eff_189_fallback and OLIST_TOKEN:
                            await notify_steward_log(f"⚠️ [CAS原生补传失败-天翼] ({last_cas_err[:80]})，回退 5244 补传...", level="WARNING")
                            return await ensure_189_cas_dual_write(cas_target_full_189, final_cas_path_189, sub_path_189, cas_file_name_189, cas_b64_bytes, OLIST_URL, OLIST_TOKEN)
                        return True
                if OLIST_TOKEN:
                    return await ensure_189_cas_dual_write(cas_target_full_189, final_cas_path_189, sub_path_189, cas_file_name_189, cas_b64_bytes, OLIST_URL, OLIST_TOKEN)
                return True

            async def _on_189_done(mode_desc, preferred_slot, cas_b64_bytes):
                await _write_189_cas_native_or_fallback(preferred_slot, cas_b64_bytes)
                if not is_movie and ep_num is not None:
                    record_history(clean_base, file_season, ep_num, history_tags)
                trigger_url = f"{HARVEST_BASE_URL}/force_harvest?path={quote(final_cas_path_189)}"
                asyncio.create_task(trigger_strm_sync(trigger_url, cas_file_name_189, "189"))
                if msg_189:
                    try: await msg_189.edit_text(f"🔗 **[189 CAS Ready]**\n📥 `{cas_file_name_189}`\n✅ {mode_desc}，双端 CAS 已就绪！")
                    except: pass
                if enable_pool:
                    await push_pool_to_steward(final_cas_path_189, was_remux, pure_title, year, is_movie, folder_season, ep_num)

            loop = asyncio.get_running_loop()
            if msg_189:
                try: await msg_189.edit_text(f"🔍 **[189 Probe]** `{standard_name}`\n⚡ 正在计算特征码并执行无痕秒传/黑名单探测...")
                except: pass

            full_md5_189, slice_md5_189, cas_b64_189 = await loop.run_in_executor(
                None, calc_189_cas_info, local_path, standard_name, b""
            )

            stage1_done = False
            if not enable_xm:
                probe_ok, probe_blacklisted, probe_err = await probe_189_exists(full_md5_189, slice_md5_189, total_bytes, standard_name)
                if probe_ok:
                    await notify_steward_log(f"⚡ [189无痕秒传命中] `{standard_name}` (0流量直出双端 CAS)")
                    pref_slot = SLOT_189_PRIORITY[0] if SLOT_189_PRIORITY else None
                    await _on_189_done("⚡ 189 无痕秒传命中 (0流量)", pref_slot, cas_b64_189)
                    stage1_done = True
                elif probe_blacklisted:
                    await notify_steward_log(f"🛡️ [黑名单自动洗码-189] `{standard_name}` 命中天翼版权黑名单，自动注入随机码重算...", level="WARNING")
                    if alter_file_hash(local_path):
                        total_bytes = os.path.getsize(local_path)
                        was_remux = True
                        full_md5_189, slice_md5_189, cas_b64_189 = await loop.run_in_executor(
                            None, calc_189_cas_info, local_path, standard_name, b""
                        )
                elif probe_err:
                    await notify_steward_log(f"⚠️ [189探测跳过] {probe_err[:80]}，转入常规上传", level="WARNING")

            if not stage1_done and eff_189_mode == "native" and steward_slots_map:
                ordered_slot_nums = [s for s in SLOT_189_PRIORITY if s in steward_slots_map]
                for s in sorted(steward_slots_map.keys()):
                    if s not in ordered_slot_nums:
                        ordered_slot_nums.append(s)

                async with GLOBAL_UPLOAD_LOCK:
                    ex_personal, ex_family = direct_189_uploader._load_quota_state()

                    async def _try_189_channel(channel, s_num):
                        slot_obj = steward_slots_map[s_num]
                        if not slot_obj.get("session_key") or (channel == "personal" and not slot_obj.get("cookie")):
                            new_sk, new_ck = await request_steward_refresh_slot(s_num, force_relogin=False)
                            if new_sk:
                                slot_obj["session_key"] = new_sk
                                slot_obj["cookie"] = new_ck

                        up_start = time.time()
                        last_ui_t = up_start
                        last_ui_b = 0

                        async def _edit_189_ui(txt):
                            if msg_189:
                                try: await msg_189.edit_text(txt)
                                except: pass

                        def _on_189_prog(sent, tot):
                            nonlocal last_ui_t, last_ui_b
                            now = time.time()
                            dur = now - last_ui_t
                            if dur >= 8.0 or sent >= tot:
                                diff = max(0, sent - last_ui_b)
                                spd = diff / dur if dur > 0 else 0
                                spd_mb = spd / (1024 * 1024)
                                pct = min(100, int(sent * 100 / tot)) if tot > 0 else 0
                                rem = max(0, tot - sent)
                                eta = rem / spd if spd > 0 else 0
                                eta_t = f"{int(eta // 60)}分{int(eta % 60)}秒" if eta > 60 else f"{int(eta)}秒"
                                last_ui_t, last_ui_b = now, sent
                                ch_cn = "个人云" if channel == "personal" else "家庭云"
                                asyncio.run_coroutine_threadsafe(_edit_189_ui(
                                    f"🚀 **[189 Native · 卡槽{s_num}{ch_cn}]** `{standard_name}`\n"
                                    f"🚄 线程: **{eff_189_threads}** | 📈 速度: **{spd_mb:.2f} MB/s**\n"
                                    f"⏳ 进度: **{pct}%** | 剩余: **{eta_t}**"
                                ), loop)

                        for auth_try in range(2):
                            try:
                                is_r, _ = await loop.run_in_executor(
                                    None,
                                    direct_189_uploader.upload_via_channel,
                                    channel, slot_obj, local_path, standard_name,
                                    full_md5_189, slice_md5_189, total_bytes, b"", eff_189_threads, _on_189_prog
                                )
                                return True, is_r, None
                            except Direct189Error as de:
                                if auth_try == 0 and de.kind in ("auth", "ip_mismatch"):
                                    new_sk, new_ck = await request_steward_refresh_slot(s_num, force_relogin=(de.kind == "ip_mismatch"))
                                    if new_sk:
                                        slot_obj["session_key"] = new_sk
                                        slot_obj["cookie"] = new_ck
                                        continue
                                return False, False, de
                            except Exception as e:
                                return False, False, Direct189Error(_classify_189_error(e), str(e))
                        return False, False, Direct189Error("auth", "凭证刷新后依然失败")

                    nat_ok, nat_rapid, nat_desc, nat_err, nat_slot = False, False, "", "", None
                    switch_to_family_slot = None

                    for s_num in ordered_slot_nums:
                        if not steward_slots_map[s_num].get("personal_folder_id") or s_num in ex_personal:
                            continue
                        await notify_steward_log(f"🚀 [189原生直传] 卡槽{s_num}(个人云) 启动 {eff_189_threads} 线程: `{standard_name}`")
                        ok, is_r, err = await _try_189_channel("personal", s_num)
                        if ok:
                            nat_ok, nat_rapid, nat_desc, nat_slot = True, is_r, f"卡槽{s_num}(个人云)", s_num
                            break
                        nat_err = str(err)
                        if err.kind == "quota":
                            direct_189_uploader._mark_quota_exhausted("personal", s_num)
                            ex_personal.add(s_num)
                            await notify_steward_log(f"🚨 [200G额度熔断-189原生] 卡槽{s_num}(个人云) 今日流量已满，切换下一卡槽！", level="WARNING")
                        elif err.kind == "s3":
                            await notify_steward_log(f"🔀 [S3故障切家庭云] 卡槽{s_num} 遭遇 S3/节点超时，切家庭云兜底！", level="WARNING")
                            switch_to_family_slot = s_num
                            break
                        else:
                            await notify_steward_log(f"⚠️ [189原生个人云异常] 卡槽{s_num}: {nat_err[:100]}", level="WARNING")

                    if not nat_ok:
                        family_order = list(ordered_slot_nums)
                        if switch_to_family_slot in family_order:
                            family_order.remove(switch_to_family_slot)
                            family_order.insert(0, switch_to_family_slot)
                        for s_num in family_order:
                            so = steward_slots_map[s_num]
                            if not (so.get("family_id") and so.get("family_folder_id")) or s_num in ex_family:
                                continue
                            await notify_steward_log(f"🛡️ [189原生家庭云兜底] 卡槽{s_num}(家庭云) 启动 {eff_189_threads} 线程: `{standard_name}`")
                            ok, is_r, err = await _try_189_channel("family", s_num)
                            if ok:
                                nat_ok, nat_rapid, nat_desc, nat_slot = True, is_r, f"卡槽{s_num}(家庭云兜底)", s_num
                                break
                            nat_err = str(err)
                            if err.kind == "quota":
                                direct_189_uploader._mark_quota_exhausted("family", s_num)
                                ex_family.add(s_num)

                if nat_ok:
                    m_txt = "⚡ 秒传命中(0流量)" if nat_rapid else f"🚄 {nat_desc} {eff_189_threads}线程原生直传"
                    await _on_189_done(m_txt, nat_slot, cas_b64_189)
                    stage1_done = True
                elif eff_189_fallback and OLIST_TOKEN:
                    await notify_steward_log(f"⚠️ [189原生兜底] 原生通道均失败 ({nat_err[:80]})，回退 5244 上传...", level="WARNING")
                else:
                    await notify_steward_log(f"❌ [189原生失败] `{standard_name}`: {nat_err[:120]}", level="ERROR")
                    if msg_189:
                        try: await msg_189.edit_text(f"❌ **[189 Native Fail]** `{standard_name}`\n{nat_err[:100]}")
                        except: pass
                    stage1_done = True

            if not stage1_done and OLIST_TOKEN:
                retry_count = 0
                while os.path.exists(local_path):
                    try:
                        put_url = f"{OLIST_URL}/api/fs/put"
                        headers = {"Authorization": OLIST_TOKEN, "File-Path": quote(target_full_189), "Content-Length": str(total_bytes), "Content-Type": "application/octet-stream"}
                        async with GLOBAL_UPLOAD_LOCK:
                            start_time = time.time()
                            last_ui_time = start_time
                            with open(local_path, "rb") as f_upload:
                                async def file_iter():
                                    nonlocal last_ui_time
                                    sent = 0
                                    chunk_size = 1024 * 1024
                                    while True:
                                        await GLOBAL_PAUSE_EVENT.wait()
                                        chunk = f_upload.read(chunk_size)
                                        if not chunk: break
                                        sent += len(chunk)
                                        pct = int(sent * 100 / total_bytes)
                                        now = time.time()
                                        if now - last_ui_time > 8.0 or sent == total_bytes:
                                            last_ui_time = now
                                            duration = now - start_time
                                            speed_bps = sent / duration if duration > 0 else 0
                                            speed_mb = speed_bps / (1024 * 1024)
                                            rem_bytes = total_bytes - sent
                                            eta_sec = rem_bytes / speed_bps if speed_bps > 0 else 0
                                            eta_txt = f"{int(eta_sec // 60)}分{int(eta_sec % 60)}秒" if eta_sec > 60 else f"{int(eta_sec)}秒"
                                            if msg_189:
                                                try: await msg_189.edit_text(f"🚀 **[189 5244 Upload]** `{standard_name}`\n📈 速度: **{speed_mb:.2f} MB/s**\n⏳ 进度: **{pct}%** | 剩余: **{eta_txt}**")
                                                except: pass
                                        yield chunk

                                async with httpx.AsyncClient(timeout=httpx.Timeout(connect=10.0, read=None, write=None, pool=None), trust_env=False, proxy=None) as h:
                                    resp = await h.put(put_url, content=file_iter(), headers=headers)

                        if resp.status_code != 200:
                            raise Exception(f"HTTP状态码异常: {resp.status_code}")
                        resp_data = resp.json()
                        if resp_data.get("code") == 200:
                            if not is_movie and ep_num is not None:
                                record_history(clean_base, file_season, ep_num, history_tags)
                            os.makedirs(local_cas_dir_189, exist_ok=True)
                            pool_meta = {
                                "enable_pool": enable_pool, "remux": was_remux, "title": pure_title,
                                "year": year, "is_movie": is_movie, "folder_season": folder_season, "ep_val": ep_num
                            }
                            asyncio.create_task(bg_fetch_cas_task(
                                cas_target_full_189, final_cas_path_189, sub_path_189, cas_file_name_189,
                                status_msg=msg_189, olist_url=OLIST_URL, olist_token=OLIST_TOKEN,
                                drive_name="189", pool_meta=pool_meta
                            ))
                            break
                        else:
                            raise Exception(f"API报错: {resp_data.get('message', '未知错误')}")
                    except Exception as e:
                        retry_count += 1
                        delay = 120 if retry_count == 1 else (300 if retry_count == 2 else (600 if retry_count == 3 else (900 if retry_count == 4 else 1800)))
                        if msg_189 and retry_count < 5:
                            try: await msg_189.edit_text(f"⚠️ **[189 Error]** `{standard_name}`\n❌ 报错: `{str(e)[:50]}`\n⏳ 等待重试 ({retry_count}/5)...")
                            except: pass
                        await notify_steward_log(f"⚠️ [189上传重试] {standard_name}: {str(e)[:100]}, 等待 {delay}s", level="WARNING")
                        await asyncio.sleep(delay)
        elif skip_189:
            if msg_189:
                try: await msg_189.edit_text(f"⏭️ **[Skip 189]** `{standard_name}`\n已指定仅推 139，直接切入队列...")
                except: pass

        if enable_139 and os.path.exists(local_path):
            await upload_to_139_pipeline(
                local_path=local_path, cat=cat, folder_name=folder_name,
                folder_season=folder_season, total_bytes=total_bytes,
                is_movie=is_movie, standard_name=standard_name, status_msg=msg_189
            )

        success_msg = f"🎉 **[All Finish]** ➔ `{standard_name}`\n✅ 该文件已成功推送，释放本地空间！"
        if msg_189:
            try: await msg_189.edit_text(success_msg)
            except: pass
        else:
            try: await app.send_message(COMMAND_CENTER_CHAT, success_msg)
            except Exception:
                try: await app.send_message("me", success_msg)
                except: pass

    finally:
        ACTIVE_JOB_COUNT = max(0, ACTIVE_JOB_COUNT - 1)
        if os.path.exists(local_path):
            try: os.remove(local_path)
            except: pass
        GLOBAL_ACTIVE_LOCKS.discard(task_lock_key)

STANDARD_CATS = ["华语剧", "欧美剧", "日韩剧", "短剧", "华语电影", "欧美电影", "日韩电影", "演唱会", "国漫", "日漫", "综艺", "纪录片"]

@app.on_message(filters.chat(COMMAND_CENTER_CHAT) & filters.command(["sub", "unsub", "list", "add", "del", "go", "history", "ping", "rm", "clean", "scan", "rmh", "setdir", "cancel", "reup", "clh", "pause", "resume"]) & filters.user("me"))
async def manage_system_commands(client, message):
    global GLOBAL_STOP_SWEEP
    command = message.command[0].lower()
    config = load_listener_config()

    if command == "pause":
        GLOBAL_PAUSE_EVENT.clear()
        return await message.reply_text("⏸️ **[System Paused]** 全线挂起！\nTG拉取与云端直推已全部急刹车，宽带已释放给 BT！")

    if command == "resume":
        GLOBAL_PAUSE_EVENT.set()
        return await message.reply_text("▶️ **[System Resumed]** 封印解除！\n双轨传输引擎恢复全速运转！")
    
    # 🔥 核心更新：批量本地遗留文件强制重推引擎
    if command == "reup":
        args = message.command[1:]
        if len(args) < 1: 
            return await message.reply_text("⚠️ 语法：`/reup [剧名关键字 或 all] [分类] [可选:年份] [c139|only139] [xm]`\n例如：`/reup all 欧美剧 xm` 或 `/reup 灿如繁星 欧美剧 c139`")
        
        enable_139, skip_189, enable_xm, enable_pool = False, False, False, False
        for i in range(len(args)-1, -1, -1):
            arg_lower = args[i].lower()
            if arg_lower == "c139": enable_139 = True; args.pop(i)
            elif arg_lower == "only139": enable_139 = True; skip_189 = True; args.pop(i)
            elif arg_lower == "xm": enable_xm = True; args.pop(i)
            elif arg_lower in ("入池", "进池", "#入池", "#进池"): enable_pool = True; args.pop(i)
                
        custom_year = next((args.pop(i) for i, arg in enumerate(args) if arg.isdigit() and len(arg) == 4 and (1900 < int(arg) < 2100)), None)
        
        cat_idx = next((i for i, arg in enumerate(args) if any(arg.startswith(c) for c in STANDARD_CATS)), -1)
        category = args.pop(cat_idx) if cat_idx != -1 else (args.pop(-1) if len(args) > 1 else "未分类")

        kw = args[0].lower() if args else "all"
        is_all = (kw == "all")
        
        found_files = []
        if os.path.exists(LOCAL_TEMP_DIR):
            for f in os.listdir(LOCAL_TEMP_DIR):
                if os.path.isfile(os.path.join(LOCAL_TEMP_DIR, f)):
                    if is_all or kw in f.lower():
                        found_files.append(f)
                    
        if not found_files:
            return await message.reply_text(f"❌ 在 tg_temp 文件夹中未找到匹配的视频文件，可能已被清理。")
            
        await message.reply_text(f"🔍 成功截获 {len(found_files)} 个遗留文件，启动批量补推引擎！")
        
        for fname in found_files:
            local_path = os.path.join(LOCAL_TEMP_DIR, fname)
            total_bytes = os.path.getsize(local_path)
            
            # 🔥 修复致命逻辑：智能剥离文件名开头的 [版本号]_ 前缀，还原真实文件名！
            v_match = re.match(r'^\[(.*?)\]_(.*)$', fname)
            if v_match:
                extracted_version = v_match.group(1)
                real_fname = v_match.group(2)
            else:
                extracted_version = ""
                real_fname = fname
            
            # 智能反向推导剧名、季数、集数
            m_tv = re.search(r'^(.*?)\.S(\d+)E(\d+)\.(.*?)$', real_fname, re.IGNORECASE)
            m_movie = re.search(r'^(.*?)\.(19\d{2}|20\d{2})\.(.*?)$', real_fname)
            
            is_movie = "电影" in category or category in ["演唱会", "纪录片"]
            year = ""
            file_season = folder_season = ep_num = 1
            
            if m_tv and not is_movie:
                clean_base = m_tv.group(1).replace(".", " ")
                file_season = folder_season = int(m_tv.group(2))
                ep_num = int(m_tv.group(3))
                m_year = re.search(r'\b(20\d{2})\b', real_fname)
                if m_year: year = m_year.group(1)
            elif m_movie and is_movie:
                clean_base = m_movie.group(1).replace(".", " ")
                year = m_movie.group(2)
            else:
                # 兜底：如果命名严重不规范，直接降级去后缀作为名字
                clean_base = os.path.splitext(real_fname)[0].replace(".", " ")
            
            final_year = custom_year if custom_year else year
            folder_name = f"{clean_base} ({final_year})" if final_year else clean_base
            if extracted_version:
                folder_name = f"{folder_name} {extracted_version}"
            
            current_mount = get_mount_root()
            if is_movie: target_dir = f"{current_mount}/{category}/{folder_name}"
            else: target_dir = f"{current_mount}/{category}/{folder_name}/Season {folder_season}"
            
            status_msg = await message.reply_text(f"🚀 **[Reup Queue]** `{real_fname}`")
            
            if enable_xm:
                if alter_file_hash(local_path):
                    total_bytes = os.path.getsize(local_path)
            asyncio.create_task(unified_upload_pipeline(
                local_path=local_path, target_dir_189=target_dir, cat=category,
                folder_name=folder_name, folder_season=folder_season, total_bytes=total_bytes,
                clean_base=clean_base.replace(" ", "."), file_season=file_season, ep_num=ep_num,
                is_movie=is_movie, standard_name=real_fname, year=final_year,
                history_tags=extracted_version, status_msg=status_msg, enable_139=enable_139,
                skip_189=skip_189, enable_xm=enable_xm, enable_pool=enable_pool
            ))
            await asyncio.sleep(1.5) # 防止发消息太快被官方拉黑
        return

    if command == "ping":
        uptime_minutes = int((time.time() - START_TIME) / 60)
        return await message.reply_text(f"🟢 **[System OK]**\n⏱️ 存活: `{uptime_minutes}` 分钟")

    if command == "setdir":
        if len(message.command) < 2: return await message.reply_text(f"📁 当前上传目录: `{get_mount_root()}`\n⚠️ 语法：`/setdir [新目录路径]`")
        new_dir = message.command[1]
        set_mount_root(new_dir)
        return await message.reply_text(f"✅ 上传主目录已成功切换至: `{new_dir}`")

    if command == "clean":
        count = 0
        if os.path.exists(LOCAL_TEMP_DIR):
            for f in os.listdir(LOCAL_TEMP_DIR):
                try: os.remove(os.path.join(LOCAL_TEMP_DIR, f)); count += 1
                except: pass
        return await message.reply_text(f"🧹 抹除 `{count}` 个遗留碎片！")

    if command == "cancel":
        kw = " ".join(message.command[1:]).lower() if len(message.command) > 1 else "all"
        if kw == "all":
            GLOBAL_STOP_SWEEP = True
            GLOBAL_CANCEL_TASKS.add("ALL")
            GLOBAL_ACTIVE_LOCKS.clear()
            
            # 🔥 修复补丁：5秒后自动解除全局封印，防止永久阻塞后续新任务
            async def clear_all_lock():
                await asyncio.sleep(5)
                GLOBAL_CANCEL_TASKS.discard("ALL")
            asyncio.create_task(clear_all_lock())
            
            return await message.reply_text("🛑 已下达最高追杀令：全局清空 TG 队列、拉闸后台扫荡、销毁底层 Aria2 任务！")
        else:
            kws = kw.split()
            matched = [name for name in GLOBAL_ACTIVE_LOCKS if all(k in name.lower() for k in kws)]
            if not matched: return await message.reply_text(f"❌ 没找到包含 `{kw}` 的任务。")
            for name in matched: GLOBAL_CANCEL_TASKS.add(name)
            return await message.reply_text(f"🛑 已取消：\n" + "\n".join([f"`{name}`" for name in matched]))

    if command == "rm":
        if len(message.command) < 2: return await message.reply_text("⚠️ 语法：`/rm [航线剧名关键字]` 或 `/rm all`")
        kw = " ".join(message.command[1:]).lower()
        routes = load_tg_routes()
        
        # 🔥 新增：全局清空模式
        if kw == "all":
            route_count = len(routes)
            if route_count == 0: return await message.reply_text("📭 航线记录已经是空的了。")
            routes.clear()
            save_tg_routes(routes)
            return await message.reply_text(f"🗑️ **[Global Wipe]** 已彻底清空全部 `{route_count}` 条记忆航线！")
            
        # 常规模糊匹配删除模式
        matched_keys = [k for k in routes.keys() if kw in k.lower()]
        if not matched_keys: return await message.reply_text(f"❌ 没找到包含 `{kw}` 的航线")
        for k in matched_keys: del routes[k]
        save_tg_routes(routes)
        return await message.reply_text(f"🗑️ 已彻底删除 {len(matched_keys)} 条航线记录！")

    if command == "rmh":
        if len(message.command) < 2: return await message.reply_text("⚠️ `/rmh [剧名关键字]`")
        kw = " ".join(message.command[1:]).lower()
        history = load_history()
        matched_keys = [k for k in history.keys() if kw in k.lower()]
        if not matched_keys: return await message.reply_text(f"❌ 历史库里没找到包含 `{kw}` 的记录")
        for k in matched_keys: del history[k]
        with open(TG_HISTORY_DB, 'w', encoding='utf-8') as f: json.dump(history, f, ensure_ascii=False, indent=2)
        return await message.reply_text(f"🗑️ 已抹除 {len(matched_keys)} 条历史记录！")

    if command == "history":
        history = load_history()
        if not history: return await message.reply_text("📭 历史账本目前是空的。")
        sorted_hist = sorted(history.items(), key=lambda x: x[1], reverse=True)[:15]
        msg_text = "📜 **[History]**\n\n"
        for k, v in sorted_hist:
            time_str = datetime.datetime.fromtimestamp(v).strftime('%m-%d %H:%M')
            msg_text += f"🔹 `{k}`  *(于 {time_str})*\n"
        return await message.reply_text(msg_text)
    
    if command == "clh":
        config = load_listener_config()
        history = load_history()
        
        if not history: 
            return await message.reply_text("📭 历史账本目前是空的，无需清理。")
        
        # 1. 提取当前所有在追订阅的剧名基准 (剔除版本号后缀，并转换为历史记录的 '.' 格式)
        active_bases = set()
        for chat_id, info in config.get("trusted_channels", {}).items():
            for drama_key, d_info in info.get("monitored_dramas", {}).items():
                db_version = d_info.get("version", "")
                pure_drama = drama_key[:-len(f"_{db_version}")] if db_version and drama_key.endswith(f"_{db_version}") else drama_key
                active_bases.add(pure_drama.replace(" ", "."))
                
        # 2. 遍历历史记录，找出已退订或不存在的孤儿记录
        keys_to_delete = []
        for hist_key in history.keys():
            is_active = False
            for base in active_bases:
                # 兼容历史键值格式：剧集通常带 .SxxExx，电影可能是纯名或带版本号
                if hist_key.startswith(base + ".") or hist_key == base:
                    is_active = True
                    break
            if not is_active:
                keys_to_delete.append(hist_key)
                
        # 3. 执行物理抹除并落盘保存
        if not keys_to_delete:
            return await message.reply_text("✅ 历史账本很干净，所有记录均匹配当前订阅，无陈旧孤儿记录。")
            
        for k in keys_to_delete:
            del history[k]
            
        with open(TG_HISTORY_DB, 'w', encoding='utf-8') as f:
            json.dump(history, f, ensure_ascii=False, indent=2)
            
        return await message.reply_text(f"🧹 **[History RM]** 交叉比对完毕！\n🗑️ 共抹除了 `{len(keys_to_delete)}` 条已退订或陈旧的历史记录。")

    if command == "add":
        if len(message.command) < 3: return await message.reply_text("⚠️ `/add [频道ID] [别名]`")
        c_id, c_name = message.command[1], " ".join(message.command[2:])
        if c_id not in config["trusted_channels"]: config["trusted_channels"][c_id] = {"monitored_dramas": {}}
        config["trusted_channels"][c_id]["channel_name"] = c_name
        with open(TG_LISTENER_DB, "w", encoding="utf-8") as f: json.dump(config, f, ensure_ascii=False, indent=4)
        return await message.reply_text(f"🏢 **频道挂载成功**: {c_name}")

    if command == "del":
        if len(message.command) < 2: return
        if message.command[1] in config["trusted_channels"]:
            del config["trusted_channels"][message.command[1]]
            with open(TG_LISTENER_DB, "w", encoding="utf-8") as f: json.dump(config, f, ensure_ascii=False, indent=4)
            return await message.reply_text("🗑️ 频道已拔除。")

    if command == "list":
        msg_text = "📡 **[Radar Stat]**\n\n"
        for chat_id, info in config.get("trusted_channels", {}).items():
            msg_text += f"🏢 **频道**: {info.get('channel_name', chat_id)}\n"
            dramas = info.get("monitored_dramas", {})
            if not dramas: msg_text += "  └ 📭 (空)\n"
            else:
                for d_name, d_info in dramas.items(): 
                    f_season = int(d_info.get('file_season', 1))
                    min_mb = d_info.get('min_mb', 0)
                    max_mb = d_info.get('max_mb', 999999)
                    freq = d_info.get('frequency', '日更')
                    end_ep = d_info.get('end_ep', 9999)
                    search_kw = d_info.get('search_kw', d_name)
                    ver = d_info.get('version', '')
                    e139 = (" [139双传]" if d_info.get('enable_139') else "") + (" [入池]" if d_info.get('enable_pool') else "")
                    s_text = f"S{f_season:02d}"
                    size_txt = f" / {min_mb}-{max_mb if max_mb != 999999 else '上限'}MB" if (min_mb or max_mb != 999999) else ""
                    end_txt = f" / 🏁{end_ep}集" if end_ep != 9999 else " / ♾️连载"
                    ver_txt = f" / 🏷️{ver}" if ver else ""
                    line = f"  └ 🎬 `{search_kw}` ({s_text}{size_txt} / ⏱️{freq}{end_txt}{ver_txt}){e139}\n"
                    if len(msg_text) + len(line) > 4000:
                        await message.reply_text(msg_text)
                        msg_text = ""
                    msg_text += line
        if msg_text: await message.reply_text(msg_text)
        return

    if command == "scan":
        GLOBAL_STOP_SWEEP = False
        GLOBAL_CANCEL_TASKS.discard("ALL")  # 🔥 修复补丁：启动扫荡前，强制清空全局追杀标记
        args = message.command[1:]
        target_kw = " ".join(args).lower() if args else None
        await message.reply_text("🔍 **[Manual Scan]** ➔ 正在全自动翻找目标漏网之鱼...")
        for chat_id, info in config.get("trusted_channels", {}).items():
            for drama_name, d_info in info.get("monitored_dramas", {}).items():
                if target_kw and target_kw not in drama_name.lower(): continue
                folder_s = d_info.get("folder_season")
                file_s = d_info.get("file_season")
                if folder_s is None: folder_s = file_s if file_s is not None else 1
                if file_s is None: file_s = folder_s
                min_ep = d_info.get("min_ep", 1)
                cat = d_info.get("category", "未分类")
                min_mb = d_info.get("min_mb", 0)
                max_mb = d_info.get("max_mb", 999999)
                d_year = d_info.get("year")
                asyncio.create_task(sweep_existing_history(client, chat_id, drama_name, cat, folder_s, file_s, min_ep, min_mb, max_mb, fetch_limit=200, year=d_year))
        return

    if command == "sub":
        args = message.command[1:]
        if len(args) < 2: return await message.reply_text("⚠️ 语法：`/sub [剧名] [分类] [频率] [v=版本] [f=参数] [end=完结集数] [可选:年份/季数] [c139] [xm] [锁季]` ")
        
        # 🔥 拦截 c139、xm(洗码) 和 锁季 标识
        enable_139 = False
        enable_xm = False
        strict_season = False
        enable_pool = False
        for i in range(len(args)-1, -1, -1):
            arg_lower = args[i].lower()
            if arg_lower == "c139":
                enable_139 = True
                args.pop(i)
            elif arg_lower == "xm":
                enable_xm = True
                args.pop(i)
            elif arg_lower in ["锁季", "strict"]:
                strict_season = True
                args.pop(i)
            elif arg_lower in ("入池", "进池", "#入池", "#进池"):
                enable_pool = True
                args.pop(i)

        cat_idx = next((i for i, arg in enumerate(args) if any(arg.startswith(c) for c in STANDARD_CATS)), -1)
        if cat_idx == -1: return await message.reply_text("⚠️ 请提供有效分类。")
        category = args.pop(cat_idx)
        
        freq_list = ["日更", "周一", "周二", "周三", "周四", "周五", "周六", "周日"]
        frequency = "日更"
        for i, arg in enumerate(args):
            if arg in freq_list: frequency = args.pop(i); break
        
        min_mb, max_mb = 0, 999999
        size_idx = next((i for i, arg in enumerate(args) if re.match(r'^\d+-\d+$', arg)), -1)
        if size_idx != -1:
            size_str = args.pop(size_idx)
            min_mb, max_mb = map(int, size_str.split('-'))
        
        replied = message.reply_to_message
        if replied and replied.forward_from_chat:
            specific_channel = str(replied.forward_from_chat.id)
            channel_title = replied.forward_from_chat.title or specific_channel
            if specific_channel not in config.setdefault("trusted_channels", {}):
                config["trusted_channels"][specific_channel] = {"channel_name": channel_title, "monitored_dramas": {}}
        else:
            specific_channel = next((args.pop(i) for i, arg in enumerate(args) if arg.startswith("-100")), None)
            
        if not specific_channel:
            return await message.reply_text("⚠️ **安全拦截**：未指定目标频道！\n为防止多频道标签(f=)相互覆盖导致串台，请**回复该频道的一条消息**发送 `/sub`，或在参数中指定 `-100xxx` 频道ID。")
            
        target_pools = [specific_channel]

        custom_year = next((args.pop(i) for i, arg in enumerate(args) if arg.isdigit() and len(arg) == 4 and (1900 < int(arg) < 2100)), None)
        
        version_suffix, file_suffix, end_ep = "", "", None
        
        for i in range(len(args)-1, -1, -1):
            if args[i].lower().startswith("v="): version_suffix = args.pop(i)[2:]
            elif args[i].lower().startswith("f="): file_suffix = args.pop(i)[2:]
            elif args[i].lower().startswith("end="): end_ep = int(args.pop(i)[4:])

        file_season, folder_season, min_ep = None, None, 1
        for i in range(len(args)-1, -1, -1):
            if re.match(r'^s\d+$', args[i], re.IGNORECASE): file_season = int(args.pop(i)[1:])
            elif re.match(r'^e\d+$', args[i], re.IGNORECASE): min_ep = int(args.pop(i)[1:])
                
        if args and args[-1].isdigit():
            val = int(args.pop(-1))
            if args and args[-1].isdigit():
                folder_season = int(args.pop(-1))
                min_ep = val
            else: min_ep = val
                
        if folder_season is None: folder_season = file_season if file_season is not None else 1
        if file_season is None: file_season = folder_season
        
        raw_input = " ".join(args) if args else "未知目标"
        if "|" in raw_input: search_kw, drama_name = [x.strip() for x in raw_input.split("|", 1)]
        else: search_kw = drama_name = raw_input

        drama_key = f"{drama_name}_{version_suffix}" if version_suffix else drama_name
        fetched_year, fetched_end = await fetch_tmdb_details(drama_name)
        if not custom_year: custom_year = fetched_year
        if end_ep is None: end_ep = 9999 if category in ["国漫", "日漫", "综艺"] else fetched_end
                
        for chat_id in target_pools:
            if "monitored_dramas" not in config["trusted_channels"][chat_id]: config["trusted_channels"][chat_id]["monitored_dramas"] = {}
            config["trusted_channels"][chat_id]["monitored_dramas"][drama_key] = {
                "search_kw": search_kw, "version": version_suffix, "file_version": file_suffix, 
                "category": category, "folder_season": folder_season, "file_season": file_season, 
                "min_ep": min_ep, "min_mb": min_mb, "max_mb": max_mb, "frequency": frequency,
                "year": custom_year, "end_ep": end_ep, "enable_139": enable_139,
                "enable_xm": enable_xm, "strict_season": strict_season, "enable_pool": enable_pool
            }
            
        with open(TG_LISTENER_DB, "w", encoding="utf-8") as f: json.dump(config, f, ensure_ascii=False, indent=4)
        end_display = "♾️无限连载" if end_ep == 9999 else f"{end_ep} 集杀青"
        e139_display = ("\n🚀 **[139 Active]** 已开启同步接力" if enable_139 else "") + ("\n🌐 **[Pool Active]** 已开启自动入池" if enable_pool else "")
        
        try:
            await asyncio.sleep(2.5)
            await message.delete()
        except: pass
        await message.reply_text(f"✅ **订阅成功**: `{drama_name}`\n🏷️ **追踪**: `{version_suffix or '默认'}`\n📁 **路径**: `Season {folder_season}` (命名: `S{file_season:02d}`)\n⚖️ **画质锁定**: `{min_mb}-{max_mb} MB`\n🏁 **完结**: `{end_display}`{e139_display}\n🚀 **启动扫荡！**")
        
        for chat_id in target_pools:
            asyncio.create_task(sweep_existing_history(client, chat_id, drama_key, category, folder_season, file_season, min_ep, min_mb, max_mb, fetch_limit=200, year=custom_year))
        return
    
    if command in ["unsub", "del"]:
        args = message.command[1:]
        if not args: return await message.reply_text("⚠️ 语法：`/unsub [剧名] [可选: v=版本号] [可选:-100...]`")
        specific_channel = next((arg for arg in args if arg.startswith("-100")), None)
        if specific_channel: args.remove(specific_channel)
        version_suffix = ""
        for i, arg in enumerate(args):
            if arg.lower().startswith("v="): version_suffix = args.pop(i)[2:]; break
        drama_name = " ".join(args)
        if not drama_name: return await message.reply_text("⚠️ 请输入剧名！")
        drama_key = f"{drama_name}_{version_suffix}" if version_suffix else drama_name
        deleted_count = 0
        target_pools = [specific_channel] if specific_channel else list(config.get("trusted_channels", {}).keys())
        for chat_id in target_pools:
            if chat_id in config.get("trusted_channels", {}) and "monitored_dramas" in config["trusted_channels"][chat_id]:
                if drama_key in config["trusted_channels"][chat_id]["monitored_dramas"]:
                    del config["trusted_channels"][chat_id]["monitored_dramas"][drama_key]
                    deleted_count += 1
                elif drama_name in config["trusted_channels"][chat_id]["monitored_dramas"]:
                    del config["trusted_channels"][chat_id]["monitored_dramas"][drama_name]
                    deleted_count += 1
        if deleted_count > 0:
            with open(TG_LISTENER_DB, "w", encoding="utf-8") as f: json.dump(config, f, ensure_ascii=False, indent=4)
            return await message.reply_text(f"✅ **精确打击成功**\n💣 目标: `{drama_key}`\n📉 共从 **{deleted_count}** 个频道中移除！")
        else: return await message.reply_text(f"⚠️ **未找到目标**: `{drama_key}`")

    if command == "go":
        args = message.command[1:]
        if not args: return await message.reply_text("⚠️ 语法：`/go [剧名] [分类] [年份] [v=版本] [季数] [c139] [xm]`")
        
       # 🔥 拦截 c139 和 xm
        enable_139 = False
        enable_xm = False
        enable_pool = False
        for i in range(len(args)-1, -1, -1):
            arg_l = args[i].lower()
            if arg_l == "c139":
                enable_139 = True
                args.pop(i)
            elif arg_l == "xm":
                enable_xm = True
                args.pop(i)
            elif arg_l in ("入池", "进池", "#入池", "#进池"):
                enable_pool = True
                args.pop(i)

        routes = load_tg_routes()
        version_suffix, file_suffix = "", ""
        for i in range(len(args)-1, -1, -1):
            if args[i].lower().startswith("v="): version_suffix = args.pop(i)[2:]
            elif args[i].lower().startswith("f="): file_suffix = args.pop(i)[2:]
        custom_year = next((args.pop(i) for i, arg in enumerate(args) if arg.isdigit() and len(arg) == 4 and (1900 < int(arg) < 2100)), None)
        cat_idx = next((i for i, arg in enumerate(args) if any(arg.startswith(c) for c in STANDARD_CATS)), -1)
        if cat_idx == -1:
            search_kw = " ".join(args).lower()
            matched_item = None
            for k, v in routes.items():
                if search_kw in k.lower() or search_kw in v.get("folder_name", "").lower():
                    matched_item = v; break
            if matched_item:
                folder_s = matched_item.get("folder_season", 1)
                file_s = matched_item.get("file_season", folder_s)
                GLOBAL_ROUTE_CACHE.update({"folder_name": matched_item["folder_name"], "category": matched_item["category"], "folder_season": folder_s, "file_season": file_s, "year": matched_item.get("year", ""), "version": matched_item.get("version", ""), "expire_time": time.time() + 300, "manual_ep": None, "enable_139": matched_item.get("enable_139", False), "enable_xm": matched_item.get("enable_xm", False), "enable_pool": matched_item.get("enable_pool", False) or enable_pool})
                
                try:
                    await asyncio.sleep(2.5)
                    await message.delete()
                except: pass
                return await message.reply_text(f"✅ 命中记忆航线！已锁定目标: `{matched_item['folder_name']}`")
            return await message.reply_text("⚠️ 未匹配到历史航线。")
        cat = args.pop(cat_idx)
        file_season, folder_season = None, None
        for i in range(len(args)-1, -1, -1):
            if re.match(r'^s\d+$', args[i], re.IGNORECASE): file_season = int(args.pop(i)[1:])
        if args and args[-1].isdigit(): folder_season = int(args.pop(-1))
        if folder_season is None: folder_season = file_season if file_season is not None else 1
        if file_season is None: file_season = folder_season 
        pure_title = " ".join(args)
        year, _ = await fetch_tmdb_details(pure_title)
        if custom_year: year = custom_year
        folder_name = f"{pure_title} ({year})" if year else pure_title
        if version_suffix: folder_name = f"{folder_name} {version_suffix}"
        routes[folder_name] = {"folder_name": folder_name, "category": cat, "folder_season": folder_season, "file_season": file_season, "year": year, "version": version_suffix, "file_version": file_suffix, "created_at": int(time.time()), "enable_139": enable_139, "enable_xm": enable_xm, "enable_pool": enable_pool}
        save_tg_routes(routes)
        GLOBAL_ROUTE_CACHE.update({"folder_name": folder_name, "category": cat, "folder_season": folder_season, "file_season": file_season, "year": year, "version": version_suffix, "file_version": file_suffix, "expire_time": time.time() + 360, "manual_ep": None, "enable_139": enable_139, "enable_xm": enable_xm, "enable_pool": enable_pool})
        try:
            await asyncio.sleep(2.5)
            await message.delete()
        except: pass
        e139_display = ("\n🚀 **[139 Active]** 已开启同步接力" if enable_139 else "") + ("\n🌐 **[Pool Active]** 已开启自动入池" if enable_pool else "")
        return await message.reply_text(f"✅ 新航线已打通：\n📁 目标锁定: `{folder_name}`{e139_display}\n请直接转发视频！")

@app.on_message(filters.chat(COMMAND_CENTER_CHAT) & filters.text & ~filters.media & filters.user("me"))
async def process_text_commands(client, message):
    text = message.text.strip().upper()
    if text.startswith("#") and GLOBAL_ROUTE_CACHE.get("expire_time", 0) > time.time():
        m_se = re.search(r'^#S(\d+)E(\d+)', text)
        m_s = re.search(r'^#S(\d+)$', text)
        m_e = re.search(r'^#E(\d+)$', text)
        reply_msg = ""
        if m_se:
            GLOBAL_ROUTE_CACHE["file_season"] = int(m_se.group(1)); GLOBAL_ROUTE_CACHE["manual_ep"] = int(m_se.group(2))
            reply_msg = f"🎛️ **重塑**: S{int(m_se.group(1)):02d}E{int(m_se.group(2)):02d}"
        elif m_s:
            GLOBAL_ROUTE_CACHE["file_season"] = int(m_s.group(1)); reply_msg = f"🎛️ **重塑**: S{int(m_s.group(1)):02d}"
        elif m_e:
            GLOBAL_ROUTE_CACHE["manual_ep"] = int(m_e.group(1)); reply_msg = f"🎛️ **重塑**: E{int(m_e.group(1)):02d}"
        if reply_msg: return await message.reply_text(reply_msg)

@app.on_message(filters.video | filters.document)
@app.on_edited_message(filters.video | filters.document)
async def media_routing_gateway(client, message):
    try:
        # 🔥 修复补丁：赋予 /go 手动航线最高优先级，无视一切频道屏蔽规则！
        if message.chat and message.chat.type in [enums.ChatType.PRIVATE, enums.ChatType.BOT]:
            if GLOBAL_ROUTE_CACHE.get("folder_name") and time.time() < GLOBAL_ROUTE_CACHE.get("expire_time", 0):
                try: status = await message.reply_text("⚡ 转发航线认证通过，正向引流拉取...")
                except: return
                asyncio.create_task(process_media_transfer(client, message, status))
                return  # 🎯 命中手动航线后直接结束，绝不往下走！
                
        config = load_listener_config()
        chat_id_to_check = str(message.chat.id) if message.chat else ""
        original_channel_id = ""
        parent_text = ""
        
        if message.forward_from_chat:
            original_channel_id = str(message.forward_from_chat.id)
        elif message.sender_chat:
            original_channel_id = str(message.sender_chat.id)

        if message.reply_to_message:
            parent = message.reply_to_message
            parent_text = parent.caption or parent.text or ""
            if not original_channel_id:
                if parent.forward_from_chat: original_channel_id = str(parent.forward_from_chat.id)
                elif parent.sender_chat: original_channel_id = str(parent.sender_chat.id) 
            if parent.reply_to_message: parent_text += f" {parent.reply_to_message.caption or parent.reply_to_message.text or ''}"

        matched_channel = None
        c_test = chat_id_to_check.replace("-100", "").strip("-") if chat_id_to_check else ""
        c_orig = original_channel_id.replace("-100", "").strip("-") if original_channel_id else ""
        
        for k in config.get("trusted_channels", {}):
            k_norm = str(k).replace("-100", "").strip("-")
            if c_test and k_norm == c_test: 
                matched_channel = k
                break
            if c_orig and k_norm == c_orig: 
                matched_channel = k
                break

        if matched_channel:
            channel_info = config["trusted_channels"][matched_channel]
            media = message.video or message.document
            text_to_scan = f"{message.caption or ''} {getattr(media, 'file_name', '')} {parent_text}"
            matched_routes = []
            for drama_key, route_info in channel_info.get("monitored_dramas", {}).items():
                if route_info.get("search_kw", drama_key).lower() in text_to_scan.lower(): matched_routes.append((drama_key, route_info))
            if not matched_routes: return
            
            best_match = None
            for key, route in matched_routes:
                if route.get("version", "") and route.get("version", "").lower() in text_to_scan.lower(): best_match = (key, route); break
            if not best_match:
                for key, route in matched_routes:
                    if not route.get("version", ""): best_match = (key, route); break
            if not best_match: return
            drama_key, route_info = best_match

            db_version, db_file_version = route_info.get("version", ""), route_info.get("file_version", "")
            search_kw = route_info.get("search_kw", drama_key)
            msg_season = extract_pure_season(text_to_scan)
            target_file_season = route_info.get("file_season", route_info.get("folder_season", 1))
            if route_info.get("strict_season", False):
                if msg_season != target_file_season: return
            elif msg_season is not None and msg_season != target_file_season:
                return
            ep_num = extract_pure_episode(text_to_scan, drama_anchor=search_kw)
            if ep_num is not None and (ep_num < route_info.get("min_ep", 1) or ep_num > route_info.get("end_ep", 9999)): return 
            
            min_mb, max_mb = route_info.get("min_mb", 0), route_info.get("max_mb", 999999)
            file_size_mb = media.file_size / (1024 * 1024) if getattr(media, "file_size", 0) else 0
            if not (min_mb <= file_size_mb <= max_mb): return 
            
            # 🔥 统一的“上下集”识别逻辑（完美兼顾相册无字天书与批量发集数）
            split_part_tag = extract_split_part(text_to_scan)
            if not split_part_tag and getattr(message, 'media_group_id', None):
                # 💎 核心大招：相册ID + 集数！批量发的正常集数不会互相累加！
                mg_key = f"{message.media_group_id}_{ep_num}"
                if mg_key not in GLOBAL_MEDIA_GROUPS:
                    GLOBAL_MEDIA_GROUPS[mg_key] = {"count": 1, "msgs": {message.id: 1}}
                elif message.id not in GLOBAL_MEDIA_GROUPS[mg_key]["msgs"]:
                    GLOBAL_MEDIA_GROUPS[mg_key]["count"] += 1
                    GLOBAL_MEDIA_GROUPS[mg_key]["msgs"][message.id] = GLOBAL_MEDIA_GROUPS[mg_key]["count"]
                
                # 🔥 绝不给正常单集强加 pt1！只有出现第2个相同的集数时，才开始打 pt2, pt3 防丢弃
                part_count = GLOBAL_MEDIA_GROUPS[mg_key]['msgs'][message.id]
                if part_count > 1:
                    split_part_tag = f"pt{part_count}"

            # 重新组装物理标签
            auto_tags = extract_media_tags(text_to_scan)
            auto_list = auto_tags.split('.') if auto_tags else []
            f_list = db_file_version.split('.') if db_file_version else []
            res_list = [t for t in auto_list if t.lower() in ["2160p", "1080p", "720p", "4k", "8k"]]
            other_auto = [t for t in auto_list if t not in res_list]

            raw_physical_tags = []
            if split_part_tag: raw_physical_tags.append(split_part_tag) 
            raw_physical_tags.extend(res_list); raw_physical_tags.extend(f_list); raw_physical_tags.extend(other_auto) 
            
            final_physical_tags = []
            seen_physical = set()
            for t in raw_physical_tags:
                if t and t.lower() not in seen_physical: final_physical_tags.append(t); seen_physical.add(t.lower())
            combined_physical_tags = ".".join(final_physical_tags)
            ver_tag_physical = f".{combined_physical_tags}" if combined_physical_tags else ""

            # 重新组装历史标签
            raw_history_tags = []
            if split_part_tag: raw_history_tags.append(split_part_tag)
            raw_history_tags.extend(res_list); raw_history_tags.extend(f_list)   
            if db_version: raw_history_tags.extend(db_version.split('.'))
            
            final_history_tags = []
            seen_history = set()
            for t in raw_history_tags:
                if t and t.lower() not in seen_history: final_history_tags.append(t); seen_history.add(t.lower())
            combined_history_tags = ".".join(final_history_tags)
            ver_tag_history = f".{combined_history_tags}" if combined_history_tags else ""
            
            folder_season = route_info.get("folder_season", route_info.get("file_season", 1))
            file_season = route_info.get("file_season", folder_season)
            year = route_info.get("year")
            if not year: year, _ = await fetch_tmdb_details(search_kw)
            is_movie = "电影" in route_info.get("category", "") or route_info.get("category", "") in ["演唱会", "纪录片"]

            # 🔥 补丁：前台雷达同步剧场版/特别篇判定，防止由于没提取到集数在网关处就被当成垃圾扔掉
            if not is_movie:
                # 💎 修复超级误杀坑：必须是独立的 ova 或 sp 单词，绝不能匹配到 supernova 或 support！
                is_special = bool(re.search(r'剧场版|特别篇|(?<![a-zA-Z])ova(?![a-zA-Z])|(?<![a-zA-Z])sp(?![a-zA-Z])', text_to_scan, re.IGNORECASE)) or file_season == 0
                if is_special:
                    file_season = 0
                    folder_season = 0
                if ep_num is None and (split_part_tag or is_special):
                    ep_num = 1
            
            pure_drama_name = drama_key[:-len(f"_{db_version}")] if db_version and drama_key.endswith(f"_{db_version}") else drama_key
            folder_name = f"{pure_drama_name} ({year})" if year else pure_drama_name
            if db_version: folder_name = f"{folder_name} {db_version}"  
            
            clean_base_for_check = pure_drama_name.replace(" ", ".")
            
            # 🔥 电影和剧集双轨防重校验与发车提示
            if is_movie:
                # 如果是电影，ep_num 往往是 None，不需要集数，只要标签对得上就行
                if check_history(clean_base_for_check, file_season, 1, combined_history_tags): return
                display_msg = f"🎯 **[Auto Scan]**\n🎬 `{search_kw}` ({db_version or '默认'})"
            else:
                if ep_num is None: return # 如果是剧集却提取不到集数，视为垃圾视频直接扔掉
                if check_history(clean_base_for_check, file_season, ep_num, combined_history_tags): return
                display_msg = f"🎯 **[Auto Scan]**\n📺 `{search_kw}` ({db_version or '默认'}) ➔ S{file_season:02d}E{ep_num:02d}"
            
            # 🔥 提取 enable_139 和 enable_xm
            enable_139 = route_info.get("enable_139", False)
            enable_xm = route_info.get("enable_xm", False)
            enable_pool = route_info.get("enable_pool", False)
            override_info = (folder_name, route_info["category"], folder_season, file_season, year, ep_num, db_version, db_file_version, matched_channel, drama_key, route_info.get("end_ep", 9999), enable_139, enable_xm, enable_pool)
            
            try: status = await client.send_message(COMMAND_CENTER_CHAT, display_msg)
            except: status = await client.send_message("me", display_msg)
            
            asyncio.create_task(process_media_transfer(client, message, status, override_info))
            return
    except: pass

# =================================================================
# 🚀 TG 自动下载后台任务处理
# =================================================================
async def process_media_transfer(client, message, status, override_info=None):
    media = message.video or message.document
    if not media: return
    raw_file = getattr(media, "file_name", f"TG_{message.id}.mp4")
    _, ext = os.path.splitext(raw_file)
    if not ext: ext = ".mp4"
    
    src_chat_id = src_drama_key = src_end_ep = None
    enable_xm = False
    enable_pool = False
    if override_info:
        if len(override_info) >= 14:
            folder, cat, folder_season, file_season, year, ep_num, version_suffix, file_suffix, src_chat_id, src_drama_key, src_end_ep, enable_139, enable_xm, enable_pool = override_info[:14]
        elif len(override_info) >= 13:
            folder, cat, folder_season, file_season, year, ep_num, version_suffix, file_suffix, src_chat_id, src_drama_key, src_end_ep, enable_139, enable_xm = override_info[:13]
        elif len(override_info) >= 12:
            folder, cat, folder_season, file_season, year, ep_num, version_suffix, file_suffix, src_chat_id, src_drama_key, src_end_ep, enable_139 = override_info[:12]
            enable_xm = False
        elif len(override_info) >= 11:
            folder, cat, folder_season, file_season, year, ep_num, version_suffix, file_suffix, src_chat_id, src_drama_key, src_end_ep = override_info[:11]
            enable_139 = False
            enable_xm = False
        elif len(override_info) >= 8: 
            folder, cat, folder_season, file_season, year, ep_num, version_suffix, file_suffix = override_info[:8]
            enable_139 = False
            enable_xm = False
        else:
            folder, cat, folder_season, file_season, year, ep_num = override_info[:6]
            version_suffix = file_suffix = ""
            enable_139 = False
            enable_xm = False
    else:
        folder, cat = GLOBAL_ROUTE_CACHE["folder_name"], GLOBAL_ROUTE_CACHE["category"]
        folder_season, file_season = GLOBAL_ROUTE_CACHE["folder_season"], GLOBAL_ROUTE_CACHE["file_season"]
        year = GLOBAL_ROUTE_CACHE.get("year", "")
        version_suffix = GLOBAL_ROUTE_CACHE.get("version", "")
        file_suffix = GLOBAL_ROUTE_CACHE.get("file_version", "") 
        enable_139 = GLOBAL_ROUTE_CACHE.get("enable_139", False)
        enable_xm = GLOBAL_ROUTE_CACHE.get("enable_xm", False)
        enable_pool = GLOBAL_ROUTE_CACHE.get("enable_pool", False)
        if GLOBAL_ROUTE_CACHE["manual_ep"] is not None:
            ep_num = GLOBAL_ROUTE_CACHE["manual_ep"]
            GLOBAL_ROUTE_CACHE["manual_ep"] += 1
        else: ep_num = extract_pure_episode(f"{message.caption or ''} {raw_file}")
            
    text_to_scan = f"{message.caption or ''} {raw_file}"
    auto_tags = extract_media_tags(text_to_scan)
    is_movie = "电影" in cat or cat in ["演唱会", "纪录片"]
    
    split_part_tag = extract_split_part(text_to_scan)
    if not split_part_tag and getattr(message, 'media_group_id', None):
        mg_key = f"{message.media_group_id}_{ep_num}"
        if mg_key not in GLOBAL_MEDIA_GROUPS:
            GLOBAL_MEDIA_GROUPS[mg_key] = {"count": 1, "msgs": {message.id: 1}}
        elif message.id not in GLOBAL_MEDIA_GROUPS[mg_key]["msgs"]:
            GLOBAL_MEDIA_GROUPS[mg_key]["count"] += 1
            GLOBAL_MEDIA_GROUPS[mg_key]["msgs"][message.id] = GLOBAL_MEDIA_GROUPS[mg_key]["count"]
            
        part_count = GLOBAL_MEDIA_GROUPS[mg_key]['msgs'][message.id]
        if part_count > 1:
            split_part_tag = f"pt{part_count}"
    
    clean_base = re.sub(r'\s*\(\d{4}\)', '', folder).strip()
    if version_suffix and clean_base.endswith(version_suffix): clean_base = clean_base[:-len(version_suffix)].strip()
    clean_base = clean_base.replace(" ", ".")
    
    auto_list = auto_tags.split('.') if auto_tags else []
    f_list = file_suffix.split('.') if file_suffix else []
    res_list = [t for t in auto_list if t.lower() in ["2160p", "1080p", "720p", "4k", "8k"]]
    other_auto = [t for t in auto_list if t not in res_list]

    raw_physical_tags = []
    if split_part_tag: raw_physical_tags.append(split_part_tag) 
    raw_physical_tags.extend(res_list); raw_physical_tags.extend(f_list); raw_physical_tags.extend(other_auto) 
    
    final_physical_tags = []
    seen_physical = set()
    for t in raw_physical_tags:
        if t and t.lower() not in seen_physical: final_physical_tags.append(t); seen_physical.add(t.lower())
    combined_physical_tags = ".".join(final_physical_tags)
    ver_tag_physical = f".{combined_physical_tags}" if combined_physical_tags else ""
    
    raw_history_tags = []
    if split_part_tag: raw_history_tags.append(split_part_tag)
    raw_history_tags.extend(res_list); raw_history_tags.extend(f_list)   
    if version_suffix: raw_history_tags.extend(version_suffix.split('.'))
    
    final_history_tags = []
    seen_history = set()
    for t in raw_history_tags:
        if t and t.lower() not in seen_history: final_history_tags.append(t); seen_history.add(t.lower())
    combined_history_tags = ".".join(final_history_tags)
    ver_tag_history = f".{combined_history_tags}" if combined_history_tags else ""
    
    current_mount = get_mount_root()
    
    if not is_movie:
        is_special = bool(re.search(r'剧场版|特别篇|(?<![a-zA-Z])ova(?![a-zA-Z])|(?<![a-zA-Z])sp(?![a-zA-Z])', text_to_scan, re.IGNORECASE)) or file_season == 0
        if is_special:
            file_season = 0
            folder_season = 0
            ep_num = 1 
        elif ep_num is None and split_part_tag:
            ep_num = 1
            
    if is_movie:
        standard_name = f"{clean_base}.{year}{ver_tag_physical}{ext}" if year else f"{clean_base}{ver_tag_physical}{ext}"
        target_dir_189 = f"{current_mount}/{cat}/{folder}"
    else:
        if ep_num is None:
            await notify_steward_log(f"⚠️ [过滤跳过] `{clean_base}` 未提取到集数(疑似预告)，已过滤。")
            try: await status.edit_text(f"⚠️ `{clean_base}` 未能提取到集数，已被防垃圾机制拦截！")
            except: pass
            return
        if check_history(clean_base, file_season, ep_num, combined_history_tags):
            hist_key = f"{clean_base}.S{file_season:02d}E{ep_num:02d}{ver_tag_history}"
            await notify_steward_log(f"🛡️ [账本拦截] `{hist_key}` 账本中已存在，自动销毁重复发车！")
            try: await status.delete() 
            except: pass
            return
        ep_str = f"{ep_num:02d}"
        target_dir_189 = f"{current_mount}/{cat}/{folder}/Season {folder_season}"
        standard_name = f"{clean_base}.S{file_season:02d}E{ep_str}.{year}{ver_tag_physical}{ext}" if year else f"{clean_base}.S{file_season:02d}E{ep_str}{ver_tag_physical}{ext}"

    task_lock_key = f"{clean_base}.S{file_season:02d}E{ep_num:02d}{ver_tag_history}" if not is_movie else f"{clean_base}{ver_tag_history}"
    if task_lock_key in GLOBAL_ACTIVE_LOCKS:
        try: await status.delete()
        except: pass
        return
    
    global ACTIVE_JOB_COUNT
    GLOBAL_ACTIVE_LOCKS.add(task_lock_key)
    bg_task_spawned = False
    downloaded_bytes = 0
    ACTIVE_JOB_COUNT += 1
    try:
        local_temp_name = f"[{version_suffix}]_{standard_name}" if version_suffix else standard_name
        local_path = os.path.join(LOCAL_TEMP_DIR, local_temp_name)
        total_bytes = media.file_size
        file_size_mb = total_bytes / (1024 * 1024) if total_bytes else 0
        source_name = message.forward_from_chat.title if message.forward_from_chat and message.forward_from_chat.title else (message.chat.title if message.chat and message.chat.title else "未知来源")
        
        # 🔥🔥🔥 1. 极速拦截门 (Fast Track) 🔥🔥🔥
        # 开机自检发现文件已下好（大于98%），直接洗码上传，绝不重下！
        if os.path.exists(local_path) and os.path.getsize(local_path) >= total_bytes * 0.98:
            try: await status.edit_text(f"🎯 **[Fast Track]** `{standard_name}`\n📁 发现本地已有完整实体文件！截断下载，直接执行洗码与云端直推...")
            except: pass
            
            wash_status = ""
            if enable_xm:
                if alter_file_hash(local_path):
                    wash_status = "\n✨ **[Hash Wash]** 哈希特征已重置，完美躲避云盘审查！"
                    
            try: await status.edit_text(f"✅ **[Fast Track Finish]** `{standard_name}`\n🎉 本地断点极速组装完美结束！{wash_status}\n正在光速移交全自动上传引擎...")
            except: pass
            
            bg_task_spawned = True
            asyncio.create_task(unified_upload_pipeline(
                local_path=local_path, target_dir_189=target_dir_189, cat=cat,
                folder_name=folder, folder_season=folder_season, total_bytes=os.path.getsize(local_path),
                clean_base=clean_base, file_season=file_season, ep_num=ep_num,
                is_movie=is_movie, standard_name=standard_name, year=year, history_tags=combined_history_tags,
                status_msg=status, enable_139=enable_139, enable_xm=enable_xm, enable_pool=enable_pool
            ))
            return

        try: await status.edit_text(f"⏳ **[TG Queue]** `{standard_name}`\n🚦 正在等待下载通道空闲...")
        except: pass

        async with GLOBAL_TRANSFER_LOCK:
            await notify_steward_log(f"📥 [多线程引擎启动] 来源: {source_name} | 大小: {file_size_mb:.2f} MB")
            
            # 🔥🔥🔥 独创：按文件大小动态分配下载策略 🔥🔥🔥
            file_size_gb = total_bytes / (1024 * 1024 * 1024)
            if file_size_gb < 1.5:
                # 🚀 狂暴模式 (针对 < 1.5GB)
                block_size = 300
                semaphore_count = 4
                step_size = 300   # 内部不微切，一口气拿完 300MB
                strategy_name = "狂暴模式 (4线程/300M)"
            else:
                # 🛡️ 潜行防封模式 (针对 >= 1.5GB)
                block_size = 20
                semaphore_count = 3
                step_size = 10    # 内部微切片，每次只向TG要 10MB 就主动断开
                strategy_name = "潜行防封模式 (3线程/20M微切)"
                
            chunk_size = 1024 * 1024  
            total_chunks = (total_bytes + chunk_size - 1) // chunk_size
            
            blocks = []
            for i in range(0, total_chunks, block_size):
                limit = min(block_size, total_chunks - i)
                blocks.append((i, limit))
                
            temp_dir = f"{local_path}_parts"
            os.makedirs(temp_dir, exist_ok=True)
            
            block_progress = {}
            for offset, limit in blocks:
                p_file = os.path.join(temp_dir, f"pt_{offset}.tmp")
                block_progress[offset] = os.path.getsize(p_file) if os.path.exists(p_file) else 0
            
            semaphore = asyncio.Semaphore(semaphore_count)
            
            last_ui_time = time.time()
            global_last_bytes = sum(block_progress.values())
            global_last_time = time.time()
            notified_50_dl = False
            notified_98_dl = False

            async def download_block(offset, limit):
                nonlocal last_ui_time, global_last_bytes, global_last_time, notified_50_dl, notified_98_dl
                part_file = os.path.join(temp_dir, f"pt_{offset}.tmp")
                expected_size = limit * chunk_size if (offset + limit) < total_chunks else total_bytes - (offset * chunk_size)
                
                import random
                retry = 0
                consecutive_errors = 0
                
                while retry < 30: 
                    try:
                        current_size = os.path.getsize(part_file) if os.path.exists(part_file) else 0
                        
                        if current_size > expected_size:
                            os.remove(part_file)
                            current_size = 0
                            
                        if current_size == expected_size:
                            block_progress[offset] = expected_size
                            return part_file
                            
                        completed_chunks = current_size // chunk_size
                        valid_size = completed_chunks * chunk_size
                        
                        if current_size > valid_size:
                            with open(part_file, "r+b") as f: f.truncate(valid_size)
                            current_size = valid_size
                            
                        block_progress[offset] = current_size
                        new_offset = offset + completed_chunks
                        new_limit = limit - completed_chunks

                        async with semaphore:
                            await asyncio.sleep(random.uniform(0.5, 2.0)) 
                            
                            msg = await client.get_messages(message.chat.id, message.id)
                            
                            while new_limit > 0:
                                step_limit = min(step_size, new_limit) 
                                
                                with open(part_file, "ab") as f:
                                    async for chunk in client.stream_media(msg, offset=new_offset, limit=step_limit):
                                        await GLOBAL_PAUSE_EVENT.wait()
                                        if task_lock_key in GLOBAL_CANCEL_TASKS or "ALL" in GLOBAL_CANCEL_TASKS: return None
                                        
                                        f.write(chunk)
                                        block_progress[offset] += len(chunk)
                                        consecutive_errors = 0  
                                        
                                        now = time.time()
                                        if now - last_ui_time >= 5.0:
                                            last_ui_time = now
                                            current_total = sum(block_progress.values())
                                            bytes_diff = current_total - global_last_bytes
                                            time_diff = now - global_last_time
                                            speed_bps = bytes_diff / time_diff if time_diff > 0 else 0
                                            speed_mb = speed_bps / (1024 * 1024)
                                            global_last_bytes = current_total
                                            global_last_time = now
                                            pct = int(current_total * 100 / total_bytes)
                                            rem_bytes = total_bytes - current_total
                                            eta_text = f"{int(rem_bytes/speed_bps // 60)}分{int(rem_bytes/speed_bps % 60)}秒" if speed_bps > 0 else "计算中"
                                            
                                            if pct >= 50 and not notified_50_dl:
                                                asyncio.create_task(notify_steward_log(f"📥 [多线程] {standard_name} 进度达 50%"))
                                                notified_50_dl = True
                                            if pct >= 98 and not notified_98_dl:
                                                asyncio.create_task(notify_steward_log(f"📥 [多线程] {standard_name} 进度达 98%"))
                                                notified_98_dl = True
                                                    
                                            try: await status.edit_text(f"🚀 **[Multi-Thread]** `{standard_name}`\n🛡️ **{strategy_name}**\n📡 来源: **{source_name}** | 💾 大小: **{file_size_mb:.2f} MB**\n📈 网速: **{speed_mb:.2f} MB/s**\n⏳ 真实进度: **{pct}%** | 剩余: **{eta_text}**")
                                            except: pass
                                
                                new_offset += step_limit
                                new_limit -= step_limit
                                await asyncio.sleep(1)

                        actual_size = os.path.getsize(part_file)
                        if actual_size >= expected_size: 
                            break 
                        else:
                            raise Exception(f"静默断流：应下 {expected_size}，实下 {actual_size}")
                            
                    except Exception as e:
                        retry += 1
                        consecutive_errors += 1
                        
                        if consecutive_errors >= 3:
                            current_size = os.path.getsize(part_file) if os.path.exists(part_file) else 0
                            fill_size = expected_size - current_size
                            if fill_size > 0:
                                with open(part_file, "ab") as f:
                                    f.write(b'\x00' * fill_size)
                                block_progress[offset] += fill_size
                                await notify_steward_log(f"💀 [坏块跨越] 块 {offset} 遭遇死链！已强行注入 {fill_size} 字节跳过该区域。")
                            break 
                            
                        wait_time = 5
                        await notify_steward_log(f"⚠️ [分块重试] 块 {offset} 异常，等待 {wait_time} 秒重试 ({retry}/30): {str(e)[:20]}", level="WARNING")
                        await asyncio.sleep(wait_time)
                        
                        if retry == 30: raise Exception(f"分块 {offset} 续传彻底失败: {e}")
                return part_file

            tasks = [download_block(offset, limit) for offset, limit in blocks]
            part_files = await asyncio.gather(*tasks)
            
            if None in part_files: return 
            
            try: await status.edit_text(f"✅ **[Merge]** `{standard_name}`\n所有并发碎片下载完毕！正在极速组装视频实体(后台合并中，请勿操作)...")
            except: pass
            
            # 🔥🔥🔥 3. 后台独立线程组装实体视频 🔥🔥🔥
            def sync_merge():
                with open(local_path, "wb") as outfile:
                    for part in part_files:
                        if part and os.path.exists(part):
                            with open(part, "rb") as infile:
                                while True:
                                    buf = infile.read(1024 * 1024 * 10) 
                                    if not buf: break
                                    outfile.write(buf)
                            os.remove(part) 

            await asyncio.to_thread(sync_merge)
            
            try: os.rmdir(temp_dir)
            except: pass

            # 🔥🔥🔥 4. 洗码机制 (Hash Wash) 与 闭环上传 🔥🔥🔥
            wash_status = ""
            if enable_xm:
                if alter_file_hash(local_path):
                    wash_status = "\n✨ **[Hash Wash]** 哈希特征已重置，完美躲避云盘审查！"

            try: await status.edit_text(f"✅ **[Download Finish]** `{standard_name}`\n🎉 下载组装完美结束！{wash_status}\n正在光速移交全自动上传引擎...")
            except: pass

            bg_task_spawned = True
            asyncio.create_task(unified_upload_pipeline(
                local_path=local_path,
                target_dir_189=target_dir_189,
                cat=cat,
                folder_name=folder,
                folder_season=folder_season,
                total_bytes=os.path.getsize(local_path),
                clean_base=clean_base,
                file_season=file_season,
                ep_num=ep_num,
                is_movie=is_movie,
                standard_name=standard_name,
                year=year,
                history_tags=combined_history_tags,
                status_msg=status,
                enable_139=enable_139,
                enable_xm=enable_xm,
                enable_pool=enable_pool
            ))

    finally:
        ACTIVE_JOB_COUNT = max(0, ACTIVE_JOB_COUNT - 1)
        if not bg_task_spawned: GLOBAL_ACTIVE_LOCKS.discard(task_lock_key)
        GLOBAL_CANCEL_TASKS.discard(task_lock_key)
        
async def sweep_existing_history(client, chat_id, drama_key, category, folder_season, file_season, min_ep, min_mb=0, max_mb=999999, fetch_limit=200, year=None):
    try:
        chat_id_int = int(chat_id) if str(chat_id).lstrip('-').isdigit() else chat_id
        config = load_listener_config()
        d_info = config.get("trusted_channels", {}).get(str(chat_id), {}).get("monitored_dramas", {}).get(drama_key, {})
        search_kw = d_info.get("search_kw", drama_key)
        db_version, db_file_version, end_ep = d_info.get("version", ""), d_info.get("file_version", ""), d_info.get("end_ep", 9999)
        enable_139 = d_info.get("enable_139", False)
        enable_xm = d_info.get("enable_xm", False)
        enable_pool = d_info.get("enable_pool", False)
        strict_season = d_info.get("strict_season", False)
        
        if not year: year, _ = await fetch_tmdb_details(search_kw)
        
        global GLOBAL_STOP_SWEEP
        async for old_msg in client.get_chat_history(chat_id_int, limit=fetch_limit):
            if GLOBAL_STOP_SWEEP: break
            media = old_msg.video or old_msg.document
            if not media: continue
            text_to_scan = f"{old_msg.caption or ''} {getattr(media, 'file_name', '')}"
            if old_msg.reply_to_message: text_to_scan += f" {old_msg.reply_to_message.caption or old_msg.reply_to_message.text or ''}"
            
            if search_kw.lower() in text_to_scan.lower():
                skip_due_to_exclusive = False
                if not db_version:
                    for other_key, other_info in config.get("trusted_channels", {}).get(str(chat_id), {}).get("monitored_dramas", {}).items():
                        if other_info.get("version") and other_info["version"].lower() in text_to_scan.lower() and other_info.get("search_kw", "").lower() in text_to_scan.lower():
                            skip_due_to_exclusive = True; break
                if skip_due_to_exclusive: continue
                
                msg_season = extract_pure_season(text_to_scan)
                if strict_season:
                    if msg_season != file_season: continue
                elif msg_season is not None and msg_season != file_season:
                    continue
                ep_num = extract_pure_episode(text_to_scan, drama_anchor=search_kw)
                if ep_num is None or ep_num < min_ep or ep_num > end_ep: continue

                file_size_mb = media.file_size / (1024 * 1024) if getattr(media, "file_size", 0) else 0
                if not (min_mb <= file_size_mb <= max_mb): continue
                
                auto_list = extract_media_tags(text_to_scan).split('.')
                res_list = [t for t in auto_list if t.lower() in ["2160p", "1080p", "720p", "4k", "8k"]]
                temp_tags = res_list + (db_file_version.split('.') if db_file_version else []) + (db_version.split('.') if db_version else [])
                preview_tags = ".".join(dict.fromkeys(temp_tags))
                
                pure_drama_name = drama_key[:-len(f"_{db_version}")] if db_version and drama_key.endswith(f"_{db_version}") else drama_key
                folder_name = f"{pure_drama_name} ({year})" if year else pure_drama_name
                if db_version: folder_name = f"{folder_name} {db_version}" 
                
                clean_base_for_check = pure_drama_name.replace(" ", ".")
                if check_history(clean_base_for_check, file_season, ep_num, preview_tags): continue
                
                # 🔥 修复：补齐最后的 enable_xm，让后台扫荡也能洗码！
                override_info = (folder_name, category, folder_season, file_season, year, ep_num, db_version, db_file_version, str(chat_id), drama_key, end_ep, enable_139, enable_xm, enable_pool)
                try: status = await client.send_message(COMMAND_CENTER_CHAT, f"🎯 **[Auto Scan]**\n📺 `{search_kw}` ({db_version or '默认'}) ➔ S{file_season:02d}E{ep_num:02d}")
                except: status = await client.send_message("me", f"🎯 **[Auto Scan]**\n📺 `{search_kw}` ({db_version or '默认'}) ➔ S{file_season:02d}E{ep_num:02d}")
                asyncio.create_task(process_media_transfer(client, old_msg, status, override_info))
                await asyncio.sleep(5) 
    except Exception as e: print(f"⚠️ [扫荡崩溃]: {e}")

async def smart_patrol_daemon(client):
    await asyncio.sleep(60) 
    while True:
        try:
            current_hour = datetime.datetime.now().hour
            if 0 <= current_hour < 9: await asyncio.sleep(3600); continue
            await asyncio.sleep(900)
            today_cn = {0: "周一", 1: "周二", 2: "周三", 3: "周四", 4: "周五", 5: "周六", 6: "周日"}[datetime.datetime.now().weekday()]
            config = load_listener_config()
            for chat_id, info in config.get("trusted_channels", {}).items():
                for drama_name, d_info in info.get("monitored_dramas", {}).items():
                    if d_info.get("frequency", "日更") not in ["日更", today_cn]: continue
                    f_s = d_info.get("file_season", d_info.get("folder_season", 1))
                    fo_s = d_info.get("folder_season", f_s)
                    asyncio.create_task(sweep_existing_history(client, chat_id, drama_name, d_info.get("category", "未分类"), fo_s, f_s, d_info.get("min_ep", 1), d_info.get("min_mb", 0), d_info.get("max_mb", 999999), 10, d_info.get("year")))
        except: await asyncio.sleep(60)

async def heartbeat_watchdog(client):
    """挂机防假死看门狗：仅在完全空闲且连续 3 次心跳超时时才触发重启，绝不在下载/上传中途误杀"""
    await asyncio.sleep(60)
    fail_streak = 0
    while True:
        # 只要当前有任何下载、洗码、189/139上传或 /reup 任务，直接跳过检测，绝不中途误杀
        if _is_engine_busy():
            fail_streak = 0
            await asyncio.sleep(60)
            continue
        try:
            await asyncio.wait_for(client.get_me(), timeout=30.0)
            fail_streak = 0
        except Exception as e:
            fail_streak += 1
            await notify_steward_log(f"⚠️ [看门狗] 心跳超时 ({fail_streak}/3): {str(e)[:80]}", level="WARNING")
            if fail_streak >= 3 and not _is_engine_busy():
                try:
                    await notify_steward_log(f"💀 [看门狗] 连续 3 次心跳失败且当前无活跃任务，触发 PM2 重启: {str(e)}")
                except Exception:
                    pass
                os._exit(1)
            await asyncio.sleep(30)
            continue

        await asyncio.sleep(300)

async def startup_catchup_sweep(client):
    await asyncio.sleep(5)
    # 👇 加在这里！趁着开机自检，顺手把防假死看门狗放出来
    asyncio.create_task(heartbeat_watchdog(client))

    try:
        config = load_listener_config()
        channels = config.get("trusted_channels", {})
        if not channels: return
        
        await notify_steward_log("🔍 [开机扫荡] 启动开机自检，正在扫描漏网之鱼...")
        try: await client.send_message(COMMAND_CENTER_CHAT, "🔍 **[System Check]** 机器人重启，正在自动扫荡频道漏网之鱼...")
        except: pass

        for chat_id, info in channels.items():
            for drama_name, d_info in info.get("monitored_dramas", {}).items():
                f_s = d_info.get("file_season", d_info.get("folder_season", 1))
                fo_s = d_info.get("folder_season", f_s)
                await sweep_existing_history(client, chat_id, drama_name, d_info.get("category", "未分类"), fo_s, f_s, d_info.get("min_ep", 1), d_info.get("min_mb", 0), d_info.get("max_mb", 999999), 200, d_info.get("year"))
                await asyncio.sleep(5)
                
        await notify_steward_log("✅ [开机扫荡] 所有频道历史自检完成！")
    except: pass

if __name__ == "__main__":
    clean_orphan_temp_files(max_age_hours=24) 
    load_listener_config()
    async def start_system():
        await app.start()
        
        # 🔥 新增：开机强制同步通讯录，彻底解决 Peer id invalid 报错
        try:
            await notify_steward_log("🔄 [同步记录] 正在同步云端通讯录至本地数据库")
            async for _ in app.get_dialogs(limit=200):
                pass
        except Exception:
            pass
            
        await notify_steward_log("✅ [系统启动] 机器人重启完毕，双下载与上传引擎已全线上线！")
        asyncio.create_task(startup_catchup_sweep(app))
        asyncio.create_task(smart_patrol_daemon(app))
        try: await app.send_message(COMMAND_CENTER_CHAT, "🤖 下载与上传推引擎已启动！")
        except: pass
        await idle()
        await app.stop()
    app.run(start_system())
```
2.登陆帐号
在前台手动点火，直接用 Python 原生命令把代码跑起来，让它把输出打在你的屏幕上：
```
python3 ~/189py/autotg.py
```
回车之后，盯着屏幕，你会看到 Pyrogram 极度硬核的认证提示依次弹出：

Enter phone number or bot token:
👉 既然注释了 token，直接输入你的 Telegram 注册手机号，必须带国际区号！比如中国大陆就输入 +8613800138000，然后回车。

Is "+86 138 0013 8000" correct? (y/N):
👉 输入 y 回车确认。

Enter confirmation code:
👉 此时，你的 Telegram 官方客户端（手机或电脑版）会收到一条系统发来的 5 位数验证码。在 Termux 里敲进去并回车。

Enter password (hint: ***):
👉 (注意：只有你开了两步验证密码才会有这一步)。如果有，输入你的两步验证密码（注意：Linux 终端输入密码时屏幕上不会显示任何字符，这是正常的防偷窥保护，凭感觉盲打完直接回车即可）。

一旦认证成功，屏幕上会刷出一堆日志，最后显示：
🤖 工业级全栖搬运中枢 (V15 三维雷达全自动版) 满血上线！
并且你的目录里会自动生成一个极其珍贵的授权凭证文件：tg_robust_leecher_v15.session。

有了这个文件，脚本以后就彻底记住了你是谁，再也不用输密码了。

现在，按下键盘上的 Ctrl + C，强行把前台运行的脚本关掉。

#### 3.指令说明：
📖 V15.10 核心遥控指令清单
📡 一、 雷达全自动阵列（适用于未来更新的剧集）
/ping ➔ 💓 查看系统是否活着、存活时间、雷达正在盯防多少部剧。

/list ➔ 📋 查看当前所有雷达监控大名单。

/add [频道ID] [别名] ➔ 🏢 把一个发资源的群加入信任大名单。

(例：/add_channel -1001234567 顶级原盘群)

/del [频道ID] ➔ 🗑️ 把某个群从大名单里踢出去。

/sub [分类] [剧名] [季数] [起步集] ➔ 🎯 部署雷达！（分类和剧名谁在前都可以，闭眼发）。

完整语法：/sub [剧名关键字] [分类] [文件夹季数] [起步集数] [可选: 文件大小范围] [可选: 文件名季数] [可选: 剧名年份] [可选: v=剧名文件夹版本号] [可选: f=文件名参数] [可选: 频道ID] [可选: end=剧总集数]

别名：/sub 仙剑奇侠传三|仙剑奇侠传叁 国漫

(例：/sub 国漫 凡人修仙传 1 15 ➔ 从第15集开始死盯凡人修仙传)

/unsub [剧名] ➔ ⛔ 剧追完了？取消雷达监控。

(例：/unsub 凡人修仙传)

🎫 二、 手工霸王发车（适用于补以前的旧视频）
/history ➔ 📂 查看曾经发过车的历史航线记录（方便你想复用）。

/go [关键字] ➔ 🚀 秒开旧车！ 模糊搜索历史记录，一秒复用。

(例：发 /go 卧底，自动匹配《宗门里除了我都是卧底》，直接发车)

/go [分类] [新剧名] ➔ 🆕 秒开新车！ 历史里没有的剧，直接强行建档。

(例：/go 日漫 咒术回战)

#E[数字] ➔ 🔢 强行纠正/覆写下一集的集数。

完整语法：/go [剧名关键字] [分类] [文件夹季数] [可选: 文件名季数]

(例：视频名字太乱提取不出集数，你直接发 #E12，下一集强制按 12 集命名)

🧹 三、 清理与维护（本次为你紧急加装！）
/rm [剧名关键字] ➔ 💥 删除历史航线！ 把不再需要的死档从 /history 里永久抹除。

(例：/rm 卧底 ➔ 瞬间清理账本，保持后台极度干净)
/rmh [剧名关键字] ➔ 删除下载历史记录
/clean 清除下载碎片

/scan 拉取订阅下载（+剧名可直接拉取单剧）

```
终极备忘录：全指令参数详解图鉴
你可以把这段保存在你的记事本里，随时查阅：

/sub - ➕ 自动订阅 (可直接回复视频抓取频道)

完整语法：/sub [剧名] [分类] [最小MB-最大MB] [频率:日更/周一~周日] [可选:年份] [可选:v=版本号] [可选:文件夹季数] [可选:S文件名季数]

实战举例：/sub 将夜 国漫 1500-3000 周四 2026 v=HDR 1 S2

快捷玩法：直接转发目标频道的视频，对它点击【回复】，然后输入上述参数（此时无需手填频道ID，机器自动抓取建档）。

/unsub - 🗑️ 取消订阅 (全网通杀或精准单杀)

完整语法：/unsub [剧名] [可选:v=版本号] [可选:-100开头的频道ID]

实战举例：/unsub 将夜 v=HDR (只取消所有频道的HDR版本)

实战举例：/unsub 将夜 -1001234567 (只踢掉某个发垃圾画质的频道)

/go - 🚀 手动发车 (开辟航线并锁死物理文件夹)

完整语法：/go [剧名关键字] [可选:分类] [可选:年份] [可选:v=版本号] [可选:文件夹季数] [可选:S文件名季数]

实战举例：/go 绝命毒师 欧美剧 2018 v=4K 1 (将后续文件死锁进 Season 1 文件夹)

配合遥控：发车后，发送 #S2E8 (只改变文件的刮削名字为第二季第八集，绝不改变刚才锁死的 Season 1 文件夹)。

/list - 📡 查看雷达大盘排班与状态

语法：直接发送 /list 即可，无参数。

/scan - 🔍 强行触发一次全网补漏扫荡

语法：直接发送 /scan 即可，无参数。

/help - 📖 查看随身说明书与指令语法

语法：直接发送 /help 或 /h 即可。

```
### 五、机器人指令菜单

1.@BotFather

2.在对话框里发送指令：/mybots

3.屏幕上会弹出你创建过的机器人列表，点击咱们正在用的这个机器人的名字

4.接着点击弹出面板上的 Edit Bot

5.然后点击 Edit Commands

6.把这套菜单直接喂给它
```
sub - ➕ 自动订阅 (可直接回复视频抓取频道)
unsub - 🗑️ 取消订阅 (全网通杀或精准单杀)
go - 🚀 手动发车 (开辟航线并锁死文件夹)
mag - 🧲[磁力链接]
reup - 🚀 [剧名关键字] [分类] [可选:年份] [c139|only139]
list - 📡 查看雷达大盘排班与状态
scan - 🔍 强行触发一次全网补漏扫荡
history - 📋 查看曾经发过车的历史航线记录
rm - ❌ 删除历史航线！ 把不再需要的死档从history 里永久抹除
rmh - ❎ 带剧名删除下载历史记录
clh - ❎ 清除没订阅的下载历史记录
clean - ⭕️ 清除下载碎片
cancel - ⭕️ 终止下载 (all/剧名(+e01/s01)/.mp4)
setdir - ❇️ 设置上传目录
ping - 💓 查看系统是否活着、存活时间、雷达正在盯防多少部剧
help - 📖 查看随身说明书与指令语法
```

#### 六、新填磁力下载

1.cancel+剧名  终止下载与清理文件

2.使用 Python 获取所有 GID

请在你的服务器上创建一个名为 get_aria2_tasks.py 的文件，并将下方代码填入（确保已安装 aria2p 库，若未安装可运行 pip install aria2p）：

```
import aria2p

# 这里的配置请根据你的实际 Aria2 设置修改
# 如果是本地运行，通常 host='localhost', port=6800, secret=''
aria2 = aria2p.API(
    aria2p.Client(
        host="http://localhost",
        port=6800,
        secret="xxsky1127"  # 如果你有设置 RPC 密钥，请填在这里
    )
)

def list_all_tasks():
    # 获取所有正在下载的任务
    downloads = aria2.get_downloads()
    
    print(f"{'任务名称 (文件名)':<40} | {'GID':<20}")
    print("-" * 65)
    
    for download in downloads:
        # download.name 是文件名，download.gid 是我们要找的那个 ID
        print(f"{download.name:<40} | {download.gid:<20}")

if __name__ == "__main__":
    list_all_tasks()
```
启动
```
python3 ~/189py/get_aria2_tasks.py
```
查看结果： 你会看到类似这样的输出：
```
任务名称 (文件名)                          | GID                 
-----------------------------------------------------------------
灿如繁星 1080p...                         | 7d4a...5a91         
逝爱迷局 S1...                            | ed83...a2           
暗金 S1...                                | 0bbf...47           
3.  **获取数据：** 找到“灿如繁星”那一栏，后面那一串长字符就是你缺失的 `GID`。
```
更新配置文件
拿到这个 7d4a...5a91（假设值）之后，你就可以把它手动填回tg_magnet_tasks.json里的JSON 文件了