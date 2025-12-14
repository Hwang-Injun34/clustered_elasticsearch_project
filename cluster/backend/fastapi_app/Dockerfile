FROM python:3.11-slim

# 시스템 패키지 설치 (FastAPI + MySQL + SSL 등 최소)
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    default-libmysqlclient-dev \
    libssl-dev \
    curl \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Python 설치
COPY requirements.txt .
RUN pip install --upgrade pip
RUN pip install --no-cache-dir -r requirements.txt

# cryptography (SSL 연동 필요 시)
RUN pip install --no-cache-dir cryptography

# 앱 전체 복사
COPY . /app

# 실행 스크립트 권한 부여
RUN chmod +x /app/start.sh

CMD ["bash", "/app/start.sh"]
