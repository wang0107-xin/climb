# climb

爬虫 + CI/CD 的 Flask 服务。

> 分支约定：`dev` 是开发主线（QA 环境），`main` 是生产分支。日常开发在 `dev` 上进行，发布时由 `dev` 合并到 `main`。

## 环境要求

- Python 3.9（与容器和字节码版本一致）
- 依赖：`requirements.txt`（运行）、`requirements-dev.txt`（测试 / 静态分析 / 安全扫描，已包含前者）

```bash
pip install -r requirements-dev.txt
```

## 配置

用 `python-dotenv` 从 `.env` 读取配置（`app/config.py`）。本地新建 `.env`，**不要提交**：

```ini
FLASK_ENV=development
SECRET_KEY=dev-secret-change-me
DATABASE_URL=sqlite:///instance/dev.db
```

- `DATABASE_URL` 必填：`SQLALCHEMY_DATABASE_URI = os.getenv('DATABASE_URL')` 没有默认值，缺失会直接启动失败。
- `SECRET_KEY` 生产必须换成真实密钥。
- `.gitignore` 已忽略 `.env` / `*.db` / `instance/`，但已被跟踪的文件要先 `git rm --cached` 才会真正移除。

## 本地运行

```bash
python wsgi.py          # debug=True，监听 0.0.0.0:5000
```

容器内用 gunicorn（见 `Dockerfile`），不要用 `wsgi.py` 里的 `app.run(debug=True)`：

```bash
gunicorn --bind 0.0.0.0:5000 --workers 2 --timeout 60 wsgi:app
```

接口：

- `GET /` — 健康检查，返回 `Flask Crawler API Running`
- `POST /crawl/<platform>` — 触发抓取，如 `POST /crawl/douban`

## 测试

```bash
pytest
```

- 用例在 `tests/`，一律不访问外网（爬虫喂假 HTML），避免目标站点改版造成无意义的红灯。
- 报告写到 `reports/junit.xml` 和 `reports/coverage.xml`，供 Jenkins 归档和质量门禁消费（目录由 `tests/conftest.py` 创建）。

## 代码质量与安全扫描

```bash
python ci/static_analysis.py ruff       # 规范检查，规则集写死在 ruff.toml
python ci/static_analysis.py bandit     # 代码级安全扫描（SAST）
python ci/quality_gate.py --enforce     # 汇总门禁表；加 --enforce 才会真正阻断构建
```

- 规则集固定在 `ruff.toml`，不跟随 ruff 默认集，避免升级工具时基线漂移。
- ruff 管规范、bandit 管安全，各出一份报告；依赖 CVE 扫描（Trivy）尚未接入。

## 目录结构

```
app/                  Flask 应用：routes / config / extensions / models / crawlers / services / utils
ci/                   流水线脚本：smoke_test / quality_gate / static_analysis / notify
tests/                单元测试（不联网）
k8s/qa/app.yaml       QA 部署清单（namespace: qa）
k8s/main/k8s.yaml     生产部署清单（namespace: default）
docs/                 problem.md（踩坑与待办）、stage0-runbook.md、stage2-runbook.md
Jenkinsfile           流水线定义（9 个 stage）
Dockerfile            Python 3.9-slim + gunicorn
```

## CI/CD

`Jenkinsfile` 共 9 个 stage：拉取代码 → 安装依赖与语法检查 → 单元测试 → 构建并推送镜像 → 部署到 K8s → 节点冒烟 → 静态分析与安全扫描（并行） → 质量门禁；收尾步骤在 Post。

分支与环境映射（`branchTargets`）：

| 分支 | 环境 | Namespace | Manifest |
| --- | --- | --- | --- |
| `dev` | QA | `qa` | `k8s/qa/app.yaml` |
| `main` | 生产 | `default` | `k8s/main/k8s.yaml` |

- 顶部有开关区（`RUN_UNIT_TESTS`、`ENFORCE_QUALITY_GATE` 等）：出误报时改一个值即可关掉对应环节，不必回滚整条流水线。
- 镜像 tag 用 7 位短 SHA，保证"部署的镜像就是本次构建的镜像"。
- 部署后跑 `ci/smoke_test.py` 做节点冒烟；质量门禁汇总成表，`--enforce` 打开后任何一条 ❌ 都会让构建变红。
- 通知默认关闭（`ENABLE_NOTIFY=false`）。

## 更多文档

- `docs/problem.md` — 踩坑与待办（含尚未翻的开关和未做的验收）
- `docs/stage0-runbook.md` — Jenkins / Harbor / K8s 的手工配置与验收步骤
- `docs/stage2-runbook.md` — 静态分析与安全扫描阶段说明
