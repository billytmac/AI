# 基于代码的项目部署工作流技术说明文档

## 1. 文档概述

本文档用于说明 n8n 工作流“基于代码的项目部署工作流”的技术设计、接口定义、执行流程、依赖环境、异常处理和运维注意事项。

该工作流通过 Webhook 提供一个项目部署入口，支持在浏览器中展示部署表单，也支持通过 HTTP POST 提交部署参数。提交后，工作流会执行打包命令、校验发布目录、同步文件、提交 Git 变更并推送到远程仓库。

## 2. 适用范围

适用于以下场景：

- 前端或静态资源项目构建后自动发布到 Git 仓库。
- 本地或服务器目录中的构建产物同步到指定发布仓库。
- 通过 n8n Webhook 触发半自动化部署流程。
- 需要在部署前执行自定义构建命令的项目。

## 3. 技术栈与运行环境

| 分类 | 内容 |
| --- | --- |
| 自动化平台 | n8n |
| 触发方式 | Webhook |
| 核心节点 | Webhook、Set、IF、Execute Command、Respond to Webhook |
| 命令执行环境 | Windows Shell / CMD |
| 版本控制 | Git |
| 文件同步命令 | `xcopy` |
| 工作流定义文件 | `基于代码的项目部署工作流.md` |

> 说明：当前工作流中的命令使用了 Windows 风格命令，例如 `cd /d`、`xcopy`、`if exist`。如果部署在 Linux 环境，需要改写为 `cd`、`cp -r` 或 `rsync`、`test -d` 等命令。

## 4. 总体架构

工作流由两个入口组成：

1. `GET /deploy`：展示 HTML 部署表单。
2. `POST /deploy`：接收部署表单参数并执行部署流程。

核心处理链路如下：

```text
显示部署表单
  -> 返回HTML表单

接收表单提交
  -> 提取表单数据
  -> 检查打包产物和发布文件夹
  -> 检查发布文件是不是Git仓库
  -> 执行打包命令
  -> Git Pull
  -> 复制文件
  -> 检查发布文件是否有变更
  -> Git Add
  -> Git Commit
  -> Git Push
  -> 返回成功
```

## 5. 接口说明

### 5.1 展示部署表单

| 项目 | 说明 |
| --- | --- |
| 请求方法 | `GET` |
| 请求路径 | `/deploy` |
| 响应类型 | `text/html` |
| 处理节点 | `显示部署表单`、`返回HTML表单` |

该接口返回一个 HTML 页面，用于填写部署参数并提交部署任务。

### 5.2 提交部署任务

| 项目 | 说明 |
| --- | --- |
| 请求方法 | `POST` |
| 请求路径 | `/deploy` |
| 响应类型 | `application/json` |
| 处理节点 | `接收表单提交` |

请求体参数如下：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `source_folder` | string | 是 | 打包产物所在目录，也是执行构建命令的工作目录 |
| `target_folder` | string | 是 | 发布目录，必须是一个 Git 仓库 |
| `commit_message` | string | 是 | 自动提交时使用的 Git commit message |
| `execute_command` | string | 是 | 部署前执行的构建命令 |

请求示例：

```json
{
  "source_folder": "D:\\project\\dist",
  "target_folder": "D:\\deploy-repo",
  "commit_message": "deploy: update static assets",
  "execute_command": "npm run build"
}
```

成功响应示例：

```json
{
  "success": true,
  "message": "部署成功！"
}
```

## 6. 节点职责说明

| 节点名称 | 节点类型 | 职责 |
| --- | --- | --- |
| `显示部署表单` | Webhook | 接收页面访问请求 |
| `返回HTML表单` | Respond to Webhook | 返回部署表单页面 |
| `接收表单提交` | Webhook | 接收部署参数 |
| `提取表单数据` | Set | 从请求体中提取部署参数 |
| `检查打包产物和发布文件夹` | Execute Command | 校验源目录和目标目录是否存在 |
| `打包产物和发布文件夹存在?` | IF | 根据目录检查结果分支处理 |
| `检查发布文件是不是Git仓库` | Execute Command | 在目标目录执行 `git status` |
| `是Git仓库?` | IF | 判断目标目录是否为 Git 仓库 |
| `执行打包命令` | Execute Command | 在源目录执行用户填写的构建命令 |
| `命令执行成功?` | IF | 根据构建输出判断命令是否成功 |
| `Git Pull` | Execute Command | 拉取目标仓库最新代码 |
| `无冲突?` | IF | 判断 `git pull` 是否出现冲突 |
| `复制文件` | Execute Command | 将源目录文件复制到目标目录 |
| `检查发布文件是否有变更` | Execute Command | 判断目标仓库是否产生变更 |
| `发布文件有变更?` | IF | 根据 Git 状态决定是否提交 |
| `Git Add` | Execute Command | 执行 `git add .` |
| `Git Commit` | Execute Command | 执行 `git commit -m` |
| `Git Push` | Execute Command | 推送到远程仓库 |
| `返回成功` | Respond to Webhook | 返回部署成功结果 |
| `返回不存在错误` | Respond to Webhook | 返回目录不存在错误 |
| `返回非Git错误` | Respond to Webhook | 返回目标目录不是 Git 仓库错误 |
| `返回命令执行失败错误` | Respond to Webhook | 返回构建命令失败错误 |
| `返回冲突错误` | Respond to Webhook | 返回 Git 冲突错误 |
| `返回无变更` | Respond to Webhook | 返回无变更提示 |

