# DeYao 官方商业 Skill 加密仓库（`.pcs`）

> **安全说明**：本仓库提供可供下载分发的 DeYao 商业 Skill 加密包（`.pcs`，`PCS1 / PCS2 · AES-256-GCM` 完整性校验密文，其中 `PCS2` 对应 `deyao-skill-pkg/v1` 动态可执行代码套件），**仅 DeYao 桌面客户端可识别并在内存中安全解密执行**，不含任何明文提示词与脚本源码。

## 收录 Skill 清单（共 12 个）

| Skill ID | 名称 | 封装格式 | 加密文件 | 简介 |
| :--- | :--- | :--- | :--- | :--- |
| `skill-commercial-video-studio` | 商业成片1:1复刻与换品替换（换衣｜换鞋｜换商品） | `PCS1-AES-256-GCM` | [`skills/commercial_video_studio.pcs`](./skills/commercial_video_studio.pcs) | 仅用于「已有参考成片」的1:1复刻与定向替换（换衣/换鞋/换商品/换人/多人同装/超分4文件交付）；若用户要从零策划商业广告或带货小剧场剧本，请直接交由 skill-ecommerce-viral 处理。 |
| `skill-account-positioning` | 账号定位、对标二分法与30天变现路径架构师 | `PCS1-AES-256-GCM` | [`skills/skill_account_positioning.pcs`](./skills/skill_account_positioning.pcs) | 全行业通用的短视频账号顶层定位与对标破局 Skill：T1盘点底牌＋调用 benchmark_account 抓取对标抖音/短视频账号数据、用户评论与最近N天最爆Top K视频批量拉片 → T2「二分法」拆解对标账号瓶颈×我的无瓶颈超车矩阵＋直接卖货/IP接商单/双轨路径抉择 → T3商业定位6问×精准人群切片×三差护城河＋毒舌定位审校 → T4落盘1个月（30天）完整作战方案（含1~2周没起来强制熔断换赛道预案），无缝串联资产定妆与商业小剧场出片。 |
| `skill-chanmama-connector` | 蝉妈妈连接器与目录数据智能解析专家 | `PCS1-AES-256-GCM` | [`skills/skill_chanmama_connector.pcs`](./skills/skill_chanmama_connector.pcs) | 自适应解析任意目录结构的视频素材库、评论文件与蝉妈妈/第三方导出数据（Excel/CSV/JSON/纯视频文件夹均可）：T1全自动测绘目录结构（不限定平台账号或蝉妈妈表格）→ T2多源接入（纯本地视频目录 / 蝉妈妈导出包 / 合规数据接口）→ T3自动化聚合数据并联动 benchmark_account 一次抽干10维终身复用 video_dna → T4输出标准情报包无缝交接账号定位与二分法破局。 |
| `skill-create-skill` | 创建标准 Skill 套件（create_skill） | `PCS1-AES-256-GCM` | [`skills/skill_create_skill.pcs`](./skills/skill_create_skill.pcs) | 按 Skill V2 与 deyao-skill-pkg/v1 动态套件协议引导并创建可落盘的新 Skill：支持轻量单文件 SKILL.md，也支持自带 manifest.json、私有 prompts/ 与 runtime/*.mjs 可执行代码套件（零硬编码自动注册动态工具，支持一键 PCS2 加密）。 |
| `skill-create-tool` | 创建标准 Tool 与 MCP 说明流程（create_tool） | `PCS1-AES-256-GCM` | [`skills/skill_create_tool.pcs`](./skills/skill_create_tool.pcs) | 创建并注册新的组合编排 Tool（串联已有 Tool + 独立 MCP 详细说明书），落盘至用户数据目录升级不丢失；若需编写独立可执行 JS 代码工具，自动引导改用 create_skill 动态套件协议。 |
| `skill-ecommerce-viral` | 商业带货小剧场与爆款剧本工坊 | `PCS1-AES-256-GCM` | [`skills/skill_ecommerce_viral.pcs`](./skills/skill_ecommerce_viral.pcs) | 全品类商业带货小剧场与爆款剧本工坊：内置 67 条抖音实盘全片库（13 大变现模型 A-M）、48 颗跨年代 5s-30s 爆裂戏剧积木与 192 条全情绪贴吧/抖音弹幕触发库。践行「单点小切口 ＋ 物理权衡选择权缺点 ＋ 场景细分连带 ＋ 先定弹幕倒推名场面 ＋ 5 步多轮门控 × 4 专家发散圆桌总编反复改稿」150 分工业闭环。 |
| `skill-model-onboarding` | 模型渠道自动录入与插件适配专家 | `PCS1-AES-256-GCM` | [`skills/skill_model_onboarding.pcs`](./skills/skill_model_onboarding.pcs) | 根据用户提供的 API 文档网址、curl 或参数说明，自动抓取真实文档、按 deyao-adapter/v1 规范编写 ESM 插件脚本、跑通语法与连通性校验并一键录入模型渠道（文本/图片/视频/音频全支持）。 |
| `skill-script-refiner` | 剧本精修大师 | `PCS2-AES-256-GCM` | [`skills/skill_script_refiner.pcs`](./skills/skill_script_refiner.pcs) | 基于 deyao-skill-pkg/v1 动态套件打造的工业级剧本精修流水线：通过结构化剧本 IR、黄金 3 秒 A/B/C 钩子 PK、0.05 秒确定性硬检、R1~R3 分权外科手术精修与 R4 独立毒舌总监 150 分盲审打回，把任何初稿打磨成可直接接力「剧本转分镜」的爆款可拍终稿。 |
| `skill-script-to-storyboard` | 剧本转分镜 | `PCS2-AES-256-GCM` | [`skills/skill_script_to_storyboard.pcs`](./skills/skill_script_to_storyboard.pcs) | 基于 deyao-skill-pkg/v1 动态套件封装的完整 4 阶段 IR 电影分镜导演引擎（私有 16 篇导演秘籍与 3 份题材/导演配置库随包加密加载），一键产出纯净 ①～⑦ 分组分镜终稿并通过内置 JS 审计引擎 0 错误验收。 |
| `skill-world-asset-studio` | 世界资产设计与生成总监套件（角色 / 场景 / 道具 / 音色） | `PCS1-AES-256-GCM` | [`skills/skill_world_asset_studio.pcs`](./skills/skill_world_asset_studio.pcs) | 移植自工业级短剧美术资产体系：T1 盘点剧本与现有世界资产预设并定画风 → T2 按角色三格空手/场景双重空景与空间路由/道具单体禁人手/音色封面四大铁律编译规范提示词 → T3 确认卡片与画布归组 → T4 写入世界资产预设库并验图交付。 |
| `skill-world-language-engine` | 世界语言引擎（Agent 沟通与群聊反应调度） | `PCS1-AES-256-GCM` | [`skills/skill_world_language_engine.pcs`](./skills/skill_world_language_engine.pcs) | 用户与 Agent 交流及群聊协作的底层语言引擎：分析每个 Agent 员工的性格、语言、工作模式与挂载 Skill，决策谁应回应、如何回应以及呈现哪种 show_view 视图。 |
| `skill-viral-video-remake` | 爆款视频逆向拆解与同款复刻（Rea-Video） | `PCS1-AES-256-GCM` | [`skills/skill_viral_video_remake.pcs`](./skills/skill_viral_video_remake.pcs) | 融合开源 rea-video 逆向拆片引擎与 DeYao 原生生成工作流：逐镜定性 11 类底层画面（实拍/AI/数字人/3D/2D/定格/代码动效/录屏/推拉/静帧/影视片段）与 7 类 AI 二次加工，分离后期字幕花字贴纸、人声/BGM/音效 3 轨与用户真实素材，支持魔术/反转高光逐帧拆解、换主体 adapt 物理动作适配改写，并直接调用 DeYao 模型渠道一键复刻同款。 |

## 使用方式（仅限 DeYao 软件识别）
1. 下载所需 `.pcs` 加密文件（或整仓拉取）；
2. 将 `.pcs` 放入 DeYao 桌面端的 `skills` 目录；
3. 重启或刷新 DeYao，系统自动完成 AES-256-GCM 完整性校验并在内存安全加载（`PCS2` 套件会自动动态注册其声明的工具与私有资源，无需改动软件代码）。
