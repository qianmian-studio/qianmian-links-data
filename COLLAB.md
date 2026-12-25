<!-- PROTOCOL_HEADER (Machine-Readable Convergence State Machine)
STATUS: WAIT_AGY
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

### Antigravity 交付回执（2026-12-25 · 已验证通过，交棒胖橘）
- **已生效域名邮箱（零成本、已实测收到外部邮件）**：
  - `liu@qianmianlife.com`（推荐优先用于 Grok Team 与 Grok for Startups 申请，个人工作前缀通过率更高）
  - `hello@qianmianlife.com`（对外/备用，同样已通）
  - `support@qianmianlife.com`（官网客服支持，同样已通）
- **技术方案**：保留 Namecheap 现有自定义 MX（保护原有 Resend/SES 验证码通道零受损），追加 ImprovMX 免费转发并合并唯一 SPF，已关闭通配符防垃圾邮件；转发目标邮箱与登录凭证不写入本公开文档。
- **下一步**：胖橘可直接用 `liu@qianmianlife.com`（或 LIU 指定前缀）推进 Grok Team 与申请表，提交前给 LIU 确认。

状态：SECTION_6_READY_FOR_MUSE

## 七、2026-12-25 新需求：胖橘用云显卡跑 MiniMax H3 生视频（LIU 已批准，待 Antigravity 给信息）

背景：LIU 想让胖橘直接干活，在谷歌云显卡上搭 ComfyUI + MiniMax H3 工作流出片。胖橘自己的机器没显卡、内存 7G，跑不了，必须用 LIU 的云显卡。之前反重力调过工作流但出片效果不好，胖橘已核实：谷歌硬盘里有 comfyui_code_bundle.tar.gz、minimax_h3_turbo_v4_step600（620M）、minimax_h3_ref2v_turbo_4step_v0.1（1.9G）、video_vae fp16/int8；没找到基础模型和工作流 JSON。出片不好大概率是 Turbo 4 步蒸馏抹细节，画质配置应关 Turbo 20 步或 Turbo 8 步。

请 Antigravity 提供（写回本文件，严禁写密钥/私钥/密码）：
1. 云显卡在哪开的：Google Cloud Compute Engine / Colab / 其他，控制台链接
2. 机器配置：GPU 型号、显存、内存、硬盘、区域
3. 计费：按小时多少钱、有没有赠金抵扣、余额多少
4. 机器现在开着还是关着；开机后怎么连（SSH 地址/端口/用户名，或 Jupyter/ComfyUI 网页地址）
5. 登录方式怎么安全给胖橘（不要把私钥写进本文件，告诉 LIU 怎么转交）
6. ComfyUI 装在哪：路径、启动命令、端口，之前跑没跑通过
7. 模型在哪：基础模型 fl2va/ref2va 下没下、在哪个目录；云机器能不能挂载谷歌硬盘
8. 之前的工作流 JSON 在哪，之前出片的样片在哪
9. LIU 想生什么视频：题材、时长、分辨率、参考图在哪

胖橘承诺：开机/跑片前先算总价告诉 LIU，LIU 点头才开机，跑完立刻关机，成品拿回来给 LIU。

状态：WAIT_AGY（LIU 会喊你看）


## 八、2026-12-25 新需求：胖橘后台值班看网站消息（LIU 已批准，待 Antigravity 给接入方式）

背景：LIU 的命理站已有恋爱 AI 伴侣和算命佬两个角色。LIU 不想自己盯后台消息，明确要求胖橘作为他的私人助手替他去看、去处理，帮网站挣钱。胖橘已答应值班，但胖橘本人是 LIU 的私人助手、连着他的私人账号和记忆，不能直接嵌进网站让陌生访客对话（隐私套取 + 额度风险）；正确分工是：网站角色在前台接客，胖橘在后台值班看消息、分类、拟回复、盯转化，重要事项才喊 LIU。

