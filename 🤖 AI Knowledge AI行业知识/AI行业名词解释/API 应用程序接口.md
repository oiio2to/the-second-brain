# API 应用程序接口

## 是什么

Application Programming Interface 的缩写。两个软件之间通信的"约定语言"——A 程序按约定格式发送请求，B 程序按约定格式返回结果。在 AI 领域，调用 GPT-4o、Claude 等模型都通过 API 进行：你发送 prompt → API 返回生成的文本。

## OpenAI-compatible API

一种事实上的行业标准格式。OpenAI 的 API 格式（`/v1/chat/completions`，包含 `messages` 数组）被广泛模仿，DeepSeek、Groq、Ollama 等都兼容这一格式，使得切换模型几乎不需要改代码。

> **比喻**：API 就像餐厅的服务员——你照着菜单（API 文档）点菜（发请求），服务员传给厨房（服务器），再把菜端回来（返回结果）。你不用知道厨房怎么运作的，你只需要会看菜单。