## 7. 详细执行流程

### 7.1 表单展示流程

1. 用户访问 `/deploy`。
2. `显示部署表单` 节点接收请求。
3. `返回HTML表单` 节点返回 HTML 页面。
4. 用户填写源目录、发布目录、提交信息和构建命令后提交表单。

### 7.2 部署执行流程

1. `接收表单提交` 接收 `POST /deploy` 请求。
2. `提取表单数据` 读取 `source_folder`、`target_folder`、`commit_message`、`execute_command`。
3. `检查打包产物和发布文件夹` 判断两个目录是否存在。
4. `检查发布文件是不是Git仓库` 在发布目录执行 `git status`。
5. `执行打包命令` 在源目录执行用户提交的命令。
6. `命令执行成功?` 判断输出中是否包含 `built` 或 `Build complete`。
7. `Git Pull` 在发布目录执行 `git pull 2>&1`。
8. `无冲突?` 判断输出中是否不包含 `CONFLICT`。
9. `复制文件` 使用 `xcopy` 将源目录内容复制到发布目录。
10. `检查发布文件是否有变更` 使用 Git 状态和 diff 判断是否需要提交。
11. 若存在变更，则依次执行 `git add .`、`git commit -m`、`git push`。
12. 返回部署成功、无变更或对应错误信息。

## 8. 关键命令说明

### 8.1 目录存在性检查

```cmd
if exist "{{ target_folder }}\*" (if exist "{{ source_folder }}\*" (echo both_exist) else (echo source_not_exists)) else (echo target_not_exists)
```

输出含义：

| 输出值 | 说明 |
| --- | --- |
| `both_exist` | 源目录和目标目录均存在 |
| `source_not_exists` | 源目录不存在 |
| `target_not_exists` | 目标目录不存在 |

### 8.2 Git 仓库检查

```cmd
cd /d "{{ target_folder }}" && (git status 2>&1 || cd .)
```

如果输出包含 `not a git repository`，表示目标目录不是 Git 仓库。

### 8.3 执行构建命令

```cmd
cd /d "{{ source_folder }}" && {{ execute_command }}
```

当前工作流通过输出内容判断成功：

- 包含 `built`
- 或包含 `Build complete`

如果项目构建工具输出不包含上述关键字，可能被误判为失败，需要按实际构建工具调整判断条件。

### 8.4 拉取远程代码

```cmd
cd /d "{{ target_folder }}" && git pull 2>&1
```

如果输出包含 `CONFLICT`，工作流会返回冲突错误，并要求人工处理冲突。

### 8.5 复制文件

```cmd
xcopy "{{ source_folder }}\*" "{{ target_folder }}\" /E /I /Y /Q
```

参数说明：

| 参数 | 说明 |
| --- | --- |
| `/E` | 复制所有子目录，包括空目录 |
| `/I` | 目标不存在时按目录处理 |
| `/Y` | 覆盖文件时不提示确认 |
| `/Q` | 静默复制，减少输出 |

### 8.6 检查发布目录变更

```cmd
cd /d "{{ target_folder }}" && git status && git diff-files --quiet && (echo target_folder_no_changes) || (echo target_folder_has_changes)
```

输出含义：

| 输出值 | 说明 |
| --- | --- |
| `target_folder_no_changes` | 没有需要提交的文件变更 |
| `target_folder_has_changes` | 存在需要提交的文件变更 |

### 8.7 提交并推送

```cmd
cd /d "{{ target_folder }}" && git add .
cd /d "{{ target_folder }}" && git commit -m "{{ commit_message }}"
cd /d "{{ target_folder }}" && git push
```

## 9. 异常处理说明

