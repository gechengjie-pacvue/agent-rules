# agent-rules

用于 [Cursor](https://cursor.com/) **User 级别** 的 Rules 集中管理仓库。通过 GitHub Import 功能，可以在任何项目工作区中自动应用这些规则。

## 目录结构

```
.cursor/
  rules/
    jira-commit-convention.mdc   # JIRA 单号提交规范
    pacvue-element-plus-lookup.mdc  # @pacvue/element-plus 组件源码查阅
    use-python-path.mdc          # 全局 Python 路径指定
```

## 占位符说明

部分规则中使用了占位符以避免暴露本机路径，导入后需根据你自己的环境替换：

| 占位符 | 含义 | 示例值 |
|---|---|---|
| `<YOUR_ELEMENT_PLUS_REPO>` | `@pacvue/element-plus` 本地源码仓库路径 | `D:\code\elementPlus-vue3` |
| `<YOUR_PYTHON_HOME>` | Python 安装目录（含 `python.exe`） | `D:\code\use-python\.python` |

## 在 Cursor 中导入

1. 打开 **Cursor Settings**（齿轮图标）
2. 进入 **Rules, Skills & Subagents** 面板
3. 在 **User** 级别的 Rules 区域，点击 **Import from GitHub**
4. 输入本仓库 URL：`https://github.com/gechengjie-pacvue/agent-rules`
5. 选择需要导入的规则，确认即可

导入后规则会出现在 User Rules 列表中，对所有打开的项目生效（`alwaysApply: true` 的规则会自动应用到每次对话）。
