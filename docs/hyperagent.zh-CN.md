# HyperAgent

[HyperAgent](https://github.com/ynzys/HyperAgent) 是一个本地优先的 Agent Runtime 和项目级桌面应用，提供可视化工作区、对话、工具、Skills、MCP、文件附件和浏览器操作能力。HyperAgent 通过 OpenAI 兼容 API 接入 DeepSeek。

## 安装

可以从 [HyperAgent 官网](https://ha.hydrocoder.com/download.html) 下载发行版，也可以从源码运行：

```powershell
git clone https://github.com/ynzys/HyperAgent.git
cd HyperAgent
uv sync --project backend --locked --extra deepagents --extra dev

# 终端 1
backend\.venv\Scripts\python.exe -m uvicorn app.main:app --app-dir backend --host 127.0.0.1 --port 8865

# 终端 2
cd frontend
npm install
npm run dev -- --host 127.0.0.1 --port 7273
```

然后打开 `http://127.0.0.1:7273`。Windows 用户也可以在仓库根目录运行 `scripts\start-ds.ps1`，一键启动本地服务和桌面开发版。

## 配置 DeepSeek

1. 打开 **设置 → 模型**。
2. 新建 OpenAI 兼容模型连接，或选择内置的 DeepSeek 配置。
3. 将 API 地址设置为 `https://api.deepseek.com`。
4. 填入 DeepSeek API Key。
5. 将模型 ID 设置为 `deepseek-v4-pro`。
6. 根据接口配置选择 **Chat Completions** 或 **Responses**。HyperAgent 支持这两种 OpenAI 兼容请求协议。
7. 保存连接，并在聊天输入区选择它。

为了获得更好的推理效果，请选择该连接提供的最高推理等级。Chat Completions 会将配置的 `reasoning_effort` 作为顶层模型参数发送。Responses 使用服务商对应的 Responses 推理参数结构。

HyperAgent 将 API Key 保存到当前数据根目录的 `.env` 文件中。普通配置响应只返回是否已配置以及密钥长度，不返回密钥内容。

## 第一次运行

1. 创建或注册一个项目目录。
2. 在项目中创建新会话。
3. 在输入区选择 DeepSeek 连接。
4. 发送以下任务：

   ```text
   检查这个项目并说明主要模块。不要修改文件。
   ```

5. 需要写入文件时，明确告诉 HyperAgent 要修改哪个文件。项目运行会遵循当前访问策略，受控访问模式会在写文件前请求批准。

## Agent 能力

HyperAgent 支持项目级对话、文件工具、Skills、MCP、附件和浏览器操作。桌面版还提供交互式本地终端预览。Web 项目不暴露宿主机 Shell。

DeepSeek V4 支持最高 1M tokens 上下文。HyperAgent 显示保守的本地上下文估算，并在 Run 入队时根据自动压缩阈值处理上下文。

## 故障排查

- 请求失败时，检查 API Key、接口地址、模型 ID 和请求协议。
- 推理输出缺失时，选择与已保存请求协议匹配的推理模板。
- 内置列表中没有目标模型时，可以在模型连接设置中手动输入模型 ID。

## 链接

- [HyperAgent 仓库](https://github.com/ynzys/HyperAgent)
- [HyperAgent 官网](https://ha.hydrocoder.com)
- [DeepSeek API 文档](https://api-docs.deepseek.com/)
