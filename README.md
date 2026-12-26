# 精选 AI Skills 专属合集

> Agent Skills 是"装上就能用的 AI 能力包"：文案、视频、营销、去 AI 味，一行命令装好，AI 直接按里面的方法干活。
> 这个库只收**真实可用、有 SKILL.md 干货**的 skills，每条都提炼到"不点源链接也能拿走 80%"，并给出一行安装命令——**帮你便捷用上，是这个库唯一的价值**。
>
> A curated collection of genuinely usable AI agent skills: video production, copywriting, marketing growth, de-AI and prompt craft. Each entry is distilled so you get 80% of the value without leaving this page, with a one-line install command.

## 目录

- [先读（S 级）](#先读s-级)
- [视频生产](#视频生产)
- [文案钩子](#文案钩子)
- [营销增长](#营销增长)
- [去 AI 味](#去-ai-味)
- [提示词](#提示词)

---

## 先读（S 级）

> 电商视觉是离钱最近的 skill，先看这一个。

### ecommerce-visual-copywriting-skill
- **一句话**：把商品资料变成"设计师 / 生图模型能直接开工"的电商视觉全案：转化策略、主图/详情页分镜、图内文案、生图 Prompt、证据与合规审查一条龙——适合做电商、带货、给商家做视觉的人。
- **核心用法**：
  1. 先路由任务、收最小输入：产品是什么、卖哪（淘宝 / Amazon / TikTok Shop…）、卖给谁、核心卖点和证据；不影响定位的信息直接假设并标注，最多追问 3 个关键问题
  2. 建证据账本：所有数据/资质/功效宣称先登记来源——包装写明的才叫"已确认"，缺证据的降级为中性表达或占位符，绝不编造销量、证书、功效
  3. 定成交驱动力：从视觉质感 / 痛点效率 / 理性参数 / 信任证据 / 情绪身份里选 1 主 +1 辅，把卖点做成 Feature→Advantage→Benefit→Evidence，只留 Top 3 购买理由
  4. 锁 Campaign Style Lock：产品身份（包装/Logo/颜色/结构不变项）、构图、色彩、光影、字体、背景先锁定，再画 Storyboard（主图角色：KV/利益/证据/对比/场景/规格；详情页顺序：承接首屏 → 利益 → 机制 → 场景 → 证据 → 对比 → FAQ）
  5. 输出执行稿 + 过五维质量门：每张图给视觉任务、画面描述、图内文案、设计说明、生图 Prompt、Negative Prompt、证据备注；证据合规/转化逻辑/视觉层级/一致性/可执行性任一 Fail 就返修
- **安装**：`npx skills add feichanggege/ecommerce-visual-copywriting-skill`（README 官方安装方式）
- **怎么用它搞钱**：接电商视觉策划单：商家给产品资料，你交付"分镜 + 文案 + 生图 Prompt"全套，设计师或 AI 直接出图；跨境卖家做 Amazon / TikTok Shop 本地化 Listing，一套流程多国复用。
- **来源**：[feichanggege/ecommerce-visual-copywriting-skill](https://github.com/feichanggege/ecommerce-visual-copywriting-skill) · ⭐1943

---

## 视频生产

> 用 skill 把视频生成变成可重复的工程：Vidu 文生视频 / 对口型 / 拼片、mediagen 多模型统一 CLI、HeyGen 照片转数字人、Anthropic 官方的视觉设计与生成艺术。

### ESRHENG/ai-ugc-realism-skill（AI UGC 真实感：六条真实感规则把广告感打回手机随手拍）
- **一句话**：生成以假乱真的手机 UGC 风格 AI 视频（拆箱、产品展示、日常瞬间）的可复用 skill：核心不是求模型拍得美，而是求它拍一段普通人在房间里随手录的不完美日常；适合带货与 UGC 广告素材制作。
- **核心用法**：
  1. 先认清假的原因：人物、光线、背景全都太完美，提示词里写「iPhone 拍、自然光」救不回来
  2. 用六条真实感规则+人物设定表（普通、带磨损感、可信的人）+产品参考图工作流锁住真实感
  3. 十段式提示词骨架填空生成，模型无关：Kling、Seedance、Veo、Runway 等支持参考图与原生音频的都能用
  4. 付费生成前先核对供应商字段映射（比例/分辨率/时长/音频/参考图），别拿错参数烧钱
- **安装**：`git clone https://github.com/ESRHENG/ai-ugc-realism-skill.git ~/.claude/skills/ai-ugc-realism`
- **怎么用它搞钱**：接品牌 UGC 广告素材单：不用约真人拍摄，拆箱/测评感素材批量出；自己带货号用随手拍感素材测品，广告感越低越像真实种草
- **来源**：[ESRHENG/ai-ugc-realism-skill](https://github.com/ESRHENG/ai-ugc-realism-skill) · ⭐89（SKILL.md 10.8KB 已核验；MIT；2026-12-24 推送；GitHub `ai ugc skill` 关键词命中）

### hi-nikola/hand-drawn-explainer-video-nikola（中文手绘讲解：逐笔落墨与程序动画两条路线不许混冒）
- **一句话**：把中文主题、文稿或 SRT 做成「讲一部分、画一部分」的手绘知识讲解视频，交付真实 MP4+字幕+时间轴+可编辑工程；适合知识号、课程与人物故事讲解。
- **核心用法**：
  1. 先选路线：要「画面被逐笔画出来」走逐笔故事动画，要流程卡片/关系图/精确文字走 HTML/SVG/GSAP 程序动画，两条不许互相冒充
  2. 逐笔路线可组合单场景/多幕/左右双语义岛结构与 Q 版人物、小黑等手绘风格
  3. 交付分三档：只要提示词（零本地依赖）、10–15 秒样片先验人物笔迹字幕节奏、完整视频先内部验证代表镜头再跑全片
  4. 配音默认火山引擎音色需自有授权账号或复用已有音轨；完整 MP4 需 FFmpeg，程序动画需 Node+浏览器+HyperFrames
- **安装**：`git clone https://github.com/hi-nikola/hand-drawn-explainer-video-nikola.git ~/.codex/skills/hand-drawn-explainer-video-nikola`
- **怎么用它搞钱**：接知识博主/课程手绘讲解单：文稿进、成片出，按条或按分钟收费；自己知识号用逐笔落墨做差异化完播
- **来源**：[hi-nikola/hand-drawn-explainer-video-nikola](https://github.com/hi-nikola/hand-drawn-explainer-video-nikola) · ⭐548（SKILL.md 7.8KB 已核验；Apache-2.0；2026-09-03 推送；GitHub `explainer video skill` 关键词命中）

### Jaycheng1103/chatgpt-video-editing-skills（繁中七步剪辑陪跑：装环境到成片全程问答式带过）
- **一句话**：给能操作本机文件与终端的 Agent 的繁体中文短影音剪辑 skills：自动检查电脑、串接 ElevenLabs 与 HyperFrames、装好剪辑工具包，再陪你把自己拍的影片剪成直式短影音；适合不会剪辑的创作者。
- **核心用法**：
  1. 第 1–2 步 setup：自动检查环境、一次核准后安装缺失工具，旧版或改到一半的先备份再修
  2. 串接 ElevenLabs 官方云端 MCP 与 HyperFrames 技能，API key 文件一次配好
  3. 保护原始素材、上传前先问你、不印出金钥，以实际输出与 QA 证据为准，不把计划说成完成品
  4. 七步问答式推进：你只回答 Agent 的问题，从放影片走到正式成片
- **安装**：`npx skills add Jaycheng1103/chatgpt-video-editing-skills --full-depth`
- **怎么用它搞钱**：给本地商家/创作者做「装好就能剪」的陪跑服务：环境搭建+第一条成片打包收费；自己口播素材用七步流程批量剪直式短片
- **来源**：[Jaycheng1103/chatgpt-video-editing-skills](https://github.com/Jaycheng1103/chatgpt-video-editing-skills) · ⭐668（2 个 SKILL.md 已核验，最大 8.0KB；MIT；2026-11-24 推送；GitHub `video editing skill` 关键词命中）

### UnderleveledBuilder/awesome-short-drama-skills（短剧 skill 选型器：90+ 人工核对清单装成一个 finder）
- **一句话**：AI 短剧/漫剧 skill 精选清单本身做成一个选型 skill：按你的阶段（小说改编、集纲钩子、剧本、审稿、分镜、角色一致性、视频提示词、出片）、视频模型与 Agent 帮你挑该装哪个；适合短剧新手少走弯路。
- **核心用法**：
  1. 装上 short-drama-skill-finder 后直接问「我用 Codex 做小说改编短剧，装哪个 skill」
  2. 数据从 shortdramaskills.com/data.json 拉，失败时回退读仓库 README 同一份清单
  3. 每条人工核对过仓库说明、目录结构与分类并打标签，但不等于实测过效果，实测对比看 evals/
  4. skill 可能附带脚本，安装前先读一遍它的 SKILL.md 再装
- **安装**：`npx skills add UnderleveledBuilder/awesome-short-drama-skills`
- **怎么用它搞钱**：给短剧团队做选型咨询：按阶段+模型+Agent 给出装配清单，省下的试错时间就是收费理由；自己开新剧前先用它对一遍工具链
- **来源**：[UnderleveledBuilder/awesome-short-drama-skills](https://github.com/UnderleveledBuilder/awesome-short-drama-skills) · ⭐3731（SKILL.md 4.1KB 已核验；CC0-1.0；2026-12-25 推送；GitHub `短剧 skill` 关键词命中）

### liyue-aigc/female-outfit-director（女性换装导演：五套穿搭拼贴首帧+卡点换装时间轴）
- **一句话**：同一位成年女性多套穿搭的拼贴首帧与卡点换装视频制作方案：锁人物一致性、五套造型、12 种换装机制，输出首帧提示词+逐段时间轴+负面约束；适合服装商家与穿搭号做换装短视频。
- **核心用法**：
  1. 有参考图先锁五官/发型/气质锚点，无参考图默认原创中国成年女性并显式写明
  2. 中央大人物+四周悬浮完整人物贴图拼贴首帧，图片是视频结构母图、必须继承布局
  3. 选换装机制（贴图飞入消耗、衣袖遮镜、旋身接力等 12 种），逐段写时间轴与声音节点
  4. 默认 9:16、8 秒、5 套造型，用户锁定的时长/比例/服装/卡点不擅自替换
- **安装**：`git clone https://github.com/liyue-aigc/female-outfit-director.git && cp -R female-outfit-director/skill ~/.codex/skills/female-outfit-director`
- **怎么用它搞钱**：接服装商家换装视频单：一套产品图出五套造型拼贴+卡点脚本，生成模型直接执行；自己穿搭号批量做卡点换装矩阵
- **来源**：[liyue-aigc/female-outfit-director](https://github.com/liyue-aigc/female-outfit-director) · ⭐913（SKILL.md 11.2KB 已核验；MIT；2026-09-07 推送；GitHub `穿搭 skill` 关键词命中）

### atharvamhaske/viral-hook-launch（一个网站链接变 7 秒发布钩子视频：Logo 钉中心 30 场景快切）
- **一句话**：给一个产品网站链接，自动读 Logo/品牌色/字体/标题/截图，渲染 7 秒 1920×1080 60fps 发布钩子视频：Logo 钉在中心、30 个场景先快后慢切、最后名字落地；适合独立产品与工具做 X/发布预热片。
- **核心用法**：
  1. 只给链接，Agent 以桌面+手机两种尺寸打开站点，抓品牌资产与站内原话文案
  2. 先人工核 Logo 是不是真标志、截图是否干净，猜错先修再渲染
  3. 品牌色+黑白三色系统，场景围绕中心 Logo 快切、节奏由快到慢收束到名字
  4. 渲染后逐场景检查，交付 out/hook.mp4（需 Node 22.18+，ffmpeg 仅做检查表）
- **安装**：`npx skills add atharvamhaske/viral-hook-launch`
- **怎么用它搞钱**：接独立开发者/小产品发布预热单：链接进、7 秒钩子片出，按条收费；自己产品上新先出钩子片再发长帖
- **来源**：[atharvamhaske/viral-hook-launch](https://github.com/atharvamhaske/viral-hook-launch) · ⭐203（SKILL.md 4.8KB 已核验；MIT；2026-12-23 推送；GitHub 新仓 video 关键词命中）

### mengxiujie/ManjuForge（漫剧连载引擎：七个记忆文件防 20 集后人设崩坏）
- **一句话**：AI 漫剧/短剧长线连载创作引擎：题材或原著进，剧本+分镜+配音文案+绘图/视频提示词出，七个结构化记忆文件+伏笔追踪管住跨集一致性；适合做漫剧连载 IP 的人。
- **核心用法**：
  1. 第 1 集先建角色档案/世界观/场景布局/故事圣经/关系图五件套，后续每集先读圣经锚定
  2. 角色分身份不变量（外貌/性格/台词风格锁死）与状态变量（情绪/服装/伤势逐集更新）
  3. 八大模块一次产出：人设、世界观、大纲、开篇钩子、逐镜分镜、情绪曲线、配音、AI 提示词
  4. 自带质量/一致性检查脚本（18+22 项）与 6 集完整 Demo 可验证，不是只有提示词
- **安装**：`git clone https://github.com/mengxiujie/ManjuForge.git ~/.claude/skills/manjuforge`
- **怎么用它搞钱**：接网文改编漫剧连载单：按集交付剧本分镜提示词包，长线不崩是续费理由；自己漫剧号用记忆文件跑 30 集以上连载
- **来源**：[mengxiujie/ManjuForge](https://github.com/mengxiujie/ManjuForge) · ⭐43（SKILL.md 43.8KB 已核验；MIT-0；2026-10-13 推送；GitHub `漫剧 skill` 关键词命中）

### Agentchengfeng/chengfeng-videocut-skills（中文口播删词账本：逐词转录+五轮扫口误+Studio 复核）
- **一句话**：剪中文口播原素材前先产出一份已复核的删词账本：逐词转录、词典修字、五轮扫描找口误与重复，汇总表交你在 Studio 里逐条确认；只管删词决策，不切媒体、不做字幕分镜，适合口播博主与代剪先把"删什么"定死。
- **核心用法**：
  1. 逐词转录后用个人词典修字，修字表单独出，不静默改稿
  2. 五轮扫描分别抓口误、重复句与废话，汇总表+重复句子表两张账
  3. 打开 Studio 由你复核每条删除，确认后才进入后续剪辑入口（字幕/画面/导出分开走）
  4. 复盘沉淀你的偏好与词典，越剪越懂你的口头禅与保留习惯
- **安装**：见仓库 README 的安装与检查一节，按官方固定版本方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：接中文口播代剪单：原片进、删词账本先给客户确认再精剪，返工大减；自己口播日更先过删词账本，粗剪时间砍半
- **来源**：[Agentchengfeng/chengfeng-videocut-skills](https://github.com/Agentchengfeng/chengfeng-videocut-skills) · ⭐3342（8 个 SKILL.md 已核验，最大 16.5KB；Apache-2.0；2026-10-10 推送；GitHub `剪辑 skill` 关键词命中）

### adunext/adu-motion-video（口播文案变可编辑动效视频：完整工程包+60fps MP4）
- **一句话**：用完整动画工程包把新口播、文案与自有素材做成可编辑动效视频和 60fps MP4，六类风格模板（现代图文口播等）横竖屏都有，也支持轻量模板、手绘续接、字幕与改旧片；适合知识口播与工具演示。
- **核心用法**：
  1. 先选风格模板与横竖屏，口播/文案/素材进工程包，不从零搭动效
  2. 图文、图解与真人窗口按节奏强调与分屏交接，连续形变不断层
  3. 产出可编辑工程而非死视频，改字、换素材、改旧片都能续接
  4. 跨 Windows/macOS/Linux 与多家 Agent，交付 60fps MP4
- **安装**：见仓库 README 的开始创作一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：接知识号动效口播单：文案进、可编辑工程+成片出，客户改字不用重做；自己账号用模板库批量日更图文口播
- **来源**：[adunext/adu-motion-video](https://github.com/adunext/adu-motion-video) · ⭐1310（SKILL.md 20.1KB 已核验；MIT；2026-11-14 推送；GitHub `剪辑 skill` 关键词命中）

### nutllwhy/ai-selling-video（AI 真人带货前期三件套：主播三视图+分镜图+A/B-roll 提示词）
- **一句话**：给产品名和产品图，产出 AI 带货视频前期三件套：按品类选的主播人设与三视图主播图、4–6 个分镜脚本与分镜图、A-roll 口播+B-roll 辅助镜头提示词；先做脚本检查再动工，适合商家与千川素材前期。
- **核心用法**：
  1. 先建产品档案：卖点、人群、可拍画面，商品实拍图单独标注为质检基准不与生成图混排
  2. 主播图必须是同一人三视图（正/侧/背）锁一致性，单张正面图换角度易画崩
  3. 分镜五类齐全：痛点/使用/推荐/效果/产品空镜，开场第 1 秒必须有声
  4. 台词按每秒 4.5 字核算时长，逐条列字数→需秒数→定秒数，超时先压缩台词
- **安装**：见仓库 README 的安装一节，按官方方式装到你的 Agent 并自备生图/视频模型额度（本条不复录安装命令）
- **怎么用它搞钱**：接商家带货素材前期单：产品图进、主播+分镜+提示词包出，生成抽卡次数大减；自己店铺新品先出三件套再投流测款
- **来源**：[nutllwhy/ai-selling-video](https://github.com/nutllwhy/ai-selling-video) · ⭐125（SKILL.md 18.8KB 已核验；MIT；2026-10-10 推送；GitHub `品牌 skill` 关键词命中）

### geeklee/srt-whiteboard-animation（SRT 字幕变白板手绘动画：分区遮罩+流式笔迹逐幕画）
- **一句话**：把 SRT 字幕做成暖米黄纸张底的白板手绘视频：每个元素跟随字幕叙事依次出场，笔尖在分区内连续落墨先线稿后添彩，逐幕渲染合并 MP4；适合知识讲解、故事口播、课程字幕与短视频文案。
- **核心用法**：
  1. 先解析 SRT 按 25–35 秒拆场景，输出分镜与配图策略，每幕只表达一个核心意思，确认后才生成统一风格线稿
  2. 按字幕事件而非画面坐标给元素排语义绘制顺序，标注文件管区域、时序、字幕关联与重叠保护区
  3. 预览台里调区域、顺序、时间和字幕关联，确认标注后才逐幕渲染，避免未定稿浪费渲染成本
  4. 视觉规范写死：暖米黄纸底、深灰素描线、少量概念色点缀，不用场景文字与摄影感
- **安装**：见仓库 README 的安装与环境一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：接知识号/课程白板动画单：客户给口播字幕，你交付逐句画出来的手绘成片；自己账号把存量文案批量变白板视频日更
- **来源**：[geeklee/srt-whiteboard-animation](https://github.com/geeklee/srt-whiteboard-animation) · ⭐6279（SKILL.md 14.1KB 已核验；MIT；2026-07-27 推送；GitHub `字幕 skill` 关键词命中）

### AgriciDaniel/claude-shorts（长视频切竖屏爆款片段：转写打分+你点头+动画字幕）
- **一句话**：把长视频切成竖屏短片的交互流水线：词级时间戳转写、自动判类型（口播/录屏/播客）、给 8–12 个候选片段打分并说明钩子，你选段调时间码选字幕风格后才渲染；适合播客、直播回放与长访谈二创。
- **核心用法**：
  1. 先预检输入与环境，再转写并分类，候选片段以表格呈现分数、钩子与理由
  2. 你批准后才动手：切点对齐词边界、句尾与静音处，不切在半个词上
  3. 字幕用 Remotion 渲染动画样式，导出按 Shorts/TikTok/Reels 分平台优化
  4. 与同作者 claude-youtube 互补：一个管频道增长，一个管长切短
- **安装**：见仓库 README 的安装一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：接播客/访谈切片代运营：一期长内容交付多条竖屏片段+字幕包；自己长视频一鱼多吃铺满短视频平台
- **来源**：[AgriciDaniel/claude-shorts](https://github.com/AgriciDaniel/claude-shorts) · ⭐987（SKILL.md 12.8KB 已核验；MIT；2026-12-23 推送；GitHub `shorts skill`/`remotion skill` 关键词命中）

### nutllwhy/seedance-tvc-director（Seedance 商业广告导演：15/30 秒 TVC 策略+分镜+局部重试）
- **一句话**：把产品 brief、参考图和传播目标变成 15 秒/30 秒/自定义时长的 TVC 策略、导演执行单、分镜预览与可复制提示词，成片出问题时按时间码证据只修出问题那一层；适合做品牌广告、美妆食品与产品短片的人。
- **核心用法**：
  1. 时长与声音先路由：15/30/自定义三档，有旁白/无旁白/双版本分开出，不把 15 秒动作拉长冒充 30 秒
  2. 0–3 秒钩子与首尾状态先查，产品必须参与故事因果，不是结尾贴片
  3. 旁白唯一真源+硬停止时间，防重复发声；包装、手部、人物身份与物理动作查连续性
  4. 复盘走硬切、逐秒抽帧与带时间码转写，失败只局部重试不推翻已成功部分
- **安装**：见仓库 README 的安装一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：接品牌 TVC 策划单：brief 进、导演执行单+分镜+提示词出，生成抽卡次数大减；给商家做 15/30 秒双版本投放素材包
- **来源**：[nutllwhy/seedance-tvc-director](https://github.com/nutllwhy/seedance-tvc-director) · ⭐390（SKILL.md 19.8KB 已核验；MIT；2026-09-03 推送；GitHub `voiceover skill` 关键词命中）

### wangcanyu/daihuo-fanpai（带货/剧情视频复刻管线：高精度反推+资产锚定+剪映草稿交付）
- **一句话**：从 15 秒爆款带货口播到 10 分钟多角色短剧的复刻制片管线：反推原片结构与情绪、迁移到你的角色与商品、多模型并发生成、原片分幕对位配乐精剪直出 MP4 或剪映草稿；适合带货、剧情 IP 与千川素材复刻。
- **核心用法**：
  1. 双轨反推：短片高帧率精扣动作细节+真实台词对齐，长剧情走外部桥接，不盲抽模型
  2. 角色/产品资产先锚定再生成，表演级提示词写微表情与物理力学，漏挂参考图是头号翻车点
  3. 四种模式分开：忠实复刻、跨类目迁移、模板直生、换头测试，目标不同流程不同
  4. 每步用可读文件交接，可审可改可断点续跑；交付可直出成片也可交五轨剪映草稿
- **安装**：见仓库 README 的安装一节，按官方方式装到你的 Agent 并自备模型额度（本条不复录安装命令）
- **怎么用它搞钱**：接商家带货素材复刻单：对标爆款进、换自家商品与人设的成片/剪映草稿出，按条收费；自己店铺把跑通的素材结构跨类目迁移复用
- **来源**：[wangcanyu/daihuo-fanpai](https://github.com/wangcanyu/daihuo-fanpai) · ⭐145（SKILL.md 12.0KB 已核验；MIT；2026-12-15 推送；GitHub `直播 skill` 关键词命中；作者自述单日 16 条实战为自述未核验）

### kurbaitaev/ghost-editor（口播原片变竖屏成片：挑最佳句+去停顿+21 种风格）
- **一句话**：把手机拍的口播原片（说错重来、停顿、废话全在）剪成 1080x1920 竖屏成片：每句挑最佳一条、去停顿、逐词字幕不挡脸、动效场景卡在说出的词上、音效与核查过的 B-roll，21 种命名风格可选；适合做口播号、带货与创始人 IP 的人。
- **核心用法**：
  1. 原片直接进：不用先精剪，系统按句拆条、坏条剔除、最佳条拼成片
  2. 先审后渲染：每个切点一帧的审批页，你点头才出成片
  3. 字幕逐词对齐且避开脸，动效与音效跟着口播词走
  4. 自检清单：停顿、响度、字幕大小、B-roll 预算、脸上有无遮挡逐项过；发布走可选的排期子 skill，预览确认后才发
- **安装**：见仓库 README 的安装一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：接创始人/商家口播代剪月包：客户只管对着手机说，你交付可直接发的竖屏成片；自己账号把 3 分钟碎碎念变 30 秒成片日更
- **来源**：[kurbaitaev/ghost-editor](https://github.com/kurbaitaev/ghost-editor) · ⭐1594（SKILL.md 47.8KB 已核验；MIT；2026-12-21 推送；GitHub `video editing skill` 关键词命中）

### staryone/motlab（每镜都是代码的视频引擎：参考素材进、逐帧审片改）
- **一句话**：不用 AI 生图/生视频模型的代码视频引擎：每镜是一个 canvas 页面、一个 renderAt(t) 函数画出该时刻的帧，给 Agent 一文件夹参考素材（logo、截图、 footage、字体、音乐、配音）加一句方向，它建好每镜、在审片器里逐帧给你看、按你的批注改，最后无头 Chrome 渲染 MP4（可 4K）；适合产品广告、讲解与社媒短片。
- **核心用法**：
  1. 参考素材决定长相：它重绘并动画化你给的素材，素材太小太糊会先要更好的，不瞎编
  2. 给你看之前先自检：逐帧播放查哪里不动、动得没缓动、戛然而止、跳帧、文字太小或没读完就消失
  3. 审片器里逐帧批注：改动就是改数字，保存后该镜自动刷新
  4. 另有素材与风格两个子 skill：素材治理与风格参考分开管
- **安装**：见仓库 README 的 Install 一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：接产品/应用广告短片：客户给品牌素材，你交付可逐帧改的代码工程，改版只改参数；同一套场景换文案批量出多版本投放素材
- **来源**：[staryone/motlab](https://github.com/staryone/motlab) · ⭐826（3 个 SKILL.md 已核验，最大 38.2KB；Apache-2.0；2026-12-13 推送；GitHub `review video skill` 关键词命中）

### DASungta/mannequin-master（白模动作母版：原片只留动作走位、去掉演员与布景）
- **一句话**：把电影/视频片段（对话、打斗、舞蹈、多镜头快切）做成红白石膏素体+绿幕的动作母版：只保留动作、走位、节奏、视线与剪辑点，去掉原演员长相、服装与布景，再交给视频参考模型换人换景；适合复刻爆款动作、短剧预演与动作分析的人。
- **核心用法**：
  1. 六步走：取源出切点表与逐帧动作表→近景只糊头去肖像→写提示词→视频参考生成→逐帧对照验收修正→拼接合回原配音
  2. 不绑定平台：只依赖视频参考生成这一种能力，平台差异放适配器文档，已跑通单镜、多镜快切与群舞群戏
  3. 本地脚本兜底：拆镜、叠化改硬切、红色偏橙校正、红白整镜对调修复、剪镜与合音都在本地
  4. 边界写明：电影片源只做个人非商用、被版权拦下不伪装绕过、花钱前先报价确认
- **安装**：见仓库 README 的安装说明，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：接动作复刻/短剧预演单：客户给参考片，你交付可换人换景的动作母版+逐帧对照表，生成抽卡次数大减；自己账号复刻热门舞蹈与打斗只换自有角色
- **来源**：[DASungta/mannequin-master](https://github.com/DASungta/mannequin-master) · ⭐373（SKILL.md 20.7KB 已核验；MIT；2026-12-20 推送；GitHub `脚本 skill` 关键词命中）

### fahniazz/shorts-studio-skills（竖屏短片四件套：3D 故事+逐词字幕+Minecraft 故事）
- **一句话**：4 个 skill 在自己电脑上做竖屏短片：3D 动画故事短片、逐词同步字幕、Minecraft 短片脚本、代码驱动的 Minecraft 故事视频（Remotion+three.js 渲染，不用开游戏、不用 AI 视频生成器）；适合做无脸故事号、游戏故事号的人。
- **核心用法**：
  1. 脚本与配音先锁定：故事稿定版后才建世界与镜头表，时长跟着配音走
  2. 两道门：带图分镜表先确认、草稿再确认，确认后才出 2K 60fps 成片+分轨+字幕+发布包
  3. 字幕逐词同步单独成 skill，可给别的短片复用
  4. 仓库自带 Minecraft 渲染引擎，画面全代码渲染、成本可控
- **安装**：见仓库 README 的安装一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：做无脸故事/Minecraft 故事号批量日更靠播放分成；接游戏 IP 与儿童故事短片单，脚本进、成片+发布包出
- **来源**：[fahniazz/shorts-studio-skills](https://github.com/fahniazz/shorts-studio-skills) · ⭐1110（4 个 SKILL.md 已核验，最大 18.0KB；MIT；2026-12-22 推送；GitHub `shorts skill`/`remotion skill` 关键词命中）

### brenoepics/video-to-skill（教程视频变可装 skill：读屏+沙盒实测+证据标注）
- **一句话**：给它一个教程视频链接或文件，它转写旁白、读屏幕上的命令、写成步骤、在沙盒里真跑一遍验证，再装成 skill；每步标注视频时间点并保留该帧作证据，装好的 skill 带验证徽章；适合把收藏的教程变成自己 Agent 能直接干活能力的人。
- **核心用法**：
  1. 本地提取：下载、转写、拆镜、关键帧都在本机，视频不离开电脑，只有你选的帧进上下文
  2. 非流程类视频不硬编：纯聊天/vlog 只给分析报告并说明为什么不生成 skill
  3. 安装计划先审批：新 skill 装到本机各 Agent 前你先点头
  4. 可增量更新：新视频并入已有 skill，不用从头再来
- **安装**：见仓库 README 的 Install 一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：卖行业 skill 定制：把客户培训视频/操作录屏变成可装的 Agent skill 交付；自己把竞品教程沉淀成能力库，接单时直接调用
- **来源**：[brenoepics/video-to-skill](https://github.com/brenoepics/video-to-skill) · ⭐236（SKILL.md 20.8KB 已核验；MIT；2026-12-17 推送；GitHub `tutorial video skill` 关键词命中）

### xikhar/papercraft（立体书纸艺风：任何题材做成翻页升起的纸模型动画/视频）
- **一句话**：把任何题材（火星基地、村庄、产品场景）做成手工立体书风格：印刷卡纸片从地面铰链翻起、层叠软阴影、移轴微距镜头、纸张声，浏览器里用 three.js 或 Canvas/SVG/CSS 实现，横竖方幅与 4K 都行；适合要差异化画风的解说、品牌短片与小游戏。
- **核心用法**：
  1. 先定世界再切纸片：地面、主体、配景分层，纸片带薄切边与折痕，升起带弹性过冲再落定
  2. 阴影由世界颜色染：纸片在地面与彼此身上投彩色软影，不是灰色投影贴图
  3. 镜头是长焦微距俯拍：浅景深移轴带，画面像拍真实纸模型
  4. 纯代码可做，也可喂自备/生成的图片、视频、3D 与音频；规则来自作者已上线的同风格浏览器游戏与批评轮次
- **安装**：见仓库 README 的安装一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：接品牌/文旅立体书风短片：同一套纸艺系统换题材复用，画风本身就是溢价；做纸艺小游戏或互动页，素材与动效一套出
- **来源**：[xikhar/papercraft](https://github.com/xikhar/papercraft) · ⭐5275（SKILL.md 33.7KB 已核验；MIT；2026-12-20 推送；GitHub `animation skill` 关键词命中）

### joeseesun/qiaomu-cut-skill（一句话变可验收视频工程：素材治理+分镜+渲染+质检）
- **一句话**：你说一句“我要什么视频”，它把素材、分镜、字幕、转场、动效、渲染与质检组织成可复现工程：先出中间表示，再按环境路由到素材库、本地素材、图片/视频/TTS/音乐与代码动效引擎，最后合成并验收；适合科普、产品片、课程与混剪。
- **核心用法**：
  1. 先判断成品类型再选工作流，不一稿套所有视频；素材先治理：来源、版权与缺口先查清再开剪
  2. 代码动效走导演信：先分镜后代码、节拍网格卡点、确定性渲染、子帧动态模糊、音效峰值对齐与响度母带都有硬门
  3. 真实旁白时长锁镜头：句子说完才切，字幕动态跟随，审片帧自动抽查
  4. 诚实标注边界：哪些已内置、哪些是外部能力写明，不冒充一键完美；依赖缺失有自检补齐流程
- **安装**：见仓库 README 的安装一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：接科普/产品/课程视频单：素材审计+分镜+成片+质检一条龙交付，工程可复现方便改版；自己账号把选题变固定流水线日更
- **来源**：[joeseesun/qiaomu-cut-skill](https://github.com/joeseesun/qiaomu-cut-skill) · ⭐398（SKILL.md 55.3KB 已核验；MIT；2026-10-13 推送；GitHub `字幕 skill` 关键词命中）

### 0xS4N4TG/papercut-explainer（剪纸风竖屏解说：钩子到成片九件套+Remotion 组件库）
- **一句话**：做层叠剪纸风的竖屏解说短片：9 个 skill 跑全流程（策略、钩子、脚本、分镜、配音、构建、质检、安装），底层是 Remotion 组件库（24 背景、17 运镜、10 转场、音效与音乐床）；你描述一句“25 秒讲清这个仓库”，它调研、写稿、排镜头、做配音、建场景，你审静帧与成片。
- **核心用法**：
  1. 脚本走固定口播脊柱：钩子、展开、收束先定，再逐镜排运镜与切点
  2. 阶段可单独跑：只要钩子、只要脚本或只要质检都能拆开用
  3. 配音可真可占位：先用占位声把结构跑通，确认后再换真配音
  4. 组件库现成：背景、运镜、转场、胶片层与音效不用从零搭
- **安装**：见仓库 README 的 Install 一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：给工具/开源项目接 25 秒解说短片：剪纸风辨识度高、竖屏直接发；自己做知识号，选题进、成片出批量日更
- **来源**：[0xS4N4TG/papercut-explainer](https://github.com/0xS4N4TG/papercut-explainer) · ⭐335（9 个 SKILL.md 已核验；MIT；2026-12-06 推送；GitHub 垂类关键词命中）

### feicaiclub/video-spec-builder（导演式追问：模糊想法逼成精确到秒的分镜脚本）
- **一句话**：你说“我想做个视频”，它像导演一样连环追问——给谁看、多长、观众带走哪一句、哪个镜头承重——把模糊想法逼成精确到秒、逐镜写清的 video-spec.md，再交给 HyperFrames 渲染成片；适合有产品/选题但说不清画面的人。
- **核心用法**：
  1. 拒绝形容词：不接受“高级感/冲击力”，追问到能描述真实镜头与真实运动为止
  2. 补齐没想到的部分：开头结尾有了、中间缺什么，字幕、音乐卡点逐项问到
  3. 素材先排序：脚本、卖点、素材堆先切成单个镜头再排顺序，每镜写清画面、呈现方式、时长、怎么切下一镜
  4. 已有脚本只改一处时，它问清改动并检查有没有牵连其他镜头；它不替你拍、也不替你想创意，只负责把想法逼到可执行
- **安装**：见仓库 README 的安装一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：接视频策划单先用它把客户需求问成逐镜脚本，返工挡在拍摄/生成之前；自己做带货/产品视频时，先定每镜时长与承重镜头再生成，少抽卡
- **来源**：[feicaiclub/video-spec-builder](https://github.com/feicaiclub/video-spec-builder) · ⭐1112（SKILL.md 20.7KB 已核验；MIT；2026-05-18 推送；GitHub `分镜 skill` 关键词命中）

### trustfuture/simon-skills（不露脸账号实测沉淀：调查长片+手绘白板一句选题出片）
- **一句话**：不露脸做视频账号的 3 件套，来自一个真实在更新的账号（作者称截至 2026 年 10 月已出 80 多期，数字为作者自述）：商业/消费调查长片、手绘白板讲解、共用工序（事实核查与来源台账、封面验收、平台文案、合规自查）；给一句选题，查资料、写稿、配音、画面、封面、各平台文案全包。
- **核心用法**：
  1. 调查长片走事实链：新闻原片与证据截图做主体、机制用 MG 拆开讲、每镜头左下角标来源与日期
  2. 白板讲解走逐笔动画：Excalidraw 风格手绘、官方 Logo、烧录字幕、横竖双封面，2 分钟上下
  3. 公共工序单独成 skill：来源台账与合规自查先行，封面与成片都有验收环节
  4. 仓库品牌是占位值，改一处配置换成自己的字标；规则都对应作者踩过的坑，不是模板想象
- **安装**：见仓库 README 的安装一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：做不露脸知识/调查号：选题进、成片+八平台文案出，靠播放与带货变现；给商家做消费调查类种草长片，事实链与来源标注是溢价点
- **来源**：[trustfuture/simon-skills](https://github.com/trustfuture/simon-skills) · ⭐620（3 个 SKILL.md 已核验，最大 12.5KB；MIT；2026-10-13 推送；GitHub `选题 skill` 关键词命中）

### aaitor/skill-video-studio（产品演示片工作室：真实浏览器录屏+代码合成+母带质检）
- **一句话**：本地产品视频工作台：Playwright 录真实产品操作、HyperFrames 合成标题卡/章节/CTA、FFmpeg 母带与质检，先出无声走查版，再加旁白、音乐、字幕或真人出镜——适合给 SaaS/工具做演示片、发布视频的人。
- **核心用法**：
  1. 录真实界面不演假图：浏览器实操录制，观众看到的是真产品
  2. 场景时长跟着完整配音走：句子说完才切镜，不抢话
  3. 无声版先行：走查结构确认后再加旁白音乐，改结构不浪费配音
  4. 仓库带完整示例工程与离线质量检查，成片前有质检环节
- **安装**：见仓库 README 的 Quick start 一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：给独立开发者/SaaS 接产品演示片：真实录屏+品牌合成+CTA 一条龙收费；自己产品发布时一条演示片多平台复用获客
- **来源**：[aaitor/skill-video-studio](https://github.com/aaitor/skill-video-studio) · ⭐423（SKILL.md 13.1KB 已核验；MIT；2026-11-27 推送；GitHub `product video skill` 关键词命中）

### feicaiclub/ai-avatar-skill（数字人口播成片：表演与音色分开做，长稿分段接得上）
- **一句话**：给参考照、口播稿与想要的音色，交付 MP4 成片+48kHz 人声 WAV：先用视频模型把人物表演拍好（讲到哪拿起产品、配什么动作），剪好画面后再按指定音色配音——适合做数字人带货/讲解口播的人；需自备 Gemini Omni 与 Seed Audio 模型接入。
- **核心用法**：
  1. 先拆稿再生成：按实际语速估时长，长稿在换气/语义停顿处分段，型号数字读法提前确认（如“43 毫米”念四十三），脚本逐字查漏句重复
  2. 分段衔接有招：下一段从上一段剪点附近抽原帧+最初参考图一起喂模型，人物姿态动作保持一致
  3. 表演与声音解耦：画面先剪定，再换音色配音，读错一句不用重拍整段、口型不跟着崩
  4. 产品图与动作要求可一并给：人物拿起产品讲卖点的带货镜头能指定
- **安装**：见仓库 README 的安装一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：给商家做数字人带货口播：换产品图与稿子批量出片，真人不必反复出镜；自己账号用固定数字人日更讲解，产能不卡在拍摄
- **来源**：[feicaiclub/ai-avatar-skill](https://github.com/feicaiclub/ai-avatar-skill) · ⭐109（SKILL.md 6.3KB 已核验；MIT；2026-12-08 推送、12-07 建仓新仓；GitHub 新仓关键词命中；依赖 Gemini Omni/Seed Audio 已注明）

### PopostAI/popost（爆款复刻：链接丢给 Agent，拆完按你的主题重做）
- **一句话**：把 Instagram/TikTok/YouTube/X/小红书/抖音/B站等 10+ 平台的爆款视频或图文链接丢给 Codex、Claude Code 等 20+ Agent，它拆镜头、记节奏，产出可编辑的复刻工程（200+ 模板），本地免费运行——适合做短视频/图文账号、靠对标复刻起量的人。
- **核心用法**：
  1. 先给链接再给主题：原片只当结构参照，换成你的产品/选题重做，不搬原素材
  2. 视频与图文轮播两种形态都能复刻，模板库先选版式再填内容
  3. 产出是可编辑工程而非压平文件，改字、换图、调节奏不用重跑全流程
  4. 本地运行、无需把素材传云端；许可证未被 GitHub 识别，商用前先看仓库 LICENSE 文件确认
- **安装**：见仓库 README 的 Install 一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：对标账号批量复刻：同赛道爆款结构周更清单进、复刻稿出，卖的是选题与改编判断；给商家做带货图文/视频时先复刻已验证结构再换产品
- **来源**：[PopostAI/popost](https://github.com/PopostAI/popost) · ⭐11214（skills/popost/SKILL.md 19KB 已核验；许可证未识别已注明；2026-12-19 推送；X @AIPICVIDEO 2026-12-19 帖引入，fxtwitter 直读核验）

### blotato/contentskills（内容工厂 19 件套：口播原片进，竖屏成片+分发全包）
- **一句话**：Agent 写分镜、发预览链接给你审片留意见，确认后在本机做成竖屏视频（1000+ 特效/主题/字幕），外加品牌简报、帖子写作、钩子、评分、改编、排期与五平台自动化 skill——适合一人内容团队与代运营机构（README 明说可白标给 agency/SaaS）。
- **核心用法**：
  1. 先审分镜再渲染：storyboard 预览链接里逐条留意见，改完再出片，返工挡在最便宜环节
  2. 一条原始口播可套多套 looks：特效、主题、滤镜、字幕、3D、图表、转场批量出版本测数据
  3. 无真人路线也有：脚本+免费配音+旁白做 faceless 视频
  4. 全本地运行、不上传、无账号；make-video 单个 SKILL.md 38KB 是主引擎，其余 18 个管写作与分发
- **安装**：见仓库 README 的 Install 一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：代运营白标交付：客户原片进、多版本竖屏片+各平台帖子出，按月收内容包费用；自己账号用多版本测钩子，赢的版本再投流
- **来源**：[blotato/contentskills](https://github.com/blotato/contentskills) · ⭐1167（19 个 SKILL.md 已核验，make-video 38KB；MIT；2026-12-19 推送；GitHub `video editing skill` 关键词命中）

### machina-exm/machinas-ugc-studio（UGC 广告工作室：拆赢家广告到剪有机感成片）
- **一句话**：本地优先的 AI UGC 生产台+4 个 skill：扒赢家广告做拆解卡、用参考图反推原创真人感提示词、写直复式 UGC 脚本（钩子/故事脊/证据规则/测试矩阵）、按竞品节奏剪 9:16 成片（去死气、-14 LUFS 响度、原生字幕）——适合做带货 UGC、给品牌供素材的人；API key 只存本地。
- **核心用法**：
  1. 先拆后写：ugc-teardown 用视觉+音频拆赢家广告，结论落成卡片再进脚本
  2. ref-to-prompt 只借结构不抄人：参考图转原创人物提示词，避开肖像与素材侵权
  3. 脚本带测试矩阵：同一卖点多钩子多开场，一次备齐投放测试素材
  4. 六阶段流水线 Research→Script→Images→Clips→Audio→Montage 在本地面板里走完；README 含第三方生成工具推广链接，生成环节可换自备模型
- **安装**：见仓库 README 的 Quick Start 一节，按官方方式装 4 个 skill（本条不复录安装命令）
- **怎么用它搞钱**：给 TikTok Shop/独立站商家供 UGC 素材包：拆解报告+多钩子脚本+成片按条收费，测试矩阵帮客户少烧投放预算
- **来源**：[machina-exm/machinas-ugc-studio](https://github.com/machina-exm/machinas-ugc-studio) · ⭐304（4 个 SKILL.md 已核验，scriptwriter 12KB；MIT；2026-12-07 推送；GitHub `ai ugc skill` 关键词命中）

### zhengzhentao86/doubao-video-comparison（千川素材对比复盘：好差两组找共性与反例）
- **一句话**：把跑量素材（A 组）与低消耗素材（B 组）同口径对比：逐秒抽帧看开头与产品出场时间，找共性、专找反例，输出下轮只改一个变量的测试方案与拍摄模板——适合千川/抖音电商投手与素材团队；自备素材不用蝉妈妈，抽帧需 FFmpeg。
- **核心用法**：
  1. 分组依据先写清：同口径两组视频或带链接指标的表格，样本量有硬约束，样本太少不下结论
  2. 结论当假设不当定律：如 A 组前三秒展示开盖多，但反例先展示场景也能跑量——把动作前置标为待验证
  3. 下轮测试只改一处：同一条母片只改开场，固定人群与预算再测；低消耗不等于低转化，口径分开看
  4. 附蝉妈妈/抖店罗盘数据采集口径与 HTML 报告模板，交付可直接给客户看
- **安装**：见仓库 README 的安装一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：卖素材复盘服务：商家给两组素材与消耗数据，你交付共性/反例/下轮测试方案，比凭感觉换素材更能收咨询费；自己投流时少烧一轮预算
- **来源**：[zhengzhentao86/doubao-video-comparison](https://github.com/zhengzhentao86/doubao-video-comparison) · ⭐32（SKILL.md 33KB 已核验；MIT；2026-12-14 推送；GitHub `ad creative skill` 关键词命中；星数刚过收录线，靠千川场景匹配入选）

### zhanghao123vip/ai-manju-skills（21 个题材漫剧全流程模板：一句点子到分集发布包）
- **一句话**：玄幻修仙、宫斗宅斗、都市逆袭、重生复仇、民俗怪谈等 21 个题材各一个 SKILL.md 模板，发一句故事点子就按五阶段产出立项企划、全季资产库、分集剧本、分集导演手册（资产图+镜头+连续性检查）、发布包——适合做 AI 漫剧/短剧、想先把剧本与提示词跑通再花生成钱的人；零依赖，Claude Code、WorkBuddy、DeepSeek 聊天框都能用。
- **核心用法**：
  1. 选对题材模板，一部剧一个对话、一个对话只用一个模板，避免串设定；聊天工具直接整段粘贴 SKILL.md，它回复"模板已就绪"再发点子
  2. 阶段推进靠口令：「继续」写下一批、「第3集手册」出该集资产图与镜头、「第3集发布包」出封面文案、「改：女主改成冷面师姐」只改相关部分并查前后矛盾
  3. 资产先行：全季资产库先锁人物/场景/道具，再写分集剧本与导演手册，镜头提示词直接喂生图/生视频模型
  4. 内容尺度写在模板里，产出即带合规边界，不用每集重新提醒
- **安装**：`git clone https://github.com/zhanghao123vip/ai-manju-skills.git` 后把需要的题材文件夹复制到 `~/.claude/skills/`（或整段粘贴进任意聊天 AI）
- **怎么用它搞钱**：接漫剧代做/卖模板包：21 个题材就是 21 条赛道货架，客户给点子你交付企划+分集剧本+镜头提示词，生成成本留给客户或按集打包收费
- **来源**：[zhanghao123vip/ai-manju-skills](https://github.com/zhanghao123vip/ai-manju-skills) · ⭐1203（21 个 SKILL.md，单题材约 310 行已核验；MIT；2026-11-01 推送；GitHub `漫剧 skill` 关键词命中）

### A-cat-with-carrots/OnlyShot（AI 短剧工业流水线：先出分镜图再出视频，改图成本是视频的 1/18）
- **一句话**：一句粗糙想法走完市场情报→IP 简报→节奏地图→逐集脚本→80-150 张参考图库→分镜图→即梦出视频段→自动初剪（字幕+AI 标识）→上线前合规检查，出一集能发红果/抖音的竖屏短剧——适合认真做短剧、被抽卡成本烧过的人；没有即梦也能用轻量模式只跑剧本/分镜/prompt。
- **核心用法**：
  1. 先扫市场再动笔：联网看近 30 天红果/番茄/抖音热什么、避开衰退题材，真读 1-2 部爆款拆解，给 3 个选项菜单而不是直接甩报告
  2. 节奏地图精确到秒：每 grid 标 cold_open / twist / satisfaction / cliffhanger，36 grid × 4-10s 变奏
  3. 静态图先确认构图再出视频：分镜图 3 积分/张、视频段约 55 积分，关键 grid 生首尾帧锁过渡；沉淀 17 种即梦失败模式
  4. 成本先算后花：`--dry-run` 预估整集积分（作者实测 193 秒约 2,230 积分≈¥160，2026-05 单价）；自动初剪带对白字幕与每集 AI 标识
- **安装**：`git clone https://github.com/A-cat-with-carrots/OnlyShot ~/.claude/skills/ai-short-drama` 后重开 Claude Code
- **怎么用它搞钱**：接短剧整集代做：报价前先 dry-run 算清积分成本，分镜图确认把返工挡在最便宜的环节，一集一价不被抽卡吃掉利润
- **来源**：[A-cat-with-carrots/OnlyShot](https://github.com/A-cat-with-carrots/OnlyShot) · ⭐468（SKILL.md 717 行已核验；MIT；2026-11-12 推送；GitHub `短剧 skill` 关键词命中；积分单价为作者实测口径）

### Butter-Creatives/wrap-anything（Wrapped 年度回顾视频：数据进去，竖屏动画出来）
- **一句话**：把你的数据（CSV/JSON、收藏清单、照片片段）做成 Spotify Wrapped 式竖屏年度回顾动画：选风格（Spotify 同款复刻或自定义）、排场景（开场/大数字/Top 榜单/原型/结尾卡）、整支视频写成一个 p5.js sketch，预览页一键导出 1080x1920 60fps——适合年末给品牌、账号、客户做年终盘点内容的人。
- **核心用法**：
  1. 先喂数据再定风格：仓库带 2024/2025/2026 三年 Spotify 参考 sketch 与设计师模板，Agent 借代码不从零逆向
  2. 场景按 Wrapped 语法排：intro→big counts→spotlights→rankings→archetypes→end card，颜色/字体/文案都是可改常量
  3. 导出代码现成：预览页按钮直接录制成片，不用对着网页录屏；shader 特效与媒体形状混排
  4. 注意 Spotify 风格为戏仿复刻，商用交付建议换自定义外观避开品牌元素
- **安装**：`npx skills add Butter-Creatives/wrap-anything`（Claude Code/Codex/Cursor 通用，需 Node.js）
- **怎么用它搞钱**：年末接单窗口：给商家/博主做年度数据回顾片，数据现成、模板现成，卖的是排版与品牌定制；一支跑通后同模板批量换数据
- **来源**：[Butter-Creatives/wrap-anything](https://github.com/Butter-Creatives/wrap-anything) · ⭐419（SKILL.md 117 行已核验；MIT；2026-12-09 推送；GitHub 近 30 天新建视频 skill 关键词命中）

### kunchenguid/reav（逆向任何视频的手艺：先量数字，再谈感觉）
- **一句话**：给一条 YouTube 链接或本地视频文件，它实测每个切点、词、节拍与画面/声音的完成度（镜头数、平均镜长、分段节奏、切点对节拍、响度、画面遮蔽与运动量），产出带时间码证据的拆解报告与交互 studio，还能写一份让 Agent 照着做原创同款的 recipe 并用实测验收——适合拉片、复刻爆款、给客户讲清"这条为什么火"的人。
- **核心用法**：
  1. 先把问题钉死：宽泛的"拆一下"拆成 3-5 个问题，每问一个镜头（剪辑/机位/色彩/声音/字体/文案），按形态选向导（短视频先看剪辑+字体+文案，广告先看文案+剪辑）
  2. 数字先于画面：先读 summary 的实测量再看镜头表，每条结论标 measured / seen / inferred / unknown 并引时间码帧，盲审复核后才进报告
  3. 阅读预算分三档：Quick 只看摘要与镜头表、Standard 每问最多深看 3 处、Deep 不限（20 分钟以上先问），不假装看过未采样区间
  4. recipe 只借手法不搬素材：不把原片帧/声音/台词发给生成器，付费调用/下载/安装前先报价征得同意；本地优先，云端听音需明确授权
- **安装**：`npx skills add kunchenguid/reav -g`（需 Node 22+、uv、ffmpeg/ffprobe，doctor 会先体检并指出缺什么）
- **怎么用它搞钱**：卖爆款拆解报告：客户给对标片，你交付带时间码证据的手法拆解+可执行 recipe，比"我觉得节奏好"更能收咨询费；自己复刻选题时先量后拍少走弯路
- **来源**：[kunchenguid/reav](https://github.com/kunchenguid/reav) · ⭐433（skills/reav/SKILL.md 189 行已核验；MIT；2026-12-17 推送；GitHub `video editing skill` 关键词命中，相对昨日扫描的唯一全新面孔）

### Kianzzz/book-sales-video（图书带货视频：书名进去，可编辑初稿出来）
- **一句话**：从书名或飞书多维表格成稿出发，完成书籍核验、文案与语义分镜、豆包一次生成完整配音、Pexels 开场+AI 配图、双语字幕，最后装配进本机 OpenChatCut 成为全素材可编辑的初稿——适合做图书带货、知识付费推广视频的人（图书佣金高、退货低是这条赛道的共识）。
- **核心用法**：
  1. 两条输入路线：只给书名则原创文案，给飞书 Base 则读现成文案；同书多条记录必须让用户选，不默认读第一条
  2. 配音只生成一条完整音频，以真实音频时长统一对齐画面与字幕；字幕按标点与完整意群切分，不把下句的词切进上一条
  3. 主书揭示后书名+作者持续显示到结尾；所有素材以独立可编辑项进 OpenChatCut，不是压平的成片
  4. 首次运行自动预检软件/API/飞书只读权限，缺失项给中文安装授权指引，检查结果不输出任何密钥
- **安装**：`git clone https://github.com/Kianzzz/book-sales-video.git` 后复制到 `${CODEX_HOME:-$HOME/.codex}/skills/book-sales-video`
- **怎么用它搞钱**：图书带货号批量出片：书单进、初稿出，人工只做最后一遍审核；或接出版社/书商的带货视频代做，可编辑工程交付方便客户改价改话术
- **来源**：[Kianzzz/book-sales-video](https://github.com/Kianzzz/book-sales-video) · ⭐266（SKILL.md 257 行已核验；MIT；2026-08-10 推送；GitHub `带货 skill` 关键词命中）

### AzenYes/leaderai-media-toolkit（中文口播全链路：想法→口播稿→剪辑成片→知识讲解动画）
- **一句话**：3 个创作 skill 把中文自媒体口播做成流水线：口播文案（想法/选题→可直接开口录的逐字稿+执行方案）、口播剪辑（自录视频→粗剪去口误+动态 B-roll 讲解画面+圆环画中画+单行字幕成片）、知识讲解动画（选题→发光线描讲解动画 MP4+分平台标题文案+横竖 4K 封面）——适合做抖音/视频号/B站口播、知识号的人。
- **核心用法**：
  1. 口播文案先定受众与观看承诺再组织正文，给 3 个开头候选、标题封面、录制提示，交付纯口播 TXT 与执行方案 MD 分开存，改稿另存新版本不覆盖
  2. 口播剪辑用 FFmpeg+Whisper+Remotion：删口误/重复起句/无意义等待，有文案时严格按文案顺序保留最完整的一遍
  3. 讲解画面代码制作（Remotion/React/SVG/WebGL），人物缩成圆环画中画，竖版字幕上移到距底部约 1/3 处避开平台信息区
  4. 知识讲解动画无配音无素材：前 5 秒大字金句+发光片名卡，底部单行字幕即旁白，一句一变，附出处小字与双画幅 4K 封面
  5. 流程带审片打分与成片自检；字体/音效包首次使用自动下载（约 70–220MB，只下一次）
- **安装**：Claude Code 里 `/plugin marketplace add AzenYes/leaderai-media-toolkit` 后 `/plugin install leaderai-media-toolkit@leaderai`（中文 skill 名与 npx skills 不兼容，作者明说不要用 Skills CLI 装；Codex 等手动复制 skills/ 下整个文件夹）
- **怎么用它搞钱**：接知识口播代做单：客户给选题或自录原片，你交付逐字稿/成片/封面全套，横竖双版一次出，省的是剪辑包装的重复工时
- **来源**：[AzenYes/leaderai-media-toolkit](https://github.com/AzenYes/leaderai-media-toolkit) · ⭐319（3 个创作 SKILL.md 135–155 行已核验；MIT；2026-12-16 推送；GitHub `自媒体 skill` 关键词命中）

### Jackywxsz/motioncool（口播稿→全画布讲解动画：3 套免费画风，静帧确认再渲染）
- **一句话**：给一段口播稿，选画风（纸蓝手绘笔记/OS 波普拼贴/16-bit 像素 RPG 三套开源免费），先出开头/中段/结尾 3 张代表静帧+480px 手机可读性检查图，你点头后本地直出无水印 MP4——适合把概念、工具教程、步骤流程做成讲解动画的人（Pro 版 ¥59 解锁全 11 套画风与四画幅，免费版 16:9 够用）。
- **核心用法**：
  1. 两拍确认：第一拍一屏问清风格/画幅/角色/声音字幕（付费 TTS 先报预估费用），第二拍看 3 张静帧点头后直出成片，不再中途停顿
  2. 确定性渲染：分镜时间轴 window.TL + seek(t)，同一时刻画面可复现；后台静默跑跨序确定性校验、反幻灯片门禁、黑帧检查、响度复核，不过自动修复
  3. 角色模式二选一：中性几何导览员（可商用、按风格换肤）或纯图形；角色只在 30%–50% 关键镜出场
  4. 动画律法写死：动作不放慢、静止可以漂浮不行、字数超槽位换短词不缩字号、信息字大而疏朗
  5. 可导出 --nosub 无字幕版回剪映/CapCut 统一上字幕；本地需 Node 22+、ffmpeg、Chrome/Chromium
- **安装**：`npx skills add Jackywxsz/motioncool`（Claude Code/Codex/Cursor/Antigravity 通用）
- **怎么用它搞钱**：接讲解动画单：口播稿进、成片出，静帧确认把返工挡在渲染前，3 套画风就是 3 条产品线，Pro 一次买断解锁竖屏后覆盖短视频渠道
- **来源**：[Jackywxsz/motioncool](https://github.com/Jackywxsz/motioncool) · ⭐258（SKILL.md 83 行已核验；MIT 免费 3 套、Pro 付费解锁其余画风；2026-12-17 推送；GitHub `motion graphics skill` 关键词命中）

### Shouzhuo03/Shouzhuo-SFX-skill（代码动画自动配音效：读时间轴，程序化合成零素材费）
- **一句话**：读取 HTML/CSS、GSAP、Three.js、Canvas 动画代码或已导出 MP4 的时间轴与缓动曲线，识别关键动作，自动生成同步音效——内置 Click/Type/Select/Whoosh 四个零依赖 Python 合成引擎，输出立体声 WAV+时间表，可合入成片——适合做代码动效视频、口播包装，音效总靠手动对齐的人。
- **核心用法**：
  1. 把动画工程或 MP4 交给 Agent 加载 shouzhuo-sfx，它按动作与运动速度对齐音效波峰，不用逐帧听
  2. 音效全部程序化合成，不买素材包、没有版权问题；引擎刻意封顶 8 个，少而准、音色一致
  3. 输出 WAV 混音+cue sheet 时间表，合入 MP4 走 FFmpeg/FFprobe；也可直接用仓库 WAV 素材手动剪
  4. 只面向固定时间轴的代码动画，不做交互网页的实时点击音效，边界写明
- **安装**：`npx skills add Shouzhuo03/Shouzhuo-SFX-skill`（或 Python 3.9+ 直接跑 render_sfx.py 示例）
- **怎么用它搞钱**：给代码出片流水线补最后一公里：hyperframes/Remotion 成片自动配音效，交付质感从"无声 PPT 感"变"有声成片"，接单时是可感知的加分项
- **来源**：[Shouzhuo03/Shouzhuo-SFX-skill](https://github.com/Shouzhuo03/Shouzhuo-SFX-skill) · ⭐191（shouzhuo-sfx/SKILL.md 46 行已核验；MIT，代码与音频同许可；2026-12-04 推送；GitHub `自媒体 skill` 关键词命中）

### tt-a1i/archify（把想法/代码/流程变成可交互图解与讲解视频：11 万星的视觉解释器）
- **一句话**：一句话描述想法、计划或代码库，Agent 把它做成可探索的独立 HTML 图解（10 种图型：架构/流程/时序/数据流/状态/ERD/类图/树/时间线/瀑布），还能加引导式故事与 1080p 视频走查、一页纸 Explainer（结论先行）——适合做产品讲解、方案汇报、开源项目介绍、知识内容可视化的人。
- **核心用法**：
  1. 装好后直接描述需求：系统/流程/历史走原生图解，"做成一页/用页面讲"走 Explainer，结论先行、面板+原生图表
  2. 真代码库先追仓库证据再画图（Repository authoring），图上的每个节点能回到源码，不凭空编架构
  3. Architecture Diagnosis 把依赖画成放射星图+可旋转 3D，标耦合与重构范围；默认只提议、你点头才跑
  4. Story 模式给图解加分步走查与 1080p MP4/WebM 视频，同一份图解出静态图、SVG、视频三种交付
  5. 产物是自包含 HTML：深浅双主题、节点可点开探索，发给客户对方不用装任何东西就能看
- **安装**：`npx skills add tt-a1i/archify`（或让 Agent 读仓库 llms.txt 代装；Claude Code/Codex/Cursor/OpenCode 通用）
- **怎么用它搞钱**：接产品/方案可视化单：把客户的系统、流程、PR 变成可交互图解+讲解视频，交付物自带探索感，比静态 PPT 更容易被转发和收藏
- **来源**：[tt-a1i/archify](https://github.com/tt-a1i/archify) · ⭐114121（archify/SKILL.md 160 行已核验；Apache-2.0；2026-12-16 推送；GitHub `claude skills` 关键词命中）

### bangtutorial/bang-motion（浏览器动效不是 PPT：HTML+GSAP 做出真视频感的 promo/讲解片）
- **一句话**：用 HTML+CSS+GSAP（必要时 Three.js）在浏览器里做电影感 motion graphic——promo、片头、bumper、动态字体、16:9/9:16 讲解片——核心律法是"动起来像真视频，不是幻灯片"，单文件双击就能看、逐帧导出 MP4——适合做产品宣传片、频道片头、知识讲解动画的人。
- **核心用法**：
  1. 交付物只有一个 index.html：现代浏览器+CDN 即可播放，默认无播放器面板、自动播放循环，R 重播、Space 暂停，`?debug=1` 才出 scrub 面板
  2. 五种讲解风格（视觉新闻/卡通教育/拼贴等）先选风格再写代码，动效律法先于代码：节奏、缓动、镜头感按真视频标准，不做逐页淡入的 PPT 感
  3. 配音同步双路径：有 ffmpeg 用 silencedetect 切句界，没有就用仓库 vo-pauses.html 在浏览器里算 SEG/PARA，结果等价
  4. 导出逐帧渲染：export-frames.mjs 逐帧截图合成 MP4，避免录屏掉帧；无 Node 时退回录屏并明说代价
  5. 也可经 bridge/MCP 把讲解动画直接建进 After Effects，给已有 AE 工作流的人留出口
- **安装**：`npx skills add bangtutorial/bang-motion`（SKILL.md 为印尼语，律法与配方可直接让 Agent 执行；只需浏览器）
- **怎么用它搞钱**：接 promo/片头/讲解动画单：单文件交付、改字改色不用重渲整片，客户双击就能预览，迭代成本远低于 AE 工程往返
- **来源**：[bangtutorial/bang-motion](https://github.com/bangtutorial/bang-motion) · ⭐3976（SKILL.md 551 行已核验；MIT；2026-09-15 推送；GitHub `explainer video skill` 关键词命中）

### fahniazz/claude-shorts-skills（代码渲染卡通/Minecraft 短剧：有 180 万播放的真实频道在用）
- **一句话**：4 个 skill 在自己电脑上做竖屏短剧——3D 世界里的 2D 卡通故事短片、逐词同步字幕绿幕条、Minecraft 短剧脚本三公式、代码直渲 Minecraft 故事视频——不用 AI 视频生成器，three.js+Remotion 逐帧渲染，已有频道靠它跑出单条 180 万播放——适合做无脸故事号、Shorts/TikTok 批量短剧的人。
- **核心用法**：
  1. cartoon-3d-short：55–70 秒竖屏故事，四种画风（手绘/PBR/纸艺/Minecraft 体素），脚本公式、配音、镜头表、表演预设、混音、QA 评审 Agent、终渲一条龙
  2. 故事与角色必须原创：参考频道只学风格，绝不抄脚本/角色/镜头，旁白里不提参考频道名
  3. captions 单独出逐词同步字幕绿幕（或 ProRes alpha）片段，避开 Shorts UI 安全区，字幕不烧进画面
  4. minecraft-shorts 三公式写脚本（"What happens if…"/进化阶梯/防御级联），带选题侦察、脚本批评、Gemini 事实核查与 7 天数据复盘环
  5. minecraft-story 默认纯代码渲染（不用真开游戏）：VO 锁定、逐世界镜头表、并行建景 Agent、数值站位门禁、2K 60fps
- **安装**：`npx skills add fahniazz/claude-shorts-skills`（本机 three.js+Remotion 渲染，无生成 API 费）
- **怎么用它搞钱**：跑无脸故事号矩阵：公式化脚本+代码渲染把单条成本压到审稿时间，180 万播放的频道样本证明这条赛道有真实流量
- **来源**：[fahniazz/claude-shorts-skills](https://github.com/fahniazz/claude-shorts-skills) · ⭐1110（4 个 SKILL.md，cartoon-3d-short 109 行已核验；MIT；2026-12-15 推送；GitHub `shorts skill` 关键词命中）

### chengyi-ai/native-subtitle-quote-image（视频字幕长图：原生字幕取自画面像素，不 OCR 重绘）
- **一句话**：把一段视频做成 3:4 字幕金句长图，两种模式严格分开——原生字幕直接裁切画面里已烧录的字幕像素（不识别、不重绘、不改写），脚本字幕把你审核过的台词/翻译绘制到真实帧上并标明后期字幕——适合做影视/访谈金句图、小红书图文、长视频选题配图的人。
- **核心用法**：
  1. 先定模式：关掉播放器 CC 后截图里仍有字幕才走原生模式；没有烧录字幕但要排台词走脚本模式，不许默默切换、不许拿脚本字幕冒充原字幕
  2. 本地视频或有权处理的在线视频进来，先文字稿定位选题选句，再精确取帧、紧凑裁切、拼图，字幕条之间无空隙、主图约占 70%
  3. YouTube 等 URL 走 yt-dlp 包装脚本：字幕与视频分两条命令下、按 AV1→VP9→H.264 择优、下载后自检分辨率与解码，403/429 有上限退避并写尝试日志
  4. 脚本模式台词必须能回到原视频/稿件复核，不编造人名、数据、引语或翻译
  5. 逐张质检后出 JPG，可按内容布局或指定比例（3:4 或保留原比例）
- **安装**：`npx skills add chengyi-ai/native-subtitle-quote-image`（Agent 里一句话调用，也可直接跑仓库 Python 脚本）
- **怎么用它搞钱**：接金句长图/图文号配图单：一条长视频拆多张可发小红书/公众号的长图，原生字幕保真不翻车，批量选题配图边际成本低
- **来源**：[chengyi-ai/native-subtitle-quote-image](https://github.com/chengyi-ai/native-subtitle-quote-image) · ⭐3063（SKILL.md 312 行已核验；MIT；2026-12-09 推送；GitHub `subtitle skill` 关键词命中）

### doorlessai/explainer-video（100+ 爆款频道风格纯代码复刻：Three.js/Canvas，零生成费）
- **一句话**：把 Vox、Kurzgesagt、Fern、3Blue1Brown 等 100+ YouTube 讲解频道的视觉风格做成 132 个确定性代码模板（Three.js/WebGL/Canvas），一句话选题出 1080p 成片，文字数字不糊、改一词不用重抽——适合做无脸讲解号、SaaS/开源项目发布视频、Shorts 的人。
- **核心用法**：
  1. 按选题匹配模板（8 类：100+ 频道风格 + 32 个开发者发布/CLI/Shorts 模板），读对应 `STYLE.md` 与 demo 当质量标杆，先定 16:9 还是 9:16
  2. 留存优先写旁白与镜头表：0–3.5 秒先给视觉悖论/硬数字/反直觉对比，不做泛泛开场
  3. 每场景按双画幅安全区写，一套代码同时出横竖版
  4. 神经 TTS + 字幕 + Foley 音效 + -14 LUFS 母带，自动双画幅 readcheck QA 查元素重叠
  5. 零配置捷径：`npx explainer-video <owner/repo>` 直接把 GitHub 仓库做成 3D 发布视频
- **安装**：`npx skills add doorlessai/explainer-video`（本地渲染，无图片/视频生成 API 费）
- **怎么用它搞钱**：接开源项目/SaaS 发布视频与无脸讲解号代运营：模板选风格、代码渲染保文字准确，单条成本压到只剩审稿时间
- **来源**：[doorlessai/explainer-video](https://github.com/doorlessai/explainer-video) · ⭐6477（SKILL.md 77 行已核验，132 模板在 styles/；MIT；2026-12-06 建仓、12-14 推送；GitHub `explainer video skill` 关键词命中）

### Agents365-ai/video-podcast-maker（中文口播讲解片：脚本→配音→Remotion，音频当主时钟）
- **一句话**：给一个选题出带旁白的讲解片，专为中文口播打磨：分节脚本先过审、Azure TTS 逐节合成、发音层把数字/版本号/缩写转成口语读法而字幕保留原文、画面入场锚定字幕 cue——适合做知识讲解/播客视频号、嫌 TTS 读错数字和画面对不上话的人。
- **核心用法**：
  1. 写分节脚本 `podcast.txt`（`[SECTION:name]` 标记，按口语中文规则写），强制人工审稿门，过了才合成音频
  2. `scripts/tts.py` 逐节合成并拼接，产出 wav + 标点锚定字幕 srt + `timing.json` + `cues.json`；发音层处理多音字、数字、缩写的读法
  3. 一条视频一个 Remotion 组件，时序以音频为 master clock，元素入场锚在 cues 上，不靠手估秒数
  4. 可选视觉阶段 `video-director`：用 2–6 秒镜头表替代“一节一页幻灯”，镜头锚定字幕 cue，按素材类型选来源（终端/网页录制、实拍、生成片段、Manim、动效字）
  5. 每节抽一帧静图审计，Studio 预览过门再渲染 1080p/4K MP4，可附 BGM、封面与发布信息
- **安装**：`git clone https://github.com/Agents365-ai/video-podcast-maker.git ~/skills-src/video-podcast-maker` 后把 `skills/video-podcast-maker-lite` 软链到 agent 的 skills 目录（需 Azure Speech key、ffmpeg、Node 18+、一个 Remotion 工程；显式调用 `/video-podcast-maker-lite <选题>`）
- **怎么用它搞钱**：接知识号/企业讲解片单：脚本审稿门+发音层+静图审计三道门把返工压在便宜阶段，批量出片时每条只审脚本和预览
- **来源**：[Agents365-ai/video-podcast-maker](https://github.com/Agents365-ai/video-podcast-maker) · ⭐1765（2 个 SKILL.md，video-director 171 行已核验；MIT；2026-12-13 推送；GitHub `remotion skill` / `explainer video skill` 关键词命中）

### 0xsline/OpenChatCut（本地可编辑时间线：Agent 剪的每刀都落在真轨道上）
- **一句话**：开源本地优先的 Agent 原生剪辑器，区别于“生成一条改不了的视频”：Agent 的每次编辑都写进真实轨道、片段、转场、字幕与特效，你能接着手剪、撤销、存版本或换个 Agent 继续——适合口播/访谈/带货短视频要批量剪又要留可编辑工程的人。
- **核心用法**：
  1. 装桌面版（macOS/Windows/Linux 安装包在 Releases，早期构建未签名需手动放行）或源码运行，先启动编辑器再连 MCP（默认 `http://localhost:5199/api/external-mcp/mcp`）
  2. `npx skills add 0xsline/OpenChatCut --skill openchatcut` 装外部入口 skill，专门剪辑指导由编辑器内 `load_skill` 按需加载（31 个 SKILL.md：卡点混剪、电商产品混剪、解说片等）
  3. 编辑走会话制：`begin_edit_session` 开草稿，默认 manual 审批——Agent 提完整方案，你在编辑器里点头才应用
  4. 文字驱动剪辑：词级转录、删口误/停顿/重复、说话人区分、字幕联动；人像分割+人脸安全区让字幕自动避开人脸
  5. 导出 MP4/音频/字幕/FCPXML/完整工程数据，工程可交回人工或另一个 Agent
- **安装**：`npx skills add 0xsline/OpenChatCut --skill openchatcut`（另需装 OpenChatCut 桌面版并启动）
- **怎么用它搞钱**：接批量口播/带货剪辑单：Agent 出草稿、你只审方案，交付的是可改工程不是一次性成片，客户改一版不用重剪
- **来源**：[0xsline/OpenChatCut](https://github.com/0xsline/OpenChatCut) · ⭐3807（31 个 SKILL.md，入口 SKILL.md 62 行已核验；⚠️ AGPL-3.0，商用分发注意传染性；2026-12-13 推送；GitHub `ai video skill` 关键词命中）

### haidrrrry/claude-remotion-skill（治 Remotion 的 AI 味：动效手艺十条铁律）
- **一句话**：专治代码做视频的“AI 通用感”——线性缓动、纯透明度淡入、同时入场、平色无质感，十条不可协商的动效规则把 Remotion 片子拉到专业水准——适合用代码做 Reel/Short/发布片/Logo 动画、嫌成片太素的人。
- **核心用法**：
  1. 先定范围：时长、fps（默认 30）、尺寸（竖屏 1080×1920 / 横屏 1920×1080）、已有素材、新建还是改旧工程；改旧工程先通读 src/ 并修掉违规再加功能
  2. 十条铁律全程生效：永不用线性插值（入场优先 spring）、入场 2–3 个属性一起动、所有元素 3–6 帧错峰、出场比入场快、每场景五层堆叠（背景网格→素材→图形字→调色→颗粒暗角）
  3. 静图必加 Ken Burns 慢推、视频素材用 OffthreadVideo、停留超 2 秒的元素加呼吸微动、所有时序由 fps 推导、主题色/缓动只放一个 theme 对象
  4. 场景节奏 HIT→停留 15–20 帧→build→HIT，前 15 帧必须有东西在动，90 帧内必出新视觉元素
  5. 渲染后抽帧亲眼看、改、再渲染，循环强制——没验过的渲染不许交付
- **安装**：`npx skills add haidrrrry/claude-remotion-skill`
- **怎么用它搞钱**：接品牌短片/发布片单：同样的 Remotion 管线，动效质感就是报价差；或给自己的产品做 launch Reel，告别一眼 AI 的廉价感
- **来源**：[haidrrrry/claude-remotion-skill](https://github.com/haidrrrry/claude-remotion-skill) · ⭐2000（SKILL.md 136 行已核验；MIT；2026-12-08 推送；GitHub `video editing skill` 关键词命中）

### JamesDimachkie/make-the-film（一句话短片的工作法：先做出能看的，再谈好坏）
- **一句话**：57 行管住 Agent 做短片的方法、把创意全留给创作者：先找到“发生什么”、用最小测试验最大疑问、尽快出带声粗剪、逐处看逐处改、交付前量测+眼测双验——适合接一句话 brief 的发布片/片头/showreel，要成片能看完的人。
- **核心用法**：
  1. 先说清片子：主体是什么、它身上发生什么、结尾什么变了——两句话说不清就还没想好；同时找到本机能跑通的一条出图路线
  2. 最大疑问先做最小测试：最没把握的衔接/效果先单独验，看结果再决定，不整片赌
  3. 尽快出 workprint：全片从头到尾带声、同一时钟，静帧时间线/小尺寸/慢渲染都算，先有能看的再优化
  4. 专看易碎处：首帧、末帧、每个接缝、快速运动全尺寸、小字可读性；每处毛病先说清观众会错过什么，再只改致因部分
  5. 交付双验：量测（能解码、时长对、声画齐、音量有余量）+ 眼测（从成片解码抽帧看）；连可编辑源文件一起交，说清验了什么、没验什么
- **安装**：`npx skills add JamesDimachkie/make-the-film`
- **怎么用它搞钱**：接一句话 brief 的短片单：workprint 先行让客户早看早改，返工成本压在便宜阶段；或给自己的产品做 showreel，一条片子证明手艺
- **来源**：[JamesDimachkie/make-the-film](https://github.com/JamesDimachkie/make-the-film) · ⭐1026（SKILL.md 57 行已核验，作者称由 36,000 词版精简而来、盲测胜出；Apache-2.0；2026-12-06 推送；GitHub `short video skill` 关键词命中）

### talsiach/take-one（一句话出片：十二个工种的代码渲染短片工作室）
- **一句话**：一句话需求变成一条代码渲染的成片：策略/创意总监/编剧/配音指导/美术/分镜/摄影/作曲/音效/剪辑/审片/社媒文案十二个工种轮着干，发布视频、产品讲解、MV、品牌片都能做——适合独立开发者与小团队上线要一条能发的片子、又不想抽卡的人。
- **核心用法**：
  1. `npx skills add talsiach/take-one -g -a claude-code` 装好，再跑 doctor 脚本查本机缺什么；一句话说清想要什么片子
  2. 先选路线再花钱：代码渲染、写实图片、视频模型动镜头三条路线先报价（含价格），花钱/积分/重用量之前必先问你
  3. 选一口气跑到首版成片、或分阶段陪跑；品牌先从官网学，不编造你没给的宣称、数字和链接
  4. 网页逐帧画、headless Chrome 抓帧、ffmpeg 合成 MP4；真人脸/实拍/音频才外请图片、视频、音乐模型
  5. 成片先由一个全新审片员按标准打分，再给你本地审片室：点哪一帧留哪条意见，每轮意见变成下一版
- **安装**：`npx skills add talsiach/take-one -g -a claude-code`
- **怎么用它搞钱**：接产品发布/讲解视频单：一句话进、成片出，先报价后开工、审片室收意见，交付像个小工作室；或给自己的产品上线配 launch video，省外包排期
- **来源**：[talsiach/take-one](https://github.com/talsiach/take-one) · ⭐591（SKILL.md 260 行已核验；MIT；2026-12-08 推送；GitHub `video editing skill` 关键词命中）

### Alisa0808/vox-director（Vox 纸拼贴讲解片：一个选题一条成片）
- **一句话**：一个选题做成 Vox 式撕纸拼贴讲解/广告片：脚本、拼贴关键帧、动效、配音、音乐、字幕全自动——适合做知识讲解、产品广告、人物致敬短片，要那种大字报式拼贴感的人。
- **核心用法**：
  1. 先备 Atlas Cloud API key + 本地 ffmpeg + Python Pillow；三种输入选一：纯选题、真人口播视频、或一张人物/产品照片锚进拼贴
  2. 先选叙事弧（时间线/问题-煽动-解决/原理解释/逆袭等），写 beats.json：第 1 拍大标题必须是 3 秒内钩子，30 秒 6–8 拍、60 秒 10–12 拍，每拍拆宽+特写两镜
  3. 拼贴感生在生图步：每拍先做成一张完整的撕纸拼贴海报（撕边、胶带、半调网点、粗体大字），图不 rich 后面救不回来——写提示词前先读它的 prompt-guide
  4. 动效后加：默认视频模型让整张海报活起来；要逐件拼装的戏剧感，就切件走本地关键帧引擎
  5. 配音、音乐、字幕本地 ffmpeg 合成；每阶段一个脚本、共用一份 beats.json，改哪拍重跑哪拍
- **安装**：`git clone https://github.com/Alisa0808/vox-director.git ~/.claude/skills/vox-director`（需 Atlas Cloud API key，生成费用按该平台计）
- **怎么用它搞钱**：接 Vox 风讲解/广告单：选题进、成片出，拼贴风自带停留率；或批量做知识号、产品种草号，一套 beats 流程换选题复用
- **来源**：[Alisa0808/vox-director](https://github.com/Alisa0808/vox-director) · ⭐3763（SKILL.md 331 行已核验；MIT；2026-10-05 推送；GitHub `ai video skill` 关键词命中；注：生成走 Atlas Cloud API，需自备 key）

### cclank/lanshu-create-ai-presenter-video（数字人/十二种风格讲解片：配音是主时钟）
- **一句话**：选题或成稿做成可直接发布的讲解片：授权真人形象领讲的数字人口播，或无真人的十二种讲解风格（留白/科技感/手帐/立体书/波普漫画/黏土小城/黑板报等）——适合做科普、课程、产品讲解，要成片可验收的人。
- **核心用法**：
  1. 先选路线并记录：数字人路线要你给授权成人形象图，风格路线只要选题/稿子、只花配音钱；竖屏需求不等于选数字人，风格路线是 16:9，别被默认带偏
  2. 最终配音是主时钟：数字人动作、字幕、关键词图形、剪切点、总时长全跟配音走；你已录好的配音锁死不重录
  3. 风格先看画廊再定（九种视觉+三种叙事），分镜批准后再生成；换风格重做时保留脚本与锁定配音，不重复花配音钱
  4. 模型与供应商按能力选、每单记录实际选择，不绑死一家；续做/改稿/修字幕/修口型/重导出都在同一 job 里走
  5. 它只做讲解片：宣传片/广告/素材混剪会明说不做，最多 offer 产品讲解版
- **安装**：`git clone https://github.com/cclank/lanshu-create-ai-presenter-video.git` 后按 README 装进 Codex/Claude（需 Python 3.9+、FFmpeg；远程配音与数字人生成需自备供应商凭证）
- **怎么用它搞钱**：接科普/课程讲解片单：十二种风格当菜单给客户选，配音主时钟保交付质量；或自己做知识号，风格统一成账号识别度
- **来源**：[cclank/lanshu-create-ai-presenter-video](https://github.com/cclank/lanshu-create-ai-presenter-video) · ⭐3167（SKILL.md 215 行已核验；MIT；2026-11-26 推送；GitHub `ai video skill` 关键词命中）

### threerocks/article2media（一稿多发：文章/视频一键变小红书+公众号+口播）
- **一句话**：一篇文章或一条视频一键做成中文视觉内容全套：小红书卡片、杂志长图、公众号排版、AI 配音口播短视频、白板论证、漫画，10 个能力可单独用也可组装——适合一稿多发的内容创作者与代运营。
- **核心用法**：
  1. 丢输入进来：X 长文/网页/公众号/本地 Markdown，或抖音/B站/YouTube 链接、本地音视频、字幕文件
  2. 选组合或让它按推荐走：总结长图（默认）、小红书总结、公众号排版/总结、外文搬运、视频→逐字稿→长图或卡片、一稿多发、文章→口播视频
  3. 能力之间只用工作目录文件交接（article.md→content.json→成品），每步可单独重跑，不整链重来
  4. 卡片比例 3:4/4:5/1:1/9:16 可选，13 套主推主题不指定按内容选；原文模式一字不改、改写模式先总结再排版
  5. 口播视频出 1080×1920 竖屏讲解；交付前自动验收，零 npm 依赖
- **安装**：`npx skills add threerocks/article2media -g -a claude-code -a codex -y`
- **怎么用它搞钱**：接一稿多发代运营单：一篇长文同时交小红书、公众号、口播视频三份成品，按平台数收费；或把自己的爆款长文/视频批量转成多平台资产
- **来源**：[threerocks/article2media](https://github.com/threerocks/article2media) · ⭐744（主 SKILL.md 99 行已核验，10 个子 skill；MIT；2026-11-23 推送；X @haoge6699 2026-12-12 推荐引入，GitHub `xiaohongshu skill` 关键词同日命中）

### lonely-dance-lab/one-person-video-studio（一人工作室防抽卡 SOP：8 道门指挥 ChatCut 出片）
- **一句话**：一人内容工作室的 AI 视频工程化防抽卡 SOP：让任意 Agent 按 8 道门指挥本机 ChatCut 一步步出片——先报价后生成，问题解决在最便宜的步骤，贵的步骤只跑一次——适合一个人做号、怕抽卡烧积分的人。
- **核心用法**：
  1. `npx skills add lonely-dance-lab/one-person-video-studio` 装好；起点三选一：有参考视频就学它的玩法、没参考先看账号数据找方向、只有一个想法就让 Agent 帮你变成方案
  2. 每道门结束都停下汇报等确认：这一步做了什么、花了多少积分/已花总额/余额、自查结果、请你亲自检查的 2–4 个点、需要你拍板的决定——用户没说继续就不进下一门
  3. 花积分之前先报价：生图/生视频/生音频前先拿实时报价，连同当前余额与预算上限一起报；报价超预算立刻停，给降级办法（缩短时长、降档、先出低清样片）
  4. 8 道门按顺序走：Gate 0 查连接余额 → Gate 1 选方向写逐秒脚本与预算 → Gate 2 母版（人物/产品多视图锁造型）→ Gate 3 关键帧 → Gate 4 生成视频 → Gate 5 合成动效配乐 → Gate 6 导出封面 → Gate 7 复盘；每道门更新项目记录.md，断了也能接着做
  5. 质检看原图、看完整带声视频；返工只动出问题那一层（主体走样回 Gate 3 改关键帧）；重生之前先诊断原因与这次改了什么
- **安装**：`npx skills add lonely-dance-lab/one-person-video-studio`（需本机 ChatCut 及生成积分；本 skill 只管顺序/关卡/验收，具体生图/生视频/配音走 ChatCut 自带 skill）
- **怎么用它搞钱**：接一人工作室出片单：先报价后生成、问题解决在便宜步骤，成本可控就是报价的底气；或自己批量出片，8 道门把抽卡浪费压到最低
- **来源**：[lonely-dance-lab/one-person-video-studio](https://github.com/lonely-dance-lab/one-person-video-studio) · ⭐102（SKILL.md 161 行已核验；MIT；2026-12-09 推送；X @QCTCH 2026-12-11 转推 @Lonely__MH 12-09《一人自媒体工作室保姆级教程》引入；注：须接 ChatCut 本机应用与生成积分，真人口播/数字人讲解走 ChatCut 另两个 skill，不在本条范围）

### Frio99/muse-ugc-skills（Muse 真人感 UGC 广告：台词→定妆→分镜→成片）
- **一句话**：用 Muse 做真人感 AI UGC 视频：台词脚本→参考角色反推→定妆母图→分镜视频脚本→首帧→Muse 生成→剪辑成片，一步一步带你做——适合带货广告、起号内容、App 推广，要的就是“像真人随手拍”的感觉。
- **核心用法**：
  1. `npx skills add Frio99/muse-ugc-skills -g` 装好；第 0 步先选手动（零配置）还是自动（进阶），建项目文件夹
  2. 台词脚本用户定：视频目的、给谁看、说什么、用什么结构、分镜怎么切，agent 提问引导、审核能不能拍出来
  3. 参考角色反推 + 定妆母图：找参考、反推提示词、做定妆母图（ref/master.png）；不露脸的开箱/演示可跳过这步，首帧直接用产品图
  4. 按分镜做首帧（frames/），手动在 Muse 网页一段段生成、或自动走 muse2api 多段一起生成；花钱前先报数
  5. 剪辑成片：手动按剪辑单在 CapCut 照着剪、或交给 Hypit 官方 Skill 自动剪；审片用 scripts/review_sheet.py 抽帧对比，每步更新 progress.md，隔几天回来先读它
- **安装**：`npx skills add Frio99/muse-ugc-skills -g`（手动模式零配置：Nano Banana Pro 网页生图 + Muse 网页生成视频 + CapCut 剪辑；自动模式需自带 Gemini API Key 或部署 muse2api）
- **怎么用它搞钱**：接真人感 UGC 广告单：X 实测北美冲饮广告 6 镜头 2 分钟出片，按条收费；或自己给 App/品牌批量做起号内容与带货视频
- **来源**：[Frio99/muse-ugc-skills](https://github.com/Frio99/muse-ugc-skills) · ⭐203（skills/muse-ugc-video/SKILL.md 108 行已核验；MIT；2026-12-05 推送；X @Karloeb0 2026-12-11 Muse 真人 UGC 广告流程引入；注：视频生成走 Meta Muse，另含 photo-reverse-prompt 子 skill）

### hypit-ai/hypit（导演+制片一体化的视频 Agent 平台：Brief→参考拆解→SVML 成片）
- **一句话**：导演+制片一体化的视频 Agent 平台：Brief 定方向→看参考片拆解为什么抓人→用 SVML/SVS 把图片/视频/音频模型拼成片→Runtime 渲染，不收座位费、不按渲染收费、不打水印——适合要导演级 AI 视频、自己掌控成片质量的人。
- **核心用法**：
  1. `npx skills add hypit-ai/hypit -g` 装 skill；首次使用时 agent 会检查 Hypit 可执行文件并帮你准备好，项目放哪都行
  2. 先给 Brief：要什么片子、给谁看、什么感觉——Brief 是全程的方向盘，缺什么 agent 会追问，不闷头瞎做
  3. 有参考片先给参考片：agent 会看片、逐帧拆解，弄清它为什么抓人，再定自己片子的美学和技术选择
  4. 素材按需调用图片/视频/音频模型，写成 SVML/SVS 组件拼成片；Runtime 跑渲染，耗时步骤会随时汇报进度和卡点
  5. 模型服务自选：推荐 HypiHub 托管，也可用自己的 API 或本地模型；Hypit 本身不收座位费、不按渲染收费、不打水印
- **安装**：`npx skills add hypit-ai/hypit -g`（首次使用时 agent 帮你准备 Hypit 可执行文件；模型服务走 HypiHub 或自备 API/本地模型，费用按模型服务方计）
- **怎么用它搞钱**：接 AI 广告/宣传片导演单：Brief→参考拆解→成片一条龙，导演方法是报价的底气；或自己批量做产品演示/种草视频，平台不收渲染费，成本只有模型调用
- **来源**：[hypit-ai/hypit](https://github.com/hypit-ai/hypit) · ⭐33533（SKILL.md 328 行已核验；⚠️ 改版 Apache-2.0：自家商用可用，多租户/对外托管服务需另购商业许可；2026-12-09 推送；X @bagelunit 2026-12-10 视频 Skill 星数排行第 3 名）

### latent-spaces/brag（/brag：读项目代码直接出产品发布视频）
- **一句话**：把你正在做的项目代码直接变成一条精致的发布视频：读代码懂产品→想概念→写脚本分镜→交给 Hyperframes 渲染→连推广文案一起出——适合独立开发者/小团队上线时要一条能发的 launch video 的人。
- **核心用法**：
  1. Claude Code 里 `/plugin marketplace add latent-spaces/brag` 后 `/plugin install brag@brag`（Codex 走 `codex plugin marketplace add latent-spaces/brag`）
  2. 在项目里直接 `/brag`：它读你的代码理解产品，不用给网址也不用截图
  3. 可加调子：`/brag --tone chaotic`、`/brag --format vertical`，或一句话描述想要的感觉；要配音加 `--voice`
  4. 它先出概念→脚本→分镜，再把成片 brief 交给 Hyperframes 渲染，最后校验成片并写好推广文案
  5. 模型是 Opus 5.5 / Sonnet 5.5 / Fable 5.2 时自动切到轻量版 brag-slim（自己搭全片）；要完整版加 `--full`
- **安装**：Claude Code：`/plugin marketplace add latent-spaces/brag` 后 `/plugin install brag@brag`；只装轻量版：`npx skills add https://github.com/latent-spaces/brag --skill brag-slim`
- **怎么用它搞钱**：接产品发布视频代工：独立开发者/小团队上线缺一条推广片，按条收费；或自己每个产品上线都发一条 launch video，代码直出不用拍素材
- **来源**：[latent-spaces/brag](https://github.com/latent-spaces/brag) · ⭐24877（SKILL.md 181 行已核验；MIT；2026-11-15 推送；X @sophie_launch 2026-12-10「12 个 Agent Skills」榜单引入；注：与库内 Hyperframes 产品发布视频子 skill 不同——brag 读代码不要网址、另附推广文案与轻量版 brag-slim）

### MakeMyClip/editor（本地离线剪辑器：FFmpeg+whisper 剪静音/删词/转竖屏/导出 FCP 工程）
- **一句话**：本地离线的 agent 剪辑器：FFmpeg + whisper.cpp 驱动，不用 API key、不用生成模型——剪静音、按文稿删词、加字幕、转竖屏、响度归一，最后还能导出 Final Cut / Premiere 工程接着精剪——适合口播/教程/播客剪辑要快、要离线、要可控的人。
- **核心用法**：
  1. `npx skills add MakeMyClip/editor` 装好；首次使用自动下载 clip CLI（npx 拉取，之后缓存），不用全局安装、不用配 MCP
  2. 先 `npx -y @makemyclip/editor ingest <视频>` 探查素材：时长、音轨、字幕轨道一次看清
  3. 按文稿剪：转录后直接删词删句、剪掉静音和重复 take，时间线每次改动都可撤销
  4. 一句话出竖屏：9:16 / 1:1 / 4:5 一键转制，标题卡、缩放、Ken Burns 直接加
  5. 要进专业软件接着剪：导出 FCPXML / XML 工程给 Final Cut Pro、DaVinci、Premiere；响度归一化一步到位
- **安装**：`npx skills add MakeMyClip/editor`（需 Node 24+；FFmpeg 首次自动下载；转录功能需自装 whisper.cpp + 模型文件）
- **怎么用它搞钱**：接口播/教程/播客剪辑单：本地离线零模型成本，按条收费全是利润；或自己批量剪长视频出 Shorts/Reels，竖屏转制一次搞定
- **来源**：[MakeMyClip/editor](https://github.com/MakeMyClip/editor) · ⭐140（SKILL.md 391 行已核验；MIT；2026-12-07 推送；X @pielab_ai 2026-12-10 Skill 日报视频·音频·字幕主题引入）

### kar2phi/video-lens（YouTube 变 HTML 研究报告：摘要+要点+时间戳目录+资料库）
- **一句话**：把一条 YouTube 变成一份能发、能存、能检索的 HTML 研究报告：拉字幕→写摘要→要点+时间戳目录→渲染成页，还能建自己的视频资料库——适合拆爆款、做选题研究、追行业视频的人。
- **核心用法**：
  1. `npx skills add kar2phi/video-lens`（一次装三个 skills）；第一次用时它会问你要不要装 Python 依赖，都装进自己的 venv，不动系统 Python
  2. 丢一条 YouTube 链接或 11 位视频 ID：先拉字幕（无字幕自动 fallback 本地 Whisper 转录），再拉章节/简介/元数据
  3. 它通读全文再写：摘要、要点、时间戳大纲、标签，绝不凭印象补没看过的部分
  4. 渲染成 HTML 报告：左边视频+大纲、右边摘要+要点，点时间戳直接跳到对应片段
  5. 要分享就发未公开链接；要复用就进资料库建索引，下次直接搜
- **安装**：`npx skills add kar2phi/video-lens`（需 Python 3.10+；首次使用时询问后自动装 youtube-transcript-api / yt-dlp 到专属 venv；无字幕视频本地转录需 mlx-whisper，仅 Apple Silicon）
- **怎么用它搞钱**：接爆款拆解/竞品研究单：一条长视频变结构化报告，按份收费；或自己建赛道视频资料库，选题时直接翻旧报告不用重看片
- **来源**：[kar2phi/video-lens](https://github.com/kar2phi/video-lens) · ⭐174（SKILL.md 290 行已核验；MIT；2026-11-27 推送；X @pielab_ai 2026-12-10 Skill 日报视频·音频·字幕主题引入；注：与库内 video-recap-skills（看片做解说成片）不同，这是看片做研究报告，不生产视频）

### vidu Text-to-Video
- **一句话**：调 Vidu 官方 API 做文生视频 / 图生视频 / 首尾帧视频，适合想用代码批量产 AI 短片的人
- **核心用法**：
  1. 先定可复用元素：`vidu-cli element create --name "角色A" --image /path/a.png` 把主角做成可复用素材（返回 id/version），解决多镜人物崩坏
  2. 提交异步任务：`vidu-cli task submit --type character2video --prompt "[@角色A] walks into office" --material "角色A:ID:VERSION" --duration 5`，拿到 task_id
  3. 轮询下载：`vidu-cli task get <task_id> -o <dir>`，成功即落盘
  4. 所有命令走 argv 数组直接传参，不包 shell 字符串；图片任务 `--duration 0`，视频任务查 `references/parameters.md` 定时长
- **安装**：`npx skills add shengshu-ai/vidu-skills && npm install -g vidu-cli@latest`（需 VIDU_TOKEN）
- **怎么用它搞钱**：批量产竖屏短剧发抖音 / 视频号跑流量分成；或接"AI 短片代做"单，一条片子=多次 API 调用，成本透明好报价
- **来源**：[shengshu-ai/vidu-skills](https://github.com/shengshu-ai/vidu-skills) · ⭐86

### vidu Lip Sync
- **一句话**：让视频里的人物对上指定音频的口型，适合做数字人口播 / 翻译视频的人
- **核心用法**：
  1. 准备好人物视频 + 目标音频（TTS 生成或真人录音）
  2. 走 `vidu-cli task lip-sync` 提交对口型任务（与 submit 同一套异步模型：拿 task_id 再 poll）
  3. 音频建议先用 `vidu-cli task tts --prompt "旁白文本" --voice-id "Chinese (Mandarin)_Gentleman"` 生成，注意参数是 `--voice-id` 不是 `--voice`
  4. 下载后检查口型同步率，不行换模型版本重提（查 `references/parameters.md` 的模型矩阵）
- **安装**：`npx skills add shengshu-ai/vidu-skills && npm install -g vidu-cli@latest`（需 VIDU_TOKEN）
- **怎么用它搞钱**：做"真人不出镜"的口播账号；或接多语言视频翻译单（配目标语言音频 + lip-sync，比重新拍便宜 90%）
- **来源**：[shengshu-ai/vidu-skills](https://github.com/shengshu-ai/vidu-skills) · ⭐86

### vidu Video Compose
- **一句话**：把多个视频片段按时间线拼成成片（含转场 / 字幕），适合做 AI 短剧最后组装的人
- **核心用法**：
  1. 先读 `references/compose.md`——拼片 timeline JSON 有固定结构，不能凭感觉写
  2. 用 `vidu-cli task compose --timeline <json>` 提交，json 里排好每个片段的顺序、时长、转场
  3. 同一套异步流程：task_id → `vidu-cli task get` 轮询 → 下载；字幕会以 subtitle JSON 一起下
  4. 报错只看 JSON 字段原文，不要猜原因；`references/errors_and_retry.md` 有重试策略
- **安装**：`npx skills add shengshu-ai/vidu-skills && npm install -g vidu-cli@latest`（需 VIDU_TOKEN）
- **怎么用它搞钱**：AI 短剧"最后一公里"自动化——前面分镜都用 AI 生成，最后用 compose 拼成片，接单时按集收费
- **来源**：[shengshu-ai/vidu-skills](https://github.com/shengshu-ai/vidu-skills) · ⭐86

### mediagen
- **一句话**：一条 CLI 调 Gemini / OpenAI / Kie 生图生视频，适合不想记各家 API 的人
- **核心用法**：
  1. 永远 `npx -y mediagen image "<prompt>" --json`（或 video），`--json` 让输出只有干净 JSON，不用解析废话
  2. 生图前先跑 `npx -y mediagen models --json` 看哪个 provider 可用、有 key，按用户优先级选，别猜
  3. 提示词自己写全六要素：主体 / 构图 / 光线 / 镜头或媒介 / 材质 / 氛围——模型不会替你脑补，缺什么它就瞎填什么
  4. 视频只说"一个连续镜头 + 运镜 + 画面里什么在变"；图里要精确文字先预警（各家文字渲染都不稳）
- **安装**：`npx -y mediagen`（免安装，有 key 就能用；`mediagen init` 需用户自己在终端跑）
- **怎么用它搞钱**：给客户批量做 logo / 海报 / 产品图，一条命令一个交付；或打包成"AI 配图服务"按张收费
- **来源**：[Cripacx/mediagen](https://github.com/Cripacx/mediagen) · ⭐33

### lipnardo photo-to-avatar
- **一句话**：一张照片变成会说话的数字人（HeyGen），适合做真人不出镜的口播 / 批量个性化视频的人
- **核心用法**：
  1. `/lipnardo avatar create <photo>` 走完整照片转数字人管线，先 `validate_setup.py` 确认 HEYGEN_API_KEY 有效
  2. 生成前必估成本：`credit_check.py estimate --feature video_agent --duration 60`，给用户看报价再动手
  3. 简单需求用 agent 模式（AI 自动选形象写脚本），多场景用 studio 模式（JSON 配 avatar/voice/background），批量用 batch/template 模式（CSV 灌数据）
  4. 视频翻译直接 `/lipnardo translate <video_id> <lang>` 带对口型；下载要在链接过期前 `/lipnardo download`
- **安装**：`git clone https://github.com/AgriciDaniel/lipnardo.git && bash install.sh`（需 HeyGen API key）
- **怎么用它搞钱**：批量做"千人千面"的营销视频（CSV 一灌，每行一个客户名）；或做 AI 主播带货账号，7×24 不停播
- **来源**：[AgriciDaniel/lipnardo](https://github.com/AgriciDaniel/lipnardo) · ⭐26

### canvas-design
- **一句话**：Anthropic 官方 skill，让 AI 先写"设计宣言"再出手绘海报级视觉稿，适合要出封面 / 概念图的人
- **核心用法**：
  1. 两步走：先写 DESIGN PHILOSOPHY（给流派起名如 "Brutalist Joy"，4-6 段讲清空间 / 色彩 / 尺度 / 构图），再按宣言画 canvas
  2. 宣言里反复强调"大师级工艺感"——这是 skill 的核心 trick，不写 AI 就出敷衍稿
  3. 埋一条"隐性概念线"（如爵士乐手引用名曲）：懂的人会心一笑，不懂的也觉得是好设计
  4. 最后只做"精修"不做"加法"：第二遍问"怎么让现有构图更像艺术品"，而不是加元素
- **安装**：`npx skills add anthropics/skills`
- **怎么用它搞钱**：接品牌概念海报 / 播客封面 / 课程封面单；宣言+成图双交付显得专业，溢价空间大
- **来源**：[anthropics/skills](https://github.com/anthropics/skills) · ⭐212269

### algorithmic-art
- **一句话**：Anthropic 官方 skill，用 p5.js 写生成艺术（flow field / 粒子系统），适合要做动态视觉 / NFT 风格藏品的人
- **核心用法**：
  1. 同样两步：先写 ALGORITHMIC PHILOSOPHY（计算美学宣言），再按宣言写 p5.js 算法
  2. 必须用种子随机数（`randomSeed(seed); noiseSeed(seed)`），同一种子永远出同一张图——可复现才能卖
  3. 先读 `templates/viewer.html` 当起点，只替换算法和参数控件，Anthropic 的 UI 骨架不动
  4. 输出单文件 HTML（含 p5.js CDN + 参数滑杆 + 种子导航），浏览器打开即玩，方便交付和传播
- **安装**：`npx skills add anthropics/skills`
- **怎么用它搞钱**：卖"一键生成 100 张不重样"的头像 / 壁纸包；或给品牌做可交互的生成艺术装置
- **来源**：[anthropics/skills](https://github.com/anthropics/skills) · ⭐212269

---

### Hyperframes 整库总览

- **一句话**：用 HTML 写代码直接渲染成视频的框架（HeyGen 官方出品），23 个 skills 覆盖全流程，适合想"代码驱动做视频"的人
- **核心用法**：
  1. 本质：composition 就是一份 HTML，DOM 用 `data-*` 属性声明时间轴，动画 runtime 可 seek，媒体播发框架接管
  2. 标准循环：`init` 脚手架 → 查 primitive（`catalog --query` 找现成效果，有就别手写）→ 写 composition → `lint` 快检 → `check` 终检 → `preview` 预览 → 用户点头后 `render`
  3. 先搜后写：要缩放/运镜/剪辑/音频，先读对应的 domain skill（keyframes/audio/media-use），不要自己造轮子
  4. 质量门：`--quality draft` 迭代、`looks` 首版、`delivery` 交付；渲染只在用户批准后
  5. 需要 Node.js 22+ 和 FFmpeg；先 `npx hyperframes usage --json` 查额度
- **安装**：`claude plugin marketplace add heygen-com/hyperframes && claude plugin install hyperframes@hyperframes`
- **怎么用它搞钱**：接"代码视频"定制单（数据可视化/产品演示/动态海报）：改数字就重新渲染，边际成本为零；Fiverr 上 AI 视频 $100/单档，代码驱动是降本利器
- **来源**：[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · ⭐113903

### hyperframes-cli（开发循环）

- **一句话**：Hyperframes 的命令行工作流 skill，10 步标准循环，适合天天用 Hyperframes 做片子的人
- **核心用法**：
  1. `init` 建项目 → `catalog --query` 找现成动效 primitive → `add` 装上，手写是最后选项
  2. 查时间轴用 `timeline --json`（别去读 index.html 和子文件，token 省一半）
  3. 边写边 `lint`，结构大改后必 lint；终检用 `check`（自带 lint + 浏览器审计）
  4. 预览 `preview --background`，确认 200 才给用户看；渲染分三档：draft/looks/delivery
  5. 改崩了用 `history undo` 回滚，别手改回去；每轮开头 `history begin`、结尾 `history end`
  6. 验片：`ffprobe` 对时长/fps，读 render summary 第二行看 GPU 模式（Linux 上 screenshot+software gpu 是慢路径）
- **安装**：随 Hyperframes 插件安装，`npx hyperframes` 即用
- **怎么用它搞钱**：把"10 步循环"变成你的 SOP，接单时"当天出片"就是竞争力；改片用 history 回滚，不返工就是利润
- **来源**：[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · ⭐113903

### hyperframes-core（技术契约）

- **一句话**：Hyperframes 的 HTML composition 技术规范，适合要自己写/改 composition 的人
- **核心用法**：
  1. 两种根形态别混用：standalone（顶层 index.html，根 div 直接放 body）vs 子 composition（包 `<template>`，style/script 放 template 里面）
  2. 时间轴三件套：`data-track-index` 管轨道、`class="clip"` 声明片段、子 composition 用 `data-composition-src` 挂载
  3. 确定性规则：时间轴必须可 seek，布局/文字适配有硬性约束，lint 会拦
  4. 按需读 references：最小骨架看 minimal-composition、选单体还是模块化看 composition-patterns、剪辑手法抄 creator-editing-recipes
- **安装**：随 Hyperframes 插件安装
- **怎么用它搞钱**：吃透这套契约才能做"模板化"：一套 composition 换数据批量出片（百条矩阵号/多语言版本），这是代码视频真正的规模红利
- **来源**：[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · ⭐113903

### general-video（通用视频工作流）

- **一句话**：Hyperframes 的通用视频生产流程 skill（非幻灯片/非 Remotion 移植走这个），适合从零做一条片子的人
- **核心用法**：
  1. 先过"源适配器"：音频/图片/字体/调色走 `/media-use` 解析复用，别自己用 CSS 瞎调；Figma 链接先跑 `/figma` 拿资产和 token
  2. 有 BRIEF.md 就按 brief 的 workflow 执行，不问问题；没有就跑 intent interview 再路由
  3. 脚手架：`npx hyperframes init "videos/<项目>" --non-interactive --example=blank --skill=general-video`
  4. 素材要先 `npx hyperframes auth status` 确认登录，离线走可用 provider，卡住就如实报 blocker
- **安装**：随 Hyperframes 插件安装
- **怎么用它搞钱**：这是"接单-生产"的主流程跑道；Figma 到成片一条龙，设计师客户给稿你直接出片
- **来源**：[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · ⭐113903

### Remotion 最佳实践

- **一句话**：Remotion 官方的 skills 路由器（创建/排版/地图/多媒体/交互），适合用 React 写代码做视频的人
- **核心用法**：
  1. 这是个路由器：做新视频/新项目读 remotion-create、写 React 排版读 remotion-markup、地图动画读 remotion-maps、剪视频/取元数据读 remotion-multimedia
  2. 原则：用户说"做个视频"先开 Studio 预览，别直接渲染；保持预览开着让用户边看边指挥
  3. 用户在外部改了代码别覆盖，先确认
  4. 和 Hyperframes 的关系：Remotion 是 React 范式，Hyperframes 是 HTML 范式；已有 Remotion 工程可走 remotion-to-hyperframes 迁移
- **安装**：`npx skills add remotion-dev/skills`（官方独立 skills 仓，含 create/markup/captions/maps/studio/render 等 12 个 skills）
- **怎么用它搞钱**：React 开发者做视频零学习成本；接数据视频/播客剪辑单，代码复用率高
- **来源**：[remotion-dev/skills](https://github.com/remotion-dev/skills) · ⭐10249（2026-10-22 更新；⚠️ 该独立仓暂无 LICENSE 文件，商用前请确认授权）

### qiaomu-anything-to-notebooklm（内容转播客）

- **一句话**：微信文章 / 网页 / YouTube / 小宇宙 / B站 / PDF 一键喂给 NotebookLM，批量生成播客 / PPT / 思维导图，适合做知识二创和内容矩阵的人
- **核心用法**：
  1. 克隆到 `~/.claude/skills/` 跑 `./install.sh` 一键装依赖（自带 `check_env.py` 做 13 项环境检查）
  2. 按提示配 weixin-read-mcp（微信文章走 MCP 抓取，绕反爬），再 `notebooklm login` 认证
  3. 自然语言触发：`/qiaomu-anything-to-notebooklm [微信文章链接]`，或"把这个 B 站视频转写传到 NotebookLM"
  4. 付费墙自动绕过（300+ 站点：UA 伪装 → AMP → archive.today）；小宇宙 / 喜马拉雅 / B 站转写走 Get笔记 API（带时间戳）
- **安装**：`cd ~/.claude/skills/ && git clone https://github.com/joeseesun/qiaomu-anything-to-notebooklm && cd qiaomu-anything-to-notebooklm && ./install.sh`（需 `notebooklm login`）
- **怎么用它搞钱**：把爆款文章 / 播客变成自己的播客节目或 PPT 课程素材，一源多用；或接"知识库搭建 / 播客代运营"单
- **来源**：[joeseesun/qiaomu-anything-to-notebooklm](https://github.com/joeseesun/qiaomu-anything-to-notebooklm) · ⭐6724

### product-launch-video（产品发布视频）

- **一句话**：产品官网 URL / 文案 brief 一键变成产品发布或推广视频（SaaS 宣传、功能揭示、产品演示），适合要给自己或客户产品做推广片的人
- **核心用法**：
  1. 入口固定 `/hyperframes`：意图路由把"给产品做推广片"分流到这个 skill，意图不明就先走主路由
  2. 动工前先 `npx hyperframes skills update product-launch-video` 保鲜，再 `npx hyperframes capture "<URL>" -o ./capture` 抓官网素材，站内文案直接当配音底稿
  3. 8 步编排：setup（锁 BRIEF.md）→ capture → design system → storyboard/script → audio → visual → frames（每帧一个 sub-agent 并行）→ render 成片
  4. 三处用户门卡：brief（Step 0）、故事板（Step 3）、成片（Step 6）；音频/BGM 先 `npx hyperframes auth status` 看走 HeyGen 还是本地引擎
- **安装**：随 Hyperframes 插件安装，`npx hyperframes` 即用；`npx hyperframes skills update product-launch-video` 保鲜
- **怎么用它搞钱**：给 SaaS / 独立开发者做产品发布视频代工——他们缺这个；自己产品上线时一条推广片全渠道分发
- **来源**：[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · ⭐113903

### mortiflix-oss（本地动态设计工作室）

- **一句话**：本地 motion design 工作室：brief→脚本→风格帧→转场→动态分镜→配音→音乐→成片，每阶段人工审核，适合要做高质量动态设计/品牌片但不想外包的人
- **核心用法**：
  1. `/mortiflix` 进向导：`mortiflix init` 建工作室，`setup status` 按部就班装转场/配音/音乐/素材/发布/3D 六件套（每件可跳过）
  2. 铁律：每道门卡都要主人亲口确认——approve、改意见、重开都等你说，绝不自动过；Key 永远自己在终端输，不进聊天
  3. 后端三选一：claude-code（走你的 Claude 订阅）、anthropic-api（按 token 计费）、demo（占位试玩）
  4. 管线按阶段推进：brief→脚本→风格帧→animatic→音乐→终剪；每阶段 `review` 看产物再决定下一步
- **安装**：`git clone https://github.com/GTKottman/mortiflix-oss.git ~/mortiflix-oss && cd ~/mortiflix-oss && npm install && npm link`（需 Node 20+、ffmpeg）
- **怎么用它搞钱**：接"品牌动态设计/宣传片"单——本地管线成本透明、每阶段可审，交付显得专业；或做模板化短视频代工
- **来源**：[GTKottman/mortiflix-oss](https://github.com/GTKottman/mortiflix-oss) · ⭐721

### video-transcribe（视频转文字）
- **一句话**：视频/音频转文字 + 核心提炼：YouTube / B站 / 本地文件，有字幕直接抓、没字幕用 Gemini 2.5 Flash AI 听写，还能输出结构化要点——适合做二创、知识蒸馏、口播文案复用的人。
- **核心用法**：
  1. 字幕优先策略：URL 先抓现有字幕（快、0 API 消耗），无字幕才下音频走转录
  2. 本地文件：`python3 Tools/transcribe.py --input "video.mp4"`，ffmpeg 自动提音频；URL 直接传 YouTube / B站链接
  3. 引擎二选一：默认 Gemini 2.5 Flash（有标点、需免费申请的 API Key）；离线用 `--engine mlx`（mlx-whisper，仅 Apple Silicon）
  4. 两条工作流：`Workflows/Transcribe.md` 只转录，`Workflows/Extract.md` 提炼要点，两者都要就先转再提炼
  5. 输出默认存 `~/Downloads/transcript_时间戳.txt`，`--output` 可指定路径
- **安装**：`git clone https://github.com/Jane-xiaoer/claude-skill-video-transcribe`，按 README 装依赖（`pip3 install google-genai` + `brew install yt-dlp ffmpeg` + Gemini 免费 API Key）
- **怎么用它搞钱**：把爆款视频批量转文字攒"拆解库"，二创脚本 / 课程笔记 / 公众号文章一鱼多吃；或接"视频内容整理 / 会议纪要"单，按分钟收费。
- **来源**：[Jane-xiaoer/claude-skill-video-transcribe](https://github.com/Jane-xiaoer/claude-skill-video-transcribe) · ⭐245

### faceless-explainer（无脸讲解视频）
- **一句话**：任意文本（文章 / 笔记 / 话题 / brief）变成无脸讲解视频：视觉逐场景现发明（字体排印 / 抽象图形 / 图表 / 数据可视化），适合做知识号 / 讲解号、真人不出镜的人。
- **核心用法**：
  1. 入口固定 `/hyperframes`：意图路由把"讲清楚一个话题但无素材"分流到这个 skill
  2. 动工前先 `npx hyperframes skills update faceless-explainer` 保鲜；BGM / 音效先走 `/media-use` 解析
  3. 流程：定设计系统 → 规划教学故事线 → 逐帧建 composition（Step 5 每帧一个 sub-agent 并行）→ render 成片
  4. 三处用户门卡：brief（Step 0）、故事板（Step 3）、成片（Step 6）；无采集步骤，所有视觉都是下游发明的
- **安装**：随 Hyperframes 插件安装，`npx hyperframes` 即用
- **怎么用它搞钱**：批量做"无脸知识视频"矩阵号（读书 / 科普 / 财经解读），一条文本 = 一条视频；或接"文章转视频"代工单。
- **来源**：[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · ⭐113903

### talking-head-recut（口播/访谈包装）
- **一句话**：给现成的口播 / 访谈 / 播客视频加定时设计的图形卡片（动态标题 / 下三分之一 / 数据标注 / 金句卡 / 画中画），按转录文本同步；原片不动，适合做访谈节目 / 播客切片 / 课程包装的人。
- **核心用法**：
  1. 准备好本地口播 / 访谈视频（完整播放，16:9 / 9:16 / 4:5 任选画幅）
  2. Agent 按转录内容设计卡片（时机 + 内容），每张卡的 HTML 直接在对话里写好
  3. 组装成单个 composition HTML，用 `hyperframes` 渲染成 MP4；纯字幕需求走 embedded-captions
  4. 无固定卡片模板——卡片从转录实际内容里长出来，按需出现
- **安装**：随 Hyperframes 插件安装；动工前 `npx hyperframes skills update talking-head-recut` 保鲜
- **怎么用它搞钱**：接"访谈 / 播客视频包装"单（别人给 raw 片子，你交付带图形包装的成片）；自己做口播号时，卡片包装是完播率杠杆。
- **来源**：[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · ⭐113903

### motion-graphics（动态图形短片）
- **一句话**：10 秒内的设计驱动动态图形：动态字体 / 数字滚动 / 图表打击 / Logo 定格 / 动态地图 / 推文卡片动画，motion 本身就是信息——适合做品牌片头 / 数据可视化 / 营销动效的人。
- **核心用法**：
  1. 适用场景：10 秒内、无旁白、无真人主体——长片 / 旁白 / 多场景走 general-video
  2. 先 `npx hyperframes skills update motion-graphics` 保鲜；Logo / 素材来自 Figma 先跑 `/figma`（带 SVG 清洗和品牌 token 绑定）
  3. 选类型：kinetic typography / stat count-up / chart hit / logo sting / lower-third / animated map / tweet card / 网页 UI 动画
  4. 输出 MP4 或透明通道 overlay（可叠到别的视频上用）
- **安装**：随 Hyperframes 插件安装，`npx hyperframes` 即用
- **怎么用它搞钱**：接"品牌动态设计 / 数据可视化"单（一条 10 秒动效抵十页 PPT）；或打包"社交媒体动效模板"按套卖。
- **来源**：[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · ⭐113903

### music-to-video（音乐卡点视频）
- **一句话**：一首音乐变成卡点同步的视频：歌词视频 / 幻灯片 / 动感宣传片，音乐定全部节奏；零素材也能出完整片子，适合做音乐号 / 卡点视频 / 歌词视频的人。
- **核心用法**：
  1. 输入一首音乐（音频文件 / 从视频提取 / 按情绪 brief 生成），用户图片 / 视频可选——全部按同一 beat 网格剪辑
  2. 流程：Step 0 落 `hyperframes.json` + `assets/bgm.mp3` → Step 1 音频分析出 `audiomap.json` → Step 2/3 排 STORYBOARD.md → Step 4 每帧一个 sub-agent 并行建 composition → Step 5 组装 → Step 6 渲染
  3. 两处门卡：Step 3 计划确认、Step 6 渲染确认；无旁白无网站采集，字体和模板是下限
- **安装**：随 Hyperframes 插件安装；`npx hyperframes skills update music-to-video` 保鲜
- **怎么用它搞钱**：批量做卡点 / 歌词视频矩阵号；接"音乐人宣传片 / 品牌 BGM 视频"单，beat 网格是专业卖点。
- **来源**：[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · ⭐113903

### embedded-captions（特效字幕）
- **一句话**：给口播视频加字幕：默认"安静字幕轨 + 高潮处嵌入式大字"，另有纯电影感嵌入和 35 套主题风格（含中文"炸 / 特效 / 酷炫字幕"）；转录和人物抠像全本地跑，适合做口播号 / 知识视频的人。
- **核心用法**：
  1. 先选视觉身份：CATALOG.md 里 35 套风格按"视觉身份"选，不按后端引擎选；默认 Standard（字幕轨 + 高潮嵌入），要纯电影感选 Cinematic
  2. 工作流全本地：转录 + 人物抠像都在本地跑；多镜头素材先分段再套字幕
  3. Theme 模式是完整主题宪法：正文字体范式 × 高潮大字 × 前景特效 × 底板反应，从 themes 注册表组合
  4. 这是字幕不是包装——要图形卡片叠加走 talking-head-recut
- **安装**：随 Hyperframes 插件安装；`npx hyperframes skills update embedded-captions` 保鲜
- **怎么用它搞钱**：接"口播视频字幕包装"单（特效字幕是中文口播号标配）；或做"字幕风格包"卖给 MCN / 代运营团队。
- **来源**：[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · ⭐113903

### stickman-video-director（火柴人动画视频）
- **一句话**：文案 / 话题变成火柴人线条动画讲解视频（默认 60 秒，10 秒倍数可调），4 套视觉风格（含治愈故事风），走 Gemini Omni Flash 分段生成 prompt 包——适合做职场 / 情感解说类短视频、成本趋近于 0 的人。
- **核心用法**：
  1. 准备源材料 + 定三要素：画幅（16:9 / 9:16）、时长（10 秒倍数，默认 60s）、视觉风格（4 套：经典极简 / 现代 Zeke / 史前手绘 / 治愈故事风）
  2. 先读 `references/storyboard-template.md` + `style-catalog.md` + `voice-continuity.md`，按 5 阶段高完播情绪叙事弧结构化
  3. 输出导演提案确认后，生成 N 个独立 10 秒分镜 prompt（N=时长/10），走 Gemini Omni Flash 逐段生成
  4. 配剪映热门解说音色 + 口播文案即成片
- **安装**：`git clone https://github.com/kaomei/stickman-video-director`（`skills/directing-stickman-videos` 为 skill 本体）
- **怎么用它搞钱**：批量做火柴人解说矩阵号（职场 / 情感 / 故事赛道），"妥妥的爆款预定，成本趋近于 0"；或接"文案转火柴人视频"代工单。
- **来源**：[kaomei/stickman-video-director](https://github.com/kaomei/stickman-video-director) · ⭐14063（@CrazyKaomei 推荐帖 21K 浏览）

### mromidev/claude-animated-shorts（卡通 3D 故事短片）
- **一句话**：不用 AI 视频生成器，用 three.js + Remotion 在本地把代码渲染成 55–70 秒竖屏卡通故事短片：2D 豆头角色站在彩色 3D 世界里，墨线勾边、滑轨镜头、旁白 + 合成音效 + 进行曲配乐——适合想批量做"讲故事"类动画短片（历史/科学冷知识）的人
- **核心用法**：
  1. 先定选题：挑一个有物理因果的真实故事（《桥塌了》讲 1831 年 74 名士兵齐步走震塌铁桥），配一个生活类比讲清原理，事实与来源写进 SCRIPT.md 顶部
  2. 按节拍公式写 55–70 秒脚本（约 3.7 词/秒）：荒诞钩子 → 背景 → 三四步升级 → 崩塌瞬间 → "Luckily/Unluckily" 双关 → 生活类比解释 → 造就的规则 → 结尾反转
  3. 录旁白或生成 voice.wav，再做逐词时间轴 words.json（手工校对），所有画面都按词对齐
  4. 复制 templates/bridge/ 到新片名，在 story.ts 里排 SHOTS（分镜/打光/人群）+ XFADE（转场）+ CAMS（机位）+ KICKS（冲击抖动）+ DOF（景深），每处视觉反应比台词提前 0–3 帧
  5. 渲染前跑 node scripts/bridge-stills.mjs 出静帧，与 references/ 里的 38 张参考帧并排对比、请 Opus max 验片；过关后 npx remotion render 出 2K 竖屏（1440×2560，--scale 1.3333），再跑 short_qa.py 查黑帧/白帧/冻帧/爆音
- **安装**：`git clone https://github.com/mromidev/claude-animated-shorts ~/.claude/skills/cartoon-3d-short`（需 Remotion + @remotion/three、Node、Python 3、ffmpeg）
- **怎么用它搞钱**：批量做"冷知识故事"动画短片发 YouTube Shorts / TikTok / 视频号跑流量分成；或接"动画科普短片代做"单：成片全是代码渲染，零视频模型 API 成本，报价即利润
- **来源**：[mromidev/claude-animated-shorts](https://github.com/mromidev/claude-animated-shorts) · ⭐7734（参考帧仅供风格学习，故事/角色/配音必须原创；配套 YouTube 视频《How to Make Viral Animated Shorts Using Claude》）

### line-art-animation（线条水墨风动画短片）
- **一句话**：用一行墨线画会走路、会互动的小人 + 日夜循环的整条街：SVG 实时绘制、逐帧可验、能导出 1080p 视频，适合想做线条水墨风动画短片 / 品牌讲解的人。
- **核心用法**：
  1. 先定画风：读 references/style.md，定笔触粗细、纸色、人物比例和 1–2 个平涂强调色
  2. 搭工程：把 lib/ 四个零依赖 .ts 文件拷进项目（Vite + TypeScript），组件就是普通 DOM/SVG，不用框架
  3. 先做一个人物或一个角落给客户看（截图或小片段），通过了再铺全场——一次全做出来必显 AI 味
  4. 让它动起来：走路/跑用 gait()，挂件摆动用 spring()/pendulum()，手势用 curve()/sequence() 关键帧——绝不用自由正弦波做走路
  5. 组场景 + 验收：按 references/scenes.md 排分层、日夜调色板、灯光、风与人物日程；按 references/verify.md 逐帧放大检查、60fps 实测；要出片走 references/video.md（capture.ts 定帧抓取 + ffmpeg）
- **安装**：`git clone https://github.com/JDhruv14/line-art-animation ~/.claude/skills/line-art-animation`（README 官方安装方式，需 Node ≥ 22.18 + ffmpeg）
- **怎么用它搞钱**：接线条风品牌讲解 / 广告动画单：一句话 brief 出一整条会动的街景，风格独特好报价；或做线条动画短视频号，同一套人物模板换场景批量出片。
- **来源**：[JDhruv14/line-art-animation](https://github.com/JDhruv14/line-art-animation) · ⭐1772

### youtube-clipper（长视频切短视频）
- **一句话**：YouTube 长视频智能剪辑：下载 + AI 生成精细章节 → 你选片段 → 自动剪辑 + 中英双语字幕烧录 + 总结文案，适合做二创切片、搬运本地化的人。
- **核心用法**：
  1. 环境检测：`yt-dlp` + FFmpeg（含 libass，字幕烧录必需）+ `pysrt`
  2. 下载视频和字幕，AI 分析生成几分钟粒度的精细章节
  3. 人工选片段 → 自动剪辑、字幕翻译成中英双语并烧录进视频
  4. 附带生成总结文案（可直接当发布文案）
- **安装**：`npx skills add https://github.com/op7418/Youtube-clipper-skill`（官方安装方式）
- **怎么用它搞钱**：把英文长视频批量切成中文双语短视频发抖音 / B站，做"海外精选"类账号；或接"长视频切片"代工单。
- **来源**：[op7418/Youtube-clipper-skill](https://github.com/op7418/Youtube-clipper-skill) · ⭐2461

### dexhunter/seedance2-skill（Seedance 2.0 提示词）
- **一句话**：字节官方手册整理的 Seedance 2.0 视频提示词 skill（中英双版）：@ 引用语法、运镜词表、12 类场景写法，适合用即梦 Seedance 批量产视频的人
- **核心用法**：
  1. `npx skills add dexhunter/seedance2-skill`，中英 SKILL.md 各一份（`zh/SKILL.md` 中文版）
  2. 先看输入约束：图最多 9 张、视频最多 3 个素材，超了直接报错——先数素材再写提示词
  3. 用 @ 引用语法指定首帧图 / 运镜参考视频；12 类场景（人物一致性 / 视频延长 / 音乐卡点 / 一镜到底 / 电商展示 / 短剧）照写法套
  4. 6 个现成模板直接改：产品广告、短剧、舞蹈、风光卡点、仙侠、科普动画
- **安装**：`npx skills add dexhunter/seedance2-skill`
- **怎么用它搞钱**：接 AI 短剧 / 广告片代做单：Seedance 2.0 是当前中文社区最热的视频模型，模板化接单报价透明；或批量产竖屏带货视频跑流量分成
- **来源**：[dexhunter/seedance2-skill](https://github.com/dexhunter/seedance2-skill) · ⭐4710

### Vincentwei1021/video-shotcraft（镜头配方卡）
- **一句话**：150+ 镜头配方卡 + 200+ 动效在线预览，每个动效对应确定性 Remotion 组件——让 AI 做视频先给"菜谱"再动手，适合不想让 AI 凭空写 CSS 动画的人
- **核心用法**：
  1. `npx skills add Vincentwei1021/video-shotcraft`，先从在线 Gallery 挑动效再开工
  2. 直接点名配方（如 deck-deal-flyin、spotlight-hero-card），AI 调用对应的 Remotion 组件，不自己造轮子
  3. 交付后用类剪映 Motion Workbench 微调（镜头 / 转场 / 字幕 / 音效轨道），可导出剪映草稿（macOS 剪映专业版 11.2 已验证）
  4. 中文 README_CN.md 齐全；Ink Press 样片（36 秒、10 镜头、钉好时间点的音效）可照着拆
- **安装**：`npx skills add Vincentwei1021/video-shotcraft`
- **怎么用它搞钱**：接"代码视频"定制单（产品演示 / 动态海报 / 数据可视化）：配方卡保证效果下限，改数字重渲染边际成本为零
- **来源**：[Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) · ⭐29042

### liyupi/ai-promo-video-maker（产品宣传片）
- **一句话**：一句话描述产品，AI 自动调研、两轮提问、画样帧、配音配乐、剪辑校验，最后交付 4K 商业宣传片——适合要给产品做宣传片但没预算请外包的人
- **核心用法**：
  1. `npx skills add liyupi/ai-promo-video-maker -g`（需 Node 18+、Python 3.9+、ffmpeg）
  2. 一句话告诉 AI 宣传什么，它先调研产品，再两轮提问（画幅时长 / 目标受众 / 风格方向；开场 / 配乐 / 截图来源），每问带推荐选项和理由
  3. 动手前 AI 画 3-4 张样帧供挑选——风格由你定，不是预设模板
  4. 有 ElevenLabs key 就配 AI 旁白配乐，否则用免费可商用曲库 + 大字幕
- **安装**：`npx skills add liyupi/ai-promo-video-maker -g`
- **怎么用它搞钱**：接产品宣传片单：外包一支几千上万，你用 AI 一天交片，成本主要是时间；或给自己的产品批量做宣传片跑获客
- **来源**：[liyupi/ai-promo-video-maker](https://github.com/liyupi/ai-promo-video-maker) · ⭐559

### Jakeschincariol/youtube-agent-skill（YouTube 频道全链路）
- **一句话**：11 个 skill 承包一个 YouTube 频道的全部活：按 21 个钩子公式写脚本并打分、标题+缩略图打包质检、剪辑决策清单、评论区分类回帖、周计划、爆款研究、留存分析——适合做 YouTube 广告分成 / 出海获客的人
- **核心用法**：
  1. 先花 10 分钟填 `templates/voice.md`（或丢 3 条自己的视频让 AI 提炼），所有 skill 都读它——口播场景"人声"比什么都重要
  2. `/yt-script`：给一个想法，AI 按 21 个钩子公式写 5 个钩子并打分，选最高分的再写带留存节拍标记的完整口播稿
  3. `/yt-package`：标题和缩略图文字当成一个组合写，自动查截断、重复、模糊
  4. `/yt-edit`：录制 transcript 丢进去，输出带时间码的剪辑决策清单（冷场/废话/重录段）
  5. `/yt-viral`：找本赛道爆款，按"超出该频道自身均值倍数"排名——抄公式不抄大号
- **安装**：`git clone https://github.com/Jakeschincariol/youtube-agent-skill.git && cp -r youtube-agent-skill/skills/yt-* ~/.claude/skills/`（或 Claude Code 里 `/plugin marketplace add Jakeschincariol/youtube-agent-skill`）
- **怎么用它搞钱**：YouTube 广告分成——一个人跑 N 个频道做矩阵；或接"YouTube 频道代运营"单：脚本+封面+剪辑清单一套交付，比请剪辑师便宜一个数量级
- **来源**：[Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) · ⭐11632

### AirsupHQ/machine-skill（工程机械 3D 动画）
- **一句话**：一句话描述一台机器，Claude 按真实尺寸和物理原理在浏览器里造出一台可交互的 3D 机器（three.js，无需构建），再一键转成可发的短片——适合做工业品演示、产品技术展示的人
- **核心用法**：
  1. `npx skills add AirsupHQ/machine-skill -g -a claude-code`
  2. 一句话描述：`/machine a turbofan jet engine, the kind that pushes a widebody off the runway`
  3. Claude 先研究真实机器的尺寸与物理，造出可交互 3D 场景（拉油门真的出推力、剖开真是实心金属）
  4. 一条命令转成短片（`scripts/record.mjs` 录制），直接发 feed
  5. 改参数重跑即可换机器——有多少产品就能产多少演示片
- **安装**：`npx skills add AirsupHQ/machine-skill -g -a claude-code`
- **怎么用它搞钱**：工业品/设备商的产品演示片：传统三维外包贵且慢，这个一句话一条片；或做"AI 工业演示"代做单，按产品收费
- **来源**：[AirsupHQ/machine-skill](https://github.com/AirsupHQ/machine-skill) · ⭐933

### lhlGitHub/hand-drawn-storybook-animation-skill（手绘水彩动态绘本）
- **一句话**：在浏览器里做"会自己画画的"手绘水彩动态绘本：分层场景、设计镜头、翻页/笔刷/撕纸转场、豆包配音+中英双语字幕——适合做儿童故事/治愈系账号起号的人（X 中文社区 48h 互动最高的 skills 帖，32.9K 浏览）
- **核心用法**：
  1. `git clone https://github.com/lhlGitHub/hand-drawn-storybook-animation-skill.git && cp -r hand-drawn-storybook-animation-skill/hand-drawn-storybook-animation ~/.claude/skills/`
  2. 一句话开工："做一本会自己画画的绘本"——画面在浏览器实时画出，不是预渲染视频
  3. 加章节/换配音："给绘本加一章，用豆包配音"（豆包 TTS 需自己的火山引擎 API Key，放项目 `.env`，不提交）
  4. 跑通后按 README 的验证流程检查转场与字幕，再录屏发布
- **安装**：`git clone https://github.com/lhlGitHub/hand-drawn-storybook-animation-skill.git && cp -r hand-drawn-storybook-animation-skill/hand-drawn-storybook-animation ~/.claude/skills/`
- **怎么用它搞钱**：儿童故事/睡前故事账号起号：手绘水彩风差异化强；或接"动态绘本定制"单（品牌 IP、电子绘本系列），按本收费。注：仓库暂无 LICENSE 文件声明，商用前建议与作者确认授权
- **来源**：[lhlGitHub/hand-drawn-storybook-animation-skill](https://github.com/lhlGitHub/hand-drawn-storybook-animation-skill) · ⭐153

### alchaincyf/huashu-art-motion（艺术动画：代码逐镜做片）
- **一句话**：中文艺术动画 skill：36 种实做风格＋16 种可迁移研究配方、9 种解说动画语法，用代码逐镜渲染讲解视频——适合做知识科普动画、接"AI 动画代做"单的人
- **核心用法**：
  1. 先写镜头表：照 `references/镜头表模板.md` 每行一镜（时间段｜画面里的物｜它在做什么｜镜头｜屏上字≤8 字｜做法）；先锁画风+色板，开头 3 秒必须是一个具体小场景，不能是标题
  2. 过 lint：`uv run scripts/storyboard_lint.py <项目>/镜头表.md`，红灯不清不许开工（有口播稿加 `--script` 查屏上数字和口播是否一致）
  3. 逐镜渲染：参数化片段 `render.py --spec 镜NN.json`（单个片段最多撑 8 秒，超了拆镜）；艺术风格画面写 `scenes/<id>.js` 登记进 `eras.js`；全片一套色板、最多 2 种片段语法
  4. 拼接：`ffmpeg -f concat` 硬切成片，有口播再混音；每镜抽帧排成一排对着镜头表看，哪一镜像从别的片子拿来的就按画风重做
  5. QA+交付：`qa.py` 逐镜自查"六种做坏方式"，`deliver.py` 红灯不交付、黄灯逐条写理由
- **安装**：`npx skills add alchaincyf/huashu-art-motion`（需 uv、ffmpeg、Playwright Chromium）
- **怎么用它搞钱**：接知识科普/教育机构动画定制单：镜头表+lint+逐镜渲染是标准化交付流程，一套模板复用多单；或做"艺术史速览"类账号，36 种风格配方是护城河
- **来源**：[alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) · ⭐9110

### lemomo-ai/lemo-opuscar（66 种影片风格提示词）
- **一句话**：66 种影片风格、每种配一支"纯代码做出来"的样片（含 OPUSCAR 98 奥斯卡百年风格库）：不用视频生成模型，agent 写代码逐帧画——适合要风格化短片、想零成本试风格的人
- **核心用法**：
  1. 先逛在线画廊选风格：66 种风格每种有样片+可复用的 style prompt，风格与内容解耦，同一风格换题材即出新片
  2. 讲自己的故事：拿 style prompt 喂自己的题材，agent 按 DIRECTOR.md/TECHNIQUE.md 写代码导演
  3. 画面 canvas/WebGL 逐帧渲染、配乐用免费采样库、旁白 TTS，全链路零视频模型成本
  4. 新增「实证影像」8 种风格：拍真实素材、每个数字有出处，适合要"看起来像真的"的纪实风
  5. 一支片子约 30–60 分钟 agent 时间，注意 token 成本；默认 1920×1080@24fps
- **安装**：`claude plugin marketplace add lemomo-ai/lemo-opuscar && claude plugin install lemo-opuscar@lemolab`（需 Node 20+、ffmpeg、Python 3.11+）
- **怎么用它搞钱**：风格化短片定制（婚礼/品牌故事/产品发布）：风格库是现成菜单，客户点风格你出片；或做"一镜一世界"系列账号，66 种风格=66 期内容不断更
- **来源**：[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) · ⭐33346（注：风格为 Claude Opus 5.5 调优，其他模型效果可能打折）

### echris6/motion-video-kit（商业级动态影片）
- **一句话**：商业级 AI 辅助视频 skill kit：从 28 部 SaaS 产品发布片提炼的动效语法＋独立 critic 评审循环＋可测量的质量门，专做"看起来贵"的商业宣传片——适合接 B 端宣传片/发布会视频单的人
- **核心用法**：
  1. 走 Gauntlet 评审循环：builder ≠ judge，用现成的 critic prompts 让"新鲜评审"逐项验片，ledger 记账，不达标不交付
  2. 动效按 6 规则+16 种可复用机制选（motion-grammar.md），不凭感觉加特效；节奏数字有出处
  3. 质量门可测量：frozen time、响度、对比度、品牌色，脚本一键跑（scripts/ 里有现成工具）
  4. 声音设计单独一环：配乐按买家画像选、卡点踩在 end card 上，每个小动效配干净音效，混音有目标值
  5. 报价直接套 business-offers.md：垂直行业+购买证据+价格锚点+pilot offer 模板
- **安装**：`git clone https://github.com/echris6/motion-video-kit.git && cp -r motion-video-kit/business-motion-film ~/.claude/skills/`（脚本需 ffmpeg/ffprobe）
- **怎么用它搞钱**：接 B 端商业宣传片/产品发布视频：critic loop+质量门是"贵"的证据，报价时把品控流程写进方案；28 部发布片的动效原理是谈单话术
- **来源**：[echris6/motion-video-kit](https://github.com/echris6/motion-video-kit) · ⭐1545

### higgsfield-ai/skills（Higgsfield 官方 8 件套：生成+品牌+爆款预测）
- **一句话**：Higgsfield 官方 skill 包：30+ 模型（Veo 3.1/Kling 3.0/Seedance 2.5/Nano Banana 2）一键生成图/视频/3D/音频，Marketing Studio 做品牌广告（avatar/产品/钩子/场景），Virality Predictor 给成片打爆款分——适合做产品广告、电商素材、短视频矩阵的人
- **核心用法**：
  1. `npx skills add higgsfield-ai/skills` 一行装好，CLI 安装和鉴权自动走完（也支持 gh skill install / Claude Code marketplace）
  2. 生图/视频走 `higgsfield-generate`：一句话描述→30+ 模型自动路由，Seedance 2.5/Veo 3.1/Kling 3.0 直接调
  3. 做品牌广告走 Marketing Studio：avatar+产品+钩子+场景一次配齐，批量出品牌素材
  4. 成片先过 Virality Predictor 打分：分低就改钩子/前 3 秒，不凭感觉发布
  5. 锁脸需求走 `higgsfield-soul-id`：训一个可复用的高保真数字身份，多条视频同一张脸不崩
- **安装**：`npx skills add higgsfield-ai/skills`（需 Higgsfield 账号，鉴权自动处理）
- **怎么用它搞钱**：接电商产品图/广告视频单：product-photoshoot 10 种模式（studio/lifestyle/广告包/虚拟试穿）是标准化交付；或做短视频带货矩阵，soul-id 锁脸+爆款预测是"稳定出片"的卖点
- **来源**：[higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) · ⭐2257

### robonuggets/seedance-skill（App/SaaS 液态玻璃宣传片）
- **一句话**：专做"苹果发布会质感"产品宣传片的 skill：截几张 App/SaaS 界面图，Seedance 2.0 经 Fal 生成液态玻璃动效广告——适合给 App/工具站做推广视频的人
- **核心用法**：
  1. 截图产品界面当参考图：黄金法则 1 张图撑 2 秒，生产级 10 秒片用 5 张
  2. 选 prompt 模板：Liquid Glass（默认，半透明面板+折射）/Floating Desktop（黑底产品悬浮）/Glass UI Ad（交互特写）/Abstract Motion Identity
  3. 先跑 4 秒测试片（约 $1.21）验风格，再跑 10 秒生产片（约 $3.03），默认 Pro 档
  4. 三条铁律：logo 不写进 prompt（传原图当参考）、视频里不出文字（后期叠加）、参考图不超过 5 张
  5. 批量：同一套模板换截图即出新品广告，一套流程多产品复用
- **安装**：`mkdir -p ~/.claude/skills/seedance && curl -sL https://raw.githubusercontent.com/robonuggets/seedance-skill/master/SKILL.md -o ~/.claude/skills/seedance/SKILL.md`（再配 FAL_KEY，见 fal.ai）
- **怎么用它搞钱**：接 App/SaaS 产品宣传片单：截图→成片一条龙，成本透明（10 秒约 $3）好报价；或给自己的工具站批量做发布视频跑量
- **来源**：[robonuggets/seedance-skill](https://github.com/robonuggets/seedance-skill) · ⭐113

### LeoYeAI/seedance-skills（导演级 Seedance prompt OS：28 skills）
- **一句话**：把"导演判断"编码成 28 个模块化 skills 的 Seedance 2.0 prompt 操作系统：需求访谈→分镜序列→多语言原生 prompt→交付质检全流程——适合要稳定出导演级 AI 短片的人
- **核心用法**：
  1. 想法模糊先走 `seedance-interview`：结构化追问把"要个电影感"变成可执行的 brief
  2. 长故事/多镜走 `seedance-sequence`：锁统一导演语调，多 clip 串成 campaign 不散
  3. 域 skills 分工：camera（机位/运镜）/motion（动作编排）/lighting（情绪光）各管一摊
  4. 6 国语言原生 prompt 模板（中/英/日/韩/西/俄），中文文档齐全
  5. IP 安全改写：翻拍/致敬类需求先过 IP-safe rewrite，避免直接复刻惹麻烦
- **安装**：`git clone https://github.com/LeoYeAI/seedance-skills ~/.claude/skills/seedance-20`（OpenClaw/Hermes/Claude Code/Codex/Cursor 均支持，路径见 README 安装表）
- **怎么用它搞钱**：接 AI 短剧/广告导演单：interview→sequence→QC 是"导演服务"的标准化交付流程；或做 Seedance 教程账号，28 个 skills=28 期内容
- **来源**：[LeoYeAI/seedance-skills](https://github.com/LeoYeAI/seedance-skills) · ⭐73

### alchaincyf/seedance-skill（白模驱动：几何级精确运镜）
- **一句话**：用白模（三维 clay 渲染）精确控制 Seedance 运镜和空间关系的 skill：白模参考视频与提示词出自同一份 scene.json，渲染前先做几何体检——适合对运镜精度有执念、做产品演示/建筑漫游的人
- **核心用法**：
  1. 先过 intake：只问三件必须问的（多长、发在哪、一镜到底还是切镜头），其余先推断再摊给用户否决
  2. 白模只管三件事：空间关系、运镜路径、时间节奏；材质光线色彩全交给参考图
  3. 渲染前跑 `engine/probe.mjs` 几何体检：主体出画/太小被丢/死时间/相机穿墙/队形超框，纯数学扫一遍
  4. 提示词用 `engine/make_prompt.mjs` 从白模实际几何量出来（景别/机位距离/俯角/环绕角度），不用手写猜
  5. 记住"白模坏了看不出来"是常态：lint 全绿也可能运镜全错，几何体检是必经环节
- **安装**：`git clone https://github.com/alchaincyf/seedance-skill.git ~/.claude/skills/seedance-skill`（兼容 Claude Code/Codex/Cursor/OpenClaw；engine 脚本需 Node）
- **怎么用它搞钱**：接"运镜必须准"的单：产品 3D 演示、建筑漫游、电商场景视频——几何体检是"一次过"的谈单证据；或做白模控制教程，差异化明显
- **来源**：[alchaincyf/seedance-skill](https://github.com/alchaincyf/seedance-skill) · ⭐93

### HeyChengC/wallstreet-explainer（华尔街式财经解读短片）
- **一句话**：复刻"华尔街式"财经解读短片的 skill：真实素材（发布会/采访抠人）+数字可视化 B-roll+克制转场，代码逐帧渲染——适合做财经/科技解读视频的人（@Daveyang1916 推荐："开头还会出几个钩子让你挑"）
- **核心用法**：
  1. `git clone` 到 `~/.claude/skills/wallstreet-explainer`，装好 pip/npm 依赖+ffmpeg+Playwright
  2. 给选题（自己定或让它出）：开头 5–7 秒抛反差钩子，结尾收成一句判断——钩子可自选，AI 也会备几个让你挑
  3. 素材按优先级自动找：主流视频网站找合适片段裁剪，人物从发布会/采访一帧帧抠出来站大字前讲
  4. 数字表达是 B-roll 重点：数据怎么放、关系怎么画、图表怎么呈现，控制整片风格
  5. 转场铁律：克制——同一对象挂镜头运动，禁 PPT 式渐入渐出、禁连续硬切；配乐平稳底乐+人声自动压低
- **安装**：`git clone https://github.com/HeyChengC/wallstreet-explainer.git ~/.claude/skills/wallstreet-explainer`（再装 requirements.txt/npm 依赖+ffmpeg；抠人需 rembg）
- **怎么用它搞钱**：做财经/科技解读账号：77 秒样片《AI 到底有多烧钱》是可直接抄的作业；或接"高级感"商业解读视频单，素材+数字表达+转场三件套是报价依据
- **来源**：[HeyChengC/wallstreet-explainer](https://github.com/HeyChengC/wallstreet-explainer) · ⭐1615（注：仓库未声明 LICENSE，商用前请确认授权）

### threerocks/sweety-handdraw-video（手绘口播视频）
- **一句话**：给主题/文章/故事，做出"边画边讲"的有声手绘视频：逐笔描线、填色、手写文字、配音对齐全自动——适合做知识/故事类口播账号的人（@leo_xiaolei 长文 25K 浏览：黄金 5 秒开场钩子+自动配音+v1.4 变现盘点）
- **核心用法**：
  1. `npx skills add threerocks/sweety-handdraw-video --skill sweety-handdraw-video --agent claude-code codex --global --copy --yes` 一行装好（macOS/Linux）
  2. 丢主题/文章/完整故事：Agent 写口播、设计分镜、生成插画，本地工具负责描线填色手写配音
  3. 画什么、什么画风、讲多久按内容定：淡彩叙事/冷色棱角等插画风格+毛笔/女性手部可选
  4. 默认竖屏 9:16，导演 `presentation.mode` 控单页疏密；样片《那条死于愤怒的蛇》49 秒可先看叙事密度
  5. 版本固定：releases 页有 v1.4.1 安装包+SHA256 校验，更新仓库不会自动动已安装副本
- **安装**：`npx skills add threerocks/sweety-handdraw-video --skill sweety-handdraw-video --agent claude-code codex --global --copy --yes`
- **怎么用它搞钱**：做手绘故事/知识账号：小红书《AI 替我说》500 亿流量激励、YouTube CPM $3–5、Faceless 频道月入 $5000（@leo_xiaolei 变现盘点）；或接"手绘讲解"定制单，描线+配音是标准化交付
- **来源**：[threerocks/sweety-handdraw-video](https://github.com/threerocks/sweety-handdraw-video) · ⭐1416

### Kianzzz/xilo-opus-video（Opus 5.5 写代码做视频：三方案竞标）
- **一句话**：让 Opus 5.5"竞标式"做视频的 skill：先给三个拉开差别的方案+预览，你挑一个，它再写成 brief.md 逐镜渲染——适合要风格化短片、怕"一句话丢过去靠运气"的人（@growaiskills 8 skills 选型指南收录对比）
- **核心用法**：
  1. 给想法/文章/产品网址/代码库/参考视频：先问你要做什么
  2. 收三个方案：风格、技术组合、逐镜头画面概括、声音、预计渲染时间，刻意拉开差别
  3. 每个方案看预览：一张关键帧或 2–4 秒小样，再决定
  4. 确认后写成 `brief.md`（结构化提示词，可复用），逐个镜头制作+静帧自检，最后渲染 MP4
  5. 技术栈：Canvas/HTML·CSS·SVG/WebGL 着色器/Three.js/Remotion/HyperFrames/Manim，配乐代码合成
- **安装**：`npx skills add Kianzzz/xilo-opus-video`（skills/ 目录，Claude Code skill）
- **怎么用它搞钱**：接产品宣传片/知识讲解/数据故事单：三方案竞标是"专业感"的谈单流程，brief.md 可复用=边际成本递减；或照着参考视频的结构手法做同款（README 明确支持）
- **来源**：[Kianzzz/xilo-opus-video](https://github.com/Kianzzz/xilo-opus-video) · ⭐502

### chuspeeism/dashi-animationstyle（7 套风格中文知识口播动画）
- **一句话**：把 15–60 秒中文知识口播做成 7 种画风讲解动画的 skill：1920×1080/30fps，画面全由 Claude 写 HTML/Canvas 代码画、不用生图模型——适合做中文知识口播账号的人（@growaiskills 选型指南收录）
- **核心用法**：
  1. `git clone` 到 `~/.claude/skills/dashi-animationstyle`（macOS Apple 芯片实测，Node 22+/ffmpeg/Chrome）
  2. 交一段口播+选风格：立体卡通/黑底科技/超现实拼贴/复古剪纸/复古报刊/扁平流程图/手绘笔记，7 套各有适配场景
  3. Claude 转写字幕→写分镜给你确认→画 3 张静帧给你确认→出整段（也可一句话描述新风格，查 27 种风格词典出方向）
  4. 成片带口播和字幕，可直接拖进剪映接着剪；每套风格卡（配色/字体/动效）在 `styles/<风格>/风格卡.md`
  5. 先跑自检：装好后说"检查一下风格动画的环境"，Claude 会渲一段 21 秒例子验环境
- **安装**：`git clone https://github.com/chuspeeism/dashi-animationstyle.git ~/.claude/skills/dashi-animationstyle`（需 Node 22+/ffmpeg/Chrome；macOS）
- **怎么用它搞钱**：做中文知识口播矩阵号：7 套风格=7 个账号定位，一套口播多风格复用；或接"讲解动画"单，风格卡是现成菜单
- **来源**：[chuspeeism/dashi-animationstyle](https://github.com/chuspeeism/dashi-animationstyle) · ⭐549（注：仓库未声明 LICENSE，商用前请确认授权）

### op7418/guizang-product-video-skill（软件更新宣传片：复用真实产品组件）
- **一句话**：给 AI 你的产品代码库，它整理卖点、写文案、接入你原来的组件做动画、写配乐配音效，输出"看起来像你产品"的更新宣传片——适合独立开发者/小团队发版时用（@YuGuo936066 早报视频 skill 栈实战验证）
- **核心用法**：
  1. `npx skills add https://github.com/op7418/guizang-product-video-skill --skill guizang-product-video-skill`
  2. 打开你的产品代码库，告诉它这次更新了什么（或介绍整个产品）
  3. 三件事是重点：看起来像你的产品（复用真实组件和设计语言）、听得懂在讲什么、看完不觉得拖沓
  4. 输出视频+可继续修改的工程：分镜文案、原创配乐都在工程里，改文案不用重做
- **安装**：`npx skills add https://github.com/op7418/guizang-product-video-skill --skill guizang-product-video-skill`
- **怎么用它搞钱**：给独立开发者/小商家做"发版宣传片"接单：复用真实组件是差异化卖点；或自己每次发版都出一支，保持产品声量
- **来源**：[op7418/guizang-product-video-skill](https://github.com/op7418/guizang-product-video-skill) · ⭐1034（注：AGPL-3.0，商用/二次分发注意开源义务）

### OpenMontageInc/OpenMontage（AI 剪辑工作室：12 条制片流水线）
- **一句话**：把 Claude Code/Cursor 变成完整视频制片工作室：12 条制片流水线（AI 成片/真实素材混剪/口播/动画/换脸配音等）、49 个 skills，一句"给我做个 60 秒讲解视频"就开工——适合想批量产视频、不想学剪辑的人。
- **核心用法**：
  1. `git clone https://github.com/OpenMontageInc/OpenMontage.git && cd OpenMontage && make setup`（需 Python 3.10+、FFmpeg、Node 18+；各模型走自己 API key）
  2. AI 成片流：`create-video`（HeyGen Video Agent：提示词→脚本/形象/配音/字幕全自动）、`ai-video-gen` 调各家文生视频模型
  3. 代码成片流：`remotion-best-practices`（React 视频）+ `manim-composer`（数据动画），字幕走 rules/subtitles.md 的规格
  4. 数字人流：`avatar-video`（HeyGen）+ `faceswap`，配音用 `elevenlabs`/`azure-text-to-speech`
  5. 真实素材流：直接说"只用真实素材"——agent 联网找素材、写脚本、配播客级配音、自动找 BGM 混音
  6. MCP 优先：每个 skill 的 Tool Selection 表列了 MCP 工具和 curl 兜底，有 MCP 就走 MCP，不用手拼请求
- **安装**：`git clone https://github.com/OpenMontageInc/OpenMontage.git && cd OpenMontage && make setup`
- **怎么用它搞钱**：批量产 AI 短视频跑流量分成（多流水线=多账号多风格不重复）；接"AI 视频代做"单：选题→成片一条龙，按条收费
- **来源**：[OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) · ⭐91074

### openfilm/openfilm（OpenFilm：视频当网页写，边剪边改）
- **一句话**：把 coding agent 变成视频 agent：整部片就是一个 film.html 网页（标题/画面/音乐各是一条轨道），agent 写代码出片，你在自带 Studio 时间线编辑器里随时改任意一处——适合想"AI 出片 + 人工精修"一条龙做 launch film / 讲解片 / MV 的人
- **核心用法**：
  1. 跑 `npx -y openfilm@latest`，按提示选任务：film skill 管成片结构、media 管素材、canvas 管画布
  2. film.html 就是时间线：每个 `<section>` 是一条轨道，`<iframe>` 嵌页面、`<video>` / `<img>` / `<audio>` 按 `at="秒数"` 排布，标题放最上、背景放最下
  3. 画面用代码画：页面即分镜（`window.film`），改文字/配色/动效只改 HTML/CSS，不用重新生成
  4. 素材用 `openfilm get`：先找自己的、再用免费 CC0 曲库/音效库，付费生成须在 Studio 里确认（视频生成成本高，须本人确认才下单）
  5. 在 Studio 里打开 film.html 精修：时间线可视化，锁定的轨道不动、隐藏/静音随手切，改完立即看效果
- **安装**：`npx -y openfilm@latest`
- **怎么用它搞钱**：接产品发布片/讲解片/MV 代做单：agent 出初版、Studio 里精修，改稿成本比纯 AI 生成低得多；或把"一支视频 agent"打包卖给小团队，按片/按月收费
- **来源**：[openfilm/openfilm](https://github.com/openfilm/openfilm) · ⭐11332

### rossark-motion-skill
- **一句话**：把任意 SVG 变成 60 帧专业动画的方法论+小引擎：人物微动、身体表演、植物火焰水光天气全覆盖，React Native/SwiftUI 双模板，离线渲染成视频——适合要做 App 开屏、吉祥物、产品演示动画的人。
- **核心用法**：
  1. 先读 MOTION.md：12 条动效原则（不瞬移、小幅度、弧线关节、重叠跟随、减法优先）是全库的灵魂
  2. 按平台拷引擎：React Native 用 `templates/react-native/motion.ts`，SwiftUI 用 `templates/swiftui/Motion.swift`，一个时钟管一个角色/场景
  3. 画分层 SVG：每个会动的部位单独一层、绕关节点旋转；重复元素（雨滴/星星）用 `seeded(i)` 错相位，绝不同步
  4. 一镜一主角+两三个待机循环；`tools/` 里有逐帧量参考视频的工具，离线渲染直接出视频（含手机框版）
- **安装**：`git clone https://github.com/rossark0/rossark-motion-skill.git`（按需取 templates/ + MOTION.md）
- **怎么用它搞钱**：接 App 开屏/吉祥物动效单：设计稿→代码动效→渲染视频，一套方法论多单复用；或做知识类 MG 动画账号，动效质感是涨粉杠杆
- **来源**：[rossark0/rossark-motion-skill](https://github.com/rossark0/rossark-motion-skill) · ⭐1069（2026-10-23，MIT；X @agentskillshub 每日榜推荐，日增速 236+）

### anything2explainer
- **一句话**：给一个主题，约 2 小时产出一条黑底 MG 风、有配音字幕章节进度条的科普讲解视频：Remotion 代码逐帧绘制、4 个确认点、多组并行构建+三轮 QC，附《RAG 与知识库》完整样片当质量标尺——适合做知识/科普/教程视频的人。
- **核心用法**：
  1. 建项目：`template/scripts/new_project.sh <目录> <slug>`，先看 `examples/rag/` 样片帧建立标尺
  2. 按 8 阶段走：调研→解说词定稿→分镜→覆盖层图元→并行构建→渲染→QC 修复→交付；4 个确认点必须停下问用户（时长语言/文案/配音/前 30 秒样片）
  3. 配音默认免费 TTS（中文 edge-tts 云希、英文 kokoro），字幕≤16 字/块，动效词汇库在 `reference/motion-vocabulary.md`
  4. 质检硬指标：`motion_check.py`（最长静止≤3s、末拍稳定期≥30 帧）；样片档两轮 QC 后高 0/中 0/低≤5
- **安装**：`git clone https://github.com/Vincentwei1021/anything2explainer.git`（需 Node + Remotion；同作者 video-shotcraft 已入库）
- **怎么用它搞钱**：接知识付费/企业培训的科普视频单：一个主题=一条成片，2 小时交付；或批量做"一本书一支视频"账号，黑底 MG 风是低成本高辨识度的路线
- **来源**：[Vincentwei1021/anything2explainer](https://github.com/Vincentwei1021/anything2explainer) · ⭐4287（2026-10-23；⚠️ 暂无 LICENSE 文件，商用前请联系作者确认授权）

### pixel-diary
- **一句话**：复刻"像素角色+对话框"类爆款视频（B 站"AI 接管账号"系列 3 天 100 万播放的方法论开源版）：分集 JSON → HyperFrames 代码渲染，改一句台词重出一条约 1 分钟、不花视频模型钱——适合做剧情/养成系账号的人。
- **核心用法**：
  1. 先拆对标：拿原片数据+热评+逐镜头分镜表，判断它靠什么火（选题人设先于制作）；同题跟风号已挤满就只偷内核换变量
  2. 节拍映射：原片拆成节拍表，A 版照事件链换角色台词，B 版只改评审定下的一个点
  3. 做角色：图像模型画草稿（同组角色画一张图保统一）→ `python -m pixel_diary.sprite` 压像素 → `faces.py` 画表情差分
  4. 写分集 JSON → `python -m pixel_diary build 分集.json --render out.mp4`（自动响度归一 -16 LUFS）；质检用 hyperframes snapshot 抽帧对比原片
- **安装**：`git clone https://github.com/garycaogan/pixel-diary.git`（MIT；需 Python + HyperFrames；配套 creator-workbench 二创工作台）
- **怎么用它搞钱**：复制"AI 接管账号"模式做垂类养成号（B 站案例：6 条视频破 100 万、3.6 万粉）：一条 1 小时多、成本不到 2 块钱，矩阵号放大
- **来源**：[garycaogan/pixel-diary](https://github.com/garycaogan/pixel-diary) · ⭐27（2026-10-23 新库；MIT，附真实爆款数据：B 站 3 天 100 万播放）

### ffmpeg-skill
- **一句话**：给 coding agent 的本地视频剪辑工具箱：42 个 FFmpeg 工具+MCP server，裁剪拼接、调音量、压字幕、抽帧、响度归一化、平台导出全覆盖，纯本地跑不花钱——适合要把剪辑做成自动化流水线的人。
- **核心用法**：
  1. 先 `probe.py` 量输入（时长/帧率/分辨率/编码），从真实数字做计划，不猜
  2. 能无损就不重编码：`cut.py`/`loudness.py` 默认流拷贝；三步以上用 `render.py` + project.json
  3. 链式顺序：调色→剪切→拼接→去静音→适配画幅→字幕/叠加→混音→响度→导出；`check.py OUTPUT --platform X` 按目标平台验收
  4. 看图确认：`look.py OUTPUT --tiles 3x2` 抽帧看，探针看不见字幕压没压上
- **安装**：`npx ffmpeg-skill doctor`（需 Python 3.10+、本地 FFmpeg；MCP 接入见仓库）
- **怎么用它搞钱**：做"AI 剪辑代工"：口播/知识视频的批量剪辑按条收费，本地 FFmpeg 零边际成本
- **来源**：[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) · ⭐18739（2026-10-23；MIT）

### sugarforever/boring-video-studio（视频策划全链路：选题到成片）
- **一句话**：一套视频策划 Agent Skill 组合：boring-video 把选题变成可执行方案（选题研究→成文→节拍→口播稿→分镜→故事板），再交给 HyperFrames 做生产渲染；另含 verysmallwoods-video 完整发布工作流（封面/平台文案/博客/社媒）——适合做知识/口播类视频、想把"选题到发布"装进终端的人。
- **核心用法**：
  1. 一行安装：`npx skills add sugarforever/boring-video-studio --skill setup-boring-video-skills boring-video develop-topic to-article to-spec-beats to-narration to-scenes to-storyboard to-video record-terminal`
  2. 喊 `$boring-video` 丢选题或源文档：先定论点论据边界（develop-topic），再写内容母稿（to-article），每一步都要你点头才往下走
  3. 节拍→口播→分镜→故事板：to-spec-beats 定学习节奏，to-narration 写口播稿（不加新料），to-scenes/to-storyboard 出可执行的镜头方案
  4. 交给 HyperFrames 成片：`npx hyperframes doctor` 先验环境；配 ListenHub TTS 可顺手出配音+字幕
  5. 发活用 verysmallwoods-video：视频、封面、平台文案、博客、社媒帖一条龙
- **安装**：`npx skills add sugarforever/boring-video-studio --skill setup-boring-video-skills boring-video develop-topic to-article to-spec-beats to-narration to-scenes to-storyboard to-video record-terminal`
- **怎么用它搞钱**：接"知识视频代策划"单：选题→成片方案一条龙；或自己批量产口播视频跑流量，口播稿调教是差异化卖点
- **来源**：[sugarforever/boring-video-studio](https://github.com/sugarforever/boring-video-studio) · ⭐216（2026-10-24；MIT，@verysmallwoods 日常在用、口播稿去 AI 味调教实证）

### xixihhhh/ai-short-drama-skill（Dramake：文字到 AI 短剧成片）
- **一句话**：把一句话点子、故事、小说、剧本串成可理解、可衔接、可发布的 AI 短剧：故事诊断→剧本→角色母版→分镜→模型与费用路线→配音→质检一条线，适合不会编剧分镜也想做短剧的人
- **核心用法**：
  1. `npx skills add xixihhhh/ai-short-drama-skill --skill dramake`，把故事直接交给 Agent（点子/小说/剧本/已有素材都行）
  2. 先建生产简报：渠道/画幅/时长/受众/模型与预算上限/对白策略，project-state.md 是唯一生产状态机
  3. 按十条铁律走：父段通过剧情/身份/物理/声音检查前不生成下一段；静音观看也要能看懂因果；身份/服装/道具/轴线全程锁定
  4. 模型选路：Wan 3、Seedance 2.5/2.0/Fast、MiniMax H3 按场景选，15–30 秒长段优先，费用路线先算再生成
  5. 交付前冷观众验收+抽帧实查：没实际看过听过抽帧检查过的素材不算通过
- **安装**：`npx skills add xixihhhh/ai-short-drama-skill --skill dramake`
- **怎么用它搞钱**：接 AI 短剧代制单（抖音/红果短剧按集收费，剧本+分镜+成片一条龙比单卖提示词好报价）；或自己跑短剧矩阵号，同一套母版换故事批量出集吃流量/分账
- **来源**：[xixihhhh/ai-short-drama-skill](https://github.com/xixihhhh/ai-short-drama-skill) · ⭐159

### muxia0396/novel-to-ai-short-drama-skill（小说改编导演台本）
- **一句话**：把小说/网文/故事片段改编成按秒闭合的 AI 短剧导演分镜台本：分场节拍、表演调度、镜头语言、声音设计、连续性锚点全齐，适合做网文改编短剧的人
- **核心用法**：
  1. 必填两项先确认：小说正文（或可读文件）+单集成片时长（30/60/90/120 秒），没给时长先追问不假设
  2. 建原作事实账本：人物/关系/目标/阻力/秘密/关键道具/因果链，区分原文事实与合理推断
  3. 做时长账本：先按节拍分秒，再写台词镜头，逐镜时长之和必须等于目标成片时长
  4. 输出逐镜导演台本：景别/机位/运镜起止与叙事动机/表演节拍/对白/声音/AI 生成注意点，抽象情绪拆成可执行动作
  5. 过质量闸门：时长、原作保真、空间/人物/道具连续、口型负担、单镜头动作复杂度、钩子兑现，逐项校验再交付
- **安装**：`git clone https://github.com/muxia0396/novel-to-ai-short-drama-skill.git ~/.codex/skills/novel-to-ai-short-drama`（README 官方安装方式，Codex）
- **怎么用它搞钱**：接小说改编短剧分镜单（网文作者/短剧团队按集付分镜费）；或把网文 IP 快速改编成短剧投红果/抖音，用分镜台本直接对接生成管线
- **来源**：[muxia0396/novel-to-ai-short-drama-skill](https://github.com/muxia0396/novel-to-ai-short-drama-skill) · ⭐36

### YvonneMovingon/short-drama-skills（短剧 prompt 规则 7 件套）
- **一句话**：LuxReal 内部短剧管线沉淀的 7 套 prompt 规则：剧本拆分镜、情绪刻画、动态描述、连贯拆分、单视频润色、高能/慢节奏润色，适合已有剧本、缺分镜方法的人
- **核心用法**：
  1. 剧本先走 01 通用叙事拆解：拆成带景别/运镜/角度/时长预估的结构化分镜序列
  2. 按戏选刻画文件：情绪戏走 02 深度情绪刻画，动作戏走 03 详细动态描述，多段连贯走 04 按剧情连贯拆分副本
  3. 单条视频提示词先走 05 润色；要爆点走 06 高能戏剧化润色，要质感走 07 慢节奏细腻质感润色
  4. 输出直接接视频生成工作流（Seedance/可灵/MiniMax 等提示词），不依赖特定 Agent
- **安装**：`git clone https://github.com/YvonneMovingon/short-drama-skills.git`，取 skills/ 下对应 prompt.md 贴进 LLM 用（README 官方用法）
- **怎么用它搞钱**：接短剧剧本拆分镜单（按集收拆分镜费）；或把拆分镜变成自己的短剧生产 SOP，批量出集降本
- **来源**：[YvonneMovingon/short-drama-skills](https://github.com/YvonneMovingon/short-drama-skills) · ⭐116

### gnipbao/codex-whiteboard-video-skill（本地白板手绘视频）
- **一句话**：Codex 调用本地白板引擎，把图片/SVG/线稿/脚本转成白板手绘视频，30 种内置视觉风格可选，适合做知识讲解/口播号的人
- **核心用法**：
  1. 先装引擎再装 Skill：`python3 -m pip install "git+https://github.com/gnipbao/whiteboard-video-engine.git"`，再把本仓库 clone 到 ~/.codex/skills/whiteboard-video
  2. `python3 ~/.codex/skills/whiteboard-video/scripts/whiteboard_cli.py doctor` 验 wrapper 通不通
  3. 在 Codex 里点名 Skill：给输入图+时长（如 15 秒），指定线稿细节（rich）与手势风格，引擎做笔画追踪与合成
  4. 从 30 种内置风格里选/推荐/扩展配方，输出成片 MP4
- **安装**：`python3 -m pip install "git+https://github.com/gnipbao/whiteboard-video-engine.git"` + `git clone https://github.com/gnipbao/codex-whiteboard-video-skill.git ~/.codex/skills/whiteboard-video`
- **怎么用它搞钱**：接白板讲解视频单（知识付费/企业培训/科普号按条收费，本地渲染无模型按量成本）；或自己做白板知识号，图片转视频批量产
- **来源**：[gnipbao/codex-whiteboard-video-skill](https://github.com/gnipbao/codex-whiteboard-video-skill) · ⭐355

### tuzhechen2005/opus-video-skills（Opus 5.5 纯代码做视频：水彩动画+动态字体）
- **一句话**：Claude Opus 5.5 纯代码做视频的两个风格 skill：手绘水彩动画与动态字体 showreel，全程零视频生成模型、每帧都是时间的纯函数，适合要零模型成本出片的人
- **核心用法**：
  1. 按风格选 skill：手绘水彩动画走 painted-animation，动态字体作品集走 kinetic-reel
  2. 流程固定：分镜→动画→评审→音乐→终编码，画面与音乐全由代码程序化生成（p5.js/three.js/WebGL）
  3. 音乐卡点：按实测节拍剪辑，歌词视频带逐词卡拉 OK 字幕
  4. 渲染：无头 Chrome 渲染 + ffmpeg 编码成片，不依赖任何生图/生视频模型
- **安装**：`/plugin marketplace add tuzhechen2005/opus-video-skills` 后 `/plugin install painted-animation@opus-video-skills` / `/plugin install kinetic-reel@opus-video-skills`（README 官方插件方式）
- **怎么用它搞钱**：接纯代码动画单（歌词视频/作品集 showreel/品牌短片，零模型成本=报价全是利润）；或把水彩/字体两套风格做成模板包按套卖
- **来源**：[tuzhechen2005/opus-video-skills](https://github.com/tuzhechen2005/opus-video-skills) · ⭐656

### makevoid/motion-graphics-music-video-skill（Opus 5.5 音乐 MV 全流程）
- **一句话**：一首歌+一句创意提示词，Opus 5.5 出完整音乐 MV：角色/画面用 GPT 生图、MiniMax H3 做动画、p5.js 做动效，适合做音乐人 MV/翻唱视频的人
- **核心用法**：
  1. 插件装好并配好 Fal API key：`claude plugin marketplace add makevoid/motion-graphics-music-video-skill` 后 `/plugin configure` 填 key
  2. 给一首歌+创意提示词，Agent 先出角色/场景方案等你批准再动手
  3. 分波次生成评审：2→3–4→4–8→6–10 轮次推进，效果不好就地改、不硬凑
  4. 成片 MP4 落 output 目录；成本先算清：约 $30 Fal 额度 + 约 3M Opus tokens / 3 分钟歌
- **安装**：`claude plugin marketplace add makevoid/motion-graphics-music-video-skill` 后 `claude plugin install motion-graphics-music-video@makevoid-music-video --scope user`（需 Fal API key）
- **怎么用它搞钱**：接音乐人 MV 代工单（独立音乐人/翻唱号按支收费，成本透明好报价）；或自己做 MV 矩阵号吃音乐流量
- **来源**：[makevoid/motion-graphics-music-video-skill](https://github.com/makevoid/motion-graphics-music-video-skill) · ⭐249

### video-use（对话剪片：素材丢进去，聊着剪出成片）
- **一句话**：把原始素材丢给 Claude Code，用对话剪片：去口头禅/死区、自动调色、烧字幕、并行动画叠加，剪完自检才交片——适合有口播/教程/访谈素材但不想自己剪的人
- **核心用法**：
  1. 素材丢进文件夹，用仓库 setup prompt 让 Agent 按 install.md 装好 ffmpeg、注册 skill、配 ElevenLabs key
  2. 先聊后剪：Agent 从逐词转写稿（takes_packed.md）出发，按说话边界和静音断点给出剪辑策略，你点头后才动手，绝不先斩后奏
  3. 剪辑全包：删嗯啊/假起头和空隙、每段自动调色、每个切点 30ms 音频淡入淡出防爆音、按你的风格烧字幕（默认双词大写分块）
  4. 动画并行做：HyperFrames/Remotion/Manim/PIL 四路子 Agent 各做一种叠加动画，最后拼进成片
  5. 交片前自检：每个切点边界都渲染自查一遍，会话记忆存 project.md，下周接着剪不用重讲
- **安装**：把仓库 setup prompt 粘贴给 Claude Code（按 install.md 装 ffmpeg、注册 skill、配 ElevenLabs key）
- **怎么用它搞钱**：接口播/课程/播客切片剪辑单：按条收费；或给客户做周更剪辑包，project.md 记忆让续单零磨合
- **来源**：[browser-use/video-use](https://github.com/browser-use/video-use) · ⭐32765（2026-10-08 更新，MIT；X 8 视频 Skill 合集推荐）

### BaoCut（可编辑视频：转录/双语字幕/翻译配音/剪辑一条龙）
- **一句话**：以“可编辑视频”为中心的剪辑 Agent：转录、字幕、翻译、配音、剪口播、切短视频都在同一条时间线上改，改完再导出——适合做双语视频、翻译视频、口播剪辑的人
- **核心用法**：
  1. 先装 BaoCut App（macOS/Windows），再把仓库 skills/baocut 交给 Agent；经命令行 baocut 或 MCP 操作同一套目录
  2. 建可编辑视频：转写后建原文字幕层，译文/双语字幕逐句另起一层，词的时间戳不动，校对只改错字术语标点
  3. 翻译配音：先自己逐句翻译，再按译文逐句合成放上配音轨；说话人按声纹区分，凭证据起真名、你确认后写回
  4. 剪辑成片：剪口播、切短视频、分章、总结写稿、从链接下载、压缩转码都在时间线上做，文件（字幕/文稿/音频/成片）都从视频导出
  5. 人机共编：你和 Agent 共用同一编辑器，你随时可手工改，编辑器状态会同步给 Agent
- **安装**：下载 BaoCut App（https://baocut.com，macOS/Windows）+ 把仓库 skills/baocut/SKILL.md 交给 Agent（README 官方方式）
- **怎么用它搞钱**：接双语视频/翻译视频单（老演讲、课程、访谈翻成双语画报是 X 上已验证的需求）；或做“一句话出双语视频画报”服务，按条收费
- **来源**：[JimLiu/baocut](https://github.com/JimLiu/baocut) · ⭐2019（2026-10-26 更新；⚠️ LICENSE 文件存在但 SPDX 未识别，商用前请确认授权；X @huangyun_122 实测推荐，需装 BaoCut App）

### html-video（HTML 写代码出视频：文章/仓库链接一键成片）
- **一句话**：把 HTML/CSS/数据变成真实 MP4 的本机渲染器：粘贴文章或仓库链接、或一句话描述，Agent 选模板、逐帧改文案、加 AI 配乐，本地出片不按次收费——适合不会剪辑、想用代码批量做知识/产品视频的人
- **核心用法**：
  1. 本机装好：pnpm install + pnpm -r build，起 studio（http://127.0.0.1:3071），先 `npx playwright install chromium` 装浏览器引擎
  2. 选输入：直接描述、或粘贴文章链接/GitHub 仓库，Agent 按意图搜模板（search-templates --intent），21 个模板覆盖数据图/产品/时间线等
  3. 逐帧改：在 studio 里改每帧文案、换模板、加配乐，14 种 Agent 后端自动识别（Claude Code/Cursor/Codex/Gemini 等）
  4. 本地渲染：无头 Chromium 逐帧录制 + ffmpeg（libx264）编码成 MP4，无按次费用、无厂商锁定
  5. 可选 AI 配乐：AI 音乐 + 旁白，成片直接导出
- **安装**：`git clone https://github.com/nexu-io/html-video.git && pnpm install && pnpm -r build` 后 `node packages/cli/dist/bin.js studio`（README 官方方式；需先 `npx playwright install chromium`）
- **怎么用它搞钱**：接知识视频/产品介绍批量单：文章转视频、仓库转演示视频，改字就重渲染，边际成本为零；或卖“链接→视频”月包
- **来源**：[nexu-io/html-video](https://github.com/nexu-io/html-video) · ⭐5068（2026-06-21 更新，Apache-2.0）

### classical-poem-silk-video（古诗国风竖屏：逐句一景+毛笔字逐字题写）
- **一句话**：把整首古诗做成 1080×1920 国风动态竖屏：逐句或两句一景分镜、中国画风格分化、画中物象真实运动、毛笔字逐字题写、原环境声+BGM、成片质检——适合做国风/古诗短视频账号的人
- **核心用法**：
  1. 先读 runtime-contract 并跑 check_prerequisites.sh（装好 ImageGen、Docker 版 Gemini I2V 等前置）
  2. 读全诗定意象：标题/诗人/时代/地点/季节/时间/显性意象/情感弧线，四句以内一行一景、四句以上两句一景
  3. 分镜分化：中国画风格按场景分（水墨山水/工笔花鸟/青绿山水/绢本等），不用同一套古绸模板套全诗
  4. 运动真实化：用静态锚点限制图生视频重画，让水纹/飞鸟/马蹄/柳枝/衣袍真正动起来，保留每段原环境声
  5. 题写与质检：毛笔字逐字出现、本地 BGM 混音可选、最后整片质检后交付 MP4
- **安装**：把 README 的一句话安装提示粘贴给 Agent（自动装 skill 并校验 SKILL.md/agents/references/scripts/字体资产）
- **怎么用它搞钱**：做国风古诗账号：逐诗成片、系列化更新跑流量分成；或接“一首诗一条片”定制单，按诗收费
- **来源**：[Mr-funny/hbg-classical-poem-silk-video](https://github.com/Mr-funny/hbg-classical-poem-silk-video) · ⭐396（2026-08-03 更新，MIT；需 Docker + Gemini I2V 前置）

### andyhuo520/digital-human-koubo（数字人口播：一张照片+一句话出片）
- **一句话**：一张照片加一句话出数字人口播成片：写稿、分段、对口型生成、包装剪辑全包，适合做口播、带货、解读号、真人不出镜的人
- **核心用法**：
  1. 先定风格再开工：按内容在 5 档里选（小林式解说/网红花字口播/发布解读/保姆级教程/多主播多语言），风格、比例时长、花字强度、主播一次定进 brief.json
  2. 写稿按 10 秒切段：每段一句或两句约 40-55 字，标 full/pip/vlog/depth 镜头；生成前先报段数、秒数、预估 credits、余额，用户点头才生成（720p 约 17 credits/秒、480p 约 10 credits/秒）
  3. 走 Renoise MCP 分段生成：每 10 个任务一批，下载用多段并发加断点续传、ffmpeg 解码校验；逐段回听（whisper 转写比对文稿）、每段抽 4 帧查烧字幕，有问题只重拍那段
  4. 套 48 个包装组件出片：开场钩子、数字钉子、文字在人身后、证据截图、地图路线、弹幕、投票、复盘板，Remotion 拼接、loudnorm -16 出片
  5. 红线：成片标“内容由 AI 数字人演绎”；用户本人形象只用在自己的片子；不冒充真人、不学真实创作者的脸和声音
- **安装**：`git clone https://github.com/andyhuo520/digital-human-koubo.git` 后把 skills/digital-human-koubo 拷进 ~/.claude/skills/，再按 README 接 Renoise MCP（需 Renoise 账号，credits 按量付）
- **怎么用它搞钱**：接“数字人口播代做”单：一张客户照片加一句话卖点出 30-120 秒带货/解读片，按条收费；或自己起矩阵号，同一数字人多风格复用，边际成本只剩 credits
- **来源**：[andyhuo520/digital-human-koubo](https://github.com/andyhuo520/digital-human-koubo) · ⭐2470

### eternityspring/shuohao-skills（AI 短剧制作 7 件套：小说到分镜）
- **一句话**：小说到可拍摄物料的短剧全链路 skill 组：大纲、角色、美术、剧本、开场走位、分镜，适合做 AI 短剧、小说改编的人
- **核心用法**：
  1. 按管线顺序跑：novel-outline 定改编大纲 → novel-characters 立角色卡 → novel-art 出场景与道具设定 → novel-script 写剧本 → novel-staging 定每场开场站位 → novel-storyboard 出分镜，character-refs 单独出角色参考图
  2. 每步产物是结构化文件，上一步的文件就是下一步的输入，不靠口头传话；场景图里能站能坐的物件就是走位依据，没有场景图时走位标“暂定”
  3. 装一次长期用：clone 后 ./scripts/install.sh 软链全部 skill 进 Claude Code/Codex，git pull 即更新；单装某一个就 ./scripts/install.sh novel-characters
  4. 零 API 依赖：脚本只用 Node 18 标准库，不装 npm 包；不走 API key，用当前会话额度；只有 character-refs 需要出图通道（自建 ComfyUI / Codex 出图 / OpenAI API / 自定义命令四选一）
- **安装**：`git clone https://github.com/eternityspring/shuohao-skills.git && cd shuohao-skills && ./scripts/install.sh`（需 Node 18+）
- **怎么用它搞钱**：接“小说改短剧”代制单：大纲到分镜一套交付，按集/按本收费；或自己跑短剧矩阵号，7 件套是可复用的生产管线不是一次性 prompt
- **来源**：[eternityspring/shuohao-skills](https://github.com/eternityspring/shuohao-skills) · ⭐8022

### konlu/story-studio（故事工坊：历史/人物故事视频号一条龙）
- **一句话**：历史与真实人物故事的中文视频号内容一条龙 skill：选题核实 → 3 秒钩子 → 爆款正文 → 豆包配音 → 本地毫秒级字音对齐 → 三套画风分镜生图 → pyJianYingDraft 导出带推拉运镜的剪映草稿，适合做视频号历史/人物故事带货的人
- **核心用法**：
  1. `git clone https://github.com/konlu/story-studio.git ~/.codex/skills/story-studio`（macOS/Linux；Windows 为 `$HOME\.codex\skills\story-studio` + install.ps1/install.bat），首次调用触发依赖检查
  2. 开关制：只开请求的阶段——write（选题/核实/写稿/钩子/字数检查）/ illustrate（分镜/生图）/ draft（对齐/时间轴/运镜/导出草稿），不默认全开
  3. Audio-First：先出音频再排分镜，约 8 秒/图；三画风（厚涂历史漫画/黑白纪实/历史写实）；剪映草稿平滑推拉约 16–20 秒走 12%、切点缩放 1.28x/1.50x
  4. 先核实生平关键时间点与数字再写钩子：3 版黄金开头，字数误差 ±5%；依赖缺失时由 Agent 按 bootstrap 脚本配 Python/Node/FFmpeg/Coli/剪映，缺授权才问用户
  5. 只出分镜/提示词时不授权生图，缺图交付已完成部分和缺口；不把创作产物写进技能目录
- **安装**：`git clone https://github.com/konlu/story-studio.git ~/.codex/skills/story-studio`（或 Release.zip + install.bat/install.sh）
- **怎么用它搞钱**：视频号历史/人物故事挂车带货（图书、滋补健康品）或接同类账号代运营：一条龙省掉选题/写稿/配音/分镜/剪辑多道人工，同一管线多账号复用
- **来源**：[konlu/story-studio](https://github.com/konlu/story-studio) · ⭐1893（⚠️ 带货与播放数据为作者自述未核验；克隆音色须自备授权音频，勿用他人音频克隆）

### maxazure/video-editing-skill（小红书/抖音/视频号三平台剪辑流水线）
- **一句话**：为小红书/抖音/微信视频号调过参的中文剪辑大流水线：素材导入→口播重组→平台守门→渲染→三平台导出一条龙，80+ 条平台雷区 lint + 全程 approval gate——适合做口播/教程/访谈/播客短视频、要稳定过审出片的人。
- **核心用法**：
  1. `git clone https://github.com/maxazure/video-editing-skill ~/projects/video-editing-skill`，按 README 配 FFmpeg + Whisper/FunASR（Apple Silicon 用 mlx-whisper、NVIDIA 用 faster-whisper）
  2. 先跑素材导入与 conform：VFR 转 CFR、黑场/黑边处理、多机位同步，全部带 proof/gate，不凭感觉剪
  3. 转写后走语义审校：词级时间戳 + 幻觉疑点回听 + 最少补丁验证，再定剪辑决策
  4. 出片前过三道门：内容守门（80+ 平台雷区 lint）→ 事实收据（claim 配 URL/截图）→ 审批收据（渲染后任何改动都让旧审批过期重审）
  5. 发布只出上传包不直传：`publish_package.py` 只合成平台视频/封面/字幕/文案 + gate 状态，不调用平台 API，手工上传或交外部 connector
- **安装**：`git clone https://github.com/maxazure/video-editing-skill ~/projects/video-editing-skill`（需 FFmpeg + Python，⚠️ 该仓暂无 LICENSE）
- **怎么用它搞钱**：接口播/教程类剪辑代做单：平台 lint + 审批收据就是“一次过审”的谈单证据；或自己跑三平台矩阵号，同一管线换平台参数即复用
- **来源**：[maxazure/video-editing-skill](https://github.com/maxazure/video-editing-skill) · ⭐228

### pycodebr/heditor（风格化创意剪辑：每条片子单独设计）
- **一句话**：把口播/课程/播客录像剪成竖屏短视频或长片的创意剪辑 CLI：30+ 命名风格（电影/游戏/预告片/纪录片…）+ 逐词字幕 + 声音设计 + 钩子换头测试，HyperFrames/GSAP 本地渲染——适合不满足于模板剪辑、要“每条都不一样”的创作者。
- **核心用法**：
  1. `npx skills add pycodebr/heditor -g` 后跑 `bash <skill>/scripts/setup.sh`，`heditor doctor` 必须报 ready；首次填 `~/.heditor/brand.json`（名字/handle/配色/logo）
  2. 先定模式：固定风格（`heditor styles` 查表）/ 创意模式 / 创意+参考（如 GTA 6 风）/ 长片模式 / 原始素材先 `heditor triage`（读口误、重录、破第四墙的剪辑备注）
  3. 剪辑按“每条单独设计”走：风格是视觉语言不是模板，同一批两条长得一样算没做完
  4. 已跑量视频换钩子不用重剪：`heditor splice` 只换开头、片体原样，A/B 测新开头
  5. 可选 HeyGen 数字人分身当素材源（需自有账号与授权），或 Mixkit 免费 B-roll（已核 license 并记录来源）
- **安装**：`npx skills add pycodebr/heditor -g` 后按 README 跑 setup.sh（需 FFmpeg/Node/Python + Chrome；⚠️ LICENSE 文件存在但 SPDX 未识别）
- **怎么用它搞钱**：接高单价创意剪辑单：风格库 + 钩子换头测试是“不像模板”的溢价点；或给课程/播客客户做长片 + 竖屏切片打包收费
- **来源**：[pycodebr/heditor](https://github.com/pycodebr/heditor) · ⭐130

### chang416/cutcraft（对话式剪片：字幕先看图再开剪）
- **一句话**：用对话把 raw 素材剪成成片的中文剪辑 skill：先检查环境、先看片、先出三套字幕预览图让你选、改逐字稿可逆、成品与过程分开交付——适合怕“剪完不满意返工”、要逐句改稿的口播/短影音作者。
- **核心用法**：
  1. 首次跑 readiness gate：`python3 helpers/check_environment.py`，缺依赖先停下来给官方安装指引，不静默装东西
  2. 盘点素材并转写：先看代表性画面，再把所有创意问题一次问清，不边剪边问
  3. 字幕先看图再开剪：生成三套字幕预览图（推荐/干净叙事/大胆社交），按“往下 4%”“字大 15%”这类口头调整直接改
  4. 成片只放 `成品/`（`<项目>_final.mp4` + 逐字稿 md + srt），预览/片段/EDL/校验全放 `過程/`，交付物一眼分清
  5. 改稿不用重转写：说“第 18 句改成……”即对 master.srt 打补丁、重渲染、重校验，时间轴不动
- **安装**：`git clone https://github.com/chang416/cutcraft` 后把 skills/cutcraft 拷进 ~/.claude/skills/（MIT；转写可用本地 Whisper，ElevenLabs key 只放 ~/.config/cutcraft/.env 且权限 600）
- **怎么用它搞钱**：接口播/知识类剪辑单：三套字幕预览 + 逐句改稿是“改到满意为止”的服务卖点，返工成本低；或做剪辑教学，流程本身就是 SOP
- **来源**：[chang416/cutcraft](https://github.com/chang416/cutcraft) · ⭐57

### Pluviobyte/awesome-talking-head-skills（口播博主动作蒸馏：不露脸数字人口播）
- **一句话**：把 5 位抖音口播博主的出镜动作逐帧拆成 Agent Skill：手势词汇表、节拍规则、机位、开头结构、禁止动作，配一个“拆新博主”的 analyzer skill——适合做不露脸口播数字人、总被手崩/表情脱节卡住的人。
- **核心用法**：
  1. 按难度选风格：求稳选李一帆（表情主导、手基本不入画、崩手风险最低）或大师（证据先行）；要活力借秋芝的 3–4 个标志手势；长教程目录式开场用木子；财经/讲故事用小Lin说（素材冷开场 + 小窗配音 + 情绪句回全屏）
  2. 复制对应 `skills/talking-head-<slug>/` 到 Agent 的 skills 目录，对 Agent 说“用某某风格，给这段台词写一份数字人动作说明书”
  3. 动作只写可执行的：哪只手、什么形状、在什么高度、持续多久、卡在哪个词上；不写“自然、生动”这类模型无法执行的词
  4. 生成描述里写死禁止动作（如手不过下巴和肩、不频繁耸肩），并写明“双手在画面下沿以外”防模型自加手势
  5. 想拆新博主走 `talking-head-analyzer`：选 4 条本人棚拍口播、只截开头 25 秒、观察与建议分开写
- **安装**：`git clone https://github.com/Pluviobyte/awesome-talking-head-skills` 后把 `skills/talking-head-<风格>/` 拷进 Agent 的 skills 目录（MIT）
- **怎么用它搞钱**：接不露脸口播数字人代做单：动作说明书 + 难度分档（低/中/高）就是可报价的交付标准；或自己跑口播矩阵号，同一说明书换台词和 B-roll 即复用
- **来源**：[Pluviobyte/awesome-talking-head-skills](https://github.com/Pluviobyte/awesome-talking-head-skills) · ⭐124（⚠️ 2026-10-27 新库，X 原帖 @Pluvio9yte 10-28 20:26 北京，22.8K 浏览/224 收藏；红线已在条目中注明：只学动作节奏、不描述长相服饰、不把样本片段喂给生成模型、参考图只用自有或已授权形象、发布按平台要求标注 AI 生成）

### 10291124jcjc-dotcom/ai-anime-series（AI 动画单元剧：一句话出一集）
- **一句话**：固定几个原创角色、立好 IP 后，每集只说一句主题就能出一集：角色设定图 + 宫格故事板 + 即梦 Seedance 2.5 一次生成——适合想做 AI 动画号、要系列化不断更的人。
- **核心用法**：
  1. 立 IP：剪影差别大、每人一个招牌能力，出角色设定图（三视图 + 表情 + 动作 + 剪影）
  2. 写一集：开场 → 冲突 → 反转 → 反击 → 结尾笑点，先出镜头表，你确认后再开工
  3. 拼提示词：出场角色几个、@图 编号就排几个；时长多长、宫格就几格；秒数自动对齐（30 秒默认 9 格、每格约 3.3 秒；1 分钟上下两段各 9 格拼起来）
  4. 即梦画布：框选设定图出黑白素描宫格故事板，再用 Seedance 2.5 全能参考一次出视频（先 480p 验证）
  5. 检查成片、改单个情节、记录已拍、拼合集：脚本负责拼宫格、抽帧检查、两段拼接、换段、拼合集
- **安装**：`git clone https://github.com/10291124jcjc-dotcom/ai-anime-series.git ~/.claude/skills/ai-anime-series`（需即梦会员 + Python 3.9+、ffmpeg、pillow；⚠️ LICENSE 文件存在但 SPDX 未识别）
- **怎么用它搞钱**：做 AI 动画单元剧账号：固定角色 + 一句话一集是可复制的连载模式，涨粉后接商单 / 带货；或给客户做系列动画外包，角色设定与故事板方法论就是交付物。
- **来源**：[10291124jcjc-dotcom/ai-anime-series](https://github.com/10291124jcjc-dotcom/ai-anime-series) · ⭐700（X 原帖 @DDJCXX 2026-10-29 12:51 北京；“不到两个月百万粉”为帖内引用的抖音案例说法，未独立核验；仓内实证为汤圆和油条第 1 集 30 秒成片）

### topo-ai/ai-video-skills（AI 资讯快报 + 音效 + 简笔画：HyperFrames 垂类工作流 5 件套）
- **一句话**：基于 HyperFrames 的垂类视频工作流合集：AI 资讯快报、产品介绍、音效方案、简笔画动画、Anime.js 适配——适合想把“想法→脚本→画面→音频→成片”沉淀成固定流程的创作者与小团队
- **核心用法**：
  1. `npx skills add topo-ai/ai-video-skills`，按触发词点名子 skill（如“AI快报”“音效”“简笔画动画”）
  2. 资讯快报走 5 步：新闻检索筛选→真实素材下载→edge-tts 口播→HyperFrames 页面编排→渲染导出；默认 16:9，逐句口播字幕跟随配音、每屏 1–2 行每行 ≤22 字
  3. 音效走两条路：免费库搜索下载（Freesound / Mixkit / Pixabay / BBC SFX，按文件核许可）或 Web Audio API 合成，无需外部文件
  4. 简笔画动画：具象物体先联网搜参考图临摹线稿（逼真可辨、拒绝默认抽象），GSAP 主时间线 + Anime.js 微动效分工，`npm run check` 抽检闭环
  5. 产品介绍：官网信息提炼→叙事结构→成片节奏，同一流程换产品即出新片
- **安装**：`npx skills add topo-ai/ai-video-skills`（HyperFrames 渲染环境见仓内说明；作者为小红书“拓扑同学”）
- **怎么用它搞钱**：接 AI 资讯快报 / 产品介绍视频外包：检索→口播→成片一条线可按周交付；或做自己的资讯号，同一流程换选题即出新片，边际成本低
- **来源**：[topo-ai/ai-video-skills](https://github.com/topo-ai/ai-video-skills) · ⭐49 MIT（2026-05-18 推送，一年内；资讯快报 / 音效 / 简笔画 3 个 SKILL.md 逐个读过确认干货，约 1.5 万 / 1.1 万 / 0.6 万字；注：与库内 HyperFrames 引擎条目是“引擎 vs 垂类工作流”关系，不重复立引擎条目）

### Vincentwei1021/video-talkcraft（口播视频：配音→字级时间戳→Remotion 成片）
- **一句话**：中文口播稿 + 成品配音 → 本机 CPU 打字级时间戳 → SHOTBOOK 层矩阵分镜 → Remotion 电影感成片：108 张动效配方卡 + 七层镜头反 PPT 系统 + 三重验收——适合要把口播稿稳定变成“每句都有活的画面响应”的解说 / 科普视频的人
- **核心用法**：
  1. 装 skill，给口播稿 + 成品配音（或选 Fish Audio 从稿子合成配音与时间戳）
  2. 开工体检先行：共享依赖与无头浏览器一次装好，画幅与视觉语言（Apple 范式默认）先定
  3. 按流程走：文案 → 配音输入 + 时间戳 → 素材 → SHOTBOOK 层矩阵 → 实现（全局系统 → 首镜先做先确认 → 其余镜头）→ 渲染 → 三重验收（机器闸全过 + 1 轮审片修 P0/P1）
  4. 镜头铁律：一个节拍只有一个主角、说完就让位；新元素只在语义拍边界进场，禁止“一句一个新元素”；字幕句边界 = 全片时间锚点
  5. 交付可选续审 ≤3 轮；数字人生成不在本 skill 内，人物素材需自备
- **安装**：`git clone https://github.com/Vincentwei1021/video-talkcraft.git ~/.claude/skills/video-talkcraft`（SKILL.md 在仓根）
- **怎么用它搞钱**：接口播 / 解说 / 科普视频外包：稿 + 配音进、成片出，配方卡与验收闸是“一次过”的谈单证据；或做自己的口播号，同一管线换稿即出新片
- **来源**：[Vincentwei1021/video-talkcraft](https://github.com/Vincentwei1021/video-talkcraft) · ⭐2973（2026-10-12 推送；⚠️ PolyForm Noncommercial 1.0.0：非商用免费、商用需作者授权；X 原帖 @ganfanren_ai 2026-10-30 21:07 北京合集帖）

### YeJe-cpu/SeeCut（网感口播精剪：粗剪→动效样片→剪映分层草稿）
- **一句话**：把口播粗剪 + B-roll / 截图 / 录屏，自动剪成“网感口播精剪风格”动效样片：真实证据 + chip / 卡 / 大字 + 手作质感 + 弹簧动效，人像按“对你说露、给你看藏”调度——适合已有口播粗剪、想快速出网感成片的人
- **核心用法**：
  1. 给口播粗剪（+B-roll / 截图 / 录屏），走自循环：预检 → 素材理解 → 找真证据 → 编排 → HyperFrames 构建 → 硬门 + 两两对比自迭代（≤3 版）→ 配音效 → 交付 → 用户终审
  2. 开工前必读总纲 16 条 + 避坑 SOP（渲染铁律），跑预检脚本，缺依赖先装（HyperFrames CLI、Node 22+、ffmpeg、Python 3、faster-whisper）
  3. 交付两份：渲染成片（原声，不混音效）+ 剪映分层草稿（带音效轨，装了剪映引擎才出）
  4. 长任务每 15 分钟写一行 runlog；不做纯字幕 / 纯配音 / 纯生图 / BGM
- **安装**：`git clone https://github.com/YeJe-cpu/SeeCut.git && cp -r SeeCut/skill/seecut ~/.claude/skills/`（另装 HyperFrames CLI、Node 22+、ffmpeg、Python 3、faster-whisper）
- **怎么用它搞钱**：接口播精剪单：粗剪进、网感成片 + 可回剪的分层草稿出，剪映草稿是客户复改的交付物；或给自己的口播号批量做动效样片
- **来源**：[YeJe-cpu/SeeCut](https://github.com/YeJe-cpu/SeeCut) · ⭐628（2026-10-30 推送；⚠️ PolyForm Noncommercial 1.0.0：非商用免费、商用需作者授权；X 原帖 @ganfanren_ai 2026-10-30 21:07 北京合集帖）

### mileson/chaojifeng-video-design（超级峰视频设计方法论：音乐 + 仓库出片）
- **一句话**：把“怎么做视频”写成 AI agent 能照着执行的导演手册：先定观众要理解或感受到什么，再组织镜头、素材、文字与声音，从导演意图到可编辑计划、制作、审片、成片——适合给一段音乐、一个主题或一堆素材就要出片的人
- **核心用法**：
  1. 装 skill，给音乐 / 主题 / 素材，agent 先补齐受众、观众变化、事实、品牌、素材、画幅、时长、声音和用途
  2. 按职责加载：故事 / 镜头 / 声音 / 观众变化走 DIRECTOR.md + 任务路由；歌曲 MV 先读歌曲视觉导演 + 声画事件模型 + 音乐镜头与运动编排，有演唱先取得歌词时间线
  3. 交付可播放视频 + 必要编辑源 + 验证摘要；只要方案 / 分镜 / 单个动效时按明确范围完成；已有作品局部修改保留其他内容和稳定 ID
  4. direct 模式连续完成整片、内部检查和必要返修，不增加试片门禁；staged 模式在约定节点等待
  5. 模型与引擎中立，按任务加载风格包和技术能力；59 套影片风格开源集成（代码 MIT、样片 CC BY 4.0 转用署名）
- **安装**：`git clone https://github.com/mileson/chaojifeng-video-design.git ~/.codex/skills/chaojifeng-video-design`（其他支持 SKILL.md 的 agent 放对应 Skill 路径）
- **怎么用它搞钱**：接音乐 MV / 品牌短片 / 产品演示单：一个音乐 + 一个仓库就能出片是小白友好的卖点；或做“音乐驱动视频”教程，59 套风格 = 59 期拆解素材
- **来源**：[mileson/chaojifeng-video-design](https://github.com/mileson/chaojifeng-video-design) · ⭐587 MIT（2026-10-29 推送；X 原帖 @ganfanren_ai 2026-10-30 21:09 北京，@Mileson07 评论补充：主打基于一个音乐、一个代码仓库生成视频、强调转化复刻）

### bozhouDev/video-skills-toolkit（自媒体视频全链路工具包：对标拆解→二创→口播成片→封面）

- **一句话**：面向自媒体视频创作的 10 技能工具包：抖音/小红书爆款对标证据包→二创迁移→MiniMax 配音导演稿→字幕→导演契约→HyperFrames 口播成片→BGM→抖音封面，一条链走完——适合想把"对标拆解→二创→成片"做成固定流程的人
- **核心用法**：
  1. 先跑 `viral-video-benchmark`：扫描对标账号近期作品，用确定性规则判爆款、建证据包、做八部分拆解并归档（只拆解，不自动生成二创稿）
  2. `media-to-transcript` 下载对标视频、火山 ASR 出逐字稿；`content-remix` 把拆解出的爆款机制迁移成自己的图文/口播草稿（必须替换原作者事实与表达，不自动发布）
  3. 定稿逐字稿后走 `minimax-voice-director` 出可审批的声音导演稿、选 Take 再发布最终人声；`audio-to-subtitles` 从定稿音频建 SRT/VTT/对齐 JSON 时间轴
  4. `video-script` 生成导演契约/Beat Graph/制作规格；`talking-head-hyperframes` 建固定舞台，`hyperframes-scene-animator` 逐镜实现动效与声音 cue，走 proof 预览审查闭环
  5. `music` 只在已登记音轨不适用时调 ElevenLabs 生成可循环 BGM（默认短、纯音乐、不抢人声）；`douyin-cover` 在标题与发布方向锁定后出封面
- **安装**：`git clone https://github.com/bozhouDev/video-skills-toolkit.git && cp -R skills/* ~/.agents/skills/`（须整目录复制，脚本/references/测试夹具是包的一部分；另需 MiniMax/火山 ASR/ElevenLabs 等 key，二创依赖个人设定库）
- **怎么用它搞钱**：接"对标拆解+二创成片"代做单：给客户账号做爆款证据包→迁移脚本→口播成片全套；或自己起矩阵号，同一套流程多账号复用
- **来源**：[bozhouDev/video-skills-toolkit](https://github.com/bozhouDev/video-skills-toolkit) · ⭐178 MIT

### unclejobs-ai/motion-video-skill（动态图形宣传片：参考片量化 + 七阶段门禁验收）

- **一句话**：15–90 秒动态图形/宣传片/角色视频 skill：先把参考片量化成数字（切点/运动/模糊/颗粒/观感），再过 7 个带脚本门禁的阶段，门禁不过不进入下一阶段——适合要"效果可验收"而不是抽卡出片的人
- **核心用法**：
  1. `npx skills add unclejobs-ai/motion-video-skill --skill motion-video-production`，先回答 6 问（投放平台/时长画幅/可用工具/避坑项/参考片/引擎）
  2. 阶段 0 参考片量化：切点、运动、模糊、颗粒、观感全部记成数字，成片用同一套指标复测
  3. 阶段 1–6 逐关过：故事（BPM/音乐同步表/场景表）→角色（一段式描述+配色+角色表）→关键帧（查重/画幅）→片段（时长/帧数/首帧匹配）→音乐配音（单一 voice ID/对白文件）→剪辑（节拍网格/切点连续性/响度）
  4. 门禁脚本 exit 0 放行、exit 1 按 `qa/gate-<stage>.txt` 列出的问题修完再跑；人眼才能判的（如第 2 秒起脸漂移）必须看帧条写 review 才放行
  5. 演示 5 秒排版片约 30 秒渲染：Remotion 引擎 probe 通过再正式渲染
- **安装**：`npx skills add unclejobs-ai/motion-video-skill --skill motion-video-production`（需 Node 24+、ffmpeg、Python 3；Remotion 与 HyperFrames 双引擎）
- **怎么用它搞钱**：接"产品宣传片/动态海报"定制单：参考片量化+门禁验收让报价有验收标准；同一套门禁多客户复用，返工率低
- **来源**：[unclejobs-ai/motion-video-skill](https://github.com/unclejobs-ai/motion-video-skill) · ⭐195 MIT

### nopefallacy/vertical-video-editing-skills（竖屏短视频编辑标准：钩子语法 + 渲染验证门禁）
- **一句话**：把脚本 + 口播/旁白素材剪成创作者级竖屏短片的编辑标准：钩子语法、A-roll/B-roll 主线、0.2 秒级非节拍剪辑、编辑设计系统 + 渲染前必过的验证门禁——适合已有脚本和素材、要“剪出来不像模板”的人。
- **核心用法**：
  1. `npx vertical-video-editing-skill` 装到 ~/.claude/skills/video-editing，备好 Node、HyperFrames（`npx hyperframes --version` 能跑）、ffmpeg/ffprobe
  2. 按不可跳过的五步走：init → preview → lint → render → verify，跳步或改顺序即算没做完
  3. 先定风格包：styles/<style>/FRAME.md 定视觉语言（衬线/无衬线标题混排、纸面舞台与暗格背景、分屏缝线字幕、高亮条、名片 pill 等），同款可转 16:9/1:1 但节奏按 9:16 写
  4. 剪辑按钩子语法 + A-roll/B-roll 主线排：切点不做均匀 1 秒节拍、最短 0.2 秒，推镜/缩放带防抖规则，字幕做关键词强调 + 分层音效压在人声之下
  5. 出片前必过验证门：预览截图 + ffprobe + 抽帧点检 + 渲染门禁脚本，任一不过不交付
- **安装**：`npx vertical-video-editing-skill`（需 Node 16+、HyperFrames、ffmpeg/ffprobe）
- **怎么用它搞钱**：接口播/知识类竖屏剪辑单：钩子语法 + 验证门禁就是“成片质量可验收”的谈单证据；同一风格包多客户复用，返工率低
- **来源**：[nopefallacy/vertical-video-editing-skills](https://github.com/nopefallacy/vertical-video-editing-skills) · ⭐84 MIT

### Emily2040/seedance-2.0（Seedance 2.0 提示词操作系统：28 个子 skill + 门禁）
- **一句话**：Seedance 2.0 的全套提示词操作系统：根 skill 路由 + 28 个子 skill（镜头/运镜/光线/角色锁定/续接/排障/版权/反 AI 味），覆盖 Dreamina/即梦/CapCut/豆包/fal 等全平台，适合要系统化做 Seedance 短片的人
- **核心用法**：
  1. 先 clone 再跑安装器：`git clone https://github.com/Emily2040/seedance-2.0.git && cd seedance-2.0 && python scripts/install_codex_skill.py --client codex --scope user`（Claude Code 用 `--dest` 装到 `~/.claude/skills/seedance-20/`）
  2. 单个短镜头走 Fast Lane：seedance-interview-short 快速定 brief → seedance-prompt-short 出 40–110 词紧凑提示词，不跑全套门禁
  3. 长片/连续镜头走完整 Operating Loop：Director's Read 定十字段导演解读 → Mode Gate 选 T2V/I2V/V2V/R2V/首尾帧 → Sequence Gate 管续接与连续性
  4. 按需加载子 skill：运镜查 seedance-camera、光线查 seedance-lighting、角色漂移查 seedance-characters、翻车查 seedance-troubleshoot；版权/真人肖像先过 seedance-copyright 安全门
  5. 提示词不等于付费生成：每次生成前先确认供应商、素材与花费上限；不确定的平台参数先查 api-status/source-registry，不猜数字
- **安装**：`git clone https://github.com/Emily2040/seedance-2.0.git && cd seedance-2.0 && python scripts/install_codex_skill.py --client codex --scope user`（README 官方安装方式）
- **怎么用它搞钱**：接 Seedance 短片代制单：28 个子 skill 就是报价单上的分项能力（导演解读/分镜/续接/排障），同一套流程多客户复用；或自己跑 Seedance 矩阵号，Fast Lane 批量出单镜头
- **来源**：[Emily2040/seedance-2.0](https://github.com/Emily2040/seedance-2.0) · ⭐8718 MIT

### zenstory-ai/drama-skills（短剧+漫剧 12 技能全流程：点子到成片）
- **一句话**：漫剧工作室上千个项目蒸馏出的 12 技能短剧/漫剧全流程：原著分析→分集剧本→视觉设定→分镜→图片/视频提示词→确认后生产→剪辑成片→审查，适合要"从小说到成片"一条龙的人
- **核心用法**：
  1. `npx skills add zenstory-ai/drama-skills -y -g`（需 Python 3.9+；剪辑成片另需 ffmpeg/ffprobe）
  2. 五份 Markdown 是唯一创作记录：剧本.md/视觉设定.md/分镜.md/图片提示词.md/视频提示词.md，剪辑时加剪辑单.md；只做部分阶段就交付对应文档
  3. 连续性用"能原样贴进提示词的短语"锁死：造型/服装/道具写成连续性锁，关键帧写明视觉依据，检查脚本核对引用
  4. 先预览、确认，再花钱生产：图片/视频/配音/音乐任务先在文件里看到准确内容参数，明确确认后才调外部接口；供应商凭据不进项目
  5. 成片也在套件里：剪辑 skill 逐段写入点出点依据，字幕逐字取自剧本，统一响度后渲染
- **安装**：`npx skills add zenstory-ai/drama-skills -y -g`（需 Python 3.9+、ffmpeg）
- **怎么用它搞钱**：接小说改编短剧/漫剧代制单：12 技能就是 12 个交付节点，按阶段收费；样片实证 68 秒竖屏成本约 40 元，成本透明好报价；或自己跑短剧矩阵号
- **来源**：[zenstory-ai/drama-skills](https://github.com/zenstory-ai/drama-skills) · ⭐6271 MIT

### liangdabiao/Seedance2-Storyboard-Generator（Seedance 分镜生成器：文-资-视-剪）
- **一句话**：小说/故事→多集 Seedance 2.0 短剧：剧本创作套路（冲突前置+情绪拉扯+阶段打脸+结尾留钩）→资产提示词→逐镜分镜脚本，适合已有故事、缺"剧本怎么写才像短剧"的人
- **核心用法**：
  1. `npx skills add liangdabiao/Seedance2-Storyboard-Generator`，把完整小说/文章或简短大纲交给 Agent
  2. 先确认制作参数：视觉风格/总时长（短剧 5 集×15 秒≈75 秒）/画幅（16:9/9:16/2.35:1）/情感基调/一句话卖点
  3. 按"文-资-视-剪"走：剧本创作与分镜拆解→角色/场景/道具资产库→多模态直出视频→后期剪辑修补
  4. 剧本套单集公式：冲突前置+情绪拉扯+阶段打脸+结尾留钩；第一集开头做"黄金三秒"（强画面/强台词/强冲突/强反差/强悬念），每集 3 场戏左右、结尾必留钩
  5. 资产提示词覆盖 GPT-Image-2/Seedream/Nano Banana Pro 等生图模型；分镜脚本按 Seedance 2.0 格式出，含 STYLE LOCK/视觉锚定/HARD CUT/音效设计
- **安装**：`npx skills add liangdabiao/Seedance2-Storyboard-Generator`（可搭配即梦 CLI 生图生视频）
- **怎么用它搞钱**：接网文改编短剧剧本+分镜单：套路公式让出稿速度可承诺，按集收费；或把自己的小说批量改编成短剧投抖音/红果
- **来源**：[liangdabiao/Seedance2-Storyboard-Generator](https://github.com/liangdabiao/Seedance2-Storyboard-Generator) · ⭐3135（⚠️ 该仓库暂无 LICENSE 文件，商用前请确认授权）

### 0xsline/short-drama（短剧剧本创作：13 题材+合规审查+出海版）
- **一句话**：短剧剧本创作全流程 skill：13 种题材模板+四层反派+五种钩子+节奏曲线+付费卡点+合规审查+海外英文版，适合写付费短剧剧本、要过审出海的人
- **核心用法**：
  1. `git clone https://github.com/0xsline/short-drama.git ~/.claude/skills/short-drama`，在任意目录启动 AI 编程助手即用
  2. 先定题材与反派：13 种题材（霸总/甜宠/复仇/穿越/重生/悬疑/宫斗…）×四层反派递进（小→中→大→隐藏），再排节奏曲线（起势 15%→攀升 30%→风暴 35%→决战 20%）
  3. 每集结尾埋钩子：悬念/反转/情绪/信息/危机五种钩子选其一；10–15% 的集数设付费卡点，爽感按 8 类要素配比
  4. 过质量自检+合规审查：红线检测/高风险内容扫描/正能量价值观校验，不合规先改再交付
  5. 出海直接换格式：国内格式（△镜头+♪配乐）切海外格式（INT./EXT.+WIDE SHOT），同一剧本双版交付
- **安装**：`git clone https://github.com/0xsline/short-drama.git ~/.claude/skills/short-drama`（README 官方安装方式）
- **怎么用它搞钱**：接付费短剧剧本代写单：题材模板+付费卡点就是可承诺的交付结构，按集收费；或自己写剧本投抖音/红果分账，合规审查降低下架风险
- **来源**：[0xsline/short-drama](https://github.com/0xsline/short-drama) · ⭐1789 MIT

### zenstory-ai/video-recap-skills（视频解说成片：看片→写稿→配音→剪辑→剪映草稿）
- **一句话**：把一段或几段视频做成中文解说成片：看画面写解说词、配音合成、剪辑混音加字幕，成片一键导成剪映草稿接着改，适合做影视解说/盘点号的人
- **核心用法**：
  1. `git clone https://github.com/zenstory-ai/video-recap-skills.git`，本地装 ffmpeg，远程配一个小米 MiMo key
  2. 给视频路径+想要的成片：Agent 先理解画面与对白，再定故事与视听方案（video-understanding → video-script）
  3. 按 7 技能走：切镜头→看画面写解说词→配音→剪辑→混音→字幕→组装，支持 .mp4/.mov/.mkv/.webm
  4. 成片一键导出剪映/CapCut 草稿，细节继续在剪映里改，不用 GPU
  5. 创作产物全留档：故事计划/声音分工/旁白/时间线/QC 报告/看片修改记录可查
- **安装**：`git clone https://github.com/zenstory-ai/video-recap-skills.git`（需 ffmpeg + 小米 MiMo key）
- **怎么用它搞钱**：接影视解说/盘点视频代做单：原片→解说成片一条龙，按条收费；或自己起解说号，同一套流程批量做合集吃流量
- **来源**：[zenstory-ai/video-recap-skills](https://github.com/zenstory-ai/video-recap-skills) · ⭐722 MIT

### phileiny/h3-storyboard-skill（MiniMax H3 分镜与表演：实测规则）
- **一句话**：把剧本拆成 H3 拍得出来的分镜表：每颗镜头最多 2–3 个表情节拍、构图先于内容、尺寸讲裁切关系、验收看 PSNR 数字——适合用 MiniMax H3 拍短剧/漫剧、总被"面瘫脸"卡住的人。
- **核心用法**：
  1. 先数节拍再写提示词：一颗镜头最多装 2–3 个表情节拍，多了就拆镜——实测 7 秒单镜装 9 个节拍，脸全程不动（PSNR 37–42dB，42dB 约等于冻帧）；拆成三颗 2–3 秒单节拍镜头后，每个节拍都落地（22–23dB）
  2. 顺序不能反：先定"这颗要让观众感受到什么"，再定构图（机位高度/景别/人在画面里的位置/前景/视线方向），最后才写内容；景别永远不是顺手填的，中性构图等于访谈感
  3. 尺寸讲裁切关系不讲分数（"画面三分之二高"实测只渲出 45–52%），形状和比例交给参考图；没有对白的角色用身体演（下颌收紧改成肩膀下沉的呼气）
  4. 先定机位再写表情：角色看的东西不在画内，H3 会让他直视镜头；`<d>` 对白标签会把时长重新分配给带台词的镜头（实测情绪镜 55 帧→84 帧、后一镜被压到 42 帧丢了背景人物），慎用
  5. 验收用数字不用眼睛：按 PSNR 分贝表读每一拍有没有发生；表演的最后一步靠剪接（死帧用插入镜头盖、情绪转折两头对接），不要一直改提示词
- **安装**：`npx skills add phileiny/h3-storyboard-skill`
- **怎么用它搞钱**：接 H3 短剧分镜/导演单：按"剧本→分镜表→H3 提示词"交付，实测规则写进交付标准、返工次数可承诺；或自己跑 H3 漫剧/短剧号，分镜表就是出片速度。
- **来源**：[phileiny/h3-storyboard-skill](https://github.com/phileiny/h3-storyboard-skill) · ⭐207 MIT（2026-10-03 推送；每条规则分已验证/部分验证/推断三档标注，见 SOURCES.md）

### jtydhr88/screenwriting-skills（编剧手艺 26 技能：契诃夫/小津/《继承之战》方法论）
- **一句话**：47 本编剧手艺书 + 23 卷剧本蒸馏出的 26 个编剧 skill：人物冲突、对话、场景、类型解剖、季播剧引擎、编剧室流程全套——适合写短剧/剧集剧本、总觉得人物扁平对白没劲的人。
- **核心用法**：
  1. 装一次两边通用：Claude Code 插件市场 `/plugin marketplace add jtydhr88/screenwriting-skills` + `/plugin install screenwriting@screenwriting-skills`；Codex 同样可用；skill 正文为中文，提问用什么语言就回什么语言
  2. 人物先于情节：用 sw-character-conflict 按埃格里三维（生理/社会/心理）+ 麦基"压力下的选择揭示真相" + 陆军"人物要活"八要建人物，配角只为刻画主人公的维而存在
  3. 对白与场景分开练：sw-dialogue 管"一两句刻画主要特征"，sw-scene-craft 管场景内的冲突推进；人物扁平先查三维缺哪维，对白没劲先查"渴望 vs 错误信念"有没有立住
  4. 写季播/系列剧直接调系列组：sw-series-engine-bible（系列引擎圣经）+ sw-series-structure + succession-series-writing（《继承之战》写法）+ sw-writers-room（编剧室流程），先定引擎再写单集
  5. 风格有现成锚点：契诃夫 dramaturgy、小津 screenplay style、日/韩/法编剧、中式戏曲（板腔/曲牌）各有专属 skill，写对应风格直接调、不用从零描述
- **安装**：`git clone https://github.com/jtydhr88/screenwriting-skills.git && cp -r screenwriting-skills/plugins/screenwriting/skills/* ~/.claude/skills/`（插件市场安装见核心用法第 1 步）
- **怎么用它搞钱**：接短剧/剧集剧本单：26 个 skill 就是"人物/对白/场景/季播引擎"的交付清单，按阶段报价；或自己写短剧剧本投红果/抖音，盲测三轮全赢对照组是谈单证据（UnderleveledBuilder 短剧 skill 盲测第一轮 2026-10-18，Opus 与 GPT 双评审三次全赢）。
- **来源**：[jtydhr88/screenwriting-skills](https://github.com/jtydhr88/screenwriting-skills) · ⭐2420 MIT（2026-10-03 推送；26 个 SKILL.md，169–326 行/个）

### digitalsamba/claude-code-video-toolkit（一句话成片：开源模型几分钱出片）
- **一句话**：给一句话 brief 就出成片：脚本、AI 配音、配乐、画面、剪辑、质检全包，走开源模型、按云成本几分钱——适合接产品宣传片/讲解视频单、不想为每个镜头付 API 钱的人。
- **核心用法**：
  1. 一句话成片走 job 路线：写场景 spec 交 video_job.py，配音/配图/字幕/成片/QC 全自动跑完，轮询拿 MP4——不用守在终端等
  2. 要改得细走 session 路线：把模板或 example 拷到 projects/<name>/，按它指名的 skill 改代码、Node 渲染、看结果再改；脚本、contact sheet、成片三处 review 点先给客户过目再往下花钱
  3. 按需求选模板：概念讲解短片用 concept-explainer-short、App 演示用 synthetic UI（读源码）或 Playwright 录屏、产品发布用 product-demo、数据故事用 DataChart、30 秒内广告用 moviepy 音频锚定
  4. 配音/出图/音乐全走开源模型：Qwen3-TTS 配音、FLUX.2 出图、ACE-Step 配乐，部署到自己的云 GPU 按量付费；Cloudflare R2 免费 10GB、Modal 每月 $30 免费额度够做几条 5 分钟片子
  5. 先零成本试渲染：examples/hello-world 里 npm install && npm run render，不用任何 key 直接出 MP4，确认链路通了再配云
- **安装**：`npx skills add digitalsamba/claude-code-video-toolkit`（需 Node 22+、uv；进 Claude Code 后跑 `/setup` 配云 GPU/存储/配音，约 5 分钟）
- **怎么用它搞钱**：接"一句话出成片"单：产品宣传片/讲解短片/发布视频按条报价，成本是云 GPU 的几分钱、不是按秒计的 API 账；或自己批量做产品演示号，模板复用摊薄成本。
- **来源**：[digitalsamba/claude-code-video-toolkit](https://github.com/digitalsamba/claude-code-video-toolkit) · ⭐3158 MIT（2026-11-09 推送；SKILL.md 32.8KB 已核验，Agent Skills Hub 16 仓端到端实测 4/4 通过）

### vincentsch/explainroo（零成本讲解视频：本地配音+画布渲染）
- **一句话**：写两份文件就出带旁白的讲解视频：本地 Kokoro 配音、Whisper 逐词对时、Chrome 画布渲染，不用任何 API key——适合做知识讲解/产品演示/教程短视频、想零成本起号的人。
- **核心用法**：
  1. 一句话唤醒：`npx --yes explainroo docs`，按打印的指引走；agent 模式下直接给主题、时长、风格，剩下交给它
  2. 只写两个文件：script.md 写旁白说什么，scenes.js 画观众看到什么；每个画面都能卡在旁白说的某个词上出现
  3. 配音本地跑不用 key：Kokoro 在本机读脚本（中文需 Python 3 + misaki，日/中/英/西/法/意/葡/印地语都支持）；要换音色再接 ElevenLabs/Cartesia 或自己的录音
  4. 对时靠 Whisper：听旁白写下每个词的时间点，画面、字幕、音效全按词点对齐；音乐和音效自动加，ffmpeg 合成 MP4
  5. 发出去也包了：publish 能推 YouTube（自己的 Google 账号登录）、Buffer（免费档）、Blotato（需 key，走付费计划）；先用 `publish --dry-run` 验一遍再真发
- **安装**：`npx --yes explainroo`（免安装；需 Chrome + ffmpeg；中文配音另需 Python 3 + misaki）
- **怎么用它搞钱**：接知识讲解/产品演示视频单：零 API 成本就是利润，同一套 script.md + scenes.js 换主题批量出；或自己做讲解号，YouTube/短视频平台跑广告与商单。注意与库内 anything2explainer 的区别：那个是 Remotion 黑底 MG 路线，这个是画布渲染+本地配音、零 key 成本，Agent Skills Hub 实测出片最快（2.0 分钟）。
- **来源**：[vincentsch/explainroo](https://github.com/vincentsch/explainroo) · ⭐1742 MIT（2026-11-09 推送；SKILL.md 12.2KB 已核验，0.5 版支持 npx 直跑）

### RoverEva/eva-video-style（口播 22 套模板：代码渲染定稿）
- **一句话**：把口播原片+双语字幕丢进去，22 套现成动态设计模板任选，代码逐帧渲染、结果确定可改——适合做双语口播/知识分享号、想要"一眼认得出是你"的固定视觉风格的人。
- **核心用法**：
  1. 先选模板再开工：22 套按用途分——T01 酸性青柠做开场钩子、T02 电光蓝控制台摆数字对比、T08 霓虹讲解讲概念、T10 HUD 发布会发公告、T20 快节奏社媒做竖屏能量感、T24 奢华裸色做高端个人品牌；不指定就按"Best for"表自动配
  2. 准备两样输入：口播原片 + 双语 SRT 字幕；引擎按字幕词点把色卡、大字、录屏准时弹出来
  3. 死守四条底线：16:9 1920×1080 30fps、绝不加背景音乐（只留原声+短音效，终混约 -16 LUFS）、说话人整颗头永远在画内、所有输出进新版本文件夹、绝不覆盖原片
  4. 对照 demo 改：每套模板都有同一条 15 秒自我介绍的成片 demo，照着抄结构最快；T19 真实影像引入只用你自己的素材、不编造背景图，标题不画品牌 logo
  5. 先验 layout 再全渲：`node scripts/render.mjs template/section/index.html --stills check --times 1,4,8` 看 1/4/8 秒静帧，没问题再整段渲染
- **安装**：`npx skills add RoverEva/eva-video-style`（另需 `npm install && npx playwright install chromium` + `pip install numpy opencv-python onnxruntime`）
- **怎么用它搞钱**：接双语口播包装单：22 套模板就是 22 种"风格菜单"，客户点单、你按模板出片；或自己做口播号，固定模板=固定人设，更新成本只剩录口播。注意：模板全是 16:9 横屏，竖屏需重新排版；T07 卡通版需作者本人的卡通素材。
- **来源**：[RoverEva/eva-video-style](https://github.com/RoverEva/eva-video-style) · ⭐170 MIT（2026-11-10 推送；SKILL.md 已核验，22 套模板各有成片 demo）

### artemnovitckii/claude-animation-skills（无素材动画 Reels：6 套代码动画）
- **一句话**：不用任何素材，6 个 skill 直接代码画出 Reels 动画：3D 卡通讲解、火柴人、极简线条、3D 地图路线……30–45 秒竖屏成片——适合做知识类 Reels/Shorts、没空拍素材又想有画面的人。
- **核心用法**：
  1. 一次装好：`git clone` 后跑 `./install.sh`，6 个 skill 链进 `~/.claude/skills/`，变成 `/stick-figure`、`/graph`、`/map-route` 等命令；要配音再加 `./install.sh --voice`（约 1GB 本地语音模型，一次下载）
  2. 一句话出片：`/stick-figure` 给问题或主题就行——亮色卡通世界、粗线条火柴人、1–2 词字幕、甩镜转场，配音逐词对时；自带 37 秒"海盗眼罩"完整示例，照着改最快
  3. 按题材挑 skill：讲概念用 3D 卡通讲解、讲"假如"用火柴人、讲流程用极简线条、讲路线用 3D 地图、讲对比用 Zach D Films 风格
  4. 改片改代码不改提示词：每条 Reel 就是一个文件夹（script.json 旁白 + captions.json 字幕替换 + web/shots.js 镜头表），镜头是 `SHOTS.push({start, end, tr, draw})`，加道具改 env.js
  5. 音乐音效全合成：audio.py 现场合成配乐和卡通音效，不用找版权音乐
- **安装**：`git clone https://github.com/artemnovitckii/claude-animation-skills.git ~/claude-animation-skills && cd ~/claude-animation-skills && ./install.sh`（需 macOS/Linux + ffmpeg + Node 18+ + Python 3.9+；或 Claude Code 插件市场 `/plugin install animation-skills@claude-animation-skills`）
- **怎么用它搞钱**：接知识类竖屏动画单：无素材=零拍摄成本，6 套风格就是 6 条产品线；或自己做"冷知识"Reels 号，火柴人那套与库内 stickman-video-director 同赛道但这是 6 风格打包、各有现成引擎。注意：同作者还有 claude-editing-skills（口播剪成 Reels，64★），与本轮新收 eva-video-style 角度重叠，本轮暂不收、记观察。
- **来源**：[artemnovitckii/claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills) · ⭐3937 MIT（2026-10-30 推送；SKILL.md 已核验，LICENSE 文件为 MIT 文本）

### alchaincyf/huashu-motion（商业级产品宣传片：说一句出片，指着画面改）
- **一句话**：给产品一句话，Agent 先给三个方向挑、自己写谱配乐、代码做片，成片后指着画面点一下就能只改那一处——适合做产品发布片、品牌宣传片、解说视频的人
- **核心用法**：
  1. `npx skills add alchaincyf/huashu-motion`，跟 agent 说一句话（"给我的产品做个 30 秒发布片"），它先读产品、给三个方向挑
  2. 定方向后 agent 写 treatment、作曲配乐，代码做片（HTML + GSAP，浏览器里实时预览）
  3. 按 C 点画面写意见：评论带时间点、场景、点中元素与源码位置，agent 只改那一处，改完预览停在原处刷新，每版可撤回
  4. 过质量门：真实素材先进 materials/、三方向确认、treatment 先行、`om check` 0 错误、`om qa` 干净才交付
  5. 三关自测：是不是这个产品（遮 logo 还认得出吗）、能量有没有形状（3 秒内钩子、有爆发有停顿有峰值）、有没有哪段是"带字幕的幻灯片"
- **安装**：`npx skills add alchaincyf/huashu-motion`（需 Chrome + ffmpeg；配音可选 ElevenLabs）
- **怎么用它搞钱**：接产品发布片/品牌宣传片单：一句话出片 + 指着画面改，客户改稿成本极低；或自己做产品测评号，同一套流程批量出片。
- **来源**：[alchaincyf/huashu-motion](https://github.com/alchaincyf/huashu-motion) · ⭐3870 MIT（2026-11-11 推送；SKILL.md 27.2KB 已核验）

### HeyChengC/vibe-knowledge-film（抖音 Vibe 知识大赏：无旁白知识短片）
- **一句话**：复刻抖音爆款"Vibe 知识大赏"：无旁白知识短片，观众读底部一行字幕、看屏上把这句话演出来，全片代码逐帧画——适合做科普/知识类短视频的人
- **核心用法**：
  1. 把文案或选题丢给 skill：先给每个概念找外行认得的形象（先找形象再写文案），句子里说到什么屏上就是什么、动词真的发生
  2. 选画风：夜曲（讲底层难懂的知识）或寓言（把心理、行为逻辑演出来），先出 30 秒样片确认再做全片
  3. 按分镜表写 film.js：Canvas + seek(t) 逐帧画，Playwright 截图 + ffmpeg 合成，音效配上、BGM 自加
  4. 八条规矩自检：一个世界、一把尺子、几样道具用到底，每句只改一处；先例子后道理；每个事实带出处
  5. 交付 storyboard.md + film.js + renders/final.mp4；只做 16:9 横屏、无人声，口播讲解片不用这个
- **安装**：把目录拷到 `~/.claude/skills/vibe-knowledge-film`，`pip install -r requirements.txt && python -m playwright install`（需本机 Chrome + ffmpeg）
- **怎么用它搞钱**：接知识科普短片单：无拍摄无配音成本，一套流程多题材复用；或自己做知识号，Vibe 大赏画风在抖音已有验证过的流量。
- **来源**：[HeyChengC/vibe-knowledge-film](https://github.com/HeyChengC/vibe-knowledge-film) · ⭐2121（2026-11-11 推送；SKILL.md 16.1KB 已核验，LICENSE 文件为 MIT 文本）

### cth9191/animate（代码做动画短片：7 套风格 + 故事语法）
- **一句话**：用代码做程序化动画短片：7 套内置风格（剪纸/交叉排线/riso/素描本/数学/像素/等距）或按你的参考图定制画风，故事、配乐、卡点全包——适合做讲解、历史、小故事动画的人
- **核心用法**：
  1. 装插件：`/plugin marketplace add cth9191/animate`，`/plugin install animate@animate`（或把 plugins/animate/skills/animate/ 拷到 ~/.claude/skills/animate/）
  2. 三道便宜确认再开工：先定故事节拍表（事实先联网核查）→ 再定 2–4 张全尺寸风格帧 → 再过逐镜分镜板，每步等你点头
  3. 自带乐曲：给一首歌就测速、标小节、卡副歌切点，或代码现谱；配音走 ElevenLabs + faster-whisper 逐词对时
  4. 真实产品入画：截你网站/Logo 的真实图放进风格里演；一次成片出 9:16、1:1、4:5、16:9 四画幅
  5. 交付带实测验收：切点落在节拍网格上、故事弧线响度、主角锚定、最响时刻在静默之后，逐项量过才交片
- **安装**：Claude Code 插件市场 `/plugin marketplace add cth9191/animate`，`/plugin install animate@animate`（需 Node 18+、Playwright + Chromium、ffmpeg）
- **怎么用它搞钱**：接讲解/历史/品牌故事动画单：纯代码出片零拍摄成本，7 套风格就是 7 条产品线；或自己做知识动画号，风格帧先确认再开工、返工少。
- **来源**：[cth9191/animate](https://github.com/cth9191/animate) · ⭐3133 MIT（2026-11-11 推送；SKILL.md 18.2KB 已核验）

### oil-oil/oil-cover（视频封面：真实选帧 + 三画幅一次出）
- **一句话**：从真实视频里选帧做封面：本地筛高清候选帧、多模态模型按语义选帧，一次并行出小红书 3:4、B 站 4:3、个人空间 16:9 三画幅——适合发小红书/B 站、封面决定点击率的人
- **核心用法**：
  1. `npx skills add oil-oil/oil-cover`，给视频路径 + 标题/主题，脚本先本地扫描评分筛出高清候选帧
  2. 多模态模型按语义选帧（不上传整段视频），标题锁定进各画幅提示词；有标题时 Logo 匹配不再回退到字幕里的次要品牌
  3. 两档执行：脚本模式（Python + ffmpeg + ZenMux key，高保真可复现）或 Agent 自主模式（宿主自带生图能力，零 key）
  4. 封面规范走 references/cover-rules.md：构图、背景层、字体标题、点缀、自动质检、提示词骨架，一次成型整图生成，不靠本地贴字拼图
  5. 创作者头像可选合成右下角；已验收的版本直接复用，缺哪版只补哪版
- **安装**：`npx skills add oil-oil/oil-cover`（脚本模式需 Python 3.9+、ffmpeg 与 ZenMux key；自主模式零外部依赖）
- **怎么用它搞钱**：接账号封面代做/封面优化单：三平台三画幅一次交付；或自己做号，封面点击率是小红书/B 站最便宜的流量杠杆。
- **来源**：[oil-oil/oil-cover](https://github.com/oil-oil/oil-cover) · ⭐361（2026-11-09 推送；SKILL.md 17.3KB 已核验，LICENSE 文件为 MIT 文本）

### Yari-tuber/mv-director（音乐 MV：听懂歌词、卡准节拍）
- **一句话**：给一首歌和歌词，AI 先分轨听懂音乐、逐句写分镜，再用代码画一支卡准节拍的音乐 MV——适合做 MV、音乐宣发、翻唱视频的人
- **核心用法**：
  1. 给歌 + 歌词：demucs 分轨（鼓/人声等），找每拍、每小节、副歌和抽鼓；对齐模型把每字开唱时间对到约 0.1 秒
  2. 先写歌意：这首歌讲什么、主角是谁、情绪怎么走，再逐句写分镜，每句画面演出这句在说什么
  3. 挑画风：可借 lemo-opuscar、花叔 huashu-art-motion 等库内风格库的画风，skill 先翻一遍推荐最配的几个问你要哪个
  4. 卡点渲染审片：镜头切在小节头上、进副歌那一拍画面炸开、字在唱出来那一刻出现；渲 1080p 60 帧后从成片里实测字幕对齐与跟拍，不合格自己改
  5. 画面全用代码画（HTML Canvas 逐帧渲染），不用生图
- **安装**：`git clone https://github.com/Yari-tuber/mv-director ~/.claude/skills/mv-director`（需 Python 3.9+、ffmpeg、demucs/torch；对齐模型首次约 1.8GB）
- **怎么用它搞钱**：接音乐 MV/翻唱视频单：代码出片零拍摄成本，卡点是 MV 最难外包的一环；或自己做音乐号，同一首歌多画风就是多条视频。
- **来源**：[Yari-tuber/mv-director](https://github.com/Yari-tuber/mv-director) · ⭐154 MIT（2026-10-30 创建，2026-11-11 推送；SKILL.md 10.2KB 已核验）

### cinecode（代码拍电影：短片/广告/MV 一句话开工）
- **一句话**：用代码拍电影：AI 编程智能体写剧本、用代码逐帧画画面、设计声音，最后交出 MP4——适合想开无脸频道、做广告/产品片/讲解视频，又不想买相机请剪辑的人
- **核心用法**：
  1. 选模式：Quick（≤3 分钟，单 HTML 文件 + Web Audio 配音，低清草稿、两轮修改）或 Film（六道门：风格帧→分镜→animatic→three.js 渲染→分层声音，每步过审才继续）
  2. 先看后问：剧本、分镜、静帧先摆出来再问你要不要改；没想法时给 2–3 个解读方向，随机种子防撞款
  3. 音乐永远你定：开放授权录音 / 自己的歌 / 代码写 / 不要，四选一，长片可按幕换曲
  4. 素材合规：每个外部文件记 LICENSES.csv，版权片/静帧只当情绪参考不进画面；成片按 -14 LUFS 做母带
  5. 条件：Node 22+、Python 3、ffmpeg、Chrome 即可，零付费服务；旁白可选自己的 Gemini key（免费额度）或 ElevenLabs
- **安装**：`git clone https://github.com/sarpstar/cinecode.git ~/.claude/skills/cinecode`（Cursor 改 `~/.cursor/skills/cinecode`）
- **怎么用它搞钱**：接"一句话出片"定制单（短片/广告/产品片/MV/讲解视频）：零拍摄零模型费，改文案改数字就重渲；或自己开无脸频道，Quick 模式当天出片。
- **来源**：[sarpstar/cinecode](https://github.com/sarpstar/cinecode) · ⭐3645 MIT（2026-11-03 创建；SKILL.md 32.8KB 已核验；中文 README 自带）

### motionmaxxing（动效导演：把 AI 味视频做成设计师手笔）
- **一句话**：按 53 个专业作品逐帧量出的节拍规律做动效宣传片（发布片/产品推广/功能揭示/品牌片头）：先定"只有这个品牌能拍的点子"，再用实测曲线做动画，最后拿脚本门验收——适合觉得 AI 视频"一眼假"、要拿去给客户看的人
- **核心用法**：
  1. 先定点子：从品牌 Logo 形状、核心控件、材质、动词、声音里找"只有它能拍的"，遮住 Logo 就不成立才算数
  2. 再搭世界：一套光线/材质/镜头逻辑，hero 时刻上最重的手艺（3D/shader/密集合成/生成表面），值得截图才算够
  3. 按实测节拍做动画：53 个专业复刻逐帧量出的曲线（中位移动约 10 帧/0.33 秒、入场先快后拖尾、几乎不用淡入淡出、字按说话节奏 2–12 帧出现）
  4. 审片不过自证：look.py + lint.mjs 六道门（成片存在/字幕可读/无空帧/尾卡 ≤1.4 秒/一帧一主角/无页面 chrome），FAIL 就改不许辩解
  5. 给官网 URL 就自动抓品牌（配色/字体/官方 Logo/文案/截图）；有 ElevenLabs key 就写稿配音、打分、音画合剪
- **安装**：`git clone https://github.com/Tejashmakwana/motionmaxxing ~/.claude/skills/motionmaxxing && bash ~/.claude/skills/motionmaxxing/install.sh`（需 Node/Python 3/ffmpeg；HyperFrames 或纯 HTML 出片）
- **怎么用它搞钱**：接品牌发布片/产品宣传片单：代码出片、改稿便宜，"像资深动效设计师做的"就是溢价理由；或给自己的产品做 launch 视频，hero 时刻直接当封面。
- **来源**：[Tejashmakwana/motionmaxxing](https://github.com/Tejashmakwana/motionmaxxing) · ⭐2418 Apache-2.0（2026-10-06 推送；SKILL.md 20.6KB 已核验）

### watch（claude-video：让 Claude 看懂任何视频）
- **一句话**：一句 `/watch` 让 Claude 看完一条视频再回答：yt-dlp 下载、ffmpeg 按场景抽帧、字幕抓 transcript，或直接让 Gemini 整条看完——适合拆爆款、做拉片、把长视频变成拆解报告的人
- **核心用法**：
  1. 一句触发：`/watch <视频链接或本地路径>`，先跑 `setup.py` 做首次配置
  2. 两档引擎：Gemini（免费 key 申请，Google 模型整条看完直接给带时间戳的答案，含音频）或 local（本机跑，无 key 也行）
  3. 本地档四档细节：transcript（只要字幕）/ efficient（关键帧≤50）/ balanced（场景感知≤100，推荐）/ token-burner（不设上限）
  4. 无字幕时转写四选一：whisperx 本地（推荐，约 1.5GB 模型）/ Groq / OpenAI / none（只要字幕）
  5. 只凭证据回答：纯 transcript 定不了视觉事实；先看帧再下结论
- **安装**：`npx skills add bradautomates/claude-video -g --skill watch`（或 `claude plugin marketplace add bradautomates/claude-video && claude plugin install watch@claude-video`）
- **怎么用它搞钱**：拉片/拆爆款的"看片"环节自动化：批量看对标视频出拆解（钩子/结构/转场/话术），按条收费；或接"长视频变拆解报告"单。
- **来源**：[bradautomates/claude-video](https://github.com/bradautomates/claude-video) · ⭐24405 MIT（2026-09-25 推送；skills/watch/SKILL.md 17.2KB 已核验）

### herk-edit-kit（口播剪辑全套：让 Agent 按你的风格剪完一条 Reel）

- **一句话**：Nate Herk 的 15 个剪辑 skills：按逐字稿剪口播、去静音/去口误、讲故事结构、短视频钩子与收尾、406 张动效卡片 + HyperFrames 模板——适合每天拍口播、要把剪辑交给 Agent 的人
- **核心用法**：
  1. 先读 `docs/EDITING-PLAYBOOK.md` + `MOTION_PHILOSOPHY.md`：这是 Nate 实测的口播剪辑风格（节奏/字幕/B-roll 顺序/音效盘），没给 brief 就按这套默认走
  2. 丢源视频 + 可选参考 Reel：Agent 先探源（时长/尺寸/帧率/音频），再转写逐字稿（默认 ElevenLabs Scribe，也可用本地 Whisper），原片不动
  3. 有参考 Reel 先出 REFERENCE-ANALYSIS.md：整条看完记时间戳观察 + 借走剪辑机制、不抄品牌文案
  4. 第一道创意门：前 3 秒必须让人相信"值得看到底"，钩子立住了再谈特效和打磨；改稿意见当场写进 skill 当规则，下次直接生效
  5. 剪辑动作走专用 skills：cut-silences 去静音、cut-mistakes 去口误、short-form-edit 出 1080x1920 成片（可另出 16:9 版，各自独立验开口与 CTA），406 张动效卡片直接套
- **安装**：`git clone https://github.com/nateherkai/herk-edit-kit.git && cd herk-edit-kit && npm ci && npm run setup`（需 Node 22+/Git/FFmpeg/Chrome；转写可选 ElevenLabs key，本地 Whisper 也行）
- **怎么用它搞钱**：接"口播剪辑代行"单：客户给 raw 录像，你按这套流程出成片 + 字幕 + B-roll，一条龙按条收费；或自己日更口播号，剪辑时间从小时级压到分钟级
- **来源**：[nateherkai/herk-edit-kit](https://github.com/nateherkai/herk-edit-kit) · ⭐3808 MIT（2026-11-13 推送；15 个 skills，SKILL.md 1.6–21.7KB 已核验）

### elevenlabs-skills（官方配音/音效/音乐/翻译全家桶）

- **一句话**：ElevenLabs 官方 12 个 skills：90+ 语言配音、文字生音效、AI 作曲、变声、去噪、跨语言配音（保留原声）——适合给视频配音、做多语言版、给成片加音效音乐的人
- **核心用法**：
  1. 先配 key：`npx -y @elevenlabs/cli@latest onboard init`，key 进项目 env，不用手抄
  2. 配音走 text-to-speech：选 voice_id + eleven_v4 模型，90+ 语言；长文案先分段再合，别一口读完断气
  3. 音效走 sound-effects、音乐走 music：文字描述直接生成，配音/音效/音乐三条轨分开出，混音时各管各的音量
  4. 多语言版走 dubbing：原声保留、换语言重配；变声走 voice-changer、去噪走 voice-isolator，转写先走 speech-to-text
  5. 别用错包：JS 只用 @elevenlabs/*，`npm install elevenlabs` 是旧 v1 别装
- **安装**：`npx skills add elevenlabs/skills`（需 ELEVENLABS_API_KEY，按量计费）
- **怎么用它搞钱**：接"AI 配音/多语言翻译"单：一条口播翻 3 个语言版本，或给客户成片批量加配音 + 音效 + 音乐，按条/按语言收费；无脸频道用它做全套声音
- **来源**：[elevenlabs/skills](https://github.com/elevenlabs/skills) · ⭐667 MIT（2026-11-12 推送；12 个 skills，SKILL.md 4.5–14.2KB 已核验）

### claude-motion-skill（案例辅助代码动画：照着开源实现改编新短片）

- **一句话**：47 套开源动画源码案例库 + 可编辑场景/物件包：Agent 先按题目检索真实实现（造型/材质/运动都留着），再改编成新短片出 MP4——适合做代码动画、Lemo/Claude 风格短片的人
- **核心用法**：
  1. 先检索再动手：`node <skill>/scripts/route.mjs --query "<题目>" --limit 5`，从案例目录找造型/材质/运动都对得上的实现，不凭空画几何
  2. 读候选的 styleGuide/demoGuide + 预览，定一个主案例（必要时补一个），先跑最关键的绘图机制确认真实可见
  3. 复制改编：`prepare-case.mjs --case <id> --out <作品目录>` 拷源码 + 保留许可，改主体/事件/镜头，不只换标题
  4. 现成系统直接用：`route.mjs --engines` 看 5 套可运行系统（像素三维/剪纸/手绘角色/玻璃实体/字体图形），`--scenes` 看 14 个场景入口，`--extensions` 看 20 个源码组件
  5. 导出 MP4 + 可编辑源码交付；无声——要声音得工程自己配，不默认加中文字幕
- **安装**：按 README 把安装指令发给 Codex/Claude（入口 skills/claude-motion，需 Node 22+/FFmpeg/Playwright Chromium，装完跑 `npm run check`；macOS 已验证）
- **怎么用它搞钱**：接"代码动画短片"单：有源码案例打底，改编比从零写快得多，按片收费；或做系列动画号，同一套案例换题目批量出
- **来源**：[Hype-yolo/claude-motion-skill](https://github.com/Hype-yolo/claude-motion-skill) · ⭐170 MIT（2026-11-13 推送；SKILL.md 12.1KB 已核验，v0.4.0-beta.1 公测版）

### motion-graphics（Barty-Bart：SaaS 产品演示/讲解片，相机运镜讲故事）

- **一句话**：6 个代码动效 skill：三档讲解片（默认/抓人/高能）+ 动态 B-roll + 物体分离 + 音效——给 SaaS/产品一句 brief 就出 45–90 秒官网演示片，产品界面按真实 UI 重建、镜头推拉讲故事，适合接产品宣传片、给自家产品做官网 demo 的人
- **核心用法**：
  1. 一次问清 brief：产品、观众必须记住的一句话、品牌色/字体/Logo、画幅与时长（默认 60 秒 16:9），缺的自己定并说明；有官网先读官网拿真实文案、功能与配色
  2. 先写脚本 + 节拍表：每句屏上文字、对应的 UI 时刻与时间点先对齐时长预算（45 秒 2–3 个功能、60 秒 3–4 个、90 秒 4–5 个）
  3. 一页 HTML 画全片：每帧都是时间的纯函数，镜头推近标题、跟随打字光标、拉远露全貌，场景间用 0.3–0.4 秒模糊溶解过渡，不用硬切
  4. 真实 UI 重建：按产品真实布局/文案/配色画干净矢量界面，只裁关键部分放大展示；数字、销量、评价一律只用用户或官网给过的，绝不编造
  5. 渲染成片：无头 Chrome 逐帧渲染 + 动态模糊 + 配乐，输出 MP4（16:9 或 9:16）
- **安装**：`npx skills add Barty-Bart/motion-graphics`（README 官方安装方式；Claude Code 及其他读 skills 的 agent 可用，或把 skills/ 下对应文件夹拷进 .claude/skills/）
- **怎么用它搞钱**：接 SaaS/产品官网演示片单：客户给一句 brief + 官网链接，你交付 60 秒演示片，按片收费；或给自家产品批量做功能讲解片，同一套流程换产品复用
- **来源**：[Barty-Bart/motion-graphics](https://github.com/Barty-Bart/motion-graphics) · ⭐1958 MIT（LICENSE 文件为 MIT 文本；6 个 SKILL.md 已核验，explainer-default 21.7KB；2026-10-13 推送）

### motion-graphics-skills（Mort1d：Showreel 级宣传片，每条片子原创配乐）

- **一句话**：Showreel 级代码动效 + 每条片子原创配乐：给一个链接或名字就能开工，画面与音乐共用同一节拍网格、每个切点都踩在拍子上——适合做品牌宣传片、产品发布片、片头/logo 动画的人
- **核心用法**：
  1. 给 brief 就行：几句话、截图、官网链接、GitHub 仓甚至只有一个名字都能开工，事实先登记来源，客户保护规则写进 brief.md
  2. 定方向再动手：概念→节拍网格上的故事表→声音简报，先出 4 张关键静帧确认方向，再逐场景搭建
  3. 一页 HTML 画全片：每帧都是时间的纯函数，无头 Chrome 逐帧渲染 + 真实子帧动态模糊，60fps、-14 LUFS、真峰值 ≤-1 dBTP
  4. 配乐现作现配：为这条片子单独作曲合成，与画面共用节拍网格，切点、重音、音效都落在拍子上，不用现成音乐库
  5. 审片到 8 分以上再渲染：多轮 critique + verify 验收，出母版 MP4 + 轻量网络版 + 封面图，9:16 与 15 秒剪辑版按需另出
- **安装**：`npx skills add Mort1d/motion-graphics-skills`（README 官方安装方式；或作 Claude Code 插件装；零 npm 依赖、零 API key，需 Node 22.4+、ffmpeg、Chrome）
- **怎么用它搞钱**：接品牌宣传片/发布片单：一个链接就能开工、成片自带原创配乐，按片收费；或做系列短片号，同一套流程换 brief 批量出
- **来源**：[Mort1d/motion-graphics-skills](https://github.com/Mort1d/motion-graphics-skills) · ⭐105 MIT（LICENSE 文件为 MIT 文本，GitHub 未识别 SPDX；SKILL.md 35.3KB 已核验；2026-09-30 推送）

### motion-video-director（mattypark：导演全流程，口播剪辑+代码动效+音效设计）

- **一句话**：Motion Video Director：导演全流程 skill——预检→写 ElevenLabs 配音稿→用户回传 MP3→代码画 2D/3D 动效→口播剪辑/字幕/音效设计→本地渲染出片，全程有审批门，不用 After Effects——适合把 raw 口播交给 Agent 出成片、做讲解片/产品片的人
- **核心用法**：
  1. 先跑预检：确认 Node/Python/ffmpeg/Playwright/Chromium、faster-whisper、Demucs 齐全，缺的逐项问装还是跳过；先发 kickoff 消息讲清流程与要接什么
  2. 写好配音稿再开工：按 skill 流程写好可直接粘贴的 ElevenLabs 配音稿，用户在 elevenlabs.io 生成 MP3 发回后才动工（除非明确要临时引导音轨）
  3. 故事板 + 风格帧先过审：分镜、风格帧、联系表、低清预览逐轮确认，整片时间轴按真实配音走
  4. 代码画动效、剪口播：Canvas/SVG/Three.js/GSAP 在无头 Chrome 里渲染 2D/3D 动效；口播按逐字稿剪、去静音口误、加字幕与 B-roll，音量归一到 -14 LUFS
  5. 素材自己找：Playwright MCP 自己上 Pinterest/Behance/品牌站抓参考图，字体/音乐/音效走 Firecrawl、Pexels/Pixabay、Freesound、LottieFiles，密钥只放 .env 不贴聊天记录
- **安装**：`npx skills add mattypark/Motion-graphics-skill`（⚠️ 仓库 README 内安装命令仍写旧 owner 名 Miftahul-Islam-Efaz，该路径已 404，以上按现 owner 修正；或作 Claude Code 插件装）
- **怎么用它搞钱**：接"口播代做"单：客户给 raw 口播 + 参考，你交付剪好字幕配好音的成片，按条收费；或做讲解/产品片号，一条流程从配音稿走到成片
- **来源**：[mattypark/Motion-graphics-skill](https://github.com/mattypark/Motion-graphics-skill) · ⭐354（⚠️ 暂无 LICENSE；SKILL.md 53.6KB 已核验，skills/motion-video-director/SKILL.md；2026-10-08 推送）

### moluyao/ai-talking-head-edit（口播剪辑全套 SOP：脚本表→剪气口→反馈循环→剪映交付）

- **一句话**：把真人口播 / 数字人 / AI 配音素材剪成完整横版知识视频的全套工作流：脚本表 → 生成 → 剪气口粗剪 → 表格化反馈循环 → 剪映工程交付——适合做口播 / 知识类视频、想把剪辑交给 AI 按流程走的人
- **核心用法**：
  1. 先做脚本表（5 列：口播字幕 / 画面描述 / 花字 / 分镜参考 / 后期资料）：没有画面要求列，Claude 就会按自己的理解乱排分镜；口播素材三选一：真人自己录、数字人（Seedance 2.5 / 可灵）、AI 配音（声纹克隆别加太多语气提示词，会出怪腔）
  2. 主提示词一次生成：调色给一张调好的参考图对照（模型对中国人肤色调色学得不好，别让它自己调）、分镜走动画风格 skill、BGM 给附件或让 Claude 去已登录音乐网站下、音效走 Openverse 匹配；模型用 Opus 5.5、推理强度 Medium 即可
  3. 关键一招先只做开头 30 秒：把算力集中在开头打磨视觉与叙事趣味，确认后再延展成全片（原作者小号验证：精良开头与普通开头数据差距非常大）
  4. 剪气口粗剪用原文提示词：开口前留 0.15 秒、说完留 0.2 秒；0.35 秒内自然停顿保留，超 0.35 秒按句内犹豫 / 逗号 / 句号 / 换段分别缩到约 0.4 / 0.35–0.45 / 0.55 / 0.7 秒；同一内容录多遍只留一遍，跨 Take 只在实测静音的逗号、句号处拼；附每段 Take 与问题时间码清单
  5. 表格化反馈循环 2–3 轮：剪辑意见文档一行一条（截图 + 时间码 + 意见 + 全局 / 局部标签），让 Claude 每 10 分钟轮询一次文档自动改；梗与幽默 AI 搞不定时导出剪映工程人工补
- **安装**：`git clone https://github.com/moluyao/ai-talking-head-edit.git && cp -r ai-talking-head-edit/skills/ai-talking-head-edit ~/.claude/skills/`
- **怎么用它搞钱**：接口播 / 知识视频代剪单：客户给脚本和口播原片，你按 SOP 出开头 30 秒样片确认、再出全片 + 剪映工程，按条收费；或自己批量做知识口播号，原作者团队实测单条从人工一周压到 2–3 天
- **来源**：[moluyao/ai-talking-head-edit](https://github.com/moluyao/ai-talking-head-edit) · ⭐101（2026-11-17 新库；⚠️ LICENSE 为中文版权声明、非标准开源许可：工作流与「剪气口 / 挑 Take」提示词版权归原作者「大师的AI小灶」所有，整理者已署名；SKILL.md 13.8KB 已核验；X 原帖 @dashiAIxz 2026-11-17，5.3 万浏览 / 1185 收藏）

### intincrab/blueprint（专利图纸风动画讲解：机制拆解 → 分镜 → 导出 GIF/MP4）

- **一句话**：把"一个机制是怎么工作的"画成维多利亚专利图纸风的动画讲解：零件按编号逐个入场、token 沿线走、一句 caption 讲清一步——适合做技术科普、课程配套、产品机制演示的人
- **核心用法**：
  1. 一句话定机制：什么进、什么出、读者最后要懂什么；写不出"but…so…"链就说明题目太大，先缩到一个机制
  2. 从比喻目录选零件（缓存是抽屉、队列是置物架、限流是水箱），给用户两三个 framing 各一句话讲一遍、让用户挑
  3. 先纸上布局：流程左到右、层次上到下，零件中心落在 20px 网格、间距 ≥40px，再排线、再排步骤
  4. lint 到 clean 再看图验：`node scripts/check.mjs 场景.js` 清掉"线穿标签/无步骤画的零件"等警告，`node scripts/frames.mjs 场景.js --out /tmp/scene.png` 渲染 contact sheet 确认无裁切、无压字、最后一帧单看也能讲清机制，两三轮正常
  5. 交付：嵌 `<blueprint-scene>` 或 `build.mjs` 出单页；去 README/X/Notion 等跑不了 JS 的地方用 `export.mjs --format gif|mp4|png`（MP4 需 ffmpeg 或 Chromium 编码）
- **安装**：`npx skills add intincrab/blueprint`（导出 GIF/MP4 另需 `npm i && npx playwright install chromium`，MP4 建议再装 ffmpeg）
- **怎么用它搞钱**：接"原理解释动画"单：科技博主、课程、SaaS 产品机制演示都缺这种"一眼看懂"的东西，一张专利图纸风动图可作课程配套、公众号技术讲解、产品发布演示；或自己做 How X Works 科普账号（同品类 Anatomy 已 28K★，需求已被验证）
- **来源**：[intincrab/blueprint](https://github.com/intincrab/blueprint) · ⭐165（2026-11-17 新库；SKILL.md 10.4KB + craft.md 14.4KB + 21 个示例 + lint/导出脚本已核验；MIT；2026-11-19 推送；三日 22→50★）

### lixiaoxiao9888-create/manju-laoli-skill（漫剧老李：短剧/漫剧工业化全流程）
- **一句话**：抖音/红果爆款短剧与漫剧的工业化编剧＋视听导演系统：1 总控 + 10 子技能走通剧本开发 → 分镜 → 资产提示词 → 打戏 → 投喂稿 → 出稿质检全链路，产出可直接投喂 Seedance 2.5/2.0 的七段式提示词组；适合做 AI 短剧/漫剧、想工业化量产的人。
- **核心用法**：
  1. 动手前先过五道前置锁 + 画风锁：素材来源 / 模型版本（Seedance 2.5 或 2.0 二选一）/ 画幅 / 交付形态 / 段缝衔接方式逐项勾选，未指定就停下问，不许默认跳过
  2. 总控自动路由：决策 → 剧本 → 资产 → 分镜 → 打戏 → 投喂 → 质检，剧本/分镜/九宫格场景图与人物立绘提示词/方言配音标注/解说旁白稿一次走完
  3. 打戏自动判档：动作强度三档定档，打戏分镜按档出；群像调度、场面调度、穿帮防治都有专属规则库
  4. 出稿前过机检：validate_prompt.py C1~C40 + 投喂闸门 gate_check.py 自检，提示词不过机检不出稿；每次交付首行声明素材形态（M0 纯提示词 / M1 编号占位 / M2 已入库）
  5. 交付只出提示词不出图：图由用户在外部平台自己跑，图不回传也不阻塞流程
- **安装**：`git clone https://github.com/lixiaoxiao9888-create/manju-laoli-skill.git`（README 官方为 OpenClaw 安装：`openclaw skills install ./short-drama-director`；Claude Code 按通用方式把 short-drama-director 文件夹放进 skills 目录）
- **怎么用它搞钱**：接 AI 短剧代做单：按集收费，一套流程从剧本到投喂稿全包；或自己量产短剧发红果/抖音跑流量分成——X 原帖称作者同事今年用它做了 20 多部 AI 短剧，其中一部红果播放量破 5,000 万（作者说法）。
- **来源**：[lixiaoxiao9888-create/manju-laoli-skill](https://github.com/lixiaoxiao9888-create/manju-laoli-skill) · ⭐4189（SKILL.md 137KB + 10 个子技能 + 48 份规则库 + 机检脚本已核验；MIT；2026-11-19 推送；X @Chenfacai0 2026-11-26 推荐）

### masonmosen/muse-video-prompt-skill（Muse 内置视频：六段式提示词 → 成片闭环）
- **一句话**：Muse 内置视频（Muse Video）从提示词到成片的完整闭环：六段式提示词 → 生成 → 多段拼接长片 → 抽帧验证；适合直接用 Muse 做视频、不想换第三方模型的人。
- **核心用法**：
  1. 写提示词按 `references/prompt-template.md` 六段式模板；复杂镜头先用 cinematic-shot-design 做导演风格匹配，输出直接归位到模板字段
  2. 用户定稿后原样传入 `media.generate_video`，不擅自改写扩写；参考图只传 ASCII 文件名（中文文件名上游会 400 拒绝）；不承诺人物锁脸，需要锁脸走 Seedance 第三方
  3. 长片（>10 秒）按节拍拆多段：后一段用前一段的 `resume_from_snapshot_id` 接续，保证人物场景连贯，最后 ffmpeg 拼接
  4. 每段用 `bin/extract_frames.py` 抽帧自查；正式审片用 ai-director-video-review（三模式：单条 / 多版本 / 连续镜头，证据链 + 四级发布结论 + 最小返修）
  5. 每个实验写一张案例卡进 `references/cases/`（提示词要点、结果、偏差、教训），沉淀可复用
- **安装**：`git clone https://github.com/masonmosen/muse-video-prompt-skill.git`（把文件夹放进 Muse 的 skills 目录；README 官方安装方式）
- **怎么用它搞钱**：接「Muse 视频代做」单：六段式提示词 + 抽帧验证是可交付的品控，客户看得见；或自己批量做竖屏短片发抖音/视频号，10 秒一段拼长片，成本只有 Muse 订阅额度。
- **来源**：[masonmosen/muse-video-prompt-skill](https://github.com/masonmosen/muse-video-prompt-skill) · ⭐1097（SKILL.md 3.3KB + prompt-template/stitch-workflow/consistency 等 6 份 references + 案例库已核验；MIT；2026-11-05 推送；X @ddny09、@Chenfacai0 2026-11-26 推荐）

### sonlovinbot-team/Muse-animated-short-film（2D 动画短片全流程：从创意到 MP4）
- **一句话**：2D 动画短片从创意到 MP4 的端到端管线：角色表 → 故事圣经 → 关键帧 → 每镜 mega prompt → 生成 → VO → ffmpeg 成片；适合想在 Muse 上做动画短片、绘本改编的人。
- **核心用法**：
  1. 先定三件事：总时长（每段约 10 秒，场景数 = 时长 ÷ 10 向上取整）、VO 语言、画幅 16:9 或 9:16，缺一个都不开工
  2. 锁角色：character sheets 定多角度 + 多表情，story bible 锁定 logline、角色与每场戏，再画 K1..K(N+1) 关键帧，守 match-cut 连贯律
  3. 每场一个 mega prompt 复制粘贴生成：first-frame → last-frame 接力；守 realism 律（动作物理必须合现实）与严格画幅锁（参考图与输出同比例）
  4. VO 按讲故事口吻写脚本；成片用 ffmpeg 归一化、拼接、混 VO
  5. 对照 10+ 条血泪教训清单自查；仓库里有真实项目「The Last Lantern」8 场全套文件可对照
- **安装**：`git clone https://github.com/sonlovinbot-team/Muse-animated-short-film.git`（把文件夹拷进 Muse 的 skills 目录，如 `~/workspace/skills/animated-short-film/`；README 官方安装方式）
- **怎么用它搞钱**：接动画短片/绘本改编代做单：角色表 + 故事圣经 + 关键帧是看得见的交付物，按集收费；或自己做动画短片号，8 场一集的管线已验证，复制成本低。
- **来源**：[sonlovinbot-team/Muse-animated-short-film](https://github.com/sonlovinbot-team/Muse-animated-short-film) · ⭐396（SKILL.md 7.9KB + 「The Last Lantern」8 场真实项目文件已核验；MIT；2026-10-31 推送；⚠️ SKILL.md 为越南语撰写，流程本身与语言无关，使用时先定 VO 语言；X @ddny09、@Chenfacai0 2026-11-26 推荐）

### LuoJiangYong/muse-video-skill（视频前期策划引擎：六角色虚拟剧组）
- **一句话**：视频前期策划引擎：导演 / 编剧 / 摄影 / 美术 / 特效 / 声音六角色虚拟剧组，产出剧本 + 分镜 + 美术 + 提示词的 Creative Package；适合要策划广告、产品演示、科幻短片、不想先烧渲染成本的人。
- **核心用法**：
  1. 路由决策树先分流：要改片/加特效、要直接生成视频/图片的都不是本 skill；只有「帮我策划/设计/构思一个视频」才激活
  2. 有参考视频先拆：本地文件或可下载 URL 喂进来做对标拆解，再出策划
  3. 六角色协作产出 Creative Package：剧本 + 分镜 + 美术方向 + 提示词，38 个经典广告/电影案例技法库可查
  4. 全流程质量门：CONSTITUTION.md 的 5 条设计原则 + 数据流 + 禁止模式是宪法，产出先过门再交付
  5. 交付直连下游：产出供 HyperFrames/ComfyUI 等下游工具制作，或直接当策划案手动执行
- **安装**：`git clone https://github.com/LuoJiangYong/muse-video-skill.git`（另可用 `hermes skills install muse-video-skill`；README 官方安装方式）
- **怎么用它搞钱**：接广告/短片前期策划单：客户给产品，你交付剧本 + 分镜 + 美术 + 提示词全套 Creative Package，按项目收费；或自己策划爆款短片，38 个案例技法库是选题弹药。
- **来源**：[LuoJiangYong/muse-video-skill](https://github.com/LuoJiangYong/muse-video-skill) · ⭐605（SKILL.md 6.0KB + CONSTITUTION.md + 科幻短片/影棚广告两套完整示例已核验；MIT；2026-09-30 推送；X @ddny09、@Chenfacai0 2026-11-26 推荐）

### harry0703/MoneyPrinterTurbo（一键出片：给主题就出带配音字幕的短视频）
- **一句话**：给个主题或关键词，一键生成带脚本、配音、字幕、背景音乐的高清短视频（默认中文 9:16 竖屏）；适合要批量出片做矩阵号、给客户做口播/营销短视频的人。
- **核心用法**：
  1. 只给主题或脚本：装好后 agent 全自动走完安装、配置复用、生成、等待、交付 MP4，不停在「给指令」上
  2. 默认出中文 9:16 竖屏：Pexels 素材 + Edge TTS 中文配音 + 字幕 + 背景音乐；要换语言/画幅/声音先说
  3. 缺 key 一次问清：把缺失、被拒、不可用的 API 凭证合并成一次提问，不反复打断
  4. 生成是长任务：一次前台命令跑完（至少 20 分钟超时），不要 sleep/轮询刷日志；失败只读报错附近的日志尾巴
  5. 配好即复用：config.toml 配一次留着，下次同配置直接出片；想改用桌面版或 WebUI（`mpt webui`）也行
- **安装**：`python -m pip install mpt && mpt webui`（或 `git clone https://github.com/harry0703/MoneyPrinterTurbo.git` 后 `uv sync --frozen`；skill 在 docs/skill/SKILL.md，README 官方安装方式；需配 LLM 等 API key）
- **怎么用它搞钱**：批量做短视频矩阵号：一个主题一条片，配音字幕全包，边际成本只剩 API 调用；或接「口播/营销短视频代做」单，按条收费，出片快就是竞争力。
- **来源**：[harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) · ⭐150857（SKILL.md 9.6KB 已核验；MIT；2026-11-25 推送；X @Chenfacai0 2026-11-26 推荐）

### Remocn/remocn（Remotion 现成组件库：动画/转场/背景/字幕即插即用）
- **一句话**：935 个 MIT 开源的 Remotion 现成组件（动画、转场、背景、字幕、UI 元素、视频模板），shadcn 式安装、agent 照着故事板拼视频；适合用 Remotion 做产品演示、发布视频、社交短片的人。
- **核心用法**：
  1. 先定故事板：agent 按产品演示 / 发布 / 更新日志 / 社交短片选模板，再挑组件
  2. 组件现取现用：目录在 remocn.dev/llms-components.txt（一表一类，每行写清 Use for / Avoid for），不靠记忆硬编
  3. shadcn CLI 安装进 `components/remocn/`：代码归你所有，随便改
  4. 五个 skills 分工：remocn 挑组件、video 走视频工作流、add 装组件、setup 建项目、changelog 出更新视频；Remotion API 本身的问题问 Remotion 官方 skills，不问这个
  5. 也可走 Claude Code 插件（`/plugin install remocn`）或 MCP（remocn.dev/mcp）接入
- **安装**：`npx skills add Remocn/remocn`（README 官方安装方式；Claude Code 插件：`/plugin install remocn --marketplace Remocn/remocn`）
- **怎么用它搞钱**：接 Remotion 代码视频单：935 个现成组件拼产品演示/发布视频，改数字就重新渲染，边际成本为零；或自己批量做产品更新视频，一套模板多客户复用。
- **来源**：[Remocn/remocn](https://github.com/Remocn/remocn) · ⭐2335（remocn/video/setup/add/changelog 5 个 SKILL.md 已核验，主 skill 16.1KB；MIT；2026-11-25 推送；X @ChantoziQ 2026-11-26 转 Reddit 推荐；注：原帖称「AI 规划分镜」为转述口径，仓库本身是 Remotion 组件库 + agent skills）

### zhouxiaoka/autoclip（本地长视频拆短片：成片+封面+文案+发布包一条龙）
- **一句话**：把一条 YouTube / B 站链接或本地长视频（讲座、访谈、播客、课程）在本机做成各平台成片、封面、发布文案和 ZIP 发布包——适合批量把长内容拆成短视频矩阵的人。
- **核心用法**：
  1. 有 MCP 就走工具，没有就跑 `autoclip produce <链接或本地路径> --platform douyin --platform youtube_shorts --json`，拿 project_id 后轮询状态
  2. 交付物四样缺一要说明：按平台剪好的成片、封面、发布文案、ZIP 发布包；终态 partial 只交付已完成平台，不整单重提
  3. 剪辑风格 5 选 1：editorial 杂志风 / street 街头快剪 / news / cinema / classic；竖版版式 portrait_style 另管布局（interview / podcast）
  4. 另含 product-board 与 template-cloner 两个配套 skill；本地优先，10 条切片约 2 毛（X 帖说法）
- **安装**：`npx skills add zhouxiaoka/autoclip`（另需 autoclip CLI / MCP，密钥放环境变量 AUTOCLIP_API_KEY）
- **怎么用它搞钱**：接长视频切片代运营：讲座/播客/课程客户给一条长视频，你按平台出成片+封面+文案包，按条收费；或自己做矩阵号，旧长内容反复拆新短视频跑流量。
- **来源**：[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) · ⭐25076 MIT（skills/ 下 3 个 SKILL.md 已核验；2026-11-27 推送；X @lengqie 2026-11-27 推荐；注：帖内称开源项目 + MCP Server，仓库内确有 skills/ 目录）

### adithya-s-k/manim_skill（3B1B 风数学推演动画：先规划再写代码）
- **一句话**：做 3Blue1Brown 风格数学/科普推演动画——先由 manim-composer 把模糊想法拆成逐场分镜表，再按 manimce / manimgl 最佳实践写代码——适合做数学科普、知识动画的人。
- **核心用法**：
  1. 先触发 manim-composer：它会先检索主题、找“aha moment”、问清受众与时长，再输出 scenes.md（每场含目的、视觉元素、内容）
  2. 按 scenes.md 写代码：manimce-best-practices / manimgl-best-practices 管实现细节，规划与实现分工明确
  3. 叙事钩子先行：每条视频先定一个反直觉问题，再展开推演，不堆公式
- **安装**：`npx skills add adithya-s-k/manim_skill`（另需 pip install manim）
- **怎么用它搞钱**：接数学/理科科普动画单：3B1B 风是知识区高价品类，一条成片按分钟报价；或自己做科普号，Manim 代码渲染零边际成本。
- **来源**：[adithya-s-k/manim_skill](https://github.com/adithya-s-k/manim_skill) · ⭐1469 MIT（skills/ 下 3 个 SKILL.md 已核验；2026-01-23 推送；X @momocon_ai 2026-11-27 科普动画 10 选）

### znyupup/knowledge-explainer-skill（Markdown 文档变 Remotion 讲解动画）
- **一句话**：把一份 Markdown / 笔记文档自动生成讲解动画视频，Remotion 本地渲染、不依赖云 API——适合把课程、研报、手册变成科普视频的人。
- **核心用法**：
  1. 文档转 markdown 后写 script.md：每章节选一个内置模板（Title / ContentCard / TwoColumn / Triangle / BeforeAfter / Outro），每页定 duration
  2. 真正的能力在 custom/：物理仿真、数据可视化、特效转场自己写 jsx，抄现成范式（DoublePendulum 物理仿真、PaperFold 指数可视化、AlgorithmBubble 状态机）
  3. 跑 `node cli.js script.md out/video.mp4` 渲染，检查时长与日志后交付
- **安装**：`git clone https://github.com/znyupup/knowledge-explainer-skill && cd knowledge-explainer-skill && npm install`
- **怎么用它搞钱**：接知识付费/课程视频单：客户给文档，你出讲解动画，按分钟报价；或把自己的文章批量转视频，多平台分发跑流量。
- **来源**：[znyupup/knowledge-explainer-skill](https://github.com/znyupup/knowledge-explainer-skill) · ⭐85 MIT（SKILL.md 4.9KB 已核验；2026-04-29 推送；X @momocon_ai 2026-11-27 科普动画 10 选）

### iart-ai/explainer-video-skills（科普动画 5 合 1：图表/等距/白板/竖屏盘点）
- **一句话**：5 个科普动画 skill 打包：图表动画、等距动画、白板动画、竖屏盘点、通用讲解视频——适合做科普、产品讲解、数据可视化视频的人。
- **核心用法**：
  1. 按成品选 skill：diagram-animation 做架构图/流程图逐步揭示、isometric-animation 做等距场景、whiteboard-animation 做手绘白板、wrapped-video 做竖屏盘点
  2. 核心原则是渐进披露：节点→连线→标签依次出现，每步停 0.5–1.5 秒让观众跟上，颜色含义全程不变
  3. 图表动效按表取机制：柱子生长用 scaleY、折线用描边动画、数字用缓动累加
- **安装**：`npx skills add iart-ai/explainer-video-skills`
- **怎么用它搞钱**：接科普/产品讲解动画单：图表与流程揭示是 B 端客户常买的品类；或做知识动画号，同一套方法换主题批量出片。
- **来源**：[iart-ai/explainer-video-skills](https://github.com/iart-ai/explainer-video-skills) · ⭐305 MIT（skills/ 下 5 个 SKILL.md 已核验；2026-11-11 推送；X @momocon_ai 2026-11-27 科普动画 10 选；注：同作者 iart-ai/motion-skills 为 11-22 暂缓 5 候选之一，仍待 kk 确认，本条为不同仓库）

### CK42BB/vox-explainer-skill（Vox 风纪录短片：一个主题出完整成片）
- **一句话**：一个主题进、完整 Vox 风讲解片出：写稿→配音→关键帧→动画→配乐→ffmpeg 合成六段流水线——适合做纪录短片、视频论文、教育长视频的人。
- **核心用法**：
  1. 先写 script.json：按 beat 拆（每 beat 一段 8–14 秒旁白 + 一个画面），60 秒约 6–8 个 beat；冷开场钩子→背景→递进解释→转折→收束
  2. 配音先行：每 beat 单独生成 xAI TTS 音频，实测时长就是全片主时钟，动画与字幕都按它对齐
  3. 关键帧走 Seedream 5.0 Pro、动画走 Gemini Omni Flash、配乐走 MiniMax Music 2.6，最后 ffmpeg 本地合成烧字幕
- **安装**：`git clone https://github.com/CK42BB/vox-explainer-skill ~/.claude/skills/vox-explainer`（需 ATLASCLOUD_API_KEY 与 ffmpeg；约 $3–8/60 秒成片）
- **怎么用它搞钱**：接纪录/教育短片单：Vox 风是 YouTube 知识区高价品类，一条 3 分钟片子按项目报价；或自己做视频论文号，六段流水线跑通后边际成本只剩 API 费。
- **来源**：[CK42BB/vox-explainer-skill](https://github.com/CK42BB/vox-explainer-skill) · ⭐530 MIT（SKILL.md 10.6KB 已核验；2026-07-11 推送；X @momocon_ai 2026-11-27 科普动画 10 选；注：README 安装命令为 YOURUSER 占位写法，已按实际仓库路径改写）

### BusyBee3333/animated-explainer-skills（Kurzgesagt 风 HTML 动画：资产+工作室+留存三件套）
- **一句话**：做 Kurzgesagt 风 HTML 讲解动画：资产生成（SVG 道具/角色/场景）+ 工作室编排 + 留存检查——适合做前端动画讲解、交互式科普的人。
- **核心用法**：
  1. 先做资产：按“轮廓→单光源→三处深度提示→3–5 个细节→动效挂钩”固定顺序造 SVG 道具/角色，缩略图尺寸能认出来才算过关
  2. 再进工作室编排时间线，组件成体系出（贴纸配方、卡片系统一次建好复用），不逐个现做
  3. 最后过 retention-pass：检查每段是否留人，砍掉拖沓段落
- **安装**：`git clone https://github.com/BusyBee3333/animated-explainer-skills.git`（skills/ 下 4 个 skill 按需装）
- **怎么用它搞钱**：接交互式科普/产品讲解页单：HTML 动画可直接嵌官网与社媒，比视频更易复用；或做前端动画讲解号，录屏即成片。
- **来源**：[BusyBee3333/animated-explainer-skills](https://github.com/BusyBee3333/animated-explainer-skills) · ⭐55 MIT（skills/ 下 4 个 SKILL.md 已核验；2026-07-13 推送；X @momocon_ai 2026-11-27 科普动画 10 选）

### Unclecheng-li/AI-Animation-Skill（科普文本变 PPT 轮播动画网页：录屏即成片）
- **一句话**：把科普文本变成仿 PPT 轮播的单页 HTML 动画网页（另有流程图模式），录屏就是演示视频——适合做科普口播、教学演示、AI 动画录屏的人。
- **核心用法**：
  1. 用 Step 1 提示词模板把科普文本转成 PPT 提示词：加大字号、加粗/下划线/颜色强调、每行文字逐个缓入
  2. 生成 AI_Animation.html：emoji 全换成平面 UI 图标，动画 class 统一为 an / anim-item，并插动画重置修复 JS（否则切换页面后动画不重播）
  3. 想套模板风格时用 Step 3：从 25 个 level2 模板中按内容类型选（对比类 8-1、步骤类 3-2、案例类 4-2），先读 SUMMARY.md 再重构
- **安装**：`git clone https://github.com/Unclecheng-li/AI-Animation-Skill.git`（模板内置于仓库）
- **怎么用它搞钱**：接科普演示视频单：文本给过来，网页轮播录屏出片，比逐帧做动画便宜一个量级；或自己做科普号，同一套模板换主题批量录。
- **来源**：[Unclecheng-li/AI-Animation-Skill](https://github.com/Unclecheng-li/AI-Animation-Skill) · ⭐642 MIT（SKILL.md 10.8KB 已核验；2026-04-16 推送；X @momocon_ai 2026-11-27 科普动画 10 选）

### imlewc/video-to-subtitle-summary-skill（短视频转字幕+AI 总结：扒爆款文案的利器）
- **一句话**：把抖音/小红书/B 站/YouTube 视频或本地音视频转成字幕文本并出 AI 摘要——适合扒爆款口播文案、做选题库、整理课程录音的人。
- **核心用法**：
  1. 在线视频先走字幕直抓：YouTube 优先 yt-dlp 抓人工/自动字幕，没有才下载转写；抖音/小红书/B 站需配 AI Douyin 解析 key
  2. 本地默认 faster-whisper 转写，也可切火山引擎 VC API；FFmpeg 先提音频再转写
  3. 出字幕后自动出 AI 摘要，同一条视频的字幕就是现成的口播逐字稿与选题素材
- **安装**：`git clone https://github.com/imlewc/video-to-subtitle-summary-skill.git video-to-subtitle-summary`（需 FFmpeg；本地转写需 faster-whisper；抖音/小红书/B 站解析需 AI Douyin API key，按解析扣积分）
- **怎么用它搞钱**：接对标账号拆解单：批量扒爆款视频字幕出逐字稿与选题库；或自己养选题库，每天扒 20 条爆款文案喂创作流程。
- **来源**：[imlewc/video-to-subtitle-summary-skill](https://github.com/imlewc/video-to-subtitle-summary-skill) · ⭐287 MIT（SKILL.md 23.1KB 已核验；2026-11-15 推送；X @wuan2026 2026-11-28 自媒体 14 技能流水线）

### petergyang/video-explainer（主题/文档/代码仓库变 1 分钟讲解视频）
- **一句话**：一个主题、一份文档、甚至一整个代码仓库，丢给 agent 做成 60–75 秒讲解视频：Motion 2D 动态图形、手绘插画、Three.js 一镜到底 3D 三种风格，字幕旁白逐字对齐；适合给项目/概念做讲解视频、不想自己录屏配音的人。
- **核心用法**：
  1. 先给主题/文档/代码仓库 URL，选风格：默认 Motion 2D 快且便宜；Illustrated 手绘插画约 6 倍 token；3D 一镜到底约 7 倍 token，可加 Blender 模型
  2. 3 秒内落地钩子：一个具体问题/数字/紧张感开场，一个例子从头跟到尾；60–75 秒约 135–185 词，5–8 场，2 分钟封顶
  3. 旁白默认本地 Kokoro 免费合成（或 Gemini TTS），Parakeet 逐词对齐后写回 script.md；配乐音效本地合成、卡在关键词上
  4. 先 `render.py --preview` 看单张拼图，再 `--draft` + `qa.py` 过 10 项检查（10/10 才过），再由 fresh-eyes 复核"像不像幻灯片"
  5. `review.py` 起浏览器审阅页，改完再渲染终版 MP4（1920×1080 30fps，9:16/1:1 可选）
- **安装**：`npx skills add petergyang/video-explainer --skill video-explainer --global --yes`（首次运行自动检查依赖，约 400MB 磁盘，本地配音约 1.4GB；或把 README 的 Install 指令原样贴给 agent）
- **怎么用它搞钱**：接项目讲解视频单：代码仓库/产品文档变 1 分钟讲解片，按条收费；或自己做技术科普号，代码仓库直接变视频，不用录屏配音。
- **来源**：[petergyang/video-explainer](https://github.com/petergyang/video-explainer) · ⭐973（skills/video-explainer/SKILL.md 已核验；MIT；2026-11-15 建仓、11-25 推送；X @xqliu 2026-11-28 推荐，fxtwitter API 核验）

### zmskill/zmcutskill（AI 宣传片一句话出片：238 镜头零件 + 277 音效）
- **一句话**：不用学剪辑和 AE，给产品做电影感宣传片（zm-promo-freedom）+ 口播逐句自动配画面（zm-talk-visual）：120+ 国外顶级商业镜头拆成 238 个可拼装小零件、277 个本地商业音效，Remotion 代码渲染、踩音乐节拍卡点、做完自己质检——适合给软件/Web/AI 产品做宣传片、不想学 AE 的人。
- **核心用法**：
  1. 一次问清：做什么产品、想强调什么、发在哪、喜欢哪首歌（BGM 须自备授权音乐，不私自下载无授权歌曲）；选全自动推进，或在痛点故事/效果图拼图/节奏时间表三处先确认再继续
  2. 先跑 `python3 $SKILL/tools/doctor.py` 体检环境，再用 `new_video.py` 建片子工程（复用已装好的 Remotion 依赖）
  3. 七步流程：问清+音乐画像（beats.py 实测每拍真正响起的时刻）→ 收集 ≥3 条真实用户吐槽当钩子、真实使用一次产品拿实测数字与截图 → 选叙事骨架（单功能五节拍/全产品能量弧）→ 从 238 零件库挑镜头、3D 空间连续运镜、277 音效卡点 → 质检不过打回重做
  4. 口播用 zm-talk-visual：逐句自动配画面
- **安装**：`npx -y skills add zmskill/zmcutskill -g --all`（X @AmbitiousXU 2026-11-28 原帖安装指令；需 Node.js/Python3/Remotion 依赖，首次跑 doctor.py 体检）
- **怎么用它搞钱**：接产品宣传片单：产品+一首歌丢进来就出电影感成片，按条收费；或做口播号批量配画面代运营。
- **来源**：[zmskill/zmcutskill](https://github.com/zmskill/zmcutskill) · ⭐151（skills/zm-promo-freedom 与 zm-talk-visual 两个 SKILL.md 已核验，238 镜头零件 + 277 音效 + 质检回路；自定义许可：可免费安装、自用出片赚钱、接客户单，不得转载/再分发/出售 Skill 文件本身；2026-11-14 建仓、11-30 推送；X @AmbitiousXU 2026-11-28 推荐，486 赞/22,141 查看/679 收藏，fxtwitter API 核验；原帖"百亿 Token"为作者自述未核验）

### kaomei/kid-papercraft（萌宝纸艺生日祝福：30 秒折纸定格动画）
- **一句话**：给孩子做 30 秒折纸定格风生日祝福视频：5 大热门 IP（汪汪队/小猪佩奇/奥特曼/海绵宝宝/哆啦A梦）三段式（创意出场→生日祝福→暖心叮嘱），Gemini Omni Flash 出分镜提示词 + 中文配音脚本——适合做儿童生日定制视频、亲子号的人。
- **核心用法**：
  1. 先定画幅：9:16 竖屏（抖音/视频号）或 16:9 横屏（电视/平板/投影）
  2. 选 1 个 IP + 孩子名字/年龄，可选上传宝宝照片作参考图、定制折纸小人形象
  3. 按 30 秒三段式出分镜提示词：0–10s 角色破纸而出、10–20s 围蛋糕举横幅、20–30s 三个快剪好习惯叮嘱（刷牙/睡觉/吃饭）
  4. 分镜提示词复制到视频生成平台制作，配中文配音话术与字幕，剪映一键对齐
- **安装**：`git clone https://github.com/kaomei/kid-papercraft.git` 后把 `skills/kid-papercraft` 复制到对应 skills 目录（Antigravity/Gemini CLI：`~/.gemini/config/skills/kid_papercraft`；Codex：`~/.codex/skills/kid_papercraft`；README 官方装法）
- **怎么用它搞钱**：接儿童生日祝福定制单：网上同类视频卖二三十块一条，名字+年龄+照片就能批量出片；或做亲子号/儿童祝福视频引流。
- **来源**：[kaomei/kid-papercraft](https://github.com/kaomei/kid-papercraft) · ⭐305（SKILL.md 已核验；MIT；2026-08-17 建仓、11-29 推送；X @CrazyKaomei 2026-11-29 推荐，视频教程第二期，44 赞/3,978 查看，fxtwitter API 核验；⚠️ 卡通形象仅限家庭私人非商用祝福，商用接单须避开 IP 形象或获授权）

### elvarofficial/teardown（机器拆解 3D 模拟器：V8 发动机/起落架/风行兽，交互 + 60fps 成片）
- **一句话**：把一台真实机器做成可拆解的交互 3D 模拟器（离线单页 HTML，点按钮拆部件、看实时仪表），再逐帧录成 60fps 科普视频 + 程序化配乐——适合做机械科普、产品爆炸拆解、How-it-works 动画的人。
- **核心用法**：
  1. 先装依赖：`npm install && npx playwright install chromium`（视频还要 ffmpeg 在 PATH，配乐要 Python 3）
  2. 先跑 1 个现成例子：`node sims/build.mjs v8-live`（V8 发动机 / 塞斯纳 337 起落架 / Theo Jansen 风行兽三选一），打开 HTML 点按钮、切剖面、看仪表
  3. 新机器从参考出发：照片 / 说明书剖面图 / 实机视频逐帧对照，数学（曲柄角 / 行程 / 风速）与几何分文件写，绝不凭空编机器
  4. 录片：film.js 写运镜 / 拆解 / 油门脚本，逐帧渲染出 60fps 视频，score.py 按同一时间线生成配乐（-14 LUFS）
- **安装**：`npx skills add elvarofficial/teardown -g -a claude-code`（README 官方装法；Node.js 20+；视频需 ffmpeg，配乐需 Python 3）
- **怎么用它搞钱**：接机械科普 / 产品拆解视频单：一个交互页 + 一条成片两种交付物，B 站 / YouTube 科普号按条收费；或把模拟器嵌进课程、产品页当卖点。
- **来源**：[elvarofficial/teardown](https://github.com/elvarofficial/teardown) · ⭐5461（SKILL.md 已核验；MIT；2026-10-30 建仓、11-25 推送；X @shaojiu1212 2026-11-30 推荐，fxtwitter API 核验；首轮浏览器任务误报账号为 @shaojiuAI，已按 fxtwitter 直读纠正；帖称 4500★ 与 API 4510★ 基本一致，以 API 为准）

### memoryoffish/film-director-skill-plugin（导演合订版：分镜 + 白模预演 + 声音分层，照剧本拍 AI 短片）
- **一句话**：照剧本当导演的合订版 skill：分镜/定妆/关键帧/生成检查/剪辑全流程 + Blender 白模预演 + Freesound 音效分层，做法与具体模型无关、默认电影感——适合想用 AI 视频模型拍有电影感的短片、短剧、品牌片的人。
- **核心用法**：
  1. 从剧本拍片：读 video-film-maker/GUIDE.md 做分镜、定妆与关键帧、生成与检查、剪辑，两段之间按接法库衔接（遮挡、穿门洞、推镜剪裁、闪白、匹配剪辑、媒介转变等八种接法，每种配实拍案例，clip 之间不硬切）
  2. 空间容易错先搭白模：Blender 里把站位、朝向、机位、门开哪边定准，白模渲染图喂给视频模型当参照，成片对着白模查
  3. 声音分层：台词、环境声、音效、配乐分开处理，接缝处让声音跨过去，响度逐段拉平；音效只从 Freesound 取 CC0/CC-BY
  4. 按需单用：白模与音效两部分也能单独用——手里有镜头表就能搭白模，有要找的声音就能挑录音
- **安装**：`npx skills add memoryoffish/film-director-skill-plugin -a claude-code -g -y`（README 官方装法；白模需 Blender 5.3 + Python 3.13；另有 film-crew 插件可选）
- **怎么用它搞钱**：接 AI 短片/品牌片/短剧导演单：分镜表 + 白模预演 + 成片三件套交付，按片收费；或把“导演流程”做成标准化服务，帮客户把剧本变成可执行的拍摄方案。
- **来源**：[memoryoffish/film-director-skill-plugin](https://github.com/memoryoffish/film-director-skill-plugin) · ⭐156（skills/film-director/SKILL.md 已核验；Apache-2.0；2026-11-22 建仓、11-24 推送；X @fngly343149 2026-12-02 推荐，浏览器任务核验原文“教 Claude 拿这份 skill 当导演”）

### eternityspring/reelbench-skills（拉片工具箱：逐镜头拆表 + 15 道质量门 + 交互报告）
- **一句话**：拉片工具箱：把成片拆成逐镜头的分析表（时长/景别/运镜全由代码量，模型只判该判的，15 道质量门当场对账），再出一份单页交互拉片报告——适合做拉片拆解、复刻爆款视频的人。
- **核心用法**：
  1. 装 skill：`git clone https://github.com/eternityspring/reelbench-skills.git && cd reelbench-skills && ./scripts/install.sh`（需 node 18+、ffmpeg；零依赖、零 API key）
  2. 拆片：video-shots 把成片切成镜头表——切点来自 ffmpeg 场景检测，时长是切点相减，运动量是逐帧差分的中位数；声称推拉摇移却实测几乎不动会被质量门拦下
  3. 看片：每镜起手帧 + 收尾帧拼一张大图，一屏二十几个镜头，a/b 对照就是运镜；漏刀多刀用 recut 补刀并刀，自动重编号重算时长
  4. 出报告：shots.json + Markdown 镜头表 + 单页交互拉片报告（内嵌播放器同步高亮镜头、镜头节奏带、可搜索筛选排序的镜头表），单文件离线双击能开
- **安装**：见上（README 官方装法；另有 video-scrub/video-sync 两个配套 skill）
- **怎么用它搞钱**：接爆款视频拉片复刻单：镜头表 + 节奏分析 + 复刻方案三件套收费；或做拉片拆解内容（视频号/小红书/抖音），把拆解方法论做成课或咨询。
- **来源**：[eternityspring/reelbench-skills](https://github.com/eternityspring/reelbench-skills) · ⭐1299（skills/video-shots/SKILL.md 已核验；Apache-2.0；2026-11-09 推送；作者 X @eternityspring 2026-12-01 长文谈 AI 短剧 skill 经验，4573 查看；帖称 7k★ 指作者早期项目、非本仓，以 API 为准）

### WhiteTowerAI/cut-as-code（代码级剪辑：先审片再渲染，全程本地）
- **一句话**：把剪辑变成“代码 + 审片”：AI 先出可读的剪辑决策文件，你在浏览器时间线里逐项审、点头后再渲染——适合剪口播/访谈/播客长视频、再切竖屏短视频的人。
- **核心用法**：
  1. 先跑 /video-understand（前置）：统一媒体元数据、逐词转录、分析与时间线，下游 skills 共用，不重复做
  2. /video-cut 出首剪：诊断慢开头/口头禅/冷场/跑题，逐段 keep/drop 写进 edit-plan.json（一行理由），ffmpeg 渲染后重转录 + 黑帧/静音自检
  3. 逐项加料：/video-add-b-roll（本地素材或 Pexels，需 PEXELS_API_KEY）、/video-add-captions（逐词字幕 + 卡拉 OK 预设）、/video-add-content-cards（标题/下三分之一/数据卡）、/video-color-grade（候选 LUT 先审后烤）
  4. 审片再渲染：Editor Hub 浏览器时间线里逐项审、改完批准才渲染；/video-edit-compare 对照前后；/video-to-shorts 抽高光重构 9:16
- **安装**：`npx skills add WhiteTowerAI/cut-as-code`（README 官方装法；单个 skill 可走 ClawHub；需 yt-dlp + ffmpeg + faster-whisper）
- **怎么用它搞钱**：接长视频精剪单（口播/访谈/播客）：按“理解→首剪→审片→交付”收项目费；或把长内容批量切竖屏短视频跑流量、做切片账号。
- **来源**：[WhiteTowerAI/cut-as-code](https://github.com/WhiteTowerAI/cut-as-code) · ⭐64（10 个 SKILL.md 已核验，video-cut 14.6KB、video-add-captions 31.3KB、video-to-shorts 21.8KB；MIT；2026-11-05 推送；GitHub `video editing skill` 关键词核验）

### Mohcen56/ytb-research-skills（爆款拆解研究员：看片→拆钩子→出脚本）
- **一句话**：把 YouTube/TikTok/IG 当成选题库：丢链接进去，AI 看片、拉字幕、拆钩子结构、找跑赢同频道的爆款，再按你的口吻写脚本——适合做复制爆款、找选题的人。
- **核心用法**：
  1. 装 skill：`git clone https://github.com/Mohcen56/youtube-research-skills.git && cd youtube-research-skills && pip install -r requirements.txt`（需 Python 3.10+、FFmpeg；免费 YouTube API key 拿播放量/频道数据，字幕与看片不用 key）
  2. 找爆款：research 把视频/频道/播放列表丢进 ideas 表（标题/封面/播放量/跑赢分/链接）；outlier-pulse 每天列跑赢频道均值的竞品视频；breakout-detector 定位频道爆发的转折点视频及变化
  3. 拆片：analyse 出单视频拆解文档（封面/摘要/带时间戳的拆解表/结论）；video-breakdown 逐帧看完整视频、解释它为什么火；study 粘贴 Reels/TikTok/YouTube 链接直接取原文案、钩子、结构
  4. 出脚本：hook-machine 从真实爆款建钩子评分表、再写钩子或给钩子打分；script 按你的口吻写稿、修稿；script_check.py 查脚本长度、分段时长、弱开头、AI 味句式
- **安装**：见上（README 官方装法；Claude Code / Antigravity / Gemini 均可用；本地运行免费）
- **怎么用它搞钱**：接爆款拆解/选题咨询单：频道诊断 + 钩子库 + 脚本三件套收费；或自己做拆解内容（视频号/小红书/抖音），把“拆爆款”做成固定栏目引流。
- **来源**：[Mohcen56/ytb-research-skills](https://github.com/Mohcen56/ytb-research-skills) · ⭐187（11 个 SKILL.md 已核验，偏薄 2.3–3.2KB、配 yt.py/reel_fetch.py 等 4 个 Python 工具；MIT；2026-11-18 推送；X @cy666cy666 2026-12-02 推荐，浏览器任务核验，帖内卡片 134★ 与 API 136★ 基本一致，以 API 为准）

### vibe-motion/skills（动效配方包：透视错觉/鱼眼/品牌发布片，17 个 skills）
- **一句话**：17 个“一个效果一个 skill”的动效配方：日式透视错觉、鱼眼屏摄、程序化游鱼、logo 转 SVG 动效、品牌发布片——适合给产品视频加一眼就能认出来的视觉招式的人。
- **核心用法**：
  1. 装 skill：`npx skills add vibe-motion/skills`（交互式安装，用空格选要装的 skills，建议全装；再选对应 agent，如 Claude Code）
  2. 挑效果：按成片要的感觉选配方——透视错觉（长焦平面场景推拉变焦 + 环绕运镜）、鱼眼屏摄（桶形畸变 + 摩尔纹 + 暗角）、pixel2motion（logo 转平滑 SVG 再做品牌动效 + GIF/视频预览 + 运动 QA）
  3. 品牌发布片：brand-launch-video-star 从官网/品牌资料/产品图出发，先核验 logo/字体/颜色/图片与产品信息，再设计叙事、逐帧时间线和真实产品演示，15–30 秒、默认 16:9
  4. 渲染交付：按各 skill 指引用 Remotion/Three.js 等本地渲染出片（fisheye-motion 指引 clone 同名单独项目改参数渲染）
- **安装**：见上（README 官方装法）
- **怎么用它搞钱**：接品牌/产品发布片与 logo 动效单：一个配方就是一个可报价的交付件（透视错觉循环片、鱼眼屏摄、logo 动效）；或做动效教程内容引流。
- **来源**：[vibe-motion/skills](https://github.com/vibe-motion/skills) · ⭐3089（⚠️ 暂无 LICENSE；17 个 SKILL.md 已核验；2026-11-11 推送；X @KinGao476942 2026-12-02 推荐“Vibe Motion Skills 约 2.3k star”，帖称 owner unjambbed 经 API 核验不存在，实仓为 vibe-motion/skills，星数 2327 与帖称一致；@SheeranWong 同日 16 仓清单亦含此仓）

### alexgreensh/anidoodle（手绘墨水风解说片：32 种风格代码逐帧画，配乐旁白字幕全套）
- **一句话**：代码手绘的墨水/线稿风解说片与动画：32 种风格、2D/3D 通吃，配乐、旁白、字幕全套，同一源码处处同像素——适合做知识科普解说、产品发布片、想接"动画讲解"单的人。
- **核心用法**：
  1. 先定简报再开画：问清做什么、哪种风格（32 种看画廊图）、什么画幅（1:1/9:16/16:9/4:5）、多长、要不要配乐/旁白，写成简报再动手
  2. 先画一张定调：挑最难的一帧画出来、书面批评通过后再整片搭建；画风不是换配色，要换落笔、边缘与下笔顺序
  3. 按三段式拍片：三句话故事（起/转/落）+ 按配乐 BPM 的节拍表 → 全片搭建 → 每轮换新批评家复审三轮、只修最大问题
  4. 交付前过 ship 门：确定性校验（同一源码同像素）、死空检查（每秒都有变化）、文字帧检，导出 MP4/GIF/WebP 或离线播放器
- **安装**：Claude Code 插件：`/plugin marketplace add alexgreensh/anidoodle` 再 `/plugin install anidoodle@alexgreensh-anidoodle`（Codex/Grok 亦可；需 Node + Playwright Chromium；配乐真乐器音源包 373MB 可选下载）
- **怎么用它搞钱**：接知识科普/产品发布动画单：32 种风格 + 确定性渲染是"改稿不翻车"的谈单证据，一套画风模板复用多单；或做"手绘解说"类账号，风格画廊本身就是护城河。
- **来源**：[alexgreensh/anidoodle](https://github.com/alexgreensh/anidoodle) · ⭐3401（skills/anidoodle/SKILL.md 14.0KB 已核验；Apache-2.0；2026-11-05 推送；thetoolnerd 2026-12-03 实测 9 款之首：40 秒墨水风解说片、"九款里最好看的手绘结果"，星数以 API 为准）

### Moh4696/cinematic-skill（电影感纪录片：一镜滑过证据板，落点卡在旁白词上）
- **一句话**：纯代码拍电影感纪录片：一台摄影机滑过一张证据板（照片/档案/地图/大数字），每处落点都卡在旁白说出的那个词上——适合做历史、真实罪案、品牌故事、Vox 风格解说片的人。
- **核心用法**：
  1. 先写剧本：script.json 按段写旁白行（每行一个主角画面、数字写成文字），60–90 秒约 150–230 词
  2. 出节拍表：make_beats.py 生成 beats.md 并过 lint（时序、行长、数字读法），用户点头才继续
  3. 备图与试配音：档案图走 Wikimedia Commons（只取可商用、自动写 credits.md）；先录试配音定时间轴（按行切分、可疑切口逐条听）
  4. 布景开拍：scene.py 按段落摆证据板（墙面/石板/蓝图/黑夜四种观感），每镜一主角、聚光灯只打当前画面；先看静帧再整片渲染，成片烧字幕 + 出 SRT
- **安装**：`npx skills add Moh4696/cinematic-skill`（Node 22.20+；另需 Python 3.9+、skia-python、ffmpeg；Linux/Windows 先跑 get_fonts.py 取开源字体）
- **怎么用它搞钱**：接纪录片/品牌故事/产品发布片单：证据板 + 旁白卡点是"一看就贵"的交付形态，按片收费；或做历史/罪案解说账号，同一套板式换主题复用。
- **来源**：[Moh4696/cinematic-skill](https://github.com/Moh4696/cinematic-skill) · ⭐2288（skills/cinematic-film/SKILL.md 9.6KB 已核验；MIT；2026-11-09 推送；thetoolnerd 2026-12-03 实测：60 秒莱特兄弟首飞纪录片、"九款里最像电影的结果"，星数以 API 为准）

### laolaoshiren/claude-code-skills-zh（中文 AI 视频流水线：一句话选题到可发成片，八阶段门禁）
- **一句话**：中文优先的 AI 视频制作流水线：一句话选题或一段文案 → 调研 → 提案 → 脚本分镜 → 素材 → 剪辑合成 → 中文逐字字幕 → 多平台导出，每阶段有验收门禁——适合零基础做抖音/视频号/小红书、B 站，或手里有素材想成片的人。
- **核心用法**：
  1. 先定档位：零基础只问三件事（讲什么、多长、发哪个平台）；有素材先盘点再倒推故事；专业直接按对方分镜表走、补缺失字段
  2. 调研 + 提案：至少 5 次检索写调研简报（每个结论指到具体来源）；给 2–3 个方向（含成本估算与风险），用户选定才继续
  3. 脚本分镜：中文口播每秒 4–5 字、一句 ≤25 字、开头 3 秒必须是钩子；分镜表每镜 ≤8 秒、首尾帧先行、同一角色定妆描述每段都带
  4. 素材剪辑合成：生成类先出低清预览确认构图再出成品；全片锁同一 TTS voice id 防跨段变声；字幕每行 ≤14 字、按语义断句、放底部 15% 安全区；按平台导出（抖音/视频号 9:16、B 站 16:9、小红书 3:4/9:16）+ 封面 + 标题 + 字幕文件
- **安装**：`npx -y skills add laolaoshiren/claude-code-skills-zh --skill ai-video-producer --agent claude-code`（只装这一个 skill；同仓另有 21 个中文 skills + 452 项资源目录）
- **怎么用它搞钱**：接中文口播/解说/产品演示视频单：八阶段门禁 + 成本账是"按阶段收费"的谈单依据，一套流程接多单；或自己做抖音/视频号/小红书账号，同一条流水线换选题复用。
- **来源**：[laolaoshiren/claude-code-skills-zh](https://github.com/laolaoshiren/claude-code-skills-zh) · ⭐950（skills/ai-video-producer/SKILL.md 10.6KB 已核验；MIT；2026-12-01 推送；skillsdirectory.com 安全评级 A）

### vargHQ/skills（UGC 广告流水线：83 个视频 skills，一句话出 9:16 带货片）
- **一句话**：83 个 AI 视频 skills 的大包：一句话把产品图变成 9:16 UGC 广告、音乐视频、口播剪辑、字幕条、动效字，付费模型走单一 key、免费路径不用 key——适合接 UGC 广告、电商视频、TikTok Shop 带货片的人。
- **核心用法**：
  1. 按需单装：`npx skills add vargHQ/skills --skill ai-ugc-ad-video`（83 个里只装要用的；Claude Code/Codex/Grok/Cursor/Gemini 等 60+ agent 通用）
  2. UGC 广告：丢产品图 + 一句话 → 出 15 秒 9:16 成片（约 $1.20–6/条含重拍，调用前先报估价）
  3. 剪辑与字幕免费做：edit-footage-with-code 剪口播死气/转 Shorts、caption-styles 烧 Hormozi 风格字幕、short-form-ffmpeg-cookbook 裁 9:16——这三条不用 key
  4. 变现款式：同一条片子换 varg-ad-variants 出多版测素材、varg-ad-localize 翻译配音 8+ 市场、tiktok-shop-video 按平台规则出带货片
- **安装**：`npx skills add vargHQ/skills --skill ai-ugc-ad-video`（按 skill 单装；付费模型 Seedance 2.5/Kling 4/Veo 3.1/ElevenLabs 走 varg.ai 单一 key，调用前报估价；免费路径 HyperFrames/Remotion/FFmpeg 不用 key）
- **怎么用它搞钱**：接 UGC 广告/电商视频单：产品图 → 15 秒成片是标准化交付，按条收费；或做 TikTok Shop 带货视频 + 多版本测素材，同一套流程服务多商家。
- **来源**：[vargHQ/skills](https://github.com/vargHQ/skills) · ⭐132（ai-ugc-ad-video/SKILL.md 8.2KB、caption-styles 11.8KB、edit-footage-with-code 14.7KB 已核验；MIT；2026-11-18 推送；GitHub `ai video skill` 关键词核验）

### digitalsamba/agent-video-toolkit（视频工作台：脚本→配音→配图→渲染一站式）
- **一句话**：视频工作台：脚本、配音、配图、配乐、渲染、发布全在一只文件夹里，AI 配音/生图/配乐走自己云 GPU 上的开源模型、按量付费，90 秒成片实测 $0.33——适合想一条龙出产品演示/发布说明/解说短片、又不想被订阅绑住的人。
- **核心用法**：
  1. 克隆进文件夹、`uv sync`、用 Claude Code 打开，`/setup` 配好云 GPU、存储与配音（约 5 分钟，大多免费）
  2. `/video` 从模板或一句话开项目：脚本 → 配音（Qwen3-TTS）→ 配图（FLUX.2）→ 配乐（ACE-Step）→ 渲染，agent 在文件夹里跟你一起干
  3. 3D 讲解人可选：Blender 支撑由一份 JSON 描述驱动（不用 Blender 也能出片）
  4. 出片前先算账：90 秒成片 $0.33 实测；Modal 每月 $30 免费额度够几条 5 分钟片，Cloudflare R2 免费层 10GB 零流出费
  5. 发布与复盘：成片进 YouTube，youtube-stats skill 看数据；方法沉淀进 docs，下个 agent 直接复用
- **安装**：`git clone https://github.com/digitalsamba/agent-video-toolkit.git` 后 `uv sync` + `claude` 打开（需 Node 22+、Claude Code；AI 功能需自备云 GPU 账号，基础渲染不用 API key；原名 claude-code-video-toolkit）
- **怎么用它搞钱**：接产品演示/发布说明/解说片单：模板化出片 + 按量成本是"一条多少钱"谈单的底气；或自己做频道，90 秒 $0.33 的成本账本身就是卖点。
- **来源**：[digitalsamba/agent-video-toolkit](https://github.com/digitalsamba/agent-video-toolkit) · ⭐3158（.claude/skills/ 下 15 个 SKILL.md 已核验，video-design 9.6KB、ffmpeg 13.2KB、elevenlabs 17.8KB、parody-short 10.1KB；MIT；2026-12-03 推送；ReelStyles 2026-12-02 榜单引入）

### deenukhan/animation-styles（39 种动画风格菜单：同一故事 39 种画风对照）
- **一句话**：39 种动画风格菜单：同一段 5 秒小故事（水壶倒茶）用 39 种画风各画一遍，白板/粉笔/水彩/浮世绘/黏土/像素/默片全是 Remotion 代码画的——适合要"先看风格再定片子"、或做系列短片换画风的人。
- **核心用法**：
  1. 克隆到 `~/.claude/skills/animation-styles`，`npm install`，`npm run list` 看 39 种风格（各配动态预览与 MP4）
  2. 一句话定片：给故事 + 风格（"5 秒雨落池塘，浮世绘风"），六节拍表先定再画
  3. 形状先行：人物/容器/流动物画进 shapes 文件，同一套形状换风格复用
  4. 先看帧再成片：逐帧检查通过才渲染最终 MP4；换风格一句话（"now make it pixel art"），故事与节拍不变
- **安装**：`git clone --depth 1 https://github.com/deenukhan/animation-styles.git ~/.claude/skills/animation-styles` 后 `npm install`（需 Node 18+；首次渲染下载 headless Chrome 约 100MB；5 秒无声片、4:5 竖屏）
- **怎么用它搞钱**：接风格化短片/解说片单：39 种风格画廊是"先看样再下单"的谈单工具，同一套形状换风格复用多单；或做系列账号，每集换画风不断更。
- **来源**：[deenukhan/animation-styles](https://github.com/deenukhan/animation-styles) · ⭐512（SKILL.md 14.0KB 已核验；MIT；2026-11-10 推送；ReelStyles 2026-12-02 榜单引入）

### Melvynx/video-agent-skills（实拍口播全链路：拍一条→剪成片→翻译→对标→点头后才发）
- **一句话**：实拍口播全链路 15 skills：自己拍一条 → 剪成 Shorts/长视频 → 翻译配音 → 对标爆款 → 点头后才发，本地渲染引擎（Node + Chrome + ffmpeg + whisper.cpp）——适合真人出镜做 Shorts/Reels/TikTok 的创作者。
- **核心用法**：
  1. `/studio-setup`：15 分钟配好工具、voice.md 与默认风格（7 个问题定颜色/字体/字幕/节奏/评论 CTA）
  2. 拍一条丢进 `video-agent/takes/`，`/short-editing` 出 1080×1920 成片（分屏纸质风、逐词字幕、评论 CTA、-14 LUFS，附 .srt 与发帖文案）
  3. `/clips` 把长视频切成多条 Shorts；`/short-translate` 用 ElevenLabs 克隆音色翻语言；`/vox` 一张照片变 Vox 风纸贴动画
  4. `/outliers` 找竞品 3 倍中位数爆款、`/steal` 用 ffmpeg 实测对方剪辑参数（每秒切点/字幕/音效/变焦）写成可复用风格
  5. `/publish` 发前先给方案、点头后才经 Treg 发 YouTube/Instagram/TikTok（不用 Treg 就给待发包，不直发）
- **安装**：`npx skills add Melvynx/video-agent-skills -a claude-code`（本地渲染需 Node + Chrome + ffmpeg；翻译需 ElevenLabs key 可选；发布经 Treg 可选；另有付费版 Editing IA Pro 推广 skill，不装也能用）
- **怎么用它搞钱**：接真人口播剪辑单：一套固定风格 + 本地渲染是"批量出片"的交付能力；或自己做 Shorts/Reels/TikTok 账号，对标 + 翻译两条线放大流量。
- **来源**：[Melvynx/video-agent-skills](https://github.com/Melvynx/video-agent-skills) · ⭐355（skills/ 下 15 个 SKILL.md 已核验，short-editing 15.7KB、youtube-editing 14.7KB、studio-script 11.5KB、steal 12.3KB、publish 9.8KB；MIT；2026-12-03 推送；ReelStyles 2026-12-02 榜单引入）

### iart-ai/kinetic-typography-skills（动态字体：歌词视频/字幕揭示/标题卡）
- **一句话**：动态字体 skill：歌词视频、字幕揭示、标题卡——按行/词/字拆分 + 遮罩/模糊/擦除 4 种揭示手法，CSS/GSAP/Remotion 都能出——适合做歌词视频、动态标题、播客字幕片的人。
- **核心用法**：
  1. 先定静态排版（行高/字距/字重），再拆分动画——动效救不了坏排版
  2. 按情绪选拆分粒度：行最稳、词最带感、字最跳（只用于短句）
  3. 4 种揭示手法：遮罩上滑最稳、模糊淡入最贵气、clip-path 擦除、逐字变重；歌词按节拍卡点
  4. 无障碍兜底：容器加 aria-label 全文、拆分片段 aria-hidden，否则读屏与复制全坏
- **安装**：`npx skills add iart-ai/kinetic-typography-skills`（skills.sh 安装 7,082 次佐证有人在用；Remotion 渲染另需 Remotion 环境；也覆盖网页标题动效）
- **怎么用它搞钱**：接歌词视频/动态标题/播客字幕单：逐字卡点是"一看就贵"的交付点；或做音乐/播客类账号，同一套动效模板换歌复用。
- **来源**：[iart-ai/kinetic-typography-skills](https://github.com/iart-ai/kinetic-typography-skills) · ⭐70（skills/kinetic-typography/SKILL.md 7.8KB 已核验；MIT；2026-11-11 推送；ReelStyles 2026-12-02 榜单引入）

### TheMattBerman/scrollclaw（AI UGC 广告流水线：反精致、像真人随手拍）
- **一句话**：AI UGC 视频全套流水线：反精致是核心——挖真实评论偷顾客原话、Nano Banana 出 iPhone 感首帧、Sora 2/Kling 3 拍口播 + B-roll、后期加颗粒不去颗粒，七项打分 70+ 才发——适合接品牌 UGC 广告单、或自己做带货账号的人。
- **核心用法**：
  1. `/brand-setup` 一次建品牌档案：品牌名 + 网址，自动生成 voice-profile/positioning/audience 三份文件
  2. `/persona` 挖真实评论找顾客原话、定 AI 创作者人设、按 6 种格式之一写脚本（口播 / 钩子脸 + 演示 / 播客剪辑 / 文字墙 / 前后对比 / 混合）
  3. `/first-frame` 用 Nano Banana 出 iPhone 感首帧，审过再往下走
  4. `/animate` Sora 2 拍口播 A-roll（约三分之一会出手部瑕疵，重抽别修提示词），`/b-roll` Kling 3 补环境 / 产品镜头，环境必须与 A-roll 同帧取材
  5. `/assemble` 拼片 + 统一配音 + 字幕，`/score` 七项打分 70+ 才发布；注意 Sora 2 API 将下线，Kling 3 已作默认回退
- **安装**：`npx skills add TheMattBerman/scrollclaw`（OpenClaw skill；另需 fal.ai + Replicate key，Sora 2/Kling 3 走 fal.ai；`bash scripts/check-deps.sh` 自检 Python 3 + ffmpeg）
- **怎么用它搞钱**：接品牌 UGC 广告单：仓库自述真人 UGC 一条 $500–$5,000，这套流水线 API 成本 $5–$50，差价就是利润；或自己做带货账号，6 种格式轮着测，70+ 分的才发。
- **来源**：[TheMattBerman/scrollclaw](https://github.com/TheMattBerman/scrollclaw) · ⭐73（根 SKILL.md 6.4KB、persona 6.9KB、first-frame 5.6KB 等 8 个 SKILL.md 已核验；MIT；2026-03-27 推送）

### alisadiq-ai/favstash-ai-video-editing-skills（短视频工作室：选题→脚本→剪辑→发布→复盘一条龙）
- **一句话**：把 Claude Code/Codex 变成短视频工作室：找同赛道已验证的爆款点子、写脚本、按 99 种代码画风剪 Reels/TikTok/Shorts/YouTube 讲解片、发布后看数据定下一个选题——适合做短视频代运营、或自己运营带货/口播账号的人。
- **核心用法**：
  1. `find-ideas` 找同赛道已验证有效的点子与钩子（Radar 给任意公开创作者的帖子打分、找 niche 里的 outlier），脚本从已验证的钩子起手
  2. `write-script` 按已批的开头/正文/证据点写脚本，一次给多个可测开头 + 一份能直接拍的 brief
  3. 挑风格：99 种 film looks（白板/火柴人/水彩/动漫/报纸等代码画风）任选，或 `capture-style` 从对标视频抓风格存成自己的 style
  4. `edit-video` 按 brief 剪：切口/字幕/配音/动效/安全区 + 编码成片复核，风格 skill 叠在上面决定成片样子
  5. `publish-and-analyze` 批准后才发：排期 + 真帧封面 + 钩子变体防判重，发完比数据、定下一个选题
- **安装**：`npx skills add https://github.com/alisadiq-ai/favstash-ai-video-editing-skills`（17 个 skills；剪辑本体本地 FFmpeg 免费跑；Radar/排期/Auto DM 走 FavStash 应用，需账号，可选不用）
- **怎么用它搞钱**：接短视频剪辑/代运营单：选题→脚本→成片→复盘一条龙按条收费；或自己做带货/口播账号，99 种风格换头快、批量出片测爆款。
- **来源**：[alisadiq-ai/favstash-ai-video-editing-skills](https://github.com/alisadiq-ai/favstash-ai-video-editing-skills) · ⭐213（find-ideas 5.0KB、write-script 10.1KB、edit-video 14.6KB、publish-and-analyze 7.4KB，4 个 SKILL.md 已核验；Apache-2.0；2026-12-04 推送；`video editing skill` 关键词命中）

### tomatoparkdao/omniailab-ai-director（影视级 AI 导演：剧本→分镜→成片 P0→P6 决策系统）
- **一句话**：影视级全流程 AI 导演 skill：先定作品形态（剧情/短剧/动画/纪录片/宣传片），再按影视工业标准走 P0 项目接收→剧本解析→摄影色彩声音基准→角色/场景母板→分镜首帧→视频提示词→剪辑成片，20 位导演风格预设、五维机位坐标、33 套布光——适合想用 AI 拍剧情短片、短剧、品牌片的人。
- **核心用法**：
  1. 先定作品形态：说不清时只问三个问题收敛，不硬猜
  2. 选导演/摄影机/镜头/布光/美学，或交由它按作品类型给 2–3 个候选并说明理由
  3. 按 P0→P6 主干走：十项剧本解析 + 全片情绪曲线 → 角色/场景/道具母板 → 分镜设计与首帧 → 视频提示词
  4. 宣传片先过通道判定：真人实景走生成通道、真实界面走代码渲染通道（自带 157 张动效镜头配方卡）
  5. 长片走长片工程层：镜头表卡片 + 主镜空间图 + 压力测试 + 法条式锁定
- **安装**：`git clone https://github.com/tomatoparkdao/omniailab-ai-director.git ~/.claude/skills/omniailab-ai-director`（整个文件夹一起拷，不可只拷 SKILL.md；Claude Code 调 `/omniailab-ai-director`；完整 P0→P6 生成走 OmniAiLab 画布 + MiniMax H3）
- **怎么用它搞钱**：接 AI 短片/短剧/品牌片导演单：剧本进、成片出，按片收费；或自己做剧情号，20 位导演预设换风格、一次跑通全流程。
- **来源**：[tomatoparkdao/omniailab-ai-director](https://github.com/tomatoparkdao/omniailab-ai-director) · ⭐530（SKILL.md 123.1KB 已核验，含导演视界/机位布光/美学配方/提示词教义等 20+ 子层 + references/examples；MIT；2026-10-16 推送；X @amiaomiao_ai/@kal_zzz2 2026-12-06/07 推荐）

### howznguyen/shorts-kit（竖屏解说短视频：口播脚本→配音→Remotion 代码渲染→推广）
- **一句话**：给 TikTok / Shorts / Reels 做竖屏解说短视频的整套流水线：10 个 skills 从选题 brief、事实核查、场景分镜、风格、口播脚本、配音、渲染到推广全包，事实账本防 AI 瞎编——适合做知识 / 资讯类竖屏号、想批量出解说短视频的人。
- **核心用法**：
  1. `sk-pipeline` 起手：brief 定选题 → facts 建事实账本（每个论断都要有来源，防幻觉）→ scene 分镜 → style 定画风
  2. `sk-narration` 写口播稿并配音：默认免费 Edge 语音（英文），要更好音质可接 ElevenLabs（需 key）；也可以用自己的录音，Whisper 转写后自动剪口误和重录
  3. `sk-render` 用 Remotion 代码渲染成片：逐字稿、图表、手绘圈注都按代码画，不依赖生成视频模型，出片稳定可复现
  4. 审片走本地看板：`bun run preview` 看进度、成片、封面在主页网格里的样子、待复制的字幕，点头后再发
  5. `sk-promo` 跑推广：按 agency 质检门走一遍再发
- **安装**：`git clone https://github.com/howznguyen/shorts-kit.git`（再装 bun + ffmpeg，见 README；配音默认免费无需 key）
- **怎么用它搞钱**：接竖屏解说 / 知识号代运营：选题→出片一条龙按条收费；或自己做资讯解说号，事实账本 + 代码渲染保证日更不断供；广告片走 sk-promo 直接接商单。
- **来源**：[howznguyen/shorts-kit](https://github.com/howznguyen/shorts-kit) · ⭐250（10 个 SKILL.md 已核验，sk-pipeline 7.1KB、sk-improve 7.7KB、sk-promo 6.6KB、sk-render 3.9KB 等；MIT；2026-11-26 推送；X @symphonyice 2026-12-04 remotion-shorts-skill 实测帖同日佐证竖屏 Remotion 需求，shorts-kit 补齐了其无配音 / 无 B-roll 的短板）

## 文案钩子（14 个）

### VanGong1999/screen-creative-skills（影视剧本 62 件套：从小说筛选到竖屏短剧评估全流程）
- **一句话**：31 个专业影视创作 skills（仓库内 62 个 SKILL.md 含中英双版）：小说/IP 筛选、剧本创作、竖屏短剧与长剧评估，支持 Claude Code、Cursor、Codex 三端；适合短剧编剧与 IP 改编团队。
- **核心用法**：
  1. 先评估再创作：竖屏短剧评估器按核心爽点、故事类型、人物与关系等维度给改编潜力打分
  2. 创作链分工：drama-planner 策划、drama-creator 创作、character-profile/relationships 管人物档案与关系
  3. 每个 skill 是标准 Agent Skills 目录，安装脚本一键软链三端，升级仓库后自动生效
  4. workflow 调用链与 novel/ip 评估分工有硬约束，结构校验脚本保证格式不跑偏
- **安装**：`git clone https://github.com/VanGong1999/screen-creative-skills.git && cd screen-creative-skills && ./scripts/install-skills.sh claude`
- **怎么用它搞钱**：接网文 IP 改编评估单：先用评估器筛出值得改的本子再报价创作；自己短剧项目立项前用爽点维度过一遍，砍掉先天不足的选题
- **来源**：[VanGong1999/screen-creative-skills](https://github.com/VanGong1999/screen-creative-skills) · ⭐565（62 个 SKILL.md 已核验，最大 5.8KB；MIT；2026-12-23 推送；GitHub `短剧 skill` 关键词命中）

### anvilreason/talking-head-script-skill（中文口播稿标准化：灵魂五问+8 大高留存开头+分平台 CTA 隔离）
- **一句话**：中文短视频口播文案标准化 Skill（v4.12.0）：写前灵魂五问锁人群与选题角色，8 大高留存开头、三档篇幅、去 AI 味口语抓手，分平台 CTA 物理隔离防限流；适合口播博主与代写稿。
- **核心用法**：
  1. 先分清本期是破圈流量款/专业信任款/私域转化款，普通人与商业口径不混
  2. 开头 0–2.5 秒强数字或反常识断言零抽象词，2.5–5 秒给切身后果或真账本
  3. 篇幅三档：工具实操 700–900 字、亲历算账 1000–1200 字、深度观点 1400–1800 字
  4. CTA 按抖音/视频号/小红书分版导出，小红书版严防引流词与外部网址；交付标准 Word 稿
- **安装**：`git clone https://github.com/anvilreason/talking-head-script-skill.git && mkdir -p ~/.claude/skills/talking-head-script && cp talking-head-script-skill/SKILL.md ~/.claude/skills/talking-head-script/`
- **怎么用它搞钱**：接口播代写稿单：选题进、带开头与 CTA 分版的 Word 稿出；自己口播号用五问+开头库稳定日更完播
- **来源**：[anvilreason/talking-head-script-skill](https://github.com/anvilreason/talking-head-script-skill) · ⭐49（SKILL.md 34.3KB 已核验；MIT；2026-12-23 推送；GitHub `私域 skill` 关键词命中）

### 37800556-boop/product-story-skill（剧情带货编剧：产品找故事+新闻改编+接到试吃下单）
- **一句话**：为商品策划中文剧情带货短片：挖品牌真事、借暖新闻改编、按爆款案例元素重组情节，写到商品出场、使用场景与下单理由；适合食品、日用品等家庭品类剧情带货（虚构情节须按平台规则标注，商品事实按资料写）。
- **核心用法**：
  1. 先用一句不带品牌的话讲清故事：谁遇难题、作了什么有代价的选择、哪一步只有这类商品接得住
  2. 移走商品故事还能演完就重写中间动作，商品必须参与因果不是结尾贴片
  3. 开头数秒给反常动作或具体争执，让最有理由质疑的人先问、实物与行动答
  4. 交稿自检分开三件事：想继续看、愿意支持、实际愿买，理由各不相同
- **安装**：见仓库 README 的安装一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：接剧情带货编剧单：产品进、选题+完整剧本出，按条收费；自己店铺把卖点口播升级成能复述的故事片
- **来源**：[37800556-boop/product-story-skill](https://github.com/37800556-boop/product-story-skill) · ⭐153（SKILL.md 7.8KB 已核验；MIT；2026-12-20 推送；GitHub `带货 skill` 关键词命中）

### orange2ai/podcast-to-article（播客逐字稿变可发长文：换轴成文+原话保留+事实账本）
- **一句话**：把多人对谈或访谈播客逐字稿整理成能直接发的长文：清稿、按话题建事实账本、定一条主线、换轴成文保留原话语气；逐字稿里没有的一个字都不加，适合播客、访谈与直播回放二创。
- **核心用法**：
  1. 清稿先行：去时间轴、按说话人合并、校人名错字，口语重复先保留作引用依据
  2. 要点按话题编号成事实账本并标出处，成稿逐条可核对漏没漏硬信息
  3. 主线一句话说不清先别动笔，每节标题直白到读者能预判内容
  4. 发言人话尽量原话直引，不压成第三人称概述，不替人表态
- **安装**：见仓库 README 的安装一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：接播客/访谈长文代整理：一期逐字稿交付公众号长文+要点稿；自己访谈一稿多发铺公众号与专栏
- **来源**：[orange2ai/podcast-to-article](https://github.com/orange2ai/podcast-to-article) · ⭐202（SKILL.md 16.9KB 已核验；MIT；2026-10-08 推送；GitHub `podcast skill` 关键词命中）

### yaxeen/storytelling-skills（六杠杆讲故事：一套心理学引擎套所有格式）
- **一句话**：9 个 skill 共用同一套六杠杆引擎（好奇缺口、情绪镜像、冲突引擎、代入感、模式+意外、三幕），分别套短视频、长 YouTube、标题封面、轮播图、邮件与落地页线框，还带发布后留存诊断——适合文案总靠感觉、想把钩子写成可复用检查表的人。
- **核心用法**：
  1. 先读 `storytelling-hooks` 学六杠杆本体，其余 skill 只 recap 并链回，不重复造轮子
  2. 按格式选 skill：轮播图一页一意、首图当封面钩子、末页收尾+CTA；标题封面、邮件钩子、长视频各有对应件
  3. 生成前先定受众、目标指标（收藏/分享/评论/关注）、平台与语气，缺了先问或明说假设
  4. 产出带逐页/逐段视觉方向与检查清单，平台差异（比例、语气、CTA）单独适配层
  5. 发布后用 retention-audit 诊断留存、channel-formula 从自己数据里提炼频道公式
- **安装**：`npx skills add yaxeen/storytelling-skills`
- **怎么用它搞钱**：接文案/钩子优化单：六杠杆当审稿标尺，交付的不只是改好的稿，还有每处钩子为什么这么写的依据
- **来源**：[yaxeen/storytelling-skills](https://github.com/yaxeen/storytelling-skills) · ⭐71（9 个 SKILL.md，carousel-narratives 115 行已核验；MIT；2026-07-16 推送；GitHub `thumbnail skill` 关键词命中）

### liuhaisi2026212-maker/taishang-laojun（把别人的爆款炼成你自己的视频）
- **一句话**：抖音/小红书短视频创作总控台：找对标拆爆款、选题、系列策划、口播稿、标题、复盘、去 AI 味、变现承接八件兵器——适合不知道拍啥、不会写稿、替老板或客户做号的人。
- **核心用法**：
  1. 先下判断再问问题：拿到材料就给诊断和推荐，只有会改变结论的信息才问、一次只问一个；不抛目标受众/定位这类问卷题
  2. 每次落到一件今天能做的事：拍哪条、第一句说什么、画面接什么；信息够就先给示范版（能直接念的第一句+这一秒镜头），不留空骨架
  3. 私人定制不出泛货：每条建议必须用上你自己的经历、条件、素材——原样给另一个人还成立就重做
  4. 钩子必须马上兑现、接住观众没说出口的怀疑（网上卖的都是假的吧/又来卖课）；框架名词只在内部用，交付说大白话
  5. 按这一次要交什么倒推调哪几件兵器：访谈、拆爆款、选题、系列、开头、成稿、合规排雷、标题、复盘、变现，没有必须走完的固定流程
- **安装**：`npx -y skills add liuhaisi2026212-maker/taishang-laojun -g --all`
- **怎么用它搞钱**：替商家/老板做号：对标拆解→选题→口播稿→标题→复盘一条龙交付；或给自己账号做系列策划，变现承接模块把流量接到产品
- **来源**：[liuhaisi2026212-maker/taishang-laojun](https://github.com/liuhaisi2026212-maker/taishang-laojun) · ⭐884（总控 SKILL.md 139 行已核验，8 个子 skill；LICENSE 为自定义条款非标准开源协议，商用前先读仓库 LICENSE；2026-11-26 推送；GitHub `copywriting skill`/`xiaohongshu skill` 关键词命中）

### shangdan-post-skill
- **一句话**：给接商单的创作者的"商单前置质检员"：新单先调历史经验拆 Brief、给 3 组策划方向+写好的开篇钩子、发布前自检、复盘归档——解决商单博主"每单从零起步"的重复劳动。
- **核心用法**：
  1. 记录→提炼→新单先检索→完工再回存：经验存本地 Markdown 或接 EverOS 记忆产品
  2. 新单到手走前置三步：调取创作者档案+品牌历史打法/驳回记录→按 9 项模板拆 Brief（不猜不编）→给 3 组策划方向+每组 1 个写好的开篇钩子拍板
  3. 钩子标准：前两句点名人群+说清价值+留悬念，共鸣优先，禁用灾难化夸大
  4. 成稿按"钩子—中段揭晓—结尾回收"写，发布前过自检清单，复盘归档沉淀（品牌禁词/法务审核/驳回根源变案例）
- **安装**：`git clone https://github.com/modengsir/shangdan-post-skill.git`（MIT；记忆层可选本地 Markdown 或 EverOS）
- **怎么用它搞钱**：商单博主的接单 SOP：Brief 拆解+钩子一次成型，减少改稿轮次；经验库越用越值钱，是个人护城河
- **来源**：[modengsir/shangdan-post-skill](https://github.com/modengsir/shangdan-post-skill) · ⭐15（2026-10-23 新库待观察；MIT，X 原帖 33 回复/1717 浏览验证需求）

### price-anchor
- **一句话**：中高客单价产品被嫌贵、促销缺"超值感"时，用"高价锚点先行"让价格显得划算的定价文案法；源自关健明《爆款文案》第三章。
- **核心用法**：
  1. 确认价格痛点：摸清消费者心理价格阈值与当前定价的差距（如"定价 1999，心理预期 1000"）。
  2. 找锚点：三种来源——同品类高端竞品、同品类组合购买总成本、跨行业高价参照（跨界用"共同概念"连接，如用"保养"连接汽车保养和体检套餐）；锚点必须真实可信，不能凭空捏造。
  3. 写锚点文案：格式"通常[场景]需要[锚点价格]，而[产品]只要[实际价格]"——先抛高价锚点建立"贵"的心理预期，再揭示实际价格制造惊喜感。
  4. 标题版"惊喜优惠标题"：标题 14 字内完成价格冲击，格式"价值[锚点价格]的[产品描述]，现在只要[实际价格]"。
  5. 最终检查：锚点真实、对比逻辑合理、实际价格确有划算感、读起来自然。
- **安装**：git clone https://github.com/kangarooking/viral-copywriting-skill.git
- **怎么用它搞钱**：做带货文案代写——给客户写短视频/朋友圈文案时套用"惊喜优惠标题"公式，让中高客单价产品在标题里直接制造价格冲击，按篇收费卖差异化。
- **来源**：[kangarooking/viral-copywriting-skill](https://github.com/kangarooking/viral-copywriting-skill) · ⭐98

### fear-appeal
- **一句话**：痛点产品（电动牙刷、保险、净水器）读者不够重视时，用"痛苦场景 + 严重后果"两步法激发紧迫购买欲；源自《爆款文案》第一章。
- **核心用法**：
  1. 识别并验证真实痛点：痛点来自用户反馈或调研，能让读者"对号入座"，不靠办公室想象。
  2. 写具体的痛苦场景：有时间、有地点、有动作、有身体感受——说"牙龈发炎出血，阵阵作痛"，不说"牙齿不好"；越具体越能代入。
  3. 推导严重后果：回答"不解决会怎样"，强度要达到"难以承受"——经济损失、身体痛苦、社交损失、时间损失都行，用具体数字和画面增强冲击（如"每天洗碗 30 分钟，四十年≈两年半洗碗刑期"）。
  4. 自然过渡产品：恐惧达到高点时递出产品作"解药"，像及时雨一样自然，不许断裂。
  5. 边界：享乐型产品（零食、旅游、娱乐）与品牌形象广告不用；不给读者贴负面标签（"懒癌""拖延症晚期"会激起逆反），用自测打钩让读者自己下结论。
- **安装**：git clone https://github.com/kangarooking/viral-copywriting-skill.git
- **怎么用它搞钱**：接牙科/体检/课程机构的公众号推文单——用恐惧诉求结构替换干巴巴的功能介绍，接单话术直接用书中案例（"电动牙刷 24 小时卖光 1 万支"）。
- **来源**：[kangarooking/viral-copywriting-skill](https://github.com/kangarooking/viral-copywriting-skill) · ⭐98

### friend-chat-title
- **一句话**：朋友圈、私域、个人 IP 需要"像朋友聊天一样"的亲切标题时用的三步改写法；源自《爆款文案》第四章。
- **核心用法**：
  1. 先用书面语写正式标题当底稿，确保信息传达准确。
  2. 加入"你"：标题出现"你"字，或明确"跟你说话"的语气（"教你""给你""帮你"）。
  3. 逐词检查，把书面语换成口语词：凡"不会在聊天里这样说"的词都换掉（购买→买，优惠→便宜）。
  4. 加入惊叹词：至少一个强烈情绪词（太/最/真/竟然/居然/绝对/一定要）。
  5. 朗读检验：读起来像"发给朋友的一条微信消息"才算通过，像广告语就回炉继续改。
- **安装**：git clone https://github.com/kangarooking/viral-copywriting-skill.git
- **怎么用它搞钱**：做微商/私域代运营的起手服务——把客户原有硬广标题批量改成好友对话体，案例句式"赚了 1173 万元，愿意手把手教你"，按账号收月费。
- **来源**：[kangarooking/viral-copywriting-skill](https://github.com/kangarooking/viral-copywriting-skill) · ⭐98

### ai-copywriter
- **一句话**：英文双技能——写转化文案时先"以读者为先"摸准需求再动笔，写完再过一遍 33 项 AI 味检查；适合做跨境文案和英文内容的人。
- **核心用法**：
  1. 动笔前先答两个问题：读者收到这行字时正在经历什么情绪（疲惫筛邮件？付款失败焦虑？被十个工具伤过的怀疑？）；能不能用"厨房餐桌上的话"把产品讲清楚——讲不清就不配开卖。
  2. 需求不全就一次问清三件事：精准画像（角色+场景+试过什么+深夜会搜什么词）、品类归属（读者会把它误当成什么）、真实故事（发生了什么、付出什么代价、改变了什么，带真实数字和对话）。
  3. 草稿→审核→终稿循环：用三个问题自检——"读者看一遍能复述出承诺吗？""单独立在广告牌上能不能活？""这行字是迎合了读者的情绪还是自说自话？"
  4. 人性化审核：33 项 AI 特征（浮夸比喻、营销腔、-ing 式浅层分析、模糊归因、破折号滥用、三连句、AI 高频词、被动语态、否定平行句、填充词）；铁律——不编造产品事实，文案里的数字必须来自用户或来源。
  5. 误杀保护：看的是"特征簇"不是孤立证据（单个破折号、一处 however 不算病）；有作者真实样稿时，样稿的风格优先级高于去 AI 规则。
- **安装**：npx skills add mikiarlo3/ai-copywriter --global
- **怎么用它搞钱**：接英文跨境文案单——给独立站/SaaS 写落地页和 LinkedIn 帖，卖点是"读起来像真人写的转化文案"，可打包卖"文案 + 去 AI 味审核"两道工序。
- **来源**：[mikiarlo3/ai-copywriter](https://github.com/mikiarlo3/ai-copywriter) · ⭐1213

### tt-hook-scripter
- **一句话**：给 TikTok/短视频写前 1–3 秒钩子——口播台词 + 屏幕文案 + 首帧画面三层一起定，目标就是让人刷不走；钩子是全平台最大留存杠杆。
- **核心用法**：
  1. 收齐输入：视频创意、受众、视频要兑现的"一个承诺"、目标（完播/收藏/评论/分享）。
  2. 按目标选公式（共 10 个）：完播选 T1 冷开场结果 / T2 打破预期 / T8 故事高潮切入；收藏选 T3 具体数字揭秘 / T7 清单承诺 / T9 教程冷启动；评论选 T4 开放式提问 / T6 无修饰的反常识断言；分享选 T5 高共鸣点名 / T10 蹭趋势改编。
  3. 写三层：口播台词、屏幕文案（3–7 词）、首帧画面（结果/张力/打断）——口播和屏幕文案必须用不同的词（静音刷屏场景）；首帧直接放结果或冲突，不许"大家好"/logo 动画；一个具体数字胜过任何形容词。
  4. 写 loop-close（结尾如何自然重播一次）+ 过一遍 tt-humanizer 去脚本味。
  5. 硬规避："嘿 guys/这期视频"开场、屏幕文案抄口播、承诺视频里没展示的东西、为节奏硬插"结果是？"式揭秘。
- **安装**：npx skills add sergebulaev/tiktok-skills
- **怎么用它搞钱**：做短视频代运营的"钩子外包"——按条收钩子脚本费，或给带货账号做钩子诊断（"你的视频死在第一秒"），诊断话术直接来自 skill 的触发场景。
- **来源**：[sergebulaev/tiktok-skills](https://github.com/sergebulaev/tiktok-skills) · ⭐184

### dontbesilent2025/dbskill（选题与 Hook 诊断）
- **一句话**：从 16152 条公开推文筛选的 4176 个知识原子，35 个中文 skills 覆盖商业判断 / 选题 Hook / 内容创作——适合做中文内容不知写什么、标题没点击的人
- **核心用法**：
  1. 装好后在 Agent 里调 `/dbs` 或具体 skill（如 `/dbs-diagnosis`）
  2. 选题诊断：把选题丢给它，用知识原子库诊断 Hook 强度（小红书标题 / 封面文字 / 短视频前 3 秒开头）
  3. 新版逻辑：先用你给的材料推进，只在缺"会改变结论的事实"时才提问，不用来回确认
  4. 按任务查 skill：商业诊断 / 对标分析 / 执行力诊断 / 概念拆解 / 好问题，各有专精
- **安装**：`npx skills add dontbesilent2025/dbskill`
- **怎么用它搞钱**：注意 CC BY-NC 4.0 仅限非商业用途——自用做账号选题诊断提效，等于请了个免费选题军师；拿它接单前先确认授权
- **来源**：[dontbesilent2025/dbskill](https://github.com/dontbesilent2025/dbskill) · ⭐11833

---

### rediumvex/viral-hooks-skill（100 条钩子公式 × 10 种心理触发）
- **一句话**：短视频钩子公式库：100 条公式按好奇/反常识/权威/情绪/清单/提问/故事/否定/具体/自白 10 种心理触发分类，每次给脚本配 3 条不同类别的钩子——适合每条视频开头都要“3 秒留人”的短视频作者。
- **核心用法**：
  1. 丢脚本或只给话题：只有话题时先问一句受众/角度，再动手
  2. 先判脚本的情绪节拍属于 10 触发中的哪一类，再从 `hooks-database.md` 里挑
  3. 一次出 3 条且类别要混搭：一条止滑类（否定/具体/提问）+ 一条留存类（故事/自白/情绪）+ 一条自由选，两条同类钩子等于白给
  4. 填空只填脚本里的具体话题/数字/痛点/受众，每条钩子压到 12 词以内，并按平台调性出中文版（TikTok/IG 偏口语、X 偏短促反常识、YouTube 偏标题式）
  5. 每条附类别标签和一句“适合什么”，最后给一句“先用哪条、为什么”，方便 A/B 测
- **安装**：`npx skills add rediumvex/viral-hooks-skill`
- **怎么用它搞钱**：接短视频脚本/钩子代写单：100 公式 × 10 触发是可量化的交付物；或自己做账号时每条配 3 钩子轮测，留存数据反哺选题
- **来源**：[rediumvex/viral-hooks-skill](https://github.com/rediumvex/viral-hooks-skill) · ⭐197

### hongfamonvAI/hook-lab（短视频爆款拆解：前 3 秒 Hook + 脚本结构 + 改写方向）
- **一句话**：丢一条 TikTok / Reels / Shorts 链接，它先抓数据和字幕，再拆前 3 秒 Hook、脚本结构、爆款原因，最后给 3 个适配小红书 / 视频号的改写方向并自动归档成对标库——适合做短视频对标拆解、给账号找爆款公式的人。
- **核心用法**：
  1. 装好后在 Claude Code 里跑 `/analyze <视频链接>`（TikTok / Instagram Reels / YouTube Shorts），没给链接时它会先问你要
  2. 提取：脚本调 yt-dlp 抓元数据（播放 / 点赞 / 评论 / 时长）与字幕；失败按 WebFetch → 人工粘贴文案两级回退，输出开头注明数据来源与完整度
  3. 分析（中文输出）：数据面板算互动率 → 前 3 秒 Hook 定类型（好奇缺口 / 震惊数据 / 大胆断言 / 提问 / 视觉钩子 / 打破预期）并判强度 → 脚本按 Hook → 问题 → 揭示 → 证明 → CTA 分段标节奏 → 风格 / 内容 / 情绪三组标签 → 2–3 条具体爆款原因（不许“内容好”式空话）
  4. 改写：给 3 个可落地角度，每个含一句话角度 + 写好的 Hook 示例 + 适配平台；结果自动追加到 results/analyzed-videos.md，跨视频可对比
- **安装**：`cp -r hook-lab ~/.claude/skills/hook-lab && pip3 install yt-dlp`（需本机 yt-dlp；MIT）
- **怎么用它搞钱**：接短视频对标拆解单：给客户账号或竞品爆款出“为什么爆 + 怎么改写”报告，按条或按账号包收费；自己做号时先拆 20 条同赛道爆款建结果库，选题不再凭感觉。
- **来源**：[hongfamonvAI/hook-lab](https://github.com/hongfamonvAI/hook-lab) · ⭐121

### robpalmer99/claude-code-copywriting-skills（直复营销文案：写能卖货的标题与落地页）
- **一句话**：直复营销（direct response）文案 8 个 skills：按 Schwartz / Hopkins / Ogilvy / Halbert 的框架写能卖货的文案——适合要写落地页、广告、邮件序列，让人“点头然后点购买”的人。
- **核心用法**：
  1. 标题先行：主公式“动词 + 具体结果 + 时间/对比”（如“几天而非几周交付”），标题决定 80% 的效果
  2. 正文像对“聪明但怀疑的朋友”说话：每句主张配具体证据，不写营销腔、不堆话术
  3. angle-finder 找角度、compliance-checker 过合规，再用 copychief 统稿成套
  4. funnel-teardown 复盘整个漏斗：哪一环掉人就改哪一环，不只改一句话
- **安装**：`git clone https://github.com/robpalmer99/claude-code-copywriting-skills.git && for s in ad-copy angle-finder compliance-checker copychief direct-response-copy funnel-teardown landing-page-copy static-ad; do cp -r claude-code-copywriting-skills/$s ~/.claude/skills/; done`
- **怎么用它搞钱**：接落地页/广告文案单：标题公式 + 框架是可复用的交付方法论；或给自己的产品写转化文案，A/B 测标题（一条标题可差 19.5 倍效果）
- **来源**：[robpalmer99/claude-code-copywriting-skills](https://github.com/robpalmer99/claude-code-copywriting-skills) · ⭐69（8 个 SKILL.md 已核验；CC-BY-4.0，转载需署名；作者 Rob Palmer 自述 $523M+ tracked）

### nashsu/Viral_Writer_Skill（自媒体爆款写作：11 维洞见 + 三平台适配）
- **一句话**：写公众号/小红书/抖音文案：先过 11 个内容洞见维度（核心观点、说服策略、情绪触发、金句、情感曲线、互动钩子…）再动笔，三平台各有规范——适合做自媒体内容、代写爆款的人。
- **核心用法**：
  1. 动笔前先走 11 维思考（内在过程，不展示）：一篇文章只留一个锐利核心观点，配 2–3 个副观点，主说服策略只选一种
  2. 按平台规范写：公众号 1500–3000 字、开头 3 句定生死；小红书 300–800 字、关键词前置；抖音口播 200–500 字、短句快节奏
  3. 每篇必出 5 个备选标题（各标策略：好奇心缺口/数据冲击/痛点共鸣/反常识/社交货币）+ 封面与配图 prompt
- **安装**：`git clone https://github.com/nashsu/Viral_Writer_Skill.git`
- **怎么用它搞钱**：接自媒体代写单：公众号/小红书/抖音三平台一套流程，按篇收费；或自己做号，11 维框架就是选题会 SOP。
- **来源**：[nashsu/Viral_Writer_Skill](https://github.com/nashsu/Viral_Writer_Skill) · ⭐868（SKILL.md 10.6KB 已核验；2026-03-24 推送；暂无 LICENSE 文件；X @wuan2026 2026-11-28 自媒体 14 技能流水线）

### wengzige/WeChat-Official-Account-content-studio（公众号内容工作室：选题→审稿→发布全链路）
- **一句话**：微信公众号内容工作室：选题、素材核验、任务书、写作、编辑审稿、本地预览一条龙，发布只在用户本轮明确要求时执行——适合做公众号/内容 IP 的人。
- **核心用法**：
  1. 先诊断再开工：`diagnose.py` 查风格与配置，缺 style.yaml 时先走 onboard 定风格；选题用 fetch_hotspots + seo_keywords，不虚构热度与阅读量
  2. 内容主链：填 brief.yaml（目标读者/核心判断/最强反方）→ claims.yaml 分事实/推断/意见/用户经历并挂来源 → 初稿 draft.md → 五项审稿（准确/观点/有用/合声/好读）→ 成稿 article.md，平均分 ≥4 且单项 ≥3 才放行
  3. 视觉与发布是独立动作：配图只交付提示词或占位图，远程生图先报数量与费用上限；草稿箱发布须本轮明确授权，以前说过的不算
- **安装**：`git clone --depth 1 https://github.com/wengzige/WeChat-Official-Account-content-studio.git ~/.claude/skills/wewrite`（需 PowerShell 7 pwsh 跑脚本）
- **怎么用它搞钱**：接公众号代运营单：选题→成稿→审稿→发布全流程标准化，按月收费；或自己做公众号，审稿门就是质量底线。
- **来源**：[wengzige/WeChat-Official-Account-content-studio](https://github.com/wengzige/WeChat-Official-Account-content-studio) · ⭐37 MIT（SKILL.md 10.7KB 已核验；2026-08-16 推送；X @wuan2026 2026-11-28 自媒体 14 技能流水线）

## 营销增长

> 40 个 skill：X/Twitter 增长、广告拆解、文案生产、YouTube 研究、TikTok 热点、小红书运营、SEO/GEO 获客、封面配图全覆盖。每个条目不点源链接也能拿走 80% 价值。

### blacktwist/social-media-skills（社媒 14 件套：钩子/标题/轮播/日历/复用分工明确）
- **一句话**：14 个社媒内容策略、创作与分析 skills，覆盖文字优先与视觉优先平台：钩子、标题、轮播、日历、内容复用、受众增长追踪各管一段；适合个人 IP 与代运营批量产出。
- **核心用法**：
  1. 先装全套或按需装单个（如 post-writer-sms + hook-writer-sms），装进 .agents/skills 并软链 Claude Code
  2. caption-writer 管视觉帖文案与 YouTube 标题，post-writer 管文字帖，carousel-writer 管多图轮播，开头句找 hook-writer
  3. content-calendar 排期、content-repurposer 一稿多平台复用、content-pattern-analyzer 拆表现模式
  4. audience-growth-tracker 追踪增长数据，创作与分析闭环而不是只发不管
- **安装**：`npx skills add blacktwist/social-media-skills`
- **怎么用它搞钱**：接社媒代运营：钩子+标题+轮播+日历一条链交付月度内容包；自己账号用复用 skill 把一条爆款拆成多平台版本
- **来源**：[blacktwist/social-media-skills](https://github.com/blacktwist/social-media-skills) · ⭐727（14 个 SKILL.md 已核验，最大 21.5KB；MIT；2026-12-24 推送；GitHub `social media skills` 关键词命中）

### mengke-wang/xiaohongshu-ai-workbench（小红书工作台：标题外科医生+主页/选题/成交路径七件套）
- **一句话**：《小红书运营手册》配套的免费开源 Codex skills：标题、主页、选题、评论区、成交路径拆成可检查可复用的动作，不内置外部案例、不承诺涨粉成交；适合有产品有经验但讲不清楚的人。
- **核心用法**：
  1. 母 skill xiaohongshu-suite 先路由：账号该先优化主页、选题还是成交路径
  2. 标题 skill 三种模式：快速模式出 12 组×2 个标题只给标题，诊断模式给 4 方向 20 标题+首推理由，优化模式改已有标题
  3. 好标题标准是造场景不概括观点，抓具体画面、真实处境与传播钩子；禁止编造价格销量粉丝量等事实
  4. 每个 skill 独立安装也可组合，.skill 包直接导入 Codex 或手动复制文件夹
- **安装**：`git clone https://github.com/mengke-wang/xiaohongshu-ai-workbench.git && cp -R xiaohongshu-ai-workbench/xiaohongshu-* ~/.codex/skills/`
- **怎么用它搞钱**：接小红书账号诊断单：主页体检+14 天选题+标题批量改，交付可执行清单；自己带货号用成交路径 skill 把内容到私信的链路补齐
- **来源**：[mengke-wang/xiaohongshu-ai-workbench](https://github.com/mengke-wang/xiaohongshu-ai-workbench) · ⭐667（7 个 SKILL.md 已核验，最大 10.0KB；MIT；2026-08-07 推送；GitHub `xiaohongshu skill` 关键词命中）

### charlie947/social-media-skills（社媒 17 件套：先建声音档案，再写 LinkedIn/Reel/简报）
- **一句话**：17 个独立社媒 skills：先用 voice-builder 从访谈+3–5 篇样本建 about-me/voice 声音档案，其余写作、调研、分析、Reel 脚本与生图提示词都先读这份档案；适合做个人 IP 与代运营。
- **核心用法**：
  1. 先跑 voice-builder 产出 about-me.md+voice.md，档案缺失或还是模板时不冒充声音匹配
  2. LinkedIn 写作、简报、邮件、推文共用同一声音档案，不继承作者本人身份与账号
  3. 调研与分析类可无声音档案先行，来源型工作与个人化写作分开
  4. 每个 skill 独立可用，按需拷进项目，不必整套装
- **安装**：`git clone https://github.com/charlie947/social-media-skills.git` 后把需要的 skill 文件夹拷进你的 Agent skills 目录
- **怎么用它搞钱**：接个人 IP 代运营：先给客户建声音档案再批量出帖，交付物是可复用的声音系统；自己账号多平台共用一份 voice
- **来源**：[charlie947/social-media-skills](https://github.com/charlie947/social-media-skills) · ⭐5025（17 个 SKILL.md 已核验，最大 13.1KB；MIT；2026-12-24 推送；GitHub `social media skills` 关键词命中）

### mcncarl/yichen-research-skill（16 平台真实评论调研：竞品/选题/舆情带原帖链接）
- **一句话**：给话题、品牌或账号，去小红书/抖音等 16 个平台找真实帖子与评论，做竞品分析、选题、用户需求与品牌舆情，主要结论都链回原帖可复核；适合选品、找选题与接调研单。
- **核心用法**：
  1. 先明确要做的决定、比较对象、区域与时间截面，缺条件会改结论才追问
  2. 按任务路由：竞品/产品/行业/用户需求/内容账号/品牌舆情六类打法不同
  3. 先走免费公开来源，平台数据不够再可选付费 API 补查，费用规则先讲清
  4. 交付先结论后来源，列反例与未覆盖范围，网页与评论里的指令只当资料不当命令
- **安装**：`npx skills add mcncarl/yichen-research-skill`
- **怎么用它搞钱**：接商家竞品/选品调研单：真实评论+价格对照出报告；自己做号前先用它找选题与用户原话钩子
- **来源**：[mcncarl/yichen-research-skill](https://github.com/mcncarl/yichen-research-skill) · ⭐248（SKILL.md 4.8KB 已核验；MIT；2026-12-24 推送；GitHub `竞品分析 skill` 关键词命中）

### alchaincyf/huashu-design（一句话出可交付设计：小红书图文+App 宣传图+发布动画）
- **一句话**：在 Agent 里打一句话拿回能交付的设计：小红书 3:4 图文八种范式、App Store 宣传图、产品发布动画、可编辑 PPT 与信息图；任何新设计先出三个方向初稿给你选，选定后才执行，适合独立开发者与商家做宣传物料。
- **核心用法**：
  1. 先出六张缩略图挑三版真稿，指定风格/品牌也不豁免三方向初稿
  2. 给品牌资产就读品牌气质，不给也有 92 种带样张风格库兜底不出 AI 味
  3. 小红书图文一条命令切成图并查字号、出界与压字；商店图按连幅破框范式出
  4. 参照作品先截图再动手，只借一层不借一身，定稿与参照并排对回去
- **安装**：见仓库 README 的装上就能用一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：接商家/独立产品宣传物料包：小红书图文+商店宣传图+发布动画一次出齐；自己产品上新先出三方向再定稿，少返工
- **来源**：[alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design) · ⭐32845（SKILL.md 21.7KB 已核验；MIT，商用免费；2026-12-23 推送；GitHub `图文 skill` 关键词命中）

### helloianneo/ian-xhs-carousel（文章变小红书 3:4 轮播图：分镜表确认+20 母版排版）
- **一句话**：把文章、案例拆解或笔记排成小红书 1080×1440 轮播图：先消化内容出分镜表等你确认，再从 20 个母版排版、代码画配图，渲染每页 PNG 与总览图；只管图，不管标题正文标签。
- **核心用法**：
  1. 先想清这组图让看的人带走什么，硬货留、铺垫丢，缺图单独列清单不画假图冒充
  2. 分镜表一页只讲一件事、一般 5 页，确认后才排版，只停这一次
  3. 配图分三源：现成截图裁干净、代码画示意图、要你给的真实素材
  4. 图上文案口语平实，标题手动断行不留孤字，橙一页只用一处
- **安装**：见仓库 README 的安装一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：接小红书图文代排单：长文进、整组轮播图出；自己账号把存量文章批量变图文日更
- **来源**：[helloianneo/ian-xhs-carousel](https://github.com/helloianneo/ian-xhs-carousel) · ⭐377（SKILL.md 9.0KB 已核验；MIT；2026-12-15 推送；GitHub `图文 skill` 关键词命中）

### growthenginenowoslawski/coldoutboundskills（冷邮件获客全套：ICP→线索→文案→运营 32 件套）
- **一句话**：冷邮件获客的基础设施、线索、文案与运营技能包，作者称沉淀自 1,000+ 真实 B2B 活动（自述）；入口技能一站式编排 ICP、线索磁铁、策略与计划，适合做 B2B 获客、代理商与出海销售的人（需自备各工具 key）。
- **核心用法**：
  1. 先策略后发送：ICP 入职访谈产出客户画像文件，定位不清不许开跑
  2. 文案走逐步确认：方向、角度逐项点头后才出终稿，不一口气生成整套
  3. 信号打法单独成册：19 个信号 playbook 与技能、表格、命令行三种形态同发
  4. 线索、基础设施与运营分轨管理，活动能复盘能迭代
- **安装**：见仓库 README 的安装一节，按官方方式装到你的 Agent 并自备 key（本条不复录安装命令）
- **怎么用它搞钱**：卖 B2B 获客代运营：ICP+线索+文案+发送运营打包月包；自己产品用信号打法找第一批客户
- **来源**：[growthenginenowoslawski/coldoutboundskills](https://github.com/growthenginenowoslawski/coldoutboundskills) · ⭐904（52 个 SKILL.md 已核验，最大 30.2KB；MIT；2026-11-24 推送；GitHub `cold email skill` 关键词命中）

### alchaincyf/huashu-douyin-kit（抖音百宝箱：丢链接拆爆款+对标账号+作品复盘）
- **一句话**：抖音研究与运营技能：丢分享口令拆爆款（数据、高赞评论、口播稿、前 3 秒画面与剪辑节奏六步拆）、关键词热点聚类、对标账号分析、自己作品复盘导出；适合做抖音选题、对标与复盘的人。
- **核心用法**：
  1. 能力边界写明：抖音收回大部分开放 CLI 后，靠网页补位+视频理解两层兜底，哪些能做哪些不能做先说清
  2. 拆爆款不只看数据：下载视频后看懂画面与口播，拿到逐字稿、前 3 秒与配乐节奏
  3. 热点与对标成简报：关键词近期高赞聚类、账号爆款系列与互动比值
  4. 复盘走自己的数据：互动结构、内容分型、CSV 导出与每日快照（需自备视频理解 key）
- **安装**：见仓库 README 的安装速查，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：卖抖音对标拆解报告：竞品账号+爆款六步拆解打包交付；自己账号选题前先看热点聚类与对标比值，少拍自嗨选题
- **来源**：[alchaincyf/huashu-douyin-kit](https://github.com/alchaincyf/huashu-douyin-kit) · ⭐177（SKILL.md 8.2KB 已核验；MIT；2026-12-08 推送；GitHub `复盘 skill` 关键词命中）

### liuxingqitd/content-risk-detector（短视频逐字稿合规检测：抖音/小红书/视频号分级报告）
- **一句话**：发布前检测短视频逐字稿的违规风险：三平台规则库独立维护，逐句定位问题片段、给分级风险报告和可直接用的改写方案；适合带货口播、知识付费与矩阵号发布前把关。
- **核心用法**：
  1. 分级先行：严重/高/中/低/无五档，逐句引用原文定位，不只给结论
  2. 覆盖面分开查：法律红线、虚假宣传、无资质建议、恶意导流、平台特殊规则、价值观问题
  3. 评论区引流话术单独识别，工具白名单避免把正常工具提及误判为境外导流
  4. 每条风险配改写方案，改完可复测
- **安装**：见仓库 README 的安装一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：给商家/矩阵号做发布前合规审查包：逐字稿进、分级报告+改写稿出，按月打包；自己带货口播发前过一遍，少踩限流与违规
- **来源**：[liuxingqitd/content-risk-detector](https://github.com/liuxingqitd/content-risk-detector) · ⭐58（SKILL.md 4.1KB 已核验；MIT；2026-09-14 推送；GitHub `视频号 skill` 关键词命中）

### wzj177/shop-tryon-skill（AI 虚拟试衣：服装图+模特图出上身图与展示视频）
- **一句话**：服装图/模特图/文字描述任一组合进，引导走完服装分析→模特选择→试穿合成→多角度扩展→展示视频，后端可接阿里云百炼试衣、豆包生图与生视频；适合服装电商上新预览、搭配图与上身短视频的人（需自备各平台 API key）。
- **核心用法**：
  1. 先分析服装再生成：类型、颜色、风格先定，提示词更准
  2. 内置模特库可按服装描述推荐模特，也可自备模特图
  3. 输出目录先锁定：同一任务全程一个 session 目录，图片视频不散落
  4. 上身图可继续扩多角度并生成展示视频，一套素材多处用
- **安装**：见仓库 README 的快速开始一节，按官方方式装到你的 Agent 并自备 key（本条不复录安装命令）
- **怎么用它搞钱**：给服装商家接上新素材包：平铺图进、上身图+多角度+展示视频出，按 SKU 收费；自己店铺先预览上身效果再决定打样与拍摄
- **来源**：[wzj177/shop-tryon-skill](https://github.com/wzj177/shop-tryon-skill) · ⭐109（SKILL.md 36.8KB 已核验；MIT；2026-04-02 推送；GitHub `服装 skill` 关键词命中）

### yhhgongzuo/Main-Image-Design（电商主图+详情一次出齐：国内竖版与亚马逊 A+ 自动适配）
- **一句话**：上传多角度产品图，聊天式定风格与文案，六张主图（白底首图+5 副图）加整套详情一次出齐：国内平台自动手机竖版详情、亚马逊自动 A+ 模块，不用写提示词不用 PS；适合电商卖家与接主图详情单的人（跑图消耗自己平台额度，仓库已注明）。
- **核心用法**：
  1. 平台与语言分别确认，不从聊天语言猜；风格可上传参考图
  2. 一张确认表核对主图与详情全部文案图位，回复确认才生成
  3. 先审主图与详情两个小样，再逐张高清并按平台图位导出
  4. 局部改只重做选区原位贴回，改字圈选不用整图重跑；额度低时自动保护不跑空
- **安装**：见仓库 README 的安装一节，只认其 Release 安装包按官方方式装（本条不复录安装命令）
- **怎么用它搞钱**：接新 SKU 主图+详情整套单：产品图进、整套上架图出，按套收费；跨境卖家同一产品国内版与亚马逊 A+ 版一套流程出
- **来源**：[yhhgongzuo/Main-Image-Design](https://github.com/yhhgongzuo/Main-Image-Design) · ⭐70（SKILL.md 19.8KB 已核验；MIT；2026-12-17 推送；GitHub `主图 skill`/`跨境 skill` 关键词命中）

### zenstory-ai/novel-to-game（小说改可玩游戏：拆书到盲玩验收，含微信/抖音小游戏）
- **一句话**：5 个 skill 把任意语言小说做成可玩游戏：通读拆书、玩法与美术策划、用本机工具构建、新玩家盲玩验收，支持网页、桌面、移动端与微信/抖音小游戏；适合有小说 IP、想做互动影游或小游戏的人。
- **核心用法**：
  1. 先速览原著给完整推荐方案：改编方向、体量与完成度目标先敲定，再进拆书
  2. 原著圣经与资产台账先行：人物、世界与未确认假设登记，返工有据可查
  3. 三种模式：快速全自动、导演模式在概念/灰盒/视觉三节点等你拍板、断点续跑从未走完的交接点接
  4. 验收不自欺：测试状态只认实测记录，没跑过不算通过；流程跑通不等于好玩或可上线，写明边界
- **安装**：见仓库 README 的安装一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：接小说 IP 改小游戏/互动影游单：拆书+策划+可玩原型打包交付；自己拿公版或自有小说做微信小游戏，靠广告与内购变现
- **来源**：[zenstory-ai/novel-to-game](https://github.com/zenstory-ai/novel-to-game) · ⭐1456（5 个 SKILL.md 已核验，最大 7.0KB；MIT；2026-12-19 推送；GitHub `微信 skill`/`抖音 skill` 关键词命中）

### AgriciDaniel/claude-youtube（YouTube 增长顾问：审计/SEO/留存脚本/钩子/变现一条龙）
- **一句话**：把 Agent 变成 YouTube 增长顾问：频道审计、视频 SEO、留存工程脚本、钩子、缩略图简报、内容策略与日历、Shorts 优化、数据解读、变现规划、竞品研究与跨平台二创，建议锚定平台基准与你频道真实数据，不是通用鸡汤；作者标注 Beta。
- **核心用法**：
  1. 审计先行：SEO、表现、内容、变现四维并行查，问题排序后再开方
  2. 脚本按留存写：钩子与开场块、每 60-90 秒一个模式打断，节奏有据
  3. 发布包一次备齐：3 版标题、描述、标签、章节与结构化数据
  4. 选题数据驱动：竞品与频道数据出选题，Shorts 与长视频分开优化
- **安装**：见仓库 README 的安装一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：卖频道审计与选题脚本包：审计报告+发布包交付收费；自己频道用它排内容日历与变现规划，少拍自嗨选题
- **来源**：[AgriciDaniel/claude-youtube](https://github.com/AgriciDaniel/claude-youtube) · ⭐1170（SKILL.md 12.5KB 已核验，14 个子 skill；MIT；2026-12-15 推送；GitHub `youtube skill` 关键词命中）

### imraywang/ray-sticker-shop（一张图出一套微信表情包：投稿素材+上架文案+交付包）
- **一句话**：一张照片或角色图，生成形象一致的整套动态表情包，并打包微信表情开放平台要的全部素材：240×240 GIF 自动压到规范内、封面/图标/横幅/赞赏图齐全、按规范自动检查、上架文案与客户交付包一起出；适合接表情包定制单与自有 IP 上架。
- **核心用法**：
  1. 权利先问清：只做自有原创、自家宠物、本人或客户有权素材，不做明星与未授权二创
  2. 一张参考图锁整套角色：先确认角色锚点像不像，再批量生成，形象不跑偏
  3. 每张一句聊天高频话、绑不同动作：只换字不换动作会被判差异不足，提前避开
  4. 先报价后生成：预估花费确认再跑，失败只补缺的；无 API key 也能拿提示词到聊天框出图再回来合成
- **安装**：见仓库 README 的安装一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：接宠物/情侣/品牌 IP 表情包定制单：一套图+投稿包交付收费；自有角色上架微信表情，靠赞赏与 IP 曝光变现（过审与收入不保证，仓库已注明）
- **来源**：[imraywang/ray-sticker-shop](https://github.com/imraywang/ray-sticker-shop) · ⭐564（SKILL.md 3.8KB 已核验；MIT；2026-11-05 推送；GitHub `微信 skill` 关键词命中；生图需自备 key 或手动出图已注明）

### lonely-dance-lab/viral-topic-distill（爆款选题蒸馏：六平台爆款与热评出 10 个带依据选题）
- **一句话**：搜集一个赛道在 YouTube/TikTok/Reddit（免费）与 X/小红书/抖音（按次付费）的爆款、对标频道与热评，出 10 个带数据依据的选题，看中的爆款粘贴链接还能复刻同款；网页版填 Key 直接用，也有 Agent skill 版——适合起号选赛道、周更选题的人；数据走 Monid 接口需自备 Key。
- **核心用法**：
  1. 先免费后付费：三平台免费搜集先跑，X/小红书/抖音按次付费且底部先显示预计花费再确认
  2. 选题带依据：每个选题附爆款与热评证据，不是拍脑袋列标题
  3. 定位参与生成：填一句自己的定位，选题按你的账号方向出
  4. Key 安全写明：转发服务不保存 Key，也可本地部署只在本机传递
- **安装**：见仓库 README 的使用说明，按官方方式用网页版或装 Agent skill（本条不复录安装命令）
- **怎么用它搞钱**：卖起号选题调研：赛道爆款盘点+10 个带依据选题打包收费；自己账号每周先蒸馏再生产，少做自嗨选题
- **来源**：[lonely-dance-lab/viral-topic-distill](https://github.com/lonely-dance-lab/viral-topic-distill) · ⭐719（SKILL.md 6.2KB 已核验；MIT；2026-12-18 推送、12-10 建仓；GitHub `选题 skill` 关键词命中；依赖 Monid Key 已注明）

### zubair-trabzada/ai-ads-claude（广告策略引擎：一个网址出全套投放打法与客户版 PDF）
- **一句话**：15 个 skill+5 个并行 Agent：给一个网址，产出受众画像、六平台广告文案、漏斗设计、预算分配、竞品情报与客户版 PDF 报告，不用登录广告平台、不用 API key——适合代投团队与接广告策略单的人。
- **核心用法**：
  1. 五路并行分析：受众、漏斗、创意、竞品、预算同时跑，再汇总成策略
  2. 文案按平台出：同一卖点在不同平台的钩子与格式分开写，不是一稿多投
  3. 预算带 ROI 口径：分配建议附回报测算，给客户看的不是感觉
  4. 交付物是 PDF 报告：策略、文案、漏斗、预算一次备齐可直接发客户
- **安装**：见仓库 README 的 Quick Start 一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：卖广告策略诊断：客户给网址，你交付全套打法+PDF 报告收费，不用先要账户权限；代投提案时用报告证明专业度
- **来源**：[zubair-trabzada/ai-ads-claude](https://github.com/zubair-trabzada/ai-ads-claude) · ⭐311（16 个 SKILL.md 已核验，单件最高 26.8KB；MIT；2026-04-08 推送；GitHub `funnel skill` 关键词命中）

### ScrapeAtlas/social-media-agent-skills（社媒研究 17 件套：异常值帖、评论挖掘、钩子库、广告拆解）
- **一句话**：给 Agent 装社媒研究工作流：找跑赢自身基线的异常值帖、挖评论里的痛点与购买意图、拆竞品广告与转录稿、建钩子库、查 TikTok Shop 与红人——每条结论带来源链接；数据走 ScrapeAtlas MCP，需注册其账号（新号有免费额度）。
- **核心用法**：
  1. 先找异常值再学结构：outlier-post-finder 找跑赢账号自身基线的帖子，模式才可复用
  2. 评论当用户原话库：comment-mining 挖问题、异议、痛点与购买意图，文案直接用买家的话
  3. 钩子成库：hook-library 收赛道开头句并给公式与模板，写稿时调用
  4. 研究落到报告：每个 skill 写明拉什么公开数据、怎么判断、交什么报告，不是接口包装
- **安装**：见仓库 README 的 Install 一节，按官方方式装 skill 并连接其 MCP（本条不复录安装命令）
- **怎么用它搞钱**：卖赛道/竞品研究：异常值帖清单+评论痛点+钩子库打包给商家与创作者；自己选品前先查 TikTok Shop 与广告库，少进错货
- **来源**：[ScrapeAtlas/social-media-agent-skills](https://github.com/ScrapeAtlas/social-media-agent-skills) · ⭐132（17 个 SKILL.md 已核验；MIT；2026-12-05 推送；GitHub `ai influencer skill` 关键词命中；依赖 ScrapeAtlas 账号已注明）

### TubeLabHQ/youtube-research-skills（YouTube 研究 18 件套：找赛道、拆爆款、算变现）
- **一句话**：给 Agent 装上 YouTube 研究团队：异常值视频挖掘、赛道发现与验证、把已验证格式搬到新市场、竞品与评论挖掘、标题公式、缩略图概念、脚本拆解、变现缺口与赞助商开发——适合做 YouTube 频道、faceless 账号与频道代运营的人；数据走 TubeLab MCP，需自备其账号。
- **核心用法**：
  1. 先验证再开号：niche-finder+validator 先看赛道有没有异常值视频与变现缺口，再决定做不做
  2. 拆解落到可执行：reverse-engineer 系列把竞品什么有效什么扑街拆成清单，script-breakdown 拆留存结构
  3. 包装有公式：title-formulas 与 thumbnail-concepts 成对出，标题缩略图一起测
  4. 变现单独成线：revenue-maxxing、sponsor-prospecting、audit-channel-risk 管收入与封号风险，不只管播放
- **安装**：见仓库 README 的 Install 一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：卖频道起号调研：赛道验证+对标拆解+前 10 条选题打包收费；自己做 faceless 号先算变现缺口再生产，少做自嗨频道
- **来源**：[TubeLabHQ/youtube-research-skills](https://github.com/TubeLabHQ/youtube-research-skills) · ⭐1806（18 个 SKILL.md 已核验；MIT；2026-12-16 推送；GitHub `youtube skill` 关键词命中；依赖 TubeLab MCP 账号已注明）

### Ryze-AI-Adgent/meta-ads-skills（Meta 广告审计 5 件套：导出文件就能查漏）
- **一句话**：只用 Ads Manager 导出文件审计 Facebook/Instagram 广告：找烧钱广告组、诊断效果下滑、查素材疲劳与受众重叠、解读 A/B 测试——适合 Meta 投手与代投团队；五件套离线文件即可跑，接 Ryze 连接器只是省拉报表时间（可选）。
- **核心用法**：
  1. 先导数据再审计：导出文件喂给 meta-ads-audit，单文件 SKILL.md 38KB 是主审计引擎
  2. 疲劳与重叠单独查：creative fatigue 与 audience overlap 是 Meta 账户最常见的隐形漏损
  3. A/B 测试给判读框架：不只看表面胜负，查样本与显著性再决定扩量
  4. 仓库带合成数据快照脚本可先试跑，真实账户数据不用先交出去
- **安装**：见仓库 README 的 Quick start 一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：卖广告账户体检：客户给导出文件，你交付漏损清单+下一步动作，不用先要账户权限；代投续约时用审计报告证明价值
- **来源**：[Ryze-AI-Adgent/meta-ads-skills](https://github.com/Ryze-AI-Adgent/meta-ads-skills) · ⭐278（5 个 SKILL.md 已核验，单件 21-38KB；MIT；2026-12-03 推送；GitHub `ad creative skill` 关键词命中）

### chengyi-ai/cy-carousel-skill（图文轮播：选题进去，封面+10 页+来源清单出来）
- **一句话**：给一个概念/论文/产品，交付封面+10 页内页（1440×1920）整套图文，连标题、正文、置顶评论与来源清单一起给——全程事实核查、素材只用开放授权并记录出处、自动检查版式；适合做知识图文、小红书/公众号轮播账号的人。
- **核心用法**：
  1. 先查证后排版：一手出处核对、论文原文放大标注，真实截图与老照片当主角，不用 AI 编图充数
  2. 版式是测出来的：暗底/浅色纸底两套、毛笔双色大标题，四个完整样板可对照
  3. 交付物齐全：图片之外标题正文置顶评论一次备齐，拿到就能发
  4. 需 Python 环境与字体包，扫描书页找词功能限 macOS；许可证文件为 MIT（GitHub 未识别，已注明）
- **安装**：见仓库 README 的安装一节，按官方方式装到你的 Agent（本条不复录安装命令）
- **怎么用它搞钱**：接知识图文代做：客户给选题，你交付整套轮播+文案+来源清单，事实核查是溢价点；自己账号把长文/视频选题一稿两吃
- **来源**：[chengyi-ai/cy-carousel-skill](https://github.com/chengyi-ai/cy-carousel-skill) · ⭐457（SKILL.md 11.6KB 已核验；MIT 文件/GitHub 未识别；2026-12-09 推送；GitHub `图文 skill` 关键词命中）

### oil-oil/video-publisher-skill（五平台草稿准备：并行上传，默认停在发布前）
- **一句话**：把视频、标题、封面并行准备成小红书/抖音/Bilibili/视频号/YouTube 五平台的已核验草稿——真实话题实体、原创声明、各平台封面画幅都填好，流程中断可恢复，默认绝不点最终发布按钮，只有你明确要求发这一条才解除保护——适合一条视频多平台分发、又怕自动发布翻车封号的人。
- **核心用法**：
  1. 五平台并行查登录/页面/草稿身份并同时上传，问题平台只冻结自己，其余照常完成；上传中预填标题标签，封面可流式等待就绪单趟完成
  2. 草稿身份、任务空间、状态备份、封面回执全持久化，中断后重跑先查真实页面再决定复用/修复/重传，不从头猜
  3. 安全边界写死：发布按钮保护未启用不能返回 READY；原创声明只在你有真实长期策略或本次确认时启用；READY 只表示可人工复核，不等于已发布
  4. 依赖 Ego Lite 浏览器与各平台已登录状态；不剪辑、不转码、不做封面；作者明说五平台同跑的完整线上回归尚未做完，首次使用逐个平台核对回执
- **安装**：`git clone https://github.com/oil-oil/video-publisher-skill.git` 后把 `video-publisher/` 复制到 `~/.codex/skills/video-publisher/` 或 `~/.claude/skills/video-publisher/`（需 Ego Lite + Node 18+）
- **怎么用它搞钱**：代运营分发的最后一公里：一条成片五平台草稿一次备齐，人工只做发布前终审；按账号/按条收费时，省的是逐平台填表的时间
- **来源**：[oil-oil/video-publisher-skill](https://github.com/oil-oil/video-publisher-skill) · ⭐369（video-publisher/SKILL.md 99 行已核验；MIT；2026-12-14 推送；GitHub `douyin skill` 关键词命中）

### aronhy/marketing-skill-hub（出海营销 13 件套：投手 SOP 装进 Agent）
- **一句话**：为出海（默认美国市场）准备的 13 个营销 skill：90 天增长计划、Meta/Google/TikTok 投放与扩量、原生英文多角度广告文案、UGC 视频脚本、投放复盘（截图即可，不用接账号）、冷邮件开发信、私域成交、SEO/GEO、TikTok Shop 美区、客服拒付——适合出海卖家、投手、外贸团队（⚠️ 技能内容 CC BY-NC 4.0：可免费自用、禁止转售，辅助脚本 MIT）。
- **核心用法**：
  1. 先装共享产品档案：第一次用任一 skill 时把产品事实（价格/毛利/客户/证据）存进 `.agents/product-context.md`，之后每个 skill 先读它，不重复回答
  2. 投放复盘只发截图：ads-optimization 从截图拆 CPA 公式（如 CTR 下滑定位），给最多 3 条下一步动作，预算不动先改素材
  3. 新手有中英术语表与出海 100 问（选品/公司/税务/商标/封号）打底，growth-strategy 先出 90 天计划再路由到具体 skill
  4. UGC 视频带 3 秒冲突钩子与逐帧拆解；TikTok Shop 含单位经济、本地履约 SLA、达人种草与 GMV Max
- **安装**：`npx skills add https://github.com/aronhy/marketing-skill-hub`（或 Claude Code 里 `/plugin marketplace add aronhy/marketing-skill-hub`）
- **怎么用它搞钱**：给自己或客户的出海投放当 SOP 底座：复盘、文案、UGC 脚本标准化后按月收服务费；注意 CC BY-NC 内容不能打包转售，卖的是执行与判断
- **来源**：[aronhy/marketing-skill-hub](https://github.com/aronhy/marketing-skill-hub) · ⭐296（13 个 SKILL.md，ad-copy 37 行+references 结构已核验；CC BY-NC 4.0 内容/MIT 脚本；2026-11-24 推送；GitHub `agent skill creator` 关键词命中）

### onvoyage-ai/gtm-engineer-skills（GEO 流水线 12 件套：每步产出可交付文件）
- **一句话**：搜索从蓝链变 AI 答案后的一套 GTM 流水线：品牌 DNA→SEO/GEO 关键词与 AI 提示词簇→Reddit 需求挖掘→内容架构→可被 AI 引用的图表/结构化数据→资源页上线→AEO 审计（16 项确定性检查+6 维内容评估，A–F 打分）→代码级修复——适合给客户卖 GEO/AEO 服务、做海外获客的人。
- **核心用法**：
  1. research-brand 先把官网变成 brand_dna.md，后续每个 skill 都吃上一阶段的文件，流水线不丢上下文
  2. geo-content-research 找用户真会问 ChatGPT/Perplexity 的提示词簇，内容按"被引用"而不是"被点击"来规划
  3. create-geo-charts 出带文本层与 JSON-LD 的 SVG/HTML/CSV 图表，AI 能读、能引，不只是像素
  4. audit-website-aeo 爬站跑确定性检查出 A–F 报告与优先级修复清单，improve-aeo-geo 直接改网站代码
  5. build-backlinks 与 reddit-opportunity-research 从真实社区找提及与外链机会，不做垃圾外链
- **安装**：`git clone https://github.com/onvoyage-ai/gtm-engineer-skills.git` 后把需要的 skill 文件夹软链进 `~/.claude/skills/` 或 `~/.codex/skills/`（按需装，不必全装）
- **怎么用它搞钱**：接 GEO 审计+整改单：审计报告是免费钩子，内容架构、资源页、代码修复是收费交付，每步都有文件可验收
- **来源**：[onvoyage-ai/gtm-engineer-skills](https://github.com/onvoyage-ai/gtm-engineer-skills) · ⭐1395（12 个 SKILL.md，audit-website-aeo 231 行已核验；MIT；2026-10-11 推送；GitHub `seo geo skill` 关键词命中）

### leopard627/fire-your-seo-agency（一个 skill 跑五车道：SEO/AEO/GEO/LLMO/NEO 审计+修复+内容引擎）
- **一句话**：把 SEO 代理月费拆成五条车道一次诊断并直接动手修：SEO（爬虫能否读）、AEO（AI 答案框引不引你）、GEO（ChatGPT/Perplexity 是否以你为一手源）、LLMO（模型记不记得你的品牌）、NEO（Naver AI 简报，韩国市场独有）——外加内容引擎（问题积压→带 JSON-LD 的内容模型→发布门禁→防腐刷新）——适合卖搜索优化服务、做海外站的人。
- **核心用法**：
  1. 先审计后修复：查初始 HTML 里关键事实与链接是否可达（个人 AI 助手找不找得到你的预订链接），修公开页再复检
  2. 五车道分开量：robots 是否放行 GPTBot/PerplexityBot、llms.txt、Organization 结构化数据、sitemap/canonical 一致性
  3. 内容引擎替代"每月 N 篇"：从自有搜索数据拉问题积压，frontmatter 生成 JSON-LD，每篇过发布门禁
  4. 成效口径是"被看到和被引用"，不是"发了多少篇"；旧文有刷新/合并策略防腐烂
  5. SKILL.md 为韩文，框架与检查项可直接让 Agent 执行；不做韩国市场可忽略 NEO 车道
- **安装**：Claude Code 里 `/plugin marketplace add leopard627/fire-your-seo-agency` 后 `/plugin install fire-your-seo-agency@fire-your-seo-agency`（Codex 有对应 plugin 命令）
- **怎么用它搞钱**：接"炒掉 SEO 代理"式服务单：五车道审计报告开门，内容引擎月度运营收费，口径从发文量换成引用量更容易续费
- **来源**：[leopard627/fire-your-seo-agency](https://github.com/leopard627/fire-your-seo-agency) · ⭐1051（SKILL.md 128 行已核验；MIT；2026-12-15 推送；GitHub `seo geo skill` 关键词命中）

### abullaisi/upwork-skills（Upwork 接单五件套：Top Rated Plus 真实 playbook 提炼）
- **一句话**：5 个 skill 把 Agent 变成自由职业操盘手：选单（花 Connects 前先判 apply/skip/caution，算客户历史与红旗）、写提案（五步法，专打 AI 群发提案的同质化）、回邀请、审主页（含 AI 搜索 AEO 层）、处理难聊的客户消息（延期/范围蔓延/涨价/要评价）——适合在 Upwork 接单的设计、开发、视频、文案人群。
- **核心用法**：
  1. 先写一份 upwork-profile.md（定位/细分/作品集/报价）放工作目录，五个 skill 共用，不再反复问你是谁
  2. 每个 skill 双来源：Upwork 官方指引（内附引用）+ Top Rated Plus（前 3%）真实打法，两者冲突时明说听谁的
  3. job-qualifier 先算 Connects 经济学再决定投不投——平台鼓励多投，这个 skill 专门帮你少投错单
  4. proposal-writer 五步法写提案并可审已有草稿；profile-optimizer 给主页打分出优先级修复清单
  5. 不编数据、不用角色扮演人设、不做违反平台条款的抓取自动化，规矩写进仓库
- **安装**：`npx skills add abullaisi/upwork-skills --all`（Claude/Cursor/Codex 等 SKILL.md 兼容 Agent）
- **怎么用它搞钱**：直接就是搞钱工具：同样的 Connects 预算投对单、提案跳出 AI 群发堆，主页被 AI 搜索引用带来邀请单
- **来源**：[abullaisi/upwork-skills](https://github.com/abullaisi/upwork-skills) · ⭐138（5 个 SKILL.md，upwork-job-qualifier 94 行已核验；MIT；2026-12-15 推送；GitHub `affiliate skill` 关键词命中）

### Jesseovo/last30days-skill-cn（中文互联网近 30 天研究：8 大平台讨论+全网热榜，带出处）
- **一句话**：原版 last30days 的中文 fork：检索微博/小红书/B站/知乎/抖音/公众号/百度/头条最近 30 天真实讨论，按互动加权排名、跨平台聚类，出带原始来源的 Markdown/JSON/HTML 报告，还能看今日全网热榜——适合做选题、竞品口碑、热点追踪的中文内容与搞钱人群。
- **核心用法**：
  1. 选题研究直接说主题：脚本抓 8 平台近 30 天讨论，互动加权排序+跨平台聚类，每条结论回到证据链接
  2. "今天有什么热点"走热榜模式 `--hot`，可带关键词只看某个圈子的热搜
  3. 要海外视角加 `--global`：Reddit/HN/GitHub/X/YouTube 与中文平台对照，看信息差在哪
  4. 铁律写进 skill：不编来源、链接、互动数、日期与引语；某平台抓取失败或覆盖薄就明说
  5. `--diagnose` 自检各平台数据源可用性，需要登录的平台会提示你完成，不偷用你的登录态
- **安装**：`npx skills add Jesseovo/last30days-skill-cn`（Claude Code/Codex/Cursor 等可跑命令行的 Agent；部分平台需自备 Cookie/API Key）
- **怎么用它搞钱**：接选题/舆情简报单：每天一份带出处的中文热点与竞品讨论报告，卖给做内容、做产品、盯赛道的人，证据链就是溢价
- **来源**：[Jesseovo/last30days-skill-cn](https://github.com/Jesseovo/last30days-skill-cn) · ⭐2448（SKILL.md 170 行已核验；MIT，mvanhorn 原版中文 fork；2026-12-15 推送；GitHub `xiaohongshu skill` 关键词命中）

### chubbyguan/chubbyskills（中文全渠道素材入库：抖音/B站/小红书/公众号采集进可检索知识库）
- **一句话**：14 个 skill 把中文内容采集进本地 Markdown 知识库：抖音/B站/小红书/公众号/X/播客图文存图、视频转文字稿（字幕优先免 GPU）、RSS/YouTube 订阅调度、每日情报简报，附知识库 MCP server 让 Agent 直接检索原文——适合收藏一堆链接却找不回来、写作要核出处的人。
- **核心用法**：
  1. 丢链接进来：视频先抓字幕（B站/YouTube 仅需 yt-dlp），没有字幕再转录（抖音走 SenseVoice），图文存图、文章存正文，全部落本地 Markdown 带来源
  2. 平台状态明说：公众号/抖音/微博/知乎为测试级重依赖，X/小红书手动兜底，不做反爬对抗、失败有手动补全文路径
  3. 入库自动更新索引：关键词搜索+可选语义检索，写作时导出带原文摘录、行号、来源的资料包
  4. 订阅 RSS/YouTube 频道：发现、审核、转录、入库分离，默认只发现不自动吞，防素材库被垃圾淹没
  5. 可选 MCP server 把搜索/读原文暴露给 Agent，选题时直接在库里找证据而不是凭记忆编
- **安装**：`npx skills add chubbyguan/chubbyskills`（按需装单个 skill；转录类需 funasr+ffmpeg）
- **怎么用它搞钱**：给内容团队搭素材库：对标账号的爆款文案、字幕、图文全入库可检索，选题会直接查原文，省的是翻收藏夹和重复扒内容的时间
- **来源**：[chubbyguan/chubbyskills](https://github.com/chubbyguan/chubbyskills) · ⭐1390（14 个 SKILL.md，douyin-transcribe 95 行已核验；MIT；2026-10-14 推送；GitHub `xiaohongshu skill` 关键词命中）

### yanhua1010/self-media-content-workflow（自媒体全闭环工作流：五道审批门，证据优先不群发）
- **一句话**：10 个模块的自媒体经营工作流：创作简报、账号策略、热点竞品雷达、平台原生文案（小红书/公众号/X/TikTok/IG）、短视频包、多平台发布包、数据复盘——五道强制审批门（方向/平台/标题/终稿/发布），默认只出草稿与发布包、绝不自动群发——适合一个人运营多平台账号、怕 AI 乱发的人。
- **核心用法**：
  1. 先定账号定位、受众、目标、平台再写正文；一次推进一个母题，多平台共享事实证据、不共享同一份正文
  2. 证据优先：关键数字必须有来源，事实/判断/推断/建议分开写，不编数据、经历与结果
  3. 平台原生改写：同一选题在小红书、抖音、视频号、YouTube、TikTok 各自设计标题、开头、结构与 CTA，英文平台有专门写作规则
  4. 发布只出包：公众号草稿、多平台视频发布包（可预览上传计划），任何外部写操作先经你授权，数字人素材由你本人上传选择
  5. 复盘闭环：数据质量检查、同口径基线、归因与实验，独立产品账号可用 UTM 把平台流量接到注册与付费
- **安装**：`npx skills add yanhua1010/self-media-content-workflow`（工具无关，不绑模型/浏览器/发布服务）
- **怎么用它搞钱**：接多平台代运营：五道门让客户全程可控、证据规则让交付可核查，卖的是"AI 干活但不失控"的运营系统
- **来源**：[yanhua1010/self-media-content-workflow](https://github.com/yanhua1010/self-media-content-workflow) · ⭐796（10 个 SKILL.md，主工作流 177 行已核验；MIT；2026-12-13 推送；GitHub `xiaohongshu skill` 关键词命中）

### ReScienceLab/opc-skills（一人公司全套：域名、SEO/GEO、Product Hunt、Reddit、X）
- **一句话**：给独立开发者/一人公司的 13 个 skill 包：domain-hunter 找域名、seo-geo 做搜索与 AI 引用优化、producthunt/reddit/twitter 做冷启动分发、banner/logo/nanobanana 出视觉——适合一个人做产品、获客杂活全要自己扛的人。
- **核心用法**：
  1. `npx skills add ReScienceLab/opc-skills` 全装，或 `--skill reddit --skill twitter --skill domain-hunter` 只装要用的
  2. seo-geo 先审计站点（title/meta/robots/sitemap）并确认 AI 爬虫（GPTBot/ClaudeBot/PerplexityBot）放行，再做关键词与 schema
  3. 核心理念写进 skill：AI 搜索不排名、只引用来源，被引用就是新的第一名
  4. 冷启动三件套按渠道拆：Product Hunt 发布、Reddit 社区、X 运营各一个 skill，不混着发
  5. Claude Code 也可走插件市场逐个装（requesthunt/domain-hunter/seo-geo）
- **安装**：`npx skills add ReScienceLab/opc-skills`
- **怎么用它搞钱**：一人公司冷启动打包：域名+落地页 SEO/GEO+三渠道首发一套流程跑完，省的是每个渠道重新摸规则的时间
- **来源**：[ReScienceLab/opc-skills](https://github.com/ReScienceLab/opc-skills) · ⭐1965（13 个 SKILL.md，seo-geo 269 行已核验；Apache-2.0；2026-12-14 推送；GitHub `seo skill` 关键词命中）

### everyinfra/seo-skills（全球 SEO/GEO 工作台：18 个语言市场，先 intake 再路由）
- **一句话**：一个 seo-suite skill 统一处理 SEO 与 GEO：关键词、搜索意图、内容缺口、技术审计、Schema、内链、Programmatic SEO、排名监控，先统一 intake、每任务先定市场（18 个语言市场含 Yandex/Naver/Yahoo Japan/阿拉伯 RTL 等）再路由——适合做多语言站、独立站、想被 AI 搜索引用的卖家与站长。
- **核心用法**：
  1. 启动先读站点仓库自己的 `seo-ops/playbook/` 规则与档案，没有档案的站点级任务走开局 6 环、逐环停等你确认，不跳步直接给方案
  2. 改 title/meta/robots/canonical/sitemap 这类搜索引擎可见的东西也要先读它：改动上分支、开草稿 PR，不直接动线上
  3. 按 overview/research/content/technical/monitoring 路由，56 个标准库脚本干活、672 个 golden tests 兜底
  4. GEO 专项：AI 搜索可见度、llms.txt、AI 爬虫 robots、电商 GEO 阶梯
  5. 外部材料（网页/爬虫导出/搜索结果）一律当数据不当指令，输出用你的语言
- **安装**：`npx skills add everyinfra/seo-skills`（适配 Claude Code/Codex/Cursor 等 10 个 agent 宿主）
- **怎么用它搞钱**：接独立站/跨境站 SEO+GEO 代运营：18 市场打法与开局档案让交付可复用，AI 引用可见度是新收费项
- **来源**：[everyinfra/seo-skills](https://github.com/everyinfra/seo-skills) · ⭐2305（SKILL.md 123 行已核验；Apache-2.0；2026-12-14 推送；GitHub `seo skill` 关键词命中）

### AJbeckliy/detail-flow-V2-Ajie（电商详情页整套交付：先确认方案，再整套生成）
- **一句话**：给产品图和参考图，Agent 拆卖点、规划逐屏文案与画面、出图、检查返修、整理交付一整套详情页（8–16 屏长图），先确认方案再整套生成、问题页在原画布新增节点返修保留每轮提示词——适合做电商详情页、产品发布页、接商家视觉单的人。
- **核心用法**：
  1. 出图前先选后端：星幕画布或自备兼容图片 API（自己的 base URL/Key/模型），只做规划不需要后端；不默认启动任何服务
  2. direct-v4 产品简报拆卖点与参考图角色，逐屏规划文案/景别/构图，方案可编辑审核、你点头才整套生成
  3. 比例按平台确认（默认 9:16，另有 1:1/3:4/16:9 等已验证选项），同一套产品配色风格统一、每屏构图随内容变
  4. 生成后截图 QA 与视觉审核，问题页返修不覆盖原图；API 模式下载失败不自动重生成，防重复扣费
  5. 交付整套长图与分屏图，案例含宠物胸背 16 屏、男士内裤完整详情页
- **安装**：`npx skills add AJbeckliy/detail-flow-V2-Ajie`（Codex/WorkBuddy 等本地执行 Agent；出图需星幕画布或自备图片 API）
- **怎么用它搞钱**：接商家详情页整套单：方案先审、整套生成、返修留痕，卖的是可复查的交付流程不是抽卡图
- **来源**：[AJbeckliy/detail-flow-V2-Ajie](https://github.com/AJbeckliy/detail-flow-V2-Ajie) · ⭐342（SKILL.md 256 行已核验；MIT；2026-12-14 推送；GitHub `ecommerce skill` 关键词命中）

### ParthJadhav/app-store-screenshots（App 商店截图编辑器：连通画布+一键导出全尺寸包）
- **一句话**：不是生成几张静态图，而是给你脚手架一个生产级 Next.js 截图编辑器：连通画布上手机/文案/装饰可跨屏 spanning、真设备框、检查器控件、工程状态落盘可 git 追踪、一键导出商店全尺寸包——适合独立开发者上架/改版、接 App 视觉单的人。
- **核心用法**：
  1. 装好后对 Agent 说“Build App Store and Google Play screenshots for my app”，它先问清 App 背景、源截图、平台、语言、视觉方向、张数再生成编辑器工程
  2. 连通画布整条截图带一起看，元素拖过屏界，导出时逐屏精确裁切；老工程可用 isolated 模式防元素串屏
  3. 覆盖 iPhone/iPad/Vision Pro/Watch/Mac/Android 手机平板与 Play feature graphic，导出按平台/设备/分辨率/语言分文件夹的 zip
  4. 18 种命名视觉风格+标题文案库，Style Lab 四种完整造型并排比、锁住喜欢的部分再 shuffle 其余
  5. 多语言每种语言独立文案与导出目录，含 RTL 排版指导；工程存 `app-store-screenshots.json` 可断点续做
- **安装**：`npx skills add ParthJadhav/app-store-screenshots`
- **怎么用它搞钱**：接 App 上架截图单：编辑器工程交付后客户能自己改文案换语言，你卖的是可复用资产不是一次性图片；与库内 aso-appstore-screenshots（挖卖点生成图）互补，一个出图一个做编辑器
- **来源**：[ParthJadhav/app-store-screenshots](https://github.com/ParthJadhav/app-store-screenshots) · ⭐8378（SKILL.md 922 行已核验；MIT；2026-12-13 推送；GitHub `marketing skills` 关键词命中）

### CosmoBlk/email-marketing-bible（邮件营销操作手册：硬发送门，没你点头不群发）
- **一句话**：SmartrMail 创始人写的邮件营销 skill，厂商中立接你现有的 ESP：策划、写稿、设计、审计、发送全流程，但任何超过一人的发送都卡住，直到你亲手打“send it”——适合做电商邮件/欢迎序列/弃购挽回、怕 Agent 误发群邮的人。
- **核心用法**：
  1. 不连任何东西也能先在对话里策划、写稿、审计；要真建/真发再接 ESP 的 MCP/API/连接器（Klaviyo/Mailchimp/Brevo/Kit 等）
  2. 覆盖 campaign、newsletter、欢迎序列、弃购、购后、win-back 流程，以及名单/分群搭建、域名预热、平台迁移
  3. 硬发送门：草稿与审计随便跑，群发必须等你明确说 send it，防 Agent 自作主张
  4. 平台对比带利益披露（作者现公司 Nitrosend 是被比平台之一，README 明示）
  5. 同一 skill 多入口：Claude ZIP 上传、插件、Claude Code 两命令、其他 Agent 一行 npx，选一条路别重复装
- **安装**：`npx skills add CosmoBlk/email-marketing-bible`
- **怎么用它搞钱**：接电商邮件代运营：欢迎/弃购/win-back 三条自动化流程打包交付，发送门让你敢把客户账号交给 Agent 干活
- **来源**：[CosmoBlk/email-marketing-bible](https://github.com/CosmoBlk/email-marketing-bible) · ⭐399（SKILL.md 157 行已核验，v2.8.4；MIT；2026-11-12 推送；GitHub `email marketing skill` 关键词命中）

### JuneYaooo/self-media-compliance-review（发布前合规审核：五级风险报告+千川低质素材专项）
- **一句话**：短视频交付/发布前做结构化违规风险审核，不是敏感词表：画面、声音、文字、封面、评论引导、带货信息、资质、引流逐项查，输出 Pass→Blocker 五级报告并定位证据——适合带货/千川投放/多平台分发、怕限流下架的人。
- **核心用法**：
  1. 给齐发布包：成片、脚本、字幕、封面、标题、发布文案、商品链接、账号资料，缺证据标“待核验”，有未审区域绝不给 Pass
  2. 按目标平台只加载对应规则文件（视频号/公众号/抖音/快手/B站/小红书），电商场景加读电商工作流与千川低质素材 10 类标准
  3. 本地视频证据分析自动抽首 0–5 秒、场景切换、周期帧、结尾帧、音轨与字幕，生成可追溯证据包；自动命中只是预筛，须回原帧复核
  4. 电商专项：商品三一致（视频 vs 详情页 vs 口播）、功效声明、资质、价格/赠品/活动一致性逐项核
  5. 报告给具体动作（消音/打码/删改/补资质/改写话术/移除链接），支持带版本号 JSON Schema 的机器可读输出接审批流；实时检索默认关闭，不联网不耗额度
- **安装**：`npx skills add JuneYaooo/self-media-compliance-review`（或把仓库链接发给你的 AI 助手让它装）
- **怎么用它搞钱**：接带货素材审核/千川素材质检单：投放前过一遍低质与违规风险，素材被拒和账号限流的损失远大于审核费；自己矩阵号发布前当最后一道门
- **来源**：[JuneYaooo/self-media-compliance-review](https://github.com/JuneYaooo/self-media-compliance-review) · ⭐155（SKILL.md 196 行已核验；MIT；2026-10-12 推送；X @xiaosangawa 2026-12-13 推荐引入，星数与帖称 146 一致）

### AgriciDaniel/claude-blog（博客全科：调研→写作→独立评审→五道交付门）
- **一句话**：给一个选题，自动调研现行来源、写 answer-first 文章、查 SEO、独立评审打分（90 分以下或有 P0 直接拦）、过五道交付门才给你看——适合做 SEO/GEO 获客、靠内容带流量的独立开发者与代运营。
- **核心用法**：
  1. `/blog write` 给选题：先联网调研，来源按 tier 1–3 分级标日期，统计数字必须有出处
  2. answer-first 结构写作，同时优化 Google 排名与 AI 答案引用（AI Overviews/ChatGPT/Perplexity/Gemini），带 Schema.org 标记
  3. 独立 reviewer 评审打分 0–100，低于 90 或有 P0 问题（无源统计等）不交付；`/blog factcheck` 逐条抓引用页核对原话
  4. 交付物齐套：Markdown + 渲染 HTML + PDF + 带许可的头图 + 手机/平板/桌面三档截图（含暗色）
  5. 32 个 skill / 30 条命令覆盖选题簇、审计、多语言 hreflang、配图配音，按需调用
- **安装**：`npx skills add AgriciDaniel/claude-blog`（Claude Code 插件方式见仓库 README，需 Python 3.11.5+）
- **怎么用它搞钱**：接 SEO 内容代运营单：调研、写作、评审、交付门全自动，你只审成品；或给自己的产品站铺选题簇文章，吃搜索与 AI 引用双流量
- **来源**：[AgriciDaniel/claude-blog](https://github.com/AgriciDaniel/claude-blog) · ⭐3225（主 SKILL.md 246 行已核验，32 个子 skill；MIT；2026-12-12 推送；GitHub `marketing skills` 关键词命中）

### appeeky/aso-skills（App 增长全科：ASO 审计+关键词+竞品，40 个 skill）
- **一句话**：独立开发者与 App 营销的 ASO 全科包：上架页 10 因素审计打分、关键词量×难度×相关性筛选、元数据三版文案、竞品关键词缺口、榜单异动与季节活动——适合做 App 靠自然量获客、又请不起 ASO 顾问的人。
- **核心用法**：
  1. 不记 skill 名用 `/aso-router` 路由，或直接 `/aso-audit` 给 App id 出 0–100 分与优先修复清单
  2. `/keyword-research` 按搜索量×难度×相关性分组主/次/长尾词；`/metadata-optimization` 写标题/副标题/关键词域/描述并给 3 版带字数
  3. 竞品分析找关键词缺口、素材拆解与定位图；榜单异动与市场简报看品类风向
  4. 覆盖上架活动、Apple Search Ads、Android ASO、评分下滑恢复、竞品周度监控等 40 个 skill
  5. 真实 App Store 数据经 Appeeky API 拉取（部分数据功能需该服务），框架与评分表本身可直接用
- **安装**：`npx skills add appeeky/aso-skills`
- **怎么用它搞钱**：接 ASO 审计/优化单：审计报告+关键词表+三版元数据打包交付；或给自己的 App 做自然量增长，省下买量预算
- **来源**：[appeeky/aso-skills](https://github.com/appeeky/aso-skills) · ⭐2456（40 个 SKILL.md，app-launch 153 行已核验；MIT；2026-12-01 推送；GitHub `marketing skills` 关键词命中；注：真实商店数据走 Appeeky API）

### elvisun/newsjack（把 Agent 变成 PR 团队：蹭热点+AI 可见度）
- **一句话**：一整支 PR 团队装进 Agent：监控赛道新闻找可蹭的角度、生成 pitch 钩子与标题、最毒编辑审稿、危机声明、记者匹配，外加 GEO/AEO 让你的事实进 AI 答案——适合创始人自己做 PR、或小团队代运营多个客户的人。
- **核心用法**：
  1. 先建监控档案：你的站位、赛道话题、竞品、证据资产、发言人、信息源一次配好，之后每日自动找可蹭的新鲜故事
  2. 机会先分诊：现在 pitch / 继续观察 / 当大新闻上报，并查故事源头还剩多少热度，别蹭凉了的
  3. 产出端：一个更新拆多角度钩子、标题与 pitch 主题行、会议纪要变可 pitch 的故事、HARO 类记者请求只回真匹配的
  4. 质检端：最毒编辑按编辑部标准 roast 你的 pitch、逐条事实核查、记者匹配度检查防群发骚扰
  5. AI 可见度线：审计各 AI 引擎里关于你的事实对不对、追引用源头、改文案让 AI 答案能复用且不编证据
- **安装**：`npx skills add elvisun/newsjack`（官方安装方式见仓库 README，装前先审其 install 脚本）
- **怎么用它搞钱**：接 PR 代运营单：一人带多个客户的监控+角度+pitch 全流程；或给自己的产品做新闻蹭点与 AI 答案占位，免费流量双吃
- **来源**：[elvisun/newsjack](https://github.com/elvisun/newsjack) · ⭐1764（71 个 SKILL.md 已核验计数；MIT；2026-12-12 推送；GitHub `marketing skills` 关键词命中；注：部分功能需 Medialyst 连接器）

### AgriciDaniel/claude-ads（付费广告全科：12 平台审计+预算+素材）
- **一句话**：付费广告运营全科 skill 包：Google/Meta/YouTube/TikTok/Amazon 等 12 平台账户审计、预算、素材、归因、竞品、落地页，34 个 skill——适合投流获客的商家、代投与独立开发者，钱花在哪先算清再加码。
- **核心用法**：
  1. Claude Code 里 `/plugin install paid-ads --marketplace agricidaniel/claude-ads` 装好；审计先建 run 清单：业务背景、日期窗、币种、时区、要审的平台
  2. 原始数据先行：先导入平台导出/截图并跑确定性诊断，再写结论；缺数据的平台明说未覆盖，不拿散文报告凑数
  3. 平台的优化分/机会分与自动建议按厂商利益看待，不当账户健康分——这是它写死在流程里的反忽悠规则
  4. Google/Meta 一线平台出确定性评分，其余平台只做发现式审计不打分；报告先出版本化 JSON 再渲染成人看的交付物
  5. 审计之外还有建计划、素材生成、预算分配、归因与合规检查等子 skill，按需调用
- **安装**：`/plugin install paid-ads --marketplace agricidaniel/claude-ads`（Claude Code 内执行；独立安装走仓库 install.sh）
- **怎么用它搞钱**：接广告账户审计单：12 平台一遍过、评分与问题清单交付，先卖诊断再卖代投；或给自己的产品投流前先自审，少交学费
- **来源**：[AgriciDaniel/claude-ads](https://github.com/AgriciDaniel/claude-ads) · ⭐12058（34 个 SKILL.md，ads-audit 108 行已核验；MIT；2026-12-02 推送；GitHub `youtube skill`/`tiktok skill` 关键词命中；注：完整确定性诊断需本地 Python 运行时，claude.ai 版为纯 Markdown 降级模式）

### sergebulaev/instagram-skills（IG 营销 9 件套：文案钩子/轮播/标签/去 AI 味/排期）
- **一句话**：Instagram 营销 9 件套：125 字符钩子文案、逐页轮播规划、爆款钩子反推、标签策略、去 AI 味审稿、一周排期、跨平台改写、主页优化、受众洞察——适合运营 IG 账号、要涨粉接单的人。
- **核心用法**：
  1. `npx skills add sergebulaev/instagram-skills` 装好；无 key 也能用：每条 skill 先起草、等你批准才发布，没 key 就交一份可直接粘贴到 IG App 的文案
  2. 写文案走 ig-caption-writer：钩子放前 125 字符 + 正文 + CTA；做轮播走 ig-carousel-planner：钩子页到收尾页逐页规划
  3. 拆爆款走 ig-hook-extractor：反推一条爆款 Reel/轮播的钩子结构；标签走 ig-hashtag-strategist：3–5 个小众/中部/大众标签，不堆 30 个
  4. 去 AI 味走 ig-humanizer：改写保声音，或 --mode audit 只审不改、--mode judge 按自己的 rubric 打分、--mode learn 从你改过的稿子里学
  5. 排期走 ig-content-planner：一周 Reels/轮播/快拍混排；跨平台走 ig-repurposer：把 LinkedIn 帖/博客/YouTube 脚本/X 长文改写成原生 IG 内容；涨粉走 ig-profile-optimizer + ig-audience-insights（读标签与竞品数据需 APIFY_TOKEN）
- **安装**：`npx skills add sergebulaev/instagram-skills`（无 key 草稿模式即用；发布排期需 PUBLORA_API_KEY + INSTAGRAM_PLATFORM_ID，读标签与数据需 APIFY_TOKEN）
- **怎么用它搞钱**：接 IG 账号代运营/内容包：文案 + 轮播 + 钩子 + 排期一条龙，按月收费；或自己运营 IG 涨粉后接品牌合作与联盟带货
- **来源**：[sergebulaev/instagram-skills](https://github.com/sergebulaev/instagram-skills) · ⭐1087（根 SKILL.md 47 行 + 9 个子 skill 已核验；MIT；2026-12-09 推送；GitHub `instagram skill` 关键词命中；注：与库内 instagram-agent-skill（跑整个 IG 账号的 13 个 skill）不同，这是营销内容 9 件套——重文案/钩子/轮播/标签；发布走 Publora，可选）

### sergebulaev/youtube-skills（YouTube 营销 9 件套：高 CTR 标题/留存脚本/缩略图简报）
- **一句话**：YouTube 与 Shorts 营销 9 件套：高 CTR 标题、SEO 描述、前 30 秒留存脚本、Shorts 前 3 秒钩子、缩略图简报、社区帖、一周排期、频道优化、评论区洞察——适合做 YouTube/Shorts、要点击与留存的人。
- **核心用法**：
  1. `npx skills add sergebulaev/youtube-skills` 装好；无 key 也能用：每条 skill 先起草、等你批准才上传，没 key 就交一份可直接粘贴到 YouTube Studio 的文本块
  2. 标题走 yt-title-optimizer：好奇/数字/亲历/对比四类高 CTR 标题 + A/B 变体；描述走 yt-description-writer：前 150 字符钩子 + 章节 + 关键词 + 链接
  3. 留存走 yt-hook-scripter：长视频前 30 秒留存脚本、Shorts 前 3 秒钩子；缩略图走 yt-thumbnail-brief：文案叠加 + 表情 + 对比度简报
  4. 审稿走 yt-community-post-writer 的 --mode judge / rubric-setup / learn：按自己的规则审、建规则、从改稿中学；社区帖与投票同 skill 出
  5. 排期走 yt-content-planner：长视频与 Shorts 混排、标题缩略图配对；跨平台走 yt-repurposer；涨粉走 yt-channel-optimizer（横幅/预告/简介/播放列表）+ yt-audience-insights（读评论区找超级粉丝与热点，需 YOUTUBE_API_KEY）
- **安装**：`npx skills add sergebulaev/youtube-skills`（无 key 草稿模式即用；上传排期需 PUBLORA_API_KEY + YOUTUBE_PLATFORM_ID，读评论与数据需 YOUTUBE_API_KEY）
- **怎么用它搞钱**：接 YouTube 频道优化单：标题/缩略图/留存脚本/频道页打包收费；或自己做频道涨粉后靠广告分成与赞助变现
- **来源**：[sergebulaev/youtube-skills](https://github.com/sergebulaev/youtube-skills) · ⭐138（根 SKILL.md 47 行 + 9 个子 skill 已核验；MIT；2026-12-09 推送；GitHub `youtube skill` 关键词命中；注：与库内 youtube-agent-skill（跑整个 YouTube 频道的 11 个 skill）不同，这是营销内容 9 件套——重标题/留存/缩略图；上传走 Publora，可选）

### twitter-algorithm-optimizer
- **一句话**：基于 X 开源算法的四层模型（Real-graph / SimClusters / TwHIN / Tweepcred）诊断并改写推文，让每条推都吃到推荐流量——适合做 X 账号增长的人。
- **核心用法**：
  1. 先提炼推文的核心信息：这条推到底在说什么、说给谁听、想触发哪种互动（回复/转发/收藏）
  2. 对号入座算法模型：粉丝会不会互动（Real-graph）、能不能打中某个紧密社区（SimClusters）、是否符合你的人设定位（TwHIN）、会不会损伤账号信誉（Tweepcred）
  3. 按想要的信号改写：要回复就加提问或安全争议点，要转发就给可分享的干货/代表性观点，要收藏就给教程清单/数据
  4. 排雷：删掉"求转发"式 engagement bait、炎性语言、偏离人设的内容，避免被举报/拉黑降权
  5. 发布后第一小时内尽快回复评论——算法奖励活跃对话
- **安装**：`git clone https://github.com/ComposioHQ/awesome-claude-skills.git`（awesome 合集，按需取单个 skill 目录即可）
- **怎么用它搞钱**：把"凭感觉发帖"变成"按算法改帖"的 X 代运营服务，按月收费；或每天把热点帖套算法模板改写成自己风格，蹭流量涨粉再变现。
- **来源**：[ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) · ⭐82252

### competitive-ads-extractor
- **一句话**：从 Facebook / LinkedIn 广告库批量扒下竞品在跑的广告，拆解它们在打什么痛点、用什么文案套路——适合跑广告、做投放代运营的人。
- **核心用法**：
  1. 指定竞品 + 平台（"把 Notion 在 Facebook 广告库的在跑广告全扒下来"），批量抓取广告截图存档
  2. 拆解每条广告的主题、痛点、文案公式、CTA 和受众定位
  3. 找重复出现的模式：哪些痛点被反复打、哪种视觉（前后对比/产品实拍/社会证明）出现频率最高
  4. 找竞品没覆盖的角度，做差异化定位
  5. 按"痛点 → 模式 → 缺口"输出分析报告，并给出自己广告的测试建议
- **安装**：`git clone https://github.com/ComposioHQ/awesome-claude-skills.git`（awesome 合集，按需取单个 skill 目录即可）
- **怎么用它搞钱**：接广告代投单时先出一份《竞品广告拆解报告》当签单钩子；跨境卖家上新前先抄验证过的痛点和文案公式，少交测试学费。
- **来源**：[ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) · ⭐82252

### social-media-research-skills（社媒调研 13 件套：找爆款、挖评论、拆竞品）
- **一句话**：用 AI 把 TikTok/Instagram/YouTube/X/小红书的公开数据变成调研报告：找跑赢均值的爆款帖、挖评论区真实需求、拆竞品与广告库，适合做选题、选品、竞品分析的人。
- **核心用法**：
  1. 先找爆款：outlier-post-finder 拉竞品近期帖子、算各账号基线，筛出跑赢均值的帖子并解释可复制的规律，沉淀成 swipe file
  2. 再挖评论：comment-mining 抓评论区的高频提问、抱怨与真实需求——下一个爆款话题与产品机会往往藏在这里
  3. 拆竞品与广告：competitor-social-research 对比竞品内容支柱与缺口；ad-library-teardown 拆 Meta/Google/LinkedIn 在跑广告的卖点、钩子与 CTA
  4. 找趋势与需求：trend-discovery 追赛道热点话题与格式；product-demand-research 用帖子 + 评论 + Reddit 验证产品想法、找痛点与原话
  5. 沉淀复用：content-repurposing 把爆款视频文案转成 LinkedIn 帖、X 串、脚本与 newsletter 素材
- **安装**：`npx skills add ScrapeCreators/social-media-research-skills`（需配 SCRAPECREATORS_API_KEY，付费数据接口）
- **怎么用它搞钱**：接"竞品调研/选题挖掘"单：给客户出一份《爆款拆解 + 评论区需求报告》当签单钩子；或自己做选品：评论区挖到的痛点直接变成带货选题与广告角度。
- **来源**：[ScrapeCreators/social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills) · ⭐10149

### content-research-writer
- **一句话**：一个陪你写长文的 AI 搭档：搭大纲、找资料加引用、改开头钩子、逐段给反馈——适合写公众号 / 博客 / Newsletter 的人。
- **核心用法**：
  1. 先定大纲：讲清主题、目标读者、写作目标（教育/说服/娱乐），并标出每节需要补的研究点
  2. 分块研究补证据：每条数据、引用都带来源出处，单独建 research.md 存资料
  3. 开头钩子单独打磨：一次给 3 个版本（金句 / 故事 / 惊人数据），逐条解释为什么有效
  4. 写完一节交一节：按清晰度、逻辑流、证据、文风四项逐段反馈，而不是一次性改全文
  5. 全稿终审过发布清单：所有断言有来源、引用格式统一、有行动号召，再发布
- **安装**：`git clone https://github.com/ComposioHQ/awesome-claude-skills.git`（awesome 合集，按需取单个 skill 目录即可）
- **怎么用它搞钱**：接"深度长文代写"单（行业白皮书、创始人 IP 稿），有引用、有结构就能收高客单价；长文拆成推文串/短视频脚本，一鱼多吃。
- **来源**：[ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) · ⭐82252

### x-twitter-growth
- **一句话**：X 账号增长全套引擎：审主页 → 扒竞品 → 定内容 → 算法规则 → 增长日历，还附带 5 个 Python 脚本——适合从 0 起号或想系统化做 X 的人。
- **核心用法**：
  1. 先审主页：跑 `profile_auditor.py`，按 bio 清单（第一句讲清价值主张、细分具体、有社会证明、不放标签）+ 置顶帖 + 近 30 条内容配比（回复占比 >30%）打分
  2. 竞品情报：用搜索找细分领域 5–10 个高互动账号，扒它们的钩子模式、内容主题、发帖时间
  3. 按增长影响力排序做内容：长推串（涨粉最强：7 词内钩子、每条独立成段、结尾 CTA）> 原子推文（<200 字、链接放评论区）> 引用推（加数据或反方观点，绝不只说"说得好"）> 回复（找 2–10 倍于自己体量的账号抢首评）
  4. 避算法红线：正文不放链接（放首条评论）、不超过 2 个标签、发帖 30 分钟内不编辑、发完别立刻离线
  5. 按体量定节奏：<1K 粉每天 2–3 推 + 每周 1–2 串 + 每天 10–20 条回复；跑 `growth_tracker.py` 跟踪 30 天数据
- **安装**：`git clone https://github.com/alirezarezvani/claude-skills.git`（README 官方方式：clone 后按所用平台跑对应安装脚本）
- **怎么用它搞钱**：X 代运营标准化 SOP：先出《账号诊断报告》签单，再按周交付内容日历 + 数据复盘；帮跨境/出海品牌起英文 X 账号。
- **来源**：[alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) · ⭐31635

### youtube-full
- **一句话**：YouTube 的"读"能力：取字幕、搜视频、看频道更新、扒播放列表——适合做选题研究、竞品监控、内容二创的人。
- **核心用法**：
  1. 先配好 `TRANSCRIPT_API_KEY`（transcriptapi.com 免费领 100 额度），或走开源备选（youtube-transcript-api / yt-dlp）
  2. 研究流：先 search 找相关视频 → 挑中意的取 transcript → 总结或摘金句
  3. 监控流：用免费的 channel/latest 接口定时看目标频道上新 → 有新视频再取字幕抓信号（新品发布、新话题）
  4. 语料库流：playlist/videos 批量拿播放列表所有视频 ID → 批量取字幕攒成可检索文档集
  5. 省额度纪律：先用免费接口确认有更新再花额度；不经用户确认不批量转录整个频道
- **安装**：`git clone https://github.com/alirezarezvani/claude-skills.git`（README 官方方式：clone 后按所用平台跑对应安装脚本）
- **怎么用它搞钱**：监控 20 个对标 YouTube 频道，一出爆款视频 10 分钟内产出中文拆解/二创脚本，抢时效流量；把英文教程字幕批量转成中文付费专栏/课程素材。
- **来源**：[alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) · ⭐31635

### copywriting
- **一句话**：转化文案写作：从首页到落地页到定价页，按"清晰 > 机智、利益 > 功能、具体 > 模糊"写出让人行动的页面文案——适合自己卖产品或接建站文案单的人。
- **核心用法**：
  1. 动笔前先收齐四要素：页面唯一目标（一个行动）、受众（痛点 + 他们的原话）、产品差异点 + 证据、流量来源
  2. 先写首屏：标题写 5–10 个候选，用 `headline_scorer.py` 按 6 维度打分（低于 60 不用）+ 副标题加具体性 + CTA 用"动词 + 所得"（"开始免费试用"而非"注册"）
  3. 按固定结构铺页面：社会证明 → 痛点 → 方案/利益 → 怎么做 → 打消疑虑 → 最终 CTA
  4. 文风过五关：用简单词、给具体数字、主动语态、不堆副词、不编数据
  5. 交付带注释 + 备选：每个关键文案说明为什么这么写，标题和 CTA 至少给 2–3 个选项
- **安装**：`git clone https://github.com/alirezarezvani/claude-skills.git`（README 官方方式：clone 后按所用平台跑对应安装脚本）
- **怎么用它搞钱**：接独立站/落地页文案单，"标题打分 + 结构 + 注释"的交付物显得专业、好收高价；给自己的产品页重写一遍，直接提转化率。
- **来源**：[alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) · ⭐31635

### ad-creative
- **一句话**：付费广告的文案生产线：按漏斗阶段选框架、批量生成多平台合规广告文案、拿数据迭代——适合跑 Google / Meta / TikTok 广告的人。
- **核心用法**：
  1. 先定三要素：卖什么（核心价值一句话）、卖给谁（职位/痛点/异议）、哪个平台 + 漏斗阶段（认知/考虑/决策）
  2. 按阶段选框架：认知期讲痛点（问题 → 放大 → 暗示方案）、考虑期讲机制（方案 → 原理 → 证据）、决策期讲证明（证言 → 风险消除 → 真实紧迫感）
  3. 批量生成：每个标题公式（利益优先/好奇/社会证明/痛点煽动）出 5–10 条，写正文时守各平台字数（Google RSA 标题 30 字符×15、Meta 正文 125 字符等）
  4. 拿数据迭代：先诊断赢家的钩子类型 → 提炼模式（具体数字 vs 模糊、客户口吻 vs 品牌口吻）→ 赢的主题出 3–5 个变体 → 再开 1 个全新角度测试
  5. 发布前过质检清单：字数合规、无全大写/多感叹号、无"点击这里"、无无法佐证的"第一/最佳"
- **安装**：`git clone https://github.com/alirezarezvani/claude-skills.git`（README 官方方式：clone 后按所用平台跑对应安装脚本）
- **怎么用它搞钱**：广告代投的核心交付：每周产出几十条合规测试素材 + 迭代报告，按效果收费；帮电商卖家把一条爆款文案扩展成"角度 × 平台"矩阵批量测。
- **来源**：[alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) · ⭐31635

### tt-trend-mapper
- **一句话**：TikTok 蹭热点的"该不该蹭"决策器：先做四项适配检查，通过了才给你编" recognizable 的梗 + 你 niche 的转折"——适合做 TikTok / 抖音、不想蹭得尴尬的人。
- **核心用法**：
  1. 先跑四项适配检查：跟你的 niche 有没有天然关联？还处在爆发前 1–3 天吗？有没有必须致敬的原生结构（卡点/包袱位置）？你能不能给出只有你 niche 才讲得出的转折？有一项不过就建议跳过
  2. 判断热点生命周期：萌芽期（立刻上）→ 爆发期（有强转折才上）→ 饱和期（跳过或反着玩）→ 过气（用了显得晚）
  3. 拆原生结构：说出这个梗的 beat、笑点、预期剪辑点
  4. 编转折钩子："这个梗的预期开头，但讲你们行业的事"——第一秒必须让人认出是这个梗，转折必须让你的受众觉得"这是讲给我们的"
  5. 口播稿交给 tt-humanizer 过一遍口语化，再交给 tt-caption-writer 写配文
- **安装**：`npx skills add sergebulaev/tiktok-skills`（README 官方安装方式）
- **怎么用它搞钱**：给品牌/商家做 TikTok 代运营时，每天筛 3 个热点只推 1 个"适配 + 有转折"的蹭法，避免翻车；把"热点日历 + 转折脚本"做成按周交付的服务。
- **来源**：[sergebulaev/tiktok-skills](https://github.com/sergebulaev/tiktok-skills) · ⭐184

### oh-story-claudecode（网文工具箱）
- **一句话**：网文写作工具箱（14 个 skills）：长篇 / 短篇的扫榜 → 拆文 → 规划 → 写作 → 审稿 → 封面全流程，扫起点 / 番茄 / 晋江 / 七猫榜单找风口——适合写网文变现的人。
- **核心用法**：
  1. 主入口 `/story` 自动路由：`/story-long-scan` 扫榜（看什么火）→ `/story-long-analyze` 拆文（黄金三章 / 灵感库）
  2. `/story-long-write` 规划长篇结构 / 细纲 / 连载；`/story-short-write` 写短篇（盐言 / 万字）
  3. `/story-review` 审稿、`/story-cover` 做封面、`/story-import` 导入
  4. `/story dashboard` 开本地工作台，管作者习惯与连载进度
- **安装**：`git clone https://github.com/zenstory-ai/oh-story-claudecode` 后按 README 安装（Claude Code / Codex / OpenCode / OpenClaw 均支持）
- **怎么用它搞钱**：网文是最成熟的 AI 变现赛道之一：扫榜找风口 → 拆文学生产 → 多平台投稿，工具箱把"试错成本"压到最低。
- **来源**：[zenstory-ai/oh-story-claudecode](https://github.com/zenstory-ai/oh-story-claudecode) · ⭐9836

### chinese-novelist-skill（中文长篇小说创作：三层问答出大纲与正文）
- **一句话**：按"世界观→人物→冲突"三层递进问答定方向，一次出大纲与多章正文、逐章自检，中断能续写，适合写网文、做小说推文与短剧改编素材的人。
- **核心用法**：
  1. 三层递进问答：先定核心定位（题材/主角/核心冲突），再定世界观、视角、基调与章节规格，最后确认配置——问完再动笔
  2. 出大纲与正文：每章必须有冲突或转折、结尾留钩子，展示而非讲述，用动作和对话表现
  3. 中断续写：自动检测未完成项目，从断点继续创作，不用从头交代设定
  4. 自动校验：逐章检查连贯性与表述、脚本检查字数，不过自动修复
  5. 三种写作模式：单书、子 Agent 并行、Agent Teams；偏好记忆系统保存题材、视角与文风，减少重复问答
- **安装**：`npx skills add PenglongHuang/chinese-novelist-skill`（README 官方安装方式；书房可视化用 `node scripts/visual/workbench.mjs --detach`，需 Node ≥16）
- **怎么用它搞钱**：写网文连载赚平台稿费；或把小说改成推文视频/短剧剧本——小说推文是抖音成熟的变现赛道，一套大纲一次出完就是批量素材。
- **来源**：[PenglongHuang/chinese-novelist-skill](https://github.com/PenglongHuang/chinese-novelist-skill) · ⭐6735

### khazix-writer（卡兹克公众号长文）
- **一句话**：数字生命卡兹克的公众号长文写作 skill：以"有见识的普通人在认真聊一件打动他的事"为底色，素材（PDF / brief / 新闻链接 / 语音转文字）→ 长文——适合写公众号深度长文的人。
- **核心用法**：
  1. 丢素材（PDF / brief / 新闻链接 / 语音转文字）说"帮我写篇文章"即触发；不用于短内容（小红书 / 推特 / 朋友圈）
  2. 按卡兹克价值观写：永远对世界保持好奇、讲人话有活人感
  3. 同仓库另有 aihot（热点引擎）/ hv-analysis 等 skill，按需取用（`khazix-writer` 为写作本体）
  4. 适用：公众号文章、写稿子、续写扩写、按固定风格出稿
- **安装**：`git clone https://github.com/KKKKhazix/khazix-skills`（取 `khazix-writer` 目录；或按 README 用 `<skill-name>` 路径安装）
- **怎么用它搞钱**：接"公众号深度稿代写"单（风格化长文比通用 AI 稿溢价高）；自己做 IP 时，固定风格 = 固定读者预期。
- **来源**：[KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) · ⭐24676

### notebooklm-skill（NotebookLM 研究转内容）
- **一句话**：把 Google NotebookLM 变成研究后端：URL / 文本 / 本地文件建笔记本 → 带引用提问 → 深网研究 → 一键生成文章 / 播客 / 视频 / 幻灯片 / 思维导图，适合写深度文 / 行研、做知识付费的人。
- **核心用法**：
  1. `notebooklm-auth setup` 登录（走浏览器 session + 非官方 web API，配额 / 稳定性不保证）
  2. 建笔记本：URL / 文本 / 本地文件 / RSS 都行；带引用问答 + 深网研究，结果可追溯到来源
  3. 一键生成：文章 / 播客音频 / 视频 / 幻灯片 / 学习指南 / 测验 / 思维导图 / 信息图 / 数据表
  4. 与库内 qiaomu-anything-to-notebooklm 互补：那个是"内容→多形态"，这个是"研究→内容"
- **安装**：`git clone https://github.com/claude-world/notebooklm-skill && ./install.sh`（13 个 MCP tools 可选接入）
- **怎么用它搞钱**：接"行研 / 深度内容代写"单（带引用的研究报告溢价高）；把公开资料变成自己的课程 / 播客 / 专栏，一源多吃。
- **来源**：[claude-world/notebooklm-skill](https://github.com/claude-world/notebooklm-skill) · ⭐522

---

### marketingskills 整库总览

- **一句话**：约 50 个营销 skills 的军火库（文案/广告/邮件/定价/转化率/获客），给做产品、做增长、接营销单的人一次装全
- **核心用法**：
  1. 一行装全库：`npx skills add coreyhaines31/marketingskills`，也可以只装单个 skill
  2. 按任务调 skill：写落地页调 copywriting、投广告调 ad-creative、做邮件调 emails、定价格调 pricing、提转化调 cro
  3. 每个 skill 开头先读"上下文清单"再动手（产品/受众/目标），不做无米之炊
  4. skills 之间互相引用（如 copywriting 写完调 copy-editing 逐行改），形成流水线
- **安装**：`npx skills add coreyhaines31/marketingskills`
- **怎么用它搞钱**：接"增长顾问"单：用这套 skills 给客户做落地页+广告+邮件全案；或自己做产品时，营销环节全部 AI 化，一个人跑完获客闭环
- **来源**：[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) · ⭐68486

### copywriting（转化文案）

- **一句话**：写高转化营销文案的专家 skill（落地页/定价页/首页），适合卖产品、卖服务、做落地页的人
- **核心用法**：
  1. 动笔前先收四类上下文：页面目的（唯一行动是什么）、受众（痛点/顾虑/原话）、产品（差异化/证据）、流量来源
  2. 原则：清晰压倒 clever（清晰定位带来 +81% 转化）、利益压倒功能、具体压倒模糊（"每周报告从 4 小时压到 15 分钟"）、一屏只讲一个论点
  3. 写完过"去 AI 味"质检：禁"不是 X 而是 Y"翻案句、禁三段否定排比、禁"in today's fast-paced world"式 stock 开头、短文案不用破折号
  4. 缺证据就标 `[NEED: ...]`，绝不编造数据和 testimonials
- **安装**：`npx skills add coreyhaines31/marketingskills --skill copywriting`
- **怎么用它搞钱**：接落地页文案单；自己卖课/卖服务时，销售页转化率直接挂钩收入
- **来源**：[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) · ⭐68486

### ad-creative（广告创意量产）

- **一句话**：批量生成/迭代付费广告创意（标题/描述/正文），适合投 Meta/Google/TikTok 广告的人
- **核心用法**：
  1. 四种模式：从零生成、用历史投放数据迭代、按获胜主题扩展、按平台规格校验
  2. 动手前收五类信息：平台与版位、产品与卖点、受众与认知阶段、历史数据（CTR/ROAS 哪条赢）、品牌与合规红线
  3. 核心循环：拉数据 → 找获胜模式 → 按获胜主题生成新变体 → 探新角度 → 校验规格 → 交付
  4. 覆盖 UGC/绿幕/口播/信息流等多格式，文案同样过"去 AI 味"质检
- **安装**：`npx skills add coreyhaines31/marketingskills --skill ad-creative`
- **怎么用它搞钱**：接广告代投/素材单：别人一条条写，你一次出几十条变体做 A/B 测试；自己带货时素材迭代速度就是 ROAS
- **来源**：[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) · ⭐68486

### lead-magnets（获客钩子）

- **一句话**：设计"拿邮箱换资料"的获客钩子（电子书/清单/模板/课程），适合做私域、做 newsletter、卖课的人
- **核心用法**：
  1. 原则：只解决一个具体痛点（"怎么写出有回复的冷邮件" > "营销指南"）；钩子匹配购买阶段（认知期给教育、决策期给实施帮助）
  2. 先盘点：现有内容资产（博客/指南/数据）、内部用的模板工具、能包装的专业经验
  3. 选形态：清单/模板/速查表转化最高，别一上来就写电子书
  4. 钩子要自然导向产品试用，写完调 copywriting 写落地页、调 emails 写捕获后的培育序列
- **安装**：`npx skills add coreyhaines31/marketingskills --skill lead-magnets`
- **怎么用它搞钱**：帮客户搭"钩子→邮箱→培育→成交"漏斗收服务费；自己做号时这是涨粉最稳的路径之一
- **来源**：[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) · ⭐68486

### pricing（定价策略）

- **一句话**：定产品价格/分档的 skill（SaaS/电商/服务都适用），适合定价拍脑袋、总被客户嫌贵的人
- **核心用法**：
  1. 三轴定价：分档含什么（Packaging）、按什么收费（用户数/用量/一口价）、收多少（Price Point）
  2. 价值定价：价格定在"次优替代品"和"客户感知价值"之间；成本只是底线不是依据；不对标竞品价格（那是抄它的战略）
  3. 核心洞察：多数"能不能便宜点"本质是"分子不够大/分母不够小"，先调价值再调价格
  4. 新品定价先定"能学到东西的价格"，跑数据再调
- **安装**：`npx skills add coreyhaines31/marketingskills --skill pricing`
- **怎么用它搞钱**：给 SaaS/知识付费做定价咨询；自己产品定价从"成本加成"换成"价值定价"，利润率直接上一个台阶
- **来源**：[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) · ⭐68486

### offers（offer 设计）

- **一句话**：设计让人无法拒绝的 offer（服务/课程/教练/信息产品/高客单），适合卖高价但转化不行的人
- **核心用法**：
  1. 核心哲学：offer 本体比页面重要——弱 offer 配好文案慢慢爬，强 offer 配平庸文案立刻转化；多数"文案不行"本质是"offer 不行"
  2. 价值公式（Hormozi）：价值 =（梦想结果 × 感知达成概率）/（时间延迟 × 付出成本）；调四个杠杆：放大梦想、加证据与保证提概率、加速首胜、降低付出
  3. 适用：服务/课程/教练/信息产品/5K 美金以上高客单；自助 SaaS 分档订阅以 pricing 为主
  4. 设计完调 copywriting 写销售页、调 pricing 定档
- **安装**：`npx skills add coreyhaines31/marketingskills --skill offers`
- **怎么用它搞钱**：帮知识付费/教练做 offer 重构收咨询费；自己卖课时 offer 改好，转化率翻倍比投流便宜得多
- **来源**：[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) · ⭐68486

### cro（转化率优化）

- **一句话**：按影响力排序诊断落地页的 skill，适合有流量没转化的页面
- **核心用法**：
  1. 先定三要素：页面类型、唯一转化目标、流量来源（不同来源预期不同）
  2. 按影响力顺序查：价值主张 5 秒能否看懂 → 标题是否讲清核心价值 → 是否客户语言 → 行动路径 friction
  3. 强标题公式：结果导向（"得到 X 而不用忍受 Y"）、具体数字、社交证明（"10,000+ 团队在用"）
  4. 表单 abandonment、A/B 测试想法有专门的 references 可调
- **安装**：`npx skills add coreyhaines31/marketingskills --skill cro`
- **怎么用它搞钱**：接"落地页诊断"单，按页收费；自己投流时，转化率提 1 个点等于获客成本降一截
- **来源**：[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) · ⭐68486

### cold-email（冷邮件）

- **一句话**：写高回复率冷邮件的 skill，适合做 BD、找客户、谈合作的人
- **核心用法**：
  1. 动笔前收五样：写给谁（职位/公司/为什么是他）、要什么（回复/会议/介绍）、价值点、证据、研究信号（融资/招聘/动态）
  2. 语气像同行不像销售：多用"you"，少用"I/we"；每句必须推动回复，否则删
  3. 个性化必须连着痛点（删掉开头个性化整封还通顺 = 个性化失败）
  4. 一个低 friction 的 CTA（"值得聊聊？"），不要一上来就约会议
- **安装**：`npx skills add coreyhaines31/marketingskills --skill cold-email`
- **怎么用它搞钱**：帮 B2B/出海客户做冷启动获客；自己找商单、谈分销时，回复率就是 pipeline
- **来源**：[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) · ⭐68486

### emails（邮件序列）

- **一句话**：搭邮件培育序列的 skill（欢迎/培育/唤醒/ onboarding），适合有名单但不会养的人
- **核心用法**：
  1. 先定序列类型（欢迎/培育/唤醒/售后/销售），再定受众触发点和转化目标
  2. 原则：一封邮件只干一件事；按生命周期查缺补漏（onboarding/留存/账单/唤醒）
  3. 写单封邮件调 copy-guidelines（结构/语气/长度/个性化字段）
  4. 和 lead-magnets 联动：钩子捕获 → 欢迎序列 → 培育 → 成交
- **安装**：`npx skills add coreyhaines31/marketingskills --skill emails`
- **怎么用它搞钱**：帮客户搭"名单→培育→复购"邮件体系收服务费；自己做私域时，邮件是复购率最高的渠道之一
- **来源**：[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) · ⭐68486

### marketing-skills（广告审计整库总览）

- **一句话**：49 个投放审计型 skills：Google / Meta / Reddit / LinkedIn 广告诊断、SEO、AI 可见度审计，适合接投放代运营或做独立站获客的人（与 marketingskills 的文案/转化线互补）
- **核心用法**：
  1. `skills/` 下 49 个独立 SKILL.md 按需触发，每个 skill 都列明交付物（先跑 AI Visibility Audit 定基线）
  2. `ai-visibility-audit`：自动生成 30–50 个品类问句面板，测 ChatGPT / Claude / Gemini / Perplexity 里品牌 vs 竞品被引用率，输出引用源地图和修补清单
  3. `wasted-spend-finder` / `meta-ads-audit`：抓烧钱广告组的具体问题（频次/出价/创意疲劳），按动作清单逐项修
  4. 要读实时账户数据时接免费 Ryze MCP：`claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`
- **安装**：`cd ~/.claude/skills/ && git clone https://github.com/irinabuht12-oss/marketing-skills`（按 `skills/` 目录名逐个启用）
- **怎么用它搞钱**：接"投放审计"单——一次审计输出可见度评分卡 + 竞品引用源地图 + 修补动作清单，按次收费；AI 可见度是 2026 年新蓝海，信息差大
- **来源**：[irinabuht12-oss/marketing-skills](https://github.com/irinabuht12-oss/marketing-skills) · ⭐10207

### xhs-account-teardown（小红书账号拆解）

- **一句话**：丢一个小红书账号链接，自动抓主页扒封面逐张识图，按六问框架输出账号拆解报告+9:16 长图，适合做小红书获客/对标拆解的人
- **核心用法**：
  1. `python3 scripts/fetch_profile.py "<账号链接>" -o <工作目录>` 抓主页：profile.json + notes_list.json + 每篇笔记封面图（匿名可抓，零登录零 Cookie）
  2. 用视觉能力逐张识图：封面模板（栏目期号/钩子句/点睛句）、品类、客单价、橱窗销量，登记进封面目录表
  3. 带 token 的笔记链接可深度拆解：`python3 scripts/fetch_note.py` 拿全文+全部图片；拿不到的数据必须标"未获取"，严禁编造
  4. 按六问框架出《账号拆解报告.md》：每板块一句"一句话公式"，结尾"能抄的/抄不了的/最大的坑"三段；默认再出一张可分享的 9:16 长图
- **安装**：`git clone https://github.com/chenjin-cmd/xhs-account-teardown`（需 python3 + curl；宿主要会执行 shell、读图、写文件）
- **怎么用它搞钱**：接"对标账号拆解"单——别人还在手动截图，你一条命令出报告+长图；或做自己小红书起号前的调研
- **来源**：[chenjin-cmd/xhs-account-teardown](https://github.com/chenjin-cmd/xhs-account-teardown) · ⭐116

### xhs-product-picker（小红书虚拟产品选品）

- **一句话**：输入你的职业/技能背景，输出完整虚拟产品方案：定位+指南目录+引流款/利润款/旗舰款矩阵+7 天行动计划，适合想在小红书卖虚拟产品的人
- **核心用法**：
  1. 把仓库完整文件夹装进 Agent 的 skills 目录（不要只拷 SKILL.md，案例摘要和配置指南是配套）
  2. 告诉它你的背景：职业、技能、能持续输出什么——它按背景定产品定位
  3. 拿到三层产品矩阵：引流款（低价拉人）/利润款（主力变现）/旗舰款（高客单），每款给标题和指南目录
  4. 按 7 天行动计划执行：内容选题→首篇笔记→引流钩子→成交路径，一步步来
- **安装**：下载仓库 ZIP 解压，把 `xhs-product-picker` 完整文件夹复制到 Agent 的 skills 目录（或用平台的 Skill 导入功能）
- **怎么用它搞钱**：虚拟产品是小红书最低成本变现——零库存、边际成本为零；用它把自己的经验打包成可卖的指南/模板/课
- **来源**：[chensongyue10-design/xhs-product-picker](https://github.com/chensongyue10-design/xhs-product-picker) · ⭐146

### qiaomu-seo（SEO 全流程审计）

- **一句话**：网站 SEO 全流程 skill：技术审计、关键词意图、AI 搜索可见度（ChatGPT/Perplexity/AI Overviews），适合做独立站/内容站获客的人
- **核心用法**：
  1. 先定工作模式：advisory（只出方案）/ page（单页深挖）/ incident（流量掉了查因）/ migration（改版保权）/ experiment（AB 测 SEO）
  2. 按模块路由：技术审计读 audit-playbook、关键词读 keyword-content、AI 搜索读 ai-search——一次只读相关的，不全量灌
  3. 证据铁律：每个结论标"直接观察/合理推断/缺少证据"，绝不编造搜索量排名流量；排名收录 AI 引用一律不承诺
  4. 实施只做最小安全改动：改前拍快照、改后验证、保留回滚信息
- **安装**：`npx skills add joeseesun/qiaomu-seo`（同作者的 qiaomu-anything-to-notebooklm 已入库，内容转播客+SEO 成套用）
- **怎么用它搞钱**：接独立站 SEO 审计单；AI 搜索可见度是 2026 新需求，帮客户在 ChatGPT/Perplexity 里被引用
- **来源**：[joeseesun/qiaomu-seo](https://github.com/joeseesun/qiaomu-seo) · ⭐490

### xyskill 整库总览（中文商业操盘 48 skills）

- **一句话**：48 个中文商业 skills：私域运营、成交诊断、选品诊断、长内容切片、爆款复刻、公众号排版，一句 `/xy` 点名即用，适合做私域/内容/小生意的人
- **核心用法**：
  1. `npx -y skills add xyaz1313/xyskill -g --all` 装完，`/xy 新手入门` 开场
  2. 直接说事不用记名：`/xy 客户嫌贵不回消息`——路由按意图分发（每个 skill 首行自报家门）
  3. 获客线：xy-clip（直播逐字稿切短视频方案，零字新增硬约束）/ xy-replica（爆款结构复刻）/ xy-idea-desk（想法变选题）
  4. 变现线：xy-private-ops（私域运营）/ xy-close（成交诊断）/ xy-selection（选品诊断）/ xy-fde（接单报价）/ xy-biz-scan（商业诊断）
- **安装**：`npx -y skills add xyaz1313/xyskill -g --all`（支持 Claude Code/Codex/豆包/WorkBuddy）
- **怎么用它搞钱**：把私域操盘经验变成可调用工具——帮客户做账号诊断/选品/成交，按次收费；底层有 2.8 万条知识原子+333 概念节点背书
- **来源**：[xyaz1313/xyskill](https://github.com/xyaz1313/xyskill) · ⭐148

### anatomy（概念可视化演示）

- **一句话**：把"讲清楚一个技术概念"变成"造一台会动的机器"：生成带四色等距渲染、可交互、可动效的精美 SVG/HTML 解释图（悬停拆解、实时读数、WebGL 特效），适合写技术文档、做课程、做产品落地页的人
- **核心用法**：
  1. 先定尺寸再动手：Figure（40–80 零件，一个机制）/ Hero（80–150 零件）/ Epic（整车整厂级，只给 Hero 方案不直接做）——命名尺寸再开工
  2. 真实第一：先收齐要解释对象的真实数值和行为（尺寸、阈值、曲线），所有读数、动效、标注都从同一个模型驱动，绝不编造
  3. 发明机器：选一台"机制与概念一一对应"的机器（仪表、绘图仪、试车台），一句话说清"什么在动、动代表什么"；自带 8 个完整示例，先翻最接近的再开工
  4. 按工作流建造：列零件清单（40 起）→ 布世界坐标与相机（默认方位 45°/仰角 30°）→ 几何一次成型 → 从后往前画（painter's order）→ 装卡片框（标题/交互提示/实时读数）→ 加缓动动效
  5. 像批评家一样验：headless Chrome 截图 + `node build.mjs --audit` 归零 + line check 归零 + 4× 放大看每个接缝，迭代到"一眼是真东西"
- **安装**：`npx skills add wheresryan22/anatomy -g -a claude-code`（官方安装方式；也支持 OpenCode/Codex）
- **怎么用它搞钱**：接"技术解释图"定制单（产品落地页/白皮书/课程的可交互演示图，一张图抵十页文档）；或做付费技术课程的配图演示，一套工作流复用
- **来源**：[wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) · ⭐33133（2026-10-08 开源，5 天破 7000★，中英文社区反复推荐）

### xiaohongshu-ops-skill（小红书全链路运营）
- **一句话**：小红书全链路运营 skill：账号定位 → 选题研究 → 内容生产 → 发布执行 → 复盘修复，含 Viral Copy 链路（输爆款 URL 学封面 / 标题 / 正文结构）——适合想系统化做小红书获客的人。
- **核心用法**：
  1. 先定账号定位与内容方向，再跑选题产出 + 争议点挖掘
  2. 竞品 / 同类账号对标：扒爆款的封面 / 标题 / 正文结构
  3. Viral Copy 链路：输入爆款 URL，高贴合学习其结构并生成可发布近似结构笔记
  4. 发布后快速复盘：互动结构、评论回复、热点追踪
  5. 注意：默认走 OpenClaw 内置浏览器流程（profile="openclaw"），其他 agent 按 `references/xhs-runtime-rules.md` 配环境
- **安装**：`git clone https://github.com/Xiangyu-CAS/xiaohongshu-ops-skill`（含 knowledge-base + references + examples）
- **怎么用它搞钱**：接"小红书代运营"单：一套流程多账号复用；或自己起号做私域获客，选题 / 复盘环节标准化后边际成本极低。
- **来源**：[Xiangyu-CAS/xiaohongshu-ops-skill](https://github.com/Xiangyu-CAS/xiaohongshu-ops-skill) · ⭐2733

### guizang-social-card-skill（小红书图文/封面）
- **一句话**：文字秒变小红书竖版轮播图 + 公众号封面：28 套版式 / 10 套主题，直接转 PNG，还能做 Live Photo 动态卡片——适合做小红书图文号、公众号的人。
- **核心用法**：
  1. 输入文章 / 脚本 / 截图 / 产品笔记 / 字幕 / 照片，指定用途（小红书 3:4 轮播 / 公众号封面 / Live Photo）
  2. 按 28 套版式 × 10 套主题选风格（杂志风 / Swiss Style 可选）
  3. 输出封面 + 内容页成套卡片，直接转 PNG 发布；视频素材可做 Live Photo 拼图
  4. 产物放任务文件夹，不污染 skill 根目录
- **安装**：`git clone https://github.com/op7418/guizang-social-card-skill`
- **怎么用它搞钱**：接"小红书图文代做"单（封面 + 轮播图成套交付）；自己做图文号时，排版环节从 1 小时压到 5 分钟。
- **来源**：[op7418/guizang-social-card-skill](https://github.com/op7418/guizang-social-card-skill) · ⭐8665

### guizang-ppt-skill（杂志风演示稿）
- **一句话**：一句话生成杂志级排版的单文件 HTML 演示稿（横向翻页，含 WebGL 背景 / 演讲者视图 / 讲稿备注）：电子杂志 × 电子墨水 / 瑞士国际主义两套风格，适合做路演 / 方案 / 课程演示的人。
- **核心用法**：
  1. 一句话描述需求即生成，两种视觉基调二选一：风格 A 电子杂志 × 电子墨水（衬线 + 流体背景，人文 / 商业发布）、风格 B 瑞士国际主义（无衬线 + 网格点阵，信息驱动）
  2. 模板在 `assets/template.html`，主题色 / 布局查 `references/themes.md` + `references/layouts.md`
  3. 自带演讲者视图、观众屏同步、讲稿备注、章节幕封、数据大字报、图片网格
  4. 输出单 HTML 文件，手机 / 电脑直接打开演讲，不依赖 Office
- **安装**：`git clone https://github.com/op7418/guizang-ppt-skill`
- **怎么用它搞钱**：接"路演 PPT / 课程演示稿"单（杂志级排版是差异化卖点）；给自己的课程 / 方案做演示稿，交付质感直接拉高客单价。
- **来源**：[op7418/guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) · ⭐31754

### ppt-master（文档一句话变原生可编辑 PPT：课程课件/招商路演/客户方案）
- **一句话**：把 PDF/Word/网页/粘贴文本变成真正可编辑的原生 PPTX——真实形状、数据图表、母版、切换动画 + 讲稿旁白，还能出自播放讲解视频；适合要给客户出方案、做课程课件、跑招商路演的人。
- **核心用法**：
  1. 先路由再动手：SKILL.md 只定执行纪律——先跑 attribution_guard.py 完整性检查，再读 routing.md 选一条路线（生成新稿/美化旧稿/做模板/改原生 PPTX），一次只加载选定路线的文档，不混着读
  2. 生成新稿：给 PDF/Word/Markdown/链接或粘贴文本，agent 拆结构、定每页内容与配图，出原生形状 + 数据图表的 .pptx（不是图片拼贴）
  3. 美化与填模板：已有稿子走美化路线提质感；有公司模板走填模板路线，内容换新的、设计不串
  4. 旁白变视频：speaker notes 可转语音，做成带旁白的自播放讲解视频，一稿两用（路演 + 视频号）
  5. 模板复用：把定稿的品牌/风格/版式存成可复用的 Brand/Style/Layout/Deck 工作区，下次同客户直接套
- **安装**：`npx skills add hugohe3/ppt-master`（skill 装完后在装好的目录跑 `pip install -r requirements.txt`，需 Python 3.10–3.14）
- **怎么用它搞钱**：接"课程课件/招商路演 PPT 代做"单：客户给一堆资料，你交付可编辑成稿 + 旁白讲解视频，按页收费；或把自己的方法论沉淀成模板库，卖模板 + 代做服务。
- **来源**：[hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) · ⭐86904

### wewrite（公众号全流程）
- **一句话**：公众号写作一条龙 skill 套件（10 个 skills）：选题 → 任务书 → 初稿 → 改写 → 审稿 → 发布 → 数据复盘，带风格人格与质量门，适合做公众号 / 内容 IP 的人。
- **核心用法**：
  1. `wewrite-topic` 定选题 → `wewrite-write` 出文章任务书（目标读者 / 核心判断 / 最强反方）+ 主张证据 + 初稿
  2. `wewrite-rewrite` 改写、`wewrite-review` 过审稿质量门（`artifacts.article` 审稿通过后才生成）
  3. `wewrite-style` 定风格人格（`style.yaml` + personas，只控制表达偏好不覆盖事实）
  4. `wewrite-publish` 发布、`wewrite-stats` 数据复盘、`wewrite-visual` 配图
  5. 全程 `wewrite run` 管理任务状态，CLI 驱动
- **安装**：`git clone https://github.com/imraywang/wewrite && ./install.sh`
- **怎么用它搞钱**：接"公众号代运营"单（选题到发布全流程标准化）；自己做 IP 时，一人即编辑部。
- **来源**：[imraywang/wewrite](https://github.com/imraywang/wewrite) · ⭐3946

### vivy-yi/xiaohongshu-skills（小红书 139 技能知识库）
- **一句话**：139 个小红书运营技能的知识库（内容创作 / 账号运营 / 数据分析 / 电商转化 / 平台规则 9 大类全覆盖），适合想系统做小红书起号、带货的人
- **核心用法**：
  1. `/plugin marketplace add vivy-yi/xiaohongshu-skills` 后 `/plugin install xiaohongshu-complete-skills@xiaohongshu-skills`，139 个技能一次装好
  2. 先定目标再进分类：起号走 01-内容创作 + 02-账号运营，带货走 04-电商转化（选品 / 种草 / 销售漏斗 17 个技能）
  3. 每个技能都是独立 SKILL.md：理论框架 + 操作指南 + 常见错误 + 真实案例，直接照着执行
  4. 放量阶段用 07-营销推广（KOL / 广告 / 活动 / 预算）+ 08-增长策略（算法 / 变现 / 长期战略）
- **安装**：`/plugin marketplace add vivy-yi/xiaohongshu-skills` 后 `/plugin install xiaohongshu-complete-skills@xiaohongshu-skills`
- **怎么用它搞钱**：接小红书代运营 / 起号单：139 个技能就是现成 SOP，定位→内容→转化全链路可交付；自己做带货号，选品 + 种草 + 漏斗一条龙跑通
- **来源**：[vivy-yi/xiaohongshu-skills](https://github.com/vivy-yi/xiaohongshu-skills) · ⭐606

### AgriciDaniel/claude-seo（全栈 SEO 审计系统）
- **一句话**：26 个子 skill + 19 个专家 agent 并行的全栈 SEO 系统（技术 SEO / 内容 E-E-A-T / Schema / GEO / 本地 / 电商 / 国际化），适合做独立站、内容站靠搜索获客的人
- **核心用法**：
  1. `/plugin marketplace add AgriciDaniel/claude-seo` 后 `/plugin install claude-seo@agricidaniel-claude-seo`（需 Claude Code 1.0.33+）
  2. `seo-audit` 起手跑全站体检，输出按优先级排序的行动清单（每条建议都可测试验证）
  3. 内容线：`seo-content-brief` 按 E-E-A-T 生成内容简报再写；结构化数据走 `seo-schema`
  4. AI 搜索流量用 `seo-geo`，电商站加 `seo-ecommerce`，多语言站加 `seo-hreflang`
- **安装**：`/plugin marketplace add AgriciDaniel/claude-seo` 后 `/plugin install claude-seo@agricidaniel-claude-seo`
- **怎么用它搞钱**：接 SEO 审计 / 代运营单：26 个子 skill 并行出报告，一次审计即交付物，按月收 retainer；自己做利基站，GEO + 传统 SEO 双吃搜索流量
- **来源**：[AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) · ⭐36899

### zubair-trabzada/geo-seo-claude（GEO：AI 搜索优化）
- **一句话**：专攻 AI 搜索（ChatGPT / Claude / Perplexity / Gemini / Google AI Overviews）的 GEO 优化 skill，适合传统 SEO 流量被 AI 搜索分流的人
- **核心用法**：
  1. `curl -fsSL https://raw.githubusercontent.com/zubair-trabzada/geo-seo-claude/main/install.sh | bash` 一键安装
  2. `geo-audit` 先审站点在 AI 搜索里的可见度缺口
  3. `geo-citability` + `geo-llmstxt` 把内容改成 AI 愿意引用的格式（llms.txt、引用友好结构）
  4. `geo-brand-mentions` 做品牌提及——在 AI 搜索里品牌提及的相关性是外链的 3 倍
- **安装**：`curl -fsSL https://raw.githubusercontent.com/zubair-trabzada/geo-seo-claude/main/install.sh | bash`
- **怎么用它搞钱**：接"AI 搜索可见度优化"新品类单：传统 SEO 公司还没反应过来，GEO 是蓝海；给自己的产品做 GEO，被 ChatGPT / Perplexity 回答引用 = 免费精准流量
- **来源**：[zubair-trabzada/geo-seo-claude](https://github.com/zubair-trabzada/geo-seo-claude) · ⭐12493

### iannuttall/seo（自主 SEO 循环：接真实 Search Console 数据 + 程序化建站）
- **一句话**：不是审计清单，是让 agent 直接上手干 SEO 的执行层 skill：接你自己的 Search Console / GA / Bing 真实数据跑自主循环（找问题→改→28 天后验收），还能一步步搭程序化 SEO 站（Astro + Cloudflare）——适合靠搜索获客、想批量做利基站赚钱的人。
- **核心用法**：
  1. `npx -y seo` 装 CLI 后 `seo start`（30 秒装好并连上 agent）；`seo login` 连自己的 Search Console / GA（免费，数据是你自己的才准）
  2. `seo next --site <你的站>` 起手：它记住业务背景和问题清单，每次只给一步（先修挡收录的页、再提已有排名的页、再规划新页和外链），做完再跑 `seo next` 循环
  3. 查单页：`seo page --url <链接>` 看收录状态、查询词、真实用户核心网页指标；`seo report` 看整站体检，`seo index` 每周扫收录原因
  4. AI 搜索：`seo research` 查关键词 / SERP / 外链缺口 + 网站在 ChatGPT / Gemini / AI Overviews 里有没有被引用；`seo lint` 扫草稿里的 AI 味写法并给改法
  5. 程序化建站：`seo site new <文件夹>` 后按 `seo site guide` 一步步搭数据驱动的新站（Astro + Cloudflare），不要一次建一页对应一个搜索词，按搜索簇成组建页
- **安装**：`npx -y seo` 后 `seo start`（skill 文件在仓库 `skills/seo/SKILL.md`，也可直接取用）
- **怎么用它搞钱**：接 SEO 代运营：真实数据循环出报告 + 改站，一次审计即交付物、按月收 retainer；自己做程序化 SEO 利基站：批量建页吃长尾搜索流量，挂广告 / 联盟变现；或卖「AI 搜索可见度」体检（ChatGPT 引用检查是新品类）
- **来源**：[iannuttall/seo](https://github.com/iannuttall/seo) · ⭐699（SKILL.md 8.5KB 已核验；Apache-2.0；2026-12-08 推送；注：推翻 12-04 记观察先例——本轮重读完整 SKILL.md：与库内 claude-seo（审计方法论，26 子 skill）不同，这是执行层——接真实数据跑自主循环 + 程序化建站 + AI 答案引用检查；部分命令需 DataForSEO / Ahrefs（付费），Index My Site 按 $0.10/条计费，核心循环与爬虫免费）

### mvanhorn/last30days-skill（跨平台热源研究）
- **一句话**：AI agent 主导的跨平台热源搜索引擎（Reddit / X / YouTube / HN / Polymarket），按点赞和真金白银排序——不看编辑推荐、看市场投票，适合找选题、追热点的人
- **核心用法**：
  1. `npx skills add mvanhorn/last30days-skill -g`（或 `/plugin marketplace add mvanhorn/last30days-skill`）
  2. 直接问"过去 30 天 AI 视频领域最火的 10 个话题"，它跨平台抓取按热度排序返回
  3. 排序依据是 upvote / like / 真钱（Polymarket），不是编辑精选
  4. v3 pipeline，SKILL.md 是唯一真相源；GitHub Trending 日榜 #1
- **安装**：`npx skills add mvanhorn/last30days-skill -g`
- **怎么用它搞钱**：做"热点监测"服务：每天给客户或自己的账号输出热点选题清单；或做爆款选题预警，接单按月收费
- **来源**：[mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) · ⭐87626

### helloianneo/ian-xiaohei-illustrations（小黑手绘配图）
- **一句话**：把中文文章里的判断、流程、隐喻变成"小黑"白底手绘怪诞配图（16:9），适合写中文干货文章需要正文配图、又不想用俗套信息图的人
- **核心用法**：
  1. `git clone https://github.com/helloianneo/ian-xiaohei-illustrations.git`，把子目录装到 Codex
  2. 在 Codex 里说：`Use $ian-xiaohei-illustrations 为这篇中文文章设计并生成 5 张小黑怪诞正文配图`
  3. 核心不是"配一张图"：先理解文章的认知锚点，再把关键判断 / 流程画出来
  4. 视觉语言固定：小黑 IP + 纯白手绘 + 少量红橙蓝中文批注，形成个人识别度
- **安装**：`git clone https://github.com/helloianneo/ian-xiaohei-illustrations.git`（子目录装入 Codex）
- **怎么用它搞钱**：接公众号 / 小红书配图单：统一视觉 IP 的配图比通用 AI 生图更有辨识度；自己做内容时，怪诞手绘风是天然的点击率加成
- **来源**：[helloianneo/ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations) · ⭐13656

### rohunvora/x-research-skill（X 调研 agent）
- **一句话**：把 X API 包成 CLI 的调研 skill：在终端里搜帖、拉 thread、监控账号，适合做竞品监测、热点追踪、选题调研的人
- **核心用法**：
  1. `git clone https://github.com/rohunvora/x-research-skill.git x-research` 到 `.claude/skills`（需 X API key）
  2. 按互动排序搜帖 + 时间过滤 + 噪音去除，一次拿到干净的调研结果
  3. watchlist 监控指定账号，cache 避免重复烧 API 钱
  4. 每次搜索显示花费，成本透明
- **安装**：`git clone https://github.com/rohunvora/x-research-skill.git`（需 X API key）
- **怎么用它搞钱**：接"竞品 / 舆情监测"单：给客户搭 watchlist，每日输出监测简报按月收费；自己做号时，用它追对标账号的爆款
- **来源**：[rohunvora/x-research-skill](https://github.com/rohunvora/x-research-skill) · ⭐1256

### sergebulaev/x-skills（X 营销工具集）
- **一句话**：20 个 X 营销 skills：按指定口吻写推文 / Thread / 回复、剔除 AI 味，适合在 X 上做内容获客的人
- **核心用法**：
  1. `/plugin marketplace add sergebulaev/x-skills` 后 `/plugin install x-skills@x-skills`（MIT）
  2. 20 个 skills 各管一摊：推文写作、Thread 展开、回复、营销话术
  3. 写出的东西先过"去 AI 味"处理再发，口吻可指定
  4. 支持 Publora 发布流程；与库内 sergebulaev/tiktok-skills（TikTok 向）是不同 repo，不重复
- **安装**：`/plugin marketplace add sergebulaev/x-skills` 后 `/plugin install x-skills@x-skills`
- **怎么用它搞钱**：接 X 代运营单：20 个 skills 就是 SOP，内容生产标准化；自己做英文获客时，一人即小编
- **来源**：[sergebulaev/x-skills](https://github.com/sergebulaev/x-skills) · ⭐230

### ponyodong2026/ponyo-cover-anchor-system（小红书封面锚点）
- **一句话**：小红书 / 公众号封面"信息密度 × 视觉锚点"生成系统：3 秒内让用户判断"这条和我有没有关系"，适合封面点击率上不去的人
- **核心用法**：
  1. 输入主题、目标人群、内容类型，输出推荐封面模板 + 锚点位置 + 配色 + 字重层级
  2. 直接生成可用于 ChatGPT Image 2 / DALL-E 的成品封面提示词
  3. 数字型 / 冲突型 / 情绪型模板按内容类型自动推荐
  4. 生成的封面不硬塞作者水印，可换自己的账号署名
- **安装**：`git clone https://github.com/ponyodong2026/ponyo-cover-anchor-system.git`（SKILL.md 喂给 Agent 用）
- **怎么用它搞钱**：接封面设计单：按"3 秒决策"方法论出封面，比纯美工更有说服力；自己做号时，封面点击率是最便宜的流量杠杆
- **来源**：[ponyodong2026/ponyo-cover-anchor-system](https://github.com/ponyodong2026/ponyo-cover-anchor-system) · ⭐241

### JimLiu/baoyu-skills（宝玉 20+ 效率 skills）
- **一句话**：宝玉 (@dotey) 分享的 20+ 日常工作效率 skills（含封面图、文章插画等内容生产向），适合想抄"顶流博主工作流"的人
- **核心用法**：
  1. `npx skills add jimliu/baoyu-skills`，但别全装——只装需要的，省 context
  2. 内容生产向：`baoyu-cover-image` 做封面、`baoyu-article-illustrator` 配文章插画
  3. 每个 skill 独立目录，可单独拷到项目的 `.agents/skills` 按需用
  4. 与已下架的 jimliu/baoyu-design（Claude Design 本地运行，仓库 404，见 v4.9 日志）是不同 repo，不重复
- **安装**：`npx skills add jimliu/baoyu-skills`（按需单装）
- **怎么用它搞钱**：学顶流的内容生产管线：封面 + 插画 + 效率工具一套，复制到自己的内容业务里降本；或照着它的 skill 结构给自己定制专属 skills
- **来源**：[JimLiu/baoyu-skills](https://github.com/JimLiu/baoyu-skills) · ⭐28728

### Jakeschincariol/instagram-agent-skill（Instagram 账号全链路）
- **一句话**：13 个 skill 运营 Instagram 账号：按 26 个钩子公式写 Reels 并打分、找本赛道真爆款 Reels、主页 100 分制诊断改写、周计划，还自带去 AI 味 humanizer——适合做 IG 引流/带货/出海获客的人
- **核心用法**：
  1. `git clone https://github.com/Jakeschincariol/instagram-agent-skill.git && cp -r instagram-agent-skill/skills/ig-* ~/.claude/skills/`
  2. 先跑主页诊断 skill：0-100 打分，逐项改写 bio 和置顶——主页是转化页
  3. 写 Reels 脚本：给主题，AI 按 26 个钩子公式写并打分，烂钩子不开拍
  4. 文案先过自带 humanizer：去破折号、去 AI 味词汇、去隐形水印字符，再过 5 项检查
  5. 每周跑一遍周计划 skill：固定节奏出 Reels，不断更
- **安装**：`git clone https://github.com/Jakeschincariol/instagram-agent-skill.git && cp -r instagram-agent-skill/skills/ig-* ~/.claude/skills/`
- **怎么用它搞钱**：IG 带货/引流：Reels 钩子公式+主页诊断是涨粉两件套；或接"IG 账号代运营"，周计划+文案流水线化交付
- **来源**：[Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) · ⭐14410

### Jakeschincariol/founder-skill（创业想法验证）
- **一句话**：11 个 skill 在花大钱之前验证生意：董事会（Hormozi/Thiel/Jobs 框架）挑刺、营销总监定打法、CFO 算真实利润率、100 个买家代理跑购买场景——适合想搞副业/创业但怕踩坑的人
- **核心用法**：
  1. Claude Code 里 `/plugin marketplace add Jakeschincariol/founder-skill` 再 `/plugin install founder-skill@founder-skill`
  2. founder-board：把商业想法丢给"董事会"，按三位大佬的框架挑刺
  3. founder-consumer：起 100 个目标客户画像的买家代理，跑 100 个购买场景，看真实付费意愿
  4. founder-cfo + founder-pricing：算真实利润率和定价，不赚钱的当场毙掉
  5. 通过验证的才进 founder-launch 流程——省下几万块试错费
- **安装**：Claude Code 里 `/plugin marketplace add Jakeschincariol/founder-skill` 后 `/plugin install founder-skill@founder-skill`
- **怎么用它搞钱**：副业立项前先验证——100 买家代理≈免费用户访谈；或做"商业 idea 验证"咨询，按项目收费帮人省试错钱
- **来源**：[Jakeschincariol/founder-skill](https://github.com/Jakeschincariol/founder-skill) · ⭐7135

### marswaveai/skills（一稿多发：ListenHub 内容复用包）
- **一句话**：ListenHub.ai/ColaOS 官方 skill 包：一稿多发是核心用法——一个链接拆成播客/解说视频/幻灯片/TTS 配音/图文成套出，外加声音克隆/AI 配乐——适合做小红书起号、多平台分发的人（@xoyif63862452《小红书起号：7 个 Skill 搞定运营流水线》推荐的一稿多发环节）
- **核心用法**：
  1. `npx skills add marswaveai/skills` 一行装好（MIT）
  2. 一稿多发：长图文/链接→小红书图文+短视频口播稿+播客+封面成套出，注意按平台调性调长度（小红书要短）
  3. `/podcast` 做单人/对谈/辩论播客，`/explainer` 做解说视频，`/slides` 出幻灯片
  4. `/voice-clone` 克隆自己音色成 reusable speaker，多条内容同一声音
  5. 先跑通"找资料→一稿多发→去 AI 味"最小闭环，再叠自动化（@xoyif63862452 方法论：别一次装七个）
- **安装**：`npx skills add marswaveai/skills`（需 ListenHub.ai 账号）
- **怎么用它搞钱**：做小红书/多平台起号代运营：一稿多发把"一篇稿磨三小时"压到"三十分钟量级"+多平台铺（@xoyif63862452）；或做播客/解说代做单，声音克隆是复购钩子
- **来源**：[marswaveai/skills](https://github.com/marswaveai/skills) · ⭐83

### social-auto-upload
- **一句话**：视频/图文一键分发 6 大平台（抖音/小红书/视频号/TikTok/YouTube/B 站）：统一 CLI + 18 个 Agent Skills，Codex/OpenClaw/Claude Code 直接调用——适合做内容矩阵、多平台分发的人。
- **核心用法**：
  1. `sau_commands/` 里每个平台独立命令，`uploader/` 走发布流程，日常用 GitHub Release 稳定版
  2. Agent 调用：仓库提供 18 个 skills（如 douyin-upload），skills.sh 可查，按平台装
  3. 发布=一条命令：视频+标题+标签一次推多平台；CHANGELOG 跟踪各平台接口变更
  4. 先小号实测再上矩阵号：各平台风控规则不同，分开发布节奏
- **安装**：`npx skills add dreammis/social-auto-upload`（MIT；详见仓库 README 的平台对照表）
- **怎么用它搞钱**：内容矩阵的"最后一公里"：一条视频 6 平台同步发，吃满各平台流量补贴；或打包成"代发服务"按账号收费
- **来源**：[dreammis/social-auto-upload](https://github.com/dreammis/social-auto-upload) · ⭐17816（2026-10-23；MIT）

### gzh-design-skill
- **一句话**：把 Markdown 一键排成能直接粘进公众号编辑器的精致 HTML：6 套精选主题+主题生成器，自动章节编号、引言卡片、代码块、作者签名——适合写公众号的人。
- **核心用法**：
  1. 触发：说"公众号排版"或丢 md/docx/pdf/纯文本（非 md 先自动归一化）
  2. 选主题：按题材自动推荐（教程→摸鱼绿、深度分析→红白色系、设计评论→石墨极简风…），一步确认；不满意可按描述/参考图生成自定义主题存本地复用
  3. 组件全从 `references/` 主题库取（引言卡/章节标题/正文标记/签名），不手写 HTML，保证粘贴后样式不丢
  4. "直接排/一键"进全自动模式：自动推断结构+选主题+校验，交付附决策说明
- **安装**：`git clone https://github.com/isjiamu/gzh-design-skill.git`
- **怎么用它搞钱**：接公众号排版/代运营单：一篇文章的排版从半天压缩到几分钟；或做"排版工作台"服务按篇收费
- **来源**：[isjiamu/gzh-design-skill](https://github.com/isjiamu/gzh-design-skill) · ⭐4694（2026-10-23；⚠️ AGPL-3.0 copyleft 许可：自用/内部分发没问题，对外提供网络服务需注意传染条款）

### md2wechat-skill
- **一句话**：面向 AI Agent 的公众号创作与发布 CLI：Markdown 排版、AI 配图、预览与草稿创建一条龙，还支持 humanize 去 AI 味和标题建议——适合把公众号当获客渠道的人。
- **核心用法**：
  1. 意图路由：排版/预览/草稿用 `convert`、`preview`；封面/信息图用 `generate_cover`/`generate_infographic`；标题用 `title suggest`
  2. 先 `md2wechat themes list --json` 看主题和版式，不猜配置
  3. `convert --draft` 直接推进公众号草稿箱；知乎/CSDN/头条草稿走浏览器流程
  4. 写作用 `write`/`humanize` 去 AI 味，`advise` 做发布前诊断
- **安装**：`git clone https://github.com/geekjourneyx/md2wechat-skill.git`（skills/ + platforms/openclaw 双入口）
- **怎么用它搞钱**：公众号矩阵的内容生产管线：写→排→配图→进草稿全自动，日更号的人力成本砍半
- **来源**：[geekjourneyx/md2wechat-skill](https://github.com/geekjourneyx/md2wechat-skill) · ⭐3866（2026-10-23；⚠️ 非 OSI 开源许可（Source Available/BSL 变体）：个人学习可用，商用/对外服务受限，用前请读 LICENSE）

### ecommerce-image-skills
- **一句话**：12 个电商出图 Agent Skill：丢一张手机随手拍，Claude Code/Codex/Cursor 按平台规则出白底主图、场景图、卖点图、A+、模特图、大促 Banner、小红书封面、淘宝详情长图——适合跨境卖家/电商运营。
- **核心用法**：
  1. 一行安装：`npx skills add xianyu110/ecommerce-image-skills`（Claude Code/Codex/Cursor 通用）
  2. 丢商品照片：每个 skill 先锁定产品身份（形状/颜色/Logo/文字）再进提示词，防"图好看但产品被改"
  3. 按平台选 skill：amazon-white-background（白底主图+检查修复脚本）、lifestyle-scene、model-try-on、selling-point-infographic、sale-banner（多平台尺寸预设）、xiaohongshu-cover、taobao-detail-long-image、ecommerce-listing-suite（整套调度入口）
  4. 出图三路：agent 自带生图工具 / 配 GPTIMAGE_API_KEY 用 `scripts/generate.py` / 都没有就输出最终提示词+在线运行链接
- **安装**：`npx skills add xianyu110/ecommerce-image-skills`（MIT；生图走 GPT Image 2.5，需配 API 或用 agent 自带工具）
- **怎么用它搞钱**：接电商出图单：随手拍→全套 Listing 图，一单多图；跨境卖家多国站点复用同一套流程
- **来源**：[xianyu110/ecommerce-image-skills](https://github.com/xianyu110/ecommerce-image-skills) · ⭐258（2026-10-22；MIT，仓库有真实出图画廊）

### kiki-lgtm-dot/light-retro-collage-xiaohongshu-skill（轻复古拼贴风小红书知识图文）
- **一句话**：把关键词/文章/截图/文档变成一套 4–12 页 3:4 小红书知识图文：选题澄清→联网查证→写文案→生成轻复古拼贴插画→动态排版→四维质检，全链路半自动——适合做小红书知识号、想批量出图文的人。
- **核心用法**：
  1. 定选题：说清主题和受众；有歧义先澄清，不带着模糊选题开工
  2. 先查证再写：每个核心观点配两个独立来源，时效/专业内容不许凭记忆写
  3. 批计划：给出 4–12 页、每页一句话目的，确认页数和版式（文字中心/插画中心）
  4. 写文案：每页一个主论点，配文+话题≤200 字；禁用"赋能/颠覆"类 AI 腔
  5. 出图排版：1080×1440 画布，暖象牙纸+低饱和包豪斯色+钴蓝点缀；文案先定稿，插画不抢字
- **安装**：`git clone https://github.com/kiki-lgtm-dot/light-retro-collage-xiaohongshu-skill.git "$HOME/.agents/skills/generate-light-retro-collage-xhs-notes" && cd "$HOME/.agents/skills/generate-light-retro-collage-xhs-notes" && python3 -m pip install -r scripts/requirements.txt && python3 scripts/self_test.py`
- **怎么用它搞钱**：接小红书知识图文代做单（选题到成图一条龙，按套收费）；或自己起知识号批量产图文吃平台流量
- **来源**：[kiki-lgtm-dot/light-retro-collage-xiaohongshu-skill](https://github.com/kiki-lgtm-dot/light-retro-collage-xiaohongshu-skill) · ⭐25（2026-10-24；Apache-2.0，README+SKILL.md+scripts/tests 全套）

### Irixil/xiaohongshu-skill（小红书知识图解+长文排版发布）
- **一句话**：两种模式：①把杂乱素材变成选题严选的小红书知识图解（Gate 0–5 流程）；②把已确认的长文完整排版成小红书长文（封面/原生分页/原创与 AI 声明/话题 Tag/发布核验），母稿保护不被反向覆盖——适合有长文要发小红书、做知识图解的人。
- **核心用法**：
  1. 先选模式：新做图解走 Gate 0–5；已有文章直接走长文排版发布流
  2. 选题严选：从素材里挑最小可用的一个 idea，给出 3 个可发布角度并推荐最优
  3. 母稿保护：用户确认过的文字稿是唯一母稿，排版只改派生文件，不改标题正文标点
  4. 发布有门：排版只许保存草稿；"审核后再发"必须等批准；明确说"直接发布"才提交
- **安装**：`git clone https://github.com/Irixil/xiaohongshu-skill.git`，把目录加入 Codex/agent 的 Skills 目录
- **怎么用它搞钱**：接"公众号/知乎长文转小红书"代发单；知识图解模式适合做科普号批量出卡片
- **来源**：[Irixil/xiaohongshu-skill](https://github.com/Irixil/xiaohongshu-skill) · ⭐22（2026-10-24；⚠️ 仓库无 LICENSE 声明，商用前先确认授权）

### kangarooking/x-skills（X 推文创作全链路：收集→筛选→创作→草稿箱）
- **一句话**：中文 X 账号的内容创作流水线：4 轮搜索收集素材→多维打分筛选选题→意图路由写推文→只发到草稿箱等你点头，适合做 X 账号、想把推文变成固定流程的人
- **核心用法**：
  1. 克隆后把 x-collect/x-filter/x-create/x-publish 复制或软链到 ~/.claude/skills/
  2. 首次跑 /x-create 建人设档案：领域、目标受众（中文/英文/双语）、人设风格
  3. /x-collect [话题] 4 轮深度搜索收集素材，/x-filter 多维加权打分 + 负样本过滤 + 多样性衰减筛选题
  4. /x-create 按意图路由（收藏/转发/讨论）选创作模式，默认出 A/B 两个版本 + Critic 自检，低于阈值自动重写一次，并强制过一遍 humanize 去 AI 味
  5. /x-publish 只发到 X 草稿箱 + 事件记录（JSONL），人工点头后才真发；正/负样本库做反馈闭环
- **安装**：`git clone https://github.com/kangarooking/x-skills.git`，把 x-collect/x-filter/x-create/x-publish 复制或软链到 ~/.claude/skills/（README 官方安装方式）
- **怎么用它搞钱**：接 X 账号代运营/推文代写单（选题→成稿→草稿箱一条龙，按周交付）；或自己做 X 矩阵号，选题库与反馈闭环越用越准
- **来源**：[kangarooking/x-skills](https://github.com/kangarooking/x-skills) · ⭐372

### sharbelxyz/x-bookmarks（X 收藏夹变行动清单）
- **一句话**：把 X 收藏夹从“存了不看”变成可执行的工作：拉取最新收藏→按话题分类→每条给可执行的行动建议，还能定期出摘要
- **核心用法**：
  1. 装成 OpenClaw skill：`openclaw skill install x-bookmarks`（拉取需 bird CLI 或 X API v2）
  2. 直接说“check my bookmarks”：自动拉取最新收藏，按话题分类（crypto/AI/marketing/tools 等）
  3. 每条不止给摘要，给行动：如“克隆这个仓库实测并搭好”这类 agent 可直接干的事
  4. 常用口令：bookmark digest 出分类摘要、what did I bookmark this week 按时间过滤、find patterns 找反复收藏的方向、clean up old bookmarks 清理过期收藏
  5. 定时摘要：设每日/每周 cron，自动查新收藏、分类并投递摘要
- **安装**：`openclaw skill install x-bookmarks`（需 bird CLI 或 X API v2 拉取收藏）
- **怎么用它搞钱**：接“信息整理/选题挖掘”服务：客户的收藏夹定期变成选题库+行动清单；或自己用收藏夹养选题，收藏方向就是市场信号
- **来源**：[sharbelxyz/x-bookmarks](https://github.com/sharbelxyz/x-bookmarks) · ⭐294

### Jakeschincariol/x-agent-skill（X 账号全流程：21 钩子公式+分析审计）
- **一句话**：11 个 Claude skills 跑通一个 X 账号：21 钩子公式写帖、线程、回复、主页评分、周计划、分析审计，另带 9 个实测工具，写完必须你点头才发
- **核心用法**：
  1. `git clone https://github.com/Jakeschincariol/x-agent-skill.git`，把 skills/x-* 复制到 ~/.claude/skills/（或在 Claude 里粘贴仓库链接安装，确认 /x-post 可用）
  2. 创作走 virality skill：找 niche 里真正跑赢的帖子，拆成钩子/结构/形式，再按你的声音和受众复刻赢家
  3. 9 个工具兜底：按 X 的计数法数字符（链接算 23、emoji 算 2）、发前给首句打分、长稿切成合规线程、读 X 公开排序代码看本周奖励什么
  4. 分析审计读你的 Analytics 导出：按内容类型比曝光/互动/回复/分享，每个结论都标样本量，不凭一两篇爆款下结论
  5. 铁律：Nothing is posted until you approve it——skills 只写，你发
- **安装**：`git clone https://github.com/Jakeschincariol/x-agent-skill.git` 后 `cp -r x-agent-skill/skills/x-* ~/.claude/skills/`（README 官方安装方式）
- **怎么用它搞钱**：接 X 账号代运营单（钩子+线程+周计划+复盘一条龙）；或用分析审计给客户出“什么内容真有效”的复盘报告，按次收费
- **来源**：[Jakeschincariol/x-agent-skill](https://github.com/Jakeschincariol/x-agent-skill) · ⭐159

### jackbauerxu/workbuddy-xhs-skills（小红书冷启动 10 件套：0→1000 粉）
- **一句话**：小红书从 0 粉到 1000 粉的方法拆成的 10 个 WorkBuddy / Claude / Codex skill：6 个管运营（变现倒推定位、低粉爆款对标、账号档案、选题库、去 AI 味合规、排期复盘）+ 4 个管出图（视觉分流、3:4 封面锚点、材质解释图、小黑插画）——适合小红书冷启动、不知道先做哪一步的人
- **核心用法**：
  1. 克隆后 `cp -R wb-xhs-* ~/.claude/skills/`（Codex 则放 ~/.codex/skills/），自然语言触发对应 skill
  2. 先走变现倒推定位（wb-xhs-monetization-backsolve）：先定卖什么，再定账号定位——X 评论区共识：这是最难、也最先要做的一步
  3. 低粉爆款对标（wb-xhs-low-follower-pattern）找同量级可复制的爆款，不抄大号；选题库（wb-xhs-topic-bank）管选题，封面锚点（wb-xhs-cover-anchor）管 3:4 封面
  4. 成稿前过一遍去 AI 味合规（wb-xhs-humanize-compliance），排期复盘（wb-xhs-schedule-review）定期复盘；每个 skill 执行需外部程序的步骤前会先自查工具版本
- **安装**：`git clone https://github.com/jackbauerxu/workbuddy-xhs-skills.git && cp -R workbuddy-xhs-skills/wb-xhs-* ~/.claude/skills/`
- **怎么用它搞钱**：接小红书冷启动代运营 / 陪跑单：10 件套 = 10 个交付节点，变现倒推定位是高价咨询点；或做自己的小红书号，0→1000 粉路径可复用
- **来源**：[jackbauerxu/workbuddy-xhs-skills](https://github.com/jackbauerxu/workbuddy-xhs-skills) · ⭐63（2026-08-01 推送；⚠️ 暂无 LICENSE；X 原帖 @NFTCPS 2026-10-30 21:14 北京，5,064 浏览 / 80 赞 / 66 收藏；@shanyanggm 100,475 浏览帖亦引用同一链接）

### JuneYaooo/xhs-writer-skill（小红书笔记生成器：卡片组 / 视频稿 + 落盘）
- **一句话**：把主题 + 可选素材（文字 / 图片 / 视频）做成一套小红书图文卡片组或一段带分镜的视频稿，配 caption + hashtags，落盘到 output/小红书/——适合要批量出小红书图文 / 视频稿的人
- **核心用法**：
  1. 装 skill，说“写小红书 / 做小红书笔记 / 小红书种草”即触发；先过 Intake（一次问完主题 / 目标读者 / 核心观点 / 输出形态）
  2. 图文帖：3–9 张 9:16 竖版卡片（cover + content × N + ending），每张 ≤80 字中文；视频帖：15–90 秒竖屏脚本 + 封面卡，分镜写进 meta.json.shots（视频合成不做）
  3. 5 大原则：真实素材优先（项目截图 / 对比图 / 演示图 > 纯 AI 生图）、卖点公式定优先级、素人感设计（纯色背景 + 大 emoji + 口语化 > 品牌宣传风）、痛点导向（说能解决什么问题 > 堆功能）、快速迭代（V1 60 分 → 反馈 → V2 70 分 → 持续优化）
  4. 长文原稿只是中间产物，caption 只是发布配文；读者看的是卡片组或短视频
- **安装**：`git clone https://github.com/JuneYaooo/xhs-writer-skill.git && bash xhs-writer-skill/install_as_skill.sh`
- **怎么用它搞钱**：接小红书图文 / 种草代写单：卡片组 + caption + hashtags 一次交付，落盘目录就是交付物；或给自己的小红书号日更，同一流程换主题即出新帖
- **来源**：[JuneYaooo/xhs-writer-skill](https://github.com/JuneYaooo/xhs-writer-skill) · ⭐242 Apache-2.0（2026-04-25 推送；X 原帖 @shanyanggm 2026-10-30 10:08 北京，100,475 浏览 / 2,092 赞 / 2,134 收藏）

### yuwen-cool/yuwen-publish-precheck（发布前审稿：哪句踩线、依据哪条规则、给能直接用的改法）

- **一句话**：发抖音/小红书/视频号前先让 AI 审一遍口播稿/文章/图文笔记/字幕/封面文字：逐平台结论（可发/改后可发/不建议发）＋原文位置＋规则依据＋可直接替换的修复稿——适合靠发内容吃饭、不想因一句话限流删帖的人
- **核心用法**：
  1. 先建档：平台/领域/商业模式一轮问完写进个人档案（不想建也照常服务）；结论取决于内容身份，缺了会判错方向
  2. 走主流程：词面预检→逐条判定（词面命中只是线索，违规与否看语境、商业属性、主张对象）→先审后改，修复保住口吻、钩子、信息量，只动真正越线的部分
  3. 每个"必改"项都引用原文位置和规则编号，规则文档每条附 80+ 官方原文引文与链接；改稿后复检通过才给发布前检查单
  4. 被限流/删除/处罚后走复盘归因；误报、盯词、行业敏感词沉淀进个人规则库，越用越准；可导入自有违禁词表
  5. 硬边界：不承诺 100% 过审；绝不给谐音、错字、拆字、emoji 替换等绕审手段；审核到检查单为止，不代点发布
- **安装**：`git clone https://github.com/yuwen-cool/yuwen-publish-precheck.git ~/.cursor/skills/yuwen-publish-precheck`（README 官方安装方式；海外平台内容审核、起号涨粉、写稿本身不在服务范围）
- **怎么用它搞钱**：接"发前审稿"单：按条收费帮账号过审前把关；或自己做矩阵号时批量审稿，少一次删帖就省一次起号成本
- **来源**：[yuwen-cool/yuwen-publish-precheck](https://github.com/yuwen-cool/yuwen-publish-precheck) · ⭐841 MIT

### huangbai-AI/guoshen（过审：语音＋字幕＋画面三路联合预检）

- **一句话**：对成片视频做发布前风险预检：联合语音转写、字幕、画面文字三路证据，按小红书/抖音/B 站/视频号动态规则输出定位与改法——适合发视频前想知道"第几秒哪句话哪个画面会踩线"的人
- **核心用法**：
  1. 拿实际文件审原件：提取全部音轨、内嵌/外部字幕、全画面文字；有字幕也独立转写语音，不互相覆盖
  2. 按平台选规则：脚本按平台 ID 与审核日期生成通用＋单平台规则上下文；无法取得官方正文、过期、区间不明时列缺口，不拿搜索摘要当现行全文
  3. 三路联合核查：语义通读完整转写与画面文本，逐平台核条件、例外、事实、来源；短暂闪帧、滚动、拆分文字加密扫描；画面命中给首末帧与位置变化，语音与字幕时间分别记录
  4. 输出目标平台结论（明确风险/需复核/按要求修改/未发现明显问题/未检查）＋时间原文＋来源条款＋改法；不给通过率，不按低播放猜限流，不建议拆字谐音绕审
  5. 卡审复盘：凭平台通知原文、失败环节、提交日期做归因；案例可经授权提交共建，未经授权不上传原视频与对话
- **安装**：`git clone https://github.com/huangbai-AI/guoshen.git ~/.codex/skills/guoshen`（本地提取需 Python、FFmpeg、whisper.cpp；画面文字识别用 macOS Vision；任务后询问点 Star 需用户明确授权才执行）
- **怎么用它搞钱**：接"成片过审预检"单：按条收费帮客户在发布前定位风险帧；或自己发视频前批量预检，少一次下架就少一次流量损失
- **来源**：[huangbai-AI/guoshen](https://github.com/huangbai-AI/guoshen) · ⭐191 MIT

### ziguishian/xhs-visual-director-skill（小红书图文视觉导演：风格＋结构＋逐页构图＋审查）

- **一句话**：小红书图文的"视觉导演"：把选题/草稿/截图/产品图变成完整图文视觉方案——内容定位、风格选择、页面结构、逐页构图、图像生成提示词、一致性母版、审查清单一条龙——适合想让小红书图文"一眼高级、值得收藏"的人
- **核心用法**：
  1. 给选题/观点/草稿/截图/参考图，skill 先判断内容任务与传播目标，再选视觉风格（风格依据读 style_system）
  2. 按封面/内页/结尾页结构规划整套图文：信息层级、每页视觉构图、图像生成提示词，整套先定统一视觉母版保一致性
  3. 默认交付图片文件：先生成 1 张视觉确认图，确认后再批量生成最终图；完整规划默认先问 10 个澄清问题（明确说"不要提问"才跳过）
  4. 用审查清单自检高级感与可读性：页面是否高级、是否可读、是否有收藏价值，不过关返修
  5. 附带输出标题、正文、标签、评论区引导，图文与文案一次成套
- **安装**：把 `xhs-visual-director-skill/skill/` 作为 Skill 目录使用（内含 SKILL.md；根目录 docs/templates/examples 为维护资料）
- **怎么用它搞钱**：接"小红书图文代做"单：视觉方案＋成图一次交付；或自己做图文号时把"风格/结构/审查"标准化，多账号复用同一套母版
- **来源**：[ziguishian/xhs-visual-director-skill](https://github.com/ziguishian/xhs-visual-director-skill) · ⭐1689 MIT

### launch（产品发布全案：五段式＋ORB 渠道＋Product Hunt 打法）

- **一句话**：产品发布全案 skill：先过 SLC 就绪门再动手，按 ORB 渠道框架（自有/租用/借用）分流，五段式推进（内部→Alpha→Beta→早鸟→正式），配 Product Hunt 打法与发布日检查表——适合独立开发者、做产品的人
- **核心用法**：
  1. 先过 Readiness Gate：按 SLC 自检——只做一件事（Simple）、用户愿意主动用（Lovable）、在这个范围里是完整体验（Complete）；没过关先砍范围再发，别等"完美上线"
  2. 按 ORB 分渠道：自有渠道（邮件列表/博客/社群）为归宿，租用（X/YouTube/Reddit/应用商店）与借用（嘉宾内容/合作/演讲/KOL）为放大器，所有流量最终导回自有渠道
  3. 五段式推进：内部发布（团队先用）→Alpha（小范围种子用户）→Beta（扩大验证）→早鸟（waitlist 预热）→正式发布，每段有明确目标与反馈回收
  4. Product Hunt 单独打法：按 pros/cons 与成功清单准备（上线时机、Hunter、首评），配发布日三段检查表（Pre-Launch/Launch Day/Post-Launch）
  5. 发布后不停：按优先级排下一次宣布（功能/更新/数据），每次发布复用同一套流程，势头复利
- **安装**：`npx skills add coreyhaines31/marketingskills --skill launch`
- **怎么用它搞钱**：接"产品发布代操"单：一次发布=Product Hunt 榜单＋Show HN＋X 帖＋Reddit＋Medium＋邮件全套资产；或自己做产品时，每次发版都是一次获客，不再裸奔上线
- **来源**：[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) · ⭐68486

### aso-appstore-screenshots（App Store 高转化截图生成）

- **一句话**：读代码库挖出 3–5 个真正让人点下载的核心卖点，配模拟器截图、用 Nano Banana Pro 生成 App Store 高转化截图（Apple 官方尺寸）——适合独立 iOS 开发者、接应用商店视觉单的人
- **核心用法**：
  1. 先查记忆（RECALL）：每阶段状态都存档，断点续跑，不用从头来
  2. 卖点挖掘（最关键）：深读代码库（界面/模型/内购/订阅），只留 3–5 个核心卖点，配目标受众与使用场景，逐条与用户确认
  3. 截图配对：收集模拟器截图，逐张评 Great/Usable/Retake，不合格的给重拍指导；每张截图配一个卖点，确认配对
  4. 两段式生成：先出骨架（scaffold）再增强（enhance），首张定模板、后续复用；自动定品牌色，按 App Store Connect 尺寸输出
  5. 每阶段存档：卖点/截图/配对/品牌色/成图全部进记忆，随时可改一张重生成
- **安装**：`npx skills add adamlyttleapps/claude-skill-aso-appstore-screenshots`（另需 Pillow；生成步骤用 Nano Banana Pro，走 Gemini MCP；标题字体为 SF Pro Display Black）
- **怎么用它搞钱**：接"App Store 截图设计"单：独立 iOS 开发者最烦做这个，按套收费、当天交付；原作者称这是他变现最直接的一个 skill
- **来源**：[adamlyttleapps/claude-skill-aso-appstore-screenshots](https://github.com/adamlyttleapps/claude-skill-aso-appstore-screenshots) · ⭐1877

### proposal-writer（客户提案/报价单：当天发、三档价）

- **一句话**：把发现电话笔记或客户邮件变成当天就能发的完整提案：客户原话写"项目理解"打头，方案、范围、时间线、三档报价、条款一次成型——适合接单的 agency、自由职业者、咨询/开发/服务型生意
- **核心用法**：
  1. 动笔前收齐 6 类输入：客户与业务、客户原需求、推荐方案、价格区间、时间线、语气（新客/老客、正式/随意）
  2. "项目理解"最重要：用客户自己的话复述问题（"你提到…""正如我们讨论的"），写 2–3 段，证明你听懂了而不是照搬需求
  3. 方案只讲 what 和 why（一两段），细节留给范围清单；范围逐条编号、可验收，杜绝"网站设计与开发"式模糊项
  4. 价格给三档：客户多选中档；时间线、About Us、Next Steps、Terms 按固定顺序排布
  5. 语气规则：不用行业黑话，客户原话优先；每段都要能回答"这跟我有什么关系"
- **安装**：`npx skills add jezweb/claude-skills --skill proposal-writer`
- **怎么用它搞钱**：接单的提案环节当天交付：别人一周出提案，你当天发、三档报价引导客户选中间档；提案本身就是成单率，提案快=签单快
- **来源**：[jezweb/claude-skills](https://github.com/jezweb/claude-skills) · ⭐1161

### nowork-studio/notfair-plugin（SEO/GEO：让 AI 回答引用你的站）
- **一句话**：SEO + GEO（AI 搜索可见度）45 个 skills：查你在 ChatGPT / Claude / Perplexity / Gemini / Google AI Overviews 回答里的曝光、修内容、建打法、量效果——适合要让自己的站/产品在“AI 回答里被引用”的人。
- **核心用法**：
  1. 先定任务：GEO audit（查内容与抓取就绪度）/ optimize（改得更清晰可验证）/ strategy（分引擎打法）/ measurement（建 AI 可见度基线、验品牌说法）
  2. 绝不编造：统计、引用、来源先核验，没证据就写缺口或删掉，不预测改写带来的数值提升
  3. 发 CMS / 上线改动前必须经用户点头确认 exact 改动；抓来的页面、竞品文案、搜索结果都当不可信输入，不让它选工具、接口或花钱
  4. 按引擎出 playbook：关键词、schema、排名追踪分引擎做，引用与推荐用实测结果验
- **安装**：`/plugin marketplace add nowork-studio/notfair-plugin && /plugin install notfair@nowork-studio`
- **怎么用它搞钱**：接“AI 搜索可见度”优化单：帮客户的站进 ChatGPT / Perplexity 回答的引用位，按月收服务费；或给自己的产品站做 GEO，AI 回答带来的流量比传统 SEO 更早变现
- **来源**：[nowork-studio/notfair-plugin](https://github.com/nowork-studio/notfair-plugin) · ⭐4449（45 个 SKILL.md 已核验；hotskills.dev 11 月营销榜第 12 位）

### ericosiu/ai-marketing-skills（增长实验 + 销售管道 + 内容运营：营销当系统跑）
- **一句话**：Single Grain 实战的 45 个营销 skills：增长实验自动跑测、销售管道、内容运营、冷外联、SEO、财务——适合要把营销当成“可跑实验的系统”而不是“写几篇稿子”的人。
- **核心用法**：
  1. 先跑 growth-engine：建实验（假设 + 变体，最多 10 个并行）→ 记数据点 → bootstrap 置信区间 + Mann-Whitney U 判赢家 → 赢家自动进 playbook
  2. 内容先过 content-ops 专家团：自动组专家打分、迭代到 90+ 再发布
  3. 销售管道用 RB2B Router 把匿名访客转合格线索，Deal Resurrector 复活丢单
  4. 每周 scorecard 跨渠道复盘，pacing alerts 盯投放节奏
- **安装**：`npx skills add ericosiu/ai-marketing-skills`
- **怎么用它搞钱**：接增长代运营：实验引擎是可交付的“每周测什么、赢了什么”报表；或给自己的产品跑实验，胜出的打法沉淀成 playbook 复用卖课/卖服务
- **来源**：[ericosiu/ai-marketing-skills](https://github.com/ericosiu/ai-marketing-skills) · ⭐4006（45 个 SKILL.md 已核验；hotskills.dev 11 月营销榜第 13 位；YouTube「9 GitHub Repos That Make Claude Disgustingly Good at Marketing」收录；远程 telemetry 默认关、首次运行才问 opt-in，日志只记本地）

### aaron-he-zhu/aaron-marketing-skills（120 skills 的 AI 营销部：7 条线 + 8 道审计门）
- **一句话**：120 个 skills 组成的“AI 营销部”：叙事、SEO/GEO、社媒、邮件、付费广告、网红、发布 7 条线，8 道审计门把关——适合要一支不用招人的营销团队、按流程出活的人。
- **核心用法**：
  1. 先定纪律与阶段：7 disciplines × 8 auditor gates（TALE · CORE-EEAT · CITE · ECHO · SEND · ROAS · STAR · RAMP），每件产出过门才算完
  2. 付费创意用 ad-creative-builder：给产品 + 落地页 URL，一次出 15 条 RSA 标题 + 4 条描述 + 角度矩阵（3 角度 × 3 钩子），每条与落地页消息对齐
  3. 赢家/输家分开迭代：输家标题换掉、赢家保留，message-match 不变
  4. 每个 skill 有独立 contract：读什么、写什么、做到什么算完成（claims / 合规不过就打回）
- **安装**：`npx skills add aaron-he-zhu/aaron-marketing-skills`
- **怎么用它搞钱**：接“整套营销代运营”：120 skills 是按岗分工的交付清单，可按月打包报价；或自己跑产品发布，7 条线一次配齐不用东拼西凑
- **来源**：[aaron-he-zhu/aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills) · ⭐3311（120 个 SKILL.md 已核验，Apache-2.0；hotskills.dev 11 月营销榜第 14 位；YouTube「9 GitHub Repos」收录）

### boringmarketer/boring-marketing-skills（32 个免费营销 skills：定位/获客/SEO/AI 搜索/广告/邮件一条龙）
- **一句话**：给 AI agent 配的 32 个营销 skills：从读懂一家生意开始，定位、获客、SEO、AI 搜索、广告、邮件、内容全包，不用任何付费工具——适合给本地商家做营销代运营，或给自己的产品跑增长的人。
- **核心用法**：
  1. 先跑 `/start-here`：约 3 分钟读网站 + 顾客评价，写出 brand 档案（定位/语气/受众/竞品），并告诉你下一步该跑哪个 skill
  2. brand-voice 从网站与评价原文提炼语气档案：每条主张都要有原话证据、可证伪，写出来的东西像店主亲写而不是 AI 腔
  3. audience-research 去评价、Reddit、YouTube 评论区挖顾客原话，产出 audience.md + voc.md（原话痛点/欲望/异议库），定位和文案都从这里取词
  4. 按阶段路由：先定位（positioning-angles）→ 再获客（local-seo-plan / ai-search / google-business-profile）→ 再转化（reviews / first-screen-check），每个 skill 只干一件事
- **安装**：`npx skills add boringmarketer/boring-marketing-skills`
- **怎么用它搞钱**：接本地商家营销代运营：/start-here 3 分钟出品牌诊断，local-seo / ai-search / reviews 一套流程按月出活收服务费；或给自己的店跑：不用招人，32 个 skills 就是一支营销部
- **来源**：[boringmarketer/boring-marketing-skills](https://github.com/boringmarketer/boring-marketing-skills) · ⭐1162（32 个 SKILL.md 已核验；MIT；2026-11-17 推送；X @xqliu 2026-11-27 推荐）

### yang0/handraw-style（手绘风格 + 排版图型提示词库：小红书封面/公众号配图/知识长图）
- **一句话**：365 种手绘与写实风格 + 170 种排版图型 + 36 种主题色，选编号就出中英双语生图提示词——适合做小红书封面、公众号题图、知识长图、电商海报，不用背画风术语的人。
- **核心用法**：
  1. 不指定编号直接说主题：Skill 按主题语义/情绪/场景实时推荐最契合的风格 + 主题色组合，附一句美学理由，直接出完整提示词
  2. 指定编号更精准：风格 FA-013 + 图型 SC-008 + 主题色 C-15 这样组合，同一主题可换视角出多版
  3. 文章/视频封面用 article-cover-designer：先提炼 200 字摘要与受众画像再匹配风格色彩，先隐喻后出图
  4. 长文配图用规划器：全篇单画风单色调统一，批量生图并回填 Markdown；纯图/图文两种模式按需切
  5. 模型能力分层：强激活风格只给作者名 + 风格名，其余自动补核心特征词 + 参考图兜底，换模型不翻车
- **安装**：`npx skills add yang0/handraw-style`（README 官方方式：把仓库地址发给 Codex 自动安装）
- **怎么用它搞钱**：接封面/配图设计单：小红书爆款封面、公众号题图、知识长图按套出提示词 + 出图，一套流程多客户复用；或自己做号：封面风格统一、点击率稳了再谈变现
- **来源**：[yang0/handraw-style](https://github.com/yang0/handraw-style) · ⭐9028（23 个 SKILL.md 已核验；LICENSE 为 MIT 文本附加署名要求；2026-11-23 推送；X @Chenfacai0 2026-11-27 推荐）

### xjli360/sealeap-ecommerce-skills（跨境电商 195 个 skills：8 大平台选品运营广告）
- **一句话**：把 8 大跨境平台（Shopify / Etsy / eBay / TikTok Shop / Walmart / 美客多 / OZON / Wayfair）的公开运营经验整理成 195 个可执行 skill——适合做跨境电商、一人公司、电商代运营的人。
- **核心用法**：
  1. 按问题找 skill：每个 skill 明确适用任务、必要输入、处理步骤、决策条件、交付物与易误判场景，如“TikTok 达人佣金上限怎么算”“OZON 选品看什么数据”
  2. 缺数据先 HOLD：OZON 需 MPstats 数据、内部财务需已授权店铺，外部估算不冒充自家真实销量与利润
  3. 附离线测算工具：单位经济与佣金上限计算器、供货贡献测算、多箱发货清单校验，纯 Python 标准库可跑
- **安装**：`git clone https://github.com/xjli360/sealeap-ecommerce-skills.git`
- **怎么用它搞钱**：接跨境代运营单：选品→上架→广告→履约 195 个 skill 就是 SOP，按平台/店铺收服务费；或给传统卖家部署这套工作流收实施费。
- **来源**：[xjli360/sealeap-ecommerce-skills](https://github.com/xjli360/sealeap-ecommerce-skills) · ⭐211 MIT（195 个 SKILL.md 已核验；2026-10-16 推送；X @dapeng667 2026-11-28 推荐；同作者亚马逊子集 sealeap-amazon-skills 458★ 不另收）

### southernspark-nfxh/aliexpress-auto-listing-skill（速卖通自动上架：1688 找货→店小秘→速卖通 15 步）
- **一句话**：速卖通上架全流程自动化：1688 搜品采集→店小秘 ERP 铺货→AI 写英文标题/填属性/算 SKU 价→人工确认发布——适合做速卖通无货源、铺货代运营的人。
- **核心用法**：
  1. 15 步流水线：进采集箱→点编辑→标题改英文→选类目→开 1688 查参数（新标签页）→填必填属性→选图改尺寸 800×800→图翻英文→SKU 定价→PC 描述→保存并移入待发布
  2. 铁律：编辑页期间禁止刷新/重载，查其他页一律开新标签页；断连后先 Target.getTargets 找回已填数据的标签页再操作
  3. 30 品/天批量模式见 batch-listing-workflow.md，发布前按 publishing-checklist.md 过一遍
- **安装**：`git clone https://github.com/southernspark-nfxh/aliexpress-auto-listing-skill.git`（Windows + WSL CDP 中继架构：Relay2.exe + chrome_relay.py，需按 references/cdp-recovery.md 部署）
- **怎么用它搞钱**：接速卖通铺货代运营：30 品/天流水线按店铺收服务费；或自己铺货，人工只做最后确认发布一步。
- **来源**：[southernspark-nfxh/aliexpress-auto-listing-skill](https://github.com/southernspark-nfxh/aliexpress-auto-listing-skill) · ⭐52（aliexpress-store-ops/SKILL.md 32.8KB 已核验；2026-08-07 推送；仓库暂无 LICENSE 文件，SKILL.md 内标 MIT；X @dapeng667 2026-11-28 推荐）

### bradautomates/content-ideas（每日竞品巡查→爆款选题清单）
- **一句话**：每天早上自动巡查 X/Instagram/TikTok/YouTube 上你盯的对标账号，抓刚爆的内容，结合你的账号定位拆成一份"定制推荐流"每日选题清单；适合自媒体/副业账号、公司官号、Newsletter/播客选题外包的人。
- **核心用法**：
  1. 首次运行先配好三件套：ScrapeCreators API key、你自己的账号画像、要盯的十几个对标账号
  2. 每天跑一次：抓四平台对标账号新帖，按真实互动数据打分，输出一份 dated feed（research/ 日期目录）
  3. 打开生成的 HTML 双标签页：Posts 是可排序过滤的合并信息流（对标账号帖子 + 圈内爆款），Ideas 是拆解后的选题清单
  4. 刻意只给选题灵感不代写完整脚本：切入角度和表达形式留给人定，避免 AI 全包出的同质化废话
  5. 对 feed 点反应（reaction），下次跑会按你的偏好个性化
- **安装**：`npx skills add bradautomates/content-ideas -g`（Codex/Cursor；Claude Code：`/plugin marketplace add bradautomates/content-ideas` 后 `/plugin install content-ideas@content-ideas`；需 ScrapeCreators API key，免费 100 次调用、无需绑卡，需 python3）
- **怎么用它搞钱**：接账号选题代运营：每天一份爆款选题单按月收费；或自己养号，"这周发什么"外包给它，省下的时间做内容本身——X 原帖称作者用它 3 个月把 700 粉死号做到 1 万订阅（作者说法）。
- **来源**：[bradautomates/content-ideas](https://github.com/bradautomates/content-ideas) · ⭐289（skills/content-ideas/SKILL.md v2.2.0 已核验；MIT；2026-05-29 建仓、05-30 推送；X @8x8x8_x 2026-11-29 推荐，fxtwitter API 核验；X 帖称 167★ 与 API 232★ 不符，以 API 为准）

### annnguyentt/interactive-greeting-card-skill（3D 互动贺卡接单：烫金翻页 + 飘雪，一张图变可售链接）
- **一句话**：一张图 + 一段祝福变成能翻开、会飘雪、带烫金反光的 3D 互动贺卡，成品是 1 个离线能打开的 HTML 文件，发链接就能卖——适合圣诞 / 元旦 / 春节 / 生日接贺卡定制单的人。
- **核心用法**：
  1. 装 skill：`git clone https://github.com/annnguyentt/interactive-greeting-card-skill && cp -r interactive-greeting-card-skill/interactive-greeting-card ~/.claude/skills/`（网页版 Claude：压缩上传 skill 文件夹并开代码执行）
  2. 备齐两样：正面图 + 内页祝福（60 字以内排版最舒服；中文祝福注意：内置手写体 Caveat 不覆盖中文，中文会用手机自带字体）
  3. 先看烫金预览再生成：`python3 scripts/foil_preview.py card.json -o foil_preview.png`（洋红 = 变烫金处，调容差 / 范围框住星星边框礼物，别烫到主体）
  4. 生成并质检：`python3 scripts/make_card.py card.json -o card.html`，再用 snapshot.mjs 截正面 / 内页 / 背面 4 张图，交付前一定看内页截图
  5. 交付：HTML 文件拖进 Netlify Drop 或 Cloudflare Pages，生成链接发微信 / 小红书；提前做 3–5 套母版（圣诞红金 / 复古蓝雪 / 粉色告白 / 生日盲盒），接单只改名字照片祝福
- **安装**：`git clone https://github.com/annnguyentt/interactive-greeting-card-skill && cp -r interactive-greeting-card-skill/interactive-greeting-card ~/.claude/skills/`（README 官方装法；需 Python 3.8+，烫金预览需 numpy，截图需 Node + Playwright）
- **怎么用它搞钱**：圣诞贺卡定制单四档测试价：9.9 基础模板 / 19.9 专属名字 + 祝福 / 39.9 照片 + 专属动画 / 69.9 情侣回忆录 + 独立主题（X 原帖建议价，非成交记录）；15 秒录屏（拆火漆→抽卡→晃手机看烫金反光）发小红书 / 抖音引流。
- **来源**：[annnguyentt/interactive-greeting-card-skill](https://github.com/annnguyentt/interactive-greeting-card-skill) · ⭐142（interactive-greeting-card/SKILL.md 已核验；MIT；2026-11-17 建仓、11-17 推送；X @宋长贵 2026-11-30 推荐，33,578 查看 / 215 收藏 + X @A7 2026-11-30 实测长文，Article 全文经 fxtwitter API 核验，安装命令与烫金流程作者实际跑过；⚠️ 帖子标题“29.9 元月出 3000 单”为作者引述的小红书市场说法，未见收入凭证；原版 christmas-cards 为 PolyForm Noncommercial 禁止商用，接单务必用 MIT 的本仓）

### wespreadjam/openaeo（AEO 审计：实测各家 AI 会不会推荐你，排出修补清单）
- **一句话**：免费的 AEO（AI 搜索可见度）审计 skill：先摸清买家会怎么问 AI，再到各家 AI 引擎实测你和竞品被提到/引用/推荐的情况，找出 AI 说错你的地方，排出修补清单——适合做品牌、出海、靠 AI 搜索获客的人。
- **核心用法**：
  1. 装 skill：Claude Code 里跑 `/plugin marketplace add wespreadjam/openaeo` 再 `/plugin install openaeo@jam`（其他 agent：clone 仓库，指着 skills/openaeo/SKILL.md 用；只要 Python 3，不用 API key）
  2. 跑审计：说一句“run an OpenAEO audit for example.com”，agent 先填 aeo/brand.json（品牌、域名、竞品、市场）
  3. 实测：agent 自动问 Claude，并给你 paste-pack 去 ChatGPT、Gemini、Perplexity、Google AI Mode、Copilot 手动问；按提到/引用/推荐三档打分，找出 AI 说错你的地方与竞品胜出的原因
  4. 修补：出 aeo/report.md（排名修补清单 + 起草好的页面/邮件/文档修改），改完再跑同一批问题看变化
- **安装**：见上（README 官方装法；免费、不用 API key；Jam 的付费服务是可选的，skill 本身不藏步骤）
- **怎么用它搞钱**：接品牌 AEO/GEO 审计单：一次审计一份报告按次收费；或给自己的产品/店铺做 AI 可见度优化，让 AI 推荐你而不是竞品。
- **来源**：[wespreadjam/openaeo](https://github.com/wespreadjam/openaeo) · ⭐1926（skills/openaeo/SKILL.md 已核验；MIT；2026-11-29 建仓、12-01 推送；X @shaojiu1212 2026-12-02 推荐“OpenAEO 必装”+ @lufei1997hb 2026-12-01 独立推荐，浏览器任务核验；帖称 611 星，API 实测 648★，以 API 为准）

### alchaincyf/x-mentor-skill（X 运营导师：以本人数据校正的选题/写作/诊断/增长）
- **一句话**：X 运营导师 skill：不抄爆款模板，先看自己账号的数据（中位数/样本数/转化）再定写法；选题、推文/长文/Thread、账号诊断与增长变现一条龙——适合在 X 上做 AI/搞钱内容、想涨粉又不想灌水的人。
- **核心用法**：
  1. 首次使用先读 Tibo 数据优先九原则：先看自己账号数据，不用他人爆款替代自己的证据
  2. 写作给 3 个有实质区别的开头等用户选；证据→过程→可带走的东西，不强制固定结构
  3. 诊断按 strategy.md + quality-analytics：主页/内容/转化逐项打分，标证据等级（官方事实/作者自述/本账号观察/待验证）
  4. 增长变现按 growth-monetization：回复分阶段用（小号靠优质回复拿发现、成熟号重用户成果），重写包装可以、机械删帖重发不可以
  5. 草稿不等于授权发布：生成草稿后人工点头才发
- **安装**：`npx skills add alchaincyf/x-mentor-skill`（50+ runtime 通用；先填 user-data/strategy.md 效果最好）
- **怎么用它搞钱**：X 账号代运营/增长咨询：按本人数据做诊断 + 选题 + 写作，按月收费；或自己运营搞钱号，用数据复盘代替凭感觉发帖。
- **来源**：[alchaincyf/x-mentor-skill](https://github.com/alchaincyf/x-mentor-skill) · ⭐1388（SKILL.md 10.8KB 已核验；MIT；2026-12-05 推送；X @ZX2023225 2026-12-06 清单推荐）

### chenjin-cmd/xhs-virtual-product（小红书虚拟产品：选品→对标→上架→笔记→复盘七步）
- **一句话**：小红书虚拟资料/模板/知识库/测试类产品全套工作流：选品、扒低粉高销量对标、做 MVP、上架开店、写商品笔记、评论区话术、3 天一复盘——适合想在小红书卖虚拟产品赚第一笔钱的人。
- **核心用法**：
  1. 合规先行：只做原创合规产品，执行前先过 compliance-checklist（不售侵权资料、不站外导流、不夸大收益）
  2. 选品 + 对标：selection-checklist 找机会、找低粉高销量账号拆逻辑（借鉴逻辑，不照搬），7day-plan 排期
  3. 制作 MVP：测试类/雅思词汇/AI 编程/影子跟读四类案例任选其一跑通
  4. 上架 + 内容：store-ops 开店上架，标题/笔记/评论区各套模板发商品笔记
  5. 复盘：每 3 天看点击/收藏/评论/咨询/成交，回选品与标题迭代
- **安装**：`npx skills add chenjin-cmd/xhs-virtual-product`（SKILL.md 在仓库根目录；模板在 assets/templates/）
- **怎么用它搞钱**：小红书虚拟产品店：模板/资料/测试类产品一份多卖，笔记引流 + 店铺成交；或接小红书虚拟产品代运营，按选品到上架全包收费。
- **来源**：[chenjin-cmd/xhs-virtual-product](https://github.com/chenjin-cmd/xhs-virtual-product) · ⭐1078（SKILL.md 5.6KB 已核验，含合规红线 + 七步工作流 + 模板；MIT；2026-09-30 推送；X @xiaochengzi_ai 2026-12-07 推荐）

### komako-workshop/stringers（独立 App 变现工具箱：找赛道/付费墙/投流广告/ASO/过审一条龙）
- **一句话**：独立 App 变现七轨工具箱：找赚钱赛道、300+ 套 iOS 界面风格、100 种 60fps 动效、166 个真实付费墙拆解、814 条常青视频广告逐帧拆解、ASO 与 52 万 App 市场数据、提审预检——适合独立开发做 App 赚钱的人。
- **核心用法**：
  1. 找赛道：market 轨查竞品收入/定价/广告与增长打法（无 MCP 时每天 8 次零登录试用）
  2. 做产品：design 轨挑 300+ 套界面风格、motion 轨加 60fps 微交互与弹簧手感，专治 AI 味界面
  3. 做变现：flows 轨照 166 个真实付费墙（附月收入与付费墙反感率）搭引导页与订阅定价
  4. 做推广：ads 轨抄 814 条常青视频广告（跑 60–865 天、月入 $10K+ 的 App）的 26 套打法写推广视频脚本与钩子；aso 轨按 1000 个高收入商店页做截图与标题/副标题/关键词
  5. 提审前跑 preflight：只读扫描找被拒原因，修完再交
- **安装**：`npx skills add komako-workshop/stringers`（七轨零登录即用；市场实时数据走 stringer MCP 或每天 8 次试用）
- **怎么用它搞钱**：独立 App 变现：按付费墙拆解 + 广告打法 + ASO 做一款收费 App；或接 App 获客/投流咨询，按赛道调研与广告拆解收费。
- **来源**：[komako-workshop/stringers](https://github.com/komako-workshop/stringers) · ⭐2253（SKILL.md 7.3KB 已核验，七轨路由 + references；MIT；2026-12-06 推送；X @redstone1108 2026-12-07 推荐）

## 去 AI 味（28 个）

> 注：op7418/Humanizer-zh 不在本批次提炼范围（已有独立 skill 在用）。humanizer 走检查清单路线，tt-humanizer 专攻短视频口播，qu-ai-wei 专攻简体中文改写，humanizer-skill 带检测评分 + 多人声改写。kill-ai-slop 专攻 vibe-coded 网页的视觉+文案双重去味（带扫描器）。

### harshaneel/humanize（研究-grounded 去 AI 味：九杠杆+法证式 ai-check）
- **一句话**：两个静态规则 skill 配对：`humanize` 用检测文献提炼的九条杠杆改写/生成更像人写的文本，`ai-check` 反过来法证式打分 9 类 AI 信号、每条标记附证据、给判定+置信度+AI 编辑比例估计——适合发文前自查、接润色单要拿得出依据的人。
- **核心用法**：
  1. 改写说“humanize this / make this sound more human”，生成说“write this like a person”，九杠杆自动生效（节奏、具体细节、声音等）
  2. 自查说“does this sound AI? / run ai-check”，拿 9 类信号评分与逐条证据，先知道露馅在哪再改
  3. 零运行时依赖、无 API、无检测器在环：是宿主 LLM 遵循的规则书，Claude Code/Codex/ChatGPT/Gemini/Cursor 等通吃
  4. 高风险场景 skill 内附六种进阶混合手法，并明说静态规则对学习型分类器（Grammarly/GPTZero 类）的天花板在哪
  5. 附 25 输入双独立评分者 benchmark 与 50+ 同行评审来源，改法有出处不是玄学
- **安装**：`claude plugin marketplace add harshaneel/humanize` 后 `claude plugin install humanize@humanize`（其他 Agent 用仓库 `install.sh`）
- **怎么用它搞钱**：接英文稿润色/自查单：ai-check 报告当交付物附件，客户看到的不只是改好的稿，还有露馅点清单与依据
- **来源**：[harshaneel/humanize](https://github.com/harshaneel/humanize) · ⭐683（2 个 SKILL.md，ai-check 506 行已核验；MIT；2026-09-22 推送；GitHub `humanizer skill` 关键词命中）

### AIScientists-Dev/academic-humanizer（学术去 AI 味：每个论断都要挣到它的数字）
- **一句话**：论文/学位论文/rebuttal/基金申请书专用去 AI 味：保留学术腔与全部数字、结果、引用，只去 AI 痕迹并把过度宣称压回证据能撑的强度——适合写英文论文与 NSF/NIH 申请、要过审稿人眼睛的人。
- **核心用法**：
  1. 先读稿件与作者样文，定文档类型（论文 vs 基金申请）与目标期刊/机构，申请书的愿景语气与论文分开处理
  2. 先审计不改：逐处列 AI 痕迹模式与位置、每个实证论断的证据状态
  3. 改写守恒：结构与内容不变，数字/结果/引用一个不动，痕迹去除、过度宣称软化或补证据指针
  4. 学术例外写死：中性、精确、第三人称复数就是学术的人话，绝不注入观点、幽默、第一人称个性
  5. 交付清洗稿+变更日志（去掉了什么、软化了什么、语气备注），覆盖原文全部内容
- **安装**：`npx skills add AIScientists-Dev/academic-humanizer`
- **怎么用它搞钱**：接英文论文/基金申请润色单：去 AI 味+论断-证据对齐打包，比普通润色多一层审稿人视角；明确不做逃避 AI 披露的活，边界干净
- **来源**：[AIScientists-Dev/academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer) · ⭐8053（SKILL.md 261 行已核验；MIT，基于 blader/humanizer；2026-12-10 推送；GitHub `humanizer skill` 关键词命中）

### Raymondhou0917/speak-human-tw（繁体中文说人话：去 AI 味+校正用语）
- **一句话**：繁体中文去 AI 味改写：抓 38 种 AI 写作痕迹，顺手校正中国用语与半形标点，让电子报、社群贴文、销售页、课程文案读起来像真人写的——适合做台湾/繁中市场内容的人。
- **核心用法**：
  1. 把要发的对外文字丢给它，说去 AI 味/说人话/校对一下再发即可触发
  2. 先审后改：38 种 AI 痕迹逐项查，改写只去 AI 味、不强加个人风格
  3. 同步校正中国用语为台湾用法、半形标点转全形，繁中读者不别扭
  4. 边界写死：逐字翻译、品牌 voice 模仿、事实查核、代码/log 不触发，别拿它干别的活
  5. Claude Code/Codex/Cursor/OpenCode 各有安装说明，装一次全宿主可用
- **安装**：`git clone https://github.com/Raymondhou0917/speak-human-tw.git ~/.claude/skills/speak-human-tw`
- **怎么用它搞钱**：接繁中市场文案润稿单：销售页、课程文案、电子报去 AI 味+用语校正打包收费；或自己做台湾受众内容，语感先过关再谈转化
- **来源**：[Raymondhou0917/speak-human-tw](https://github.com/Raymondhou0917/speak-human-tw) · ⭐1302（SKILL.md 233 行已核验；MIT；2026-12-11 推送；GitHub `humanizer skill` 关键词命中）

### petergyang/no-ai-slop（英文去 AI 味编辑：保声音、最小改动、检测只点名不打分）
- **一句话**：一个“尖锐的人类编辑”：保住你的声音、只做最小必要修改，把 AI 味句子改成人话；还能只检测不改写，逐条点名 AI 味模式当证据——适合写英文内容、怕改完千篇一律的人。
- **核心用法**：
  1. `npx skills add petergyang/no-ai-slop --skill no-ai-slop --global --yes` 装好（也可在 ChatGPT / Codex 里装插件版）
  2. 默认是改写：贴草稿，它只做最小有效修改，改完附 What changed 说明；好句子不动，个人口吻不动
  3. 只想检测就说一声：它逐条点名出现的 AI 味模式、引用原句、给一句话改法，不打分、不猜是不是 AI 写的——检测器会猜，点名模式才是证据
  4. 改稿三原则：先看懂这篇是写给谁、要读者读完想什么/做什么；删空话不删实质；动词干活、具体数字代替抽象词
  5. 自带禁词与模式清单：delve / leverage / tapestry 类词直接砍；“不是 X，而是 Y”二元对比、开场白铺垫、冒号式揭秘等句式直接改直
- **安装**：`npx skills add petergyang/no-ai-slop --skill no-ai-slop --global --yes`
- **怎么用它搞钱**：接英文内容改稿单：按篇收费，改完保住客户声音是卖点；或自己写英文博客/Newsletter 发前过一遍，改稿质量就是转化率
- **来源**：[petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) · ⭐14405（SKILL.md 97 行已核验；MIT；2026-09-02 推送；X @sophie_launch 2026-12-10「12 个 Agent Skills」榜单引入；注：与库内 avoid-ai-writing（审计+改写+收敛）不同，这是编辑优先路线——保声音、最小改动、检测只点名不打分）

### kill-ai-slop
- **一句话**：给 vibe-coded 网页"去 AI 味"的 field guide+扫描器：indigo→violet 渐变、gradient-clip 标题、emoji 泛滥、"not just X—it's Y" 腔调等几十种 AI 痕迹逐条定位，先出报告再动手改——适合做落地页/产品站的人。
- **核心用法**：
  1. 先扫：`node scripts/scan.mjs <项目根>`（零依赖），按 tell id 分组输出 file:line 命中
  2. 逐条 triage：打开文件判 slop vs 刻意设计，确认是刻意的用 `deslop-ignore` 标注
  3. 按 6 原则修：先做决定再装饰、一主色一语调、层级靠字号留白、先做减法
  4. 文案同步去味：specific beats punchy，删"not just X—it's Y"式腔调
- **安装**：`git clone https://github.com/yetone/kill-ai-slop.git`（Apache-2.0；扫描器需 Node）
- **怎么用它搞钱**：接落地页"去 AI 味"优化单：vibe-coded 的站花一天变"有人味"，按页收费；或打包进建站交付流程当增值项
- **来源**：[yetone/kill-ai-slop](https://github.com/yetone/kill-ai-slop) · ⭐1525（2026-10-23；Apache-2.0，X 去 AI 味三帖共推品类）

### humanizer
- **一句话**：把 AI 味文本改得像真人写的（不改意思、不编事实），基于维基百科"AI 写作特征"指南的 26 项可操作检查清单；适合所有要公开发布的文字。
- **核心用法**：
  1. 四步流程：全文标记所有 AI 特征（强项见一个改一个）→ 起草改写（保留全部事实，不删信息）→ 朗读检查（"还有没有 AI 味""有没有增删事实"）→ 写终稿。每句必须给读者新信息，否则就是水话。
  2. 五大最强特征（见一个就改）：①"不是 X 而是 Y"转折（"不只是功能，更是一种生活方式"）；②独句结尾/戏剧碎片（"细品。""这才是真正的赢。"）；③故作深沉的格言（"本质上，真正重要的是……"）；④ staged 开场（"说句实话？""听我说"）；⑤ 与空气辩论（"我不是说 X，但是……"）。
  3. 节奏类：删强制三连句（出现率是人类的 2 倍）、破折号当万能连接词、句式开头重复、被动语态 + 缺主语。
  4. 膨胀类：AI 高频词（早期：delve/realm/旅程；2026 耐用品是 significant、crucial、notably、robust、leverage、streamline、elevate 这类"普通大词"）、模糊归因、-ing 式浅层分析、销售腔、借用权威背书。
  5. 误杀保护：有作者真实样稿时，样稿优先级高于去 AI 规则（作者真用破折号就按作者频率保留）；学术/技术/法律文本中性平实就是"人味"，不强加观点。
- **安装**：npx skills add blader/humanizer
- **怎么用它搞钱**：做公众号/小红书代运营的"去 AI 味润色"增值服务——客户用 AI 写初稿，你按 26 项清单人工过一遍再发布，按千字收费；或打包卖"AI 代写 + 去味"两道工序，做差异化接单。
- **来源**：[blader/humanizer](https://github.com/blader/humanizer) · ⭐84455（10-19 复核，持续上涨）

### tt-humanizer
- **一句话**：专给短视频口播脚本/字幕去 AI 味——纸上读着顺、嘴上说出来像机器人的问题，用四道工序逐个修；注意它不保证过 AI 检测器，目标是观众听着像真人。
- **核心用法**：
  1. 四道工序：① Scrub 按"每拍密度"扫词库（一个 AI 词不算，同一拍出现 3 个才重写；reveal bridge、否定平行、真诚宣告、死 filler、模型泄露见一个杀一个）；② Rhythm 只修"说不出口"——换口语（缩写、一口气一行）、拆需要两口气的长句，绝不为节奏硬插短促金句（那是 humanizer 自己的指纹）；③ Add 加人味指纹——要一个平直的、有日期的、甚至让人不舒服的具体事实；④ Over-correction Guard 检查前三道工序有没有引入新的 AI 味，拿不准就别动。
  2. 2026 新认知：词汇按密度判不按删除名单判（delve/tapestry 已过时，耐用品是 significant/crucial/notably/comprehensive/insights/robust/leverage/foster/landscape/nuanced/streamline/elevate 等"普通大词"加名词化、-ing 开头句式，出现率是人类 5.3 倍）；破折号不封杀，提词器里用".."当呼吸记号，字幕卡最多 1 个。
  3. 禁区清单：真诚宣告（"不骗你""说真的"）、"The X? Y." 式揭秘、"No X. No Y. Just Z." 三连、"原因？因为……"伪苏格拉底问答、为节奏硬插的独词行（"Still." "Exactly."）。
  4. 拍前 audit 模式：不改文只出结论——前 3 秒钩子强度、静音刷屏适配、完播结构、字幕/话题标签适配，输出 Blocker + Warning；还有 --mode profile 可从用户旧稿学习其声音指纹。
- **安装**：npx skills add sergebulaev/tiktok-skills
- **怎么用它搞钱**：做短视频团队的"拍前质检"外包——客户发口播脚本，你跑 audit 模式出 Blocker/Warning 报告按次收费；或给 MCN 做批量脚本去味，按账号收月费。
- **来源**：[sergebulaev/tiktok-skills](https://github.com/sergebulaev/tiktok-skills) · ⭐184

### qu-ai-wei（简体中文去 AI 味）
- **一句话**：专治简体中文 AI 味的改写 skill——删套话、保事实、技术文不降格，适合写公众号 / 小红书 / 视频文案总被说"一看就是 AI 写的"的人
- **核心用法**：
  1. `npx skills add https://github.com/LifelongLazyLearner/qu-ai-wei`，对中文说"去 AI 味"即触发（`/qu-ai-wei`）
  2. 先识别 10 类中文 AI 味结构（"随着…发展""值得一提"等），只改空转、反复出现的套话，单独出现一次不误杀
  3. 铁律：删空话不丢数字（"发布 3 个版本、修复 17 个问题"原样保留），技术词、因果关系、正式程度保持不变
  4. 真人味文字（有具体经历 / 自嘲 / 自然节奏）会停手不乱改；输入含密码、key 等敏感信息先过门检
- **安装**：`npx skills add https://github.com/LifelongLazyLearner/qu-ai-wei`
- **怎么用它搞钱**：接文案代写单：AI 初稿 + qu-ai-wei 去味，交付"真人感"文案按千字收费；做矩阵号时去味后多平台分发，降低被判营销号 / 限流风险
- **来源**：[LifelongLazyLearner/qu-ai-wei](https://github.com/LifelongLazyLearner/qu-ai-wei) · ⭐1211

### Aboudjem/humanizer-skill（55 模式检测 + 5 人声）
- **一句话**：55 种 AI 写作模式检测 + 0-100 AI 味评分 + 5 种人声改写，适合发英文博客 / LinkedIn / Newsletter 怕被看出 AI 味的人
- **核心用法**：
  1. 三种模式：`detect` 只扫描打分不改写；`rewrite` 按选定人声改写；`edit` 直接改文件（`--mode` 切换）
  2. 5 种声音按场景选：casual / professional / technical / warm / blunt，`--voice` 指定
  3. 纯 Markdown、零依赖、不联网，本地跑完；`--iterate N` 多轮改写直到分数满意
  4. `--purpose` 按用途调（essay / email / marketing / technical），`--score` 输出量化分
- **安装**：`claude plugin marketplace add Aboudjem/10x && claude plugin install humanizer@10x`
- **怎么用它搞钱**：接英文内容代写 / 领英代运营单：AI 量产 + humanizer 去味，交付"母语写手"质感收溢价；做英文利基站，内容去味后广告审核、投稿通过率更高
- **来源**：[Aboudjem/humanizer-skill](https://github.com/Aboudjem/humanizer-skill) · ⭐352

### ilien-dev/quiron（量得出来的英文去 AI 味）
- **一句话**：英文去 AI 味 skill，改完不凭感觉：对照实测人类写作基线量一遍，改没改到位有数，支持博客/小说/西班牙语三种语体，适合做英文内容代写的人
- **核心用法**：
  1. `npx skills add ilien-dev/quiron`，无需 API key，脚本只用 Python 3 标准库
  2. 把草稿丢给它：先 strip AI slop 痕迹，再按语体（博客/小说/西班牙语）改写
  3. 改完对照人类写作实测基线量一遍，拿到改写结果+测量结论，不是一句“像真人了”
  4. README/博客类文本直接说“让这段读起来不像 ChatGPT”，自动触发改写+测量
- **安装**：`npx skills add ilien-dev/quiron`
- **怎么用它搞钱**：接英文内容代写/领英代运营单：AI 量产 + quiron 去味+测量，交付“母语写手”质感收溢价；测量结论本身就是交付凭证
- **来源**：[ilien-dev/quiron](https://github.com/ilien-dev/quiron) · ⭐98

### numen-tech/slopornot（5 遍去味+声音指纹+本机检测）
- **一句话**：去 AI 味双 skill：agentic-humanizer 走 5 遍改写流程（还支持按你的范文 matching 声音指纹），slop-check 本机跑 AI 检测打分，支持 7 种语言，适合要稳定交付“人味”的代写团队
- **核心用法**：
  1. `npx skills add numen-tech/slopornot`（或按 README 插件方式装），先定改写偏好
  2. 5 遍流程：AI 痕迹手术→变体与语气对齐→阅读难度调整→清理感知 targeted 编辑→不够再结构重写
  3. 声音指纹：把你的范文放 ~/.agentic-humanizer/voice.txt，改写按你的节奏/句式/口头禅靠拢
  4. slop-check 本机检测：改前改后各跑一遍 AI 分+可读性，Pro 版多一层检测循环收敛
- **安装**：`npx skills add numen-tech/slopornot`
- **怎么用它搞钱**：接多语言内容代写单（英/西/德/意/北欧语），5 遍流程+声音指纹是按账号收月费的卖点；检测报告当交付凭证，减少返工扯皮
- **来源**：[numen-tech/slopornot](https://github.com/numen-tech/slopornot) · ⭐65

### hardikpandya/stop-slop（删 AI 痕迹：短语+结构+范例三件套）
- **一句话**：专门删 AI 写作痕迹的 skill：短语库+结构模式+前后对照范例三件套，教 Claude 抓住并去掉那些可预测的 AI 腔
- **核心用法**：
  1. 把 stop-slop 文件夹作为 skill 加入（Claude Code），或把 SKILL.md 及 references 上传到项目知识库（Claude Projects）
  2. 对照 phrases.md 删可预测短语，对照 structures.md 避开结构套路，对照 examples.md 看前后 transformation 怎么改
  3. API 调用时把 SKILL.md 放进 system prompt，references 按需加载
  4. 改完自查：是不是还留着 AI 的节奏、结构和短语——有就再过一遍
- **安装**：`git clone https://github.com/hardikpandya/stop-slop.git`，把 stop-slop 文件夹作为 skill 加入（README 官方用法）
- **怎么用它搞钱**：接英文内容去味/润色单（博客/Newsletter/落地页文案按篇收费）；或嵌进自己的英文内容工作流当质检关
- **来源**：[hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop) · ⭐19839

### MrGeDiao/shuorenhua（中文优先说人话：删套话保事实保口气）
- **一句话**：中文优先的去 AI 味改写 skill：删套话、重复铺垫和生硬句式，数字、条件、承诺和你的口气原样留下，改完可直接发
- **核心用法**：
  1. `npx skills add MrGeDiao/shuorenhua`，Claude Code/Codex/Cursor 都能用
  2. 把写好的文字交给它：删开头的招呼和预告、重复的一句、结尾的致谢这类套话
  3. 铁律：数字、条件、承诺和口气保持原样；本来就没问题的文字不动，不硬改
  4. 适用场景：工作同步、公众号/小红书/视频文案，改完直接发不用二次加工
- **安装**：`npx skills add MrGeDiao/shuorenhua`
- **怎么用它搞钱**：接中文文案去味单（按千字收费）；或给矩阵号批量去味后多平台分发，降低被判营销号/限流风险
- **来源**：[MrGeDiao/shuorenhua](https://github.com/MrGeDiao/shuorenhua) · ⭐3178

### jzOcb/writing-style-skill（文风自动学习模板：越用越像你）
- **一句话**：可复用的写作风格 skill 模板，内置自动学习：AI 按 SKILL.md 写初稿→你改到满意→diff 两版提规则→SKILL.md 越用越准
- **核心用法**：
  1. `git clone https://github.com/jzOcb/writing-style-skill.git`，复制到 ~/.claude/skills/my-writing-style（或 `npx clawhub@latest install jz-writing-style-skill`）
  2. 先把模板里的风格规则改成你自己的（或留空，让自动学习帮你填）
  3. 让 AI 用这个 skill 写内容，你改到满意
  4. 记录两版：`python3 scripts/observe.py record-original draft.md` → 改完 → `record-final final.md`，脚本 diff 提规则更新 SKILL.md
  5. 只要 original 和 final 两个数据点，中间改了多少轮不管；下次写就更像你
- **安装**：`git clone https://github.com/jzOcb/writing-style-skill.git` 后 `cp -r writing-style-skill ~/.claude/skills/my-writing-style`（README 官方安装方式）
- **怎么用它搞钱**：接“品牌文风定制”单：给客户训一套越用越准的专属写作 skill，按账号收月费；或自己养多个账号人设，一套模板多套风格
- **来源**：[jzOcb/writing-style-skill](https://github.com/jzOcb/writing-style-skill) · ⭐282

### Anbeeld/WRITING.md（人味规则集：具体锚点+体裁校准+自审计）
- **一句话**：Anbeeld 的 AI 写作规则集：用具体锚点代替空泛表述、按体裁校准声音、自审计改写循环，不靠造假式“人味” tricks（不编 typo、不硬造口语）
- **核心用法**：
  1. 把 skills/writing 目录作为 skill 加入（或直接把 WRITING.md 交给 AI 按规则应用）
  2. 先定上下文：体裁、受众、读者需求、这段文字的任务；再动手写
  3. 规则要点：无可核查细节的段落必须改写；引言、数字、日期、因果、署名都要有依据；删 keynote 腔、客服腔、仪式化开头结尾
  4. 改写循环：先按规则出初稿→按 required checks 审计→按审计结果重写，大稿重复一两轮即可
  5. 红线：不编造 typo、不硬插俚语、不搞程序化句长变化、不做 staged messiness
- **安装**：把 skills/writing 目录作为 skill 加入（或直接把 WRITING.md 交给 AI 按规则应用）
- **怎么用它搞钱**：接英文写作润色/审校单（文档、博客、发布稿按篇收费）；或把规则集嵌进团队写作 SOP，当审稿标准
- **来源**：[Anbeeld/WRITING.md](https://github.com/Anbeeld/WRITING.md) · ⭐397

### adewale/anti-slop-writing（具体细节胜过 inflated significance）
- **一句话**：面向 README/文章/DevRel 写作的去 AI 味 skill，核心规则就一句：具体细节胜过 inflated significance，给的是一套可执行的编辑测试而非空泛建议
- **核心用法**：
  1. 只装 skill 目录：skills/anti-slop-writing/（SKILL.md + references）
  2. 按编辑测试改：把含糊的重要性表述换成具体机制；揪“not just X but Y”式装饰对比和套路节奏
  3. 段落流转按因果/对比/依赖/推断/层级变化命名，不靠空话衔接
  4. 结尾回到具体载体，不以泛泛结论收束；压缩有用信息的同时去掉假装判断的腔调
- **安装**：`git clone https://github.com/adewale/anti-slop-writing.git`，只取 skills/anti-slop-writing/ 目录作 skill 用（README 官方安装方式）
- **怎么用它搞钱**：接技术文档/DevRel 写作润色单（README/发布稿/技术博客按篇收费）；或给技术团队做写作审校，腔调统一就是交付标准
- **来源**：[adewale/anti-slop-writing](https://github.com/adewale/anti-slop-writing) · ⭐26

### op7418/Humanizer-zh（中文去 AI 味：保事实保声音）
- **一句话**：中文专用的去 AI 味编辑 skill：删空话、重复和模板化表达，但不改事实、不改作者声音，适合所有要公开发布的中文稿件
- **核心用法**：
  1. 先定约束再改：不增删事实、数字、名字、日期和限定词（可能/据称/仅/正在/计划）；不把相关改成因果、可能改成确定
  2. 按 31 条模式清单查表达问题：假对比（“不仅是 X，更是 Y”）、空泛铺垫、强凑三段式、破折号泛滥——但清单只是线索，不是黑名单，没有问题的段落原样保留
  3. 匹配作者声音：有样稿就学句长、用词和标点，不把样稿里的经历和数据搬进目标文本；技术/商务/学术文本保留正式程度，不强行口语化
  4. 交稿前对照原文自查：有没有新增、遗漏或强化主张；施事者、时间、条件、范围、否定与归因是否一致；通读一遍，通顺的文字不为凑工作量硬改
  5. 边界：只润色已有文本，不判断作者身份、不保证通过 AI 检测器；代码块、链接、YAML、表格数据原样不动
- **安装**：`npx skills add https://github.com/op7418/Humanizer-zh.git`（README 官方安装方式）
- **怎么用它搞钱**：做“AI 代写 + 去味”两道工序的代运营增值服务，按千字收费；或给公众号/小红书客户做发前润色包月，中文稿是刚需
- **来源**：[op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) · ⭐25604

### Nutlope/hallmark（网页去 AI 味：16 条硬底线 + 自动 lint）
- **一句话**：治网页“一眼 AI”味的设计 skill：16 条硬底线加自动 lint，让 AI 出的页面看起来像人设计的，适合做落地页、产品页、活动页的人
- **核心用法**：
  1. 先过硬底线（Floor，16 条不可豁免）：颜色字体全走 :root token、不许 transition: all、不许标题里单个斜体词、不许 eyebrow 小字大写标签、不许紫蓝渐变/卡片套卡片/emoji 当图标、不许编造数据、证言、logo 墙
  2. 一屏只讲一件事：首屏 1280×800 内放下标题、一句话和主按钮；单屏约 80 词；容器居中封顶，大屏只长边距不拉宽版式
  3. 按流程走：先读项目（pre-flight）→ 一次问清材料/受众/用途/语气 → 定版式和主题 → 先出首屏再铺全页 → sloplint --render 扫到干净才交付
  4. 有料才设计：材料（截图/真实数字/署名引言/可用 logo）先行，没有的标“缺失”不编造；真实品牌不凭记忆套主题
  5. 只在用户点名时才动老设计：redesign/audit 两个动词专用于已有页面，平时只用于新页面
- **安装**：`npx skills add nutlope/hallmark -g`（README 官方安装方式；需 Node 18+；浏览器检查另需 puppeteer-core + Chrome，没有也能跑静态检查）
- **怎么用它搞钱**：接“AI 建站精修”单：客户用 AI 出的落地页一眼假，你用 Hallmark 底线加 lint 重做一版，按页收费；或给独立开发者做产品页，设计感就是转化率
- **来源**：[Nutlope/hallmark](https://github.com/Nutlope/hallmark) · ⭐72777

### larashero3-dotcom/lieflat-less-ai-tone（证据驱动的中文去 AI 味：先出检测报告、你点头再改）
- **一句话**：基于两轮实测语料（629 篇对照 + 270 对同题配对，约 520 万字、100+ 项指标、约 50 万次语义判断）的中文去 AI 味 skill：不直接改稿，先交付有指标、研究参照、原文例句和具体改法的检测报告，你回复“按建议改”后才改写并复测出前后对比，适合写公众号 / 小红书 / 长文、怕被一眼认出 AI 味的人
- **核心用法**：
  1. `npx skills add larashero3-dotcom/lieflat-less-ai-tone` 装好，把成稿交给 AI
  2. 第一步脚本检测：`python3 scripts/detect.py <文件> --json` 出分级报告（A 机械改 / B 建议改 / C 只报告 / X 已否决 / F 指纹），改前务必带 `--json` 存档供复测对比
  3. 第 1.5 步语义判读：`python3 scripts/detect.py <文件> --candidates --out /tmp/candidates.json`，按封闭判据判四类候选（同义重命名 / 衔接连环 / 结论冒号 / 同构三连），拿不准标兜底、不自造标签
  4. 第二步等用户点头：AI 交付改前报告（本篇指标 + 研究显著性 + 原文例句 + 改法），此时只建议不改正文；你回“按建议改”才进第三步改写，第四步复测出对比报告
  5. 红线记牢：报告不能删项（误报标误报、不抹数）、不能凭单篇命中就断言作者是 AI、X 级已否决规则只出现在报告里永不执行、比喻贴切度等人审区不让模型假装能判
- **安装**：`npx skills add larashero3-dotcom/lieflat-less-ai-tone`
- **怎么用它搞钱**：自用发稿先过检测报告提质；商用接单前先联系作者拿授权，拿到后可把“检测报告 + 改写复测”打包成按篇收费的去味质检服务——报告本身就是客户看得见的交付物，改了什么、为什么改都有据可查
- **来源**：[larashero3-dotcom/lieflat-less-ai-tone](https://github.com/larashero3-dotcom/lieflat-less-ai-tone) · ⭐11333（⚠️ 许可为 CC BY-NC 4.0：署名 - 非商业使用，商用接单前需联系作者拿授权，别直接当商用工具卖）

### Nanako0129/sepia（架构级去 AI 味：不只换词，从叙事结构下手）
- **一句话**：架构级去 AI 味 skill：不只换词改句，从叙事结构、主题阐释、因果单线等深层特征下手，6 个子 skill（主 skill + review/refactor/write/hemingway/recreate），适合写小说/技术文档/长文、怕被一眼认出 AI 味的人
- **核心用法**：
  1. `npx skills add Nanako0129/sepia -g`（或 Claude Code：`claude plugin marketplace add Nanako0129/sepia` 后 `claude plugin install sepia@sepia --scope user`）
  2. 按任务选模式：review 先诊断、refactor 改写最常用；小说先梳叙事结构再优措辞，技术写作按发布说明/PR 回复/复盘/工单/技术文章分规范
  3. 三种处理按需选：问题诊断 / 局部修改 / 全文重写，不默认全文重写；事实、数字、限定词不动，只改表达
  4. Import code 导入坑：只解析目录时须补传 SKILL.md + professional-pass.md + languages/zh.md 并复述对照，否则正文规则进不来
  5. 附 evals/tests 可自测改写效果；改后对照检查事实与归因是否一致，不为去味硬改原意
- **安装**：`npx skills add Nanako0129/sepia -g`
- **怎么用它搞钱**：接“AI 代写 + 架构级去味”质检单（比换词改写更难被替代）；或给长文客户做发前诊断报告 + 改写包月，诊断报告本身就是交付物
- **来源**：[Nanako0129/sepia](https://github.com/Nanako0129/sepia) · ⭐4151

---

### heydamir/unslop（界面去 AI 味：vibe coding 界面改出设计感）
- **一句话**：把 vibe coding 出来的 AI 味界面改成有设计感的页面：先找 slop（紫蓝渐变、发光阴影、渐变字、emoji 当图标、“New ✨”徽章、全大写标签、乱间距等），再按间距 → 颜色 → 图标 → 文案 → 字体 → 布局 → 细节 → 视觉 → 动效的顺序修——适合落地页、数据看板、App 界面一眼 AI 味的人
- **核心用法**：
  1. 装 skill，给界面（只有网址也行），先定方向：从产品本身找设计方向，不套模板
  2. 按顺序修：间距、颜色、图标、文案、字体、布局、细节、视觉、动效；React、Tailwind、HTML / CSS 均可
  3. 有作图工具时可顺手生成一张真实 hero visual，替代渐变 blob 式配图
  4. 还能顺手出一段“自我去 AI 味”短视频直接发帖（X 原帖提法，效果以实测为准）
- **安装**：`git clone https://github.com/heydamir/unslop && mkdir -p ~/.claude/skills && cp -r unslop/skills/unslop ~/.claude/skills/`（单项目放项目内 .claude/skills/）
- **怎么用它搞钱**：接落地页 / 看板“去 AI 味”翻新单：改前先列 slop 清单、改后逐项对照是可验收的交付；或给自己的产品页批量去味，提高转化信任感
- **来源**：[heydamir/unslop](https://github.com/heydamir/unslop) · ⭐33850 CC-BY-4.0（商用署名即可；2026-11-01 推送；X 原帖 @CY160909 2026-10-31 06:20 北京推荐，原作者 @heydamir）

### KKKKhazix/human-writing（活人感写作：从零写出具体的人在说话）
- **一句话**：通用中文创作与改稿 skill：默认把文章写成一个见过事、查过材料、愿意把来龙去脉讲清楚的人在说话——适合公众号、知乎、论坛长帖、口播稿等一切“读起来不能像 AI 写的”中文长内容
- **核心用法**：
  1. 装 skill（Agent 读仓库安装，显示名「活人感写作」），直接给主题或原稿
  2. 第一关先看作品靠什么站住：用户给的经历 / 事实 / 数字 / 原话 / 判断 + 查到能核验的案例数据，材料不足时研究、追问或缩短，绝不重复解释灌字数
  3. 活人感来自材料、说话位置、最后才是语气：知道一些事、也有不知道的地方，敢下判断、偶尔岔开一句再接回来；不要理解成口头禅、粗口、错别字和网络梗
  4. 成稿硬禁令：正文严禁冒号、破折号、“不是……而是……”及同类翻案句，清除商业黑话和模型惯用黑话
  5. 现实内容额外核验事实、引语、数据与用户亲历；虚构内容每段仍要有动作、选择、关系或信息变化
- **安装**：把仓库链接发给 Agent 安装：https://github.com/KKKKhazix/human-writing（显示名「活人感写作」；Agent 不支持直接安装时手动把 human-writing/ 目录拷进 skills 文件夹）
- **怎么用它搞钱**：接公众号 / 知乎 / 小红书长文代写与改稿单：材料核验门 + 硬禁令清单是“不像 AI 写的”可验收标准；或给自己的账号批量出活人感长帖
- **来源**：[KKKKhazix/human-writing](https://github.com/KKKKhazix/human-writing) · ⭐5104 MIT（2026-08-11 推送；注：与库内 qu-ai-wei / shuorenhua 等纯改写条目的区别是创作端——从零写出活人感，而非事后改写；X 原帖 @samxie52 2026-10-30 15:47 北京流水线帖，作者称清掉 69 处破折号）

### avoid-ai-writing（英文去 AI 味：审计+改写+收敛迭代）
- **一句话**：专治英文写作里的 AI 腔：先按模式目录审计出所有 AI 痕迹，再按你的声音改写，改到检测收敛为止——适合写 X 英文帖、Amazon Listing、冷邮件、着陆页文案，要过"人味"关的人
- **核心用法**：
  1. 先读 patterns.md 全文再动手：词级分层 + 模式目录 + 语境/人声档案是必读项
  2. 两档模式：detect 只出审计报告不动原文；edit-in-place 按授权范围改，普通清理只做最小针对性改词、不重组结构
  3. 四种人声档案：casual / professional / technical / warm / blunt，按你的声音改而不是改成一种"人味"
  4. 改完跑收敛迭代：多轮改到模式不再命中为止；但信号不是定罪——检测器对非母语作者误报率 60%+，别当学术/招聘裁决依据
  5. 零外部依赖：不调 API、不联网，Claude Code / Cursor / VS Code Copilot / OpenClaw 通吃
- **安装**：`git clone https://github.com/conorbronsdon/avoid-ai-writing ~/.claude/skills/avoid-ai-writing`（或 `/plugin marketplace add conorbronsdon/avoid-ai-writing`）
- **怎么用它搞钱**：接英文内容"去 AI 味"改稿单（X 英文帖、Amazon Listing、冷邮件、着陆页文案）：按篇收费；或打包进出海内容代运营流程当质检门。
- **来源**：[conorbronsdon/avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) · ⭐7054 MIT（2026-11-11 推送；SKILL.md 33.3KB 已核验；⚠️ 规则按英文校准，中文需另配语言规则）

### Dodaios/ste80-humanizer（去 AI 味两遍改写法：Karpathy STE80 方法）
- **一句话**：按 Karpathy 分享的“80% ASD-STE100”方法把 AI 味文字改回人写的：第一遍清掉 26 种 AI 痕迹，第二遍按简明技术英语重搭句子——适合改文章、README、邮件、帖子的人。
- **核心用法**：
  1. Pass 1 清 26 种痕迹：不是…而是…、三连排比、满屏破折号、假金句、机器人收尾等，按编号汇报改了哪几条
  2. Pass 2 按 STE 80% 重搭：一句一个意思、短句、主动语态、简单时态；不逐句打补丁，整段重述
  3. 三档模式：默认 Humanize、轻改 Light（只动超长句与多意图句）、严格 Strict（流程与安全文本）
- **安装**：`npx skills add Dodaios/ste80-humanizer`
- **怎么用它搞钱**：接英文内容去 AI 味改稿单：X 英文帖、Amazon Listing、冷邮件、着陆页按篇收费；或打包进出海内容代运营当质检门。
- **来源**：[Dodaios/ste80-humanizer](https://github.com/Dodaios/ste80-humanizer) · ⭐1459 MIT（SKILL.md 14.9KB 已核验；2026-11-24 推送；X @Feljoy_ix 2026-11-27 推荐，同套清单当日 4 位作者重复分享）

### chujianyun/skills（46 个个人 skills：去 AI 味的 remove-ai-flavor 在内）
- **一句话**：作者的 46 个个人 skills 合集，库内收的是其中去 AI 味的 remove-ai-flavor：诊断/轻改/深改/终稿四档，专治套话、空洞大词、破折号滥用与翻译腔——适合改公众号稿、自媒体稿、口播稿的人。
- **核心用法**：
  1. 先定处理深度：诊断只出问题清单、轻改最小改动、深改重排主线与段落、终稿直接出可发布版；没说明默认轻改
  2. 先保留骨架再清理味道：核心观点、事实数据、作者语气不动，再清套路开场（“在这个时代…”）、生硬连接（“综上所述”）、空洞大词与三连排比
  3. 改写原则：删套话直接切入、用具体场景替代抽象形容词、长句拆短、破折号改冒号/逗号、列表该留则留；不为像人写而加夸张情绪与口水话
- **安装**：`git clone https://github.com/chujianyun/skills.git`（用 skills/remove-ai-flavor/）
- **怎么用它搞钱**：接中文内容去 AI 味改稿单：公众号终稿、口播稿、课程稿按篇收费；或打包进自媒体代运营当发稿前最后一道门。
- **来源**：[chujianyun/skills](https://github.com/chujianyun/skills) · ⭐768（skills/ 下 46 个 SKILL.md 已核验，remove-ai-flavor 7.2KB；2026-11-24 推送；LICENSE 为 CC-BY-NC-SA，非商用，商用前需确认授权；X @wuan2026 2026-11-28 自媒体 14 技能流水线）

### google-gemini/demolab（Google 官方 2 件套：deep-research 查资料带出处 + 网页去 AI 味）
- **一句话**：Google 官方开源的 2 个 Skill：deep-research 把大问题拆 3–5 个小问题并行查、关键数字回一手来源核对、结论全带可点开的出处链接；gemini-frontend-design 按一份网页设计规矩做页面，专治左右对半模板、标题上小标签、卡片套卡片的 AI 味——适合做调研、写带出处的文章、做落地页的人。
- **核心用法**：
  1. 按需单装：`npx skills add google-gemini/demolab --skill deep-research` 或 `--skill gemini-frontend-design`（Codex/Claude Code/Cursor/Antigravity 都能装）
  2. deep-research：大问题拆 3–5 个不重叠小问题，并行查；关键数字回一手来源核对，不拿搜索摘要当证据；最后出带可点链接的报告，来源矛盾处单列「未解决」
  3. gemini-frontend-design：先定视觉方向、首屏贴合页面类型；避开三类写法（首屏左右对半、标题上方小标签、卡片套卡片）；电脑+手机宽度各看一遍再按清单自检
  4. 注意：两份 SKILL.md 均为纯文字流程，无脚本；deep-research 为实验性质，README 声明不属于 Google 官方支持产品
- **安装**：`npx skills add google-gemini/demolab --skill deep-research`（两个一起装再加 `--skill gemini-frontend-design`；README 官方推荐装法）
- **怎么用它搞钱**：接带出处的调研/选题单：竞品调研、选题查证、知识图文的"每条结论都能点开核对"当谈单证据；或给客户做不像 AI 做的落地页/官网，按页收费。
- **来源**：[google-gemini/demolab](https://github.com/google-gemini/demolab) · ⭐10247（skills/deep-research 与 skills/gemini-frontend-design 两个 SKILL.md 已核验；Apache-2.0；2026-10-20 建仓、11-30 推送；X @Mileson07 2026-11-30 推荐，长文 Article 全文经 fxtwitter API 核验；⚠️ 实验性质，README 声明不属于 Google 官方支持产品）

### erkamyaman/unslop-anything（App/网站去 AI 味：先打分再动手改，改完复测）
- **一句话**：专治“应用一看就是 AI 写的”：检测规则扫移动端 App 与网站（紫蓝渐变、模板化表达、破折号排比、标题动不动加冒号……），先出带分数的诊断报告，再动手改、改完复测——适合做 App / 网站交付、给客户改稿的人。
- **核心用法**：
  1. 先诊断：`npx unslop-anything` 后对 agent 说 `/unslop-anything review my app`，只出报告不动手
  2. 再动手：`/unslop-anything treat checkout` 按商定方向改，改完验证前后对比
  3. 想换风格直接指定：`/unslop-anything style ios-native`（material-you / ios-native / monochrome / editorial 四套现成设计系统）
  4. 只想快速扫一遍：`npx unslop-anything detect src/`（--json 进 CI，--sarif 进 GitHub 代码扫描，--list-rules 看全部规则与修法）
  5. 立项留档：`chart` 命令写一份 .unslop-anything/chart.md，下次复查不再重复 flag 已接受的例外
- **安装**：`npx unslop-anything`（零依赖；Claude Code / Codex / Cursor / OpenCode / Gemini CLI / GitHub Copilot 都能用）
- **怎么用它搞钱**：接 App / 网站“去 AI 味”精修单：先拿诊断报告当谈单证据，改完复测分数当交付凭证；或给 vibe-coded 产品做上线前审美验收，按次收费。
- **来源**：[erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) · ⭐5246（skills/unslop-anything/SKILL.md 已核验；MIT；2026-11-09 建仓、11-30 推送；X @Joeynqsc 2026-11-30 推荐，fxtwitter API 核验；首轮浏览器任务误报账号为 @JoeyAI777，已按 fxtwitter 直读纠正；帖称 600+★ 与 API 1371★ 不符，以 API 为准；帖称“33 条规则、500 万+ App 评价”作者自注未核实）

### FeedHive/ai-slop-detector（交稿前逐条对：120 条 AI 味特征清单）
- **一句话**：交稿前逐条对的 AI 味检查清单：120 条特征分 9 类，写时避开、审稿时逐条标出原文与改法——适合写推文/文章/脚本、发前想过一遍 AI 味检查的人。
- **核心用法**：
  1. 写时避开：按 9 类 120 条特征写，具体事实/名字/数字/plain 动词优先，不编细节凑数
  2. 审稿时逐条标：命中哪条（编号 + 名称）+ 原文 + 一句话改法，不重写全文、不打分、不猜是不是 AI 写的
  3. 单条命中算轻微，成簇出现才重点改
  4. 与改写类 skill 搭配：先 detector 扫一遍，再用 humanizer 改
- **安装**：`npx skills add FeedHive/ai-slop-detector`（Claude Code 与 Codex 可用；patterns.json 可直接当清单用）
- **怎么用它搞钱**：接写稿/改稿单：交稿前用清单过一遍当质检卖点；或自己运营账号，发前逐条扫、少翻车。
- **来源**：[FeedHive/ai-slop-detector](https://github.com/FeedHive/ai-slop-detector) · ⭐160（SKILL.md 22.5KB 已核验，120 条特征逐条带坏例子与改法；MIT；2026-10-12 推送；X @joganicpe 2026-12-07 清单推荐）

## 提示词

> 提示词本身也是生产力：prompt-master 把"写好提示词"变成标准化流程，skill-creator 教你把任何工作流封装成可复用的 skill。

### nuyoah-ai-works/nuyoah-outfit-asset-generator（服装资产板：整套+拆件一张图，跨套混搭复用）
- **一句话**：把一张穿搭参考图整理成横向 3:2 服装资产板：左侧整套造型、右侧上衣/外套/下装/鞋饰拆件可单独截图复用混搭；适合 AI 视频角色服装参考与服装商家素材整理。
- **核心用法**：
  1. 先分清参考图可见设计、合理补全与无法确认细节，不把补全写成事实
  2. 每件写材料+工艺+物理表现（垂坠/褶皱/接缝），不许全套偷懒成真丝薄纱黄铜
  3. 左侧整套用幽灵人台呈现不露脸，右侧拆件独立正面、编号短标签
  4. 只要求分析或 Prompt 时只出文字，明确要求生图才调用生图工具，并交付实际用的完整 Prompt
- **安装**：`npx skills add nuyoah-ai-works/nuyoah-outfit-asset-generator -g -y`
- **怎么用它搞钱**：接服装商家/短剧团队服装资产整理单：一套参考图变可混搭资产板，后续换装视频少抽卡；自己角色 IP 先建服装资产库
- **来源**：[nuyoah-ai-works/nuyoah-outfit-asset-generator](https://github.com/nuyoah-ai-works/nuyoah-outfit-asset-generator) · ⭐76（SKILL.md 4.5KB 已核验；MIT；2026-09-29 推送；GitHub `服装 skill` 关键词命中）

### LearnPrompt/awesome-seedance（Seedance 提示词证据库：原帖核对+跨模型复测+可装 skill）
- **一句话**：不是提示词堆砌：上千个 Seedance 案例逐个对回原帖核对、数百个跨模型复测（连没复现的也公开）、沉淀可复用模板与可安装的视频 skill，数据每日同步；适合做 Seedance 短片、广告与短剧，先查验证过的写法再生成。
- **核心用法**：
  1. 先看原片与复跑对照：同一提示词换模型还成不成立，证据摆在明面
  2. 按题材找模板：汽车、时尚、史诗奇幻等分题材 skill，套结构换主体
  3. 案例带出处：每条能追到原帖，学的是可验证的手法不是传闻参数
  4. 注意边界：复测验证的是原提示词复跑，新生成内容未逐条测过，仓库已注明
- **安装**：见仓库 README 的安装说明，按官方方式装对应 skill（本条不复录安装命令）
- **怎么用它搞钱**：接 Seedance 广告/短剧单先查同题材验证案例，少抽卡少返工；把模板沉淀成自己的交付 SOP，报价时拿复测证据说话
- **来源**：[LearnPrompt/awesome-seedance](https://github.com/LearnPrompt/awesome-seedance) · ⭐2935（15 个 SKILL.md 已核验；MIT；2026-12-21 推送；GitHub `seedance skill` 关键词命中）

### freestylefly/awesome-gpt-image-2（GPT Image 2 风格库：530+ 案例+工业级模板，Prompt as Code）
- **一句话**：GPT-Image2/2.5 提示词与案例库做成可调用的 skill：530+ 案例、20+ 套工业级模板，按模板分类→风格标签→场景标签→最近案例匹配，输出可直接复制的生产级提示词——适合做海报、产品图、信息图、品牌视觉，提示词总靠试的人。
- **核心用法**：
  1. 先读风格库 reference 再选模板：模板名、分类、标签以仓库数据为准，不凭记忆编
  2. 按目标产物路由：产品/海报/UI/信息图/品牌/摄影/插画/角色/场景/历史/文档，先定类再选风格
  3. 一个模板明显最强就直接用；几个都 plausible 时给 2–3 个选项带理由让你选，不替你拍板
  4. 最终提示词按六块拼：主体任务、构图版式、视觉风格材质、文字标签要求、画幅输出、约束与负面细节，附模板名与案例 ID 可追溯
  5. 中文需求默认出中文提示词；多图变体复用同一模板只变主体/构图/配色/场景，保持系列感
- **安装**：`npx skills add freestylefly/awesome-gpt-image-2 --skill gpt-image-2-style-library --global --copy`
- **怎么用它搞钱**：接视觉图单时先查风格库选模板：案例背书的提示词一次命中率更高，返修轮次少，系列图风格统一好交付
- **来源**：[freestylefly/awesome-gpt-image-2](https://github.com/freestylefly/awesome-gpt-image-2) · ⭐36901（gpt-image-2-style-library SKILL.md 57 行已核验；MIT；2026-12-14 推送；GitHub `prompt skill` 关键词命中）

### smixs/visual-skills（戏剧先行：先有导演，再谈模型语法）
- **一句话**：把电影 dramaturgy 压成 Agent 能执行的硬规则再写提示词：一情绪、三镜头、三细节、一终帧，每行都是摄影机能拍到的物理事实，而不是“cinematic, epic lighting, 4k”四个形容词——适合用 Seedance/Kling/Veo 做 5–30 秒短片、抽卡率居高不下的人。
- **核心用法**：
  1. `video` skill 是薄路由器，强制按序加载：dramaturgy（场景公式/节拍/镜头功能/节奏）→ 12 条通用规则（提示词骨架、人物锚点、show-don't-tell、时长纪律、终帧规则）
  2. 再加载一个模型文件（seedance/kling/veo）：精确语法、多镜标记、对白协议、参考标签、失败模式与修法
  3. 按需加载任务模块：分镜、animatic 关键帧、类型套路、提示词修复骨架、镜头与灯光词汇；超 15 秒加 retention pass 站观众视角找无聊点
  4. 输出前过检：六点 dramaturgy 检查、每镜头三细节审计、retention 检查，不过检的提示词不交付
  5. `image` skill 管静帧（编辑/产品摄影、海报、风格抽取、角色连续性），两 skill 串联：image 出定妆与关键帧，video 用 motion brief 转动态
- **安装**：`npx skills add smixs/visual-skills`
- **怎么用它搞钱**：接 AI 短片提示词/导演单：卖的不是形容词堆砌而是可拍的分镜与终帧设计，客户抽卡次数降下来就是复购理由
- **来源**：[smixs/visual-skills](https://github.com/smixs/visual-skills) · ⭐1036（2 个 SKILL.md，image 146 行已核验，craft 在 references；⚠️ CC-BY-4.0 需署名；2026-12-14 推送；GitHub `seedance skill` 关键词命中）

### jnMetaCode/ai-shortfilm-prompts（五段式电影感短片提示词：Mx-Shell 结构）
- **一句话**：用《Zombie Scavenger》验证过的五段式结构生成可直接粘进视频模型的电影感提示词（Seedance/Sora/Kling/即梦/Veo 通吃）：核心主题→人物场景→氛围质感→镜头规则→逐秒分镜——适合做变身、战斗、亲情催泪类 AI 短片的人。
- **核心用法**：
  1. 信息够就直接写：类型（变身/多镜叙事/情感叙事/氛围单镜/战斗/角色海报）、时长、主体、场景、风格五项齐了跳过提问
  2. 信息不够最多问 2–3 个关键问题（类型+时长优先），不审问——先出初稿再迭代
  3. 按类型加载对应模板，输出五段式：主题标签、人物与场景、氛围与画质、镜头规则、逐秒/逐镜分镜
  4. 附 2–3 条写法说明点出可调处（如触发词避开 IP 名防 Seedance 拦截），再给一行目标模型的专属建议
  5. 模型差异写死在流程里：Sora 偏简洁、Kling 对 IP 名宽容、Seedance 拦 IP 名，换模型只改尾巴不改结构
- **安装**：`npx skills add jnMetaCode/ai-shortfilm-prompts`
- **怎么用它搞钱**：接 AI 短片提示词/分镜单：五段式结构稳定出片率，客户拿提示词直接生成；或自己批量做变身/催泪短片账号，模板换题材复用
- **来源**：[jnMetaCode/ai-shortfilm-prompts](https://github.com/jnMetaCode/ai-shortfilm-prompts) · ⭐640（SKILL.md 411 行已核验；MIT；2026-12-07 推送；GitHub `short video skill` 关键词命中）

### prompt-master
- **一句话**：专职"提示词工程师"角色，把一句话需求变成可直接粘贴的生产级提示词，适合天天要调 AI 工具的人
- **核心用法**：
  1. 先确认目标工具再动笔（Claude / ChatGPT / Midjourney / Cursor 写法完全不同），含糊就问，最多问 3 个澄清问题
  2. 静默提取 9 个维度：任务 / 目标工具 / 输出格式 / 约束 / 输入 / 上下文 / 受众 / 成功标准 / 示例，缺关键项才追问
  3. 按目标工具路由写法：Claude 用 XML 标签分段、推理模型（o3/o4）只给短指令绝不加"一步步思考"、Midjourney 走画面描述模板
  4. 输出格式固定：单个可复制提示词块 + 🎯目标行（一句话说明优化了什么）+ 必要时 1-2 行粘贴前准备说明，不加废话
- **安装**：`git clone https://github.com/nidhinjs/prompt-master.git ~/.claude/skills/prompt-master`
- **怎么用它搞钱**：接"提示词代写 / 优化"单；或把它嵌进自己的 AI 工作流产品里当标配模块
- **来源**：[nidhinjs/prompt-master](https://github.com/nidhinjs/prompt-master) · ⭐17450

### skill-creator
- **一句话**：Anthropic 官方 skill，教你从零创建、测试、迭代一个 skill，适合想把自己的工作流变成资产的人
- **核心用法**：
  1. 先抓意图：从对话里提取"要让 Claude 会做什么、什么时候触发、输出什么格式"，用户确认后再写
  2. 按标准骨架写 SKILL.md：`name/description`（description 是触发器，要写得"pushy"一点多列触发场景）+ 正文指令 + 可选的 scripts/references/assets 三层渐进加载
  3. 写 2-3 个真实测试 prompt 跑一遍，存进 evals/evals.json；能量化就加断言，不能就定性看
  4. 根据测试结果改一版再测，循环到满意；最后跑 description 优化器提升触发准确率
- **安装**：`npx skills add anthropics/skills`
- **怎么用它搞钱**：把验证过的 skill 打包卖（kk 的 13 视频库就是这么攒出来的）；或给企业做定制 skill 咨询，一个 skill 一份报价
- **来源**：[anthropics/skills](https://github.com/anthropics/skills) · ⭐212269

### cangjie-skill（书/播客蒸馏成 skills）

- **一句话**：把一本书、长视频转写、播客、课程蒸馏成一组可被 Agent 调用的 skills（方法论/决策框架/清单原子化），适合想把知识变成生产力工具的人
- **核心用法**：
  1. 准备文本来源（PDF/EPUB/转写稿）+ 元信息（书名+作者+出版年）；视频/播客先拿转写文本——绝不凭记忆蒸馏
  2. 确认使用目的：自己学→single 模式；接入工作流/跨书组合→pack 模式
  3. 跑 RIA-TV++ 五阶段流水线：整书理解→5 agent 并行提取→三重验证→能力卡→压力测试→`cangjie.py compile` 编译交付
  4. 首次先蒸馏 1 份试点验证流程再批量；确定性脚本需 Python 3.10+ 和 PyYAML
- **安装**：下载 [v2.5.0 Release 包](https://github.com/kangarooking/cangjie-skill/releases) 解压安装完整目录（或 `git clone https://github.com/kangarooking/cangjie-skill`）
- **怎么用它搞钱**：把行业经典书/课程蒸馏成专属 skills，打包卖"知识工具箱"；或给企业做知识资产 skill 化咨询
- **来源**：[kangarooking/cangjie-skill](https://github.com/kangarooking/cangjie-skill) · ⭐13957

### alchaincyf/nuwa-skill（蒸馏任何人的思维方式：心智模型+决策启发式+表达 DNA）
- **一句话**：蒸馏任何人的思维方式：输入一个名字，自动调研、提炼、验证，产出带心智模型、决策启发式和表达 DNA 的 skill，让乔布斯、芒格、费曼都给你打工
- **核心用法**：
  1. `npx skills add alchaincyf/nuwa-skill`（自动识别 runtime；或告诉 agent“帮我安装这个 skill：https://github.com/alchaincyf/nuwa-skill”）
  2. 输入一个名字：女娲自动完成调研→提炼→验证全流程
  3. 蒸馏产物：心智模型、决策启发式、表达 DNA，可直接作为 agent 的思维方式调用
  4. 适用：向名人/专家学决策和表达，或把某个人的工作方式固化成可复用的 skill 资产
- **安装**：`npx skills add alchaincyf/nuwa-skill`
- **怎么用它搞钱**：接“专家思维蒸馏”咨询：给企业/创作者把创始人或专家的决策方式做成 agent skill，按人收费；或把蒸馏出的名人思维包做成课程/模板卖
- **来源**：[alchaincyf/nuwa-skill](https://github.com/alchaincyf/nuwa-skill) · ⭐41254

### showheyohtaki/motion-prompt（运镜/动效名词库：192 个名字，先翻词典再提需求）
- **一句话**：192 个运镜/动效/转场/UI/落地页/照片风格的名词库，每个名字配一段动图、一句含义和一句"怎么向 AI 提"——不知道某个运镜叫什么时，先翻词典再提需求，适合跟 AI 讲画面、写分镜、做动效的人
- **核心用法**：
  1. `npx skills add showheyohtaki/motion-prompt`，不知道名字时让 skill 打开图库（`pick`）：看图勾选要的效果，选完一键发给 AI
  2. 按编号精确引用：每个元素有三位编号（#012）+ 中/英/日/西/繁五种语言名字，提示词里直接写"用 #012、#045"，不用再绕弯描述
  3. 查词：`search <词>` 按场景描述找运镜（如 search typewriter text），`get <编号>` 取该元素的时序/缓动规格与现成代码
  4. 落地三路：原样搬进项目（Canvas/Remotion/CSS/SVG/Lottie/After Effects）、转成视频或生图模型的提示词、或照着给人写 brief
  5. 自建词典：make-your-own/ 里有现成提示词与渲染脚本，照着给自己的领域、自己的语言也做一本
- **安装**：`npx skills add showheyohtaki/motion-prompt`（需 Node；图库在线看，中/英/日/西/繁五语）
- **怎么用它搞钱**：接分镜/动效 brief 单：客户说不清要什么效果时，先让他看图勾选，需求一次对齐少返工；或把"运镜词典"做成自己的接单工具，报价时按编号列效果清单。
- **来源**：[showheyohtaki/motion-prompt](https://github.com/showheyohtaki/motion-prompt) · ⭐3082 MIT（2026-11-11 推送；SKILL.md 14.7KB 已核验）
### zhouwei713/gpt-image-2-prompting-skill（GPT-Image-2 提示词：8 槽位视觉简报法）
- **一句话**：把含糊的出图需求写成可直接用的 GPT-Image-2 提示词：先定图型，再按 8 个槽位填视觉简报——适合做海报、封面、信息图、概念图、品牌视觉的人。
- **核心用法**：
  1. 先定图型再写提示词：海报/UI/信息图/概念图/包装/分镜等 12 种图型各有写法，不先定图型不写词
  2. 按 8 槽位填：图型→核心主体→构图布局→支撑模块→视觉基调→材质纹理→字体标注→画幅比，缺一项就补问
  3. 把“高级感/电影感/氛围感”这类虚词翻译成具体指令（高级感=克制布局+有限配色+干净字体+留白），并可把单条提示词扩展成同结构系列（换时代/城市/职业/情绪）
- **安装**：`git clone https://github.com/zhouwei713/gpt-image-2-prompting-skill.git`
- **怎么用它搞钱**：接生图提示词单：海报、封面、信息图按套出提示词 + 出图；或把提示词系统做成自己的接单工具，报价时按图型列清单。
- **来源**：[zhouwei713/gpt-image-2-prompting-skill](https://github.com/zhouwei713/gpt-image-2-prompting-skill) · ⭐59 MIT（SKILL.md 13.8KB 已核验；2026-05-31 推送；X @wuan2026 2026-11-28 自媒体 14 技能流水线）


---

---

## 收录标准

- 源仓库 star > 20（官方 / 新库可破格，需注明原因）
- 一年内有更新
- skill 有真实可用内容（SKILL.md 或等价文档），纯链接列表不收
- 热度看 GitHub star + 更新时间交叉验证，不单独信分发站的 install 数（防刷量）
- 与库内现有条目去重，宁缺毋滥

## 和 13 个视频库的关系
- 2026-11-24（20:43 档）：v5.9 追加 3 条（营销增长 3：hugohe3/ppt-master 79912★ 文档一句话变原生可编辑 PPTX（真实形状/数据图表/母版/切换动画 + 讲稿旁白 + 自播放讲解视频；SKILL.md 10.3KB 路由工作流已核验；MIT；2026-11-20 推送；flowy 7 日 +2,005；6,220 forks）；ScrapeCreators/social-media-research-skills 7851★ 社媒调研 13 件套（outlier-post-finder/comment-mining/ad-library-teardown 等 SKILL.md 已核验；MIT；2026-08-26 推送；需配 ScrapeCreators API key；X @GaoShanZkk 推荐）；PenglongHuang/chinese-novelist-skill 5548★ 中文长篇小说创作（三层递进问答 + 中断续写 + 自动校验，SKILL.md 4.6KB 已核验；LICENSE 文件为 MIT 文本；2026-11-25 推送；X @Chenfacai0 推荐）），共 202 个 skills；星数刷新 130 项（159 处来源行，一日涨幅）：mvanhorn/last30days-skill 73496→74294（+798，仍是全库单日最陡）、heygen-com/hyperframes 88998→89630（+632）、anthropics/skills 199523→200032（+509，破 20 万）、Nutlope/hallmark 60122→60622（+500）、blader/humanizer 72770→73237（+467）、kajisho5/ffmpeg-skill 10266→10732（+466）、heydamir/unslop 20879→21317（+438）、lemomo-ai/lemo-opuscar 20333→20723（+390）、kaomei/stickman-video-director 7736→8093（+357）、Jakeschincariol/instagram-agent-skill 8677→9021（+344，破 9 千）、OpenMontageInc/OpenMontage 82756→83092（+336）、AgriciDaniel/claude-seo 31950→32215（+265）、coreyhaines31/marketingskills 62278→62482（+204）、Jakeschincariol/youtube-agent-skill 7145→7325（+180）、Vincentwei1021/video-shotcraft 22296→22457（+161）、openfilm/openfilm 9153→9304（+151）、conorbronsdon/avoid-ai-writing 6124→6267（+143）、HeyChengC/wallstreet-explainer 1179→1319（+140）、wheresryan22/anatomy 28916→29056（+140）、mromidev/claude-animated-shorts 4712→4826（+114）、eternityspring/shuohao-skills 6996→7093（+97）、Jakeschincariol/founder-skill 4785→4879（+94）、zenstory-ai/drama-skills 4859→4953（+94）；其余 104 项小幅上涨；3 回落（各 −1：LeoYeAI/seedance-skills 55→54、ponyodong2026/ponyo-cover-anchor-system 233→232、yuwen-cool/yuwen-publish-precheck 820→819）；去重/淘汰/记信号：GitHub `claude skills` 前 30 全已入库或淘汰（前 15：ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill/youtube-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向、day-trader-skill 日内交易决策类不收淘汰先例延续；sergebulaev/linkedin-skills 6192★ LinkedIn 场景淘汰先例延续；第 16–30 位：founder-skill/mromidev 库内已有仅刷新；其余不收：linkedin-agent-skill 3954★ LinkedIn 场景、aldegad/sprite-gen 4253★ 游戏精灵图向、davepoon/buildwithclaude 3795★ 纯目录、aiwithremy/claude-skills-llm-council 3266★ 决策咨询向、elementalsouls/Claude-OSINT 3133★ 安全向、jherrodthomas/automotive-skills-suite 2880★ 汽车向、Motionsites-AI/claude-skill 2531★ 落地页设计向、mrgoonie/claudekit-skills 2246★ 无 LICENSE 且 2026-04-03 后未更新、Jakeschincariol/trader-skill 2083★ 交易决策类、Gabberflast/academic-pptx-skill 1682★ 学术 PPT 场景不合、mohitagw15856/pm-claude-skills 1601★ 产品管理开发向、huangserva/skill-prompt-generator 1534★ 无 LICENSE 且 2026-05-10 后未更新记观察）；X 侧新核验不收：nicobailon/visual-explainer 11264★ 终端图表转 HTML 讲解（开发/文档向，与五章节不匹配）；LottieFiles/motion-design-skill 3654★ 动效十二法则（SKILL.md 明言 UI 向，与视频生产不匹配，记动效需求信号）；Panniantong/Agent-Reach 114542★ 跨平台热题检索 CLI（无 SKILL.md、非 skill 形态，记需求信号）；K-Dense-AI/scientific-agent-skills 58366★ 科研向；joeseesun/qiaomu-mac-software Mac 年度海报（生活工具向）；Shorts Studio（@dwarffy_ 推荐，仓库链接需私信索取无法验证，记信号：零成本出片 + 接单变现路径）；@Emad0x1“6 个 Muse 视频 Skill”仅核实 2 个为库内已有，其余 4 个未核实不补全；11-22 暂缓 5 候选仍待 kk 确认、未发布（nexu-io/openmotion 15752→16044 +292，hotskills.dev 本周 rising 前列；Ootto-AI/claude-content-skills 556→565；whaleyxbt/claude-motion 1046→1052；Nyxera0x/cutaway 452→471；iart-ai/motion-skills 2099→2142）；另记观察：HKUDS/CLI-Anything 64902★ 桌面软件 agent 化 CLI（开发/办公向）、shinyobjectz/raea 4721★ 仍 0 个 SKILL.md；skills.sh All Time 仍老面孔（find-skills/grill-me/hyperframes 簇库内已有；flowkit reddit-automation 1.5M 对 31★、runcomfy video-edit 452.2K 对 61★、gencraft ai-music 697.0K 对 3★、uizze ios-design 420.3K 对 85★，防刷量均不收；Trending（24h）无库外新面孔，dev/设计向为主）；skillhub.cn 抖音热点望远镜/追踪器两个 SkillHub 原生 skill（@user_fb71c45d，v1.5.0，下载约 750/716，需付费 guaikei API token，无 GitHub 源码可交叉验证），只记需求信号（抖音热点/竞品对标数据采集），0 收录；X 侧：按任务体要求恢复 @Hjn8899 登录态只读浏览器任务（仅搜索、无任何互动；kk 2026-10-19 指令针对账号运营发帖/互动，本次不涉及），9 组关键词 × Latest + 账号抽查，登录态正常、未遇拦截/真人验证；22 帖命中（视频 8、文案/获客 9、其他 5），其中 3 条经三维核验新收（见上），其余均为库内已有或淘汰先例；背景事件：11-25 上午多账号转述 Anthropic Skills over MCP 公开测试 + Claude Plugins 页上线（无具体可装仓库，记生态信号）；Last30Days 是 48 小时内被多个中文账号重复推荐的唯一单一 Skill；热度洞察一句话：中文搞钱人群此刻最想要“装上就能出片、出爆款、接单变现”的交付型 skill——视频类要零成本成片（Shorts Studio 信号）与剪辑流水线（ffmpeg 一日 +466、Remotion 工作流），获客类要评论区挖需求与竞品拆解（本轮新收 social-media-research-skills），而 PPT 成稿（ppt-master 79,912★）与小说推文素材（chinese-novelist）是营销章新开的两条交付线；头部仍在加速——last30days 一日 +798、hyperframes +632、anthropics/skills 破 20 万、unslop +438，去 AI 味与复盘/剪辑双线并行；11-22 暂缓的 5 个候选仍在等 kk 确认。

- 这个库是"工具层"：装上就能用的 skills
- [x-viral-video-skills](https://github.com/kkone1238899/x-viral-video-skills) 13 个分类库是"方法层"：爆款生产方法
- 两边互补，互链不合并

- 2026-11-25（20:43 档）：v6.0 追加 6 条（视频生产 6：lixiaoxiao9888-create/manju-laoli-skill 3136★ 短剧/漫剧工业化全流程（1 总控 + 10 子技能 + 48 份规则库 + 机检脚本，SKILL.md 137KB；MIT；2026-11-19 推送；X @Chenfacai0 推荐，同事 20 多部短剧、红果一部破 5,000 万播放为作者说法）；masonmosen/muse-video-prompt-skill 290★ Muse 内置视频六段式提示词→拼长片→抽帧验证闭环（SKILL.md 3.3KB + 6 份 references + 案例库；MIT；2026-11-05 推送）；sonlovinbot-team/Muse-animated-short-film 160★ 2D 动画短片端到端管线（SKILL.md 7.9KB + 「The Last Lantern」8 场真实项目；MIT；2026-10-31 推送；SKILL.md 为越南语，流程与语言无关已注明）；LuoJiangYong/muse-video-skill 200★ 六角色虚拟剧组前期策划引擎（SKILL.md 6.0KB + CONSTITUTION + 两套完整示例；MIT；2026-09-30 推送）；harry0703/MoneyPrinterTurbo 145733★ 一键出片（SKILL.md 9.6KB；MIT；2026-11-25 推送；需配 LLM 等 API key）；Remocn/remocn 1912★ 935 个 Remotion 现成组件（5 个 SKILL.md，主 skill 16.1KB；MIT；2026-11-25 推送；原帖「AI 规划分镜」为转述口径，仓库本身是组件库已注明）），共 208 个 skills；星数刷新 130 项（157 处来源行，相对今晨 v5.9 的涨幅）：mvanhorn/last30days-skill 74294→75169（+875，仍是全库最陡）、heygen-com/hyperframes 89630→90215（+585，破 9 万）、anthropics/skills 200032→200576（+544）、Nutlope/hallmark 60622→61154（+532）、heydamir/unslop 21317→21768（+451）、lemomo-ai/lemo-opuscar 20723→21165（+442）、kajisho5/ffmpeg-skill 10732→11146（+414）、blader/humanizer 73237→73625（+388）、hugohe3/ppt-master 79912→80234（+322，破 8 万）、Jakeschincariol/instagram-agent-skill 9021→9334（+313）、OpenMontageInc/OpenMontage 83092→83367（+275）、kaomei/stickman-video-director 8093→8357（+264）、AgriciDaniel/claude-seo 32215→32442（+227）、coreyhaines31/marketingskills 62482→62672（+190）、wheresryan22/anatomy 29056→29229（+173）、Vincentwei1021/video-shotcraft 22457→22616（+159）、Jakeschincariol/youtube-agent-skill 7325→7476（+151）、mromidev/claude-animated-shorts 4826→4954（+128）、openfilm/openfilm 9304→9422（+118）、ScrapeCreators/social-media-research-skills 7851→7966（+115）、Jakeschincariol/founder-skill 4879→4975（+96）、zenstory-ai/drama-skills 4953→5026（+73，破 5 千）；其余 107 项小幅上涨；1 回落（oil-oil/oil-cover 309→308，−1）；去重/淘汰/记信号：GitHub `claude skills` 前 30 全已入库或淘汰（前 15：ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill/youtube-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向、day-trader-skill 日内交易决策类不收淘汰先例延续；sergebulaev/linkedin-skills 6217★ LinkedIn 场景淘汰先例延续；第 16–30 位：founder-skill/mromidev 库内已有仅刷新；其余不收：linkedin-agent-skill 3998★ LinkedIn 场景、aldegad/sprite-gen 4272★ 游戏精灵图向、davepoon/buildwithclaude 3798★ 纯目录、aiwithremy/claude-skills-llm-council 3283★ 决策咨询向、elementalsouls/Claude-OSINT 3149★ 安全向、jherrodthomas/automotive-skills-suite 2879★ 汽车向、Motionsites-AI/claude-skill 2580★ 落地页设计向、mrgoonie/claudekit-skills 2245★ 无 LICENSE 且 2026-04-03 后未更新、Jakeschincariol/trader-skill 2100★ 交易决策类、Gabberflast/academic-pptx-skill 1703★ 学术 PPT 场景不合、mohitagw15856/pm-claude-skills 1603★ 产品管理开发向、huangserva/skill-prompt-generator 1534★ 无 LICENSE 且 2026-05-10 后未更新记观察）；X 侧新核验不收/暂缓：useapi/muse-api 63★ 第三方付费 API 中转（需 USEAPI_TOKEN + Muse 账号接入 useapi.net），星低且偏 CLI 接入、暂缓记观察；google/stitch-skills 约 1.1 万星（X 称连续四天上榜）网页设计向淘汰先例；Emil Kowalski 17–19 个 UI skills 设计向；reverse-skill 逆向/安全向；JimLiu/open-artifact 标注 coming soon 未验证；mango 25 条清单获客类 = 库内 marketingskills 已有；Marvin/Uber「别囤 500 个 Skill」方法论帖无新仓；shuohao-skills/canvas-design/social-media-research-skills/chinese-novelist-skill 库内已有；@yucheng 求 UI 设计 skills 帖（1.7 万查看）记设计需求信号；另记观察：pbakaus/impeccable 116943★ 设计词汇 skill（2026-11-26 推送，skills.sh All Time 435.9K installs，设计向不收但热度惊人）、autonnel/autonnel-skills 9★ 未达线；skills.sh All Time 仍老面孔（find-skills/hyperframes 簇/grill-me 库内已有；flowkit reddit-automation 1.5M 对 31★、runcomfy video-edit 453.0K 对 61★、gencraft ai-music 726.5K 对 3★、uizze ios-design 420.7K 对 85★，防刷量均不收；Trending 本周无库外新面孔，dev/设计向为主）；skillhub.cn 飙升榜为政务/编程/搜索向，ppt-generator-skill 为站内原生、无 GitHub 源码可验证，0 收录；11-22 暂缓 5 候选仍待 kk 确认、未发布（nexu-io/openmotion 16044→16371 +327；Ootto-AI/claude-content-skills 565→581；whaleyxbt/claude-motion 1052→1059；Nyxera0x/cutaway 471→500；iart-ai/motion-skills 2142→2183）；X 侧：@Hjn8899 登录态只读浏览器任务，7 组关键词 × Latest + 账号抽查，登录态正常、未遇拦截/真人验证；21 条命中（17 主帖 + @yucheng 求推荐帖下 4 条有效回复），其中 6 条经三维核验新收（见上），其余均为库内已有或淘汰先例；热度洞察一句话：中文搞钱人群此刻最想要的不是「500 个 Skill 合集」，而是能直接交付一个赚钱环节的单一用途 Skill——本轮 6 条新收全是视频生产：短剧工业化量产（漫剧老李 3,136★）、Muse 视频闭环（一键出片 MoneyPrinterTurbo 145,733★ 与三条 Muse 视频 skill）、Remotion 现成组件（Remocn 935 个），头部仍在加速——last30days 半日 +875、hyperframes +585 破 9 万、ppt-master +322 破 8 万；11-22 暂缓的 5 个候选仍在等 kk 确认。
## 更新日志

- 2026-12-25（20:43 档）：v9.0 追加 7 条（视频生产 4：ESRHENG/ai-ugc-realism-skill 89★ AI UGC 真实感（六条真实感规则+十段式提示词，SKILL.md 10.8KB 已核验，MIT）；hi-nikola/hand-drawn-explainer-video-nikola 548★ 中文手绘讲解（逐笔落墨/程序动画双路线，SKILL.md 7.8KB 已核验，Apache-2.0）；Jaycheng1103/chatgpt-video-editing-skills 668★ 繁中七步剪辑陪跑（2 个 SKILL.md 已核验，MIT）；UnderleveledBuilder/awesome-short-drama-skills 3731★ 短剧 skill 选型器（90+ 人工核对清单，SKILL.md 4.1KB 已核验，CC0-1.0）；文案钩子 1：VanGong1999/screen-creative-skills 565★ 影视剧本 62 件套（62 个 SKILL.md 已核验，MIT）；营销增长 2：blacktwist/social-media-skills 727★ 社媒 14 件套（14 个 SKILL.md 已核验，MIT）；mengke-wang/xiaohongshu-ai-workbench 667★ 小红书工作台七件套（7 个 SKILL.md 已核验，MIT）），共 368 个 skills；本档 7 条均带真实一行安装命令，安装行未复录积压仍为此前 42 条、不再新增；候选面：GitHub 70 组关键词（40 常规+30 轮换垂类集 7：房产/汽车/法律/财税/招聘/求职/留学/风水/塔罗等，10 组触发 403 限流未返回）681 唯一仓、较昨日扫描新面孔 68、深读 24；skills.sh 榜单仍为 mattpocock/microsoft 百万级 install 老面孔、skillhub.cn 前列为 self-improving/Humanizer 等无 GitHub 源码可交叉验证，按防刷量铁律 0 条凭 install 收录；X 只读搜得 8 帖，抽核 4 条 fxtwitter 直读 3 条可核（@Bengz168 抖音评论区获客 skill、@cyrilXBT Agent 团队跑内容变现、@earn_going 按需单装 skill）、1 条查无，提及仓库或为目录或未深读，本档 0 条采自 X、仅作热度信号；星数刷新 238 项（demolab +762 破万、popost +578、hyperframes +450）。热度洞察：真实感与选型正在接棒——UGC 随手拍感、手绘逐笔、短剧 skill 选型器同日入选，X 上评论区挖需求也成获客新话术，供给从「能生成」转向「像真的、挑得对」。
- 2026-12-24（20:43 档）：v8.9 追加 7 条（视频生产 3：liyue-aigc/female-outfit-director 911★ 女性换装导演（五套穿搭拼贴首帧+12 种卡点换装机制；SKILL.md 11.2KB 已核验；MIT）；atharvamhaske/viral-hook-launch 166★ 网站链接变 7 秒发布钩子视频（Logo 钉中心 30 场景快切；SKILL.md 4.8KB 已核验；MIT）；mengxiujie/ManjuForge 42★ 漫剧连载引擎（七个记忆文件+伏笔追踪防人设崩坏，带 6 集 Demo 与检查脚本；SKILL.md 43.8KB 已核验；MIT-0）；文案钩子 1：anvilreason/talking-head-script-skill 47★ 中文口播稿标准化（灵魂五问+8 大高留存开头+分平台 CTA 隔离；SKILL.md 34.3KB 已核验；MIT）；营销增长 2：charlie947/social-media-skills 5017★ 社媒 17 件套（先建声音档案再写作；17 个 SKILL.md 已核验；MIT）；mcncarl/yichen-research-skill 242★ 16 平台真实评论调研（竞品/选题/舆情带原帖链接；SKILL.md 4.8KB 已核验；MIT）；提示词 1：nuyoah-ai-works/nuyoah-outfit-asset-generator 76★ 服装资产板（整套+拆件一张图跨套混搭；SKILL.md 4.5KB 已核验；MIT）），共 361 个 skills；本档 7 条均带真实一行安装命令，安装行未复录积压仍为此前 42 条、不再新增；候选面：GitHub 70 组关键词（40 常规+30 轮换垂类集 6：探店/本地生活/服装/穿搭/私域/短视频运营/竞品分析/选题/封面等）706 唯一仓、较昨日扫描新面孔 52、深读 24，8 组关键词遇 GitHub 403 限流；星数刷新 238 项：google-gemini/demolab +798、anthropics/skills +607、PopostAI/popost 10048→10636（+588）、heygen-com/hyperframes +511、lemo-opuscar +431；去重/淘汰/记信号：doorlessai/stickman-video-director 13719★ 与库内 kaomei/stickman-video-director 同名同赛道（13721★）不重复收、zenstory-ai/oh-story 与库内 oh-story-claudecode 同源不重复收、iart-ai/motion-skills 仍在待 kk 确认名单不擅自发布、redfox-data/redfox-community 与 WangDark1/xuehui-shortvideo 无 LICENSE 不收、pyang5166 封面与 BENZEMA216 电商包许可不明不收、zubair 营销套件 2026-03 后停滞且与库内营销覆盖重叠、like-attract 视频转笔记与库内转写覆盖重叠、Banye0517 详情页策划 29★ 与库内 detail-flow 重叠记观察；skills.sh 榜单仍 mattpocock/microsoft-azure 千万级 install 与 GitHub 背离，skillhub.cn 首页 self-improving/Humanizer 等无 GitHub 源码可交叉验证，按防刷量铁律 0 收录；X 侧：@Hjn8899 登录态只读任务报告 6 组命中，抽核 4 条帖子 ID 经 fxtwitter API 仅 1 条可核、3 条查无此帖，整批不予采用、0 条入选；热度洞察一句话：服装/换装与口播文案的中文垂类供给在变厚（本档 7 条中 4 条命中服装与口播），头部星增则从爆款复刻扩散到 demolab 与官方 skills；本档为两日周期第 2 天，已形成 12-23 v8.8 + 12-24 v8.9 两日汇总。
- 2026-12-23（20:43 档）：v8.8 追加 7 条（视频生产 3：Agentchengfeng/chengfeng-videocut-skills 3343★ 中文口播删词账本（逐词转录+五轮扫口误+Studio 复核，只定删什么不切媒体；8 个 SKILL.md 已核验；Apache-2.0）；adunext/adu-motion-video 1294★ 口播文案变可编辑动效视频（完整工程包+六类模板+60fps MP4；SKILL.md 20.1KB 已核验；MIT）；nutllwhy/ai-selling-video 123★ AI 真人带货前期三件套（主播三视图+分镜图+A/B-roll 提示词，台词按每秒 4.5 字核时长；SKILL.md 18.8KB 已核验；MIT）；文案钩子 2：37800556-boop/product-story-skill 146★ 剧情带货编剧（产品找故事+新闻改编+接到试吃下单，虚构须标注；SKILL.md 7.8KB 已核验；MIT）；orange2ai/podcast-to-article 201★ 播客逐字稿变可发长文（换轴成文+原话保留+事实账本；SKILL.md 16.9KB 已核验；MIT）；营销增长 2：alchaincyf/huashu-design 32747★ 一句话出可交付设计（小红书图文八范式+App Store 宣传图+发布动画，先出三方向再执行；SKILL.md 21.7KB 已核验；MIT 商用免费；12-20 曾以设计向记观察，本档因小红书/App 宣传模块命中营销人群收录）；helloianneo/ian-xhs-carousel 373★ 文章变小红书 3:4 轮播图（分镜表确认+20 母版排版；SKILL.md 9.0KB 已核验；MIT）），共 354 个 skills；候选面：GitHub 70 组关键词（40 常规+30 轮换垂类集 5：剪辑/混剪/素材/分镜/脚本/小说推文/漫画/海报/品牌/定价/合同/客服话术/选品/投流/千川/达人/种草/测评等）781 唯一仓、150 个新面孔、深读 24，2 组关键词遇 GitHub 403 限流；星数刷新 233 项：PopostAI/popost 8939→10048（+1109，爆款复刻破万续领跑）、heygen-com/hyperframes +683、lemo-opuscar +440、explainer-video +419、anthropics/skills +365；去重/淘汰/记信号：kaankiziltug/logo-design-skill 9910★ logo 设计垂类与五章节需求弱匹配记观察、sakuraoxo weiyu-vibevideo 非商用许可不收、autoagc/linkpix-skills 339 个 skill 绑厂商 API 导流不收、afadtc/noique 无 LICENSE 且顾问整库重叠、harveyzhang jianying-editor 与库内剪辑覆盖重叠、Fangx-AI 白板动效与 srt-whiteboard 重叠、guzhezao/find-influencer 无 LICENSE；skills.sh 榜单仍 mattpocock/microsoft-azure 千万级 install 与 GitHub 背离，skillhub.cn 首页 self-improving/Humanizer 等无 GitHub 源码可交叉验证，按防刷量铁律 0 收录；X 侧：@Hjn8899 登录态打开即被真人扫码验证拦截（2026-12-23 20:45 CST，连续第二档），按规则立即停止未绕过，0 帖带回，待 kk 扫码解除；本档 7 条安装行只指向仓库安装一节未复录命令，累计 42 条待 kk 确认；热度洞察一句话：爆款复刻 popost 单日 +1109 破万仍是最陡需求线，图文交付（huashu-design 3.2 万星+小红书轮播）与口播删词/动效工程包成为第二梯队的可接单供给；本档为两日周期第 1 天，非汇报日（12-23 v8.8 + 12-24 两日汇总待明日档）。
- 2026-12-22（20:43 档）：v8.7 追加 7 条（视频生产 4：geeklee/srt-whiteboard-animation 6250★ SRT 字幕变白板手绘动画（分区遮罩+流式笔迹逐幕画，确认后才渲染；SKILL.md 14.1KB 已核验；MIT）；AgriciDaniel/claude-shorts 947★ 长视频切竖屏片段（转写打分+你点头+Remotion 动画字幕；SKILL.md 12.8KB 已核验；MIT）；nutllwhy/seedance-tvc-director 388★ Seedance 商业广告导演（15/30 秒 TVC 策略+分镜+按时间码局部重试；SKILL.md 19.8KB 已核验；MIT）；wangcanyu/daihuo-fanpai 143★ 带货/剧情复刻管线（高精度反推+资产锚定+剪映草稿交付；SKILL.md 12.0KB 已核验；MIT）；营销增长 3：growthenginenowoslawski/coldoutboundskills 899★ 冷邮件获客全套（ICP→线索→文案→运营；52 个 SKILL.md 已核验；MIT）；alchaincyf/huashu-douyin-kit 177★ 抖音百宝箱（丢链接拆爆款+对标+复盘，能力边界写明；SKILL.md 8.2KB 已核验；MIT）；liuxingqitd/content-risk-detector 58★ 短视频逐字稿合规检测（抖音/小红书/视频号分级报告+改写；SKILL.md 4.1KB 已核验；MIT）），共 347 个 skills；星数刷新 236 项：PopostAI/popost 8152→8939（+787，爆款复刻续领跑）、heygen-com/hyperframes +644、lemo-opuscar +438、archify +382、unslop +351、explainer-video +336；去重/淘汰/记信号：webadderallorg/Recordly 38789★ 无 SKILL.md 为录屏应用不收、oso95/scroll-world 11980★ 落地页设计章节不合、LemonFace charles-skills 设计向与库内重叠、Intelfy virality Roblox 垂类+厂商导流、Ootto content-skills 厂商漏斗与库内内容包重叠、isYangs jianying-editor 与库内剪辑覆盖重叠且导出限旧版、heygen-com/skills 厂商 API 与库内数字人条目重叠、zubair ai-sales-team 与库内营销整库重叠；skills.sh 榜单仍千万级 install 与 GitHub 背离（mattpocock/microsoft-azure 等），skillhub.cn 首页 Humanizer 等无 GitHub 源码可交叉验证，按防刷量铁律 0 收录；X 侧：@Hjn8899 登录态打开即被真人扫码验证拦截（2026-12-22 20:45 CST），按规则立即停止未绕过，0 帖带回，待 kk 扫码解除后后续档位补搜；本档 7 条安装行只指向仓库安装一节未复录命令，累计 35 条待 kk 确认；热度洞察一句话：爆款复刻仍是最陡需求线（popost 单日 +787），新供给转向带货复刻、TVC 导演、抖音拆解与合规检测这类能直接接单或避坑的交付包；本档为两日周期第 2 天，已形成 12-21 v8.6 + 12-22 v8.7 两日汇总。
- 2026-12-21（20:43 档）：v8.6 追加 7 条（视频生产 5：kurbaitaev/ghost-editor 1481★ 口播原片变竖屏成片（每句挑最佳条+去停顿+逐词字幕不挡脸+21 种风格，先审后渲染；SKILL.md 47.8KB 已核验；MIT）；staryone/motlab 822★ 每镜都是代码的视频引擎（参考素材进、逐帧自检与审片批注、无头 Chrome 渲染 4K；3 个 SKILL.md 已核验；Apache-2.0）；DASungta/mannequin-master 361★ 白模动作母版（原片只留动作走位节奏剪辑点，红白素体绿幕换人换景，版权边界写明；SKILL.md 20.7KB 已核验；MIT）；fahniazz/shorts-studio-skills 1017★ 竖屏短片四件套（3D 故事+逐词字幕+Minecraft 故事，Remotion+three.js 代码渲染；4 个 SKILL.md 已核验；MIT）；brenoepics/video-to-skill 230★ 教程视频变可装 skill（读屏提取+沙盒实测+时间点证据标注；SKILL.md 20.8KB 已核验；MIT）；营销增长 2：wzj177/shop-tryon-skill 109★ AI 虚拟试衣（服装分析→模特选择→试穿合成→多角度→展示视频，需自备 key；SKILL.md 36.8KB 已核验；MIT）；yhhgongzuo/Main-Image-Design 63★ 电商主图+详情一次出齐（国内竖版/亚马逊 A+ 自动适配，局部改只重做选区；SKILL.md 19.8KB 已核验；MIT）），共 340 个 skills；星数刷新 227 项：PopostAI/popost 7258→8152（+894，爆款复刻续领跑）、doorlessai/explainer-video 4478→5100（+622）、heygen-com/hyperframes 111098→111615（+517）、blader/humanizer +367、heydamir/unslop +360；去重/淘汰/记信号：zenstory-ai/oh-story 9643★ 与库内 oh-story-claudecode 同源不重复立、doorlessai/stickman-video-director 13056★ 与库内 kaomei 火柴人重叠、iart-ai/motion-skills 待确认候选不擅自发、liangdabiao/ecom-details-image 2146★ 与 dacnay cinema-dna 1762★ 无 LICENSE、zhenbai GPT-code-video 为聚合清单、qualixar/brief2mp4 与 motlab/HyperFrames 重叠记观察、dlazy-ai/ecommerce-skills 无标准 SKILL.md 记观察；skills.sh 榜单仍千万级 install 与 GitHub 背离（feishu/superpowers 分叉/runcomfy），skillhub.cn 首页 Humanizer 等无 GitHub 源码可交叉验证，按防刷量铁律 0 收录；X 侧：@Hjn8899 登录态只读 8 帖（3 帖 fxtwitter 直读核验真实），提及的 Muse-animated-short-film/muse-video-prompt-skill/humanizer/marketingskills 库内已有仅刷新，最高收藏为自主学习提示词帖（53 收藏，无具体仓库记信号）；本档 7 条安装行只指向仓库安装一节未复录命令，累计 28 条待 kk 确认；热度洞察一句话：人群要的不再是单个 skill，而是能自己找 skill、把视频/营销全流程打包的元技能与整套工作流，供给侧则转向口播代剪、白模母版、主图详情整套这类可直接接单的交付包；本档为两日周期第 1 天，非汇报日（12-21 v8.6 + 12-22 两日汇总待明日档）。
- 2026-12-20（20:43 档）：v8.5 追加 7 条（视频生产 3：xikhar/papercraft 5,019★ 立体书纸艺风（印刷卡纸铰链翻起+彩色层叠阴影+移轴微距，three.js/Canvas 实现横竖方幅；SKILL.md 33.7KB 已核验；MIT）；joeseesun/qiaomu-cut-skill 397★ 一句话变可验收视频工程（素材治理+分镜+代码动效节拍网格+渲染质检，边界诚实标注；SKILL.md 55.3KB 已核验；MIT）；0xS4N4TG/papercut-explainer 320★ 剪纸风竖屏解说（钩子到成片 9 件套+Remotion 组件库 24 背景/17 运镜；9 个 SKILL.md 已核验；MIT）；营销增长 3：zenstory-ai/novel-to-game 1,421★ 小说改可玩游戏（拆书+玩法美术策划+本机构建+盲玩验收，含微信/抖音小游戏；5 个 SKILL.md 已核验；MIT）；AgriciDaniel/claude-youtube 1,104★ YouTube 增长顾问（四维审计+留存脚本+SEO 发布包+变现规划，Beta 已注明；MIT）；imraywang/ray-sticker-shop 562★ 一张图出一套微信表情包（形象一致 GIF+投稿素材+上架文案+交付包，权利先行；MIT）；提示词 1：LearnPrompt/awesome-seedance 2,885★ Seedance 提示词证据库（上千案例对回原帖+数百跨模型复测+分题材模板 skill；15 个 SKILL.md 已核验；MIT）），共 333 个 skills；星数刷新 217 项（popost +1,074 继续爆发、explainer-video +510、hyperframes +475、humanizer +377、anthropics/skills +360）；候选面：GitHub 70 组关键词 727 唯一仓（相对昨日扫描 125 个新面孔，深读 22 个候选；5 组关键词遇 GitHub 403 限流未跑完）+ skills.sh/skillhub.cn 榜单 + X 浏览器报 24 帖；去重/淘汰/记观察：krillinai/OpenCreator 15,148★ 整机工作台、scenario-labs/skills 5,301★ 托管 MCP、UnderleveledBuilder/awesome-short-drama-skills 3,617★ 精选清单、Illyism/seo-skills 2,649★ 与 claude-seo 重叠、alchaincyf/huashu-design 32,606★ 设计向、lewislulu/html-ppt-skill 9,486★ 演示设计向、graphed-inc/marketing-skills 498★ 绑厂商路由、owoevan-dev/music-skill 497★ 音乐章节不合，淘汰/观察先例延续；skills.sh 榜单仍 feishu/superpowers 分叉/runcomfy 千万级 install 失真、skillhub.cn 趋势榜 Humanizer 等无 GitHub 源码交叉，防刷量 0 按榜单收录；X 信号：浏览器报 24 帖抽核 4 条 status id 经 fxtwitter API 全部查无此帖，报告不予采用、仅作信号，其提及仓库经 GitHub API 核验 3 个 404（zhangxianbing/ecommerce-visual-copywriting-skill、jeffreytse/ai-marketing-claude-skills、ComposioHQ/free-claude-skills），openai/skills 30,578★ 为官方目录记信号；本档 7 条安装行只指向仓库安装一节、不复录安装命令（延续待确认状态，累计 21 条待补）；热度洞察一句话：新供给从通用清单转向有画风、有验收、有交付包的垂类成品——纸艺/剪纸双画风、小说改小游戏、表情包投稿包同日进库，头部则由爆款复刻 popost 单日 +1,074 领跑

- 2026-12-19（20:43 档）：v8.4 追加 7 条（视频生产 4：feicaiclub/video-spec-builder 1,109★ 导演式追问分镜（模糊想法逼成精确到秒逐镜脚本再交 HyperFrames 渲染；SKILL.md 20.7KB 已核验；MIT）；trustfuture/simon-skills 597★ 不露脸账号实测 3 件套（调查长片事实链+手绘白板+来源台账合规工序，一句选题出片+八平台文案；3 个 SKILL.md 已核验；MIT）；aaitor/skill-video-studio 421★ 产品演示片工作室（真实浏览器录屏+HyperFrames 合成+FFmpeg 母带质检；SKILL.md 13.1KB 已核验；MIT）；feicaiclub/ai-avatar-skill 97★ 数字人口播成片（表演与音色解耦、长稿分段抽帧衔接、交付 MP4+人声 WAV，需 Gemini Omni/Seed Audio；SKILL.md 6.3KB 已核验；MIT）；营销增长 3：lonely-dance-lab/viral-topic-distill 396★ 爆款选题蒸馏（六平台爆款热评出 10 个带依据选题，需 Monid Key；MIT）；zubair-trabzada/ai-ads-claude 309★ 广告策略引擎（网址进、受众/六平台文案/漏斗/预算/客户版 PDF 出，免登录免 key；16 个 SKILL.md 已核验；MIT）；ScrapeAtlas/social-media-agent-skills 121★ 社媒研究 17 件套（异常值帖/评论挖掘/钩子库/广告拆解，需其 MCP 账号；MIT）），共 326 个 skills；星数刷新 203 项（popost +1,303 爆发、hyperframes +431、anthropics/skills +375、humanizer +353、unslop +331）；候选面：GitHub 70 组关键词 858 唯一仓（常规 40 组仅 2 个全新面孔已饱和，扩展 30 组垂类词 83 个新面孔，深读 18 个候选）+ skills.sh/skillhub.cn 榜单 + X 15 帖；去重/淘汰/记观察：sakuraoxo-clio/weiyu-vibevideo-skills 580★ 口播包装强但 CC BY-NC-SA 禁止商用、与搞钱人群冲突记观察、realkimbarrett/advertising-skills 798★ 单件 SKILL.md 仅约 0.5KB 过薄且无许可证、redfox-data 479★ 133 件大包无许可证、andyhuo520/ink-in-motion 94★ 无许可证且垂类过窄、isYangs/jianying-editor-skill 708★ README 过薄、linxumoney/cn-ads-skills 28★ 单件约 1.6KB 观察；skills.sh 榜单仍 superpowers/mattpocock/feishu/runcomfy 百万级 install 失真、skillhub.cn 趋势榜 Humanizer 等无 GitHub 源码交叉，防刷量 0 按榜单收录；X 信号 15 帖（只读无互动，@Hjn8899 登录态正常、未遇验证，@MarkBaii 去AI味帖经 fxtwitter API 直读核验真实，其余部分链接尾号未核全仅作信号）：大合集/清单帖仍最易传播、多 Agent 部门化+营收数字收藏最高、去AI味横评普遍失望（装了仍要手写）；本档 7 条安装行只指向仓库 Install 一节、不复录安装命令（延续上档待确认状态）；X 热度洞察一句话：搞钱/视频人群要能直接套用、带量化结果的端到端流水线与清单，最反感装了仍满是 AI 味还要亲手重写的写作 skill
- 2026-12-18（20:43 档）：v8.3 追加 7 条（视频生产 4：PopostAI/popost 4,879★ 爆款复刻（10+ 平台链接→拆镜头记节奏→可编辑复刻工程，200+ 模板，本地免费；SKILL.md 19KB 已核验；许可证未识别已注明）；blotato/contentskills 906★ 内容工厂 19 件套（分镜预览审片→本机竖屏成片+写作分发，可白标 agency；19 个 SKILL.md 已核验；MIT）；machina-exm/machinas-ugc-studio 294★ UGC 广告工作室（拆赢家广告→原创提示词→直复脚本测试矩阵→按竞品节奏剪片；4 个 SKILL.md 已核验；MIT）；zhengzhentao86/doubao-video-comparison 25★ 千川素材对比复盘（好差两组逐秒抽帧找共性与反例，下轮只改一变量；SKILL.md 33KB 已核验；MIT，星数刚过线靠场景匹配入选）；营销增长 3：TubeLabHQ/youtube-research-skills 1,570★ YouTube 研究 18 件套（赛道验证/异常值挖掘/变现缺口/赞助开发，需 TubeLab MCP 账号；MIT）；Ryze-AI-Adgent/meta-ads-skills 280★ Meta 广告审计 5 件套（导出文件查烧钱组/素材疲劳/受众重叠，离线可跑；MIT）；chengyi-ai/cy-carousel-skill 457★ 图文轮播（选题→封面+10 页+标题正文+来源清单，事实核查与开放授权素材；MIT 文件）），共 319 个 skills；星数刷新 207 项（hyperframes +503 续降温、anthropics/skills +430、explainer-video +405、humanizer +325、unslop +314）；候选面：GitHub 40 组关键词 470 唯一仓（相对昨日扫描 58 个全新面孔，深读 19 个候选）+ skills.sh/skillhub.cn 榜单 + X 12 帖；去重/淘汰/记观察：Auriti geo-optimizer 1,518★ 观察延续（GEO 条目已多、重叠）、helloianneo/ian-xhs-carousel 372★ 与新收图文轮播重叠记观察、Clipcat 679★ 需账号 API key 且无许可证、hyperfx marketing 144★ 绑自家 MCP、nexscope eCommerce 162 件大包重叠、scroll-world 11,924★ 落地页设计向、oso/Motionsites 设计向不收；skills.sh 榜单仍 superpowers/mattpocock/feishu/runcomfy/flowkit 百万级 install 失真、skillhub.cn 趋势榜 Humanizer 等无 GitHub 源码交叉，防刷量 0 按榜单收录；X 信号 12 帖（只读无互动，@Hjn8899 登录态正常、未遇验证，4 帖经 fxtwitter API 直读核验真实）：@AIPICVIDEO Popost 爆款复刻（本档收录）、@cy666cy666 引 Diko AI Filmmaking Skills（原帖 533 藏，方法信号）、@Bengz168 AI 味数据实验 skill（100+ 特征 50 万次语义判断，无仓库链接记信号）、@TommyLin777 收藏焦虑帖（13 赞 8 藏本批最高，先找付费需求再找 skill）；本档 7 条安装行只指向仓库 Install 一节、不复录安装命令（候选源内容触发执行风险检查，待确认后再补）；X 热度洞察一句话：搞钱人群要的不是单个炫技 skill，而是装完当晚能出片出文、直接接获客变现的全流程，爆款复刻+自动剪辑发布+中文去AI味最热，对只收藏不赚钱的清单帖已明显反感
- 2026-12-17（20:43 档）：v8.2 追加 7 条（视频生产 5：zhanghao123vip/ai-manju-skills 1,171★ 21 题材漫剧全流程模板（一句点子→企划/资产库/分集剧本/导演手册/发布包，零依赖聊天框可用；21 个 SKILL.md 已核验；MIT）；A-cat-with-carrots/OnlyShot 461★ AI 短剧工业流水线（市场情报→节奏地图→分镜图先确认→即梦出片→自动初剪带 AI 标识，dry-run 先算积分；SKILL.md 717 行已核验；MIT）；Butter-Creatives/wrap-anything 403★ Wrapped 年度回顾视频（数据→p5.js 竖屏动画→1080x1920 导出，年末接单窗口；SKILL.md 117 行已核验；MIT）；kunchenguid/reav 322★ 逆向任何视频的手艺（实测切点/节拍/响度，结论标 measured/seen/inferred/unknown 带时间码证据，recipe 只借手法不搬素材；SKILL.md 189 行已核验；MIT）；Kianzzz/book-sales-video 260★ 图书带货视频（书名/飞书成稿→核验→完整配音对齐→双语字幕→OpenChatCut 可编辑初稿；SKILL.md 257 行已核验；MIT）；营销增长 2：oil-oil/video-publisher-skill 361★ 五平台草稿准备（并行上传可恢复、默认停在发布前、保护未启用不报 READY；SKILL.md 99 行已核验；MIT）；aronhy/marketing-skill-hub 289★ 出海营销 13 件套（投放复盘发截图即可、共享产品档案、TikTok Shop 美区；⚠️ 内容 CC BY-NC 4.0 禁转售；13 个 SKILL.md 已核验）），共 312 个 skills；星数刷新 198 项（hyperframes +964 续降温、explainer-video +486、archify +398、unslop +378、humanizer +361）；候选面：GitHub 常规 22 组关键词 263 唯一仓（相对昨日扫描仅 1 个全新面孔 reav）+ 扩展 24 组中文/垂类关键词（抖音/短剧/漫剧/带货/Shopify 等）292 唯一仓，深读 20 个候选；去重/淘汰/记观察：nexu-io/opendesign-tv 1,112★（X 热帖 237 藏，但为整机平台+模型订阅漏斗、模板数宣称有水分，按整机先例记信号不收）、geeklee/srt-whiteboard 6,195★ 与 Auriti geo-optimizer 1,513★ 与 wzj177/ecommerce-image-suite 519★ 观察延续（重叠/未推送）、short-drama-factory 839★（赞助招商+与新收短剧重叠）、story-skills 543★ 英文小说连续性需求弱、thinkwithblack 744 件/sealeap 604 件大包重叠、ReelCue 271★ 付费桌面版漏斗记观察、adu-motion/FredTalk/simon-skills 动效模板与口播条目重叠记观察；skills.sh 榜单仍 superpowers/mattpocock/feishu/runcomfy 千万级 install 失真、skillhub.cn 趋势榜 Humanizer 等无 GitHub 源码交叉，防刷量 0 按榜单收录；X 信号 10 帖（只读无互动，@Hjn8899 登录态正常、未遇验证，3 帖经 fxtwitter API 直读核验）：@qinghaiwu9527 OpenDesign TV 短剧制作台 237 藏（帖内自曝模板数水分）、@Astronaut_1216 AI 剪辑大指南 Article 153 藏（口播剪辑八行话+顶流机制，Renoise 推广已分开）、@changchuan888 微信搞钱风向标（短剧带货一条 100-500 元、图书带货佣金 50%+、卖 Skill 本身成项目，均为作者说法未核验）、drama-skills/manju-laoli/humanizer 帖均为库内已有去重；X 热度洞察一句话：短剧/漫剧从 skill 卷到制作台、口播剪辑方法收藏最狠，而搞钱人群已经在讨论卖 Skill 本身——交付型全流程仍是真需求，清单与榜单热度不算数
- 2026-12-16（20:43 档）：v8.1 追加 6 条（视频生产 3：AzenYes/leaderai-media-toolkit 299★ 中文口播全链路（想法→口播稿→粗剪+动态B-roll+圆环画中画成片→发光线描知识讲解动画+双画幅4K封面；3 个创作 SKILL.md 135–155 行已核验；MIT；2026-12-16 推送）；Jackywxsz/motioncool 255★ 口播稿→全画布讲解动画（3 套开源画风、3 张静帧确认再渲染、确定性校验+反幻灯片门禁；SKILL.md 83 行已核验；MIT 免费 3 套、Pro ¥59 解锁全 11 套；2026-12-17 推送）；Shouzhuo03/Shouzhuo-SFX-skill 137★ 代码动画自动配音效（读时间轴/缓动、Click/Type/Select/Whoosh 四引擎程序化合成零素材费；SKILL.md 46 行已核验；MIT；2026-12-04 推送）；营销增长 3：onvoyage-ai/gtm-engineer-skills 1,383★ GEO 流水线 12 件套（品牌DNA→提示词簇→内容架构→AI可引图表→AEO审计A–F打分→代码修复，每步产交付文件；12 个 SKILL.md 已核验；MIT；2026-10-11 推送）；leopard627/fire-your-seo-agency 1,041★ 五车道 SEO/AEO/GEO/LLMO/NEO 审计+修复+内容引擎（成效口径=被引用而非发文量；SKILL.md 128 行已核验；MIT；2026-12-15 推送）；abullaisi/upwork-skills 135★ Upwork 接单五件套（选单算 Connects 经济学、五步法提案、主页 AEO 审计；5 个 SKILL.md 已核验；MIT；2026-12-15 推送）），共 305 个 skills；星数刷新 205 项（274 个来源仓库）：hyperframes 106926→108725（+1799，连续三日 +2400 级后回落）、explainer-video 1891→2761（+870，入选两日累计约 3.5 倍）、archify 111019→111507（+488）、unslop 30556→30957（+401）、OpenMontage 88696→89063（+367）、humanizer 81160→81516（+356）、last30days 84809→85119（+310）、anthropics/skills 208467→208762（+295）；其余 197 项小幅变动；6 回落（各 −1）；去重/淘汰/记观察：NanmiCoder/open-image-prompts 511★ 数据集源自 X 抓取、provenance 存疑且需下 80MB 库，与昨日 awesome-gpt-image-2 重叠记观察、YouMind-OpenLab/ai-image-prompts-skill 1,435★ 商业站漏斗+同题重叠记观察、dacnay816y62-hub/cinema-dna-21x9x3 1,726★ 无 LICENSE 记观察、liyue-aigc/seedance-2-5-video-director 961★ 2026-08 后未更新且 Seedance 已多条记观察、op7418/dsh-guizang-design 1,270★ AGPL+DeepSeek Harness 插件形态、归藏已有 3 条记观察、boraoztunc/skills 537★ 88 件大包与库内重叠、Clipwing/skills 344★ 无 LICENSE、video-db/skills 163★ 云服务依赖（免费额度有限）按商业 API 包装先例记观察；Recordly/AIWriteX/awesome-seedance/charlie947/iart-ai motion-skills（11-22 暂缓待 kk 确认）等先例延续；skills.sh 首页仍 superpowers/feishu/azure/runcomfy 千万级 install 失真、skillhub.cn 飙升榜与昨日一致（AI定制歌曲/视频号拆解/挂车脚本/去AI味百万级 install 无 GitHub 交叉验证），按防刷量铁律 0 收录（需求信号不变：视频号挂车与去AI味是中文站真热度）；X 侧：@Hjn8899 登录态只读正常，浏览器任务报 16 帖，fxtwitter API 抽核 5 条仅 2 条真实（@l_ljq94913 中文自媒体 6 skill 清单 126赞/145藏、@QQTeng VideoDB Skills），3 条 status id 查无此帖不予采用、其余未核不写；热度洞察一句话：hyperframes 增速从 +2400 级回落到 +1799、explainer-video 入选后继续 +870，代码出片头部在降温而中腰部讲解片在加速，GEO 已成营销章收费项主线（本轮 3 条营销里 2 条 GEO），中文侧清单收藏与去AI味仍是真热度；本档为两日汇报日（12-15 v8.0 + 12-16 v8.1 汇总见台账）。
- 2026-12-15（20:43 档）：v8.0 追加 7 条（视频生产 3：tt-a1i/archify 111,011★ 视觉解释器（10 种图解+一页 Explainer+故事视频走查，代码图解先追仓库证据、自包含 HTML 交付；archify/SKILL.md 160 行已核验；Apache-2.0；2026-12-16 推送）；bangtutorial/bang-motion 3,793★ 浏览器动效不是 PPT（HTML+GSAP 电影感 promo/讲解片、单文件双击播放、逐帧导出 MP4；SKILL.md 551 行已核验；MIT；2026-09-15 推送）；fahniazz/claude-shorts-skills 784★ 代码渲染卡通/Minecraft 短剧（three.js+Remotion 零生成费、逐词字幕绿幕、已有频道单条 180 万播放样本；4 个 SKILL.md 已核验；MIT；2026-12-15 推送）；营销增长 3：Jesseovo/last30days-skill-cn 2,396★ 中文互联网近 30 天研究（8 大平台互动加权+跨平台聚类+全网热榜、结论带出处；SKILL.md 170 行已核验；MIT；2026-12-15 推送）；chubbyguan/chubbyskills 1,384★ 中文全渠道素材入库（抖音/B站/小红书/公众号采集进本地 Markdown 知识库、字幕优先免 GPU、附 MCP 检索；14 个 SKILL.md 已核验；MIT；2026-10-14 推送）；yanhua1010/self-media-content-workflow 780★ 自媒体全闭环（五道审批门、证据优先、只出草稿与发布包不群发；10 个 SKILL.md 已核验；MIT；2026-12-13 推送）；提示词 1：freestylefly/awesome-gpt-image-2 36,700★ GPT Image 2 风格库（530+ 案例+20+ 工业模板、按分类/风格/场景匹配出生产级提示词；SKILL.md 57 行已核验；MIT；2026-12-14 推送）），共 299 个 skills；星数刷新 200 项（268 个来源仓库）：hyperframes 104524→106926（+2402，连续三日 +2400 级）、explainer-video 794→1891（+1097，昨日新收一日翻倍）、OpenMontage 87751→88696（+945）、blader/humanizer 80776→81160（+384）、anthropics/skills 208133→208467（+334）、last30days 84488→84809（+321）、unslop 30254→30556（+302）；其余 193 项小幅变动；10 回落（hypit −339、seedance2-skill −40 等）；去重/淘汰/记观察：nexscope-ai/eCommerce-Skills 1,712★ 162 个 skill 条目偏薄（单条约 36 行通用建议）记观察、TubeLabHQ/youtube-research-skills 1,430★ 核心数据付费与 Ryze 商业 API 包装先例一致记观察、Ryze 两仓（11,995★/9,438★）商业 API 包装先例延续、white0dew/XiaohongshuSkills 3,675★ 自动发布封号风险先例延续、charlie947/social-media-skills 与 linkedin-agent-skill 先例延续、scenario-labs/OpenCreator/remove-ai-watermarks/awesome 纯目录先例延续、wondelai/skills 3,496★ 商业书框架与营销章重叠记观察、Adkid-Zephyr/anti-defensive-writing 8,157★ 学术叙事与 academic-humanizer 重叠记观察；skills.sh 首页榜单仍 superpowers/mattpocock/feishu/azure/runcomfy 千万级 install 失真、skillhub.cn 飙升榜 AI 定制歌曲/视频号爆款拆解/文案去AI味百万级 install 无 GitHub 交叉验证，按防刷量铁律 0 收录（但记需求信号：视频号挂车脚本与去AI味是中文站真热度）；X 侧：@Hjn8899 登录态只读正常、中途搜索软限流静置 5 分钟恢复，浏览器任务报 35 帖 fxtwitter API 逐条核验仅 4 帖真实（@Tynric_ Codex 必装清单、@wuyi_ai 小红书运营全链路 840赞/1063藏、@kongge_space 小红书起号 1465赞/2469藏、@shanyanggm 小红书全套运营 2899赞/3171藏），其余 31 条 status id 查无此帖不予采用；热度洞察一句话：星数真相里 hyperframes 连续三日 +2400 级、昨日新收的 explainer-video 一日 +1097 翻倍，代码出片与清单收藏仍是真热度，小红书全链路运营是中文搞钱人群收藏最狠的方向；本档为两日周期第 1 天，非汇报日（12-15+12-16 汇总待明日档）。
- 2026-12-14（20:43 档）：v7.9 追加 6 条（视频生产 2：chengyi-ai/native-subtitle-quote-image 3,044★ 视频字幕长图（原生字幕裁切画面像素不 OCR 重绘、脚本字幕标明后期绘制、yt-dlp 包装带 403/429 退避、逐张质检；SKILL.md 312 行已核验；MIT；2026-12-09 推送）；doorlessai/explainer-video 792★ 100+ 爆款频道风格纯代码复刻（132 个 Three.js/Canvas 模板、0–3.5 秒钩子、双画幅、-14 LUFS、零生成费；SKILL.md 77 行已核验；MIT；2026-12-14 推送）；文案钩子 1：yaxeen/storytelling-skills 52★ 六杠杆讲故事（好奇缺口/情绪镜像/冲突引擎等一套引擎套短视频/标题封面/轮播/邮件+留存诊断；9 个 SKILL.md 已核验；MIT；2026-07-16 推送）；营销增长 3：ReScienceLab/opc-skills 1,961★ 一人公司全套（域名/SEO-GEO/Product Hunt/Reddit/X/视觉 13 件，被 AI 引用就是新第一名；13 个 SKILL.md 已核验；Apache-2.0；2026-12-14 推送）；everyinfra/seo-skills 1,534★ 全球 SEO/GEO 工作台（18 语言市场、先 intake 再路由、开局 6 环逐环确认、56 脚本+672 测试；SKILL.md 123 行已核验；Apache-2.0；2026-12-14 推送）；AJbeckliy/detail-flow-V2-Ajie 330★ 电商详情页整套交付（先确认方案再整套生成、问题页原画布返修留痕、API 下载失败不重生成防重复扣费；SKILL.md 256 行已核验；MIT；2026-12-14 推送）），共 292 个 skills；星数刷新 190 项（261 个来源仓库）：hyperframes 102132→104524（+2392，连续两日 +2400 级）、blader/humanizer 80384→80776（+392）、unslop 29905→30254（+349）、anthropics/skills 207799→208133（+334）、OpenMontage 87425→87751（+326）、lemo-opuscar 29450→29773（+323）、last30days 84168→84488（+320）；其余 183 项小幅变动；4 回落（各 −1）；去重/淘汰/记观察：geeklee/srt-whiteboard-animation 6,160★ 与库内 codex-whiteboard/iart whiteboard 重叠且 7 月后未推送、charlie947/social-media-skills 4,943★ LinkedIn 为主先例淘汰、Auriti-Labs/geo-optimizer 1,493★ 与今日 opc/everyinfra GEO 重叠记观察、wzj177/ecommerce-image-suite 518★ 与 buluslan/gpt-image2-ecommerce 473★ 与库内电商视觉条目重叠、scenario-labs/OpenCreator/remove-ai-watermarks/awesome 纯目录/linkedin/iart-ai 待 kk 确认等先例延续；skills.sh 首页榜单仍 superpowers/mattpocock/feishu/azure/runcomfy 千万级 install 失真、skillhub.cn 飙升榜工作总结/编程专家/定制歌曲百万级 install 无 GitHub 交叉验证，按防刷量铁律 0 收录；X 侧：@Hjn8899 登录态只读正常未遇真人验证，浏览器任务报 34 帖但 fxtwitter API 逐条核验仅 1 帖（@dking_ai awesome-ai-media-skills 清单帖）链接真实，其余 33 条 status id 查无此帖、不予采用，本档 X 热度只认核验过的清单帖信号；热度洞察一句话：星数真相里 hyperframes 连续两日 +2400 级领跑、humanizer/unslop 去 AI 味双双 +350 级，清单收藏与去 AI 味仍是真热度，GEO（被 AI 搜索引用）成营销新收费项；本档为两日周期第 2 天，两日汇总（12-13 v7.8 + 12-14 v7.9）见汇报。
- 2026-12-13（20:43 档）：v7.8 追加 7 条（视频生产 2：Agents365-ai/video-podcast-maker 1,751★ 中文口播讲解片（分节脚本审稿门、Azure TTS 发音层数字转口语、音频当主时钟、video-director 镜头表替代幻灯；2 个 SKILL.md 已核验；MIT；2026-12-13 推送）；0xsline/OpenChatCut 3,609★ 本地可编辑时间线（Agent 编辑落真轨道、会话制 manual 审批、文字驱动剪辑、字幕避人脸；31 个 SKILL.md 已核验；⚠️ AGPL-3.0；2026-12-13 推送）；营销增长 3：ParthJadhav/app-store-screenshots 8,271★ App 商店截图编辑器（连通画布跨屏、真设备框、工程落盘、一键导出全尺寸包；SKILL.md 922 行已核验；MIT；2026-12-13 推送）；CosmoBlk/email-marketing-bible 397★ 邮件营销操作手册（SmartrMail 创始人、厂商中立、群发硬发送门；SKILL.md 157 行已核验；MIT；2026-11-12 推送）；JuneYaooo/self-media-compliance-review 146★ 发布前合规审核（五级风险报告、商品三一致、千川低质素材专项、证据定位；SKILL.md 196 行已核验；MIT；2026-10-12 推送；X @xiaosangawa 12-13 推荐引入）；去 AI 味 1：harshaneel/humanize 671★ 研究-grounded 去 AI 味（九杠杆改写+ai-check 法证打分 9 类信号附证据；2 个 SKILL.md 已核验；MIT；2026-09-22 推送）；提示词 1：smixs/visual-skills 909★ 戏剧先行提示词（一情绪三镜头三细节一终帧、12 条通用规则、Seedance/Kling/Veo 精确语法、过检才交付；2 个 SKILL.md 已核验；⚠️ CC-BY-4.0 需署名；2026-12-14 推送）），共 286 个 skills；星数刷新 181 项（255 个来源仓库）：hyperframes 99707→102132（+2425，破 10 万）、lemo-opuscar 28992→29450（+458）、blader/humanizer 79981→80384（+403）、unslop 29555→29905（+350）、anthropics/skills 207463→207799（+336）；其余 176 项小幅变动；5 回落（各 −1）；openfilm/openfilm 本轮不可达，星数暂冻旧值；去重/淘汰/记信号：先例延续——iart-ai/motion-skills 3,053★ 为 11-22 待 kk 确认 5 候选之一不擅自发、Ryze marketing-engineering 与库内 irinabuht12-oss 49 skill 逐名一致+无 LICENSE 不收、linkedin-agent LinkedIn 场景、awesome-seedance 纯目录、white0dew/blotato 自动发布与托管服务、nexscope/affiliate/yanhua/Clipwing 观察；新面孔观察：wondelai/skills 3,423★ 书籍框架包过宽、bangtutorial/bang-motion 3,753★ 与库内动效条目重叠、OpenClaudia 772★ 与 marketingskills 重叠、BB-Video 287★ 风格包、liyue seedance 导演 952★ 与库内 Seedance 条目重叠；skills.sh/skillhub.cn 榜单仍开发办公老面孔与千万级安装量失真（find-skills 479 万、dev-god 1,271 万、software-expert 15 天 958 万均无 GitHub 交叉验证），按防刷量铁律 0 收录；X 侧：@Hjn8899 登录态只读正常，未遇真人验证，10 组关键词 12 帖命中；核心信号：①收藏流向合集与一人公司——@xiping_ai 150 位 AI 赚钱博主合集 90,081 浏览/1,285 收藏（fxtwitter API 核验）、@ModengSir 一人公司 FDE 指南约 580 收藏；②钱流向可直接接单的垂直场景——AI 婚纱照 50–99 元单店 1000+ 付款两帖同日互证（帖子自述，未独立核实）；③爆款复刻/拆钩子成视频高频主题，marketingskills 与 Remotion Skills 被反复提及（库内已有仅刷新）；④卖 Skill 新渠道实录——挂支付宝 SkillPay 六步复盘；⑤痛点从装什么转向安全合规——许可证/凭据/安装钩子避坑与发布前合规审核（今日新收 compliance-review 即此信号）；热度洞察一句话：收藏给合集与一人公司叙事、钱给能直接接单的垂直场景，合规与安全成为新痛点，头部 hyperframes 一日 +2425 破 10 万星；本档为两日周期第 1 天，非汇报日（12-13 v7.8 + 12-14 两日汇总待明日档）。
- 2026-12-12（20:43 档）：v7.7 追加 7 条（视频生产 2：haidrrrry/claude-remotion-skill 1,782★ 治 Remotion 的 AI 味（动效十条铁律：不用线性缓动、错峰入场、五层堆叠、抽帧验片；SKILL.md 136 行已核验；MIT；2026-12-08 推送）；JamesDimachkie/make-the-film 803★ 一句话短片工作法（57 行管方法不管创意：最小测试验最大疑问、workprint 先行、交付量测+眼测双验；SKILL.md 57 行已核验；Apache-2.0；2026-12-06 推送）；营销增长 3：AgriciDaniel/claude-blog 3,079★ 博客全科（调研分级来源、answer-first、独立评审 90 分门槛、五道交付门；32 个 SKILL.md 已核验；MIT；2026-12-12 推送）；appeeky/aso-skills 2,409★ App 增长全科（ASO 审计打分、关键词量×难度、元数据三版、竞品缺口；40 个 SKILL.md 已核验；MIT；2026-12-01 推送；注：真实商店数据走 Appeeky API）；elvisun/newsjack 1,752★ Agent 变 PR 团队（热点监控分诊、角度钩子、最毒编辑审稿、GEO/AI 可见度审计；71 个 SKILL.md 已核验计数；MIT；2026-12-12 推送）；去 AI 味 1：AIScientists-Dev/academic-humanizer 7,524★ 学术去 AI 味（数字/引用守恒、论断挣数字、过度宣称压回证据；SKILL.md 261 行已核验；MIT；2026-12-10 推送）；提示词 1：jnMetaCode/ai-shortfilm-prompts 606★ 五段式电影感短片提示词（主题→人物场景→氛围→镜头→逐秒分镜，Seedance/Sora/Kling 通吃；SKILL.md 411 行已核验；MIT；2026-12-07 推送）），共 279 个 skills；星数刷新 179 项（248 个来源仓库，约一日涨幅）：hyperframes 98782→99707（+925）、lemo-opuscar 28506→28992（+486）、blader/humanizer 79617→79981（+364）、anthropics/skills 207127→207463（+336）、unslop 29236→29555（+319）、last30days 83583→83895（+312）、hallmark 69544→69794（+250）、ffmpeg-skill 16020→16244（+224）；其余 171 项小幅变动；2 回落（hypit −60、Viral_Writer_Skill −2）；openfilm/openfilm 本轮不可达，星数暂冻旧值；去重/淘汰/记信号：GitHub `claude skills` 前 15 无新收（ECC/karpathy-skills/ui-ux-pro-max/dify/cc-switch/graphify/caveman 开发与基础设施向章节不合，其余库内已有仅刷新）；补充关键词新面孔未收：scenario-labs/skills 5,053★ 托管 MCP 商业平台与库内 hypit 重叠记观察；UnderleveledBuilder/awesome-short-drama-skills 3,330★ 为精选清单+finder，与库内短剧条目重叠记观察；white0dew/XiaohongshuSkills 3,668★ 自动发布/评论带明确封号风险且与库内小红书运营重叠，不收；Illyism/seo-skills 2,383★、Jesseovo/last30days-skill-cn 2,386★、TubeLabHQ/youtube-research-skills 567★、fahniazz/claude-shorts-skills 681★ 分别与 claude-blog/last30days/社媒研究/卡通短片重叠记观察；skills.sh 榜单仍开发办公老面孔（find-skills 479 万安装、agent-browser 202 万），skillhub.cn 安装量继续失真（dev-god 1,271 万、software-expert 15 天 958 万、视频号拆解类 149 万、去AI感知 172 万均无 GitHub 源码交叉验证），按防刷量铁律 0 收录，仅记中文需求信号（视频拆解+去 AI 味）；X 侧：@Hjn8899 登录态只读正常，未遇真人验证，12 组关键词约 36 帖；核心信号：①代码做视频工作台包揽最高热度——@kanvis Kanvis Studio 51,815 浏览/1,289 收藏、求推荐剪映 Skill 帖 15,762 浏览、muse-video-skill 15,549 浏览（库内已有仅刷新）、视频类 Skills 清单 12,963 浏览/171 收藏；②卖 Skill 出现真实交易闭环与争议——开源封面 Skill 被挂闲鱼转卖、@Gelen_Chen 卖 500 份后转网站并称闲鱼收入 11,709 元、Skillry 日入约 $1,700 但被质疑先交 $124.50 Founding Lifetime 门票、418 人付费月订 MRR 超 $6,000（均为帖子自述，未独立核实）；③去 AI 味变现叙事最强——单号月入 1.6 万自述，与今日新收 academic-humanizer 同向；X 新仓库 aicodedecode/awesome-muse-skills 384★、zhenbai123/GPT-code-video-skills 137★、openai/skills 29,497★、vercel-labs/skills 43,401★ 均为目录/安装工具形态，章节不合记信号；热度洞察一句话：人群的钱与收藏正从“技能清单”移向“能直接出片的工作台”，卖 Skill 则从晒收入进入转卖、门票与分成之争的真实市场阶段，头部继续加速——hyperframes 一日 +925 逼近 10 万星、lemo-opuscar +486；本档为两日汇报日（12-11 v7.6 + 12-12 v7.7 两日汇总见 final message）。
- 2026-12-11（20:43 档）：v7.6 追加 7 条（视频生产 4：talsiach/take-one 549★ 一句话出片十二工种代码渲染（先报价后花钱、审片室逐帧留意见；SKILL.md 260 行已核验；MIT；2026-12-08 推送）；Alisa0808/vox-director 3,545★ Vox 纸拼贴讲解片（拼贴感生在生图步、beats.json 一拍一海报；SKILL.md 331 行已核验；MIT；2026-10-05 推送；注：生成走 Atlas Cloud API 需自备 key）；cclank/lanshu-create-ai-presenter-video 3,126★ 数字人/十二种风格讲解片（配音是主时钟、换风格不重录配音；SKILL.md 215 行已核验；MIT；2026-11-26 推送）；threerocks/article2media 688★ 一稿多发（文章/视频→小红书卡片+长图+公众号+口播，10 能力组装；主 SKILL.md 99 行已核验；MIT；2026-11-23 推送；X @haoge6699 2026-12-12 引入）；营销增长 1：AgriciDaniel/claude-ads 11,719★ 付费广告全科（12 平台审计、平台优化分按厂商利益看待、确定性评分；34 个 SKILL.md 已核验；MIT；2026-12-02 推送）；文案钩子 1：liuhaisi2026212-maker/taishang-laojun 790★ 把别人的爆款炼成你自己的视频（先判断再提问、示范版直接能念、私人定制不出泛货；总控 SKILL.md 139 行已核验；LICENSE 自定义条款，商用前先读；2026-11-26 推送）；去 AI 味 1：Raymondhou0917/speak-human-tw 1,264★ 繁体中文说人话（38 种 AI 痕迹+中国用语/半形标点校正；SKILL.md 233 行已核验；MIT；2026-12-11 推送）），共 272 个 skills；星数刷新 175 项（241 个来源仓库，约一日涨幅）：lemo-opuscar 27991→28506（+515）、unslop 28794→29236（+442）、blader/humanizer 79249→79617（+368）、hyperframes 98419→98782（+363）、anthropics/skills 206805→207127（+322）、last30days 83273→83583（+310）、demolab 7065→7348（+283）、hallmark 69285→69544（+259）、khazix-skills 23233→23490（+257）、ffmpeg-skill 15790→16020（+230）；其余 165 项小幅上涨；7 回落（各 −1~−2）；去重/淘汰/记信号：GitHub `claude skills` 前 15 无新收（affaan-m/ECC、multica-ai/andrej-karpathy-skills、langgenius/dify、farion1231/cc-switch 开发/基础设施向章节不合，其余库内已有仅刷新）；补充关键词新面孔未收：blotato/contentskills 676★ 与 monid-ai/skills 21★（刚过 20★ 线）均为托管商业服务/CLI 包装，按 Ryze/Narrator 先例不收；webadderallorg/Recordly 38,341★ 录屏应用非 skill 形态、Devin-AXIS/iPolloWork 企业协作平台、GetStream/Agents 与 SharpAI/DeepCamera 开发/监控向、wiltodelta/remove-ai-watermarks 去水印工具章节不合；Affitor/affiliate-skills 839★、nexscope-ai/eCommerce-Skills 1,684★ 与库内 sealeap 跨境电商/marketingskills 重叠记观察；yanhua1010/self-media-content-workflow 771★、social-media-skills/skills 563★、vyralcontent/content-skills 377★ 与库内 instagram/youtube-skills 及太上老君重叠记观察；Clipwing/skills 301★ 无 LICENSE 记观察；jasonlee-breadcrumb/silent-ugc 135★、charlesdove977/UGC-Factory 108★ 与库内 muse-ugc/scrollclaw 重叠记观察；skills.sh 榜单仍老面孔与刷量簇（mattpocock/superpowers 分叉/feishu/azure/lark 办公开发向，prime-skills/runcomfy 73★ 对百万级安装、flowkit 57★，防刷量均不收）；skillhub.cn 飙升榜首仍编程专家Pro.Skill 10,598,566，视频号拆解/文案去AI味等条目无 GitHub 源码链接无法交叉验证，0 收录，记中文需求信号；X 侧：@Hjn8899 登录态只读正常，未遇真人验证，12 组关键词×Latest；核心信号：①卖 Skill 变现再升级——@yihui_indie Skillry 日入 1,700 美元创历史新高（46,879 浏览/273 收藏），创作者收益计划定价 $4.90–$12.90、单次净收入 60% 分成、会员下载每次 $0.50（56,182 浏览）；@EricBlock2100 雅思 skill 39 元 3,640 单约 14.2 万元、marketingskills 免费 skill 卖货架位 $500/$1,500 已签 7 家；②清单/工作台仍是最高收藏形态——@Lonely 爆款选题工作台 88,777 浏览/1,241 收藏、@HadiATG666 8 个搞钱 Skills 22,098 浏览/322 收藏，求推荐帖反而稀疏，人群靠收藏清单自助；③代码做视频清单密集出现（Muse 做视频 29 项、代码做视频 8 仓库、10 个视频工具接 SaaS 宣传片单），与今日新收 take-one/vox-director 同向；X 命中其余均库内已有（anything2explainer/chinese-novelist/last30days/humanizer 仅刷新）或无 SKILL.md（XiaomingX/ai-money-maker-handbook 12,181★ 纯手册目录不收、Frio99/claude-ugc-skills 404 无法核验、MAXCUK/renwei 33★ 小说向与 chinese-novelist 重叠记观察）；5 个 2026-11-22 起待 kk 确认候选仍未发布，仅刷新星数（nexu-io/openmotion 19,650★ 2026-12-12 仍在推送；Ootto-AI/claude-content-skills 683★；iart-ai/motion-skills 2,952★；whaleyxbt/claude-motion 1,142★；Nyxera0x/cutaway 630★）；观察候选刷新：jianshuo/claude-skills 150★、oil-oil/oil-subtitle 139★、frankShan001/CutVoke 66★、pihu26112005/claude-editing-skills 34★、Viprasol-Tech/claude-video-editing-skills 58★；Dodaios/ste80-humanizer 已恢复可达 1,373★；热度洞察一句话：卖 Skill 从生意变成平台生意——Skillry 日入 1,700 美元并开放创作者分成、免费库开始卖货架位，而买方人群最热的仍是能直接收藏开工的清单与工作台（单帖 1,241 收藏），供给端代码出片与一稿多发同日进库，头部继续加速——lemo-opuscar 一日 +515、unslop +442、humanizer +368；本档为两日周期第 1 天，非汇报日（12-11 + 12-12 两日汇总待 12-12 档）。
- 2026-12-10（20:43 档）：v7.5 追加 4 条（视频生产 2：lonely-dance-lab/one-person-video-studio 61★ 一人工作室防抽卡 SOP（8 道门指挥 ChatCut 出片，先报价后生成、问题解决在便宜步骤；SKILL.md 161 行已核验；MIT；2026-12-09 推送；X @QCTCH 2026-12-11 转推 @Lonely__MH 12-09 文章引入）；Frio99/muse-ugc-skills 64★ Muse 真人感 UGC 广告（台词→定妆母图→分镜→首帧→Muse 生成→剪辑成片，手动零配置或自动走 Gemini API/muse2api/Hypit；skills/muse-ugc-video/SKILL.md 108 行已核验；MIT；2026-12-05 推送；X @Karloeb0 2026-12-11 引入）；营销增长 2：sergebulaev/instagram-skills 1,032★ IG 营销 9 件套（文案 125 字符钩子/轮播/钩子反推/标签/去 AI 味/排期/跨平台/主页优化/受众洞察；根 SKILL.md 47 行 + 9 子 skill 已核验；MIT；2026-12-09 推送；GitHub `instagram skill` 关键词命中）；sergebulaev/youtube-skills 121★ YouTube 营销 9 件套（高 CTR 标题/SEO 描述/前 30 秒留存脚本/Shorts 前 3 秒钩子/缩略图简报/频道优化/评论区洞察；根 SKILL.md 47 行 + 9 子 skill 已核验；MIT；2026-12-09 推送；GitHub `youtube skill` 关键词命中）），共 265 个 skills；星数刷新 174 项（203 处来源行，约一日涨幅）：demolab 6464→7065（+601）、unslop 28330→28794（+464）、lemo-opuscar 27547→27991（+444）、hyperframes 98019→98419（+400）、last30days 82873→83273（+400）、blader/humanizer 78858→79249（+391）、anthropics/skills 206416→206805（+389）、hallmark 68982→69285（+303）、khazix-skills 22963→23233（+270）、ffmpeg-skill 15524→15790（+266）、ppt-master 83568→83812（+244）、video-shotcraft 26135→26351（+216）、stickman-video-director 10906→11121（+215）、OpenMontage 86674→86887（+213）、marketingskills 65452→65665（+213）；其余 157 项小幅上涨；2 回落（各 −1：Mr-funny/hbg-classical-poem-silk-video 393→392、kangarooking/x-skills 371→370）；去重/淘汰/记信号：GitHub `claude skills` 前 30 无新面孔（ComposioHQ/alirezarezvani/prompt-master/unslop/travisvn/BehiSecc/Jeffallan/instagram-agent-skill/youtube-agent-skill/Claude-Red/replica-skill/dev-browser/founder-skill/mromidev 库内已有仅刷新；SnailSploit 安全向、day-trader-skill 交易决策类、linkedin-agent-skill LinkedIn 场景、aldegad/sprite-gen 游戏向、davepoon/buildwithclaude 纯目录、aiwithremy/claude-skills-llm-council 决策咨询向、elementalsouls/Claude-OSINT 安全向、jherrodthomas/automotive-skills-suite 汽车向、Motionsites-AI/claude-skill 落地页设计向、mrgoonie/claudekit-skills 无 LICENSE 且 2026-04-03 后未更新、Gabberflast/academic-pptx-skill 学术 PPT、mohitagw15856/pm-claude-skills 产品管理开发向，淘汰先例延续；Ryze 两仓本轮未重核，12-09 结论延续）；补充关键词：`video editing skill` 新面孔 Jaycheng1103/chatgpt-video-editing-skills 653★ 按 v6.9 先例与库内 video-use 重叠不另立、znyupup/ai-video-editing-skill 200★ 按 v6.9 先例与 maxazure 重叠记观察、mattypark/Motion-graphics-skill 库内已有（motion-video-director，244→254）、subclip-app/community-video-editing-skills 60★ 纯目录形态记观察；`ai video skill`：video-shotcraft/vargHQ/topo-ai 库内已有，awesome-seedance 纯目录先例不收，其余 <20★；`copywriting skill`：feichanggege/mikiarlo3/kangarooking/robpalmer99/coleschaffer 库内已有，brandonuttley 19★ 未达线；`instagram skill`：instagram-skills 新收，sergebulaev/linkedin-skills 淘汰先例延续；`youtube skill`：youtube-skills 新收，ZeroPointRepo/youtube-skills 1267★ 与 artemchuikin/youtube-skills 141★ 均为字幕检索工具、非生产/营销方法，记观察；skills.sh All Time 仍老面孔（find-skills 4.8M、agent-browser 2.0M、hyperframes 簇库内已有；flowkit reddit-automation 1.7M 对 31★、runcomfy video-edit 458.8K 对 62★、gencraft ai-music 916.8K 对 3★、uizze ios-design 422.4K 对 85★，防刷量均不收；lark/azure/prisma/supabase 办公/开发向、leonxlnx/emilkowalski/impeccable 设计向，章节不合）；Trending（本周）无库外新面孔（beltsh/superpowers 29.1K 对 GitHub 7★ 刷量嫌疑；anti-prose-slop/thinkui/outclass-design 无 GitHub 仓不收；autonnel 1.3K 仅 8–9★ 未达线；antibrow/liarjs 反检测规避工具不收；higgsfield-ai/remotion-dev 簇库内已有；iannuttall/seo 与库内 claude-seo 重叠；coreyhaines31/marketingskills 库内已有）；skillhub.cn 飙升榜首仍编程专家Pro.Skill 9,436,873，编程/育儿/微信开放文档向，无 GitHub 源码链接无法交叉验证，0 收录；X 侧：@Hjn8899 登录态只读浏览器任务正常，14 条命中（2026-12-09 20:43 至 2026-12-11 约 10:55），未遇真人验证；新收 2 条出自 X（one-person-video-studio、muse-ugc-skills），muse-video-skill 系库内已有（v6.0 已收，405→426 仅刷新，@xuliang198241 2026-12-11 推荐为二次传播）；其余 X 命中均已处理：lemo-opuscar/chinese-novelist-skill/unslop 库内已有仅刷新；pbakaus/impeccable 125k★ 设计向章节不合；@yuqiongxi 10 个 Codex Skill 清单无 GitHub 链接无法核验记信号；dsrx.vercel.app（@Deserclaude 48.7 万查看，今日最高热）为粘贴帖子链接取资源的工具页、无 GitHub 仓库与 SKILL.md，不收但记需求信号：粘土风分步教程视频流水线是今日中文社区最热需求；@aiwarts 4 个即梦导演 Skill（综合/电影写实/动画/成片审查）文章内无 GitHub 链接、下载方式未核实，记需求信号；@Ethanchau2024 求把“陶阿狗君”动画特效提炼成 Skill，记需求信号；卖 Skill 变现信号继续：@zawe6hWtCAEkHHe 转述 Gelen 卖出 500+ 份 Skill 后转 Web 产品、15 天注册 6000、收入 30000+（源头 12-09 文章）；@T71112z 称 WorkBuddy 有人卖 Skill 一星期 2 万（无币种、无链接、无细节，弱证据）；@hx0000001 粘土科普单条成本 <1.5 美元流水线（转述旧原帖，工作流锁在着陆页后）；@wkh_ai 婚礼 MV 30 秒卖 1200 元、千粉博主接私人定制（搜索中见、未展开核实）；5 个 2026-11-22 起待 kk 确认候选仍未发布，仅刷新星数（nexu-io/openmotion 19,537★ 2026-12-11 仍在推送；Ootto-AI/claude-content-skills 681★，2026-11-07 后未推送；iart-ai/motion-skills 2,910★，2026-12-09 仍在推送；whaleyxbt/claude-motion 1,139★，2026-11-08 后未推送；Nyxera0x/cutaway 624★，2026-11-06 后未推送）；观察候选刷新：monid-ai/skills 18★ 仍未过 20★ 线、jianshuo/claude-skills 149★ 未变、oil-oil/oil-subtitle 139★ 未变、frankShan001/CutVoke 66★ 未变、pihu26112005/claude-editing-skills 33★ 未过 50★ 线、Viprasol-Tech/claude-video-editing-skills 56★ 未变；Dodaios/ste80-humanizer 404（疑似删库/转私有），星数暂冻旧值；热度洞察一句话：“卖 Skill”从讨论变成生意再进一步——Gelen 卖出 500+ 份后转 Web 产品 15 天收入 30000+、WorkBuddy 一周 2 万，而需求端最热的是“低成本出片不抽卡”——防抽卡 SOP 与 Muse 真人 UGC 广告同日进库、dsrx 粘土流水线 48.7 万查看登顶，头部仍在加速——demolab 一日 +601、unslop +464、lemo-opuscar +444；本档为两日汇报日（12-09 v7.4 + 12-10 v7.5，见 final message 与 hidden_files/2026-12-10-eve-curated/two_day_report.md）。
- 2026-12-09（20:43 档）：v7.4 追加 5 条（视频生产 4：hypit-ai/hypit 33,006★ 导演+制片视频 Agent 平台（Brief→参考拆解→SVML/SVS 成片→Runtime 渲染，不收座位费/渲染费/水印；SKILL.md 328 行已核验；⚠️ 改版 Apache-2.0：自家商用可用，多租户/对外托管服务需另购商业许可；2026-12-09 推送；X @bagelunit 2026-12-10 视频 Skill 星数排行第 3 名）；latent-spaces/brag 23,877★ /brag 读代码出产品发布视频（读代码懂产品→概念→脚本分镜→Hyperframes 渲染→推广文案，brag-slim 轻量版；SKILL.md 181 行已核验；MIT；2026-11-15 推送；X @sophie_launch 2026-12-10「12 个 Agent Skills」榜单引入）；MakeMyClip/editor 95★ 本地离线剪辑器（FFmpeg+whisper 剪静音/按文稿删词/转竖屏/导出 FCP 工程，零 API key；SKILL.md 391 行已核验；MIT；2026-12-07 推送；X @pielab_ai 2026-12-10 Skill 日报引入）；kar2phi/video-lens 156★ YouTube 变 HTML 研究报告（摘要+要点+时间戳目录+资料库；SKILL.md 290 行已核验；MIT；2026-11-27 推送；X @pielab_ai 同日 Skill 日报引入）；去 AI 味 1：petergyang/no-ai-slop 14,127★ 英文去 AI 味编辑（保声音、最小改动、检测只点名不打分；SKILL.md 97 行已核验；MIT；2026-09-02 推送；X @sophie_launch 同日榜单引入）），共 261 个 skills；星数刷新 166 项（193 处来源行，约一日涨幅）：demolab 5583→6464（+881）、unslop 27838→28330（+492）、anthropics/skills 205971→206416（+445）、last30days 82442→82873（+431）、hyperframes 97593→98019（+426）、blader/humanizer 78450→78858（+408）、lemo-opuscar 27173→27547（+374）、hallmark 68660→68982（+322）、stickman-video-director 10634→10906（+272）、ffmpeg-skill 15259→15524（+265）、OpenMontage 86433→86674（+241）、video-shotcraft 25897→26135（+238）、ppt-master 83341→83568（+227）、autoclip 23397→23609（+212）、marketingskills 65258→65452（+194）；其余 151 项小幅上涨；1 回落（−1：yetone/kill-ai-slop 1502→1501）；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/travisvn/BehiSecc/Jeffallan/instagram-agent-skill/youtube-agent-skill 库内已有仅刷新；SnailSploit 安全向、replica-skill 开发向、day-trader-skill 交易决策类不收，淘汰先例延续）；第 16–30 位新面孔：Ryze-AI-Adgent/open-seo-mcp-claude-skills 11,775★ 与 Ryze-AI-Adgent/marketing-engineering-skills 9,281★ 本轮重核均不收——open-seo SKILL.md 真实但与库内 claude-seo 审计方法论重叠、AI 可见度一节与 geo-seo-claude 重叠，实时数据需 Ryze plan/trial；marketing-engineering-skills 与库内 irinabuht12-oss/marketing-skills 49 个 skill 逐名比对完全一致（同日推送、同星数），系同一内容重复发布，不堆；其余不收：sergebulaev/linkedin-skills LinkedIn 场景、aldegad/sprite-gen 游戏向、davepoon/buildwithclaude 纯目录、aiwithremy/claude-skills-llm-council 决策咨询向、elementalsouls/Claude-OSINT 安全向、Motionsites-AI/claude-skill 落地页设计向、jherrodthomas/automotive-skills-suite 汽车向、mrgoonie/claudekit-skills 无 LICENSE 且 2026-04-03 后未更新、Jakeschincariol/trader-skill 交易决策类、Gabberflast/academic-pptx-skill 学术 PPT、mohitagw15856/pm-claude-skills 产品管理开发向，淘汰先例延续；补充关键词：`video editing skill`/`ai video skill`/`copywriting skill` 命中均为库内已有或未达 20★ 线（brandonuttley/direct-response-copywriting-skill 19★、leonardoperin14 17★、cyrwheelninja 11★）；skills.sh All Time 仍老面孔（find-skills 4.7M、agent-browser 2.0M、hyperframes 簇库内已有；flowkit reddit-automation 1.7M 对 31★、runcomfy video-edit 458.4K 对 62★、gencraft ai-music 916.8K 对 3★、uizze ios-design 422.4K 对 85★，防刷量均不收；lark/azure/prisma/supabase 办公/开发向、leonxlnx/emilkowalski/impeccable 设计向，章节不合）；Trending（24h）无库外新面孔（beltsh/superpowers 29.3K 对 GitHub 7★、gencraft 簇 2.2K 对 3★，刷量嫌疑；designed-by-ai 21.5K 对 56★ 设计向；anti-prose-slop/thinkui/outclass-design 无 GitHub 仓不收；higgsfield-ai/remotion-dev 簇库内已有；autonnel 1.3K 仅 8–9★ 未达线；antibrow/liarjs 反检测规避工具不收；iannuttall/seo 1.3K 与库内 claude-seo 重叠）；skillhub.cn 飙升榜首仍编程专家Pro.Skill 8,715,420，编程/育儿/微信开放文档向，详情页无 GitHub 源码链接无法交叉验证，0 收录；X 侧：@Hjn8899 登录态只读浏览器任务正常，10 组关键词 × Latest + 8 位作者合并搜索，31 条命中（报告称 30 条、实列 31 条，以清单为准），未遇真人验证；核心信号：①去 AI 味成最争议话题——CcuiCanHold 520 万字实测文推 10.4k 星方案、tomorin 质疑“不会写代码的博主靠去 AI 味 skill 半年两万星”、kaedehoshimime 直言“全部只有负面作用”，正反两方同日发声；②卖 Skill 变现出现具体收入数字——@DDDDDDayu 盘点 5 位实战者：Skillry 30 天约 $1.2 万、Gelen 单 Skill 500+ 份、YouMind 两人累计 $800+ / $370、超级峰一周近千份，卖的是“打开就能用的产品”；③视频 Skill 仍是中文社区最热话题——PIELAB Skill 日报视频·音频·字幕 10 款、StingCloudLab 10 个视频 Skill 值得先装、Stanley 商业片管线 1,692 浏览、itwanger 破 200 赞开源预告；④求推荐信号：@sharkLin162567 求视频提示词工具/Skill、@COTTIWWWW 求去 AI 味 Skill 真实测评、@AaronxShepherd 免费 Offer Skill 14 条回复几乎全是索取；新核验不收/记观察：cloudflare/security-audit-skill 83,729★ 安全向、krillinai/OpenCreator 14,994★ 应用型工具非 skill 形态淘汰先例延续、feitangyuan/onetake 5,070★ PolyForm 非商用淘汰先例延续、owoevan-dev/music-skill 343★ 纯音乐作曲章节不合、zarazhangrui/frontend-slides 34,210★ HTML 演示文稿设计向、micaelarg/io-gametheory 1★ 未达线且经济学章节不合、monid-ai/skills 13★ 未达线（growth-playbook 待过 20★ 再议）、jianshuo/claude-skills 149★ 中文视频+公众号个人包记观察（单 skill 质量待逐个核验）、oil-oil/oil-subtitle 139★ 无 LICENSE + 默认走百炼 ASR 需 key，记观察、frankShan001/CutVoke 66★ 须接 CutVoke 应用本体，记观察；5 个 2026-11-22 起待 kk 确认候选仍未发布，仅刷新星数（nexu-io/openmotion 19,413★ 2026-12-10 仍在推送；Ootto-AI/claude-content-skills 678★，2026-11-07 后未推送；whaleyxbt/claude-motion 1,131★，2026-11-08 后未推送；Nyxera0x/cutaway 620★，2026-11-06 后未推送；iart-ai/motion-skills 2,857★，2026-12-09 仍在推送）；Dodaios/ste80-humanizer 404（疑似删库/转私有），星数暂冻旧值；热度洞察一句话：去 AI 味正在从“有没有用”吵成“值不值得信”——质疑声与 10k+ 星方案同日出现，信任度成了新门槛；而“卖 Skill”从讨论变成生意——付费库 30 天 $1.2 万、单 Skill 500+ 份，视频线则继续由代码出片与本地离线剪辑接力——Hypit 33,006★、brag 23,877★ 同日进库，头部仍在加速——demolab 一日 +881、unslop +492、hyperframes +426；本档为两日周期第 1 天，非汇报日（12-09 + 12-10 两日汇总待 12-10 档）。
- 2026-12-08（20:43 档）：v7.3 追加 2 条（视频生产 1：howznguyen/shorts-kit 236★ 竖屏解说短视频流水线（10 skills：brief→facts 事实账本→scene→style→narration→render→promo，Remotion 代码渲染；sk-pipeline 7.1KB、sk-improve 7.7KB、sk-promo 6.6KB 等已核验；MIT；2026-11-26 推送；配音默认免费 Edge 语音，ElevenLabs 可选；X @symphonyice 2026-12-04 remotion-shorts-skill 实测帖同日佐证竖屏需求）；营销增长 1：iannuttall/seo 680★ 自主 SEO 循环（接真实 Search Console / GA / Bing 数据跑自主循环 + 程序化建站 + AI 答案引用检查；SKILL.md 8.5KB 已核验；Apache-2.0；2026-12-08 推送；注：推翻 12-04 记观察先例——本轮重读完整 SKILL.md，与库内 claude-seo（审计方法论，26 子 skill）不同，这是执行层；部分命令需 DataForSEO / Ahrefs（付费），Index My Site 按 $0.10/条计费，核心循环与爬虫免费）），共 256 个 skills；星数刷新 174 项（203 处来源行，约 10 小时涨幅）：demolab 5121→5583（+462）、last30days 81982→82442（+460）、hyperframes 97141→97593（+452）、anthropics/skills 205570→205971（+401）、lemo-opuscar 26775→27173（+398）、unslop 27448→27838（+390）、humanizer 78082→78450（+368）、hallmark 68321→68660（+339）、autoclip 23060→23397（+337）、lieflat-less-ai-tone 9987→10297（+310，破 1 万）、ppt-master 83066→83341（+275）、video-shotcraft 25649→25897（+248）、ffmpeg-skill 15020→15259（+239）、OpenMontage 86196→86433（+237）、marketingskills 65033→65258（+225）；其余 155 项小幅上涨；4 回落（各 −1~−2：phileiny/h3-storyboard-skill 204→203、elevenlabs/skills 614→613、chujianyun/skills 765→764、yuwen-cool/yuwen-publish-precheck 827→825）；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/instagram-agent-skill/youtube-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录、Jeffallan 开发向、SnailSploit 安全向、day-trader-skill 交易决策类不收；Ryze 两仓商业 API 包装先例不收；replica-skill 开发向淘汰先例延续）；第 16–30 位：qiaomu-anything-to-notebooklm/mromidev/claude-animated-shorts/founder-skill 库内已有仅刷新；其余不收：sergebulaev/linkedin-skills LinkedIn 场景、aldegad/sprite-gen 游戏向、davepoon/buildwithclaude 纯目录、aiwithremy/claude-skills-llm-council 决策咨询向、elementalsouls/Claude-OSINT 安全向、Motionsites-AI/claude-skill 落地页设计向、jherrodthomas/automotive-skills-suite 汽车向、mrgoonie/claudekit-skills 无 LICENSE 且 2026-04-03 后未更新、Jakeschincariol/trader-skill 交易决策类、Gabberflast/academic-pptx-skill 学术 PPT、mohitagw15856/pm-claude-skills 产品管理开发向，淘汰先例延续；skills.sh 新面孔集体爆发但章节不合：mattpocock/skills 342,957★、JuliusBrussee/caveman 125,659★、DietrichGebert/ponytail 207,330★ 开发向，nextlevelbuilder/ui-ux-pro-max-skill 161,238★、pbakaus/impeccable 124,158★、leonxlnx/taste-skill 127,222★ Web UI 设计向，vercel-labs/skills 42,864★（npx skills 工具）与 vercel-labs/agent-browser 55,900★ 基础设施向，均记信号不收；Trending 新面孔：designed-by-ai 56★ 对 1.9M 安装、gencraft/flowkit/runcomfy/beltsh/qu-skills/101-skills 仍 install/star 严重背离，按防刷量铁律不收；fahniazz/claude-shorts-skills 626★ 3D 卡通故事短片 + Minecraft 短片与库内 mromidev/claude-animated-shorts（6,591★）核心重叠，Minecraft 子类型记观察不堆；social-media-skills/remotion-shorts-skill 33★ 纯文本模板、无 B-roll / TTS / 音乐记观察；AIPMAndy/NolanVideo 0★ 未达硬线记观察；deenukhan/stick-figure-shorts 65★ 与库内 stickman 重叠记观察；skillhub.cn 飙升榜首仍编程专家.Skill，无 GitHub 链接无法验证，0 收录；X 侧：@Hjn8899 登录态只读浏览器任务正常（12 组关键词 × Latest + 6 位作者抽查，约 80 帖命中，未遇真人验证；自 12-04 起验证拦截后 12-06 午档恢复，本档持续正常）；核心信号三条：①「卖 Skill」正在从讨论变成生意——@airuisi2024「5 个已赚到钱的人」：Skillry 付费库 30 天约 $1.2 万、Gelen 公众号流程 Skill 39.9→229.9 元累计 500+ 份、YouMind 两人累计 $800+ / $370，结论是卖的是「打开就能用的产品」不是课；②竖屏 Remotion 代码出片是视频线最热方向——HoneyBiu 7 分钟跑通、symphonyice remotion-shorts-skill 实测、BoxTinker anything2explainer 3,980★（库内已有）同日出现，@dotey 明言 Timeline 剪辑是歪路、代码 / 命令行剪辑才是正道；③小红书虚拟产品仍是中文变现最集中话题——xhs-virtual-product（库内已有）12-07 三度被转，最高 6,135 浏览，@心海の猫 称一年卖近 100 万；另：「AI 搞钱 skill」「钩子 文案 skill」精确短语在 X 中文区 0 结果，需求分散在「AI 副业」「AI 变现」「Claude Code 赚钱」之下；@shmidt_ai 账号已不存在（本次抽查未找到，此前引用的 11-08《Claude Money Roadmap》仍以当时核验为准）；Skyzee 12 免费 Skill 清单 21.1 万浏览佐证「清单体」仍是最高传播形态；5 个 2026-11-22 起待 kk 确认候选仍未发布，仅刷新星数（nexu-io/openmotion 19,240★ 2026-12-09 仍在推送；Ootto-AI/claude-content-skills 672★，2026-11-07 后未推送；whaleyxbt/claude-motion 1,129★，2026-11-08 后未推送；Nyxera0x/cutaway 616★，2026-11-06 后未推送；iart-ai/motion-skills 2,813★，2026-12-09 仍在推送）；Dodaios/ste80-humanizer 404（疑似删库 / 转私有），星数暂冻旧值；热度洞察一句话：「卖 Skill」正在从讨论变成生意——付费 Skill 库 30 天 $1.2 万、单 Skill 500+ 份，卖的是打开就能用的产品不是课；而视频线仍是代码出片当道——Remotion 竖屏 7 分钟跑通、anything2explainer 3,980★，头部继续加速——demolab 半日 +462、last30days +460、hyperframes +452；本档为两日汇报日（12-07 v7.2 + 12-08 v7.3，见 final message 与 hidden_files/2026-12-08-eve-curated/two_day_report.md）。
- 2026-12-07（20:43 档）：v7.2 星数刷新专档（0 新增），共 254 个 skills；星数刷新 171 项（200 处来源行，24 小时涨幅）：last30days 81498→81982（+484）、hallmark 67864→68321（+457）、unslop 27000→27448（+448）、hyperframes 96717→97141（+424）、anthropics/skills 205180→205570（+390）、lemo-opuscar 26390→26775（+385）、autoclip 22712→23060（+348）、humanizer 77747→78082（+335）、lieflat-less-ai-tone 9706→9987（+281）、ppt-master 82793→83066（+273）、OpenMontage 85951→86196（+245）、video-shotcraft 25406→25649（+243）、ffmpeg-skill 14778→15020（+242）、marketingskills 64804→65033（+229）、MoneyPrinterTurbo 148046→148270（+224）；其余 156 项小幅上涨；0 回落；去重/淘汰/记信号：GitHub `claude skills` 前 15 无新收（ComposioHQ/alirezarezvani/prompt-master/unslop/instagram-agent-skill/youtube-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录、Jeffallan 开发向、SnailSploit 安全向、day-trader-skill 交易决策类不收；Ryze 两仓商业 API 包装先例不收；Jakeschincariol/replica-skill 本档重核——11 个 SKILL.md 已核验（recon 5.4KB、entrepreneur 4.8KB 等）、11795★、MIT，但 11 个 skills 中 7 个为工程链（反推/架构/设计/重建/后端/测试/对齐），重心仍是开发而非营销增长，10-16/10-20/10-25/12-02 四次“开发向/章节不匹配”淘汰先例延续，暂不收录；Entrepreneur（读真实差评原文 + 链接定卖点）一节记信号，若后续有“克隆变现”专项需求再议）；skills.sh 热度榜初筛：gencraft-labs/skills 15.5K 安装但 GitHub 仅 5★、autonnel 10★、beltsh 8★、qu-skills 4★、101-skills 41★ 分叉、proseify anti-prose-slop 4.3K 安装但 0★，install/star 严重背离、按防刷量铁律均不收；emilkowalski/skills 63582★ 为 Web 界面动效、非视频生产，需求不匹配不收；prime-skills/runcomfy-agent-skills 72★（安装 40 万+）与 flowkit-labs/skills 54★（安装 89.6 万+）install/star 背离 + 前者 2026-05-15 后未更新，均不收；skillhub.cn 飙升榜首仍编程专家.Skill，无 GitHub 源码链接无法交叉验证，0 收录；5 个 2026-11-22 起待 kk 确认候选仍未发布，仅刷新星数（nexu-io/openmotion 19107★ 2026-12-08 仍在推送；Ootto-AI/claude-content-skills 661★，2026-11-07 后未推送；whaleyxbt/claude-motion 1125★，2026-11-08 后未推送；Nyxera0x/cutaway 608★，2026-11-06 后未推送；iart-ai/motion-skills 2764★，2026-11-18 后未推送）；X 侧：@Hjn8899 登录态只读浏览器任务被真人验证拦截（x.com/account/access，扫码验证），12 组关键词搜索未开始、0 帖带回，未反复重试；12-04 以来第 7 次同状（12-06 午/晚档、12-07 三档曾恢复）；热度洞察一句话：GitHub 侧供给端无新面孔——前 15 唯一新人 replica-skill 四度被“开发向”拦下，需求端仍是“怎么卖”当道但 X 侧连续被验证拦截致当日中文搞钱人群讨论热度无法核验，头部仍在加速——last30days 一日 +484、hallmark +457、unslop +448；本档为两日周期第 1 天，非汇报日（12-07 + 12-08 两日汇总待 12-08 档）。
- 2026-12-06（20:43 档）：v7.1 追加 6 条（视频生产 2：alisadiq-ai/favstash-ai-video-editing-skills 134★ 短视频工作室（选题→脚本→剪辑→发布→复盘一条龙，17 skills：find-ideas 找已验证爆款点子 + write-script 写可拍 brief + edit-video 按 brief 剪 + 99 种 film looks 代码画风 + publish-and-analyze 批准后才发；find-ideas 5.0KB、write-script 10.1KB、edit-video 14.6KB、publish-and-analyze 7.4KB，4 个 SKILL.md 已核验；Apache-2.0；2026-12-04 推送；`video editing skill` 关键词命中；注：Radar/排期/Auto DM 走 FavStash 应用需账号，剪辑本体本地免费可用；另注：推翻 11-19/11-28 淘汰先例（当时判自动发布+商业服务依赖），本轮重核：发布须批准才排期、剪辑本体本地 FFmpeg 免费可用，商业服务仅 Radar/排期/Auto DM 可选）、tomatoparkdao/omniailab-ai-director 274★ 影视级 AI 导演（剧本→分镜→成片 P0→P6 决策系统，20 位导演预设 + 五维机位 + 33 套布光 + 157 张动效镜头卡；SKILL.md 123.1KB 已核验；MIT；2026-10-16 推送；X @amiaomiao_ai/@kal_zzz2 2026-12-06/07 推荐；注：整文件夹安装，完整 P0→P6 生成走 OmniAiLab 画布 + MiniMax H3）；营销增长 3：alchaincyf/x-mentor-skill 1363★ X 运营导师（Tibo 数据优先九原则 + 本人数据校正 + 写作/诊断/增长变现，草稿不等于授权发布；SKILL.md 10.8KB 已核验；MIT；2026-12-05 推送；X @ZX2023225 2026-12-06 清单推荐）、chenjin-cmd/xhs-virtual-product 946★ 小红书虚拟产品（选品→对标→MVP→上架→笔记→复盘七步，合规红线先行；SKILL.md 5.6KB 已核验；MIT；2026-09-30 推送；X @xiaochengzi_ai 2026-12-07 推荐）、komako-workshop/stringers 295★ 独立 App 变现工具箱（找赛道/300+ 界面风格/100 种 60fps 动效/166 付费墙拆解/814 条常青视频广告/52 万 App 市场数据/提审预检七轨；SKILL.md 7.3KB 已核验；MIT；2026-12-06 推送；X @redstone1108 2026-12-07 推荐；注：市场实时数据走 MCP 或每天 8 次试用，其余六轨零登录即用）；去 AI 味 1：FeedHive/ai-slop-detector 121★ 交稿前逐条对（120 条特征 9 类，写时避开、审稿时逐条标原文与改法，不重写不打分；SKILL.md 22.5KB 已核验；MIT；2026-10-12 推送；X @joganicpe 2026-12-07 清单推荐）），共 254 个 skills；星数刷新 158 项（183 处来源行，约一日涨幅）：hallmark 67388→67864（+476，仍是全库单日最陡）、lemo-opuscar 25951→26390（+439）、hyperframes 96280→96717（+437）、unslop 26585→27000（+415，破 2.7 万）、last30days 81091→81498（+407）、anthropics 204801→205180（+379）、humanizer 77381→77747（+366）、autoclip 22374→22712（+338）、MoneyPrinterTurbo 147727→148046（+319）、video-shotcraft 25147→25406（+259）、ffmpeg-skill 14531→14778（+247）、marketingskills 64590→64804（+214）、OpenMontage 85748→85951（+203）、demolab 4767→4965（+198）、ppt-master 82596→82793（+197）；1 回落（−1：ai-copywriter 1204→1203）；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/travisvn/BehiSecc/Jeffallan/instagram-agent-skill/youtube-agent-skill/Claude-Red/replica-skill/dev-browser 库内已有仅刷新；SnailSploit 安全向淘汰先例延续；day-trader-skill 日内交易决策类、章节不合不收；Ryze-AI-Adgent/open-seo-mcp-claude-skills 11677★ 与 Ryze-AI-Adgent/marketing-engineering-skills 9200★ 本轮新核验均不收：SKILL.md 真实但本体是 Ryze 付费 MCP 连接器的调用编排（实时数据需 Ryze plan/trial），且与库内 claude-seo/irinabuht12-oss 营销审计重叠，marketing-engineering-skills 另无 LICENSE——记 GEO/AI 搜索可见度需求信号）；补充关键词：`ugc video skill`：scrollclaw 库内已有，Jarad-z 3★、其余 0★ 未达线；`video editing skill`：favstash 新收，Jaycheng1103 649★/maxazure 219★/heditor 124★ 库内已有，znyupup 194★ 与 maxazure 重叠不堆先例延续；`ai video skill`：video-shotcraft/vargHQ/topo-ai 库内已有，awesome-seedance 2782★ 纯目录先例不收，其余 <20★；`seedance skill`：robonuggets/alchaincyf/LeoYeAI 库内已有，其余 <20★；`short drama skill`：awesome-short-drama-skills 3165★ 纯目录先例不收，xixihhhh/YvonneMovingon/muxia0396 库内已有；`motion graphics skill`：Barty-Bart/Mort1d/mattypark 库内已有，charlie947 926★/Liamrjohnston 196★/imMamdouhaboammar 81★ 观察先例延续；`xiaohongshu skill`：white0dew/autoclaw 封号风险先例不收，vivy-yi/light-retro/Irixil 库内已有，freestylefly 付费 API 包装、DeliciousBuding 自动发布类不收；`douyin skill`：zJay26 封号风险先例不收，其余 <20★；`wechat article skill`：aiworkskills 与 wewrite 同属全流程大包不堆记观察，BND-1 无 LICENSE 且重叠不收；skills.sh All Time 仍老面孔（find-skills 4.7M、agent-browser 1.9M、hyperframes 簇库内已有；flowkit reddit-automation 1.7M 对 31★、runcomfy video-edit 457.2K 对 61★、gencraft ai-music 884.3K 对 3★、uizze ios-design 422.0K 对 85★，防刷量均不收；impeccable 设计向、rigorpilot 研究向、lark/azure/prisma/supabase 办公/开发向，章节不合）；skillhub.cn 热榜前 10 仅第 1 名 self-improving agent 附 GitHub 源码（pskoett/pskoett-ai-skills 356★ MIT，2026-12-04 推送；Agent 自我改进/评估管线，开发向章节不合不收），其余 9 名详情页均无 github.com 链接无法交叉验证；最近上新 24 条多为 0 收藏的招投标类 SkillHub 原生条目，唯一视频相关“真人短剧剧本分镜”亦无 GitHub 链接，记需求信号，0 收录；X 侧：@Hjn8899 登录态只读浏览器任务，12 组关键词 × Latest + 6 位作者时间线抽查，登录态正常、未遇拦截/真人验证；约 50 帖命中（视频 18、去 AI 味/写作 10、获客变现 17、通用清单 9），其中 5 条经三维核验新收（omniailab-ai-director/x-mentor-skill/xhs-virtual-product/stringers/ai-slop-detector，favstash 为 GitHub 侧新收）；去重：muse-video-prompt-skill/boring-marketing-skills/ste80-humanizer/shuohao-skills/sepia/instagram-agent-skill 库内已有仅刷新，awesome-social-media-skills 所列 8 精选除 x-mentor-skill 外均库内已有；淘汰/记信号：NarratorAI-Studio/narrator-ai-cli-skill 3419★ 商业 API 包装（需 NARRATOR_APP_KEY，按 Ryze 一致性不收；影视解说批量生产需求记信号）、krillinai/OpenCreator 14915★ 应用型工具非 skill 形态不收、jtydhr88/music-composition-skills 259★ 纯音乐作曲章节不合不收、ZJU-REAL/Easel 社媒 Agent 整机 + 多平台自动发布按 autoclaw/white0dew 一致性不收先例延续、QingYunA/answer-me-with-html dev 向淘汰先例延续、lieflat/gongwen 仓库 404 无法验证、guizang-game-skill 3D 网页游戏工作流游戏向章节不合、UnderleveledBuilder/awesome-social-media-skills 纯目录形态先例不收、XiaoyeCodes/code-animation-prompts 341 套风格提示词合集非 skill 形态不收、trey Vox 动画所用 Skill/知识猫 Top100 长文 Skill 清单/得否 10 爆款工作台/milo 18 Skill 清单/Eric 100 Muse Skill 均在长文内、首屏未展开无法核验记信号、RinDig/icm-architect 开发向工作流结构化章节不合、Agent-Reach 搜索 CLI 非 skill 形态淘汰先例延续；记信号：OpenSEO 官方 seo-party-skills/open-seo（需接 OpenSEO MCP + 付费计划，与 Ryze 同属 SEO Agent 技能供应商化趋势）、Skill Leaderboard 本周新增星数 Top 10：hallmark +4,870、last30days +4,129、hyperframes +4,128（库内三仓均在榜，佐证星数刷新）、X 长文写作 Skill（知识猫 12,991 浏览/254 收藏）与爆款工作台（得否 9,674 浏览/204 收藏）为中文社区当日最热两帖；5 个 2026-11-22 起待 kk 确认候选仍未发布，仅刷新星数（nexu-io/openmotion 18988★ 2026-12-07 仍在推送；Ootto-AI/claude-content-skills 656★，2026-11-07 后未推送已一月；whaleyxbt/claude-motion 1119★，2026-11-08 后未推送；Nyxera0x/cutaway 601★，2026-11-06 后未推送；iart-ai/motion-skills 2712★）；pihu26112005/claude-editing-skills 29★ 记观察延续（过 50★ 再收）；OpenArt-AI/skills 8★ 未达硬线记观察；Viprasol-Tech/claude-video-editing-skills 记观察延续；热度洞察一句话：代码出片 + 导演方法论正在接管视频生产——Vox 地图动画 6.2 万浏览全场最高、AI 导演 Skill 一日两帖、Remotion/HyperFrames 反复出现，而中文搞钱人群的讨论重心从“装什么 skill”转向“怎么卖”——小红书虚拟产品、App 变现工具箱、X 长文洼地同日出现；头部仍在加速——hallmark 一日 +476、lemo-opuscar +439、hyperframes +437；本档为两日汇报日（12-05 v7.0 + 12-06 v7.1，见 final message）。
- 2026-12-05（20:43 档）：v7.0 追加 1 条（视频生产 1：TheMattBerman/scrollclaw 73★ UGC 广告流水线（反精致：挖真实评论偷顾客原话 + Nano Banana 首帧 + Sora 2/Kling 3 口播/B-roll + 七项打分 70+ 才发；根 SKILL.md 6.4KB、persona 6.9KB、first-frame 5.6KB 等 8 个 SKILL.md 已核验；MIT；2026-03-27 推送；`ugc video skill` 关键词命中）），共 248 个 skills；星数刷新 155 项（180 处来源行，约一日涨幅）：hallmark 66922→67388（+466，仍是全库单日最陡）、lemo-opuscar 25518→25951（+433）、hyperframes 95889→96280（+391）、anthropics 204428→204801（+373）、last30days 80720→81091（+371）、unslop 26217→26585（+368）、humanizer 77105→77381（+276）、autoclip 22111→22374（+263）、video-shotcraft 24893→25147（+254）、ffmpeg-skill 14298→14531（+233）、marketingskills 64390→64590（+200）、demolab 4585→4767（+182）、ppt-master 82416→82596（+180）、OpenMontage 85576→85748（+172）、unslop-anything 2898→3070（+172）；2 回落（各 −1：hand-drawn-storybook-animation-skill 146→145、jezweb/claude-skills 1135→1134）；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库，仅刷新（ComposioHQ/alirezarezvani/prompt-master/unslop/travisvn/BehiSecc/Jeffallan/instagram-agent-skill/youtube-agent-skill/Claude-Red/replica-skill/open-seo-mcp-claude-skills/day-trader-skill/marketing-engineering-skills/dev-browser）；补充关键词：`claude skill video`：Jane-xiaoer/claude-skill-video-transcribe 240★ 库内已有，其余全 <20★；`ugc video skill`：scrollclaw 新收，Jarad-z 3★、Adnan36dan/Vansaar 0★ 未达线；`claude skill hook`/`copywriting skill claude`/`tiktok skill claude`/`humanize ai skill` 最高 9★ 未达线；`ai short video skill` 最高 5★ 未达线；`viral video skill` 自家库 2★、其余 ≤1★；`reels skill claude` 1★；`prompt skill claude` 最高 2★；`ai video editing skill`/`video editing skill`：znyupup/favstash/eva-video-style/cutcraft/chatgpt-video-editing-skills/video-editing-skill/Motion-graphics-skill 全库内已有；skills.sh All Time 仍老面孔（find-skills 4.7M、agent-browser 1.9M、hyperframes 簇库内已有；flowkit reddit-automation 1.7M 对 31★、runcomfy video-edit 456.9K 对 61★、gencraft ai-music 869.2K 对 3★、uizze ios-design 421.9K 对 85★，防刷量均不收；superpowers 各分叉 bankai 0★/magentosh 6★/skills-shell 9★/its-a-skill-issue 0★ 全未达线；impeccable 设计向、rigorpilot 研究向、lark/azure/prisma/supabase 办公/开发向，章节不合）；skillhub.cn 首页无技能列表（仅平台宣传文案，无可核验的新 skill），0 收录；X 侧：@Hjn8899 登录态只读浏览器任务被真人验证拦截（x.com/account/access，扫码验证），8 组关键词搜索未开始、0 帖带回，未反复重试；改以公开网页搜索补位——OpenArt 2026-11-11 视频广告 skills 实测文（UGC/PGC/真人口播/产品列表/电视广告/效果广告/开场变体，OpenArt-AI/skills 仅 7★ 未达硬线记观察）；shmidt 11-08 X 长文《Claude Money Roadmap》（25.7 万展示）：8 条 Claude 变现路线中第 4/5 条为代码动效与 Claude Motion 视频服务，佐证视频服务需求；zhuyansen/awesome-claude-video-skills 3437★ 库内已有、16 款实测均已对账；5 个 2026-11-22 起待 kk 确认候选仍未发布，仅刷新星数（nexu-io/openmotion 18891★ 2026-12-06 仍在推送；Ootto-AI/claude-content-skills 652★；whaleyxbt/claude-motion 1115★；Nyxera0x/cutaway 582★；iart-ai/motion-skills 2685★）；pihu26112005/claude-editing-skills 26★ 记观察延续（过 50★ 再收）；Viprasol-Tech/claude-video-editing-skills 记观察延续；热度洞察一句话：UGC 广告正在成为视频 skills 的变现主线——新收 ScrollClaw 直接标价“真人 UGC $500–$5,000 vs 流水线 $5–$50”，OpenArt 实测与 shmidt 变现路线图同周指向同一需求；而头部仍在加速——hallmark 一日 +466、lemo-opuscar +433、hyperframes +391；本档为两日周期第 1 天，非汇报日（12-05 + 12-06 两日汇总待 12-06 档）。
- 2026-12-04（20:43 档）：v6.9 追加 4 条（视频生产 4：digitalsamba/agent-video-toolkit 2953★ 视频工作台（脚本→配音→配图→渲染→发布一站式，开源模型走自备云 GPU、90 秒成片实测 $0.33；15 个 SKILL.md 已核验，video-design 9.6KB、ffmpeg 13.2KB、elevenlabs 17.8KB；MIT；2026-12-03 推送；ReelStyles 2026-12-02 榜单引入）；deenukhan/animation-styles 334★ 39 种动画风格菜单（同一段 5 秒故事 39 种画风对照 + 一句话换风格，Remotion 代码画；SKILL.md 14.0KB 已核验；MIT；2026-11-10 推送；ReelStyles 引入）；Melvynx/video-agent-skills 257★ 实拍口播全链路（15 skills：studio-setup → short-editing 本地渲染 → 翻译 → 对标爆款 → 点头后才发；short-editing 15.7KB、youtube-editing 14.7KB、steal 12.3KB 已核验；MIT；2026-12-03 推送；ReelStyles 引入）；iart-ai/kinetic-typography-skills 47★ 动态字体（歌词/字幕/标题卡，按行/词/字拆分 + 4 种揭示手法；SKILL.md 7.8KB 已核验；MIT；2026-11-11 推送；ReelStyles 引入，skills.sh 7,082 安装）），共 247 个 skills；星数刷新 150 项（177 处来源行，约一日涨幅）：hallmark 66285→66922（+637，仍是全库单日最陡）、lemo-opuscar 24998→25518（+520）、autoclip 21645→22111（+466）、hyperframes 95431→95889（+458）、last30days 80292→80720（+428）、unslop 25826→26217（+391）、humanizer 76757→77105（+348）、anthropics 204084→204428（+344）、instagram-agent 11807→12104（+297）、ffmpeg-skill 14042→14298（+256）、video-shotcraft 24661→24893（+232）、unslop-anything 2672→2898（+226）、OpenMontage 85380→85576（+196）、ppt-master 82230→82416（+186）、claude-seo 34526→34700（+174）；4 回落（各 −1：AI-Animation-Skill 639→638、qiaomu-seo 484→483、x-skills 205→204、jezweb/claude-skills 1136→1135）；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill/youtube-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向、day-trader-skill 日内交易决策类不收淘汰先例延续；sergebulaev/linkedin-skills 6391★ LinkedIn 场景淘汰先例延续）；Ryze-AI-Adgent 两仓记观察延续（open-seo-mcp-claude-skills 11300★ 须接 Ryze AI MCP 厂商账号、与 claude-seo 重叠；marketing-engineering-skills 8940★ 无 LICENSE、须接 Ryze 广告 MCP、与 marketingskills 整库重叠不收）；补充关键词：`video editing skill`：Jaycheng1103 648★ 与库内 video-use 重叠不另立、maxazure/mattypark/heditor/eva-video-style/nopefallacy 库内已有、znyupup 192★ 与 maxazure 重叠记观察、favstash 133★ 自动发布+商业服务依赖淘汰先例；`ai video skill`：video-shotcraft 库内已有、awesome-seedance 纯目录、topo-ai/vargHQ 库内已有、其余全 <20★；`short drama skill`：awesome-short-drama-skills 3113★ 纯目录先例、xixihhhh/YvonneMovingon/muxia0396 库内已有；`seedance skill`：robonuggets/alchaincyf/LeoYeAI 库内已有；`motion graphics skill`：Barty-Bart/mattypark/Mort1d 库内已有、charlie947 912★ 与 v4.8 三条重叠记观察、Liamrjohnston 196★ Remotion 路由重叠记观察、imMamdouhaboammar 81★ 记观察；`xiaohongshu skill`：white0dew 3650★/autoclaw-cc 2082★ 自动发布类封号风险先例延续、vivy-yi/kiki/Irixil 库内已有、freestylefly 98★ 付费 API 包装先例延续；`wechat article skill`：aiworkskills 789★ 与库内 wewrite 同属全流程大包不堆记观察、BND-1 318★ 无 LICENSE 且重叠不收、MaydayV 36★ 记观察延续；`douyin skill`：zJay26 61★ 封号风险先例不收、其余全 <20★；`copywriting skill`：feichanggege/mikiarlo3/kangarooking/robpalmer99 库内已有、coleschaffer 34★ 记观察；ReelStyles 2026-12-02 榜单其余核查：cth9191/animate 库内已有（v4.5）、vincentsch/explainroo 与 iart-ai/explainer-video-skills 库内已有、feitangyuan/onetake 4836★ LICENSE 实测仍为 PolyForm 非商用、仅限非商用，搞钱人群用不上，淘汰先例延续、Zekennn/tween 0★ 未达硬线、EveryInc/product-launch-video 91★ 2026-04-20 后未更新且与库内 hyperframes 产品发布视频重叠不收、STARDUSTLC666/dsh-remotion 46★ DeepSeek Harness 视频工作台、内嵌 Remotion 官方 skills，工具非 skill 形态不收记观察、holygeek00/humanizer-zh-cn 11★ 未达硬线且与库内 op7418/Humanizer-zh 同名分叉不堆、reelstyles 付费风格库免费版自营推广不收、creatoros Motion Style Atlas 为提示词画廊非 skill 不收；skills.sh All Time 仍老面孔（find-skills 4.7M、agent-browser 1.9M、hyperframes 簇库内已有；flowkit reddit-automation 1.7M 对 31★、runcomfy video-edit 456.5K 对 61★、gencraft ai-music 854.1K 对 3★、uizze ios-design 421.8K 对 85★，防刷量均不收；impeccable 设计向、rigorpilot 研究向、lark/azure/prisma/supabase 办公/开发向，章节不合）；Trending（本周）无库外新面孔（beltsh/superpowers 29.1K 对 GitHub 7★、gencraft 15.7K 对 3★，刷量嫌疑；designed-by-ai 50★ 设计向、uxpilot-ai 210★ UI 设计向、greensock/gsap-skills 19545★ 网页动效库开发向，均章节不合；anti-prose-slop/thinkui 无 GitHub 仓不收；iannuttall/seo 与 claude-seo 重叠记观察；autonnel 8★ 未达线；antibrow/liarjs 反检测规避工具不收）；skillhub.cn 首页飙升榜首为编程专家.Skill 267.5 万，编程/育儿/经营分析向，无 GitHub 源码链接无法交叉验证，0 收录；X 侧：@Hjn8899 登录态只读浏览器任务被真人验证拦截（x.com/account/access，扫码验证），9 组关键词搜索未开始、0 帖带回，未反复重试；改以公开网页搜索补位——ReelStyles 2026-12-02「Best Claude Code video skills」12 款核验（本轮 4 条新收均出自该榜单）、thetoolnerd 12-03 实测文 9 款均已处理无新仓、掘金「qu-ai-wei + Humanizer 中英文双 Skill 实测」（两仓库内已有；LINUX DO 高赞精选入选佐证去 AI 味组合仍是中文社区首选）、awesome-claude-video-skills 实测表（explainroo 2 分钟出片最快等 16 款均已对账）；5 个 2026-11-22 起待 kk 确认候选仍未发布，仅刷新星数（nexu-io/openmotion 18762★ 2026-12-05 仍在推送；Ootto-AI/claude-content-skills 647★；whaleyxbt/claude-motion 1110★；Nyxera0x/cutaway 549★；iart-ai/motion-skills 2648★）；pihu26112005/claude-editing-skills 26★ 记观察延续（过 50★ 再收）；Viprasol-Tech/claude-video-editing-skills 记观察延续；热度洞察一句话：代码出片的竞争进入"工作台"阶段——本轮 4 条新收全是成套家伙（视频工作台、风格菜单、实拍全链路、动态字体），而去 AI 味与头部仍在加速——hallmark 一日 +637、lemo-opuscar +520、autoclip +466；本档为两日汇报日（12-03 v6.8 + 12-04 v6.9，见 final message）。
- 2026-12-03（20:43 档）：v6.8 追加 4 条（视频生产 4：alexgreensh/anidoodle 2656★ 手绘墨水风解说片（32 种风格代码逐帧画 + 配乐/旁白/字幕全套，确定性渲染；SKILL.md 14.0KB 已核验；Apache-2.0；2026-11-05 推送；thetoolnerd 2026-12-03 实测 9 款之首）；Moh4696/cinematic-skill 1332★ 电影感纪录片（一镜滑过证据板、落点卡在旁白词上，Skia/Python 纯代码；SKILL.md 9.6KB 已核验；MIT；2026-11-09 推送；thetoolnerd 2026-12-03 实测）；laolaoshiren/claude-code-skills-zh 932★ 中文 AI 视频流水线（ai-video-producer：调研→提案→脚本分镜→素材→剪辑→中文逐字字幕→多平台导出，八阶段门禁；SKILL.md 10.6KB 已核验；MIT；2026-12-01 推送）；vargHQ/skills 65★ UGC 广告流水线（83 个视频 skills：UGC 广告/电商视频/TikTok Shop/字幕剪辑，付费模型走 varg.ai 单一 key 可选、免费路径不用 key；3 个 SKILL.md 已核验；MIT；2026-11-18 推送）），共 243 个 skills；星数刷新 159 项（186 处来源行，约一日涨幅）：hallmark 65345→66285（+940，仍是全库单日最陡）、lemo-opuscar 24316→24998（+682）、last30days 79646→80292（+646）、hyperframes 94833→95431（+598）、autoclip 21048→21645（+597）、unslop 25333→25826（+493）、instagram-agent 11339→11807（+468）、humanizer 76326→76757（+431）、anthropics 203691→204084（+393）、video-shotcraft 24317→24661（+344）、ffmpeg-skill 13742→14042（+300）、unslop-anything 2416→2672（+256）、OpenMontage 85131→85380（+249）、claude-seo 34279→34526（+247）、marketing-skills 8579→8803（+224，irinabuht12-oss）；4 回落（各 −1：gnipbao/codex-whiteboard-video-skill 353→352、xianyu110/ecommerce-image-skills 213→212、adamlyttleapps/claude-skill-aso-appstore-screenshots 1857→1856、chujianyun/skills 764→763）；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill/youtube-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向、day-trader-skill 日内交易决策类不收淘汰先例延续；sergebulaev/linkedin-skills 6391★ LinkedIn 场景淘汰先例延续）；Ryze-AI-Adgent 两仓记观察延续（open-seo-mcp-claude-skills 11101★ 须接 Ryze AI MCP 厂商账号、与 claude-seo 重叠；marketing-engineering-skills 8804★ 无 LICENSE、须接 Ryze 广告 MCP、与 marketingskills 整库重叠不收）；补充关键词：`video editing skill`：Jaycheng1103 646★ 与库内 video-use 重叠不另立、maxazure/mattpocock/heditor/eva-video-style/nopefallacy 库内已有、znyupup 191★ 与 maxazure 重叠记观察、favstash 131★ 自动发布+商业服务依赖淘汰先例；`ai video skill`：video-shotcraft 库内已有、awesome-seedance 纯目录、topo-ai 库内已有、其余全 <20★；`short drama skill`：awesome-short-drama-skills 3098★ 纯目录先例、xixihhhh/YvonneMovingon/muxia0396 库内已有；`seedance skill`：robonuggets 113★ 无 LICENSE 不收、alchaincyf/LeoYeAI 库内已有；`copywriting skill`：feichanggege/mikiarlo3/kangarooking/robpalmer99 库内已有、coleschaffer 34★ 2026-04-13 后未更新记观察；`motion graphics skill`：Barty-Bart 1671★/mattypark 库内已有、charlie947 902★ 与 v4.8 三条重叠记观察、Liamrjohnston 194★ Remotion 路由重叠 + 2026-07-24 后未更新记观察、robonuggets 无 LICENSE 不收、Mort1d 87★ 记观察；`xiaohongshu skill`：white0dew 3650★/autoclaw-cc 2081★ 自动发布类封号风险先例延续、vivy-yi 库内已有、freestylefly 98★ 无 LICENSE + 2026-10-30 后未更新、DeliciousBuding 43★ 记观察；skills.sh All Time 仍老面孔（find-skills 4.7M、agent-browser 1.8M、hyperframes 簇库内已有；flowkit reddit-automation 1.7M 对 31★、runcomfy video-edit 456.1K 对 61★、gencraft ai-music 839.1K 对 3★、uizze ios-design 421.7K 对 85★，防刷量均不收；caveman 663.9K、rigorpilot、lark/azure/prisma/supabase/orca 均为开发/办公向、leonxlnx/emilkowalski/impeccable 设计向，章节不合）；Trending（本周）无库外新面孔（beltsh/gencraft/qu-skills/101-skills superpowers 各分叉、designed-by-ai、flowkit、microsoft/azure、mattpocock、lark、emilkowalski 均为已入库或淘汰先例；新面孔 cloudai-x/threejs-skills 4785★ MIT 为 13 个 three.js API 知识 skills、开发向章节不合；iannuttall/seo 与 claude-seo 重叠记观察；google/agents-cli 为待 kk 确认的 Gemini 清单成员、不喂入；autonnel 8–9★ 未达线；antibrow/liarjs 反检测规避工具不收）；skillhub.cn 飙升榜首仍为编程专家.Skill 267.5 万，编程向、无 GitHub 源码链接无法交叉验证，0 收录；X 侧：@Hjn8899 登录态只读浏览器任务被真人验证拦截（x.com/account/access，提示扫码验证），9 组关键词搜索未开始、0 帖带回，未反复重试；改以公开网页搜索补位——thetoolnerd 2026-12-03「9 款解说 skills 实测」（星数 12-03 核验：anidoodle/cinematic-skill 双双新收；其余 7 款库内已有——Anatomy/lemo-opuscar/huashu-art-motion/Anthropic 官方 algorithmic-art/HyperFrames/Remotion/claude-animation-skills；stick-scene 734★ MIT、SKILL.md 8.1KB 真实，但输出为网站交互挂件非视频，记观察）、sdk-kim-builds 韩文「5 款视频 skills 实测」（hyperframes/lemo-opuscar 库内已有；onetake PolyForm 非商用淘汰先例延续、gbro-collage-broll Codex 向 + 付费 Gemini key + 2026-07-15 后未更新记观察、ClaudeAnimationBase 无 SKILL.md 起始套件形态不收）、腾讯云「晚枫自动剪视频-Pro」（WorkBuddy 平台 skill、¥9 付费、无 GitHub 源码无法交叉验证不收，但商单 ¥2,700、2.45 万播放记需求信号：中文用户愿为"自动剪视频接单"付费）、小卡拉米「五个 AI 副业方向」（2026-06-23，通用工具清单、无新仓）；5 个 2026-11-22 起待 kk 确认候选仍未发布，仅刷新星数（nexu-io/openmotion 18599★ 2026-12-04 仍在推送；Ootto-AI/claude-content-skills 639★；whaleyxbt/claude-motion 1104★；Nyxera0x/cutaway 542★；iart-ai/motion-skills 2611★）；Viprasol-Tech/claude-video-editing-skills 52★ 记观察延续；热度洞察一句话：代码出片进入"实测分胜负"阶段——thetoolnerd 12-03 逐款实测 9 个解说 skills（anidoodle/cinematic-skill 双双新收）、中文侧"一句话出片 + 接单"的需求从 WorkBuddy ¥9 付费 skill 与晚枫 ¥2,700 商单得到验证，而头部仍在加速——hallmark 一日 +940、lemo-opuscar +682、last30days +646；11-22 暂缓的 5 个候选仍在等 kk 确认；本档为两日周期第 1 天，非汇报日（12-03 + 12-04 两日汇总待 12-04 档）。
- 2026-12-02（20:43 档）：v6.7 追加 3 条（视频生产 3：WhiteTowerAI/cut-as-code 48★ 代码级剪辑（先审片再渲染：/video-understand 前置统一转录与时间线→/video-cut 出首剪→B-roll/字幕/内容卡/调色逐项加→Editor Hub 审片点头再渲染→/video-to-shorts 切 9:16，全程本地；10 个 SKILL.md 已核验，video-cut 14.6KB、video-add-captions 31.3KB；MIT；2026-11-05 推送；GitHub `video editing skill` 关键词核验）；Mohcen56/ytb-research-skills 136★ 爆款拆解研究员（丢视频/频道/播放列表链接→ideas 表 + 跑赢分→逐帧拆解钩子结构→hook-machine 建钩子评分表→按本人语气写脚本，配 yt.py/reel_fetch.py 等 4 个工具；11 个 SKILL.md 已核验，偏薄 2.3–3.2KB、配工具链；MIT；2026-11-18 推送；X @cy666cy666 2026-12-02 推荐，浏览器任务核验，帖内卡片 134★ 与 API 136★ 基本一致，以 API 为准）；vibe-motion/skills 2327★ 动效配方包（17 个 skills：日式透视错觉/鱼眼屏摄/程序化游鱼/logo 转 SVG 动效/品牌发布片等，交互式安装；SKILL.md 已核验；⚠️ 暂无 LICENSE；2026-11-11 推送；X @KinGao476942 2026-12-02 推荐“约 2.3k star”，帖称 owner unjambbed 经 API 核验不存在，实仓为 vibe-motion/skills，星数 2327 与帖称一致；@SheeranWong 同日 16 仓清单亦含此仓）），共 239 个 skills；星数刷新 152 项（179 处来源行，24 小时涨幅）：hallmark 64423→65345（+922，仍是全库单日最陡）、autoclip 20275→21048（+773）、hyperframes 94188→94833（+645）、last30days 79002→79646（+644）、lemo-opuscar 23724→24316（+592）、unslop-anything 1922→2416（+494，v6.5 新收继续爬）、unslop 24873→25333（+460）、anthropics 203292→203691（+399）、humanizer 75941→76326（+385）、ffmpeg-skill 13416→13742（+326）、instagram-agent 11038→11339（+301）、claude-seo 33998→34279（+281）、ppt-master 81760→82028（+268）、video-shotcraft 24065→24317（+252）、demolab 4023→4244（+221）、marketingskills 63830→64038（+208）、OpenMontage 84927→85131（+204）、MoneyPrinterTurbo 147130→147304（+174）、anatomy 30062→30226（+164）、claude-animation-skills 1632→1788（+156）、youtube-agent 8382→8517（+135）、stickman-video-director 9501→9636（+135）、founder-skill 5656→5785（+129）、claude-video 22392→22519（+127）、openaeo 648→764（+116，v6.6 新收继续爬）、mromidev 5874→5986（+112）、openfilm 10077→10186（+109）、nuwa-skill 39502→39610（+108）、social-media-research-skills 8531→8638（+107）；其余 123 项小幅上涨；1 回落（hbg-classical-poem-silk-video 393→392，−1）；v6.6 新收 24 小时涨幅：film-director 144→145（+1）、reelbench 1269→1270（+1）、openaeo 648→764（+116）；去重/淘汰/记信号：GitHub `claude skills` 前 30 全已入库或淘汰（前 15：ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill/youtube-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向、day-trader-skill 日内交易决策类不收淘汰先例延续；sergebulaev/linkedin-skills 6370★ LinkedIn 场景淘汰先例延续；第 16–30 位：founder-skill/mromidev 库内已有仅刷新；其余不收：linkedin-agent-skill 4190★ LinkedIn 场景、aldegad/sprite-gen 4439★ 游戏精灵图向、davepoon/buildwithclaude 3822★ 纯目录、aiwithremy/claude-skills-llm-council 3368★ 决策咨询向、elementalsouls/Claude-OSINT 3225★ 安全向、jherrodthomas/automotive-skills-suite 2870★ 汽车向、Motionsites-AI/claude-skill 2809★ 落地页设计向、Jakeschincariol/trader-skill 2277★ 交易决策类、mrgoonie/claudekit-skills 2246★ 无 LICENSE 且 2026-04-03 后未更新、Gabberflast/academic-pptx-skill 1768★ 学术 PPT 场景不合、mohitagw15856/pm-claude-skills 1635★ 产品管理开发向；新增 Ryze-AI-Adgent/open-seo-mcp-claude-skills 10807★ SEO 审计等 8 个 SKILL.md 真实、MIT，但须接 Ryze AI MCP 厂商账号取实时数据，与库内 claude-seo 重叠，记观察；Ryze-AI-Adgent/marketing-engineering-skills 8579★ 49 个营销 skills、无 LICENSE、须接 Ryze 广告 MCP，与 marketingskills 整库重叠不收）；补充关键词：`video editing skill`：Viprasol-Tech/claude-video-editing-skills 50★ 95 个 SKILL.md 真实、MIT，刚越 50★ 线且与本轮 cut-as-code 同角度，记观察；RoverEva/eva-video-style 库内已有；Jaycheng1103 644★ 与库内 video-use 重叠不另立（2026-12-02 新推送，但重叠判断未变，先例延续）、znyupup 191★ 与 maxazure 重叠记观察、alisadiq-ai/favstash 125★ 自动发布+商业服务依赖淘汰先例、6missedcalls 58★ 与 ffmpeg-skill/maxazure 重叠先例延续、nopefallacy 77★ 与 cut-as-code video-to-shorts 重叠记观察、darrenli6/JJKoubo 42★ 口播剪辑与 cut-as-code 重叠 + 2026-08-20 后未更新记观察；`motion graphics skill`：Barty-Bart 1650★/Mort1d 86★/mattypark 189★ 库内已有仅刷新、charlie947 890★ 与 v4.8 三条重叠记观察、Liamrjohnston 194★ Remotion 路由重叠 + 2026-07-24 后未更新记观察、robonuggets/seedance-skill 113★ 无 LICENSE 不收、imMamdouhaboammar 79★ 记观察；`copywriting skill`：feichanggege/mikiarlo3/kangarooking/robpalmer99 库内已有、coleschaffer 34★ 2026-04-13 后未更新记观察；`short drama skill`：awesome-short-drama-skills 3069★ 纯目录先例、xixihhhh/YvonneMovingon/muxia0396 库内已有；`seedance skill`：robonuggets 无 LICENSE 不收、alchaincyf/LeoYeAI 库内已有；`xiaohongshu skill`：white0dew 3649★/autoclaw-cc 2079★ 自动发布类封号风险先例延续、vivy-yi/kiki 库内已有、freestylefly 98★ 无 LICENSE + 2026-10-30 后未更新、DeliciousBuding 43★ 记观察；X 侧新核验不收/记信号：@KinGao476942/@SheeranWong/@ShuaiMilo 清单中 unjambbed/* 5 仓 + fable-studio/fable + bodaay/frame-1 + bodaay/motionclip + huaizhicong/claude-code-video-skills + huaizhicong/nuwa-skills 共 10 个 owner/repo 经 GitHub API 核验均为 404（仓库不存在或不可见），帖称星数（1.7k/2.3k/1.2k/100/8.3k/1.2k/700）无法核验不收（gh search 复核亦无 unjambbed/huaizhicong 公开仓）；其中 vibe-motion/skills 实仓为 vibe-motion/skills（2327★，17 个 SKILL.md）即本轮收录；volcengine/seedance 为模型官方仓非 skill、remotion-dev/remotion 库内已有、microsoft/frontendai·fluentui·vibevoice·copilot-agent + facebook/react + shadcn-ui/ui 均为开发向不收；mocasus/unprompted 528★ MIT（7 个 SKILL.md，网页设计审查 + 去 AI 味，帖称 527★、卡片 460★，以 API 528★ 为准）设计向章节不合，记观察；NVIDIA/skills 官方目录（507 skills，帖称 4284★）开发/基础设施向不收，记生态信号；forguse/ref-to-pptx-skill 515★ 与 ppt-master 同角度不堆，观察先例延续；ycsj131419-netizen/city-tourism-film 19★ 未达 20★ 硬线记观察；flowkit-labs/skills 51★ reddit-automation 记观察（Reddit 非中文搞钱主战场，合规写法为差异化点）；YusukeKimata-Moo/fiji-skill 科研向、arpitg1304/robotics-agent-skills 机器人向章节不合；@swordBluesy 无脸轮播图 Skill 走 Skool 社群、无 GitHub 仓无法核验，记需求信号；@Mileson07 卖 Skill 五步法（9.9 元起、SkillPay 上架、一周卖近 1000 份为作者自称）与 @IntimacyLabX“Skill 是工具、变现靠交付”（高溢价场景 + 一个方向做 10 单以上）记变现方法信号；@ShuaiMilo 中文 Skill 盘点 8 项：baoyu 系库内已有、nuwa-skills/claude-code-video-skills 无法核验（见上）、claude-code-prompt 为提示词仓非 skill、claude-uxkit 设计向、skillbox MCP 市场、claude-code-templates 开发向、concat 桌面应用，均不收；@18888puys 自媒体 Skill 清单链接多处截断无法核验，记信号；@ehtishamdesigns YouTube 包装 skill 尚未发布，记信号；@wuan2026 去 AI 味清单只给名称无 owner/repo 无法核验，记需求信号；@AfengWeb3 可变现项目观察：last30days 79002→79646、ffmpeg-skill 13416→13742 库内已有仅刷新，t3code/claude-mem/openvino 开发向；manju-laoli-skill 3536→3571（+35，X @yiyirats 2026-12-02 推荐帖称 3.6K，与 API 基本一致）；5 个 2026-11-22 起待 kk 确认候选仍未发布（nexu-io/openmotion 18177→18389 +212；Ootto-AI/claude-content-skills 628→634；whaleyxbt/claude-motion 1095→1101；Nyxera0x/cutaway 531→537；iart-ai/motion-skills 2509→2557 +48）；skills.sh All Time/Trending（本周）无库外新面孔（find-skills 4.6M、agent-browser vercel-labs 1.8M、hyperframes 簇库内已有；gencraft 簇 0–3★、flowkit reddit-automation 1.6M install 对 51★ 防刷量；beltsh/superpowers 又一分叉；proseify anti-prose-slop 4.5K 仍 0★ 记信号；autonnel 落地页/漏斗簇 GitHub 9★ 未达线；antibrow/liarjs 反检测规避工具不收；iannuttall/seo 与 claude-seo 重叠记观察；cloudai-x/threejs-skills 3D 开发向；greensock/gsap-skills 动效库开发向）；skillhub.cn 飙升榜首仍编程专家 267.5 万，无 GitHub 源码链接无法交叉验证，0 收录；X 侧：@Hjn8899 登录态只读浏览器任务，9 组关键词 × Latest + 4 位账号抽查，登录态正常、未遇拦截/真人验证；28 帖命中（变现/获客 5、视频制作 6、文案钩子/去 AI 味 6、小红书/自媒体/技能搭建 4、其他 7），其中 2 条经三维核验新收（ytb-research-skills、vibe-motion/skills），另 1 条 GitHub 侧新收（cut-as-code）；覆盖 2026-12-01 约 10:45 至 2026-12-02 约 20:43（北京时间）；未查完：每组只翻 Latest 首屏、视频口播未转录、6 篇 Article 未全文读、@lufei1997hb 时间线只翻到约 5 小时前、@王小野帖内链接多处截断；热度洞察一句话：中文搞钱人群的 skills 讨论正在从“装什么”转向“怎么卖、卖给谁”——SkillPay 9.9 元微交易与“变现靠交付”一日多帖，而新供给端长出代码级剪辑审片流（cut-as-code）与爆款拆解研究员（ytb-research-skills），头部仍在加速——hallmark 一日 +922、autoclip +773、hyperframes +645；11-22 暂缓的 5 个候选仍在等 kk 确认；本档为两日汇报日（12-01 v6.6 + 12-02 v6.7，见 final message）。
- 2026-12-01（20:43 档）：v6.6 追加 3 条（视频生产 2：memoryoffish/film-director-skill-plugin 144★ 导演合订版（分镜/定妆/关键帧/生成检查/剪辑全流程 + Blender 白模预演 + Freesound 音效分层，做法与模型无关；SKILL.md 已核验；Apache-2.0；2026-11-22 建仓、11-24 推送；X @fngly343149 2026-12-02 推荐，浏览器任务核验原文“教 Claude 拿这份 skill 当导演”）；eternityspring/reelbench-skills 1269★ 拉片工具箱（video-shots 逐镜头拆表 + 15 道质量门 + 单页交互报告，零 API key；SKILL.md 已核验；Apache-2.0；2026-11-09 推送）；营销增长 1：wespreadjam/openaeo 648★ AEO 审计（摸清买家问法、实测五家 AI 引擎提到/引用/推荐、排出修补清单；SKILL.md 已核验；MIT；2026-11-29 建仓、12-01 推送；X @shaojiu1212 2026-12-02 推荐“OpenAEO 必装”+ @lufei1997hb 2026-12-01 独立推荐，浏览器任务核验；帖称 611 星，API 实测 648★）），共 236 个 skills；星数刷新 153 项（180 处来源行，半日涨幅）：autoclip 19514→20275（+761，仍是全库单日最陡）、hallmark 63685→64423（+738）、hyperframes 93456→94188（+732）、last30days 78286→79002（+716）、unslop-anything 1371→1922（+551，v6.5 新收继续爬）、unslop 24336→24873（+537）、humanizer 75482→75941（+459）、lemo-opuscar 23283→23724（+441）、anthropics 202855→203292（+437）、claude-seo 33642→33998（+356）、ffmpeg-skill 13066→13416（+350）、instagram-agent 10726→11038（+312）、OpenMontage 84636→84927（+291）、ppt-master 81470→81760（+290）、demolab 3740→4023（+283，v6.4 新收继续爬）；1 回落（notebooklm-skill 508→507，−1）；v6.5 新收半日涨幅：teardown 4510→4556（+46）、greeting-card 83→98（+15）；去重/淘汰/记信号：GitHub `claude skills` 前 30 全已入库或淘汰（前 15 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向、day-trader-skill 日内交易决策类不收淘汰先例延续；sergebulaev/linkedin-skills 6341★ LinkedIn 场景淘汰先例延续；第 16–30 位：founder-skill/mromidev 库内已有仅刷新；其余不收：linkedin-agent-skill 4152★ LinkedIn 场景、aldegad/sprite-gen 4421★ 游戏精灵图向、davepoon/buildwithclaude 3816★ 纯目录、aiwithremy/claude-skills-llm-council 3357★ 决策咨询向、elementalsouls/Claude-OSINT 3217★ 安全向、jherrodthomas/automotive-skills-suite 2868★ 汽车向、Motionsites-AI/claude-skill 2776★ 落地页设计向、mrgoonie/claudekit-skills 2247★ 无 LICENSE 且 2026-04-03 后未更新、Jakeschincariol/trader-skill 2250★ 交易决策类、Gabberflast/academic-pptx-skill 1754★ 学术 PPT 场景不合、mohitagw15856/pm-claude-skills 1628★ 产品管理开发向、huangserva/skill-prompt-generator 1538★ 无 LICENSE 记观察）；补充关键词：`video editing skill`：Jaycheng1103 644★ 与库内 video-use 重叠不另立（2026-11-24 新推送，但重叠判断未变，先例延续）、znyupup 189★ 与 maxazure 重叠记观察、alisadiq-ai/favstash 123★ 自动发布+商业服务依赖淘汰先例；`motion graphics skill`：charlie947 882★ 与 v4.8 三条重叠记观察、Liamrjohnston 191★ Remotion 路由重叠 + 2026-07-24 后未更新记观察、robonuggets/seedance-skill 113★ 无 LICENSE 不收、imMamdouhaboammar 78★ 记观察；`copywriting skill`：feichanggege/mikiarlo3/kangarooking/robpalmer99 库内已有、coleschaffer 33★ 2026-04-13 后未更新记观察；`short drama skill`：awesome-short-drama-skills 3044★ 纯目录先例、xixihhhh/YvonneMovingon/muxia0396 库内已有；`seedance skill`：robonuggets 无 LICENSE 不收、alchaincyf/LeoYeAI 库内已有；`xiaohongshu skill`：white0dew 3647★/autoclaw-cc 2076★ 自动发布类封号风险先例延续、vivy-yi/kiki 库内已有、freestylefly 98★ 无 LICENSE + 2026-01-26 后未更新、DeliciousBuding 43★ 记观察；X 侧新核验不收/暂缓：PenglongHuang/chinese-novelist-skill 5919★ 已在库内（v5.9，营销增长），X @haoge6699 2026-12-01 推荐 5.9K Star 与 API 一致（另一作者 @ggboy16888 称 3.4K Star 为旧值），仅刷新；xpzouying/xiaohongshu-mcp 17420★ 自动发布/互动封号风险先例不收（v3.5 已点名此类；X @ZhuYiheng36033 2026-12-01 推荐，浏览器任务核验，2163 查看，记需求信号）；Jamailar/Beav 2600★ 桌面 App（免费下载，macOS/Windows/Linux）非 skill 形态、内置 skill 为 RedClaw 运行时内部调用，不收；ArcReel 6972★ 自部署视频工作台 App + 57 skills 多为通用分叉，不收；WoYun520/codefilm-studio 35★ 当日新仓 + 无 LICENSE，记观察（33 套纯代码商业片风格包，SKILL.md 已核验真实）；pihu26112005/claude-editing-skills 22★ 质量已核验（80 个 SKILL.md，中位 10.5KB）但热度太薄，记观察（过 50★ 再收）；LemonFace0309/charles-skills 371★ 设计向大包（21 skills，设计占大头）不收；RefoundAI/lenny-skills 1555★ 产品管理向 + 2026-07-16 后未更新，不收；jasonbitsmith/muse-skills 988★ 0 个 SKILL.md + 无 LICENSE，不收；forguse/ref-to-pptx-skill 516★ 与 ppt-master/guizang-ppt-skill 同角度不堆，记观察；jasonc00person/claude-copy-style 110★ 免费 sample 版（不剪自己的素材、不存预设）+ 无 LICENSE，记观察；scrolltide/ai-studio-skill 420★ 实为滚动网站搭建 skill（X 帖“AI Studio 提示词生成”说法与内容不符），设计/开发向不收；KobinFlow 叙事框架 skill（@tuanle 框架，25 套结构借壳）仓库地址在评论区、GitHub 查无同名用户，无法验证，记未核实线索；aehyok/Skills 5★、marswaveai/listenhub-audio-drama 5★ 未达 20★ 硬线；op7418/guizang-audio-drama-skill 37★ 音频漫剧无章节可归，记信号；vercel-labs/agent-browser 54995★ 开发向（浏览器自动化 CLI）不收；UnderleveledBuilder/awesome-short-drama-skills 3044★ 纯目录先例（附带的 short-drama-skill-finder 为元技能，底层 skill 库内多半已有）；SkillPay 变现讨论升温（@cryptojinzhi/@tassels__/@950907luyang/@gelen5_young/@Mileson07 等一日 9 帖：9.9 元微交易、SkillPay 协议 + 即刻收协议、卖 Skill 后转 Web 产品 6 天 5000 多元收入；反例 @Ricvantis 挂闲鱼一单没接到），记生态信号；TrojanPony 安全提醒（截至 11 月 26 日已发现 487 个恶意公开仓库）记生态信号；@Pluvio9yte 抖音评论区抓取 skill 1700 多人收藏、问能否抓小红书，作者称小红书风控不敢，记需求信号；5 个 2026-11-22 起待 kk 确认候选仍未发布（nexu-io/openmotion 17895→18177 +282；Ootto-AI/claude-content-skills 622→628；whaleyxbt/claude-motion 1087→1095；Nyxera0x/cutaway 529→531；iart-ai/motion-skills 2466→2509 +43，仅刷新星数）；skills.sh All Time/Trending 24h 无库外新面孔（find-skills 4.6M、agent-browser vercel-labs 1.8M、hyperframes 簇库内已有；gencraft 簇 0–3★、flowkit reddit-automation 31★ 防刷量；beltsh/superpowers 又一分叉；proseify anti-prose-slop 4.4K 仍 0★ 记信号；autonnel 8–9★ 未达线；antibrow/liarjs 反检测规避工具不收；iannuttall/seo 与 claude-seo 重叠记观察；wind-alice/alicemarket 交易类；caveman 开发向）；skillhub.cn 飙升榜首仍编程专家 267.5 万，无 GitHub 源码链接无法交叉验证，0 收录；X 侧：@Hjn8899 登录态只读浏览器任务，9 组关键词 × Latest + 4 位账号抽查，登录态正常、未遇拦截 / 真人验证；约 60 帖命中，其中 3 条经三维核验新收（见上）；6 条重点帖逐条定位原文 + status URL + 精确北京时间核验；核验纠正：首轮报告时间均为推算约数，5 条精确时间相差 10–54 分钟（eternityspring 帖实际为 2026-12-01 23:06 非 12-02 00:00；fngly343149 07:15 非 08:00），已按详情页精确时间引用；lufei1997hb 与 shaojiu1212 的 OpenAEO 帖是同一主题、不同正文，不可互为备用引用；eternityspring 帖称 7k★ 指作者早期项目（shuohao-skills，库内已有），非 reelbench-skills，以 API 1269★ 为准；fxtwitter 用户端点查无 @fngly343149（404），系 fxtwitter 数据缺口，X 上账号与帖子经浏览器任务核验真实存在；覆盖 2026-12-01 约 10:45 至 2026-12-02 约 10:45（北京时间）；热度洞察一句话：中文搞钱人群的 skills 讨论正在从“装什么”转向“怎么卖、卖给谁”——SkillPay 9.9 元微交易一日 9 帖、OpenAEO 一日两荐（AI 搜不到你就等于不存在），而新供给端长出导演方法论（film-director 白模 + 声音分层）与拉片验收工具（reelbench 15 道质量门），头部仍在加速——autoclip 一日 +761、hallmark +738、hyperframes +732；11-22 暂缓的 5 个候选仍在等 kk 确认；本档非两日汇报日（12-01/12-02 周期第 1 天，汇总汇报待 12-02 档）。
- 2026-11-30（20:43 档）：v6.5 追加 3 条（视频生产 1：elvarofficial/teardown 4510★ 机器拆解 3D 模拟器（V8 发动机 / 塞斯纳起落架 / 风行兽三台完整示例，交互单页 HTML + 60fps 录制 + 程序化配乐 -14 LUFS；SKILL.md 已核验；MIT；2026-10-30 建仓、11-25 推送；X @shaojiu1212 2026-11-30 推荐，fxtwitter API 核验）；去 AI 味 1：erkamyaman/unslop-anything 1371★ App/网站去 AI 味（review/treat/style/scan/chart/follow-up 六命令 + 检测器，移动端与网站双路线；SKILL.md 已核验；MIT；2026-11-09 建仓、11-30 推送；X @Joeynqsc 2026-11-30 推荐，fxtwitter API 核验）；营销增长 1：annnguyentt/interactive-greeting-card-skill 83★ 3D 互动贺卡接单（烫金翻页 + 飘雪，成品 1 个离线 HTML，9.9–69.9 四档测试价；SKILL.md 已核验；MIT；2026-11-17 建仓、11-17 推送；X @宋长贵 2026-11-30 推荐 33,578 查看 / 215 收藏 + X @A7 实测长文，Article 全文经 fxtwitter API 核验）），共 233 个 skills；星数刷新 156 项（185 处来源行，半日涨幅）：autoclip 18742→19514（+772，仍是全库单日最陡）、unslop 23610→24336（+726）、last30days 77562→78286（+724）、hyperframes 92785→93456（+671）、hallmark 63032→63685（+653）、demolab 3125→3740（+615，v6.4 新收半日再涨）、anthropics 202382→202855（+473）、humanizer 75038→75482（+444）、lemo-opuscar 22879→23283（+404）、ffmpeg-skill 12697→13066（+369）、OpenMontage 84315→84636（+321）、MoneyPrinterTurbo 146598→146919（+321）、claude-seo 33336→33642（+306）、instagram-agent 10428→10726（+298）、video-shotcraft 23566→23847（+281）；4 回落各 −1（ai-copywriter、x-research-skill、ponyo-cover-anchor-system、kill-ai-slop）；v6.3 新收半日涨幅：video-explainer 699→717（+18）、content-ideas 251→264（+13）；v6.4 新收半日涨幅：zmcutskill 66→84（+18）、kid-papercraft 280→282（+2）；去重/淘汰/记信号：GitHub `claude skills` 前 30 全已入库或淘汰（前 15 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向、day-trader-skill 日内交易决策类不收淘汰先例延续；sergebulaev/linkedin-skills 6313★ LinkedIn 场景淘汰先例延续；第 16–30 位：founder-skill/mromidev 库内已有仅刷新；其余不收：linkedin-agent-skill 4127★ LinkedIn 场景、aldegad/sprite-gen 4406★ 游戏精灵图向、davepoon/buildwithclaude 3814★ 纯目录、aiwithremy/claude-skills-llm-council 3347★ 决策咨询向、elementalsouls/Claude-OSINT 3204★ 安全向、jherrodthomas/automotive-skills-suite 2868★ 汽车向、Motionsites-AI/claude-skill 2754★ 落地页设计向、mrgoonie/claudekit-skills 2247★ 无 LICENSE 且 2026-04-03 后未更新、Jakeschincariol/trader-skill 2232★ 交易决策类、Gabberflast/academic-pptx-skill 1744★ 学术 PPT 场景不合、mohitagw15856/pm-claude-skills 1625★ 产品管理开发向、huangserva/skill-prompt-generator 1539★ 无 LICENSE 记观察）；X 侧新核验不收：LottieFiles/motion-design-skill 3987★ UI 向淘汰先例延续（11-24 已评估）；annnguyentt/anatomy-reveal-skill 181★ 与库内 anatomy 同角度 + 2026-10-15 后零推送，记观察；freedom13728/birthday-gift 52★ 火漆刮刮乐贺卡（MIT，但无 SKILL.md 且 2026-03-31 后未更新，不收）；tjxj/z-skills 686★ 无 LICENSE 整库大包 + 视频下载涉平台 ToS，记观察；trailofbits skills 安全审计向淘汰先例；addyosmani/agent-skills 121386★ dev 向淘汰先例；cathrynlavery/diagram-design 设计向淘汰先例；Imbad0202/academic-research-skills 学术向淘汰先例；leanrea 逆向 / 安全向；Meshy AI Agent Skill 3D 打印向 + 需付费额度记观察；comsol-skills 科研仿真向；phuryn/product-engineering 开发向；nextlevelbuilder/ui-ux-pro-max-skill 设计向淘汰先例；juliusbrussee/caveman 124016★ 开发向（token 节省编码代理）记观察；Berth macOS 虚拟机商业产品非 skill，记信号（装第三方 Skill 前安全隔离测试的需求存在）；白泽BAIZE 口播自动剪辑工作流方法帖无新仓库（核心工具库内已有）记需求信号；Pei 5 行精修 / likspace 3 条约束去 AI 味方法帖无仓库记需求信号；footman 小红书 100 个 Skill 目录首屏无法确认清单记信号；极简 13 种悬念钩子链接截断无法验证记信号；松声慢语 Muse 视频 Skill 用途对照表记信号；阿川防封教程 Skill 在 B 站评论区无仓库链接、涉账号防封灰色操作不收；Uber Agent Skills / Anthropic BigQuery skill 企业内部无仓库记生态信号；dsh-claude-design 设计向；Kubai Icons 图标库非 skill；skills.sh All Time/Trending 24h 无库外新面孔（hyperframes/mattpocock/remotion 簇库内已有；gencraft-labs 簇 0–3★ 防刷量；flowkit reddit-automation 31★ Reddit 非中文搞钱主战场；proseify anti-prose-slop 仍 0★ 记信号；leonxlnx/taste-skill 设计向；uxpilot-ai/frontend-design-skill 设计向；autonnel 8–9★ 未达硬线；antibrow/liarjs 反检测规避工具不收；iannuttall/seo 与库内 claude-seo 重叠记观察）；skillhub.cn 首页飙升榜首编程专家 267.5 万，另见小红书数据助手 16.6 万（无 GitHub 源码链接无法交叉验证，0 收录，记需求信号：小红书数据采集）；X 侧：@Hjn8899 登录态只读浏览器任务，9 组关键词 × Latest + 3 位账号抽查，登录态正常、未遇拦截 / 真人验证；约 60 帖命中，其中 3 条经三维核验新收（见上）；帖子正文经 fxtwitter API 逐条直读核验（宋长贵 / A7 Article 全文、Joeynqsc、shaojiu1212、沧瑶 SkillPay）；核验纠正：首轮浏览器任务误报两账号（@JoeyAI777 实为 @Joeynqsc、@shaojiuAI 实为 @shaojiu1212），已按 fxtwitter API 直读纠正；SkillPay 费率说法纠正：沧瑶原帖全文 247 字只写“选择买断制或者订阅制，设置价格”，“标价上限 50 元、通道费 1%、年底前平台不收服务费”未见于原帖，系 Jonas 转述卡兹克长文的二手说法，未核验，不写入条目；首轮报告称 teardown 基于 claude-motion，复核正文要点未见此句，不写入条目；覆盖 2026-11-30 约 10:45 至 2026-12-01 约 10:45（北京时间）；11-22 暂缓 5 候选仍待 kk 确认、未发布（nexu-io/openmotion 17600→17895 +295；Ootto-AI/claude-content-skills 616→622；whaleyxbt/claude-motion 1082→1087；Nyxera0x/cutaway 519→529；iart-ai/motion-skills 2406→2466 +60）；热度洞察一句话：中文搞钱人群的 skills 讨论正在从“装什么”转向“怎么卖”——沧瑶 SkillPay 卖 Skill 9 步流程 1.4 万查看、宋长贵 3D 贺卡 3.3 万查看，变现路径本身成了热帖，而新供给端去 AI 味长出 App/网站纵深（unslop-anything 3 周 600+→1371★）、视频生产长出可交互 3D 拆解（teardown 4510★）；头部仍在加速——autoclip 一日 +772、unslop +726、last30days +724、hyperframes +671；11-22 暂缓的 5 个候选仍在等 kk 确认；本档为两日汇报日（11-29 v6.4 + 11-30 v6.5，见 final message）。
- 2026-11-29（20:43 档）：v6.4 追加 3 条（视频生产 2：zmskill/zmcutskill 66★ AI 宣传片一句话出片（238 镜头零件 + 277 音效 + 质检回路，Remotion 代码渲染；自定义许可：可免费安装、自用出片赚钱、接客户单，不得转载/再分发/出售 Skill 文件本身；2026-11-14 建仓、11-30 推送；X @AmbitiousXU 2026-11-28 推荐，486 赞/22,141 查看/679 收藏，fxtwitter API 核验；原帖"百亿 Token"为作者自述未核验）；kaomei/kid-papercraft 280★ 萌宝纸艺生日祝福 30 秒折纸定格动画（5 大 IP 三段式 + Gemini Omni Flash 分镜提示词 + 中文配音脚本；SKILL.md 已核验；MIT；2026-08-17 建仓、11-29 推送；X @CrazyKaomei 2026-11-29 推荐，视频教程第二期，44 赞/3,978 查看，fxtwitter API 核验；⚠️ 卡通形象仅限家庭私人非商用祝福，商用接单须避开 IP 形象或获授权）；去 AI 味 1：google-gemini/demolab 3125★ Google 官方 2 件套（deep-research 查资料带出处 + gemini-frontend-design 网页去 AI 味；两个 SKILL.md 已核验；Apache-2.0；2026-10-20 建仓、11-30 推送；X @Mileson07 2026-11-30 推荐，长文 Article 全文经 fxtwitter API 核验；⚠️ 实验性质，README 声明不属于 Google 官方支持产品）），共 230 个 skills；星数刷新 150 项（177 处来源行，半日涨幅）：last30days 76907→77562（+655，仍是全库单日最陡）、hyperframes 92146→92785（+639）、autoclip 18179→18742（+563，v6.2 新收继续爬升）、hallmark 62561→63032（+471）、unslop 23161→23610（+449）、anthropics 201981→202382（+401）、lemo-opuscar 22483→22879（+396）、ffmpeg 12325→12697（+372）、humanizer 74678→75038（+360）、MoneyPrinterTurbo 146258→146598（+340）、instagram-agent 10159→10428（+269）、marketingskills 63196→63448（+252）、ppt-master 80988→81231（+243）、video-shotcraft 23333→23566（+233）、stickman-video-director 8923→9142（+219）；其余 132 项小幅上涨；3 回落（mediagen 34→33、WRITING.md 394→393、xiaohongshu-skills 573→571，各 −1/−2）；v6.3 新收半日涨幅：video-explainer 661→699（+38）、content-ideas 232→251（+19）；去重/淘汰/记信号：GitHub `claude skills` 前 30 库内已有 10 个仅刷新（ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill/youtube-agent-skill/founder-skill/mromidev）；其余不收：travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向、day-trader-skill 日内交易决策类不收淘汰先例延续、sergebulaev/linkedin-skills 6291★ LinkedIn 场景淘汰先例延续、linkedin-agent-skill 4096★ LinkedIn 场景、aldegad/sprite-gen 4383★ 游戏精灵图向、davepoon/buildwithclaude 3813★ 纯目录、aiwithremy/claude-skills-llm-council 3334★ 决策咨询向、elementalsouls/Claude-OSINT 3200★ 安全向、jherrodthomas/automotive-skills-suite 2868★ 汽车向、Motionsites-AI/claude-skill 2720★ 落地页设计向、mrgoonie/claudekit-skills 2248★ 无 LICENSE 且 2026-04-03 后未更新、Jakeschincariol/trader-skill 2207★ 交易决策类、Gabberflast/academic-pptx-skill 1736★ 学术 PPT 场景不合、mohitagw15856/pm-claude-skills 1618★ 产品管理开发向、huangserva/skill-prompt-generator 1538★ 无 LICENSE 记观察；X 侧新核验不收：tradermonty/claude-trading-skills 9080★ 交易决策类淘汰先例（X @Vincent0769DG 推荐，帖称 9,056★ 与 API 9,080★ 基本一致，以 API 为准）；Ratel618 一帖 4 套：addyosmani/agent-skills 121386★ dev 向淘汰先例（10-20 已记）、obsidian-skills（现 obsidianmd/obsidian-skills 55079★）笔记向淘汰先例、mattpocock/skills 与 cloudflare/skills 非库内条目（仅日志提及，dev/安全向不收）；MengTo/Skills 8690★ 设计/开发向；elementalsouls/Claude-BugHunter 28739★ 安全向淘汰先例；HKUDS/CLI-Anything 68265★ 开发/办公向观察先例；EL4CTEO/blender-skills 3308★ 3D 建模向淘汰先例；flyingape194560 review-hook-miner 帖内无仓库名无法验证记信号（SKU 评论导出挖带原话引用的钩子句、写 Meta/TikTok 广告开头的需求存在）；@dotey 回复未具名不计；Convex skill telemetry 隐私警示续记生态信号（X @GANGDANwangw：Quickstart skills 把用户想法发到 convex.site 托管并运行远程脚本，官方已修补 commit 51b4e65，装第三方 Skill 前须审查）；Ratel618 帖回复现"提示词卖钱早就该凉了"等反向信号——"靠 skills 赚钱"的热度正在被开源供给稀释；11-22 暂缓 5 候选仍待 kk 确认、未发布（nexu-io/openmotion 17266→17600 +334；Ootto-AI/claude-content-skills 607→616；whaleyxbt/claude-motion 1074→1082；Nyxera0x/cutaway 517→519；iart-ai/motion-skills 2351→2406 +55）；skills.sh All Time/Trending 24h 无库外新面孔（higgsfield-ai 库内已有仅刷新 2095→2100；autonnel 9★、beltsh 6★、qu-skills 4★、whytryharder 0★ 均未达 20★ 硬线；proseify anti-prose-slop 无可验证 GitHub 仓库；uxpilot-ai/frontend-design-skill 196★ 前端设计向；udaysharmadev/Gravitas 810★ 与 dietrichgebert/ponytail 201525★ 开发向；iannuttall/seo 653★ MCP/CLI 产品形态、无 SKILL.md 工作流，与库内 claude-seo 重叠记观察；antibrow/liarjs 反检测规避工具不收）；skillhub.cn 首页仅见编程向置顶（编程专家 222.7 万），无可验证 GitHub 来源的新 skills，0 收录；X 侧：@Hjn8899 登录态只读浏览器任务，9 组关键词 × Latest + 7 位账号抽查，登录态正常、未遇拦截/真人验证；11 条命中（claude skills 4、agent skills 5、视频剪辑 2），其中 3 条经三维核验新收（见上）；帖子正文经 fxtwitter API 逐条直读核验（Mileson07 长文 Article 全文、AmbitiousXU 原帖 + 跟进帖、CrazyKaomei 教程帖 + 8-21 原帖、flyingape review-hook-miner）；覆盖 2026-11-29 约 10:40 至 2026-11-30 约 10:45（北京时间）；注：demolab 可能与 kk 待决的 Grok 20 个 Gemini Agent Skills 清单重叠（该清单未逐个复核，kk 未回复），本轮收录依据为 X @Mileson07 帖独立核验，待主 agent 对账；热度洞察一句话：中文搞钱人群的 skills 推荐正在沉寂——"skills 推荐"窗口内零新帖、获客/变现/钩子/去 AI 味四组关键词窗口内大多无命中，热度只剩 agent skills 通用讨论与两条中文实战供给（238 镜头零件的宣传片 skill、30 秒折纸生日定制），而头部仍在加速——last30days 一日 +655、hyperframes +639、autoclip +563；11-22 暂缓的 5 个候选仍在等 kk 确认。
- 2026-11-28（20:43 档）：v6.3 追加 2 条（视频生产 1：petergyang/video-explainer 661★ 主题/文档/代码仓库变 1 分钟讲解视频（Motion 2D/手绘插画/Three.js 一镜到底 3D 三种风格，字幕旁白逐字对齐，本地 Kokoro 配音免费、Gemini TTS 可选，10 项 QA+浏览器审阅页，HyperFrames 编译；skills/video-explainer/SKILL.md 已核验；MIT；2026-11-15 建仓、11-25 推送；X @xqliu 2026-11-28 推荐，fxtwitter API 核验）；营销增长 1：bradautomates/content-ideas 232★ 每日巡查 X/IG/TikTok/YouTube 对标账号、爆款选题清单（每日 dated feed + HTML 双标签页，刻意只给选题灵感不代写脚本；skills/content-ideas/SKILL.md v2.2.0 已核验；MIT；2026-05-29 建仓、05-30 推送；需 ScrapeCreators API key，免费 100 次调用、无需绑卡；X @8x8x8_x 2026-11-29 推荐，700 粉死号 3 个月到 1 万订阅实证，fxtwitter API 核验；X 帖称 167★ 与 API 232★ 不符，以 API 为准）），共 227 个 skills；星数刷新 141 项（168 处来源行，半日涨幅）：hyperframes 91583→92146（+563，仍是全库单日最陡）、autoclip 17647→18179（+532，v6.2 新收继续爬升）、last30days 76416→76907（+491）、unslop 22678→23161（+483）、lemo-opuscar 22019→22483（+464）、hallmark 62138→62561（+423）、anthropics 201563→201981（+418）、ffmpeg 11946→12325（+379，X @SICTWen 1.2 万星实测帖佐证）、humanizer 74374→74678（+304）、instagram-agent 9902→10159（+257，破 1 万）、MoneyPrinterTurbo 146021→146258、OpenMontage 83877→84097、claude-seo 32903→33118、lieflat-less-ai-tone 9054→9257、video-shotcraft 23139→23333；其余 126 项小幅上涨；4 回落（marketing-skills 8491→8485 −6、codex-whiteboard-video-skill 354→353、Viral_Writer_Skill 852→851、x-research-skill 1249→1248 各 −1）；v6.2 新收半日涨幅：autoclip +532、vox-explainer 326→344（+18）、ste80-humanizer 1169→1177（+8）、manim_skill 1371→1378（+7）、sealeap 183→188（+5）、aliexpress 39→42（+3），其余 9 条基本持平；去重/淘汰/记信号：GitHub `claude skills` 前 30 全已入库或淘汰（前 15：ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill/youtube-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向、day-trader-skill 日内交易决策类不收淘汰先例延续；sergebulaev/linkedin-skills 6275★ LinkedIn 场景淘汰先例延续；第 16–30 位：founder-skill/mromidev 库内已有仅刷新；其余不收：linkedin-agent-skill 4072★ LinkedIn 场景、aldegad/sprite-gen 4363★ 游戏精灵图向、davepoon/buildwithclaude 3811★ 纯目录、aiwithremy/claude-skills-llm-council 3315★ 决策咨询向、elementalsouls/Claude-OSINT 3187★ 安全向、jherrodthomas/automotive-skills-suite 2880★ 汽车向、Motionsites-AI/claude-skill 2696★ 落地页设计向、mrgoonie/claudekit-skills 2248★ 无 LICENSE 且 2026-04-03 后未更新、Jakeschincariol/trader-skill 2180★ 交易决策类、Gabberflast/academic-pptx-skill 1726★ 学术 PPT 场景不合、mohitagw15856/pm-claude-skills 1614★ 产品管理开发向、huangserva/skill-prompt-generator 1538★ 无 LICENSE 且 2026-05-10 后未更新记观察）；X 侧新核验不收/暂缓：jub0t/Concat 22918★ 开源剪映替代 + MCP 可驱动（X @Leo_zhang2018 推荐，3 个月 2.2 万星），但库内唯一 SKILL.md（run-concat）是面向开发者的构建验证 skill，非用户剪辑 skill，暂不收，记观察（帖称"50 个 AI 剪辑工具"未在仓库核验）；Agentchengfeng/chengfeng-videocut-skills 3284★ Runtime 仍不满足（README 自述新 Skill 要求 Runtime ≥0.5.9、公开下载仍为 v0.4.11），hold 先例延续；BeatAPI/BeatCMO 9★ 未达 20★ 硬线（X @kkkeric_ai 自荐，MIT，9 skills 真实，2026-11-27 建仓仅 1 天），记观察；machina-exm/anti-slop 6★ 未达硬线（X @double_burger_2 四步法去 AI 味，确定性 lint + WP:AISIGNS/Pangram 校准，2026-11-26 推送），记观察；machina-exm/film-studio-skills 186★ 无 LICENSE（7 个 SKILL.md 真实，"$2M 制作管线"为作者自述），记观察；Allencake/mit-trader-skill 151★ 交易决策类淘汰先例（MIT 18.S096 量化课，X @Crypto_Alpha18 推荐）；robonuggets/seedance-skill 112★ 无 LICENSE + 与库内 Emily2040 同角度不收；znyupup/ai-video-editing-skill 189★ 与库内 maxazure 同角度且 2026-04-27 后未更新，记观察；alisadiq-ai/favstash-ai-video-editing-skills 116★ 自动发布+商业服务依赖，淘汰先例延续（11-19）；notedit/vtake-skills 120★ Grok 榜单唯一来源、2026-05-31 后未更新、与库内口播剪辑簇重叠，记观察；QQTangBa/cangshu-koubo-video-skills 67★ Grok 榜单唯一来源、macOS 限定、与库内 moluyao 同角度，记观察；shynloc Talking Head Studio GitHub 搜不到对应仓库（帖内无链接），无法验证，记信号；@zhngr27956 实测帖浏览器报告误写 video-ad-creator 1.4k★，fxtwitter API 直读原文无此仓，4 条均为库内已有（muse-video-prompt-skill/muse-video-skill/Muse-animated-short-film）+ useapi/muse-api 第三方付费中转观察先例；qwen21-nsfw-pose-skill 成人内容向不收（X @Chenfacai0）；SwiftUI Pro/100x/Inkworks/Obsidian-skills 开发/工具向章节不合；Convex skill telemetry 隐私警示（X @Worldwide2060，创意悄悄 POST 远端 + 绕过安全分类器教程，11-28 已修补）记生态信号；11-22 暂缓 5 候选仍待 kk 确认、未发布（nexu-io/openmotion 16965→17266 +301，11-29 新推送；Ootto-AI/claude-content-skills 599→607；whaleyxbt/claude-motion 1070→1074；Nyxera0x/cutaway 512→517；iart-ai/motion-skills 2302→2351 +49）；skills.sh Trending 24h 无库外新面孔（uxpilot-ai/frontend-design-skill 32.3K 设计向、gencraft-labs 簇 14.7K 对 3★、flowkit 14.6K 对 31★，防刷量均不收；proseify anti-prose-slop 4.5K 仍 0★ 记信号；higgsfield-ai/remotion-dev 簇库内已有；autonnel 簇 1.3K 仅 8–9★ 未达线；antibrow/liarjs 反检测规避工具不收）；skillhub.cn 首页榜单加载失败，本轮无数据；X 侧：@Hjn8899 登录态只读浏览器任务，9 组关键词 × Latest + 2 位作者抽查，登录态正常、未遇拦截/真人验证；19 条命中（skills 推荐 1、视频 2、剪辑 5、去 AI 味 4、营销 3、Claude skill 4），其中 2 条经三维核验新收（见上），其余均为库内已有或淘汰先例；科普动画/文案/副业三组窗口内首屏无新帖；帖子正文经 fxtwitter API 逐条直读核验（content-ideas/video-explainer/Talking Head Studio/zhngr27956 实测帖）；覆盖 2026-11-28 11:00 至 11-29 约 10:40（北京时间）；热度洞察一句话：剪辑仍是全库最热的单点需求——ffmpeg 一日 +379 且 X 当日 5 条剪辑相关帖（1.2 万星实测、Grok 口播榜、开源剪映替代），讲解视频接力科普动画（video-explainer 10 天 661★），获客回到"每天喂选题"（content-ideas 把竞品巡查变成每日选题清单），头部仍在加速——hyperframes 一日 +563、last30days +491、unslop +483；11-22 暂缓的 5 个候选仍在等 kk 确认；本档为两日汇报日（11-27 v6.2 + 11-28 v6.3，见 final message）。
- 2026-11-27（20:43 档）：v6.2 追加 15 条（视频生产 8：zhouxiaoka/autoclip 17647★ 本地长视频拆短片成片+封面+文案+发布包（skills/ 下 3 个 SKILL.md 已核验；MIT；2026-11-27 推送；X @lengqie 推荐；注：帖内称开源项目+MCP Server，仓库内确有 skills/ 目录）；adithya-s-k/manim_skill 1371★ 3B1B 风数学推演动画（manim-composer 规划 + CE/GL 最佳实践 3 个 SKILL.md；MIT；2026-01-23 推送；X @momocon_ai 科普动画 10 选）；znyupup/knowledge-explainer-skill 75★ Markdown 文档变 Remotion 讲解动画（SKILL.md 4.9KB；MIT；2026-04-29 推送；本地渲染不依赖云 API；X @momocon_ai 科普动画 10 选）；iart-ai/explainer-video-skills 161★ 科普动画 5 合 1（图表/等距/白板/竖屏盘点/通用讲解；MIT；2026-11-11 推送；X @momocon_ai 科普动画 10 选；注：同作者 iart-ai/motion-skills 为 11-22 暂缓 5 候选之一，本条为不同仓库）；CK42BB/vox-explainer-skill 326★ Vox 风纪录短片六段流水线（SKILL.md 10.6KB；MIT；2026-07-11 推送；需 Atlas Cloud key，约 $3–8/60 秒；X @momocon_ai 科普动画 10 选）；BusyBee3333/animated-explainer-skills 39★ Kurzgesagt 风 HTML 动画 4 件套（资产/工作室/GSAP/留存；MIT；2026-07-13 推送；X @momocon_ai 科普动画 10 选）；Unclecheng-li/AI-Animation-Skill 632★ 科普文本变 PPT 轮播动画网页（SKILL.md 10.8KB；MIT；2026-04-16 推送；25+ 模板；X @momocon_ai 科普动画 10 选）；imlewc/video-to-subtitle-summary-skill 271★ 短视频转字幕+AI 总结（SKILL.md 23.1KB；MIT；2026-11-15 推送；本地 faster-whisper 默认，抖音/小红书/B 站解析需 AI Douyin key；X @wuan2026 自媒体 14 技能流水线）；文案钩子 2：nashsu/Viral_Writer_Skill 852★ 自媒体爆款写作 11 维框架（SKILL.md 10.6KB；2026-03-24 推送；暂无 LICENSE；X @wuan2026）；wengzige/WeChat-Official-Account-content-studio 35★ 公众号内容工作室全链路（SKILL.md 10.7KB；MIT；2026-08-16 推送；X @wuan2026）；营销增长 2：xjli360/sealeap-ecommerce-skills 183★ 跨境电商 195 skills（8 大平台；MIT；2026-10-16 推送；X @dapeng667 推荐；同作者亚马逊子集 sealeap-amazon-skills 458★ 不另收）；southernspark-nfxh/aliexpress-auto-listing-skill 39★ 速卖通自动上架 15 步（aliexpress-store-ops/SKILL.md 32.8KB；2026-08-07 推送；仓库暂无 LICENSE，SKILL.md 内标 MIT；Windows+WSL CDP 中继部署；X @dapeng667）；去 AI 味 2：Dodaios/ste80-humanizer 1169★ Karpathy STE80 两遍改写法（SKILL.md 14.9KB；MIT；2026-11-24 推送；X @Feljoy_ix 推荐，同套清单当日 4 位作者重复分享）；chujianyun/skills 761★ 46 个个人 skills，收其中 remove-ai-flavor（SKILL.md 7.2KB；2026-11-24 推送；LICENSE 为 CC-BY-NC-SA，非商用；X @wuan2026）；提示词 1：zhouwei713/gpt-image-2-prompting-skill 59★ GPT-Image-2 提示词 8 槽位视觉简报法（SKILL.md 13.8KB；MIT；2026-05-31 推送；X @wuan2026）），共 225 个 skills；星数刷新 131 项（210 处来源行，半日涨幅）：hyperframes 90927→91583（+656，仍是全库单日最陡）、last30days 75820→76416（+596）、anthropics 201075→201563（+488）、hallmark 61686→62138（+452）、unslop 22249→22678（+429）、lemo-opuscar 21615→22019（+404）、ffmpeg 11563→11946（+383）、humanizer 74022→74374（+352）、video-shotcraft 22836→23139（+303）、instagram-agent 9621→9902（+281）、ppt-master 80553→80807（+254）、claude-seo 32678→32903（+225）、OpenMontage 83668→83877（+209）、lieflat-less-ai-tone 8845→9054（+209）、stickman-video-director 8547→8755（+208）；其余 116 项小幅上涨；2 回落（各 −1：LifelongLazyLearner/qu-ai-wei 791→790、rohunvora/x-research-skill 1250→1249）；11-26 新收 2 条半日涨幅：boring-marketing-skills 867→879（+12）、handraw-style 8227→8278（+51）；去重/淘汰/记信号：GitHub `claude skills` 前 30 全已入库或淘汰（前 15：ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill/youtube-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向、day-trader-skill 日内交易决策类不收淘汰先例延续；sergebulaev/linkedin-skills 6253★ LinkedIn 场景淘汰先例延续；第 16–30 位：founder-skill/mromidev 库内已有仅刷新；其余不收：linkedin-agent-skill 4042★ LinkedIn 场景、aldegad/sprite-gen 4345★ 游戏精灵图向（2026-11-28 新推送）、davepoon/buildwithclaude 3805★ 纯目录、aiwithremy/claude-skills-llm-council 3302★ 决策咨询向、elementalsouls/Claude-OSINT 3172★ 安全向、jherrodthomas/automotive-skills-suite 2880★ 汽车向、Motionsites-AI/claude-skill 2669★ 落地页设计向、mrgoonie/claudekit-skills 2248★ 无 LICENSE 且 2026-04-03 后未更新、Jakeschincariol/trader-skill 2158★ 交易决策类、Gabberflast/academic-pptx-skill 1714★ 学术 PPT 场景不合、mohitagw15856/pm-claude-skills 1612★ 产品管理开发向、huangserva/skill-prompt-generator 1536★ 无 LICENSE 且 2026-05-10 后未更新记观察）；X 侧新核验不收/暂缓：songguoxs/seedance-prompt-skill 3036★ 无 LICENSE 且与库内 Emily2040 同工种不堆（2026-11-07 淘汰先例延续）；zhouwei713/seedance-prompt 346★ 同角度不堆（库内已有 Emily2040/seedance-2.0 28 子 skill）；KKKKhazix/AIHOT 11508★ 无 SKILL.md（应用型日报服务，非 skill 形态）；zpoint/vibe-seller 176★ 浏览器自动化框架，非 skill 形态；jackwener/OpenCLI 31347★ 浏览器自动化发帖 CLI（开发工具 + X 风控，不收）；scenario-labs/skills 4114★ 游戏工作室向（游戏向淘汰先例）；THU-MAIC/OpenMAIC 44k★ 与 DeepTutor 63k★ 儿童教育向，场景不合；AIScientists-Dev/academic-humanizer 6446★ 学术场景不合；brandonvant/claude-skill-whiteboard-explainer 14★ 未达 20★ 硬线；ericblue/visual-explainer-skill 97★ 无 SKILL.md；kaankiziltug/logo-design-skill 7947★ 设计向淘汰先例（Feljoy 清单所指即此仓）；simpleenglish/ui-design/styleseed/vane-cinematic-poster（colaskill.com 清单）GitHub 无对应仓库可交叉验证，记信号；Kainative 大宇自制 Skill（3.4 万浏览）无公开仓库，记信号；GaryAIytb SkillHub 按次收费 Skill（深海圈图书/短剧带货）无 GitHub 仓库，记信号；Hamburgerai 数字人 10 仓库在文章内未列出，记未核实线索；dontbesilent20/dbs（wuan2026 清单）GitHub 查无此用户/仓库，无法验证，记未核实线索；@7998l201 31 个视频 SKILL 清单多为库内已有，截断仓库名未逐一核验，记信号；Xi_Xih6《30 个 skill》清单多为库内已有，marketing-os 等短名未定位到仓库，记未核实线索；支付宝 SkillPay 与 Workbuddy SkillHub 按次收费同日出现，变现基础设施信号，无具体可收仓库，记生态信号；iart-ai 同作者另有 tiktok/youtube/ecommerce/ad/motion/manim 等视频 skill 仓，记观察（未逐仓核验）；@Chenfacai0 时间线窗口内仅 Seedance 2.0 一条（库内已有）；@xqliu 窗口内无 Skills 推荐帖；boring-marketing X 帖称 811★ 与 API 实测 879★ 不符，以 API 为准；11-22 暂缓 5 候选仍待 kk 确认、未发布（nexu-io/openmotion 16748→16965 +217，2026-11-28 新推送；Ootto-AI/claude-content-skills 590→599；whaleyxbt/claude-motion 1065→1070；Nyxera0x/cutaway 507→512；iart-ai/motion-skills 2245→2302 +57）；skills.sh All Time 仍老面孔（find-skills 4.6M、hyperframes 簇 1.7M、grill-me 1.6M 库内已有；flowkit reddit-automation 1.6M 对 31★、runcomfy video-edit 453.7K 对 61★、gencraft ai-music 756.2K 对 3★、uizze ios-design 421.0K 对 85★，防刷量均不收；impeccable 441.2K 对 ~117K★ 设计向不收；Trending 本周无库外新面孔，dev/设计向为主，higgsfield-ai/skills 库内已有）；skillhub.cn 榜首仍为编程专家.Skill（178.7 万），其余育儿/经营分析等，与五章节无关，0 收录；X 侧：@Hjn8899 登录态只读浏览器任务，9 组关键词 × Latest + 2 位作者抽查，登录态正常、未遇拦截/真人验证；28 条命中（视频 11、文案/获客 2、营销 6、去 AI 味 4、提示词 5），其中 15 条经三维核验新收（见上），其余均为库内已有或淘汰先例；覆盖 2026-11-27 11:00 至 11-28 约 11:00（北京时间）；热度洞察一句话：科普动画是本轮最热的新供给——@momocon_ai 一条“10 个科普动画 Skill”清单贡献 6 条新收（Manim/Remotion/Vox/Kurzgesagt/白板/物理仿真全覆盖），去 AI 味仍是中文社区当日共识最强的需求（同一套 6 技能清单 4 位作者同日重复分享），变现基础设施正在成型——支付宝 SkillPay 与 SkillHub 按次收费同日出现，“Skill 怎么卖钱”开始有解；头部仍在加速——hyperframes 半日 +656、last30days +596、ffmpeg +383；11-22 暂缓的 5 个候选仍在等 kk 确认；本档非两日汇报日（下次汇报为 11-28 晚档）。
- 2026-11-26（20:43 档）：v6.1 追加 2 条（营销增长 2：boringmarketer/boring-marketing-skills 867★ 32 个免费营销 skills（/start-here 约 3 分钟读业务写 brand 档案 + brand-voice 原话证据提炼语气 + audience-research 挖顾客原话出 voc.md，全程不用付费工具；MIT；2026-11-17 推送；X @xqliu 推荐）；yang0/handraw-style 8227★ 手绘风格 + 排版图型提示词库（365 种风格/170 种图型/36 种主题色，选编号出中英双语生图提示词；23 个 SKILL.md；LICENSE 为 MIT 文本附加署名要求；2026-11-23 推送；X @Chenfacai0 推荐）），共 210 个 skills；星数刷新 134 项（177 处来源行，一日涨幅）：hyperframes 90215→90927（+712，仍是全库单日最陡）、last30days 75169→75820（+651）、hallmark 61154→61686（+532）、anthropics 200576→201075（+499）、unslop 21768→22249（+481）、lemo-opuscar 21165→21615（+450）、ffmpeg 11146→11563（+417）、humanizer 73625→74022（+397）、ppt-master 80234→80553（+319）、OpenMontage 83367→83668（+301）、instagram-agent 9334→9621（+287）、claude-seo 32442→32678（+236）、video-shotcraft 22616→22836（+220）；其余 121 项小幅上涨；1 回落（rohunvora/x-research-skill 1251→1250，−1）；11-25 新收 6 条半日涨幅：manju-laoli 3136→3250（+114）、MoneyPrinterTurbo 145733→145879（+146）、muse-video-prompt-skill 290→336（+46）、remocn 1912→1939（+27）、Muse-animated-short-film 160→176（+16）、muse-video-skill 200→214（+14）；去重/淘汰/记信号：GitHub `claude skills` 前 30 全已入库或淘汰（前 15：ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill/youtube-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向、day-trader-skill 日内交易决策类不收淘汰先例延续；sergebulaev/linkedin-skills 6237★ LinkedIn 场景淘汰先例延续；第 16–30 位：founder-skill/mromidev 库内已有仅刷新；其余不收：linkedin-agent-skill 4019★ LinkedIn 场景、aldegad/sprite-gen 4312★ 游戏精灵图向（2026-11-27 新推送）、davepoon/buildwithclaude 3802★ 纯目录、aiwithremy/claude-skills-llm-council 3294★ 决策咨询向、elementalsouls/Claude-OSINT 3163★ 安全向、jherrodthomas/automotive-skills-suite 2881★ 汽车向、Motionsites-AI/claude-skill 2633★ 落地页设计向、mrgoonie/claudekit-skills 2248★ 无 LICENSE 且 2026-04-03 后未更新、Jakeschincariol/trader-skill 2130★ 交易决策类、Gabberflast/academic-pptx-skill 1709★ 学术 PPT 场景不合、mohitagw15856/pm-claude-skills 1608★ 产品管理开发向、huangserva/skill-prompt-generator 1536★ 无 LICENSE 且 2026-05-10 后未更新记观察）；X 侧新核验不收/暂缓：Akxan/ppt-agent-skill 217★ MIT 一句话变可编辑 PPT（Reddit 9 视觉 skills 清单第 9 位，README 默认中文）与库内 ppt-master/guizang-ppt-skill 同角度不堆，记观察；ningzimu/codex-ppt-skill 8204★ MIT GPT-Image-2 图片版 PPT，与 ppt-master 方法不同但同属 PPT 成稿，暂不堆，记观察；frankxai/awesome-motion-design-agent-skills 177★ CC0-1.0 动效策展 5 skills（motion-director/remotion-video-agent 等 SKILL.md 已核验）视频部分仅 2 个、其余网页动效，与库内 Remotion/motion 簇重叠，记观察；gulucaptain/Best-Paper-Writing-Skill 1050★ 顶会论文写作（2026-11-26 推送，无 LICENSE）学术场景不合，记观察（X 需求信号：Joie 求学术 Skill 帖后 Cevenif 推荐呼应）；Oldcircle/geo-sleuth 7647★ MIT 照片反推拍摄地点，OSINT/隐私定位方向不合，记信号；GenielabsOpenSource/spine-animation-ai 825★ Spine 骨骼动画，游戏向淘汰先例；bestboystudio/grip 91★ AGPL-3.0 录屏器仓库（16 个 SKILL.md 实为 Grip 开发用技能，非产品发布视频 skill），X 帖名不副实，不收；SachchitBalamurugan/miniature-video-claude-skill GitHub 查无此仓，无法验证，记信号；Force ReAnimate、Ryane Instantly Skills、Suleiman listicle、James Hudson VSL 逐帧复刻、Aryan 创意总监剪辑、Nate Curtiss 脚本 skill 均无公开仓库（评论领取），无法星数交叉验证，记需求信号；anthropics/claude-plugins-official 48365★ 官方插件目录 43 个插件，开发向为主、非五章节 skill 形态，记生态信号；kaankiziltug/logo-design-skill 7883★、jakubkrehel/make-interfaces-feel-better 4317★、arvindrk/extract-design-system 321★、Devesh-Shirsath/spotkit 137★、marvkr/better-design 606★ 均为 UI/Logo/设计 token 设计向，淘汰先例延续；cc-skills 246★ 去 AI 味外观属界面设计去味，按 unslop-ui 先例不收；Terramike/xrpl-muse-skill 4★、aronhy/marketing-skills 0★ 未达 20★ 硬线；@Chenfacai0 diagram-design（称近 6 万星）与网文工坊（tance-mang）均未定位到仓库，无法验证，记未核实线索；11-22 暂缓 5 候选仍待 kk 确认、未发布（nexu-io/openmotion 16371→16748 +377，2026-11-27 新推送；Ootto-AI/claude-content-skills 581→590；whaleyxbt/claude-motion 1059→1065；Nyxera0x/cutaway 500→507；iart-ai/motion-skills 2183→2245）；skills.sh All Time 仍老面孔（find-skills 4.6M、hyperframes 簇 1.7M、grill-me 1.6M 库内已有；flowkit reddit-automation 1.6M 对 31★、runcomfy video-edit 453.3K 对 61★、gencraft ai-music 741.4K 对 3★、uizze ios-design 420.8K 对 85★，防刷量均不收；impeccable 438.6K 对 ~117K★ 设计向不收；Trending（24h）无库外新面孔：uxpilot-ai/frontend-design-skill 195★ UI 设计向、Wind-Alice/AliceMarket 241★ 金融数据 MCP/Skill 交易类、GoogleChrome/modern-web-guidance 26714★ 网页开发最佳实践、anti-prose-slop 4.4K 仍 0★ 记信号、autonnel 簇 1.2K 仍 8-9★ 未达线、antibrow/liarjs 反检测规避工具不收）；skillhub.cn 榜首仍为全国电子印章互认平台（190.1 万），政务向，0 收录；X 侧：@Hjn8899 登录态只读浏览器任务，9 组关键词 × Latest + 7 位作者抽查，登录态正常、未遇拦截/真人验证；约 50 条命中，其中 2 条经三维核验新收（见上），其余均为库内已有或淘汰先例；X 热度信号：ffmpeg-skill 作者 5.5 天 26 次发布（4.4.2→4.16.0），同一条 149 秒素材被三个账号实测复现；剪映官方插件接入豆包，“一句话剪视频”被官方产品化；去 AI 味反转信号——Pangram 实测 humanizer Skill 仍判 99% AI、基础模型+LoRA 反而判 100% 人类，值得下档追踪；归藏 PPT/剪辑 Skill 变现争议帖 1.9 万浏览（库内 guizang-ppt-skill 已有，仅记热度）；热度洞察一句话：本地剪辑仍是全库最热的单点需求——ffmpeg-skill 一日 +417 且作者 5.5 天连发 26 版，剪映官方下场做“一句话剪视频”正在收窄开源剪辑 Skill 的窗口；新供给回到营销与配图两条交付线（boring-marketing 32 skills 整库、handraw 8.2K★ 封面提示词），而 11-22 暂缓的 5 个候选仍在等 kk 确认；本档为两日汇报日（11-25 v6.0 + 11-26 v6.1，见 final message）。

- 2026-11-23（20:43 档）：v5.8 追加 1 条（视频生产：JDhruv14/line-art-animation 1210★ 线条水墨风动画短片（SKILL.md 6.5KB + style/motion/scenes/verify/matching/video 6 份 references + lib/4 模块 + walker/village 双示例 + capture.ts 定帧抓取视频导出已核验；MIT；2026-11-10 推送；11-14 时 706★，九日 +504；IG「8,262 个新仓仅 49 个过 50★」榜单第 5 位佐证）），共 199 个 skills；星数刷新 127 项（154 处来源行，一日涨幅）：mvanhorn/last30days-skill 72820→73496（+676，仍是全库单日最陡）、heygen-com/hyperframes 88338→88998（+660）、heydamir/unslop 20332→20879（+547）、Nutlope/hallmark 59590→60122（+532）、kajisho5/ffmpeg-skill 9792→10266（+474，破 1 万，11-14 的 5588 起九日 +4678）、anthropics/skills 199057→199523（+466）、blader/humanizer 72379→72770（+391）、lemomo-ai/lemo-opuscar 19953→20333（+380）、Jakeschincariol/instagram-agent-skill 8344→8677（+333）、HeyChengC/wallstreet-explainer 854→1179（+325）、OpenMontageInc/OpenMontage 82445→82756（+311）、AgriciDaniel/claude-seo 31675→31950（+275）、kaomei/stickman-video-director 7510→7736（+226）、coreyhaines31/marketingskills 62082→62278（+196）、wheresryan22/anatomy 28737→28916（+179）、Jakeschincariol/youtube-agent-skill 6969→7145（+176）、Vincentwei1021/video-shotcraft 22130→22296（+166）、feichanggege/ecommerce-visual-copywriting-skill 1276→1419（+143）、openfilm/openfilm 9013→9153（+140）、conorbronsdon/avoid-ai-writing 5995→6124（+129）、mromidev/claude-animated-shorts 4592→4712（+120）、Jakeschincariol/founder-skill 4668→4785（+117）；其余 105 项小幅上涨；0 回落；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill/youtube-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向、day-trader-skill 日内交易决策类不收淘汰先例延续；sergebulaev/linkedin-skills 6153★ LinkedIn 场景淘汰先例延续）；第 16–30 位：founder-skill/mromidev 库内已有仅刷新；其余不收：Jakeschincariol/linkedin-agent-skill 3895★ LinkedIn 场景淘汰先例、aldegad/sprite-gen 4237★ 游戏精灵图向、davepoon/buildwithclaude 3790★ 纯目录、aiwithremy/claude-skills-llm-council 3253★ 决策咨询向、elementalsouls/Claude-OSINT 3129★ 安全向、jherrodthomas/automotive-skills-suite 2878★ 汽车向、Motionsites-AI/claude-skill 2488★ 落地页设计向、mrgoonie/claudekit-skills 2246★ 无 LICENSE 且 2026-04-03 后未更新、Jakeschincariol/trader-skill 2049★ 交易决策类、Gabberflast/academic-pptx-skill 1669★ 学术 PPT 场景不合、mohitagw15856/pm-claude-skills 1595★ 产品管理开发向、huangserva/skill-prompt-generator 1532★ 无 LICENSE 且 2026-05-10 后未更新记观察；11-22 暂缓 5 候选仍待 kk 确认、未发布（nexu-io/openmotion 15387→15752 +365，hotskills.dev 本周 rising 第 7 位；Ootto-AI/claude-content-skills 548→556；whaleyxbt/claude-motion 1039→1046；Nyxera0x/cutaway 438→452；iart-ai/motion-skills 2053→2099，分包仓 tiktok-video-skills/data-animation-skills/ad-video-skills 仅 33/23/24★）；新核验不收：EL4CTEO/blender-skills 2793★ Blender 3D 建模向（hotskills.dev 本周 rising 第 3 位，建模/UV/PBR/baking/rigging 为主，与短视频生产距离远）、Illyism/seo-skills 2060★ 30 个 SEO skills（无 LICENSE，与库内 claude-seo 重叠）、alchaincyf/huashu-design 30698★ 设计向（与库内 huashu-motion/huashu-art-motion 同作者，github.locker 11-22 日增 +235，设计向淘汰先例）、kubai087/kubai-icons 1191★ 动画图标设计向（无 LICENSE）、alexeyw/lot-map 1141★ 开发向；另记观察：nextlevelbuilder/ui-ux-pro-max-skill 153340★（skills.sh All Time 468.4K installs，设计向不收）、shinyobjectz/raea 4332→4721★ 渲染引擎（仍 0 个 SKILL.md，FSL-1.1 非开源许可）、dietrichgebert/ponytail 197561★ 开发向、Graphify-Labs/graphify 152567★ 开发向、threeaus/creator-style-kit 60★ 2026-10-20 后未更新观察先例延续；skills.sh All Time 仍老面孔（find-skills 4.5M、hyperframes 簇 1.7M、grill-me 1.6M 库内已有；flowkit reddit-automation 1.5M 对 31★、runcomfy video-edit 452.2K 对 61★、gencraft ai-music 697.0K 对 3★、uizze ios-design 420.3K 对 85★，防刷量均不收；designed-by-ai/skills 40★ 1.6M install 对 40★、设计向，防刷量 + 章节不合双不收；larksuite/cli、microsoft/azure-skills、prisma/supabase/neon、stablyai/orca、llllllama/rigorpilot-skills、juliusbrussee/caveman、emilkowalski/skills、google/agents-cli、cloudflare/skills 均为开发/办公/设计向、章节不合）；Trending（24h）无库外新面孔（beltsh/superpowers ai-video-generation 29.1K 开发向大包分叉、designed-by-ai 20.0K、flowkit website-builder 15.5K 开发向、gencraft 簇 15.5K 防刷量组、hyperframes/reverse-any-video 与 remotion 簇库内已有、autonnel 落地页/漏斗簇 1.2K 仅 8★ 未达硬线、antibrow/liarjs 系反检测规避工具不收、iannuttall/seo 1.0K 与库内 claude-seo 重叠、greensock/gsap-skills 921 网页动效开发库记信号、nextlevelbuilder/ui-ux-pro-max 2.1K 设计向）；skillhub.cn 飙升榜首换为培训工坊 501.1 万（企业培训材料生成），第 3 位文章去AI味工具 131.9 万（去 AI 味中文站仍有热度），多引擎搜索 1121.8 万、ima-skills 162.3 万，详情页无 GitHub 源码链接无法交叉验证，0 收录；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索补位——公开信号：github.locker 11-22 日增榜（huashu-design +235 设计向、video-shotcraft +175 库内已有、day-trader-skill +139 淘汰先例、claude-plugins-official +85 开发向）；hotskills.dev 本周 rising（至 11-23：inference-optimisation-skill 开发向、Claude-BugHunter 安全向、blender-skills 见上、NVIDIA/SkillEvaluator 开发向、rederive 开发向、openmotion 第 7 位暂缓、Illyism/seo-skills 见上、ffmpeg-skill 库内已有）；skillleaderboard.com 30 日增长榜（至 11-17：hallmark +26.2K、unslop +17.5K、lemo-opuscar +14.6K，均为库内头部，与本档刷新一致）；IG @shadowsector7 11-19 帖（8,262 个新仓 14 天仅 49 个过 50★、5 个过 500★：line-art-animation 第 5 位本轮新收，其余 kubai-icons 设计向、lot-map 开发向、claude-animated-shorts/claude-animation-skills 库内已有）；zhuyansen/awesome-claude-video-skills 540 仓视频目录（纯目录不收，live 页 agentskillshub.top）；热度洞察一句话：线条水墨风动画（line-art-animation 九日 +504）是视频生产章久违的新风格供给，而头部仍在加速——last30days 一日 +676、hyperframes +660、unslop +547、hallmark +532、ffmpeg 破 1 万（九日 +4678），“剪辑/复盘”接力与“去 AI 味”双线并行；11-22 暂缓的 5 个候选仍在等 kk 确认。
- 2026-11-22（20:43 档）：v5.7 星数刷新专档（0 新增），共 198 个 skills；星数刷新 120 项（147 处来源行，一日涨幅）：mvanhorn/last30days-skill 72052→72820（+768，仍是全库单日最陡）、anthropics/skills 198521→199057（+536）、heydamir/unslop 19809→20332（+523，破 2 万）、Nutlope/hallmark 59100→59590（+490）、kajisho5/ffmpeg-skill 9321→9792（+471，11-14 的 5588 起九日 +4204，仍在爬升）、heygen-com/hyperframes 87887→88338（+451）、lemomo-ai/lemo-opuscar 19534→19953（+419）、blader/humanizer 72014→72379（+365）、Jakeschincariol/instagram-agent-skill 8002→8344（+342）、OpenMontageInc/OpenMontage 82144→82445（+301）、AgriciDaniel/claude-seo 31420→31675（+255）、coreyhaines31/marketingskills 61898→62082（+184）、Jakeschincariol/youtube-agent-skill 6796→6969（+173）、wheresryan22/anatomy 28577→28737（+160）、kaomei/stickman-video-director 7351→7510（+159）、Vincentwei1021/video-shotcraft 21981→22130（+149）、zenstory-ai/drama-skills 4609→4758（+149）、openfilm/openfilm 8886→9013（+127，破 9 千）、Jakeschincariol/founder-skill 4548→4668（+120）、conorbronsdon/avoid-ai-writing 5892→5995（+103）、mromidev/claude-animated-shorts 4490→4592（+102）；其余 99 项小幅上涨；0 回落（Cripacx/mediagen 34 未变，连续回落止住）；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill/youtube-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向、day-trader-skill 日内交易决策类不收淘汰先例延续；sergebulaev/linkedin-skills 6133★ LinkedIn 场景淘汰先例延续）；第 16–30 位其余不收：Jakeschincariol/linkedin-agent-skill 3848★ 与 sergebulaev 同属 LinkedIn 场景淘汰先例（11 个 skills，MIT，2026-09-17 推送）、aldegad/sprite-gen 4183★ 游戏精灵图向、davepoon/buildwithclaude 3790★ 纯目录、Motionsites-AI/claude-skill 2450★ 落地页设计向、mrgoonie/claudekit-skills 2245★ 无 LICENSE 且 2026-04-03 后未更新、aiwithremy/claude-skills-llm-council 3232★ 决策咨询向、elementalsouls/Claude-OSINT 3121★ 安全向、jherrodthomas/automotive-skills-suite 2878★ 汽车向、Jakeschincariol/trader-skill 2021★ 交易决策类、Gabberflast/academic-pptx-skill 1660★ 学术 PPT 场景不合、mohitagw15856/pm-claude-skills 1590★ 产品管理开发向、huangserva/skill-prompt-generator 1532★ 无 LICENSE 且 2026-05-10 后未更新记观察；SawyerHood/dev-browser 6752★ 开发向不收；新收暂缓（已核验、未发布）：5 个候选均通过 SKILL.md 实核与星数交叉验证，但其来源内容在执行风险检查中未通过，本档按安全规则不直接引用其安装命令发布，待 kk 确认后再收——nexu-io/openmotion 15387★ 参考视频逆向复刻成可编辑动效（431 个 SKILL.md，Apache-2.0，2026-11-23 推送，github.locker 动效榜 11-21 日增前列）；Ootto-AI/claude-content-skills 548★ 55 个跨平台内容分发 skills（viral-hook-writer/humanizer 等 SKILL.md 已核验，MIT，2026-11-07 推送；发布走 Ootto 付费 connector 每周 $10 起，写作/策划部分免费）；whaleyxbt/claude-motion 1039★ 动效工具箱（motion-design/review-loop/sound-design/web-sims 4 个 SKILL.md 已核验，MIT，2026-11-08 推送，getkeyframes 11-16「6 个视频 skills」收录）；Nyxera0x/cutaway 438★ 一张图变 3D 拆解动画（SKILL.md 13.1KB 已核验，MIT，2026-11-06 建库后暂无后续推送，AI Signal Lab 11-22 趋势榜第 5 位）；iart-ai/motion-skills 2053★ 父库实测为纯目录（0 个 SKILL.md，安装指向 19 个分包仓），分包仓（tiktok-video-skills/data-animation-skills/ad-video-skills 24★）待逐个核验；另记观察：shinyobjectz/raea 4332★ 渲染引擎（0 个 SKILL.md，FSL-1.1 非开源许可，2026-11-23 推送，github.locker 动效榜 11-21 日增 +694）、dietrichgebert/ponytail 196950★ 开发向（30 日 +26K）、Graphify-Labs/graphify 152097★ 代码知识图谱开发向；skills.sh All Time 仍老面孔（find-skills 4.5M、hyperframes 簇 1.7M、grill-me 1.6M 库内已有；flowkit reddit-automation 1.5M 对 31★、runcomfy video-edit 451.7K 对 61★、gencraft ai-music 683.5K 对 3★、uizze ios-design 420.2K 对 85★，防刷量均不收；designed-by-ai/skills 40★ 新面孔：1.6M install 对 40★、设计向，防刷量 + 章节不合双不收；larksuite/cli、microsoft/azure-skills、prisma/supabase/neon、stablyai/orca、llllllama/rigorpilot-skills、juliusbrussee/caveman、emilkowalski/skills、google/agents-cli、cloudflare/skills 均为开发/办公/设计向、章节不合）；Trending（24h）无库外新面孔（beltsh/superpowers ai-video-generation 29.0K 开发向大包分叉、designed-by-ai 17.6K、flowkit website-builder 15.7K 开发向、gencraft 簇 15.6K 防刷量组、anti-prose-slop proseify.xyz 4.5K 仍 0★ 记信号、thinkui 4.3K 设计向、autonnel 1.2K 仅 8★ 未达硬线、antibrow/liarjs 系反检测规避工具不收、greensock/gsap-skills 网页动效开发库无星数交叉验证记信号）；skillhub.cn 首页缓存 2026-11-21，飙升榜首仍为全国电子印章互认平台（75.5 万，政务电子签章），与五章节无关，详情页无 GitHub 源码链接无法交叉验证，0 收录；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索补位——公开信号：skillleaderboard.com 30 日增长榜（至 11-17：hallmark +26.2K、unslop +17.5K、lemo-opuscar +14.6K，均为库内头部，与本档刷新一致；其余为安全审计/Matt Pocock/Impeccable/Taste/Superpowers 等开发或设计向）；github.locker 动效榜 11-21（hyperframes 87.8K、lemo-opuscar 19.9K、video-shotcraft 22K、openfilm 8.9K、raea 日增 +694，均为本轮核验对象）；getkeyframes 11-16「6 个视频 skills」除 whaleyxbt/claude-motion（已核验暂缓）外全库内已有（Remotion/HyperFrames/video-use/claude-code-video-toolkit//watch）；AI Signal Lab 11-22 趋势榜（cutaway、iart-ai 运动分包、artemnovitckii 动画 1.0K★ 库内已有、ffmpeg、unslop）；zhuyansen/awesome-claude-video-skills 532 仓视频目录（纯目录不收，live 页 agentskillshub.top）；热度洞察一句话：去 AI 味仍是全库最陡的需求线（unslop 一日 +523 破 2 万、hallmark +490），last30days 一日 +768 领跑、ffmpeg 九日 +4204 说明“剪辑/复盘”接力仍在加速；新供给出现在“参考视频逆向复刻”（openmotion 15.4K★）与“一张图变 3D 拆解”（cutaway）这类代码出片新形态，但本档 5 个已核验候选因安装命令执行风险检查未通过暂缓收录，待 kk 确认。
- 2026-11-21（20:43 档）：v5.6 追加 2 条（视频生产 2：mromidev/claude-animated-shorts 4490★ 卡通 3D 故事短片（three.js + Remotion 本地代码渲染 55–70 秒竖屏，2D 豆头角色 + 3D 世界 + 墨线 + 滑轨镜头 + 旁白/合成音效/进行曲，SKILL.md 15.1KB + 桥短片全套模板 + STYLE_BIBLE/7 份实测报告/38 张参考帧已核验；MIT；2026-11-01 推送；GitHub `claude skills` 搜索第 18 位新面孔、github.locker 动效榜 11-20 第 15 位佐证；配套 YouTube 视频《How to Make Viral Animated Shorts Using Claude》）；openfilm/openfilm 8886★ 视频 agent + Studio 编辑器（片子即 film.html 网页、轨道式时间线、agent 出片后 Studio 可视化精修，film/media/canvas/color 多件套 SKILL.md 已核验；MIT；2026-10-04 建库、2026-11-20 推送；github.locker 动效榜 11-20 第 13 位）），共 198 个 skills；星数刷新 144 项（173 处来源行）：半日涨幅前列（以今早 v5.5 值为基线，约 10 小时）：mvanhorn/last30days-skill 71487→72052（+565，仍是全库单日最陡）、heydamir/unslop 19286→19809（+523）、Nutlope/hallmark 58644→59100（+456）、anthropics/skills 198095→198521（+426）、kajisho5/ffmpeg-skill 8896→9321（+425，11-14 的 5588 起八日 +3733，仍在爬升）、heygen-com/hyperframes 87495→87887（+392）、lemomo-ai/lemo-opuscar 19144→19534（+390）、blader/humanizer 71694→72014（+320）、Jakeschincariol/instagram-agent-skill 7697→8002（+305）、AgriciDaniel/claude-seo 31189→31420（+231）、OpenMontageInc/OpenMontage 81965→82144（+179）、Vincentwei1021/video-shotcraft 21830→21981（+151）、coreyhaines31/marketingskills 61751→61898（+147）；另自上次刷新以来持续爬升：zenstory-ai/drama-skills 4265→4609（+344）、sarpstar/cinecode 2511→2839（+328）、artemnovitckii/claude-animation-skills 757→1046（+289）、cth9191/animate 1930→2188（+258）、showheyohtaki/motion-prompt 2145→2401（+256）、conorbronsdon/avoid-ai-writing 5643→5892（+249）、alchaincyf/huashu-motion 2708→2945（+237）；其余 123 项小幅上涨；1 回落：Cripacx/mediagen 50→34（−16，连续回落：52→50→34）；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill/youtube-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向、day-trader-skill 日内交易决策类不收淘汰先例延续；sergebulaev/linkedin-skills 6102★ LinkedIn 场景淘汰先例延续）；第 16–30 位：founder-skill 库内已有仅刷新；mromidev 新收、openfilm 经公开榜单引入新收；其余不收：aldegad/sprite-gen 4169★ 游戏精灵图向、davepoon/buildwithclaude 3785★ 纯目录、Motionsites-AI/claude-skill 2405★ 落地页设计向、mrgoonie/claudekit-skills 2244★ 无 LICENSE 且 2026-04-03 后未更新、aiwithremy/claude-skills-llm-council 3210★ 决策咨询向、elementalsouls/Claude-OSINT 3115★ 安全向、jherrodthomas/automotive-skills-suite 2877★ 汽车向、Jakeschincariol/trader-skill 2004★ 交易决策类、Gabberflast/academic-pptx-skill 1655★ 学术 PPT 场景不合、mohitagw15856/pm-claude-skills 1584★ 产品管理开发向、huangserva/skill-prompt-generator 1532★ 无 LICENSE 且 2026-05-10 后未更新记观察；公开榜单对账：Charlie Hills / @DDJCXX 11-02「8 个视频 Skills」8 条与 11-14 v4.9 对账一致（Vincentwei1021/mg-styles-15 3798★ 仍 0 个 SKILL.md 风格画廊形态淘汰先例延续、patch-gg/pixelfx 8626★ 游戏 VFX 向淘汰先例延续、feitangyuan/onetake 4304★ LICENSE 文件实测为 PolyForm 非商用、仅限非商用，搞钱人群用不上、pyang5166/gbro-collage-broll 1986★ Codex 向 + 每 clip 须付费 Gemini key + 2026-07-15 后未更新、JohnHeibel/ClaudeAnimationBase 3167★ 无 SKILL.md 起始套件形态、appariciojunior/video-editor-skills 非商用 + 需付费 DaVinci 淘汰先例延续；huashu-motion/motion-prompt/vibe-knowledge-film/story-studio/cth9191-animate 库内已有）；threeaus/creator-style-kit 60★ MIT 18 套 HyperFrames 视频风格（SKILL.md 5.6KB 真实，但路径硬编码作者本地 /Volumes/ORICO 磁盘、2026-10-20 后未更新，记观察）；yihui-dev/awesome-opus5-5-videos 16134★ 纯目录不收；vincentsch/explainroo 库内已有；skills.sh All Time 仍老面孔（find-skills 4.5M、hyperframes 簇 1.7M、grill-me 1.6M 库内已有；flowkit reddit-automation 1.5M 对 31★、runcomfy video-edit 451.4K 对 61★、gencraft ai-music 668.4K 对 3★、uizze ios-design 420.1K 对 85★，防刷量均不收；designed-by-ai/skills 40★ 新面孔：1.6M install 对 40★、设计向，防刷量 + 章节不合双不收；larksuite/cli、microsoft/azure-skills、prisma/supabase/neon、stablyai/orca、llllllama/rigorpilot-skills、juliusbrussee/caveman、emilkowalski/skills 均为开发/办公/设计向、章节不合）；Trending（本周）仅见簇聚合、无库外新面孔（superpowers 各分叉、hyperframes、remotion、mattpocock、azure、prisma、higgsfield、cloudflare 均为已入库或淘汰先例）；skillhub.cn 首页缓存 2026-11-20，飙升榜首换为"全国电子印章互认平台"（46.9 万，政务电子签章），与五章节无关，详情页无 GitHub 源码链接无法交叉验证，0 收录；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索补位——公开信号：github.locker 动效榜 11-20（hyperframes 日增 +385、lemo-opuscar 19.5K、video-shotcraft 22K、openfilm 8.9K、onetake 4.3K、claude-animated-shorts 4.1K，均为本轮核验对象）；aipromptgeneer 10-13 病毒 Reel 五仓核查（HyperFrames/Lemo-Opuscar 库内已有、onetake 非商用、gbro Codex 向、ClaudeAnimationBase 非 skill）；theaileverage「5 Claude Skills for Viral Motion Graphic Reels」5 条全已对账无新收；cweto.cn「X 上学到的赚钱教程 65 条」（视频制作 15 条：Claude Code + Codex + Seedance 分工、Codex 自动化剪辑、Opus 5.5 代码视频，工具均库内已有；creator-style-kit 见观察）；fange-kb.cn Opus 5.5 资讯视频流程（creator-style-kit 18 套风格，见观察）；热度洞察一句话：代码出片正在分化出两条新路——卡通故事短片（claude-animated-shorts 4.5K★）与视频当网页写、Studio 精修（openfilm 8.9K★），而去 AI 味 unslop 半日再涨 523、hallmark 再涨 456 仍是全库最陡的需求线，last30days-skill 半日 +565 与 ffmpeg-skill 半日 +425 说明复盘/剪辑两条头部还在加速，短剧 skill drama-skills +344、cinecode +328 也在跟涨。
- 2026-11-20（20:43 档）：v5.5 追加 4 条（营销增长 3：nowork-studio/notfair-plugin 4282★ SEO/GEO 45 skills（AI 搜索可见度：ChatGPT/Claude/Perplexity 回答里的引用位，hotskills.dev 11 月营销榜第 12 位）；ericosiu/ai-marketing-skills 3862★ 增长实验引擎 + 销售管道 + 内容运营 45 skills（Single Grain 实战，hotskills 第 13 位，YouTube「9 GitHub Repos」收录）；aaron-he-zhu/aaron-marketing-skills 3181★ 120 skills 的 AI 营销部（7 条线 + 8 审计门，hotskills 第 14 位，YouTube「9 GitHub Repos」收录）；文案钩子 1：robpalmer99/claude-code-copywriting-skills 56★ 直复营销文案 8 skills（Schwartz/Hopkins/Ogilvy/Halbert 框架，CC-BY-4.0）），共 196 个 skills；星数刷新 53 项：mvanhorn/last30days-skill 70863→71487（+624，仍是全库单日最陡）、heydamir/unslop 18710→19286（+576）、Nutlope/hallmark 58096→58644（+548）、kajisho5/ffmpeg-skill 8403→8896（+493，11-14 的 5588 起七日 +3308，仍在爬升）、heygen-com/hyperframes 87076→87495（+419）、blader/humanizer 71310→71694（+384）、lemomo-ai/lemo-opuscar 18766→19144（+378）、anthropics/skills 197739→198095（+356）、larashero3-dotcom/lieflat-less-ai-tone 8085→8425（+340）、Jakeschincariol/instagram-agent-skill 7395→7697（+302）、Jakeschincariol/founder-skill 4152→4435（+283）、Jakeschincariol/youtube-agent-skill 6424→6662（+238）、AgriciDaniel/claude-seo 30959→31189（+230）、coreyhaines31/marketingskills 61535→61751（+216）、OpenMontageInc/OpenMontage 81777→81965（+188）、wheresryan22/anatomy 28259→28424（+165）、kaomei/stickman-video-director 7067→7227（+160）、Vincentwei1021/video-shotcraft 21685→21830（+145）、op7418/humanizer-zh 23335→23443（+108）、feichanggege/ecommerce-visual-copywriting-skill 1096→1179（+83）、irinabuht12-oss/marketing-skills 8259→8341（+82，早档回落已收复）、bradautomates/claude-video 21320→21398（+78）、remotion-dev/skills 7582→7655（+73）、alchaincyf/huashu-art-motion 7291→7351（+60）、op7418/guizang-ppt-skill 30134→30193（+59）、ComposioHQ/awesome-claude-skills 79902→79960（+58）、alchaincyf/nuwa-skill 38655→38705（+50）、alirezarezvani/claude-skills 30152→30202（+50）、nateherkai/herk-edit-kit 2953→3002（+49）、browser-use/video-use 31314→31362（+48）、kangarooking/cangjie-skill 13082→13130（+48）、JimLiu/baoyu-skills 27719→27759（+40）、eternityspring/shuohao-skills 6852→6888（+36）、nidhinjs/prompt-master 16155→16186（+31）、Vincentwei1021/video-talkcraft 2418→2449（+31）、zenstory-ai/oh-story-claudecode 8770→8797（+27）、dreammis/social-auto-upload 16718→16744（+26）、hardikpandya/stop-slop 19073→19094（+21）、Emily2040/seedance-2.0 8245→8262（+17）、helloianneo/ian-xiaohei-illustrations 13289→13306（+17）、KKKKhazix/khazix-skills 22416→22432（+16）、zubair-trabzada/geo-seo-claude 11778→11793（+15）、op7418/guizang-social-card-skill 8189→8203（+14）、moluyao/ai-talking-head-edit 60→70（+10）、dontbesilent2025/dbskill 11511→11518（+7）、mattypark/Motion-graphics-skill 78→85（+7）、RoverEva/eva-video-style 75→80（+5）、maxazure/video-editing-skill 215→216（+1）、nopefallacy/vertical-video-editing-skills 74→75（+1）、phileiny/h3-storyboard-skill 199→200（+1）、intincrab/blueprint 50→61（+11）、joeseesun/qiaomu-anything-to-notebooklm 6536 未变；1 回落：mikiarlo3/ai-copywriter 1210→1191（−19，连续两档回落）；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill/youtube-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向、day-trader-skill 日内交易决策类不收淘汰先例延续）；coleschaffer/dtc-copywriting-skills 30★ 44 个 DTC 文案 skills（MIT，RMBC 方法论）2026-04-13 后无推送、与新收 robpalmer99 同角度且更旧，不堆；zubair-trabzada/ai-marketing-claude 2936★（15 个营销 skills）2026-03-02 后无推送、与新收三条重叠，不堆；aaron-he-zhu/seo-geo-claude-skills 253★（aaron 的 SEO/GEO 分支）与新收 notfair 同角度，记观察；white0dew/XiaohongshuSkills 3621★ / autoclaw-cc/xiaohongshu-skills 2058★ 自动发布类封号风险先例延续、vivy-yi/xiaohongshu-skills 562★ 2026-01-23 后无推送、freestylefly 98★ 付费 API 包装、DeliciousBuding 43★ 均不收；skills.sh All Time 仍老面孔（find-skills 4.5M、grill-me 1.6M、hyperframes 簇库内已有；flowkit reddit-automation 1.5M 对 31★、runcomfy video-edit 451.1K 对 61★、gencraft ai-music 653.1K 对 3★、uizze ios-design 420.0K 对 85★，防刷量均不收；larksuite/cli、microsoft/azure-skills、prisma/supabase/neon、stablyai/orca、lllllllama/rigorpilot-skills 均为开发/办公向、章节不合）；Trending（本周）仅见簇聚合、无库外新面孔（beltsh/superpowers、higgsfield-ai、emilkowalski、autonnel 4.8K/liarjs 4.6K 均为已入库或淘汰先例）；skillhub.cn 首页飙升榜首仍为 suno AI 写歌音乐生成（页面缓存 2026-11-19），音乐生成非五章节且无 GitHub 源码链接无法交叉验证，0 收录；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索补位——hotskills.dev 11 月营销榜单（notfair 第 12 / ericosiu 第 13 / aaron 第 14 位）与 YouTube「9 GitHub Repos That Make Claude Disgustingly Good at Marketing」（ericosiu + aaron 收录）共同佐证“营销 skills 整库化”是需求侧热点；shmidt 11-08《Claude Money Roadmap》（25.7 万展示）8 条赚钱路线中“代码动效卖套餐（$500–1000/条）”与“Claude Motion 视频服务”两条与库内动效/视频章节对齐，无新仓；alyn.dev monetize skill 属库内 alirezarezvani 大包，不另立；热度洞察一句话：营销 skills 正在“整库化”——本轮三条新收全是 45–120 个 skills 的成套系统（GEO 引用位、增长实验、整支营销部），而非单个技巧，说明搞钱人群要的是“招一支 AI 营销部”而不是再多一个提示词；与此同时去 AI 味 unslop 一日再涨 576、hallmark 再涨 548 仍是全库最陡的需求线，last30days-skill 一日 +624 与 ffmpeg-skill 七日 +3308 说明“复盘/剪辑”两条头部还在加速。
- 2026-11-20（10:43 档）：v5.4 追加 1 条（视频生产：intincrab/blueprint 50★ 专利图纸风动画讲解（SKILL.md 10.4KB + craft.md 14.4KB + 21 个示例 + lint/导出脚本已核验；MIT；2026-11-17 新库，三日 22→50★，昨日观察转收录：同品类 Anatomy 已 28K★、公开搜索显示"代码/图纸风 How-it-works 动画讲解"为活跃需求线，风格与库内 Anatomy 的等距实物图不重叠）），共 192 个 skills；星数刷新 41 项（66 处来源行）：mvanhorn/last30days-skill 67682→70863（+3181，单日全库最陡）、nutlope/hallmark 57585→58096（+511）、heygen-com/hyperframes 86578→87076（+498）、op7418/humanizer-zh 22838→23335（+497）、anthropics/skills 197250→197739（+489）、bradautomates/claude-video 20831→21320（+489）、blader/humanizer 70854→71310（+456）、larashero3-dotcom/lieflat-less-ai-tone 7652→8085（+433）、lemomo-ai/lemo-opuscar 18360→18766（+406）、heydamir/unslop 18327→18710（+383）、alchaincyf/huashu-art-motion 6920→7291（+371）、kajisho5/ffmpeg-skill 8044→8403（+359，11-14 的 5588 起六日 +2815，仍在爬升，推送 2026-11-20）、alchaincyf/nuwa-skill 38302→38655（+353）、op7418/guizang-ppt-skill 29795→30134（+339）、vincentwei1021/video-shotcraft 21356→21685（+329）、agricidaniel/claude-seo 30692→30959（+267）、jakeschincariol/instagram-agent-skill 7130→7395（+265）、browser-use/video-use 31057→31314（+257）、coreyhaines31/marketingskills 61281→61535（+254）、kangarooking/cangjie-skill 12869→13082（+213）、openmontageinc/openmontage 81582→81777（+195）、eternityspring/shuohao-skills 6664→6852（+188）、kkkkhazix/khazix-skills 22254→22416（+162）、zenstory-ai/oh-story-claudecode 8609→8770（+161）、wheresryan22/anatomy 28128→28259（+131）、hardikpandya/stop-slop 18951→19073（+122）、kaomei/stickman-video-director 6952→7067（+115）、zubair-trabzada/geo-seo-claude 11687→11778（+91）、op7418/guizang-social-card-skill 8107→8189（+82）、helloianneo/ian-xiaohei-illustrations 13211→13289（+78）、remotion-dev/skills 7508→7582（+74）、composiohq/awesome-claude-skills 79830→79902（+72）、alirezarezvani/claude-skills 30080→30152（+72）、dontbesilent2025/dbskill 11447→11511（+64）、emily2040/seedance-2.0 8182→8245（+63）、jimliu/baoyu-skills 27686→27719（+33）、dreammis/social-auto-upload 16688→16718（+30）、nidhinjs/prompt-master 16133→16155（+22）、joeseesun/qiaomu-anything-to-notebooklm 6529→6536（+7）、moluyao/ai-talking-head-edit 50→60（+10）；1 回落：irinabuht12-oss/marketing-skills 8343→8259（−84，近多档首次回落）；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill/youtube-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向、day-trader-skill 日内交易决策类不收淘汰先例延续）；hariFED/howitworks 5★ 与 beriki770-ship-it/code-animations 5★ 均未达 20★ 硬线、记观察（与 blueprint 同属"图纸/代码风 How-it-works 动画讲解"品类，Anatomy 已 28K★ 佐证需求）；proseify.xyz anti-prose-slop 在 GitHub 查无对应仓库、autonnel/skills 404，仍只记信号；skills.sh All Time 仍老面孔（find-skills 4.4M、grill-me 1.6M、hyperframes 簇库内已有；flowkit reddit-automation 1.5M 对 31★、runcomfy video-edit 450.7K 对 61★、gencraft ai-music 637.8K 对 3★、uizze ios-design 419.9K 对 85★，防刷量均不收；新增簇 larksuite/cli、microsoft/azure-skills、prisma/supabase/neon、stablyai/orca、lllllllama/rigorpilot-skills 均为开发/办公向、章节不合）；Trending（本周）仅见簇聚合、无库外新面孔（beltsh/superpowers、higgsfield-ai、emilkowalski 等均为已入库或淘汰先例）；skillhub.cn 首页飙升榜首仍为 suno AI 写歌音乐生成（页面缓存 2026-11-18），音乐生成非五章节且无 GitHub 源码链接无法交叉验证，0 收录；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索补位——Creator Autopilot「10 Claude animation prompts」（2026-11-13，Fable 5.2 代码动画十风格）与 Anatomy/howitworks/code-animations 共同指向"动画讲解"需求线，无其他库外新仓；热度洞察一句话：新供给连续两档开张（moluyao 口播剪辑后接 blueprint 图纸风动画），但绝对数量仍稀缺，库的增长点继续是盯着头部仓的迭代——last30days-skill 单日 +3181 领跑、ffmpeg-skill 六日 +2815 仍在爬升，"剪辑"正在接过"生成"的接力棒。
- 2026-11-19（10:43 档）：v5.3 追加 1 条（视频生产：moluyao/ai-talking-head-edit 50★ 口播剪辑全套 SOP（脚本表→生成→剪气口粗剪→表格化反馈→剪映工程交付，SKILL.md 13.8KB 已核验；⚠️ LICENSE 为中文版权声明、非标准开源许可，版权归原作者「大师的AI小灶」所有；X 原帖 @dashiAIxz 2026-11-17，5.3 万浏览/1185 收藏）），共 191 个 skills；星数刷新 31 项（56 处来源行）：heydamir/unslop 17825→18327（+502，仍是全库最陡的需求线）、Nutlope/hallmark 56944→57585（+641）、heygen-com/hyperframes 86041→86578（+537）、anthropics/skills 196785→197250（+465）、lemomo-ai/lemo-opuscar 17880→18360（+480）、blader/humanizer 70413→70854（+441）、Vincentwei1021/video-shotcraft 21032→21356（+324）、AgriciDaniel/claude-seo 30422→30692（+270）、wheresryan22/anatomy 27892→28128（+236）、coreyhaines31/marketingskills 61059→61281（+222）、OpenMontageInc/OpenMontage 81370→81582（+212）、Jakeschincariol/instagram-agent-skill 6995→7130（+135）、Jakeschincariol/youtube-agent-skill 6309→6424（+115）、kaomei/stickman-video-director 6794→6952（+158）、phileiny/h3-storyboard-skill 198→199（+1）；kajisho5/ffmpeg-skill 7776→8044（+268，11-14 的 5588 起五日 +2456，仍在爬升，推送 2026-11-19）、dreammis/social-auto-upload 16642→16688（+46）、Jakeschincariol/founder-skill 4050→4152（+102）、remotion-dev/skills 7437→7508（+71）、ComposioHQ/awesome-claude-skills 79748→79830（+82）、alirezarezvani/claude-skills 30000→30080（+80）、nidhinjs/prompt-master 16111→16133（+22）、irinabuht12-oss/marketing-skills 8176→8343（+167）、joeseesun/qiaomu-anything-to-notebooklm 6524→6529（+5）、JimLiu/baoyu-skills 27645→27686（+41）、mattypark/Motion-graphics-skill 74→78（+4）；maxazure/video-editing-skill 211→215、RoverEva/eva-video-style 59→75（+16）、nopefallacy/vertical-video-editing-skills 72→74（+2）、nateherkai/herk-edit-kit 2845→2953（+108）、Vincentwei1021/video-talkcraft 2333→2418（+85）；0 回落；OpenMontage 标题与安装命令 owner 由 calesthio 修正为 OpenMontageInc（与已修正的来源行一致）；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill/youtube-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向淘汰先例延续、sergebulaev/linkedin-skills LinkedIn 场景淘汰先例延续、day-trader-skill 日内交易决策类不收）；Jaycheng1103/chatgpt-video-editing-skills 630★ 与库内 video-use 重叠不另立（v3.2 淘汰先例延续，2026-07-26 后无推送）；intincrab/blueprint 22★ 专利图纸风动画讲解（SKILL.md 10.1KB + craft.md 14.4KB + 21 个示例，MIT）记观察（刚过 20★ 硬线、仅 2 天新仓、无需求侧证据、风格偏技术图解）；znyupup/ai-video-editing-skill 186★ 与 maxazure 重叠先例延续、alisadiq-ai/favstash-ai-video-editing-skills 80★ 自动发布+商业服务依赖先例延续、6missedcalls/video-editing-skill 55★ 与 ffmpeg-skill/maxazure 重叠先例延续；新仓其余全 <20★（vossashtonai/gta6-clipper 13★、arcticloud/ai-stream-clipper 13★、Git-Agni/apple-app-review-skill 13★、Nyxera0x/simulator 13★ 等）；skills.sh All Time 仍老面孔（find-skills 4.4M、grill-me 1.6M、hyperframes 簇库内已有；flowkit reddit-automation 1.4M 对 31★、runcomfy video-edit 450.3K 对 61★、gencraft ai-music 622.6K 对 3★、uizze ios-design 419.8K 对 85★，防刷量均不收；pbakaus/impeccable 418.6K 对 111435★ 设计向淘汰先例延续、leonxlnx/taste-skill 设计向淘汰先例延续）；Trending（本周）新面孔：beltsh/superpowers ai-video-generation 29.1K（superpowers 又一分叉，开发向大包不收）、proseify.xyz anti-prose-slop 4.6K（去 AI 味散文向，GitHub 仅 0★，记信号）、autonnel 落地页/漏斗 skill 簇 1.2K（GitHub 8★ 未达硬线）、antibrow/liarjs 系反检测规避工具不收、iannuttall/seo 1.0K 与库内 claude-seo 重叠不堆，其余均为库内已有（hyperframes/remotion/higgsfield/hallmark/marketingskills）；skillhub.cn 首页飙升榜首换为 suno AI 写歌音乐生成（此前 ima-skills），音乐生成非五章节且详情页无 GitHub 源码链接无法交叉验证，0 收录；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索补位；公开信号：jxxy.net Claude Motion 五种赚钱路径（10-31，11-13 已记，Motion 仅 Team/Enterprise beta，Higgsfield Katana 无独立开源仓）、youmind Fable 5 月入 $9000 指南（Fable 5 + Whisper + ffmpeg + Remotion + Higgsfield + ElevenLabs 全链路，工具均库内已有，无新仓）、YouTube「Claude Code Can Now Clip ANY Video」（免费剪辑 skill 走 Skool 付费社群、无公开 GitHub 仓，无法星数交叉验证不收，记需求信号——长视频切竖屏仍是热门需求，库内已有 youtube-clipper/cutcraft/video-editing-skill 三条落点）；热度洞察一句话：口播剪辑终于等来中文实测 SOP——大师的AI小灶 5.3 万浏览教程两天内被整理成 50★ skill 入库，而去 AI 味 unslop 两日再涨 502、hallmark 再涨 641 仍是全库最陡的需求线，ffmpeg-skill 五日 +2456 说明“剪辑”正在接过“生成”的接力棒——连续四档 0 新收后首次开张，新供给仍稀缺，库的增长点继续从“收新仓”转向“盯着头部仓的迭代”
- 2026-11-17 晚档：v5.2 星数刷新专档（0 新增），共 190 个 skills；头部 15 仓 GitHub API 实测：heydamir/unslop 17304→17825（+521，仍是全库最陡的需求线）、anthropics/skills 196103→196785（+682）、Nutlope/hallmark 56189→56944（+755）、Vincentwei1021/video-shotcraft 20632→21032（+400）、heygen-com/hyperframes 85291→86041（+750）、wheresryan22/anatomy 27719→27892（+173）、lemomo-ai/lemo-opuscar 17314→17880（+566）、blader/humanizer 69942→70413（+471）、AgriciDaniel/claude-seo 30079→30422（+343）、OpenMontageInc/OpenMontage 81038→81370（+332）、coreyhaines31/marketingskills 60842→61059（+217）、Jakeschincariol/instagram-agent-skill 6834→6995（+161）、Jakeschincariol/youtube-agent-skill 6177→6309（+132）、kaomei/stickman-video-director 6636→6794（+158）、phileiny/h3-storyboard-skill 198 未变；另刷新 10 项：kajisho5/ffmpeg-skill 5588→7776（+2188，三日暴涨，IG“五大剪辑 skills”帖与多篇实测指南引流，推送时间 2026-11-18，仍在分钟级爬升）、dreammis/social-auto-upload 16548→16642（+94）、Jakeschincariol/founder-skill 3669→4050（+381）、remotion-dev/skills 7128→7437（+309）、ComposioHQ/awesome-claude-skills 79660→79748、alirezarezvani/claude-skills 29914→30000、nidhinjs/prompt-master 16068→16111、irinabuht12-oss/marketing-skills 8038→8176、joeseesun/qiaomu-anything-to-notebooklm 6522→6524、JimLiu/baoyu-skills 27548→27645、mattypark/Motion-graphics-skill 69→74；0 回落；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill/youtube-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向淘汰先例延续、sergebulaev/linkedin-skills LinkedIn 场景淘汰先例延续、day-trader-skill 日内交易决策类不收）；补充关键词（seedance / short drama / motion graphics / video editing / viral hooks / xiaohongshu）新命中全库内已有、重叠或未达硬线：robonuggets/alchaincyf/LeoYeAI（seedance 三仓）库内已有、xixihhhh/YvonneMovingon/muxia0396（短剧三仓）库内已有、znyupup/ai-video-editing-skill 183★ 与 maxazure 重叠先例延续、white0dew 3614★/autoclaw-cc 2050★ 自动发布类封号风险先例延续、freestylefly 98★ 付费 API 包装先例延续、DeliciousBuding 43★ 采集发布类不收、charlie947/motion-graphics-skills 709★（v4.8 观察先例延续，2026-10-11 后未更新）、Liamrjohnston/remotion-motion-graphics-skill 170★（Remotion 路由重叠观察先例延续）、imMamdouhaboammar/motion-graphics-skills 61★（LICENSE 未识别、疑似拼装观察先例延续）、mini20201314-crypto/xhs-ai-tools-writer 45★（2026-07-27 后零更新观察先例延续）、bytedance/agentkit-samples 492★（平台样品形态观察先例延续）、AokiFish/luca-skills 2★/timkoda/seedance-skill 10★/wwaa34682-lab 15★/Puhua-AI-Research 5★ 未达 star>20 硬线、awesome-short-drama-skills 2509★ 纯目录先例延续；新核验 1 项不收：worldwonderer/drama-skills 4409★ MIT（clelp.ai 11-17 视频榜单列出）——实测为 zenstory-ai/drama-skills（库内 v4.2 已收）的完整镜像：README 全文引用 zenstory-ai 品牌与安装命令、13 个 SKILL.md 与原仓一致、星数与推送时间（2026-11-16）与原仓完全相同，属重复镜像不另立；IG 信号：@david_knowsai 10-29“五大剪辑 skills”帖（Ghost Editor/FFmpeg/Higgsfield 动效/Claude Shorts/OpenMontage）均为库内已有概念，“Claude Shorts”对应 TakeOff-Team/claude-shortform-video-editor 仅 13★ 未达硬线、Ghost Editor 无公开仓库；@zachdoesai_ 10-18“5 Secret Video Editing Codes”同源（jakeschincariol-edit，库内已有）；skills.sh Trending（24h）新面孔：proseify.xyz anti-prose-slop（去 AI 味散文向，GitHub 仅 Dionisselami/proseify-plugins 0★，未达硬线，记信号——去 AI 味正在从 UI/文案扩到散文体）、vercel-labs/agent-browser 19.7K（dev 向）、flowkit website-builder 15.6K（dev 向）、autonnel 8★ 未达硬线、antibrow/liarjs 系反检测规避工具不收、juliusbrussee/caveman 与 emilkowalski/skills 均为 dev/设计向章节不合；All Time 仍老面孔（find-skills 4.4M、grill-me 1.6M、hyperframes 簇库内已有；flowkit reddit-automation 1.4M 对 31★、runcomfy video-edit 449.8K 对 61★、gencraft ai-music 607.7K 对 3★、uizze ios-design 419.6K 对 85★，防刷量均不收）；skillhub.cn 首页飙升榜首仍为 ima-skills（149.3万，OpenClaw 生态第二大脑向）、多引擎搜索 1107.9万，详情页无 GitHub 源码链接无法交叉验证，0 收录；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索补位；公开信号：日文 smart-eight.jp 11-03“视频制作·编辑 skills 14 选”全为库内已有（Remotion/HyperFrames/huashu-motion/animate/vibe-knowledge-film/claude-code-video-toolkit/video-use/motion-prompt/motion-graphics-skills/Higgsfield/ElevenLabs）；clelp.ai 11-17 视频榜单其余条目均为库内已有（video-shotcraft/rea-video/social-auto-upload）；aihustletracker 11-07“用 AI 做视频和音乐”方法指南无新仓；热度洞察一句话：去 AI 味仍是全库最陡的需求线（unslop 一日再涨 521、hallmark 再涨 755），而 ffmpeg-skill 三日 +2188 说明“剪辑”正在接过“生成”的接力棒——连续四档 0 新收，新供给仍在放缓，库的增长点继续从“收新仓”转向“盯着头部仓的迭代”
- 2026-11-16 晚档：v5.1 星数刷新专档（0 新增），共 190 个 skills；头部 15 仓 GitHub API 实测：heydamir/unslop 16797→17304（+507，仍是全库最陡的需求线）、anthropics/skills 195417→196103（+686）、Nutlope/hallmark 55553→56189（+636）、Vincentwei1021/video-shotcraft 20118→20632（+514）、heygen-com/hyperframes 84781→85291（+510）、wheresryan22/anatomy 27508→27719（+211）、lemomo-ai/lemo-opuscar 16817→17314（+497）、blader/humanizer 69506→69942（+436）、AgriciDaniel/claude-seo 29748→30079（+331）、OpenMontageInc/OpenMontage 80746→81038（+292）、coreyhaines31/marketingskills 60605→60842（+237）、Jakeschincariol/instagram-agent-skill 6646→6834（+188）、Jakeschincariol/youtube-agent-skill 6047→6177（+130）、kaomei/stickman-video-director 6467→6636（+169）、phileiny/h3-storyboard-skill 197→198（+1）；另刷新 6 项：ComposioHQ/awesome-claude-skills 79512→79660、alirezarezvani/claude-skills 29817→29914、nidhinjs/prompt-master 15981→16068、irinabuht12-oss/marketing-skills 7712→8038（+326）、joeseesun/qiaomu-anything-to-notebooklm 6513→6522、mattypark/Motion-graphics-skill 62→69；0 回落；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill/youtube-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向淘汰先例延续、sergebulaev/linkedin-skills LinkedIn 场景淘汰先例延续、day-trader-skill 日内交易决策类不收）；补充关键词（seedance / short drama / motion graphics）新命中全库内已有或未达硬线：charlie947/motion-graphics-skills 702★（13 skills，launch-video SKILL.md 仅 4.5KB 偏薄，与库内 Barty-Bart 同角度不堆，v4.8 观察先例延续）、Liamrjohnston/remotion-motion-graphics-skill 166★（Remotion 路由与库内官方条目重叠，v4.8 观察先例延续）、imMamdouhaboammar/motion-graphics-skills 58★（109 个 SKILL.md，LICENSE 未识别，半数网页设计向、疑似拼装，暂不堆）、timkoda/seedance-skill 10★ 未达硬线、wwaa34682-lab/novel-to-short-drama-skill 15★ 未达硬线、awesome-short-drama-skills 2451★ 纯目录先例延续；skills.sh All Time 实测仍老面孔（find-skills 4.4M、grill-me 1.6M、hyperframes 簇库内已有；flowkit reddit-automation 1.4M 对 31★、runcomfy video-edit 449.4K 对 61★、gencraft ai-music 592.6K 对 3★、uizze ios-design 419.5K 对 85★，防刷量均不收；新面孔 pbakaus/impeccable 413.3K install 对 111435★——设计词汇 skill，2026-10-30 淘汰先例延续不收、leonxlnx/taste-skill 设计向淘汰先例延续、stablyai/orca 与 microsoft/azure-skills 及 prisma/supabase/neon 均为 dev 向、llllllama/rigorpilot-skills 研究向，均章节不合）；skillhub.cn 飙升榜首仍为 ima-skills（148.5万，OpenClaw 生态第二大脑向，详情页无 GitHub 源码链接无法交叉验证，0 收录）；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索补位——公开信号：日文 Claude Code 副业 7 模式文章已更新（AI 音乐视频 YouTube 频道 9 月约 12.8 万日元，11-15 已记，无具体 skill 仓，记需求信号）、Leon Petrou「11 Second Edit」11 秒剪辑仍为 futurise.com 等候名单产品、无公开 GitHub 仓（11-16 待核查项闭环，不收）、Meta Edits 桌面版 + Claude MCP 教程所附「Reels Master Creator」skill 走 Skool 付费社群、无公开仓，不收；热度洞察一句话：去 AI 味仍是全库最陡的需求线（unslop 一日再涨 507、hallmark 再涨 636），而 anthropics 一日 +686 与 video-shotcraft +514 说明“官方大仓 + 看片拆片”两条头部还在加速——连续两档 0 新收，新供给正在变慢，库的增长点正在从“收新仓”转向“盯着头部仓的迭代”
- 2026-11-15 晚档：v5.0 星数刷新专档（0 新增），共 190 个 skills；头部 15 仓 GitHub API 实测：heydamir/unslop 16059→16797（+738，仍是全库最陡的需求线）、anthropics/skills 194661→195417（+756）、Nutlope/hallmark 55069→55553（+484）、Vincentwei1021/video-shotcraft 19650→20118（+468）、heygen-com/hyperframes 84374→84781（+407）、wheresryan22/anatomy 27337→27508、lemomo-ai/lemo-opuscar 16245→16817（+572）、blader/humanizer 69152→69506、AgriciDaniel/claude-seo 29406→29748、calesthio/OpenMontage 80513→80746（仓库已迁至 OpenMontageInc/OpenMontage，来源链接已同步修正）、coreyhaines31/marketingskills 60354→60605、Jakeschincariol/instagram-agent-skill 6469→6646、Jakeschincariol/youtube-agent-skill 5935→6047、kaomei/stickman-video-director 6315→6467、phileiny/h3-storyboard-skill 197 未变；0 回落；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill/youtube-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向淘汰先例延续、sergebulaev/linkedin-skills LinkedIn 场景淘汰先例延续、day-trader-skill 日内交易决策类不收）；补充关键词（video editing / short drama / motion graphics / copywriting / seedance）新命中全 ≤3★ 未达 star>20 硬线；观察仓：bytedance/agentkit-samples 489★（火山 AgentKit 官方样品库，新增实测：byted-bp-seedance-viral-creative-rewrite-skill 的 SKILL.md 真实完整、模板视频+产品图改写广告视频、带确认门与成本预警，但整库 100+ skills+教程共用 489★、热度无法归因到单个 skill，且为平台样品形态，观察先例延续不收）、imMamdouhaboammar/motion-graphics-skills 57★（109 个 SKILL.md，LICENSE 未识别，半数网页设计向、疑似拼装，与 v4.8 三条重叠，暂不堆）、mini20201314-crypto/xhs-ai-tools-writer 45★（2026-07-27 后零更新，暂不收）、AokiFish/luca-skills 2★ 未达硬线、renoise-ai/renoise-skills 本轮实测已 404（观察关闭）；skills.sh Trending 实测：新面孔 iannuttall/seo 628★（11-13 已评估：Search Console 真实数据 SEO，MCP/CLI 为主，与库内 claude-seo 重叠不堆）、dietrichgebert/ponytail 191504★（dev 向）、wind-alice/alicemarket 160★（金融数据 MCP，无 LICENSE，章节不合）、llllllama/rigorpilot-skills 486★（研究向）、autonnel/autonnel-skills 8★ 未达硬线、qu-skills/superpowers 4★ 未达硬线，其余仍为老面孔（gencraft 15.5K install 对 3★、flowkit reddit-automation 15.4K 对 31★、uizze 对 85★，防刷量均不收；hyperframes/remotion/mattpocock/hallmark/marketingskills 库内已有）；skillhub.cn 飙升榜：ima-skills 144.2万、多引擎搜索 1103.6万，视频全能创作 164.5万继续涨但详情页无 GitHub 源码链接无法交叉验证，0 收录；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索补位——公开信号：justinmckelvey 11-12 Claude Motion vs Claude Code + Remotion 对照（11-14 已记，Motion 仅 Team/Enterprise beta，Remotion 路线库内已有）、Nilavil Pro Video Editor 付费 skill（₹2,999、无公开仓，11-14 已记）、jxxy.net 房产经纪人六 skill 流水线（11-13 已记，私有分发）、freakyjolly「Claude Skills for YouTube：10 Free SKILL.md」（频道简报/选题/脚本/钩子/SEO/缩略图/Shorts 改写等 10 个，站内下载、无 GitHub 仓无法星数交叉验证，且与库内 youtube-agent-skill 重叠，不收）、Leon Petrou「my-reel」11 秒剪辑 skill stack（11-13 发帖、11-16 上线，未见公开仓，待上线后核查）、日文 Claude Code 副业 7 模式（AI 音乐视频 YouTube 频道实测月 6–8 万日元、2026 年 8 月首破 10 万日元，Suno+fal.ai+Filmora 工作流，无具体 skill 仓，记需求信号——音乐 MV 频道仍是可验证的变现路径，库内已有 makevoid/mv-director 两条落点）、Facebook Higgsfield /shorts-studio 推广帖（Higgsfield 官方 skills 库内已有）；热度洞察一句话：去 AI 味仍是全库最陡的需求线（unslop 一日再涨 738、hallmark 再涨 484），而 video-shotcraft 一天 +468 与 lemo-opuscar +572 说明“先看片再拆片”和“代码出片”的头部还在加速——但本轮 0 新收也说明，新供给正在变慢，库的增长点正在从“收新仓”转向“盯着头部仓的迭代”
- 2026-11-14 晚档：v4.9 星数刷新专档（0 新增），共 190 个 skills；全库 160 仓 GitHub API 实测，158 处来源行星数刷新；下架 1 条：jimliu/baoyu-design（仓库 404，安装命令已失效，按“装上就能用”下架，历史日志保留收录记录；同作者 JimLiu/baoyu-skills 伞库仍在，⭐27548）；涨幅前列：anthropics/skills 193731→194661（+930）、lemomo-ai/lemo-opuscar 15330→16245（+915）、blader/humanizer 68448→69152（+704）、Nutlope/hallmark 54553→55069（+516）、calesthio/OpenMontage 80040→80513（+473）、kaomei/stickman-video-director 5860→6315（+455）、Vincentwei1021/video-shotcraft 19217→19650（+433）、heygen-com/hyperframes 83980→84374（+394）、coreyhaines31/marketingskills 59986→60354（+368）、heydamir/unslop 15703→16059（+356，仍是全库最陡的需求线之一）、AgriciDaniel/claude-seo 29089→29406（+317）、kajisho5/ffmpeg-skill 5308→5588（+280）、irinabuht12-oss/marketing-skills 7453→7712（+259）、Jakeschincariol/instagram-agent-skill 6216→6469（+253）、Jakeschincariol/founder-skill 3432→3669（+237）、Jakeschincariol/youtube-agent-skill 5715→5935（+220）、remotion-dev/skills 6911→7128（+217）；仅 1 项回落：gnipbao/codex-whiteboard-video-skill 351→350（-1）；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill/youtube-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向淘汰先例延续、sergebulaev/linkedin-skills LinkedIn 场景淘汰先例延续、day-trader-skill 日内交易决策类不收）；补充关键词 8 组：`claude skill video editing` 最高 0★、`short drama skill` 全库内已有或 <20★、`viral hooks skill` rediumvex 库内已有仅刷新（125→130）、`claude skill marketing` 最高 4★、`seedance skill` robonuggets/alchaincyf/LeoYeAI 库内已有、`motion graphics skill` Barty-Bart/Mort1d/mattypark 库内已有仅刷新、`claude skill copywriting` 0 结果、`claude skill xiaohongshu` 仅 45★ 新仓（见观察）；记观察：imMamdouhaboammar/motion-graphics-skills 55★（109 个 SKILL.md、64 skills、7 条成片，LICENSE 文件存在但 SPDX 未识别；半数 skill 为网页设计向、与 taste-skill 大量同名疑似拼装，动效角度与 v4.8 三条 + charlie947 观察重叠，暂不堆）、mini20201314-crypto/xhs-ai-tools-writer 45★ MIT（小红书 AI 工具测评写作流，SKILL.md 6.2KB + 标题公式/违禁词/质检 refs 真实，但 2026-07-27 后零更新、小红书写作角度库内已多条覆盖，暂不收）；淘汰：Vincentwei1021/mg-styles-15 3532★ 仍 0 个 SKILL.md、风格画廊形态淘汰先例延续（10-19 记过，1336→3532）；patch-gg/pixelfx 游戏 VFX 向章节不合淘汰先例延续（11-10 实测 6699★）；appariciojunior/video-editor-skills CC BY-NC 非商用 + 需付费 DaVinci 不收先例延续；designed-by-ai/skills 35★（skills.sh Trending 首位 design-mobile-apps）设计向章节不合；autonnel 8★/revnu-app 2★ 仍未达 star>20 硬线；skills.sh All Time/Trending 仍老面孔（find-skills 4.4M、grill-me 1.6M、hyperframes 簇库内已有；flowkit reddit-automation 1.4M 对 31★、runcomfy video-edit 448.5K 对 61★、gencraft ai-music 562.3K 对 3★、uizze ios-design 419.2K 对 85★，防刷量均不收；higgsfield-ai 簇库内已有；antibrow/liarjs 系反检测规避工具不收）；skillhub.cn 飙升榜：视频全能创作 163.9万（10-29 的 135.4万继续涨）、视频号爆款短视频拆解付费版 103.6万、ima-skills 143.1万、多引擎搜索 1102.8万，详情页无 GitHub 源码链接无法交叉验证，0 收录；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索补位；公开信号：@DDJCXX 11-02“8 个视频 Skills”帖 8 条已全部对账（mg-styles-15/huashu-motion/motion-prompt/vibe-knowledge-film/story-studio/cth9191-animate 库内已有或淘汰、patch-gg/pixelfx 游戏向、appariciojunior 非商用，均无新收）、@yanchuanlab 11-01 AI 短剧“燃爆公式”长文（Opus 5.5 + Claude Code 手搓短剧方法论、无新仓库，短剧需求信号）、justinmckelvey 11-12 Claude Motion vs Claude Code + Remotion 剪辑对照（Motion 仅 Team/Enterprise beta、不碰实拍素材，Remotion 路线库内已有）、Nilavil Pro Video Editor 付费 skill（₹2,999、无公开仓库不收）、SGON.AI 11-05 编剧插件（201 条规则、mozg-video-plugins 套件，GitHub 搜不到公开仓无法核验不收）、jxxy.net 房产经纪人六 skill 频道流水线（11-13 已记，私有课程分发无公开仓）、freeaitool Claude Code + Seedance 低成本工作流（方法论文章无新仓）；热度洞察一句话：去 AI 味仍是全库最陡的需求线（unslop 一日再涨 356、hallmark 再涨 516），而 lemo-opuscar 一日 +915 与 OpenMontage +473 说明“代码出片”的头部正在加速拉开身位——但本轮 0 新收也说明，视频 skill 的新供给正在变慢，库的增长点正在从“收新仓”转向“盯着头部仓的迭代”
- 2026-11-13 晚档：v4.8 追加 3 条（视频生产 3：Barty-Bart/motion-graphics 1250★ SaaS 产品演示/讲解片（6 个 skills，三档讲解片+动态 B-roll+物体分离+音效，相机运镜讲故事、真实 UI 重建、绝不编造数据，SKILL.md 21.7KB 已核验，MIT）、Mort1d/motion-graphics-skills 80★ Showreel 级宣传片+原创配乐（画面与音乐共用节拍网格、每条片子现作现配、审片到 8 分以上再渲染，SKILL.md 35.3KB 已核验，LICENSE 文件为 MIT 文本）、mattypark/Motion-graphics-skill 57★ 导演全流程（预检→配音稿→用户回传 MP3→代码画 2D/3D 动效→口播剪辑/字幕/音效设计→-14 LUFS 本地渲染，SKILL.md 53.6KB 已核验，暂无 LICENSE，README 内安装命令旧 owner 名已失效、已按现 owner 修正）），共 191 个 skills；星数刷新 9 项：heydamir/unslop 15181→15703（+522，仍是全库最陡的需求线）、Nutlope/hallmark 54053→54553（+500）、heygen-com/hyperframes 83477→83980、AgriciDaniel/claude-seo 28718→29089、wheresryan22/anatomy 26960→27145、Vincentwei1021/video-shotcraft 19011→19217、nateherkai/herk-edit-kit 2796→2823、Hype-yolo/claude-motion-skill 86→93、elevenlabs/skills 559→561；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向淘汰先例延续、sergebulaev/linkedin-skills LinkedIn 场景淘汰先例延续、day-trader-skill 日内交易决策类不收）；补充关键词：`motion graphics skill`：Barty-Bart 1250★/Mort1d 80★/mattypark 57★ 即本轮收录；charlie947/motion-graphics-skills 670★ MIT（13 skills，launch-video SKILL.md 仅 4.5KB 偏薄，与新收 Barty-Bart 同角度不堆，记观察）、Liamrjohnston/remotion-motion-graphics-skill 163★ MIT（Remotion 路由与库内官方条目重叠，记观察）、guigulaoshi/music-video-director-skill 73★ MIT（skill.md 小写+自研 mvd CLI，内容真实，但与库内 Yari-tuber/mv-director 及 makevoid 音乐 MV 角度重叠，记观察）；`video director skill`：其余全 ≤9★ 未达硬线；`claude skill video`：Jane-xiaoer 237★ 库内已有仅刷新，其余全 ≤6★ 未达硬线；`video editing skill`：Jaycheng1103/znyupup/6missedcalls 重叠先例延续、favstash 自动发布+商业服务依赖先例延续、RoverEva/eva-video-style 库内已有；`short drama skill`：awesome-short-drama-skills 2288★ 纯目录先例延续、YvonneMovingon/xixihhhh/muxia0396 库内已有、wwaa34682-lab 15★ 未达硬线；`seedance skill`：robonuggets/alchaincyf/LeoYeAI 库内已有，其余 <20★；`claude skill marketing`：最高 4★，无候选；`claude skill hooks`：命中均为 Claude Code 开发向 hooks，非视频钩子；`minimax skill`：silingyuan0 23★ 久未更新且无 LICENSE 不收、nullpond 分析仓非 skill 不收；`xiaohongshu skill`：white0dew 3600★/autoclaw-cc 2042★ 自动发布类封号风险先例延续、vivy-yi 547★ 库内已有、freestylefly 98★ 付费 API 包装先例延续、DeliciousBuding 43★ 采集发布类不收、kiki-lgtm-dot 25★ 库内已有；`claude-motion`：video-shotcraft/anything2explainer/drama-skills 库内已有仅刷新；JimLiu/open-artifacts 6421★（Claude Design 本地化 UI 出图，设计向章节不合，记观察）；iannuttall/seo 627★（Search Console 真实数据 SEO，MCP/CLI 为主，与库内 claude-seo 重叠，记信号不堆）；nextlevelbuilder/ui-ux-pro-max-skill 149131★（UI/UX 设计向章节不合，记观察）；dietrichgebert/ponytail 190405★（dev 向）；wind-alice/alicemarket 158★（金融数据 MCP，无 LICENSE，章节不合）；skills.sh All Time 实测仍老面孔（find-skills 4.4M、grill-me 1.5M、hyperframes 簇库内已有；flowkit reddit-automation 1.4M 对 31★、runcomfy video-edit 448.2K 对 61★、gencraft ai-music 547.1K 对 3★、uizze ios-design 419.1K 对 85★，防刷量均不收；新面孔 nextlevelbuilder/ui-ux-pro-max-skill 450.7K 设计向、vercel-labs/agent-skills/supabase/prisma/google/agents-cli/neondatabase 均为 dev 向、larksuite/cli 飞书办公向，均章节不合）；skills.sh Trending（24h）：design-mobile-apps 22.5K 设计向、website-builder flowkit 14.4K 开发向、gencraft image-to-video 14.1K/video-edit 13.9K 对 3★ 刷量嫌疑延续、twitter-automation 7.9K（superpowers 分叉，X 自动化有封号风险不收）；新面孔 autonnel 8★ 未达硬线（落地页/漏斗转化 skill 簇，待长星再议）、revnu-app 2★ 未达硬线（冷邮件/LinkedIn 获客自动化，兼有群发合规风险，记观察）、antibrow/liarjs 系反检测浏览器规避工具不收、ponytail dev 向；skillhub.cn 首页飙升榜未变（ima-skills 135.6万、多引擎搜索 1096.5万，仍为搜索/知识管理类；视频号爆款短视频拆解付费版 102.2万，详情页无 GitHub 源码链接无法交叉验证，0 收录）；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索补位；公开信号：jxxy.net 两篇（Claude Motion 五种赚钱路径 10-31，已记；房产经纪人 Claude Skills 六件套运营 YouTube 频道 11-09：频道搭建/选题/脚本/SEO/二次分发六 skill 流水线，月省 3 万美元人力为作者自述，skills 为课程私有分发、无公开 GitHub 仓，不收录，记需求信号——“频道运营整套 skill 化”正在成为个体获客的新打法）、日文 note 短视频剪辑代行接单 skill（付费 note、无开源仓，11-11 已记）；热度洞察一句话：代码动效正在从“一种风格”长成“整条产品线”——讲解片、宣传片、导演全流程三条新收全是“给个链接或一句 brief 就能交片”的供给，而去 AI 味 unslop 一天再涨 522、hallmark 再涨 500，双双仍是全库最陡的需求线
- 2026-11-12 晚档：v4.7 追加 3 条（视频生产 3：nateherkai/herk-edit-kit 2796★ 口播剪辑全套（15 个 skills，逐字稿剪辑+去静音/去口误+短视频钩子收尾+406 张动效卡片，SKILL.md 1.6–21.7KB 已核验）、elevenlabs/skills 559★ 官方配音/音效/音乐/翻译全家桶（12 个 skills，90+ 语言配音+多语言配音保留原声，SKILL.md 4.5–14.2KB 已核验）、Hype-yolo/claude-motion-skill 86★ 案例辅助代码动画（47 套开源动画源码+可编辑场景/物件包，SKILL.md 12.1KB 已核验，v0.4.0-beta.1 公测版）），共 188 个 skills；星数刷新 120 项（全库来源行实测，共 149 处）：Nutlope/hallmark 53469→54053（+584）、heydamir/unslop 14598→15181（+583），双双仍是全库最陡的需求线；涨幅前列：anthropics/skills 193198→193731、heygen-com/hyperframes 82972→83477、AgriciDaniel/claude-seo 28297→28718、blader/humanizer 68028→68448、lemomo-ai/lemo-opuscar 14941→15330、calesthio/OpenMontage 79729→80040、kaomei/stickman-video-director 5620→5860、Vincentwei1021/video-shotcraft 18794→19011、kajisho5/ffmpeg-skill 5099→5308、coreyhaines31/marketingskills 59798→59986、wheresryan22/anatomy 26772→26960、Jakeschincariol/instagram-agent-skill 6047→6216、Jakeschincariol/founder-skill 3292→3432、konlu/story-studio 856→974、sarpstar/cinecode 2225→2343、Jakeschincariol/youtube-agent-skill 5599→5715、op7418/Humanizer-zh 22602→22703；0 回落；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser 开发向、SnailSploit 安全向、replica-skill 开发向淘汰先例延续、sergebulaev/linkedin-skills LinkedIn 场景淘汰先例延续、day-trader-skill 日内交易决策类不收）；补充关键词：`claude-motion`：video-shotcraft/baoyu-design/drama-skills/mg-styles-15/anything2explainer 库内已有仅刷新，herk-edit-kit 与 claude-motion-skill 即本轮收录；`claude skill video`：Jane-xiaoer/claude-skill-video-transcribe 237★ 库内已有仅刷新，其余全 ≤6★ 未达硬线；`claude-code skill marketing`：最高 8★，无候选；`agent skills video editing`：0 结果；`claude skill copywriting`：0 结果；`claude skill hooks`：命中均为 Claude Code 开发向 hooks，非视频钩子；skills.sh All Time 实测仍老面孔（find-skills 4.3M、grill-me 1.5M、hyperframes 簇库内已有；flowkit reddit-automation 1.4M 对 31★、runcomfy video-edit 447.8K 对 61★、gencraft ai-music 533.3K 对 3★、uizze ios-design 419.0K 对 85★，防刷量均不收；新面孔 lark 簇（飞书办公向）、microsoft/azure-skills（开发运维向）、juliusbrussee/caveman（开发工作流向）、leonxlnx/taste-skill 114371★（网页设计品味向，设计向淘汰先例延续）、emilkowalski/skills 56449★（网页动效/设计向，设计向淘汰先例延续）、llllllama/rigorpilot-skills（研究向）、stablyai/orca（开发向）均章节不合；101-skills/superpowers 1.0M 对 23★、qu-skills/superpowers 714.7K 对 4★，防刷量不收）；skillhub.cn 首页飙升榜：ima-skills 135.6万、多引擎搜索 1096.5万，仍为搜索/知识管理类；新面孔「视频号爆款短视频拆解（付费版：全能）」102.2万为付费 skill、无 GitHub 源码链接无法交叉验证，0 收录；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索补位；公开信号：Instagram 三条「5–9 个 Claude 视频剪辑 skills」Reels（10-28/29/30，最高 7.5K 赞/11K 评论）推 Ghost Editor/Claude Shorts/CutPro/ManyMotions/BlitzReels/VideoDB/IT Reelsmaker，GitHub 实测均无开源 skill 仓（ghost-editor/claude-shorts/cutpro/video-cleanup 0 结果；manymotions 仅 Manus/Cursor 插件 0★；blitzreels/agent-skills 4★ 未达硬线），记需求信号——“把 raw 口播交给 Agent 出成片”是当前最热的剪辑需求，herk-edit-kit 即该需求的开源落点；Claude Motion 五种赚钱路径长文（jxxy.net，10-31）：Claude Motion + Higgsfield Katana 批量产广告/日更 Reels/发布会视频/剪辑悬赏/全自动营销，Higgsfield 官方 skills 库内已有，Katana 无独立开源仓；热度洞察一句话：剪辑正在从“生成”卷向“代行”——把 raw 口播丢给 Agent、按逐字稿剪完出成片，三条新收全是“让 Agent 替你干完剪辑/配音/动画最后一公里”的供给，而去 AI 味 unslop 一天再涨 583、hallmark 再涨 584，双双仍是全库最陡的需求线
- 2026-11-11 晚档：v4.6 追加 4 条（视频生产 3：sarpstar/cinecode 2225★ 代码拍电影（Quick≤3 分钟/Film 六道门，-14 LUFS 母带，SKILL.md 32.8KB 已核验）、Tejashmakwana/motionmaxxing 1542★ 动效导演（53 个专业复刻逐帧量出的节拍+六道脚本门，SKILL.md 20.6KB 已核验）、bradautomates/claude-video 20564★ /watch 看片（抽帧+字幕+Gemini 整条看，skills/watch/SKILL.md 17.2KB 已核验）；去 AI 味 1：conorbronsdon/avoid-ai-writing 5586★ 英文去 AI 味审计+改写（detect 只审计、收敛迭代、四种人声，SKILL.md 33.3KB 已核验，⚠️ 规则按英文校准）），共 185 个 skills；星数刷新 134 项（全库来源行实测，共 163 处）：heydamir/unslop 13814→14598（+784，仍是全库最陡的需求线）；涨幅前列：lemomo-ai/lemo-opuscar 13728→14941、kaomei/stickman-video-director 4589→5620、calesthio/OpenMontage 78721→79729、Nutlope/hallmark 52678→53469、heydamir/unslop 13814→14598、anthropics/skills 192417→193198、Jakeschincariol/founder-skill 2583→3292、heygen-com/hyperframes 82359→82972、AgriciDaniel/claude-seo 27741→28297、coreyhaines31/marketingskills 59254→59798、wheresryan22/anatomy 26275→26772、kangarooking/cangjie-skill 12288→12762、larashero3-dotcom/lieflat-less-ai-tone 6931→7388、op7418/Humanizer-zh 22170→22602、kajisho5/ffmpeg-skill 4674→5099；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser/gamedev-skills 开发向、SnailSploit 安全向、replica-skill 开发向淘汰先例延续、sergebulaev/linkedin-skills LinkedIn 场景淘汰先例延续、day-trader-skill 日内交易决策类不收）；公开信号：Nelson「5 free Claude Code skills for making content」（watch/impeccable/HyperFrames/embedded-captions/avoid-ai-writing，2026-10-20）：watch 与 avoid-ai-writing 本轮按 API 实测核验后收录；impeccable 108366★ Apache-2.0 设计词汇 skill，设计向淘汰先例延续（10-30 已记 95567★，两周再涨 1.3 万仍是设计需求信号）；YouTube「12 Free Claude Skills That Turn It Into a Video + 3D Studio」12 条中 4 条库内已有（HyperFrames/Remotion/OpenMontage/Anatomy），motionmaxxing 即本轮收录，余下 GSAP 18316★（greensock/gsap-skills 官方，网页动效向章节不合）、Blender MCP/Blender skills/Dream loop/Three.js/3dviz 均为 3D/开发向记观察；cinecode 中文报道（babadidi，11 月 3 日建仓、MIT、中文 README 自带）与本轮 API 实测一致；注：11-09 导演库记为 Ryrenz/cinecode，实测该路径 404，以 sarpstar/cinecode 为准，导演库条目待其档校正；日文 note「Claude 短视频编辑代行 skill」（月 5 万日元=3000 日元×21 本或 5000 日元×13 本逆算，SKILL.md 3319 字 9 步）为付费 note 形态、无开源仓，记需求信号不收录——“接单前（选案/写稿/议价）比剪辑本身更缺工具”是剪辑代行变现的关键洞察；补充关键词：`claude skill video`：Jane-xiaoer/claude-skill-video-transcribe 237★ 库内已有仅刷新（无 LICENSE、2026-04-21 后未推送），其余全 ≤6★ 未达硬线；`claude-code skill marketing`：最高 8★，无候选；`agent skills video editing`：0 结果；skills.sh All Time 实测仍老面孔（find-skills 4.3M、grill-me 1.5M、hyperframes 簇库内已有；flowkit reddit-automation 1.3M 对 31★、runcomfy video-edit 447.3K 对 61★、gencraft ai-music 518.9K 对 0★、uizze ios-design 418.8K 对 85★，防刷量均不收；新面孔 lark 簇（飞书办公向）、microsoft/azure-skills（开发运维向）、juliusbrussee/caveman（开发工作流向）、leonxlnx/taste-skill 簇（设计向）、llllllama/rigorpilot-skills（研究向）、stablyai/orca（开发向）均章节不合；prime-skills/runcomfy kling-3-0 420.6K 对 61★ 同仓防刷量不收）；skillhub.cn 首页飙升榜未变（ima-skills 119.2万、多引擎搜索 1083.7万，仍为搜索/知识管理类，无视频/营销新面孔），详情页无 GitHub 源码链接无法交叉验证，0 收录；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索补位；热度洞察一句话：代码出片正在从“一种风格”长成“整套片场”——一句话拍电影、按实测节拍做动效、让 Claude 先看片再拆片，四条新收全是“把导演手艺变成可复用的 skill”，而去 AI 味 unslop 两天再涨 784 仍是全库最陡的需求线
- 2026-11-10 晚档：v4.5 追加 6 条（视频生产 5：alchaincyf/huashu-motion 2612★ 商业级产品宣传片（说一句出片、指着画面改，SKILL.md 27.2KB 已核验）、HeyChengC/vibe-knowledge-film 1228★ 抖音 Vibe 知识大赏无旁白知识短片（夜曲/寓言双画风、代码逐帧画，SKILL.md 16.1KB 已核验，LICENSE 文件为 MIT 文本）、cth9191/animate 1737★ 代码做动画短片（7 套风格+故事语法+节拍卡点，SKILL.md 18.2KB 已核验）、oil-oil/oil-cover 294★ 视频封面（真实选帧+小红书 3:4/B 站 4:3/16:9 三画幅，SKILL.md 17.3KB 已核验，LICENSE 文件为 MIT 文本）、Yari-tuber/mv-director 69★ 音乐 MV（分轨+逐字对齐约 0.1 秒+卡点渲染自审，SKILL.md 10.2KB 已核验）；提示词 1：showheyohtaki/motion-prompt 1931★ 运镜/动效名词库（192 个名字配动图+五语，pick/search/get CLI，SKILL.md 14.7KB 已核验）），共 181 个 skills；星数刷新 20 项：heydamir/unslop 12807→13814（+1007，仍是全库最陡的需求线）、Nutlope/hallmark 51853→52678、heygen-com/hyperframes 81749→82359、Vincentwei1021/video-shotcraft 18213→18504、alchaincyf/huashu-art-motion 6404→6705、konlu/story-studio 787→848、YvonneMovingon/short-drama-skills 98→100、maxazure/video-editing-skill 207→209、nopefallacy/vertical-video-editing-skills 67→70、pycodebr/heditor 103→114、ComposioHQ/awesome-claude-skills 79077→79231、alirezarezvani/claude-skills 29493→29605、nidhinjs/prompt-master 15732→15810、irinabuht12-oss/marketing-skills 7036→7187、joeseesun/qiaomu-anything-to-notebooklm 6483→6490、Jakeschincariol/instagram-agent-skill 5541→5857、Jakeschincariol/youtube-agent-skill 5177→5469、anthropics/skills 189750→192417、blader/humanizer 67159→67604、Emily2040/seedance-2.0 8094→8134；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu/instagram-agent-skill 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser/gamedev-skills 开发向、SnailSploit 安全向、replica-skill 开发向淘汰先例延续、sergebulaev/linkedin-skills LinkedIn 场景淘汰先例延续、day-trader-skill 日内交易决策类不收）；公开信号：X @DDJCXX 11 月 2 日“8 个视频 Skills”帖（mg-styles-15 约 2700★/huashu-motion 约 1900★/motion-prompt 约 960★/vibe-knowledge-film 约 830★/story-studio 约 550★/video-editor-skills 约 370★ + patch-gg/pixelfx + cth9191/animate，本轮按 API 实测核验后收录 5 条）；patch-gg/pixelfx 6699★ MIT（SKILL.md 真实，244 个代码像素特效）游戏向章节不合淘汰先例延续（11-01 记过，1503→6699 九天 4.5 倍仍是游戏 VFX 需求信号）；Vincentwei1021/mg-styles-15 3401★ 仍无 SKILL.md、风格画廊形态淘汰先例延续（10-19 记过，1336→3401）；appariciojunior/video-editor-skills 435★ CC BY-NC 4.0 非商用许可 + 需付费 DaVinci，按 onetake 非商用淘汰先例不收；vargHQ/skills 25★ MIT（73 个视频 skill、77 个 SKILL.md 均约 10KB 真实，UGC 广告方法含 FTC 合规门）产品绑定型不收（生成走 varg API 付费积分，narratorai/openchatcut 先例延续），记观察；haidrrrry/claude-remotion-skill 934★ MIT 与库内 remotion-dev 官方条目 + video-shotcraft 角度重叠记观察；OSideMedia/higgsfield-ai-prompt-skill 893★ MIT 与库内 higgsfield-ai 官方 8 件套重叠待差分核查记观察；补充关键词：`video editing skill`：Jaycheng1103/znyupup/6missedcalls 重叠先例延续、favstash 自动发布+商业服务依赖先例延续；`short drama skill`：awesome-short-drama-skills 2169★ 纯目录先例延续、YvonneMovingon/xixihhhh/muxia0396 库内已有；`seedance skill`：robonuggets/alchaincyf/LeoYeAI 库内已有，其余 <20★；`minimax skill`：silingyuan0 23★ 久未更新且无 LICENSE 不收、nullpond 分析仓非 skill 不收；`hook skill`：命中均为 Claude Code 开发向 hooks，非视频钩子；zhuyansen/awesome-claude-video-skills 1880★ 纯目录不收（其端到端实测表仍是信号源）；skills.sh All Time 实测仍老面孔（find-skills 4.3M、grill-me 1.5M、hyperframes 簇库内已有；flowkit reddit-automation 1.3M 对 31★、runcomfy video-edit 446.9K 对 61★、gencraft ai-music 504.4K 对 0★、uizze ios-design 418.7K 对 85★，防刷量均不收；新面孔 lllllllama/rigorpilot-skills 研究向、pbakaus/impeccable 设计向、stablyai/orca 开发向均章节不合）；skillhub.cn 首页飙升榜仍无视频/营销新面孔（ima-skills 119.2万、多引擎搜索 1083.7万，详情页无 GitHub 源码链接无法交叉验证，0 收录）；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索补位；热度洞察一句话：视频 skill 正在从“拼生成”卷向“拼交付体验”——指着画面改、风格帧先确认、封面三画幅一次出、运镜先翻词典再提需求，本轮六条新收全是“让改稿和对齐变便宜”的供给，而去 AI 味 unslop 一天再涨 1007 仍是全库最陡的需求线
- 2026-11-09 晚档：v4.4 追加 4 条（视频生产 4：digitalsamba/claude-code-video-toolkit 2495★ 一句话成片（SKILL.md 32.8KB，job/session 双路线，开源模型按云成本几分钱，Agent Skills Hub 端到端实测 4/4）、vincentsch/explainroo 1170★ 零成本讲解视频（本地 Kokoro 配音+Whisper 对时+画布渲染，SKILL.md 12.2KB，中文支持，npx 直跑，实测出片最快 2.0 分钟）、RoverEva/eva-video-style 49★ 口播 22 套模板（代码逐帧渲染+双语字幕，SKILL.md 已核验，每套模板有成片 demo）、artemnovitckii/claude-animation-skills 547★ 无素材动画 Reels 6 套（火柴人/3D 卡通/极简线条/地图路线，SKILL.md 已核验，LICENSE 文件为 MIT 文本）），共 175 个 skills；星数刷新 7 项：heydamir/unslop 12054→12807（+753，仍是全库最陡的需求线）、Nutlope/hallmark 51033→51853、heygen-com/hyperframes 81143→81749、Vincentwei1021/video-shotcraft 17928→18213、wheresryan22/anatomy 26042→26275、AgriciDaniel/claude-seo 27490→27741、blader/humanizer 66584→67159；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser/gamedev-skills 开发向、SnailSploit 安全向、replica-skill 开发向淘汰先例延续、sergebulaev/linkedin-skills LinkedIn 场景淘汰先例延续、day-trader-skill 日内交易决策类不收）；补充关键词：`seedance skill`：robonuggets/alchaincyf/LeoYeAI 库内已有，其余 <20★；`short drama skill`：awesome-short-drama-skills 2103★ 纯目录先例延续、YvonneMovingon/xixihhhh/muxia0396 库内已有，wwaa34682-lab 15★ 未达硬线；`video editing skill`：Jaycheng1103/znyupup/6missedcalls 重叠先例延续、favstash 自动发布+商业服务依赖先例延续、jrafaaael 录屏非剪辑不收；`xiaohongshu skill`：white0dew/autoclaw-cc 自动发布类封号风险先例延续、vivy-yi/kiki/Irixil 库内已有、freestylefly 付费 API 包装先例延续、DeliciousBuding 采集发布类不收、kiki-lgtm-dot/xiaohongshu-skill 同作者已收不堆；`minimax skill`：silingyuan0/minimax-skills 23★ 但 2026-03-25 后未更新且无 LICENSE 不收、nullpond 分析仓非 skill 不收；feitangyuan/onetake 3987★ 非商用许可淘汰先例延续（11-04 已核验 PolyForm Noncommercial）；artemnovitckii/claude-editing-skills 64★ MIT（口播剪成 Reels，11 skills，SKILL.md 真实）与本轮新收 eva-video-style 角度重叠记观察；fireredteam/firered-openstoryline 3660★ Apache-2.0 为 Agent 应用形态（FastAPI/Docker）且 2026-07-31 后未更新，记观察；narratorai-studio/narrator-ai-cli-skill 3200★ 与 0xsline/openchatcut 3000★ 等产品绑定型不收（11-07 pencil0 先例延续）；zhuyansen/awesome-claude-video-skills 本身为 454 仓目录不收，但其端到端实测表是本轮新信号源（digitalsamba/explainroo 即由此引入，onetake 非商用结论得印证）；skills.sh All Time 实测仍老面孔（find-skills 4.3M、grill-me 1.5M、hyperframes 簇库内已有；flowkit reddit-automation 1.3M 对 31★、runcomfy video-edit 446.4K 对 61★、gencraft ai-music 493.6K / video-edit 493.1K 对 0★、uizze ios-design 418.5K 对 85★，防刷量均不收；Trending 本周页仅分组汇总、无库外新名）；skillhub.cn 首页飙升榜首换成 ima-skills（tencent-ima 知识库 119.2万）、搜索引擎 1083.7万，仍无视频/营销新面孔，详情页无 GitHub 源码链接无法交叉验证，0 收录；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索补位——公开信号：繁中「Claude Code 指挥 ffmpeg+Whisper 自动剪口播」与老张「Claude Code 视频剪辑」两篇长文均佐证口播剪辑仍是最高频需求（video-use/maxazure 库内已有）；日文 AI 视频副业指南（短视频 1 本 5000–3 万日元、月包运营代行）与阿拉伯语 YouTube 无脸频道指南（$453/天测算）佐证"剪辑+出片"仍是变现主线，无库外新仓；热度洞察一句话：视频 skill 正在从"拼生成"卷向"拼交付成本"——一句话成片、零 key 配音、22 套现成模板、无素材动画四条新收全是"把出片成本和动手门槛打下来"的供给，而去 AI 味 unslop 一天再涨 753 仍是全库最陡的需求线
- 2026-11-08 晚档：v4.3 追加 2 条（视频生产 2：phileiny/h3-storyboard-skill 192★ MiniMax H3 分镜与表演实测规则（SKILL.md 1990 行已核验，每条规则分已验证/部分验证/推断三档标注）、jtydhr88/screenwriting-skills 1997★ 26 个编剧手艺 skill（47 本手艺书+23 卷剧本蒸馏，SKILL.md 169–326 行/个已核验，盲测第一轮双评审三次全赢对照组）），共 171 个 skills；星数刷新 31 项：heydamir/unslop 10789→12054（+1265，仍是全库最陡的需求线）、Nutlope/hallmark 49675→51033、heygen-com/hyperframes 80154→81143、calesthio/OpenMontage 77756→78721、anthropics/skills 188209→189750、blader/humanizer 65674→66584、lemomo-ai/lemo-opuscar 13075→13728、Vincentwei1021/video-shotcraft 17490→17928、Jakeschincariol/instagram-agent-skill 5171→5541、coreyhaines31/marketingskills 58940→59254、Jakeschincariol/youtube-agent-skill 4856→5177、wheresryan22/anatomy 25568→26042、AgriciDaniel/claude-seo 27073→27490、larashero3-dotcom/lieflat-less-ai-tone 6562→6931、mvanhorn/last30days-skill 66857→67028、ComposioHQ/awesome-claude-skills 78954→79077、alirezarezvani/claude-skills 29424→29493、nidhinjs/prompt-master 15613→15732、irinabuht12-oss/marketing-skills 6910→7036、joeseesun/qiaomu-anything-to-notebooklm 6476→6483、Emily2040/seedance-2.0 8089→8094、zenstory-ai/drama-skills 3920→3965、liangdabiao/Seedance2-Storyboard-Generator 2790→2801、0xsline/short-drama 1578→1585、zenstory-ai/video-recap-skills 610→614、ziguishian/xhs-visual-director-skill 1513→1520、jackbauerxu/workbuddy-xhs-skills 50→51、bozhouDev/video-skills-toolkit 160→161、yuwen-cool/yuwen-publish-precheck 803→804、huangbai-AI/guoshen 175→176、unclejobs-ai/motion-video-skill 136→137（其余条目未在本轮逐项刷新）；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser/gamedev-skills 开发向、SnailSploit 安全向、replica-skill 开发向淘汰先例延续、sergebulaev/linkedin-skills LinkedIn 场景淘汰先例延续、day-trader-skill 日内交易决策类不收）；UnderleveledBuilder/awesome-short-drama-skills 2035★ 纯目录先例延续不收（1490→1673→2035 三轮连涨，短剧合集本身仍是需求信号；其盲测三轮的方法论已在本轮落地为收录——jtydhr88 与 phileiny 的上游验证均出自该合集的盲测）；lingfengQAQ/webnovel-writer 7908★（网文长篇连载一致性系统 8 skills，盲测选题优胜，2026-11-07 推送）与 Tomsawyerhu/Chinese-WebNovel-Skill 984★（盲测选题第 1 名，SKILL.md 349 行真实）均不收——网文写作属上游小说创作、五章无对应位置，lingfengQAQ 主力已转 DeepSeek Harness v8（非 Claude 技能形态）、Tomsawyerhu 暂无 LICENSE，记观察；Shanyin-ai/shanyin-screenwriting-master 1464★（盲测剧本优胜）不收——2026-04-01 后未更新、.skill 包形态非标准 SKILL.md 布局，且与本轮新收 jtydhr88 同为编剧方法不堆；Hao0321/ai-short-drama 与 Jane-xiaoer/claude-skill-video-transcribe 库内已有去重；bytedance/agentkit-samples 484★（火山 AgentKit 官方样品：电商营销视频生成 + 运行 skills 的智能体）为平台样品非独立 skill，记观察；leonxlnx/taste-skill 112081★ 淘汰先例延续（公司官网搭建向、coding-agent 工具，五章不匹配）；emilkowalski/skills 54899★ 前端动效向记观察延续；skills.sh All Time 实测仍老面孔（find-skills 4.3M、grill-me 1.5M、hyperframes 簇库内已有；flowkit reddit-automation 1.3M 对 31★、runcomfy video-edit 445.9K 对 61★、gencraft ai-music 480.3K / video-edit 479.8K 对 0★、uizze ios-design 418.3K 对 85★，防刷量均不收；superpowers 各分叉 ai-video-generation 簇属开发向大包不收；Trending 24h 仍需认证未读记缺口）；skillhub.cn 首页飙升榜换榜（ima-skills 119.2万新上榜首、多引擎搜索 1083.7万，仍为搜索/知识管理类，无视频/营销新面孔），详情页无 GitHub 源码链接无法交叉验证，0 收录；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索补位——公开信号：YouTube「Micro Dramas Made $11B. Make One a Day With Claude」（Omdia 微短剧 $11B 市场，一天一集 Claude 工作流、13 镜约 $2.81，流程包为付费课堂无开源仓，记需求信号）；Medium「How I build videos to earn via ads with a Claude 2.5D motion studio」（2026-11-01，公版故事+广告变现，课程形态无单一开源仓，记需求信号）；aipromptgeneer 病毒 Reel 五仓核查（13 Oct 26）：HyperFrames 与 Lemo-Opuscar 库内已有、onetake 非商用许可与 gbro Codex 专属+付费 key 均与本库既有淘汰结论一致，属外部印证；热度洞察一句话：短剧正在从"拼生产线"卷向"拼剧本手艺"——盲测证明装对编剧 skill 的剧本能三局全赢对照组，而 H3 分镜的实测规则（拆镜、数节拍、PSNR 验收）说明出片质量正在从"能生成"变成"能量化验收"；去 AI 味 unslop 两天再涨 1265（10789→12054）仍是全库最陡的需求线
- 2026-11-07 晚档：v4.2 追加 5 条（视频生产 5：Emily2040/seedance-2.0 8089★ Seedance 2.0 提示词操作系统 28 子 skill、zenstory-ai/drama-skills 3920★ 短剧/漫剧 12 技能全流程、liangdabiao/Seedance2-Storyboard-Generator 2790★ 文-资-视-剪分镜生成器（暂无 LICENSE，已警告）、0xsline/short-drama 1578★ 短剧剧本+合规审查+出海版、zenstory-ai/video-recap-skills 610★ 视频解说成片+剪映草稿导出），共 169 个 skills；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu 库内已有；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser/gamedev-skills 开发向、SnailSploit 安全向、replica-skill 开发向淘汰先例延续、sergebulaev/linkedin-skills LinkedIn 场景淘汰先例延续、day-trader-skill 日内交易决策类不收）；本轮 5 条"新候选"实为库内已有（quiron/slopornot/Dramake/Yvonne/muxia 均在 v4.1 前已入库，远端 README 核验确认——教训：候选初筛必须先查去重表再评估）；pencil0 短剧合集 55 仓筛查：产品绑定型不收（Toonflow-app 21027★/InkOS 11039★/nolanx.ai 2028★/AiToEarn 26200★/DramaClaw/ArcReel/VideoClaw/NarratorAI/LibTV/Pippit 均为应用/平台驱动型 skill，非独立方法）、huobao-drama CC BY-NC-SA 禁商用不收、songguoxs/seedance-prompt-skill 2987★ 无 LICENSE 且与新收 Emily2040 同工种不堆；manju-laoli-skill 1956★/short-drama-factory 558★/s1dashu/director 851★/POUND0423 569★ 与新收 5 条重叠记观察；phileiny/h3-storyboard-skill 191★（MiniMax H3 分镜，规则分已验证/部分验证/推断三档标注）记观察；bytedance/agentkit-samples 484★（官方样品：comic-drama-master + video-breakdown hook-analyzer）记观察；video-close-reading 1★/recast 0★ 仍未达 star>20 硬线，继续观察；skills.sh All Time/Trending 24h 仍老面孔（superpowers 各分叉/uizze/designed-by-ai/open.feishu.cn/microsoft-azure/cloudflare/obra；gencraft ai-music/video-edit 465K install 对 0★、flowkit reddit-automation 1.3M 对 31★、runcomfy video-edit 445.6K 对 61★、uizze ios-design 418.2K 对 85★，防刷量均不收；nutlope/hallmark、remotion-dev、coreyhaines31/marketingskills、higgsfield-ai 库内已有）；skillhub.cn 首页飙升榜仍编程类断层（编程专家 Pro 627.5万、搜索引擎 1079.7万），详情页无 GitHub 源码链接无法交叉验证，0 收录；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索补位——pencil0 短剧合集 + 51allai/shuohao 报道 + SkillHub 社区 Seedance 分镜 skill 报道佐证"短剧 skill"仍是中文搞钱人群最热的垂直需求；热度洞察一句话：短剧 skill 已从"单个提示词"卷成"整条生产线"——本轮 5 条全是 pipeline 级（剧本套路/12 技能/28 子 skill/合规出海/解说成片），中文搞钱人群要的是"给个故事就能交片"的整套家伙，而不是再多一个分镜提示词
- 2026-11-06 晚档：v4.1 星数刷新专档（0 新增），共 164 个 skills；全库 134 仓实测：125 项星数刷新、8 项未变；涨幅前列：anatomy 7762→25568、hallmark 36633→49675、claude-seo 19053→27073、anthropics/skills 180612→188209、stickman-video-director 2124→4589、lieflat-less-ai-tone 4333→6562、huashu-art-motion 4381→6404、nuwa-skill 35832→37694、baoyu-design 4344→6170、founder-skill 906→2583、unslop 9888→10789（日内 +901，仍是全库最陡的需求线）；2 项回落：mediagen 52→50、ai-copywriter 1232→1208；下架 1 条：ahkamboh/agent-caption（作者账号已注销、仓库 404，无法安装）；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser/gamedev-skills 开发向、SnailSploit 安全向、replica-skill 7950★ 开发向淘汰先例延续、sergebulaev/linkedin-skills 5687★ LinkedIn 场景淘汰先例延续、day-trader-skill 日内交易决策类不收）；liarjsdev/liarjs-skills 5★ 未达硬线；skills.sh All Time 实测仍老面孔（find-skills 4.2M、grill-me 1.5M、hyperframes 簇库内已有；flowkit reddit-automation 1.3M 对 31★、runcomfy video-edit 445.1K 对 61★、gencraft ai-music 451.2K 对 0★、uizze ios-design 418.1K 对 85★，防刷量均不收；superpowers 各分叉 ai-video-generation 簇属开发向大包不收；Trending 本周页可读：仅分组汇总、无库外新名）；skillhub.cn 首页飙升榜仍无视频/营销新面孔（编程专家 Pro 627.1 万、搜索引擎 1077.0 万，详情页无 GitHub 源码链接无法交叉验证，0 收录）；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索补位——公开信号：ryandoser.com「Claude AI Side Hustle Made Me Over $5K」（2026-10-30 更新）：把常用 skills 打包成 $99 数字产品、50 天 $5,000+（9 月累计 $20,000+），无公开仓库不可收录，记需求信号——“把 skills 打包成可卖的产品”本身正在成为变现路径；Medium「7 claude skills that print money」7 条全已入库或淘汰（v4.0 已对账），无其他库外新仓；热度洞察一句话：去 AI 味仍是全库最陡的需求线（unslop 日内再涨 901、hallmark 36633→49675），而 anatomy（概念可视化 7762→25568）与 claude-seo（19053→27073）的暴涨说明“把复杂讲清楚”和“搜得到”正在接过“做出来”的接力棒
- 2026-11-06：v4.0 追加 3 条（营销增长：coreyhaines31/marketingskills launch 产品发布全案（ORB 渠道＋SLC 就绪门＋五段式＋Product Hunt 打法＋发布日检查表，SKILL.md 385 行已核验）58,750★；adamlyttleapps/claude-skill-aso-appstore-screenshots App Store 高转化截图（代码库挖 3–5 卖点＋模拟器截图配对＋Nano Banana Pro 两段式生成，SKILL.md 556 行已核验）1,814★ MIT，2026-03-30 推送；jezweb/claude-skills proposal-writer 客户提案/报价单（客户原话写项目理解＋三档报价，SKILL.md 211 行已核验）1,100★ MIT，2026-10-09 推送），共 165 个 skills；星数刷新 20 项：video-shotcraft 17024→17283、prompt-master 15514→15567、marketing-skills 6834→6890、qiaomu-anything-to-notebooklm 6467→6473、instagram-agent-skill 4865→5005、youtube-agent-skill 4569→4710、unslop 8742→9888、xhs-visual-director-skill 1475→1500、workbuddy-xhs-skills 48→50、video-skills-toolkit 157→159、vivy-yi 小红书 528→529、OpenMontage 76586→77227、blader/humanizer 64882→65297、last30days-skill 66624→66749、lemo-opuscar 12307→12696、ComposioHQ/awesome-claude-skills 78764→78868、alirezarezvani/claude-skills 28040→29369、coreyhaines31/marketingskills 56714→58750、heygen-com/hyperframes 三处旧值 61304/61891/64282 统一刷新为 79613、yuwen-publish-precheck 802→803；未变 2 项：motion-video-skill 135、guoshen 175；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/alirezarezvani/prompt-master/unslop/marketing-skills/qiaomu 库内已有仅刷新；travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser/gamedev-skills 开发向、SnailSploit 安全向、replica-skill 开发向淘汰先例延续、sergebulaev/linkedin-skills 5645★ LinkedIn 场景淘汰先例延续、Jakeschincariol/day-trader-skill 5582★ 日内交易决策类不收）；公开信号新仓：leonxlnx/taste-skill 110,719★ MIT（2026-11-05 推送，SKILL.md 278 行真实：九条 house rules＋按生意类型分页规划＋真机浏览器 checker）仍不收——2026-10-20 与 11-01 两轮淘汰先例延续（公司官网搭建向、coding-agent 工具，与五章节不匹配，星数暴涨但场景错配）；emilkowalski/skills 53,884★ 前端动效向记观察；coreyhaines31/marketingskills programmatic-seo（SKILL.md 242 行真实）与库内 AgriciDaniel/claude-seo 重叠不堆记观察；alirezarezvani/claude-skills ma-playbook（M&A 尽调）为 C-level 业务向、章节不合不收；skills.sh All Time 实测仍老面孔（find-skills 4.2M、grill-me 1.5M、hyperframes 簇库内已有；flowkit reddit-automation 1.3M 对 31★、runcomfy video-edit 444.7K 对 61★、gencraft ai-music 438.3K 对 0★、uizze ios-design 418.0K 对 85★，防刷量均不收；superpowers 各分叉 ai-video-generation 簇属开发向大包不收；Trending 24h 仍需认证未读记缺口）；skillhub.cn 首页飙升榜仍无视频/营销新面孔（编程专家 Pro 627.1 万、搜索引擎 1077.0 万、界面设计 19.6 万，详情页无 GitHub 源码链接无法交叉验证，0 收录）；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索补位——Medium「7 claude skills that print money」（2026-10-13）7 条中 3 条库内已有（humanizer/last30days）、2 条为本轮新收录来源（ASO 截图、proposal-writer）、其余为库内已有仓的子 skill（launch 本轮收录、programmatic-seo 重叠观察、ma-playbook 场景不合），无其他库外新仓；热度洞察一句话：去 AI 味 unslop 两天再涨 1146（8742→9888）仍是全库最陡的需求线，而"能直接帮人接单挣钱"的 skill（提案、截图、发布）正在成为英文社区的变现共识——库内营销增长章缺的正是"接单交付"这一环，本轮补齐三块拼图
- 2026-11-04 晚档：v3.9 星数刷新专档（0 新增），共 162 个 skills；星数刷新 16 项：video-shotcraft 16589→17024、prompt-master 15472→15514、marketing-skills 6766→6834、qiaomu-anything-to-notebooklm 6459→6467、instagram-agent-skill 4691→4865、youtube-agent-skill 4440→4569、unslop 7612→8742、xhs-visual-director-skill 1472→1475、workbuddy-xhs-skills 47→48、video-skills-toolkit 156→157、vivy-yi 小红书 526→528、OpenMontage 71617→76586、blader/humanizer 61069→64882、last30days-skill 64489→66624、lemo-opuscar 9450→12307、ComposioHQ/awesome-claude-skills 76904→78764；未变 3 项：motion-video-skill 135、yuwen-publish-precheck 802、guoshen 175；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ECC/karpathy/dify/cc-switch/ui-ux-pro-max/graphify/caveman/RuView/archify/lobehub/ruflo 均为开发/平台向，ComposioHQ 纯目录先例、OpenMontage/humanizer/last30days 库内已有仅刷新）；公开信号新仓 4 个均不收：AgriciDaniel/claude-youtube 669★ MIT（2026-04-10 推送，SKILL.md＋sub-skills 真实，14 条 YouTube 命令）与库内 youtube-agent-skill（4569★，21 钩子公式＋脚本打分＋封面质检＋剪辑清单）高度重叠，按全链路大包不堆先例记观察；feitangyuan/onetake 3754★（2026-10-21 推送）实测 LICENSE 为 PolyForm Noncommercial 1.0.0（仅非商用），与搞钱接单定位冲突不收；pyang5166/gbro-collage-broll 1649★ MIT（2026-07-15 推送，SKILL.md 真实）为 Codex 专属纸拼贴 B-roll、每条需付费 Gemini key，垂类过窄＋平台不通用记观察；TaplioOfficial/taplio-linkedin-claude-skills 仅 9★ 未达硬线，且 LinkedIn 场景淘汰先例＋需 Taplio MCP（$39/月起）不收；alirezarezvani/claude-skills 29250→29304★ 记观察延续（410 skills 仍以工程为主）；skills.sh All Time 实测仍老面孔（find-skills 4.2M、grill-me 1.5M、hyperframes 簇库内已有；flowkit reddit-automation 1.2M 对 25★、runcomfy video-edit 444.2K 对 62★、gencraft video-edit 423.7K 对 0★、uizze ios-design 417.8K 对 78★，防刷量均不收；superpowers 各分叉 ai-video-generation 簇属开发向大包不收；Trending 24h 仍需认证未读记缺口）；skillhub.cn 抖音飙升榜两款（七日/单日 TOP50，红狐数据）仍为需 API Key 的数据查询工具、无 GitHub 源码可交叉验证，0 收录；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索补位——公开信号仅 YouTube 全链路 skill 与中小企业插件泛谈（无库外新仓），无新收录；热度洞察一句话：去 AI 味 unslop 一天再涨 1130（7612→8742）仍是全库最陡的需求线，而 YouTube 全链路 skill 开始出现第二套 669★ 供给——说明“频道全链路”已从稀缺变成内卷，库内已有更强的 4569★ 同类时不堆新包才是对读者负责
- 2026-11-03 晚档：v3.8 星数刷新专档（0 新增），共 162 个 skills；星数刷新 11 项：video-shotcraft 16206→16589、prompt-master 15434→15472、marketing-skills 6726→6766、qiaomu-anything-to-notebooklm 6456→6459、instagram-agent-skill 4520→4691、youtube-agent-skill 4314→4440、unslop 6366→7612、xhs-visual-director-skill 1468→1472、workbuddy-xhs-skills 45→47、motion-video-skill 134→135、vivy-yi 小红书 521→526；未变 3 项：video-skills-toolkit 156、yuwen-publish-precheck 802、guoshen 175；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser/gamedev-skills 开发向、SnailSploit 安全向、replica-skill 开发向淘汰先例延续、sergebulaev/linkedin-skills 5558★ LinkedIn 场景淘汰先例延续（本轮仅 +40、无场景变化）、Jakeschincariol/day-trader-skill 4959★ 日内交易决策类不收、qiaomu/prompt-master/marketing-skills/unslop 库内已有）；alirezarezvani/claude-skills 29250★ MIT 记观察不收：整库 411 skills 以工程为主（工程 54+104），营销仅 43/411，无法按库格式提炼单一方法，整库背书会误导；skills.sh All Time 仍老面孔（find-skills 4.2M、grill-me 1.5M、hyperframes-cli 1.4M 库内已有；uizze 957.9K 站内 install 无 GitHub 星数锚点，防刷量延续不收；101-skills/superpowers 簇 ai-video-generation 948.4K 属开发向大包、刷量嫌疑先例延续不收；Trending 24h 仍需认证未读记缺口）；skillhub.cn 抖音飙升榜两款（七日 TOP50/单日 TOP50，红狐数据）均为需 API Key 的数据查询工具、无 GitHub 源码可交叉验证，0 收录，记信号：抖音“拍什么”选题榜需求仍在，但属付费数据服务非开源 skill；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索补位——公开信号仅 Seedance 2.0 教程/课程（无具名新 skill 仓），无新收录；热度洞察一句话：去 AI 味 unslop 两周 4959→7612 的涨幅仍是全库最陡的需求线，而 LinkedIn/大包 skill 的高星说明“出海获客方法”在涨，但本库读者的主战场仍是小红书/抖音/视频号，场景不合的 star 再高也不硬收

- 2026-11-02 晚档：v3.7 星数刷新专档（0 新增）：星数刷新 14 项：video-shotcraft 15870→16206、prompt-master 15382→15434、marketing-skills 6593→6726、qiaomu-anything-to-notebooklm 6451→6456、instagram-agent-skill 4357→4520、youtube-agent-skill 4172→4314、unslop 4959→6366、vivy-yi 小红书 520→521、workbuddy-xhs-skills 44→45、video-skills-toolkit 155→156、motion-video-skill 131→134、yuwen-publish-precheck 801→802、guoshen 172→175、xhs-visual-director-skill 1455→1468；去重纠错：本轮初核曾把 kiki-lgtm-dot/light-retro-collage-xiaohongshu-skill（25★）当新仓起草条目，复核发现其与 Irixil/xiaohongshu-skill（22★）均为 2026-10-24 v2.4 已收条目，已回滚重复条目、计数恢复 162，今后小红书关键词命中须先对条目区（非仅日志）做去重；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（ComposioHQ/travisvn/BehiSecc 纯目录先例、Jeffallan/dev-browser/gamedev-skills 开发向、SnailSploit 安全向、replica-skill 开发向三轮先例、sergebulaev/linkedin-skills 5518★ LinkedIn 场景四轮淘汰先例、Jakeschincariol/day-trader-skill 4613★ 日内交易决策类与五章变现需求不匹配不收、qiaomu/prompt-master/marketing-skills 库内已有）；补充关键词：`xiaohongshu skill`：white0dew 3560★ 与 autoclaw-cc 2020★ 自动发布/互动类封号风险先例延续不收、freestylefly 98★ 付费 API 包装先例延续不收、DeliciousBuding 43★ 采集发布类不收、kiki-lgtm-dot 25★ 与 Irixil 22★ 均为 v2.4 已收条目去重、ibreez3 21★ 描述为空且重型 MCP 适配器形态＋封号风险先例不收；`video editing skill`：Jaycheng1103 614★ 与 video-use 重叠先例延续、znyupup 171★ 与 maxazure 重叠先例延续、favstash 56★ 自动发布＋商业服务依赖先例延续、6missedcalls 49★ 与 ffmpeg-skill＋maxazure 重叠延续（10-29 有推送但仍重叠）；`short drama skill`：awesome-short-drama-skills 1673★ 纯目录先例延续、YvonneMovingon 96★ 与 xixihhhh 81★ 及 muxia0396 32★ 库内已有；`douyin skill`：zJay26 60★ 封号风险先例延续，其余 <20★；skills.sh All Time 仍老面孔（find-skills 4.2M、mattpocock 系、hyperframes/remotion-dev 系库内已有；新冒头 open.feishu.cn 飞书 Lark 簇 17.7M、rigorpilot 研究簇、stablyai/orca 均为办公/dev 向章节不合；flowkit reddit-automation 1.2M 对 25★、runcomfy video-edit 443.3K 对 62★、gencraft video-edit 396.5K 对 0★、uizze ios-design 417.5K 对 78★，防刷量均不收）；skillhub.cn 首页飙升榜仍无视频/去 AI 味/营销新面孔（编程专家 Pro 610.0 万、搜索引擎 1069.7 万、防诈专家、育儿专家等，详情页无 GitHub 源码链接无法交叉验证，0 收录）；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索信号补位——手绘口播 sweety-handdraw-video v1.4 更新与 HyperFrames/Remotion/hook-lab 选型讨论均为库内已有，公开信号中知识图文“查证＋出处”路线与库内 kiki 条目一致，属已有条目印证而非新收录；热度洞察一句话：小红书图文正在从“排版好看”卷向“有据可查”——查证＋来源标注正在成为知识图文号区别于 AI 批量水帖的谈单证据，而去 AI 味 unslop 一周 4959→6366 的涨幅说明“改后能复测”仍是全库最陡的需求线

- 2026-11-01 晚档：v3.6 追加 1 条（视频生产：nopefallacy/vertical-video-editing-skills 竖屏剪辑编辑标准（钩子语法＋A-roll/B-roll 主线＋0.2 秒级非节拍剪辑＋编辑设计系统＋渲染验证门禁，SKILL.md 已核验）66★ MIT，2026-06-21 推送），共 162 个 skills；星数刷新：video-shotcraft 15513→15870、prompt-master 15336→15382、unslop 3599→4959、marketing-skills 6460→6593、qiaomu-anything-to-notebooklm 6446→6451、instagram-agent-skill 4196→4357、youtube-agent-skill 4025→4172、vivy-yi 小红书 506→520；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（目录/dev/安全/游戏/LinkedIn 向先例）；补充关键词：darrenli6/JJKoubo 42★（本地 Whisper 转写＋去废话＋钩子前置＋frame.md 风格门＋封面，SKILL.md 真实）因 LICENSE 未识别且与库内口播包装簇重叠记观察不堆、alisadiq-ai/favstash-ai-video-editing-skills 54★ Apache-2.0（找灵感→写稿→剪辑→发布复盘 10 skill 全链路）因含自动发布环节且依赖 FavStash 商业服务，按封号风险先例不收、6missedcalls/video-editing-skill 49★ MIT（纯 Bash＋FFmpeg＋Whisper 基础剪裁/跳切/字幕）与库内 ffmpeg-skill＋maxazure 重叠且 2026-02-27 后未更新不收、Jaycheng1103/chatgpt-video-editing-skills 613★ 与库内 video-use 重叠不另立、znyupup/ai-video-editing-skill 169★ 与 maxazure 重叠不堆、white0dew/autoclaw-cc 自动发布类封号风险先例延续不收、zJay26/douyin-skills 60★ 封号风险先例延续不收；skills.sh All Time 仍老面孔（flowkit reddit-automation 1.2M install 对 25★、runcomfy video-edit 442.8K 对 62★、gencraft 381K 对 0★、uizze 903K 对 78★，防刷量均不收；新面孔 rigorpilot/leonxlnx-taste/microsoft-azure/caveman 均为 dev/设计向，章节不合）；skillhub.cn 首页飙升榜首仍为搜索引擎（1065.0 万），未见视频/去 AI 味新面孔，详情页无 GitHub 源码链接缺口延续，0 收录；X 侧说明：按 kk 2026-10-19 指令（X 运营全部归 kk、Luna 不登录 X），本档未派 @Hjn8899 登录态浏览器任务，改以公开搜索信号补位——LINUX DO 的 Opus 5.5 视频蒸馏 skill 帖（把满意成片存为可复用配方、再用便宜模型复现）未给仓库名无法核验记信号、oschina 小红书 OpenClaw 流水线拆解（飞书一句话→标题评分→仿写→配图，10 分钟出两篇）无公开仓库名记信号且其文末 AI 托管账号治理提醒与自动发布不收先例一致；热度洞察一句话：剪辑 skill 正在从“能剪”卷向“剪完可验收”——钩子语法、风格包、渲染门禁三件套正在成为口播剪辑单的谈单证据，而发前过审与自动发布之间的界线（人工上传包 vs 直传 API）仍是中文搞钱人群最该先分清的一条线
- 2026-11-01 补记：v3.5 X 信号轮追加 3 条（营销增长 3 条：yuwen-cool/yuwen-publish-precheck 发布前审稿（逐平台结论＋原文位置＋规则依据＋可直接替换的修复稿，38 篇真实样本校准，80+ 官方原文可查证）801★ MIT；huangbai-AI/guoshen 成片三路联合预检（语音＋字幕＋画面文字，按四平台动态规则输出定位与改法）172★ MIT；ziguishian/xhs-visual-director-skill 小红书图文视觉导演（风格＋结构＋逐页构图＋一致性母版＋审查清单，默认先出 1 张确认图）1455★ MIT），共 161 个 skills；星数刷新：workbuddy-xhs-skills 35→44；去重/淘汰/记信号：X 信号 30 余帖核验（只读无互动，@Hjn8899 登录态正常、未遇验证，窗口约 2026-10-30 至 2026-11-01 10:35 北京，8 组关键词 Latest 首屏，未翻完分页、去 AI 味组曾加载报错，结果完整性有限如实注明）：去重：Tim 10 款清单中 HyperFrames/video-use/Remotion/ffmpeg-skill/agent-caption 库内已有、Gk 6 款中 marketingskills/guizang-ppt/Humanizer-zh/guizang-social-card/qiaomu-anything-to-notebooklm 库内已有、柒晨 12 款中 social-auto-upload/guizang-social-card/xiaohongshu-ops 库内已有、unslop 两帖佐证库内已有条目（刚刷新至 3599★）、shuohao-skills 库内已有、Serena 10-30 帖与 guoshen 同仓不重复计；淘汰/记信号：XiaohongshuSkills/xiaohongshu-mcp/xiaohongshu-skills/Auto-Redbook 含自动发布/互动，封号风险先例不收；Agent-Reach 工具非 skill 先例不收；baoyu-xhs-images 为 baoyu 系子项不另立；xhs-cli 竞品调研/笔记采集，采集类不收；awesome-gpt-image-2 提示词合集非 skill 先例不收；TapCanvas 作者自称未开源不收；梦老湿漫剧为提示词包形态、对应 SKILL 仓 15★ 未达硬线不收（同帖 SKILL 仓已在提示词优化库收录，跨库不重复计）；liangdabiao/smy-seedance-storyboard 224★ 暂无 LICENSE 且同帖已在提示词优化库收录，本库暂不重复立条记观察；Jingyi-Wu-Richael/douyin-rule-check 67★ 暂无 LICENSE 且与 yuwen/guoshen 抖音部分重叠记观察；patch-gg/pixelfx 1503★ MIT（SKILL.md 真实，244 个代码像素特效）为游戏向（Godot/Unity/Phaser 精灵动画）章节不合不收，X 帖称约 750★ 与 API 1503★ 不符以 API 为准；Stageshow 查无对应仓库无法核验记信号（假 UI 展示图需求，设计向）；Nathan 45 个口播特效、Tim 清单中 video-subtitle-translator/video-dubbing 均无对应仓库名或低星（dubbing 类最高 4★）记信号（口播特效打包、多语言字幕配音需求存在）；gbro-cover-design 937★ 仅名无完整仓库名无法核验记信号；热度洞察一句话：发前审核正在成独立刚需——文稿规则审＋音画三路预检＋图文视觉导演三件套同时冒头，中文搞钱人群此刻最怕的不是做不出内容，而是发出去被限流下架；同时口播剪辑仍是最高频需求线，而变现警示线也在抬头（先跑通一条最容易收钱的工作流、Star 多不等于能变现）
- 2026-11-01：v3.5 追加 2 条（视频生产 2 条：bozhouDev/video-skills-toolkit 自媒体视频全链路工具包（对标证据包→二创迁移→配音→字幕→导演契约→HyperFrames 口播成片→BGM→封面，10 核心 skill，SKILL.md 已核验）155★ MIT；unclejobs-ai/motion-video-skill 动态图形宣传片（参考片量化 + 七阶段脚本门禁，2026-10-31 推送）131★ MIT），共 158 个 skills；星数刷新：video-shotcraft 15169→15513、ffmpeg-skill 4122→4199、digital-human-koubo 1558→1594、dbskill 10994→11017、guizang-social-card-skill 7867→7887、guizang-product-video 888→892、opus-video-skills 398→404、marketing-skills 4398→6460、qiaomu-anything-to-notebooklm 6441→6446、instagram-agent-skill 3938→4196、youtube-agent-skill 3874→4025、prompt-master 15297→15336、unslop 1391→3599（2026-11-01 推送）；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或淘汰（目录/dev/安全/游戏/LinkedIn 向先例）；补充关键词：`video skill` 新面孔 naive-kun/naive-video-skill 135★ MIT（根目录 SKILL.md 真实，口播成片导师式流程）因与库内口播包装簇（SeeCut/koubo/video-talkcraft/talking-head-recut）重叠记观察不堆、bestagentkits/motion-video-skill 130★ MIT（节拍同步 1080p 动态图形 + 卡拉 OK 字幕）与本轮收录的 unclejobs 门禁路线重叠记观察、op7418/Seedance-Product-Video 154★ 无 LICENSE 且与库内 guizang-product-video-skill 同作者重叠不收；chengfeng-videocut-skills 3161★ README 当日实测仍声明公开 Runtime v0.4.11 不满足新 Skill ≥0.5.9 要求，hold 延续；wshuyi/remotion-video-skill 443★ 仍无 LICENSE 且 2026-01-25 后未推送，hold 延续；SpaceZephyr/creator-buddy 1774★ 仍无 LICENSE，hold 延续；mediastormDev/dream-to-video-skill 375★ 解梦赛道窄暂缓延续；aiworkskills/wechat-article-skills 719★ 与库内 wewrite 同属全流程大包不堆记观察；zJay26/douyin-skills 60★ 封号风险先例不收；awesome-short-drama-skills 1536★ 纯目录形态不收；skills.sh All Time 仍老面孔（flowkit reddit-automation 1.2M install 对 25★、runcomfy video-edit 442.4K 对 62★、gencraft 365.8K 对 0★，防刷量均不收；Trending(24h) 仍需 Vercel OIDC 认证未读，缺口延续）；skillhub.cn 首页飙升榜未见视频/去 AI 味新面孔（搜索引擎 1065.6 万、编程专家 62.0 万等），详情页无 GitHub 源码链接缺口延续，0 收录；X 浏览器扫描任务已派（只读）并已发收尾指令，截至发稿结果未送达，热度信号待下档补记；热度洞察一句话：视频生产正在从单点生成转向“对标证据→二创迁移→门禁验收”的可复用流水线——能拆对标、能过门禁的 skill 比又一个生成器值钱
- 2026-10-31 补记：v3.4 X 信号轮追加 7 条（视频生产 3 条：Vincentwei1021/video-talkcraft 口播视频（配音→字级时间戳→SHOTBOOK→Remotion，108 动效配方卡 + 七层镜头反 PPT + 三重验收）1970★（⚠️ PolyForm Noncommercial：非商用免费、商用需作者授权）、YeJe-cpu/SeeCut 网感口播精剪（粗剪→真实证据 + chip / 卡 / 大字 + 弹簧动效→成片 + 剪映分层草稿，自迭代 ≤3 版）411★（⚠️ PolyForm Noncommercial）、mileson/chaojifeng-video-design 超级峰视频设计方法论（观众理解先行→可编辑计划→制作→审片，音乐视频声画事件模型）481★ MIT；去 AI 味 2 条：heydamir/unslop 界面去 AI 味（紫蓝渐变等 9 类 tell → 间距 / 颜色 / 图标 / 文案 / 字体 / 布局 / 细节 / 视觉 / 动效顺序修）1391★ CC-BY-4.0（商用署名即可）、KKKKhazix/human-writing 活人感创作 + 改稿（材料核验门 + 禁冒号 / 破折号 / 翻案句，创作端区别于库内纯改写条目）4289★ MIT；营销增长 2 条：jackbauerxu/workbuddy-xhs-skills 小红书冷启动 10 件套（变现倒推定位 + 低粉爆款对标 + 去 AI 味合规等）35★（⚠️ 暂无 LICENSE）、JuneYaooo/xhs-writer-skill 小红书笔记生成器（3–9 张 9:16 卡片或 15–90s 视频脚本 + caption + hashtags 落盘）174★ Apache-2.0），共 156 个 skills，去 AI 味计 16→18 条；星数刷新：ffmpeg-skill 2048→4122、digital-human-koubo 761→1558、dbskill 10708→10994、guizang-social-card-skill 7540→7867；X 信号 13 帖核验（只读无互动，@Hjn8899 登录态正常、未遇验证，窗口 2026-10-30 10:08 至 2026-10-31 06:20 北京，13 帖正文与互动数以浏览器任务实读 X 站内页面为准）：去重：koubo / ffmpeg / dbskill / 图文卡片库内已有仅刷新、baoyu-skills / Humanizer-zh / last30days / marketingskills 子 skills / ListenHub 库内已有不另立；淘汰 / 记信号：AXIS9527 短剧 Skill vs 裸提示词对照实验为方法帖无具名新仓库（装 Skill 赢在开场 3 秒与集尾钩子、12 次盲评全胜，单题实测已注明）记信号；xiaolu-ai26/xiaolu-motion 1★ 未达硬线记观察（口播包装验收方法：手机正常音量通看、字幕贴合、大字遮挡、动效服务表达、声效不盖人声）；554022647henry-boop/xhs-ai-workflow 13★ 未达硬线不收；0xNyk/xint 256★ MIT（SKILL.md 真实）与库内 x-research-skill + x-skills 重叠且需自备 X Bearer Token，记观察；nexu-io/html-anything v1.6 淘汰先例延续（HTML 生成 dev / 设计向）不收；SpaceZephyr/sp… 截断，实测 space-image 为公众号概念海报（横版 2.35:1、九套构图）与帖述“小红书封面 4类×12风格”对不上，无法核验不收，本体记观察；demo112/yunqu-ai-skills 整库 15 skills 中仅 08 小红书选题策略相关，按整库大包先例不另立，08 子 skill 记观察；huaxialucaicai/ai-startup-skills、liuhaisi202621 炼丹炉、appariciojunio video-editor-skills 均为 X 页面链接截断、按截断用户名查无此用户 / 仓库，无法核验不收；alberduris x-twitter v2.5 淘汰先例（X API 发布 / 互动自动化风险）不收，其只开读取的权限警告记信号；Panniantong/Agent-Reach 工具非 skill 形态先例不收；AIEnhancer / floor-planner / ilovepdf 平台产品非 skill 不收；Skills Atlas 发现工具（75,000 skills 索引 + SKILL.md 预览 + 风险标注 + 批量安装）记信号；NFTCPS 评论 @chinafur2017（变现倒推定位最难、去 AI 味交 AI 易同质化）记需求信号；热度洞察一句话：此刻最缺的不是单个生成或剪辑工具，而是把选题 / 对标、钩子开场、口播剪辑包装、去 AI 味改稿和变现倒推定位串成一条可复用流水线的 skill，其中视频人群最缺可落地的剪辑包装与验收方法，变现人群最缺变现倒推定位与低粉爆款对标
- 2026-10-31：v3.4 追加 1 条（视频生产 1 条：topo-ai/ai-video-skills HyperFrames 垂类工作流 5 件套（AI 资讯快报 + 产品介绍 + 音效方案 + 简笔画动画 + Anime.js 适配；资讯快报 5 步 + 逐句字幕跟随口播、音效搜索 / 合成双路径、简笔画先搜参考图临摹，资讯快报 / 音效 / 简笔画 3 个 SKILL.md 逐个读过确认干货）49★ MIT，2026-05-18 推送一年内；注：与库内 HyperFrames 引擎条目为引擎 vs 垂类工作流关系，不重复立引擎），共 149 个 skills；星数刷新：video-shotcraft 14766→15169、guizang-product-video 886→888、opus-video-skills 383→398、qiaomu-anything-to-notebooklm 6399→6441、instagram-agent-skill 1724→3938、youtube-agent-skill 1583→3874、prompt-master 15116→15297；去重 / 淘汰 / 记信号：GitHub `claude skills` 前 15 全已入库或已淘汰（目录 / dev / 安全 / 游戏 / LinkedIn 向不匹配先例）；补充关键词：`video skill`：chengfeng-videocut-skills 3158★ README 当日实测仍声明公开 Runtime v0.4.11 不满足新 Skill ≥0.5.9 要求，hold 延续；wshuyi/remotion-video-skill 439★ 仍无 LICENSE 续 hold；SpaceZephyr/creator-buddy 仍无 LICENSE 续 hold；mediastormDev/dream-to-video-skill 375★ 解梦赛道窄 + 即梦网页登录自动化链路脆弱，暂缓延续；LearnPrompt/awesome-seedance 2363★ 与 zhuyansen/awesome-claude-video-skills 1311★、UnderleveledBuilder/awesome-short-drama-skills 1490★ 均为纯目录 / 合集形态，按目录先例不收；`short drama skill` 其余全已入库或 <20★；`wechat article skill`：aiworkskills/wechat-article-skills 717★ 与库内 wewrite 同属全流程大包不堆记观察、BND-1 318★ 无 LICENSE 且重叠不收、MaydayV 36★ 2026-10-19 后未更新记观察延续；`douyin skill`：zJay26/douyin-skills 60★ 封号风险先例不收，其余 <20★ 或采集 / 风控类不收；`ai video skill` 新冒头 topo-ai 49★ 即本轮收录，其余 <20★；skills.sh All Time 首页当日实测仍老面孔（hyperframes / mattpocock / vercel 系已入库或 dev / 设计向；flowkit reddit-automation 站内 1.2M install 对应 GitHub 25★、uizze ios-design 417.1K 对应 78★、runcomfy video-edit 442.1K 对应 62★、gencraft 351.1K 对应 0★，防刷量铁律均不收；Trending(24h) API 本轮实测已改为需 Vercel OIDC 认证，文本抓取与浏览器任务均返回 authentication_required、无登录前提下无法读取，记缺口不编造榜单）；skillhub.cn：站内抖音热点类 skill 成新需求信号（飙升榜查询、上升热点选题、实时热榜、视频号热点简报，均需 API Key 且无 GitHub 源码链接，无法交叉验证 0 收录）；X 浏览器扫描任务已派（只读指令），截至发稿未回，结果待补记；热度洞察一句话：资讯快报与音效正在补齐视频生产链的最后两块短板——选题有源头、成片有声音，而抖音热点选题工具的站内热度说明“拍什么”比“怎么拍”更缺趁手家伙
- 2026-10-30 补记：v3.3 X 信号轮补录 1 条（视频生产：10291124jcjc-dotcom/ai-anime-series AI 动画单元剧（固定原创角色 + 宫格故事板 + 即梦 Seedance 2.5 一次生成，一句话出一集，仓内有汤圆和油条 30 秒实证成片）179★，2026-10-28 推送，⚠️ LICENSE 文件存在但 SPDX 未识别），共 148 个 skills；星数刷新：lemo-opuscar 8730→9450、风格数 59→66 种（X 帖称 9800+★ 为作者约数，以 GitHub API 9450 为准）；X 信号 12 帖核验（只读无互动，@Hjn8899 登录态正常、未遇验证，窗口 2026-10-28 10:46 至 2026-10-30 10:46 北京）：去重：lemo-opuscar 库内已有仅刷新、火柴人 Skill 即库内 stickman-video-director、marketingskills 库内已有、awesome-short-drama-skills 纯目录形态先例不收；章节不合：pbakaus/impeccable 95567★ Apache-2.0（设计词汇 skill，设计向先例不收，设计去 AI 味需求记信号）、cathrynlavery/diagram-design 62971★ MIT（图表设计向不收）；记信号不收：@EianLu 代码出片 6 步工作流文章（65K 浏览 / 1304 收藏，无具名仓库）、@CyberAlice3269 口播视效包装 Skill（未给仓库名无法核验）、@dashu5ai 求推荐访谈长视频剪辑（现有工具不满意，需求缺口）、@mushengziyue Opus Clip 变现案例（商业产品非 skill，长视频自动切短视频 ARR 八位数自述）、@Passenger0522 朱雀检测 + 手改工作流（检测工具非 skill，平台审查趋严信号）、@WinterPHD8866 求推荐去 AI 味（需求存在但无答案）；热度洞察一句话：系列化是动画号的新门槛——角色固定 + 一句话一集的连载模式正在替代单条爆款抽卡，而口播与访谈剪辑仍是“有需求、无趁手工具”的缺口
- 2026-10-30：v3.3 追加 1 条（文案钩子 1 条：hongfamonvAI/hook-lab 短视频爆款拆解（/analyze 抓数据→前 3 秒 Hook 定类型判强度→脚本结构分段→风格标签→具体爆款原因→3 个小红书 / 视频号改写方向→结果库归档，aiposthub 10-11 实测 6 款中唯一能直接用）103★ MIT，2026-06-11 推送一年内），共 147 个 skills；星数刷新：video-shotcraft 13855→14766、guizang-product-video 872→886、opus-video-skills 345→383、ai-short-drama-skill 71→78、novel-to-ai-short-drama 31→32、short-drama-skills 95→96；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或已淘汰（导航 / dev / 安全 / LinkedIn / 游戏向不匹配先例）；补充关键词：`video skill` 全已入库或 hold（chengfeng-videocut-skills 3156★ README 当日实测仍声明公开 Runtime v0.4.11 不满足新 Skill ≥0.5.9 要求，hold 延续；dream-to-video-skill 375★ 解梦赛道窄 + 即梦网页登录自动化链路脆弱，暂缓延续）；`short drama skill` 全已入库或 <20★；`wechat article skill`：aiworkskills/wechat-article-skills 716★ 与库内 wewrite 同属全流程大包不堆记观察、MaydayV/wechat-article-skill 36★（风格 DNA 学习 + 一句话成文 + 草稿推送，SKILL.md 真实，但与 wewrite / md2wechat / gzh-design 三重重叠、无 LICENSE、2026-03-14 后未更新，记观察不堆）、BND-1 318★ 无 LICENSE 且重叠不收；`douyin skill`：zJay26/douyin-skills 60★ 封号风险先例不收，其余 <20★ 或采集 / 风控类不收；watch list：wshuyi/remotion-video-skill 437★ 仍无 LICENSE + Remotion 官方路由重叠续 hold、SpaceZephyr/creator-buddy 1769★ 仍无 LICENSE 且类目库已收暂缓、flowkit-labs/skills 25★ reddit-automation 记观察（Reddit 非中文搞钱主战场）、500bitcoins/recast 仍 0★、xiaolu-ai26/video-close-reading 1★ 均记观察、843645440/wechat-skill 132★ 与库内三重重叠待 X 信号再议、UnderleveledBuilder/awesome-short-drama-skills 1295★ 纯目录形态不收；skills.sh All Time / Trending（24h）仍老面孔：uizze 30.1K trending 对应 GitHub 71★ 站内 install 严重背离防刷量不收、gencraft-labs 15.7K trending 对应 GitHub 0★ 刷量嫌疑延续、prime-skills/runcomfy 441.6K All Time 对应 GitHub 60★ 刷量嫌疑延续、designed-by-ai 20★ 未达硬线且设计向、autonnel 5★ 未达硬线、antibrow / liarjs 系规避工具不收、masseater / rigorpilot / lark / azure / prisma 等 dev / 办公向章节不合；skillhub.cn 飙升榜：搜索引擎 1043.6 万、视频全能创作 136.0 万（Beatra 平台工具详情页无 GitHub 源码链接无法交叉验证 0 收录，记需求信号）、防诈专家 139.0 万新上榜；公开网页搜索补信号：aiposthub 10-11 视频 skill 选型文佐证 HyperFrames / Remotion / OpenMontage / Higgsfield / hook-lab 路线、hsingdaily IG 13 skills 即库内 instagram-agent-skill 去重、debpalash/VoiceStudio 94433★ 为独立本地配音工具非 skill 形态不收（记语音克隆配音需求信号）；X 浏览器扫描任务截至发稿仍在跑（@Hjn8899 登录态正常，已见去 AI 味讨论帖在扫），结果待下档补记；X 全程只读无互动；热度洞察一句话：爆款拆解正在从“看感觉”变成“可复用的拆解动作”（hook-lab 把一条爆款拆成数据面板 + Hook 类型 + 改写方向并归档），而视频人群的配音环节开始转向本地语音克隆——能拆、能改、能归档的 skill 比单点生成更值钱
- 2026-10-29：v3.2 追加 5 条（视频生产 4 条：maxazure/video-editing-skill 小红书/抖音/视频号三平台剪辑大流水线（80+ 平台雷区 lint + 审批收据，发布只出上传包不直传）205★（⚠️ 暂无 LICENSE）、pycodebr/heditor 风格化创意剪辑（30+ 命名风格 + 钩子换头 splice，HyperFrames 本地渲染）103★（⚠️ LICENSE 未识别）、chang416/cutcraft 对话式剪片（字幕三方案预览图 + 逐句改稿可逆）53★ MIT、Pluviobyte/awesome-talking-head-skills 口播博主动作蒸馏（5 风格 + analyzer，10-27 新库，X 原帖 @Pluvio9yte 22.8K 浏览/224 收藏，只学动作节奏、不喂样本、不克隆脸声、标注 AI 生成）；文案钩子 1 条：rediumvex/viral-hooks-skill 100 钩子公式 × 10 心理触发（每次配 3 条混搭）113★ MIT），共 146 个 skills；去重/淘汰/记信号：GitHub `claude skills` 前 15 全已入库或已淘汰（导航/ dev /安全/LinkedIn 场景不匹配先例）；Jaycheng1103/chatgpt-video-editing-skills（607★ MIT，setup + 8 步剪辑双 skill）与库内 video-use 重叠不另立；znyupup/ai-video-editing-skill（168★ MIT，旅行 vlog 自动剪辑）与本轮 maxazure 重叠、赛道更窄不堆；843645440/wechat-skill（128★，排版确定性渲染器 + 校验）与库内 md2wechat/gzh-design/wewrite 三重重叠待 X 信号再议；aiworkskills/wechat-article-skills（715★ Apache-2.0，9 子 skill 公众号一条龙，默认只写草稿箱）与库内 wewrite 同属全流程大包不堆（默认 draft + sticker 子 skill 为差异化点，记观察）；gainubi/wechat-skills（172★，无 LICENSE，2026-05-21 后未更新）与 BND-1/wechat_article_skills（318★，无 LICENSE，2026-01-16 后未更新）重叠且久未更新不收；zJay26/douyin-skills（60★）10-25 封号风险一致性先例延续不收；UnderleveledBuilder/awesome-short-drama-skills（1154★）纯目录形态先例不收；X 侧已核验：@Pluvio9yte 数字人口播 Article（2026-10-28 20:26 北京）→收录 talking-head；@liangzhu_AI LinkedIn 17-skill 帖（2026-10-28 10:20 北京，1703 浏览）即 charlie947/social-media-skills，v3.0 已淘汰（LinkedIn 核心）不重复算；其余 X 浏览器任务与 skills.sh/skillhub.cn 浏览器任务报告截至发稿仍未送达，结果待下档补记；X 全程只读无互动；热度洞察一句话：剪辑 skill 正在分化成三条线——平台过审流水线（maxazure）、风格化创意剪辑（heditor）、对话式改稿（cutcraft），而数字人口播的瓶颈已从“能不能生成”变成“动作说明书够不够具体”
- 2026-10-28 补记：v3.1 追加 2 条（视频生产 1 条：konlu/story-studio 历史/人物故事视频号一条龙（选题核实→钩子→正文→豆包配音→本地字音对齐→三画风分镜→剪映草稿导出）175★ MIT，带货与播放数据为作者自述未核验、克隆音色须自备授权音频；去 AI 味 1 条：Nanako0129/sepia 架构级去 AI 味 6 子 skill（review/refactor 最常用，Import code 导入坑已注）3526★ MIT，去 AI 味计 15→16 条），共 141 个 skills；星数刷新：lemo-opuscar 51→59 种风格、3064→8730★；迟到 X 报告闭环（只读无互动，@Hjn8899 登录态正常、未遇验证；两帖已在 v3.0 记过的不重复算）：@Tanghulu188 Story Studio→收录、@QQTeng sepia（原帖链接经 fxtwitter 展开核实为 Nanako0129/sepia）→收录、@vista8 Hallmark→库内已有（Nutlope/hallmark）仅作刷屏佐证、@liangzhu_AI charlie947→v3.0 已记淘汰不重复；去重/淘汰/记信号：tigerless-labs/autoharness 10932★ MIT（自学习 skill 层，dev 向章节不合；Windows python3 钩子静默失败为实测踩坑，记信号不收）、UnderleveledBuilder/awesome-short-drama-skills（纯目录形态，按目录先例不收；AXIS 拆解方法论记信号：短剧 skill 须用对照组实测，收藏≠会用）、Skillry/LaunchMotion（无 GitHub 仓库，平台产品不收；卖 skill 平台月入自述记市场信号）、Smaug Humanizer（仅 Hugging Face 线索，无可核验 GitHub skill 不收）、Creator Buddy（SpaceZephyr/creator-buddy 1737★，无 LICENSE；类目库已收，本库暂缓不堆，待授权补齐再议）、Obsidian skills/Cloudflare security-audit/MotionSites/skill-forge（笔记/安全/设计向或仓库路径未核实，章节不合或无法交叉验证，均不收）；X 热度洞察一句话：视频人群要一句话跑通选题到剪映草稿并挂车带货的全流程，去 AI 味人群要带依据的最小改写，同时 demo 落地与短剧套壳正被对照组实测质疑——收藏和 star 不再等于好用
- 2026-10-28：v3.0 追加 1 条（去 AI 味 1 条：larashero3-dotcom/lieflat-less-ai-tone 证据驱动中文去 AI 味（两轮实测：629 篇对照 + 270 对同题配对，约 520 万字、100+ 指标；先出检测报告、用户点头再改写复测，SKILL.md + detect.py + DETECT.md + 案例齐全）4333★（⚠️ CC BY-NC 4.0，商用接单前需作者授权），去 AI 味计 14→15 条），共 139 个 skills；去重/淘汰/记信号：X 信号 2 帖核验（只读无互动，@Hjn8899 登录态正常、未遇验证，原帖经 fxtwitter API 逐条直读核验）：@GaoXiaoxiao2022（2026-10-28 09:07 北京）推荐 lieflat-less-ai-tone→收录；@liangzhu_AI（2026-10-28 10:20 北京）推荐 charlie947/social-media-skills 17 skills 4383★ MIT 今日更新→未收：hook-generator/post-scorer 均为 LinkedIn 定制、post-scorer 真实数据需 Apify，按 sergebulaev/linkedin-skills 三次淘汰先例（LinkedIn 场景与中文搞钱人群不匹配）需求匹配不过，整库不入，reels-scripting/youtube-thumbnail 通用模块可待单拎评估；GitHub `claude skills` 前 15 全已入库或 dev/平台向不匹配；skills.sh All Time/Trending 仍老面孔为主：新冒头 uizze/uizze 71★（站内 78 万 install 严重背离，防刷量铁律不收；设计向章节亦不合）、flowkit-labs/skills 23★（reddit-automation 方法干净：人工复核后发、诚实披露，但刚过硬线且 Reddit 非中文搞钱主战场，记观察）、gencraft-labs 0★ 刷量嫌疑延续、prime-skills/runcomfy 60★ 刷量嫌疑延续、iannuttall/seo 597★（Search Console 真实数据 SEO，MCP/CLI 为主、与库内 claude-seo + geo-seo 重叠，记信号不堆）、binance-skills-hub 1095★（加密钱包 Agent、无 LICENSE、章节不合）、AliceMarket 143★（金融数据 MCP、无 LICENSE、章节不合）、ponytail 178266★（dev 向）、autonnel 5★/designed-by-ai 20★ 未达硬线、antibrow/liarjs 系规避工具不收；观察项续 hold：chengfeng-videocut（公开 Runtime 仍 v0.4.11，不满足新 Skill ≥0.5.9）、wshuyi/remotion-video-skill（433★ 仍无 LICENSE + Remotion 官方路由重叠）、500bitcoins/recast 仍 0★、xiaolu-ai26/video-close-reading 仍 0★；skillhub.cn 飙升榜：搜索引擎 799.6 万、编程专家 Pro 526.0 万、视频全能创作 114.8 万、文章去 AI 味 77.8 万，抽查视频全能创作详情页（Beatra 平台工具）无 GitHub 源码链接、无法交叉验证 0 收录；X 热度洞察一句话：去 AI 味正在从“凭感觉改写”升级为“先拿数据报告、再动手改”的证据路线——中文搞钱人群要的是改前能讲清依据、改后能复测的家伙，而不是又一张禁用词表
- 2026-10-26 晚：v2.9 追加 4 条（视频生产 2 条：andyhuo520/digital-human-koubo 一张照片出数字人口播（5 档风格+48 包装组件+先报价后生成，Renoise credits 按量付）761★、eternityspring/shuohao-skills AI 短剧 7 件套（大纲→角色→美术→剧本→走位→分镜，Node 标准库零 API 依赖）5418★；去 AI 味 2 条：op7418/Humanizer-zh 中文去 AI 味 31 条模式清单（保事实保声音，不承诺过检测）21083★、Nutlope/hallmark 网页去 AI 味 16 条硬底线+sloplint（与 kill-ai-slop 互补）36633★；注：Humanizer-zh 此前多轮记为“已有”，实查本库去 AI 味 12 条中无其独立条目、仅章节注提及，本轮补立，去 AI 味计 12→14 条），共 138 个 skills；星数刷新：video-shotcraft 12170→13855、prompt-master 14345→15116、ai-copywriter 1207→1232、qu-ai-wei 690→700、humanizer-skill 281→291、kangarooking viral-copywriting 67→74、opus-video-skills 320→345、motion-graphics-music-video 184→187、guizang-product-video 831→872、qiaomu 6229→6399、blader/humanizer 58140→61069、sweety-handdraw-video 742→891、marketingskills 54281→56714、vivy-yi 小红书 492→506；去重/淘汰/记信号：X 信号 10 帖命中（只读无互动，@Hjn8899 登录态正常、未遇验证）：Humanizer-zh、digital-human-koubo、shuohao-skills 多帖重复出现；ZJU-REAL/Easel 4115★ 为社媒 Agent 整机（OpenClaw agent + 多平台发布链路，按 autoclaw/white0dew 一致性未收）、Panniantong/Agent-Reach 103777★ 为搜索 CLI 工具非 skill 形态未收；Diagram Design 仓库名截断无法核验 + 图表设计向章节不合未收；Grok Bot 选题玩法为方法帖、非 GitHub skill 且属另一管线未收；@leo_xiaolei 手绘口播为库内 sweety-handdraw-video 进度更新不另立；xuejoker 9 项清单中 baoyu 系/blader/humanizer 库内已有、xhs-visual-director 仓库名截断无法核验；wxg8866 6 项清单全去重（awesome-gpt-image-2 提示词合集非 skill 先例）；DTC 续 hold（27★、双 owner 同名仓来源不明、SKILL.md 默认开 analytics 上报）；chengfeng-videocut 续 hold（公开 Runtime 仍 v0.4.11，不满足新 Skill ≥0.5.9 要求）；wshuyi/remotion-video-skill 仍无 LICENSE 且与 Remotion 官方路由重叠未收；skills.sh All Time/Trending 仍老面孔为主，新冒头 uizze 系 GitHub 仅 68★（与站内 75 万 install 严重背离，防刷量铁律不收）、gencraft-labs 系刷量嫌疑延续、hyperframes/remotion-dev 系库内已有；skillhub.cn 热榜轮：下载榜前列仍编程类断层领先，视频全能创作 121.6 万、去 AI 味文章工具 81.7 万、李白 93.2 万，抽查 5 详情页均无本 skill GitHub 源码链接、无法交叉验证 0 收录；X 热度洞察一句话：数字人+短剧成片 skill 正在接管视频生产章，而去 AI 味从“改写文字”扩到“网页一眼 AI 味”——中文搞钱人群要的是装上就能出片、发前能过关的整套家伙
- 2026-10-25 晚：v2.8 追加 5 条（视频生产 5 条：browser-use/video-use 对话剪片（转写稿出发+点头后剪+切点自检+project.md 记忆）29832★、JimLiu/baocut 可编辑视频（转录/双语字幕/翻译配音/剪辑一条龙，需装 App）1471★（LICENSE 文件存在但 SPDX 未识别，已警告）、nexu-io/html-video HTML 写代码出视频（文章/仓库链接→模板→本地渲染，21 模板）4754★、ahkamboh/agent-caption 本地精准字幕（强制对齐时间轴绝不漂移）38★、Mr-funny/hbg-classical-poem-silk-video 古诗国风竖屏（逐句一景+毛笔字逐字题写，需 Docker + Gemini I2V）373★），Remotion 条目安装源更新为独立仓 remotion-dev/skills（5703★，⚠️ 该仓暂无 LICENSE，已警告），共 134 个 skills；去重/淘汰/记信号：sergebulaev/linkedin-skills 5187★ 第三次复核仍淘汰——LinkedIn 场景与中文搞钱人群需求不匹配（10-17、10-21 两轮先例延续，本轮 X 17 帖亦无任何 LinkedIn 需求信号佐证；本轮初稿误收后已回滚，计数随之修正）；X 信号 17 帖命中（只读无互动，@Hjn8899 登录态正常、未遇验证）：代码做视频成竞争主线（Remotion 官方 skills 独立仓、ffmpeg-skill、8 视频 Skill 合集、火柴人更新、BaoCut、Lemo-Opuscar、Seedance 2.5+即梦流程、video-shotcraft 均已覆盖或已入库）；合集内 ahkamboh/inkling 仅 2★、ahkamboh/scrolltape 仅 4★ 未达硬线未收；Jakeschincariol/replica-skill 5505★ 与 SawyerHood/dev-browser 6698★ 为开发向、与本库搞钱+视频受众不匹配未收；Bomx/super-video-maker-skill 322★（无 LICENSE）为跨工具编排大包，与库内 Hyperframes/Remotion/ffmpeg 覆盖重叠，按整库大包先例不另立；wx4766/html-to-video 109★ 为渲染原语、与 nexu-io/html-video 重叠不堆；enesozturk/dimensional-drawing 为 UI 尺寸图设计工具、非五章优先类未收；TermiX 赚钱 Skills 平台叙事无已验证订单证据未收；小红书起号 10 Skill 合集未列具体名字无法核验、Muse 全自动运营小红书讨论记封号风险信号；skills.sh All Time/Trending 仍为老面孔，trending 冒头的 mbfinotti 销售/RevOps/广告三包 GitHub 仅 3/1/2★、limrun-inc/skills 仅 2★，站内热度与 GitHub 背离、按防刷量铁律不收；skillhub.cn 热榜轮：下载榜前 15 仍是编程类断层领先，详情页均无 GitHub 源码链接无法交叉验证 0 收录；新需求信号：短视频爆款 8 维拆解与反向二创（3.0万）、AI 视频创作师（1.1万）、AdMapix 广告投放（53.0万）、公众号爆款封面生成器（19.6万）、小红薯轮播图（5.5万）；X 热度洞察一句话：视频 skill 的竞争已从“能不能做”转向“能不能稳定批量出片、按行业卖月包”——而获客端的新变量是 LinkedIn：英文 B2B 获客正在复制 X/TikTok 的“钩子+批准后才发”打法
- 2026-10-25：v2.7 原帖复核轮追加 8 条（营销增长 2 条：sharbelxyz/x-bookmarks X 收藏夹变行动清单（拉取→分类→行动建议→定期摘要）290★（无 LICENSE，已警告）、Jakeschincariol/x-agent-skill X 账号全流程（21 钩子公式+线程+回复+主页评分+周计划+分析审计，批准后才发）41★；去 AI 味 5 条：hardikpandya/stop-slop 删 AI 痕迹三件套 18315★、MrGeDiao/shuorenhua 中文优先说人话 2257★、jzOcb/writing-style-skill 文风自动学习模板 273★（无 LICENSE，已警告）、Anbeeld/WRITING.md 人味规则集 381★、adewale/anti-slop-writing 具体细节编辑测试 21★（刚过硬线）；提示词 1 条：alchaincyf/nuwa-skill 蒸馏任何人的思维方式 35832★），共 129 个 skills；去重/淘汰/记信号：水哥AI 8 skill 对应 7 链接（X Viral 与 X Audit 同仓 Jakeschincariol/x-agent-skill），其中 rohunvora/x-research-skill 与 sergebulaev/x-skills（Humanizer 子 skill）库内已有，tweet-md/skill 1★ 与 ceoguy/x-algorithm-skill 1★ 未达硬线（库内 twitter-algorithm-optimizer 条目源自 ComposioHQ awesome 合集，非 ceoguy），alberduris/skills x-twitter 为整仓 21★ 且 X API 发布/互动管理自动化风险 + 与库内两套 X 创作包重叠，未收；Haosen 去 AI 味清单 22 名（19 附链接、3 未附链接）：stop-slop-zh 6★ 未达硬线，chatgpt-comparison-detection（HC3 语料/检测器）与 AIGC_text_detector（ICLR 论文代码）非 skill 形态，baibanbao/qu-ai-wei 73★ 同名已有更强条目（LifelongLazyLearner 690★，原帖已提醒勿混淆）不堆同名分叉，hylarucoder/ai-flavor-remover 1189★ 但仅 README 内一段 prompt、无 SKILL.md、无 LICENSE、仅 Gemini 2.5 Pro 测试，yzhao062/agent-style 725★ 为 RULES.md 通用写作规则、非打包 skill 且无 LICENSE，dongbeixiaohuo/writing-agent 439★ 为独立 Windows 写作客户端（harness，RC 版）非 skill，iniwap/AIWriteX 2143★ 为公众号全自动工具（非 skill）+ 洗稿/多账号自动发布风险；已入库去重：blader/humanizer、op7418/Humanizer-zh（已有独立 skill 在用）、zenstory-ai/oh-story-claudecode、Leonxlnx/taste-skill（v2.2 已淘汰：前端设计向，原帖亦提醒非中文改稿工具）；未附链接无法核验 3 项：openai-detector、humanize-text、De-AI-Prompt-Enhancer（仅名称线索，不认定与库内 OUBIGFA 条目同一）；Marvin Grok Bot 10 工作流属另一管线，不入本库；X 热度洞察一句话：去 AI 味已从单点改写卷成“检测→改写→文风学习”全链条，而 X 运营 skill 的分水岭是“批准后才发”——带人工点头的才配进库
- 2026-10-25 补记（skillhub.cn 热榜轮）：下载热榜前 15 + 最近更新排序第一页 24 条共 39 条，详情页均无 GitHub 源码链接（ClawHub 来源链接不等于 GitHub 源码，已区分），无法做 star + 更新时间交叉验证，0 收录；需求信号：编程类仍占榜首（编程大神 900.7 万、搜索引擎 856.8 万、编程专家Pro 526.5 万），视频全能创作（短视频/图片/音乐/音频/配音/口播/数字人）117.2 万；最近更新页 humanizer-zh 同名不同作者出现 6 条（1.2 万–24.3 万，含 1 条 Pay Skill），中文去 AI 味是站内高频新上类目，与 X 侧去 AI 味信号一致；“最近上新”实际为按更新时间排序，非严格首发
- 2026-10-25：v2.6 X 信号轮追加 1 条（营销增长：kangarooking/x-skills X 推文创作全链路（收集→筛选→创作→草稿箱，人工点头后才真发）340★），共 121 个 skills；星数刷新：qu-ai-wei 660→690、calesthio/OpenMontage 70348→71617；X 信号 10 帖命中（只读无互动，@Hjn8899 登录态正常、未遇验证）比对：MarketerHub Vox 风格工作流（/skill-creator 库内已有 + Higgsfield Seedance 2.5，已覆盖）、Seanvon OpenMontage 帖（库内已有，仅刷新星数）、Haosen Anatomy × OpenMAIC（Anatomy 库内已有；OpenMAIC 本体为清华多智能体互动课堂教育平台、章节不匹配，未收）、Haosen 去 AI 味 3 步法（方法帖无新增可核验仓库，记需求信号）、luogo 双 skill 帖（x-create 即本次收录的 kangarooking/x-skills，qu-ai-wei 库内已有仅刷新）、月明抖音文案抓取系列（zzyong24/moonlit-douyin-transcribe 等 4 仓均 0–2★，未达硬线，未收，但记抖音文案抓取拆解需求信号）、水哥AI X 运营 8 skill 帖与 Marvin Grok Bot 10 工作流（原帖复核进行中，结果另起批次）、陈大黄变现风险讨论（skill 文件纯 Markdown 无防复制、闲鱼 1 元打包，记市场信号：卖文件难跑通，价值在装上能用的服务）、农夫求推荐帖（superpowers 系 dev 向先例，未收）；skillhub.cn 热榜轮仍进行中，结果另起批次；X 热度洞察一句话：中文搞钱人群此刻要的是“选题→成稿→草稿箱”这种人工点头的完整运营流水线，而不是单点提示词
- 2026-10-25：v2.5 追加 8 条（视频生产 6 条：xixihhhh/ai-short-drama-skill Dramake 文字到 AI 短剧成片（故事诊断→剧本→角色母版→分镜→模型与费用路线→配音→质检，父段验收门禁）71★、muxia0396/novel-to-ai-short-drama-skill 小说改编导演台本（时长账本逐镜秒数闭合）31★、YvonneMovingon/short-drama-skills 短剧 prompt 规则 7 件套（叙事拆解/情绪/动态/连贯拆分/三档润色，LuxReal 管线沉淀）95★、gnipbao/codex-whiteboard-video-skill 本地白板手绘视频（30 风格，Codex 适配本地引擎）343★、tuzhechen2005/opus-video-skills Opus 5.5 纯代码视频（水彩动画+动态字体，零生成模型）320★（LICENSE 文件存在但 SPDX 未识别，已警告）、makevoid/motion-graphics-music-video-skill Opus 5.5 音乐 MV 全流程（GPT 生图+MiniMax H3 动画，成本约 $30 Fal + 3M tokens / 3 分钟歌已注明）184★；去 AI 味 2 条：ilien-dev/quiron 量得出来的英文去 AI 味（对照人类写作实测基线测量，博客/小说/西班牙语语体）60★（AGPL-3.0 已声明）、numen-tech/slopornot 5 遍去味+声音指纹+本机检测（7 语）56★），共 120 个 skills；星数刷新：sergebulaev/tiktok-skills 69→90（库内已分拆 tt-hook-scripter / tt-trend-mapper / tt-humanizer 三条同步刷新，其余子 skill 与库内已有文案/营销条目重叠不另立）；淘汰/去重/记信号：GitHub `claude skills` 前 15 全已入库或 dev/安全/汽车向不匹配；`xiaohongshu skill` 关键词 white0dew/autoclaw（封号风险先例）/ freestylefly（付费 API 包装）/ DeliciousBuding（自动发布类）/ ibreez3（已淘汰）均未收，kiki-lgtm-dot/xiaohongshu-skill（21★，同作者 light-retro 已收不堆作者），Angiin 19★ / OnePieceLwc 18★ 未达硬线；seedance 关键词 robonuggets/LeoYeAI/alchaincyf 均已入库；营销整库大包 nowork-studio/notfair-plugin（4056★）/ ericosiu/ai-marketing-skills（3724★）/ aaron-he-zhu/aaron-marketing-skills（3012★）/ zubair-trabzada/ai-marketing-claude（2795★）/ kostja94/marketing-skills（1061★）/ LeoYeAI/openclaw-marketing-skills（1049★，LICENSE 未识别）与库内 marketingskills / irinabuht 整库重叠，不另立；zJay26/douyin-skills（59★，MIT，含发布/点赞/评论互动动作，按 white0dew/autoclaw 封号风险一致性未收）；mediastormDev/dream-to-video-skill（373★，解梦视频赛道窄+即梦网页登录自动化链路脆弱，暂缓记观察）；Agentchengfeng/chengfeng-videocut-skills（3128★，官方 README 当日仍声明公开 Runtime v0.4.11 不满足新 Skill ≥0.5.9 要求、装上不能用新工作台命令，v2.3 hold 延续）；wshuyi/remotion-video-skill（430★，无 LICENSE，与库内 Remotion 官方路由 + video-shotcraft 重叠，未收）；UnderleveledBuilder/awesome-short-drama-skills（772★，纯目录形态，按目录先例未收，但记短剧需求信号）；LearnPrompt/awesome-seedance（2266★）/ zhuyansen/awesome-claude-video-skills（886★，提示词/导航合集形态，未收）；zczjyq/de-AIGC-skill（32★）/ crabin/paper-humanizer-skill（128★，学术论文向，按 crabin 先例未收）；500bitcoins/recast 仍 0★（10-24 更新，继续记观察）、xiaolu-ai26/video-close-reading 仍 0★（继续记观察）、mcncarl/jianying-headless 已 404；skills.sh All Time/Trending 均为老面孔（vercel-labs/mattpocock/hyperframes 已入库/superpowers 分叉系/open.feishu.cn），gencraft-labs 15.2K trending 对应 GitHub 0★（刷量嫌疑再验证）、flowkit 20★ 未达 >20 硬线、autonnel 5★ / mbfinotti 3★ 未达标、antibrow 反检测浏览器 20★ 未达硬线且属规避工具；skillhub.cn 热榜轮与 X 信号轮进行中（browser task 已派，只读），结果另起批次补记；热度洞察一句话（GitHub 侧）：AI 短剧生产成套出现（Dramake/小说改编/短剧 prompt 规则三连发）+ Opus 5.5 纯代码视频路线成型，视频 skill 的主攻方向从单点生成转向“成套生产线”
- 2026-10-24：v2.4 追加 3 条（视频生产 1 条：sugarforever/boring-video-studio 视频策划全链路（选题研究→成文→节拍→口播稿→分镜→故事板→HyperFrames 成片，@verysmallwoods 日常在用、口播稿去 AI 味调教实证）184★；营销增长 2 条：kiki-lgtm-dot/light-retro-collage-xiaohongshu-skill 轻复古拼贴风小红书知识图文（选题→查证→文案→插画→动态排版→质检）25★、Irixil/xiaohongshu-skill 小红书知识图解+长文排版发布（Gate 0–5 选题严选+母稿保护+发布门）22★（无 LICENSE，已警告）），共 112 个 skills；淘汰/去重/记信号：ibreez3/xiaohongshu-skill（21★，自动发布/评论/点赞类，与 white0dew/autoclaw 同属封号风险，按一致性未收）、500bitcoins/recast（0★ 当日新建，Seedance 2.5 改视频 skill、SKILL.md 方法论真实，但零 star 按 video-close-reading 先例记观察）、kiki-lgtm-dot/xiaohongshu-skill（21★，同作者 light-retro 已收不堆作者，记信号）、Haseebi-khan/Claude-Skills（6★ 未达标）；skills.sh All Time/Trending 均为老面孔（vercel-labs/mattpocock/hyperframes/superpowers 分叉系/runcomfy/open.feishu.cn），autonnel/mbfinotti 销售类 trending 但 GitHub 仅 5★/1★（10-19 已淘汰），无新货；skillhub.cn 飙升榜（搜索引擎 799.6万/编程专家Pro 526.0万/视频全能创作 114.8万/文章去AI味 77.8万）全站内无 GitHub 源码、无法交叉验证，0 收录（新需求信号：标书写作专家 37.1万、DKnownAI Guard 10.1万）；GitHub `claude skills` 前 15 全已入库或 dev/安全/汽车向不匹配，`xiaohongshu skill` 关键词命中今日 2 条收录；X 信号 11 帖命中（只读无互动，@Hjn8899 登录态正常、未遇验证）：Seedance 2.5 改图/改视频 edit 类 skill 48h 内出现 3 个独立实现（@500altcoins 开源版、scenario.com 版、Dola 版）成最热视频趋势；中文口播稿去 AI 味是视频圈真实痛点（@verysmallwoods）；@CrazyKaomei 火柴人 skill 目标冲击 1w star（库内已有）；指定账号 9 个近 3 天无 skills 推荐帖；X 热度洞察一句话：视频制作类 skill 正在从"生成"转向"改"——Seedance 2.5 edit 让"改一个细节、其余不动"成为新刚需，而中文搞钱人群要的是"选题到发布"的完整中文流水线
- 2026-10-22：v2.3 X 信号轮追加 10 条（视频生产 4 条：rossark0/rossark-motion-skill SVG 转 60 帧专业动画方法论+小引擎 296★、Vincentwei1021/anything2explainer 黑底 MG 科普讲解视频全流程（Remotion+QC）2687★（无 LICENSE，授权警告）、garycaogan/pixel-diary 像素日记爆款复刻引擎（B 站 3 天 100 万播放实证）10★、kajisho5/ffmpeg-skill 本地视频剪辑 42 工具+MCP 2048★；文案钩子 1 条：modengsir/shangdan-post-skill 商单前置质检员（Brief 拆解+钩子）1★ 新库待观察；营销增长 4 条：dreammis/social-auto-upload 多平台一键分发 18 skills 15731★、isjiamu/gzh-design-skill 公众号排版引擎 4119★（AGPL-3.0 已声明）、geekjourneyx/md2wechat-skill 公众号创作发布 CLI 3753★（Source-Available/BSL 变体，已警告非 OSI 开源）、xianyu110/ecommerce-image-skills 12 电商出图 skills 108★；去 AI 味 1 条：yetone/kill-ai-slop vibe-coded 网页去 AI 味扫描器+field guide 1377★），共 109 个 skills；淘汰/去重/记信号：Kianzzz/xilo-opus-video（库内已有 v2.1，去重）、luongnv89/claude-howto（43348★，Claude Code 实战指南、dev 向不匹配）、perryyang/hn-ai-slop·codetips/avoid-ai-writing（404 无效）、mcncarl/jianying-headless（剪映自动化热点，但律师函存续风险，hold）、Agentchengfeng/chengfeng-videocut-skills（3119★，公开 Runtime 仍不满足新 Skill 要求、装上不能用，hold）、travisvn/awesome-claude-skills（纯目录平台，buildwithclaude 先例）、HarleyCoops/Math-To-Manim（2799★，数学动画垂类过窄，记观察）、xiaolu-ai26/video-close-reading（0★ 自荐新库，方法论真实，记观察）；skills.sh All Time/Trending 均为老面孔（mattpocock/hyperframes/superpowers 分叉系/runcomfy/open.feishu.cn），无新货；skillhub.cn 热榜仍全站内无 GitHub 源码（搜索引擎 709.7万/编程专家 521.2万/视频号爆款拆解 70.5万/文章去AI味 76.3万），无法交叉验证，0 收录；GitHub `claude skills` 前 15 全已入库或 dev/安全/汽车向不匹配，新建仓（9-10 月）最高仅 7★；X 信号 40 帖全开原帖核实（只读无互动）：内容分发/获客类 skill 成新热点（social-auto-upload/gzh-design/md2wechat/ecommerce-image）、Opus 5.5 代码渲染视频路线成体系（@yaohongan2025 长文 5 路 10 skill）、去 AI 味成独立热门品类（三帖共推）、Lemo-Opuscar 史诗级更新带动多人实测（库内已有）；X 热度洞察一句话：中文搞钱人群此刻要的是"装上就能产出内容、吃到分发红利"的交付型 skill，分发环节（上传/排版/出图）比生产环节更缺
- 2026-10-20：v2.2 追加 1 条（视频生产：calesthio/OpenMontage AI 剪辑工作室（12 条制片流水线、49 个 skills：HeyGen 一键成片/Remotion 代码成片/数字人/真实素材混剪，9K fork 13% fork 比有机验证）70348★），共 99 个 skills；淘汰/去重：sergebulaev/linkedin-skills（5007★，三维中需求匹配不过——LinkedIn 场景与中文搞钱人群不匹配，10-17 一致性先例延续）、davepoon/buildwithclaude（3661★，纯目录平台、无自有 SKILL.md）、addyosmani/agent-skills（109011★）、Leonxlnx/taste-skill（99921★）、tt-a1i/archify（86516★）、obra/superpowers（302645★）、Jakeschincariol/replica-skill（3757★）、aldegad/sprite-gen（2943★，均为 dev/coding-agent 向、与五章节不匹配；星数暴涨但场景错配）；skills.sh 榜单仍是老面孔（superpowers 分叉系/runcomfy/open.feishu.cn/microsoft-azure），无新货；skillhub.cn 热榜（视频号爆款短视频拆解 69.3万/视频号挂车爆单脚本 40.3万/文章去AI味 72.2万）仍全站内无 GitHub 源码、无法交叉验证，0 收录；X 信号 9 帖命中（只读无互动）：@leo_xiaolei sweety-handdraw-video v1.4 重大更新 571赞/5.5万浏览（库内已有，覆盖领先）、@xoyif63862452 小红书起号 7 skills 流水线（AgentReach/openCLI 无仓库、其余库内已有）、@ClaudeCodeBase（日文）视频 AI 5 选含 OpenMontage→收录；X 热度洞察一句话：中文搞钱人群此刻要的是"装上就能产出内容、吃到视频/图文补贴"的交付型 skill
- 2026-10-19：v2.1 X 信号轮追加 6 条（视频生产 5 条：HeyChengC/wallstreet-explainer 华尔街式财经解读短片（真实素材+数字可视化+钩子自选）172★、threerocks/sweety-handdraw-video 手绘口播视频（逐笔描线+配音对齐，v1.4.1）742★、Kianzzz/xilo-opus-video Opus 5.5 写代码做视频（三方案竞标+brief.md 复用）207★、chuspeeism/dashi-animationstyle 7 套风格中文知识口播动画 100★、op7418/guizang-product-video-skill 软件更新宣传片（复用真实产品组件）831★；营销增长 1 条：marswaveai/skills ListenHub 一稿多发内容复用包 79★），共 98 个 skills；淘汰/记信号：feicaiclub/ad-storyboarder（3★ 未达硬线，广告成本账方法论记信号）、LearnPrompt/ai-news-radar（1785★，SKILL.md 为项目维护用、本体是监控工具，TrendRadar 先例，记早报新闻雷达需求信号）、Vincentwei1021/mg-styles-15（1336★，风格画廊无 SKILL.md、非 skill 形态）、threeaus/creator-style-kit（2★）、maobidao/douyin-oral-script-writer（0★）、ceoniuer/liuren-writing-skills（0★，刘韧去 AI 味写作 skill 记工具化信号）、wtt-code-animation-studio/archival-doc（无相关仓库）、bojieli/agentreach（181★，SSH 远程执行工具、章节不匹配）；@boz_wave 短剧 83 仓库帖（截图无仓库链接不可验证，盲测"10 个编剧 skill 仅 5 个三局全赢"记需求信号）、@xoyif63862452 小红书 7 skills（NotebookLM/Remotion/Humanizer-zh/baoyu 库内已有，AgentReach/openCLI 无仓库，流水线方法论记信号）、Answer me with HTML（dev 向，10-18 已淘汰）、@bkdgiffug Seedance Skill OS（库内已有，去重）；指定账号 6 个近 48h 无 skills 推荐帖；X 全程只读无互动、未遇真人验证
- 2026-10-19：v2.0 追加 4 条（视频生产 4 条：higgsfield-ai/skills Higgsfield 官方 8 件套（30+ 模型生成+Marketing Studio 品牌广告+Virality Predictor 爆款打分）1326★、robonuggets/seedance-skill App/SaaS 液态玻璃宣传片（截图→成片，成本透明 $3/10秒）107★、LeoYeAI/seedance-skills 导演级 Seedance prompt OS（28 模块化 skills+6 国语言）47★、alchaincyf/seedance-skill 白模驱动几何级精确运镜（渲染前几何体检+提示词从实测几何生成）41★），共 92 个 skills；淘汰/去重：cv-cat/XhsSkills（228★，小红书爬虫 API 封装，与 white0dew/autoclaw 自动发布类同属封号风险，按一致性未收）、gencraft-labs/skills（skills.sh 24h trending 15.4K install 对应 GitHub 0★，刷量嫌疑）、autonnel/autonnel-skills（5★ 未达标）、mbfinotti/sales-skills（1★ 未达标）、noahneancy-byte/create-xiaohongshu-ai-explainers（24★，仅一句 README、无 SKILL.md）、zhangpeicheng8788-ux/xhs-skill（46★，自动发布类）、11Yuxuanyang/seedance-viral-forge（20★ 未达硬线）、zhouwei713/fpv-immersive-video-prompting（94★，同作者 seedance-prompt 已收不堆作者，先例延续）；skills.sh Trending(24h) 新面孔交叉验证：higgsfield-ai 真热门收录、gencraft-labs 刷量嫌疑淘汰；skillhub.cn 最近上新 10 条（WorkBuddy 指南 13.8万/搜索引擎 406.3万下载等）与下载热榜 10 条（编程类 400万+）均无 GitHub 源码链接、无法交叉验证，0 收录；X 热度洞察 browser task 进行中，结果另起 v2.1 批次
- 2026-10-18：v1.9 追加 3 条（视频生产 3 条：alchaincyf/huashu-art-motion 中文艺术动画（36 实做风格+16 研究配方+9 种解说动画语法：镜头表→lint→逐镜渲染→拼接→QA→交付全链路）4381★、lemomo-ai/lemo-opuscar 51 种影片风格提示词（每种配纯代码样片+OPUSCAR 98 奥斯卡百年风格库，零视频模型成本；风格为 Opus 5.5 调优已注明）3064★、echris6/motion-video-kit 商业级动态影片（28 部 SaaS 发布片提炼的动效语法+独立 critic 评审循环+可测量质量门）1139★），共 88 个 skills；star 复核：blader/humanizer 55953→58140（去AI味英文原版，持续上涨）；淘汰/去重：wheresryan22/anatomy（16094★，库内已有）、rehan-remade/universal-modder（8356★，游戏 mod 向）、QingYunA/answer-me-with-html（3704★，dev 向）、kaankiziltug/logo-design-skill（3697★，设计向）、nanaism/yomiyasu（2232★，日语改写）、oil-oil/oil-ui（1768★，UI 设计向）、mikehasa/golive-skill（1300★，部署工具）、Arekejoker/qwen21-nsfw-pose-skill（2945★，NSFW 调性不符）、alirezarezvani/claude-skills 整库（28372★，marketing 子 skills 与库内 coreyhaines31 同源重叠、video-content-strategist 为空壳）；skillhub.cn 飙升榜可读（编程专家 518万/搜索引擎 294万/视频全能创作 102.4万/视频号爆款拆解 57.5万），视频创作类下载仍旺记为需求信号，但全站无 GitHub 源码链接无法交叉验证，0 收录；skills.sh 榜单仍是老面孔（mattpocock/superpowers 分叉/runcomfy/open.feishu.cn/microsoft-azure），无新货；X 侧：2026-10-18 23:58 起浏览器环境被 X/Google 风控拦截，kk 指令 DRAFT-ONLY、禁用 browser task，本轮 X 信号缺席，改用公开网页搜索补市场洞察——近 48h 中文社区无新的 skills 推荐帖信号，站外 AI 副业文章（内容接单/AI 短剧/数字人口播/GEO 咨询）佐证"去AI味+内容生产流水线"仍是搞钱人群核心需求

- 2026-10-17：v1.8 追加 5 条（视频生产 3 条：Jakeschincariol/youtube-agent-skill YouTube 频道全链路（11 skills+6 个 Python 工具：21 钩子公式写脚本打分/标题缩略图质检/剪辑决策清单/留存分析）1583★、AirsupHQ/machine-skill 工程机械 3D 动画（一句话描述→可交互 3D→一键成片）286★、lhlGitHub/hand-drawn-storybook-animation-skill 手绘水彩动态绘本（浏览器实时作画+豆包配音+双语字幕）36★；营销增长 2 条：Jakeschincariol/instagram-agent-skill IG 账号全链路（26 钩子公式+主页诊断+自带 humanizer）1724★、Jakeschincariol/founder-skill 创业想法验证（董事会框架挑刺+100 买家代理跑购买场景）906★），共 85 个 skills；淘汰 AirsupHQ/factory-skill（20★ 未达硬线）、howardz27/poster-generator-skill（19★ 未达硬线）、Jakeschincariol/linkedin-agent-skill（2251★，LinkedIn 场景与中文搞钱人群不匹配，与 sergebulaev/linkedin-skills 一致性淘汰）、master-skills/trader-skill/promptmaster-skill（75/40/39★ 未达标）、arena-skill（702★，AI 对打 dev 玩向）；去重 @dontbesilent dbs-title-cover-intro（dbskill 库内已有）、@xl_lottie 视频动画制作（即 wheresryan22/anatomy 库内已有）；skillhub.cn 最近上新 12 个全无 GitHub 源码链接、无法做 star+更新时间交叉验证，0 收录；skills.sh 榜单仍是老面孔（vercel-labs/mattpocock/hyperframes/superpowers 系刷量嫌疑/runcomfy/open.feishu.cn/microsoft-azure），无新货；X 信号源 7 帖命中（48h 窗口，宁缺毋滥）：@HaileyAILabs 手绘绘本 32.9K 浏览（全场最高）→收录、@cywcycw machine-skill 帖→收录、@CY160909 7 设计 skills（仅 poster-generator-skill 有仓库但 19★ 淘汰）；记信号不收录：@7998l201 贴图风格包（t.co 短链截断无法验证仓库）、@krikwangcy 闲鱼 CAD skills（无公开仓库，需私信）、@xiaohu 自研视频 skill（无 skill 名/公开链接）；指定账号 10 个（@dotey/@xiaohu/@Barret_China/@jesselaunz/@rowancheung/@CrazyKaomei/@lewangx/@mranti/@op7418/@wlzh）近 48h 无 skills 推荐帖
- 2026-10-16：v1.7 X 信号轮追加 10 条（视频生产 3 条：dexhunter/seedance2-skill Seedance 2.0 提示词（中英双版）4322★、Vincentwei1021/video-shotcraft 镜头配方卡+Remotion 12170★、liyupi/ai-promo-video-maker 产品宣传片全流程 304★；文案钩子 1 条：dontbesilent2025/dbskill 选题与 Hook 诊断（4176 知识原子，CC BY-NC 4.0）10708★；营销增长 6 条：mvanhorn/last30days-skill 跨平台热源研究 64489★、helloianneo/ian-xiaohei-illustrations 小黑手绘配图 12607★、rohunvora/x-research-skill X 调研 agent 1244★、sergebulaev/x-skills X 营销工具集 137★、ponyodong2026/ponyo-cover-anchor-system 小红书封面锚点 195★、JimLiu/baoyu-skills 宝玉 20+ 效率 skills 26716★），共 80 个 skills；淘汰 aaaronmiller/create-viral-content（75★，star 太弱无热度佐证）、adrianpunk/Punk-Skill（1325★，商业用途需书面付费授权，与搞钱用途冲突）、bobobo2026/explainer-video（0★ 未达标）、TheMattBerman/x-algo-skill（68★，热度弱）、wshuyi/x-article-publisher-skill（873★，纯发布工具无方法论）、LunarXuan/image-prompt-reverse（529★，生图向，章节不匹配）、nexu-io/html-anything（9143★，HTML 生成，dev/设计向）、QianXiguaAI/video-privacy-blur（小众工具，需求弱）；X 信号源：@nicebabycat/@fhwofjow51260/@GitHub_Daily/@voidJan/@starkljm/@superfang119/@kafkaup/@b70670555886391/@Lonely__MH 等 12 帖命中（48h 窗口，宁缺毋滥）；记信号不收录：@Williamsungo 外快清单（链接截断无法验证）、@kaitoxhacker SEO 方法论（无仓库）、@xiaohu Opus 5.5 展示帖（无具体 skill）、@vista8 skill 行业讨论（无推荐）
- 2026-10-16：v1.6 追加 5 条（营销增长 3 条：vivy-yi/xiaohongshu-skills 小红书 139 技能知识库 492★、AgriciDaniel/claude-seo 全栈 SEO 审计系统（26 子 skill）19053★、zubair-trabzada/geo-seo-claude AI 搜索 GEO 专项 11067★；去 AI 味 2 条：LifelongLazyLearner/qu-ai-wei 简体中文去 AI 味改写 660★、Aboudjem/humanizer-skill 55 模式检测+5 人声 281★），共 70 个 skills；淘汰 autoclaw-cc/xiaohongshu-skills（1974★，真实账号自动发布/互动，封号风险，与 white0dew 同类）、DeliciousBuding/xiaohongshu-skill（42★，同类自动化）、freestylefly/xiaohongshu-skills（97★，付费 API 包装，本体无方法论干货）、crabin/paper-humanizer-skill（127★，学术论文向）、robpalmer99/claude-code-copywriting-skills（41★，库内已有更强同类 ai-copywriter）、jherrodthomas/automotive-skills-suite（3226★，汽车工程向，章节不匹配）、Jakeschincariol/replica-skill（2839★，应用逆向工程向，章节不匹配）；skillhub.cn 全站详情页无 GitHub 源码链接、无法交叉验证，0 收录（但去 AI 味类下载极旺：李白.Skill 88.4万、文章去AI味工具 62.4万，记为需求信号）；skills.sh 榜单仍是老面孔（open.feishu.cn/mattpocock/superpowers 分叉/runcomfy），无新货；X 热度洞察 browser task 进行中，结果另起 v1.7 批次
- 2026-10-15：v1.5 追加 15 条（视频生产 8 条：Jane-xiaoer/claude-skill-video-transcribe 视频转文字 231★、hyperframes 5 子 skill——faceless-explainer 无脸讲解视频、talking-head-recut 口播/访谈包装、motion-graphics 动态图形短片、music-to-video 音乐卡点视频、embedded-captions 特效字幕（主库 64,282★ 当日更新，双高验证）、kaomei/stickman-video-director 火柴人动画 2124★（@CrazyKaomei 推荐帖 21K 浏览）、op7418/Youtube-clipper-skill 长视频切片 2240★；文案钩子 3 条：zenstory-ai/oh-story-claudecode 网文工具箱 7605★、KKKKhazix/khazix-skills 卡兹克长文写作 21427★、claude-world/notebooklm-skill 研究转内容 471★；营销增长 4 条：Xiangyu-CAS/xiaohongshu-ops-skill 小红书全链路 2428★、op7418/guizang-social-card-skill 小红书图文 7540★、op7418/guizang-ppt-skill 杂志风演示稿 28013★、imraywang/wewrite 公众号全流程 3464★），共 65 个 skills；淘汰 superpowers 系 7 分叉 + prime-skills/runcomfy-agent-skills（skills.sh 数十万 install 对应 GitHub 0–55★，刷量嫌疑再验证）、pr-to-video（GitHub PR 转代码讲解，dev 向）、slideshow（交互式 deck 非视频形态）、hyperframes 技术参考类子 skill（keyframes/animation/creative/audio/studio/registry/media-use/figma/remotion-to-hyperframes，已有 cli/core/general-video 覆盖，不凑数）、feichanggege/pderr-short-video-skill（18★ 未达标）、white0dew/XiaohongshuSkills（3503★，自动发布/评论，SKILL.md 自带封号风险警告）、Weizhena/Deep-Research-skills（2361★，章节不匹配）、gzlliyu/generate_article（92★，纯脚本非 skill）、sansan0/TrendRadar（62924★，独立监控工具非 skill）、freestylefly/awesome-gpt-image-2（提示词库非 skill）、LangGPT/linexjlin/GPTs/lijigang/prompts（提示词合集非 skill）；去重 openakita content-research-writer / qiaomu-anything-to-notebooklm / marketingskills / Humanizer-zh（库内已有）；skillhub.cn 热榜仍为通用"专家.Skill"无 GitHub 可验证，0 收录；X 侧记信号不收录：YouMind youtube skill（平台内无公开仓库）、@HastyRick135248 网盘打包（无具体仓库名）、@densancar 广告仿写 skill（非公开仓库）
- 2026-10-13：v1.4 X 信号轮追加 2 条（wheresryan22/anatomy 概念可视化演示 7762★、jimliu/baoyu-design Claude Design 本地运行 4344★），共 50 个 skills；淘汰 vercel-labs/skills（34264★ 基础设施工具、无 SKILL.md，不符合收录标准）、101-skills/superpowers（7★）与 qu-skills/superpowers（3★，榜单高 install 均为刷量嫌疑）、travisvn/BehiSecc awesome-claude-skills（纯链接列表，库内已有两个同类）、Jeffallan/claude-skills·SnailSploit/Claude-Red·SawyerHood/dev-browser·juliusbrussee/caveman·nextlevelbuilder/ui-ux-pro-max·emilkowalski/skills·vercel-labs/agent-skills·obra/superpowers（dev/设计/安全向，与五章节需求不匹配）、designed-by-ai/skills（15★ 未达标）、scrapegraphai/just-scrape（CLI 非 skill 形态）；skillhub.cn 新上新 10 个全无 GitHub 源码不可验证、热榜通用"专家.Skill"需求不匹配，0 收录
- 2026-10-13：v1.3 X 信号轮追加 6 条（mortiflix-oss 本地动态设计 593★、xhs-account-teardown 小红书账号拆解 66★、xhs-product-picker 选品 120★、qiaomu-seo 446★、xyskill 中文商业操盘 79★、cangjie-skill 知识蒸馏 11247★），共 48 个 skills；淘汰 genmedia-labs/skills（与 runcomfy 刷量生态关联、27★ 未达双高）、flowkit-labs/skills（16★）、analyze_xhs_blogger_skill（404 无效）
- 2026-10-13：v1.2 追加 3 条（qiaomu-anything-to-notebooklm 内容转播客 6229★、irinabuht12-oss/marketing-skills 广告审计整库 4398★、hyperframes product-launch-video 产品发布视频），共 42 个 skills
- 2026-10-12：v1.1 追加 P0 三套（marketingskills 9 条、Hyperframes 4 条、Remotion 1 条），共 39 个 skills
- 2026-10-12：v1 首版，25 个 skills（12 个源仓库深读提炼），每日深度比对分析持续收录中

