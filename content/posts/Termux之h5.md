---

title: "Termux之h5"

author: "xxsky"

type: "posts"

date: 2026-11-22T16:51:52+08:00

subtitle: ""

image: ""

tags:
  - 技术
  - 学习

---

pt站做成h5,然后推送与订阅

<!--more-->

1.安装 lxml 进一步榨干解析速度
```
pkg install python-lxml
```

2.h5pt.py

```
# -*- coding: utf-8 -*-
from flask import Flask, render_template_string, Response, request, jsonify, redirect
import requests
from requests.adapters import HTTPAdapter
from collections import OrderedDict
from bs4 import BeautifulSoup
try:
    import lxml  # noqa: F401
    BS_PARSER = 'lxml'
except Exception:
    BS_PARSER = 'html.parser'
import urllib.parse
import re
import os
import json
import datetime
import threading
from concurrent.futures import ThreadPoolExecutor
import time
import random
import uuid
import socket
import hashlib

app = Flask(__name__)

# ================= 1. 全局配置区 =================
PORT = int(os.environ.get("H5PT_PORT", 5051))
DEFAULT_SITE = "audies"

# 🎬 第一季年份查询配置（本地 Emby 直连优先，仅 api.themoviedb.org 走 mihomo 代理）
EMBY_URL = "http://127.0.0.1:8096"
EMBY_API_KEY = "751c095055f8493d8e63eb755369b9aa"
TMDB_API_KEY = "9c88e18e43543c8ff195c631aaa0d2fa"
TMDB_PROXY = "http://127.0.0.1:7890"  # 仅用于 api.themoviedb.org，其它站点与 Emby/qB 保持直连

# 🚀 四台 qBittorrent 节点配置（9 站共享）
QBT_SERVERS = {
    "177": {"name": "177 节点 (192.168.2.177)", "url": "http://192.168.2.177:8080", "username": "admin", "password": "xxsky1127"},
    "188": {"name": "188 节点 (192.168.2.188)", "url": "http://192.168.2.188:8080", "username": "admin", "password": "xxsky1127"},
    "166": {"name": "166 节点 (192.168.2.166)", "url": "http://192.168.2.166:8080", "username": "admin", "password": "xxsky1127"},
    "004": {"name": "004 节点 (192.168.2.4)",   "url": "http://192.168.2.4:8080",   "username": "admin", "password": "xxsky1127"},
}

# 🌐 九站统一配置（侧边栏按此顺序展示：观众 -> LongPT -> M-Team -> ZM -> 可乐 -> 财神 -> CarPT -> 躺平 -> 包子）
SITE_CONFIGS = {
    "audies": {
        "enabled": True,
        "name": "Audiences",
        "short_name": "观众",
        "icon": "🍿",
        "primary": "#ea580c",
        "primary_dark": "#f97316",
        "icon_bg": "#ffedd5",
        "icon_bg_dark": "#3b2618",
        "base_url": "https://audiences.me",
        "cookie": "cf_clearance=CuLYrUZrU67NP9BkZqbp9WB4bmGM1YduErX3jZcGvRxvVO3MWSsAdApeHXFpQx79IQNnKMxOiI4aTIUzKFCVcOXnbXzIsdGxGkcWblIDE4Ze-OO9ls1nS2zThbs-XkiVO7gjt70PY90hA3c8XpmOst8DY8wHn_u95yU9_ONDEOkEYQ44i9N2lWlGj7BZSS2qhhh3g-0J9YN7Bo9RujlbrJ5wtwAE9wE3SJe8y1se_uuFxSRaENp8IXnhOeLbhTSjnWcCvDgKW1tWzB7v0PfBZqgxfQbpq0X1ZuWXFZZ4Swj8KsLd48PpiCNwB9kPu1KyAyBen_WV77diEMX_azwJYmvqne8cc0O7ekimvaJiOMzE5XKbH2rPt2P2VgNC9_qWhhAJXbzhgeMH8Dr3g-3_sXEkKa7AiSAy-47BjWU9LL0sbJEulZSh_qPb0Z7QWI1cZ3cW_a-exA-2IZq8RFaVn5YXz_0EdxH3ugh1pDT7Bje7Oq0-8W2YjtZsRGT3t1lsFzaRH9sS-YrVtJ-sCb4QaeBWtDBfsarECE8EEpnghOITNIz9c0JQGPzS-20ycLeEPPDVUY_-YTNSJ9ZKqoIHAEL_WyGTyjKcO9EkqWG4l8l7b6ZyDq8vBFGfrhk1g8pAeMKXCytnGnBbf1heDA1_a2Wij5Pfo6eRxHA3rtAKfl4tvhqMPLlOMBS3Dd2r8yWOaI-Y_Pd3xOVXaNri1xY6co30lw1sK-o0HMrJop-2CdeORvoY9wc32Y9xkdiiMGBGa86FIGlW5UzgHng0W_RQeQTSVNHYM0pUiUgcT5hQt58GLG-iszBctVG_JVbiwVSc3FpumA64WotaVxKua_uNg2gPISmUD-d_MjNNO-Yfr-mJy90FLAN80lyDo40lmwHAOoX2HGQAW2l9txYusUR4n0BykpQJJjpWvVRMfBAw1nzCJn6DqfI7C5sWHfSvUU5m5pkk8eN9pmvJ8se2n4_b5luXJHXxGV5Ecb_GLZ7J8yHCAROhJuNtn0vAO5CLiXut-zm_onlcioK8q8_hbOsN15yASyl_2kTHN7HhWs9DSDUooZp5B-kDX1e1k2SwC4FethbrbSVCmgH8qY3-uy5yzGN6h9g3gSrterI6BYm-jdn4U02LVa7TfTNSURLzi7vQTPH62dmrTVrAZHZTg7x1IHa4OBiwWqswqCl6mZoBOml-wi8GsG8s3psTElZlT9bMEMMjg1XrfKK_B3GK3LrDDZQhBGmeEYbHTw_qC4ZjeSSOW6WTmwlHb-bdZKFuEbVEJ7vawwOaB7Wp3rcktBJN3FT4TLZSPPbqDdp7AhVOUcVmFKpV_r_qmYwwMG3na5IQCnOYedLjjR1dWq9CxYVlJ00Dj36jMJb789BoJdR6aLL76LfoQOCuf86qqKcGs6Rp_fben8jHWBO1Ehb8-H0m4-8xe7tGTlwF4_UUAe_lKFRJR8ysLsE; c_secure_uid=MzM5ODY%3D; c_secure_pass=b836c4f5cf5c238991b221eae7f1eb65; c_secure_ssl=eWVhaA%3D%3D; c_secure_tracker_ssl=eWVhaA%3D%3D; c_secure_login=bm9wZQ%3D%3D; c_secure_sid=91b374aa1bae01be58cc897dab952b86e838c6f36b4fe8ac8d6d0e7957667d3f",
        "rss_url": "https://audiences.me/torrentrss.php?rows=50&cat401=1&cat402=1&cat403=1&cat406=1&cat408=1&icat=1&ismalldescr=1&isize=1&iuplder=1&itags=1&torrent_type=1&linktype=dl&rsskey=6cbe5f3de9ae70029b79321b65f88e55",
        "proxy": "",
        "default_tab": "recent",
        "nav_tabs": [("recent", "⚡ 最新发布"), ("default", "📌 默认列表 (含置顶)")],
        "supports_signin": False,
        "supports_lottery": False,
        "supports_free_filter": False,
        "use_detail_page": True,
        "categories": [
            ("all", "综合"), ("official", "官组"), ("movie", "电影"), ("tv", "剧集"),
            ("anime", "动画"), ("variety", "综艺"), ("doc", "纪录片"),
            ("music", "音乐"), ("ebook", "电子书"), ("audio", "有声书")
        ],
        "search_placeholder": "搜标题 / 豆瓣 / IMDb...",
    },
    "long": {
        "enabled": True,
        "name": "LongPT",
        "short_name": "龙站",
        "icon": "🐉",
        "primary": "#2563eb",
        "primary_dark": "#3b82f6",
        "icon_bg": "#dbeafe",
        "icon_bg_dark": "#1e3a8a",
        "base_url": "https://longpt.org",
        "cookie": "SITE_TOTAL_ID=b06a69304be7b561a043e0a5854d8e72; c_secure_pass=eyJ1c2VyX2lkIjoiMzQyODMiLCJleHBpcmVzIjoxODEzNDk1MjQyfS5lZjAyNTU4NDlkMzlkYjZhNzM4NmM5NTUzZTNlMWFjM2Q4M2VlYjE3NTUwNjI1ZjE3NjRkMzAwNjlmZTlmM2Zj; server_name_session=54eb12fe05fd05ddaaaedf7596b64a03; cf_clearance=q8.jsFZV.ZXKRO2YXJlJqX3ooETUkVOchY7OxTIoARI-1790686222-1.2.1.1-nF9k6YHJS6Ir04vlZvI5Z5RoY.vfJn3WShGqnkO_ah52LmrYTHYxYSS_SJDJOQ2x0kEqPKdPG.C5Xz8Y3aRe37Z61L_6kL_bIRI3Lc91M6CUjySriI38lUmZpwmv6tJn4WmQKvbZVaxpoS1UOD1_vCLNWHm41WdaVs5VH62iTuT9FuefQfLpCaj.SFAQuFECLU16MsYPybyIiw1QK8ZqLUFrjWCwjrtcEV_Nt1C5c1v4diyRDCqvKd3OU9xHHieZoC8DWBkPc2V98d77.xAwgXLiu2KhujJk5kvVZNp1xmHmACPquBhP9yTK_zE_2F86MEpPqzpxckFm5xM0aV_Cp4fQdDNNbEjzBESu65a6dr7zwTx4kenOTDsaImoHDWwyC9ylHDRgxw4.ANMc8hibcyG3Pj3XELHRShyyBV0q.4VlEJJNG2foaSHQgx0AGAKV",
        "rss_url": "https://longpt.org/torrentrss.php?passkey=32952e31a75f7f8e25cb90d6fb19a76c&rows=100&cat403=1&cat402=1&cat405=1&cat404=1&cat401=1&tea1=1&tea2=1&tea3=1&tea4=1&tea8=1&linktype=dl",
        "proxy": "",
        "default_tab": "official",
        "nav_tabs": [("official", "💎 官方发布"), ("recent", "⚡ 最近发布")],
        "supports_signin": True,
        "supports_lottery": True,
        "supports_free_filter": False,
        "use_detail_page": True,
        "categories": [],
        "search_placeholder": "输入关键词搜 LongPT 全站...",
    },
    "mt": {
        "enabled": True,
        "name": "M-Team",
        "short_name": "馒头",
        "icon": "🥟",
        "primary": "#d97706",
        "primary_dark": "#f59e0b",
        "icon_bg": "#fef3c7",
        "icon_bg_dark": "#451a03",
        "base_url": "https://kp.m-team.cc",
        "api_base": "https://api.m-team.cc/api",
        "api_key": "01a22bbd-ca8d-7d8b-a202-afc6d095138b",
        "rss_feeds": {
            "电视剧": "https://rss.m-team.cc/api/rss/fetch?categories=402%2C403%2C438%2C435&dl=1&pageSize=50&sign=5986f97f26acf314744e3c15e80b216d&t=1790822607&tkeys=ttitle%2Ctcat%2Ctsmalldescr%2Ctsize%2Ctuploader&uid=395226",
            "动漫": "https://rss.m-team.cc/api/rss/fetch?categories=405&dl=1&pageSize=10&sign=48d564360a994f79de6917145067302a&t=1788851581&tkeys=ttitle%2Ctcat%2Ctsmalldescr%2Ctsize%2Ctuploader&uid=395226"
        },
        "proxy": "",
        "default_tab": "list",
        "nav_tabs": [("list", "🥟 种子列表")],
        "supports_signin": False,
        "supports_lottery": False,
        "supports_free_filter": True,
        "use_detail_page": True,
        "categories": [
            ("all", "综合"), ("official", "官组"), ("tvshow", "电视"), ("anime", "动漫"),
            ("movie", "电影"), ("music", "音乐"), ("doc", "纪录片"), ("edu", "教育"), ("adult", "成人")
        ],
        "search_placeholder": "输入关键词搜馒头...",
    },
    "zm": {
        "enabled": True,
        "name": "ZmPT",
        "short_name": "织梦",
        "icon": "🌟",
        "primary": "#f59e0b",
        "primary_dark": "#fbbf24",
        "icon_bg": "#fef3c7",
        "icon_bg_dark": "#452e05",
        "base_url": "https://zmpt.cc",
        "cookie": "cf_clearance=5ZBTxMjwbWjt0CdRG0MCruVac3dFptwGijOurXms3eM-1791902735-1.2.1.1-hswQ7D0XbIKhyq8Pkpwd4.i01CwuzGwxO9BGSMvIYp9D15bgjy8yQwpD_dK_c3C5YbF0Fun7XHoCxrdkRmH.b9Z7MwJ0gbx9H6bIa89Ns4zVXmGX_PohPE2a5etU3eEvuHFY9551hnEuJU0x7sC1.rGjWjuz9vodqJMkFYgWhKf2TW_tM9jjV.dStjka3EJ0iJpw40lyKyOf.e4HN.MUbquV5yEaQk6mN5wdooTneHscUignAhTsNSk4bqWf6_Lby6ahljaxbT6Z1I_dFesFlmIEFBQiJgJZfTfF1uhpx0bGkOzd_2fAvXm_uwADLvFYkZF93Up6ruQfuJRElE3eTaSJvlG644odsDRVsjmfQcdVTN_gkOb83m7jLPfJDWSx8sYv9HYkloeXsBTJAJfUFuTMDxgOpFZutH3XqkKffjpR8Nm5cdhc7y9lJkGhockX7I29vCJH41BhepoZVhh5Ddoupx_xxMQ.xsI.FrF5ZQZM9FAZJ09v.K2qkKonJl7ctshh3lAW_ipLIk.vcL2WKA; c_secure_pass=eyJ1c2VyX2lkIjoyNTQ4MSwiZXhwaXJlcyI6MTgyMzQzODc3MH0uNDY0YzZiOGJiZDEzODM2Nzc1NDhjOTgzMDdhOWFmNWFkMGJiMWM3ZTQwZTYwMTkyMGUzMWYyY2NmZWJmZWEwYg%3D%3D",
        "rss_feeds": {
            "电视剧": "https://zmpt.cc/torrentrss.php?passkey=694936c97b9fc90a326a5b56e5281343&rows=50&cat402=1&med10=1&sta5=1&sta6=1&tea5=1&icat=1&ismalldescr=1&isize=1&iuplder=1&paid=0&linktype=dl",
            "动漫": "https://zmpt.cc/torrentrss.php?passkey=694936c97b9fc90a326a5b56e5281343&rows=50&cat417=1&tea5=1&ismalldescr=1&isize=1&paid=0&linktype=dl"
        },
        "proxy": "",
        "default_tab": "recent",
        "nav_tabs": [("recent", "⚡ 最近发布"), ("official", "💎 官种发布")],
        "supports_signin": True,
        "supports_lottery": False,
        "supports_free_filter": False,
        "use_detail_page": True,
        "categories": [],
        "search_placeholder": "输入关键词搜织梦全站...",
    },
    "cola": {
        "enabled": True,
        "name": "ColaPT",
        "short_name": "可乐",
        "icon": "🥤",
        "primary": "#dc2626",
        "primary_dark": "#ef4444",
        "icon_bg": "#fee2e2",
        "icon_bg_dark": "#3f2222",
        "base_url": "https://www.colapt.com",
        # 👇 请填入你的可乐 PT API Key（从原 h5cola.py 复制粘贴）
        "api_key": "rcapi_wUg_pQKcwYMF882G5Nr189rCn4cKMrokpMmdWHdj2EU",
        # 🥤 可乐网页会话 Cookie（仅用于核子可乐每日登录 + 每周签到，与开放 API Key 严格隔离）
        "web_cookie": "rc_did=a15b5b04b008117a3e8d9cfa24bd2187.9564a4aca99651a6b505ed2186d99eb0; reelcore_session=e4278477417bcfc3410595d21cd48ccf9ae58970d0b47c85627d4830247941d1; reelcore_session_marker=1797855493",
        "rss_url": "https://www.colapt.com/feeds/releases/c626542aeddcd094d6a9fd2221e2c3c87b65d051fbd541ae27340b84f5c49ae2.rss",
        "proxy": "",
        "default_tab": "list",
        "nav_tabs": [("list", "🥤 种子列表")],
        "supports_signin": True,
        "supports_lottery": False,
        "supports_free_filter": False,
        "use_detail_page": False,
        "categories": [
            ("all", "全部"), ("official", "官组"), ("movie", "电影"), ("tv", "剧集"),
            ("anime", "动漫"), ("variety", "综艺"), ("documentary", "纪录片"), ("other", "其它")
        ],
        "search_placeholder": "输入关键词搜可乐 PT...",
    },
    "cs": {
        "enabled": True,
        "name": "CSPT",
        "short_name": "财神",
        "icon": "🧧",
        "primary": "#e11d48",
        "primary_dark": "#f43f5e",
        "icon_bg": "#ffe4e6",
        "icon_bg_dark": "#4c0519",
        "base_url": "https://cspt.top",
        "cookie": "c_secure_uid=MTAwMTE1MjA%3D; c_secure_pass=d0b0049a7d4035b6e0306e9ae81392bf; c_secure_ssl=eWVhaA%3D%3D; c_secure_tracker_ssl=eWVhaA%3D%3D; c_secure_login=bm9wZQ%3D%3D",
        "rss_feeds": {
            "电视剧": "https://cspt.top/torrentrss.php?passkey=682a49c58e7f24998d131f968f74ad64&rows=50&cat418=1&cat404=1&cat403=1&cat402=1&icat=1&ismalldescr=1&isize=1&iuplder=1&torrentstatus=0&linktype=dl",
            "动漫": "https://cspt.top/torrentrss.php?passkey=682a49c58e7f24998d131f968f74ad64&rows=50&cat405=1&icat=1&ismalldescr=1&isize=1&iuplder=1&torrentstatus=0&linktype=dl"
        },
        "proxy": "",
        "default_tab": "official",
        "nav_tabs": [("official", "📌 全部发布"), ("recent", "⚡ 最近无置顶")],
        "supports_signin": True,
        "supports_lottery": False,
        "supports_free_filter": False,
        "use_detail_page": True,
        "categories": [
            ("all", "综合"), ("401", "电影"), ("402", "电视"), ("405", "动漫"),
            ("403", "综艺"), ("418", "短剧"), ("404", "纪录")
        ],
        "search_placeholder": "输入关键词搜财神全站...",
    },
    "car": {
        "enabled": True,
        "name": "CarPT",
        "short_name": "车站",
        "icon": "🚗",
        "primary": "#15803d",
        "primary_dark": "#22c55e",
        "icon_bg": "#dcfce7",
        "icon_bg_dark": "#064e3b",
        "base_url": "https://carpt.net",
        "cookie": "c_secure_uid=NjA2NDc%3D; c_secure_pass=456d44c44341896f03bfddfd1dcef962; c_secure_ssl=eWVhaA%3D%3D; c_secure_tracker_ssl=eWVhaA%3D%3D; c_secure_login=bm9wZQ%3D%3D",
        "rss_url": "https://carpt.net/torrentrss.php?passkey=e4db4e73c1dd3497f7f0b938f4cdeed4&rows=100&cat401=1&cat402=1&cat403=1&cat405=1&icat=1&ismalldescr=1&isize=1&iuplder=1&linktype=dl",
        "proxy": "",
        "default_tab": "recent",
        "nav_tabs": [("recent", "⚡ 最新非置顶"), ("official", "📌 全部含置顶")],
        "supports_signin": True,
        "supports_lottery": False,
        "supports_free_filter": False,
        "use_detail_page": True,
        "categories": [],
        "search_placeholder": "输入关键词搜 CarPT 全站...",
    },
    "tp": {
        "enabled": True,
        "name": "TangPT",
        "short_name": "躺平",
        "icon": "🛋️",
        "primary": "#10b981",
        "primary_dark": "#34d399",
        "icon_bg": "#dcfce7",
        "icon_bg_dark": "#064e3b",
        "base_url": "https://www.tangpt.top",
        "cookie": "c_secure_pass=eyJ1c2VyX2lkIjoiMTQxNzgiLCJleHBpcmVzIjoxODI1ODM1ODc4fS5mYTljNTM2ZDNhOWM4YmYzZWQxODJhNjhmMTk5OGY4M2E5MzlhZjEyYjMwNmFkNjIwZDU0NjQzYmYxZmY1ZjBl",
        "rss_url": "",
        "proxy": "",
        "default_tab": "recent",
        "nav_tabs": [("recent", "⚡ 最新非置顶"), ("default", "📌 全部含置顶")],
        "supports_signin": True,
        "supports_lottery": False,
        "supports_free_filter": False,
        "use_detail_page": True,
        "categories": [],
        "search_placeholder": "输入关键词搜躺平全站...",
    },
    "baozi": {
        "enabled": True,
        "name": "BaoziPT",
        "short_name": "包子",
        "icon": "🥯",
        "primary": "#ca8a04",
        "primary_dark": "#eab308",
        "icon_bg": "#fef9c3",
        "icon_bg_dark": "#422006",
        "base_url": "https://p.t-baozi.cc",
        "cookie": "cf_clearance=DwF4x1y14.1homeNQyBySkndTLSEKGhl3GinwCPAP9I-1788588997-1.2.1.1-O.jM_uS1JJQVblexLX6tAsmdQl5PeNPcur8eBkld0lQG_QvVgfmwRO2283Yu33TrY0rn735kiKt40PFZdtpg.aulJffet4aJwTdlQNj0r.R6mm9nO6fMCMSz5NqTmq6uyxRhtNkfAfudPD26EczjLDq9v_lgODY.6aTHJamqcmAMulg0W1pISDLmBIV5CAlmNcGQlotm7iX9g2UEGQ8rRKj79i2WYIC8BpIBlo3mKOKWXTysqD6NpkBNVfv_hPlCueBnEOFuE5E6uIsBdWUU.dA.CNAPQu1eFyCzSUAmwRPrzi1x2Mg_D2Ygd1ZuAXSeYTERPHEgNL5vc8YX7V5RrqeOp6M._g391BjhM.d3JTCdC7txZtqGdLWfYwNXaJjRACjOk9BLIc3UxNitJAAuS9rnzt1hkURy2jOWphvKecVE_wGjG6ZuBU6S7ycE_Fd6c31omxc283WRvNIQPGLbxh3zABaBkGT1p9tM7HjN8A0oe7wrtwYimgXrKLvbV4FwEfJIq39qQ.dX5XPsM4Qg8A; c_secure_pass=eyJ1c2VyX2lkIjoiMTM0NzAiLCJleHBpcmVzIjoxODIwMTI1MDE1fS5iMmI3MzU0YmVjZDZjYzg2Mjk5YWQ2MGM0Yjg3ZjdkODM1MTFlMzhkYmNhMDY2NTc5MGQ1YTJhNDUyNmVlNTk5; XSRF-TOKEN=eyJpdiI6ImlJQTlZbkdqYVRtWDl3elBRa214eEE9PSIsInZhbHVlIjoiK004ZXBoV0JpSGY0THAxTkhrV3h6eWxJU0FLRHRvdEFwYTJiVVZpYUpVK0cvdFp0cWxRRE9sL2tHdVV4VXRuQ0YyaitGeXlsQmZJbkpuRm92TjFxenJvNCt3ZzEyNGZCODdoVG1VTGwvWmFVSVpzM2x1dWJwS3FUNUdKOUlNMzciLCJtYWMiOiJhNDBlMTg2ZWI5NDYyMjQ4ZjEyMmEyNGRhYzgyNzk3OTAzZjM1ZjhhNWNhOGVkOWVkYjM5NmUxYmYwZjc4ZDUzIiwidGFnIjoiIn0%3D; nexusphp_session=eyJpdiI6InpWeXl4Sk9SSEIzNDNmN2VFVnNVQ2c9PSIsInZhbHVlIjoiSGdwMTFDNkRzMWFQS1loWkErZ2o4R3VvVDNoVGdoWGFSd1E0cnkwOGhCK3lFOGplQnJIdVFkeEcyWUs4YVgxWFRBbjhEb3o5WHlxVnhTb2VjNjVaemUyMGVSMUc2WjBPekIrL01PR3k2NFdxUHdQbHRJK2lLcnVBOU54MmxnTFIiLCJtYWMiOiI4Y2JmMWU4ZDJjNGE4OTRjYjhmODU3YmFkNTY3Y2E3OGJlNTI3NzIwOTI0NGQ2YzlkMjkyMzdhMDY3OWEwMGQ5IiwidGFnIjoiIn0%3D",
        "rss_url": "",
        "proxy": "",
        "default_tab": "recent",
        "nav_tabs": [("recent", "⚡ 最近发布"), ("default", "📌 全部含置顶")],
        "supports_signin": True,
        "supports_lottery": False,
        "supports_free_filter": False,
        "use_detail_page": True,
        "categories": [],
        "search_placeholder": "输入关键词搜包子全站...",
    },
}
# =================================================

UA_STR = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36"
QBT_SESSIONS = {}
SERIES_YEAR_CACHE = {}
POSTER_CACHE = {}     # key: (site_id, tid) -> url
DETAIL_CACHE = {}     # key: (site_id, tid) -> dict
AUTO_SIGN_STATE = {}  # site_id -> {"date": "", "msg": "待签到", "next_time": ""}
LOTTERY_DONE_DATE = {}
LOTTERY_NEXT_TIME = {}

LIST_CACHE = {}           # (site_id, tab, cat, query, only_free) -> {"ts": float, "torrents": list, "total_pages": int}
LIST_CACHE_LOCK = threading.Lock()
LIST_REFRESHING = set()
LIST_FRESH_TTL = 90       # 90秒内直接命中缓存
LIST_STALE_TTL = 1800     # 30分钟内秒开旧缓存 + 后台静默更新

RSS_PROXY_CACHE = {}      # url -> {"ts": float, "body": bytes, "ct": str}
RSS_PROXY_LOCK = threading.Lock()
RSS_PROXY_REFRESHING = set()
RSS_BEST_STRATEGY = {}    # host -> strategy_idx
RSS_RATE_LIMIT_UNTIL = {} # host -> unix_ts (429 冷却截止时间)
RSS_URL_LOCKS = {}        # url -> threading.Lock (同源并发请求合并，避免多节点同时拉取触发 429)
RSS_CACHE_FILE = os.path.join(os.path.dirname(os.path.abspath(__file__)), ".h5pt_rss_cache.json")
RSS_HEAL_FAILS = {}       # (srv_id, path) -> consecutive error count
RSS_HEAL_LOG = {}         # srv_id -> {"ts": str, "total": int, "err": int, "msg": str}

TORRENT_BYTES_CACHE = {}  # (site_id, tid) -> {"ts": float, "bytes": bytes}
TORRENT_BYTES_LOCK = threading.Lock()
IMG_PROXY_CACHE = OrderedDict()  # url -> (content_bytes, content_type)
IMG_PROXY_LOCK = threading.Lock()
PROXY_FIRST_IMG_HOSTS = (
    'm-team.cc', 'imgur.com', 'image.tmdb.org', 'ptpimg.me', 'pixhost.to',
    'imgbox.com', 'ibb.co', 'catbox.moe', 'postimg.cc', 'imgbb.com',
    'media-amazon.com', 'loli.net', 'sm.ms', 'hdbits.org'
)

def needs_img_proxy(url):
    if not url or not isinstance(url, str):
        return False
    low = url.lower()
    return any(h in low for h in PROXY_FIRST_IMG_HOSTS)

def make_img_proxy_url(url):
    if not url:
        return ""
    if url.startswith('/api/img_proxy?'):
        return url
    return f"/api/img_proxy?url={urllib.parse.quote(url, safe='')}"

class SafeRequester:
    """高并发连接池复用包装器：复用 TCP/TLS 提速海报加载，偶发断连自动切新连接重试"""
    def __init__(self):
        self.pool = requests.Session()
        adapter = HTTPAdapter(pool_connections=16, pool_maxsize=16)
        self.pool.mount('http://', adapter)
        self.pool.mount('https://', adapter)

    def get(self, url, **kwargs):
        kwargs.setdefault('timeout', (4, 9))
        try:
            return self.pool.get(url, **kwargs)
        except Exception:
            with requests.Session() as s:
                s.headers.update({'Connection': 'close'})
                return s.get(url, **kwargs)

HTTP_SESSION = SafeRequester()

# ================= 2. 通用工具函数 =================
TECH_KEYWORDS = [
    'FREE', '50%', '30%', '2X', 'H&R', 'HR', '热门', '官方', '官字组', '原创', '首发', '自制', '应求',
    '禁转', '限转', '零魔', '完结', '分集', '大包', '动画', '短剧', '驻站', '驿站',
    '中字', '英字', '国语', '粤语', '英语', '简繁', '双语', '特效', '杜比', '高帧', '高码', '臻彩MAX', '高分', 'DIY',
    '4K', '2160P', '1440P', '1080P', '720P', 'WEB-DL', 'BLU-RAY', 'BLURAY', 'REMUX',
    'HDR10+', 'HDR10', 'HDRVIVID', 'HDR', 'DOVI', 'DOLBY VISION', 'DV', 'SDRE', 'SDR', '60FPS', 'HFR', 'HQ', 'PURE', 'IQ',
    'H.265', 'H.264', 'H265', 'H264', 'X265', 'X264', 'HEVC', 'AVC', 'AAC', 'DDP', 'ATMOS', 'TRUEHD', 'DTS-HD', '10BIT'
]
TECH_KEYWORDS_UP = {k.upper() for k in TECH_KEYWORDS}

def auto_extract_tags(text, current_tags):
    if not text:
        return current_tags
    en_matches = re.findall(
        r'(?i)\b(4K|2160P|1080P|720P|WEB-DL|BLU-RAY|BLURAY|REMUX|HDR10\+|HDR10|HDRVIVID|HDR|DOVI|DV|SDRE|SDR|60FPS|HFR|HQ|PURE|IQ|H\.?265|H\.?264|X265|X264|HEVC|AVC|ATMOS|TRUEHD|DTS-HD)\b',
        text
    )
    for m in en_matches:
        tag = m.upper()
        if tag == 'DOVI': tag = 'DV'
        if tag == 'BLURAY': tag = 'BLU-RAY'
        if not any(tag == str(t).upper() or (tag == 'HDR' and str(t).upper().startswith('HDR')) for t in current_tags):
            current_tags.append(tag)
    return current_tags

def sort_tags(tags):
    top_pri, top_sec, bot_disc, bot_pri, bot_sec = [], [], [], [], []
    seen = set()
    remaining = []
    for t in tags:
        k = str(t).strip()
        if not k or k.upper() in seen:
            continue
        if k.upper() == 'DOLBY VISION':
            k = 'DV'
        if k.upper() in seen:
            continue
        seen.add(k.upper())
        remaining.append(k)

    t_res = ['4K', '2160P', '1080P', '720P']
    t_hdr = ['PURE', 'IQ', 'DV', 'HDRVIVID', 'HDR10+', 'HDR10', 'HDR', 'SDRE', 'SDR']
    t_fps = ['60FPS', 'HFR', 'BLU-RAY', 'REMUX']
    t_enc = ['WEB-DL', 'H.265', 'H.264', 'H265', 'H264', 'X265', 'X264', 'HEVC', 'AVC', 'ATMOS', 'TRUEHD', 'DTS-HD', 'HQ']

    for t in list(remaining):
        tu = t.upper()
        if '%' in tu or '2X' in tu or tu in ['免费', 'FREE', 'H&R', 'HR']:
            if tu not in ['FREE', '免费']:
                bot_disc.append(t)
            remaining.remove(t)

    for kw in t_res + t_hdr + t_fps:
        for t in list(remaining):
            if kw == t.upper() and t in remaining:
                top_pri.append(t); remaining.remove(t)
    for kw in t_enc:
        for t in list(remaining):
            if kw == t.upper() and t in remaining:
                top_sec.append(t); remaining.remove(t)
    for kw in ['官方', '官字组', 'DIY', '原创', '首发', '自制', '动画', '完结', '分集', '大包', '热门', '禁转', '限转', '零魔', '应求']:
        for t in list(remaining):
            if kw == t and t in remaining:
                bot_pri.append(t); remaining.remove(t)
    for kw in ['国语', '粤语', '中字', '英字', '双语', '简繁', '特效']:
        for t in list(remaining):
            if kw == t and t in remaining:
                bot_sec.append(t); remaining.remove(t)

    for t in remaining:
        bot_pri.append(t)
    return top_pri, top_sec, bot_disc, bot_pri, bot_sec

def _proxies_for(cfg):
    p = (cfg.get("proxy") or "").strip()
    return {"http": p, "https": p} if p else None

def _headers_for(cfg):
    base = cfg["base_url"].rstrip("/")
    return {
        "User-Agent": UA_STR,
        "Referer": f"{base}/torrents.php",
        "Cookie": (cfg.get("cookie") or "").strip()
    }

def _get_site_feeds(cfg):
    """统一返回某站点的订阅源字典 {label: url}"""
    if cfg.get("rss_feeds"):
        return {k: v.strip() for k, v in cfg["rss_feeds"].items() if v and v.strip()}
    u = (cfg.get("rss_url") or "").strip()
    return {cfg.get("short_name", "默认"): u} if u else {}

def _is_valid_poster_img(img, base_url, strict_decor=False):
    cand = (img.get('data-src') or img.get('data-original') or img.get('src') or "").strip()
    if not cand or cand.startswith('data:image'):
        return ""
    low = cand.lower()
    if low.endswith('.svg') or '.svg?' in low:
        return ""
    bad_common = [
        'smilies', 'icon', 'logo', 'avatar', 'rating', 'button', 'rule',
        'pic/', 'trans.gif', 'banner', 'medal', 'badge', 'flag', 'arrow',
        'loading', 'default_avatar', 'spinner', 'star', 'emoji', 'category', 'caticons'
    ]
    if any(x in low for x in bad_common):
        return ""
    for attr in ('width', 'height'):
        val = str(img.get(attr) or '').replace('px', '').strip()
        if val.isdigit() and int(val) <= 45:
            return ""
    if strict_decor:
        bad_decor = [
            'divider', 'header', 'footer', 'mediainfo', 'param', 'intro',
            'quote', 'screenshot', 'team', 'adweb', 'audies_logo', 'line',
            'title_bar', 'info_bar', 'desc_', 'static/', 'styles/', 'recruit', 'zhaomu', 'guanggao', 'sponsor', 'ad_', '/ad/', 'promo'
        ]
        if any(x in low for x in bad_decor):
            return ""
        alt_txt = f"{img.get('alt', '')} {img.get('title', '')}".lower()
        if any(w in alt_txt for w in ['参数', '简介', '截图', 'mediainfo', 'banner', 'divider', 'logo']):
            return ""
        w_str = str(img.get('width') or '').replace('px', '').strip()
        h_str = str(img.get('height') or '').replace('px', '').strip()
        if w_str.isdigit() and h_str.isdigit() and int(h_str) > 0:
            if int(w_str) / int(h_str) > 2.2:
                return ""
    if not cand.startswith('http'):
        cand = f"{base_url.rstrip('/')}/{cand.lstrip('/')}"
    return cand

def _extract_poster_candidates_from_details_soup(soup, base_url, prefer_outer_card=False):
    """提取按优先级排序的候选海报列表（后端过滤已知装饰图，前端再按宽高比自动剔除横向分隔条如“影片参数”）"""
    outer = soup.find(id='outer') or soup
    skip_ids = set()
    for bad_id in ('ad_belownav', 'nav_block', 'info_block'):
        el = outer.find(id=bad_id)
        if el is not None: skip_ids.add(id(el))
    for bad_cls in ('site-hero-banner', 'site-userbar', 'site-head'):
        for el in outer.find_all(class_=bad_cls):
            skip_ids.add(id(el))

    descr_div = soup.find('div', id='kdescr')
    descr_id = id(descr_div) if descr_div is not None else None
    descr_id_set = {descr_id} if descr_id is not None else set()

    def has_ancestor_id(el, target_ids):
        if not target_ids: return False
        p = el.parent
        while p is not None:
            if id(p) in target_ids: return True
            p = p.parent
        return False

    def in_quote_or_spoiler(el):
        p = el.parent
        while p is not None and id(p) != descr_id:
            if getattr(p, 'name', '') in ('fieldset', 'blockquote'):
                return True
            p = p.parent
        return False

    cands, seen = [], set()
    def _add(u):
        if u and u not in seen:
            seen.add(u)
            cands.append(u)

    # 1) 官方卡片海报（仅 Audiences 等新版详情页在 #kdescr 外扫描）
    card_candidates = []
    for img in (outer.find_all('img') if prefer_outer_card else []):
        if descr_id is not None and (id(img) == descr_id or has_ancestor_id(img, descr_id_set)):
            continue
        if has_ancestor_id(img, skip_ids):
            continue
        url = _is_valid_poster_img(img, base_url, strict_decor=False)
        if not url: continue
        hint = f"{' '.join(img.get('class') or [])} {' '.join(img.parent.get('class') or []) if img.parent else ''} {url}".lower()
        score = 10 if any(k in hint for k in ['poster', 'cover', 'tmdb', 'douban', 'work', 'media', 'title']) else 0
        card_candidates.append((score, url))
    card_candidates.sort(key=lambda x: x[0], reverse=True)
    for _, u in card_candidates:
        _add(u)

    # 2) #kdescr 内：权威海报图床 -> 非引用区严格过滤 -> 非引用区兜底 -> 全部兜底
    if descr_div is not None:
        kimgs = descr_div.find_all('img')
        auth_hosts = ('doubanio.com', 'image.tmdb.org', 'media-amazon.com', 'imdb.com', 'bgm.tv', 'bangumi.tv')
        for img in kimgs:
            url = _is_valid_poster_img(img, base_url, strict_decor=False)
            if url and any(h in url.lower() for h in auth_hosts):
                _add(url)
        for img in kimgs:
            if in_quote_or_spoiler(img): continue
            url = _is_valid_poster_img(img, base_url, strict_decor=True)
            if url: _add(url)
        for img in kimgs:
            url = _is_valid_poster_img(img, base_url, strict_decor=True)
            if url: _add(url)
        for img in kimgs:
            if in_quote_or_spoiler(img): continue
            url = _is_valid_poster_img(img, base_url, strict_decor=False)
            if url: _add(url)
    return cands[:8]

def _extract_poster_from_details_soup(soup, base_url, prefer_outer_card=False):
    cands = _extract_poster_candidates_from_details_soup(soup, base_url, prefer_outer_card=prefer_outer_card)
    return cands[0] if cands else ""

def format_bytes(num):
    try:
        n = float(num)
    except Exception:
        return "未知"
    for unit in ['B', 'KB', 'MB', 'GB', 'TB', 'PB']:
        if n < 1024.0:
            return f"{n:.2f} {unit}"
        n /= 1024.0
    return f"{n:.2f} EB"

def parse_rfc3339(ts_str):
    if not ts_str or not isinstance(ts_str, str): return None
    s = ts_str.strip()
    if s.endswith('Z'): s = s[:-1] + '+00:00'
    try:
        dt = datetime.datetime.fromisoformat(s)
        if dt.tzinfo is None: dt = dt.replace(tzinfo=datetime.timezone.utc)
        return dt
    except Exception:
        return None

def format_time_ago_rfc(ts_str):
    dt = parse_rfc3339(ts_str)
    if not dt: return ""
    secs = int((datetime.datetime.now(datetime.timezone.utc) - dt.astimezone(datetime.timezone.utc)).total_seconds())
    if secs < 0: return "刚刚"
    if secs < 3600: return f"{max(1, secs // 60)}分钟"
    if secs < 86400: return f"{secs // 3600}小时"
    return f"{secs // 86400}天"

def format_time_ago_local(date_str):
    if not date_str: return ""
    try:
        dt = datetime.datetime.strptime(date_str[:19], "%Y-%m-%d %H:%M:%S")
        secs = int((datetime.datetime.now() - dt).total_seconds())
        if secs < 0: return "刚刚"
        if secs < 3600: return f"{max(1, secs // 60)}分钟"
        if secs < 86400: return f"{secs // 3600}小时"
        return f"{secs // 86400}天"
    except Exception:
        return date_str[:10]

def format_time_left_rfc(end_str):
    dt = parse_rfc3339(end_str)
    if not dt: return ""
    secs = int((dt.astimezone(datetime.timezone.utc) - datetime.datetime.now(datetime.timezone.utc)).total_seconds())
    if secs <= 0: return ""
    d, h, m = secs // 86400, (secs % 86400) // 3600, (secs % 3600) // 60
    if d > 0: return f"剩余 {d}天{h}时"
    if h > 0: return f"剩余 {h}时{m}分"
    return f"剩余 {max(1, m)}分钟"

def format_time_left_local(end_str):
    if not end_str: return ""
    try:
        dt = datetime.datetime.strptime(end_str[:19], "%Y-%m-%d %H:%M:%S")
        secs = int((dt - datetime.datetime.now()).total_seconds())
        if secs <= 0: return ""
        d, h, m = secs // 86400, (secs % 86400) // 3600, (secs % 3600) // 60
        if d > 0: return f"剩余 {d}天{h}时"
        if h > 0: return f"剩余 {h}时{m}分"
        return f"剩余 {max(1, m)}分钟"
    except Exception:
        return ""

# ================= 3. 站点适配器基类与 9 站实现 =================
class BaseSiteAdapter:
    def __init__(self, site_id, cfg):
        self.site_id = site_id
        self.cfg = cfg
        self.base_url = cfg["base_url"].rstrip("/")

    def fetch_page(self, tab='recent', cat='all', page=0, query='', only_free=False):
        return [], "该站点尚未实现列表抓取", 0, 1

    def fetch_account(self):
        return None, "该站点暂不支持账号查询"

    def fetch_extra(self, tid):
        key = (self.site_id, str(tid))
        if key in DETAIL_CACHE:
            return DETAIL_CACHE[key]
        try:
            r = HTTP_SESSION.get(f"{self.base_url}/details.php?id={tid}", headers=_headers_for(self.cfg), proxies=_proxies_for(self.cfg))
            soup = BeautifulSoup(r.text, BS_PARSER)
            imgs = _extract_poster_candidates_from_details_soup(soup, self.base_url, prefer_outer_card=(self.site_id == 'audies'))
            cached_p = POSTER_CACHE.get(key, "")
            if cached_p and cached_p not in imgs:
                imgs.append(cached_p)
            img_src = imgs[0] if imgs else ""
            if len(POSTER_CACHE) > 2000: POSTER_CACHE.clear()
            if len(DETAIL_CACHE) > 2000: DETAIL_CACHE.clear()
            if img_src: POSTER_CACHE[key] = img_src
            res = {"img": img_src, "imgs": imgs}
            DETAIL_CACHE[key] = res
            return res
        except Exception:
            cached_p = POSTER_CACHE.get(key, "")
            return {"img": cached_p, "imgs": [cached_p] if cached_p else []}

    def fetch_detail_page(self, tid):
        origin_url = f"{self.base_url}/details.php?id={tid}&hit=1"
        try:
            r = HTTP_SESSION.get(origin_url, headers=_headers_for(self.cfg), proxies=_proxies_for(self.cfg))
            if r.status_code != 200 or "login.php" in r.url:
                return {"title": f"种子 #{tid}", "origin_url": origin_url, "error": "⚠️ 获取详情失败，请检查 Cookie 是否有效"}
            soup = BeautifulSoup(r.text, BS_PARSER)
            h1 = soup.find('h1', id='top') or soup.find('h1')
            title = h1.get_text(" ", strip=True) if h1 else f"种子 #{tid}"
            poster = _extract_poster_from_details_soup(soup, self.base_url, prefer_outer_card=(self.site_id == 'audies'))
            subtitle, basic_info = "", ""
            for tr in soup.find_all('tr'):
                tds = tr.find_all('td', recursive=False)
                if len(tds) >= 2:
                    k = tds[0].get_text(strip=True)
                    if k in ('副标题', '副標題'): subtitle = tds[1].get_text(" ", strip=True)
                    elif k in ('基本信息', '基本資訊'): basic_info = tds[1].get_text(" ", strip=True)
            descr_div = soup.find('div', id='kdescr')
            descr_html = ""
            if descr_div:
                for tag in descr_div.find_all(['script', 'iframe', 'style']): tag.decompose()
                for img in descr_div.find_all('img'):
                    src = img.get('data-src') or img.get('data-original') or img.get('src') or ""
                    if src and not src.startswith('http') and not src.startswith('data:'):
                        src = f"{self.base_url}/{src.lstrip('/')}"
                    if src: img['src'] = src
                    img['referrerpolicy'] = 'no-referrer'
                descr_html = str(descr_div)
            return {
                "title": title, "subtitle": subtitle, "poster": poster,
                "basic_info": basic_info, "descr_html": descr_html,
                "origin_url": origin_url, "error": None
            }
        except Exception as e:
            return {"title": f"种子 #{tid}", "origin_url": origin_url, "error": f"加载详情异常: {str(e)}"}

    def download_torrent_bytes(self, tid):
        try:
            r = HTTP_SESSION.get(f"{self.base_url}/download.php?id={tid}", headers=_headers_for(self.cfg), proxies=_proxies_for(self.cfg))
            if r.status_code != 200 or (b"announce" not in r.content[:200] and b"info" not in r.content[:200]):
                return None, f"从 {self.cfg['name']} 获取种子失败，请检查 Cookie 是否有效"
            return r.content, None
        except Exception as e:
            return None, f"下载种子失败: {str(e)}"

    def do_signin(self):
        today = datetime.date.today().isoformat()
        st = AUTO_SIGN_STATE.setdefault(self.site_id, {"date": "", "msg": "待签到", "next_time": ""})
        try:
            r = HTTP_SESSION.get(f"{self.base_url}/attendance.php", headers=_headers_for(self.cfg), proxies=_proxies_for(self.cfg))
            r.encoding = 'utf-8'
            txt = BeautifulSoup(r.text, BS_PARSER).get_text(" ", strip=True)
            if "登录" in txt and "attendance" not in r.url:
                st["msg"] = "Cookie失效"
                return False, f"⚠️ {self.cfg['name']} 签到失败：Cookie 已失效！"
            st["date"], st["msg"] = today, "今日已签到"
            if any(k in txt for k in ["已经签到", "已签到", "签到已得", "请明天再来", "今日已", "已经打卡", "退下"]):
                return True, f"☕ 今天已经在 {self.cfg['name']} 签到过了！"
            m = re.search(r'(签到成功[^\s。！]{0,30}|这是您的第[^\s。！]{0,35}|获得[^\s。！]{0,25})', txt)
            return True, (f"🎉 {m.group(1)}" if m else f"🎉 {self.cfg['name']} 签到成功！")
        except Exception as e:
            return False, f"❌ 签到网络请求出错: {str(e)}"

    def do_lottery(self):
        return False, "该站点不支持抽奖"

# ---- 通用 NexusPHP 网页解析辅助基类（供 LongPT / ZM / Baozi / CarPT / CSPT / TangPT 复用） ----
class NexusWebAdapter(BaseSiteAdapter):
    OFFICIAL_GROUPS = set()
    BONUS_LABEL = "魔力值"
    ACCOUNT_PATH = "/index.php"

    @staticmethod
    def _is_sticky_row(row):
        for img in row.find_all('img'):
            info = (img.get('src', '') + ' ' + img.get('alt', '') + ' ' + img.get('title', '') + ' ' + ' '.join(img.get('class', []))).lower()
            if any(w in info for w in ['sticky', 'pin.gif', '置顶', '置頂', 'top.gif']):
                return True
        for tag in row.find_all(['span', 'font', 'b']):
            if tag.get_text(strip=True).upper() in ('[置顶]', '置顶', '[STICKY]', 'STICKY'):
                return True
        return any(x in ' '.join(row.get('class', [])).lower() for x in ('sticky_bg', 'sticky_blank', 'pro_sticky'))

    @staticmethod
    def _clean_subtitle_from_td(td, title):
        """从种子标题单元格干净提取副标题，彻底清除 (|)、[|门|]、剩余时间：| 1天23时 等残留"""
        raw_td = str(td)
        td_copy = BeautifulSoup(raw_td, BS_PARSER)
        for br in td_copy.find_all('br'):
            br.replace_with('\n')
        for tag in td_copy.find_all(['img', 'script', 'style']):
            tag.decompose()
        for a in list(td_copy.find_all('a')):
            if a is None or getattr(a, 'attrs', None) is None:
                continue
            href = (a.get('href') or '').lower()
            if 'details.php?id=' in href or any(k in href for k in ('download.php', 'bookmark', 'comments', 'thanks')):
                a.decompose()
        for sp in list(td_copy.find_all(['span', 'b', 'font'])):
            if sp is None or getattr(sp, 'attrs', None) is None:
                continue
            sp_t = sp.get_text(strip=True).replace('[', '').replace(']', '').strip()
            sp_cls = ' '.join(sp.get('class') or []).lower()
            if sp_t.upper() in TECH_KEYWORDS_UP or sp_t in ('免', '免费', '新', '新种', '热', '热门', '置顶', '置頂') or re.match(r'^\d+%$', sp_t):
                sp.decompose()
            elif any(k in sp_cls for k in ('tag', 'label', 'badge', 'sticky', 'pro_', 'free')):
                sp.decompose()

        text = td_copy.get_text(" ", strip=False)
        candidates = []
        for raw_line in text.split('\n'):
            line = re.sub(r'\s+', ' ', raw_line).strip()
            if not line:
                continue
            if title and line.startswith(title):
                line = line[len(title):].strip()
            line = re.sub(r'\[?\s*奖励魔力\s*[:：\s]*[\d,]+\s*\]?', ' ', line)
            line = re.sub(r'(?:免费剩余时间|免费剩余|优惠剩余时间|剩余时间|剩余)\s*[:：]?\s*(?:\|\s*)?(?:\d+\s*[年月周天小时分秒钟]+(?:\s*\d+\s*[年月周天小时分秒钟]+)*)?', ' ', line)
            line = re.sub(r'[\[(（【]\s*(?:新|新种|热|热门|置顶|置頂|免费|Free|2X|H&R|Sticky|poster|[\s|]*)\s*[\])）】]', ' ', line, flags=re.I)
            line = re.sub(r'(?i)\b(?:2X|Free|N/A|H&R)\b', ' ', line)
            line = re.sub(r'[\[(（【]\s*[\])）】]', ' ', line)
            line = re.sub(r'\s*\|\s*', ' | ', line).strip(' |-·•')
            parts = []
            for p in line.split('|'):
                p = re.sub(r'^[\[\]()（）\s]+|[\[\]()（）\s]+$', '', p).strip()
                if not p:
                    continue
                if p.upper() in TECH_KEYWORDS_UP or p in ('新', '新种', '热', '门', '热门', '精', '官', '免', '禁', '驻站', '驿站', '匿名'):
                    continue
                if re.match(r'^[\d\s.:/%+-]+$', p):
                    continue
                parts.append(p)
            if parts:
                joined = ' | '.join(parts)
                if re.search(r'[\u4e00-\u9fa5]', joined) or len(joined) >= 4:
                    candidates.append(joined)
        return candidates[0] if candidates else ""

    def _parse_standard_table(self, raw_html, skip_sticky=False, extract_list_thumb=False):
        is_global_free = bool(re.search(r'(?:全站|全局).*?(?:Free|免费)', raw_html, re.I))
        global_free_remaining = ""
        gf_m = re.search(r'全站\s*\[?Free\]?\s*生效中.*?~\s*(\d{4}-\d{2}-\d{2}\s+\d{2}:\d{2}:\d{2})', raw_html, re.I | re.S)
        if gf_m:
            try:
                diff = datetime.datetime.strptime(gf_m.group(1).strip(), "%Y-%m-%d %H:%M:%S") - datetime.datetime.now()
                if diff.total_seconds() > 0:
                    d, h, m = diff.days, diff.seconds // 3600, (diff.seconds % 3600) // 60
                    global_free_remaining = f"剩余 {d}天{h}时" if d > 0 else f"剩余 {h}时{m}分"
            except Exception:
                global_free_remaining = "全站Free"

        soup = BeautifulSoup(raw_html, BS_PARSER)
        # 严格限定在种子列表表格内，避免误抓顶部欢迎栏（如 躺平 PT 的 userdetails.php?id=...）
        scope = soup.find('table', class_=re.compile(r'\btorrents\b', re.I)) or soup
        torrents, seen_ids = [], set()
        for row in scope.find_all('tr'):
            if skip_sticky and self._is_sticky_row(row):
                continue
            tds = row.find_all('td')
            if len(tds) < 5:
                continue
            # 严格匹配 details.php?id=（绝不匹配 userdetails.php?id=）
            title_a = None
            for a in row.find_all('a', href=True):
                h = a['href']
                hl = h.lower()
                if any(b in hl for b in ('userdetails', 'comments', 'download', 'bookmark', 'peerlist', 'snatches')):
                    continue
                if re.search(r'(?:^|/)details\.php\?id=\d+', hl):
                    txt_cand = (a.get('title') or a.get_text(strip=True)).strip()
                    if not txt_cand and a.find('b'):
                        txt_cand = a.find('b').get_text(strip=True)
                    if txt_cand and len(txt_cand) >= 2:
                        title_a = a
                        break
            if not title_a:
                continue
            tid_m = re.search(r'id=(\d+)', title_a['href'])
            if not tid_m:
                continue
            tid = tid_m.group(1)
            if tid in seen_ids:
                continue
            title = (title_a.get('title') or title_a.get_text(strip=True)).strip()
            if not title and title_a.find('b'):
                title = title_a.find('b').get_text(strip=True)
            if not title or len(title) < 2:
                continue
            seen_ids.add(tid)

            title = re.sub(r'\s*(?:\[热门\]|\(新\))\s*$', '', title).strip()
            link = title_a['href'] if title_a['href'].startswith('http') else f"{self.base_url}/{title_a['href'].lstrip('/')}"
            grp_m = re.search(r'[-@]([A-Za-z0-9_]+)$', title)
            raw_group = grp_m.group(1) if grp_m else ""
            is_official = raw_group.upper() in self.OFFICIAL_GROUPS

            size, seeders, leechers, time_ago = "未知", "0", "0", ""
            leaf_txts = [td.get_text(" ", strip=True) for td in tds if not td.find('td') and td.get_text(" ", strip=True)]
            for i, tx in enumerate(leaf_txts):
                sm = re.match(r'^(\d+(?:\.\d+)?)\s*([KMGTP]B)$', tx, re.I)
                if sm:
                    size = f"{sm.group(1)} {sm.group(2).upper()}"
                    if i - 1 >= 0:
                        prev_t = re.sub(r'\s+', '', leaf_txts[i - 1])
                        if any(u in prev_t for u in ('年', '月', '周', '天', '时', '分', '秒')):
                            time_ago = prev_t
                    if i + 1 < len(leaf_txts):
                        m_s = re.search(r'(\d+)', leaf_txts[i + 1].replace(',', ''))
                        if m_s: seeders = m_s.group(1)
                    if i + 2 < len(leaf_txts):
                        m_l = re.search(r'(\d+)', leaf_txts[i + 2].replace(',', ''))
                        if m_l: leechers = m_l.group(1)
                    break

            thumb_src = POSTER_CACHE.get((self.site_id, tid), "")
            if extract_list_thumb and not thumb_src:
                for img in row.find_all('img'):
                    src_i = img.get('data-src') or img.get('src') or ""
                    if src_i and not any(x in src_i.lower() for x in ('sticky', 'pin', 'trans.gif', 'cat', 'caticons', 'arrow', 'hot', 'free', 'new', 'pic/', 'pro_', 'icon', 'hr')):
                        thumb_src = src_i if src_i.startswith('http') else f"{self.base_url}/{src_i.lstrip('/')}"
                        POSTER_CACHE[(self.site_id, tid)] = thumb_src
                        break

            td = title_a.find_parent('td')
            tags, is_free, disc_tag, is_hr, subtitle = [], is_global_free, "", False, ""
            if td:
                raw_td = str(td)
                td_plain = td.get_text(" ", strip=True)
                if re.search(r'(?i)pro_free|free\.gif|\bfree\b|免费|\b免\b', raw_td + " " + td_plain): is_free = True
                if re.search(r'(?i)pro_2up|2xfree|\b2x\b', raw_td): tags.append('2X')
                if re.search(r'(?i)pro_50pct|\b50%', raw_td): tags.append('50%')
                if re.search(r'(?i)pro_30pct|\b30%', raw_td): tags.append('30%')
                if re.search(r'(?i)hitandrun|hit_run|hr\.gif|\bH&amp;R\b|\bH&R\b', raw_td): is_hr = True

                tm = re.search(r'(?:免费剩余时间|免费剩余|剩余时间|剩余)[:：\s]*(\d+\s*[年月周天小时分秒钟]+(?:\s*\d+\s*[年月周天小时分秒钟]+)*)', td_plain)
                time_left = ("剩余 " + re.sub(r'\s+', '', tm.group(1))) if tm else ""
                if not time_left and global_free_remaining:
                    is_free = True
                    time_left = global_free_remaining
                disc_tag = time_left

                for sp in td.find_all('span'):
                    sp_t = sp.get_text(strip=True).replace('[', '').replace(']', '').strip()
                    if sp_t.upper() in ('FREE', '免费', '免'): is_free = True
                    elif sp_t.upper() in ('H&R', 'HR'): is_hr = True
                    elif sp_t.upper() in TECH_KEYWORDS_UP or re.match(r'^\d+%$', sp_t):
                        if sp_t not in tags: tags.append(sp_t)

                subtitle = self._clean_subtitle_from_td(td, title)

            tags = auto_extract_tags(f"{title} {subtitle}", tags)
            top_pri, top_sec, bot_disc, bot_pri, bot_sec = sort_tags(tags)
            torrents.append({
                'id': tid, 'title': title, 'subtitle': subtitle, 'link': link, 'img': thumb_src,
                'size': size, 'seeders': seeders, 'leechers': leechers, 'time_ago': time_ago,
                'is_free': is_free, 'disc_tag': disc_tag, 'is_hr': is_hr, 'is_official': is_official,
                'douban': "", 'imdb': "", 'raw_group': raw_group,
                'top_pri': top_pri, 'top_sec': top_sec, 'bot_disc': bot_disc, 'bot_pri': bot_pri, 'bot_sec': bot_sec
            })
        return torrents

    def fetch_account(self):
        if not self.cfg.get('cookie') or '在此填入' in self.cfg['cookie']:
            return None, f"⚠️ 请先填入 {self.cfg['name']} Cookie"
        try:
            resp = HTTP_SESSION.get(f"{self.base_url}{self.ACCOUNT_PATH}", headers=_headers_for(self.cfg), proxies=_proxies_for(self.cfg))
            if "login.php" in resp.url:
                return None, "⚠️ Cookie 已失效！"
            soup = BeautifulSoup(resp.text, BS_PARSER)
            plain = soup.get_text(" ", strip=True)
            if "签到已得" in plain:
                AUTO_SIGN_STATE.setdefault(self.site_id, {})["date"] = datetime.date.today().isoformat()
                AUTO_SIGN_STATE[self.site_id]["msg"] = "今日已签到"

            username = f"{self.cfg['short_name']}会员"
            u_m = re.search(r'欢迎回来[\s,，]*([A-Za-z0-9_\-\u4e00-\u9fa5]+)', plain)
            if u_m: username = u_m.group(1).strip()
            else:
                u2 = re.search(r'([A-Za-z0-9_\-\u4e00-\u9fa5]+)\s+UID\s*[:：]\s*\d+', plain)
                if u2: username = u2.group(1).strip()
                else:
                    u_a = soup.find('a', href=re.compile(r'userdetails\.php\?id=\d+', re.I))
                    if u_a and u_a.get_text(strip=True): username = u_a.get_text(strip=True)

            b_m = re.search(r'(?:金元宝|元宝|电力值|魔力值)[^:\d]{0,15}[:：]?\s*([\d\.,]+)', plain)
            up_m = re.search(r'(?:上传量?|上传|上行|↑)\s*[:：]?\s*([\d\.,]+\s*[KMGTP]B)', plain, re.I)
            dn_m = re.search(r'(?:下载量?|下载|下行|↓)\s*[:：]?\s*([\d\.,]+\s*[KMGTP]B)', plain, re.I)
            r_m = re.search(r'分享率\s*[:：]?\s*([\d\.,]+|无限|Inf|∞)', plain, re.I)
            return {
                "username": username,
                "subtitle": f"{self.cfg['name']} 会员",
                "stats": [
                    (self.BONUS_LABEL, b_m.group(1).strip() if b_m else "0"),
                    ("分享率", r_m.group(1).strip() if r_m else "无限"),
                    ("总上传", up_m.group(1).strip() if up_m else "0.00 KB"),
                    ("总下载", dn_m.group(1).strip() if dn_m else "0.00 KB"),
                ]
            }, None
        except Exception as e:
            return None, f"获取账号信息异常: {str(e)}"

# ---- 适配器 1：Audiences (观众) ----
class AudiencesAdapter(BaseSiteAdapter):
    OFFICIAL_GROUPS = {'AUDIES', 'ADWEB', 'ADE', 'ADAUDIO', 'ADBOOK', 'AUDIESCC'}
    CAT_QUERY_MAP = {
        'all': '',
        'official': 'hometeam=1&team19=1&team21=1&team20=1&team22=1&team23=1&team24=1',
        'movie': 'cat=401', 'tv': 'cat=402', 'anime': 'tag=8', 'variety': 'cat=403',
        'doc': 'cat=406', 'music': 'cat=408', 'ebook': 'cat=405', 'audio': 'cat=404',
    }

    def fetch_page(self, tab='recent', cat='all', page=0, query='', only_free=False):
        if not self.cfg.get('cookie') or '在此填入' in self.cfg['cookie']:
            return [], "⚠️ 请先在 h5pt.py 顶部填入观众 PT Cookie！", 0, 99
        params = []
        cat_q = self.CAT_QUERY_MAP.get(cat, '')
        if cat_q: params.append(cat_q)
        if tab == 'search' and query:
            params.append(f"search={urllib.parse.quote(query.strip())}&search_area=2&search_mode=0")
        elif tab == 'recent':
            params.append("sort=4&type=desc")
        if page > 0: params.append(f"page={page}")
        url = f"{self.base_url}/torrents.php" + (("?" + "&".join(params)) if params else "")
        try:
            resp = HTTP_SESSION.get(url, headers=_headers_for(self.cfg), proxies=_proxies_for(self.cfg))
            if resp.status_code in (403, 503) or "Just a moment" in resp.text:
                return [], "🚨 遭遇 Cloudflare 拦截，请更新 Cookie", 0, 99
            if resp.status_code != 200:
                return [], f"请求失败，状态码: {resp.status_code}", 0, 99
            if "login.php" in resp.url or ("登录" in resp.text and "torrents-table" not in resp.text):
                return [], "⚠️ Cookie 已失效！请重新获取浏览器 Cookie", 0, 99

            soup = BeautifulSoup(resp.text, BS_PARSER)
            global_free_remaining = ""
            gf_m = re.search(r'全局优惠生效[：:]\s*FREE.*?优惠截止[：:]\s*(\d{4}-\d{2}-\d{2}\s+\d{2}:\d{2}:\d{2})', resp.text, re.I | re.S)
            if gf_m:
                try:
                    diff = datetime.datetime.strptime(gf_m.group(1).strip(), "%Y-%m-%d %H:%M:%S") - datetime.datetime.now()
                    if diff.total_seconds() > 0:
                        d, h, m = diff.days, diff.seconds // 3600, (diff.seconds % 3600) // 60
                        global_free_remaining = f"剩余 {d}天{h}时" if d > 0 else f"剩余 {h}时{m}分"
                    else:
                        global_free_remaining = "全站Free"
                except Exception:
                    global_free_remaining = "全站Free"

            tbl = soup.find('table', class_='torrents-table') or soup.find('table', class_='torrents')
            if not tbl: return [], "未找到种子列表表格，请检查 Cookie", 0, 99
            tbody = tbl.find('tbody') or tbl
            torrents, seen_ids = [], set()
            for row in tbody.find_all('tr', recursive=False):
                title_a = row.find('a', class_='torrent-title-link') or row.find('a', href=re.compile(r'details\.php\?id=\d+'))
                if not title_a: continue
                href = title_a.get('href', '')
                tid_m = re.search(r'id=(\d+)', href)
                if not tid_m: continue
                tid = tid_m.group(1)
                if tid in seen_ids: continue
                seen_ids.add(tid)

                title = (title_a.get('title') or title_a.get_text(strip=True)).strip()
                link = href if href.startswith('http') else f"{self.base_url}/{href.lstrip('/')}"
                sub_el = row.find('span', class_='torrent-subtitle-text')
                subtitle = sub_el.get_text(" ", strip=True) if sub_el else ""
                tags = []
                tag_box = row.find('span', class_='torrent-subtitle-tags')
                if tag_box:
                    for sp in tag_box.find_all('span', class_='tags'):
                        if sp.get_text(strip=True): tags.append(sp.get_text(strip=True))

                is_free, disc_tag = False, ""
                title_cell = row.find('td', class_='torrent-title-cell') or row
                if title_cell.find('img', class_=re.compile(r'pro_free2up', re.I)): is_free, disc_tag = True, "2X"
                elif title_cell.find('img', class_=re.compile(r'pro_free', re.I)): is_free = True
                elif title_cell.find('img', class_=re.compile(r'pro_50pctdown2up', re.I)): disc_tag = "2X 50%"
                elif title_cell.find('img', class_=re.compile(r'pro_50pctdown', re.I)): disc_tag = "50%"
                elif title_cell.find('img', class_=re.compile(r'pro_30pctdown', re.I)): disc_tag = "30%"
                elif title_cell.find('img', class_=re.compile(r'pro_2up', re.I)): disc_tag = "2X"

                cell_txt = title_cell.get_text(" ", strip=True)
                tm = re.search(r'(?:剩余时间|免费剩余|剩余)[：:\s]*(\d+\s*[年月周天小时分秒]+(?:\s*\d+\s*[年月周天小时分秒]+)*)', cell_txt)
                time_left = ("剩余 " + re.sub(r'\s+', '', tm.group(1))) if tm else ""
                if not time_left and is_free and global_free_remaining: time_left = global_free_remaining
                if disc_tag and time_left: disc_tag = f"{disc_tag} {time_left}"
                elif time_left: disc_tag = time_left

                is_hr = bool(title_cell.find('img', class_=re.compile(r'hitandrun|hr', re.I)))
                grp_m = re.search(r'[-@]([A-Za-z0-9_]+)$', title)
                raw_group = grp_m.group(1) if grp_m else ""
                is_official = (raw_group.upper() in self.OFFICIAL_GROUPS) or ('官方' in tags)

                douban, imdb = "", ""
                act_cell = row.find('td', class_='torrent-row-actions-cell')
                if act_cell:
                    db_a = act_cell.find('a', href=re.compile(r'movie\.douban\.com', re.I))
                    if db_a and db_a.find('span'):
                        val = db_a.find('span').get_text(strip=True)
                        if re.match(r'^\d+(?:\.\d+)?$', val) and float(val) > 0: douban = val
                    im_a = act_cell.find('a', href=re.compile(r'imdb\.com', re.I))
                    if im_a and im_a.find('span'):
                        val = im_a.find('span').get_text(strip=True)
                        if re.match(r'^\d+(?:\.\d+)?$', val) and float(val) > 0: imdb = val

                time_el = row.find('td', class_='torrent-time-cell')
                size_el = row.find('td', class_='torrent-size-cell')
                seed_el = row.find('td', class_='torrent-seeders-cell')
                leech_el = row.find('td', class_='torrent-leechers-cell')
                time_ago = re.sub(r'\s+', '', time_el.get_text(strip=True)) if time_el else ""
                size = size_el.get_text(" ", strip=True) if size_el else "未知"
                seeders = seed_el.get_text(strip=True) if seed_el else "0"
                leechers = leech_el.get_text(strip=True) if leech_el else "0"

                tags = auto_extract_tags(title, tags)
                top_pri, top_sec, bot_disc, bot_pri, bot_sec = sort_tags(tags)
                torrents.append({
                    'id': tid, 'title': title, 'subtitle': subtitle, 'link': link,
                    'img': POSTER_CACHE.get((self.site_id, tid), ""),
                    'size': size, 'seeders': seeders, 'leechers': leechers, 'time_ago': time_ago,
                    'is_free': is_free, 'disc_tag': disc_tag, 'is_hr': is_hr, 'is_official': is_official,
                    'douban': douban, 'imdb': imdb, 'raw_group': raw_group,
                    'top_pri': top_pri, 'top_sec': top_sec, 'bot_disc': bot_disc, 'bot_pri': bot_pri, 'bot_sec': bot_sec
                })
            return torrents, None, len(torrents), 999
        except Exception as e:
            return [], f"请求观众 PT 异常: {str(e)}", 0, 99

    def fetch_account(self):
        if not self.cfg.get('cookie') or '在此填入' in self.cfg['cookie']:
            return None, "⚠️ 请先填入观众 PT Cookie"
        try:
            resp = HTTP_SESSION.get(f"{self.base_url}/torrents.php", headers=_headers_for(self.cfg), proxies=_proxies_for(self.cfg))
            if "login.php" in resp.url: return None, "⚠️ Cookie 已失效！"
            soup = BeautifulSoup(resp.text, BS_PARSER)
            bar = soup.find('div', class_='site-userbar')
            if not bar: return None, "未能解析到账户信息，请检查 Cookie"
            name_el = bar.find('span', class_='site-userbar__name')
            username = (name_el.find('a').get_text(strip=True) if (name_el and name_el.find('a')) else (name_el.get_text(strip=True) if name_el else "观众会员")) or "观众会员"
            badge = (name_el.get('data-uploader-badge', '') if name_el else '') or 'Audiences 会员'
            def metric(suf, d='-'):
                el = bar.find(class_=f"site-userbar__compact-metric--{suf}")
                if not el: return d
                sps = el.find_all('span')
                return sps[-1].get_text(strip=True) if sps else el.get_text(strip=True)
            s_el = bar.find(class_='site-userbar__compact-metric-inline-link--seeding')
            l_el = bar.find(class_='site-userbar__compact-metric-inline-link--leeching')
            return {
                "username": username, "subtitle": badge,
                "stats": [
                    ("爆米花", metric('bonus', '0.0')), ("分享率", metric('ratio', '---')),
                    ("总上传", metric('uploaded', '0.00 KB')), ("总下载", metric('downloaded', '0.00 KB')),
                    ("做种积分", metric('seeding-bonus', '0.0')),
                    ("活跃 (做种/下载)", f"{s_el.get_text(strip=True) if s_el else '↑ 0'} / {l_el.get_text(strip=True) if l_el else '↓ 0'}"),
                    ("H&R", metric('hr', '0/0/0')),
                ]
            }, None
        except Exception as e:
            return None, f"获取账号信息异常: {str(e)}"

# ---- 适配器 2：LongPT (龙PT，支持每日签到 + 每日抽奖) ----
class LongPTAdapter(NexusWebAdapter):
    OFFICIAL_GROUPS = {'LONGWEB', 'LONGPT'}
    BONUS_LABEL = "魔力值"

    def fetch_page(self, tab='official', cat='all', page=0, query='', only_free=False):
        if not self.cfg.get('cookie') or '在此填入' in self.cfg['cookie']:
            return [], "⚠️ 请先填入 LongPT Cookie！", 0, 99
        url = f"{self.base_url}/torrents.php"
        skip_sticky = (tab == 'recent')
        if tab == 'search' and query:
            url += f"?incldead=1&spstate=0&inclbookmarked=0&search={urllib.parse.quote(query.strip())}&search_area=0&search_mode=0"
            if page > 0: url += f"&page={page}"
        elif page > 0:
            url += f"?page={page}"
        try:
            resp = HTTP_SESSION.get(url, headers=_headers_for(self.cfg), proxies=_proxies_for(self.cfg))
            if resp.status_code in (403, 503) or "Just a moment" in resp.text:
                return [], "🚨 遭遇 Cloudflare 拦截，请更新 Cookie", 0, 99
            if "登录" in resp.text and "torrents.php" not in resp.url:
                return [], "⚠️ Cookie 已失效！请更新", 0, 99
            torrents = self._parse_standard_table(resp.text, skip_sticky=skip_sticky)
            return torrents, None, len(torrents), 999
        except Exception as e:
            return [], f"请求 LongPT 异常: {str(e)}", 0, 99

    def do_lottery(self):
        try:
            r = HTTP_SESSION.get(f"{self.base_url}/pt-api/v1/lucky/pluginsPrizeReceiptRecord/join", headers=_headers_for(self.cfg), proxies=_proxies_for(self.cfg), timeout=6)
            r.encoding = 'utf-8'
            if r.status_code == 200:
                LOTTERY_DONE_DATE[self.site_id] = datetime.date.today().isoformat()
                try:
                    data = r.json()
                    msg = data.get('msg') or data.get('message') or str(data)
                    return True, f"🎰 LongPT 抽奖反馈：{re.sub(r'<[^>]+>', ' ', str(msg)).strip()}"
                except Exception:
                    clean = re.sub(r'<[^>]+>', ' ', r.text).strip()
                    return True, f"🎰 抽奖反馈：{clean[:80]}"
            return False, f"❌ 抽奖接口报错 (HTTP {r.status_code})"
        except Exception as e:
            return False, f"❌ 抽奖请求异常: {str(e)}"

# ---- 适配器 3：M-Team (馒头 API，支持双 RSS 源 + 仅看Free) ----
def _bbcode_to_html(bb):
    """将 M-Team API 返回的 BBCode 简介转为移动端安全 HTML，图片自动附带代理兜底"""
    if not bb:
        return ""
    import html as _h
    s = _h.escape(str(bb))
    s = re.sub(r'\[code\](.*?)\[/code\]', lambda m: f"<pre>{m.group(1)}</pre>", s, flags=re.I | re.S)
    def _img_tag(u):
        u = _h.unescape(u).strip()
        if not u:
            return ""
        if u.startswith('//'):
            u = 'https:' + u
        esc_u = _h.escape(u, quote=True)
        px = "/api/img_proxy?url=" + urllib.parse.quote(u, safe="")
        return f'<img src="{esc_u}" referrerpolicy="no-referrer" loading="lazy" onerror="if(!this.dataset.px){{this.dataset.px=1;this.src=\'{px}\';}}">'
    s = re.sub(r'\[img(?:=[^\]]*)?\](https?://[^\[\s<]+|//[^\[\s<]+)\[/img\]', lambda m: _img_tag(m.group(1)), s, flags=re.I)
    s = re.sub(r'\[img=(https?://[^\]\s<]+|//[^\]\s<]+)\]', lambda m: _img_tag(m.group(1)), s, flags=re.I)
    s = re.sub(r'\[url=(https?://[^\]\s]+)\](.*?)\[/url\]', r'<a href="\1" target="_blank" style="color:var(--primary-color);">\2</a>', s, flags=re.I | re.S)
    s = re.sub(r'\[url\](https?://[^\[\s]+)\[/url\]', r'<a href="\1" target="_blank" style="color:var(--primary-color);">\1</a>', s, flags=re.I)
    s = re.sub(r'\[b\](.*?)\[/b\]', r'<b>\1</b>', s, flags=re.I | re.S)
    s = re.sub(r'\[i\](.*?)\[/i\]', r'<i>\1</i>', s, flags=re.I | re.S)
    s = re.sub(r'\[u\](.*?)\[/u\]', r'<u>\1</u>', s, flags=re.I | re.S)
    s = re.sub(r'\[s\](.*?)\[/s\]', r'<s>\1</s>', s, flags=re.I | re.S)
    s = re.sub(r'\[center\](.*?)\[/center\]', r'<div style="text-align:center;">\1</div>', s, flags=re.I | re.S)
    s = re.sub(r'\[quote(?:=[^\]]*)?\](.*?)\[/quote\]', r'<blockquote style="margin:8px 0;padding:8px 10px;border-left:3px solid var(--primary-color);background:var(--bg-color);border-radius:6px;">\1</blockquote>', s, flags=re.I | re.S)
    s = re.sub(r'\[color=([^\]]+)\](.*?)\[/color\]', r'<span style="color:\1;">\2</span>', s, flags=re.I | re.S)
    s = re.sub(r'\[size=[^\]]+\](.*?)\[/size\]', r'\1', s, flags=re.I | re.S)
    s = re.sub(r'\[hr\]', '<hr style="border:none;border-top:1px solid var(--border-color);margin:10px 0;">', s, flags=re.I)
    s = re.sub(r'\[/?(?:font|align|list|hide|spoiler|mediainfo|table|tr|td|th|\*)(?:=[^\]]*)?\]', '', s, flags=re.I)
    s = s.replace('\r\n', '\n').replace('\r', '\n').replace('\n', '<br>')
    return s

class MTeamAdapter(BaseSiteAdapter):
    OFFICIAL_GROUPS = {'MWEB', 'MTEAM', 'TPTV'}

    @staticmethod
    def _parse_discount(it, status):
        status = status or {}
        discount = str(status.get("discount") or "NORMAL").upper()
        end_time = str(status.get("discountEndTime") or "").strip()

        promo = status.get("promotionRule") or it.get("promotionRule") or {}
        if isinstance(promo, dict) and promo.get("discount"):
            p_disc = str(promo.get("discount")).upper()
            p_end = str(promo.get("endTime") or promo.get("endDate") or promo.get("discountEndTime") or "").strip()
            if "FREE" in p_disc or discount == "NORMAL":
                discount = p_disc
                if p_end:
                    end_time = p_end

        is_free = "FREE" in discount
        is_2x = "2X" in discount
        free_end = end_time if is_free else ""

        try:
            top_lv = int(str(status.get("toppingLevel") or 0))
        except Exception:
            top_lv = 0
        if top_lv > 0:
            top_end = str(status.get("toppingEndTime") or "").strip()
            if not top_end or format_time_left_local(top_end):
                is_free = True
                if top_end and (not free_end or top_end > free_end):
                    free_end = top_end

        mall_free = status.get("mallSingleFree") or it.get("mallSingleFree")
        if isinstance(mall_free, dict):
            m_st = str(mall_free.get("status") or "").upper()
            m_end = str(mall_free.get("endDate") or mall_free.get("endTime") or mall_free.get("discountEndTime") or "").strip()
            if m_st not in ("EXPIRED", "ENDED", "CANCELLED") and (not m_end or format_time_left_local(m_end)):
                is_free = True
                if m_end and (not free_end or m_end > free_end):
                    free_end = m_end
        elif mall_free is True:
            is_free = True

        disc_tag = ""
        if is_free:
            if is_2x:
                disc_tag = "2X"
            time_left = format_time_left_local(free_end)
            if disc_tag and time_left:
                disc_tag = f"{disc_tag} {time_left}"
            elif time_left:
                disc_tag = time_left
        else:
            if discount == "PERCENT_50": disc_tag = "50%"
            elif discount == "PERCENT_30": disc_tag = "30%"
            elif discount == "_2X_PERCENT_50": disc_tag = "2X 50%"
            elif discount == "_2X": disc_tag = "2X"
            time_left = format_time_left_local(end_time)
            if disc_tag and time_left:
                disc_tag = f"{disc_tag} {time_left}"
        return is_free, disc_tag

    def fetch_detail_page(self, tid):
        origin_url = f"{self.base_url}/detail/{tid}"
        api_key = (self.cfg.get("api_key") or "").strip()
        if not api_key or "在此填入" in api_key:
            return {"title": f"种子 #{tid}", "origin_url": origin_url, "error": "⚠️ 请先在 h5pt.py 填入馒头 API Key"}
        try:
            r = requests.post(
                f"{self.cfg['api_base']}/torrent/detail",
                headers=self._api_headers(),
                data={"id": str(tid)},
                proxies=_proxies_for(self.cfg),
                timeout=(4, 10)
            )
            if r.status_code != 200:
                return {"title": f"种子 #{tid}", "origin_url": origin_url, "error": f"获取馒头详情失败 (HTTP {r.status_code})"}
            res = r.json()
            if str(res.get("code")) != "0" or not res.get("data"):
                return {"title": f"种子 #{tid}", "origin_url": origin_url, "error": f"馒头 API 报错: {res.get('message', '未知错误')}"}
            d = res["data"]
            title = d.get("name") or f"种子 #{tid}"
            subtitle = d.get("smallDescr") or ""
            status = d.get("status") or {}
            is_free, disc_tag = self._parse_discount(d, status)

            raw_imgs = d.get("imageList") or []
            poster = ""
            for u in raw_imgs:
                if not isinstance(u, str): continue
                u = u.strip()
                if not u or u.startswith("data:") or u.lower().endswith(".svg"): continue
                if u.startswith("//"): u = "https:" + u
                elif not u.startswith("http"): u = f"{self.base_url}/{u.lstrip('/')}"
                poster = u
                break

            meta_parts = [f"大小: {format_bytes(d.get('size', 0))}"]
            meta_parts.append(f"做种: {status.get('seeders', 0)} / 下载: {status.get('leechers', 0)}")
            if status.get("timesCompleted") is not None:
                meta_parts.append(f"完成: {status.get('timesCompleted')}")
            if is_free:
                meta_parts.append(f"优惠: FREE {disc_tag}".strip())
            elif disc_tag:
                meta_parts.append(f"优惠: {disc_tag}")
            if d.get("doubanRating"):
                try:
                    if float(d["doubanRating"]) > 0:
                        meta_parts.append(f"豆瓣: {float(d['doubanRating']):.1f}")
                except Exception:
                    pass
            if d.get("imdbRating"):
                try:
                    if float(d["imdbRating"]) > 0:
                        meta_parts.append(f"IMDb: {float(d['imdbRating']):.1f}")
                except Exception:
                    pass
            if d.get("createdDate"):
                meta_parts.append(f"发布: {str(d['createdDate'])[:19]}")
            basic_info = " | ".join(meta_parts)

            descr_html = _bbcode_to_html(d.get("descr") or "")
            mediainfo = (d.get("mediainfo") or "").strip()
            if mediainfo:
                import html as _h
                descr_html += f'<div style="margin-top:12px;font-weight:bold;color:var(--primary-color);">📋 MediaInfo</div><pre>{_h.escape(mediainfo)}</pre>'

            return {
                "title": title, "subtitle": subtitle, "poster": poster,
                "basic_info": basic_info, "descr_html": descr_html,
                "origin_url": origin_url, "error": None
            }
        except Exception as e:
            return {"title": f"种子 #{tid}", "origin_url": origin_url, "error": f"加载馒头详情异常: {str(e)}"}

    def _api_headers(self):
        return {
            "x-api-key": (self.cfg.get("api_key") or "").strip(),
            "User-Agent": UA_STR,
            "Accept": "application/json, text/plain, */*"
        }

    def fetch_page(self, tab='list', cat='all', page=0, query='', only_free=False):
        api_key = (self.cfg.get("api_key") or "").strip()
        if not api_key or "在此填入" in api_key:
            return [], "⚠️ 请先在 h5pt.py 填入馒头 API Key！", 0, 1
        api_page = page + 1
        payload = {"mode": "normal", "pageNumber": api_page, "pageSize": 30, "visible": 1}
        if query: payload["keyword"] = query.strip()
        if only_free: payload["discount"] = "FREE"
        if cat == 'official': payload["teams"] = ["44", "9", "43"]
        elif cat == 'tvshow': payload["mode"] = "tvshow"
        elif cat == 'anime': payload["categories"] = ["405", "453"]
        elif cat == 'movie': payload["mode"] = "movie"
        elif cat == 'music': payload["mode"] = "music"
        elif cat == 'doc': payload["categories"] = ["404"]
        elif cat == 'edu': payload["categories"] = ["451"]
        elif cat == 'adult': payload["mode"] = "adult"

        try:
            r = requests.post(
                f"{self.cfg['api_base']}/torrent/search",
                headers={**self._api_headers(), "Content-Type": "application/json"},
                json=payload, proxies=_proxies_for(self.cfg), timeout=(4, 10)
            )
            if r.status_code != 200: return [], f"馒头 API 请求失败 (HTTP {r.status_code})", 0, api_page
            res = r.json()
            if str(res.get("code")) != "0": return [], f"馒头 API 报错: {res.get('message', '未知错误')}", 0, api_page
            items = res.get("data", {}).get("data", []) or []
            total_pages = int(res.get("data", {}).get("totalPages") or 99)
            torrents = []
            for it in items:
                tid = str(it.get("id", ""))
                title = it.get("name", "") or ""
                sub = it.get("smallDescr", "") or ""
                status = it.get("status") or {}
                is_free, disc_tag = self._parse_discount(it, status)

                douban = ""
                if it.get("doubanRating"):
                    try:
                        v = float(it["doubanRating"])
                        if v > 0: douban = f"{v:.1f}"
                    except Exception: pass
                raw_imgs = it.get("imageList") or []
                norm_imgs = []
                for u in raw_imgs:
                    if not isinstance(u, str): continue
                    u = u.strip()
                    if not u or u.startswith('data:') or u.lower().endswith('.svg'): continue
                    if u.startswith('//'): u = 'https:' + u
                    elif not u.startswith('http'): u = f"{self.base_url}/{u.lstrip('/')}"
                    if u not in norm_imgs: norm_imgs.append(u)
                poster = norm_imgs[0] if norm_imgs else ""
                grp_m = re.search(r'-([A-Za-z0-9@_]+)$', title.strip())
                raw_group = grp_m.group(1) if grp_m else ""
                is_official = raw_group.upper() in self.OFFICIAL_GROUPS

                tags = []
                for lb in (it.get("labelsNew") or []):
                    if str(lb).lower() == 'csub': tags.append('中字')
                tags = auto_extract_tags(f"{title} {sub}", tags)
                top_pri, top_sec, bot_disc, bot_pri, bot_sec = sort_tags(tags)
                torrents.append({
                    "id": tid, "title": title, "subtitle": sub,
                    "link": f"{self.base_url}/detail/{tid}", "img": poster, "imgs": norm_imgs[:5],
                    "size": format_bytes(it.get("size", 0)),
                    "seeders": str(status.get("seeders", 0)), "leechers": str(status.get("leechers", 0)),
                    "time_ago": format_time_ago_local(it.get("createdDate", "")),
                    "is_free": is_free, "disc_tag": disc_tag, "is_hr": False, "is_official": is_official,
                    "douban": douban, "imdb": "", "raw_group": raw_group,
                    "top_pri": top_pri, "top_sec": top_sec, "bot_disc": bot_disc, "bot_pri": bot_pri, "bot_sec": bot_sec
                })
            return torrents, None, len(torrents), total_pages
        except Exception as e:
            return [], f"请求馒头 API 异常: {str(e)}", 0, api_page

    def fetch_account(self):
        api_key = (self.cfg.get("api_key") or "").strip()
        if not api_key or "在此填入" in api_key: return None, "⚠️ 请先填入馒头 API Key"
        try:
            r = requests.post(f"{self.cfg['api_base']}/member/profile", headers=self._api_headers(), proxies=_proxies_for(self.cfg), timeout=(4, 10))
            res = r.json()
            if str(res.get("code")) != "0": return None, f"获取账号信息失败: {res.get('message', '')}"
            d = res.get("data") or {}
            mc = d.get("memberCount") or {}
            return {
                "username": d.get("username", "M-Team 会员"),
                "subtitle": "🔑 API 访问令牌已连接",
                "stats": [
                    ("魔力值", str(mc.get("bonus", "0"))),
                    ("分享率", str(mc.get("shareRate", "0"))),
                    ("总上传", format_bytes(mc.get("uploaded", 0))),
                    ("总下载", format_bytes(mc.get("downloaded", 0))),
                ]
            }, None
        except Exception as e:
            return None, f"请求异常: {str(e)}"

    def download_torrent_bytes(self, tid):
        try:
            tok_r = requests.post(f"{self.cfg['api_base']}/torrent/genDlToken", headers=self._api_headers(), data={"id": str(tid)}, proxies=_proxies_for(self.cfg), timeout=(4, 10))
            tok_json = tok_r.json()
            if str(tok_json.get("code")) != "0" or not tok_json.get("data"):
                return None, f"获取馒头下载令牌失败: {tok_json.get('message', '')}"
            dl_r = requests.get(tok_json["data"], proxies=_proxies_for(self.cfg), timeout=(4, 10))
            if dl_r.status_code != 200: return None, f"下载种子文件失败 (HTTP {dl_r.status_code})"
            return dl_r.content, None
        except Exception as e:
            return None, f"下载种子异常: {str(e)}"

# ---- 适配器 4：ZmPT (织梦，支持双 RSS 源 + 官种 tag_id=3) ----
class ZmPTAdapter(NexusWebAdapter):
    OFFICIAL_GROUPS = {'ZMPT', 'ZMWEB'}
    BONUS_LABEL = "电力值"

    def fetch_page(self, tab='recent', cat='all', page=0, query='', only_free=False):
        if not self.cfg.get('cookie') or '在此填入' in self.cfg['cookie']:
            return [], "⚠️ 请先填入织梦 PT Cookie！", 0, 99
        skip_sticky = (tab == 'recent')
        if tab == 'search' and query:
            url = f"{self.base_url}/torrents.php?incldead=1&spstate=0&inclbookmarked=0&search={urllib.parse.quote(query.strip())}&search_area=0&search_mode=0"
            if page > 0: url += f"&page={page}"
        elif tab == 'official':
            url = f"{self.base_url}/torrents.php?tag_id=3" + (f"&page={page}" if page > 0 else "")
        else:
            url = f"{self.base_url}/torrents.php" + (f"?page={page}" if page > 0 else "")
        try:
            resp = HTTP_SESSION.get(url, headers=_headers_for(self.cfg), proxies=_proxies_for(self.cfg))
            if resp.status_code in (403, 503) or "Just a moment" in resp.text:
                return [], "🚨 遭遇 Cloudflare 拦截，请更新 Cookie", 0, 99
            if "登录" in resp.text and "torrents.php" not in resp.url:
                return [], "⚠️ Cookie 已失效！请更新", 0, 99
            torrents = self._parse_standard_table(resp.text, skip_sticky=skip_sticky)
            return torrents, None, len(torrents), 999
        except Exception as e:
            return [], f"请求织梦 PT 异常: {str(e)}", 0, 99

# ---- 适配器 5：ColaPT (可乐开放 API) ----
class ColaAdapter(BaseSiteAdapter):
    def _api_headers(self):
        return {"X-API-Key": (self.cfg.get("api_key") or "").strip(), "User-Agent": UA_STR, "Accept": "application/json"}

    @staticmethod
    def _parse_ratio_val(val):
        if isinstance(val, dict):
            num, den = val.get("num"), val.get("den")
            if num is not None and den not in (None, 0):
                try: return float(num) / float(den)
                except Exception: return None
            return None
        if val is not None:
            try: return float(val)
            except Exception: return None
        return None

    def _parse_promotion(self, promo_obj, ver=None):
        ver = ver or {}
        if not promo_obj or not isinstance(promo_obj, dict): return False, ""
        dl_v = self._parse_ratio_val(promo_obj.get("download"))
        if dl_v is None: dl_v = self._parse_ratio_val(promo_obj.get("download_multiplier"))
        up_v = self._parse_ratio_val(promo_obj.get("upload"))
        if up_v is None: up_v = self._parse_ratio_val(promo_obj.get("upload_multiplier"))
        if up_v is None: up_v = 1.0
        end_str = promo_obj.get("ends_at") or promo_obj.get("end_at") or ver.get("promotion_refresh_at") or ""
        is_free, disc_prefix = False, ""
        if dl_v is not None:
            if dl_v <= 0.0:
                is_free = True
                if up_v > 1.0: disc_prefix = f"{int(up_v)}X" if abs(up_v - round(up_v)) < 1e-6 else f"{up_v:g}X"
            elif dl_v < 1.0:
                pct = int(round(dl_v * 100))
                if up_v > 1.0:
                    up_lbl = f"{int(up_v)}X" if abs(up_v - round(up_v)) < 1e-6 else f"{up_v:g}X"
                    disc_prefix = f"{up_lbl} {pct}%"
                else: disc_prefix = f"{pct}%"
            elif up_v > 1.0:
                disc_prefix = f"{int(up_v)}X" if abs(up_v - round(up_v)) < 1e-6 else f"{up_v:g}X"
        time_left = format_time_left_rfc(str(end_str)) if end_str else ""
        if is_free and not disc_prefix: disc_tag = time_left
        elif disc_prefix and time_left: disc_tag = f"{disc_prefix} {time_left}"
        else: disc_tag = disc_prefix
        return is_free, disc_tag

    def fetch_page(self, tab='list', cat='all', page=0, query='', only_free=False):
        api_key = (self.cfg.get("api_key") or "").strip()
        if not api_key or "在此填入" in api_key:
            return [], "⚠️ 请先在 h5pt.py 的 SITE_CONFIGS['cola']['api_key'] 填入可乐 PT API Key！", 0, 1
        api_page = page + 1
        params = {"view": "torrents", "sort": "latest", "page": api_page, "page_size": 30}
        if query: params["q"] = query.strip()
        if cat == 'official': params["official"] = "true"
        elif cat in ('tv', 'anime', 'movie', 'variety', 'documentary', 'other'): params["category"] = cat
        try:
            r = requests.get(f"{self.base_url}/api/v1/media", headers=self._api_headers(), params=params, proxies=_proxies_for(self.cfg), timeout=(4, 10))
            if r.status_code != 200: return [], f"可乐 PT API 请求失败 (HTTP {r.status_code})", 0, api_page
            res = r.json()
            total_pages = int(res.get("total_pages") or 1)
            torrents = []
            for grp in (res.get("items") or []):
                media = grp.get("media") or {}
                versions = grp.get("versions") or []
                if not versions: continue
                ver = versions[0]
                tid = str(ver.get("id") or "")
                if not tid: continue
                title = ver.get("release_name") or media.get("original_title") or media.get("title") or f"Torrent #{tid}"
                cn_title, ver_sub, year = media.get("title") or "", ver.get("subtitle") or "", media.get("year") or ""
                if cn_title and ver_sub and cn_title not in ver_sub: subtitle = f"{cn_title} | {ver_sub}"
                elif ver_sub: subtitle = ver_sub
                elif cn_title: subtitle = f"{cn_title} ({year})" if year else cn_title
                else: subtitle = ""
                poster = media.get("poster_url") or ""
                if poster and not poster.startswith("http"): poster = f"{self.base_url}/{poster.lstrip('/')}"
                media_id = ver.get("media_id") or media.get("media_id")
                link = f"{self.base_url}/media/{media_id}" if media_id else f"{self.base_url}/torrents/{tid}"
                is_free, disc_tag = self._parse_promotion(ver.get("promotion") or grp.get("best_promotion"), ver)
                is_hr = bool(ver.get("hit_and_run"))
                tags_api = [str(x).lower() for x in (ver.get("tags") or [])]
                is_official = bool(ver.get("official")) or ("official" in tags_api)
                raw_group = ver.get("release_group") or ""
                if not raw_group:
                    gm = re.search(r'-([A-Za-z0-9@_]+)$', title.strip())
                    if gm: raw_group = gm.group(1)
                douban = f"{float(media['douban_rating']):.1f}" if media.get("douban_rating") and float(media["douban_rating"]) > 0 else ""
                imdb = f"{float(media['imdb_rating']):.1f}" if media.get("imdb_rating") and float(media["imdb_rating"]) > 0 else ""
                tags = []
                res_s = str(ver.get("resolution") or "").upper()
                if res_s in ("2160P", "4K", "1080P", "720P"): tags.append("2160P" if res_s == "4K" else res_s)
                hdr_up = str(ver.get("hdr") or "").upper()
                if "DOLBY VISION" in hdr_up or "DOVI" in hdr_up: tags.append("DV")
                if "HDR VIVID" in hdr_up or "HDRVIVID" in hdr_up: tags.append("HDRVIVID")
                elif "HDR10+" in hdr_up: tags.append("HDR10+")
                elif "HDR10" in hdr_up: tags.append("HDR10")
                elif "HDR" in hdr_up: tags.append("HDR")
                elif "SDR" in hdr_up: tags.append("SDR")
                if ver.get("hfr_fps"): tags.append(f"{ver['hfr_fps']}FPS")
                if ver.get("source"): tags.append(str(ver["source"]))
                if "zh" in (ver.get("subtitles") or []) or "sub_zh" in tags_api: tags.append("中字")
                if "en" in (ver.get("subtitles") or []) or "sub_en" in tags_api: tags.append("英字")
                if "mandarin" in tags_api: tags.append("国语")
                if "cantonese" in tags_api: tags.append("粤语")
                tags = auto_extract_tags(f"{title} {subtitle}", tags)
                top_pri, top_sec, bot_disc, bot_pri, bot_sec = sort_tags(tags)
                torrents.append({
                    "id": tid, "title": title, "subtitle": subtitle, "link": link, "img": poster,
                    "size": format_bytes(ver.get("size_bytes", 0)),
                    "seeders": str(ver.get("seeders") or 0), "leechers": str(ver.get("leechers") or 0),
                    "time_ago": format_time_ago_rfc(ver.get("published_at") or ver.get("created_at") or ""),
                    "is_free": is_free, "disc_tag": disc_tag, "is_hr": is_hr, "is_official": is_official,
                    "douban": douban, "imdb": imdb, "raw_group": raw_group,
                    "top_pri": top_pri, "top_sec": top_sec, "bot_disc": bot_disc, "bot_pri": bot_pri, "bot_sec": bot_sec
                })
            return torrents, None, len(torrents), total_pages
        except Exception as e:
            return [], f"请求可乐 PT API 异常: {str(e)}", 0, api_page

    def fetch_account(self):
        api_key = (self.cfg.get("api_key") or "").strip()
        if not api_key or "在此填入" in api_key: return None, "⚠️ 请先填入可乐 PT API Key"
        try:
            r = requests.get(f"{self.base_url}/api/v1/me/stats", headers=self._api_headers(), proxies=_proxies_for(self.cfg), timeout=(4, 10))
            if r.status_code != 200: return None, f"获取账号信息失败 (HTTP {r.status_code})"
            d = r.json()
            u = d.get("user") or {}
            ratio_raw = d.get("ratio")
            ratio = "∞" if ratio_raw is None else f"{float(ratio_raw):.2f}"
            try: pts = f"{float(d.get('points_balance', 0)):,.2f}"
            except Exception: pts = str(d.get("points_balance", "0"))
            return {
                "username": u.get("username", "可乐会员"),
                "subtitle": f"🔑 API Key 已连接 · {d.get('class_name') or '正式会员'}",
                "stats": [
                    ("瓶盖 (Caps)", pts), ("分享率", ratio),
                    ("总上传", format_bytes(d.get("billed_uploaded_bytes", 0))),
                    ("总下载", format_bytes(d.get("billed_downloaded_bytes", 0))),
                    ("当前做种数", str(d.get("seeding", 0))),
                    ("做种体积", format_bytes(d.get("seeding_bytes", 0))),
                ] + (self._fetch_cola_balance_stat())
            }, None
        except Exception as e:
            return None, f"请求异常: {str(e)}"

    def _fetch_cola_balance_stat(self):
        wc = (self.cfg.get("web_cookie") or "").strip()
        if not wc or "在此填入" in wc:
            return []
        try:
            r = requests.get(f"{self.base_url}/api/v1/me/cola", headers=self._web_headers(), proxies=_proxies_for(self.cfg), timeout=8)
            if r.status_code == 200:
                d = r.json() or {}
                if d.get("balance") is not None:
                    return [("核子可乐", str(d["balance"]))]
        except Exception:
            pass
        return []

    def download_torrent_bytes(self, tid):
        api_key = (self.cfg.get("api_key") or "").strip()
        if not api_key or "在此填入" in api_key: return None, "⚠️ 请先填入可乐 PT API Key"
        try:
            tok_r = requests.post(f"{self.base_url}/api/v1/torrents/{tid}/download-links", headers=self._api_headers(), proxies=_proxies_for(self.cfg), timeout=(4, 10))
            if tok_r.status_code not in (200, 201): return None, f"签发下载链接失败 (HTTP {tok_r.status_code})"
            dl_url = tok_r.json().get("download_url")
            if not dl_url: return None, "接口未返回 download_url"
            dl_r = requests.get(dl_url, proxies=_proxies_for(self.cfg), timeout=(4, 10))
            if dl_r.status_code != 200: return None, f"下载种子文件失败 (HTTP {dl_r.status_code})"
            return dl_r.content, None
        except Exception as e:
            return None, f"下载种子异常: {str(e)}"

    def _web_headers(self, csrf_token="", need_idempotency=False):
        h = {
            "User-Agent": UA_STR,
            "Accept": "application/json",
            "Cookie": (self.cfg.get("web_cookie") or "").strip(),
            "Origin": self.base_url,
            "Referer": f"{self.base_url}/account/cola",
        }
        if csrf_token:
            h["X-CSRF-Token"] = csrf_token
        if need_idempotency:
            h["Idempotency-Key"] = str(uuid.uuid4())
        return h

    def _get_web_csrf(self):
        wc = (self.cfg.get("web_cookie") or "").strip()
        if not wc or "在此填入" in wc:
            return None, "⚠️ 请先在 SITE_CONFIGS['cola']['web_cookie'] 填入可乐网页 Cookie"
        try:
            r = requests.get(f"{self.base_url}/api/v1/me", headers=self._web_headers(), proxies=_proxies_for(self.cfg), timeout=(4, 10))
            if r.status_code in (401, 403):
                return None, "⚠️ 可乐 web_cookie 已失效，请重新从浏览器复制"
            if r.status_code != 200:
                return None, f"读取可乐会话失败 (HTTP {r.status_code})"
            d = r.json() or {}
            csrf = (d.get("session") or {}).get("csrf_token") or d.get("csrf_token") or ""
            return csrf, None
        except Exception as e:
            return None, f"读取可乐会话异常: {str(e)}"

    def do_signin(self):
        """自动领取可乐每日登录 (+3) 与每周签到核子可乐"""
        today = datetime.date.today().isoformat()
        st = AUTO_SIGN_STATE.setdefault(self.site_id, {"date": "", "msg": "待领取", "next_time": ""})
        csrf, err = self._get_web_csrf()
        if err:
            st["msg"] = "Cookie失效"
            return False, err

        proxies = _proxies_for(self.cfg)
        try:
            # 1) 查询当前核子可乐状态
            r_info = requests.get(f"{self.base_url}/api/v1/me/cola", headers=self._web_headers(csrf), proxies=proxies, timeout=(4, 10))
            if r_info.status_code in (401, 403):
                st["msg"] = "Cookie失效"
                return False, "⚠️ 可乐 web_cookie 已失效，请更新"
            info = r_info.json() if r_info.status_code == 200 else {}
            today_info = info.get("today") or {}
            week_info = info.get("week") or {}
            balance = info.get("balance")

            msgs = []
            # 2) 每日登录领核子可乐 (POST /api/v1/me/cola/daily-login)
            if today_info.get("logged_in"):
                earned_d = today_info.get("login_earned")
                msgs.append(f"每日登录: 今日已领{f'(+{earned_d})' if earned_d else ''}")
            else:
                r_dl = requests.post(
                    f"{self.base_url}/api/v1/me/cola/daily-login",
                    headers=self._web_headers(csrf, need_idempotency=True),
                    proxies=proxies, timeout=(4, 10)
                )
                if r_dl.status_code in (200, 201):
                    d_dl = r_dl.json() or {}
                    e_dl = d_dl.get("earned", 0)
                    if isinstance(balance, (int, float)) and isinstance(e_dl, (int, float)):
                        balance += e_dl
                    msgs.append(f"每日登录: 领取成功(+{e_dl})")
                elif r_dl.status_code == 409:
                    msgs.append("每日登录: 今日已领")
                else:
                    msgs.append(f"每日登录: HTTP {r_dl.status_code}")

            # 3) 每周签到领核子可乐 (POST /api/v1/me/cola/checkin)
            week_done = bool(week_info.get("checked_in") or week_info.get("checkin_done") or week_info.get("signed_in"))
            if week_done:
                earned_w = week_info.get("checkin_earned") or week_info.get("earned")
                msgs.append(f"每周签到: 本周已签{f'(+{earned_w})' if earned_w else ''}")
            else:
                r_ck = requests.post(
                    f"{self.base_url}/api/v1/me/cola/checkin",
                    headers=self._web_headers(csrf, need_idempotency=True),
                    proxies=proxies, timeout=(4, 10)
                )
                if r_ck.status_code in (200, 201):
                    d_ck = r_ck.json() or {}
                    e_ck = d_ck.get("earned") or d_ck.get("reward") or d_ck.get("amount") or 0
                    if isinstance(balance, (int, float)) and isinstance(e_ck, (int, float)):
                        balance += e_ck
                    msgs.append(f"每周签到: 签到成功(+{e_ck})")
                elif r_ck.status_code == 409:
                    msgs.append("每周签到: 本周已签")
                else:
                    msgs.append(f"每周签到: HTTP {r_ck.status_code}")

            st["date"] = today
            st["msg"] = "今日已领核子可乐"
            bal_str = f" | 余额: {balance}" if balance is not None else ""
            return True, f"🥤 {' | '.join(msgs)}{bal_str}"
        except Exception as e:
            return False, f"❌ 核子可乐领取异常: {str(e)}"

# ---- 适配器 6：财神 CSPT (支持分类 + 双 RSS 源) ----
class CSPTAdapter(NexusWebAdapter):
    OFFICIAL_GROUPS = {'CSWEB', 'CS', 'UBWEB', 'UB', 'US'}
    BONUS_LABEL = "元宝"
    ACCOUNT_PATH = "/usercp.php"

    def _parse_cspt_chunks(self, raw_html, skip_sticky=False):
        table_start = re.search(r'<table[^>]*class=["\']?[^"\']*torrents[^"\']*["\']?', raw_html, re.I)
        list_html = raw_html[table_start.start():] if table_start else raw_html
        link_pattern = re.compile(r'<a\s+[^>]*href=["\']([^"\']*details\.php\?id=(\d+)[^"\']*)["\'][^>]*>(.*?)</a>', re.I | re.S)
        valid_matches, seen_in_page = [], set()
        for m in link_pattern.finditer(list_html):
            href, tid = m.group(1), m.group(2)
            hl = href.lower()
            if tid == "10011520" or tid in seen_in_page:
                continue
            if any(b in hl for b in ('userdetails', 'comments', 'download', 'bookmark', 'peerlist', 'snatches')):
                continue
            if not re.search(r'(?:^|/)details\.php\?id=\d+', hl):
                continue
            a_soup = BeautifulSoup(m.group(0), BS_PARSER).find('a')
            t_txt = (a_soup.get('title') or a_soup.get_text(strip=True)) if a_soup else ""
            if not t_txt or len(t_txt) < 4:
                continue
            seen_in_page.add(tid)
            valid_matches.append((m.start(), m.end(), tid, t_txt, href))

        torrents = []
        for idx, (start_pos, end_pos, tid, title, href) in enumerate(valid_matches):
            next_start = valid_matches[idx + 1][0] if idx + 1 < len(valid_matches) else len(list_html)
            chunk_html = list_html[max(0, start_pos - 350):min(len(list_html), next_start)]
            after_html = list_html[end_pos:min(len(list_html), next_start)]
            chunk_soup = BeautifulSoup(chunk_html, BS_PARSER)

            if skip_sticky:
                if any(any(w in (img.get('src', '') + img.get('alt', '') + img.get('title', '')).lower() for w in ('sticky', 'pin.gif', '置顶')) for img in chunk_soup.find_all('img')):
                    continue

            link = href if href.startswith('http') else f"{self.base_url}/{href.lstrip('/')}"
            grp_m = re.search(r'-([A-Za-z0-9@_]+)$', title.strip())
            raw_group = grp_m.group(1) if grp_m else ""
            is_official = raw_group.upper() in self.OFFICIAL_GROUPS

            size, seeders, leechers, time_ago = "未知", "0", "0", ""
            after_soup = BeautifulSoup(after_html, BS_PARSER)
            cell_texts = [td.get_text(" ", strip=True) for td in after_soup.find_all('td') if not td.find('td') and td.get_text(" ", strip=True)]
            for i, txt in enumerate(cell_texts):
                sz_m = re.match(r'^(\d+(?:\.\d+)?)\s*([KMGTP]B)$', txt, re.I)
                if sz_m:
                    size = f"{sz_m.group(1)} {sz_m.group(2).upper()}"
                    if i - 1 >= 0:
                        prev_t = re.sub(r'\s+', '', cell_texts[i - 1])
                        if any(u in prev_t for u in ('年', '月', '周', '天', '时', '分', '秒')) or re.match(r'^\d{2,4}-\d{1,2}-\d{1,2}', prev_t):
                            time_ago = prev_t
                    if i + 1 < len(cell_texts):
                        sm = re.search(r'(\d+)', cell_texts[i + 1].replace(',', ''))
                        if sm: seeders = sm.group(1)
                    if i + 2 < len(cell_texts):
                        lm = re.search(r'(\d+)', cell_texts[i + 2].replace(',', ''))
                        if lm: leechers = lm.group(1)
                    break

            if size == "未知":
                plain_after = re.sub(r'\s+', ' ', re.sub(r'<[^>]+>', ' ', after_html))
                cm = re.search(r'(\d+\s*[年月周天时分秒][^\s]{0,6}|\d{4}-\d{2}-\d{2})?\s*(\d+(?:\.\d+)?)\s*([KMGTP]B)\s+(\d+)\s+(\d+)', plain_after, re.I)
                if cm:
                    if cm.group(1) and not time_ago: time_ago = re.sub(r'\s+', '', cm.group(1))
                    size = f"{cm.group(2)} {cm.group(3).upper()}"
                    seeders, leechers = cm.group(4), cm.group(5)

            chunk_text = chunk_soup.get_text(" ", strip=True)
            is_free = bool(re.search(r'(?i)\b(free|2xfree)\b|免费', chunk_text) or re.search(r'(?i)pro_free|free\.gif|2up', chunk_html))
            tags = ['2X'] if re.search(r'(?i)\b2x\b|2up', chunk_text + chunk_html) else []
            tm = re.search(r'(?:免费剩余时间|免费剩余|剩余时间|剩余)[:：\s]*(\d+\s*[年月周天小时分秒钟]+(?:\s*\d+\s*[年月周天小时分秒钟]+)*)', chunk_text)
            disc_tag = ("剩余 " + re.sub(r'\s+', '', tm.group(1))) if tm else ""

            sub_zone_html = after_html
            sz_idx = sub_zone_html.find(size.split()[0]) if size != "未知" else -1
            if sz_idx != -1: sub_zone_html = sub_zone_html[:sz_idx]
            sub_soup = BeautifulSoup(sub_zone_html, BS_PARSER)
            for sp in sub_soup.find_all(['span', 'a']):
                sp_t = sp.get_text(strip=True)
                if sp_t.upper() in TECH_KEYWORDS_UP and sp_t not in tags:
                    tags.append(sp_t)
            subtitle = self._clean_subtitle_from_td(sub_soup, title)

            tags = auto_extract_tags(f"{title} {subtitle}", tags)
            top_pri, top_sec, bot_disc, bot_pri, bot_sec = sort_tags(tags)
            torrents.append({
                'id': tid, 'title': title, 'subtitle': subtitle, 'link': link,
                'img': POSTER_CACHE.get((self.site_id, tid), ""),
                'size': size, 'seeders': seeders, 'leechers': leechers, 'time_ago': time_ago,
                'is_free': is_free, 'disc_tag': disc_tag, 'is_hr': False, 'is_official': is_official,
                'douban': "", 'imdb': "", 'raw_group': raw_group,
                'top_pri': top_pri, 'top_sec': top_sec, 'bot_disc': bot_disc, 'bot_pri': bot_pri, 'bot_sec': bot_sec
            })
        return torrents

    def fetch_page(self, tab='official', cat='all', page=0, query='', only_free=False):
        if not self.cfg.get('cookie') or '在此填入' in self.cfg['cookie']:
            return [], "⚠️ 请先填入财神 PT Cookie！", 0, 99
        skip_sticky = (tab == 'recent')
        params = []
        if tab == 'search' and query:
            params.append(f"incldead=1&spstate=0&inclbookmarked=0&search={urllib.parse.quote(query.strip())}&search_area=0&search_mode=0")
        if cat and cat != 'all': params.append(f"cat={cat}")
        if page > 0: params.append(f"page={page}")
        url = f"{self.base_url}/torrents.php" + (("?" + "&".join(params)) if params else "")
        try:
            resp = HTTP_SESSION.get(url, headers=_headers_for(self.cfg), proxies=_proxies_for(self.cfg))
            if resp.status_code != 200: return [], f"请求失败，状态码: {resp.status_code}", 0, 99
            if "登录" in resp.text and "torrents.php" not in resp.url: return [], "⚠️ Cookie 已失效！请更新", 0, 99
            torrents = self._parse_cspt_chunks(resp.text, skip_sticky=skip_sticky)
            if not torrents:
                torrents = self._parse_standard_table(resp.text, skip_sticky=skip_sticky)
            return torrents, None, len(torrents), 999
        except Exception as e:
            return [], f"请求财神 PT 异常: {str(e)}", 0, 99

# ---- 适配器 7：CarPT (车站，单 RSS 源) ----
class CarPTAdapter(NexusWebAdapter):
    OFFICIAL_GROUPS = {'CARPT', 'UBWEB', 'UB', 'US'}
    BONUS_LABEL = "魔力值"
    ACCOUNT_PATH = "/torrents.php"

    def fetch_page(self, tab='recent', cat='all', page=0, query='', only_free=False):
        if not self.cfg.get('cookie') or '在此填入' in self.cfg['cookie']:
            return [], "⚠️ 请先填入 CarPT Cookie！", 0, 99
        skip_sticky = (tab == 'recent')
        url = f"{self.base_url}/torrents.php"
        if tab == 'search' and query:
            url += f"?incldead=1&spstate=0&inclbookmarked=0&search={urllib.parse.quote(query.strip())}&search_area=0&search_mode=0"
            if page > 0: url += f"&page={page}"
        elif page > 0:
            url += f"?page={page}"
        try:
            resp = HTTP_SESSION.get(url, headers=_headers_for(self.cfg), proxies=_proxies_for(self.cfg))
            if resp.status_code in (403, 503) or "Just a moment" in resp.text: return [], "🚨 遭遇 Cloudflare 拦截，请更新 Cookie", 0, 99
            if "登录" in resp.text and "torrents.php" not in resp.url: return [], "⚠️ Cookie 已失效！请更新", 0, 99
            torrents = self._parse_standard_table(resp.text, skip_sticky=skip_sticky)
            return torrents, None, len(torrents), 999
        except Exception as e:
            return [], f"请求 CarPT 异常: {str(e)}", 0, 99

# ---- 适配器 8：躺平 PT ----
class TangPTAdapter(NexusWebAdapter):
    OFFICIAL_GROUPS = {'TP', 'TPWEB', 'TPAUDIO', 'UB', 'UBWEB', 'US'}
    BONUS_LABEL = "魔力值"
    ACCOUNT_PATH = "/torrents.php"

    def fetch_page(self, tab='recent', cat='all', page=0, query='', only_free=False):
        if not self.cfg.get('cookie') or '在此填入' in self.cfg['cookie']:
            return [], "⚠️ 请先填入躺平 PT Cookie！", 0, 99
        skip_sticky = (tab == 'recent')
        url = f"{self.base_url}/torrents.php"
        if tab == 'search' and query:
            url += f"?incldead=1&spstate=0&inclbookmarked=0&search={urllib.parse.quote(query.strip())}&search_area=0&search_mode=0"
            if page > 0: url += f"&page={page}"
        elif page > 0:
            url += f"?page={page}"
        try:
            resp = HTTP_SESSION.get(url, headers=_headers_for(self.cfg), proxies=_proxies_for(self.cfg))
            if resp.status_code in (403, 503) or "Just a moment" in resp.text: return [], "🚨 遭遇 Cloudflare 拦截，请更新 Cookie", 0, 99
            if "登录" in resp.text and "torrents.php" not in resp.url: return [], "⚠️ Cookie 已失效！请更新", 0, 99
            torrents = self._parse_standard_table(resp.text, skip_sticky=skip_sticky, extract_list_thumb=True)
            return torrents, None, len(torrents), 999
        except Exception as e:
            return [], f"请求躺平 PT 异常: {str(e)}", 0, 99

# ---- 适配器 9：包子 PT ----
class BaoziAdapter(NexusWebAdapter):
    OFFICIAL_GROUPS = {'BAOZI', 'BZWEB', 'LONGWEB'}
    BONUS_LABEL = "魔力值"
    ACCOUNT_PATH = "/index.php"

    def fetch_page(self, tab='recent', cat='all', page=0, query='', only_free=False):
        if not self.cfg.get('cookie') or '在此填入' in self.cfg['cookie']:
            return [], "⚠️ 请先填入包子 PT Cookie！", 0, 99
        skip_sticky = (tab == 'recent')
        url = f"{self.base_url}/torrents.php"
        if tab == 'search' and query:
            url += f"?incldead=1&spstate=0&inclbookmarked=0&search={urllib.parse.quote(query.strip())}&search_area=0&search_mode=0"
            if page > 0: url += f"&page={page}"
        elif page > 0:
            url += f"?page={page}"
        try:
            resp = HTTP_SESSION.get(url, headers=_headers_for(self.cfg), proxies=_proxies_for(self.cfg))
            if resp.status_code in (403, 503) or "Just a moment" in resp.text: return [], "🚨 遭遇 Cloudflare 拦截，请更新 Cookie", 0, 99
            if "登录" in resp.text and "torrents.php" not in resp.url: return [], "⚠️ Cookie 已失效！请更新", 0, 99
            torrents = self._parse_standard_table(resp.text, skip_sticky=skip_sticky)
            return torrents, None, len(torrents), 999
        except Exception as e:
            return [], f"请求包子 PT 异常: {str(e)}", 0, 99

ADAPTER_CLASSES = {
    "audies": AudiencesAdapter,
    "long": LongPTAdapter,
    "mt": MTeamAdapter,
    "zm": ZmPTAdapter,
    "cola": ColaAdapter,
    "cs": CSPTAdapter,
    "car": CarPTAdapter,
    "tp": TangPTAdapter,
    "baozi": BaoziAdapter,
}

ADAPTERS = {
    sid: ADAPTER_CLASSES[sid](sid, cfg)
    for sid, cfg in SITE_CONFIGS.items()
    if cfg.get("enabled") and sid in ADAPTER_CLASSES
}

def get_enabled_sites():
    return [(sid, SITE_CONFIGS[sid]) for sid in SITE_CONFIGS if sid in ADAPTERS]

def _cache_key_for(site_id, tab, cat, query, only_free):
    return (site_id, tab, cat, (query or '').strip(), bool(only_free))

def _hydrate_posters(site_id, torrents):
    out = []
    for it in torrents:
        if not it.get('img'):
            cached_p = POSTER_CACHE.get((site_id, str(it.get('id', ''))), "")
            if cached_p:
                it = dict(it, img=cached_p)
        out.append(it)
    return out

def get_cached_list(site_id, tab, cat, query, only_free):
    key = _cache_key_for(site_id, tab, cat, query, only_free)
    with LIST_CACHE_LOCK:
        entry = LIST_CACHE.get(key)
    if not entry:
        return None, False, 0
    age = time.time() - entry["ts"]
    if age > LIST_STALE_TTL:
        return None, False, age
    return entry, (age <= LIST_FRESH_TTL), age

def fetch_and_cache_page0(site_id, tab, cat, query, only_free):
    ad = ADAPTERS.get(site_id)
    if not ad:
        return [], "未知站点", 0, 1
    torrents, err, raw_count, total_pages = ad.fetch_page(tab=tab, cat=cat, page=0, query=query, only_free=only_free)
    if not err and torrents:
        key = _cache_key_for(site_id, tab, cat, query, only_free)
        with LIST_CACHE_LOCK:
            if len(LIST_CACHE) > 120:
                oldest = sorted(LIST_CACHE.items(), key=lambda kv: kv[1]["ts"])[:30]
                for k, _ in oldest:
                    LIST_CACHE.pop(k, None)
            LIST_CACHE[key] = {"ts": time.time(), "torrents": torrents, "total_pages": total_pages}
    return torrents, err, raw_count, total_pages

def trigger_bg_refresh(site_id, tab, cat, query, only_free):
    key = _cache_key_for(site_id, tab, cat, query, only_free)
    with LIST_CACHE_LOCK:
        if key in LIST_REFRESHING:
            return
        LIST_REFRESHING.add(key)
    def _worker():
        try:
            fetch_and_cache_page0(site_id, tab, cat, query, only_free)
        except Exception:
            pass
        finally:
            with LIST_CACHE_LOCK:
                LIST_REFRESHING.discard(key)
    threading.Thread(target=_worker, daemon=True).start()

def prewarm_sites_on_boot():
    """启动后后台并发预热各站首页第一页，让打开与切站实现毫秒级秒开"""
    time.sleep(1.5)
    ordered = [DEFAULT_SITE] + [sid for sid in SITE_CONFIGS if sid != DEFAULT_SITE and sid in ADAPTERS]
    def _warm_one(sid):
        ad = ADAPTERS.get(sid)
        if not ad:
            return
        cfg = ad.cfg
        cred = (cfg.get("api_key") or cfg.get("cookie") or "").strip()
        if not cred or "在此填入" in cred:
            return
        try:
            fetch_and_cache_page0(sid, cfg["default_tab"], "all", "", False)
        except Exception:
            pass
    try:
        with ThreadPoolExecutor(max_workers=3) as ex:
            for sid in ordered:
                ex.submit(_warm_one, sid)
    except Exception:
        pass

# ================= 4. 后台统一自动签到 + LongPT 每日抽奖 =================
def auto_signin_scheduler():
    time.sleep(6)
    signin_sites = [sid for sid, ad in ADAPTERS.items() if ad.cfg.get("supports_signin")]
    lottery_sites = [sid for sid, ad in ADAPTERS.items() if ad.cfg.get("supports_lottery")]
    if not signin_sites and not lottery_sites:
        return
    for sid in signin_sites:
        AUTO_SIGN_STATE.setdefault(sid, {"date": "", "msg": "待签到", "next_time": ""})
        try: ADAPTERS[sid].do_signin()
        except Exception: pass

    def _rand_lottery_dt(d):
        total_m = random.randint(30, 80)  # 00:30 ~ 01:20
        return datetime.datetime.combine(d, datetime.time(total_m // 60, total_m % 60, random.randint(0, 59)))

    lottery_plan = {}  # sid -> (plan_date, target_dt)
    target_date, target_dt = None, None
    while True:
        try:
            now = datetime.datetime.now()
            today = now.date()
            today_str = today.isoformat()

            # LongPT 每日 00:30~01:20 随机时间自动抽奖
            win_end = datetime.datetime.combine(today, datetime.time(1, 25, 0))
            for sid in lottery_sites:
                done_today = (LOTTERY_DONE_DATE.get(sid) == today_str)
                if done_today or now > win_end:
                    tomorrow = today + datetime.timedelta(days=1)
                    if lottery_plan.get(sid, (None, None))[0] != tomorrow:
                        lt = _rand_lottery_dt(tomorrow)
                        lottery_plan[sid] = (tomorrow, lt)
                        LOTTERY_NEXT_TIME[sid] = lt.strftime("%m-%d %H:%M")
                else:
                    if lottery_plan.get(sid, (None, None))[0] != today:
                        lt = _rand_lottery_dt(today)
                        if lt < now:
                            lt = min(win_end, now + datetime.timedelta(minutes=random.randint(1, 5)))
                        lottery_plan[sid] = (today, lt)
                        LOTTERY_NEXT_TIME[sid] = lt.strftime("%m-%d %H:%M")
                    if now >= lottery_plan[sid][1]:
                        try:
                            ok, _ = ADAPTERS[sid].do_lottery()
                            if not ok:
                                retry_dt = now + datetime.timedelta(minutes=random.randint(5, 10))
                                lottery_plan[sid] = (today, retry_dt)
                                LOTTERY_NEXT_TIME[sid] = retry_dt.strftime("%H:%M 重试")
                        except Exception:
                            pass

            all_done = all(AUTO_SIGN_STATE.get(sid, {}).get("date") == today_str for sid in signin_sites)
            if all_done:
                tomorrow = today + datetime.timedelta(days=1)
                if target_date != tomorrow:
                    target_date = tomorrow
                    h = random.randint(8, 11)
                    m = random.randint(0, 59) if h < 11 else random.randint(0, 30)
                    target_dt = datetime.datetime.combine(tomorrow, datetime.time(h, m, random.randint(0, 59)))
                    nt = target_dt.strftime("%m-%d %H:%M")
                    for sid in signin_sites: AUTO_SIGN_STATE[sid]["next_time"] = nt
            elif target_dt is None or now >= target_dt:
                for sid in signin_sites:
                    if AUTO_SIGN_STATE.get(sid, {}).get("date") != today_str:
                        try: ADAPTERS[sid].do_signin()
                        except Exception: pass
                target_dt = now + datetime.timedelta(minutes=random.randint(20, 40))
        except Exception:
            pass
        time.sleep(60)

if os.environ.get('WERKZEUG_RUN_MAIN') != 'true':
    threading.Thread(target=auto_signin_scheduler, daemon=True).start()
    threading.Thread(target=prewarm_sites_on_boot, daemon=True).start()

def _detect_lan_ip():
    try:
        s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        s.connect(("192.168.2.1", 80))
        ip = s.getsockname()[0]
        s.close()
        return ip
    except Exception:
        return "127.0.0.1"

def _unwrap_rss_proxy_url(u):
    u = (u or "").strip()
    if "/api/rss_proxy?" in u:
        try:
            qs = urllib.parse.parse_qs(urllib.parse.urlparse(u).query)
            if qs.get("url"):
                return qs["url"][0].strip()
        except Exception:
            pass
    return u

def _collect_qbt_feeds(items_dict, prefix=""):
    """递归提取 qB /api/v2/rss/items 返回的所有订阅源: [(path, url, has_error, is_loading)]"""
    res = []
    if not isinstance(items_dict, dict):
        return res
    for k, v in items_dict.items():
        if not isinstance(v, dict):
            continue
        cur_path = f"{prefix}\\{k}" if prefix else k
        if "url" in v and isinstance(v.get("url"), str):
            res.append((cur_path, v["url"].strip(), bool(v.get("hasError")), bool(v.get("isLoading"))))
        else:
            res.extend(_collect_qbt_feeds(v, cur_path))
    return res

def heal_qbt_rss_node(srv_id, force_rebuild=False):
    """巡检并自愈单个 qB 节点的异常/卡死 RSS 订阅（不丢失原有下载规则绑定）"""
    sess, base_url, err = get_qbt_session(srv_id)
    if err:
        return {"ok": False, "msg": err, "total": 0, "err": 0, "refreshed": 0, "rebuilt": 0}
    try:
        r = sess.get(f"{base_url}/api/v2/rss/items", params={"withData": "false"}, timeout=6)
        if r.status_code != 200:
            return {"ok": False, "msg": f"读取订阅列表失败 (HTTP {r.status_code})", "total": 0, "err": 0, "refreshed": 0, "rebuilt": 0}
        feeds = _collect_qbt_feeds(r.json() or {})
        err_cnt, refreshed, rebuilt = 0, 0, 0
        for path, url, has_err, is_loading in feeds:
            fk = (srv_id, path)
            if has_err or (force_rebuild and is_loading):
                err_cnt += 1
                RSS_HEAL_FAILS[fk] = RSS_HEAL_FAILS.get(fk, 0) + 1
                if force_rebuild or RSS_HEAL_FAILS[fk] >= 2:
                    # 连续异常或手动强修：自动执行“原路径删除 + 原 URL 重加”，保留全部规则绑定
                    sess.post(f"{base_url}/api/v2/rss/removeItem", data={"path": path}, timeout=6)
                    time.sleep(0.4)
                    sess.post(f"{base_url}/api/v2/rss/addFeed", data={"url": url, "path": path}, timeout=6)
                    RSS_HEAL_FAILS[fk] = 0
                    rebuilt += 1
                else:
                    # 首次异常：先轻度触发单源刷新
                    sess.post(f"{base_url}/api/v2/rss/refreshItem", data={"itemPath": path}, timeout=6)
                    refreshed += 1
            else:
                RSS_HEAL_FAILS[fk] = 0

        now_s = datetime.datetime.now().strftime("%H:%M")
        if err_cnt == 0:
            msg = f"全部 {len(feeds)} 个订阅正常 ({now_s})"
        else:
            parts = []
            if refreshed: parts.append(f"触发重刷 {refreshed} 个")
            if rebuilt: parts.append(f"自动重建 {rebuilt} 个")
            msg = f"发现 {err_cnt}/{len(feeds)} 个异常，已{'、'.join(parts)} ({now_s})"
        RSS_HEAL_LOG[srv_id] = {"ts": now_s, "total": len(feeds), "err": err_cnt, "msg": msg}
        return {"ok": True, "msg": msg, "total": len(feeds), "err": err_cnt, "refreshed": refreshed, "rebuilt": rebuilt}
    except Exception as e:
        return {"ok": False, "msg": f"巡检异常: {str(e)}", "total": 0, "err": 0, "refreshed": 0, "rebuilt": 0}

def qbt_rss_watchdog():
    """后台守护线程：每 12 分钟自动巡检所有 qB 节点 RSS 状态，超时/卡死自动自愈"""
    time.sleep(25)
    while True:
        for srv_id in list(QBT_SERVERS.keys()):
            try:
                heal_qbt_rss_node(srv_id, force_rebuild=False)
            except Exception:
                pass
            time.sleep(2)
        time.sleep(720)

if os.environ.get('WERKZEUG_RUN_MAIN') != 'true':
    threading.Thread(target=qbt_rss_watchdog, daemon=True).start()

# ================= 5. 共享 qBittorrent 与 Emby/TMDB 年份接口 =================
def get_qbt_session(srv_id):
    cfg = QBT_SERVERS.get(srv_id)
    if not cfg: return None, None, "未找到该 qB 节点配置"
    base_url = cfg['url'].rstrip('/')
    sess = QBT_SESSIONS.get(srv_id)
    if not sess:
        sess = requests.Session()
        QBT_SESSIONS[srv_id] = sess
    try:
        if sess.get(f"{base_url}/api/v2/app/version", timeout=3).status_code == 200:
            return sess, base_url, None
    except Exception:
        pass
    for attempt in range(2):
        try:
            sess = requests.Session()
            QBT_SESSIONS[srv_id] = sess
            login_r = sess.post(
                f"{base_url}/api/v2/auth/login",
                data={"username": cfg.get("username", ""), "password": cfg.get("password", "")},
                headers={"Referer": base_url + "/", "Origin": base_url},
                timeout=5
            )
            if login_r.status_code == 200 and "Ok." in login_r.text:
                return sess, base_url, None
        except Exception as e:
            if attempt == 1: return None, None, f"无法连接 {base_url}: {str(e)}"
    return None, None, "qB 登录失败，请检查账号密码配置"

def _norm_title_cmp(s):
    return re.sub(r'[\s\W_]+', '', (s or '').lower())

def lookup_series_first_year(cn_name="", en_name="", imdb_id="", max_year=""):
    cn_name, en_name, imdb_id = (cn_name or "").strip(), (en_name or "").strip(), (imdb_id or "").strip()
    max_y = int(max_year) if str(max_year or "").isdigit() else 2100
    if not (cn_name or en_name or imdb_id):
        return {"ok": False, "year": "", "source": "", "msg": "缺少剧名参数"}
    cache_key = (imdb_id.lower(), cn_name.lower(), en_name.lower(), max_y)
    if cache_key in SERIES_YEAR_CACHE:
        return SERIES_YEAR_CACHE[cache_key]

    def _valid_year(y_str):
        if not y_str or not str(y_str)[:4].isdigit(): return ""
        yi = int(str(y_str)[:4])
        return str(yi) if 1900 <= yi <= max_y else ""

    terms = []
    if cn_name: terms.append(cn_name)
    if en_name and en_name.lower() != cn_name.lower(): terms.append(en_name)
    norm_terms = {_norm_title_cmp(t) for t in terms if _norm_title_cmp(t)}

    # 1) 本地 Emby（强制直连，严格匹配剧名/原名）
    if EMBY_URL and EMBY_API_KEY:
        emby_base = EMBY_URL.rstrip('/')
        for term in terms:
            try:
                er = requests.get(
                    f"{emby_base}/emby/Items",
                    params={"IncludeItemTypes": "Series", "Recursive": "true", "Fields": "ProductionYear,OriginalTitle", "SearchTerm": term, "Limit": "15", "api_key": EMBY_API_KEY},
                    proxies={"http": None, "https": None}, timeout=3
                )
                if er.status_code == 200:
                    for it in (er.json().get("Items") or []):
                        y = _valid_year(it.get("ProductionYear"))
                        if not y: continue
                        n1, n2 = _norm_title_cmp(it.get("Name")), _norm_title_cmp(it.get("OriginalTitle"))
                        if (n1 and n1 in norm_terms) or (n2 and n2 in norm_terms):
                            res = {"ok": True, "year": y, "source": "Emby", "matched": it.get("Name") or it.get("OriginalTitle") or ""}
                            SERIES_YEAR_CACHE[cache_key] = res
                            return res
            except Exception:
                pass

    # 2) TMDB API（仅 api.themoviedb.org 走 mihomo 代理）
    if TMDB_API_KEY:
        t_proxy_url = TMDB_PROXY.strip()
        t_proxies = {"http": t_proxy_url, "https": t_proxy_url} if t_proxy_url else None
        had_net_err = False
        if imdb_id and imdb_id.lower().startswith("tt"):
            try:
                tr = requests.get(f"https://api.themoviedb.org/3/find/{imdb_id}", params={"api_key": TMDB_API_KEY, "external_source": "imdb_id", "language": "zh-CN"}, proxies=t_proxies, timeout=6)
                if tr.status_code == 200:
                    tvs = tr.json().get("tv_results") or []
                    if tvs:
                        y = _valid_year(tvs[0].get("first_air_date"))
                        if y:
                            res = {"ok": True, "year": y, "source": "TMDB", "matched": tvs[0].get("name") or ""}
                            SERIES_YEAR_CACHE[cache_key] = res
                            return res
            except Exception:
                had_net_err = True

        loose_candidate = None
        for term in terms:
            lang = "zh-CN" if re.search(r'[\u4e00-\u9fa5]', term) else "en-US"
            try:
                tr = requests.get("https://api.themoviedb.org/3/search/tv", params={"api_key": TMDB_API_KEY, "query": term, "language": lang}, proxies=t_proxies, timeout=6)
                if tr.status_code == 200:
                    for it in (tr.json().get("results") or []):
                        y = _valid_year(it.get("first_air_date"))
                        if not y: continue
                        n1, n2 = _norm_title_cmp(it.get("name")), _norm_title_cmp(it.get("original_name"))
                        if (n1 and n1 in norm_terms) or (n2 and n2 in norm_terms):
                            res = {"ok": True, "year": y, "source": "TMDB", "matched": it.get("name") or it.get("original_name") or ""}
                            SERIES_YEAR_CACHE[cache_key] = res
                            return res
                        if loose_candidate is None:
                            loose_candidate = {"ok": True, "year": y, "source": "TMDB(fuzzy)", "matched": it.get("name") or it.get("original_name") or ""}
            except Exception:
                had_net_err = True
        if loose_candidate:
            SERIES_YEAR_CACHE[cache_key] = loose_candidate
            return loose_candidate
        if had_net_err:
            return {"ok": False, "year": "", "source": "", "msg": "TMDB 请求超时或失败，请检查 mihomo 端口配置"}

    res = {"ok": False, "year": "", "source": "", "msg": "未查到第一季年份"}
    SERIES_YEAR_CACHE[cache_key] = res
    return res

# ================= 6. 统一移动端 HTML 模板 =================
HTML_TEMPLATE = """
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover">
    <meta name="theme-color" id="themeColorMeta" content="#ffffff">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <title>{{ site_cfg.name }} · PT 聚合</title>
    <style>
        :root { --bg-color: #faf8f5; --card-bg: #ffffff; --text-main: #27272a; --text-sub: #71717a; --border-color: #ede9e3; --topbar-bg: #ffffff; --icon-bg: {{ site_cfg.icon_bg }}; --primary-color: {{ site_cfg.primary }}; }
        [data-theme="dark"] { --bg-color: #0a1020; --card-bg: #111828; --text-main: #e2e8f0; --text-sub: #94a3b8; --border-color: #1e293b; --topbar-bg: #101727; --icon-bg: {{ site_cfg.icon_bg_dark }}; --primary-color: {{ site_cfg.primary_dark }}; }
        [data-theme="dark"] .badge-toggle { background: #232a3d; color: #94a3b8; }
        [data-theme="dark"] .poster { background-color: #182235; }
        body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif; background-color: var(--bg-color); color: var(--text-main); margin: 0; padding: 0; padding-top: calc({% if show_cats %}95px{% else %}55px{% endif %} + env(safe-area-inset-top, 0px)); }
        .top-bar { position: fixed; top: 0; left: 0; right: 0; height: 50px; background: var(--topbar-bg); display: flex; align-items: center; justify-content: space-between; padding: env(safe-area-inset-top, 0px) 15px 0 15px; box-shadow: 0 1px 3px rgba(0,0,0,0.05); z-index: 100; }
        .menu-btn { width: 22px; height: 16px; cursor: pointer; display: flex; flex-direction: column; justify-content: space-between; }
        .menu-btn span { display: block; height: 2px; width: 100%; background: var(--text-main); border-radius: 2px; }
        .logo { font-weight: 800; font-size: 18px; color: var(--primary-color); display: flex; align-items: center; gap: 5px; cursor: pointer; }
        .theme-half-circle { width: 22px; height: 22px; cursor: pointer; display: flex; align-items: center; justify-content: center; border-radius: 50%; color: var(--text-main); opacity: 0.78; transition: transform 0.35s ease, opacity 0.2s ease; }
        [data-theme="dark"] .theme-half-circle { transform: rotate(180deg); }
        .top-actions { display: flex; align-items: center; gap: 12px; }
        .refresh-icon-btn { background: transparent; border: none; color: var(--text-main); font-size: 18px; line-height: 1; padding: 2px 4px; cursor: pointer; opacity: 0.8; transition: transform 0.35s ease; }
        .refresh-icon-btn.spinning { animation: h5spin 0.7s linear infinite; opacity: 1; color: var(--primary-color); }
        @keyframes h5spin { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
        .skeleton-card { display: flex; gap: 12px; padding: 12px 8px; background: var(--card-bg); border-radius: 8px; margin-bottom: 8px; border-bottom: 1px solid var(--border-color); }
        .sk-box { background: linear-gradient(90deg, var(--border-color) 25%, rgba(160,160,160,0.16) 50%, var(--border-color) 75%); background-size: 200% 100%; animation: skshimmer 1.2s infinite; border-radius: 6px; }
        .sk-poster { width: 92px; height: 130px; flex-shrink: 0; border-radius: 8px; }
        .sk-lines { flex: 1; display: flex; flex-direction: column; gap: 10px; padding: 4px 0; }
        @keyframes skshimmer { 0% { background-position: 200% 0; } 100% { background-position: -200% 0; } }

        .category-bar { position: fixed; top: calc(50px + env(safe-area-inset-top, 0px)); left: 0; right: 0; height: 45px; background: var(--topbar-bg); display: flex; align-items: center; padding: 0 15px; gap: 10px; overflow-x: auto; white-space: nowrap; scrollbar-width: none; z-index: 99; border-bottom: 1px solid var(--border-color); }
        .category-bar::-webkit-scrollbar { display: none; }
        .cat-item { font-size: 13px; color: var(--text-main); text-decoration: none; padding: 6px 14px; border-radius: 20px; background: var(--icon-bg); font-weight: 500; }
        .cat-item.active { background: var(--primary-color); color: #fff; }

        .sidebar { position: fixed; top: 0; left: -280px; bottom: 0; width: 274px; background: var(--card-bg); z-index: 1001; transition: left 0.28s; box-shadow: 2px 0 12px rgba(0,0,0,0.14); padding: calc(14px + env(safe-area-inset-top, 0px)) 0 24px 0; display: flex; flex-direction: column; overflow-y: auto; }
        .sidebar.open { left: 0; }
        .sb-sec-title { font-size: 11px; font-weight: bold; color: var(--text-sub); padding: 6px 16px 8px 16px; letter-spacing: 0.5px; }
        .site-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 7px; padding: 0 14px 12px 14px; border-bottom: 1px solid var(--border-color); margin-bottom: 6px; }
        .site-pill { display: flex; align-items: center; gap: 5px; padding: 7px 9px; border-radius: 10px; text-decoration: none; font-size: 12.5px; font-weight: 600; color: var(--text-main); background: var(--bg-color); border: 1px solid var(--border-color); }
        .site-pill.active { background: var(--primary-color); color: #fff; border-color: var(--primary-color); }
        .menu-item { padding: 13px 20px; font-size: 15px; font-weight: 500; color: var(--text-main); text-decoration: none; display: block; border-bottom: 1px solid var(--border-color); }
        .menu-item.active { color: var(--primary-color); border-left: 4px solid var(--primary-color); background: rgba(128,128,128,0.06); }
        .overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.5); z-index: 1000; opacity: 0; pointer-events: none; transition: opacity 0.28s; }
        .overlay.open { opacity: 1; pointer-events: auto; }
        .container { padding: 5px 10px 10px 10px; }

        .search-bar-row { display: flex; align-items: center; gap: 8px; margin: 5px 5px 12px 5px; }
        .global-search-container { flex: 1; display: flex; gap: 6px; align-items: center; background: var(--card-bg); padding: 4px 5px; border-radius: 20px; border: 1px solid var(--border-color); min-width: 0; }
        .search-input { flex: 1; padding: 7px 12px; border: none; outline: none; font-size: 14px; background: transparent; color: var(--text-main); min-width: 0; }
        .search-btn { background: var(--icon-bg); color: var(--primary-color); border: none; width: 34px; height: 34px; border-radius: 17px; cursor: pointer; flex-shrink: 0; }
        .search-clear-btn { background: transparent; border: none; color: var(--text-sub); width: 30px; height: 30px; border-radius: 15px; font-size: 15px; cursor: pointer; display: inline-flex; align-items: center; justify-content: center; flex-shrink: 0; padding: 0; }
        .free-filter-btn { padding: 8px 11px; border-radius: 20px; font-size: 12px; font-weight: bold; text-decoration: none; border: 1px solid var(--border-color); background: var(--card-bg); color: var(--text-sub); white-space: nowrap; flex-shrink: 0; }
        .free-filter-btn.active { background: #16a34a; color: #fff; border-color: #16a34a; }

        .list-item { display: flex; gap: 12px; padding: 12px 8px; border-bottom: 1px solid var(--border-color); background: var(--card-bg); border-radius: 8px; margin-bottom: 8px; box-shadow: 0 1px 2px rgba(0,0,0,0.05); }
        .poster-wrapper { position: relative; flex-shrink: 0; width: 92px; height: 130px; }
        .poster { width: 100%; height: 100%; object-fit: cover; border-radius: 8px; background-color: #e4e4e7; cursor: pointer; }
        .tag-free { position: absolute; top: 0; left: 0; background: #22c55e; color: #fff; font-size: 10px; font-weight: bold; padding: 2px 6px; border-radius: 8px 0 8px 0; z-index: 10; }
        .info { flex-grow: 1; display: flex; flex-direction: column; overflow: hidden; justify-content: space-between; }
        .title { font-size: 14px; font-weight: bold; margin-bottom: 4px; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; line-height: 1.3; color: var(--text-main); text-decoration: none; }
        .subtitle { font-size: 12px; color: var(--text-sub); line-height: 1.4; display: -webkit-box; -webkit-line-clamp: 1; -webkit-box-orient: vertical; overflow: hidden; margin-bottom: 4px; }

        .stats-and-download { display: flex; justify-content: space-between; align-items: center; gap: 8px; width: 100%; margin-bottom: 4px; }
        .stats-row { font-size: 11px; color: var(--text-sub); display: flex; align-items: center; gap: 5px; overflow-x: auto; white-space: nowrap; scrollbar-width: none; flex: 1; min-width: 0; }
        .stats-row::-webkit-scrollbar { display: none; }
        .stat-item { display: inline-flex; align-items: center; gap: 2px; flex-shrink: 0; }
        .seed-icon { color: #22c55e; font-size: 10px; }
        .leech-icon { color: #ef4444; font-size: 10px; }
        .tags-wrapper { display: flex; flex-direction: column; gap: 5px; margin-top: auto; width: 100%; overflow: hidden; }
        .tags-top, .tags-bottom { display: flex; gap: 5px; overflow-x: auto; white-space: nowrap; align-items: center; scrollbar-width: none; }
        .tags-top:empty, .tags-bottom:empty { display: none; }
        .tags-top::-webkit-scrollbar, .tags-bottom::-webkit-scrollbar { display: none; }
        .secondary-tag { display: none !important; }
        .show-extra .secondary-tag { display: inline-flex !important; }
        .badge-toggle { background: #e5e7eb; color: #6b7280; font-size: 10px; padding: 2px 7px; border-radius: 4px; cursor: pointer; font-weight: bold; flex-shrink: 0; }
        .badge { background: #64748b; color: #fff; font-size: 10px; padding: 2px 6px; border-radius: 4px; flex-shrink: 0; }
        .badge-pri { background: #8b5cf6; color: #fff; font-size: 10px; padding: 2px 6px; border-radius: 4px; flex-shrink: 0; }
        .badge-douban { background: #16a34a; color: #fff; font-size: 10px; padding: 2px 6px; border-radius: 4px; font-weight: bold; flex-shrink: 0; }
        .badge-imdb { background: #eab308; color: #18181b; font-size: 10px; padding: 2px 6px; border-radius: 4px; font-weight: bold; flex-shrink: 0; }
        .badge-discount { background: #ef4444; color: #fff; font-size: 10px; padding: 2px 6px; border-radius: 4px; flex-shrink: 0; }
        .badge-hr { background: #18181b; color: #f87171; border: 1px solid #ef4444; font-size: 10px; padding: 1px 5px; border-radius: 4px; font-weight: bold; flex-shrink: 0; }
        .badge-tech { background: #0ea5e9; color: #fff; font-size: 10px; padding: 2px 6px; border-radius: 4px; flex-shrink: 0; }
        .badge-lang { background: #10b981; color: #fff; font-size: 10px; padding: 2px 6px; border-radius: 4px; flex-shrink: 0; }
        .badge-group { background: #ec4899; color: #fff; font-size: 10px; padding: 2px 5px; border-radius: 4px; font-weight: bold; flex-shrink: 0; }
        .badge-official { background: linear-gradient(135deg, #2563eb 0%, #3b82f6 100%); color: #fff; font-size: 10px; padding: 2px 5px; border-radius: 4px; font-weight: bold; flex-shrink: 0; }
        .download-btn { background: var(--primary-color); color: #fff; font-size: 11px; padding: 3px 9px; border-radius: 4px; font-weight: bold; border: none; cursor: pointer; flex-shrink: 0; }

        /* 紧凑单屏底部滑出式多功能面板 */
        .qbt-modal-mask { position: fixed; inset: 0; background: rgba(0,0,0,0.55); z-index: 2000; opacity: 0; pointer-events: none; transition: opacity 0.25s; }
        .qbt-modal-mask.open { opacity: 1; pointer-events: auto; }
        .qbt-sheet { position: fixed; left: 0; right: 0; bottom: -100%; background: var(--card-bg); border-radius: 16px 16px 0 0; padding: 12px 14px 16px 14px; z-index: 2001; transition: bottom 0.28s cubic-bezier(0.2, 0.8, 0.2, 1); max-height: 92vh; overflow-y: auto; box-shadow: 0 -4px 20px rgba(0,0,0,0.18); }
        .qbt-sheet.open { bottom: 0; }
        .qbt-sheet-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; }
        .qbt-sheet-title { font-size: 13px; font-weight: bold; color: var(--text-main); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; max-width: 88%; }
        .qbt-close { font-size: 18px; color: var(--text-sub); cursor: pointer; padding: 0 4px; }
        .mode-tabs { display: flex; background: var(--bg-color); padding: 3px; border-radius: 9px; border: 1px solid var(--border-color); margin-bottom: 8px; }
        .mode-tab { flex: 1; text-align: center; padding: 6px 0; font-size: 12.5px; font-weight: bold; border-radius: 7px; cursor: pointer; color: var(--text-sub); }
        .mode-tab.active { background: var(--primary-color); color: #fff; }
        .qbt-sec-lbl { font-size: 11.5px; font-weight: bold; color: var(--text-sub); margin: 8px 0 4px 0; display: flex; justify-content: space-between; align-items: center; }
        .qbt-pills { display: flex; flex-wrap: wrap; gap: 5px; }
        .qbt-pills.qbt-row-single { flex-wrap: nowrap; overflow-x: auto; scrollbar-width: none; }
        .qbt-pills.qbt-row-single::-webkit-scrollbar { display: none; }
        .qbt-pill { font-size: 11.5px; padding: 4px 9px; border-radius: 14px; background: var(--bg-color); color: var(--text-main); border: 1px solid var(--border-color); cursor: pointer; user-select: none; white-space: nowrap; }
        .qbt-pill.srv-pill { flex: 1; text-align: center; padding: 4px 6px; }
        .qbt-pill.active { background: var(--primary-color); color: #fff; border-color: var(--primary-color); font-weight: bold; }
        .qbt-pill.wash-pill.active { background: #8b5cf6; border-color: #8b5cf6; }
        .qbt-pill.upload-pill.active { background: #10b981; border-color: #10b981; }
        .qbt-pill.idle-pill.active { background: #0284c7; border-color: #0284c7; color: #fff; font-weight: bold; }
        .qbt-pill.feed-pill.active { background: #10b981; border-color: #10b981; color: #fff; }
        .qbt-tag-groups { display: flex; flex-direction: column; gap: 4px; margin-bottom: 5px; }
        .tag-group-box { border: 1px solid var(--border-color); border-radius: 9px; background: var(--bg-color); overflow: hidden; }
        .tag-group-hdr { display: flex; justify-content: space-between; align-items: center; padding: 5px 10px; font-size: 11.5px; font-weight: bold; color: var(--text-sub); cursor: pointer; user-select: none; }
        .tag-group-hdr-right { display: flex; align-items: center; gap: 6px; font-size: 11px; font-weight: normal; }
        .tag-group-picked { background: var(--primary-color); color: #fff; padding: 1px 6px; border-radius: 10px; font-size: 10px; font-weight: bold; max-width: 140px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
        .tag-group-body { display: none; flex-wrap: wrap; gap: 6px; padding: 6px 8px 8px 8px; border-top: 1px solid var(--border-color); background: var(--card-bg); }
        .tag-group-box.open .tag-group-body { display: flex; }
        .tag-group-box.open .tag-group-arrow { transform: rotate(180deg); }
        .tag-group-arrow { display: inline-block; transition: transform 0.2s; font-size: 10px; }
        .qbt-pill.spec-pill.active { background: #0ea5e9; border-color: #0ea5e9; }
        .qbt-input { width: 100%; box-sizing: border-box; padding: 8px 11px; border-radius: 8px; border: 1px solid var(--border-color); background: var(--bg-color); color: var(--text-main); font-size: 12px; margin-top: 4px; outline: none; font-family: monospace; }
        .qbt-check-row { display: flex; align-items: center; justify-content: space-between; margin-top: 10px; font-size: 12px; color: var(--text-main); background: var(--bg-color); padding: 8px 12px; border-radius: 8px; border: 1px solid var(--border-color); }
        .qbt-actions { display: flex; gap: 10px; margin-top: 10px; }
        .qbt-submit-btn { flex: 1; background: var(--primary-color); color: #fff; border: none; padding: 9px; border-radius: 8px; font-size: 13.5px; font-weight: bold; cursor: pointer; }
        .push-opt-row { display: flex; align-items: center; justify-content: space-between; gap: 8px; margin-top: 8px; padding: 7px 10px; border-radius: 8px; background: var(--bg-color); border: 1px solid var(--border-color); font-size: 12px; }
        .push-pause-lbl { display: inline-flex; align-items: center; gap: 6px; cursor: pointer; user-select: none; color: var(--text-main); font-weight: 500; }
        .pick-files-btn { background: var(--icon-bg); color: var(--primary-color); border: 1px solid var(--border-color); padding: 4px 10px; border-radius: 14px; font-size: 11.5px; font-weight: bold; cursor: pointer; white-space: nowrap; }
        .pick-files-btn.active { background: var(--primary-color); color: #fff; border-color: var(--primary-color); }
        .file-picker-box { display: none; margin-top: 6px; border: 1px solid var(--border-color); border-radius: 10px; background: var(--bg-color); padding: 8px; }
        .file-picker-tools { display: flex; flex-wrap: wrap; gap: 5px; align-items: center; margin-bottom: 6px; }
        .fp-mini-btn { font-size: 11px; padding: 3px 8px; border-radius: 10px; border: 1px solid var(--border-color); background: var(--card-bg); color: var(--text-main); cursor: pointer; }
        .fp-range-inp { flex: 1; min-width: 105px; padding: 4px 8px; border-radius: 8px; border: 1px solid var(--border-color); background: var(--card-bg); color: var(--text-main); font-size: 11.5px; outline: none; }
        .fp-summary { font-size: 11px; color: var(--text-sub); margin-bottom: 5px; display: flex; justify-content: space-between; }
        .file-picker-list { max-height: 210px; overflow-y: auto; display: flex; flex-direction: column; gap: 4px; }
        .fp-row { display: flex; align-items: center; gap: 7px; padding: 5px 7px; border-radius: 7px; background: var(--card-bg); border: 1px solid var(--border-color); font-size: 11.5px; cursor: pointer; }
        .fp-row input { width: 15px; height: 15px; flex-shrink: 0; margin: 0; }
        .fp-name { flex: 1; min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; color: var(--text-main); }
        .fp-size { font-size: 10.5px; color: var(--text-sub); flex-shrink: 0; }
        .qbt-direct-link { padding: 9px 14px; border-radius: 8px; background: var(--bg-color); color: var(--text-sub); font-size: 12.5px; text-decoration: none; border: 1px solid var(--border-color); text-align: center; font-weight: 500; }

        .rss-card { background: var(--card-bg); border-radius: 10px; padding: 14px; margin-bottom: 10px; border: 1px solid var(--border-color); }
        .rss-card-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 6px; }
        .rss-rule-name { font-size: 15px; font-weight: bold; color: var(--text-main); }
        .rss-meta { font-size: 12px; color: var(--text-sub); line-height: 1.6; word-break: break-all; }
        .rss-regex-box { background: var(--bg-color); padding: 6px 8px; border-radius: 6px; font-family: monospace; font-size: 11px; color: var(--primary-color); margin: 6px 0; border: 1px solid var(--border-color); word-break: break-all; }
        .rss-del-btn { background: #fee2e2; color: #dc2626; border: none; padding: 4px 10px; border-radius: 6px; font-size: 12px; font-weight: bold; cursor: pointer; }
        .rss-toggle-btn { background: #dcfce7; color: #15803d; border: none; padding: 4px 10px; border-radius: 6px; font-size: 12px; font-weight: bold; cursor: pointer; margin-right: 6px; }
        .rss-toggle-btn.off { background: #f4f4f5; color: #71717a; }

        .account-box { background: var(--card-bg); border-radius: 12px; padding: 24px 20px; text-align: center; border: 1px solid var(--border-color); margin-top: 20px; }
        .avatar { width: 70px; height: 70px; background: var(--primary-color); color: #fff; border-radius: 35px; line-height: 70px; font-size: 26px; font-weight: bold; margin: 0 auto 10px; }
        .stat-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin-top: 20px; }
        .stat-val { font-size: 18px; font-weight: bold; color: var(--primary-color); margin-bottom: 4px; }
        .stat-lbl { font-size: 12px; color: var(--text-sub); }
        .sign-status-pill { display: inline-flex; align-items: center; gap: 4px; font-size: 12px; padding: 4px 12px; border-radius: 16px; background: #fef3c7; color: #d97706; font-weight: bold; margin-top: 10px; }
        .sign-status-pill.done { background: #dcfce7; color: #15803d; }
        .btn-signin { background: var(--primary-color); color: #fff; width: 100%; padding: 11px; font-size: 15px; border-radius: 8px; font-weight: bold; margin-top: 16px; border: none; cursor: pointer; }
        .btn-lottery { background: linear-gradient(135deg, #8b5cf6 0%, #6366f1 100%); color: #fff; width: 100%; padding: 11px; font-size: 15px; border-radius: 8px; font-weight: bold; margin-top: 10px; border: none; cursor: pointer; }
        .alert-error { background: #fee2e2; color: #b91c1c; padding: 15px; border-radius: 8px; font-weight: bold; margin: 10px 5px; text-align: center; }
        .load-more { text-align: center; padding: 15px; margin: 16px 5px; background: var(--card-bg); border-radius: 8px; border: 1px solid var(--border-color); cursor: pointer; color: var(--primary-color); font-weight: bold; font-size: 13px; }
    </style>
</head>
<body>
    <script>
        const SITE_ID = "{{ site_id }}";
        const SITE_BASE_PATH = "/s/" + SITE_ID;
        const USE_DETAIL_PAGE = {{ 'true' if site_cfg.use_detail_page else 'false' }};
        const ASYNC_INIT = {{ 'true' if async_init else 'false' }};
        if ('scrollRestoration' in history) { history.scrollRestoration = 'manual'; }
        const LIST_SNAP_KEY = 'h5pt_snap_' + location.pathname + location.search;
        const DETAIL_BACK_KEY = 'h5pt_detail_back_' + location.pathname + location.search;

        function setTheme(theme) {
            const isDark = (theme === 'dark');
            if (isDark) document.documentElement.setAttribute('data-theme', 'dark');
            else document.documentElement.removeAttribute('data-theme');
            const tc = document.getElementById('themeColorMeta');
            if (tc) tc.setAttribute('content', isDark ? '#101727' : '#ffffff');
        }
        setTheme(localStorage.getItem('h5pt_theme') || 'light');
        window.toggleTags = function(btn) {
            const wrapper = btn.closest('.tags-wrapper');
            wrapper.classList.toggle('show-extra');
            btn.innerText = wrapper.classList.contains('show-extra') ? '收起 ▴' : '... ▾';
        };
        function toggleMenu() {
            document.getElementById('sidebar').classList.toggle('open');
            document.getElementById('overlay').classList.toggle('open');
        }
        function cycleTheme() {
            let t = localStorage.getItem('h5pt_theme') === 'dark' ? 'light' : 'dark';
            localStorage.setItem('h5pt_theme', t);
            setTheme(t);
        }
        function syncSearchClearBtn() {
            const inp = document.getElementById('siteSearchInput');
            const btn = document.getElementById('searchClearBtn');
            if (inp && btn) btn.style.display = inp.value.length > 0 ? 'inline-flex' : 'none';
        }
        function clearSiteSearch() {
            const inp = document.getElementById('siteSearchInput');
            if (inp) inp.value = '';
            syncSearchClearBtn();
            const sp = new URLSearchParams(window.location.search);
            if ((sp.get('q') || '').trim() || sp.get('tab') === 'search') {
                const cat = sp.get('cat') || 'all';
                const fq = sp.get('free') === '1' ? '&free=1' : '';
                window.location.href = SITE_BASE_PATH + '/?tab={{ site_cfg.default_tab }}&cat=' + encodeURIComponent(cat) + fq;
            } else if (inp) {
                inp.focus();
            }
        }
    </script>

    <div class="top-bar">
        <div class="menu-btn" onclick="toggleMenu()"><span></span><span></span><span></span></div>
        <div class="logo" onclick="toggleMenu()">{{ site_cfg.icon }} {{ site_cfg.name }} <span style="font-size:11px;opacity:0.65;">▾</span></div>
        <div class="top-actions">
            {% if tab not in ['rss', 'account'] %}
            <button type="button" id="topRefreshBtn" class="refresh-icon-btn" onclick="forceRefreshList()" title="强制刷新最新列表">↻</button>
            {% endif %}
            <div class="theme-half-circle" onclick="cycleTheme()" title="切换深浅模式">
                <svg viewBox="0 0 24 24" width="16" height="16">
                    <circle cx="12" cy="12" r="8.5" fill="none" stroke="currentColor" stroke-width="1.05"/>
                    <path d="M 12 3.5 A 8.5 8.5 0 0 0 12 20.5 Z" fill="currentColor" fill-opacity="0.72"/>
                </svg>
            </div>
        </div>
    </div>

    {% if show_cats %}
    {% set fq = '&free=1' if only_free else '' %}
    <div class="category-bar">
        {% for c_key, c_name in site_cfg.categories %}
        <a href="/s/{{ site_id }}/?tab={{ site_cfg.default_tab if tab == 'search' else tab }}&cat={{ c_key }}{{ fq }}" class="cat-item {% if cat == c_key %}active{% endif %}">{{ c_name }}</a>
        {% endfor %}
    </div>
    {% endif %}

    <div class="overlay" id="overlay" onclick="toggleMenu()"></div>
    <div class="sidebar" id="sidebar">
        <div class="sb-sec-title">🌐 切换站点 (9合1)</div>
        <div class="site-grid">
            {% for sid, scfg in enabled_sites %}
            <a href="/s/{{ sid }}/" class="site-pill {% if sid == site_id %}active{% endif %}">
                <span>{{ scfg.icon }}</span><span>{{ scfg.short_name }}</span>
            </a>
            {% endfor %}
        </div>
        <div class="sb-sec-title">{{ site_cfg.icon }} {{ site_cfg.short_name }} 导航</div>
        {% for t_key, t_lbl in site_cfg.nav_tabs %}
        <a href="/s/{{ site_id }}/?tab={{ t_key }}&cat={{ cat }}" class="menu-item {% if tab == t_key %}active{% endif %}">{{ t_lbl }}</a>
        {% endfor %}
        <a href="/s/{{ site_id }}/?tab=rss" class="menu-item {% if tab == 'rss' %}active{% endif %}">📡 RSS 订阅规则</a>
        <a href="/s/{{ site_id }}/?tab=account" class="menu-item {% if tab == 'account' %}active{% endif %}">👤 我的帐号</a>
    </div>

    <!-- 🚀 底部多功能面板 -->
    <div class="qbt-modal-mask" id="qbtMask" onclick="closeQbtModal()"></div>
    <div class="qbt-sheet" id="qbtSheet">
        <div class="qbt-sheet-header">
            <div class="qbt-sheet-title" id="qbtSheetTitle">操作面板</div>
            <div class="qbt-close" onclick="closeQbtModal()">✕</div>
        </div>
        <div class="mode-tabs">
            <div class="mode-tab active" id="modeTabPush" onclick="switchModalMode('push')">🚀 单集立即推送</div>
            <div class="mode-tab" id="modeTabRss" onclick="switchModalMode('rss')">📡 精准 RSS 追更</div>
        </div>

        <div class="qbt-sec-lbl">
            <span>1. 选择目标 qBittorrent 节点</span>
            <span id="qbtConnStatus" style="font-weight:normal; font-size:11px;"></span>
        </div>
        <div class="qbt-pills qbt-row-single" id="qbtServerPills">
            {% for sid, scfg in qbt_servers.items() %}
            <div class="qbt-pill srv-pill" data-srv="{{ sid }}" title="{{ scfg.name }}" onclick="selectQbtServer('{{ sid }}')">{{ sid }} 节点</div>
            {% endfor %}
        </div>

        <div class="qbt-sec-lbl">
            <span>2. 选择分类 (自动同步所选节点)</span>
            <span id="qbtCatPath" style="font-weight:normal; font-size:11px; max-width:52%; overflow:hidden; text-overflow:ellipsis; white-space:nowrap;"></span>
        </div>
        <div class="qbt-pills" id="qbtCatPills">
            <div class="qbt-pill active" data-cat="" onclick="selectQbtCat('', '')">不设分类(默认路径)</div>
        </div>
        <div class="qbt-tag-groups" id="qbtOldCatWrap" style="margin-top:6px;"></div>

        <div class="qbt-sec-lbl"><span>3. 附加标签 (洗码 / 上传网盘 / 版本 组内自动互斥替换)</span></div>
        <div class="qbt-pills qbt-row-single" id="qbtQuickTagPills" style="margin-bottom:5px;">
            <div class="qbt-pill wash-pill" data-wash="洗码" onclick="selectWashTag('洗码')">洗码</div>
            <div class="qbt-pill wash-pill" data-wash="全洗码" onclick="selectWashTag('全洗码')">全洗码</div>
            <div class="qbt-pill upload-pill active" data-upload="" onclick="selectUploadTag('')">只传189</div>
            <div class="qbt-pill upload-pill" data-upload="只传139" onclick="selectUploadTag('只传139')">只传139</div>
            <div class="qbt-pill upload-pill" data-upload="双传" onclick="selectUploadTag('双传')">双传</div>
            <div class="qbt-pill upload-pill" data-upload="不上传" onclick="selectUploadTag('不上传')">不上传</div>
        </div>
        <div class="qbt-pills qbt-row-single" id="qbtIdleUploadRow" style="margin-bottom:6px;">
            <div class="qbt-pill idle-pill" data-qbtag="闲时" onclick="toggleInputTag('闲时')">闲时</div>
            <div class="qbt-pill idle-pill" data-qbtag="S=1" onclick="toggleInputTag('S=1')">S=1</div>
            <div class="qbt-pill idle-pill active" data-qbtag="去组" onclick="toggleInputTag('去组')">去组</div>
            <div class="qbt-pill idle-pill" data-qbtag="入池" onclick="toggleInputTag('入池')">入池</div>
        </div>
        <div class="qbt-tag-groups" id="qbtTagPills"></div>
        <input type="text" id="qbtCustomTags" class="qbt-input" value="去组" oninput="onCustomTagsInput()">

        <div id="pushOptionsZone">
            <div class="push-opt-row">
                <label class="push-pause-lbl">
                    <input type="checkbox" id="qbtPausedCheck" style="width:16px; height:16px; margin:0;">
                    <span>⏸️ 推送后暂停 (不自动下载)</span>
                </label>
                <button type="button" class="pick-files-btn" id="qbtPickFilesBtn" onclick="toggleTorrentFilePicker()">📂 选择集数/文件</button>
            </div>
            <div class="file-picker-box" id="qbtFilePickerBox">
                <div class="file-picker-tools">
                    <button type="button" class="fp-mini-btn" onclick="batchSelectFiles('all')">全选</button>
                    <button type="button" class="fp-mini-btn" onclick="batchSelectFiles('none')">全不选</button>
                    <button type="button" class="fp-mini-btn" onclick="batchSelectFiles('invert')">反选</button>
                    <button type="button" class="fp-mini-btn" onclick="batchSelectFiles('video')">仅视频</button>
                    <input type="text" id="fpRangeInput" class="fp-range-inp" placeholder="快选集数如 1-5,8,12">
                    <button type="button" class="fp-mini-btn" style="background:var(--primary-color);color:#fff;border-color:var(--primary-color);" onclick="applyFileRange()">选中</button>
                </div>
                <div class="fp-summary" id="fpSummary">正在解析种子文件列表...</div>
                <div class="file-picker-list" id="qbtFilePickerList"></div>
            </div>
        </div>

        <div id="rssConfigZone" style="display:none;">
            <div id="rssMultiFeedBox" style="display:none;">
                <div class="qbt-sec-lbl"><span>4. 选择绑定的固定订阅源 (电视剧 / 动漫)</span></div>
                <div class="qbt-pills" id="rssFeedPills"></div>
            </div>
            <div class="qbt-sec-lbl">
                <span>规则名称 & 剧名/集数核心</span>
                <span id="rssFeedHint" style="font-weight:normal; font-size:11px;"></span>
            </div>
            <input type="text" id="rssRuleName" class="qbt-input" placeholder="纯中文剧名 (最多附带1个版本)">
            <input type="text" id="rssShowCore" class="qbt-input" placeholder="英文剧名.*E\\d+" oninput="rebuildRssRegex()">
            <div class="qbt-sec-lbl"><span>精准分辨率 / 色彩版本 / 制作组锁定 (支持多选)</span></div>
            <div class="qbt-pills" id="rssSpecPills"></div>
            <div class="qbt-sec-lbl"><span>最终正则预览 (mustContain，支持手动微调)</span></div>
            <input type="text" id="rssFinalRegex" class="qbt-input">
            <div class="qbt-sec-lbl"><span>排除关键词 (mustNotContain，未选中版本自动拉黑)</span></div>
            <input type="text" id="rssExcludeRegex" class="qbt-input" value="合集|Complete|Pack|全集|招募">
            <div class="qbt-check-row">
                <span>启用智能集数过滤 (Smart Filter 防同集重下)</span>
                <input type="checkbox" id="rssSmartFilter" style="width:18px; height:18px;">
            </div>
        </div>

        <div class="qbt-actions">
            <button class="qbt-submit-btn" id="qbtSubmitBtn" onclick="handleModalSubmit()">🚀 立即推送到 qB</button>
            <a id="qbtDirectBtn" href="#" class="qbt-direct-link">原文件</a>
        </div>
    </div>

    <div class="container">
        {% if tab not in ['rss', 'account'] %}
        <div class="search-bar-row">
            <form class="global-search-container" action="/s/{{ site_id }}/" method="GET">
                <input type="hidden" name="tab" value="search">
                <input type="hidden" name="cat" value="{{ cat }}">
                {% if only_free %}<input type="hidden" name="free" value="1">{% endif %}
                <input type="text" id="siteSearchInput" name="q" class="search-input" placeholder="{{ site_cfg.search_placeholder }}" value="{{ query }}" oninput="syncSearchClearBtn()">
                <button type="button" id="searchClearBtn" class="search-clear-btn" title="清除搜索" style="display:{{ 'inline-flex' if query else 'none' }};" onpointerdown="event.preventDefault()" onclick="clearSiteSearch()">✕</button>
                <button type="submit" class="search-btn">🔍</button>
            </form>
            {% if site_cfg.supports_free_filter %}
            <a href="/s/{{ site_id }}/?tab={{ tab }}&cat={{ cat }}{% if query %}&q={{ query|urlencode }}{% endif %}{% if not only_free %}&free=1{% endif %}" class="free-filter-btn {% if only_free %}active{% endif %}">{% if only_free %}✓ {% endif %}仅看Free</a>
            {% endif %}
        </div>
        {% endif %}

        {% if error %}<div class="alert-error">{{ error }}</div>{% endif %}

        {% if tab == 'rss' %}
            <div style="margin: 8px 4px 12px 4px;">
                <div style="font-size:13px; font-weight:bold; color:var(--text-sub); margin-bottom:8px;">选择要查看的 qBittorrent 节点：</div>
                <div class="qbt-pills" id="rssManageNodes">
                    {% for sid, scfg in qbt_servers.items() %}
                    <div class="qbt-pill {% if loop.first %}active{% endif %}" data-srv="{{ sid }}" onclick="loadNodeRssRules('{{ sid }}')">{{ scfg.name }}</div>
                    {% endfor %}
                </div>
            </div>
            <div id="rssHealthBar" class="rss-card" style="padding:10px 12px; display:none;">
                <div style="font-size:12.5px; font-weight:bold; margin-bottom:8px;" id="rssHealthText"></div>
                <div style="display:flex; gap:8px; flex-wrap:wrap;">
                    <button type="button" class="rss-toggle-btn" style="margin:0; padding:6px 11px;" onclick="healCurrentRss(true)">🩺 一键重建异常订阅</button>
                    <button type="button" class="rss-toggle-btn" style="margin:0; padding:6px 11px; background:#dbeafe; color:#1d4ed8;" onclick="migrateCurrentRssProxy()">🛡️ 订阅切本机防超时中转</button>
                </div>
            </div>
            <div id="rssRulesContainer" style="margin-top:10px;">
                <div style="text-align:center; padding:30px; color:var(--text-sub);">正在加载节点订阅规则...</div>
            </div>
            <script>
                let currentRssNodeId = localStorage.getItem('h5pt_qbt_srv_' + SITE_ID) || '188';
                let detectedLanBase = '';
                document.addEventListener("DOMContentLoaded", function() {
                    loadNodeRssRules(currentRssNodeId);
                });
                function healCurrentRss(forceRebuild) {
                    const txt = document.getElementById('rssHealthText');
                    if (txt) txt.innerText = '🩺 正在巡检并修复异常订阅源...';
                    fetch('/api/qbt/rss/heal', { method: 'POST', headers: {'Content-Type': 'application/json'}, body: JSON.stringify({server: currentRssNodeId, force: forceRebuild}) })
                        .then(r => r.json()).then(d => { alert((d.ok ? '✅ ' : '❌ ') + d.msg); loadNodeRssRules(currentRssNodeId); })
                        .catch(() => alert('❌ 请求失败'));
                }
                function migrateCurrentRssProxy() {
                    const lanBase = prompt('确认本机 h5pt 局域网地址（供 qB 访问中转 RSS）：', detectedLanBase || ('http://' + location.host));
                    if (!lanBase) return;
                    fetch('/api/qbt/rss/migrate_proxy', { method: 'POST', headers: {'Content-Type': 'application/json'}, body: JSON.stringify({server: currentRssNodeId, lanBase: lanBase.trim()}) })
                        .then(r => r.json()).then(d => { alert((d.ok ? '✅ ' : '❌ ') + d.msg); loadNodeRssRules(currentRssNodeId); })
                        .catch(() => alert('❌ 切换中转请求失败'));
                }
                function loadNodeRssRules(srvId) {
                    currentRssNodeId = srvId;
                    localStorage.setItem('h5pt_qbt_srv_' + SITE_ID, srvId);
                    document.querySelectorAll('#rssManageNodes .qbt-pill').forEach(el => el.classList.toggle('active', el.getAttribute('data-srv') === srvId));
                    const box = document.getElementById('rssRulesContainer');
                    const hBar = document.getElementById('rssHealthBar');
                    box.innerHTML = '<div style="text-align:center; padding:30px; color:var(--text-sub);">正在读取 qB RSS 规则...</div>';
                    fetch('/api/qbt/rss/rules?server=' + encodeURIComponent(srvId))
                        .then(r => r.json())
                        .then(d => {
                            if (!d.ok) { if (hBar) hBar.style.display = 'none'; box.innerHTML = `<div style="text-align:center; color:#ef4444; padding:20px;">⚠️ ${d.msg}</div>`; return; }
                            detectedLanBase = d.lan_base || '';
                            if (hBar) {
                                hBar.style.display = 'block';
                                const errPart = d.feed_err > 0 ? `<span style="color:#dc2626;">⚠️ ${d.feed_err} 个超时异常 (${(d.feed_err_names||[]).join('、')})</span>` : `<span style="color:#15803d;">🟢 ${d.feed_total||0} 个订阅源正常</span>`;
                                const pxPart = d.feed_proxied > 0 ? ` · 🛡️已中转 ${d.feed_proxied}/${d.feed_total}` : '';
                                document.getElementById('rssHealthText').innerHTML = `${errPart}${pxPart} <span style="font-weight:normal;font-size:11px;color:var(--text-sub);">(后台每12分钟自动自愈)</span>`;
                            }
                            const rules = d.rules || [];
                            if (rules.length === 0) { box.innerHTML = `<div style="text-align:center; color:var(--text-sub); padding:30px;">该节点暂无 RSS 自动下载规则</div>`; return; }
                            box.innerHTML = rules.map(r => {
                                const safeName = r.name.replace(/'/g, "\\\\'");
                                return `<div class="rss-card">
                                    <div class="rss-card-top">
                                        <div class="rss-rule-name">${r.enabled ? '🟢' : '⏸️'} ${r.name}</div>
                                        <div>
                                            <button class="rss-toggle-btn ${r.enabled ? '' : 'off'}" onclick="toggleRssRule('${srvId}', '${safeName}', ${!r.enabled})">${r.enabled ? '运行中' : '已暂停'}</button>
                                            <button class="rss-del-btn" onclick="deleteRssRule('${srvId}', '${safeName}')">删除</button>
                                        </div>
                                    </div>
                                    <div class="rss-meta">📡 源: <b>${r.feedLabel || '全部源'}</b> &nbsp;|&nbsp; 📁 分类: <b>${r.assignedCategory || '未设'}</b> &nbsp;|&nbsp; 🏷️ 标签: <b>${(r.torrentParams && r.torrentParams.tags ? r.torrentParams.tags.join(',') : '') || '无'}</b></div>
                                    <div class="rss-regex-box">匹配: ${r.mustContain || '(空)'}</div>
                                    ${r.mustNotContain ? `<div class="rss-meta" style="font-size:11px;">🚫 排除: ${r.mustNotContain}</div>` : ''}
                                </div>`;
                            }).join('');
                        });
                }
                function toggleRssRule(srvId, ruleName, targetState) {
                    fetch('/api/qbt/rss/toggle', { method: 'POST', headers: {'Content-Type': 'application/json'}, body: JSON.stringify({server: srvId, name: ruleName, enabled: targetState}) })
                        .then(r => r.json()).then(d => { if (d.ok) loadNodeRssRules(srvId); else alert('❌ ' + d.msg); });
                }
                function deleteRssRule(srvId, ruleName) {
                    if (!confirm('确定要删除追剧规则【' + ruleName + '】吗？')) return;
                    fetch('/api/qbt/rss/delete', { method: 'POST', headers: {'Content-Type': 'application/json'}, body: JSON.stringify({server: srvId, name: ruleName}) })
                        .then(r => r.json()).then(d => { if (d.ok) loadNodeRssRules(srvId); else alert('❌ ' + d.msg); });
                }
            </script>

        {% elif tab == 'account' and user_info %}
        <div class="account-box">
            <div class="avatar">{{ user_info.username[:1] | upper }}</div>
            <div style="font-size: 19px; font-weight: bold;">{{ user_info.username }}</div>
            <div style="font-size: 12px; color: var(--text-sub); margin-top: 4px;">{{ user_info.subtitle }}</div>
            {% if site_cfg.supports_signin %}
            <div><span id="accountSignPill" class="sign-status-pill {% if sign_done %}done{% endif %}">{{ sign_msg }}</span></div>
            {% endif %}
            <div class="stat-grid">
                {% for lbl, val in user_info.stats %}
                <div><div class="stat-val">{{ val }}</div><div class="stat-lbl">{{ lbl }}</div></div>
                {% endfor %}
            </div>
            {% if site_cfg.supports_signin %}
            <div style="margin-top: 16px; font-size: 12px; color: var(--text-sub);">🕒 后台随机自动签到已启用 {% if next_sign %}(下次计划: {{ next_sign }}){% endif %}</div>
            <button id="signinBtn" class="btn-signin" onclick="manualSign()">{{ site_cfg.icon }} 立即手动签到</button>
            <script>
                function manualSign() {
                    const btn = document.getElementById('signinBtn');
                    const pill = document.getElementById('accountSignPill');
                    if (btn) { btn.innerText = '正在签到...'; btn.disabled = true; }
                    fetch(SITE_BASE_PATH + '/api/signin').then(r => r.json()).then(d => {
                        if (btn) { btn.innerText = '{{ site_cfg.icon }} 立即手动签到'; btn.disabled = false; }
                        if (pill && d.status) { pill.innerText = d.status; if (d.ok) pill.classList.add('done'); }
                        alert(d.msg);
                    }).catch(() => { if (btn) { btn.innerText = '{{ site_cfg.icon }} 立即手动签到'; btn.disabled = false; } alert('请求失败'); });
                }
            </script>
            {% endif %}
            {% if site_cfg.supports_lottery %}
            <div style="margin-top: 12px; font-size: 12px; color: var(--text-sub);">🎰 每日 00:30~01:20 随机自动抽奖 {% if next_lottery %}(下次计划: {{ next_lottery }}){% endif %}</div>
            <button id="lotteryBtn" class="btn-lottery" onclick="doLottery()">🎰 立即参与每日抽奖</button>
            <script>
                function doLottery() {
                    const btn = document.getElementById('lotteryBtn');
                    if (btn) { btn.innerText = '抽奖中...'; btn.disabled = true; }
                    fetch(SITE_BASE_PATH + '/api/lottery').then(r => r.json()).then(d => {
                        if (btn) { btn.innerText = '🎰 立即参与每日抽奖'; btn.disabled = false; }
                        alert(d.msg);
                    }).catch(() => { if (btn) { btn.innerText = '🎰 立即参与每日抽奖'; btn.disabled = false; } alert('请求失败'); });
                }
            </script>
            {% endif %}
        </div>

        {% elif tab not in ['rss', 'account'] %}
            <div id="torrent-list">
            {% for item in torrents %}
            <div class="list-item" id="item-{{ item.id }}">
                <div class="poster-wrapper">
                    {% set needs_lazy = not item.img %}
                    <img class="poster {% if needs_lazy %}lazy-load{% endif %}"
                         src="{{ item.img if item.img else 'data:image/svg+xml;utf8,<svg xmlns=\\'http://www.w3.org/2000/svg\\' width=\\'92\\' height=\\'130\\'><rect width=\\'100%\\' height=\\'100%\\' fill=\\'%23e4e4e7\\'/><text x=\\'50%\\' y=\\'50%\\' fill=\\'%23999\\' font-size=\\'12\\' text-anchor=\\'middle\\' dominant-baseline=\\'middle\\'>加载海报</text></svg>' }}"
                         {% if needs_lazy %}data-tid="{{ item.id }}"{% else %}loading="lazy" decoding="async" data-imgs="{{ (item.imgs if item.imgs else [item.img]) | tojson | e }}" onerror="onPreloadedPosterErr(this)"{% endif %} referrerpolicy="no-referrer"
                         onclick="{% if site_cfg.use_detail_page %}openDetail('/s/{{ site_id }}/detail/{{ item.id }}'){% else %}window.open('{{ item.link }}', '_blank'){% endif %}">
                    {% if item.is_free %}<div class="tag-free">FREE</div>{% endif %}
                </div>
                <div class="info">
                    {% if site_cfg.use_detail_page %}
                    <a class="title" href="/s/{{ site_id }}/detail/{{ item.id }}" onclick="saveListStateForDetail()">{{ item.title }}</a>
                    {% else %}
                    <a class="title" href="{{ item.link }}" target="_blank">{{ item.title }}</a>
                    {% endif %}
                    <div class="subtitle">{{ item.subtitle }}</div>
                    <div class="stats-and-download">
                        <div class="stats-row">
                            <span class="stat-item">{{ item.size }}</span>
                            <span class="stat-item"><span class="seed-icon">▲</span>{{ item.seeders }}</span>
                            <span class="stat-item"><span class="leech-icon">▼</span>{{ item.leechers }}</span>
                            {% if item.raw_group %}
                                {% if item.is_official %}<span class="badge-official">{{ item.raw_group }}</span>
                                {% else %}<span class="badge-group">{{ item.raw_group }}</span>{% endif %}
                            {% endif %}
                        </div>
                        <button type="button" class="download-btn" data-tid="{{ item.id }}" data-title="{{ item.title|e }}" data-sub="{{ item.subtitle|e }}" data-grp="{{ item.raw_group|e }}" onclick="openQbtFromBtn(this)">推送</button>
                    </div>
                    <div class="tags-wrapper">
                        <div class="tags-top">
                            {% if item.douban %}<span class="badge-douban">豆 {{ item.douban }}</span>{% endif %}
                            {% if item.imdb and not item.douban %}<span class="badge-imdb">IMDb {{ item.imdb }}</span>{% endif %}
                            {% for t in item.top_pri %}<span class="badge-tech">{{ t }}</span>{% endfor %}
                            {% for t in item.top_sec %}<span class="badge-tech secondary-tag">{{ t }}</span>{% endfor %}
                        </div>
                        <div class="tags-bottom">
                            {% if item.disc_tag %}<span class="badge-discount">{{ item.disc_tag }}</span>{% endif %}
                            {% if item.is_hr %}<span class="badge-hr">H&amp;R</span>{% endif %}
                            {% if item.time_ago %}<span class="badge">🕒 {{ item.time_ago }}</span>{% endif %}
                            {% for t in item.bot_disc %}<span class="badge-discount">{{ t }}</span>{% endfor %}
                            {% for t in item.bot_pri %}<span class="badge-pri">{{ t }}</span>{% endfor %}
                            {% for t in item.bot_sec %}<span class="badge-lang secondary-tag">{{ t }}</span>{% endfor %}
                            {% if item.top_sec|length > 0 or item.bot_sec|length > 0 %}<span class="badge-toggle" onclick="toggleTags(this)">... ▾</span>{% endif %}
                        </div>
                    </div>
                </div>
            </div>
            {% endfor %}
            </div>
            {% if async_init %}
                <div id="skeleton-holder">
                {% for _ in range(5) %}
                <div class="skeleton-card"><div class="sk-box sk-poster"></div><div class="sk-lines"><div class="sk-box" style="height:16px;width:92%;"></div><div class="sk-box" style="height:12px;width:72%;"></div><div class="sk-box" style="height:12px;width:48%;"></div><div class="sk-box" style="height:18px;width:62%;margin-top:auto;"></div></div></div>
                {% endfor %}
                </div>
                <div id="load-btn" class="load-more" onclick="loadNext()">正在极速拉取 {{ site_cfg.short_name }} 最新列表...</div>
            {% elif not error and torrents %}
                <div id="load-btn" class="load-more" onclick="loadNext()">向下划动或点击加载第 {{ next_page + 1 }} 页 ⚡</div>
            {% elif not error and not torrents %}
                <div id="load-btn" class="load-more" style="display:none;" onclick="loadNext()"></div>
                <div id="empty-tip" style="text-align:center; color:var(--text-sub); margin-top:30px;">未找到符合条件的种子</div>
            {% endif %}
        {% endif %}
    </div>

    <script>
        let currentModalMode = 'push';
        let currentPushTid = null;
        let currentQbtServer = localStorage.getItem('h5pt_qbt_srv_' + SITE_ID) || '188';
        let currentQbtCat = localStorage.getItem('h5pt_qbt_cat_' + SITE_ID + '_' + currentQbtServer) || '';
        let currentFeedKey = localStorage.getItem('h5pt_qbt_feed_' + SITE_ID + '_' + currentQbtServer) || '电视剧';
        let nodeRssFeeds = {};
        let rssSpecState = [];
        let rssBaseCnName = '';
        let currentAutoShowTag = '';
        let currentPushTitle = '';
        let isShowTagManuallyEdited = false;
        let currentPushCnName = '';
        let currentPushEnName = '';
        let currentAutoYearTag = '';
        let currentAutoYearHint = '';
        let isYearTagManuallyEdited = false;
        let yearLookupSeq = 0;

        const WASH_GROUP = ['洗码', '全洗码'];
        const UPLOAD_GROUP = ['只传139', '双传', '不上传'];
        const VER_GROUP = ['DV', 'HDR', 'SDR', 'HQ', 'HHQ', 'HFR', 'IQ', 'HDV', 'HHDR', 'Prue', 'Pure'];
        const POOL_GROUP = ['入池', '#入池', '不入池', '#不入池'];
        let isVerTagManuallyEdited = false;

        function getCurrentTagArray() {
            const inp = document.getElementById('qbtCustomTags');
            return inp.value.split(/[,，]/).map(s => s.trim()).filter(Boolean);
        }

        function renderIdleUploadRow() {
            const row = document.getElementById('qbtIdleUploadRow');
            if (!row) return;
            let html = `<div class="qbt-pill idle-pill" data-qbtag="闲时" onclick="toggleInputTag('闲时')">闲时</div>` +
                `<div class="qbt-pill idle-pill" data-qbtag="S=1" onclick="toggleInputTag('S=1')">S=1</div>` +
                `<div class="qbt-pill idle-pill" data-qbtag="去组" onclick="toggleInputTag('去组')">去组</div>` +
                `<div class="qbt-pill idle-pill" data-qbtag="入池" onclick="toggleInputTag('入池')">入池</div>`;
            if (currentAutoShowTag) {
                const escTag = currentAutoShowTag.replace(/&/g, '&amp;').replace(/"/g, '&quot;');
                html += `<div class="qbt-pill idle-pill" data-qbtag="${escTag}" onclick="toggleInputTag(this.getAttribute('data-qbtag'))">${escTag}</div>`;
            }
            if (currentAutoYearTag) {
                html += `<div class="qbt-pill idle-pill" data-qbtag="${currentAutoYearTag}" onclick="toggleInputTag('${currentAutoYearTag}')">${currentAutoYearTag}</div>`;
            } else if (currentAutoYearHint) {
                html += `<div class="qbt-pill" style="opacity:0.7;">${currentAutoYearHint}</div>`;
            }
            row.innerHTML = html;
        }

        function applyAutoShowTagByCat() {
            if (isShowTagManuallyEdited) return;
            const isForeignCat = /^(欧美|日韩|日漫)/.test((currentQbtCat || '').trim());
            const titleHasCn = /[\u4e00-\u9fa5]/.test(currentPushTitle || '');
            let arr = getCurrentTagArray().filter(t => !t.startsWith('剧名='));
            if (currentAutoShowTag && isForeignCat && !titleHasCn) arr.push(currentAutoShowTag);
            document.getElementById('qbtCustomTags').value = arr.join(',');
            syncQuickTagPills();
        }

        function toggleTagGroup(hdr) { hdr.parentElement.classList.toggle('open'); }

        function syncQuickTagPills() {
            const arr = getCurrentTagArray();
            document.querySelectorAll('#qbtQuickTagPills [data-wash]').forEach(el => el.classList.toggle('active', arr.includes(el.getAttribute('data-wash'))));
            const hasUploadTag = arr.some(t => UPLOAD_GROUP.includes(t));
            document.querySelectorAll('#qbtSheet [data-upload]').forEach(el => {
                const val = el.getAttribute('data-upload');
                el.classList.toggle('active', val === '' ? !hasUploadTag : arr.includes(val));
            });
            document.querySelectorAll('#qbtSheet [data-qbtag]').forEach(el => el.classList.toggle('active', arr.includes(el.getAttribute('data-qbtag'))));
            document.querySelectorAll('#qbtTagPills .tag-group-box').forEach(box => {
                const picked = [];
                box.querySelectorAll('[data-qbtag]').forEach(el => { const t = el.getAttribute('data-qbtag'); if (arr.includes(t)) picked.push(t); });
                const badge = box.querySelector('.tag-group-picked');
                if (badge) { badge.innerText = picked.join(','); badge.style.display = picked.length ? 'inline-block' : 'none'; }
            });
        }

        function selectWashTag(tag) {
            let arr = getCurrentTagArray();
            if (arr.includes(tag)) arr = arr.filter(t => t !== tag);
            else { arr = arr.filter(t => !WASH_GROUP.includes(t)); arr.unshift(tag); }
            document.getElementById('qbtCustomTags').value = arr.join(',');
            syncQuickTagPills();
        }

        function selectUploadTag(tag) {
            let arr = getCurrentTagArray().filter(t => !UPLOAD_GROUP.includes(t));
            if (tag) arr.push(tag);
            document.getElementById('qbtCustomTags').value = arr.join(',');
            syncQuickTagPills();
        }

        function onCustomTagsInput() {
            isVerTagManuallyEdited = true;
            isShowTagManuallyEdited = true;
            isYearTagManuallyEdited = true;
            syncQuickTagPills();
        }

        let currentTorrentFiles = null;
        let currentTorrentHash = '';

        function resetFilePicker() {
            currentTorrentFiles = null;
            currentTorrentHash = '';
            const box = document.getElementById('qbtFilePickerBox');
            const btn = document.getElementById('qbtPickFilesBtn');
            const lst = document.getElementById('qbtFilePickerList');
            const inp = document.getElementById('fpRangeInput');
            const pauseCk = document.getElementById('qbtPausedCheck');
            if (box) box.style.display = 'none';
            if (btn) { btn.classList.remove('active'); btn.innerText = '📂 选择集数/文件'; }
            if (lst) lst.innerHTML = '';
            if (inp) inp.value = '';
            if (pauseCk) pauseCk.checked = false;
        }

        function formatBytesJs(n) {
            n = Number(n || 0);
            const u = ['B', 'KB', 'MB', 'GB', 'TB'];
            let i = 0;
            while (n >= 1024 && i < u.length - 1) { n /= 1024; i++; }
            return n.toFixed(i >= 2 ? 2 : 0) + ' ' + u[i];
        }

        function updateFilePickerSummary() {
            const sum = document.getElementById('fpSummary');
            const btn = document.getElementById('qbtPickFilesBtn');
            if (!currentTorrentFiles) return;
            let selCnt = 0, selBytes = 0;
            currentTorrentFiles.forEach(f => { if (f.checked) { selCnt++; selBytes += (f.size || 0); } });
            if (sum) sum.innerHTML = `<span>已选 <b>${selCnt}</b> / ${currentTorrentFiles.length} 个文件</span><span>共 <b>${formatBytesJs(selBytes)}</b></span>`;
            if (btn) btn.innerText = (selCnt === currentTorrentFiles.length) ? `📂 全部 (${selCnt}个)` : `📂 已选 ${selCnt}/${currentTorrentFiles.length}`;
        }

        function renderFilePickerList() {
            const lst = document.getElementById('qbtFilePickerList');
            if (!lst || !currentTorrentFiles) return;
            const esc = s => String(s || '').replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/"/g, '&quot;');
            lst.innerHTML = currentTorrentFiles.map((f, i) => `
                <label class="fp-row">
                    <input type="checkbox" ${f.checked ? 'checked' : ''} onchange="onTogglePickFile(${i}, this.checked)">
                    <span class="fp-name" title="${esc(f.path)}">${f.ep ? '[' + f.ep + '] ' : ''}${esc(f.name)}</span>
                    <span class="fp-size">${esc(f.size_str)}</span>
                </label>
            `).join('');
            updateFilePickerSummary();
        }

        function onTogglePickFile(idx, checked) {
            if (!currentTorrentFiles || !currentTorrentFiles[idx]) return;
            currentTorrentFiles[idx].checked = !!checked;
            updateFilePickerSummary();
        }

        function batchSelectFiles(mode) {
            if (!currentTorrentFiles) return;
            currentTorrentFiles.forEach(f => {
                if (mode === 'all') f.checked = true;
                else if (mode === 'none') f.checked = false;
                else if (mode === 'invert') f.checked = !f.checked;
                else if (mode === 'video') f.checked = !!f.is_video;
            });
            renderFilePickerList();
        }

        function applyFileRange() {
            if (!currentTorrentFiles) return;
            const raw = (document.getElementById('fpRangeInput').value || '').trim();
            if (!raw) return;
            const wanted = new Set();
            raw.replace(/，/g, ',').split(',').forEach(part => {
                part = part.trim();
                const m = part.match(/^(\d+)\s*[-~到]\s*(\d+)$/);
                if (m) {
                    const a = parseInt(m[1], 10), b = parseInt(m[2], 10);
                    for (let x = Math.min(a, b); x <= Math.max(a, b); x++) wanted.add(x);
                } else if (/^\d+$/.test(part)) {
                    wanted.add(parseInt(part, 10));
                }
            });
            if (wanted.size === 0) { alert('请输入有效集数或范围，例如: 1-5,8,12'); return; }
            const hasEpNums = currentTorrentFiles.some(f => f.ep_num > 0);
            currentTorrentFiles.forEach((f, i) => {
                const key = hasEpNums ? f.ep_num : (i + 1);
                f.checked = wanted.has(key);
            });
            renderFilePickerList();
        }

        function toggleTorrentFilePicker() {
            const box = document.getElementById('qbtFilePickerBox');
            const btn = document.getElementById('qbtPickFilesBtn');
            if (!box || !currentPushTid) return;
            if (box.style.display === 'block') {
                box.style.display = 'none';
                if (btn) btn.classList.remove('active');
                return;
            }
            box.style.display = 'block';
            if (btn) btn.classList.add('active');
            if (currentTorrentFiles !== null) return;
            const sum = document.getElementById('fpSummary');
            const lst = document.getElementById('qbtFilePickerList');
            if (sum) sum.innerText = '正在解析种子内文件列表...';
            if (lst) lst.innerHTML = '';
            const myTid = currentPushTid;
            fetch('/api/torrent/files?site=' + encodeURIComponent(SITE_ID) + '&tid=' + encodeURIComponent(myTid))
                .then(r => r.json())
                .then(d => {
                    if (myTid !== currentPushTid) return;
                    if (!d.ok) { if (sum) sum.innerText = '⚠️ ' + (d.msg || '解析失败'); return; }
                    currentTorrentHash = d.info_hash || '';
                    currentTorrentFiles = (d.files || []).map(f => Object.assign({}, f, { checked: true }));
                    renderFilePickerList();
                })
                .catch(() => { if (myTid === currentPushTid && sum) sum.innerText = '❌ 请求种子文件列表失败'; });
        }

        function switchModalMode(mode) {
            currentModalMode = mode;
            document.getElementById('modeTabPush').classList.toggle('active', mode === 'push');
            document.getElementById('modeTabRss').classList.toggle('active', mode === 'rss');
            document.getElementById('rssConfigZone').style.display = (mode === 'rss') ? 'block' : 'none';
            const pushZone = document.getElementById('pushOptionsZone');
            if (pushZone) pushZone.style.display = (mode === 'push') ? 'block' : 'none';
            document.getElementById('qbtSubmitBtn').innerText = (mode === 'rss') ? '📡 保存并下发 RSS 追更规则' : '🚀 立即推送到 qB';
        }

        function renderFeedPills() {
            const wrap = document.getElementById('rssMultiFeedBox');
            const box = document.getElementById('rssFeedPills');
            const hint = document.getElementById('rssFeedHint');
            const keys = Object.keys(nodeRssFeeds || {});
            if (keys.length <= 1) {
                if (wrap) wrap.style.display = 'none';
                if (hint) {
                    hint.innerText = keys.length === 1 ? '📡 已绑定单RSS源' : '⚠️ 未填RSS链接';
                    hint.style.color = keys.length === 1 ? '#16a34a' : '#d97706';
                }
                currentFeedKey = keys[0] || '';
                return;
            }
            if (wrap) wrap.style.display = 'block';
            if (hint) { hint.innerText = '📡 双RSS源'; hint.style.color = '#16a34a'; }
            if (!keys.includes(currentFeedKey) && currentFeedKey !== 'ALL') currentFeedKey = keys[0];
            let html = keys.map(k => `<div class="qbt-pill feed-pill ${currentFeedKey === k ? 'active' : ''}" onclick="selectRssFeed('${k}')">${k.includes('动漫') ? '🌸 ' : '📺 '}${k}</div>`).join('');
            html += `<div class="qbt-pill feed-pill ${currentFeedKey === 'ALL' ? 'active' : ''}" onclick="selectRssFeed('ALL')">🔗 同时绑定全部</div>`;
            box.innerHTML = html;
        }

        function selectRssFeed(feedKey) {
            currentFeedKey = feedKey;
            localStorage.setItem('h5pt_qbt_feed_' + SITE_ID + '_' + currentQbtServer, feedKey);
            renderFeedPills();
        }

        function parseTitleForRss(title, sub, grp) {
            const BS = String.fromCharCode(92);
            let cnName = '';
            if (sub) {
                const skipWords = /^(?:新|新种|热|精|官|禁|免|顶|置顶|置頂|驻站|驿站|免费|限时免费|自购|首发|独家|分集|完结|连载|国创连载|更新|官种|官方|国语|粤语|英语|日语|韩语|中字|英字|双语|简繁|特效|字幕|热门|禁转|应求|DIY|4K|HDR|DV|HQ|SDR|SDRE|HFR|杜比|高帧|高码|臻彩|臻彩MAX|高分|大包|合集|全集|原盘|国漫|日漫|国创|动漫|动画|剧集|电视剧|陆剧|港剧|台剧|日剧|韩剧|美剧|欧美剧|泰剧|英剧|综艺|电影|纪录片|短剧|网络收费短剧|网络短剧|新番)$/i;
                const seasonBannerRe = /^(?:\d{4}年(?:\d{1,2}月)?(?:新番|番剧|剧集|国漫|动画|短剧)?|\d{4}年|第\d+-\d+集|全\d+集|主演|类型|导演)/i;
                const epTailRe = /\s*[\[【［(（]?(?:第\s*[一二三四五六七八九十百\d]+(?:\s*-\s*\d+)?\s*[集期话季部]|更新至\s*\d+\s*[集期话]|更至\s*\d+\s*[集期话]|全\s*\d+\s*[集期话]|S\d{1,2}(?:E\d+)?|EP?\d+).*$/i;
                const parts = sub.split('|').map(s => s.trim()).filter(Boolean);
                let fallbackOneChar = '';
                for (let p of parts) {
                    if (seasonBannerRe.test(p)) continue;
                    let cleaned = p.split('/')[0].trim();
                    while (true) {
                        const nxt = cleaned.replace(/^(?:\[[^\]]*\]|【[^】]*】|［[^］]*］|\([^)]*\)|（[^）]*）)\s*/, '').trim();
                        if (nxt === cleaned) break;
                        if (!/[\u4e00-\u9fa5]/.test(nxt.replace(epTailRe, '').trim())) break;
                        cleaned = nxt;
                    }
                    cleaned = cleaned.replace(/^(?:短剧|剧集|电视剧|陆剧|港剧|台剧|日剧|韩剧|美剧|欧美剧|泰剧|英剧|电影|动漫|动画|国漫|日漫|国创|国创连载|连载|完结|综艺|纪录片)\s*[:：]\s*/i, '').trim();
                    while (true) {
                        const nxt = cleaned.replace(/^(.+?)\s*(?:\(\d{4}\)|（\d{4}）|【[^】]*】|\[[^\]]*\]|［[^］]*］)\s*$/, '$1').trim();
                        if (nxt === cleaned) break;
                        cleaned = nxt;
                    }
                    cleaned = cleaned.replace(epTailRe, '').trim();
                    cleaned = cleaned.replace(/^(?:【([^】]+)】|\[([^\]]+)\]|［([^］]+)］|《([^》]+)》)$/, (_, a, b, c, d) => a || b || c || d).trim();
                    cleaned = cleaned.replace(/\s*(?:\(\d{4}\)|（\d{4}）)\s*$/, '').replace(epTailRe, '').trim();
                    cleaned = cleaned.replace(/\s+[\uac00-\ud7af\u1100-\u11ff\u3040-\u30ff].*$/, '').trim();
                    cleaned = cleaned.replace(/\s+(?!(?:II|III|IV|VI|VII|VIII|SP|OVA|OAD|TV)(?:\s|$))[A-Za-z][A-Za-z0-9'\-:&,.!?\s]{2,}$/, '').trim();
                    const cnSegs = cleaned.split(/[\s\u3000]+/).filter(Boolean);
                    if (cnSegs.length >= 2 && (cnSegs[0].match(/[\u4e00-\u9fa5]/g) || []).length >= 2 && (cnSegs[1].match(/[\u4e00-\u9fa5]/g) || []).length >= 2) {
                        cleaned = cnSegs[0];
                    }
                    if (!cleaned || skipWords.test(cleaned) || seasonBannerRe.test(cleaned) || !/[\u4e00-\u9fa5]/.test(cleaned)) continue;
                    if (cleaned.length >= 2) { cnName = cleaned; break; }
                    else if (!fallbackOneChar) fallbackOneChar = cleaned;
                }
                if (!cnName && fallbackOneChar) cnName = fallbackOneChar;
            }

            let rawName = title;
            const cutMatch = title.match(/^(.*?)(?:[\s.\-_]+(?:S\d{1,2}(?:E\d+)?|E\d+|(?:19|20)\d{2}|2160p|1080p|720p))(?:[\s.\-_]|$)/i);
            if (cutMatch && cutMatch[1].trim()) rawName = cutMatch[1].trim();
            rawName = rawName.replace(/[\.\-_]+/g, ' ').replace(/\s+/g, ' ').trim();
            const strippedEn = rawName.replace(/[\u4e00-\u9fa5\u3000-\u303f\uff00-\uffef]+/g, ' ').replace(/\s+/g, ' ').trim();
            if (/[A-Za-z]{3,}/.test(strippedEn.replace(/\b(?:II|III|IV|VI|VII|VIII|OVA|OAD|SP|TV|BD|HD)\b/gi, ''))) rawName = strippedEn;
            let showCore = rawName.replace(/[^A-Za-z0-9\u4e00-\u9fa5]+/g, '.').replace(/^[.]+|[.]+$/g, '') + '.*E' + BS + 'd+';

            const specs = [];
            const allDefs = [
                {label: 'Pure', test: /(?:^|[\s.\-_])Pure(?:$|[\s.\-_])/i, regex: 'Pure', active: true, syncTag: true},
                {label: 'IQ', test: /(?:^|[\s.\-_])IQ(?:$|[\s.\-_])/i, regex: BS + 'bIQ' + BS + 'b', active: true, syncTag: true},
                {label: '2160p', test: /(?:^|[\s.\-_])(2160p|4K)(?:$|[\s.\-_])/i, regex: '2160p', active: true, syncTag: false},
                {label: '1080p', test: /(?:^|[\s.\-_])1080p(?:$|[\s.\-_])/i, regex: '1080p', active: true, syncTag: false},
                {label: 'HFR', test: /(?:^|[\s.\-_])(60fps|HFR)(?:$|[\s.\-_])/i, regex: '(?:60fps|HFR)', active: true, syncTag: false},
                {label: '50fps', test: /(?:^|[\s.\-_])50fps(?:$|[\s.\-_])/i, regex: '50fps', active: true, syncTag: false},
                {label: '30fps', test: /(?:^|[\s.\-_])30fps(?:$|[\s.\-_])/i, regex: '30fps', active: true, syncTag: false},
                {label: 'MAXPLUS', test: /(?:^|[\s.\-_])MAXPLUS(?:$|[\s.\-_])/i, regex: 'MAXPLUS', active: true, syncTag: false},
                {label: 'HQ', test: /(?:^|[\s.\-_])HQ(?:$|[\s.\-_])/i, regex: 'HQ', active: true, syncTag: true},
                {label: 'HDR', test: /(?:^|[\s.\-_])(HDR|HDRVivid|HDR10\+?)(?:$|[\s.\-_])/i, regex: '(?:HDR|HDRVivid)', active: true, syncTag: true},
                {label: 'SDRE', test: /(?:^|[\s.\-_])SDRE(?:$|[\s.\-_])/i, regex: 'SDRE', active: true, syncTag: false},
                {label: 'SDR', test: /(?:^|[\s.\-_])SDR(?:$|[\s.\-_])/i, regex: 'SDR', active: true, syncTag: true},
                {label: 'DV', test: /(?:^|[\s.\-_])(DV|DoVi)(?:$|[\s.\-_])/i, regex: '(?:DV|DoVi)', active: true, syncTag: true},
                {label: 'H265', test: /H\.?265|HEVC|x265/i, regex: '(?:265|HEVC)', active: false, syncTag: false},
                {label: 'H264', test: /H\.?264|AVC|x264/i, regex: '(?:264|AVC)', active: false, syncTag: false}
            ];
            allDefs.forEach(d => { const pos = title.search(d.test); if (pos !== -1) specs.push({label: d.label, regex: d.regex, active: d.active, syncTag: d.syncTag, pos: pos}); });

            const srcMatch = title.match(/(?:^|[\s.\-_])([A-Za-z][A-Za-z0-9\-\+]{1,14})[\s.\-_]+WEB[\-.]?(?:DL|Rip)(?:$|[\s.\-_])/i);
            if (srcMatch && srcMatch[1]) {
                const srcTok = srcMatch[1];
                const nonSrcRe = /^(?:WEB|UHD|HD|FHD|SD|4K|2K|HDR|HDR10|HDR10\+|HDRVIVID|DV|DOVI|SDR|SDRE|HQ|HFR|PURE|LIVE|IQ|MAXPLUS|HEVC|AVC|X265|X264|H265|H264|AAC|DDP|ATMOS|TRUEHD|DTS|FLAC|REMUX|BLURAY|BLU-RAY|COMPLETE|PACK|EXTENDED|UNCUT|REPACK|PROPER|INTERNAL|LIMITED|MULTI|DUAL|SUB|DUB|S\d{1,2}|E\d+|EP\d+)$/i;
                const minSrcPos = cutMatch ? cutMatch[1].length : 0;
                if (!nonSrcRe.test(srcTok) && (srcMatch.index >= minSrcPos)) {
                    const escSrc = srcTok.replace(/[+.-]/g, BS + '$&');
                    specs.push({label: '源:' + srcTok, regex: escSrc, active: false, syncTag: false, pos: srcMatch.index});
                }
            }
            specs.sort((a, b) => a.pos - b.pos);
            if (grp) {
                const safeGrp = grp.replace(/[^A-Za-z0-9_@]/g, '');
                if (safeGrp) specs.push({label: safeGrp, regex: safeGrp, active: true, syncTag: false, pos: 9999});
            }

            currentPushCnName = cnName || '';
            currentPushEnName = rawName || '';
            currentAutoShowTag = cnName ? ('剧名=' + cnName) : '';
            rssBaseCnName = cnName || rawName;
            rssSpecState = specs;
            document.getElementById('rssShowCore').value = showCore;
            renderRssSpecPills();
            rebuildRssRegex();
        }

        function renderRssSpecPills() {
            document.getElementById('rssSpecPills').innerHTML = rssSpecState.map((s, idx) =>
                `<div class="qbt-pill spec-pill ${s.active ? 'active' : ''}" onclick="toggleRssSpec(${idx})">${s.active ? '✓ ' : ''}${s.label}</div>`
            ).join('');
        }
        function toggleRssSpec(idx) { rssSpecState[idx].active = !rssSpecState[idx].active; renderRssSpecPills(); rebuildRssRegex(); }

        function rebuildRssRegex() {
            const core = document.getElementById('rssShowCore').value.trim();
            const activeSpecs = rssSpecState.filter(s => s.active);
            const activeLabels = activeSpecs.map(s => s.label);
            const parts = [core, ...activeSpecs.map(s => (s.regex.includes('|') && !s.regex.startsWith('(')) ? `(?:${s.regex})` : s.regex)].filter(Boolean);
            document.getElementById('rssFinalRegex').value = parts.join('.*');

            const BS = String.fromCharCode(92);
            const baseExcludes = ['合集', 'Complete', 'Pack', '全集', '招募'];
            const exclusivePool = [
                {label: 'Pure', exclude: 'Pure'},
                {label: 'IQ', exclude: BS + 'bIQ' + BS + 'b'},
                {label: 'DV', exclude: 'DV|DoVi'}, {label: 'HDR', exclude: 'HDR|HDRVivid'},
                {label: 'HQ', exclude: 'HQ'}, {label: 'SDRE', exclude: 'SDRE'},
                {label: 'HFR', exclude: '60fps|HFR'}, {label: 'MAXPLUS', exclude: 'MAXPLUS'}
            ];
            document.getElementById('rssExcludeRegex').value = [...baseExcludes, ...exclusivePool.filter(i => !activeLabels.includes(i.label)).map(i => i.exclude)].join('|');

            const namePriority = ['Pure', 'IQ', 'DV', 'HDR', 'HQ', 'SDRE', 'SDR', 'HFR'];
            const singleNameVer = namePriority.find(v => activeLabels.includes(v));
            document.getElementById('rssRuleName').value = singleNameVer ? `${rssBaseCnName} ${singleNameVer}` : rssBaseCnName;

            if (!isVerTagManuallyEdited) {
                const verPriority = ['Pure', 'IQ', 'DV', 'HDR', 'HQ', 'SDR'];
                const singleVer = verPriority.find(v => activeSpecs.filter(s => s.syncTag).map(s => s.label).includes(v));
                let baseTags = getCurrentTagArray().filter(t => !verPriority.includes(t));
                if (singleVer) baseTags.push(singleVer);
                document.getElementById('qbtCustomTags').value = baseTags.join(',');
                syncQuickTagPills();
            }
        }

        function openQbtFromBtn(btn) {
            openQbtModal(btn.getAttribute('data-tid'), btn.getAttribute('data-title'), btn.getAttribute('data-sub'), btn.getAttribute('data-grp'));
        }

        function openQbtModal(tid, title, sub, grp) {
            currentPushTid = tid;
            currentPushTitle = title || '';
            document.getElementById('qbtSheetTitle').innerText = title || ('种子 #' + tid);
            document.getElementById('qbtDirectBtn').href = SITE_BASE_PATH + '/download/' + tid;
            document.getElementById('qbtCustomTags').value = '去组';
            resetFilePicker();
            isVerTagManuallyEdited = false;
            isShowTagManuallyEdited = false;

            parseTitleForRss(title || '', sub || '', grp || '');
            renderIdleUploadRow();
            applyAutoShowTagByCat();

            currentAutoYearTag = '';
            currentAutoYearHint = '';
            isYearTagManuallyEdited = false;
            yearLookupSeq++;
            const hasS01 = /(?:^|[\s.\-_])S0?1(?:E\d+|[\s.\-_]|$)/i.test(title || '');
            const isMultiSeason = !hasS01 && (/(?:^|[\s.\-_])S0?([2-9]|[1-9]\d)(?:E\d+|[\s.\-_]|$)/i.test(title || '') || /第\s*(?:[二三四五六七八九十]|[2-9]|\d{2})\s*季/.test(sub || ''));
            if (isMultiSeason && (currentPushCnName || currentPushEnName)) {
                const mySeq = yearLookupSeq;
                const tyM = (title || '').match(/(?:^|[\s.\-_])((?:19|20)\d{2})(?:[\s.\-_]|$)/);
                const titleYear = tyM ? tyM[1] : '';
                currentAutoYearHint = '年份=查询中...';
                renderIdleUploadRow();
                syncQuickTagPills();
                fetch('/api/series_year?cn=' + encodeURIComponent(currentPushCnName) + '&en=' + encodeURIComponent(currentPushEnName) + '&max_year=' + encodeURIComponent(titleYear))
                    .then(r => r.json())
                    .then(d => {
                        if (mySeq !== yearLookupSeq) return;
                        currentAutoYearHint = '';
                        if (d.ok && d.year) {
                            currentAutoYearTag = '年份=' + d.year;
                            if (!isYearTagManuallyEdited && (!titleYear || d.year !== titleYear)) {
                                let arr = getCurrentTagArray().filter(t => !t.startsWith('年份='));
                                arr.push(currentAutoYearTag);
                                document.getElementById('qbtCustomTags').value = arr.join(',');
                            }
                        }
                        renderIdleUploadRow();
                        syncQuickTagPills();
                    })
                    .catch(() => {
                        if (mySeq !== yearLookupSeq) return;
                        currentAutoYearHint = '';
                        renderIdleUploadRow();
                        syncQuickTagPills();
                    });
            }
            switchModalMode('push');
            document.getElementById('qbtMask').classList.add('open');
            document.getElementById('qbtSheet').classList.add('open');
            selectQbtServer(currentQbtServer);
        }

        function closeQbtModal() {
            document.getElementById('qbtMask').classList.remove('open');
            document.getElementById('qbtSheet').classList.remove('open');
        }

        function selectQbtServer(srvId) {
            currentQbtServer = srvId;
            localStorage.setItem('h5pt_qbt_srv_' + SITE_ID, srvId);
            currentQbtCat = localStorage.getItem('h5pt_qbt_cat_' + SITE_ID + '_' + srvId) || '';
            currentFeedKey = localStorage.getItem('h5pt_qbt_feed_' + SITE_ID + '_' + srvId) || '电视剧';
            applyAutoShowTagByCat();
            document.querySelectorAll('#qbtServerPills .qbt-pill').forEach(el => el.classList.toggle('active', el.getAttribute('data-srv') === srvId));

            const statusEl = document.getElementById('qbtConnStatus');
            statusEl.innerText = '正在读取节点配置...';
            statusEl.style.color = '#71717a';

            fetch('/api/qbt/meta?server=' + encodeURIComponent(srvId) + '&site=' + encodeURIComponent(SITE_ID))
                .then(r => r.json())
                .then(d => {
                    if (!d.ok) { statusEl.innerText = '⚠️ ' + d.msg; statusEl.style.color = '#ef4444'; return; }
                    statusEl.innerText = '🟢 在线 (' + d.version + ')';
                    statusEl.style.color = '#16a34a';
                    nodeRssFeeds = d.rss_feeds || {};
                    renderFeedPills();

                    let catHtml = `<div class="qbt-pill ${currentQbtCat === '' ? 'active' : ''}" data-cat="" onclick="selectQbtCat('', '')">不设分类(默认)</div>`;
                    let matchedPath = '';
                    const catGroups = new Map();
                    (d.categories || []).forEach(c => {
                        if (c.name === currentQbtCat) matchedPath = c.savePath || '';
                        const m = c.name.match(/^(.*?)(\d+)$/);
                        const base = (m && m[1].trim()) ? m[1].trim() : c.name;
                        const num = (m && m[1].trim()) ? parseInt(m[2], 10) : -1;
                        if (!catGroups.has(base)) catGroups.set(base, []);
                        catGroups.get(base).push({ name: c.name, savePath: c.savePath || '', num: num });
                    });
                    const latestCats = [], olderCats = [];
                    Array.from(catGroups.keys()).sort((a, b) => a.localeCompare(b, 'zh-CN')).forEach(base => {
                        const list = catGroups.get(base).sort((a, b) => b.num - a.num);
                        latestCats.push(list[0]);
                        for (let i = 1; i < list.length; i++) olderCats.push(list[i]);
                    });
                    const escA = s => String(s || '').replace(/&/g, '&amp;').replace(/"/g, '&quot;').replace(/</g, '&lt;');
                    latestCats.forEach(c => {
                        catHtml += `<div class="qbt-pill ${c.name === currentQbtCat ? 'active' : ''}" data-cat="${escA(c.name)}" data-path="${escA(c.savePath)}" onclick="selectQbtCat(this.getAttribute('data-cat'), this.getAttribute('data-path'))">📁 ${escA(c.name)}</div>`;
                    });
                    document.getElementById('qbtCatPills').innerHTML = catHtml;

                    let oldCatHtml = '';
                    if (olderCats.length > 0) {
                        const pickedOld = olderCats.find(c => c.name === currentQbtCat);
                        const oldPills = olderCats.map(c => `<div class="qbt-pill ${c.name === currentQbtCat ? 'active' : ''}" data-cat="${escA(c.name)}" data-path="${escA(c.savePath)}" onclick="selectQbtCat(this.getAttribute('data-cat'), this.getAttribute('data-path'))">📁 ${escA(c.name)}</div>`).join('');
                        oldCatHtml = `<div class="tag-group-box"><div class="tag-group-hdr" onclick="toggleTagGroup(this)"><span>📂 历史 / 旧分类</span><span class="tag-group-hdr-right"><span class="tag-group-picked" id="oldCatPickedBadge" style="display:${pickedOld ? 'inline-block' : 'none'};">${pickedOld ? pickedOld.name : ''}</span><span>${olderCats.length}项</span><span class="tag-group-arrow">▾</span></span></div><div class="tag-group-body">${oldPills}</div></div>`;
                    }
                    document.getElementById('qbtOldCatWrap').innerHTML = oldCatHtml;
                    document.getElementById('qbtCatPath').innerText = matchedPath ? ('路径: ' + matchedPath) : '';

                    const quickSet = new Set([...WASH_GROUP, ...UPLOAD_GROUP, '闲时', 'S=1', '去组', '入池']);
                    const rawTags = (d.tags || []).filter(t => !quickSet.has(t));
                    const buckets = [
                        { key: 'ver', title: '🎬 版本 / 画质', items: [] },
                        { key: 'route', title: '📡 线路 / 路由', items: [] },
                        { key: 'sched', title: '⏱️ 定时 / 延时', items: [] },
                        { key: 'meta', title: '🏷️ 剧名 / 年份', items: [] },
                        { key: 'other', title: '📦 其它标签', items: [] }
                    ];
                    rawTags.forEach(t => {
                        if (VER_GROUP.includes(t) || /^(4K|2K|1080P|2160P)$/i.test(t)) buckets[0].items.push(t);
                        else if (/^(#|走|139走|不入池|S=|季=|季数=|去组|去制作组)|5244|5255|原生/i.test(t)) buckets[1].items.push(t);
                        else if (/^(定时|延时|闲时)/.test(t)) buckets[2].items.push(t);
                        else if (/^(剧名|年份)/.test(t)) buckets[3].items.push(t);
                        else buckets[4].items.push(t);
                    });
                    ['季=1', '季数=1', '去制作组'].forEach(dt => {
                        if (!buckets[1].items.includes(dt)) buckets[1].items.push(dt);
                    });
                    buckets.forEach(b => b.items.sort((a, b) => a.localeCompare(b, 'zh-CN')));

                    renderIdleUploadRow();
                    let tagHtml = '';
                    buckets.forEach(b => {
                        if (b.items.length === 0) return;
                        const pills = b.items.map(t => `<div class="qbt-pill" data-qbtag="${escA(t)}" onclick="toggleInputTag(this.getAttribute('data-qbtag'))">🏷️ ${escA(t)}</div>`).join('');
                        tagHtml += `<div class="tag-group-box"><div class="tag-group-hdr" onclick="toggleTagGroup(this)"><span>${b.title}</span><span class="tag-group-hdr-right"><span class="tag-group-picked" style="display:none;"></span><span>${b.items.length}项</span><span class="tag-group-arrow">▾</span></span></div><div class="tag-group-body">${pills}</div></div>`;
                    });
                    document.getElementById('qbtTagPills').innerHTML = tagHtml;
                    syncQuickTagPills();
                })
                .catch(() => { statusEl.innerText = '❌ 连接节点失败'; statusEl.style.color = '#ef4444'; });
        }

        function selectQbtCat(catName, savePath) {
            currentQbtCat = catName;
            localStorage.setItem('h5pt_qbt_cat_' + SITE_ID + '_' + currentQbtServer, catName);
            document.querySelectorAll('#qbtCatPills .qbt-pill, #qbtOldCatWrap .qbt-pill').forEach(el => el.classList.toggle('active', el.getAttribute('data-cat') === catName));
            const oldBadge = document.getElementById('oldCatPickedBadge');
            if (oldBadge) { const inOld = !!document.querySelector('#qbtOldCatWrap .qbt-pill.active'); oldBadge.innerText = inOld ? catName : ''; oldBadge.style.display = inOld ? 'inline-block' : 'none'; }
            document.getElementById('qbtCatPath').innerText = savePath ? ('路径: ' + savePath) : '';
            if (catName.includes('动漫') || catName.includes('国漫') || catName.includes('日漫')) { if (nodeRssFeeds['动漫']) selectRssFeed('动漫'); }
            else if (catName.includes('剧')) { if (nodeRssFeeds['电视剧']) selectRssFeed('电视剧'); }
            applyAutoShowTagByCat();
        }

        function toggleInputTag(tag) {
            let arr = getCurrentTagArray();
            const prefixMutex = ['定时=', '延时=', '剧名=', '年份='];
            const matchedPrefix = prefixMutex.find(p => tag.startsWith(p));
            if (WASH_GROUP.includes(tag)) {
                if (arr.includes(tag)) arr = arr.filter(x => x !== tag);
                else { arr = arr.filter(x => !WASH_GROUP.includes(x)); arr.unshift(tag); }
            } else if (UPLOAD_GROUP.includes(tag)) {
                if (arr.includes(tag)) arr = arr.filter(x => x !== tag);
                else { arr = arr.filter(x => !UPLOAD_GROUP.includes(x)); arr.push(tag); }
            } else if (VER_GROUP.includes(tag)) {
                isVerTagManuallyEdited = true;
                if (arr.includes(tag)) arr = arr.filter(x => x !== tag);
                else { arr = arr.filter(x => !VER_GROUP.includes(x)); arr.push(tag); }
            } else if (POOL_GROUP.includes(tag)) {
                if (arr.includes(tag)) arr = arr.filter(x => x !== tag);
                else { arr = arr.filter(x => !POOL_GROUP.includes(x)); arr.push(tag); }
            } else if (/^(?:S=|季=|季数=)/i.test(tag)) {
                if (arr.includes(tag)) arr = arr.filter(x => x !== tag);
                else { arr = arr.filter(x => !/^(?:S=|季=|季数=)/i.test(x)); arr.push(tag); }
            } else if (tag === '去组' || tag === '去制作组') {
                if (arr.includes(tag)) arr = arr.filter(x => x !== tag);
                else { arr = arr.filter(x => x !== '去组' && x !== '去制作组'); arr.push(tag); }
            } else if (/^闲时/.test(tag)) {
                if (arr.includes(tag)) arr = arr.filter(x => x !== tag);
                else { arr = arr.filter(x => !/^闲时/.test(x)); arr.push(tag); }
            } else if (matchedPrefix) {
                if (matchedPrefix === '剧名=') isShowTagManuallyEdited = true;
                if (matchedPrefix === '年份=') isYearTagManuallyEdited = true;
                if (arr.includes(tag)) arr = arr.filter(x => x !== tag);
                else { arr = arr.filter(x => !x.startsWith(matchedPrefix)); arr.push(tag); }
            } else {
                if (arr.includes(tag)) arr = arr.filter(x => x !== tag);
                else arr.push(tag);
            }
            document.getElementById('qbtCustomTags').value = arr.join(',');
            syncQuickTagPills();
        }

        function handleModalSubmit() {
            if (currentModalMode === 'rss') submitRssRule();
            else submitQbtPush();
        }

        function submitRssRule() {
            const btn = document.getElementById('qbtSubmitBtn');
            const ruleName = document.getElementById('rssRuleName').value.trim();
            const mustContain = document.getElementById('rssFinalRegex').value.trim();
            const mustNotContain = document.getElementById('rssExcludeRegex').value.trim();
            const smartFilter = document.getElementById('rssSmartFilter').checked;
            const tags = getCurrentTagArray().join(',');
            if (!ruleName || !mustContain) { alert('⚠️ 规则名称和匹配正则不能为空！'); return; }

            let selectedFeeds = [];
            if (currentFeedKey === 'ALL') selectedFeeds = Object.values(nodeRssFeeds).filter(Boolean);
            else if (nodeRssFeeds[currentFeedKey]) selectedFeeds = [nodeRssFeeds[currentFeedKey]];

            btn.innerText = '正在下发规则并推送当前集...'; btn.disabled = true;
            fetch('/api/qbt/rss/add', {
                method: 'POST', headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({ site: SITE_ID, server: currentQbtServer, name: ruleName, mustContain: mustContain, mustNotContain: mustNotContain, smartFilter: smartFilter, category: currentQbtCat, tags: tags, affectedFeeds: selectedFeeds })
            }).then(r => r.json()).then(d => {
                if (!d.ok) { btn.disabled = false; btn.innerText = '📡 保存并下发 RSS 追更规则'; alert('❌ ' + d.msg); return; }
                if (currentPushTid) {
                    fetch('/api/qbt/push', {
                        method: 'POST', headers: {'Content-Type': 'application/json'},
                        body: JSON.stringify({ site: SITE_ID, tid: currentPushTid, server: currentQbtServer, category: currentQbtCat, tags: tags })
                    }).then(r2 => r2.json()).then(d2 => {
                        btn.disabled = false; btn.innerText = '📡 保存并下发 RSS 追更规则'; closeQbtModal();
                        alert('✅ ' + d.msg + '\\n' + (d2.ok ? '🚀 当前种子已同步推送到下载队列！' : '⚠️ 当前种子推送失败: ' + d2.msg));
                    }).catch(() => { btn.disabled = false; btn.innerText = '📡 保存并下发 RSS 追更规则'; closeQbtModal(); alert('✅ ' + d.msg + '\\n⚠️ 当前种子推送超时'); });
                } else { btn.disabled = false; btn.innerText = '📡 保存并下发 RSS 追更规则'; closeQbtModal(); alert('✅ ' + d.msg); }
            }).catch(() => { btn.disabled = false; btn.innerText = '📡 保存并下发 RSS 追更规则'; alert('❌ 下发请求异常'); });
        }

        function submitQbtPush() {
            if (!currentPushTid) return;
            const btn = document.getElementById('qbtSubmitBtn');
            const tags = getCurrentTagArray().join(',');
            const paused = !!(document.getElementById('qbtPausedCheck') && document.getElementById('qbtPausedCheck').checked);
            let selectedFiles = null;
            if (currentTorrentFiles && currentTorrentFiles.length > 0) {
                const picked = currentTorrentFiles.filter(f => f.checked).map(f => f.idx);
                if (picked.length === 0) { alert('⚠️ 请至少选择一个要下载的文件/集数！'); return; }
                if (picked.length < currentTorrentFiles.length) selectedFiles = picked;
            }
            btn.innerText = selectedFiles ? '正在推送并应用选集设置...' : (paused ? '正在推送(暂停状态)...' : '正在抓取种子并推送...');
            btn.disabled = true;
            fetch('/api/qbt/push', {
                method: 'POST', headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({
                    site: SITE_ID, tid: currentPushTid, server: currentQbtServer,
                    category: currentQbtCat, tags: tags, paused: paused,
                    selectedFiles: selectedFiles
                })
            }).then(r => r.json()).then(d => {
                btn.disabled = false; btn.innerText = '🚀 立即推送到 qB';
                if (d.ok) { closeQbtModal(); alert('✅ ' + d.msg); } else alert('❌ ' + d.msg);
            }).catch(() => { btn.disabled = false; btn.innerText = '🚀 立即推送到 qB'; alert('❌ 请求异常'); });
        }

        let currentPage = {{ next_page }};
        let totalPages = {{ total_pages }};
        let isLoading = false;
        let hasMore = currentPage < totalPages;
        const seenIds = new Set();

        const NO_POSTER_SVG = "data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='92' height='130'><rect width='100%' height='100%' fill='%23f4f4f5'/><text x='50%' y='50%' fill='%23a1a1aa' font-size='12' text-anchor='middle' dominant-baseline='middle'>暂无海报</text></svg>";
        function toImgProxy(u) {
            return '/api/img_proxy?url=' + encodeURIComponent(u);
        }
        function expandPosterCandidates(candidates) {
            const direct = [], proxied = [];
            (candidates || []).forEach(u => {
                if (!u) return;
                if (u.startsWith('/api/img_proxy?')) {
                    if (!proxied.includes(u)) proxied.push(u);
                } else {
                    if (!direct.includes(u)) direct.push(u);
                    const p = toImgProxy(u);
                    if (!proxied.includes(p)) proxied.push(p);
                }
            });
            // 始终优先全部直连，直连全失败才走后端代理兜底
            return [...direct, ...proxied];
        }
        function loadBestPoster(imgEl, candidates, checkAspect=true) {
            const urls = expandPosterCandidates(candidates);
            let idx = 0;
            function tryNext() {
                if (idx >= urls.length) {
                    imgEl.onload = null; imgEl.onerror = null;
                    imgEl.src = NO_POSTER_SVG;
                    imgEl.classList.remove('lazy-load');
                    return;
                }
                const url = urls[idx++];
                imgEl.onload = function() {
                    const w = imgEl.naturalWidth || 0, h = imgEl.naturalHeight || 0;
                    if (checkAspect && (h < 60 || (h > 0 && w / h > 1.9))) {
                        tryNext();
                    } else {
                        imgEl.onload = null; imgEl.onerror = null;
                        imgEl.classList.remove('lazy-load');
                    }
                };
                imgEl.onerror = function() { tryNext(); };
                imgEl.src = url;
            }
            tryNext();
        }
        function onPreloadedPosterErr(imgEl) {
            imgEl.onerror = null;
            let rawList = [];
            try { rawList = JSON.parse(imgEl.getAttribute('data-imgs') || '[]'); } catch(e) {}
            const cur = imgEl.getAttribute('src') || '';
            const restDirect = rawList.filter(u => u && u !== cur);
            const fallbackProxies = [cur, ...restDirect].filter(u => u && u.startsWith('http')).map(toImgProxy);
            loadBestPoster(imgEl, [...restDirect, ...fallbackProxies], false);
        }

        // 🚀 可见区优先并发调度器：快速滑动时自动跳过已划出屏幕的条目，优先并发拉取当前屏幕内的海报
        const visiblePosterSet = new Set();
        let activePosterFetches = 0;
        const MAX_POSTER_CONCURRENCY = 4;
        let posterScheduleTimer = null;

        function schedulePosterFetches() {
            if (posterScheduleTimer) clearTimeout(posterScheduleTimer);
            posterScheduleTimer = setTimeout(pumpPosterQueue, 60);
        }

        function pumpPosterQueue() {
            posterScheduleTimer = null;
            while (activePosterFetches < MAX_POSTER_CONCURRENCY && visiblePosterSet.size > 0) {
                const midY = window.innerHeight / 2;
                let bestImg = null, bestDist = Infinity;
                for (const img of visiblePosterSet) {
                    if (!img.getAttribute('data-tid') || img.dataset.fetching === '1') {
                        visiblePosterSet.delete(img);
                        continue;
                    }
                    const rect = img.getBoundingClientRect();
                    const dist = Math.abs((rect.top + rect.bottom) / 2 - midY);
                    if (dist < bestDist) { bestDist = dist; bestImg = img; }
                }
                if (!bestImg) break;
                visiblePosterSet.delete(bestImg);
                const tid = bestImg.getAttribute('data-tid');
                bestImg.dataset.fetching = '1';
                bestImg.removeAttribute('data-tid');
                if (window.lazyObserver) window.lazyObserver.unobserve(bestImg);
                activePosterFetches++;
                fetch(SITE_BASE_PATH + '/api/extra/' + tid)
                    .then(r => r.json())
                    .then(data => {
                        const list = (data.imgs && data.imgs.length) ? data.imgs : (data.img ? [data.img] : []);
                        loadBestPoster(bestImg, list);
                    })
                    .catch(() => { loadBestPoster(bestImg, []); })
                    .finally(() => {
                        activePosterFetches--;
                        pumpPosterQueue();
                    });
            }
        }

        let restoringScroll = false;

        function saveListStateForDetail() {
            try {
                const listEl = document.getElementById('torrent-list');
                if (!listEl) return;
                const snap = {
                    scrollY: window.scrollY || document.documentElement.scrollTop || 0,
                    html: listEl.innerHTML,
                    currentPage: currentPage,
                    totalPages: totalPages,
                    hasMore: hasMore,
                    seenIds: Array.from(seenIds),
                    ts: Date.now()
                };
                sessionStorage.setItem(LIST_SNAP_KEY, JSON.stringify(snap));
                sessionStorage.setItem(DETAIL_BACK_KEY, '1');
            } catch (e) {}
        }

        function openDetail(url) {
            saveListStateForDetail();
            location.href = url;
        }

        function restoreScrollExact(y) {
            if (typeof y !== 'number' || y < 0) return;
            restoringScroll = true;
            window.scrollTo(0, y);
            requestAnimationFrame(() => {
                window.scrollTo(0, y);
                setTimeout(() => {
                    window.scrollTo(0, y);
                    restoringScroll = false;
                }, 120);
            });
        }

        window.addEventListener('pageshow', function(evt) {
            if (evt.persisted && sessionStorage.getItem(DETAIL_BACK_KEY) === '1') {
                sessionStorage.removeItem(DETAIL_BACK_KEY);
                try {
                    const snap = JSON.parse(sessionStorage.getItem(LIST_SNAP_KEY) || 'null');
                    if (snap && typeof snap.scrollY === 'number') {
                        restoreScrollExact(snap.scrollY);
                    }
                } catch (e) {}
            }
        });

        document.addEventListener("DOMContentLoaded", function() {
            let restoredFromDetail = false;
            const listEl = document.getElementById('torrent-list');
            if (listEl && sessionStorage.getItem(DETAIL_BACK_KEY) === '1') {
                sessionStorage.removeItem(DETAIL_BACK_KEY);
                try {
                    const snap = JSON.parse(sessionStorage.getItem(LIST_SNAP_KEY) || 'null');
                    if (snap && snap.html && (Date.now() - (snap.ts || 0) < 1800000)) {
                        const sk = document.getElementById('skeleton-holder');
                        if (sk) sk.remove();
                        listEl.innerHTML = snap.html;
                        // 清理可能停留在 fetching 状态但未加载完的懒加载标记，允许重新观察加载
                        listEl.querySelectorAll('img.lazy-load').forEach(img => {
                            img.removeAttribute('data-observed');
                            if (img.dataset.fetching === '1') {
                                delete img.dataset.fetching;
                                const card = img.closest('.list-item');
                                if (card && card.id && card.id.startsWith('item-')) {
                                    img.setAttribute('data-tid', card.id.replace('item-', ''));
                                }
                            }
                        });
                        currentPage = snap.currentPage || 1;
                        totalPages = snap.totalPages || 999;
                        hasMore = (snap.hasMore !== false);
                        seenIds.clear();
                        (snap.seenIds || []).forEach(id => seenIds.add(String(id)));
                        const loadBtn = document.getElementById('load-btn');
                        if (loadBtn) {
                            loadBtn.style.display = 'block';
                            loadBtn.innerText = hasMore ? `向下划动或点击加载第 ${currentPage + 1} 页 ⚡` : '已加载全部结果';
                            loadBtn.onclick = hasMore ? () => loadNext(false) : null;
                        }
                        restoredFromDetail = true;
                        restoreScrollExact(snap.scrollY || 0);
                    }
                } catch (e) {}
            }

            document.querySelectorAll('.list-item').forEach(el => seenIds.add(el.id.replace('item-', '')));
            if ('IntersectionObserver' in window) {
                window.lazyObserver = new IntersectionObserver((entries) => {
                    entries.forEach(entry => {
                        const img = entry.target;
                        if (entry.isIntersecting && img.getAttribute('data-tid')) {
                            visiblePosterSet.add(img);
                        } else {
                            visiblePosterSet.delete(img);
                        }
                    });
                    schedulePosterFetches();
                }, { rootMargin: "150px 0px" });
                document.querySelectorAll('.lazy-load').forEach(img => window.lazyObserver.observe(img));

                const loadBtn = document.getElementById('load-btn');
                if (loadBtn) {
                    if (!ASYNC_INIT && !hasMore) { loadBtn.innerText = "已加载全部结果"; loadBtn.onclick = null; }
                    else {
                        const loadObs = new IntersectionObserver((entries) => {
                            if (entries[0].isIntersecting && !isLoading && !restoringScroll && hasMore && (!ASYNC_INIT || restoredFromDetail)) loadNext(false);
                        }, { rootMargin: "200px" });
                        loadObs.observe(loadBtn);
                    }
                }
            }
            if (ASYNC_INIT && !restoredFromDetail) {
                loadNext(false);
            }
        });

        function forceRefreshList() {
            const rBtn = document.getElementById('topRefreshBtn');
            if (rBtn) rBtn.classList.add('spinning');
            const list = document.getElementById('torrent-list');
            const emptyTip = document.getElementById('empty-tip');
            if (emptyTip) emptyTip.remove();
            if (list) list.innerHTML = '';
            seenIds.clear();
            visiblePosterSet.clear();
            currentPage = 0;
            totalPages = 999;
            hasMore = true;
            isLoading = false;
            const loadBtn = document.getElementById('load-btn');
            if (loadBtn) {
                loadBtn.style.display = 'block';
                loadBtn.onclick = () => loadNext(false);
            }
            loadNext(true);
        }

        function loadNext(forceFresh=false) {
            if (isLoading || !hasMore) return;
            const btn = document.getElementById('load-btn');
            if (!btn) return;
            isLoading = true;
            const reqPage = currentPage;
            btn.innerText = reqPage === 0 ? '正在拉取最新列表...' : `正在拉取第 ${reqPage + 1} 页...`;
            const p = new URLSearchParams(window.location.search);
            const tab = p.get('tab') || '{{ site_cfg.default_tab }}';
            const refreshParam = (forceFresh && reqPage === 0) ? '&refresh=1' : '';
            fetch(`${SITE_BASE_PATH}/api/load_more?tab=${tab}&cat=${p.get('cat')||'all'}&q=${encodeURIComponent(p.get('q')||'')}&free=${p.get('free')||''}&page=${reqPage}${refreshParam}`)
                .then(r => r.json()).then(data => {
                    const rBtn = document.getElementById('topRefreshBtn');
                    if (rBtn) rBtn.classList.remove('spinning');
                    const sk = document.getElementById('skeleton-holder');
                    if (sk) sk.remove();
                    isLoading = false;
                    if (data.error) { btn.innerText = data.error + "（点击重试）"; return; }
                    currentPage = data.next_page;
                    totalPages = data.total_pages || totalPages;
                    if (!data.torrents || data.torrents.length === 0) {
                        hasMore = false;
                        btn.innerText = reqPage === 0 ? "未找到符合条件的种子" : "已加载全部结果";
                        btn.onclick = null;
                        return;
                    }
                    const list = document.getElementById('torrent-list');
                    let added = 0;
                    data.torrents.forEach(item => {
                        if (seenIds.has(String(item.id))) return;
                        seenIds.add(String(item.id));
                        added++;
                        const safeTitle = (item.title || '').replace(/"/g, '&quot;');
                        const safeSub = (item.subtitle || '').replace(/"/g, '&quot;');
                        const img = item.img || "data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='92' height='130'><rect width='100%' height='100%' fill='%23e4e4e7'/><text x='50%' y='50%' fill='%23999' font-size='12' text-anchor='middle' dominant-baseline='middle'>加载海报</text></svg>";
                        const grpHtml = item.raw_group ? (item.is_official ? `<span class="badge-official">${item.raw_group}</span>` : `<span class="badge-group">${item.raw_group}</span>`) : '';
                        const clickAction = USE_DETAIL_PAGE ? `openDetail('${SITE_BASE_PATH}/detail/${item.id}')` : `window.open('${item.link}', '_blank')`;
                        const titleLink = USE_DETAIL_PAGE ? `<a class="title" href="${SITE_BASE_PATH}/detail/${item.id}" onclick="saveListStateForDetail()">${item.title}</a>` : `<a class="title" href="${item.link}" target="_blank">${item.title}</a>`;
                        let tTop = '', tBot = '';
                        if (item.douban) tTop += `<span class="badge-douban">豆 ${item.douban}</span>`;
                        else if (item.imdb) tTop += `<span class="badge-imdb">IMDb ${item.imdb}</span>`;
                        (item.top_pri || []).forEach(t => tTop += `<span class="badge-tech">${t}</span>`);
                        (item.top_sec || []).forEach(t => tTop += `<span class="badge-tech secondary-tag">${t}</span>`);
                        if (item.disc_tag) tBot += `<span class="badge-discount">${item.disc_tag}</span>`;
                        if (item.is_hr) tBot += `<span class="badge-hr">H&amp;R</span>`;
                        if (item.time_ago) tBot += `<span class="badge">🕒 ${item.time_ago}</span>`;
                        (item.bot_disc || []).forEach(t => tBot += `<span class="badge-discount">${t}</span>`);
                        (item.bot_pri || []).forEach(t => tBot += `<span class="badge-pri">${t}</span>`);
                        (item.bot_sec || []).forEach(t => tBot += `<span class="badge-lang secondary-tag">${t}</span>`);
                        if ((item.top_sec && item.top_sec.length) || (item.bot_sec && item.bot_sec.length)) tBot += `<span class="badge-toggle" onclick="toggleTags(this)">... ▾</span>`;
                        list.insertAdjacentHTML('beforeend', `<div class="list-item" id="item-${item.id}"><div class="poster-wrapper"><img class="poster ${!item.img?'lazy-load':''}" src="${img}" ${!item.img?`data-tid="${item.id}"`:`loading="lazy" decoding="async" data-imgs="${JSON.stringify(item.imgs && item.imgs.length ? item.imgs : [item.img]).replace(/"/g, '&quot;')}" onerror="onPreloadedPosterErr(this)"`} referrerpolicy="no-referrer" onclick="${clickAction}">${item.is_free ? '<div class="tag-free">FREE</div>' : ''}</div><div class="info">${titleLink}<div class="subtitle">${item.subtitle||''}</div><div class="stats-and-download"><div class="stats-row"><span class="stat-item">${item.size}</span><span class="stat-item"><span class="seed-icon">▲</span>${item.seeders}</span><span class="stat-item"><span class="leech-icon">▼</span>${item.leechers}</span>${grpHtml}</div><button type="button" class="download-btn" data-tid="${item.id}" data-title="${safeTitle}" data-sub="${safeSub}" data-grp="${item.raw_group||''}" onclick="openQbtFromBtn(this)">推送</button></div><div class="tags-wrapper"><div class="tags-top">${tTop}</div><div class="tags-bottom">${tBot}</div></div></div></div>`);
                    });
                    document.querySelectorAll('.lazy-load:not([data-observed])').forEach(img => { img.setAttribute('data-observed', '1'); if (window.lazyObserver) window.lazyObserver.observe(img); });
                    if (added === 0 || currentPage >= totalPages) { hasMore = false; btn.innerText = "已加载全部结果"; btn.onclick = null; }
                    else { btn.innerText = `向下划动或点击加载第 ${currentPage + 1} 页 ⚡`; }
                }).catch(() => {
                    const rBtn = document.getElementById('topRefreshBtn');
                    if (rBtn) rBtn.classList.remove('spinning');
                    isLoading = false;
                    btn.innerText = "网络异常，点击重试";
                });
        }
    </script>
</body>
</html>
"""

DETAIL_TEMPLATE = """
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover">
    <meta name="theme-color" id="themeColorMeta" content="#ffffff">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <title>{{ title }}</title>
    <style>
        :root { --bg-color: #faf8f5; --card-bg: #ffffff; --topbar-bg: #ffffff; --text-main: #27272a; --text-sub: #71717a; --border-color: #ede9e3; --primary-color: {{ site_cfg.primary }}; }
        [data-theme="dark"] { --bg-color: #0a1020; --card-bg: #111828; --topbar-bg: #101727; --text-main: #e2e8f0; --text-sub: #94a3b8; --border-color: #1e293b; --primary-color: {{ site_cfg.primary_dark }}; }
        body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif; background: var(--bg-color); color: var(--text-main); margin: 0; padding: calc(58px + env(safe-area-inset-top, 0px)) 10px 30px 10px; line-height: 1.55; }
        .top-bar { position: fixed; top: 0; left: 0; right: 0; height: 50px; background: var(--topbar-bg); display: flex; align-items: center; justify-content: space-between; padding: env(safe-area-inset-top, 0px) 12px 0 12px; box-shadow: 0 1px 3px rgba(0,0,0,0.06); z-index: 100; }
        .back-btn { color: var(--primary-color); font-weight: bold; font-size: 14px; text-decoration: none; padding: 6px 10px; border-radius: 8px; background: rgba(128,128,128,0.12); }
        .ext-btn { color: var(--text-sub); font-size: 12px; text-decoration: none; padding: 5px 10px; border-radius: 8px; border: 1px solid var(--border-color); }
        .card { background: var(--card-bg); border-radius: 10px; padding: 14px; margin-bottom: 12px; border: 1px solid var(--border-color); }
        .d-title { font-size: 15px; font-weight: bold; word-break: break-all; margin-bottom: 6px; }
        .d-sub { font-size: 13px; color: var(--text-sub); margin-bottom: 10px; }
        .d-poster { display: block; max-width: 220px; width: 100%; border-radius: 8px; margin: 10px auto; }
        .d-meta { font-size: 12px; color: var(--text-sub); background: var(--bg-color); padding: 8px 10px; border-radius: 8px; margin-top: 8px; word-break: break-all; }
        .d-body { font-size: 13px; word-break: break-word; overflow-x: auto; }
        .d-body img { max-width: 100% !important; height: auto !important; border-radius: 6px; margin: 6px 0; display: block; }
        .d-body pre, .d-body code { white-space: pre-wrap; word-break: break-all; font-size: 11px; background: var(--bg-color); padding: 8px; border-radius: 6px; display: block; overflow-x: auto; }
    </style>
</head>
<body>
    <script>if (localStorage.getItem('h5pt_theme') === 'dark') { document.documentElement.setAttribute('data-theme', 'dark'); const tc = document.getElementById('themeColorMeta'); if (tc) tc.setAttribute('content', '#101727'); }</script>
    <div class="top-bar">
        <a href="javascript:history.length>1?history.back():location.href='/s/{{ site_id }}/'" class="back-btn">‹ 返回列表</a>
        <span style="font-weight:bold; font-size:14px;">{{ site_cfg.short_name }} · 详情</span>
        <a href="{{ origin_url }}" target="_blank" class="ext-btn">原站打开</a>
    </div>
    {% if error %}
        <div class="card" style="color:#dc2626; text-align:center; font-weight:bold;">{{ error }}</div>
    {% else %}
        <div class="card">
            <div class="d-title">{{ title }}</div>
            {% if subtitle %}<div class="d-sub">{{ subtitle }}</div>{% endif %}
            {% if poster %}<img class="d-poster" src="{{ poster }}" referrerpolicy="no-referrer" onload="if(this.naturalHeight<60||(this.naturalHeight>0&&this.naturalWidth/this.naturalHeight>1.9))this.style.display='none'" onerror="if(!this.dataset.px){this.dataset.px=1;this.src='/api/img_proxy?url='+encodeURIComponent(this.getAttribute('src'));}">{% endif %}
            {% if basic_info %}<div class="d-meta">{{ basic_info }}</div>{% endif %}
        </div>
        {% if descr_html %}<div class="card d-body">{{ descr_html | safe }}</div>{% endif %}
    {% endif %}
</body>
</html>
"""

# ================= 7. Flask 路由 =================
@app.route('/')
def root_index():
    return redirect(f"/s/{DEFAULT_SITE}/")

@app.route('/s/<site_id>/')
def site_index(site_id):
    ad = ADAPTERS.get(site_id)
    if not ad:
        return redirect(f"/s/{DEFAULT_SITE}/")
    cfg = ad.cfg
    tab = request.args.get('tab', cfg['default_tab'])
    cat = request.args.get('cat', 'all')
    query = request.args.get('q', '').strip()
    only_free = request.args.get('free') == '1'
    if tab == 'search' and not query:
        tab = cfg['default_tab']

    torrents, user_info, error_msg, total_pages = [], None, None, 999
    async_init = False
    next_page = 1
    force_refresh = request.args.get('refresh') == '1'

    if tab == 'account':
        user_info, error_msg = ad.fetch_account()
    elif tab != 'rss':
        entry, is_fresh, _ = (None, False, 0) if force_refresh else get_cached_list(site_id, tab, cat, query, only_free)
        if entry:
            torrents = _hydrate_posters(site_id, entry["torrents"])
            total_pages = entry["total_pages"]
            if not is_fresh:
                trigger_bg_refresh(site_id, tab, cat, query, only_free)
        else:
            # 冷缓存不阻塞主文档渲染：先秒出页面框架与骨架屏，前端异步拉取第 1 页
            async_init = True
            next_page = 0

    st = AUTO_SIGN_STATE.get(site_id, {})
    sign_done = (st.get("date") == datetime.date.today().isoformat())
    show_cats = bool(cfg.get("categories")) and tab not in ('rss', 'account')

    html_out = render_template_string(
        HTML_TEMPLATE,
        site_id=site_id, site_cfg=cfg, enabled_sites=get_enabled_sites(),
        tab=tab, cat=cat, query=query, only_free=only_free, show_cats=show_cats,
        torrents=torrents, user_info=user_info, error=error_msg,
        async_init=async_init, next_page=next_page, total_pages=total_pages, qbt_servers=QBT_SERVERS,
        sign_done=sign_done,
        sign_msg=(f"✅ {st.get('msg', '今日已签到')}" if sign_done else "⏳ 今日待自动签到"),
        next_sign=st.get("next_time", ""),
        next_lottery=LOTTERY_NEXT_TIME.get(site_id, "")
    )
    return Response(html_out, headers={"Cache-Control": "no-store, no-cache, must-revalidate, max-age=0"})

@app.route('/s/<site_id>/api/load_more')
def site_load_more(site_id):
    ad = ADAPTERS.get(site_id)
    if not ad: return jsonify({"torrents": [], "error": "未知站点"})
    tab = request.args.get('tab', ad.cfg['default_tab'])
    cat = request.args.get('cat', 'all')
    query = request.args.get('q', '').strip()
    only_free = request.args.get('free') == '1'
    page = int(request.args.get('page', 1))
    force_refresh = request.args.get('refresh') == '1'

    if page == 0:
        if not force_refresh:
            entry, is_fresh, _ = get_cached_list(site_id, tab, cat, query, only_free)
            if entry:
                if not is_fresh:
                    trigger_bg_refresh(site_id, tab, cat, query, only_free)
                torrents = _hydrate_posters(site_id, entry["torrents"])
                return jsonify({"torrents": torrents, "next_page": 1, "total_pages": entry["total_pages"], "raw_count": len(torrents), "error": None})
        torrents, err, raw_count, total_pages = fetch_and_cache_page0(site_id, tab, cat, query, only_free)
        return jsonify({"torrents": torrents, "next_page": 1, "total_pages": total_pages, "raw_count": raw_count, "error": err})

    torrents, err, raw_count, total_pages = ad.fetch_page(tab=tab, cat=cat, page=page, query=query, only_free=only_free)
    return jsonify({"torrents": torrents, "next_page": page + 1, "total_pages": total_pages, "raw_count": raw_count, "error": err})

@app.route('/s/<site_id>/api/extra/<int:tid>')
def site_extra(site_id, tid):
    ad = ADAPTERS.get(site_id)
    if not ad: return jsonify({"img": ""})
    return jsonify(ad.fetch_extra(tid))

@app.route('/s/<site_id>/detail/<int:tid>')
def site_detail(site_id, tid):
    ad = ADAPTERS.get(site_id)
    if not ad: return redirect(f"/s/{DEFAULT_SITE}/")
    info = ad.fetch_detail_page(tid)
    return render_template_string(DETAIL_TEMPLATE, site_id=site_id, site_cfg=ad.cfg, **info)

@app.route('/s/<site_id>/download/<int:tid>')
def site_download(site_id, tid):
    ad = ADAPTERS.get(site_id)
    if not ad: return "未知站点", 404
    content, err = ad.download_torrent_bytes(tid)
    if err: return err, 500
    return Response(content, mimetype="application/x-bittorrent", headers={"Content-Disposition": f"attachment;filename={site_id}_{tid}.torrent"})

@app.route('/s/<site_id>/api/signin')
def site_signin(site_id):
    ad = ADAPTERS.get(site_id)
    if not ad: return jsonify({"ok": False, "msg": "未知站点"})
    ok, msg = ad.do_signin()
    st = AUTO_SIGN_STATE.get(site_id, {})
    return jsonify({"ok": ok, "msg": msg, "status": f"✅ {st.get('msg', '已签到')}" if ok else "⚠️ 签到失败"})

@app.route('/s/<site_id>/api/lottery')
def site_lottery(site_id):
    ad = ADAPTERS.get(site_id)
    if not ad: return jsonify({"ok": False, "msg": "未知站点"})
    ok, msg = ad.do_lottery()
    return jsonify({"ok": ok, "msg": msg})

@app.route('/api/img_proxy')
def api_img_proxy():
    url = (request.args.get('url') or '').strip()
    if not url or not re.match(r'^https?://', url, re.I):
        return "", 400
    parsed = urllib.parse.urlparse(url)
    host = (parsed.hostname or '').lower()
    if not host or host in ('localhost', '127.0.0.1', '::1') or host.startswith(('192.168.', '10.', '172.16.', '172.17.', '172.18.', '172.19.', '172.2', '172.30.', '172.31.')):
        return "", 403

    with IMG_PROXY_LOCK:
        cached = IMG_PROXY_CACHE.get(url)
        if cached:
            IMG_PROXY_CACHE.move_to_end(url)
            return Response(cached[0], mimetype=cached[1], headers={"Cache-Control": "public, max-age=86400"})

    hdrs = {"User-Agent": UA_STR, "Accept": "image/avif,image/webp,image/apng,image/*,*/*;q=0.8"}
    if 'doubanio.com' in host:
        hdrs["Referer"] = "https://movie.douban.com/"
    t_proxy = TMDB_PROXY.strip()
    proxy_dict = {"http": t_proxy, "https": t_proxy} if t_proxy else None

    attempts = [None, proxy_dict] if proxy_dict else [None]
    seen_p = []
    for p in attempts:
        if p in seen_p:
            continue
        seen_p.append(p)
        try:
            r = HTTP_SESSION.get(url, headers=hdrs, proxies=p, timeout=(4, 10))
            ct = (r.headers.get('Content-Type') or 'image/jpeg').split(';')[0].strip()
            if r.status_code == 200 and r.content and (ct.startswith('image/') or len(r.content) > 512):
                if not ct.startswith('image/'):
                    ct = 'image/jpeg'
                if len(r.content) <= 450 * 1024:
                    with IMG_PROXY_LOCK:
                        IMG_PROXY_CACHE[url] = (r.content, ct)
                        if len(IMG_PROXY_CACHE) > 150:
                            IMG_PROXY_CACHE.popitem(last=False)
                return Response(r.content, mimetype=ct, headers={"Cache-Control": "public, max-age=86400"})
        except Exception:
            continue
    return "", 502

def _load_rss_disk_cache():
    try:
        if os.path.exists(RSS_CACHE_FILE):
            with open(RSS_CACHE_FILE, "r", encoding="utf-8") as f:
                raw = json.load(f)
            with RSS_PROXY_LOCK:
                for u, item in raw.items():
                    if isinstance(item, dict) and item.get("body"):
                        RSS_PROXY_CACHE[u] = {
                            "ts": float(item.get("ts", 0)),
                            "body": item["body"].encode("utf-8", errors="ignore"),
                            "ct": item.get("ct", "application/rss+xml")
                        }
    except Exception:
        pass

def _save_rss_disk_cache():
    try:
        with RSS_PROXY_LOCK:
            snap = {
                u: {"ts": v["ts"], "ct": v["ct"], "body": v["body"].decode("utf-8", errors="ignore")}
                for u, v in list(RSS_PROXY_CACHE.items())[-40:]
            }
        tmp = RSS_CACHE_FILE + ".tmp"
        with open(tmp, "w", encoding="utf-8") as f:
            json.dump(snap, f, ensure_ascii=False)
        os.replace(tmp, RSS_CACHE_FILE)
    except Exception:
        pass

_load_rss_disk_cache()

def _find_site_cookie_for_host(host):
    for cfg in SITE_CONFIGS.values():
        b_host = (urllib.parse.urlparse(cfg.get("base_url") or "").hostname or "").lower()
        if b_host and (host == b_host or host.endswith("." + b_host) or b_host.endswith("." + host)):
            ck = (cfg.get("cookie") or "").strip()
            if ck and "在此填入" not in ck:
                return ck
    return ""

def _fetch_rss_upstream(url, host):
    """多策略抓取公网 RSS：优先复用上次成功策略（qB UA直连 / 带站Cookie直连 / 7890代理），自动绕过 CF 盾"""
    site_cookie = _find_site_cookie_for_host(host)
    t_proxy = TMDB_PROXY.strip()
    proxy_dict = {"http": t_proxy, "https": t_proxy} if t_proxy else None
    accept_hdr = "application/rss+xml, application/xml, text/xml, */*;q=0.8"

    h_qb = {"User-Agent": "qBittorrent/4.6.7", "Accept": accept_hdr}
    h_chrome = {"User-Agent": UA_STR, "Accept": accept_hdr}
    if site_cookie:
        h_chrome_ck = {**h_chrome, "Cookie": site_cookie}
    else:
        h_chrome_ck = None

    # 策略顺序：有站 Cookie 优先带 Cookie 直连（解决 audiences.me 等 CF 拦截），其次 qB 原生 UA 直连，再走 7890 代理
    strategies = []
    if h_chrome_ck:
        strategies.append(("direct+cookie", h_chrome_ck, None))
    strategies.append(("direct+qbUA", h_qb, None))
    strategies.append(("direct+chrome", h_chrome, None))
    if proxy_dict:
        strategies.append(("proxy+qbUA", h_qb, proxy_dict))
        if h_chrome_ck:
            strategies.append(("proxy+cookie", h_chrome_ck, proxy_dict))
        strategies.append(("proxy+chrome", h_chrome, proxy_dict))

    # 如果该域名之前有成功策略，优先尝试它
    best = RSS_BEST_STRATEGY.get(host)
    if best:
        strategies.sort(key=lambda x: 0 if x[0] == best else 1)

    last_err = "no response"
    for name, hdrs, px in strategies:
        try:
            r = requests.get(url, headers=hdrs, proxies=px, timeout=(3, 7))
            head = (r.content or b"")[:800].lstrip().lower()
            if r.status_code == 200 and r.content and (b"<rss" in head or b"<feed" in head or b"<?xml" in head):
                ct = (r.headers.get("Content-Type") or "application/rss+xml; charset=utf-8").split(";")[0].strip()
                RSS_BEST_STRATEGY[host] = name
                RSS_RATE_LIMIT_UNTIL.pop(host, None)
                now = time.time()
                with RSS_PROXY_LOCK:
                    if len(RSS_PROXY_CACHE) > 80:
                        oldest = sorted(RSS_PROXY_CACHE.items(), key=lambda kv: kv[1]["ts"])[:20]
                        for k, _ in oldest: RSS_PROXY_CACHE.pop(k, None)
                    RSS_PROXY_CACHE[url] = {"ts": now, "body": r.content, "ct": ct}
                threading.Thread(target=_save_rss_disk_cache, daemon=True).start()
                return r.content, ct
            last_err = f"{name}: HTTP {r.status_code}"
            if r.status_code == 429:
                ra = r.headers.get("Retry-After", "")
                cooldown = int(ra) if ra.isdigit() else 300
                cooldown = max(180, min(cooldown, 600))
                RSS_RATE_LIMIT_UNTIL[host] = time.time() + cooldown
                print(f"[RSS_PROXY 429] {host} 触发限流，熔断冷却 {cooldown}s", flush=True)
                return None, f"{name}: HTTP 429 (cooldown {cooldown}s)"
        except Exception as e:
            last_err = f"{name}: {type(e).__name__}"
            continue
    print(f"[RSS_PROXY FAIL] {host} -> {last_err}", flush=True)
    return None, last_err

def _get_rss_url_lock(url):
    with RSS_PROXY_LOCK:
        lk = RSS_URL_LOCKS.get(url)
        if lk is None:
            lk = threading.Lock()
            RSS_URL_LOCKS[url] = lk
        return lk

def _rewrite_rss_torrent_urls(xml_bytes, lan_base):
    """将 RSS XML 中的种子下载链接改写为本机 /api/torrent_proxy 中转，避免 qB 拉取 .torrent 时公网直连超时"""
    if not xml_bytes or not lan_base:
        return xml_bytes
    try:
        text = xml_bytes.decode("utf-8", errors="replace")
    except Exception:
        return xml_bytes

    def _wrap(raw_url):
        u = raw_url.replace("&amp;", "&").strip()
        if not u or not re.match(r'^https?://', u, re.I) or "/api/torrent_proxy?" in u:
            return raw_url
        return f"{lan_base}/api/torrent_proxy?url={urllib.parse.quote(u, safe='')}"

    def _rep_enc(m):
        return f"{m.group(1)}{_wrap(m.group(2))}{m.group(3)}"
    text = re.sub(r'(<enclosure\b[^>]*?\burl=["\'])([^"\']+)(["\'])', _rep_enc, text, flags=re.I)

    def _is_dl_url(u):
        ul = u.lower()
        return any(k in ul for k in ('download.php', '/download', '.torrent', 'downhash=', 'dl=1', 'linktype=dl', '/torrents/'))

    def _rep_link(m):
        prefix, body, suffix = m.group(1), m.group(2).strip(), m.group(3)
        if body.startswith("<![CDATA[") and body.endswith("]]>"):
            inner = body[9:-3].strip()
            if _is_dl_url(inner):
                return f"{prefix}<![CDATA[{_wrap(inner)}]]>{suffix}"
        elif _is_dl_url(body):
            return f"{prefix}{_wrap(body)}{suffix}"
        return m.group(0)
    text = re.sub(r'(<link>)(.*?)(</link>)', _rep_link, text, flags=re.I | re.S)
    return text.encode("utf-8")

@app.route('/api/torrent_proxy')
def api_torrent_proxy():
    """本机局域网 .torrent 种子文件防超时中转：自动复用成功策略 + 带 Cookie / 切 7890 代理重试"""
    url = (request.args.get('url') or '').strip()
    if not url or not re.match(r'^https?://', url, re.I):
        return "invalid url", 400
    parsed = urllib.parse.urlparse(url)
    host = (parsed.hostname or '').lower()
    if not host or host in ('localhost', '127.0.0.1', '::1') or host.startswith(('192.168.', '10.', '172.16.', '172.17.', '172.18.', '172.19.', '172.2', '172.30.', '172.31.')):
        return "forbidden", 403

    site_cookie = _find_site_cookie_for_host(host)
    t_proxy = TMDB_PROXY.strip()
    proxy_dict = {"http": t_proxy, "https": t_proxy} if t_proxy else None
    h_qb = {"User-Agent": "qBittorrent/4.6.7", "Accept": "application/x-bittorrent, */*;q=0.8"}
    h_chrome = {"User-Agent": UA_STR, "Accept": "application/x-bittorrent, */*;q=0.8"}
    h_chrome_ck = {**h_chrome, "Cookie": site_cookie} if site_cookie else None

    strategies = []
    if h_chrome_ck:
        strategies.append(("direct+cookie", h_chrome_ck, None))
    strategies.append(("direct+qbUA", h_qb, None))
    strategies.append(("direct+chrome", h_chrome, None))
    if proxy_dict:
        strategies.append(("proxy+qbUA", h_qb, proxy_dict))
        if h_chrome_ck:
            strategies.append(("proxy+cookie", h_chrome_ck, proxy_dict))
        strategies.append(("proxy+chrome", h_chrome, proxy_dict))

    best = RSS_BEST_STRATEGY.get(host)
    if best:
        strategies.sort(key=lambda x: 0 if x[0] == best else 1)

    last_err = "no response"
    for name, hdrs, px in strategies:
        try:
            r = requests.get(url, headers=hdrs, proxies=px, timeout=(4, 10))
            if r.status_code == 200 and r.content and r.content[:1] == b"d" and (b"announce" in r.content[:400] or b"info" in r.content[:400]):
                RSS_BEST_STRATEGY[host] = name
                return Response(r.content, mimetype="application/x-bittorrent")
            last_err = f"{name}: HTTP {r.status_code}"
        except Exception as e:
            last_err = f"{name}: {type(e).__name__}"
            continue
    print(f"[TORRENT_PROXY FAIL] {host} -> {last_err}", flush=True)
    return f"upstream torrent failed: {last_err}", 502

@app.route('/api/rss_proxy')
def api_rss_proxy():
    """本机局域网 RSS 防超时/防 429 限流中转：同源并发合并 + 最小拉取间隔保护 + 429 自动熔断冷却 + 种子链接自动中转"""
    url = (request.args.get('url') or '').strip()
    if not url or not re.match(r'^https?://', url, re.I):
        return "invalid url", 400
    parsed = urllib.parse.urlparse(url)
    host = (parsed.hostname or '').lower()
    if not host or host in ('localhost', '127.0.0.1', '::1') or host.startswith(('192.168.', '10.', '172.16.', '172.17.', '172.18.', '172.19.', '172.2', '172.30.', '172.31.')):
        return "forbidden", 403

    no_cache_hdrs = {"Cache-Control": "no-store, no-cache, must-revalidate, max-age=0"}
    lan_base = request.host_url.rstrip('/')
    force = request.args.get('force') == '1'
    min_interval = 300 if "audiences.me" in host else 180

    with _get_rss_url_lock(url):
        now = time.time()
        with RSS_PROXY_LOCK:
            cached = RSS_PROXY_CACHE.get(url)

        if cached and not force and (now - cached["ts"] < min_interval):
            return Response(_rewrite_rss_torrent_urls(cached["body"], lan_base), mimetype=cached["ct"], headers=no_cache_hdrs)

        rl_until = RSS_RATE_LIMIT_UNTIL.get(host, 0)
        if not force and now < rl_until:
            if cached and (now - cached["ts"] < 3600):
                return Response(_rewrite_rss_torrent_urls(cached["body"], lan_base), mimetype=cached["ct"], headers=no_cache_hdrs)
            return f"upstream rss rate-limited, retry in {int(rl_until - now)}s", 502

        body, ct_or_err = _fetch_rss_upstream(url, host)
        if body:
            return Response(_rewrite_rss_torrent_urls(body, lan_base), mimetype=ct_or_err, headers=no_cache_hdrs)

        if cached and (now - cached["ts"] < 1800):
            return Response(_rewrite_rss_torrent_urls(cached["body"], lan_base), mimetype=cached["ct"], headers=no_cache_hdrs)
        return f"upstream rss failed: {ct_or_err}", 502

@app.route('/api/qbt/rss/heal', methods=['POST'])
def api_qbt_rss_heal():
    data = request.get_json(force=True)
    srv_id = data.get('server', '188')
    force_rebuild = bool(data.get('force', False))
    return jsonify(heal_qbt_rss_node(srv_id, force_rebuild=force_rebuild))

@app.route('/api/qbt/rss/migrate_proxy', methods=['POST'])
def api_qbt_rss_migrate_proxy():
    """将指定 qB 节点的所有公网 RSS 订阅一键切换为本机 /api/rss_proxy 中转，并同步更新规则里的 affectedFeeds"""
    data = request.get_json(force=True)
    srv_id = data.get('server', '188')
    lan_base = (data.get('lanBase') or '').strip().rstrip('/')
    if not lan_base:
        lan_base = f"http://{_detect_lan_ip()}:{PORT}"
    if not re.match(r'^https?://', lan_base, re.I):
        return jsonify({"ok": False, "msg": "中转地址格式错误，需以 http:// 开头"})

    sess, base_url, err = get_qbt_session(srv_id)
    if err:
        return jsonify({"ok": False, "msg": err})
    try:
        items_r = sess.get(f"{base_url}/api/v2/rss/items", params={"withData": "false"}, timeout=6)
        feeds = _collect_qbt_feeds(items_r.json() if items_r.status_code == 200 else {})
        url_map = {}
        migrated = 0
        for path, url, _, _ in feeds:
            if "/api/rss_proxy?" in url:
                continue
            new_url = f"{lan_base}/api/rss_proxy?url={urllib.parse.quote(url, safe='')}"
            sess.post(f"{base_url}/api/v2/rss/removeItem", data={"path": path}, timeout=6)
            time.sleep(0.3)
            sess.post(f"{base_url}/api/v2/rss/addFeed", data={"url": new_url, "path": path}, timeout=6)
            url_map[url] = new_url
            migrated += 1

        rules_updated = 0
        if url_map:
            rules_r = sess.get(f"{base_url}/api/v2/rss/rules", timeout=6)
            rules_dict = rules_r.json() if rules_r.status_code == 200 else {}
            for rname, rdef in rules_dict.items():
                aff = rdef.get("affectedFeeds") or []
                new_aff = [url_map.get(u.strip(), u) for u in aff]
                if new_aff != aff:
                    rdef["affectedFeeds"] = new_aff
                    sess.post(f"{base_url}/api/v2/rss/setRule", data={"ruleName": rname, "ruleDef": json.dumps(rdef, ensure_ascii=False)}, timeout=6)
                    rules_updated += 1
        if migrated == 0:
            return jsonify({"ok": True, "msg": "该节点所有订阅源均已使用本机防超时中转，无需重复切换！"})
        return jsonify({"ok": True, "msg": f"已将 {migrated} 个订阅源切至本机中转 ({lan_base})，并同步更新 {rules_updated} 条追更规则！"})
    except Exception as e:
        return jsonify({"ok": False, "msg": f"切换中转异常: {str(e)}"})

@app.route('/api/series_year')
def api_series_year():
    return jsonify(lookup_series_first_year(
        cn_name=request.args.get('cn', ''),
        en_name=request.args.get('en', ''),
        imdb_id=request.args.get('imdb', ''),
        max_year=request.args.get('max_year', '')
    ))

@app.route('/api/qbt/meta')
def api_qbt_meta():
    srv_id = request.args.get('server', '188')
    site_id = request.args.get('site', DEFAULT_SITE)
    sess, base_url, err = get_qbt_session(srv_id)
    if err: return jsonify({"ok": False, "msg": err})
    try:
        ver_r = sess.get(f"{base_url}/api/v2/app/version", timeout=4)
        cats_r = sess.get(f"{base_url}/api/v2/torrents/categories", timeout=4)
        tags_r = sess.get(f"{base_url}/api/v2/torrents/tags", timeout=4)
        cats_dict = cats_r.json() if cats_r.status_code == 200 else {}
        feeds = _get_site_feeds(SITE_CONFIGS.get(site_id, {}))
        return jsonify({
            "ok": True,
            "version": ver_r.text.strip(),
            "categories": [{"name": k, "savePath": v.get("savePath", "")} for k, v in cats_dict.items()],
            "tags": tags_r.json() if tags_r.status_code == 200 else [],
            "rss_feeds": feeds,
            "has_rss": bool(feeds)
        })
    except Exception as e:
        return jsonify({"ok": False, "msg": f"读取节点元数据失败: {str(e)}"})

@app.route('/api/qbt/rss/rules')
def api_qbt_rss_rules():
    srv_id = request.args.get('server', '188')
    sess, base_url, err = get_qbt_session(srv_id)
    if err: return jsonify({"ok": False, "msg": err})
    try:
        r = sess.get(f"{base_url}/api/v2/rss/rules", timeout=5)
        rules_dict = r.json() if r.status_code == 200 else {}
        # 汇总 9 个站的所有 RSS 链接映射表，方便规则页直观显示来源
        url_to_label = {}
        for sid, scfg in SITE_CONFIGS.items():
            for lbl, u in _get_site_feeds(scfg).items():
                url_to_label[u] = f"{scfg['short_name']}-{lbl}" if lbl != scfg['short_name'] else scfg['short_name']
        rules_list = []
        for name, defn in rules_dict.items():
            defn['name'] = name
            aff = defn.get('affectedFeeds') or []
            labels = []
            for u in aff:
                raw_u = _unwrap_rss_proxy_url(u)
                lbl = url_to_label.get(raw_u, raw_u[:22] + '...')
                if "/api/rss_proxy?" in u:
                    lbl = f"🛡️{lbl}"
                labels.append(lbl)
            defn['feedLabel'] = ' + '.join(labels) if labels else '全部源'
            rules_list.append(defn)
        items_r = sess.get(f"{base_url}/api/v2/rss/items", params={"withData": "false"}, timeout=5)
        feeds_info = _collect_qbt_feeds(items_r.json() if items_r.status_code == 200 else {})
        err_feeds = [p for p, _, he, _ in feeds_info if he]
        proxied_cnt = sum(1 for _, u, _, _ in feeds_info if "/api/rss_proxy?" in u)
        return jsonify({
            "ok": True, "rules": rules_list,
            "feed_total": len(feeds_info), "feed_err": len(err_feeds),
            "feed_err_names": err_feeds, "feed_proxied": proxied_cnt,
            "heal_log": RSS_HEAL_LOG.get(srv_id, {}).get("msg", ""),
            "lan_base": f"http://{_detect_lan_ip()}:{PORT}"
        })
    except Exception as e:
        return jsonify({"ok": False, "msg": f"读取 RSS 规则异常: {str(e)}"})

@app.route('/api/qbt/rss/add', methods=['POST'])
def api_qbt_rss_add():
    data = request.get_json(force=True)
    site_id = data.get('site', DEFAULT_SITE)
    srv_id = data.get('server', '188')
    rule_name = data.get('name', '').strip()
    must_contain = data.get('mustContain', '').strip()
    must_not_contain = data.get('mustNotContain', '').strip()
    smart_filter = bool(data.get('smartFilter', False))
    category = data.get('category', '').strip()
    tags_str = data.get('tags', '').strip()
    affected_feeds = [u.strip() for u in (data.get('affectedFeeds') or []) if u and u.strip()]
    if not rule_name or not must_contain:
        return jsonify({"ok": False, "msg": "规则名称与匹配正则不能为空"})

    sess, base_url, err = get_qbt_session(srv_id)
    if err: return jsonify({"ok": False, "msg": err})
    try:
        sess.post(f"{base_url}/api/v2/app/setPreferences", data={"json": json.dumps({"rss_processing_enabled": True, "rss_auto_downloading_enabled": True})}, timeout=5)
        site_cfg = SITE_CONFIGS.get(site_id, {})
        feeds_map = _get_site_feeds(site_cfg)
        if not affected_feeds and feeds_map:
            affected_feeds = list(feeds_map.values())

        if affected_feeds:
            items_r = sess.get(f"{base_url}/api/v2/rss/items", timeout=5)
            existing_feeds = _collect_qbt_feeds(items_r.json() if items_r.status_code == 200 else {})
            raw_to_existing = {_unwrap_rss_proxy_url(u): u for _, u, _, _ in existing_feeds}
            url_to_lbl = {v: k for k, v in feeds_map.items()}
            resolved_feeds = []
            for feed_url in affected_feeds:
                raw_f = _unwrap_rss_proxy_url(feed_url)
                if raw_f in raw_to_existing:
                    resolved_feeds.append(raw_to_existing[raw_f])
                else:
                    lbl = url_to_lbl.get(raw_f, "")
                    path_name = f"{site_cfg.get('name', site_id)}-{lbl}" if (lbl and lbl != site_cfg.get('short_name')) else site_cfg.get("name", site_id)
                    sess.post(f"{base_url}/api/v2/rss/addFeed", data={"url": feed_url, "path": path_name}, timeout=5)
                    resolved_feeds.append(feed_url)
            affected_feeds = resolved_feeds

        tags_list = [t.strip() for t in tags_str.split(',') if t.strip()]
        rule_def = {
            "enabled": True, "mustContain": must_contain, "mustNotContain": must_not_contain,
            "useRegex": True, "episodeFilter": "", "smartFilter": smart_filter,
            "previouslyMatchedEpisodes": [], "affectedFeeds": affected_feeds,
            "ignoreDays": 0, "lastMatch": "", "addPaused": False,
            "assignedCategory": category, "savePath": "",
            "torrentParams": {"category": category, "tags": tags_list, "paused": False}
        }
        res = sess.post(f"{base_url}/api/v2/rss/setRule", data={"ruleName": rule_name, "ruleDef": json.dumps(rule_def, ensure_ascii=False)}, timeout=6)
        if res.status_code == 200:
            return jsonify({"ok": True, "msg": f"RSS 追剧规则【{rule_name}】已下发至 {QBT_SERVERS[srv_id]['name']}！"})
        return jsonify({"ok": False, "msg": f"qB 拒绝保存规则: {res.text}"})
    except Exception as e:
        return jsonify({"ok": False, "msg": f"下发 RSS 规则异常: {str(e)}"})

@app.route('/api/qbt/rss/toggle', methods=['POST'])
def api_qbt_rss_toggle():
    data = request.get_json(force=True)
    srv_id, rule_name, enabled = data.get('server', '188'), data.get('name', ''), bool(data.get('enabled', True))
    sess, base_url, err = get_qbt_session(srv_id)
    if err: return jsonify({"ok": False, "msg": err})
    try:
        rules = sess.get(f"{base_url}/api/v2/rss/rules", timeout=5).json()
        if rule_name not in rules: return jsonify({"ok": False, "msg": "未找到该规则"})
        rules[rule_name]['enabled'] = enabled
        res = sess.post(f"{base_url}/api/v2/rss/setRule", data={"ruleName": rule_name, "ruleDef": json.dumps(rules[rule_name], ensure_ascii=False)}, timeout=5)
        return jsonify({"ok": res.status_code == 200, "msg": "状态已更新"})
    except Exception as e:
        return jsonify({"ok": False, "msg": str(e)})

@app.route('/api/qbt/rss/delete', methods=['POST'])
def api_qbt_rss_delete():
    data = request.get_json(force=True)
    srv_id, rule_name = data.get('server', '188'), data.get('name', '')
    sess, base_url, err = get_qbt_session(srv_id)
    if err: return jsonify({"ok": False, "msg": err})
    try:
        res = sess.post(f"{base_url}/api/v2/rss/removeRule", data={"ruleName": rule_name}, timeout=5)
        return jsonify({"ok": res.status_code == 200, "msg": "已删除"})
    except Exception as e:
        return jsonify({"ok": False, "msg": str(e)})

def _bdecode_with_info_span(data):
    n = len(data)
    info_span = [None, None]
    def _dec(pos, depth=0):
        c = data[pos:pos+1]
        if c == b'i':
            end = data.index(b'e', pos + 1)
            return int(data[pos+1:end]), end + 1
        elif c == b'l':
            pos += 1
            out = []
            while data[pos:pos+1] != b'e':
                v, pos = _dec(pos, depth + 1)
                out.append(v)
            return out, pos + 1
        elif c == b'd':
            pos += 1
            out = {}
            while data[pos:pos+1] != b'e':
                k, pos = _dec(pos, depth + 1)
                v_start = pos
                v, pos = _dec(pos, depth + 1)
                if depth == 0 and k == b'info':
                    info_span[0], info_span[1] = v_start, pos
                out[k] = v
            return out, pos + 1
        elif c.isdigit():
            colon = data.index(b':', pos)
            ln = int(data[pos:colon])
            s0 = colon + 1
            return data[s0:s0+ln], s0 + ln
        raise ValueError(f"invalid bencode byte at {pos}")
    obj, _ = _dec(0, 0)
    return obj, tuple(info_span)

def _parse_torrent_meta(raw_bytes):
    meta, (s0, e0) = _bdecode_with_info_span(raw_bytes)
    info = meta.get(b'info') or {}
    info_hash = hashlib.sha1(raw_bytes[s0:e0]).hexdigest().lower() if (s0 is not None and e0 is not None) else ""
    video_exts = ('.mkv', '.mp4', '.ts', '.m2ts', '.avi', '.mov', '.wmv', '.flv', '.rmvb', '.webm')
    def _extract_ep(name):
        m = re.search(r'(?i)(?:S\d{1,2}\s*E|EP?|第)\s*0*(\d{1,4})(?:\s*[集期话]|(?![0-9pPkK]))', name)
        if m:
            num = int(m.group(1))
            return f"E{num:02d}", num
        return "", 0
    files = []
    if b'files' in info and isinstance(info[b'files'], list):
        for idx, fobj in enumerate(info[b'files']):
            parts = fobj.get(b'path.utf-8') or fobj.get(b'path') or []
            p_str = "/".join(p.decode('utf-8', errors='replace') for p in parts)
            name = p_str.rsplit('/', 1)[-1] if p_str else f"file_{idx}"
            sz = int(fobj.get(b'length') or 0)
            ep, ep_num = _extract_ep(name)
            files.append({"idx": idx, "name": name, "path": p_str, "size": sz, "size_str": format_bytes(sz), "is_video": name.lower().endswith(video_exts), "ep": ep, "ep_num": ep_num})
    else:
        raw_name = info.get(b'name.utf-8') or info.get(b'name') or b'torrent_file'
        name = raw_name.decode('utf-8', errors='replace')
        sz = int(info.get(b'length') or 0)
        ep, ep_num = _extract_ep(name)
        files.append({"idx": 0, "name": name, "path": name, "size": sz, "size_str": format_bytes(sz), "is_video": name.lower().endswith(video_exts), "ep": ep, "ep_num": ep_num})
    return info_hash, files

def _get_torrent_bytes_cached(site_id, tid):
    key = (site_id, str(tid))
    now = time.time()
    with TORRENT_BYTES_LOCK:
        hit = TORRENT_BYTES_CACHE.get(key)
        if hit and (now - hit["ts"] < 600):
            return hit["bytes"], None
    ad = ADAPTERS.get(site_id)
    if not ad:
        return None, "未知站点"
    content, dl_err = ad.download_torrent_bytes(tid)
    if dl_err:
        return None, dl_err
    with TORRENT_BYTES_LOCK:
        if len(TORRENT_BYTES_CACHE) > 30:
            oldest = sorted(TORRENT_BYTES_CACHE.items(), key=lambda kv: kv[1]["ts"])[:10]
            for k, _ in oldest: TORRENT_BYTES_CACHE.pop(k, None)
        TORRENT_BYTES_CACHE[key] = {"ts": now, "bytes": content}
    return content, None

@app.route('/api/torrent/files')
def api_torrent_files():
    site_id = request.args.get('site', DEFAULT_SITE)
    tid = request.args.get('tid', '').strip()
    if not tid: return jsonify({"ok": False, "msg": "缺少种子 ID"})
    content, dl_err = _get_torrent_bytes_cached(site_id, tid)
    if dl_err: return jsonify({"ok": False, "msg": dl_err})
    try:
        info_hash, files = _parse_torrent_meta(content)
        return jsonify({"ok": True, "info_hash": info_hash, "files": files})
    except Exception as e:
        return jsonify({"ok": False, "msg": f"解析种子文件列表失败: {str(e)}"})

@app.route('/api/qbt/push', methods=['POST'])
def api_qbt_push():
    data = request.get_json(force=True)
    site_id = data.get('site', DEFAULT_SITE)
    tid = data.get('tid')
    srv_id = data.get('server', '188')
    category = data.get('category', '').strip()
    tags = data.get('tags', '').strip()
    paused = bool(data.get('paused', False))
    selected_files = data.get('selectedFiles')
    if not tid: return jsonify({"ok": False, "msg": "缺少种子 ID"})
    if site_id not in ADAPTERS: return jsonify({"ok": False, "msg": "未知站点"})

    sess, base_url, err = get_qbt_session(srv_id)
    if err: return jsonify({"ok": False, "msg": err})

    content, dl_err = _get_torrent_bytes_cached(site_id, tid)
    if dl_err: return jsonify({"ok": False, "msg": dl_err})

    partial_select = isinstance(selected_files, list) and len(selected_files) > 0
    info_hash, parsed_files = "", []
    if partial_select:
        try:
            info_hash, parsed_files = _parse_torrent_meta(content)
        except Exception as e:
            return jsonify({"ok": False, "msg": f"解析种子结构失败: {str(e)}"})

    try:
        form_data = {}
        if category: form_data['category'] = category
        if tags: form_data['tags'] = tags
        if paused or partial_select:
            form_data['paused'] = 'true'
            form_data['stopped'] = 'true'
        files = {'torrents': (f'{site_id}_{tid}.torrent', content, 'application/x-bittorrent')}
        push_r = sess.post(f"{base_url}/api/v2/torrents/add", data=form_data, files=files, timeout=10)
        res_txt = push_r.text.strip()
        is_conflict = (push_r.status_code == 409 or res_txt.lower() == "conflict")
        is_ok = is_conflict or (push_r.status_code == 200 and ("Ok." in res_txt or '"success_count":1' in res_txt.replace(" ", "") or "added_torrent_ids" in res_txt))
        if not is_ok:
            return jsonify({"ok": False, "msg": f"qB 推送未成功: {res_txt}"})

        cat_info = f" [分类: {category}]" if category else ""
        if partial_select and info_hash:
            qb_files = None
            for _ in range(16):
                fr = sess.get(f"{base_url}/api/v2/torrents/files", params={"hash": info_hash}, timeout=5)
                if fr.status_code == 200:
                    try:
                        arr = fr.json()
                        if isinstance(arr, list) and len(arr) > 0:
                            qb_files = arr
                            break
                    except Exception:
                        pass
                time.sleep(0.25)
            if not qb_files:
                return jsonify({"ok": True, "msg": f"已暂停推送到 {QBT_SERVERS[srv_id]['name']}{cat_info}，但读取文件索引超时，请到 qB 内手动勾选集数。"})

            sel_set = set(int(x) for x in selected_files)
            all_qb_ids = [int(f.get("index", i)) for i, f in enumerate(qb_files)]
            if len(qb_files) == len(parsed_files):
                pick_ids = [i for i in all_qb_ids if i in sel_set]
                skip_ids = [i for i in all_qb_ids if i not in sel_set]
            else:
                wanted_names = {parsed_files[i]["name"] for i in sel_set if 0 <= i < len(parsed_files)}
                pick_ids, skip_ids = [], []
                for i, f in enumerate(qb_files):
                    fid = int(f.get("index", i))
                    fname = str(f.get("name", "")).rsplit("/", 1)[-1]
                    if fname in wanted_names: pick_ids.append(fid)
                    else: skip_ids.append(fid)

            if skip_ids:
                sess.post(f"{base_url}/api/v2/torrents/filePrio", data={"hash": info_hash, "id": "|".join(map(str, skip_ids)), "priority": 0}, timeout=6)
            if pick_ids:
                sess.post(f"{base_url}/api/v2/torrents/filePrio", data={"hash": info_hash, "id": "|".join(map(str, pick_ids)), "priority": 1}, timeout=6)

            if not paused:
                st_r = sess.post(f"{base_url}/api/v2/torrents/start", data={"hashes": info_hash}, timeout=5)
                if st_r.status_code == 404:
                    sess.post(f"{base_url}/api/v2/torrents/resume", data={"hashes": info_hash}, timeout=5)
                return jsonify({"ok": True, "msg": f"已推送到 {QBT_SERVERS[srv_id]['name']}{cat_info}，仅下载所选 {len(pick_ids)}/{len(qb_files)} 个文件！"})
            return jsonify({"ok": True, "msg": f"已暂停推送到 {QBT_SERVERS[srv_id]['name']}{cat_info}，并预设好 {len(pick_ids)}/{len(qb_files)} 个文件！"})

        if is_conflict:
            return jsonify({"ok": True, "msg": f"种子已在 {QBT_SERVERS[srv_id]['name']} 队列中（无需重复添加）"})
        if paused:
            return jsonify({"ok": True, "msg": f"已【暂停】推送到 {QBT_SERVERS[srv_id]['name']}{cat_info}（未开始下载，可在 qB 中选集后启动）！"})
        return jsonify({"ok": True, "msg": f"已成功推送到 {QBT_SERVERS[srv_id]['name']}{cat_info}！"})
    except Exception as e:
        return jsonify({"ok": False, "msg": f"推送到 qB 失败: {str(e)}"})

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=PORT, threaded=True)
```