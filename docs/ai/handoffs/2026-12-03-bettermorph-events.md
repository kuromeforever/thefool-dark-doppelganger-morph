# 0.1.6 形态事件兼容

使用 `MorphEvents.beforeSwap` 和 `MorphEvents.onChanged` 维持原切换前、直接变身与同步订阅顺序，原有服务端会话清理和客户端动作清理继续使用现有处理函数。 所有订阅都返回 `MorphEventResult.PASS`。编译使用 BetterMorph 0.0.76，发行元数据声明 `[0.0.76,)`。各内容模组依赖继续由原有 AOM 和来源包提供。

`gradlew test build`、生产重混淆与 `verifyThinJar` 已通过，43 项测试全部通过。与 0.1.5 正式 JAR 按类比较，只有生命周期订阅类的字节码改变。扫描本次薄包中的所有类，未发现对 Architectury 或旧 BetterMorph 回调类的链接。

产物为 `build/libs/thefool_dark_doppelganger_morph-0.1.6.jar`，SHA-256 为 `b3f811de03a4206a6c113869d28d3fd986e2932dae62a7b998d18e7a88121720`。以上证据来自本地构建，游戏内验收由整包联合测试记录。
