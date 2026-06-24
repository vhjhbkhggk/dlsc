# HCollection

HCollection 是一个面向中文互联网技术内容创作者与资源整理者的轻量级外链资源聚合与导航框架。该项目并非传统的网址导航站，而是一套基于静态标记与目录化管理的资源编排方案，旨在帮助个人或小型团队将分散于多平台的技术博文、社区问答、工具站点及项目主页进行结构化归集，并生成统一的信息入口。

HCollection 的核心定位是“技术资源的元目录”。它不存储任何实际内容，仅提供目录定义、资源描述与分类规则，使用者可通过简单的文本编辑即可完成资源库的增删改查，最终输出为可公开访问或私有部署的静态信息页。项目面向具备基础命令行操作能力的技术博主、开源项目维护者、以及希望建立个人学习资源索引的开发者。

目标用户包括：希望将个人书签库转化为可分享站点的知识管理爱好者；需要为团队维护公共技术文档索引的运维或架构师；以及希望用纯文本方式管理外部引用链接，避免依赖复杂数据库或第三方服务的极简主义者。

HCollection 解决的核心问题在于：大多数技术人员拥有大量零散的优质外链，但缺乏统一、可维护、可版本化且便于团队协作的组织形式。书签工具缺乏描述能力，文档工具过于沉重，而本方案将资源列表本身视作代码资产，利用 Git 进行版本追踪，利用 Markdown 与 YAML 进行数据描述，最终生成结构化的 HTML 输出。

## 功能概览

- **纯文本资源目录定义**：基于 YAML 文件定义资源条目，每条记录包含标题、URL、简短描述及分类标签，无需数据库支持。

- **自动分类与标签聚合**：系统自动扫描目录定义，按预设分类或标签生成索引视图，便于用户按技术领域、工具类型或项目状态筛选。

- **静态站点生成模式**：内置轻量生成器，将定义文件转换为响应式 HTML 页面，支持明暗主题，适配桌面与移动端访问。

- **资源状态标记**：支持为每条资源标记“活跃维护”、“归档”、“不推荐”等状态，方便使用者识别链接的健康度与时效性。

- **导入导出兼容性**：支持从浏览器书签 HTML 格式导入现有链接库，也可将当前目录导出为通用 CSV 或 JSON 格式，便于迁移至其他工具。

- **本地预览服务**：提供开发服务器，在本地修改目录文件后可实时预览生成效果，无需反复构建。

- **版本化变更日志**：所有资源的新增、修改或删除操作均记录于变更日志文件，便于审计与回溯。

## 应用场景

**个人技术阅读清单维护**：开发者可将日常浏览的技术博客、官方文档、API 参考等链接统一收录至 HCollection，并按语言或框架分类，形成个人专属的知识雷达。每日阅读时，通过本地预览服务快速定位未读或更新条目。

**开源项目外部依赖指引**：开源项目维护者可在项目文档中嵌入 HCollection 生成的资源页，用于列举项目所依赖的第三方库、工具链、参考实现等外部资源。这有助于新贡献者快速了解项目生态，同时保持主文档的简洁性。

**团队技术周报汇总**：技术团队可使用 HCollection 汇总每周成员推荐的优质文章、视频教程或开源工具，以目录形式存档并共享。由于所有数据为纯文本，可通过 Git 进行协同编辑与审核。

**线下技术分享资料索引**：在组织技术沙龙或内部培训时，讲师可提前使用 HCollection 构建资料索引页，集中放置讲义幻灯片、代码仓库、延伸阅读清单等链接，会后可直接将索引页链接发给参会人员。

## 快速开始

以下步骤适用于 Linux / macOS / WSL 环境。若使用 Windows 原生环境，建议配合 Git Bash 或 PowerShell 7 执行。

```bash
# 1. 克隆项目仓库
git clone https://github.com/hcollection/hcollection.git
cd hcollection

# 2. 安装依赖（Python 3.9+ 与 pip）
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# 3. 初始化样例数据并启动预览服务
hcollection init --sample
hcollection build --output ./dist
hcollection serve --port 8080
```

执行完成后，访问 http://localhost:8080 即可查看生成的示例资源导航页。如需自定义目录，请编辑 `data/catalog.yaml` 文件，并重新执行 `build` 命令。

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|---------|---------|------|
| Python | 3.9 至 3.12 | 核心运行环境，低于 3.9 将无法解析类型注解 |
| pip | 23.0 以上 | 用于安装项目依赖包 |
| Git | 2.30 以上 | 仅用于克隆仓库及版本管理，非运行时必需 |
| YAML 解析库 (ruamel.yaml) | 0.18.0 | 用于保留注释与格式的 YAML 读写操作 |
| Jinja2 | 3.1.0 | 模板引擎，用于渲染 HTML 输出页面 |
| Markdown | 3.5.0 | 用于解析资源描述中的轻量格式化文本 |
| watchdog | 4.0.0 | 可选依赖，用于开启自动重载预览服务 |
| pytest | 8.0.0 | 仅开发测试需要，生产环境无需安装 |