| 异常场景 | 判断方式 | 返回结果 |
| --- | --- | --- |
| 发布目录不存在 | 目录检查输出 `target_not_exists` | `success: false`，错误为“发布文件夹不存在” |
| 源目录不存在 | 目录检查输出 `source_not_exists` | `success: false`，错误为“打包产物文件夹不存在” |
| 目标目录不是 Git 仓库 | `git status` 输出包含 `not a git repository` | `success: false`，错误为“发布文件夹不是Git仓库” |
| 构建命令失败 | 输出不包含成功关键字 | `success: false`，错误为“命令执行失败” |
| Git 拉取冲突 | `git pull` 输出包含 `CONFLICT` | `success: false`，错误为“Git Pull发现冲突” |
| 文件无变更 | 变更检查输出 `target_folder_no_changes` | 返回“文件已复制，但没有变更需要提交” |

## 10. 安全注意事项

当前工作流允许用户通过表单提交 `execute_command`，并由 n8n 的 `Execute Command` 节点直接执行。该设计具备较高权限风险，建议在生产环境采取以下措施：

1. 限制 Webhook 访问来源，例如仅允许内网访问或配置反向代理鉴权。
2. 对 `execute_command` 建立白名单，例如只允许 `npm run build`、`pnpm build` 等固定命令。
3. 对 `source_folder` 和 `target_folder` 建立目录白名单，禁止访问系统敏感目录。
4. 使用低权限系统用户运行 n8n，避免命令具有管理员权限。
5. 避免将密钥、配置文件或 `.env` 文件复制到发布仓库。
6. Git 远程仓库凭据应使用受限权限 Token 或部署专用 SSH Key。

## 11. 部署前置条件

运行该工作流前，需要确认：

- n8n 已启用并可访问 Webhook。
- n8n 所在机器已安装 Git。
- n8n 所在机器可以访问源目录和目标目录。
- 目标目录已经初始化为 Git 仓库，并配置远程仓库。
- 目标仓库具备 `git pull` 和 `git push` 权限。
- 构建命令依赖的运行时已安装，例如 Node.js、npm、pnpm 或 yarn。
- 构建命令输出符合工作流成功判断条件，或已按项目实际输出调整 IF 节点。

## 12. 运维建议

- 将部署目录和源码目录固定在受控路径下，避免人工输入任意路径。
- 为不同项目配置独立工作流或在表单中增加项目选择项，减少误操作。
- 在 `Git Pull` 前增加 `git status --porcelain` 检查，避免覆盖未提交变更。
- 在复制前清理目标目录中旧的构建产物，避免遗留文件继续存在。
- 为工作流增加执行日志记录，保存请求参数、命令输出和执行结果。
- 将构建成功判断从“输出文本包含关键字”改为“命令退出码判断”，可靠性更高。
- 如果发布仓库分支固定，建议在流程中显式执行 `git checkout <branch>`。

## 13. 已知限制

1. 当前命令强依赖 Windows 环境。
2. 构建成功判断依赖输出文本，存在误判风险。
3. `xcopy` 只覆盖和新增文件，不会自动删除目标目录中源目录已删除的文件。
4. 未对用户输入参数做严格校验和转义，存在命令注入风险。
5. Git 冲突需要人工处理，工作流不会自动解决冲突。
6. `git diff-files --quiet` 对未跟踪文件的覆盖不完整，某些新增文件场景可能需要结合 `git status --porcelain` 判断。

## 14. 建议优化方向

### 14.1 输入校验增强

建议增加 Code 节点或 Function 节点，对以下内容进行校验：

- 路径必须位于允许的根目录下。
- 提交信息不能为空且长度受限。
- 构建命令必须命中白名单。
- 禁止命令中出现 `&`、`|`、`;`、`>`、`<` 等高风险字符。

### 14.2 文件同步优化

如果希望目标目录与源目录完全一致，建议将 `xcopy` 替换为更可靠的同步工具：

```cmd
robocopy "{{ source_folder }}" "{{ target_folder }}" /MIR
```

注意：`/MIR` 会删除目标目录中源目录不存在的文件，使用前应排除 `.git` 目录并做好备份策略。

### 14.3 Git 变更判断优化

建议使用：

```cmd
git status --porcelain
```

当输出为空时表示没有变更；非空时表示存在新增、修改或删除。

### 14.4 响应信息优化

建议统一响应格式：

```json
{
  "success": true,
  "code": "DEPLOY_SUCCESS",
  "message": "部署成功",
  "data": {
    "target_folder": "D:\\deploy-repo",
    "commit_message": "deploy: update static assets"
  }
}
```

## 15. 版本记录

| 版本 | 日期 | 说明 |
| --- | --- | --- |
| v1.0 | 2026-06-24 | 初始技术说明文档，基于现有 n8n 工作流整理 |
