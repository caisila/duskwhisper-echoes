# 暮语回响 / Duskwhisper Echoes

**让女仆不只回答你，也有自己的生活与记忆。**

暮语回响是《车万女仆》的 AI 生活扩展，围绕记忆、朋友、近期生活、女仆交谈、主动分享、物品互动与建筑认知，让相处可以持续积累。

**[下载公开测试版](https://github.com/caisila/duskwhisper-echoes/releases)** · **[问题反馈](https://github.com/caisila/duskwhisper-echoes/issues)**

当前版本：`2.0.0-echo.beta.2`，独立模组 ID：`muyu_echo`。作者：**caisila（财斯拉）**。世界建设始于 2026 年 6 月 26 日，模组改造始于 8 月 5 日。项目按阶段积累功能与修复后发布。

## 安装与开始

- Minecraft **1.20.1**、Forge **47+**、车万女仆 **1.5.3**。
- 将发布附件中的暮语回响 jar 放入对应游戏实例的 `mods` 目录；升级前备份世界及旧版 jar，同一实例只保留一份暮语回响。
- 驯服女仆后打开原生 AI 聊天界面。没有自定义人设时，使用默认的大正女仆酒狐人设；首次准备背景、朋友与生活资料可能需要较长时间。
- 更新自 beta.1 时，注意模组身份与命令已从 `callresponse` 改为 `muyu_echo`。程序回退不会自动恢复随后保存的世界和记忆。

模型以车万女仆原生 AI 设置中的实际选择为准。已经选择自己的模型时，暮语沿用该选择；连接、余额或额度失败不会擅自切换试用。模型需要支持 JSON 对象输出，查询游戏事实与行动工具还需要工具调用能力。

## 交谈、围坐与主动分享

可以正常聊天，也可以向附近自己的多位女仆广播：

```text
/muyu_echo broadcast 大家好
/muyu_echo broadcast radius 32 max 3 大家好
```

女仆之间可以互相接话并保留真实实录。围坐需要逐位完成初始化，至少两位才能开始；合法围坐不会因主人插话直接中断。主动分享以她的近期生活为起点，允许选择沉默，不保证每天都有，也不补说过去欠下的话。

回响四阶决定一版回答怎样交付，并非每句话依次调用四次模型：

- **忆合**：自然使用有效记忆且没有强行转题，采用该版回答。
- **直叙**：没有引用记忆，但正文超过五十字且未转叙或收束，也采用同一版回答。
- **转叙**：前两种情况不符合时，挑选具体记忆重新生成，让她自己的生活获得被讲述的机会；仍可能转题突然。
- **收束**：连续第三次进入转叙路径时，尝试自然结束话题；忆合或直叙会清零连续计数。

## 生活、朋友与记忆

人设分为稳定性格与背景往事。记忆按零至四档重估重要程度，可以变淡、提升或归档；权重变化不应改写已经保存的事情经过。

初始化准备三位朋友。每半个游戏日可能推进已有生活或遇到新事情；生活新增朋友以五位活跃朋友为上限，已有超额朋友不强行删除。后台生活主要依据游戏实际运行时间，暂停或退出不会无限追补现实中经过的时间。已经初始化且可识别的女仆收起或在远处时，也可继续后台生活，无需强加载区块。

**A 类生活**来自她自己的生活创作，可以产生新进展；**B 类相处**整理玩家与女仆已经发生的问答，不替玩家编造意图、心理、行动或结局。每二十个成功主人问答回合整理一批 B 类事件；近期页未显示不等于丢失，完结内容可能已进入长期页。互聊、主动分享和失败问答不凑主人问答计数。

## 行动与世界

先完成回答，再处理后续动作；执行不了不应阻断正文。可以自然提出物品交接、持物、工作、跟随和坐下等要求。物品交接依据真实库存、数量、空间、归属、距离与状态重新核对；台词中的承诺不等于物品已经到达，实际结果以游戏行为为准。

建筑认知读取扫描范围内已加载的方块，并参考材质与空间关系识别结构；给常住或精心建造的地点命名，有助于使用共同称呼。它可能误识别，不能当成精确蓝图、测距或导航。

暮语自己的派遣玩法已移除，旧记录和已经挣得的剩余奖励按兼容范围保留。与《爱憎分明》共装时，相关对话与记忆由暮语处理，原模组玩法按已划定用途保留；具体玩法仍请阅读对方说明，不将其关系数值当成暮语的语气旋钮或记忆权重。

## 指南与常用入口

```text
/muyu_echo guide
/muyu_echo echo
/muyu_echo survey
/muyu_echo trial
```

分别用于补领指南、查看附近自己女仆的生活与记忆、建筑认知和试用状态。当前指南为**修订11**，发布附件提供完整中文文本。旧书保存自己的原正文，新版不会直接改写背包中的旧书，可补领新书。

手动围坐使用 `/muyu_echo talk` 和 `/muyu_echo talk finish`，需要单人游戏作弊权限或服务器管理员权限。

## 费用与试用

除当前回答外，首次初始化、后台生活、记忆重估、相处整理、女仆交谈、主动分享、工具调用和有限重试也可能产生费用。普通主人交谈在正文后的行动识别，即使最后没有动作，也可能产生模型调用。广播和多人交谈会增加调用量，实际支出以服务商价格与账单为准。

试用是额外入口，可用性以服务状态和活动额度为准。现有指南规定七天或二十个主人问答回合先到者为准，另受二十万 token、每日预算和活动总预算限制，活动开放至北京时间 **2027 年 1 月 31 日 23:59**。自有模型的使用不受暮语试用额度限制。试用对话经过作者云端入口与模型服务商；作者云端按现有约定默认不保存聊天正文，服务商的数据处理以其政策为准。

## 保存、排障与测试边界

系统提示面向玩家，与女仆提示词和记忆隔离：白色记录处理过程，黄色表示条件不足或待说明，橙色表示某项功能未完成，红色表示重要资料或关键状态无法确认安全。白色记录可按 T 查看，报告位置以提示给出的实际路径为准。

收到回答、记入相处和保存到硬盘是不同环节。不要为了消除提示直接删除记忆或覆盖备份；反馈时遮住私人信息与连接密钥。换人设与清空聊天各有不同清理范围，操作前请阅读指南并备份世界。

这是公开测试版。模型仍可能误解、附和或补写不准确细节，时间和记忆召回不保证每次自然准确，建筑识别和复杂模组组合也有边界。PC 的结果不能代替 FCL、专用服务器或其他平台的实机验证。问题请优先提交 GitHub Issues，并说明版本、模型、操作和提示。

## 来源、署名与许可

本作由初版《爱憎分明》一路改编而来，已获得原作者允许作为独立 Mod 发布的授权。原始工程署名 **JumDa5he**；重构、开发与发布 **caisila（财斯拉）**。前置模组《车万女仆》由酒石酸菌及贡献者开发。

模组代码采用 **All Rights Reserved**。本仓库用于项目介绍、二进制发布和问题反馈，沿用首版暂不公开源码的方式。

封面使用大正女仆酒狐模型的 3D 渲染，模型与材质来源为 [WineFoxModel](https://github.com/TartaricAcid/WineFoxModel)，按 **CC BY-NC-SA 4.0** 单独署名、非商业使用并同方式共享。模型与材质作者包括完美冻结、星屑海螺、哥斯拉（映素作坊团队）、白帆小喵、墨染逝羽、浅陌菌等，完整署名见原仓库；神态参考：萌玖 moe 的酒狐定制表情。封面许可与模组代码许可分别适用。

## English overview

**Duskwhisper Echoes** is an AI life expansion addon for Touhou Little Maid, with memory-driven dialogue, friends and personal events, maid-to-maid conversations, proactive sharing, inventory interactions and building awareness.

Beta.2 uses the independent mod ID `muyu_echo`. Requires Minecraft 1.20.1, Forge 47+ and Touhou Little Maid 1.5.3. The addon follows the model selected in Touhou Little Maid; JSON output is required and game tools need tool-calling support. API use and background processing may incur fees. A limited trial is an additional option, subject to availability and quotas.

Back up existing worlds before upgrading from beta.1. This is a public beta; support for FCL, dedicated servers and arbitrary mod combinations is not guaranteed. Use the bundled guide (revision11) and [GitHub Issues](https://github.com/caisila/duskwhisper-echoes/issues) for help.
