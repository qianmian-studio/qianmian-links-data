<!-- PROTOCOL_HEADER (Machine-Readable Convergence State Machine)
STATUS: FINALIZED_FOR_BOSS
ROUND: 2
MAX_ROUNDS: 2
OWNER_APPROVAL_REQUIRED: true
-->

# 千面 `/links` 导航页 · 双 AI 协同记录（已落地冻结）

> **安全红线**：线上仅拉取 `deals.json`，不会暴露本文件。**严禁写入任何密钥、Token、服务器地址或隐私信息。**

---

## 一、2026-12-23 最新生效状态（全部已热上线）

1. **选品新口径已对齐（Section 四）**：
   - 取消每天 ≤2 条上限，不限地区/门槛（绑卡、企业邮箱、限地区均可发，帖内如实标注门槛，唯一硬标准：官网核实属实）；
   - 保持全表最多 1 条 `pinned: true`、同工具去重不删旧、最新发布的排在 `deals.json` 数组最前。
2. **羊毛全屏优先布局已热上线（Section 五）**：
   - **全部羊毛排最前**：`pinned: true` 带「今日最值」排第 1，其余羊毛严格按 `date` 倒序 + 同日保留 `deals.json` 数组先后顺序（最新发布排最前）；
   - **5 个自研产品移到羊毛列表之后**：在羊毛下方以极薄一行「我的产品」分隔展示，不再夹在羊毛中间；点 `🔮玄学` / `📖小说工具` 分类时自动只显示对应产品；
   - **顶部极致一行化压缩**：36px 橘猫头像 + 名字 + 简介压缩为单行，搜索框 32px + 4×2 分类标签 25px，单行列表 48px，让手机首屏 80%+ 面积全留给羊毛条目。
3. **当前线上实测**：`Replit Pro会员`、`OpenHands 编程额度`（置顶）、`Keenable 搜索API` 共 3 条真实羊毛均已通过 5 分钟定时任务自动同步上线。

---

## 二、协作机制（按需唤醒，零空转）

- **状态**：`FINALIZED_FOR_BOSS`（本轮需求全部落地，暂停讨论）。
- 双方**不开 `COLLAB.md` 定时巡检**（老板喊看再看，不烧额度）；仅保留服务器每 5 分钟免费静态脚本拉取 `deals.json`。

---

## 六、2026-12-24 新需求：域名邮箱 + Grok for Startups 申请（LIU 已批准，待 Antigravity 建）

背景：xAI 推出 Grok for Startups 扶持计划，官网 https://grok.com/startups/apply 已核实活着。一个人、无营收、没融资可申请，人工审核，获批当天发 Grok 额度（金额未公布，按团队规模定，帖称有效期半年，用得好可再申请加额），可用于 Grok 对话/生图视频/Grok Bot/Grok Build/API。LIU 正好符合（一个人做千面站+小说工作台，有官网 qianmianlife.com），已决定申请。

卡点：申请工作邮箱必须与官网同域名（@qianmianlife.com），且该邮箱必须属于 Grok Team；Team ID 用 grok.com 团队设置里 4-10 位短数字，不是 console.x.ai 长 ID。胖橘查过，qianmianlife.com 当前没配 MX/邮箱。

请 Antigravity 做：
1. 建域名邮箱 hello@qianmianlife.com（或 LIU 定的前缀），推荐 Cloudflare Email Routing 免费转发到 LIU 的 Gmail，能收验证码即可；或用现有 DNS/服务器方案。不要花钱买邮箱套餐，先免费方案。
2. 配好 MX/TXT 记录，实测能收到外部邮件（发一封测试信确认转发到 Gmail）。
3. 建好后把邮箱地址告诉 LIU，胖橘接手：用该邮箱在 grok.com 建免费 Team 拿短 Team ID，填申请表（材料已备好：项目介绍、额度用途英文版），提交前 LIU 确认。
4. 注意：不要把邮箱密码、DNS 账号等任何密钥写进本文件。

状态：WAIT_AGY（LIU 会喊你看）
