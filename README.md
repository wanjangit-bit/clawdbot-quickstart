# clawdbot-quickstart
help new learner to quickly start using clawdbot

1. Introduction
Clawdbot becomes a hit worldwide in 2025 Jan. This article aims to help AI beginners to quickly set up clawdbot and enjoy the convinence AI brings. Also for record myself.

2. Requirements
OS：macOS
必備工具：

Docker（必需）
Git（可選）


推薦硬體：8GB RAM 以上


3. Installation
3.1 安裝 Docker
前往 Docker 官方網站下載並安裝：
https://www.docker.com/
3.2 拉取 Clawdbot 鏡像
docker pull clawdbot/clawdbot:latest

3.3 啟動 Clawdbot
docker run -d --name clawdbot -p 8080:8080 clawdbot/clawdbot:latest


4. Configuration
Clawdbot 可能需要 API keys 或配置文件（例如 .env），請根據你的實際部署加入：
API_KEY=你的key
MODEL=xxxx
PORT=8080


5. Running Clawdbot
啟動：
docker start clawdbot

停止：
docker stop clawdbot

查看 Log：
docker logs -f clawdbot


6. Folder Structure (Optional)
clawdbot/
├── config/        # 配置文件
├── logs/          # 日誌
└── data/          # 數據


7. FAQ
Q: 容器啟動後立即退出？
A: 請查看 log：
docker logs clawdbot


8. Troubleshooting
Docker 無法啟動 → 重啟 Docker Desktop
API Key 錯誤 → 重新生成 key
容器端口衝突 → 修改 -p 8080:8080


9. References
Docker Documentation: https://docs.docker.com/
