# XFINDLY · 海外采购商联系人和交易分析

用公司名称或官网域名查询采购关键人、邮箱和电话，分析进出口交易，并生成中文 HTML 背调报告。

## 安装和调用 XFINDLY 技能

**[下载独立技能 ZIP](https://github.com/861622340/xfindly-mcp-skills/raw/refs/heads/main/downloads/xfindly-company-research-v1.2.10.zip)** · [查看技能原文](skills/xfindly-company-research/SKILL.md) · [打开单文件对话版](downloads/XFINDLY-chat.md) · [下载报告 Logo](skills/xfindly-company-research/templates/logo.png)

完整包包含 SKILL.md、五份参考文档和报告 Logo。技能负责组织背调流程和报告，实时数据需要另行授权下方的 XFINDLY MCP。只分析已有资料时可以跳过连接步骤。

| 平台 | 如何使用技能 |
| --- | --- |
| ChatGPT | 打开 **Plugins → Skills → Add → Upload from your computer**，按选择器支持的格式上传独立技能包。如果要求文件夹，先解压并选择整个 `xfindly-company-research`。扫描通过后确认出现在 Installed，再开新对话点名调用。没有 Skills 入口或格式不兼容时用下方对话版。[官方说明](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) |
| Meta Muse | 在 [Muse](https://muse.ai/) 新对话中附上单文件对话版，或复制其全文，再发送下方示例。这里按当前会话使用，未确认支持永久导入 ZIP。 |
| Grok 网页版 | 在 [Grok](https://grok.com/) 新对话中附上单文件对话版，再发送下方示例。若无法添加 Markdown 文件，可粘贴全文。 |
| Grok Build | 解压独立包，将整个技能目录放到项目的 `.cursor/skills/`，确认存在 `.cursor/skills/xfindly-company-research/SKILL.md`。在 Agent 中输入 `/xfindly-company-research` 并补充任务。请在当前环境确认 MCP 可用。[官方说明](https://grok.com/help/customization/skills) |
| WorkBuddy | 使用下方 WorkBuddy 步骤，导入解压后的完整技能目录。 |

**对话版用法**　打开上面的单文件对话版，在 GitHub 文件页下载原文件。它已合并五份参考文档，按需另附 logo.png。新对话若未保留文件，请重新附上。各平台导入和授权尚未逐一实测。

**先验证技能**　发送下面这段话，检查输出是否包含企业解读、工商数据、联系人数据、海关数据和参展情况。此测试仅检查报告结构。

> 请使用 XFINDLY 技能 xfindly-company-research 或本次附上的 XFINDLY-chat.md，只列出完整报告的五个一级标题，不调用外部工具，不查询客户数据。

**正式背调示例**

> 按 XFINDLY 技能调查 novobp.com，先核对企业主体，再整理采购关键人和近一年进出口情况，生成中文 HTML 背调报告。未连接的数据请标明缺失，付费或写入前先征得我的确认。

## 在 Muse、ChatGPT 或 Grok 中连接 XFINDLY

三个平台使用同一个远程 MCP 服务。连接后可调用账户获准使用的工具。WorkBuddy 技能包中的报告模板和分析规则不会随连接自动安装。

| 设置项 | 填写内容 |
| --- | --- |
| 名称 | XFINDLY |
| Server URL | `https://api.51wheatsearch.com/v3/mcp/xfindly` |
| 传输方式 | Streamable HTTP |
| 登录方式 | OAuth，按提示登录 XFINDLY 并核对授权范围 |

请复制完整地址，保留末尾的 `/xfindly`。不要把密码或令牌粘贴到聊天框。以下为配置指引，尚未在三个平台逐一完成 XFINDLY 授权实测。

### Meta Muse

1. 在 [Muse](https://muse.ai/) 新建对话，复制下方整段文字。如果设置中有 **Connectors → Add custom connector**，也可以手动填写上表。
2. 核对 Muse 显示的服务地址，点击登录按钮并授权。返回对话后，用下方的连接检查提示词测试。

> Create a custom connector. Name: XFINDLY. Transport: Streamable HTTP. URL: https://api.51wheatsearch.com/v3/mcp/xfindly. Sign-in: OAuth.

如果只收到文字回复，没有连接卡片，请检查当前地区和账号是否开放自定义连接器。请使用 Muse 网页或应用，WhatsApp 中的对话不适用。

### ChatGPT 网页版

1. 打开 [Plugins](https://chatgpt.com/plugins)，点击 **＋ → Add custom MCP server**。如果界面显示 Apps，可从 **Settings → Apps → Create** 进入。
2. 名称填 XFINDLY，在 **Connection** 中填写上表的 HTTPS 地址，选择 OAuth。阅读风险提示，确认信任该服务后创建并完成登录。
3. 新建对话，从工具或插件菜单选择 XFINDLY，再发送检查提示词。若没有创建入口，请确认套餐和工作区权限。Business 工作区需管理员或所有者创建，Enterprise/Edu 可由获授权成员创建。

### Grok 网页版

1. 打开 [Grok Connectors](https://grok.com/connectors)，选择 **New Connector → Custom**。部分界面的入口是 **Settings → Connect Apps → Add a custom connector**。
2. 填写名称和 Server URL，Headers 留空，点击 **Add MCP** 或添加按钮。按提示完成 OAuth 登录。
3. 回到对话，确认 XFINDLY 已启用，再发送检查提示词。如果没有授权窗口，请返回连接器列表查看连接状态。

### 检查连接并开始查询

先检查工具列表，不查询客户数据。

> 请列出当前可用的 XFINDLY 工具及用途，不调用业务工具，不消耗查询额度。如果看不到工具，请明确说明，不要模拟结果。

确认工具可见后，可把下面的域名换成目标公司官网。工具可见仅说明平台已发现服务，实际查询还取决于授权和额度。

> 使用 XFINDLY 核对 novobp.com 对应的公司，整理采购关键人、公开的商务联系方式和近 12 个月主要进口产品。标明统计期间和缺失项。任何付费查询前先说明费用并等我确认，不要加入线索池。

参考资料：[OpenAI 自定义 MCP 说明](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) · [Krisp 的 Muse 与 Grok 接入示例](https://help.krisp.ai/hc/en-us/articles/25396920405148-Krisp-MCP) · [Simplify 的 Grok 界面示例](https://help.simplify.jobs/articles/8107058-use-simplify-in-claude-chatgpt-codex-grok-and-gemini-mcp)

## 在 WorkBuddy 中使用

1. 使用 WorkBuddy 4.24.0 或更高版本。导入 [连接器 v1.0.4](connector/)，或将 [mcp.json](connector/mcp.json) 中的 `xfindly-leads` 条目合并到现有的 `mcpServers` 配置中。
2. 按客户端提示完成 OAuth 授权。仓库仅包含远程服务配置和技能文件。数据访问权限及费用取决于你的 XFINDLY 账户。
3. 导入完整的 [xfindly-company-research v1.2.10](skills/xfindly-company-research/) 文件夹，保留 references 和 templates。
4. 试着输入「请调查 novobp.com 的采购关键人和主要进口产品，生成中文 HTML 报告。涉及付费查询时先询问我。」

请勿在公开 Issue 中上传授权令牌、客户名单或未脱敏的报告。

## English

Use XFINDLY to research overseas buyers, identify purchasing contacts and analyze trade activity. Configure the [MCP connector](connector/mcp.json) in WorkBuddy 4.24.0 or later, authorize via OAuth and import the complete [skill folder](skills/xfindly-company-research/). Data access and charges depend on your account.

> Research novobp.com and summarize its purchasing contacts and import activity. Ask before using paid queries.
