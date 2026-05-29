

\# 三、2026/5/29 出现的bug（若没遇见可跳过）

错误码：

API Error: 400 Failed to deserialize the JSON body into the target type: messages\[1].role: unknown variant `system`, expected `user` or

&#x20;    `assistant` at line 1 column 468





\---

解决方法：

\~/.claude/settings.json 中修改ANTHROPIC\_BASE\_URL值为：

“ANTHROPIC\_BASE\_URL”: “http://127.0.0.1:8899”

它的原值是  “https://api.deepseek.com/anthropic”。



我的claude是默认安装，所以setting.json路径是：C:\\Users\\Admin\\.claude\\



\---

接着启动下面的python脚本，启动后放在后台就行了。这是一个代理脚本，claude请求的数据会先走这里，将请求字段修改（这个求情字段导致了报错），再发送到deepseek。

```python

import json

import sys

import http.client

from http.server import HTTPServer, BaseHTTPRequestHandler



UPSTREAM\_HOST = "api.deepseek.com"

UPSTREAM\_PATH\_PREFIX = "/anthropic"



class ProxyHandler(BaseHTTPRequestHandler):

&#x20;   def do\_POST(self):

&#x20;       content\_length = int(self.headers.get("Content-Length", 0))

&#x20;       body = self.rfile.read(content\_length)



&#x20;       # 转换：提取 messages 中的 system 消息到顶层 system 字段

&#x20;       try:

&#x20;           data = json.loads(body)

&#x20;       except json.JSONDecodeError:

&#x20;           data = {}



&#x20;       messages = data.get("messages", \[])

&#x20;       existing\_system = data.get("system", "")



&#x20;       system\_parts = \[]

&#x20;       if existing\_system:

&#x20;           if isinstance(existing\_system, str):

&#x20;               system\_parts.append(existing\_system)

&#x20;           elif isinstance(existing\_system, list):

&#x20;               for block in existing\_system:

&#x20;                   system\_parts.append(block.get("text", "") if isinstance(block, dict) else str(block))



&#x20;       normal\_messages = \[]

&#x20;       modified = False

&#x20;       for msg in messages:

&#x20;           if msg.get("role") == "system":

&#x20;               content = msg.get("content", "")

&#x20;               if isinstance(content, list):

&#x20;                   for block in content:

&#x20;                       system\_parts.append(block.get("text", "") if isinstance(block, dict) else str(block))

&#x20;               else:

&#x20;                   system\_parts.append(str(content))

&#x20;               modified = True

&#x20;           else:

&#x20;               normal\_messages.append(msg)



&#x20;       if modified or normal\_messages != messages:

&#x20;           data\["messages"] = normal\_messages

&#x20;           data\["system"] = "\\n\\n".join(system\_parts)

&#x20;           body = json.dumps(data).encode()

&#x20;           print(f"\[proxy] fixed system messages ({len(messages)} -> {len(normal\_messages)})", file=sys.stderr)



&#x20;       # 连接到 DeepSeek 并转发

&#x20;       upstream\_path = UPSTREAM\_PATH\_PREFIX + self.path

&#x20;       conn = http.client.HTTPSConnection(UPSTREAM\_HOST, timeout=180)



&#x20;       upstream\_headers = {}

&#x20;       for k, v in self.headers.items():

&#x20;           if k.lower() in ("host", "content-length"):

&#x20;               continue

&#x20;           upstream\_headers\[k] = v



&#x20;       conn.request("POST", upstream\_path, body=body, headers=upstream\_headers)

&#x20;       upstream\_resp = conn.getresponse()



&#x20;       # 转发响应（支持流式 SSE）

&#x20;       self.send\_response(upstream\_resp.status)

&#x20;       for k, v in upstream\_resp.getheaders():

&#x20;           if k.lower() in ("transfer-encoding", "connection"):

&#x20;               continue

&#x20;           self.send\_header(k, v)

&#x20;       self.end\_headers()



&#x20;       if upstream\_resp.getheader("Content-Type", "") == "text/event-stream":

&#x20;           while True:

&#x20;               chunk = upstream\_resp.read(4096)

&#x20;               if not chunk:

&#x20;                   break

&#x20;               try:

&#x20;                   self.wfile.write(chunk)

&#x20;                   self.wfile.flush()

&#x20;               except (BrokenPipeError, ConnectionResetError):

&#x20;                   break

&#x20;       else:

&#x20;           self.wfile.write(upstream\_resp.read())

&#x20;       conn.close()



&#x20;   def log\_message(self, format, \*args):

&#x20;       print(f"\[proxy] {args\[0]}", file=sys.stderr)







if \_\_name\_\_ == "\_\_main\_\_":

&#x20;   port = int(sys.argv\[1]) if len(sys.argv) > 1 else 8899

&#x20;   server = HTTPServer(("127.0.0.1", port), ProxyHandler)

&#x20;   print(f"\[proxy] listening on http://127.0.0.1:{port} -> {UPSTREAM\_HOST}{UPSTREAM\_PATH\_PREFIX}", file=sys.stderr)

&#x20;   server.serve\_forever()



```





