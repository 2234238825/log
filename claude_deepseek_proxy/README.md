

# 三、2026/5/29 出现的bug（若没遇见可跳过）

错误码：

API Error: 400 Failed to deserialize the JSON body into the target type: messages\[1].role: unknown variant `system`, expected `user` or
 `assistant` at line 1 column 468


---

解决方法：

~/.claude/settings.json 中修改ANTHROPIC\_BASE\_URL值为：

“ANTHROPIC\_BASE\_URL”: “http://127.0.0.1:8899”

它的原值是  “https://api.deepseek.com/anthropic”。



我的claude是默认安装，所以setting.json路径是：C:\\Users\\Admin\\.claude\\



---

接着启动下面的python脚本，启动后放在后台就行了。这是一个代理脚本，claude请求的数据会先走这里，将请求字段修改（这个求情字段导致了报错），再发送到deepseek。

```python
#
# from time import sleep
# from vnpy_longbridge.longbridge_gateway import build_config_from_setting
# from longbridge.openapi import QuoteContext, Config, SubType, PushQuote, OAuthBuilder
#
# def on_quote(symbol: str, event: PushQuote):
#     print(symbol, event)
#
# if __name__ == "__main__":
#     config = build_config_from_setting()
#     ctx = QuoteContext(config)
#     ctx.set_on_quote(on_quote)
#
#     ctx.subscribe(["700.HK", "AAPL.US"], [SubType.Quote])
#     sleep(30)


import json
import sys
import http.client
from http.server import HTTPServer, BaseHTTPRequestHandler

UPSTREAM_HOST = "api.deepseek.com"
UPSTREAM_PATH_PREFIX = "/anthropic"

class ProxyHandler(BaseHTTPRequestHandler):
    def do_POST(self):
        content_length = int(self.headers.get("Content-Length", 0))
        body = self.rfile.read(content_length)

        # 转换：提取 messages 中的 system 消息到顶层 system 字段
        try:
            data = json.loads(body)
        except json.JSONDecodeError:
            data = {}

        messages = data.get("messages", [])
        existing_system = data.get("system", "")

        system_parts = []
        if existing_system:
            if isinstance(existing_system, str):
                system_parts.append(existing_system)
            elif isinstance(existing_system, list):
                for block in existing_system:
                    system_parts.append(block.get("text", "") if isinstance(block, dict) else str(block))

        normal_messages = []
        modified = False
        for msg in messages:
            if msg.get("role") == "system":
                content = msg.get("content", "")
                if isinstance(content, list):
                    for block in content:
                        system_parts.append(block.get("text", "") if isinstance(block, dict) else str(block))
                else:
                    system_parts.append(str(content))
                modified = True
            else:
                normal_messages.append(msg)

        if modified or normal_messages != messages:
            data["messages"] = normal_messages
            data["system"] = "\n\n".join(system_parts)
            body = json.dumps(data).encode()
            print(f"[proxy] fixed system messages ({len(messages)} -> {len(normal_messages)})", file=sys.stderr)

        # 连接到 DeepSeek 并转发
        upstream_path = UPSTREAM_PATH_PREFIX + self.path
        conn = http.client.HTTPSConnection(UPSTREAM_HOST, timeout=180)

        upstream_headers = {}
        for k, v in self.headers.items():
            if k.lower() in ("host", "content-length"):
                continue
            upstream_headers[k] = v

        conn.request("POST", upstream_path, body=body, headers=upstream_headers)
        upstream_resp = conn.getresponse()

        # 转发响应（支持流式 SSE）
        self.send_response(upstream_resp.status)
        for k, v in upstream_resp.getheaders():
            if k.lower() in ("transfer-encoding", "connection"):
                continue
            self.send_header(k, v)
        self.end_headers()

        if upstream_resp.getheader("Content-Type", "") == "text/event-stream":
            while True:
                chunk = upstream_resp.read(4096)
                if not chunk:
                    break
                try:
                    self.wfile.write(chunk)
                    self.wfile.flush()
                except (BrokenPipeError, ConnectionResetError):
                    break
        else:
            self.wfile.write(upstream_resp.read())
        conn.close()

    def log_message(self, format, *args):
        print(f"[proxy] {args[0]}", file=sys.stderr)



if __name__ == "__main__":
    port = int(sys.argv[1]) if len(sys.argv) > 1 else 8899
    server = HTTPServer(("127.0.0.1", port), ProxyHandler)
    print(f"[proxy] listening on http://127.0.0.1:{port} -> {UPSTREAM_HOST}{UPSTREAM_PATH_PREFIX}", file=sys.stderr)
    server.serve_forever()


```





