# Changelog

本项目版本号遵循 `v主版本.次版本` 的形式，所有值得注意的变更记录于此。
格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)。

## [v11.13] - 2026-12-26

> 本版只改诊断，各功能的实现和 Hook 目标与 v11.12 相同。已在 Lua 5.4 模拟环境中对比验证，尚未实机验证。

### Fixed
- Hook 状态误报：游戏更新后类型或方法缺失时，状态先记为 `missing`，随后又被覆盖成 `installed`，导致失效的功能显示为正常。现在保留真实状态

### Added
- 新增 `partial` 状态，表示功能依赖的成员只缺了一部分
- 无敌、无限生命、快速射击、CP 点数也会检查依赖的方法或字段是否存在（只检查，不挂 Hook）
- 调试面板显示 `hooks: all installed` 或 `hooks: PROBLEM`，并列出受影响的功能和缺少的名字；有缺失时同步写入 REFramework 日志（warn 级别）

### Changed
- 调试面板的 `hooks_ok` 改名为 `hooks_done`：它只表示注册流程已结束，不代表功能都有效
- 版本号同步升至 v11.13；文件哈希更新：57,043 字节 / 1,206 行，SHA256 `07734ECC86E6C06D29ABDD8783133F64115E59508D35C39742D66CB5EF1AF537`

## [v11.12] - 2026-12-26

### Fixed
- 无敌（God Mode）：修复在 REFramework 执行 Reset Scripts（重载脚本）后关闭开关仍保留无敌的问题。重载前先按缓存原值还原 `set_Invincible` / `setNoDieCharacter`，避免新会话把残留开启状态误缓存为原值
- 快速射击（Rapid Fire）：修复切换武器后最长 300 帧内仍作用于旧武器实例、且旧武器 `_ShotInterval` 等字段未还原的问题。改为每 15 帧检查当前武器实例，切换实例时先将缓存原值写回旧实例再缓存新实例；射速数值 `0.005` 保持不变
- 版本号同步升至 v11.12；文件哈希更新：53,431 字节 / 1,149 行，SHA256 `0206B490377F3467849E855ED57F318792E918D22D5D46A9D384BB47316D2C65`

## [v11.11] - 2026-10-29

> v11.5–v11.10 为本地迭代版本，未单独打 tag 或发布 Release；以下变更按 v11.4 → v11.11 的源码差异整理。

### Changed
- 无后坐力（v11.10–v11.11）：按实测方法重写。相机侧 Hook `app.CameraRecoilController`（request / setRate / updateRecoil / onApply），武器侧 Hook `app.PlayerGun.setAddRecoilShakeRate` 从源头掐断 `_RecoilShakeRate` 写入（v11.10）；补充瞄准晃动链路 `app.CameraAimShakeController`（request / setRate / addRate / setSpeedRate / onApply），不拦 onUpdate 以免锁定瞄准态（v11.11）；`HOOK_GEN` 升至 27，调试计数新增 `nrc_hit`，安装日志输出命中数
- 快速射击（v11.5 / v11.7）：改用 getComponent 链路获取活动的 `app.PlayerEquipment` 实例；仅写 `_ShotInterval` / `_CalcShotInterval`（0.005）与 `_ExcessShotInterval`（0.0），移除不存在的 `_AddShotInterVal`；新增读回诊断 `rf_readback` / `rf_pe`
- 高伤害（v11.9）：废弃跨帧队列方案，改为在 Hook 内直接改写伤害参数 `args[3]`（沿用 thaaaef 已验证方案），两枪击杀表现不变
- 调试签名 dump 扩展：扫描 `app.PlayerGun` / `app.PlayerEquipment` / `app.CameraAimShakeController` 中与射击、散布、后坐力相关的方法名
- 版本号同步升至 v11.11；文件哈希更新：53,397 字节 / 1,148 行，SHA256 `3E84360A6C6B75A02D60EB85EF477A3D791035F9D770B95A878A90A85C35A5E9`

## [v11.4] - 2026-10-28

### Removed
- 移除「即时重载（Instant Reload）」功能：原实现实为拉高装填速度，与功能名及描述（快速装填）不符，易误导使用者；RE9 自动存档机制已完善，无需该功能
- README 与 N 网描述已同步移除该功能条目

### Changed
- 版本号同步升至 v11.4；文件哈希更新：49,763 字节 / 1,095 行，SHA256 `7908763B8B52BCF2A5DB05A5FAF2BC22BAFAFFA121FFB029A0128BF3F00872B3`

### Fixed
- 无功能回归：no_reload / inf_ammo / rapid_fire 等其余功能均未受影响

## [Unreleased]

### Planned
- 「无限投掷物」按物品类别收窄范围，仅作用于投掷物类别，不再连带影响治疗消耗品与合成材料
- 补充 CI 静态检查覆盖（luacheck 规则集）

## [v11.3] - 2026-10-28

### Added
- 脚本首行加入机器可读的 SPDX 标识：`-- SPDX-License-Identifier: GPL-3.0-or-later`，附版权与授权说明，版本升至 v11.3
- 仓库根目录新增 `REFramework_LICENSE`：存档 REFramework（MIT）的版权声明与许可证原文，README 致谢章节提供指引

### Changed
- README 功能表仅保留功能与效果描述，移除「配置字段」列；配置文件章节不再逐字段说明、不公开字段名与初值示例，避免实现细节被照搬
- 公开文档（含 CONTRIBUTING）同步收敛实现手法描述
- 文件哈希更新：52,314 字节 / 1,151 行，SHA256 `AFFE93413727A4AA20E74892AAEB61DBA045E56AFA9D92042D109931EBBD1845`

### Fixed
- 无功能回归（纯文档与标识变更）

## [v11.2] - 2026-10-28

首个公开发布版本。

### Added
- 中文 / English 双语界面，可一键切换，语言随配置持久化
- 战斗分区：无敌 / 无视伤害、无限生命、无限投掷物
- 武器分区：无限弹药、无需换弹、无后坐力、快速射击、高伤害（两枪击杀）
- 经济分区：CP 点数编辑，写入后读回校验，失败时按多个管理器顺序回退
- 配置文件持久化 `reframework/data/marvis_re9_trainer.json`
- 可选调试面板与诊断日志（调试项开启，日志 800 行硬上限）

### Changed
- Hook 注册改为分块状态机（`installed` / `failed` / `missing`），失败块下一帧重试，缺失方法不阻塞其他功能
- 状态表移至 `_G`，Reset 后 UI 与 Hook 回调共享同一状态，避免重复注册与失效
- 伤害结算移出 Hook 回调，改在 `on_frame` 中执行，规避 REFramework 递归判定
- 无限弹药改为只读 Hook 组合（查询方法后置返回容量），不再回写弹匣字段
- 快速射击关闭时恢复原始字段值（按实例地址缓存）
- 调试日志默认关闭，只有显式开启调试项才落盘

### Fixed
- 修复无敌关闭后未恢复原状态，导致覆盖剧情或其他 mod 设置的问题
- 修复换弹被移动或受击打断后状态标志残留、误放行弹药扣减的问题（10 秒超时兜底）
- 修复高伤害 Hook 误将玩家自身作为目标结算、导致玩家血量清零的问题

### Known Issues
- 高伤害为两枪击杀，受引擎单次伤害钳制，非真正一击必杀
- 阶段性 Boss 存在伤害上限或无敌帧，无法跳过阶段
- CP 为 UInt64，仅支持非负值，写入后可能需回主菜单刷新
- 无限投掷物为通用库存扣减入口拦截，覆盖范围含治疗消耗品与可能的合成材料