## 文档导航

| 层面 | 目录 / 文档 | 回答的问题 |
|------|------------|-----------|
| 用户入门 | `docs/quick-start.md` | 如何用最快的方式搭建并运行默认实例？ |
| 目录编写指南 | `docs/catalog-syntax.md` | 资源目录文件支持哪些字段？如何定义分类与标签？ |
| 生成与部署 | `docs/build-and-deploy.md` | 支持哪些输出格式？如何集成到现有 CI/CD 或托管服务？ |
| 自定义主题 | `docs/theming.md` | 如何修改页面样式或创建新模板？ |
| 命令行参考 | `docs/cli-commands.md` | 所有可用子命令及参数的完整说明与示例 |
| 故障排查 | `docs/troubleshooting.md` | 常见构建错误、预览服务问题及环境兼容性说明 |

## 资源列表

外部参考资源

hejiasheshoubang.asia
hejiatuijian.asia
hejiazhibogw.asia
hejiazhugongbang.asia
meizhilianbisaijieguo.asia
meizhilianfenxi.asia

## 项目结构

```
hcollection/
├── bin/                          # 可执行脚本入口
│   └── hcollection               # 主命令行启动脚本
├── src/
│   ├── core/                     # 核心逻辑模块
│   │   ├── catalog.py            # 目录解析与验证
│   │   ├── builder.py            # 构建引擎
│   │   └── server.py             # 本地预览服务
│   ├── templates/                # Jinja2 模板文件
│   │   ├── base.html             # 基础骨架模板
│   │   ├── index.html            # 首页资源列表布局
│   │   └── detail.html           # 单条资源详情页
│   ├── static/                   # 静态资产（CSS / JS）
│   │   ├── main.css              # 全局样式
│   │   └── dark.css              # 暗色主题变量
│   └── utils/                    # 通用工具函数
│       ├── yaml_helper.py        # YAML 读写封装
│       └── markdown_ext.py       # Markdown 自定义扩展
├── data/                         # 用户数据目录（默认为空）
│   ├── catalog.yaml              # 资源主目录文件
│   └── changelog.yaml            # 变更历史记录
├── dist/                         # 构建输出目录（生成后出现）
│   ├── index.html
│   └── assets/
├── tests/                        # 单元测试与集成测试
│   ├── test_catalog.py
│   └── test_builder.py
├── docs/                         # 项目文档（面向用户）
│   ├── quick-start.md
│   └── catalog-syntax.md
├── requirements.txt              # 生产依赖列表
├── requirements-dev.txt          # 开发额外依赖
├── setup.py                      # 安装配置
└── README.md                     # 本文件
```

## 贡献指南

HCollection 欢迎社区贡献。请遵循以下步骤以确保顺利合并。

1. 查阅问题追踪列表，选择未被认领的 issue 或提出新功能建议。对于较大改动，建议先通过 issue 讨论方案，避免无效开发。

2. Fork 本仓库至个人账户，并基于 `main` 分支创建功能分支。分支命名建议采用 `feature/功能简述` 或 `fix/问题简述` 格式。

3. 编写代码或文档时，请遵循项目已约定的代码风格（PEP 8 用于 Python，Prettier 默认配置用于 Markdown）。所有新增核心功能须附带单元测试，测试覆盖率不应低于原有水平。

4. 提交前执行本地测试套件，确保所有用例通过。提交信息使用英文，采用简洁的现在时描述，例如 `add validation for duplicate urls` 或 `fix preview server reload loop`。

5. 发起 Pull Request 至 `main` 分支，并在描述中关联相关 issue 编号。维护者将在 7 个工作日内进行评审，可能需要根据反馈进行修改。

## 常见问题

**Q: 生成的页面中链接状态如何自动更新？**

A: HCollection 本身不执行网络探测，状态字段需由用户手动维护。但项目提供了辅助命令 `hcollection check`，该命令会并发发送 HEAD 请求以检测链接可达性，并输出状态报告供用户参考，但不会自动修改目录文件。

**Q: 能否将现有浏览器书签直接转换为 HCollection 目录？**

A: 可以。项目提供了 `hcollection import --from bookmarks.html` 命令，支持解析主流浏览器导出的书签 HTML 文件，并根据文件夹层级自动生成分类结构。转换后建议手动检查并补充描述字段。

**Q: 生成的静态页面是否支持全文搜索？**

A: 内置模板未包含搜索功能，但构建过程会生成 `index.json` 数据文件，其中包含所有资源的标题、描述与标签信息。用户可在生成的 HTML 中嵌入第三方搜索库（如 Pagefind 或 Lunr.js）并读取该 JSON 文件以实现客户端搜索。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-06-25 01:31:11