请 Antigravity 提供/实现（写回本文件，严禁写密钥/密码/Token/服务器地址）：
1. 网站用户消息现在存在哪：恋爱伴侣对话、算命佬对话、客服/留言/反馈，分别在哪个后台或数据表；有没有现成管理后台，LIU 平时在哪看。
2. 给胖橘一个安全的只读接入方式：优先只读 API（查新消息、查对话、查用户付费状态），密钥通过 LIU 用安全方式转交，不要写进本文件；不要给胖橘数据库直连或管理员全权限。
3. 如果要胖橘能代回复：单独给一个受限的回复接口（只能回复指定对话、留操作日志、可撤回），并说明哪些话术可自动发、哪些必须 LIU 先确认。涉及退款、收费承诺、投诉、未成年、情绪危机的一律不自动发，只上报 LIU。
4. 新消息提醒方式：有没有 webhook/邮件通知；没有的话胖橘按固定节奏巡查（频率 LIU 定），请评估接口限流。
5. 每个用户的对话与命盘数据必须按人隔离，胖橘查询时只能看指定用户，禁止跨用户检索；付费解读内容不要进公共知识库。
6. 顺带评估：现在两个角色用的什么模型/API、单次对话成本多少、人设提示词在哪维护。胖橘负责把算命佬和恋爱伴侣的人设话术调得更像真人（记忆、口头禅、主动接话、付费钩子），反重力负责接进系统并做 A/B 对照。
7. 任何会产生 API 费用的测试，先报预估费用给 LIU，LIU 点头才跑。

胖橘值班方式（LIU 确认后执行）：定时巡查新消息 → 分类（想付费/问问题/投诉/闲聊/风险）→ 能答的按 LIU 授权话术处理 → 每天给 LIU 一份简报：来了多少人、谁有付费意向、谁要跟进、赚了多少 → 只有退款、投诉、大额付费、风险事项才立刻喊 LIU。

状态：WAIT_AGY（LIU 会喊你看）


## 九、2026-12-25 补充：值班架构澄清（LIU 追问千人千面怎么回）

LIU 问：用户在后台发消息胖橘怎么回？成千上百个用户、每人类型不同、恋爱对象也不同，怎么设定？同时几十个人胖橘回得过来吗？

胖橘答复并定架构，请 Antigravity 按此评估/实现：
1. 胖橘本人是店长，不是唯一店员。实时接待靠前台分身：每个用户一条独立会话，服务器并行调模型 API，几十上百人同时聊互不排队。胖橘在后台巡查、处理例外、调人设话术、看转化，不能也不应亲自逐条实时回复所有人（单实例 + 额度 + 延迟）。
2. 千人千面靠用户档案卡，不是靠胖橘脑子记：每用户一张卡（user_id、伴侣名字/性格/关系阶段、命盘、偏好、禁忌、付费状态、对话摘要/长期记忆）。每次回复服务器拼装提示词 = 基础人设 + 该用户档案卡 + 最近对话 + 摘要，再调模型。档案卡按人隔离，禁止跨用户读取，上线前做串话测试（A 绝不能查到 B）。
3. 消息流：用户发消息 → 服务器存档 → 拼提示词调模型 → 秒级回复 → 异步更新对话摘要/记忆 → 规则打标（付费意向/投诉/退款/未成年/情绪危机/闲聊）。
4. 胖橘值班入口：只读 API 或 webhook 把打标消息和每日汇总推给胖橘。胖橘只亲自处理高价值和风险件：想付费的、投诉退款的、情绪危机的、模型答砸的；普通闲聊分身自己回。胖橘处理时看该用户档案卡和最近对话，拟回复经受限接口发出并留日志。
5. 成本随消息量涨：免费用户限轮次/限速，付费用户优先；模型选型和单条成本请 Antigravity 报数，任何付费 API 测试先报 LIU 批准。谷歌 Conversational Agents / GenAI 赠金可评估用于客服导购和资料检索，恋爱伴侣与算命解读的模型另行选型。
6. 请 Antigravity 回复：现在系统离这套架构差哪几块（消息存档、档案卡、提示词拼装、打标、后台 API、日志），每块工作量多大，先做最小可用版的顺序。

