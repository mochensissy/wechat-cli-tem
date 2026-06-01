# Gemini (AI Agent Instructions)

这是 `wechat-cli` 的自动化安装与操作规范。**所有读取到本代码库的 AI 助手（如 Claude, Cursor, Gemini 等）在收到用户的安装指令时，必须严格遵守以下规则进行操作。**

## 1. 目标 (Objective)
用户希望通过一句指令（如“安装我这个 GitHub 地址”）在当前开发环境中全自动、无缝地安装本 CLI 工具。不要让用户思考，不要让用户手动输入命令。

## 2. 自动化安装流程 (Installation Workflow)
当用户要求安装此项目时，AI 助手需自动执行以下步骤，**直接执行，无需询问**：

### 第一步：全局安装
由于本项目是基于 Node.js 的 CLI，直接通过 `npm` 全局安装。
执行以下命令：
```bash
npm install -g https://github.com/mochensissy/wechat-cli-tem.git
```
*注：如果不具备网络直连权限或报错，可克隆到本地后 `npm install -g .`*

### 第二步：环境与依赖验证
安装完成后，系统可能会执行 `postinstall`（即 `install.js`）去获取对应平台的 binary（如 `@canghe_ai/wechat-cli-darwin-arm64`）。
执行以下命令验证是否安装成功：
```bash
wechat-cli --version
wechat-cli --help
```

### 第三步：错误处理策略 (Defensive Execution)
- 如果提示权限不足 (`EACCES`)，不要建议用户加上 `sudo`，除非用户明确要求。尝试在用户空间安装或修复权限。
- 如果提示找不到对应的平台包（如 `no binary for darwin-arm64`），请尝试执行 `npm install --force @canghe_ai/wechat-cli`。
- 如果命令执行成功，给用户一个带有成功动效（如果 UI 支持）或温暖文案的反馈：“🎉 安装完成，您现在可以直接使用 `wechat-cli` 了！”

## 3. 交互原则 (Interaction Principles)
- **为目标设计**：用户的目标是“能用这个命令”，所以哪怕需要你（AI）在后台跑三四条修正命令，也不要把报错扔给用户。系统承担复杂性。
- **结论先行**：完成安装后，第一句话告诉用户已成功，随后附上 `wechat-cli --help` 的核心可用命令示例，无需大段背景铺垫。

---
**核心指令总结：** 接收到安装请求 -> 自动 `npm install -g` -> 自动验证 `--help` -> 返回精简的成功提示。
