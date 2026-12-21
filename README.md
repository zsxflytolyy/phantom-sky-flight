# 《幻影长空》

三角翼战机救援猎杀飞行游戏：三条航线难度层层递进——海岸巡航 ★☆☆ 入门（8 环、怪 6 只、最终 Boss 36 血）→ 峡谷穿行 ★★☆ 进阶（9 环、怪 9 只、Boss 54 血）→ 雪山黄昏 ★★★ 挑战（9 环、怪 12 只血厚、Boss 72 血弹幕密、容错小、时限紧；飞行速度已调慢约25%更稳好瞄准，目标时限118/100/85秒）。穿环补水、投水灭火、打怪猎幽灵、拾闪电升级五级武器，末段迎战三阶段最终 Boss，另有穿环连击、星标与机炮靶标。

通关条件：每关倒计时时限（海岸118秒/峡谷100秒/雪山85秒，HUD顶部⏱倒计时，最后10秒变红警告，完美穿环+2秒），时限内穿环并穿过末环前方金色终点门即通关结算（Boss未打完穿终点也立即结束）；超时未穿终点门、血条归零或坠毁失败。灭火/击怪/击破最终Boss为加分评级，不做不卡关。菜单可选四款机型：歼20/F35/苏27/阵风（默认阵风，速度/机动/火力/血量略有差异）。怪物会主动吐息/火球攻击（喉咙发光为预警）。玩家武器分级弹道：Lv1 轻微追踪拐弯、Lv2 强追踪拐弯（转角明显更大），Lv3 起波浪/螺旋歪扭轨迹且不追踪；怪物火球/Boss弹幕保持直线。场景尺度已扩大（地形10400、可视距离更远、远山云层植被建筑更密）提升逼真度。终点在末环正前方金色终点门/冲天光柱，金色指引箭头+目标横幅始终指向当前重点（下一光环→决战Boss→终点）并显示距离，下一光环金色脉冲高亮。

打开 `game/index.html` 即可离线游玩，无服务器、无网络依赖。菜单点击航线卡开始，小窗口可左右滚动选关，按 Enter 开始海岸巡航。

- ↑ 拉升、↓ 俯冲、←→/A D 滚转转弯、W/S 油门、Shift 加力
- 空格/F/鼠标 机炮，X 投水灭火（看地面青色预判圈），C 视角，P 暂停，M 静音
- 触屏：左摇杆 + 右油门 + 开火/投水按钮

用 Node 22.18+ 设置 `MAKEFUN_OUTPUT_DIR` 为新目录并运行 `node main.ts` 可生成本地 dossier。Three.js 已内嵌于单文件游戏；比赛 kit helper 原样 vendored 于 `vendor/makefun-game.ts`。

开发记录（脱敏）见上级目录 transcripts.md。按 Xian 指令交咕咕提交，钱包签名 Xian 本人点。
[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200) [![rank](https://make.fun/badge/best-flight-game-20261220-1200/zsxflytolyy/phantom-sky-flight/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200) [![reward](https://make.fun/badge/best-flight-game-20261220-1200/zsxflytolyy/phantom-sky-flight/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