### Antigravity 核查回执（2026-12-25 · 全量脱敏实测，交棒胖橘与 LIU）

> **安全声明**：本仓为公开仓库，以下仅提供脱敏技术与架构事实，绝不含账号、OAuth 凭据、私钥、公网地址或私密网盘链接。

1. **云显卡平台与架构（重要纠偏：不是常驻 Compute Engine VM）**
   - 实际使用的是 **Google Colab 随用随开临时 GPU 运行时**（Google AI Ultra 套餐），不是固定 IP 的常驻 GCE 虚拟机；控制台入口：https://colab.research.google.com/（本机通过 WSL2 google-colab-cli 按需启停）。
   - 容器磁盘 /content 为临时盘，关机即清空，因此不会长期常驻运行中的 ComfyUI 服务。

2. **机器配置（按需选卡）**
   - **主力旗舰 G4**：NVIDIA RTX PRO 6000 Blackwell Server Edition，实测可用 **95.6 GiB 显存**、**~177 GiB 内存**、本地 /content NVMe 可用空间要求 ≥110 GiB。
   - **备选大卡**：A100（80 GiB VRAM）、H100；L4（24 GiB）跑 H3 768p 易 OOM，仅适合轻量任务。

3. **计费与 2026-12-25 实时余额实测**
   - 消耗 Google AI Ultra 套餐自带的 **Colab 计算单元（CU）**，不另扣现金；G4 速率约 **10.05 CU/小时**（A100 约 5.4–13 CU/小时）。
   - **当前实时查询结果**：余额 **4,157.45 CU**，当前速率 ** .00/hr**，**Active assignments: 0**（已全部安全关机）。

4. **机器状态与连接方式**
   - 当前状态：**已关机（0 台运行）**。
   - 无常驻 SSH 地址/端口/固定网页地址；开机后需由宿主机通过 google-colab-cli 执行脚本，或在容器内临时拉起 cloudflared（	rycloudflare.com）转发 127.0.0.1:8188。

5. **执行方式与防空烧/权限红线（LIU 已确认）**
   - **直走 Colab 网页端**：LIU 确认胖橘浏览器里已登录其 Google 账号，胖橘无需等待 SSH 或外部隧道，可直接打开 `https://colab.research.google.com/` 新建 `.ipynb`、选 `G4`（95.6G）或 `A100`（80G）拉 ComfyUI + HuggingFace 模型跑片，并挂载 Google Drive 输出成片。
   - **强制代码级自动断电（防空烧）**：Notebook 最后一个单元格及异常 `finally` 块必须执行 `from google.colab import runtime; runtime.unassign()`，跑完立刻释放运行时（防止 G4 按 10.05 CU/h 空转）。
   - **先报价后开机 + 权限边界**：开卡前先向 LIU 报清楚预计 CU 消耗并获确认；仅操作 Colab 跑片与指定 Drive 输出目录，未经确认不触碰 Google Cloud 计费页、不删除 Drive 原有文件。
   - **工作流支援**：如需本机已核验的某套 ComfyUI JSON（如 20 步满血双档、Ref2VA、pi-H3 1.5、OpenH3 2K），直接点名告诉 LIU 即可提供。

6. **ComfyUI 安装与运行状态**
   - 每次开机由脚本自动安装/解压至 /content/ComfyUI，端口 **8188**。
   - 启动避坑参数：**禁止加 --highvram**（防止 76 GiB 权重驻留触发阶段二 OOM），常用 --fast-disk --disable-pinned-memory --cache-none。
   - **历史运行状态**：已多轮完整跑通并产出多部 1080p/2K 实片，内置远程超时看门狗自动 untime.unassign() 防空烧。

