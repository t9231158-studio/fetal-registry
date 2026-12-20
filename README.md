# fetal-registry

远程胎监服务登记系统文档工程。

当前阶段为文档工程初始化（`DOC-0.1`，2026-12-21）。项目名称和工程建设范围已明确，产品业务需求尚未形成确认基线；本仓库不代表系统已经开发、部署或通过业务验收。

## 项目范围

本阶段建立需求、业务流程与规则、交互说明、待确认事项及工程决策的统一维护入口。业务角色、登记字段、办理流程、关联设备和外部系统等内容，以后续业务资料和确认记录为依据。

## 文档入口

| 阅读目的 | 入口 |
| --- | --- |
| 了解全部文档、资料来源与维护顺序 | [文档导航](docs/README.md) |
| 了解目录规划及四个参考工程的取舍 | [文档工程组织决策](docs/decisions/0001-文档工程组织方式.md) |
| 编写和确认产品范围、需求与验收条件 | [需求文档](docs/prd/远程胎监服务登记系统需求文档.md) |
| 明确业务流程、字段规则与异常处理 | [业务流程与规则](docs/prd/业务流程与规则.md) |
| 维护页面任务、交互状态及规则关联 | [交互设计说明](docs/prd/交互设计说明.md) |
| 收集和关闭业务问题 | [待确认事项](docs/prd/待确认事项.md) |
| 了解如何修改、校验和提交 | [维护约定](CONTRIBUTING.md) |
| 查询文档变更 | [变更记录](CHANGELOG.md) |

## 目录结构

```text
fetal-registry/
├── .gitignore
├── README.md
├── CONTRIBUTING.md
├── CHANGELOG.md
└── docs/
    ├── README.md
    ├── prd/
    │   ├── README.md
    │   ├── 远程胎监服务登记系统需求文档.md
    │   ├── 业务流程与规则.md
    │   ├── 交互设计说明.md
    │   └── 待确认事项.md
    └── decisions/
        ├── README.md
        └── 0001-文档工程组织方式.md
```

`docs/prd/` 集中维护产品相关内容，`docs/decisions/` 保存工程决策及其依据。技术、集成、架构等内容出现后，按组织决策扩展目录；本阶段不预建代码、部署或原型工程。

## 仓库与维护

- GitHub：[t9231158-studio/fetal-registry](https://github.com/t9231158-studio/fetal-registry)
- SSH：`git@github.com:t9231158-studio/fetal-registry.git`
- 默认分支：`main`
- 本地工程：`/Users/t9231158-studio/Documents/Codex/fetal-registry`
- `.git/` 由 Git 自动管理，不作为项目内容提交。

后续补充业务资料时，先登记来源，再更新需求及关联流程、规则和交互说明，并同步待确认事项与变更记录。当前没有运行服务、构建工具或启动命令。
