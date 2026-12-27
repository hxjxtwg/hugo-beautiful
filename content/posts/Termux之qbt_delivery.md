---

title: "Termux之qbt_delivery"

author: "xxsky"

type: "posts"

date: 2026-12-09T17:21:05+08:00

subtitle: ""

image: ""

tags:
  - 技术
  - 学习

---

双端双模式上传

<!--more-->

1.安装加密库
```
pip install pycryptodome
```
2.天翼节点抽风测试
```
curl -I --noproxy "*" --connect-timeout 5 http://gdtelecom-gdgznj-fj-person.shusheng2.mini189.cn:80
```
3.脚本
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
import hmac
import math
import uuid
import threading
import traceback
import socket

# 强制 IPv4，避免优先走 IPv6 连接天翼上传节点出现静默卡死
_orig_getaddrinfo = socket.getaddrinfo
def _ipv4_getaddrinfo(host, port, family=0, type=0, proto=0, flags=0):
    res = _orig_getaddrinfo(host, port, family, type, proto, flags)
    v4 = [r for r in res if r[0] == socket.AF_INET]
    return v4 if v4 else res
socket.getaddrinfo = _ipv4_getaddrinfo
from urllib.parse import quote, unquote, urlparse
import httpx
import fcntl
import datetime  # 💡 引入日期时间处理模块
import hashlib
import base64
from concurrent.futures import ThreadPoolExecutor

# =================================================================
# ⚙️ 核心网关与路径映射配置 (📱 手机 Termux 完全体版)
# =================================================================
OLIST_URL = "http://127.0.0.1:5244"
OLIST_TOKEN = "openlist-a87614da-32dd-4b80-9150-6447de823da8f33x53ymkrx0aPKG0HUcsFHmjFRYTKFhSADLRhoQLkXa7ogaiByhWRNEXCjpblp9"

FALLBACK_MOUNTS = [
    "/f173/189cas",
    "/173/189cas",
    "/135/189cas"
]

OLIST_139_URL = "http://127.0.0.1:5255"
OLIST_139_TOKEN = "openlist-f5178f57-0d47-4d4a-8031-81fdd386cdc0FRIGOBWFTT8aGBl37PJAgdbhVXpxnvI4O2bnsTvR3cL09O5h6cRqgeJhDo48kYQt"

STAGING_BASE_DIR = "/storage/emulated/0/Download/189cas"
MOBILE_MOUNT_ROOT = "/139/139cas"
MOBILE_STAGING_BASE_DIR = "/storage/emulated/0/Download/139cas"

# =================================================================
# 🟠 139 原生多线程直传配置 (填入手机号+邮箱Cookie即可绕过OpenList满速上传；留空则自动回退OpenList)
# =================================================================
YUN139_PHONE = ""             # 139 手机号
YUN139_MAIL_COOKIE = ""       # 139 邮箱 Cookie (包含 Os_SSo_Sid 和 RMKEY，本地自动缓存Token，失效自动重换)
YUN139_TOKEN = ""             # 留空即可，默认自动从主服 casplay /api/internal/upload_config 拉取并统一续期
YUN139_TEMP_FOLDER_ID = ""    # 可选：139 临时上传目录 ID (留空默认根目录，传完自动删除不占空间)
YUN139_CAS_FOLDER_ID = "FrlgXmTNbFU39fNw6V7NPSbWwhdmpWzLN"     # 可选：139 云端 CAS 归档根目录 ID (如 /139cas 的目录ID；填入后 .cas 原生直传，彻底脱离 5255)
YUN139_UPLOAD_THREADS = 1     # 保持 1 线程顺序上传 (匹配 parallelUpload=False，最稳)

# =================================================================
# 🔵 189 原生直传与多机主次调度配置 (连上主服务器时开关以主服务器 /admin 后台为准)
# =================================================================
UPLOAD_189_MODE = "native"            # 兜底默认值: "native" (原生直传) / "openlist" (5244中转)
UPLOAD_189_FALLBACK_OPENLIST = True   # 189 原生全部失败时是否自动回退 OpenList 5244
UPLOAD_189_THREADS = 4                # 189 原生并发分片线程数 (主服务器有配置时以主服务器为准)
SLOT_189_PRIORITY = [4, 1, 2, 3]      # 👈 本机 189 账号主次顺序！(不同机器请填不同顺序，如B机 [2, 3, 4, 1])

# 🟠 139 上传模式兜底默认值 (连上主服务器时以主服务器 /admin 后台为准)
UPLOAD_139_MODE = "native"            # "native" (原生直传) / "openlist" (5255中转)
UPLOAD_139_FALLBACK_OPENLIST = True   # 139 原生失败时是否自动回退 OpenList 5255
SLOT_139_PRIORITY = [1, 2]                # 👈 本机 139 双号主次顺序：留空跟随主服策略；多机分流可填 [1, 2] 或 [2, 1]

# =================================================================
# 🔔 基础通知与推送网关
# =================================================================
STEWARD_BASE_URL = "http://127.0.0.1:5000" 
RELAY_BASE_URL = "http://127.0.0.1:5555" 
TMDB_API_KEY = "9c88e18e43543c8ff195c631aaa0d2fa"

TG_SETTINGS_DB = os.path.join(os.path.dirname(os.path.abspath(__file__)), "tg_settings.json")

PUSHPLUS_TOKEN = "" 
TG_BOT_TOKEN = "7548615667:AAHn0ls4aBPKBPI2-gpwykwVdEKd0ywOlsc"
TG_CHAT_ID = "-1002906711199"
PROXY_URL = "http://127.0.0.1:7890" 

# =================================================================
# 🟠 139 移动云盘原生多线程直传引擎 (绕过 OpenList 单线程限速)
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

class Direct139Error(Exception):
    def __init__(self, kind, message):
        super().__init__(message)
        self.kind = kind  # 'local_io' | 'hash_mismatch' | 'auth' | 'quota' | 'network' | 'other'

