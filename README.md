# 👋 你好，我是 Zerik

广东理工学院 · 计算机科学与技术本科在读（2025.09 – 2029.06）

方向：**Python 后端 / AI Agent / RAG 应用开发**。

## 🛠 技术栈

- **后端与 Agent**：Python、FastAPI、LangGraph、LangChain、Pydantic v2、SQLAlchemy 2、REST API、SSE 流式接口、Redis / ARQ
- **状态与存储**：PostgreSQL、Milvus、MinIO、Docker Compose、Git、Linux 常用命令
- **RAG 与模型**：MinerU 文档解析、父子块切分、BM25 + 向量混合检索、rerank 重排、引用回查；DeepSeek / OpenAI 兼容 API
- **前端与桌面练手**：原生 HTML/CSS/JS、React、TypeScript、Vite、Electron

## 📂 精选项目

### [GateFlow Lab · 多智能体审批执行工作台](https://github.com/wuwe530/gateflow-lab)

基于 FastAPI + LangGraph + PostgreSQL + Redis/ARQ + Docker SDK 的学习项目，参考 [xerrors/Yuxi](https://github.com/xerrors/Yuxi) 做独立实现，**非官方版本**。

- 打通“规划 → 人工审批 → 沙盒执行 → 审查 → 产物/回执”的 Agent 执行链路。
- LangGraph checkpoint 持久化会话状态，支持 worker 重启后恢复；审批绑定运行命令、工作目录、沙盒镜像、策略版本和有效期。
- 使用受限 Docker 沙盒、执行账本、SSE 事件流和文件受控下载，降低未审批执行与异常重放风险。
- 每次运行可生成脱敏 Gate Receipt，记录审批摘要、退出码、执行记录、产物数量和时间线，并导出 JSON。
- 配套 Electron 桌面客户端，支持服务器连接、托盘通知和任务状态提醒。

> 项目定位为单用户、可信内网的学习作品；当前没有登录鉴权、多租户和 HTTPS，不适合直接暴露到公网。
