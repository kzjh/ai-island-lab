AI 小岛 · 双轨 CTA 预约落地页 + n8n 工作流（最小可行版）
=================================================

一、你将得到
----------------
1) `ai_island_dual_cta_landing.html` —— 可直接部署的落地页：
   - 顶部双按钮：预约体检（表单）/ 加微信（二维码+复制）
   - 埋点事件：page_view / form_start / form_submit / form_submit_ack / wx_qr_show / wx_copy / wx_open
   - 离线队列：断网自动缓存，恢复后自动补发
   - 品牌色：rgb(27,98,139)（已适配深色模式）

2) `n8n_dual_cta_workflow.json` —— n8n 工作流：
   - Webhook → Normalize → Switch(事件) → Notion(写库) → Email(提醒) → Respond
   - 你可按需启用/禁用邮件提醒与 Notion 写入

二、如何上线（10 分钟）
------------------------
A) 落地页
   1. 打开 `ai_island_dual_cta_landing.html`，替换以下占位：
      - `N8N_WEBHOOK_URL`：https://YOUR-N8N-DOMAIN/webhook/aiisland/leads
      - 微信号：`aisland_wechat`
      - 二维码地址：`https://via.placeholder.com/280x280.png?text=WeChat+QR`
   2. 部署任一静态托管：Vercel / GitHub Pages / Netlify（任选其一）。
   3. 公众号文章「阅读原文」链接指向该落地页。

B) n8n
   1. 在 n8n 右上角「Import from File」导入 `n8n_dual_cta_workflow.json`。
   2. 创建凭据：
      - Notion：名称 `ai_island_notion`（或把节点换成 HTTP Request 自己写 API）。
      - SMTP：名称 `ai_island_smtp`（可先禁用 Email 节点）。
   3. 在 Notion 建一个数据库（表）并创建如下属性（大小写需一致）：
      - **Name**(title), **Event**(rich_text), **Company**(rich_text), **WeChat**(rich_text),
        **Phone**(rich_text), **Email**(rich_text), **Budget**(rich_text),
        **Line**(rich_text), **Pain**(rich_text), **Goal**(rich_text),
        **PageURL**(url), **Referrer**(rich_text), **UTM**(rich_text),
        **ArticleID**(rich_text), **Timestamp**(date), **Raw**(rich_text)
      - 把数据库 ID 粘到 Notion 节点的 `databaseId`。
   4. 激活工作流（`Active` 开启）。

三、如何自测
-------------
1) 浏览器打开落地页，打开控制台（Network），点击「预约体检」并提交。
2) n8n 执行日志应显示 1 次运行；Notion 表新增一行；邮箱收到提醒。
3) 用命令行测试：
   curl -X POST "https://YOUR-N8N-DOMAIN/webhook/aiisland/leads" -H "Content-Type: application/json" -d '{"event_type":"form_submit","name":"测试","company":"AI 小岛","wechat":"aisland_wechat","line":"采集→清洗→推送","pain":"网络不稳","goal":"万级吞吐","article_id":"oa-structure-20251030"}'

四、可选增强
-------------
- 加一个「Feishu 群机器人」HTTP 节点：把关键信息推送到群里。
- 增加一个「wx_only」标签：凡只加微信未填表的接入，24 小时后自动跟进一次。
- 表单字段可加“上传拓扑图/截图”（需改成上传服务后端）。

五、常见故障
-------------
- **Notion 写入失败**：属性名不一致；或数据库 ID/Token 未配置；或 Notion 节点权限不足。
- **CORS**：若自建域名限制，可把落地页托管在与 n8n 同域，或在 n8n 前置反代统一域名。
- **微信内打不开外链**：正文内主推「阅读原文」，文中保留微信兜底二维码。

祝跑顺！—— AI 小岛