---

title: "Termux之redo_agent"

author: "xxsky"

type: "posts"

date: 2026-12-26T16:04:05+08:00

subtitle: ""

image: ""

tags:
  - 技术
  - 学习

---

# 摘要

<!--more-->

脚本
```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
🔁 多端统一重推代理 (redo_agent_v4.py)
- 零第三方依赖，Windows 电脑端 & Android Termux 手机端通用
- 支持：查看待重推队列、单推/顺序全推、删记录、查日志、查看/强杀运行中的 qbt_delivery 进程
"""
import os
import sys
import json
import time
import shlex
import signal
import socket
import platform
import threading
import subprocess
from urllib.parse import urlparse, parse_qs
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

# ==========================================================
# ⚙️ 基础配置（可按需修改，也支持环境变量覆盖）
# ==========================================================
LISTEN_HOST = os.environ.get("REDO_AGENT_HOST", "0.0.0.0")
LISTEN_PORT = int(os.environ.get("REDO_AGENT_PORT", "5099"))
WORK_DIR = os.environ.get("REDO_AGENT_DIR", os.path.dirname(os.path.abspath(__file__)))
AGENT_TOKEN = os.environ.get("REDO_AGENT_TOKEN", "").strip()

HISTORY_FILE = os.path.join(WORK_DIR, "task_history.json")
SCRIPT_FILE = os.path.join(WORK_DIR, "qbt_delivery.py")
LOG_FILE = os.path.join(WORK_DIR, "redo_bg.log")

_batch_lock = threading.Lock()
_batch_state = {"queue": [], "running": False, "current": "", "stop_flag": False}
_hist_lock = threading.Lock()


def _read_history():
    with _hist_lock:
        if not os.path.isfile(HISTORY_FILE):
            return []
        try:
            with open(HISTORY_FILE, "r", encoding="utf-8", errors="replace") as f:
                d = json.load(f)
            return d if isinstance(d, list) else []
        except Exception:
            return []


def _write_history(data_list):
    with _hist_lock:
        tmp = f"{HISTORY_FILE}.{os.getpid()}.tmp"
        with open(tmp, "w", encoding="utf-8") as f:
            json.dump(data_list, f, ensure_ascii=False, indent=2)
        os.replace(tmp, HISTORY_FILE)


def _update_history_item(torrent, t_path, category, tag):
    data = _read_history()
    norm_p = os.path.normpath(t_path) if t_path else ""
    found = False
    for it in data:
        if it.get("torrent") == torrent and (os.path.normpath(it.get("path", "")) == norm_p or it.get("path") == t_path):
            it["category"] = category
            it["tag"] = tag
            found = True
            break
    if not found and torrent and t_path:
        data.insert(0, {"torrent": torrent, "path": t_path, "category": category, "tag": tag})
    _write_history(data)


def _delete_history_item(torrent="", t_path="", clear_all=False):
    if clear_all:
        _write_history([])
        return
    data = _read_history()
    norm_p = os.path.normpath(t_path) if t_path else ""
    new_data = [
        it for it in data
        if not (it.get("torrent") == torrent and (os.path.normpath(it.get("path", "")) == norm_p or it.get("path") == t_path))
    ]
    _write_history(new_data)


def _spawn_delivery(item, wait_finish=False):
    if not os.path.isfile(SCRIPT_FILE):
        raise FileNotFoundError(f"未找到上传脚本: {SCRIPT_FILE}")
    torrent = str(item.get("torrent") or "").strip()
    t_path = str(item.get("path") or "").strip()
    category = str(item.get("category") or "").strip()
    tag = str(item.get("tag") or "").strip()
    if not torrent or not t_path or not category:
        raise ValueError("任务参数不完整")

    cmd = [sys.executable, SCRIPT_FILE, torrent, t_path, category]
    if tag:
        cmd.append(tag)
    env = os.environ.copy()
    env["PYTHONIOENCODING"] = "utf-8"
    env["PYTHONUTF8"] = "1"
    env["REDO_AGENT_SPAWNED"] = "1"
    log_f = open(LOG_FILE, "a", encoding="utf-8", errors="replace")
    try:
        log_f.write(f"[{time.strftime('%Y-%m-%d %H:%M:%S')}] 🚀 拉起重推: [{category}] {torrent} | 标签: {tag or '(无)'}\n")
        log_f.flush()
        kwargs = {"cwd": WORK_DIR, "env": env, "stdin": subprocess.DEVNULL, "stdout": log_f, "stderr": log_f}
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


def _batch_worker():
    while True:
        with _batch_lock:
            if _batch_state["stop_flag"] or not _batch_state["queue"]:
                _batch_state["queue"].clear()
                _batch_state["running"] = False
                _batch_state["current"] = ""
                _batch_state["stop_flag"] = False
                return
            item = _batch_state["queue"].pop(0)
            _batch_state["current"] = str(item.get("torrent") or "")
        try:
            _spawn_delivery(item, wait_finish=True)
        except Exception as e:
            try:
                with open(LOG_FILE, "a", encoding="utf-8", errors="replace") as lf:
                    lf.write(f"[{time.strftime('%Y-%m-%d %H:%M:%S')}] ❌ 顺序重推启动失败: {e}\n")
            except Exception:
                pass
        time.sleep(1.5)


def _start_batch(items):
    with _batch_lock:
        _batch_state["queue"].extend(items)
        _batch_state["stop_flag"] = False
        if not _batch_state["running"]:
            _batch_state["running"] = True
            threading.Thread(target=_batch_worker, daemon=True).start()
        return len(_batch_state["queue"])


def _parse_delivery_args(cmdline_str):
    """从命令行解析出 qbt_delivery 的 (torrent, category, tag)"""
    try:
        parts = shlex.split(cmdline_str, posix=(os.name != "nt"))
    except Exception:
        parts = str(cmdline_str).split()
    parts = [p.strip('"').strip("'") for p in parts]
    idx = -1
    for i, p in enumerate(parts):
        if "qbt_delivery" in p.lower() and p.lower().endswith(".py"):
            idx = i
            break
    if idx < 0:
        return "", "", ""
    torrent = parts[idx + 1] if len(parts) > idx + 1 else ""
    category = parts[idx + 3] if len(parts) > idx + 3 else ""
    tag = parts[idx + 4] if len(parts) > idx + 4 else ""
    return torrent, category, tag


def list_delivery_procs():
    """跨平台列出本机正在运行的 qbt_delivery*.py 进程（自动排除自身与非上传进程）"""
    my_pid = os.getpid()
    procs = []
    if os.name == "nt":
        ps_cmd = (
            "[Console]::OutputEncoding = [System.Text.Encoding]::UTF8; "
            "$OutputEncoding = [System.Text.Encoding]::UTF8; "
            "Get-CimInstance Win32_Process -Filter \"Name like 'python%.exe'\" "
            "| Where-Object { $_.CommandLine -like '*qbt_delivery*' } "
            "| Select-Object ProcessId, CommandLine | ConvertTo-Json -Compress"
        )
        try:
            r = subprocess.run(
                ["powershell", "-NoProfile", "-Command", ps_cmd],
                capture_output=True, text=True, encoding="utf-8", errors="replace", timeout=8,
                creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0x08000000)
            )
            raw = (r.stdout or "").strip()
            if raw:
                obj = json.loads(raw)
                items = obj if isinstance(obj, list) else [obj]
                for it in items:
                    pid = int(it.get("ProcessId") or 0)
                    cmd = str(it.get("CommandLine") or "")
                    if pid <= 0 or pid == my_pid or "qbt_delivery" not in cmd.lower():
                        continue
                    torrent, cat, tag = _parse_delivery_args(cmd)
                    procs.append({
                        "pid": pid,
                        "torrent": torrent or cmd[:100],
                        "category": cat,
                        "tag": tag,
                        "cmdline": cmd[:260]
                    })
        except Exception:
            pass
    else:
        # Linux / Termux: 优先扫描 /proc，失败时回退 ps
        scanned = False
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
                        if "qbt_delivery" not in cmd.lower():
                            continue
                        idx = next((i for i, a in enumerate(args) if "qbt_delivery" in a.lower() and a.lower().endswith(".py")), -1)
                        if idx < 0:
                            continue
                        torrent = args[idx + 1] if len(args) > idx + 1 else cmd[:100]
                        cat = args[idx + 3] if len(args) > idx + 3 else ""
                        tag = args[idx + 4] if len(args) > idx + 4 else ""
                        procs.append({"pid": pid, "torrent": torrent, "category": cat, "tag": tag, "cmdline": cmd[:260]})
                    except Exception:
                        continue
                scanned = True
            except Exception:
                scanned = False
        if not scanned:
            try:
                r = subprocess.run(["ps", "-eo", "pid,args"], capture_output=True, text=True, encoding="utf-8", errors="replace", timeout=5)
                for line in (r.stdout or "").splitlines()[1:]:
                    line = line.strip()
                    if not line or "qbt_delivery" not in line.lower():
                        continue
                    sp = line.split(None, 1)
                    if len(sp) < 2 or not sp[0].isdigit():
                        continue
                    pid = int(sp[0])
                    if pid == my_pid:
                        continue
                    torrent, cat, tag = _parse_delivery_args(sp[1])
                    if torrent or "qbt_delivery" in sp[1].lower():
                        procs.append({"pid": pid, "torrent": torrent or sp[1][:100], "category": cat, "tag": tag, "cmdline": sp[1][:260]})
            except Exception:
                pass
    procs.sort(key=lambda x: x["pid"])
    return procs


def kill_delivery_procs(target_pid=0, kill_all=False):
    """安全强杀：只允许终止当前确实在跑的 qbt_delivery 进程"""
    running = list_delivery_procs()
    running_pids = {p["pid"]: p for p in running}
    if kill_all:
        targets = list(running_pids.keys())
    else:
        pid_int = int(target_pid or 0)
        if pid_int not in running_pids:
            return [], f"PID {pid_int} 不存在或已结束"
        targets = [pid_int]

    killed = []
    for pid in targets:
        try:
            if os.name == "nt":
                subprocess.run(
                    ["taskkill", "/F", "/T", "/PID", str(pid)],
                    capture_output=True, timeout=8,
                    creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0x08000000)
                )
            else:
                os.kill(pid, signal.SIGKILL)
            killed.append(pid)
        except Exception:
            try:
                os.kill(pid, signal.SIGTERM)
                killed.append(pid)
            except Exception:
                pass

    if killed:
        try:
            with open(LOG_FILE, "a", encoding="utf-8", errors="replace") as lf:
                lf.write(f"[{time.strftime('%Y-%m-%d %H:%M:%S')}] 🛑 后台强杀上传进程 PID: {killed}\n")
        except Exception:
            pass
    return killed, ""


class RedoAgentHandler(BaseHTTPRequestHandler):
    def log_message(self, fmt, *args):
        return

    def _send_json(self, code, obj):
        body = json.dumps(obj, ensure_ascii=False).encode("utf-8")
        self.send_response(code)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def _check_auth(self):
        if not AGENT_TOKEN:
            return True
        tok = (self.headers.get("X-Agent-Token") or "").strip()
        if tok != AGENT_TOKEN:
            self._send_json(403, {"code": 403, "msg": "Invalid Agent Token"})
            return False
        return True

    def _read_json(self):
        try:
            length = int(self.headers.get("Content-Length") or "0")
            raw = self.rfile.read(length) if length > 0 else b"{}"
            return json.loads(raw.decode("utf-8", "replace"))
        except Exception:
            return {}

    def do_GET(self):
        if not self._check_auth():
            return
        parsed = urlparse(self.path)
        path = parsed.path
        qs = parse_qs(parsed.query)

        if path == "/ping":
            tasks = _read_history()
            with _batch_lock:
                q_run = bool(_batch_state["running"])
            self._send_json(200, {
                "code": 200,
                "count": len(tasks),
                "queue_running": q_run,
                "platform": platform.system(),
                "hostname": socket.gethostname()
            })
        elif path == "/tasks":
            tasks = _read_history()
            enriched = [{
                "idx": i,
                "torrent": str(t.get("torrent") or ""),
                "path": str(t.get("path") or ""),
                "category": str(t.get("category") or ""),
                "tag": str(t.get("tag") or ""),
                "path_exists": bool(t.get("path") and os.path.exists(t.get("path")))
            } for i, t in enumerate(tasks)]
            with _batch_lock:
                q_run = bool(_batch_state["running"])
                q_cur = str(_batch_state["current"] or "")
                q_rem = len(_batch_state["queue"])
            self._send_json(200, {
                "code": 200,
                "platform": platform.system(),
                "hostname": socket.gethostname(),
                "script_exists": os.path.isfile(SCRIPT_FILE),
                "queue_running": q_run,
                "queue_current": q_cur,
                "queue_remaining": q_rem,
                "data": enriched
            })
        elif path == "/procs":
            procs = list_delivery_procs()
            self._send_json(200, {"code": 200, "data": procs})
        elif path == "/log":
            try:
                n = max(10, min(300, int((qs.get("lines") or ["100"])[0])))
            except Exception:
                n = 100
            content = ""
            if os.path.isfile(LOG_FILE):
                try:
                    with open(LOG_FILE, "r", encoding="utf-8", errors="replace") as f:
                        content = "".join(f.readlines()[-n:])
                except Exception as e:
                    content = f"读取日志异常: {e}"
            self._send_json(200, {"code": 200, "log": content})
        else:
            self._send_json(404, {"code": 404, "msg": "Not Found"})

    def do_POST(self):
        if not self._check_auth():
            return
        parsed = urlparse(self.path)
        path = parsed.path
        body = self._read_json()

        if path == "/repush":
            mode = str(body.get("mode") or "single").strip().lower()
            items = body.get("items") or []
            if mode == "batch" and not items:
                items = _read_history()
            if not items:
                self._send_json(400, {"code": 400, "msg": "没有可重推的任务"})
                return
            for it in items:
                _update_history_item(str(it.get("torrent") or ""), str(it.get("path") or ""), str(it.get("category") or ""), str(it.get("tag") or ""))
            if mode == "batch":
                total_q = _start_batch(items)
                self._send_json(200, {"code": 200, "msg": f"已启动后台顺序重推（共 {total_q} 项）"})
            else:
                try:
                    pid = _spawn_delivery(items[0], wait_finish=False)
                    self._send_json(200, {"code": 200, "msg": f"已在后台拉起重推 (PID: {pid})"})
                except Exception as e:
                    self._send_json(500, {"code": 500, "msg": f"拉起失败: {e}"})
        elif path == "/delete":
            clear_all = bool(body.get("clear_all", False))
            _delete_history_item(str(body.get("torrent") or ""), str(body.get("path") or ""), clear_all=clear_all)
            self._send_json(200, {"code": 200, "msg": "已清空记录" if clear_all else "已移除记录"})
        elif path == "/stop_batch":
            with _batch_lock:
                _batch_state["stop_flag"] = True
                cleared = len(_batch_state["queue"])
                _batch_state["queue"].clear()
            self._send_json(200, {"code": 200, "msg": f"已停止后续队列（取消待排 {cleared} 项）"})
        elif path == "/kill_proc":
            kill_all = bool(body.get("kill_all", False))
            pid = int(body.get("pid") or 0)
            killed, err = kill_delivery_procs(target_pid=pid, kill_all=kill_all)
            if err and not killed:
                self._send_json(404, {"code": 404, "msg": err})
            else:
                self._send_json(200, {"code": 200, "killed": killed, "msg": f"已强杀 {len(killed)} 个上传进程 (PID: {killed})，通道已释放！"})
        else:
            self._send_json(404, {"code": 404, "msg": "Not Found"})


if __name__ == "__main__":
    srv = ThreadingHTTPServer((LISTEN_HOST, LISTEN_PORT), RedoAgentHandler)
    print(f"🚀 redo_agent_v4 started on http://{LISTEN_HOST}:{LISTEN_PORT} | work_dir={WORK_DIR}", flush=True)
    try:
        srv.serve_forever()
    except KeyboardInterrupt:
        pass
```
启动管理
```
cd 189py && pm2 start redo_agent.py --interpreter python3 --name redo_agent
```