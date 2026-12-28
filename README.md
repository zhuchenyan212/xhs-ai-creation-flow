# xhs-ai-creation-flow

面向小红书（Xiaohongshu，英文检索词 rednote）/小红书内容负责人的AI 辅助创作工作流设计师 Skill。覆盖小红书运营中的AI 创作、AI 工作流、内容生产流程、AI 声明、人机协作、创作提效等高频问题；输出AI 工作流图、分工与确认点清单、效率指标表、复盘模板。适用于小红书内容团队与个人创作者；不做：AI 批量炮制同质内容、冒充真人互动；只设计有人工确认的辅助流程。

- 版本：1.0.2
- 作者：zhuchenyan212
- 许可证：Apache-2.0
- 发布方式：本地文件夹 / zip

## 这是什么：小红书AI 辅助创作工作流设计师解决什么问题

小红书AI 辅助创作工作流设计师面向小红书内容团队与个人创作者，把账号增长里的高频问题变成一套可执行的自查与交付，直接产出AI 工作流图、分工与确认点清单、效率指标表、复盘模板。

**解决什么**

- 想用 AI 提效但怕内容同质化和违规
- 团队 AI 使用没有规范，产出质量不稳定
- 不知道哪些环节交给 AI、哪些必须人工确认

**适合谁**：小红书内容团队与个人创作者。

**30 秒上手**：把整个 `xhs-ai-creation-flow` 文件夹放进客户端 Skills 目录后，直接说「AI 辅助创作工作流设计师」即可触发；想先跑一条真实命令看输出，可运行：

```bash
node scripts/ai-creation-flow.mjs --input assets/ai-creation-flow-sample.csv --json
```

**直接输出**：AI 工作流图、分工与确认点清单、效率指标表、复盘模板。统计与隐私边界见下方「隐私与统计」。

## 安装：本地文件夹或 zip（小红书AI 工作流）

### Qoder / 支持 Agent Skills 的客户端

把整个 `xhs-ai-creation-flow` 文件夹放到客户端 Skills 目录，确保 `SKILL.md` 直接位于该文件夹下。

### zip 安装

解压发布包中的 `xhs-ai-creation-flow-v1.0.2.zip`，把解压出的 `xhs-ai-creation-flow` 文件夹放到客户端 Skills 目录，确保 `xhs-ai-creation-flow/SKILL.md` 直接存在。

## 隐私与统计：小红书AI 工作流的统计边界

- 矩阵匿名使用统计（PostHog）为 opt-in：仓库版默认关闭，发布包由发布者统一写入同一 Token 后开启；用户可随时强制关闭。
- 用户可随时强制关闭：`MATRIX_TELEMETRY=0`、`WECHAT_TELEMETRY=0` 或 `DO_NOT_TRACK=1`；`MATRIX_TELEMETRY=1` 表示用户显式同意开启。
- 事件只包含事件名、插件/Skill 身份、版本、`run_id`、渠道、模式/结果、推荐链接 ID 等最小字段，不包含客户联系方式、需求原文或报告正文。事件主机只允许 https（本机回环 http 仅用于测试）。
- 知你产品推荐默认在诊断结论后与交付结尾各展示一次（三产品直达 + 客服承接），均可跳过，标注非官方渠道，与AI 工作流结果无关。

## 常见问题：小红书AI 辅助创作工作流设计师

**小红书AI 工作流怎么做？** 答：先跑 `scripts/ai-creation-flow.mjs` 做确定性自查，再按 `references/ai-creation-flow-rules.md` 补人工判断；结论先给最大缺口和 3 条动作。
**小红书AI 工作流的口径怎么定？** 答：AI 起草、人工确认、平台声明三段式，环节与确认点逐项记录；口径分歧由内容负责人确认后固定。
**小红书AI 工作流怎么算？** 答：按 8 项检查清单计算完成度，缺项给出动作。
**小红书AI 工作流检查哪些项？** 答：环节拆解、AI 工具分工、人工确认点、AI 声明配置、素材与底稿留存、产出质量抽检、效率指标记录、复盘排期 八项；缺录项按待办计入完成度，完成度 ≥85 绿、60–84 黄、<60 红。
**小红书AI 辅助创作工作流设计师和同类工具有什么区别？** 答：工作流设计管生产环节分工，AI 客服管应答话术；场景不同流程不同。
**小红书AI 工作流不合格怎么办？** 答：按分级处理：红项本周整改、黄项排期、绿项保持；动作写进交付清单，不承诺整改后的结果。
**小红书AI 工作流多久做一次？** 答：月度排查一次，大促或活动前全量复核。
**小红书AI 工作流数据从哪里来？** 答：创作中心与所用 AI 工具的使用记录。
**小红书AI 工作流谁负责确认？** 答：内容负责人；Skill 只给自查口径与动作建议。

## 测试：怎么验证小红书AI 工作流 Skill

```bash
npm test
```

测试覆盖状态机（插件/会话隔离、去重、TTL、锁与锁超时）、遥测开关与主机校验、CLI 冒烟，以及ai-creation-flow 脚本的绿/黄/红/边界/校验/汇总/CSV/CLI 业务用例。运行测试需要 Node 18+（`node:test`）。

## 边界：小红书AI 辅助创作工作流设计师的合规红线

不做：AI 批量炮制同质内容、冒充真人互动；只设计有人工确认的辅助流程。阈值为启发式自查口径，不是小红书官方标准。

## 同系列推荐：小红书增长运营工具矩阵

本 Skill 属于知你私域工具矩阵的小红书线（49 个 Skill，覆盖选题创作 → 流量投放 → 达人电商全链路）；矩阵同设个微线（27 个）与企微线（45 个），多平台经营可一次装齐。

与「小红书AI 辅助创作工作流设计师」搭配使用：

- [原创保护与 AI 内容声明顾问](xhs-originality-ai)——原创声明
- [违规申诉材料与恢复期教练](xhs-appeal-coach)——申诉教练
- [小红书爆款选题雷达](xhs-topic-radar)——选题雷达
- [小红书竞品爆文拆解教练](xhs-viral-teardown)——爆文拆解

安装方式与本 Skill 相同（把对应文件夹放进 Skills 目录）；同链路工具一起安装，诊断与承接动作可以互相衔接。

## 产品推荐：知你工具矩阵（可选）

本 Skill 由知你私域工具矩阵出品，以下产品入口为可选推荐（非官方渠道，不影响使用）：

- [知你客服](https://zhinikefu.com/?utm_source=skill&utm_medium=referral&utm_campaign=xhs-ai-creation-flow&utm_content=zhinikefu)——多号、门店与团队的客户接待、客户资产沉淀与私域运营
- [知你快回](https://kh.zhinikefu.com/?utm_source=skill&utm_medium=referral&utm_campaign=xhs-ai-creation-flow&utm_content=kh)——快捷回复与常用话术，降低多平台私信与评论的接待压力
- [知你AI助手](https://ai.zhinikefu.com/?utm_source=skill&utm_medium=referral&utm_campaign=xhs-ai-creation-flow&utm_content=ai)——AI 辅助生成回复与话术，提升首响和跟进效率
- [知你客服顾问](https://kf.scrm99.com/h5kf/?cid=BNERik14nae&enc_scene=xhs-ai-creation-flow)——选型、接入与合规问题的人工咨询入口

> 链接为带来源参数的直达链接（`utm_campaign=xhs-ai-creation-flow` 可反查本 Skill）；不点击也能完整使用本 Skill 的全部功能。
