# Merge3 三软件合并版

方向（JJ 2026-12-15 定）：DSH Go 为主基座（GitHub 项目 ccch1mneyyy/dsh-Go fork 后云端构建，不在手机已装应用内构建）；Agent-VScreen 合并为 DSH 内功能模块；Muse 隧道抛弃全部功能、只保留与 Muse 互发消息，做成 DSH 插件备用（断联保活）。

- 基座：fork q752311010-sketch/dsh-Go，分支 merge3，main 同步上游。
- 构建：.github/workflows/merge3-build.yml，GitHub hosted runner，arm64 APK artifact；无 companion pack、无正式签名密钥时为 debug 签名，正式签名 keystore 不进仓、等 JJ 定存放。
- 许可：主体 AGPL-3.0，合并版公开对应源码、保留版权声明；DSH Go 名称/标识/吉祥物不在授权内，正式发布前改名换标（待 JJ 定名）。
- 手机现有 local-muse-bridge 插件与守护只作联调验证与备用通道，不作构建载体。
- 安全边界：微信仅白名单测试用户且标题精确匹配；支付/转账 JJ 确认、红包停密码前；删除/重启引擎等 JJ；密钥不出手机、不进仓。
