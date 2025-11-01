# 家庭用药提醒与健康记录系统 (med_reminder)

这是一个最小可运行原型，使用栈：Python + Flask + SQLite + APScheduler + ECharts + ReportLab。
项目用于演示家庭用药提醒与健康记录的基本功能，并可以直接作为软著源代码基础。

## 包含文件
- app.py                : Flask 应用主入口
- models.py             : SQLAlchemy 数据模型
- scheduler.py          : APScheduler 定时任务
- utils.py              : 邮件发送与 PDF 报表生成
- requirements.txt      : 依赖
- .env.example          : 环境变量示例（不要在公开仓库提交真实凭证）
- templates/            : HTML 模板 (base,index,add_medication,health_records)
- static/js/dashboard.js: 前端 JS （ECharts 示例）
- static/reports/       : 生成的报告和示意图（为空或包含示意图）

## 快速运行（本地）
1. 创建并激活虚拟环境：
   ```bash
   python -m venv venv
   source venv/bin/activate        # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. 创建 reports 目录：
   ```bash
   mkdir -p static/reports
   ```
3. 复制 `.env.example` 为 `.env` 并填写（可选）：
   ```
   SECRET_KEY=change_this
   SMTP_SERVER=
   SMTP_PORT=587
   SMTP_USER=
   SMTP_PASS=
   ADMIN_EMAIL=
   ```
   如果不配置 SMTP，发送邮件将会被跳过（程序会打印提示）。
4. 运行 Flask：
   ```bash
   python app.py
   ```
5. 在浏览器打开 `http://127.0.0.1:5000/`
   - 若首次使用，可先访问 `http://127.0.0.1:5000/_create_sample_user` 创建示例管理员账户。
   - 通过 `/medication/add` 添加用药计划。

## 生成示例用户与测试提醒
- 添加药物后，APScheduler 每分钟检查一次是否有到点的用药时间，并在到点时在数据库创建 Reminder 记录并尝试发送邮件（若配置了 SMTP）。
- 可在首页查看即将到的提醒并点击“我已服药”确认。

## 注意事项
- 生产环境请使用更成熟的部署（Gunicorn + Nginx），并用 MySQL/Postgres 替代 SQLite。
- 切勿把真实的 SMTP 密码提交到公开仓库。

