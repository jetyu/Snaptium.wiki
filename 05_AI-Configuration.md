# AI Configuration | AI 配置说明

本页面介绍如何在 NoteWizard 中配置与使用 AI 写作辅助功能，包括支持的服务商、配置方式以及数据安全说明。  

This page explains how to configure and use the AI writing assistant in NoteWizard, including supported providers, setup steps, and data security considerations.

---

## Overview | 功能概览

NoteWizard 提供 **可选的 AI 写作辅助功能**，用于帮助用户进行内容润色、总结、续写与改写。  

AI 功能 **默认关闭**，仅在用户主动配置并开启后才会生效。  

NoteWizard provides an **optional AI writing assistant** to help with content polishing, summarization, continuation, and rewriting.  

AI features are **disabled by default** and are only activated through explicit user configuration.

---

## Supported Providers | 支持的服务商

NoteWizard 支持多种主流 AI 服务商，包括但不限于：  

- OpenAI 
- Grok
- Gemini
- DeepSeek  
- 阿里通义（Qwen）  
- 兼容 OpenAI API 协议的第三方服务（例如：OpenRouter、PoloAI、阿里百炼、硅基流动等）

NoteWizard supports multiple AI providers, including but not limited to:  

- OpenAI 
- Grok
- Gemini
- DeepSeek 
- Alibaba Qwen  
- Third-party services compatible with the OpenAI API specification（Example：OpenRouter、PoloAI、Alibaba Bailian、SiliconFlow and etc.）

---

## Configuration Steps | 配置步骤

### 1. Open AI Settings | 打开 AI 配置面板

- 使用快捷键：`Ctrl + Shift + P`  
- 或通过菜单：**首选项 → AI 配置**  

Open the AI settings via:  

- Shortcut: `Ctrl + Shift + P`  
- Or menu: **Preferences → AI Configuration**

---

### 2. Configure AI Service | 配置AI服务

- 配置你要使用的**AI Model,  API Key 和 API Endpoint** 
- API Key 会以 **加密形式存储在本地**  
- NoteWizard 不会上传、同步或共享你的密钥  

Configure **AI Model, API Key, API Endpoint**  ,   
API keys are stored **encrypted locally** and are never uploaded, synced, or shared by NoteWizard.  

**常见模型如下所示：**  
**Common models are shown below：**

| AI Model（模型） | API Key（密钥） | API Endpoint（接口地址） |
|------------------|-----------------|--------------------------|
| `gpt-5` | `<your-api-key>` | `https://api.openai.com/v1/chat/completions` |
| `gpt-5-mini` | `<your-api-key>` | `https://api.openai.com/v1/chat/completions` |
| `gemini-3-pro` | `<your-api-key>` | `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-pro:generateContent` |
| `gemini-3-flash` | `<your-api-key>` | `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash:generateContent` |
| `deepseek-chat` | `<your-api-key>` | `https://api.deepseek.com/chat/completions` |
| `qwen-plus` | `<your-api-key>` | `https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions` |
| `qwen/qwen3-4b:free (openrouter)` | `<your-api-key>` | `https://openrouter.ai/api/v1/chat/completions` |
| `openai-compatible-model` | `<your-api-key>` | `https://{openai-provider-domain}/v1/chat/completions` |



---

### 3. Advanced Settings | 高级配置

你可以根据需要配置以下高级选项：  

- **自定义系统提示词**  
  用于约束 AI 的行为、语气与输出风格  

Optional advanced settings include:  

- **Custom System Prompt**  
  Used to control AI behavior, tone, and output style  

---

### 4. Test Connection | 网络连通性测试

- **测试连接状态**  
 你可以通过【测试连接】按钮用于测试是否配置AI服务成功！

- **Test Connection Status**  
 Used the 【Test Connection】 button to test whether the AI ​​service is configured successfully！

---

## How AI Works | AI 如何工作

- AI 功能 **不会自动扫描或上传你的笔记**  
- 仅在你 **主动触发 AI 操作** 时，输入的文本才会被发送给 AI 服务  
- 若未输入文本，仅发送当前操作所需的最小上下文内容  

AI behavior summary:  

- Notes are **never scanned automatically**  
- Only **user-triggered and input text** is sent to the AI service  
- When no text is input, only minimal contextual content is transmitted  

---

## Privacy & Security | 隐私与安全

- NoteWizard 不会将你的笔记或AI生成内容上传至自身服务器  
- API Key 仅保存在本地设备  
- 所有 AI 请求均直接从你的设备发送至所选服务商  

Important notes:  

- NoteWizard does not upload notes or AI-generated content to its own servers  
- API keys are stored locally only  
- All AI requests are sent directly from your device to the selected provider  

⚠️ 注意：AI 服务商的数据使用与隐私策略请以其官方说明为准。  

⚠️ Note: Data usage and privacy policies are governed by the selected AI provider.

---

## Enable / Disable AI | 启用与关闭

- AI 功能可随时在 **首选项** 中启用或关闭  
- 关闭后，NoteWizard 将不会发送任何 AI 请求  
- 启用或关闭 AI 不会影响已有笔记内容  

AI features can be enabled or disabled at any time in Preferences.  

When disabled, no AI-related network requests will be made, and existing notes remain unaffected.
