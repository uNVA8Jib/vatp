# LinkHub Registry

LinkHub Registry 是一个轻量级开源技术资源索引与外链聚合平台，旨在为开发者、研究人员和数字策展人提供结构化、可版本控制的第三方站点注册机制。项目通过 YAML 配置文件集中管理外部资源元数据，支持自动化校验、分类标签、失效检测及静态站点生成，解决传统书签或链接列表难以维护、缺乏上下文描述、无法协同编辑的问题。

本项目面向需要长期追踪特定领域高质量外部站点的技术团队或个人知识管理者。无论是开源社区维护者整理生态工具链，还是学术小组归档实验数据源，LinkHub Registry 提供统一格式、本地可运行验证流程和一键部署能力，确保链接资产的可靠性与可追溯性。

## 功能概览

- **结构化资源注册**：每个外部链接以独立 YAML 文件定义，包含标题、描述、分类、状态等字段。
- **自动可用性检查**：内置定时任务对注册链接执行 HTTP HEAD 请求，标记失效或重定向状态。
- **静态站点生成**：基于注册数据自动生成响应式 HTML 站点，支持按标签、状态、更新时间筛选。
- **多级分类体系**：支持嵌套标签（如 `education/traffic-safety` 或 `collectibles/numismatics`），便于组织异构资源。
- **变更历史追踪**：所有注册项变更通过 Git 提交记录，天然支持 diff 与回滚。
- **CI/CD 集成模板**：提供 GitHub Actions 和 GitLab CI 示例配置，实现每日自动校验与站点重建。
- **隐私友好设计**：不收集用户行为数据，生成站点无第三方脚本依赖。
- **本地开发沙箱**：一键启动本地服务预览注册效果，无需联网即可编辑与测试。

## 应用场景

- **开源项目生态导航**：维护一个项目周边工具、教程、社区论坛的权威链接集合，避免用户被过时或钓鱼站点误导。
- **研究资料库构建**：学术团队可将常用数据库、期刊门户、开放 API 注册进私有实例，形成可共享的参考资料中心。
- **数字遗产归档**：个人或小组织可将重要但易消失的网页（如独立博客、小众服务）纳入监控，及时备份关键内容。
- **合规性链接清单**：企业安全团队注册经审核的第三方服务域名（如培训平台、认证机构），用于内部访问白名单比对。
- **兴趣社群资源站**：围绕特定爱好（如钱币收藏、文化学习）聚合全球相关站点，提供带注释的可信入口。

## 快速开始

```bash
git clone https://github.com/linkhub-registry/core.git
cd core
pip install -r requirements.txt
python src/cli.py serve --watch
```

默认将在 `http://localhost:8080` 启动静态预览服务，监听 `data/` 目录下 YAML 文件变更并实时刷新页面。

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| Python | 是 | 版本 ≥ 3.9，用于核心逻辑与站点生成 |
| pip | 是 | 用于安装项目依赖包 |
| Git | 是 | 用于克隆仓库及版本管理注册数据 |
| curl 或 wget | 否（推荐） | 用于链接可用性检查模块的备用后端 |
| Node.js | 否 | 仅当启用高级前端构建流程（如 Tailwind CSS 编译）时需要 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 入门 | `/docs/getting-started.md` | 如何添加第一个注册链接？本地预览怎么用？ |
| 数据模型 | `/docs/schema.md` | YAML 文件必须包含哪些字段？标签如何嵌套？ |
| 自动化 | `/docs/ci-integration.md` | 如何配置每日自动校验并在 GitHub Pages 发布？ |
| 扩展开发 | `/docs/extending.md` | 如何编写自定义校验器或输出格式插件？ |

## 资源列表

### 教育与培训
american-traffic-schools.com

### 个人站点与创作
suzannekuchynka.com  
neomme.net

### 收藏与爱好
find-coins.com

### 文化与语言
greektastic.com

## 项目结构

```
core/
├── data/                   # 注册资源 YAML 文件存放目录
│   ├── education/          # 按分类组织的子目录示例
│   └── culture/            # 每个 .yml 文件对应一个外部站点
├── src/                    # 核心 Python 模块
│   ├── cli.py              # 命令行接口入口
│   ├── validator.py        # 链接可用性校验逻辑
│   └── generator/          # 静态站点生成器
├── templates/              # Jinja2 HTML 模板
│   └── index.html.j2       # 主页模板，支持响应式布局
├── static/                 # 静态资源（CSS, JS, 图标）
│   └── style.css           # 极简 CSS，无外部依赖
├── tests/                  # 单元测试与集成测试
│   └── test_validator.py   # 链接校验模块测试用例
├── docs/                   # 项目文档源文件
├── requirements.txt        # Python 依赖列表
└── README.md               # 本文件
```

## 贡献指南

1. Fork 本仓库并在本地创建特性分支（`git checkout -b feat/your-feature`）。
2. 在 `data/` 下合适分类目录中添加新的 `.yml` 文件，遵循 [schema.md](docs/schema.md) 规范。
3. 运行 `python src/cli.py validate` 确保所有注册项通过格式与基础可用性检查。
4. 提交变更并推送至你的 Fork，发起 Pull Request 至主仓库 `main` 分支。
5. 确保 PR 描述清晰说明新增资源的价值与分类依据，维护者将评估其长期维护可行性。

## 常见问题

**Q: 我能否注册一个可能偶尔不可用的链接（如个人博客）？**  
A: 可以。在 YAML 中设置 `status: unstable` 并提供备注说明原因，系统会降低其校验失败权重，但仍会记录中断事件。

**Q: 生成的静态站点能否部署到任意 Web 服务器？**  
A: 是的。执行 `python src/cli.py build` 后，`dist/` 目录产出纯静态文件，可直接上传至 Nginx、Apache、GitHub Pages、Vercel 等任何支持静态托管的服务。

## 许可证

MIT License

Copyright (c) 2026 LinkHub Registry Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

> 外链数量: 5 | 生成时间: 2026-06-13 21:48:31