def _classify_139_error(err_msg):
    s = str(err_msg or "")
    low = s.lower()
    if any(k in low for k in ("invalid argument", "errno 22", "permission denied", "errno 13", "input/output error", "errno 5", "no such file", "errno 2")):
        return "local_io"
    if any(k in low for k in ("hash", "sha256", "digest", "contenthash", "sizenotmatch", "size mismatch", "体积变化", "校验失败", "校验不匹配")):
        return "hash_mismatch"
    if any(k in low for k in ("05050006", "暂无权限", "鉴权", "http 401", "unauthorized", "auth_fail", "token", "cookie", "artifact", "登录", "未授权", "凭证", "过期", "失效")):
        return "auth"
    if any(k in low for k in ("空间不足", "容量", "quota", "overlimit", "流量超限", "no enough space", "space not enough")):
        return "quota"
    if any(k in low for k in ("timed out", "timeout", "connecterror", "readerror", "writeerror", "remoteprotocolerror", "connection reset", "broken pipe", "http 500", "http 502", "http 503", "http 504")):
        return "network"
    return "other"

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
        self._lock = threading.Lock()
        self.quota_file = os.path.join(os.environ.get("PREFIX", "/data/data/com.termux/files/usr"), "tmp", "139_native_quota.json")
        self.steward_slots = {}
        self.steward_strategy = "slot1"
        self.steward_auth = ""
        self.steward_slot = 0
        self.steward_temp_folder_id = ""
        self.steward_has_cookie = False

    def _load_quota_state(self):
        today = datetime.date.today().isoformat()
        if os.path.exists(self.quota_file):
            try:
                with open(self.quota_file, "r", encoding="utf-8") as f:
                    d = json.load(f)
                if isinstance(d, dict) and d.get("date") == today:
                    return set(int(x) for x in d.get("exhausted", []))
            except Exception:
                pass
        return set()

    def _mark_quota_exhausted(self, slot_num):
        if not slot_num:
            return
        today = datetime.date.today().isoformat()
        ex = self._load_quota_state()
        ex.add(int(slot_num))
        try:
            os.makedirs(os.path.dirname(self.quota_file), exist_ok=True)
            with open(self.quota_file, "w", encoding="utf-8") as f:
                json.dump({"date": today, "exhausted": sorted(ex)}, f)
        except Exception:
            pass

    def set_steward_slots(self, slots_list, strategy="slot1"):
        st = str(strategy or "slot1").strip().lower()
        self.steward_strategy = st if st in ("slot1", "slot2") else "slot1"
        fresh = {}
        for item in (slots_list or []):
            try:
                s_num = int(item.get("slot") or 0)
            except Exception:
                s_num = 0
            if s_num in (1, 2):
                fresh[s_num] = {
                    "slot": s_num,
                    "auth": str(item.get("auth") or "").strip(),
                    "temp_folder_id": str(item.get("temp_folder_id") or "").strip(),
                    "cas_folder_id": str(item.get("cas_folder_id") or "").strip(),
                    "has_cookie": bool(item.get("has_cookie", False)),
                    "has_auth": bool(item.get("has_auth", True))
                }
        if fresh:
            with self._lock:
                self.steward_slots = fresh

    def set_steward_auth(self, auth, slot=0, temp_folder_id="", has_cookie=False):
        if auth and str(auth).strip():
            self.steward_auth = str(auth).strip()
        if slot:
            try:
                self.steward_slot = int(slot)
            except Exception:
                pass
        if temp_folder_id is not None:
            self.steward_temp_folder_id = str(temp_folder_id).strip()
        self.steward_has_cookie = bool(has_cookie)

    def get_ordered_slot_nums(self):
        with self._lock:
            avail = sorted(self.steward_slots.keys())
        if not avail:
            return []
        if SLOT_139_PRIORITY:
            ordered = [int(s) for s in SLOT_139_PRIORITY if int(s) in avail]
        else:
            base = [2, 1] if self.steward_strategy == "slot2" else [1, 2]
            ordered = [s for s in base if s in avail]
        for s in avail:
            if s not in ordered:
                ordered.append(s)
        return ordered

    def get_temp_folder_id_for_slot(self, slot_num=None):
        if slot_num in self.steward_slots:
            tfd = (self.steward_slots[slot_num].get("temp_folder_id") or "").strip()
            if tfd:
                return tfd
            if slot_num == 1:
                return YUN139_TEMP_FOLDER_ID.strip() or "/"
            return "/"
        return YUN139_TEMP_FOLDER_ID.strip() or self.steward_temp_folder_id or "/"

    def get_cas_folder_id_for_slot(self, slot_num=None):
        if slot_num in self.steward_slots:
            cfd = (self.steward_slots[slot_num].get("cas_folder_id") or "").strip()
            if cfd:
                return cfd
            if slot_num == 1:
                return YUN139_CAS_FOLDER_ID.strip()
            return ""
        return YUN139_CAS_FOLDER_ID.strip()

    def _is_token_valid(self, auth_str, min_left_sec=120):
        try:
            decoded = base64.b64decode(auth_str.strip()).decode("utf-8", "replace")
            exp = int(decoded.split(":")[2].split("|")[3]) // 1000
            return (exp - time.time()) > min_left_sec
        except Exception:
            return True

    def _refresh_from_steward(self, slot_num=None):
        req_slot = int(slot_num) if slot_num in (1, 2) else int(self.steward_slot or 0)
        try:
            with httpx.Client(timeout=25.0, trust_env=False, proxy=None) as c:
                r = c.post(
                    f"{STEWARD_BASE_URL}/api/internal/refresh_139",
                    json={"slot": req_slot}
                )
                if r.status_code == 200:
                    d = r.json()
                    if d.get("code") == 200 and d.get("auth"):
                        new_auth = str(d.get("auth")).strip()
                        new_slot = int(d.get("slot") or req_slot or 0)
                        new_tfd = str(d.get("temp_folder_id") or "").strip()
                        new_cfd = str(d.get("cas_folder_id") or "").strip()
                        has_ck = bool(d.get("has_cookie", self.steward_has_cookie))
                        if new_slot in (1, 2):
                            with self._lock:
                                cur = self.steward_slots.get(new_slot, {"slot": new_slot})
                                cur["auth"] = new_auth
                                if new_tfd:
                                    cur["temp_folder_id"] = new_tfd
                                if new_cfd:
                                    cur["cas_folder_id"] = new_cfd
                                cur["has_cookie"] = has_ck
                                cur["has_auth"] = True
                                self.steward_slots[new_slot] = cur
                        if slot_num is None or new_slot == self.steward_slot or not self.steward_auth:
                            self.set_steward_auth(new_auth, new_slot, new_tfd or self.steward_temp_folder_id, has_ck)
                        _update_steward_cache_139(new_auth, new_slot, new_tfd, new_cfd)
                        return new_auth
        except Exception:
            pass
        return ""

    def ensure_auth_for_slot(self, slot_num=None, force_refresh=False):
        if slot_num is None or slot_num not in self.steward_slots:
            return self.ensure_auth(force_refresh=force_refresh)
        with self._lock:
            slot_obj = dict(self.steward_slots.get(slot_num) or {})
        cur_auth = (slot_obj.get("auth") or "").strip()
        if not force_refresh and cur_auth and self._is_token_valid(cur_auth, min_left_sec=120):
            return cur_auth
        refreshed = self._refresh_from_steward(slot_num=slot_num)
        if refreshed:
            return refreshed
        if not force_refresh and cur_auth:
            return cur_auth
        raise Exception(f"139 卡槽{slot_num}凭证不可用且主服刷新失败")

    def is_configured(self):
        return bool(self.steward_slots or self.steward_auth.strip() or YUN139_TOKEN.strip() or (YUN139_PHONE.strip() and YUN139_MAIL_COOKIE.strip()))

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
        if force_refresh:
            refreshed = self._refresh_from_steward()
            if refreshed:
                return refreshed
            if YUN139_PHONE.strip() and YUN139_MAIL_COOKIE.strip():
                return self._login_with_cookie()
            if self.steward_auth.strip():
                return self.steward_auth.strip()
            if YUN139_TOKEN.strip():
                return YUN139_TOKEN.strip()
            raise Exception("139 凭证刷新失败：主服与本机均未配置可用 Cookie")

        # 1. 优先使用主服 casplay 统一分发的 139 凭证（过期时自动请求主服续期）
        if self.steward_auth.strip():
            if self._is_token_valid(self.steward_auth, min_left_sec=120):
                return self.steward_auth.strip()
            refreshed = self._refresh_from_steward()
            if refreshed:
                return refreshed

        # 2. 次选本机手动配置的 YUN139_TOKEN
        if YUN139_TOKEN.strip():
            if self._is_token_valid(YUN139_TOKEN, min_left_sec=120) or not (YUN139_PHONE.strip() and YUN139_MAIL_COOKIE.strip()):
                return YUN139_TOKEN.strip()

        # 3. 次选本机缓存文件
        if os.path.exists(self.token_cache_file):
            try:
                with open(self.token_cache_file, "r", encoding="utf-8") as f:
                    d = json.load(f)
                auth = (d.get("auth") or "").strip()
                if auth and self._is_token_valid(auth, min_left_sec=600):
                    return auth
            except Exception:
                pass

        # 4. 本机 Cookie 登录，或兜底向主服拉取一次
        if YUN139_PHONE.strip() and YUN139_MAIL_COOKIE.strip():
            return self._login_with_cookie()
        refreshed = self._refresh_from_steward()
        if refreshed:
            return refreshed
        if self.steward_auth.strip():
            return self.steward_auth.strip()
        if YUN139_TOKEN.strip():
            return YUN139_TOKEN.strip()
        raise Exception("未配置 139 原生凭证（主服未分发且本机未填写 Cookie/Token）")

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

    def upload_and_get_cas(self, video_path, video_name, junk_data=b"", pre_sha256=None, pre_raw_size=None, slot_num=None):
        """返回 (is_rapid, sha256_hex, target_total_bytes, cas_b64_bytes)"""
        try:
            raw_size = os.path.getsize(video_path)
        except OSError as io_e:
            raise Direct139Error("local_io", f"本地视频无法访问({video_path}): {io_e}")
        if pre_raw_size is not None and raw_size != pre_raw_size:
            raise Direct139Error("hash_mismatch", f"上传前检测到本地文件体积变化 ({raw_size} != {pre_raw_size})，需重算SHA256")
        target_total_bytes = raw_size + len(junk_data)

        # 1. 计算最终文件 SHA256（若洗码则包含末尾随机字节；本地读盘异常立即标记 local_io）
        if pre_sha256:
            sha256_hex = pre_sha256.lower()
        else:
            h_sha = hashlib.sha256()
            try:
                with open(video_path, "rb") as f:
                    while True:
                        buf = f.read(4 * 1024 * 1024)
                        if not buf:
                            break
                        h_sha.update(buf)
            except OSError as io_e:
                raise Direct139Error("local_io", f"计算139 SHA256读取失败({video_path}): {io_e}")
            if junk_data:
                h_sha.update(junk_data)
            sha256_hex = h_sha.hexdigest().lower()

        # 2. 鉴权 + 路由（缓存失效时自动向主服刷新指定卡槽）
        try:
            auth = self.ensure_auth_for_slot(slot_num, force_refresh=False)
            try:
                host = self.get_personal_host(auth)
            except Exception:
                auth = self.ensure_auth_for_slot(slot_num, force_refresh=True)
                host = self.get_personal_host(auth)
        except Direct139Error:
            raise
        except Exception as ae:
            raise Direct139Error(_classify_139_error(ae) if _classify_139_error(ae) != "other" else "auth", f"139 鉴权/路由失败: {ae}")

        parent_id = self.get_temp_folder_id_for_slot(slot_num)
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
        try:
            resp = self.cloud_request(host + "/file/create", create_body, auth, use_pc_headers=True)
        except Direct139Error:
            raise
        except Exception as ce:
            if _classify_139_error(ce) == "auth":
                try:
                    auth = self.ensure_auth_for_slot(slot_num, force_refresh=True)
                    host = self.get_personal_host(auth)
                    resp = self.cloud_request(host + "/file/create", create_body, auth, use_pc_headers=True)
                except Direct139Error:
                    raise
                except Exception as ce2:
                    raise Direct139Error(_classify_139_error(ce2), f"139 /file/create 失败: {ce2}")
            else:
                raise Direct139Error(_classify_139_error(ce), f"139 /file/create 失败: {ce}")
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
                raise Direct139Error(_classify_139_error(data), f"139 创建分片上传任务失败: {data}")

            def _upload_one_part(p_info):
                p_num = int(p_info["partNumber"])
                p_url = p_info["uploadUrl"]
                offset = (p_num - 1) * part_size
                expected_len = min(part_size, target_total_bytes - offset)

                # 读取当前分片字节（支持末尾虚拟拼接 junk_data，不改动本地做种文件）
                if offset < raw_size:
                    read_from_file = min(expected_len, raw_size - offset)
                    try:
                        with open(video_path, "rb") as fp:
                            fp.seek(offset)
                            chunk_bytes = fp.read(read_from_file)
                    except OSError as io_e:
                        raise Direct139Error("local_io", f"分片#{p_num}本地视频读取失败({video_path}): {io_e}")
                    if read_from_file < expected_len and junk_data:
                        chunk_bytes += junk_data[:expected_len - read_from_file]
                else:
                    j_off = offset - raw_size
                    chunk_bytes = junk_data[j_off:j_off + expected_len]

                last_err = None
                for _ in range(3):
                    try:
                        with httpx.Client(timeout=httpx.Timeout(connect=15.0, read=120.0, write=300.0, pool=30.0), trust_env=False, proxy=None) as c:
                            pr = c.put(p_url, content=chunk_bytes, headers={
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
                    time.sleep(2)
                raise Direct139Error(_classify_139_error(last_err or "timeout"), f"分片 #{p_num} 上传失败: {last_err}")

            max_workers = max(1, min(int(YUN139_UPLOAD_THREADS), len(resp_parts)))
            with ThreadPoolExecutor(max_workers=max_workers) as pool:
                futs = [pool.submit(_upload_one_part, p) for p in resp_parts]
                for fut in futs:
                    fut.result()

            try:
                self.cloud_request(host + "/file/complete", {
                    "contentHash": sha256_hex,
                    "contentHashAlgorithm": "SHA256",
                    "fileId": str(fid),
                    "uploadId": str(upload_id),
                }, auth, use_pc_headers=True)
            except Direct139Error:
                raise
            except Exception as cm_e:
                raise Direct139Error(_classify_139_error(cm_e), f"139 /file/complete 失败: {cm_e}")

            # 上传入库完成后立即删除云端临时视频，不占网盘空间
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

    def ensure_folder_path(self, auth, host, root_folder_id, rel_sub_dir, slot_num=0):
        cur_parent = str(root_folder_id).strip() or "/"
        parts = [p.strip() for p in str(rel_sub_dir or "").replace("\\", "/").split("/") if p.strip()]
        s_key = int(slot_num or 0)
        for seg in parts:
            ck = (s_key, cur_parent, seg)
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

    def upload_small_bytes(self, root_folder_id, rel_sub_dir, file_name, data_bytes, slot_num=None):
        """原生直传小文件（如 .cas）到 139 云端指定目录，不删除，彻底脱离 OpenList 5255"""
        auth = self.ensure_auth_for_slot(slot_num, force_refresh=False)
        try:
            host = self.get_personal_host(auth)
        except Exception:
            auth = self.ensure_auth_for_slot(slot_num, force_refresh=True)
            host = self.get_personal_host(auth)

        target_dir_id = self.ensure_folder_path(auth, host, root_folder_id, rel_sub_dir, slot_num=slot_num)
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

# =================================================================
# 🔵 189 天翼云原生多线程直传引擎 (个人云优先 -> S3切家庭云 / 200G切下个个人云)
# =================================================================
class Direct189Error(Exception):
    def __init__(self, kind, message):
        super().__init__(message)
        self.kind = kind  # 'quota' | 's3' | 'auth' | 'ip_mismatch' | 'md5_mismatch' | 'local_io' | 'other'

def _classify_189_error(err_msg):
    s = str(err_msg or "")
    low = s.lower()
    if any(k in low for k in ("winerror 2", "errno 2", "no such file", "系统找不到指定的文件", "filenotfounderror", "permission denied", "errno 13", "errno 22", "invalid argument", "input/output error", "errno 5")):
        return "local_io"
    if any(k in low for k in ("slicemd5doesnotmatch", "filemd5doesnotmatch", "md5doesnotmatch", "baddigest", "invaliddigest", "filesizedoesnotmatch", "sizenotmatch")):
        return "md5_mismatch"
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
        self._rsa_lock = threading.Lock()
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
        with self._rsa_lock:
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
            try:
                with httpx.Client(timeout=15.0, trust_env=False, proxy=None) as c:
                    res = c.get(url, headers=h).json()
            except Exception as e:
                raise Direct189Error(_classify_189_error(e), f"获取{channel}公钥网络异常: {e}")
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
                with self._rsa_lock:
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

    def upload_via_channel(self, channel, slot_info, video_path, video_name, full_md5, slice_md5, target_total_bytes, junk_data=b"", max_threads=4):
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
        try:
            raw_size = os.path.getsize(video_path)
        except OSError as io_e:
            raise Direct189Error("local_io", f"本地视频无法访问({video_path}): {io_e}")
        if raw_size + len(junk_data) != target_total_bytes:
            raise Direct189Error("md5_mismatch", f"上传前检测到本地文件体积变化 ({raw_size + len(junk_data)} != {target_total_bytes})，需重算MD5")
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
        progress_state = {"done": 0, "last_ts": time.time(), "last_log_ts": time.time()}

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
                try:
                    with open(video_path, "rb") as fp:
                        fp.seek(offset)
                        chunk_bytes = fp.read(read_from_file)
                except OSError as io_e:
                    cancel_event.set()
                    raise Direct189Error("local_io", f"本地视频读取失败({video_path}): {io_e}")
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
                    if sent_since_beat >= 2 * 1024 * 1024:
                        sent_since_beat = 0
                        with self._lock:
                            progress_state["last_ts"] = time.time()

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
            if cancel_event.is_set():
                time.sleep(0.2)
            with clients_lock:
                clients_snapshot = list(created_clients)
            for c_obj in clients_snapshot:
                try:
                    c_obj.close()
                except Exception:
                    pass

        # 4. commitMultiUploadFile（4K 大片服务端合并可能较慢，超时放宽至 90s；超时后用 checkTransSecond 复检防假失败重传）
        cm_p = {"uploadFileId": upload_file_id, "fileMd5": full_md5, "sliceMd5": slice_md5, "lazyCheck": "1", "opertype": "3"}
        if channel == "family":
            cm_p = {"familyId": fam_id, **cm_p}
        fid = ""
        try:
            cm_res = self._api_get(channel, cm_p, f"{prefix}/commitMultiUploadFile", req_id, sk, cookie, timeout=90.0)
            file_obj = cm_res.get("file") or {}
            fid = file_obj.get("userFileId") or file_obj.get("id") or ""
            if not fid:
                msg = str(cm_res.get("msg") or cm_res)
                raise Direct189Error(_classify_189_error(msg), f"commitMultiUploadFile失败: {msg}")
        except Direct189Error as cm_err:
            if cm_err.kind == "s3":
                time.sleep(5)
                try:
                    verify_res = self._api_get(channel, ck_p, f"{prefix}/checkTransSecond", req_id, sk, cookie, timeout=20.0)
                    if verify_res.get("data", {}).get("fileDataExists"):
                        return False, ""
                except Exception:
                    pass
            raise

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
            "yun139_strategy": cfg_data.get("yun139_strategy", "slot1"),
            "yun139_accounts": cfg_data.get("yun139_accounts", []),
            "yun139_auth": cfg_data.get("yun139_auth", ""),
            "yun139_slot": int(cfg_data.get("yun139_slot", 0) or 0),
            "yun139_temp_folder_id": cfg_data.get("yun139_temp_folder_id", ""),
            "yun139_has_cookie": bool(cfg_data.get("yun139_has_cookie", False)),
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
            if isinstance(d, dict) and (d.get("accounts") or d.get("yun139_accounts")):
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

def _update_steward_cache_139(new_auth, new_slot=0, new_temp_fd="", new_cas_fd=None):
    cached = _load_steward_cache()
    if not cached:
        return
    if new_slot in (1, 2):
        y139_list = cached.get("yun139_accounts")
        if not isinstance(y139_list, list):
            y139_list = []
        found = False
        for item in y139_list:
            if int(item.get("slot") or 0) == int(new_slot):
                item["auth"] = new_auth
                if new_temp_fd:
                    item["temp_folder_id"] = str(new_temp_fd).strip()
                if new_cas_fd is not None and str(new_cas_fd).strip():
                    item["cas_folder_id"] = str(new_cas_fd).strip()
                found = True
                break
        if not found:
            y139_list.append({
                "slot": int(new_slot),
                "auth": new_auth,
                "temp_folder_id": str(new_temp_fd or "").strip(),
                "cas_folder_id": str(new_cas_fd or "").strip(),
                "has_auth": True
            })
        cached["yun139_accounts"] = y139_list
    if not cached.get("yun139_slot") or int(cached.get("yun139_slot") or 0) == int(new_slot or 0):
        cached["yun139_auth"] = new_auth
        if new_slot:
            cached["yun139_slot"] = int(new_slot)
        if new_temp_fd:
            cached["yun139_temp_folder_id"] = str(new_temp_fd).strip()
    _save_steward_cache(cached)

async def fetch_steward_upload_config():
    """从主服务器内网拉取统一上传开关与 189 卡槽凭证（主服失联时自动回退本地缓存，支持完全脱离 OpenList 独立运行）"""
    defaults = {
        "upload_189_mode": UPLOAD_189_MODE,
        "upload_189_fallback_openlist": UPLOAD_189_FALLBACK_OPENLIST,
        "upload_189_threads": UPLOAD_189_THREADS,
        "upload_139_mode": UPLOAD_139_MODE,
        "upload_139_fallback_openlist": UPLOAD_139_FALLBACK_OPENLIST,
        "yun139_strategy": "slot1",
        "yun139_accounts": [],
        "yun139_auth": "",
        "yun139_slot": 0,
        "yun139_temp_folder_id": "",
        "yun139_has_cookie": False,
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
                        "yun139_strategy": str(d.get("yun139_strategy") or "slot1").strip().lower(),
                        "yun139_accounts": d.get("yun139_accounts", []),
                        "yun139_auth": str(d.get("yun139_auth") or "").strip(),
                        "yun139_slot": int(d.get("yun139_slot") or 0),
                        "yun139_temp_folder_id": str(d.get("yun139_temp_folder_id") or "").strip(),
                        "yun139_has_cookie": bool(d.get("yun139_has_cookie", False)),
                        "accounts": d.get("accounts", []),
                        "_fetch_error": "",
                        "_from_cache": False
                    })
                    if defaults["accounts"] or defaults["yun139_accounts"]:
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
            "yun139_strategy": str(cached.get("yun139_strategy") or "slot1").strip().lower(),
            "yun139_accounts": cached.get("yun139_accounts", []),
            "yun139_auth": str(cached.get("yun139_auth") or "").strip(),
            "yun139_slot": int(cached.get("yun139_slot") or 0),
            "yun139_temp_folder_id": str(cached.get("yun139_temp_folder_id") or "").strip(),
            "yun139_has_cookie": bool(cached.get("yun139_has_cookie", False)),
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

def get_mount_root():
    if os.path.exists(TG_SETTINGS_DB):
        try:
            with open(TG_SETTINGS_DB, "r", encoding="utf-8") as f:
                return json.load(f).get("mount_root", "/177/189cas").rstrip("/")
        except: pass
    return "/177/189cas"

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

_LOCAL_REDO_LOG = os.path.join(os.path.dirname(os.path.abspath(__file__)), "redo_bg.log")

def _append_local_redo_log(line_text):
    if os.environ.get("REDO_AGENT_SPAWNED") == "1":
        return
    try:
        if os.path.isfile(_LOCAL_REDO_LOG) and os.path.getsize(_LOCAL_REDO_LOG) > 512 * 1024:
            with open(_LOCAL_REDO_LOG, "rb") as rf:
                rf.seek(-256 * 1024, os.SEEK_END)
                tail = rf.read()
            nl = tail.find(b"\n")
            if nl >= 0:
                tail = tail[nl + 1:]
            with open(_LOCAL_REDO_LOG, "wb") as wf:
                wf.write(tail)
        with open(_LOCAL_REDO_LOG, "a", encoding="utf-8", errors="replace") as lf:
            lf.write(f"[{time.strftime('%Y-%m-%d %H:%M:%S')}] {line_text}\n")
    except Exception:
        pass

async def notify_steward_log(msg, level="INFO"):
    line_str = f"[{level}] {msg}"
    try:
        print(line_str, flush=True)
    except Exception:
        pass
    _append_local_redo_log(line_str)
    try:
        async with httpx.AsyncClient(timeout=2.0, trust_env=False, proxy=None) as client:
            await client.post(f"{STEWARD_BASE_URL}/api/remote_log", json={"level": level, "msg": msg})
    except Exception: pass

async def send_push_notification(title, content):
    if PUSHPLUS_TOKEN:
        try:
            url = "http://www.pushplus.plus/send"
            data = {"token": PUSHPLUS_TOKEN, "title": title, "content": content, "template": "html"}
            async with httpx.AsyncClient(timeout=10.0, trust_env=False, proxy=None) as client:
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
        async with httpx.AsyncClient(timeout=10.0, trust_env=False, proxy=None) as client:
            resp = await client.get(url, params=params)
            if resp.status_code == 200:
                await notify_steward_log(f"🚀 [139后续触发] 成功通知接管目录: `{folder_path}`")
            else:
                await notify_steward_log(f"⚠️ [139后续触发异常] HTTP {resp.status_code}", level="WARNING")
    except Exception as e:
        await notify_steward_log(f"⚠️ [139后续触发失败]: {e}", level="WARNING")

async def push_pool_to_steward(items):
    """将带 `进池` 标签的 189 CAS 正文直接通过内网上报给主服 5000 统一排队入池（分机无需放 Key，不等 Syncthing）"""
    url = f"{STEWARD_BASE_URL}/api/internal/pool_push"
    payload = {"source": socket.gethostname(), "items": items}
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
                        f"📡 [片池上报完成] 主服反馈 -> 入库:{s.get('accepted', 0)} 重复:{s.get('duplicated', 0)} "
                        f"待认领:{s.get('staged', 0)} 失败:{s.get('failed', 0)} 跳过:{s.get('skipped_local', 0)}"
                    )
            else:
                await notify_steward_log(f"⚠️ [片池上报异常] 主服返回 HTTP {resp.status_code}: {resp.text[:120]}", level="WARNING")
    except Exception as e:
        await notify_steward_log(f"⚠️ [片池上报失败] 连接主服 5000 异常: {e}", level="WARNING")

