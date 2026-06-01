# Aider 实战教程

## 一、什么是 Aider

Aider 是一个**专为编程设计的 AI 结对编程工具**。与一般聊天式 AI 不同，Aider 的核心特征：
- **Git 原生集成**：所有修改自动走 Git 流程（commit/branch/diff）
- **Repo Map：**用 Tree-sitter 构建代码库语义地图，让 LLM 理解大项目
- **多文件协同编辑**：同时修改多个文件并保持一致性
- **测试/Lint 反馈循环**：自动运行测试并将错误反馈给 LLM 修复

> 简单来说：如果 Claude Code CLI 是"探索式编码助手"，Aider 就是"高效率编码编辑器"。

---

## 二、Windows 安装

### 前提
- Python 3.10+
- Git 已安装并配置好用户名邮箱
- 一个有 Git 仓库的项目

### 安装步骤

```bash
# 1. 建议在 Anaconda 环境中安装
conda create -n aider python=3.11 -y
conda activate aider

# 2. 安装 aider + 常用模型支持
pip install aider-chat

# 3. 验证
aider --version
```

### 配置模型

Aider 支持多种模型，推荐使用火山方舟或 OpenAI。在环境变量或 `.env` 中配置：

```bash
# Windows PowerShell 环境变量
$env:OPENAI_API_BASE = "https://ark.cn-beijing.volces.com/api/v3"
$env:OPENAI_API_KEY = "sk-your-volc-key"

# 或在项目根目录创建 .env 文件
# 内容同上
```

如果使用 Claude 官方 API：
```bash
$env:ANTHROPIC_API_KEY = "sk-ant-your-key"
# 启动时指定：aider --model claude-3-5-sonnet-20241022
```

---

## 三、核心概念

### 1. Repo Map（代码库地图）
Aider 会用 Tree-sitter 解析你项目中所有代码文件，构建一个"轻量级语义地图"。当你请求修改某个功能时，Aider 会把**相关文件的关键信息**一起发给 LLM，而不是整个文件内容。

这解决了大项目的上下文窗口问题。

### 2. 多文件上下文
在 Aider 中，你可以把多个文件加入"聊天上下文"，Aider 会自动识别它们之间的依赖关系，同步修改。

### 3. Git 自动化
- 每次 AI 修改前，Aider 会自动做一次 commit
- 可随时 `/undo` 撤销上一轮修改
- 可 `/diff` 查看变更
- 支持在不同 Git branch 上工作

---

## 四、案例一：从零开发一个股票数据处理工具

**场景**：创建一个可以读取 CSV 、计算统计指标、输出报告的 Python 工具。

### 步骤1：准备项目

```bash
# 在 D:盘创建项目
cd D:\Hermes
mkdir stock-analyzer
cd stock-analyzer
git init

# 创建测试数据
cat > sample.csv << EOF
日期,股票代码,开盘价,收盘价,最高价,最低价,成交量
2026-04-01,000001,12.50,12.80,13.00,12.30,1500000
2026-04-02,000001,12.80,12.60,12.90,12.55,1200000
2026-04-03,000001,12.60,12.90,13.10,12.50,1800000
2026-04-01,600519,1680.00,1700.00,1710.00,1675.00,50000
2026-04-02,600519,1700.00,1690.00,1715.00,1685.00,45000
2026-04-03,600519,1690.00,1720.00,1730.00,1688.00,60000
EOF
```

### 步骤2：启动 Aider

```bash
# 先设置环境变量（PowerShell）
$env:OPENAI_API_BASE = "https://ark.cn-beijing.volces.com/api/v3"
$env:OPENAI_API_KEY = "c58a535e-1df8-4b67-8529-eb73b8f2c7b0"

# 进入项目目录
cd D:\Hermes\stock-analyzer

# 启动 aider（推荐用 claude-3.5-sonnet 或 gpt-4o）
aider --model ark-code-latest
```

### 步骤3：提出第一个需求

在 Aider 的交互界面中输入：

```
建立一个 main.py，能够读取 sample.csv 并计算每只股票的：
1. 平均收盘价
2. 最高价和最低价的差值（波动幅）
3. 总成交量
然后打印结果到控制台。
```

Aider 会：
1. 分析需求
2. 自动创建 `main.py`
3. 将代码提交为 Git commit
4. 显示 diff

### 步骤4：运行验证

在另一个终端运行：
```bash
cd D:\Hermes\stock-analyzer
conda activate aider
python main.py
```

预期输出：
```
股票 000001 统计:
  平均收盘价: 12.77
  波动幅: 0.80
  总成交量: 4500000

股票 600519 统计:
  平均收盘价: 1703.33
  波动幅: 45.00
  总成交量: 155000
```

