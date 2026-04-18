# 基础镜像：选择适配 Python 3.10 的官方镜像
FROM python:3.10-slim

# 工作目录：必须为 /app
WORKDIR /app

# 复制主机当前目录下的所有内容到容器 /app 目录下
COPY . /app

# 安装系统依赖（用于 Matplotlib 绘图）
RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    curl \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# 安装 Python 依赖
RUN pip install --no-cache-dir -r frozen-requirements.txt

# 暴露端口：FastAPI 默认运行在 8000 端口
EXPOSE 8000

# 启动命令：运行 FastAPI 应用
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