async def trigger_189_local_script(folder_path):
    url = f"{RELAY_BASE_URL}/force_harvest"
    params = {"path": folder_path}
    try:
        async with httpx.AsyncClient(timeout=10.0, trust_env=False, proxy=None) as client:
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

def _is_junk_bracket_tag(content):
    c = str(content or "").strip()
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

_NON_GROUP_DASH_SUFFIXES = {
    "dl", "rip", "ray", "bit", "plus", "hd", "audio", "tv",
    "atmos", "dv", "dovi", "hdr", "hdr10", "sdr", "hq", "iq",
    "hevc", "avc", "av1", "h264", "h265", "x264", "x265",
    "1080p", "2160p", "720p", "480p", "4k", "8k", "aac", "ddp", "dts", "flac", "ac3"
}

def sanitize_upload_filename(raw_name, is_movie=False, target_season=None, strip_group=False, custom_title="", force_rename=False):
    """
    仅清洗上传到云端与 .cas 的逻辑文件名（绝不修改本地 PT 做种原文件）：
    1. 剥离单引号与开头无用标签括号（如 [国语]. / [中字]. / [官组].）；
    2. 去掉中文剧名外层的方括号（如 [心诉].Sentencing... -> 心诉.Sentencing...）；
    3. 季数与总集数混用自动纠偏（如 S07E255 -> S01E255），或按标签 `季=X` 强制修正季数；
    4. 仅在命中 `去组` / `去制作组` 标签时，安全剥离末尾制作组（如 -ADWeb、-UBWEB、-CSWEB），不误伤 WEB-DL / Blu-Ray。
    """
    name = str(raw_name or "").replace("'", "").strip()
    if not name:
        return name

    # 拆离后缀（兼容外挂字幕如 .chs.srt / .zh.ass）
    stem, ext = os.path.splitext(name)
    sub_lang_ext = ""
    if ext.lower() in (".srt", ".ass", ".ssa", ".sup", ".vtt"):
        m_sub_lang = re.search(r'(\.[A-Za-z0-9_\-]{2,12})$', stem)
        if m_sub_lang and m_sub_lang.group(1).lstrip(".").lower() in (
            "zh", "chs", "cht", "sc", "tc", "cn", "en", "eng", "jp", "jpn", "ko", "kor",
            "zh-cn", "zh-tw", "zh-hans", "zh-hant", "chs&eng", "cht&eng", "bilingual", "forced", "default"
        ):
            sub_lang_ext = m_sub_lang.group(1)
            stem = stem[:-len(sub_lang_ext)]

    # 1 & 2. 从左到右处理开头括号：垃圾标签整段删除，中文剧名括号脱壳保留剧名
    leading_bracket_pat = re.compile(r'^\s*(?:\[([^\]]*)\]|【([^】]*)】)\s*')
    while True:
        m_b = leading_bracket_pat.match(stem)
        if not m_b:
            break
        inner = (m_b.group(1) if m_b.group(1) is not None else m_b.group(2)).strip()
        rest = stem[m_b.end():]
        if _is_junk_bracket_tag(inner):
            stem = rest.lstrip('._- ')
            continue
        else:
            # 真正的中文剧名被 [] 或 【】 包裹：只去括号保留剧名与后续分隔符
            stem = inner + rest
            break

    # 3. 季数修正：若显式指定 target_season 则统一替换；否则自动纠偏“高季数 + 总集数(>=100)”（如 S07E255 -> S01E255）
    if not is_movie:
        def _fix_se(m):
            s_num = int(m.group(1))
            e_raw = m.group(2)
            e_num = int(e_raw)
            if target_season is not None:
                return f"S{int(target_season):02d}E{e_raw}"
            if s_num > 1 and e_num >= 100:
                return f"S01E{e_raw}"
            return m.group(0)
        stem = re.sub(r'(?i)(?<![A-Za-z0-9])S0*(\d{1,2})E(\d{1,4})(?=$|[^0-9])', _fix_se, stem)

    # 3.2 自动去重开头连续重复的中文剧名（如 `胜意昭华.胜意昭华.S01E18...` -> `胜意昭华.S01E18...`，无需打标签也能自动修）
    stem = re.sub(r'^([\u4e00-\u9fa5][^\s._\-]{1,30})(?:[\s._\-]+\1)+(?=[\s._\-]|$)', r'\1', stem)

    # 3.5 方案A：剧名覆盖按原文件名有无中文自动区分
    #     - 原文件名本身含中文 -> 自动用 `剧名=` 替换文件名中的旧剧名（如 `斗罗大陆.Soul.Land.S01E01` -> `斗罗大陆Ⅱ绝世唐门.S01E01`）
    #     - 原文件名是纯英文 -> 默认不动英文文件名（保 Emby 刮削与字幕匹配），仅在额外打 `改文件名` 标签时强改
    has_cn_in_stem = bool(re.search(r'[\u4e00-\u9fa5]', stem))
    if custom_title and (has_cn_in_stem or force_rename):
        safe_title = re.sub(r'[\\/*?"<>|]', '', str(custom_title).replace(':', '：')).strip(' .')
        safe_title_dot = re.sub(r'\s+', '.', safe_title)
        norm_stem = re.sub(r'[\s._\-]+', '', stem).lower()
        norm_title = re.sub(r'[\s._\-]+', '', safe_title).lower()
        if safe_title_dot and not norm_stem.startswith(norm_title):
            if not is_movie:
                m_ep_anchor = re.search(r'(?i)(?<![A-Za-z0-9])(S0*\d{1,2}E\d{1,4}|E(?:P)?\d{1,4})(?=$|[^0-9])', stem)
                if m_ep_anchor:
                    prefix_before = stem[:m_ep_anchor.start()]
                    rest_from_ep = stem[m_ep_anchor.start():]
                    # 若原文件仅写 EP01/E01 且指定了季数，顺手补齐为 SxxE01
                    if target_season is not None and not rest_from_ep.upper().startswith('S'):
                        rest_from_ep = re.sub(r'(?i)^E(?:P)?(\d{1,4})', lambda mm: f"S{int(target_season):02d}E{mm.group(1)}", rest_from_ep, count=1)
                    # 若原文件在 SxxExx 前面带年份（如 2023.S01E01），保留该年份
                    m_pre_year = re.search(r'(?:^|[\s._\-])((?:19|20)\d{2})[\s._\-]*$', prefix_before)
                    if m_pre_year and m_pre_year.group(1) not in rest_from_ep:
                        stem = f"{safe_title_dot}.{m_pre_year.group(1)}.{rest_from_ep}"
                    else:
                        stem = f"{safe_title_dot}.{rest_from_ep}"
            else:
                m_mv_anchor = re.search(
                    r'(?i)(?:^|[\s._\-])((?:19|20)\d{2}|2160p|1080p|1080i|720p|4K|8K|UHD|WEB[\-.]?DL|WEBRip|Blu[\-.]?Ray|BDRip|REMUX|H\.?26[45]|x26[45]|HEVC|HDR|DoVi|DV)(?=$|[\s._\-])',
                    stem
                )
                if m_mv_anchor:
                    stem = f"{safe_title_dot}.{stem[m_mv_anchor.start(1):]}"

    # 4. 特定标签开启时，去掉末尾制作组（如 -ADWeb、-UBWEB、-CSWEB、-QHstudIo@ADWeb）
    if strip_group:
        m_grp = re.search(r'-([A-Za-z0-9@._]{2,32})$', stem)
        if m_grp:
            grp_val = m_grp.group(1).strip()
            if grp_val.lower() not in _NON_GROUP_DASH_SUFFIXES and not grp_val.isdigit():
                stem = stem[:m_grp.start()].rstrip(' ._-')

    stem = re.sub(r'\.{2,}', '.', stem).strip(' .')
    return f"{stem}{sub_lang_ext}{ext}"

