# offline-local-ai-stack
"零宽带、纯离线、手机可访问的本地大模型方案：Ollama+Open WebUI+NSSM 全栈部署实录"
# Offline Local AI Stack

> 在一台迷你主机上，用 Ollama + Open WebUI 搭建一套**纯离线、零成本、手机可访问**的本地大模型服务。
> 无需公网、无需宽带，数据全程不出局域网。

![架构示意](<img width="1917" height="984" alt="屏幕截图 2027-01-01 225042" src="https://github.com/user-attachments/assets/c81d9f5e-c8fd-4696-abaa-6aca5d016155" />)


## ✨ 特性

- 🔒 **纯离线**：模型本地运行，不依赖外网，隐私零外泄
- 📱 **手机可访问**：同一 WiFi 下，手机/平板浏览器直接用
- 💰 **零成本**：不耗流量、不订阅、无 API 费用
- 🔄 **开机自启**：注册为 Windows 服务，崩溃自愈、后台常驻
- 🧹 **可迁移**：模型集中存放，换盘/换机一键搬迁

## 🖥️ 环境

| 项目 | 配置 |
|------|------|
| 主机 | 迷你主机（如 R3 Max 等） |
| 系统 | Windows 10/11 64位 |
| 模型 | Qwen2.5:7B（可换其他） |
| 核心组件 | Ollama + Open WebUI + NSSM |

## 📂 目录结构

```
C:\
├── AI\Models\          # Ollama 模型仓库（OLLAMA_MODELS）
└── WebUI\              # Open WebUI 日志
    ├── out.log
    └── err.log
```

## 🚀 部署步骤

### 1. 配置模型存放路径
新建用户环境变量，把模型集中到 C 盘统一目录，方便后续迁移：
```
OLLAMA_MODELS = C:\AI\Models
OLLAMA_HOST   = 0.0.0.0      # 允许局域网访问
```
> 设完重启 Ollama 生效。

### 2. 安装 Ollama 并拉取模型
官网下载安装 Ollama，然后：
```bash
ollama run qwen2.5:7b
```

### 3. 安装 Open WebUI
```bash
pip install open-webui -i https://pypi.tuna.tsinghua.edu.cn/simple
```

### 4. 启动验证
```bash
open-webui serve --host 0.0.0.0 --port 8080
```
浏览器打开 `http://localhost:8080`，注册管理员账号即可聊天。

> ⚠️ **pip 安装默认端口是 8080**（不是 Docker 版的 3000）。

### 5. 手机访问
手机连同一 WiFi，浏览器打开：
```
http://<主机局域网IP>:8080
```
<img width="1080" height="2316" alt="78dfded8547ce374d7b1588ac34fc5f9" src="https://github.com/user-attachments/assets/7936dca5-6ad1-4999-9e6c-803f40b46298" />

IP 用 `ipconfig` 查（如 `192.168.2.166`）。建议路由器里给主机**绑静态IP**，避免重启后地址变化。

### 6. 注册为系统服务（开机自启 + 后台常驻）
用 [NSSM](https://nssm.cc) 把 Open WebUI 包装成 Windows 服务：
```powershell
# 关键：直接跑 open-webui.exe，不能用 python -m open_webui
nssm install OpenWebUI "C:\...\Python312\Scripts\open-webui.exe" "serve --host 0.0.0.0 --port 8080"
nssm set OpenWebUI AppDirectory "C:\Users\<用户>"
nssm set OpenWebUI Start SERVICE_AUTO_START
# 日志与崩溃自愈
nssm set OpenWebUI AppStdout C:\WebUI\out.log
nssm set OpenWebUI AppStderr C:\WebUI\err.log
nssm set OpenWebUI AppExit Default Restart
nssm start OpenWebUI
```

## 🛠️ 日常管理

| 操作 | 命令 |
|------|------|
| 查看状态 | `nssm status OpenWebUI` |
| 停止/启动 | `nssm stop/start OpenWebUI` |
| 查看日志 | `type C:\WebUI\err.log` |

## ❓ 踩坑记录（Troubleshooting）

<details>
<summary>点击展开：本次部署遇到的真实问题</summary>

### 坑1：localhost 拒绝连接（ERR_CONNECTION_REFUSED）
**原因**：pip 版 Open WebUI 默认端口是 **8080**，不是 Docker 版的 3000。

### 坑2：手机连不上
**原因**：启动时没加 `--host 0.0.0.0`，服务只监听 127.0.0.1。
**解决**：启动命令必须带 `--host 0.0.0.0`，并放行防火墙 8080 端口。

### 坑3：HuggingFace 连接失败（WinError 10060）
**现象**：日志刷 `huggingface.co` 连接超时、`Error loading SentenceTransformer`。
**原因**：下载 embedding 模型（用于文档知识库）失败。
**影响**：**不影响聊天**，仅影响文档问答。有网时配 `HF_ENDPOINT=https://hf-mirror.com` 镜像即可补下。

### 坑4：NSSM 服务启动后 SERVICE_PAUSED
**根因**：`python -m open_webui` 写法错误——open_webui 是包，不能用 `-m` 直接执行。
报错：`No module named open_webui.__main__; 'open_webui' is a package and cannot be directly executed`
**解决**：服务 Application 直接指向 `open-webui.exe`，参数只留 `serve --host 0.0.0.0 --port 8080`。

</details>

## 🗺️ 路线图

- [ ] 配置 HF 镜像，补齐 embedding 模型，启用文档知识库
- [ ] Ollama 也确认开机自启
- [ ] 接入 Home Assistant，做家庭 AI 中枢
- [ ] 尝试提示词工程 / 本地知识库问答

## 📄 License

MIT<img width="1917" height="984" alt="屏幕截图 2027-01-01 225042" src="https://github.com/user-attachments/assets/d39bb503-6c71-4f01-96c8-9d924acbc1b2" />
