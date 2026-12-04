# Ollama API 速查

## 生成
```
POST /api/chat
{"model":"qwen3:8b","messages":[{"role":"user","content":"你好"}],"stream":false,
 "think":false,"keep_alive":"5m",
 "options":{"num_ctx":4096,"num_predict":256,"num_gpu":0,"num_thread":12}}
```

## 常用
- 列表：`GET /api/tags`
- 运行中：`GET /api/ps`（含 expires_at、context_length）
- 拉取：`POST /api/pull {"name":"qwen3:4b","stream":true}`
- 删除：`DELETE /api/delete {"name":"x"}`
- 版本：`GET /api/version`

## 参数
| 参数 | 含义 |
| --- | --- |
| num_ctx | 上下文窗口，越大占内存越多 |
| num_predict | 最大生成长度，-1 无限 |
| think | 是否输出思考链（qwen3 支持） |
| keep_alive | 模型闲置多久卸载，如 5m |
| num_gpu | 0 = 纯 CPU |