def detect_total_ep_season_fix(video_tasks, parsed_folder_season, is_movie):
    """检测整包是否属于“高季数 + 总集数(>=100)”混用（如 S07E255），若是则返回修正后的 Season 1"""
    if is_movie or parsed_folder_season <= 1:
        return parsed_folder_season, False
    for _, vname in video_tasks:
        m = re.search(r'(?i)(?<![A-Za-z0-9])S0*(\d{1,2})E0*(\d{1,4})(?=$|[^0-9])', vname)
        if m and int(m.group(1)) > 1 and int(m.group(2)) >= 100:
            return 1, True
    return parsed_folder_season, False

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
    pure_drama_name = re.sub(r'^([\u4e00-\u9fa5][^\s._\-]{1,30})(?:[\s._\-]+\1)+$', r'\1', pure_drama_name)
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

async def ensure_189_cas_dual_write(cas_target_full, final_cas_path, sub_path, cas_file_name, cas_b64_bytes, olist_url, olist_token):
    os.makedirs(os.path.dirname(final_cas_path), exist_ok=True)
    temp_cas_path = f"{final_cas_path}.{os.getpid()}.tmp"
    with open(temp_cas_path, "wb") as f:
        f.write(cas_b64_bytes)
    os.replace(temp_cas_path, final_cas_path)

    cloud_cas_ok = False
    get_info_url = f"{olist_url}/api/fs/get"
    list_url = f"{olist_url}/api/fs/list"
    put_url = f"{olist_url}/api/fs/put"
    parent_cloud_dir = os.path.dirname(cas_target_full.replace("\\", "/"))
    headers_get = {"Authorization": olist_token, "Content-Type": "application/json"}

    try:
        async with httpx.AsyncClient(timeout=20.0, trust_env=False, proxy=None) as client:
            await asyncio.sleep(3)
            try:
                await client.post(list_url, json={"path": parent_cloud_dir, "refresh": True, "page": 1, "per_page": 0}, headers=headers_get)
            except: pass
            resp = await client.post(get_info_url, json={"path": cas_target_full}, headers=headers_get)
            if resp.json().get("code") == 200:
                cloud_cas_ok = True
                await notify_steward_log(f"🔗 [CAS双端就绪-天翼] 本地已直出且云端已存在: `{sub_path}/{cas_file_name}`")
            else:
                put_headers = {
                    "Authorization": olist_token,
                    "File-Path": quote(cas_target_full),
                    "Content-Length": str(len(cas_b64_bytes)),
                    "Content-Type": "application/octet-stream"
                }
                put_resp = await client.put(put_url, content=cas_b64_bytes, headers=put_headers)
                if put_resp.status_code == 200 and put_resp.json().get("code") == 200:
                    cloud_cas_ok = True
                    await notify_steward_log(f"🔗 [CAS双端补齐-天翼] 本地直出并已同步补传云端: `{sub_path}/{cas_file_name}`")
                else:
                    await notify_steward_log(f"⚠️ [CAS云端补传失败-天翼] 本地已落盘，但云端写入返回: {put_resp.text[:120]}", level="WARNING")
    except Exception as e:
        await notify_steward_log(f"⚠️ [CAS云端补传异常-天翼] 本地已落盘，云端同步出错: {e}", level="WARNING")

    return True

