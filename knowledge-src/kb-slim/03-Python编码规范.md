# Python 编码规范（本机环境）

- 版本：3.11，编码统一 UTF-8，读写显式指定 encoding
- 路径：Windows 用原始字符串 r'C:\path'，拼接用 os.path.join
- 异常：捕获具体异常，打印上下文，不要裸 except 吞掉
- 子进程：subprocess.run(..., capture_output=True, timeout=N, creationflags=CREATE_NO_WINDOW)
- 时间：time.strftime，避免本地时区误用
- 大文件：分块读，不要一次性 read()
- 依赖：优先标准库；新增依赖要说明体积
