# 示例代码：常用 Python 工具

```python
import os, json, io, time, subprocess

def read_text(p):
    with io.open(p, encoding='utf-8', errors='replace') as f:
        return f.read()

def write_text(p, t):
    os.makedirs(os.path.dirname(p), exist_ok=True)
    with io.open(p, 'w', encoding='utf-8') as f:
        f.write(t)

def run(cmd, timeout=30):
    r = subprocess.run(cmd, shell=True, capture_output=True, text=True,
                       timeout=timeout, encoding='utf-8', errors='replace',
                       creationflags=getattr(subprocess, 'CREATE_NO_WINDOW', 0))
    return r.returncode, (r.stdout or '') + (r.stderr or '')

def load_json(p, default=None):
    try:
        return json.load(io.open(p, encoding='utf-8'))
    except Exception:
        return default
```
