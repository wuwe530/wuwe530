# 👋 你好，我是 Zerik

广东理工学院 · 计算机科学与技术 本科在读（2025.09 – 2029.06）
方向：Python 后端 / 大模型应用开发（Agent、RAG）

## 🛠 技术栈

**语言与后端**：Python、SQL、FastAPI、Pydantic v2、SQLAlchemy 2、REST API、SSE 流式接口
**Agent 与大模型**：LangChain、LangGraph（意图路由、interrupt 人在回路、Checkpointer 持久化）、DeepSeek / OpenAI 兼容 API、Prompt 设计
**检索与存储**：RAG（MinerU 文档解析、父子块切分、Milvus dense + BM25 混合检索、rerank 重排）、PostgreSQL
**工程工具**：Docker Compose、Git、Uvicorn、Linux 常用命令

## 📂 代表项目

### [安心保 · 保险智能客服 Agent](https://github.com/wuwe530/insurance-mall)

基于 FastAPI + LangGraph 的保险咨询智能客服后端：

- 五类意图路由（方案推荐 / 理赔咨询 / 转人工 / 闲聊 / 兜底），会话与图状态由 AsyncPostgresSaver 持久化
- 条款 RAG：MinerU 解析 PDF → 父子块切分 → Milvus 混合检索 → gte-rerank-v2 重排 → 父块回查，回复带条款引用
- 人在回路：方案落库前 interrupt 暂停，用户确认后 Command(resume) 继续；SSE 分事件推送增量回复与引用
- Docker Compose 编排 PostgreSQL 16、Milvus、MinIO、etcd、Attu

### [汉字迷盒 · 猜字谜 AI 小助手](https://github.com/wuwe530/hanzi-riddle)

基于 FastAPI + DeepSeek 的猜字谜对话应用：

- AI 出题、判题、提示与讲解，覆盖拆字、会意、谐音、典故题型与三档难度
- JSON 文件持久化多会话；同一会话加锁串行处理，临时文件 + 原子替换写入；统一异常处理与结构化错误响应

## 📫 联系

- 邮箱：2967729081@qq.com
- GitHub：[@wuwe530](https://github.com/wuwe530)