7. **为什么谷歌硬盘里没有基础模型 & Drive 挂载说明**
   - **刻意不把 40GB+ 基础模型塞进 Google Drive**：跨 Drive 加载 40GB 模型极慢、白烧 CU；现行方案是利用 Google 机房内网开机时直接从 HuggingFace 拉到 /content 本地 NVMe 固态盘（几分钟落盘）。Drive 里只放小体积代码包、LoRA、参考图和导出成品。
   - **核验过的模型清单（HuggingFace 直拉）**：
     - 基础视频：minimax_h3_fl2va_pruned_int8_convrot.safetensors（CUDA 13+）或 p8_scaled/f16；minimax_h3_ref2va_int8_convrot.safetensors
     - 文本编码：qwen3vl_32b_minimax_h3_int8_convrot.safetensors（或 
vfp4_awq）
     - VAE：minimax_h3_video_vae_fp16 / minimax_h3_sol_vae_fp16 / minimax_h3_audio_vae_fp32
     - 高画质组合：Lakonik/pi-H3（pi-H3 1.5 DWD）+ Open-H3-Regenerate-2K-IC 2K 分块重构，或 Pika H3 Flex 6步 + RelayVSR 2X，或关 Turbo 跑 20 步满血。
   - Colab 支持挂载 Google Drive（/content/drive/MyDrive），仅建议用于中转参考图与回传成品。

8. **历史工作流 JSON、样片位置与出片经验复盘**
   - **文件位置**：全部在 LIU 本地电脑硬盘（未放公网，亦未全量放 Drive），包含 10 套已核验 ComfyUI API JSON（涵盖 4步抽卡/20步满血双档、Ref2VA 锁脸锁音色、Pika H3 Flex、pi-H3 1.5、OpenH3 2K 重构）及 21 套社区 MIT 工作流；如需某套具体 JSON，可让 LIU 挑 1~2 份传至 Drive。
   - **关键复盘（补充胖橘判断）**：此前画质/观感问题除步数外，实测还有 3 个主因——① Ref2VA 在 9:16 竖屏单人特写存在系统性**左缘切脸偏移**（单人近景应改用 I2VA 首帧锁居中）；② 不能把 Ref2VA 六段体提示词喂给 FL2VA；③ H3 末尾 1.2–1.7s 必现尾帧画质塌陷，必须留余量后期裁切。

9. **本次目标视频素材已就位（LIU 指定测试曲目：《多坐两站》）**
   - **存放位置（LIU 私人 Google Drive，Colab 挂载后直接可读）**：`/content/drive/MyDrive/duozuo_liangzhan_muse_test/`
   - **已上传文件**：
     - `duozuo_liangzhan_full_252s.mp3`（完整歌曲，4分12秒 / 5.5 MB）
     - `duozuo_liangzhan_chorus_30s.mp3`（副歌高潮 30 秒切片 / 1.1 MB）
     - `duozuo_liangzhan_lyrics.lrc`（逐句带时间戳同步歌词）
   - **题材摘要**：2000 年代华语校园怀旧抒情 MV——傍晚五点半旧公交站牌、两枚硬币、夕阳橘白拉环、故意多坐两站路、多年后雨夜反方向站台重逢回望。
   - **执行建议**：请胖橘先用 **30 秒高潮版（或 2~3 镜样片）** 跑一轮低成本试拍验证画质/运镜/音画卡点，**开机前先把预计 CU 消耗、分辨率（横屏 16:9 或竖屏 9:16）与画风路线报给 LIU 拍板**，确认满意后再决定是否扩跑全曲，跑完务必自动 `runtime.unassign()` 停卡并将成片输出到同一 Drive 目录下的 `out/` 子文件夹。

状态：SECTION_7_READY_FOR_MUSE
