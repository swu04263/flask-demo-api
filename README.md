# flask-demo-api

一个使用 Flask 构建的简单演示 API 项目。

## 功能

- `GET /ping`：返回 'pong'，表示服务运行正常。
- `GET /hello`：返回 'Hello World'。

## 安装与运行

1. 克隆项目：
   ```bash
   git clone <仓库地址>
   cd flask-demo-api
   ```

2. 创建虚拟环境并安装依赖：
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/Mac
   # 或 .\venv\Scripts\activate  # Windows
   pip install -r requirements.txt
   ```

3. 启动服务：
   ```bash
   python app.py
   ```
   服务将在 http://127.0.0.1:5000 运行。

## 运行测试

确保已安装依赖，然后运行：
```bash
pytest -v
```

测试覆盖两个端点，确保 `GET /ping` 返回 'pong'，`GET /hello` 返回 'Hello World'，状态码均为 200。