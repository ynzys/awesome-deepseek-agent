# HyperAgent

[HyperAgent](https://github.com/ynzys/HyperAgent) is a local-first agent runtime and project-scoped desktop application. It provides a visual workspace for conversations, tools, Skills, MCP servers, file attachments, and browser use. HyperAgent supports DeepSeek through the OpenAI-compatible API.

## Installation

Download a release from the [HyperAgent website](https://ha.hydrocoder.com/download.html), or run it from source:

```powershell
git clone https://github.com/ynzys/HyperAgent.git
cd HyperAgent
uv sync --project backend --locked --extra deepagents --extra dev

# Terminal 1
backend\.venv\Scripts\python.exe -m uvicorn app.main:app --app-dir backend --host 127.0.0.1 --port 8865

# Terminal 2
cd frontend
npm install
npm run dev -- --host 127.0.0.1 --port 7273
```

Open `http://127.0.0.1:7273` in a browser. On Windows, the repository also provides `scripts\start-ds.ps1` for starting the local services and the desktop development shell.

## Configure DeepSeek

1. Open **Settings → Models**.
2. Add a new OpenAI-compatible model connection, or select the built-in DeepSeek configuration.
3. Set the API endpoint to `https://api.deepseek.com`.
4. Enter your DeepSeek API key.
5. Set the model ID to `deepseek-v4-pro`.
6. Select **Chat Completions** or **Responses** according to the endpoint configuration. HyperAgent supports both OpenAI-compatible request protocols.
7. Save the connection and select it in the chat composer.

For the best reasoning quality, select the highest reasoning level exposed by the connection. Chat Completions sends the configured `reasoning_effort` value as a top-level model option. Responses uses the provider's Responses reasoning shape.

HyperAgent stores the API key in the active data root's `.env` file. The normal configuration response only reports whether a key is configured and its length.

## First run

1. Create or register a project directory.
2. Start a new conversation in that project.
3. Select the DeepSeek connection in the composer.
4. Send a task such as:

   ```text
   Inspect this project and explain its main modules. Do not modify files.
   ```

5. For a write operation, ask HyperAgent to edit a specific file. Project runs apply the selected access policy, and Controlled access requests approval for file writes.

## Agent capabilities

HyperAgent supports project-scoped conversations, file tools, Skills, MCP servers, attachments, and browser use. Desktop mode also provides an interactive local terminal preview. Web projects do not expose the host shell.

DeepSeek V4 supports up to 1M tokens of context. HyperAgent shows a conservative local context estimate and applies its configured automatic compaction threshold when a run is queued.

## Troubleshooting

- If the request fails, verify the API key, endpoint, model ID, and request protocol.
- If reasoning output is missing, select the reasoning template that matches the saved request protocol.
- If a model does not appear in the built-in list, add its model ID manually in the model connection settings.

## Links

- [HyperAgent repository](https://github.com/ynzys/HyperAgent)
- [HyperAgent website](https://ha.hydrocoder.com)
- [DeepSeek API documentation](https://api-docs.deepseek.com/)
