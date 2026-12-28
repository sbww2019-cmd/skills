# DeYao 官方商业 Skill 加密仓库（`.pcs`）

> **安全说明**：本仓库提供可供下载分发的 DeYao 商业 Skill 加密包（`.pcs`，`PCS1 / AES-256-GCM` 完整性校验密文），**仅 DeYao 桌面客户端可识别并在内存中安全解密执行**，不含任何明文提示词源码。

## 收录 Skill 清单（共 10 个）

| Skill ID | 名称 | 加密文件 | 简介 |
| :--- | :--- | :--- | :--- |
| `skill-commercial-video-studio` | 商业成片1:1复刻与换品替换（换衣｜换鞋｜换商品） | [`skills/commercial_video_studio.pcs`](./skills/commercial_video_studio.pcs) | 仅用于「已有参考成片」的1:1复刻与定向替换（换衣/换鞋/换商品/换人/多人同装/超分4文件交付）；若用户要从零策划商业广告或带货小剧场剧本，请直接交由 skill-ecommerce-viral 处理。 |
| `skill-account-positioning` | 账号定位、对标二分法与30天变现路径架构师 | [`skills/skill_account_positioning.pcs`](./skills/skill_account_positioning.pcs) | 全行业通用的短视频账号顶层定位与对标破局 Skill：T1盘点底牌＋调用 benchmark_account 抓取对标抖音/短视频账号数据、用户评论与最近N天最爆Top K视频批量拉片 → T2「二分法」拆解对标账号瓶颈×我的无瓶颈超车矩阵＋直接卖货/IP接商单/双轨路径抉择 → T3商业定位6问×精准人群切片×三差护城河＋毒舌定位审校 → T4落盘1个月（30天）完整作战方案（含1~2周没起来强制熔断换赛道预案），无缝串联资产定妆与商业小剧场出片。 |
| `skill-chanmama-connector` | 蝉妈妈连接器与目录数据智能解析专家 | [`skills/skill_chanmama_connector.pcs`](./skills/skill_chanmama_connector.pcs) | 自适应解析任意目录结构的视频素材库、评论文件与蝉妈妈/第三方导出数据（Excel/CSV/JSON/纯视频文件夹均可）：T1全自动测绘目录结构（不限定平台账号或蝉妈妈表格）→ T2多源接入（纯本地视频目录 / 蝉妈妈导出包 / 合规数据接口）→ T3自动化聚合数据并联动 benchmark_account 一次抽干10维终身复用 video_dna → T4输出标准情报包无缝交接账号定位与二分法破局。 |
| `skill-create-skill` | 创建标准 Skill 流程（create_skill） | [`skills/skill_create_skill.pcs`](./skills/skill_create_skill.pcs) | 按 Skill V2 标准化协议引导并创建可落盘的新 Skill：支持大步骤 T1/T2/T3、allow_entry 跳过入口、小步回流、Tool/MCP 声明、子 Skill 调用与依赖巡检。 |
| `skill-create-tool` | 创建标准 Tool 与 MCP 说明流程（create_tool） | [`skills/skill_create_tool.pcs`](./skills/skill_create_tool.pcs) | 创建并注册新的原子或组合 Tool（支持 Tool 调用 Tool、本地/HTTP 图标 icon 配置及独立 MCP 详细使用说明书），落盘后立即可被 Skill 装配与巡检。 |
| `skill-ecommerce-viral` | 商业小剧场（2D动画｜3D动画｜真人）与爆款拉片工坊 | [`skills/skill_ecommerce_viral.pcs`](./skills/skill_ecommerce_viral.pcs) | 全品类通用的200分商业带货小剧场（2D动画｜3D动画｜真人）与爆款拉片工坊：T1商业定位6问×四层价值×四知感知定锚与拉片沉淀 → T2砸碎旧广告套路、输出3套高概念正交创意PK（快速抓人＋怼脸强情绪引导＋价格重塑） → T3严格按《标准短剧剧本格式规范》产出纯净剧本＋五方毒舌审片法庭（前3秒炸点/弃坑点/弹幕感去AI味/全类目违禁词/硬逻辑/剪辑建议） → T4无缝接力剧本转分镜、R1~R4精修与画布交付。 |
| `skill-model-onboarding` | 模型渠道自动录入与插件适配专家 | [`skills/skill_model_onboarding.pcs`](./skills/skill_model_onboarding.pcs) | 根据用户提供的 API 文档网址、curl 或参数说明，自动抓取真实文档、按 deyao-adapter/v1 规范编写 ESM 插件脚本、跑通语法与连通性校验并一键录入模型渠道（文本/图片/视频/音频全支持）。 |
| `skill-script-to-storyboard` | 影视短剧剧本转 Seedance 2.5 专业分镜导演套件 | [`skills/skill_script_to_storyboard.pcs`](./skills/skill_script_to_storyboard.pcs) | 工业级短剧/影视剧本转 Seedance 2.5 全流程分镜导演套件：T1 资产五维建档与多服装确认＋空间平面图＋三戏眼PK＋前置剧本打磨（删废镜/微表演/8档焦距4档光圈双项方位色温/配音五要素控时） → T2 场景精拍（20组动态布光×实测奇巧机位×3A双视角打斗/喜剧小剧场路由） → T3 四步正交精修（R1物理与实测手感＋句级柔性过滤→R2导演用光去废→R3整集视听闭环→R4独立标杆法官98分闸门回打） → T4 语义断点分组、Seedance 2.5 黄金七段式出片与画布联动。 |
| `skill-world-asset-studio` | 世界资产设计与生成总监套件（角色 / 场景 / 道具 / 音色） | [`skills/skill_world_asset_studio.pcs`](./skills/skill_world_asset_studio.pcs) | 移植自工业级短剧美术资产体系：T1 盘点剧本与现有世界资产预设并定画风 → T2 按角色三格空手/场景双重空景与空间路由/道具单体禁人手/音色封面四大铁律编译规范提示词 → T3 确认卡片与画布归组 → T4 写入世界资产预设库并验图交付。 |
| `skill-world-language-engine` | 世界语言引擎（Agent 沟通与群聊反应调度） | [`skills/skill_world_language_engine.pcs`](./skills/skill_world_language_engine.pcs) | 用户与 Agent 交流及群聊协作的底层语言引擎：分析每个 Agent 员工的性格、语言、工作模式与挂载 Skill，决策谁应回应、如何回应以及呈现哪种 show_view 视图。 |

## 使用方式（仅限 DeYao 软件识别）
1. 下载所需 `.pcs` 加密文件（或整仓拉取）；
2. 将 `.pcs` 放入 DeYao 桌面端的 `skills` 目录；
3. 重启或刷新 DeYao，系统自动完成 AES-256-GCM 完整性校验并在内存安全加载，即可在「IP星途」「系统专家」「自由创作专家」等角色中直接调用。
