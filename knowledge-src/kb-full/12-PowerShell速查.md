# PowerShell 速查

```powershell
# 进程
Get-Process node | Select Id,CPU
Get-Process node | Where { $_.Path -like 'C:\OllamaAI*' } | Stop-Process -Force

# 端口
netstat -ano | findstr 11500

# 磁盘
Get-PSDrive -PSProvider FileSystem | Select Name,@{n='FreeGB';e={[math]::Round($_.Free/1GB,1)}}

# 文件
Get-ChildItem -Recurse -Filter *.md | Measure-Object
Copy-Item a b -Force
Remove-Item x -Recurse -Force

# HTTP
(Invoke-WebRequest http://127.0.0.1:11500/api/status -UseBasicParsing).Content

# 压缩
Compress-Archive -Path 'C:\dir\*' -DestinationPath 'C:\out.zip' -Force
Expand-Archive -LiteralPath 'C:\out.zip' -DestinationPath 'C:\dst' -Force
```
