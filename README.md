# XFINDLY · 海外采购商联系人和交易分析

用公司名称或官网域名查询采购关键人、邮箱和电话，分析进出口交易，并生成中文 HTML 背调报告。

## 在 WorkBuddy 中使用

1. 使用 WorkBuddy 4.24.0 或更高版本。导入 [连接器 v1.0.4](connector/)，或将 [mcp.json](connector/mcp.json) 中的 `xfindly-leads` 条目合并到现有的 `mcpServers` 配置中。
2. 按客户端提示完成 OAuth 授权。仓库仅包含远程服务配置和技能文件。数据访问权限及费用取决于你的 XFINDLY 账户。
3. 导入完整的 [xfindly-company-research v1.2.10](skills/xfindly-company-research/) 文件夹，保留 references 和 templates。
4. 试着输入「请调查 novobp.com 的采购关键人和主要进口产品，生成中文 HTML 报告。涉及付费查询时先询问我。」

请勿在公开 Issue 中上传授权令牌、客户名单或未脱敏的报告。

## English

Use XFINDLY to research overseas buyers, identify purchasing contacts and analyze trade activity. Configure the [MCP connector](connector/mcp.json) in WorkBuddy 4.24.0 or later, authorize via OAuth and import the complete [skill folder](skills/xfindly-company-research/). Data access and charges depend on your account.

> Research novobp.com and summarize its purchasing contacts and import activity. Ask before using paid queries.