### 步骤5：迭代增加功能

返回 Aider，输入：

```
现在增加以下功能：
1. 计算每只股票的跌幅（今日收盘价 - 昨日收盘价）/昨日收盘价 * 100%
2. 增加一个 analyze_stock(symbol) 函数，接受股票代码参数
3. 为程序添加命令行参数解析，支持 `python main.py --symbol 000001`
```

Aider 会自动修改 `main.py`，并检查语法是否正确。

### 步骤6：查看 Git 历史

```bash
# 查看 aider 自动提交的所有 commit
git log --oneline

# 预期输出：
# a1b2c3d feat: 创建主程序，读取CSV并计算统计指标
# e4f5g6h feat: 增加跌幅计算、analyze_stock函数和命令行参数
```

### 步骤7：撤销（如需要）

在 Aider 中：
```
/undo
```
会撤销上一轮所有修改，并自动还原到上一个 commit。

---

## 五、案例二：多文件协同编辑

**场景**：你有一个现有项目，需要在多个文件中添加新功能。

### 项目结构
```
myapp/
  __init__.py
  models.py      # 数据模型
  views.py       # 页面逻辑
  utils.py       # 工具函数
```

### 启动 Aider 并加载多个文件

```bash
cd D:\Hermes\myapp
aider models.py views.py utils.py
```

### 提交需求

```
在 models.py 中增加一个 User 类，包含 name 和 email 字段。
在 views.py 中增加一个 render_user(user) 函数，调用 utils.py 中的 format_name 函数来格式化名字。
在 utils.py 中创建 format_name(name) 函数，将名字首字母大写。
```

Aider 会同时编辑三个文件，保持它们之间的调用关系正确，并在一个 commit 中提交所有变更。

---

## 六、常用命令速查

| 命令 | 功能 |
|------|------|
| `/add file.py` | 将文件加入聊天上下文 |
| `/drop file.py` | 移除文件 |
| `/ls` | 列出当前上下文中的文件 |
| `/undo` | 撤销上一轮 AI 修改 |
| `/diff` | 查看当前未提交的变更 |
| `/commit` | 手动提交当前变更 |
| `/test` | 运行测试（需配置 test 命令） |
| `/help` | 显示所有命令 |
| `/exit` 或 `Ctrl+D` | 退出 Aider |

---

## 七、高级技巧

### 1. 使用 `/test` 自动迭代
在 `.aider.conf.yml` 中配置：
```yaml
test-cmd: "python -m pytest tests/"
```
然后在 Aider 中：
```
/test
```
如果测试失败，Aider 会自动将错误信息发给 LLM 要求修复。

### 2. 非交互模式（批处理）
```bash
aider --msg "为这个项目添加错误处理和日志记录" main.py
```
适合在脚本中自动化调用。

### 3. 从lambda/web 接口
Aider 提供了 Python API：
```python
from aider.coders import Coder
from aider.models import Model
from aider.io import InputOutput

model = Model("gpt-4o")
coder = Coder.create(main_model=model, fnames=["main.py"], io=InputOutput())
result = coder.run("添加一个计算斐波那契数列的函数")
```

---

## 八、Aider vs Claude Code CLI 快速对比

| 维度 | Aider | Claude Code CLI |
|------|-------|----------------|
| **Git 集成** | 极致（自动 commit/undo） | 一般（可呼叫 git 命令） |
| **Repo Map** | ✓ 内置 | ✓ Claude 自带 |
| **多文件编辑** | 极致 | 很强 |
| **模型支持** | 多模型可切换 | 只有 Claude |
| **本地模型** | 支持 Ollama/LM Studio | 不支持 |
| **编辑模式** | diff/whole-file 优化 | 编辑器通信协议 |
| **适用场景** | 高效率编码修改 | 探索式开发/调试 |

### 建议使用策略
- **快速功能开发**：用 Aider（Git 自动化 + 多文件编辑更稳）
- **探索性研究**：用 Claude Code CLI（对话式探索更自然）
- **自动化集成**：Aider 有非交互 API，更容易嵌入脚本

---

## 九、总结

Aider 的核心价值：**让 AI 帮你写代码时，代码变更可追溯、可回滚、可复现**。

适合你的场景：
- 维护 D:\Hermes 下的 Python 项目时，用 Aider 快速修改多文件
- 需要保证代码变更可回滚（比 Claude Code 更安全）
- 本地调试时，用 Aider + Ollama 零成本编码
- 把 Aider 集成到自动化脚本中，批量修改代码
