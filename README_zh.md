# AI 测试用例管理平台

基于 **Flask + Vue 3 + MySQL** 的现代化测试用例管理系统，支持 AI 智能生成、Excel 批量导入、项目管理。

![项目截图](img.png)

## ✨ 功能特性

- **项目管理** — 创建、编辑、删除测试项目，支持描述和维护人员管理
- **Excel 批量上传** — 上传 `.xlsx` 文件，智能解析、重复检测、选择性导入
- **AI 测试用例生成** — 基于需求文档，使用 AutoGen + OpenAI 智能生成测试用例
- **多格式文档解析** — 支持 Word、PDF、Markdown 等文档格式
- **AI 模型配置** — 支持多种 AI 服务商（通义千问、DeepSeek、GPT-4、Claude 等）
- **执行日志** — 实时日志监控 AI 生成过程
- **现代化界面** — 基于 Element Plus 的响应式 UI

## 🛠 技术栈

| 层级 | 技术 |
|------|------|
| 后端 | Python 3.8+, Flask, Flask-CORS, Flask-MySQLdb |
| 前端 | Vue 3, Vue Router, Element Plus, Vite |
| 数据库 | MySQL 5.7+ |
| AI 引擎 | AutoGen, OpenAI API, Browser-use, Playwright |
| 文档处理 | python-docx, PyPDF2, markdown, pandas, openpyxl |

## 🚀 快速开始

### 环境要求

- Python 3.8+
- Node.js 20.19+ 或 22.12+
- MySQL 5.7+

### 1. 克隆项目

```bash
git clone https://github.com/YOUR_USERNAME/testcase-manager.git
cd testcase-manager
```

### 2. 后端设置

```bash
# 安装依赖
pip install -r requirements.txt

# 配置数据库
cp .env.example .env
# 编辑 .env 填入你的 MySQL 配置

# 初始化数据库
mysql -u root -p < db_init.sql

# 启动后端
cd backend
python app.py
```

后端运行在 `http://localhost:5000`

### 3. 前端设置

```bash
cd frontend
npm install
npm run dev
```

前端运行在 `http://localhost:5173`

### 4. AI 配置

在 Web 界面的设置页面配置 AI 模型（API Key、模型地址、版本），无需修改代码。

## 📁 项目结构

```
testcase-manager/
├── backend/
│   ├── app.py              # Flask 入口
│   ├── models/             # 数据模型
│   ├── routes/             # API 路由
│   │   ├── project.py      # 项目管理
│   │   ├── test_case.py    # 用例 CRUD
│   │   ├── upload.py       # Excel 上传
│   │   ├── ai_generate.py  # AI 生成
│   │   ├── ai_config.py    # AI 配置管理
│   │   └── logs.py         # 执行日志
│   ├── services/           # 业务逻辑
│   └── ai_test_cases/      # AI 引擎 (AutoGen)
│       └── src/
│           ├── agents/      # AI 代理
│           ├── services/    # 文档处理、导出
│           ├── models/      # 数据模型
│           └── utils/       # 配置、日志、解析
├── frontend/
│   └── src/
│       ├── views/          # Vue 页面组件
│       ├── api/            # Axios 接口层
│       └── components/     # 可复用组件
├── config.py               # 数据库配置（环境变量）
├── db_init.sql             # 数据库建表脚本
├── requirements.txt        # Python 依赖
└── .env.example            # 环境变量模板
```

## 📊 数据库设计

- **projects** — 测试项目信息
- **test_cases** — 测试用例（步骤、预期结果、优先级）
- **project_cases** — 项目-用例多对多关联
- **ai_test_generation_history** — AI 生成历史与统计
- **ai_configs** — AI 模型配置

## 🔧 环境变量

```env
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=your_password
```

## 🤝 贡献指南

1. Fork 本仓库
2. 创建功能分支 (`git checkout -b feature/amazing`)
3. 提交更改 (`git commit -m '添加新功能'`)
4. 推送到分支 (`git push origin feature/amazing`)
5. 创建 Pull Request

## 📄 许可证

本项目基于 MIT 许可证 — 详见 [LICENSE](LICENSE)