async def remove_openlist_file(olist_url, olist_token, dir_path, file_name):
    try:
        headers = {"Authorization": olist_token, "Content-Type": "application/json"}
        async with httpx.AsyncClient(timeout=15.0, trust_env=False, proxy=None) as client:
            try:
                await client.post(f"{olist_url}/api/fs/list", json={"path": dir_path, "refresh": True, "page": 1, "per_page": 0}, headers=headers)
            except: pass
            resp = await client.post(f"{olist_url}/api/fs/remove", json={"dir": dir_path, "names": [file_name]}, headers=headers)
            if resp.status_code == 200 and resp.json().get("code") == 200:
                await notify_steward_log(f"🧹 [残留清理-天翼] 已自动删除云端残留实体文件: `{dir_path}/{file_name}`")
                return True
    except Exception as e:
        await notify_steward_log(f"⚠️ [残留清理异常-天翼] 尝试删除 `{file_name}` 失败: {e}", level="WARNING")
    return False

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
            async with httpx.AsyncClient(timeout=20.0, trust_env=False, proxy=None, follow_redirects=True) as client:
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

    # 默认不进池，只有显式带 进池/入池 (#进池/#入池) 且未写 不进池/不入池 时才上报主服推送到共享池
    is_push_pool = False
    has_block_pool = False
    for kw in ("#不进池", "不进池", "#不入池", "不入池"):
        if kw in raw_tag:
            has_block_pool = True
            raw_tag = raw_tag.replace(kw, "")
    for kw in ("#进池", "进池", "#入池", "入池"):
        if kw in raw_tag:
            if not has_block_pool:
                is_push_pool = True
            raw_tag = raw_tag.replace(kw, "")

    is_wash_189 = False
    is_wash_139 = False
    if "全洗码" in raw_tag:
        is_wash_189 = True
        is_wash_139 = True
        raw_tag = raw_tag.replace("全洗码", "")
    if "洗码" in raw_tag:
        is_wash_189 = True
        raw_tag = raw_tag.replace("洗码", "")

    tag_189_mode_override = ""
    for kw in ("走5244", "#5244"):
        if kw in raw_tag:
            tag_189_mode_override = "openlist"
            raw_tag = raw_tag.replace(kw, "")
    for kw in ("走原生", "#原生"):
        if kw in raw_tag:
            tag_189_mode_override = "native"
            raw_tag = raw_tag.replace(kw, "")

    tag_139_mode_override = ""
    for kw in ("139走5255", "#1395255"):
        if kw in raw_tag:
            tag_139_mode_override = "openlist"
            raw_tag = raw_tag.replace(kw, "")
    for kw in ("139走原生", "#139原生"):
        if kw in raw_tag:
            tag_139_mode_override = "native"
            raw_tag = raw_tag.replace(kw, "")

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

    is_strip_group = False
    for grp_kw in ("#去制作组", "去制作组", "#去组", "去组"):
        if grp_kw in raw_tag:
            is_strip_group = True
            raw_tag = raw_tag.replace(grp_kw, "")

    is_force_rename = False
    for fr_kw in ("#改文件名", "改文件名"):
        if fr_kw in raw_tag:
            is_force_rename = True
            raw_tag = raw_tag.replace(fr_kw, "")

    custom_season = None
    season_match_tag = re.search(r'(?i)(?:季|季数|(?<![A-Za-z0-9])S)[=：:]0*(\d{1,2})(?=$|[\s,，])', raw_tag)
    if season_match_tag:
        custom_season = int(season_match_tag.group(1))
        raw_tag = raw_tag.replace(season_match_tag.group(0), "")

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
    if custom_season is not None:
        folder_season = custom_season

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
    main_crashed = False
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

        # 🔧 季数与总集数混用自动纠偏（如 S07E255 -> 目录 Season 1 + 文件名 S01E255）
        effective_season_override = custom_season
        if not is_movie and custom_season is None:
            fixed_s, was_fixed = detect_total_ep_season_fix(video_tasks, folder_season, is_movie)
            if was_fixed:
                await notify_steward_log(f"🔧 [季数纠偏] 检测到季数(S{folder_season:02d})与总集数(>=100)混用，自动修正目录为 Season {fixed_s} 并规范文件名为 S{fixed_s:02d}！")
                folder_season = fixed_s
                effective_season_override = fixed_s

        if subtitle_tasks:
            await notify_steward_log(f"📝 [字幕直通] 发现 {len(subtitle_tasks)} 个外挂字幕，正在直接提取至本地归档目录...")
            for sub_path_item, sub_name in subtitle_tasks:
                sub_name_clean = sanitize_upload_filename(sub_name, is_movie=is_movie, target_season=effective_season_override, strip_group=is_strip_group, custom_title=custom_drama_name, force_rename=is_force_rename)
                
                ep_num = extract_pure_episode(sub_name_clean, drama_anchor=pure_drama_name)
                if ep_num is None:
                    ep_num = extract_pure_episode(torrent_name, drama_anchor=pure_drama_name)
                    
                rel_sub_dir = f"{category}/{folder_name}" if is_movie else f"{category}/{folder_name}/Season {folder_season}"
                    
                if not is_only_139:
                    local_cas_dir_189 = f"{STAGING_BASE_DIR}/{rel_sub_dir}".replace("//", "/")
                    os.makedirs(local_cas_dir_189, exist_ok=True)
                    dst_sub_189 = os.path.join(local_cas_dir_189, sub_name_clean)
                    try:
                        shutil.copy2(sub_path_item, dst_sub_189)
                    except Exception:
                        try:
                            shutil.copyfile(sub_path_item, dst_sub_189)
                        except Exception:
                            pass
                
                if is_double_upload or is_only_139:
                    m_local_cas_dir_139 = f"{MOBILE_STAGING_BASE_DIR}/{rel_sub_dir}".replace("//", "/")
                    os.makedirs(m_local_cas_dir_139, exist_ok=True)
                    dst_sub_139 = os.path.join(m_local_cas_dir_139, sub_name_clean)
                    try:
                        shutil.copy2(sub_path_item, dst_sub_139)
                    except Exception:
                        try:
                            shutil.copyfile(sub_path_item, dst_sub_139)
                        except Exception:
                            pass

        if not video_tasks:
            await notify_steward_log(f"⚠️ [交接终止] 未在路径 `{save_path}` 下发现任何有效视频文件。")
            return

        all_189_cas_ok = True
        all_139_cas_ok = True

        # 📡 实时同步主服务器上传开关与最新卡槽凭证（每集开传前热拉取，支持中途热切换与凭证同步）
        effective_189_mode = tag_189_mode_override or UPLOAD_189_MODE
        effective_189_fallback = UPLOAD_189_FALLBACK_OPENLIST
        effective_189_threads = UPLOAD_189_THREADS
        effective_139_mode = tag_139_mode_override or UPLOAD_139_MODE
        effective_139_fallback = UPLOAD_139_FALLBACK_OPENLIST
        steward_slots_map = {}
        steward_fetch_err = ""
        steward_cache_warned = False

        async def sync_steward_config():
            nonlocal effective_189_mode, effective_189_fallback, effective_189_threads
            nonlocal effective_139_mode, effective_139_fallback, steward_slots_map, steward_fetch_err, steward_cache_warned
            sc = await fetch_steward_upload_config()
            steward_fetch_err = sc.get("_fetch_error", "")
            effective_189_mode = tag_189_mode_override or sc.get("upload_189_mode", UPLOAD_189_MODE)
            effective_189_fallback = bool(sc.get("upload_189_fallback_openlist", UPLOAD_189_FALLBACK_OPENLIST))
            effective_189_threads = int(sc.get("upload_189_threads", UPLOAD_189_THREADS))
            effective_139_mode = tag_139_mode_override or sc.get("upload_139_mode", UPLOAD_139_MODE)
            effective_139_fallback = bool(sc.get("upload_139_fallback_openlist", UPLOAD_139_FALLBACK_OPENLIST))
            if sc.get("yun139_accounts"):
                direct_139_uploader.set_steward_slots(
                    sc.get("yun139_accounts", []),
                    sc.get("yun139_strategy", "slot1"),
                )
            if sc.get("yun139_auth"):
                direct_139_uploader.set_steward_auth(
                    sc.get("yun139_auth", ""),
                    sc.get("yun139_slot", 0),
                    sc.get("yun139_temp_folder_id", ""),
                    sc.get("yun139_has_cookie", False),
                )
            fresh_slots = {int(a["slot"]): dict(a) for a in sc.get("accounts", []) if a.get("slot")}
            if fresh_slots:
                steward_slots_map = fresh_slots
            if sc.get("_from_cache") and not steward_cache_warned:
                steward_cache_warned = True
                await notify_steward_log(f"📦 [离线凭证容灾] 主服务器暂不可达 ({steward_fetch_err[:80]})，已自动启用本地缓存凭证继续运行原生直传！", level="WARNING")

        await sync_steward_config()

        async def upload_189_native_with_failover(actual_video_path, actual_video_name, full_md5_val, slice_md5_val, target_total_bytes, junk_bytes):
            """
            189 原生直传精准故障切换：
            - 200G 流量超限 (quota) -> 标记该槽满额，切下一个同梯队卡槽；
            - 凭证/IP异常 (auth/ip_mismatch) -> 刷新凭证重试1次，仍失败才切下个卡槽；
            - S3 / 节点超时 (s3) -> 不再试其他个人云，直接切家庭云兜底；
            - 分片MD5不匹配 (md5_mismatch) -> 立即熔断不换卡，交由外层重算MD5或直切5244；
            - 本地文件不可读 (local_io) -> 立即熔断不换卡、不走5244。
            返回: (success: bool, is_rapid: bool, used_desc: str, last_err: str, slot_num, err_kind: str)
            """
            ordered_slot_nums = [s for s in SLOT_189_PRIORITY if s in steward_slots_map]
            for s in sorted(steward_slots_map.keys()):
                if s not in ordered_slot_nums:
                    ordered_slot_nums.append(s)
            if not ordered_slot_nums:
                return False, False, "", "主服务器未返回任何可用 189 卡槽", None, "other"

            ex_personal, ex_family = direct_189_uploader._load_quota_state()

            async def _try_one_channel(channel, s_num):
                slot_obj = steward_slots_map[s_num]
                if not slot_obj.get("session_key") or (channel == "personal" and not slot_obj.get("cookie")):
                    new_sk, new_ck = await request_steward_refresh_slot(s_num, force_relogin=False)
                    if new_sk:
                        slot_obj["session_key"] = new_sk
                        slot_obj["cookie"] = new_ck

                for auth_try in range(2):
                    try:
                        is_r, _ = await asyncio.get_running_loop().run_in_executor(
                            None,
                            direct_189_uploader.upload_via_channel,
                            channel, slot_obj, actual_video_path, actual_video_name,
                            full_md5_val, slice_md5_val, target_total_bytes, junk_bytes, effective_189_threads
                        )
                        return True, is_r, None
                    except Direct189Error as de:
                        if auth_try == 0 and de.kind in ("auth", "ip_mismatch"):
                            await notify_steward_log(f"🔄 [凭证刷新-189原生] 卡槽{s_num}({'个人' if channel=='personal' else '家庭'}) 触发主服统一刷新: {de}", level="WARNING")
                            new_sk, new_ck = await request_steward_refresh_slot(s_num, force_relogin=(de.kind == "ip_mismatch"))
                            if new_sk:
                                slot_obj["session_key"] = new_sk
                                slot_obj["cookie"] = new_ck
                                continue
                        return False, False, de
                    except Exception as e:
                        return False, False, Direct189Error(_classify_189_error(e), str(e))
                return False, False, Direct189Error("auth", "凭证刷新后依然失败")

            last_err_msg = ""
            last_err_kind = "other"
            switch_to_family_from_slot = None

            # === 第一梯队：按本机主次顺序遍历个人云 ===
            for s_num in ordered_slot_nums:
                slot_obj = steward_slots_map[s_num]
                if not slot_obj.get("personal_folder_id"):
                    continue
                if s_num in ex_personal:
                    continue

                await notify_steward_log(f"🚀 [189原生直传] 卡槽{s_num}(个人云) 启动 {effective_189_threads} 线程上传: `{actual_video_name}`")
                ok, is_r, err = await _try_one_channel("personal", s_num)
                if ok:
                    return True, is_r, f"卡槽{s_num}(个人云)", "", s_num, ""

                last_err_msg = str(err)
                last_err_kind = err.kind
                if err.kind == "quota":
                    direct_189_uploader._mark_quota_exhausted("personal", s_num)
                    ex_personal.add(s_num)
                    await notify_steward_log(f"🚨 [200G额度熔断-189原生] 卡槽{s_num}(个人云) 今日流量已满，自动切换下一个个人云卡槽！", level="WARNING")
                    continue
                elif err.kind == "s3":
                    await notify_steward_log(f"🔀 [S3故障切家庭云] 卡槽{s_num}(个人云) 遭遇 S3/节点超时 ({last_err_msg[:100]})，不再试其他个人云，立即切家庭云兜底！", level="WARNING")
                    switch_to_family_from_slot = s_num
                    break
                elif err.kind == "md5_mismatch":
                    await notify_steward_log(f"🚫 [分片MD5不匹配·熔断换卡] 卡槽{s_num}(个人云) 报 SliceMd5/FileMd5 校验失败 ({last_err_msg[:100]})，绝不盲切其他卡槽！", level="WARNING")
                    return False, False, "", last_err_msg, None, "md5_mismatch"
                elif err.kind == "local_io":
                    await notify_steward_log(f"🚫 [本地文件不可读] {last_err_msg[:140]}，停止盲目切换卡槽。", level="ERROR")
                    return False, False, "", last_err_msg, None, "local_io"
                else:
                    await notify_steward_log(f"⚠️ [189原生个人云异常] 卡槽{s_num} 报错 ({last_err_msg[:100]})，顺延尝试下一卡槽...", level="WARNING")
                    continue

            # === 第二梯队：家庭云兜底（S3报错优先用同卡槽家庭云，其次按本机主次顺序遍历） ===
            family_order = list(ordered_slot_nums)
            if switch_to_family_from_slot in family_order:
                family_order.remove(switch_to_family_from_slot)
                family_order.insert(0, switch_to_family_from_slot)

            for s_num in family_order:
                slot_obj = steward_slots_map[s_num]
                if not (slot_obj.get("family_id") and slot_obj.get("family_folder_id")):
                    continue
                if s_num in ex_family:
                    continue

                await notify_steward_log(f"🛡️ [189原生家庭云兜底] 卡槽{s_num}(家庭云) 启动 {effective_189_threads} 线程上传: `{actual_video_name}`")
                ok, is_r, err = await _try_one_channel("family", s_num)
                if ok:
                    return True, is_r, f"卡槽{s_num}(家庭云兜底)", "", s_num, ""

                last_err_msg = str(err)
                last_err_kind = err.kind
                if err.kind == "quota":
                    direct_189_uploader._mark_quota_exhausted("family", s_num)
                    ex_family.add(s_num)
                    await notify_steward_log(f"🚨 [额度熔断-189家庭云] 卡槽{s_num}(家庭云) 今日额度已满，切换下一个家庭云卡槽...", level="WARNING")
                elif err.kind == "md5_mismatch":
                    await notify_steward_log(f"🚫 [分片MD5不匹配·熔断换卡] 卡槽{s_num}(家庭云) 报 MD5 校验失败 ({last_err_msg[:100]})，绝不盲切其他卡槽！", level="WARNING")
                    return False, False, "", last_err_msg, None, "md5_mismatch"
                elif err.kind == "local_io":
                    await notify_steward_log(f"🚫 [本地文件不可读] {last_err_msg[:140]}，停止盲目切换家庭云卡槽。", level="ERROR")
                    return False, False, "", last_err_msg, None, "local_io"
                else:
                    await notify_steward_log(f"⚠️ [189家庭云异常] 卡槽{s_num} 报错: {last_err_msg[:120]}", level="WARNING")

            return False, False, "", last_err_msg or "所有可用 189 原生卡槽均上传失败", None, last_err_kind

        async def write_189_cas_native_or_fallback(preferred_slot_num, rel_sub_dir, cas_target_full, final_cas_path, sub_path, cas_file_name, cas_b64_bytes):
            """方案二：优先向本次上传卡槽的个人云 CAS 归档目录原生写入 .cas（家庭云兜底传的写同卡槽个人云，满额/异常自动滑点其他个人云；彻底脱离 5244）"""
            # 1. 本地原子落盘（最高优先级保障，异常不静默崩掉任务）
            try:
                os.makedirs(os.path.dirname(final_cas_path), exist_ok=True)
                temp_cas_path = f"{final_cas_path}.{os.getpid()}.tmp"
                with open(temp_cas_path, "wb") as f:
                    f.write(cas_b64_bytes)
                os.replace(temp_cas_path, final_cas_path)
            except Exception as loc_e:
                await notify_steward_log(f"❌ [本地CAS落盘失败] `{final_cas_path}` 写入失败 ({type(loc_e).__name__}: {loc_e})", level="ERROR")
                return False

            # 2. 原生模式下，按方案二原生直传 .cas 到个人云归档目录
            if effective_189_mode == "native" and steward_slots_map:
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
                                    slot_obj, cas_root_id, rel_sub_dir, cas_file_name, cas_b64_bytes
                                )
                                await notify_steward_log(f"🔗 [CAS原生双端就绪-天翼] 本地落盘 + 卡槽{s_num}(个人云) 原生归档: `{sub_path}/{cas_file_name}`")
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

                    if effective_189_fallback and OLIST_TOKEN:
                        await notify_steward_log(f"⚠️ [CAS原生补传失败-天翼] 所有个人云卡槽写入 .cas 失败 ({last_cas_err[:100]})，回退 5244 补传...", level="WARNING")
                        return await ensure_189_cas_dual_write(cas_target_full, final_cas_path, sub_path, cas_file_name, cas_b64_bytes, OLIST_URL, OLIST_TOKEN)
                    await notify_steward_log(f"⚠️ [CAS云端归档失败-天翼] 本地已落盘，原生写云端失败: {last_cas_err[:120]}", level="WARNING")
                    return True
                else:
                    if effective_189_fallback and OLIST_TOKEN:
                        return await ensure_189_cas_dual_write(cas_target_full, final_cas_path, sub_path, cas_file_name, cas_b64_bytes, OLIST_URL, OLIST_TOKEN)
                    await notify_steward_log(f"🔗 [CAS本地就绪-天翼] 本地已落盘（未在后台配置任何卡槽的个人云 CAS 归档目录 ID，已跳过云端备份）: `{sub_path}/{cas_file_name}`")
                    return True

            # 3. OpenList 模式下走 5244 补传
            if OLIST_TOKEN:
                return await ensure_189_cas_dual_write(cas_target_full, final_cas_path, sub_path, cas_file_name, cas_b64_bytes, OLIST_URL, OLIST_TOKEN)
            return True

        # ========================================================
        # 🏁 阶段一：全力保障天翼主盘 (极速串行，不受其他盘干扰)
        # ========================================================
        pool_push_queue = []

        def enqueue_pool_cas(cas_path, remux_flag, ep_val):
            if not is_push_pool or not os.path.isfile(cas_path):
                return
            try:
                with open(cas_path, "r", encoding="utf-8", errors="ignore") as fc:
                    raw_b64 = "".join(fc.read().strip().split())
                if not raw_b64:
                    return
                pool_push_queue.append({
                    "base64": raw_b64,
                    "filename": os.path.basename(cas_path),
                    "is_remux": bool(remux_flag),
                    "title": pure_drama_name,
                    "year": year,
                    "media_type": "movie" if is_movie else "tv",
                    "season": folder_season if not is_movie else None,
                    "episode": ep_val if not is_movie else None,
                })
            except Exception:
                pass

        if not is_only_139:
            await notify_steward_log(f"📦 [主盘交接启动] 共 {len(video_tasks)} 个视频，优先全力送入天翼...")

            for actual_video_path, raw_video_name in video_tasks:
                actual_video_name = sanitize_upload_filename(raw_video_name, is_movie=is_movie, target_season=effective_season_override, strip_group=is_strip_group, custom_title=custom_drama_name, force_rename=is_force_rename)
                if actual_video_name != raw_video_name.replace("'", ""):
                    await notify_steward_log(f"✏️ [文件名规范] `{raw_video_name}` ➔ `{actual_video_name}`")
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
                
                if os.path.exists(final_cas_path) and os.path.getsize(final_cas_path) > 0:
                    await notify_steward_log(f"⏭️ [天翼跳过] 侦测到本地已存在镜像 `{cas_file_name}`，执行跳过处理。")
                    await trigger_189_local_script(final_cas_path) 
                    enqueue_pool_cas(final_cas_path, is_wash_189, ep_num)
                    continue

                # 🌙 开传当前集前核验闲时窗口（超时主动解锁让道，醒来重抢锁并刷新通道）
                await ensure_idle_window_and_lock("-189")
                if os.path.exists(final_cas_path) and os.path.getsize(final_cas_path) > 0:
                    await trigger_189_local_script(final_cas_path)
                    enqueue_pool_cas(final_cas_path, is_wash_189, ep_num)
                    continue

                target_dir = f"{current_mount}/{rel_sub_dir}"
                target_full = f"{target_dir}/{actual_video_name}".replace("//", "/")
                cas_target_full = f"{target_full}.cas"

                # 🔄 每集开传前向主服务器热拉取一次最新开关与卡槽凭证（后台切换或凭证更新下一集立即生效）
                await sync_steward_config()

                put_url = f"{OLIST_URL}/api/fs/put"
                full_md5_189, slice_md5_189, cas_b64_bytes_189 = None, None, None
                if is_wash_189:
                    junk_data = ''.join(random.choices(string.ascii_letters + string.digits, k=16)).encode('utf-8')
                    target_total_bytes = total_bytes + len(junk_data)
                    headers = {
                        "Authorization": OLIST_TOKEN,
                        "File-Path": quote(target_full),
                        "Content-Length": str(target_total_bytes), 
                        "Content-Type": "application/octet-stream"
                    }
                    await notify_steward_log(f"🕵️ [洗码触发-189] 正在对 `{actual_video_name}` 注入随机特征码（关闭探测），伪装发往天翼云端...")
                else:
                    junk_data = b''
                    target_total_bytes = total_bytes
                    try:
                        full_md5_189, slice_md5_189, cas_b64_bytes_189 = await asyncio.get_running_loop().run_in_executor(
                            None, calc_189_cas_info, actual_video_path, actual_video_name, b""
                        )
                    except Exception as hash_e:
                        all_189_cas_ok = False
                        await notify_steward_log(f"❌ [哈希计算失败] `{actual_video_name}` 读取异常 ({type(hash_e).__name__}: {hash_e})，跳过本集！", level="ERROR")
                        continue
                    probe_ok, probe_blacklisted, probe_err = await probe_189_exists(full_md5_189, slice_md5_189, total_bytes, actual_video_name)
                    if probe_ok:
                        await notify_steward_log(f"⚡ [189无痕秒传命中] 云端已有原文件且无黑名单，跳过视频上传（0流量/无残留），直接双端写出CAS: `{actual_video_name}`")
                        os.makedirs(local_cas_dir, exist_ok=True)
                        pref_slot = SLOT_189_PRIORITY[0] if SLOT_189_PRIORITY else None
                        cas_ok = await write_189_cas_native_or_fallback(pref_slot, rel_sub_dir, cas_target_full, final_cas_path, sub_path, cas_file_name, cas_b64_bytes_189)
                        if not cas_ok:
                            all_189_cas_ok = False
                        success_msg = f"<b>{actual_video_name}</b><br>189 无痕秒传探测命中（已通过黑名单校验），已零流量直出双端 CAS！"
                        bg_tasks.append(asyncio.create_task(send_push_notification("✅ PT免传秒入库", success_msg)))
                        await trigger_189_local_script(final_cas_path)
                        enqueue_pool_cas(final_cas_path, False, ep_num)
                        continue
                    elif probe_blacklisted:
                        junk_data = ''.join(random.choices(string.ascii_letters + string.digits, k=16)).encode('utf-8')
                        target_total_bytes = total_bytes + len(junk_data)
                        await notify_steward_log(f"🛡️ [黑名单自动洗码-189] 探测命中天翼版权黑名单，已自动为 `{actual_video_name}` 注入随机特征码并转入洗码上传...", level="WARNING")
                        try:
                            full_md5_189, slice_md5_189, cas_b64_bytes_189 = await asyncio.get_running_loop().run_in_executor(
                                None, calc_189_cas_info, actual_video_path, actual_video_name, junk_data
                            )
                        except Exception as hash_e:
                            all_189_cas_ok = False
                            await notify_steward_log(f"❌ [洗码哈希失败] `{actual_video_name}` 读取异常 ({type(hash_e).__name__}: {hash_e})，跳过本集！", level="ERROR")
                            continue
                    else:
                        if probe_err:
                            await notify_steward_log(f"⚠️ [189探测跳过] 探测接口未返回命中 ({probe_err})，自动回退完整上传: `{actual_video_name}`", level="WARNING")
                        else:
                            await notify_steward_log(f"🚚 [189探测未命中] 天翼全网暂无此原文件，转入常规完整上传: `{actual_video_name}` ➔ {current_mount}")
                    headers = {
                        "Authorization": OLIST_TOKEN,
                        "File-Path": quote(target_full),
                        "Content-Length": str(target_total_bytes), 
                        "Content-Type": "application/octet-stream"
                    }

                # 🚀 优先走 189 原生直传（若后台/标签设置为 native 且已拿到主服务器卡槽）
                if effective_189_mode == "native" and steward_slots_map:
                    if not full_md5_189:
                        try:
                            full_md5_189, slice_md5_189, cas_b64_bytes_189 = await asyncio.get_running_loop().run_in_executor(
                                None, calc_189_cas_info, actual_video_path, actual_video_name, junk_data
                            )
                        except Exception as hash_e:
                            all_189_cas_ok = False
                            await notify_steward_log(f"❌ [洗码哈希失败] `{actual_video_name}` 读取异常 ({type(hash_e).__name__}: {hash_e})，跳过本集！", level="ERROR")
                            continue
                    nat_ok, nat_rapid, nat_desc, nat_err, nat_slot, nat_err_kind = await upload_189_native_with_failover(
                        actual_video_path, actual_video_name, full_md5_189, slice_md5_189, target_total_bytes, junk_data
                    )
                    # 🔍 若遇到 SliceMd5/FileMd5 校验不匹配：立刻重算一次 MD5（绝不盲切其他卡槽）
                    if not nat_ok and nat_err_kind == "md5_mismatch":
                        try:
                            new_raw_size = os.path.getsize(actual_video_path)
                            new_total_bytes = new_raw_size + len(junk_data)
                            new_full_md5, new_slice_md5, new_cas_b64 = await asyncio.get_running_loop().run_in_executor(
                                None, calc_189_cas_info, actual_video_path, actual_video_name, junk_data
                            )
                        except Exception as rehash_e:
                            all_189_cas_ok = False
                            await notify_steward_log(f"❌ [MD5重算失败] `{actual_video_name}` 读取异常 ({type(rehash_e).__name__}: {rehash_e})，跳过本集！", level="ERROR")
                            continue
                        if (new_full_md5 != full_md5_189) or (new_slice_md5 != slice_md5_189) or (new_total_bytes != target_total_bytes):
                            await notify_steward_log(f"🔄 [MD5重算更新] 检测到 `{actual_video_name}` 哈希/体积已变化（落盘刷写完成），使用最新 MD5 原生重试 1 次...", level="WARNING")
                            full_md5_189, slice_md5_189, cas_b64_bytes_189 = new_full_md5, new_slice_md5, new_cas_b64
                            target_total_bytes = new_total_bytes
                            headers["Content-Length"] = str(target_total_bytes)
                            nat_ok, nat_rapid, nat_desc, nat_err, nat_slot, nat_err_kind = await upload_189_native_with_failover(
                                actual_video_path, actual_video_name, full_md5_189, slice_md5_189, target_total_bytes, junk_data
                            )
                        else:
                            await notify_steward_log(f"🔀 [MD5未变化·直切5244] 重算 MD5 与原值完全一致，跳过无意义原生重试，直接转交 OpenList 5244！", level="WARNING")

                    if nat_ok:
                        os.makedirs(local_cas_dir, exist_ok=True)
                        cas_ok = await write_189_cas_native_or_fallback(nat_slot, rel_sub_dir, cas_target_full, final_cas_path, sub_path, cas_file_name, cas_b64_bytes_189)
                        if not cas_ok:
                            all_189_cas_ok = False
                        mode_txt = "秒传命中(0流量)" if nat_rapid else f"{effective_189_threads}线程原生直传"
                        success_msg = f"<b>{actual_video_name}</b><br>189 {nat_desc} {mode_txt}成功，已双端写出 CAS！"
                        bg_tasks.append(asyncio.create_task(send_push_notification("✅ PT入库成功(189原生)", success_msg)))
                        await trigger_189_local_script(final_cas_path)
                        enqueue_pool_cas(final_cas_path, bool(junk_data), ep_num)
                        continue
                    elif nat_err_kind == "local_io":
                        all_189_cas_ok = False
                        await notify_steward_log(f"❌ [本地文件不可读·跳过] `{actual_video_name}` 无法读取 ({nat_err[:120]})，不再盲走 5244，已保留记录供排查。", level="ERROR")
                        continue
                    else:
                        if effective_189_fallback:
                            await notify_steward_log(f"⚠️ [189原生兜底] 原生通道未通过 ({nat_err[:100]})，自动回退 OpenList 5244 上传...", level="WARNING")
                        else:
                            all_189_cas_ok = False
                            err_msg = f"<b>{actual_video_name}</b><br>189 原生直传失败（已关闭 5244 回退）: {nat_err[:120]}"
                            await notify_steward_log(f"❌ [189原生失败] {err_msg}", level="ERROR")
                            bg_tasks.append(asyncio.create_task(send_push_notification("🚨 PT入库失败(189原生)", err_msg)))
                            continue
                elif effective_189_mode == "native" and not steward_slots_map:
                    err_hint = f" ({steward_fetch_err})" if steward_fetch_err else ""
                    await notify_steward_log(f"⚠️ [189原生降级] 未能从主服务器获取卡槽凭证{err_hint}，自动回退 OpenList 5244 上传: `{actual_video_name}`", level="WARNING")

                max_upload_retries = 4
                retry_waits_189 = [120, 300, 480]
                upload_success = False
                attempt = 0
                temp_mount_index = current_mount_index
                last_failed_dir = None

                async def try_heal_189_fake_fail(check_dir, wait_schedule, reason_tag):
                    nonlocal full_md5_189, slice_md5_189, cas_b64_bytes_189, all_189_cas_ok
                    if not full_md5_189:
                        try:
                            full_md5_189, slice_md5_189, cas_b64_bytes_189 = await asyncio.get_running_loop().run_in_executor(
                                None, calc_189_cas_info, actual_video_path, actual_video_name, junk_data
                            )
                        except Exception:
                            return False
                    for idx, wait_s in enumerate(wait_schedule):
                        if wait_s > 0:
                            await asyncio.sleep(wait_s)
                        heal_ok, _, _ = await probe_189_exists(full_md5_189, slice_md5_189, target_total_bytes, actual_video_name)
                        if heal_ok:
                            await notify_steward_log(f"🩹 [假失败自愈] {reason_tag}探测确认 `{actual_video_name}` 已实际落盘天翼全网池（第 {idx + 1} 次复检命中）！免重传，直接双端写出 CAS 并清理残留实体文件...")
                            os.makedirs(local_cas_dir, exist_ok=True)
                            heal_cas_target = f"{check_dir}/{actual_video_name}.cas".replace("//", "/")
                            cas_ok = await ensure_189_cas_dual_write(heal_cas_target, final_cas_path, sub_path, cas_file_name, cas_b64_bytes_189, OLIST_URL, OLIST_TOKEN)
                            if not cas_ok:
                                all_189_cas_ok = False
                            await remove_openlist_file(OLIST_URL, OLIST_TOKEN, check_dir, actual_video_name)
                            success_msg = f"<b>{actual_video_name}</b><br>天翼假失败自愈成功（{reason_tag}），免重传直接写出双端 CAS！"
                            bg_tasks.append(asyncio.create_task(send_push_notification("✅ PT入库成功(假失败自愈)", success_msg)))
                            await trigger_189_local_script(final_cas_path)
                            enqueue_pool_cas(final_cas_path, bool(junk_data), ep_num)
                            return True
                    return False
                
                while attempt < max_upload_retries:
                    if attempt > 0 and is_idle_mode:
                        await ensure_idle_window_and_lock("-189")
                        temp_mount_index = current_mount_index
                        active_mount = CLOUD_MOUNTS[temp_mount_index]
                        target_dir = f"{active_mount}/{rel_sub_dir}"
                        target_full = f"{target_dir}/{actual_video_name}".replace("//", "/")
                        cas_target_full = f"{target_full}.cas"
                        headers["File-Path"] = quote(target_full)

                    if os.path.exists(final_cas_path) and os.path.getsize(final_cas_path) > 0:
                        upload_success = True
                        break

                    if not os.path.exists(actual_video_path):
                        await notify_steward_log(f"❌ [本地文件缺失·熔断] `{actual_video_name}` 在磁盘已不存在，立即停止重试并释放上传通道！", level="ERROR")
                        break

                    if attempt > 0 and last_failed_dir:
                        if await try_heal_189_fake_fail(last_failed_dir, [0], "休眠醒来复检"):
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
                                        if junk_data:
                                            yield junk_data
                                        break
                                    
                                    if time.time() - last_touch > 600:
                                        last_touch = time.time()
                                        try:
                                            if os.path.exists(global_lock_path):
                                                os.utime(global_lock_path, None)
                                        except: pass
                                    
                                    yield chunk

                            async with httpx.AsyncClient(timeout=httpx.Timeout(connect=10.0, read=600.0, write=300.0, pool=None), trust_env=False, proxy=None) as client:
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
                            if cas_ok:
                                enqueue_pool_cas(final_cas_path, bool(junk_data), ep_num)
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
                                        temp_mount_index = current_mount_index
                                        target_dir = f"{current_mount}/{rel_sub_dir}"
                                        target_full = f"{target_dir}/{actual_video_name}".replace("//", "/")
                                        cas_target_full = f"{target_full}.cas"
                                        headers["File-Path"] = quote(target_full)
                                        attempt = 0
                                        continue
                                    await notify_steward_log(f"💀 [彻底断粮] 矩阵内所有 {len(CLOUD_MOUNTS)} 个通道今日额度全灭！进入强制休眠...", level="ERROR")
                                    break 
                                    
                                current_mount = CLOUD_MOUNTS[current_mount_index]
                                temp_mount_index = current_mount_index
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

                            err_str = str(err_json)
                            await notify_steward_log(f"⚠️ [天翼遭拒] `{actual_video_name}` 第 {attempt+1} 次失败: {err_json}", level="WARNING")

                            is_fake_fail_suspect = any(k in err_str for k in ("NoSuchUpload", "inner service error", "S3ClientException", "timed out", "context deadline exceeded"))
                            if is_fake_fail_suspect:
                                last_failed_dir = target_dir
                                if await try_heal_189_fake_fail(target_dir, [10, 15, 20], f"第 {attempt + 1} 次报错后"):
                                    upload_success = True
                                    break

                            if is_fake_fail_suspect and len(CLOUD_MOUNTS) > 1 and attempt < max_upload_retries - 1:
                                temp_mount_index = (temp_mount_index + 1) % len(CLOUD_MOUNTS)
                                next_mount = CLOUD_MOUNTS[temp_mount_index]
                                target_dir = f"{next_mount}/{rel_sub_dir}"
                                target_full = f"{target_dir}/{actual_video_name}".replace("//", "/")
                                cas_target_full = f"{target_full}.cas"
                                headers["File-Path"] = quote(target_full)
                                await notify_steward_log(f"🔄 [异常换道] 检测到分片会话失效，本集临时切换至备用通道 `{next_mount}` 重试（不影响主通道额度状态）...", level="INFO")
                            
                    except Exception as e:
                        if _classify_189_error(e) == "local_io":
                            await notify_steward_log(f"❌ [本地文件缺失/不可读·熔断] `{actual_video_name}` ({e})，立即中止重试并释放上传通道！", level="ERROR")
                            break
                        await notify_steward_log(f"⚠️ [网络异常] `{actual_video_name}` 第 {attempt+1} 次崩溃: {e}", level="WARNING")
                        if any(k in str(e).lower() for k in ("timed out", "timeout", "deadline", "read")):
                            try:
                                last_failed_dir = target_dir
                                if await try_heal_189_fake_fail(target_dir, [10, 15, 20], f"第 {attempt + 1} 次超时后"):
                                    upload_success = True
                                    break
                            except Exception:
                                pass
                        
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
            if is_push_pool and pool_push_queue:
                await notify_steward_log(f"📡 [片池上报] 命中 `进池` 标签，正在将 {len(pool_push_queue)} 条 189 CAS 发往主服 5000 统一入池...")
                await push_pool_to_steward(pool_push_queue)


        # ========================================================
        # 🏁 阶段二：移动备盘 (As-Task 后台任务队列流)
        # ========================================================
        if is_double_upload or is_only_139:
            if not OLIST_139_TOKEN and not (effective_139_mode == "native" and direct_139_uploader.is_configured()):
                await notify_steward_log(f"❌ [配置错误] 未配置 139 原生凭证且未填写 OLIST_139_TOKEN，无法启动 139 上传逻辑！", level="ERROR")
                return
                
            await notify_steward_log(f"🚀 [备盘战术启动] 启动 139 备盘入库队列 (当前模式: {'原生直传' if effective_139_mode == 'native' else 'OpenList 5255'})...")

            async def process_139_episode(video_path, video_name):
                video_name = sanitize_upload_filename(video_name, is_movie=is_movie, target_season=effective_season_override, strip_group=is_strip_group, custom_title=custom_drama_name, force_rename=is_force_rename)
                m_target_dir = f"{MOBILE_MOUNT_ROOT}/{category}/{folder_name}" if is_movie else f"{MOBILE_MOUNT_ROOT}/{category}/{folder_name}/Season {folder_season}"
                m_target_full = f"{m_target_dir}/{video_name}".replace("//", "/")
                cas_file_name = f"{video_name}.cas"
                m_sub_path = m_target_dir.replace(MOBILE_MOUNT_ROOT, "", 1).lstrip("/")
                m_local_cas_dir = f"{MOBILE_STAGING_BASE_DIR}/{m_sub_path}".replace("//", "/")
                m_final_cas_path = os.path.join(m_local_cas_dir, cas_file_name)

                if os.path.exists(m_final_cas_path) and os.path.getsize(m_final_cas_path) > 0:
                    await notify_steward_log(f"⏭️ [移动跳过] 侦测到已存在镜像 `{cas_file_name}`。")
                    await trigger_strm_sync("139", m_target_dir)
                    return True

                if not os.path.exists(video_path):
                    await notify_steward_log(f"❌ [139文件缺失·跳过] 本地视频不存在: `{video_path}`", level="ERROR")
                    return False
                try:
                    total_bytes = os.path.getsize(video_path)
                except OSError as sz_e:
                    await notify_steward_log(f"❌ [139本地文件不可读·熔断] `{video_name}` 无法读取 ({sz_e})，不回退 5255、不休眠重试！", level="ERROR")
                    return False
                if total_bytes < 1024 * 1024:
                    await notify_steward_log(f"⚠️ [空壳拦截-139] `{video_name}` 体积极度异常 ({total_bytes} bytes)，跳过上传！", level="WARNING")
                    return False

                retry_count = 0
                cached_sha256_139 = None
                skip_native_139 = False

                while True:
                    await ensure_idle_window_and_lock("-139")
                    if os.path.exists(m_final_cas_path) and os.path.getsize(m_final_cas_path) > 0:
                        return True

                    try:
                        await sync_steward_config()
                        if not skip_native_139 and effective_139_mode == "native" and direct_139_uploader.is_configured():
                            junk_data_139 = ''.join(random.choices(string.ascii_letters + string.digits, k=16)).encode('utf-8') if is_wash_139 else b""
                            nat_139_ok = False
                            is_rapid_139, sha256_139, cas_b64_139, used_139_slot = False, "", b"", None

                            async def _run_139_native_failover(pre_sha=None, pre_sz=None):
                                """139 双号容灾调度：SHA256 只算一次，按本机/主服顺序轮询卡槽，满额或异常无缝切另一号"""
                                nonlocal cached_sha256_139
                                if pre_sha:
                                    eff_sha, eff_sz = pre_sha.lower(), pre_sz
                                else:
                                    def _calc_139_sha_and_size():
                                        try:
                                            rsz = os.path.getsize(video_path)
                                            hs = hashlib.sha256()
                                            with open(video_path, "rb") as f_s:
                                                while True:
                                                    bf = f_s.read(4 * 1024 * 1024)
                                                    if not bf:
                                                        break
                                                    hs.update(bf)
                                            if junk_data_139:
                                                hs.update(junk_data_139)
                                            return hs.hexdigest().lower(), rsz
                                        except OSError as io_e:
                                            raise Direct139Error("local_io", f"计算139 SHA256读取失败({video_path}): {io_e}")
                                    eff_sha, eff_sz = await asyncio.get_running_loop().run_in_executor(None, _calc_139_sha_and_size)
                                    if not junk_data_139:
                                        cached_sha256_139 = eff_sha

                                slot_order = direct_139_uploader.get_ordered_slot_nums()
                                if not slot_order:
                                    slot_order = [None]
                                ex_139 = direct_139_uploader._load_quota_state()
                                last_139_err = None

                                for s_idx, s_num in enumerate(slot_order):
                                    if s_num in ex_139:
                                        continue
                                    s_label = f"卡槽{s_num}" if s_num else "本机配置"
                                    if is_wash_139:
                                        await notify_steward_log(f"🕵️ [139原生直传/洗码] {s_label} 正在对 `{video_name}` 注入随机码并启动 {YUN139_UPLOAD_THREADS} 线程满速直传...")
                                    else:
                                        await notify_steward_log(f"🚀 [139原生直传] {s_label} 正在对 `{video_name}` 进行秒传检测 / {YUN139_UPLOAD_THREADS} 线程满速直传...")
                                    try:
                                        r_rap, r_sha, _, r_cas = await asyncio.get_running_loop().run_in_executor(
                                            None, direct_139_uploader.upload_and_get_cas,
                                            video_path, video_name, junk_data_139, eff_sha, eff_sz, s_num
                                        )
                                        return r_rap, r_sha, r_cas, s_num
                                    except Direct139Error as slot_e:
                                        last_139_err = slot_e
                                        if slot_e.kind in ("local_io", "hash_mismatch"):
                                            raise
                                        if slot_e.kind == "quota" and s_num:
                                            direct_139_uploader._mark_quota_exhausted(s_num)
                                            ex_139.add(s_num)
                                            if s_idx < len(slot_order) - 1:
                                                await notify_steward_log(f"🚨 [容量/额度熔断-139原生] {s_label} 今日容量或额度异常 ({str(slot_e)[:80]})，无缝切换下一个 139 卡槽！", level="WARNING")
                                                continue
                                        elif s_idx < len(slot_order) - 1:
                                            await notify_steward_log(f"🔀 [139原生滑点切换] {s_label} 报错 ({str(slot_e)[:90]})，自动切换至下一个 139 卡槽重试...", level="WARNING")
                                            continue
                                        raise
                                    except Exception as slot_e:
                                        last_139_err = Direct139Error(_classify_139_error(slot_e), str(slot_e))
                                        if last_139_err.kind == "local_io":
                                            raise last_139_err
                                        if s_idx < len(slot_order) - 1:
                                            await notify_steward_log(f"🔀 [139原生滑点切换] {s_label} 报错 ({str(slot_e)[:90]})，自动切换至下一个 139 卡槽重试...", level="WARNING")
                                            continue
                                        raise last_139_err
                                raise last_139_err or Direct139Error("quota", "所有可用 139 原生卡槽今日容量/额度已耗尽")

                            try:
                                is_rapid_139, sha256_139, cas_b64_139, used_139_slot = await _run_139_native_failover()
                                nat_139_ok = True
                            except Direct139Error as nat139_e:
                                if nat139_e.kind == "local_io":
                                    await notify_steward_log(f"❌ [139本地文件不可读·熔断] `{video_name}` 读盘失败 ({str(nat139_e)[:120]})，绝不回退 5255、不休眠空等！", level="ERROR")
                                    return False
                                elif nat139_e.kind == "hash_mismatch":
                                    # 校验不匹配：重算一次 SHA256；若文件刚落盘有变化则原生重试 1 次，否则直接切 5255
                                    try:
                                        re_raw_size = os.path.getsize(video_path)
                                        re_sha = await asyncio.get_running_loop().run_in_executor(None, calc_file_hash, video_path, "sha256")
                                    except OSError as re_io:
                                        await notify_steward_log(f"❌ [139重算哈希失败·熔断] `{video_name}` 无法读取 ({re_io})，停止重试！", level="ERROR")
                                        return False
                                    if re_raw_size != total_bytes or (cached_sha256_139 and re_sha != cached_sha256_139):
                                        total_bytes = re_raw_size
                                        cached_sha256_139 = re_sha
                                        await notify_steward_log(f"🔄 [139哈希重算更新] 检测到 `{video_name}` 体积/哈希已刷新，使用最新 SHA256 原生重试 1 次...", level="WARNING")
                                        try:
                                            is_rapid_139, sha256_139, cas_b64_139, used_139_slot = await _run_139_native_failover()
                                            nat_139_ok = True
                                        except Direct139Error as nat139_e2:
                                            if nat139_e2.kind == "local_io":
                                                await notify_steward_log(f"❌ [139本地文件不可读·熔断] `{video_name}` 读盘失败 ({str(nat139_e2)[:120]})，停止重试！", level="ERROR")
                                                return False
                                            skip_native_139 = True
                                            if effective_139_fallback and OLIST_139_TOKEN:
                                                await notify_steward_log(f"🔀 [139原生二次失败·直切5255] ({str(nat139_e2)[:100]})，转交 OpenList 5255 队列...", level="WARNING")
                                            else:
                                                await notify_steward_log(f"❌ [139原生失败] `{video_name}` (已关闭/未配5255回退): {str(nat139_e2)[:120]}", level="ERROR")
                                                return False
                                    else:
                                        skip_native_139 = True
                                        if effective_139_fallback and OLIST_139_TOKEN:
                                            await notify_steward_log(f"🔀 [139校验未变·直切5255] 原生报校验不匹配且本地文件未变，跳过原生重试，直切 OpenList 5255！", level="WARNING")
                                        else:
                                            await notify_steward_log(f"❌ [139原生校验失败] `{video_name}`: {str(nat139_e)[:120]}", level="ERROR")
                                            return False
                                elif nat139_e.kind in ("auth", "quota"):
                                    skip_native_139 = True
                                    if effective_139_fallback and OLIST_139_TOKEN:
                                        await notify_steward_log(f"⚠️ [139原生凭证/容量异常·切5255] ({str(nat139_e)[:100]})，不再重试原生，回退 OpenList 5255...", level="WARNING")
                                    else:
                                        await notify_steward_log(f"❌ [139原生中止] 凭证或容量异常且未开启/未配置 5255 回退: {str(nat139_e)[:120]}", level="ERROR")
                                        return False
                                else:
                                    if effective_139_fallback and OLIST_139_TOKEN:
                                        await notify_steward_log(f"⚠️ [139原生回退] 原生直传报错 ({str(nat139_e)[:100]})，自动回退 OpenList 5255 队列...", level="WARNING")
                                    else:
                                        raise nat139_e
                            except Exception as nat139_e:
                                err_k = _classify_139_error(nat139_e)
                                if err_k == "local_io":
                                    await notify_steward_log(f"❌ [139本地文件不可读·熔断] `{video_name}` ({str(nat139_e)[:120]})，绝不回退 5255、不休眠重试！", level="ERROR")
                                    return False
                                if effective_139_fallback and OLIST_139_TOKEN:
                                    await notify_steward_log(f"⚠️ [139原生回退] 原生直传报错 ({str(nat139_e)[:100]})，自动回退 OpenList 5255 队列...", level="WARNING")
                                else:
                                    raise nat139_e

                            if nat_139_ok:
                                # 本地 .cas 落盘与云端归档独立保护：绝不因本地写盘失败去重传整部视频
                                try:
                                    os.makedirs(m_local_cas_dir, exist_ok=True)
                                    tmp_139_cas = f"{m_final_cas_path}.{os.getpid()}.tmp"
                                    with open(tmp_139_cas, "wb") as fc:
                                        fc.write(cas_b64_139)
                                    os.replace(tmp_139_cas, m_final_cas_path)
                                except Exception as cas_io_e:
                                    await notify_steward_log(f"❌ [139本地CAS落盘失败] `{m_final_cas_path}` 写入失败 ({type(cas_io_e).__name__}: {cas_io_e})，不再重复上传视频！", level="ERROR")
                                    return False

                                # 优先用本次上传卡槽原生归档 .cas；若该卡槽未配归档目录或失败，自动借另一 139 卡槽归档
                                cas_139_cloud_ok = False
                                cas_candidates = []
                                if used_139_slot is not None:
                                    cas_candidates.append(used_139_slot)
                                for s_opt in direct_139_uploader.get_ordered_slot_nums():
                                    if s_opt not in cas_candidates:
                                        cas_candidates.append(s_opt)
                                if not cas_candidates:
                                    cas_candidates = [None]

                                ex_139_cas = direct_139_uploader._load_quota_state()
                                has_any_cas_folder = False
                                for cas_s in cas_candidates:
                                    if cas_s in ex_139_cas:
                                        continue
                                    cas_root_id = direct_139_uploader.get_cas_folder_id_for_slot(cas_s)
                                    if not cas_root_id:
                                        continue
                                    has_any_cas_folder = True
                                    try:
                                        await asyncio.get_running_loop().run_in_executor(
                                            None,
                                            direct_139_uploader.upload_small_bytes,
                                            cas_root_id, m_sub_path, cas_file_name, cas_b64_139, cas_s
                                        )
                                        cas_139_cloud_ok = True
                                        cas_s_txt = f"卡槽{cas_s}" if cas_s else "139云端"
                                        await notify_steward_log(f"🔗 [CAS原生双端就绪-139] 本地落盘 + {cas_s_txt} 原生归档: `/{m_sub_path}/{cas_file_name}`")
                                        break
                                    except Exception as c139_e:
                                        cas_s_txt = f"卡槽{cas_s}" if cas_s else "139"
                                        await notify_steward_log(f"⚠️ [CAS原生补传失败-139] {cas_s_txt} 报错: {str(c139_e)[:100]}", level="WARNING")

                                if not cas_139_cloud_ok and OLIST_139_TOKEN and (not has_any_cas_folder or effective_139_fallback):
                                    try:
                                        async with httpx.AsyncClient(timeout=20.0, trust_env=False, proxy=None) as h_cas:
                                            await h_cas.put(
                                                f"{OLIST_139_URL}/api/fs/put",
                                                content=cas_b64_139,
                                                headers={
                                                    "Authorization": OLIST_139_TOKEN,
                                                    "File-Path": quote(f"{m_target_full}.cas"),
                                                    "Content-Length": str(len(cas_b64_139)),
                                                    "Content-Type": "application/octet-stream"
                                                }
                                            )
                                    except Exception:
                                        pass

                                slot_desc_139 = f"卡槽{used_139_slot} " if used_139_slot else ""
                                mode_desc = "秒传命中(0流量)" if is_rapid_139 else f"{YUN139_UPLOAD_THREADS}线程满速直传"
                                success_msg_139 = f"<b>{video_name}</b><br>139 {slot_desc_139}原生{mode_desc}成功，已直出双端 CAS！"
                                bg_tasks.append(asyncio.create_task(send_push_notification("✅ 139备盘入库成功", success_msg_139)))
                                await trigger_strm_sync("139", m_target_dir)
                                await notify_steward_log(f"✅ [139原生完毕] {slot_desc_139}`{video_name}` ({mode_desc}) CAS 已落盘 (SHA256: {sha256_139[:8]}...)！")
                                return True

                        if not OLIST_139_TOKEN:
                            await notify_steward_log(f"❌ [139中止] 未配置 OLIST_139_TOKEN，无法走 OpenList 5255 回退！", level="ERROR")
                            return False

                        already_queued = False
                        try:
                            async with httpx.AsyncClient(timeout=10.0, trust_env=False, proxy=None) as h:
                                u_resp = await h.get(f"{OLIST_139_URL}/api/admin/task/upload/undone", headers={"Authorization": OLIST_139_TOKEN})
                                if u_resp.status_code == 200 and u_resp.json().get("code") == 200:
                                    for t in u_resp.json().get("data", []):
                                        if video_name in t.get("name", ""):
                                            already_queued = True
                                            break
                        except: pass

                        if not already_queued:
                            put_url = f"{OLIST_139_URL}/api/fs/put"
                            if is_wash_139:
                                junk_data_139 = ''.join(random.choices(string.ascii_letters + string.digits, k=16)).encode('utf-8')
                                target_total_bytes_139 = total_bytes + len(junk_data_139)
                                headers = {
                                    "Authorization": OLIST_139_TOKEN,
                                    "File-Path": quote(m_target_full),
                                    "Content-Length": str(target_total_bytes_139),
                                    "Content-Type": "application/octet-stream",
                                    "As-Task": "true"
                                }
                                await notify_steward_log(f"🕵️ [洗码触发-139] 正在对 `{video_name}` 注入随机特征码（关闭秒传），伪装提交139云端队列...")
                            else:
                                junk_data_139 = b''
                                target_total_bytes_139 = total_bytes
                                if cached_sha256_139 is None:
                                    try:
                                        cached_sha256_139 = await asyncio.get_running_loop().run_in_executor(None, calc_file_hash, video_path, "sha256")
                                    except OSError as io_e:
                                        raise Direct139Error("local_io", f"5255前置计算SHA256读盘失败: {io_e}")
                                headers = {
                                    "Authorization": OLIST_139_TOKEN,
                                    "File-Path": quote(m_target_full),
                                    "Content-Length": str(target_total_bytes_139),
                                    "Content-Type": "application/octet-stream",
                                    "As-Task": "true",
                                    "X-File-Sha256": cached_sha256_139
                                }
                                await notify_steward_log(f"🚚 [139战术/秒传模式] 正在提交 `{video_name}` 到云端上传队列 (SHA256: {cached_sha256_139[:8]}...)...")

                            last_touch_139 = time.time()
                            try:
                                f_upload = open(video_path, "rb")
                            except OSError as io_e:
                                raise Direct139Error("local_io", f"5255打开本地视频失败: {io_e}")
                            with f_upload:
                                async def file_iter_139(file_obj=f_upload):
                                    nonlocal last_touch_139
                                    chunk_size = 1024 * 1024
                                    while True:
                                        try:
                                            chunk = file_obj.read(chunk_size)
                                        except OSError as io_e:
                                            raise Direct139Error("local_io", f"5255读取本地视频失败: {io_e}")
                                        if not chunk:
                                            if is_wash_139:
                                                yield junk_data_139
                                            break
                                        if time.time() - last_touch_139 > 600:
                                            last_touch_139 = time.time()
                                            try:
                                                if os.path.exists(global_lock_path):
                                                    os.utime(global_lock_path, None)
                                            except: pass
                                        yield chunk

                                async with httpx.AsyncClient(timeout=httpx.Timeout(connect=10.0, read=600.0, write=300.0, pool=None), trust_env=False, proxy=None) as h:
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
                                async with httpx.AsyncClient(timeout=10.0, trust_env=False, proxy=None) as h:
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
                                    async with httpx.AsyncClient(timeout=10.0, trust_env=False, proxy=None) as h:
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
                            async with httpx.AsyncClient(timeout=5.0, trust_env=False, proxy=None) as h:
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

                    except Direct139Error as e139:
                        if e139.kind == "local_io":
                            await notify_steward_log(f"❌ [139本地文件不可读·熔断] `{video_name}` ({str(e139)[:120]})，停止无意义重试，保留记录供排查！", level="ERROR")
                            return False
                        retry_count += 1
                        if retry_count >= 4:
                            err_msg_139 = f"<b>{video_name}</b><br>139备盘经过 4 次尝试依旧崩溃！"
                            await notify_steward_log(f"❌ [139彻底挂起] {err_msg_139}", level="ERROR")
                            bg_tasks.append(asyncio.create_task(send_push_notification("🚨 139备盘入库彻底失败", err_msg_139)))
                            return False
                        delay = 120 if retry_count == 1 else (300 if retry_count == 2 else 480)
                        await notify_steward_log(f"⚠️ [139上传重试] `{video_name}` 报错: {str(e139)[:100]}, 等待 {delay}s ({retry_count}/3)", level="WARNING")
                        await asyncio.sleep(delay)

                    except Exception as e:
                        if _classify_139_error(e) == "local_io":
                            await notify_steward_log(f"❌ [139本地文件不可读·熔断] `{video_name}` ({str(e)[:120]})，停止无意义重试，保留记录供排查！", level="ERROR")
                            return False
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
            if save_path != recorded_save_path:
                remove_task_history(torrent_name, save_path)
            await notify_steward_log(f"🧹 [记录核销] `{torrent_name}` 所有 CAS 均已落盘，已从待重推历史列表中清除！")
        else:
            await notify_steward_log(f"📌 [记录保留] `{torrent_name}` 存在未完成的上传或 CAS 拉取，已保留在 task_history.json 供随时重推！", level="WARNING")

    except Exception as main_err:
        main_crashed = True
        tb_last = traceback.format_exc().strip().splitlines()
        tb_brief = " | ".join(tb_last[-3:]) if tb_last else str(main_err)
        await notify_steward_log(f"💥 [任务异常中断] `{torrent_name}` 未捕获异常 ({type(main_err).__name__}: {main_err}) [{tb_brief[:220]}]", level="ERROR")
    finally:
        if bg_tasks:
            try:
                await asyncio.wait(bg_tasks, timeout=10.0)
            except: pass
        was_held = lock_held
        release_global_lock(close_fd=True)
        if was_held:
            end_desc = "当前任务异常退出，已释放通道供下一个任务进入！" if main_crashed else "当前任务执行完毕，释放通道供下一个任务进入！"
            await notify_steward_log(f"🔓 [排队释放] {end_desc}")

if __name__ == "__main__":
    asyncio.run(main())
```
