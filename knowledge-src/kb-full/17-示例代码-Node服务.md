# 示例代码：Node 最小服务

```js
const http = require('http');
const fs = require('fs');
const path = require('path');

const server = http.createServer((req, res) => {
  const u = req.url.split('?')[0];
  if (u === '/api/health') {
    res.writeHead(200, {'Content-Type': 'application/json'});
    return res.end(JSON.stringify({ok: true}));
  }
  const f = path.join(__dirname, 'web', u === '/' ? 'index.html' : u);
  fs.readFile(f, (e, d) => {
    if (e) { res.writeHead(404); return res.end('404'); }
    res.writeHead(200, {'Content-Type': 'text/html; charset=utf-8'});
    res.end(d);
  });
});
server.listen(11500, '127.0.0.1');
```

要点：路径要做 `path.normalize` 防穿越；静态文件设置 charset；错误不要抛出到进程。
