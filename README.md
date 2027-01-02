<div align="center">

# Awesome HTML Games · AI 生成网页小游戏收藏

### 多款 AI 编程模型生成、可直接在浏览器打开的网页小游戏合集

[![收录 518](https://img.shields.io/badge/收录-518-6b4eff)](#toc)
[![离线归档 36](https://img.shields.io/badge/离线归档-36-2ea44f)]()
[![附源码 429](https://img.shields.io/badge/附源码-429-ff7a59)]()
[![快照 2027-01-02](https://img.shields.io/badge/快照-2027--01--02-8b949e)]()

</div>

这是一批由多款 AI 编程模型（Fable 5.2、Claude Opus、GPT-6.2 Astra 等）在很短时间内生成的网页小游戏合集，题材涵盖 FPS、动作、解谜、休闲、策略、竞速、模拟、开放世界、跑酷、RPG、探索，以及驾驶、建造、体育、平台、恐怖、仙侠、回合制等。技术栈以 Three.js 为主力，辅以原生 WebGL、Canvas 2D 与原生 JS，个别把核心逻辑编译成 WebAssembly、用 WebGPU 渲染，不少作品被压缩成单个 HTML 文件。本仓库将可离线运行的版本归档到 [`games/`](games/)，封面图存于 [`screenshots/`](screenshots/)，并在每条下方注明原始来源与作者。

**仓库地址**：[GuoCoder/awesome-html-games](https://github.com/GuoCoder/awesome-html-games)

**收录**：518 款（本地离线归档 36 款，其余为在线演示或源码链接） · 数据快照：2027-01-02

<a id="toc"></a>
## 📑 目录

[FPS（37）](#fps) · [动作（34）](#action) · [射击（11）](#shooter) · [竞速（40）](#racing) · [驾驶（7）](#driving) · [体育（17）](#sports) · [平台（15）](#platform) · [跑酷（14）](#runner) · [RPG（18）](#rpg) · [策略（29）](#strategy) · [RTS（3）](#rts) · [回合制（4）](#turn-based) · [解谜（75）](#puzzle) · [休闲（90）](#casual) · [模拟（26）](#simulation) · [开放世界（13）](#open-world) · [探索（24）](#exploration) · [冒险（3）](#adventure) · [恐怖（5）](#horror) · [仙侠（1）](#xianxia) · [MOBA（4）](#moba) · [竞技（6）](#arena) · [建造（6）](#building) · [io 贪吃蛇（4）](#io-snake) · [未分类（33）](#misc)

<a id="fps"></a>
## FPS（37）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/jimao-cs"><img src="screenshots/00.jpg" width="100%" alt="几猫3A大作（几猫CS）"></a><br>
<b><a href="https://fable52.games/play/jimao-cs">几猫3A大作（几猫CS）</a></b><br>
<sub>类别：FPS · 语言：HTML</sub><br>
<sub>Saltline 的全中文本地化重混：把雨夜集装箱港口 FPS 改头换面成了「几猫」货运站，玩法与氛围一脉相承，文案与美术全部中文化。</sub><br>
<sub><a href="games/00/">离线归档</a> · <a href="https://fable52.games/play/jimao-cs">在线试玩</a></sub><br>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/saltline-fable-5-2-fps"><img src="screenshots/07.jpg" width="100%" alt="Saltline"></a><br>
<b><a href="https://fable52.games/play/saltline-fable-5-2-fps">Saltline</a></b><br>
<sub>类别：FPS · 技术：three.js · 语言：HTML · 体量：1390KB · 游玩量：4.4k</sub><br>
<sub>初代「一句话提示」FPS：在雨夜笼罩的集装箱港口切断三个上行中继，同时躲避无人机与机器狗的猎杀，是掀起这波单提示 FPS 风潮的作品。</sub><br>
<sub><a href="games/07/">离线归档</a> · <a href="https://fable52.games/play/saltline-fable-5-2-fps">在线试玩</a> · <a href="https://realcodebear.github.io/saltline-fable-5.2/">作者演示站</a> · <a href="https://github.com/realcodebear/saltline-fable-5.2">源码</a></sub><br>
<sub>感谢作者 @realcodebear 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/saltline-online"><img src="screenshots/08.jpg" width="100%" alt="盐线行动 Online"></a><br>
<b><a href="https://fable52.games/play/saltline-online">盐线行动 Online</a></b><br>
<sub>类别：FPS · 技术：three.js + WebSocket · 语言：JavaScript · 体量：1.4 MB · 游玩量：69</sub><br>
<sub>Saltline 的多人版：免费混战的港口枪战，5 秒快速复活；基于 Node 服务与 WebSocket，需联网对战，无法静态归档。</sub><br>
<sub><a href="https://fable52.games/play/saltline-online">在线试玩</a> · <a href="https://github.com/wenzhengshi/fable5-2-salt-online">源码</a></sub><br>
<sub>感谢作者 @wenzhengshi 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/sublevel-07-fps-repro"><img src="screenshots/09.jpg" width="100%" alt="SUBLEVEL 07"></a><br>
<b><a href="https://fable52.games/play/sublevel-07-fps-repro">SUBLEVEL 07</a></b><br>
<sub>类别：FPS · 技术：three.js · 语言：HTML · 体量：128 KB · 游玩量：331</sub><br>
<sub>一句话 FPS 提示、73 轮自主迭代、41 分钟成品：湿润反光的地面与三波悬浮无人机，全部压进一个 128KB 文件。</sub><br>
<sub><a href="games/09/">离线归档</a> · <a href="https://fable52.games/play/sublevel-07-fps-repro">在线试玩</a> · <a href="https://wquguru.github.io/fable52-fps-repro/">作者演示站</a> · <a href="https://github.com/wquguru/fable52-fps-repro">源码</a></sub><br>
<sub>感谢作者 @wquguru 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/blameless"><img src="screenshots/10.jpg" width="100%" alt="BLAMELESS"></a><br>
<b><a href="https://fable52.games/play/blameless">BLAMELESS</a></b><br>
<sub>类别：FPS · 技术：three.js · 语言：JavaScript · 体量：1.4 MB · 游玩量：418</sub><br>
<sub>值班运维题材射击：凌晨 3:07 生产挂了，你得亲自 kubectl exec 钻进生产环境排障。</sub><br>
<sub><a href="games/10/">离线归档</a> · <a href="https://fable52.games/play/blameless">在线试玩</a> · <a href="https://blameless.petruha.ge/">作者演示站</a> · <a href="https://github.com/Petyok/blameless">源码</a></sub><br>
<sub>感谢作者 @Petyok 的开源分享</sub>
</td>
<td width="33%" valign="top">
<b><a href="https://github.com/systemsluke/fable5.2game">Dustline Outpost</a></b><br>
<sub>类别：FPS · 技术：three.js r128 · 语言：JavaScript</sub><br>
<sub>three.js r128 制作，由 HTML、game.js 与资源目录组成；暂未提供在线演示，仅见源码仓库。</sub><br>
<sub><a href="https://github.com/systemsluke/fable5.2game">源码</a></sub><br>
<sub>感谢作者 @systemsluke 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/riftline"><img src="screenshots/32.jpg" width="100%" alt="Riftline"></a><br>
<b><a href="https://fable52.games/play/riftline">Riftline</a></b><br>
<sub>类别：FPS · 技术：three.js · 语言：JavaScript · 游玩量：15</sub><br>
<sub>快节奏浏览器英雄射击：双枪、三段充能传送与三秒回溯；可对战 bot，也可与好友点对点对决。</sub><br>
<sub><a href="https://fable52.games/play/riftline">在线试玩</a> · <a href="https://wongh26.github.io/claude_fps/">作者演示站</a> · <a href="https://github.com/wongh26/claude_fps">源码</a></sub><br>
<sub>感谢作者 @wongh26 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/transport-ship-3d"><img src="screenshots/38.jpg" width="100%" alt="运输船 3D"></a><br>
<b><a href="https://fable52.games/play/transport-ship-3d">运输船 3D</a></b><br>
<sub>类别：FPS · 技术：three.js · 语言：HTML · 体量：842 KB · 游玩量：105</sub><br>
<sub>仿 CF 经典运输船地图的浏览器重制：与 bot 组队死斗，单提示生成。</sub><br>
<sub><a href="https://fable52.games/play/transport-ship-3d">在线试玩</a> · <a href="https://lf3-static.bytednsdoc.com/obj/eden-cn/nulojnulwlo/cf-transport-ship/transport-ship.html">作者演示站</a> · <a href="https://github.com/riba2534/claude-opus-5-5-demo">源码</a></sub><br>
<sub>感谢作者 @riba2534 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/breach-transport-ship-online"><img src="screenshots/42.jpg" width="100%" alt="BREACH · 运输船联机大厅"></a><br>
<b><a href="https://fable52.games/play/breach-transport-ship-online">BREACH · 运输船联机大厅</a></b><br>
<sub>类别：FPS · 技术：原生 · 语言：JavaScript · 游玩量：62</sub><br>
<sub>运输船地图的在线多人 FPS 大厅：输入昵称即可加入对战，联机需后端服务器，未公开源码。</sub><br>
<sub><a href="https://fable52.games/play/breach-transport-ship-online">在线试玩</a> · <a href="https://cf.hanyue.io/">作者演示站</a></sub><br>
<sub>感谢作者 hanyue.io 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/black-tide-hdab0j"><img src="screenshots/46.jpg" width="100%" alt="Black Tide"></a><br>
<b><a href="https://fable52.games/play/black-tide-hdab0j">Black Tide</a></b><br>
<sub>类别：FPS · 技术：three.js · 语言：HTML · 体量：1.6 MB · 游玩量：16</sub><br>
<sub>海盗劫案题材的 Saltline 重混：触发中继读取货单，在六只宝箱中撬开正确的那只，再守住梯子直到接应小艇抵达。Three.js 单文件，已离线归档。</sub><br>
<sub><a href="games/46/">离线归档</a> · <a href="https://fable52.games/play/black-tide-hdab0j">在线试玩</a></sub><br>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/graveyard-shift"><img src="screenshots/51.jpg" width="100%" alt="Graveyard Shift"></a><br>
<b><a href="https://fable52.games/play/graveyard-shift">Graveyard Shift</a></b><br>
<sub>类别：FPS · 技术：three.js · 语言：JavaScript · 游玩量：17</sub><br>
<sub>轮次制僵尸生存 FPS：守在路边小餐馆与加油站，钉窗封堵、攒分换枪、修好供电，一波波顶住尸潮。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/graveyard-shift">在线试玩</a> · <a href="https://zombies.ethanplus.ai/">作者演示站</a> · <a href="https://github.com/ethanplusai/zombies">源码</a></sub><br>
<sub>感谢作者 @ethanplusai 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/qingchao"><img src="screenshots/77.jpg" width="100%" alt="清潮"></a><br>
<b><a href="https://fable52.games/play/qingchao">清潮</a></b><br>
<sub>类别：FPS · 技术：three.js · 语言：JavaScript · 游玩量：6</sub><br>
<sub>小队射击：拖拽队伍移动、成员自动开火，在左侧破冰解锁新队员与武器，一步步清掉右侧涌来的尸潮。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/qingchao">在线试玩</a> · <a href="https://zhgarylu.github.io/everyday-game/tide/">作者演示站</a> · <a href="https://github.com/zhgarylu/everyday-game">源码</a></sub><br>
<sub>感谢作者 @zhgarylu 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/ember-dawn-k7q2vd"><img src="screenshots/119.jpg" width="100%" alt="EMBER DAWN · 烬晓行动"></a><br>
<b><a href="https://fable52.games/play/ember-dawn-k7q2vd">EMBER DAWN · 烬晓行动</a></b><br>
<sub>类别：FPS · 技术：three.js · 语言：HTML · 体量：5.0 MB · 游玩量：13</sub><br>
<sub>黄昏雨夜守住小镇前哨，用六把枪与三种连杀奖励一波波清剿来袭士兵；three.js 单文件，已离线归档。</sub><br>
<sub><a href="games/119/">离线归档</a> · <a href="https://fable52.games/play/ember-dawn-k7q2vd">在线试玩</a></sub><br>
<sub>感谢作者 黎 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/last-watch-0fbngp"><img src="screenshots/131.jpg" width="100%" alt="LAST WATCH"></a><br>
<b><a href="https://fable52.games/play/last-watch-0fbngp">LAST WATCH</a></b><br>
<sub>类别：FPS · 技术：three.js · 语言：HTML · 体量：3.1 MB · 游玩量：19</sub><br>
<sub>雾夜路口独守：士兵、装甲与无人机一波波来袭，用六把枪和一把匕首顶住攻势。three.js 单文件，已离线归档。</sub><br>
<sub><a href="games/131/">离线归档</a> · <a href="https://fable52.games/play/last-watch-0fbngp">在线试玩</a></sub><br>
<sub>感谢作者 Pop! 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/hollowcore"><img src="screenshots/149.jpg" width="100%" alt="HOLLOWCORE"></a><br>
<b><a href="https://fable52.games/play/hollowcore">HOLLOWCORE</a></b><br>
<sub>类别：FPS · 技术：three.js · 语言：JavaScript · 游玩量：7</sub><br>
<sub>扮演 Rin 下到被淹城市的九层地底，清掉每层封锁，一路射击直达把城市泡在水下的核心。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/hollowcore">在线试玩</a> · <a href="https://kevintngo.github.io/hollowcore/">作者演示站</a></sub><br>
<sub>感谢作者 Kevin Ngo 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/breakwater"><img src="screenshots/184.jpg" width="100%" alt="BREAKWATER"></a><br>
<b><a href="https://fable52.games/play/breakwater">BREAKWATER</a></b><br>
<sub>类别：FPS · 技术：原生 JS · 语言：JavaScript · 游玩量：3</sub><br>
<sub>持脉冲步枪守住风暴中的北大西洋中继站，抵御无人机中队，每次闪避都卡准琥珀环的节奏。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/breakwater">在线试玩</a> · <a href="https://rezait00.github.io/breakwater/">作者演示站</a> · <a href="https://github.com/RezAIT00/breakwater">源码</a></sub><br>
<sub>感谢作者 @RezAIT00 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/monsoon-2099-chowkit"><img src="screenshots/185.jpg" width="100%" alt="Monsoon 2099: Chow Kit"></a><br>
<b><a href="https://fable52.games/play/monsoon-2099-chowkit">Monsoon 2099: Chow Kit</a></b><br>
<sub>类别：FPS · 技术：three.js · 语言：JavaScript · 游玩量：3</sub><br>
<sub>在淹水的秋杰街道抵挡一波波 hantu，把幸存者从风暴中拖出，闪避蓄力袭来的雷击。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/monsoon-2099-chowkit">在线试玩</a> · <a href="https://monsoon-2099-chowkit.vercel.app/">作者演示站</a> · <a href="https://github.com/dylanler/monsoon-2099-chowkit">源码</a></sub><br>
<sub>感谢作者 @dylanler 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/signal-04-astra"><img src="screenshots/242.jpg" width="100%" alt="零時電台 II · 逆光航線・破拍"></a><br>
<b><a href="https://fable52.games/play/signal-04-astra">零時電台 II · 逆光航線・破拍</a></b><br>
<sub>类别：FPS · 技术：原生 JS · 语言：JavaScript · 游玩量：5</sub><br>
<sub>驾驶一架共用战机穿越五个霓虹关卡，可轮换四名飞行员，冲刺金色六边形打破封锁。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/signal-04-astra">在线试玩</a> · <a href="https://gasxgun.github.io/signal-04/astra.html">作者演示站</a> · <a href="https://github.com/GasXGun/signal-04">源码</a></sub><br>
<sub>感谢作者 @GasXGun 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/signal-lost"><img src="screenshots/243.jpg" width="100%" alt="Signal Lost · 深空失联"></a><br>
<b><a href="https://fable52.games/play/signal-lost">Signal Lost · 深空失联</a></b><br>
<sub>类别：FPS · 技术：three.js · 语言：JavaScript · 游玩量：2</sub><br>
<sub>作为星舰「新地球」上最后一名清醒的 CTO，操三种武器与扫描仪杀出重围，在为时已晚前找到九名幸存者。MIT 开源。</sub><br>
<sub><a href="https://fable52.games/play/signal-lost">在线试玩</a> · <a href="https://fangchenantek.github.io/signal-lost/?lang=en">作者演示站</a> · <a href="https://github.com/fangchenantek/signal-lost">源码</a></sub><br>
<sub>感谢作者 @fangchenantek 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/celik-firtina-opus-5-5"><img src="screenshots/258.jpg" width="100%" alt="Çelik Fırtına"></a><br>
<b><a href="https://fable52.games/play/celik-firtina-opus-5-5">Çelik Fırtına</a></b><br>
<sub>类别：FPS · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>三种武器、手雷、蹲伏身法，每五波迎来 Boss「泰坦」；由 Claude Opus 5.5 一句话提示二轮构建。FPS，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/celik-firtina-opus-5-5">在线试玩</a> · <a href="https://zafylmz.github.io/yapay-zeka-fps-testi/tur2/opus-5.5/">作者演示站</a> · <a href="https://github.com/zafylmz/yapay-zeka-fps-testi">源码</a></sub><br>
<sub>感谢作者 @zafylmz 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/carsi-opus-5-5"><img src="screenshots/259.jpg" width="100%" alt="Çarşı"></a><br>
<b><a href="https://fable52.games/play/carsi-opus-5-5">Çarşı</a></b><br>
<sub>类别：FPS · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>五名 bot 据守伊斯坦布尔集市 1 分 55 秒，单人清剿 A、B 两点；Claude Opus 5.5 按多模型详细提示构建。FPS，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/carsi-opus-5-5">在线试玩</a> · <a href="https://zafylmz.github.io/yapay-zeka-fps-testi/tur1/opus-5.5/">作者演示站</a> · <a href="https://github.com/zafylmz/yapay-zeka-fps-testi">源码</a></sub><br>
<sub>感谢作者 @zafylmz 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/solaris-breach"><img src="screenshots/260.jpg" width="100%" alt="Solaris Breach"></a><br>
<b><a href="https://fable52.games/play/solaris-breach">Solaris Breach</a></b><br>
<sub>类别：FPS · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>扮演护盾操作员守住空间站，冲刺、跳跃，每波结束三选一改装；Gemini 4 Neon 一句话提示构建。FPS，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/solaris-breach">在线试玩</a> · <a href="https://zafylmz.github.io/yapay-zeka-fps-testi/tur2/neon-4/">作者演示站</a> · <a href="https://github.com/zafylmz/yapay-zeka-fps-testi">源码</a></sub><br>
<sub>感谢作者 @zafylmz 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/carsi-harekati"><img src="screenshots/261.jpg" width="100%" alt="Çarşı Harekâtı"></a><br>
<b><a href="https://fable52.games/play/carsi-harekati">Çarşı Harekâtı</a></b><br>
<sub>类别：FPS · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>持 5.56 战术步枪在 1 分 55 秒内清扫伊斯坦布尔集市街的五名巡逻 bot；Gemini 4 Neon 按详细提示构建。FPS，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/carsi-harekati">在线试玩</a> · <a href="https://zafylmz.github.io/yapay-zeka-fps-testi/tur1/neon-4/">作者演示站</a> · <a href="https://github.com/zafylmz/yapay-zeka-fps-testi">源码</a></sub><br>
<sub>感谢作者 @zafylmz 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/karbon-protokolu"><img src="screenshots/262.jpg" width="100%" alt="Karbon Protokolü"></a><br>
<b><a href="https://fable52.games/play/karbon-protokolu">Karbon Protokolü</a></b><br>
<sub>类别：FPS · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>护盾操作员守卫 09 区，双跳、冲刺、滑铲，操四种武器迎战一波波无人机与机甲；Gemini 4 Carbon 构建。FPS，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/karbon-protokolu">在线试玩</a> · <a href="https://zafylmz.github.io/yapay-zeka-fps-testi/tur2/neon-carbon/">作者演示站</a> · <a href="https://github.com/zafylmz/yapay-zeka-fps-testi">源码</a></sub><br>
<sub>感谢作者 @zafylmz 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/carsi-operasyonu"><img src="screenshots/263.jpg" width="100%" alt="Çarşı Operasyonu"></a><br>
<b><a href="https://fable52.games/play/carsi-operasyonu">Çarşı Operasyonu</a></b><br>
<sub>类别：FPS · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>五名 bot 把守伊斯坦布尔历史集市街，1 分 55 秒内清掉 A、B 两点；Gemini 4 Carbon 按详细提示构建。FPS，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/carsi-operasyonu">在线试玩</a> · <a href="https://zafylmz.github.io/yapay-zeka-fps-testi/tur1/neon-carbon/">作者演示站</a> · <a href="https://github.com/zafylmz/yapay-zeka-fps-testi">源码</a></sub><br>
<sub>感谢作者 @zafylmz 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/son-karakol"><img src="screenshots/264.jpg" width="100%" alt="Son Karakol"></a><br>
<b><a href="https://fable52.games/play/son-karakol">Son Karakol</a></b><br>
<sub>类别：FPS · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>操五把武器、冲刺与连杀加成守住最后前哨，迎战一波波 bot；Fable 5.2 一句话提示二轮构建。FPS，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/son-karakol">在线试玩</a> · <a href="https://zafylmz.github.io/yapay-zeka-fps-testi/tur2/fable-5.2/">作者演示站</a> · <a href="https://github.com/zafylmz/yapay-zeka-fps-testi">源码</a></sub><br>
<sub>感谢作者 @zafylmz 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/carsi-baskini"><img src="screenshots/265.jpg" width="100%" alt="Çarşı Baskını"></a><br>
<b><a href="https://fable52.games/play/carsi-baskini">Çarşı Baskını</a></b><br>
<sub>类别：FPS · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>五名 bot 巡逻伊斯坦布尔集市街，1 分 55 秒内将其全部击倒；Claude Fable 5.2 同一提示一轮构建。FPS，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/carsi-baskini">在线试玩</a> · <a href="https://zafylmz.github.io/yapay-zeka-fps-testi/tur1/fable-5.2/">作者演示站</a> · <a href="https://github.com/zafylmz/yapay-zeka-fps-testi">源码</a></sub><br>
<sub>感谢作者 @zafylmz 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/astra-adventures"><img src="screenshots/287.jpg" width="100%" alt="Astra Adventures · 星际奇航"></a><br>
<b><a href="https://fable52.games/play/astra-adventures">Astra Adventures · 星际奇航</a></b><br>
<sub>类别：FPS · 技术：Canvas 2D · 语言：JavaScript · 游玩量：0</sub><br>
<sub>WindArt 十二款口袋街机卡带之一：太空射击，方向键移动、A 开火、B 举盾。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/astra-adventures">在线试玩</a> · <a href="https://tingfeng347.github.io/windart/?demo=arcade">作者演示站</a> · <a href="https://github.com/tingfeng347/windart">源码</a></sub><br>
<sub>感谢作者 @tingfeng347 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/cyber-siege-carbon"><img src="screenshots/291.jpg" width="100%" alt="Кибер-Осада 3D · Carbon"></a><br>
<b><a href="https://fable52.games/play/cyber-siege-carbon">Кибер-Осада 3D · Carbon</a></b><br>
<sub>类别：FPS · 技术：原生 WebGL · 语言：JavaScript · 游玩量：0</sub><br>
<sub>Gemini 4 Carbon 构建：轰击四座设防城区，分裂集束炮弹、引爆连锁反应击退守卫。FPS，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/cyber-siege-carbon">在线试玩</a> · <a href="https://mitfleg.github.io/cyber-siege-3d-ai-battle/carbon/">作者演示站</a> · <a href="https://github.com/mitfleg/cyber-siege-3d-ai-battle">源码</a></sub><br>
<sub>感谢作者 @mitfleg 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/cyber-siege-astra"><img src="screenshots/292.jpg" width="100%" alt="Кибер-Осада 3D · Astra"></a><br>
<b><a href="https://fable52.games/play/cyber-siege-astra">Кибер-Осада 3D · Astra</a></b><br>
<sub>类别：FPS · 技术：原生 WebGL · 语言：JavaScript · 游玩量：0</sub><br>
<sub>轨道炮瞄准四座设防城区，用三种炮弹击破反应堆城堡，推翻守卫。FPS，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/cyber-siege-astra">在线试玩</a> · <a href="https://mitfleg.github.io/cyber-siege-3d-ai-battle/astra/">作者演示站</a> · <a href="https://github.com/mitfleg/cyber-siege-3d-ai-battle">源码</a></sub><br>
<sub>感谢作者 @mitfleg 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/republica-zombie"><img src="screenshots/293.jpg" width="100%" alt="República Zombie"></a><br>
<b><a href="https://fable52.games/play/republica-zombie">República Zombie</a></b><br>
<sub>类别：FPS · 技术：原生 WebGL · 语言：JavaScript · 游玩量：0</sub><br>
<sub>守住图库曼独立广场，顶住三波僵尸，拾取三明治强化，奔向历史故居。FPS，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/republica-zombie">在线试玩</a> · <a href="https://josemarindelafuente.github.io/Republica-Zombie-Tucuman/">作者演示站</a> · <a href="https://github.com/josemarindelafuente/Republica-Zombie-Tucuman">源码</a></sub><br>
<sub>感谢作者 @josemarindelafuente 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/skybreak-oneshot-astra"><img src="screenshots/388.jpg" width="100%" alt="Skybreak · GPT-6.3 Astra build"></a><br>
<b><a href="https://fable52.games/play/skybreak-oneshot-astra">Skybreak · GPT-6.3 Astra build</a></b><br>
<sub>类别：FPS · 技术：Babylon.js · 语言：JavaScript</sub><br>
<sub>紧凑离线大逃杀：搜刮补给箱，在不断收缩的战场里击败 23 名 AI 飞行员活到最后，也能去训练场练枪；第一人称射击。</sub><br>
<sub><a href="https://fable52.games/play/skybreak-oneshot-astra">在线试玩</a> · <a href="https://jamestsetsekas.github.io/oneshot-arcade/play/gpt-6.3-astra-high/skybreak/">作者演示站</a> · <a href="https://github.com/JamesTsetsekas/oneshot-arcade">源码</a></sub><br>
<sub>感谢作者 @JamesTsetsekas 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/last-protocol-oneshot-astra"><img src="screenshots/390.jpg" width="100%" alt="Protocol · GPT-6.3 Astra build"></a><br>
<b><a href="https://fable52.games/play/last-protocol-oneshot-astra">Protocol · GPT-6.3 Astra build</a></b><br>
<sub>类别：FPS · 技术：three.js · 语言：JavaScript</sub><br>
<sub>买装备、争夺两个金库，在本地 5v5「密码突破」中对阵九名机器人，支持观战与半场换边；战术第一人称射击。</sub><br>
<sub><a href="https://fable52.games/play/last-protocol-oneshot-astra">在线试玩</a> · <a href="https://jamestsetsekas.github.io/oneshot-arcade/play/gpt-6.3-astra-high/protocol/">作者演示站</a> · <a href="https://github.com/JamesTsetsekas/oneshot-arcade">源码</a></sub><br>
<sub>感谢作者 @JamesTsetsekas 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/breachline-oneshot-astra"><img src="screenshots/394.jpg" width="100%" alt="Breachline · GPT-6.3 Astra build"></a><br>
<b><a href="https://fable52.games/play/breachline-oneshot-astra">Breachline · GPT-6.3 Astra build</a></b><br>
<sub>类别：FPS · 技术：Babylon.js · 语言：JavaScript</sub><br>
<sub>在 K-17 中继站打离线 6v6 第一人称团队冲突，五套可改装配、势均奖励与本地经验成长；战术 FPS。</sub><br>
<sub><a href="https://fable52.games/play/breachline-oneshot-astra">在线试玩</a> · <a href="https://jamestsetsekas.github.io/oneshot-arcade/play/gpt-6.3-astra-high/breachline/">作者演示站</a> · <a href="https://github.com/JamesTsetsekas/oneshot-arcade">源码</a></sub><br>
<sub>感谢作者 @JamesTsetsekas 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/last-protocol-oneshot-fable"><img src="screenshots/395.jpg" width="100%" alt="Protocol · Claude Fable 5.2 build"></a><br>
<b><a href="https://fable52.games/play/last-protocol-oneshot-fable">Protocol · Claude Fable 5.2 build</a></b><br>
<sub>类别：FPS · 技术：Babylon.js · 语言：JavaScript</sub><br>
<sub>带领五人小队打本地 5v5「密码突破」：12 种枪械、5 种道具、两个金库与完整回合经济；Fable 5.2 模型版战术 FPS。</sub><br>
<sub><a href="https://fable52.games/play/last-protocol-oneshot-fable">在线试玩</a> · <a href="https://jamestsetsekas.github.io/oneshot-arcade/play/claude-fable-5.2-high/protocol/">作者演示站</a> · <a href="https://github.com/JamesTsetsekas/oneshot-arcade">源码</a></sub><br>
<sub>感谢作者 @JamesTsetsekas 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/breachline-oneshot-fable"><img src="screenshots/399.jpg" width="100%" alt="Breachline · Claude Fable 5.2 build"></a><br>
<b><a href="https://fable52.games/play/breachline-oneshot-fable">Breachline · Claude Fable 5.2 build</a></b><br>
<sub>类别：FPS · 技术：Babylon.js · 语言：JavaScript</sub><br>
<sub>在 K-17 中继站与机器人打离线 6v6 团队冲突，五个配装栏、势均支援动作与本地经验成长；Fable 5.2 模型版 FPS。</sub><br>
<sub><a href="https://fable52.games/play/breachline-oneshot-fable">在线试玩</a> · <a href="https://jamestsetsekas.github.io/oneshot-arcade/play/claude-fable-5.2-high/breachline/">作者演示站</a> · <a href="https://github.com/JamesTsetsekas/oneshot-arcade">源码</a></sub><br>
<sub>感谢作者 @JamesTsetsekas 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/brickfray"><img src="screenshots/504.jpg" width="100%" alt="Brickfray"></a><br>
<b><a href="https://fable52.games/play/brickfray">Brickfray</a></b><br>
<sub>类别：FPS · 技术：three.js · 语言：JavaScript</sub><br>
<sub>积木题材的原创彩色第一人称射击：从六名积木英雄 Rivet、Vega、Sir Clack、Coral、Moss、Nova 中选一位，在 Docks、Fortress、Plaza、Temple 四张地图打单人波次或最多 12 人在线对战。模式含自由混战、团队死斗（房主设定队伍规模与时间）以及对抗 Snapbot 的单人 Waves（三档难度，每清一波从三个升级中选一个，途中有 Megabot Boss 波），在线空位由只依据视线、视锥、反应时间和脚步枪声方向行动的机器人填补；房间由浏览器点对点托管，对局本身不需要游戏服务器。特色有最高 5 连杀、语音播报、勋章成就、排行榜与个人档案、七种语言（含中文）、三档画质与自动分辨率。WASD 移动，Space、C、Left Shift 跳、蹲、冲刺，左右键开火瞄准，R、F、G 装弹、近战、手雷，1、2 切枪，Tab、Enter 记分板与聊天，按键可改并支持手柄触屏。three.js 自定义塑料材质、客户端与主机共享的确定性固定步长模拟、PeerJS WebRTC 数据通道，后端为 Cloudflare Workers 上的 React 19 加 TanStack Start 与 D1/Drizzle；作者 Qing（layerwise-app）用 Claude Fable 5.2 在 Layerwise 上制作，AGPL-3.0，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/brickfray">在线试玩</a> · <a href="https://brickfray.layerwise.site">作者演示站</a> · <a href="https://github.com/layerwise-app/brickfray">源码</a></sub><br>
<sub>感谢作者 @layerwise-app 的开源分享</sub>
</td>
<td></td>
<td></td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="action"></a>
## 动作（34）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/wukong-tiger-vanguard"><img src="screenshots/27.jpg" width="100%" alt="黑神话：悟空 · 虎先锋"></a><br>
<b><a href="https://fable52.games/play/wukong-tiger-vanguard">黑神话：悟空 · 虎先锋</a></b><br>
<sub>类别：动作 · 技术：three.js (WebGPU) · 语言：JavaScript · 体量：1.4 MB · 游玩量：300</sub><br>
<sub>《黑神话：悟空》同人浏览器 Boss 战：对阵虎先锋，含轻棍、重棍、闪身、定身法与变身等招式；资源约 82 MiB，由作者站点在线流式加载，源码仓库未公开，仅作在线试玩归档。</sub><br>
<sub><a href="https://fable52.games/play/wukong-tiger-vanguard">在线试玩</a> · <a href="https://www.anxiangsir.com/wukong-tiger-engine/">作者演示站</a></sub><br>
<sub>感谢作者 anxiangsir.com 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/emberhold-xwn1lu"><img src="screenshots/29.jpg" width="100%" alt="烬堡 EMBERHOLD"></a><br>
<b><a href="https://fable52.games/play/emberhold-xwn1lu">烬堡 EMBERHOLD</a></b><br>
<sub>类别：动作 · 技术：three.js · 语言：HTML · 体量：182 KB · 游玩量：26</sub><br>
<sub>几何风魂系动作：穿越残破堡垒，在雾门之后对决灰烬王冠。单文件作品，three.js 运行库已随包离线镜像。</sub><br>
<sub><a href="games/29/">离线归档</a> · <a href="https://fable52.games/play/emberhold-xwn1lu">在线试玩</a></sub><br>
<sub>感谢作者 lingki1 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/evensong"><img src="screenshots/35.jpg" width="100%" alt="Evensong"></a><br>
<b><a href="https://fable52.games/play/evensong">Evensong</a></b><br>
<sub>类别：动作 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：397</sub><br>
<sub>沉没大教堂中的一场对决：浏览器内可玩的魂系动作 demo，作者未公开源码。</sub><br>
<sub><a href="https://fable52.games/play/evensong">在线试玩</a> · <a href="https://evensong-phi.vercel.app/">作者演示站</a></sub><br>
<sub>感谢作者 evensong-phi.vercel.app 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/wusuo-shanmen"><img src="screenshots/36.jpg" width="100%" alt="雾锁山门"></a><br>
<b><a href="https://fable52.games/play/wusuo-shanmen">雾锁山门</a></b><br>
<sub>类别：动作 · 技术：three.js · 语言：JavaScript · 游玩量：238</sub><br>
<sub>俯视角仙侠动作：攀登雾锁山门，击败守卫，与李苍将军对决。</sub><br>
<sub><a href="https://fable52.games/play/wusuo-shanmen">在线试玩</a> · <a href="https://op7418.github.io/guizang-game-skill/">作者演示站</a> · <a href="https://github.com/op7418/guizang-game-skill">源码</a></sub><br>
<sub>感谢作者 @op7418 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/emberdeep-tomoshimori"><img src="screenshots/66.jpg" width="100%" alt="EMBERDEEP ― 燈守りの坑道 (Lampkeeper's Mine)"></a><br>
<b><a href="https://fable52.games/play/emberdeep-tomoshimori">EMBERDEEP ― 燈守りの坑道 (Lampkeeper's Mine)</a></b><br>
<sub>类别：动作 · 技术：原生 JS · 语言：JavaScript · 游玩量：2</sub><br>
<sub>仅凭一盏提灯的俯视角动作 RPG：点亮火盆、迎战阴影，把黑暗一节节逼退，一路下探到熔炉核心。同属 ONE_PROMPT_WORLDS 开源系列。</sub><br>
<sub><a href="https://fable52.games/play/emberdeep-tomoshimori">在线试玩</a> · <a href="https://shioa2006-game.github.io/ONE_PROMPT_WORLDS/game3/index.html">作者演示站</a> · <a href="https://github.com/shioa2006-game/ONE_PROMPT_WORLDS">源码</a></sub><br>
<sub>感谢作者 @shioa2006-game 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/eat-and-go"><img src="screenshots/85.jpg" width="100%" alt="吃啥拉啥"></a><br>
<b><a href="https://fable52.games/play/eat-and-go">吃啥拉啥</a></b><br>
<sub>类别：动作 · 技术：three.js · 语言：JavaScript · 游玩量：6</sub><br>
<sub>搞怪动作：吃下路上的道具再朝身后的怪物发射——辣椒喷火、冰淇淋冻住敌人、西瓜变成巨型弹。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/eat-and-go">在线试玩</a> · <a href="https://zhgarylu.github.io/everyday-game/eat/">作者演示站</a> · <a href="https://github.com/zhgarylu/everyday-game">源码</a></sub><br>
<sub>感谢作者 @zhgarylu 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/office-smash"><img src="screenshots/91.jpg" width="100%" alt="怒砸办公室"></a><br>
<b><a href="https://fable52.games/play/office-smash">怒砸办公室</a></b><br>
<sub>类别：动作 · 技术：three.js · 语言：JavaScript · 游玩量：5</sub><br>
<sub>发泄向动作：在保安赶到之前砸烂整间办公室——显示器、奖杯、打卡机、老板椅和保险柜全都拆碎。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/office-smash">在线试玩</a> · <a href="https://zhgarylu.github.io/everyday-game/smash/">作者演示站</a> · <a href="https://github.com/zhgarylu/everyday-game">源码</a></sub><br>
<sub>感谢作者 @zhgarylu 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/mall-action-fable"><img src="screenshots/98.jpg" width="100%" alt="Mall Action (Claude Fable 5.2)"></a><br>
<b><a href="https://fable52.games/play/mall-action-fable">Mall Action (Claude Fable 5.2)</a></b><br>
<sub>类别：动作 · 技术：原生 JS · 语言：JavaScript · 游玩量：1</sub><br>
<sub>8-bit 谍战小品：80 年代商场六层楼、三部电梯、十间俯视角店铺，藏着六个隐秘包裹；本作为 Fable 5.2 版本。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/mall-action-fable">在线试玩</a> · <a href="https://rlorca.github.io/mall-action/fable-5.2/">作者演示站</a> · <a href="https://github.com/rlorca/mall-action">源码</a></sub><br>
<sub>感谢作者 @rlorca 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/mall-action-opus"><img src="screenshots/106.jpg" width="100%" alt="Mall Action (Claude Opus 5.5)"></a><br>
<b><a href="https://fable52.games/play/mall-action-opus">Mall Action (Claude Opus 5.5)</a></b><br>
<sub>类别：动作 · 技术：原生 JS · 语言：JavaScript · 游玩量：2</sub><br>
<sub>Opus 5.5 版 8-bit 谍战：乘电梯、给间谍关灯，俯视角搜遍店铺找到六个包裹，再乘旅行车脱身。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/mall-action-opus">在线试玩</a> · <a href="https://rlorca.github.io/mall-action/opus-5.5/">作者演示站</a> · <a href="https://github.com/rlorca/mall-action">源码</a></sub><br>
<sub>感谢作者 @rlorca 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/mall-action-astra"><img src="screenshots/112.jpg" width="100%" alt="Mall Action"></a><br>
<b><a href="https://fable52.games/play/mall-action-astra">Mall Action</a></b><br>
<sub>类别：动作 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：1</sub><br>
<sub>索降进入商场，乘电梯、躲开戴礼帽的黑衣人，在保安合围前找到六个包裹；256×240 像素风谍战小品。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/mall-action-astra">在线试玩</a> · <a href="https://rlorca.github.io/mall-action/gpt-6.2-astra-xhigh/">作者演示站</a> · <a href="https://github.com/rlorca/mall-action">源码</a></sub><br>
<sub>感谢作者 @rlorca 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/saltline-brawl"><img src="screenshots/118.jpg" width="100%" alt="Saltline Brawl"></a><br>
<b><a href="https://fable52.games/play/saltline-brawl">Saltline Brawl</a></b><br>
<sub>类别：动作 · 技术：原生 JS · 语言：JavaScript · 游玩量：4</sub><br>
<sub>手绘横版清版格斗：一座码头、四场对战，外加一位拎锚的码头主管；每拳入账 50，绝招要消耗血量，内置引导与 FAQ。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/saltline-brawl">在线试玩</a> · <a href="https://smashi.app/arcade/saltline-brawl-fable/">作者演示站</a> · <a href="https://github.com/Mythfinity/saltline-brawl-fable">源码</a></sub><br>
<sub>感谢作者 @Mythfinity 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/palmera-heat"><img src="screenshots/123.jpg" width="100%" alt="Palmera Heat"></a><br>
<b><a href="https://fable52.games/play/palmera-heat">Palmera Heat</a></b><br>
<sub>类别：动作 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：1</sub><br>
<sub>海湾动作追逐：偷走一辆樱桃红 Marlin GT，在帕尔梅拉海湾甩掉五星通缉，再接下四份由当地势力派发的差事。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/palmera-heat">在线试玩</a> · <a href="https://modelbehavioryt.github.io/claude-vs-chatgpt-ai-games/browser/claude/">作者演示站</a> · <a href="https://github.com/ModelBehaviorYT/claude-vs-chatgpt-ai-games">源码</a></sub><br>
<sub>感谢作者 @ModelBehaviorYT 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/unwritten"><img src="screenshots/124.jpg" width="100%" alt="UNWRITTEN"></a><br>
<b><a href="https://fable52.games/play/unwritten">UNWRITTEN</a></b><br>
<sub>类别：动作 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：4</sub><br>
<sub>一个全由字母绘成的开放世界：写下词语便能劈开河流与墙壁，同时对抗那个不断擦除世界的存在。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/unwritten">在线试玩</a> · <a href="https://tetriss22.github.io/unwritten/">作者演示站</a> · <a href="https://github.com/Tetriss22/unwritten">源码</a></sub><br>
<sub>感谢作者 @Tetriss22 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/brushwild"><img src="screenshots/125.jpg" width="100%" alt="Brushwild"></a><br>
<b><a href="https://fable52.games/play/brushwild">Brushwild</a></b><br>
<sub>类别：动作 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：18</sub><br>
<sub>铅笔手绘世界的动作 RPG：选职业、点技能树，在城镇、墓穴与地城里追逐五种稀有度的装备。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/brushwild">在线试玩</a> · <a href="https://kevintngo.github.io/procedural-rpg/">作者演示站</a> · <a href="https://github.com/kevintngo/procedural-rpg">源码</a></sub><br>
<sub>感谢作者 @kevintngo 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/red-clay-chase"><img src="screenshots/136.jpg" width="100%" alt="Red Clay Chase"></a><br>
<b><a href="https://fable52.games/play/red-clay-chase">Red Clay Chase</a></b><br>
<sub>类别：动作 · 技术：three.js · 语言：JavaScript · 游玩量：30</sub><br>
<sub>红土赛道飙车追逐：压住 60 英里时速，把四辆警车诱进护栏，顶着五星热度撑过六十秒直到追兵放弃。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/red-clay-chase">在线试玩</a> · <a href="https://noclipepe.com/chase/">作者演示站</a> · <a href="https://github.com/noclipepe/red-clay-chase">源码</a></sub><br>
<sub>感谢作者 @noclipepe 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/cogspire"><img src="screenshots/138.jpg" width="100%" alt="Cogspire"></a><br>
<b><a href="https://fable52.games/play/cogspire">Cogspire</a></b><br>
<sub>类别：动作 · 技术：three.js · 语言：JavaScript · 游玩量：2</sub><br>
<sub>攀登停摆的钟楼：把发条钥匙当剑，看穿五名发条守卫的上弦节奏，滚身躲过他们的攻击。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/cogspire">在线试玩</a> · <a href="https://games.gradedprompts.com/cogspire/">作者演示站</a> · <a href="https://github.com/gradedprompts/cogspire">源码</a></sub><br>
<sub>感谢作者 @gradedprompts 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/dead-summer"><img src="screenshots/142.jpg" width="100%" alt="DEAD SUMMER"></a><br>
<b><a href="https://fable52.games/play/dead-summer">DEAD SUMMER</a></b><br>
<sub>类别：动作 · 技术：three.js · 语言：JavaScript · 游玩量：3</sub><br>
<sub>雨夜夏日小镇搜刮物资：带头灯与撬棍翻找补给，别把灯光照到僵尸——正是光亮会唤醒它们。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/dead-summer">在线试玩</a> · <a href="https://tetriss22.github.io/dead-summer/">作者演示站</a> · <a href="https://github.com/Tetriss22/dead-summer">源码</a></sub><br>
<sub>感谢作者 @Tetriss22 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/forest-warrior-3d"><img src="screenshots/158.jpg" width="100%" alt="林间血战 · 剑盾怒气"></a><br>
<b><a href="https://fable52.games/play/forest-warrior-3d">林间血战 · 剑盾怒气</a></b><br>
<sub>类别：动作 · 技术：three.js · 语言：JavaScript · 游玩量：1</sub><br>
<sub>砍杀与格挡攒出怒气，再用三种盾技冲垮兽人战团及其首领。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/forest-warrior-3d">在线试玩</a> · <a href="https://chan-yuu.github.io/forest-warrior-3d-gemini-4-carbon-high/forest_warrior_demo/">作者演示站</a> · <a href="https://github.com/chan-yuu/forest-warrior-3d-gemini-4-carbon-high">源码</a></sub><br>
<sub>感谢作者 @chan-yuu 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/snowbrawl"><img src="screenshots/174.jpg" width="100%" alt="SNOWBRAWL"></a><br>
<b><a href="https://fable52.games/play/snowbrawl">SNOWBRAWL</a></b><br>
<sub>类别：动作 · 技术：原生 JS · 语言：JavaScript · 游玩量：1</sub><br>
<sub>用十秒筑起雪墙、诱饵、木柴陷阱与投石机的阵地，再挡住五波想把你埋住的孩子。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/snowbrawl">在线试玩</a> · <a href="https://snowbrawl.vercel.app/">作者演示站</a> · <a href="https://github.com/tyler-lemke/neon-test-game-2">源码</a></sub><br>
<sub>感谢作者 @tyler-lemke 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/orc-forest-combat"><img src="screenshots/179.jpg" width="100%" alt="林海斩兽 · 剑盾战魂"></a><br>
<b><a href="https://fable52.games/play/orc-forest-combat">林海斩兽 · 剑盾战魂</a></b><br>
<sub>类别：动作 · 技术：three.js · 语言：JavaScript · 游玩量：0</sub><br>
<sub>同一命题下的森林决斗，由 Gemini 4 Neon 构建：格挡、攒满三点怒气，击破兽人首领。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/orc-forest-combat">在线试玩</a> · <a href="https://chan-yuu.github.io/orc-forest-combat-gemini-4-neon-xhigh/">作者演示站</a> · <a href="https://github.com/chan-yuu/orc-forest-combat-gemini-4-neon-xhigh">源码</a></sub><br>
<sub>感谢作者 @chan-yuu 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/pusula-arena-qh8axg"><img src="screenshots/200.jpg" width="100%" alt="Pusula Arena"></a><br>
<b><a href="https://fable52.games/play/pusula-arena-qh8axg">Pusula Arena</a></b><br>
<sub>类别：动作 · 技术：three.js · 语言：JavaScript · 游玩量：0</sub><br>
<sub>十五位海盗船长选其一，守住港口六波斗殴者，或与朋友共用一块键盘对决。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/pusula-arena-qh8axg">在线试玩</a> · <a href="https://cxkki.github.io/pusula-arena/">作者演示站</a></sub><br>
<sub>感谢作者 cxkki 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/iron-dusk"><img src="screenshots/209.jpg" width="100%" alt="IRON DUSK"></a><br>
<b><a href="https://fable52.games/play/iron-dusk">IRON DUSK</a></b><br>
<sub>类别：动作 · 技术：three.js · 语言：JavaScript · 游玩量：1</sub><br>
<sub>驾一辆 3D 坦克碾过崩裂的街区，在黄昏、薄暮与月光下一波波迎战坦克与直升机。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/iron-dusk">在线试玩</a> · <a href="https://mamesiva64.github.io/iron-dusk/">作者演示站</a> · <a href="https://github.com/mamesiva64/iron-dusk">源码</a></sub><br>
<sub>感谢作者 @mamesiva64 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/kick-arc"><img src="screenshots/210.jpg" width="100%" alt="KICK ARC"></a><br>
<b><a href="https://fable52.games/play/kick-arc">KICK ARC</a></b><br>
<sub>类别：动作 · 技术：原生 JS · 语言：JavaScript · 游玩量：1</sub><br>
<sub>驾火箭跳跃的超车上仰坡坡道，借冷气推进器踢翻车流，再飞越峡谷跳台。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/kick-arc">在线试玩</a> · <a href="https://twfxlxy.github.io/kick-arc/">作者演示站</a> · <a href="https://github.com/twfxlxy/kick-arc">源码</a></sub><br>
<sub>感谢作者 @twfxlxy 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/pulsecore-astra"><img src="screenshots/211.jpg" width="100%" alt="PulseCore (GPT-6.3 Astra)"></a><br>
<b><a href="https://fable52.games/play/pulsecore-astra">PulseCore (GPT-6.3 Astra)</a></b><br>
<sub>类别：动作 · 技术：原生 JS · 语言：JavaScript · 游玩量：1</sub><br>
<sub>守住霓虹核心抵挡来袭波次，每波结束选一项核心升级，每隔三名 Boss 释放一次 EMP 脉冲。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/pulsecore-astra">在线试玩</a> · <a href="https://mitfleg.github.io/pulsecore-ai-battle/gpt-6.3-astra/">作者演示站</a> · <a href="https://github.com/mitfleg/pulsecore-ai-battle">源码</a></sub><br>
<sub>感谢作者 @mitfleg 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/neon-ouroboros"><img src="screenshots/213.jpg" width="100%" alt="NEON OUROBOROS"></a><br>
<b><a href="https://fable52.games/play/neon-ouroboros">NEON OUROBOROS</a></b><br>
<sub>类别：动作 · 技术：原生 JS · 语言：JavaScript · 游玩量：1</sub><br>
<sub>用发光绳索绕住霓虹虫群转圈，连锁击杀叠到 32× 连击，再把 EMP 新星砸向波次与 Boss。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/neon-ouroboros">在线试玩</a> · <a href="https://benavt.github.io/neon-ouroboros/">作者演示站</a> · <a href="https://github.com/benavt/neon-ouroboros">源码</a></sub><br>
<sub>感谢作者 @benavt 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/ember-temple"><img src="screenshots/218.jpg" width="100%" alt="Ember Temple"></a><br>
<b><a href="https://fable52.games/play/ember-temple">Ember Temple</a></b><br>
<sub>类别：动作 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：0</sub><br>
<sub>化身忍者 Ren，与 Sora 打一场 100 血武道对决，看准时机格挡或出拳踢腿，可在 3D 与彩绘 2D 间切换。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/ember-temple">在线试玩</a> · <a href="https://mhjort.github.io/tomorrow-game-lab/ember/">作者演示站</a> · <a href="https://github.com/mhjort/tomorrow-game-lab">源码</a></sub><br>
<sub>感谢作者 @mhjort 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/ink-blade"><img src="screenshots/227.jpg" width="100%" alt="Ink Blade · 墨刃：一闪"></a><br>
<b><a href="https://fable52.games/play/ink-blade">Ink Blade · 墨刃：一闪</a></b><br>
<sub>类别：动作 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>水墨剑客连斩五关，心眼放慢时间，卡准一闪把飞镖弹回去。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/ink-blade">在线试玩</a> · <a href="https://jerryliu369.github.io/43gg/?app=ink-blade">作者演示站</a> · <a href="https://github.com/JerryLiu369/43gg">源码</a></sub><br>
<sub>感谢作者 @JerryLiu369 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/pulsecore-neon"><img src="screenshots/231.jpg" width="100%" alt="PulseCore (Gemini 4 Neon)"></a><br>
<b><a href="https://fable52.games/play/pulsecore-neon">PulseCore (Gemini 4 Neon)</a></b><br>
<sub>类别：动作 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>守住霓虹轨道核心抵挡波次与具名 Boss，每波后选一项核心升级，再释放 EMP 脉冲。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/pulsecore-neon">在线试玩</a> · <a href="https://mitfleg.github.io/pulsecore-ai-battle/antigravity/">作者演示站</a> · <a href="https://github.com/mitfleg/pulsecore-ai-battle">源码</a></sub><br>
<sub>感谢作者 @mitfleg 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/eclipse-tokyo-astra"><img src="screenshots/233.jpg" width="100%" alt="Eclipse Tokyo · 月蝕トーキョー"></a><br>
<b><a href="https://fable52.games/play/eclipse-tokyo-astra">Eclipse Tokyo · 月蝕トーキョー</a></b><br>
<sub>类别：动作 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>在六个封锁的东京街区挥刀、格挡与闪避，或以三种形态对决五名骑士，打破月之帝国的掌控。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/eclipse-tokyo-astra">在线试玩</a> · <a href="https://eclipse-tokyo-afterglow.funnypenny1.chatgpt.site/">作者演示站</a> · <a href="https://github.com/shim0114/eclipse-tokyo">源码</a></sub><br>
<sub>感谢作者 @shim0114 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://samurai.creatorscut.org/"><img src="screenshots/314.jpg" width="100%" alt="One Breath: The Red Ledger"></a><br>
<b><a href="https://samurai.creatorscut.org/">One Breath: The Red Ledger</a></b><br>
<sub>类别：动作 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>一刀流武士对决：屏息看准时机单次突进，格挡住守卫的兵器，在倒计时结束前将其斩落；3D 动作小品，支持中英双语。</sub><br>
<sub><a href="https://samurai.creatorscut.org/">在线试玩</a></sub><br>
<sub>感谢作者 Villanelle Studio 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/ghost-protocol"><img src="screenshots/332.jpg" width="100%" alt="GHOST // PROTOCOL"></a><br>
<b><a href="https://fable52.games/play/ghost-protocol">GHOST // PROTOCOL</a></b><br>
<sub>类别：动作 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>西班牙语赛博朋克横版跑轰：穿越新神户十个街区，三名英雄独立瞄准，支持双人合作；街机动作小品。</sub><br>
<sub><a href="https://fable52.games/play/ghost-protocol">在线试玩</a> · <a href="https://pablo-gnu.github.io/ghost-protocol/">作者演示站</a> · <a href="https://github.com/Pablo-GNU/ghost-protocol">源码</a></sub><br>
<sub>感谢作者 @Pablo-GNU 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/gary-vs-gravity"><img src="screenshots/463.jpg" width="100%" alt="Gary vs. Gravity"></a><br>
<b><a href="https://fable52.games/play/gary-vs-gravity">Gary vs. Gravity</a></b><br>
<sub>类别：动作 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>物理攀岩动作小品：扮演牛蛙实习生加里，按住岩石用舌头舔住、拖拽把自己拉上去、松手飞出，一路爬上 116 米高山且没有检查点。舌头含太久会抽筋，冰面打滑更快，抓空时加里会原地蹦一下，别去舔鸽子；支持鼠标和触屏横屏。three.js（MIT）驱动，岩石纹理来自 Poly Haven CC0，代码为 MIT 许可，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/gary-vs-gravity">在线试玩</a> · <a href="https://aihubmix.github.io/made-in-cloud/games/gary-vs-gravity/">作者演示站</a> · <a href="https://github.com/aihubmix/made-in-cloud">源码</a></sub><br>
<sub>感谢作者 @aihubmix 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/moonwade"><img src="screenshots/469.jpg" width="100%" alt="Moonwade"></a><br>
<b><a href="https://fable52.games/play/moonwade">Moonwade</a></b><br>
<sub>类别：动作 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>幸存者类（Survivors-like）动作游戏：提一盏灯涉过五片溺水之地，用自动武器击退溺亡者，守到十分钟后天亮；Boss 分别在第 5 分钟和 8 分 50 秒登场。8 种武器各有 8 种觉醒形态，武器升到 6 级且持有对应护符即可觉醒，另有 8 个护符；五张地图机制各异——镜湖无特殊、花灯庭院的漂流灯碰到会炸、白寂雪原全员打滑、煤渣沼地会在敌我脚下喷发火柱、荧光蘑菇沼的孢子球碰到爆裂。three.js 驱动、所有模型代码雕刻，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/moonwade">在线试玩</a> · <a href="https://aihubmix.github.io/made-in-cloud/games/moonwade/">作者演示站</a> · <a href="https://github.com/aihubmix/made-in-cloud">源码</a></sub><br>
<sub>感谢作者 @aihubmix 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/hit-me"><img src="screenshots/494.jpg" width="100%" alt="Hit Me"></a><br>
<b><a href="https://fable52.games/play/hit-me">Hit Me</a></b><br>
<sub>类别：动作 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>盐水蜂炮主题的 3D 动作游戏：开放城镇里立着八座火箭塔，每座睡着一只病魔，抢在七名对手之前跑到塔下，尽量多挨火箭、唤醒并击败病魔、夺取它的能力；挨炸化作的光还能用来重建小镇，建造路灯、樱花、商店、喷泉、摩天轮、灯笼船与自己的雕像。每座塔是一关共八关，每赢一关角色更高大、更强、穿戴更华丽，第八关后全镇投票选出挨炸最多的跑者当镇长；火箭会画圈预警、平飞、追踪并沿街追逐。WASD 或方向键奔跑，点击加鼠标环顾，Shift 冲刺、Space 跳跃（落地再按可弹跳），F 闪光减速冲刺、Q 释放能力、1 到 8 或 Tab 切换能力，E 骑车、C 查看自己、V 面罩视角，也支持手柄与触屏。形状、贴图、声音和音乐全部由代码生成、没有素材文件，单链接即开即玩、每过一塔自动存档，three.js 0.187 加 TypeScript、Vite 实现，MIT 许可，作者 wisepilot071 用 Claude Code（Claude Opus 5.6）制作，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/hit-me">在线试玩</a> · <a href="https://hit-me-beehive.vercel.app">作者演示站</a> · <a href="https://github.com/wisepilot071/hit-me-beehive">源码</a></sub><br>
<sub>感谢作者 @wisepilot071 的开源分享</sub>
</td>
<td></td>
<td></td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="shooter"></a>
## 射击（11）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/sternenjaeger"><img src="screenshots/22.jpg" width="100%" alt="Sternenjäger"></a><br>
<b><a href="https://fable52.games/play/sternenjaeger">Sternenjäger</a></b><br>
<sub>类别：射击 · 技术：原生 · 语言：HTML · 体量：40KB · 游玩量：90</sub><br>
<sub>科幻太空射击：12 个星域、3 场 Boss 战，全部封装在一个 HTML 文件里。</sub><br>
<sub><a href="games/22/">离线归档</a> · <a href="https://fable52.games/play/sternenjaeger">在线试玩</a> · <a href="https://oldzitterhand.github.io/sternenjaeger/">作者演示站</a> · <a href="https://github.com/oldzitterhand/sternenjaeger">源码</a></sub><br>
<sub>感谢作者 @oldzitterhand 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/star-x-7"><img src="screenshots/321.jpg" width="100%" alt="STAR-X 7"></a><br>
<b><a href="https://fable52.games/play/star-x-7">STAR-X 7</a></b><br>
<sub>类别：射击 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>驾驶 STAR-X 7 穿越五个 16-bit 生态区，在废料机库更换四种武器、连击积攒过载；复古弹幕街机，免费即玩。</sub><br>
<sub><a href="https://fable52.games/play/star-x-7">在线试玩</a> · <a href="https://starx7.marache.net/">作者演示站</a> · <a href="https://github.com/Blizarre/ai-star-shooter">源码</a></sub><br>
<sub>感谢作者 @Blizarre 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/iron-tempest"><img src="screenshots/339.jpg" width="100%" alt="钢铁雷雨 · Iron Tempest"></a><br>
<b><a href="https://fable52.games/play/iron-tempest">钢铁雷雨 · Iron Tempest</a></b><br>
<sub>类别：射击 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>驾驶 M1E3 主战坦克打三十五关第一人称防御，轰塌可破坏砖墙，一波波守住基地；中文坦克射击。</sub><br>
<sub><a href="https://fable52.games/play/iron-tempest">在线试玩</a> · <a href="https://tank.willyang.me/">作者演示站</a> · <a href="https://github.com/williamyangcn/iron-tempest">源码</a></sub><br>
<sub>感谢作者 @williamyangcn 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/tunnel-maze-zoom"><img src="screenshots/340.jpg" width="100%" alt="Tunnel Maze Zoom"></a><br>
<b><a href="https://fable52.games/play/tunnel-maze-zoom">Tunnel Maze Zoom</a></b><br>
<sub>类别：射击 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>驾驶飞船穿越旋转隧道迷宫，射击或吞掉外星人得分，在跃迁门关闭前找到缺口；复古隧道街机射击。</sub><br>
<sub><a href="https://fable52.games/play/tunnel-maze-zoom">在线试玩</a> · <a href="https://eviltester.github.io/tunnel-maze-zoom/">作者演示站</a> · <a href="https://github.com/eviltester/tunnel-maze-zoom">源码</a></sub><br>
<sub>感谢作者 @eviltester 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/sky-vanguard"><img src="screenshots/344.jpg" width="100%" alt="天穹防线 · Sky Vanguard"></a><br>
<b><a href="https://fable52.games/play/sky-vanguard">天穹防线 · Sky Vanguard</a></b><br>
<sub>类别：射击 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>驾驶 VX-09 战机守住基地防线，收集胶囊六级进化武器，呼叫 OMEGA-X 飞碟；中文弹幕防线射击。</sub><br>
<sub><a href="https://fable52.games/play/sky-vanguard">在线试玩</a> · <a href="https://ma-jt.github.io/sky-vanguard/">作者演示站</a> · <a href="https://github.com/ma-jt/sky-vanguard">源码</a></sub><br>
<sub>感谢作者 @ma-jt 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/star-raid"><img src="screenshots/345.jpg" width="100%" alt="星际突袭 · Star Raid"></a><br>
<b><a href="https://fable52.games/play/star-raid">星际突袭 · Star Raid</a></b><br>
<sub>类别：射击 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>驾驶自动开火战机穿越弹幕波次，接住金箭头完成六次升级，召唤 Boss 灭世之眼清场；中文 Phaser 弹幕射击。</sub><br>
<sub><a href="https://fable52.games/play/star-raid">在线试玩</a> · <a href="https://ma-jt.github.io/star-raid/">作者演示站</a> · <a href="https://github.com/Ma-Jt/star-raid">源码</a></sub><br>
<sub>感谢作者 @Ma-Jt 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/snowball-battle-astra"><img src="screenshots/353.jpg" width="100%" alt="Snowball Showdown"></a><br>
<b><a href="https://fable52.games/play/snowball-battle-astra">Snowball Showdown</a></b><br>
<sub>类别：射击 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>操控鼠标瞄准，把雪球一波波砸向雪人，低头闪避迎面飞来的雪球，守住五条命；圣诞街机射击。</sub><br>
<sub><a href="https://fable52.games/play/snowball-battle-astra">在线试玩</a> · <a href="https://omarali4321.github.io/opus-vs-astra/astra/snowball-game.html">作者演示站</a> · <a href="https://github.com/Omarali4321/opus-vs-astra">源码</a></sub><br>
<sub>感谢作者 @Omarali4321 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/neon-shear"><img src="screenshots/361.jpg" width="100%" alt="NEON // SHEAR"></a><br>
<b><a href="https://fable52.games/play/neon-shear">NEON // SHEAR</a></b><br>
<sub>类别：射击 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>六自由度滚转翼战机在太空把 3D 陨石劈成熔融两半，再引爆 640nm 断裂缝；太空切割射击。</sub><br>
<sub><a href="https://fable52.games/play/neon-shear">在线试玩</a> · <a href="https://josh-english-2k18.github.io/webgl-games/experiments/games/space-combat/asteroids/gemini-4-neon/index.html">作者演示站</a> · <a href="https://github.com/josh-english-2k18/webgl-games">源码</a></sub><br>
<sub>感谢作者 @josh-english-2k18 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/diamond-anvil"><img src="screenshots/362.jpg" width="100%" alt="Diamond Anvil"></a><br>
<b><a href="https://fable52.games/play/diamond-anvil">Diamond Anvil</a></b><br>
<sub>类别：射击 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>在恒星周围把石墨冲击压缩成钻石，再在 3D 太空战斗里沿布里渊级联多路穿行；太空射击。</sub><br>
<sub><a href="https://fable52.games/play/diamond-anvil">在线试玩</a> · <a href="https://josh-english-2k18.github.io/webgl-games/experiments/games/space-combat/asteroids/gemini-4-carbon/index.html">作者演示站</a> · <a href="https://github.com/josh-english-2k18/webgl-games">源码</a></sub><br>
<sub>感谢作者 @josh-english-2k18 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/skybreaker-aether-drift"><img src="screenshots/412.jpg" width="100%" alt="Skybreaker: Aether Drift"></a><br>
<b><a href="https://fable52.games/play/skybreaker-aether-drift">Skybreaker: Aether Drift</a></b><br>
<sub>类别：射击 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>掠过以太浪、穿过金色天环，在五波空战与无尽超载模式中桶滚穿越护盾舰队；飞行射击。</sub><br>
<sub><a href="https://fable52.games/play/skybreaker-aether-drift">在线试玩</a> · <a href="https://thetokendesk.github.io/3d-games/games/skybreaker.html">作者演示站</a> · <a href="https://github.com/thetokendesk/3d-games">源码</a></sub><br>
<sub>感谢作者 @thetokendesk 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/perihelion"><img src="screenshots/460.jpg" width="100%" alt="Perihelion — The Vesper Breach"></a><br>
<b><a href="https://fable52.games/play/perihelion">Perihelion — The Vesper Breach</a></b><br>
<sub>类别：射击 · 技术：three.js r180 · 语言：JavaScript</sub><br>
<sub>太空轨道狗斗射击：驾驶 Spear 07 先打掉八架护航机，再击毁 Vesper 舰体上三个发光护盾发生器，最后在 620 米内攻击反应堆，舰体解体后要在 14 秒内拉开到 760 米逃生。红圈变绿时翻滚可解除所有锁定、触发慢动作并获得无过热速射炮，还能装填导弹、回复护盾；另有无尽计分模式，连杀倍率最高 ×5。three.js r180 驱动，首访约下载 48MB 资产，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/perihelion">在线试玩</a> · <a href="https://aihubmix.github.io/made-in-cloud/games/perihelion/">作者演示站</a> · <a href="https://github.com/aihubmix/made-in-cloud">源码</a></sub><br>
<sub>感谢作者 @aihubmix 的开源分享</sub>
</td>
<td></td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="racing"></a>
## 竞速（40）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/feiche-3d"><img src="screenshots/37.jpg" width="100%" alt="飞车 3D"></a><br>
<b><a href="https://fable52.games/play/feiche-3d">飞车 3D</a></b><br>
<sub>类别：竞速 · 技术：three.js · 语言：HTML · 体量：701 KB · 游玩量：156</sub><br>
<sub>仿 QQ 飞车的 3D 卡丁车竞速：漂移蓄能、小喷、双喷、氮气与道具赛，四条赛道。</sub><br>
<sub><a href="https://fable52.games/play/feiche-3d">在线试玩</a> · <a href="https://lf3-static.bytednsdoc.com/obj/eden-cn/nulojnulwlo/qqfeiche3d/index.html">作者演示站</a> · <a href="https://github.com/riba2534/claude-opus-5-5-demo">源码</a></sub><br>
<sub>感谢作者 @riba2534 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/rawza-ring"><img src="screenshots/48.jpg" width="100%" alt="Rawza Ring"></a><br>
<b><a href="https://fable52.games/play/rawza-ring">Rawza Ring</a></b><br>
<sub>类别：竞速 · 技术：three.js · 语言：JavaScript · 游玩量：1</sub><br>
<sub>3D 街头竞速：在阿富汗马扎里沙里夫蓝色清真寺周边的真实街道上飙车；作者称仅凭一条提示、约 40 分钟由 Fable 5.2 生成，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/rawza-ring">在线试玩</a> · <a href="https://hashmatullahzaher.github.io/mazar-rawza-race/">作者演示站</a> · <a href="https://github.com/Hashmatullahzaher/mazar-rawza-race">源码</a></sub><br>
<sub>感谢作者 @Hashmatullahzaher 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/apex-lap-blender"><img src="screenshots/74.jpg" width="100%" alt="Apex Lap: Blender Edition"></a><br>
<b><a href="https://fable52.games/play/apex-lap-blender">Apex Lap: Blender Edition</a></b><br>
<sub>类别：竞速 · 技术：three.js · 语言：JavaScript · 游玩量：13</sub><br>
<sub>同一条竞速命题的另一版实现：车辆、赛道零件与场景全部在 Blender 中经 MCP 建模，再导出为 glTF 加载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/apex-lap-blender">在线试玩</a> · <a href="https://ololo-dev.github.io/apex-lap-fable-5-2-blender/">作者演示站</a> · <a href="https://github.com/ololo-dev/apex-lap-fable-5-2-blender">源码</a></sub><br>
<sub>感谢作者 @ololo-dev 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/gz-drift"><img src="screenshots/82.jpg" width="100%" alt="广州漂移"></a><br>
<b><a href="https://fable52.games/play/gz-drift">广州漂移</a></b><br>
<sub>类别：竞速 · 技术：three.js · 语言：JavaScript · 游玩量：7</sub><br>
<sub>雨天广州外卖竞速：骑电动车穿行环线，漂移攒小费，同时把餐盒里的汤稳稳保住。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/gz-drift">在线试玩</a> · <a href="https://zhgarylu.github.io/everyday-game/gz/">作者演示站</a> · <a href="https://github.com/zhgarylu/everyday-game">源码</a></sub><br>
<sub>感谢作者 @zhgarylu 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/apex-lap"><img src="screenshots/89.jpg" width="100%" alt="Apex Lap"></a><br>
<b><a href="https://fable52.games/play/apex-lap">Apex Lap</a></b><br>
<sub>类别：竞速 · 技术：three.js · 语言：JavaScript · 游玩量：6</sub><br>
<sub>三圈环线竞速：公路极速 216 km/h、加速段 270 km/h，氮气必须松开油门才会重新充能。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/apex-lap">在线试玩</a> · <a href="https://ololo-dev.github.io/apex-lap-fable-5-2/">作者演示站</a> · <a href="https://github.com/ololo-dev/apex-lap-fable-5-2">源码</a></sub><br>
<sub>感谢作者 @ololo-dev 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/pocket-roads"><img src="screenshots/101.jpg" width="100%" alt="Pocket Roads: Midnight Pass"></a><br>
<b><a href="https://fable52.games/play/pocket-roads">Pocket Roads: Midnight Pass</a></b><br>
<sub>类别：竞速 · 技术：three.js · 语言：JavaScript · 游玩量：7</sub><br>
<sub>瑞士山口 3.2 公里午夜计时赛，为平板设计：双指操控，四个检查点与奖牌时间，另设适配真实玩具车的模式。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/pocket-roads">在线试玩</a> · <a href="https://aartiles.github.io/local-model-benchmarks-site/demos/pocket-roads/">作者演示站</a> · <a href="https://github.com/aartiles/local-model-benchmarks-site">源码</a></sub><br>
<sub>感谢作者 @aartiles 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/nightshift-fable"><img src="screenshots/114.jpg" width="100%" alt="NIGHTSHIFT: Survive the Midnight"></a><br>
<b><a href="https://fable52.games/play/nightshift-fable">NIGHTSHIFT: Survive the Midnight</a></b><br>
<sub>类别：竞速 · 技术：three.js · 语言：JavaScript · 游玩量：8</sub><br>
<sub>午夜无尽雨夜公路：贴身擦过车流完成险过超车，每次烧四秒氮气，躲开油罐车连环相撞。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/nightshift-fable">在线试玩</a> · <a href="https://eddizege.github.io/nightshift-fable/">作者演示站</a> · <a href="https://github.com/EddizEge/nightshift-fable">源码</a></sub><br>
<sub>感谢作者 @EddizEge 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/cold-smoke"><img src="screenshots/122.jpg" width="100%" alt="雪迹 · Cold Smoke"></a><br>
<b><a href="https://fable52.games/play/cold-smoke">雪迹 · Cold Smoke</a></b><br>
<sub>类别：竞速 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：17</sub><br>
<sub>无尽雪山滑雪：山体随滑行不断生成，从晨光滑到极光，并在当日共享赛道上刷新自己的最佳成绩。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/cold-smoke">在线试玩</a> · <a href="https://huisky.xyz/cold-smoke/play">作者演示站</a> · <a href="https://github.com/huiskylabs/cold-smoke">源码</a></sub><br>
<sub>感谢作者 @huiskylabs 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/turbo-pals-grand-prix"><img src="screenshots/126.jpg" width="100%" alt="Turbo Pals Grand Prix"></a><br>
<b><a href="https://fable52.games/play/turbo-pals-grand-prix">Turbo Pals Grand Prix</a></b><br>
<sub>类别：竞速 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：1</sub><br>
<sub>卡丁车竞速：挑选伙伴、座驾与赛道，在四条赛道、三个引擎等级、八辆卡丁车间漂移到火花泛粉。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/turbo-pals-grand-prix">在线试玩</a> · <a href="https://modelbehavioryt.github.io/claude-ai-kart-racer/1-hour/">作者演示站</a> · <a href="https://github.com/ModelBehaviorYT/claude-ai-kart-racer">源码</a></sub><br>
<sub>感谢作者 @ModelBehaviorYT 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/knee-down"><img src="screenshots/130.jpg" width="100%" alt="Knee Down"></a><br>
<b><a href="https://fable52.games/play/knee-down">Knee Down</a></b><br>
<sub>类别：竞速 · 技术：原生 JS · 语言：JavaScript · 游玩量：9</sub><br>
<sub>摩托压弯竞速：倾斜车身、稳住油门在湿滑路面滑行，含海岸公路冲刺、山地计时与沙漠跑段。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/knee-down">在线试玩</a> · <a href="https://last-light-arcade.2020124002.workers.dev/knee-down/">作者演示站</a> · <a href="https://github.com/LeeHongji/last-light-arcade">源码</a></sub><br>
<sub>感谢作者 @LeeHongji 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/zoomie-dash-grand-prix"><img src="screenshots/133.jpg" width="100%" alt="Zoomie Dash Grand Prix"></a><br>
<b><a href="https://fable52.games/play/zoomie-dash-grand-prix">Zoomie Dash Grand Prix</a></b><br>
<sub>类别：竞速 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：9</sub><br>
<sub>十分钟写成的卡丁车竞速：攒漂移氮气、捡金币冲极速，再把追踪炮弹打向领跑者。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/zoomie-dash-grand-prix">在线试玩</a> · <a href="https://modelbehavioryt.github.io/claude-ai-kart-racer/10-minutes/">作者演示站</a> · <a href="https://github.com/ModelBehaviorYT/claude-ai-kart-racer">源码</a></sub><br>
<sub>感谢作者 @ModelBehaviorYT 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/turbo-critters"><img src="screenshots/135.jpg" width="100%" alt="Turbo Critters"></a><br>
<b><a href="https://fable52.games/play/turbo-critters">Turbo Critters</a></b><br>
<sub>类别：竞速 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：14</sub><br>
<sub>八辆卡丁车三圈竞速：攒漂移氮气、吃掉三朵蘑菇，抢在七名对手之前冲线；一分钟搭成，浏览器免费玩。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/turbo-critters">在线试玩</a> · <a href="https://modelbehavioryt.github.io/claude-ai-kart-racer/1-minute/">作者演示站</a> · <a href="https://github.com/ModelBehaviorYT/claude-ai-kart-racer">源码</a></sub><br>
<sub>感谢作者 @ModelBehaviorYT 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/horizon-run"><img src="screenshots/146.jpg" width="100%" alt="Horizon Run"></a><br>
<b><a href="https://fable52.games/play/horizon-run">Horizon Run</a></b><br>
<sub>类别：竞速 · 技术：three.js · 语言：JavaScript · 游玩量：4</sub><br>
<sub>驾驶红色跑车驶入无尽夕阳，在车流间穿插攒出连击，点燃氮气冲破一切挡路的障碍；手机端亦可游玩。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/horizon-run">在线试玩</a> · <a href="https://oorbitproductivity-oss.github.io/horizon-run/">作者演示站</a> · <a href="https://github.com/oorbitproductivity-oss/horizon-run">源码</a></sub><br>
<sub>感谢作者 @oorbitproductivity-oss 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/nightshift-carbon"><img src="screenshots/163.jpg" width="100%" alt="NIGHTSHIFT: Survive the Midnight (Gemini 4 Carbon)"></a><br>
<b><a href="https://fable52.games/play/nightshift-carbon">NIGHTSHIFT: Survive the Midnight (Gemini 4 Carbon)</a></b><br>
<sub>类别：竞速 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：12</sub><br>
<sub>在雨夜湿透的午夜高速上竞速，贴身钻过车流博取擦边倍乘，同时保住整车底盘完整。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/nightshift-carbon">在线试玩</a> · <a href="https://eddizege.github.io/nightshift/">作者演示站</a> · <a href="https://github.com/EddizEge/nightshift">源码</a></sub><br>
<sub>感谢作者 @EddizEge 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/apex-lap-solaris"><img src="screenshots/177.jpg" width="100%" alt="Apex Lap: Solaris Circuit"></a><br>
<b><a href="https://fable52.games/play/apex-lap-solaris">Apex Lap: Solaris Circuit</a></b><br>
<sub>类别：竞速 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>驾驶 Vespera GT-7 在十二弯赛道上与时钟竞速，附影子圈与确定性自动驾驶。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/apex-lap-solaris">在线试玩</a> · <a href="https://ololo-dev.github.io/apex-lap-gemini-4-neon-blender/">作者演示站</a> · <a href="https://github.com/ololo-dev/apex-lap-gemini-4-neon-blender">源码</a></sub><br>
<sub>感谢作者 @ololo-dev 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/apex-lap-carbon"><img src="screenshots/178.jpg" width="100%" alt="Apex Lap: Carbon Edition"></a><br>
<b><a href="https://fable52.games/play/apex-lap-carbon">Apex Lap: Carbon Edition</a></b><br>
<sub>类别：竞速 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>驾 Helion RS-7 绕十二弯日晷赛车场，点燃三秒氮气，追自己的影子圈。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/apex-lap-carbon">在线试玩</a> · <a href="https://ololo-dev.github.io/apex-lap-gemini-4-carbon-blender/">作者演示站</a> · <a href="https://github.com/ololo-dev/apex-lap-gemini-4-carbon-blender">源码</a></sub><br>
<sub>感谢作者 @ololo-dev 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/myvi-vice-kl"><img src="screenshots/186.jpg" width="100%" alt="Myvi Vice: KL Midnight"></a><br>
<b><a href="https://fable52.games/play/myvi-vice-kl">Myvi Vice: KL Midnight</a></b><br>
<sub>类别：竞速 · 技术：three.js · 语言：JavaScript · 游玩量：2</sub><br>
<sub>驾 Perodua Myvi 在午夜吉隆坡漂移，冲上台架翻滚穿过悬浮圆环，赶在时钟耗尽前送出 roti 面包。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/myvi-vice-kl">在线试玩</a> · <a href="https://myvi-vice-kl.vercel.app/">作者演示站</a> · <a href="https://github.com/dylanler/myvi-vice-kl">源码</a></sub><br>
<sub>感谢作者 @dylanler 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/pintsize-gp"><img src="screenshots/204.jpg" width="100%" alt="Pintsize GP"></a><br>
<b><a href="https://fable52.games/play/pintsize-gp">Pintsize GP</a></b><br>
<sub>类别：竞速 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>与三名对手在厨房桌面或浴缸里竞速三圈，闪躲果酱、驾快艇在浮标间穿行。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/pintsize-gp">在线试玩</a> · <a href="https://code.benco.io/pintsize-gp/">作者演示站</a> · <a href="https://github.com/benc-uk/pintsize-gp">源码</a></sub><br>
<sub>感谢作者 @benc-uk 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/slipstream-96"><img src="screenshots/206.jpg" width="100%" alt="Slipstream 96"></a><br>
<b><a href="https://fable52.games/play/slipstream-96">Slipstream 96</a></b><br>
<sub>类别：竞速 · 技术：原生 JS · 语言：JavaScript · 游玩量：2</sub><br>
<sub>在一条 4.43 公里赛道上从第九位起步，两圈之内超越八名对手，再刷出最快单圈；Godot 4.8 赛车模拟。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/slipstream-96">在线试玩</a> · <a href="https://rwrife.github.io/racing-game/">作者演示站</a> · <a href="https://github.com/rwrife/racing-game">源码</a></sub><br>
<sub>感谢作者 @rwrife 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/neon-rush"><img src="screenshots/212.jpg" width="100%" alt="NEON RUSH — Nova City Circuit"></a><br>
<b><a href="https://fable52.games/play/neon-rush">NEON RUSH — Nova City Circuit</a></b><br>
<sub>类别：竞速 · 技术：原生 JS · 语言：JavaScript · 游玩量：1</sub><br>
<sub>在霓虹滨水赛道竞速三圈计时，踩上加速板，把加速槽用在最快单圈上。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/neon-rush">在线试玩</a> · <a href="https://techkwon.github.io/gpt63-oneshot-bench/results/racing/">作者演示站</a> · <a href="https://github.com/techkwon/gpt63-oneshot-bench">源码</a></sub><br>
<sub>感谢作者 @techkwon 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/midnight-shift"><img src="screenshots/217.jpg" width="100%" alt="Midnight Shift"></a><br>
<b><a href="https://fable52.games/play/midnight-shift">Midnight Shift</a></b><br>
<sub>类别：竞速 · 技术：three.js · 语言：JavaScript · 游玩量：2</sub><br>
<sub>驾改装日本街车穿行雨夜霓虹东京，连续漂移攒出连击，三条赛道任选。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/midnight-shift">在线试玩</a> · <a href="https://zhenzhenliu-propel.github.io/midnight-shift/">作者演示站</a> · <a href="https://github.com/zhenzhenliu-propel/midnight-shift">源码</a></sub><br>
<sub>感谢作者 @zhenzhenliu-propel 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/chrono-stage"><img src="screenshots/224.jpg" width="100%" alt="CHRONO STAGE"></a><br>
<b><a href="https://fable52.games/play/chrono-stage">CHRONO STAGE</a></b><br>
<sub>类别：竞速 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>六段点对点拉力赛，含离合弹射起步、调校表与五轮 WRC 锦标赛，对阵七支 AI 车队。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/chrono-stage">在线试玩</a> · <a href="https://jerryliu369.github.io/43gg/?app=chrono-stage">作者演示站</a> · <a href="https://github.com/JerryLiu369/43gg">源码</a></sub><br>
<sub>感谢作者 @JerryLiu369 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/riviera-rush"><img src="screenshots/244.jpg" width="100%" alt="Riviera Rush"></a><br>
<b><a href="https://fable52.games/play/riviera-rush">Riviera Rush</a></b><br>
<sub>类别：竞速 · 技术：原生 JS · 语言：JavaScript · 游玩量：2</sub><br>
<sub>从四辆赛车中选一辆，调校车漆与尾翼，在海岸环线、山地拉力与乡间冲刺三条赛道上击败七名对手。源码已开源，手机亦可游玩。</sub><br>
<sub><a href="https://fable52.games/play/riviera-rush">在线试玩</a> · <a href="https://riviera-rush.vercel.app/">作者演示站</a> · <a href="https://github.com/codemircan/My-GPT6.3-Astra-Demos">源码</a></sub><br>
<sub>感谢作者 @codemircan 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/neon-drive"><img src="screenshots/279.jpg" width="100%" alt="Neon Drive · 霓虹飞驰"></a><br>
<b><a href="https://fable52.games/play/neon-drive">Neon Drive · 霓虹飞驰</a></b><br>
<sub>类别：竞速 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：0</sub><br>
<sub>WindArt 十二款口袋街机卡带之一：夜间车道躲避驾驶，左右转向超过前方车辆。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/neon-drive">在线试玩</a> · <a href="https://tingfeng347.github.io/windart/?demo=arcade">作者演示站</a> · <a href="https://github.com/tingfeng347/windart">源码</a></sub><br>
<sub>感谢作者 @tingfeng347 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/neon-rush-100kb"><img src="screenshots/281.jpg" width="100%" alt="Neon Rush · 100 KB"></a><br>
<b><a href="https://fable52.games/play/neon-rush-100kb">Neon Rush · 100 KB</a></b><br>
<sub>类别：竞速 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：0</sub><br>
<sub>92,762 字节的土耳其语合成波赛车：油门自动踩下冲下霓虹公路，在倒计时内穿过三道闸门，贴身超车连击，按住空格释放氮气。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/neon-rush-100kb">在线试玩</a> · <a href="https://emiryz-162.github.io/kb-oyunlari/100kb/">作者演示站</a> · <a href="https://github.com/Emiryz-162/kb-oyunlari">源码</a></sub><br>
<sub>感谢作者 @Emiryz-162 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/palmline"><img src="screenshots/288.jpg" width="100%" alt="棕榈海湾 · Palmline"></a><br>
<b><a href="https://fable52.games/play/palmline">棕榈海湾 · Palmline</a></b><br>
<sub>类别：竞速 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：0</sub><br>
<sub>日落时分驾 Corsa GT 巡游索拉纳湾：赶时间跑城市赛程、送货赚酬，或停下车在沙滩上寻四枚金币徽章。手机亦可游玩，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/palmline">在线试玩</a> · <a href="https://tingfeng347.github.io/windart/?demo=palmline">作者演示站</a> · <a href="https://github.com/tingfeng347/windart">源码</a></sub><br>
<sub>感谢作者 @tingfeng347 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/cota-cero"><img src="screenshots/348.jpg" width="100%" alt="Cota Cero"></a><br>
<b><a href="https://fable52.games/play/cota-cero">Cota Cero</a></b><br>
<sub>类别：竞速 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>骑山地车下坡穿越瓦尔帕莱索真实街巷，从监狱山或欢乐山出发，压过速度与时钟；3D 自行车速降竞速。</sub><br>
<sub><a href="https://fable52.games/play/cota-cero">在线试玩</a> · <a href="https://ammosu.github.io/cota-cero/">作者演示站</a> · <a href="https://github.com/ammosu/cota-cero">源码</a></sub><br>
<sub>感谢作者 @ammosu 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/black-pass"><img src="screenshots/355.jpg" width="100%" alt="Black Pass"></a><br>
<b><a href="https://fable52.games/play/black-pass">Black Pass</a></b><br>
<sub>类别：竞速 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>在 2 公里湿滑火山山路上与时钟、最快纪录的幽灵车竞速，六档画质图层可自由切换；3D 越野计时赛。</sub><br>
<sub><a href="https://fable52.games/play/black-pass">在线试玩</a> · <a href="https://patexplaintech.github.io/offroad-game/">作者演示站</a> · <a href="https://github.com/patexplaintech/offroad-game">源码</a></sub><br>
<sub>感谢作者 @patexplaintech 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/strada-passo-sera-iyzn0n"><img src="screenshots/360.jpg" width="100%" alt="Strada Passo Sera"></a><br>
<b><a href="https://fable52.games/play/strada-passo-sera-iyzn0n">Strada Passo Sera</a></b><br>
<sub>类别：竞速 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>黄昏山路试驾：开三辆意大利跑车跑一条 24 公里高山公路，含幽灵计时赛、六车公路赛与拍照模式；开源免费即玩。</sub><br>
<sub><a href="https://fable52.games/play/strada-passo-sera-iyzn0n">在线试玩</a> · <a href="https://play.stradapassosera.com/">作者演示站</a> · <a href="https://github.com/Leonxlnx/Strada">源码</a></sub><br>
<sub>感谢作者 @Leonxlnx 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/wake-rush"><img src="screenshots/405.jpg" width="100%" alt="Wake Rush"></a><br>
<b><a href="https://fable52.games/play/wake-rush">Wake Rush</a></b><br>
<sub>类别：竞速 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>驾驶快艇与五名对手跑两圈，捡螺栓或尾随尾浪充能加速，还能从跳台桶滚腾空；水上竞速。</sub><br>
<sub><a href="https://fable52.games/play/wake-rush">在线试玩</a> · <a href="https://thetokendesk.github.io/3d-games/games/wake-rush.html">作者演示站</a> · <a href="https://github.com/thetokendesk/3d-games">源码</a></sub><br>
<sub>感谢作者 @thetokendesk 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/pelagic-riptide-racing"><img src="screenshots/415.jpg" width="100%" alt="PELAGIC: Riptide Racing"></a><br>
<b><a href="https://fable52.games/play/pelagic-riptide-racing">PELAGIC: Riptide Racing</a></b><br>
<sub>类别：竞速 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>扮演五种海洋生物之一驾驶水下卡丁车，漂移使用六种道具，含快速赛、锦标赛、计时赛与本地分屏；水下竞速。</sub><br>
<sub><a href="https://fable52.games/play/pelagic-riptide-racing">在线试玩</a> · <a href="https://pelagic-riptide-racing.vercel.app">作者演示站</a> · <a href="https://github.com/Alisina-ai/pelagic-riptide-racing">源码</a></sub><br>
<sub>感谢作者 @Alisina-ai 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/bumblebee-echo-garden"><img src="screenshots/419.jpg" width="100%" alt="Bumblebee — Echo Garden"></a><br>
<b><a href="https://fable52.games/play/bumblebee-echo-garden">Bumblebee — Echo Garden</a></b><br>
<sub>类别：竞速 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>化身大黄蜂在会记住每一圈的巨型花园里竞速，向日葵与野花随你的航线转向、盛开并打开近路；幽灵赛道竞速。</sub><br>
<sub><a href="https://fable52.games/play/bumblebee-echo-garden">在线试玩</a> · <a href="https://bumblebee-echo-garden.vercel.app/">作者演示站</a> · <a href="https://github.com/arjunreddy91100/bumblebee-echo-garden">源码</a></sub><br>
<sub>感谢作者 @arjunreddy91100 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/toon-prix"><img src="screenshots/420.jpg" width="100%" alt="Toon Prix"></a><br>
<b><a href="https://fable52.games/play/toon-prix">Toon Prix</a></b><br>
<sub>类别：竞速 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>漫画风 3D 大奖赛横跨五条赛道，八支车队、锦标赛积分、七个机位与即时回放；卡通赛车。</sub><br>
<sub><a href="https://fable52.games/play/toon-prix">在线试玩</a> · <a href="https://alexkli.github.io/toon-prix/">作者演示站</a> · <a href="https://github.com/alexkli/toon-prix">源码</a></sub><br>
<sub>感谢作者 @alexkli 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/kamote-express"><img src="screenshots/454.jpg" width="100%" alt="Kamote Express"></a><br>
<b><a href="https://fable52.games/play/kamote-express">Kamote Express</a></b><br>
<sub>类别：竞速 · 技术：three.js r160 · 语言：JavaScript</sub><br>
<sub>在菲律宾马尼拉 EDSA 大道骑摩托，从 Monumento 一路冲到 MOA，途经 19 个命名站点：可以在车流里穿行，也可以冒险钻进公交专用道、躲在公交车后避开执法者。赚比索解锁 8 款摩托、升级改装，还能买假牌照（被抓时消耗）和全套骑行护具（事故时消耗）；A/D 转向、S 刹车、Shift 冲刺、Space 跳跃、C 切换视角。three.js r160 驱动 3D，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/kamote-express">在线试玩</a> · <a href="https://gerardreyes.github.io/kamote-express/">作者演示站</a> · <a href="https://github.com/gerardreyes/kamote-express">源码</a></sub><br>
<sub>感谢作者 @gerardreyes 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/devils-corner-marilaque"><img src="screenshots/456.jpg" width="100%" alt="Devil's Corner: Marilaque"></a><br>
<b><a href="https://fable52.games/play/devils-corner-marilaque">Devil's Corner: Marilaque</a></b><br>
<sub>类别：竞速 · 技术：three.js r170 · 语言：JavaScript</sub><br>
<sub>在雾气弥漫的菲律宾 Marilaque 山路上骑摩托过弯：直道给油、入弯按住 Lean 把倾角指针压进绿色甜蜜区，太浅会冲出外线、太深轮胎打滑，沿途要躲吉普尼和货车。五个赛段、五辆倾角、胎宽和轴距各异的摩托，赚比索升级轮胎、悬挂、刹车、护具和更好的车；A/D 转向、W 油门、S 刹车、Space 压弯。three.js r170 驱动 3D，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/devils-corner-marilaque">在线试玩</a> · <a href="https://gerardreyes.github.io/devils-corner-marilaque/">作者演示站</a> · <a href="https://github.com/gerardreyes/devils-corner-marilaque">源码</a></sub><br>
<sub>感谢作者 @gerardreyes 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/sprint-car-game"><img src="screenshots/498.jpg" width="100%" alt="Red Hollow Speedway · Sprint Car Game"></a><br>
<b><a href="https://fable52.games/play/sprint-car-game">Red Hollow Speedway · Sprint Car Game</a></b><br>
<sub>类别：竞速 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>泥地带翼冲刺赛车游戏，为 Ultimate AI Game Hackathon 制作：驾驶 410 带翼 sprint car 在夜间椭圆赛道 Red Hollow Speedway 侧滑过弯，内侧泥地抓地、中间更滑、靠墙最松，收油让车尾甩出再用油门控制方向。Drive 模式可独自刷最佳圈，Heat race 让你从队尾出发与另外三辆车跑五圈；车库可旋转缩放并切换 63J、84Q、29H、5B 四套涂装，赛道提供看台、低弯道与头盔三种视角，设置含低高画质、音量与 0 到 100% 转向辅助。WASD 或方向键转向、油门与刹车，C 换视角、R 复位（没有挡位和倒挡，头顶墙时按 R）、Esc 暂停，T 撕掉脏护目镜、E 进拖车、P 放置推车，F2 调校面板、F8 跑 60 秒测试圈并出报告，手机平板有触屏按钮。TypeScript、three.js、Rapier 物理与 Vite 实现，运行时不调用任何外部服务，车辆、号码、赞助商与赛道均为虚构；五个 Claude Opus 5.6 智能体（领队、开发、美术、评审、验证）协作完成，作者 Samson1371，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/sprint-car-game">在线试玩</a> · <a href="https://samson1371.github.io/Sprint-Car-Game/">作者演示站</a> · <a href="https://github.com/Samson1371/Sprint-Car-Game">源码</a></sub><br>
<sub>感谢作者 @Samson1371 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/porto-lume"><img src="screenshots/506.jpg" width="100%" alt="Porto Lume"></a><br>
<b><a href="https://fable52.games/play/porto-lume">Porto Lume</a></b><br>
<sub>类别：竞速 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>frontiers-models 赛车模型对照基准中的 GPT-6.3 Astra MAX 版本：在黄昏黄金时刻的 3.00 公里地中海海岸赛道上与六位车手竞速，提供 Drive 与 Settings 入口，可选择 3 或 6 圈、简单普通困难三档难度、黄昏或夜晚、高或低画质。驾驶 Orsa GT 快背与更高顶的 Vela RS 两款车，六名车手共用 120 Hz 前轮转向自行车物理模拟；干净线路上速度会回充氮气，受控侧滑充能更快，转速表在换挡点变色，青色分段条显示剩余氮气，错过检查门或驶出路面允许范围会判该圈无效。WASD 驾驶，Shift 迷你氮气，C 切换座舱视角，Esc 暂停，支持标准手柄映射。仅面向桌面 Chrome/Edge 与 WebGL2 硬件加速，单玩家、编译后无需联网；运行时唯一外部库为 three.js 0.180，源码以可检视快照存于同一 monorepo 的 benchmarks/racing/runs/gpt-6.3-astra-max-v4/source，作者 bielxdh3，仓库 bielxdh3/frontiers-models 同时收录相同提示词下 Opus 5.6、Fable 5.2 与 Gemini 4 Neon 的对照版本。</sub><br>
<sub><a href="https://fable52.games/play/porto-lume">在线试玩</a> · <a href="https://racing-gpt-6.3-astra-max.biel.dev.br/">作者演示站</a> · <a href="https://github.com/bielxdh3/frontiers-models">源码</a></sub><br>
<sub>感谢作者 @bielxdh3 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/costa-dorada-gp"><img src="screenshots/507.jpg" width="100%" alt="Costa Dorada GP"></a><br>
<b><a href="https://fable52.games/play/costa-dorada-gp">Costa Dorada GP</a></b><br>
<sub>类别：竞速 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>frontiers-models 赛车模型对照基准中的 Gemini 4 Neon（V3.5）版本：驾驶六车阵容驰骋 3.28 公里地中海滨海赛道，可在黄昏黄金时刻或月夜夜景中比赛，支持追尾与座舱视角切换；标题画面提供 Race Setup（圈数、难度、光照、视角）、Garage & Liveries 车库涂装与 Quick Race 快速开始。WASD 或方向键驾驶，Shift 使用氮气，C 切换追尾与座舱视角，Esc 暂停。工程为 Vite 加 TypeScript，使用 three.js 0.174 与 n8ao 环境光遮蔽后处理，桌面浏览器 WebGL2 运行；基准仓库公开精确提示词、项目快照与可验证来源，源码存于 bielxdh3/frontiers-models 的 benchmarks/racing/runs/gemini-4-neon-v3.5/source，同一仓库还提供相同提示词下 Opus 5.6、Fable 5.2 与 GPT-6.3 Astra 的对照版本，作者 bielxdh3。</sub><br>
<sub><a href="https://fable52.games/play/costa-dorada-gp">在线试玩</a> · <a href="https://racing-gemini-4-neon.biel.dev.br/">作者演示站</a> · <a href="https://github.com/bielxdh3/frontiers-models">源码</a></sub><br>
<sub>感谢作者 @bielxdh3 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/fourteen-degrees"><img src="screenshots/508.jpg" width="100%" alt="Fourteen Degrees"></a><br>
<b><a href="https://fable52.games/play/fourteen-degrees">Fourteen Degrees</a></b><br>
<sub>类别：竞速 · 技术：three.js r170 · 语言：JavaScript</sub><br>
<sub>原创浏览器 3D 街头赛车：在低悬海面上方 14 度的阳光下，与五名对手在湿滑环岛公路跑三圈；没有下载的模型或贴图，赛车、海岛、路面、天空与声音全部在页面加载时由代码生成。Space 手刹漂移并补充氮气、Shift 释放氮气，C、R、M 切换视角、复位车辆与声音，Esc 暂停并进入渲染实验室，按 1 到等号键逐项开关十二种图形技术：程序噪声、法线贴图、粗糙度遮罩（干路 0.85、潮湿 0.2、积水接近 0）、SSAO、低角度软阴影、精细车体、清漆、按粗糙度模糊的平面反射、体积高度雾与光束、逐物体运动模糊、自发光泛光与 ACES 电影级色调映射；水花读取与路面着色器共用同一张湿度图，看得见积水的地方才会溅水。支持手柄与触屏，菜单有 Low、Medium 画质。Built with Three.js r170 and Claude Opus 5.6，代码按 main、game、track、world、car、pipeline、materials、noise、fx、audio 分模块，作者 u7ana，源码在 GitHub，该渲染方法另打包为可复用技能 photoreal-build。</sub><br>
<sub><a href="https://fable52.games/play/fourteen-degrees">在线试玩</a> · <a href="https://fourteen-degrees.vercel.app">作者演示站</a> · <a href="https://github.com/u7ana/fourteen-degrees">源码</a></sub><br>
<sub>感谢作者 @u7ana 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/little-red-car"><img src="screenshots/509.jpg" width="100%" alt="Little Red Car"></a><br>
<b><a href="https://fable52.games/play/little-red-car">Little Red Car</a></b><br>
<sub>类别：竞速 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>发条玩具车竞速小品：驾驶一辆小红车在玩具房地板赛道上与三辆对手车比赛，过弯侧滑会给发条上劲、松开即获得加速。完赛后生成一个带成绩的分享链接，打开链接的朋友就能让自己的车与你的记录同场竞速；成绩只存在链接里、没有服务器校验，可手工修改。WASD 或方向键转向，侧滑过弯蓄力、松开冲刺，手机端有触屏按钮。整个游戏最初只有一句口述，作者让 Windfall 调用 Claude Opus 5.6（经 Claude Code）边做边在 Blender 里建出小红车，约 12 分钟做出第一版，随后建好玩具房、让测试车手跑完三圈并修复问题，第二次请求加入手机游玩与成绩分享链接，全程略超一小时；除网页、首个待破纪录、分享图与署名外没有人工写代码，source/make_car.py 与 make_world.py 负责生成并烘焙小车和玩具房，由 build.ps1 打包。游戏、小车与玩具房均为 MIT，three.js 与 qrcode-generator 为 MIT，作者 linkoinsight，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/little-red-car">在线试玩</a> · <a href="https://linkoinsight.github.io/little-red-car/">作者演示站</a> · <a href="https://github.com/linkoinsight/little-red-car">源码</a></sub><br>
<sub>感谢作者 @linkoinsight 的开源分享</sub>
</td>
<td></td>
<td></td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="driving"></a>
## 驾驶（7）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/mothlight"><img src="screenshots/13.jpg" width="100%" alt="MOTHLIGHT // Vesper-9"></a><br>
<b><a href="https://fable52.games/play/mothlight">MOTHLIGHT // Vesper-9</a></b><br>
<sub>类别：驾驶 · 技术：three.js r170 · 语言：HTML · 体量：1144KB · 游玩量：594</sub><br>
<sub>在雨夜湿滑的赛博朋克城市街头竞速，穿越五个街区、闯过 12 道光门。</sub><br>
<sub><a href="https://fable52.games/play/mothlight">在线试玩</a> · <a href="https://github.com/hahaliu1029/fable5.2demo">源码</a></sub><br>
<sub>感谢作者 @hahaliu1029 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/tuktuk"><img src="screenshots/19.jpg" width="100%" alt="TukTuk"></a><br>
<b><a href="https://fable52.games/play/tuktuk">TukTuk</a></b><br>
<sub>类别：驾驶 · 技术：three.js · 语言：JavaScript · 体量：40 KB · 游玩量：189</sub><br>
<sub>驾驶突突车穿行拥挤的街头，闪躲小巴、出租车和满载西瓜的货车。原作界面为阿拉伯语，本离线归档已整体汉化为中文；图形与音效均由代码实时生成，无外部素材依赖。</sub><br>
<sub><a href="games/19/">离线归档</a> · <a href="https://fable52.games/play/tuktuk">在线试玩</a> · <a href="https://basemazab.github.io/tuktuk/">作者演示站</a> · <a href="https://github.com/basemazab/tuktuk">源码</a></sub><br>
<sub>感谢作者 @basemazab 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/road-zipper"><img src="screenshots/376.jpg" width="100%" alt="Road Zipper"></a><br>
<b><a href="https://fable52.games/play/road-zipper">Road Zipper</a></b><br>
<sub>类别：驾驶 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>驾驶黄色道路隔离车驶过金门大桥，在车流中搬移 3517 块混凝土隔离墙；城市施工驾驶。</sub><br>
<sub><a href="https://fable52.games/play/road-zipper">在线试玩</a> · <a href="https://sfroadzipper.com">作者演示站</a> · <a href="https://github.com/snowmaker/road-zipper">源码</a></sub><br>
<sub>感谢作者 @snowmaker 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/grip-school"><img src="screenshots/382.jpg" width="100%" alt="Grip School"></a><br>
<b><a href="https://fable52.games/play/grip-school">Grip School</a></b><br>
<sub>类别：驾驶 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>学习驾驶 27 号缆车在 Powell–Hyde 坡道上挂住移动钢缆、按标线停车；旧金山缆车驾驶教学。</sub><br>
<sub><a href="https://fable52.games/play/grip-school">在线试玩</a> · <a href="https://cablecardriver.com">作者演示站</a> · <a href="https://github.com/snowmaker/grip-school">源码</a></sub><br>
<sub>感谢作者 @snowmaker 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/farestorm-oneshot-astra"><img src="screenshots/392.jpg" width="100%" alt="Farestorm · GPT-6.3 Astra build"></a><br>
<b><a href="https://fable52.games/play/farestorm-oneshot-astra">Farestorm · GPT-6.3 Astra build</a></b><br>
<sub>类别：驾驶 · 技术：Babylon.js · 语言：JavaScript</sub><br>
<sub>开着三辆暴风出租车穿越 Gale 港，赶限时订单、从跳台小巷腾空，还能回放本班次；海岸街机驾驶。</sub><br>
<sub><a href="https://fable52.games/play/farestorm-oneshot-astra">在线试玩</a> · <a href="https://jamestsetsekas.github.io/oneshot-arcade/play/gpt-6.3-astra-high/farestorm/">作者演示站</a> · <a href="https://github.com/JamesTsetsekas/oneshot-arcade">源码</a></sub><br>
<sub>感谢作者 @JamesTsetsekas 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/farestorm-oneshot-fable"><img src="screenshots/397.jpg" width="100%" alt="Farestorm · Claude Fable 5.2 build"></a><br>
<b><a href="https://fable52.games/play/farestorm-oneshot-fable">Farestorm · Claude Fable 5.2 build</a></b><br>
<sub>类别：驾驶 · 技术：Babylon.js · 语言：JavaScript</sub><br>
<sub>驾三辆暴风出租车穿越六区海滨城市，连赶限时订单、用顺风加速，挑战本地收入纪录；Fable 5.2 模型版驾驶。</sub><br>
<sub><a href="https://fable52.games/play/farestorm-oneshot-fable">在线试玩</a> · <a href="https://jamestsetsekas.github.io/oneshot-arcade/play/claude-fable-5.2-high/farestorm/">作者演示站</a> · <a href="https://github.com/JamesTsetsekas/oneshot-arcade">源码</a></sub><br>
<sub>感谢作者 @JamesTsetsekas 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/tea-hill-truck-remix"><img src="screenshots/432.jpg" width="100%" alt="Tea Hill Truck Remix · GPT-6.3 Astra remix"></a><br>
<b><a href="https://fable52.games/play/tea-hill-truck-remix">Tea Hill Truck Remix · GPT-6.3 Astra remix</a></b><br>
<sub>类别：驾驶 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>驾驶小货车把 16 箱没固定的茶叶运下雾气弥漫的山路，在碎石、桥梁与坡道间保持平衡，五个路段各盖一枚印章；3D 茶山货车驾驶，手机可玩。</sub><br>
<sub><a href="https://fable52.games/play/tea-hill-truck-remix">在线试玩</a> · <a href="https://emilyduet.github.io/game-remix/games/tea-truck/">作者演示站</a> · <a href="https://github.com/emilyduet/game-remix">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
<td></td>
<td></td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="sports"></a>
## 体育（17）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/pocket-soccer-3d"><img src="screenshots/18.jpg" width="100%" alt="Soccer 3D"></a><br>
<b><a href="https://fable52.games/play/pocket-soccer-3d">Soccer 3D</a></b><br>
<sub>类别：体育 · 技术：自绘 3D · 语言：HTML · 体量：1243KB · 游玩量：1.1k</sub><br>
<sub>七人制 3D 足球，配备裁判、越位、卡牌、点球与战术系统，全部装在一个 HTML 文件里。</sub><br>
<sub><a href="games/18/">离线归档</a> · <a href="https://fable52.games/play/pocket-soccer-3d">在线试玩</a> · <a href="https://shaunprice.github.io/soccer-3d/">作者演示站</a> · <a href="https://github.com/ShaunPrice/soccer-3d">源码</a></sub><br>
<sub>感谢作者 @ShaunPrice 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/shuttle-strike"><img src="screenshots/23.jpg" width="100%" alt="Shuttle Strike"></a><br>
<b><a href="https://fable52.games/play/shuttle-strike">Shuttle Strike</a></b><br>
<sub>类别：体育 · 技术：three.js + 手部追踪 · 语言：HTML · 体量：70KB · 游玩量：81</sub><br>
<sub>第一人称羽毛球：调用摄像头追踪手部，完成握拍、挥拍与扣杀；手势识别依赖在线 Mediapipe，离线仅保留 3D 场景骨架。</sub><br>
<sub><a href="games/23/">离线归档</a> · <a href="https://fable52.games/play/shuttle-strike">在线试玩</a> · <a href="https://fedifianto.github.io/shuttlestrike/">作者演示站</a> · <a href="https://github.com/fedifianto/shuttlestrike">源码</a></sub><br>
<sub>感谢作者 @fedifianto 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/hyper-ping-pong"><img src="screenshots/164.jpg" width="100%" alt="HYPER PI"></a><br>
<b><a href="https://fable52.games/play/hyper-ping-pong">HYPER PI</a></b><br>
<sub>类别：体育 · 技术：原生 JS · 语言：JavaScript · 游玩量：7</sub><br>
<sub>挥拍击打并旋出球路，AI 分 CLUB 到 HYPER 四个等级，五局三胜、先到十一分。浏览器免费即玩，无需下载，手机亦可游玩。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/hyper-ping-pong">在线试玩</a> · <a href="https://danjitosaka.github.io/hyper-ping-pong/">作者演示站</a> · <a href="https://github.com/danjitosaka/hyper-ping-pong">源码</a></sub><br>
<sub>感谢作者 @danjitosaka 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/chamonix-freeride"><img src="screenshots/165.jpg" width="100%" alt="Chamonix // Mont Blanc Freeride"></a><br>
<b><a href="https://fable52.games/play/chamonix-freeride">Chamonix // Mont Blanc Freeride</a></b><br>
<sub>类别：体育 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：3</sub><br>
<sub>滑雪滑进勃朗峰白河谷地：刻滑粉雪、飞出风唇，尽量别在板状雪崩脱落时还站在上面。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/chamonix-freeride">在线试玩</a> · <a href="https://techkwon.github.io/neon-webgl-rematch/runs/ski/neon/">作者演示站</a> · <a href="https://github.com/techkwon/neon-webgl-rematch">源码</a></sub><br>
<sub>感谢作者 @techkwon 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/snow-rush"><img src="screenshots/220.jpg" width="100%" alt="Snowline Rush · 飞跃雪线"></a><br>
<b><a href="https://fable52.games/play/snow-rush">Snowline Rush · 飞跃雪线</a></b><br>
<sub>类别：体育 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>按住压缩坡面、松键起跳摘星，俯冲落地，沿三条雪道追自己的影子下坡。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/snow-rush">在线试玩</a> · <a href="https://jerryliu369.github.io/43gg/?app=snow-rush">作者演示站</a> · <a href="https://github.com/JerryLiu369/43gg">源码</a></sub><br>
<sub>感谢作者 @JerryLiu369 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/alpine-rush-tco7eo"><img src="screenshots/234.jpg" width="100%" alt="Alpine Rush"></a><br>
<b><a href="https://fable52.games/play/alpine-rush-tco7eo">Alpine Rush</a></b><br>
<sub>类别：体育 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：11</sub><br>
<sub>刻滑冲下高山雪坡，铲倒对头滑雪者，连招连击触发无敌冲刺。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/alpine-rush-tco7eo">在线试玩</a> · <a href="https://alpine-rush-exr.pages.dev/">作者演示站</a> · <a href="https://github.com/JungleLiu-LHJ/alpine-rush">源码</a></sub><br>
<sub>感谢作者 @JungleLiu-LHJ 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/dustwake"><img src="screenshots/300.jpg" width="100%" alt="Dustwake · Freeride Descent"></a><br>
<b><a href="https://fable52.games/play/dustwake">Dustwake · Freeride Descent</a></b><br>
<sub>类别：体育 · 技术：three.js · 语言：JavaScript · 游玩量：0</sub><br>
<sub>骑山地车沿维斯珀台地三条雪道速降，衔接落差与技巧动作，在两轮赛段中击败九名对手。体育，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/dustwake">在线试玩</a> · <a href="https://ammosu.github.io/dustwake/">作者演示站</a> · <a href="https://github.com/ammosu/dustwake">源码</a></sub><br>
<sub>感谢作者 @ammosu 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/rimefall"><img src="screenshots/301.jpg" width="100%" alt="Rimefall"></a><br>
<b><a href="https://fable52.games/play/rimefall">Rimefall</a></b><br>
<sub>类别：体育 · 技术：three.js · 语言：JavaScript · 游玩量：0</sub><br>
<sub>降落在韦拉山北坡，三条自由滑线路任选其一，干净利落滑完全程赢取奖牌与新装备。体育，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/rimefall">在线试玩</a> · <a href="https://ammosu.github.io/rimefall/">作者演示站</a> · <a href="https://github.com/ammosu/rimefall">源码</a></sub><br>
<sub>感谢作者 @ammosu 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://buttonbarn.com/play/pebble-curl/"><img src="screenshots/316.jpg" width="100%" alt="Pebble Curl"></a><br>
<b><a href="https://buttonbarn.com/play/pebble-curl/">Pebble Curl</a></b><br>
<sub>类别：体育 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>冰壶物理小游戏：把红壶绕开冰块滑出弧线，擦冰增加滑行距离，一路击败六支企鹅队伍赢得冬季杯；手机端亦可游玩。</sub><br>
<sub><a href="https://buttonbarn.com/play/pebble-curl/">在线试玩</a></sub><br>
<sub>感谢作者 ButtonBarn 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/powder-line"><img src="screenshots/347.jpg" width="100%" alt="Powder Line"></a><br>
<b><a href="https://fable52.games/play/powder-line">Powder Line</a></b><br>
<sub>类别：体育 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>降落到程序化生成的山上，在深粉雪中单板滑雪刻滑，始终甩脱身后追来的雪崩线；3D 滑雪速降。</sub><br>
<sub><a href="https://fable52.games/play/powder-line">在线试玩</a> · <a href="https://powder-line-six.vercel.app/">作者演示站</a> · <a href="https://github.com/SignalShinobi/powder-line">源码</a></sub><br>
<sub>感谢作者 @SignalShinobi 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/skoki-narciarskie-3d-zakopane"><img src="screenshots/372.jpg" width="100%" alt="Skoki narciarskie 3D · Zakopane"></a><br>
<b><a href="https://fable52.games/play/skoki-narciarskie-3d-zakopane">Skoki narciarskie 3D · Zakopane</a></b><br>
<sub>类别：体育 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>在波兰维奇卡 K125 跳台把握起跳时机与泰勒马克落地，空中随风向、旗门与天气变化保持平衡；跳台滑雪。</sub><br>
<sub><a href="https://fable52.games/play/skoki-narciarskie-3d-zakopane">在线试玩</a> · <a href="https://bkotrys.github.io/advent-of-slop-17-sport-simulation/">作者演示站</a> · <a href="https://github.com/bkotrys/advent-of-slop-17-sport-simulation">源码</a></sub><br>
<sub>感谢作者 @bkotrys 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/northern-run"><img src="screenshots/410.jpg" width="100%" alt="Northern Run"></a><br>
<b><a href="https://fable52.games/play/northern-run">Northern Run</a></b><br>
<sub>类别：体育 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>驾六只哈士奇拉的雪橇，沿 548 米极光小径穿过云杉、苔原与湖冰抵达温暖木屋，与计时赛跑；冰雪运动。</sub><br>
<sub><a href="https://fable52.games/play/northern-run">在线试玩</a> · <a href="https://starknightt.github.io/northern-run/">作者演示站</a> · <a href="https://github.com/StarKnightt/northern-run">源码</a></sub><br>
<sub>感谢作者 @StarKnightt 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/mahjong-bowling-remix"><img src="screenshots/425.jpg" width="100%" alt="Mahjong Bowling Remix · GPT-6.3 Astra remix"></a><br>
<b><a href="https://fable52.games/play/mahjong-bowling-remix">Mahjong Bowling Remix · GPT-6.3 Astra remix</a></b><br>
<sub>类别：体育 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>五局里向十张麻将牌投出保龄球，用弧线球凑出对子与顺子，每达成目标牌型收集一枚梅花印章；麻将牌型与保龄球物理结合的 3D 小游戏。</sub><br>
<sub><a href="https://fable52.games/play/mahjong-bowling-remix">在线试玩</a> · <a href="https://emilyduet.github.io/game-remix/games/mahjong-bowling/">作者演示站</a> · <a href="https://github.com/emilyduet/game-remix">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/rooftop-mini-golf-remix"><img src="screenshots/433.jpg" width="100%" alt="Rooftop Mini Golf Remix · GPT-6.3 Astra remix"></a><br>
<b><a href="https://fable52.games/play/rooftop-mini-golf-remix">Rooftop Mini Golf Remix · GPT-6.3 Astra remix</a></b><br>
<sub>类别：体育 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>在台湾公寓屋顶的六个迷你高尔夫球洞推杆，从花槽到水塔滑梯一路打到屋顶；按标准杆数收集脚印，3D 屋顶高尔夫，手机可玩。</sub><br>
<sub><a href="https://fable52.games/play/rooftop-mini-golf-remix">在线试玩</a> · <a href="https://emilyduet.github.io/game-remix/games/rooftop-golf/">作者演示站</a> · <a href="https://github.com/emilyduet/game-remix">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/arcade-hoops-remix"><img src="screenshots/435.jpg" width="100%" alt="Arcade Hoops Remix · GPT-6.3 Astra remix"></a><br>
<b><a href="https://fable52.games/play/arcade-hoops-remix">Arcade Hoops Remix · GPT-6.3 Astra remix</a></b><br>
<sub>类别：体育 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>在雨夜街机厅的投篮机前挑战 45 秒，累积连击倍率；最后 15 秒雷声会移动篮筐，稳住节奏多投多中。3D 街头投篮小品，手机可玩。</sub><br>
<sub><a href="https://fable52.games/play/arcade-hoops-remix">在线试玩</a> · <a href="https://emilyduet.github.io/game-remix/games/hoops/">作者演示站</a> · <a href="https://github.com/emilyduet/game-remix">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/opus-5-6-football"><img src="screenshots/464.jpg" width="100%" alt="Opus 5.6 Football"></a><br>
<b><a href="https://fable52.games/play/opus-5-6-football">Opus 5.6 Football</a></b><br>
<sub>类别：体育 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>十一人制足球游戏，你只操控一名球员，其余十人由电脑跑位：传球、射门、铲抢、跑位配合都要自己把握，半场时长可选 2、4、6、10 分钟而比赛时钟仍走到 90 分钟，难度分业余、半职业和职业。射门按住 K 约 0.3 秒松开，按久了球又快又高，按住上下可瞄准角球；你的任意球、角球和界外球会等你主罚，约 12 秒后由电脑处理。three.js 3D、MIT 许可，仅支持桌面键盘，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/opus-5-6-football">在线试玩</a> · <a href="https://az9713.github.io/opus-5.6-football-game/">作者演示站</a> · <a href="https://github.com/az9713/opus-5.6-football-game">源码</a></sub><br>
<sub>感谢作者 @az9713 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/touchline-27"><img src="screenshots/467.jpg" width="100%" alt="Touchline 27"></a><br>
<b><a href="https://fable52.games/play/touchline-27">Touchline 27</a></b><br>
<sub>类别：体育 · 技术：原生 WebGL · 语言：JavaScript</sub><br>
<sub>高投入度的 3D 足球模拟：从开球哨到终场踢满整场，可选择阵型、难度和天气，引擎会计算越位线并在直塞前过滤越位球员，两队均为虚构俱乐部和赞助商。WASD 或方向键移动、Shift 冲刺、J/Z 传球、K/X 蓄力射门、L/C 直塞、I/V 传中、Q+K 搓射、K/X 铲抢、I/V 滑铲，另有战术跑位、视角切换与画质切换。原生 WebGL2 自研、60Hz 模拟，无触屏，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/touchline-27">在线试玩</a> · <a href="https://promptbubble.github.io/touchline-27/final/">作者演示站</a> · <a href="https://github.com/promptbubble/touchline-27">源码</a></sub><br>
<sub>感谢作者 @promptbubble 的开源分享</sub>
</td>
<td></td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="platform"></a>
## 平台（15）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/warm-toy-room-v25"><img src="screenshots/41.jpg" width="100%" alt="暖光玩具房 · V25"></a><br>
<b><a href="https://fable52.games/play/warm-toy-room-v25">暖光玩具房 · V25</a></b><br>
<sub>类别：平台 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：59</sub><br>
<sub>合作向平台跳跃 demo：在暖光玩具房里奔跑、跳跃、搬运玩具，集齐五颗星星。</sub><br>
<sub><a href="https://fable52.games/play/warm-toy-room-v25">在线试玩</a> · <a href="https://v25.dafeiyugame.site/">作者演示站</a></sub><br>
<sub>感谢作者 dafeiyugame.site 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/lisenok-game"><img src="screenshots/83.jpg" width="100%" alt="Лисёнок и огненный жёлудь"></a><br>
<b><a href="https://fable52.games/play/lisenok-game">Лисёнок и огненный жёлудь</a></b><br>
<sub>类别：平台 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：8</sub><br>
<sub>单文件 Canvas 平台跳跃：小狐狸与一颗火橡果的冒险；整份作品 1,465 行 HTML，图形与音效全部由代码实时生成。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/lisenok-game">在线试玩</a> · <a href="https://sashatchersunov6-rgb.github.io/lisenok-game/">作者演示站</a> · <a href="https://github.com/sashatchersunov6-rgb/lisenok-game">源码</a></sub><br>
<sub>感谢作者 @sashatchersunov6-rgb 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/beatbound"><img src="screenshots/127.jpg" width="100%" alt="Beatbound"></a><br>
<b><a href="https://fable52.games/play/beatbound">Beatbound</a></b><br>
<sub>类别：平台 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：8</sub><br>
<sub>一键节奏平台跳跃：三关速度 140–160 BPM，点按跳跃、空中点触发光圆环，长按滑翔翼与飞镖滑行。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/beatbound">在线试玩</a> · <a href="https://modelbehavioryt.github.io/claude-vs-chatgpt-dash-game/claude/">作者演示站</a> · <a href="https://github.com/ModelBehaviorYT/claude-vs-chatgpt-dash-game">源码</a></sub><br>
<sub>感谢作者 @ModelBehaviorYT 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/rolling-rob"><img src="screenshots/139.jpg" width="100%" alt="Rolling Rob 3D"></a><br>
<b><a href="https://fable52.games/play/rolling-rob">Rolling Rob 3D</a></b><br>
<sub>类别：平台 · 技术：three.js · 语言：JavaScript · 游玩量：12</sub><br>
<sub>戴头盔的圆球滚下十座山：冲坡起跳，躲开史莱姆、地雷与 UFO 光束，抵达终点线。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/rolling-rob">在线试玩</a> · <a href="https://advies-ruit.github.io/rolling-rob-fable/high/">作者演示站</a> · <a href="https://github.com/advies-ruit/rolling-rob-fable">源码</a></sub><br>
<sub>感谢作者 @advies-ruit 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/feline-havoc"><img src="screenshots/157.jpg" width="100%" alt="Feline Havoc"></a><br>
<b><a href="https://fable52.games/play/feline-havoc">Feline Havoc</a></b><br>
<sub>类别：平台 · 技术：three.js · 语言：JavaScript · 游玩量：11</sub><br>
<sub>扮演猫咪 Sisi 攀上圣诞树，沿枝爪攀上去，拍落装饰球攒出连击，赶在人类回家之前摘到顶上的星星。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/feline-havoc">在线试玩</a> · <a href="https://ogrodmichal.github.io/advent-of-slop-09-feline-havoc/">作者演示站</a> · <a href="https://github.com/OgrodMichal/advent-of-slop-09-feline-havoc">源码</a></sub><br>
<sub>感谢作者 @OgrodMichal 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/your-mug"><img src="screenshots/170.jpg" width="100%" alt="Your Mug Is Now a Game"></a><br>
<b><a href="https://fable52.games/play/your-mug">Your Mug Is Now a Game</a></b><br>
<sub>类别：平台 · 技术：原生 JS · 语言：JavaScript · 游玩量：1</sub><br>
<sub>一只咖啡杯跑着会在跳跃中途重绘画风的平台游戏：圆珠笔、代尔夫特蓝陶、漫画半调、刺绣毛毡。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/your-mug">在线试玩</a> · <a href="https://artem-kaseka.github.io/nbt-style-swap/">作者演示站</a> · <a href="https://github.com/artem-kaseka/nbt-style-swap">源码</a></sub><br>
<sub>感谢作者 @artem-kaseka 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/pips-great-escape-6ere2x"><img src="screenshots/190.jpg" width="100%" alt="Pip’s Great Escape"></a><br>
<b><a href="https://fable52.games/play/pips-great-escape-6ere2x">Pip’s Great Escape</a></b><br>
<sub>类别：平台 · 技术：原生 JS · 语言：JavaScript · 游玩量：1</sub><br>
<sub>穿过浮空岛、搭乘移动平台，把日、月、星三件遗物带过门去。浏览器免费即玩，无需下载，手机亦可游玩。</sub><br>
<sub><a href="https://fable52.games/play/pips-great-escape-6ere2x">在线试玩</a> · <a href="https://www.playskillslab.com/games/pips-great-escape/">作者演示站</a></sub><br>
<sub>感谢作者 Play Skills Lab 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/bellweather"><img src="screenshots/232.jpg" width="100%" alt="Bellweather: Bramble \u0026 the Skyfish"></a><br>
<b><a href="https://fable52.games/play/bellweather">Bellweather: Bramble \u0026 the Skyfish</a></b><br>
<sub>类别：平台 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>引导条纹猫穿过五条港口小径，捕捉三十条天空鱼，敲响四口风铃，找回七件遗失信物。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/bellweather">在线试玩</a> · <a href="https://ryanbow230.com/bellweather/play/">作者演示站</a> · <a href="https://github.com/RyanBowie/bellweather">源码</a></sub><br>
<sub>感谢作者 @RyanBowie 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/cloud-chaser"><img src="screenshots/275.jpg" width="100%" alt="Cloud Chaser · 追云者"></a><br>
<b><a href="https://fable52.games/play/cloud-chaser">Cloud Chaser · 追云者</a></b><br>
<sub>类别：平台 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：0</sub><br>
<sub>WindArt 十二款口袋街机卡带之一：爬云跳跃，左右转向落到云朵上，一直往上攀。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/cloud-chaser">在线试玩</a> · <a href="https://tingfeng347.github.io/windart/?demo=arcade">作者演示站</a> · <a href="https://github.com/tingfeng347/windart">源码</a></sub><br>
<sub>感谢作者 @tingfeng347 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/mossbound"><img src="screenshots/283.jpg" width="100%" alt="Mossbound · 苔原奇旅"></a><br>
<b><a href="https://fable52.games/play/mossbound">Mossbound · 苔原奇旅</a></b><br>
<sub>类别：平台 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：0</sub><br>
<sub>WindArt 十二款口袋街机卡带之一：二段跳平台游戏，左右移动、A 连跳两次或踩踏敌人，按住 B 奔跑。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/mossbound">在线试玩</a> · <a href="https://tingfeng347.github.io/windart/?demo=arcade">作者演示站</a> · <a href="https://github.com/tingfeng347/windart">源码</a></sub><br>
<sub>感谢作者 @tingfeng347 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/slashforward"><img src="screenshots/346.jpg" width="100%" alt="Slashforward: Chapter 1 · The Birthday Blade"></a><br>
<b><a href="https://fable52.games/play/slashforward">Slashforward: Chapter 1 · The Birthday Blade</a></b><br>
<sub>类别：平台 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>纸剧场动作平台器：挥动玩具剑劈砍，在每个房间的现在与未来之间切换，一路追击对手；黑客松作品。</sub><br>
<sub><a href="https://fable52.games/play/slashforward">在线试玩</a> · <a href="https://thefilmshooter.github.io/slashforward/">作者演示站</a> · <a href="https://github.com/TheFilmShooter/slashforward">源码</a></sub><br>
<sub>感谢作者 @TheFilmShooter 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/rattlejaw"><img src="screenshots/446.jpg" width="100%" alt="RATTLEJAW"></a><br>
<b><a href="https://fable52.games/play/rattlejaw">RATTLEJAW</a></b><br>
<sub>类别：平台 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>扮演骷髅脸小恐龙，在断电的霓虹都市里奔跑、二段跳与滑翔，重新点亮电网，越过屋顶赶回家；3D 霓虹平台跳跃。</sub><br>
<sub><a href="https://fable52.games/play/rattlejaw">在线试玩</a> · <a href="https://sn3hhaa.github.io/rattlejaw/">作者演示站</a> · <a href="https://github.com/sn3hhaa/rattlejaw">源码</a></sub><br>
<sub>感谢作者 @sn3hhaa 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/beat-me"><img src="screenshots/474.jpg" width="100%" alt="Beat Me"></a><br>
<b><a href="https://fable52.games/play/beat-me">Beat Me</a></b><br>
<sub>类别：平台 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>作者让 Claude 研究自己的打法后做出来的三个坑人平台跳跃关卡：第一关「它还不了解我」、第二关「现在它了解我了」、第三关「它读过关于我的两份日志」，每关限时十分钟，难度随 AI 对玩家习惯的了解逐步提升。方向键奔跑、Space 跳跃、R 重开、M 静音，需要键盘。Canvas 2D 实现，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/beat-me">在线试玩</a> · <a href="https://yashpatel-py.github.io/beat-me/">作者演示站</a> · <a href="https://github.com/yashpatel-py/beat-me">源码</a></sub><br>
<sub>感谢作者 @yashpatel-py 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/fox-islands"><img src="screenshots/511.jpg" width="100%" alt="Fox Islands"></a><br>
<b><a href="https://fable52.games/play/fox-islands">Fox Islands</a></b><br>
<sub>类别：平台 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>紧凑的低多边形 3D 平台跳跃小品，基于 three.js 与 low-poly platformer starter kit，无需构建或安装：跨过一列浮岛，找齐沿途隐藏的三颗星，最后跳进传送门过关。WASD 或方向键移动，Space 跳跃、空中再按一次可二段跳，拖动鼠标环顾视角，Esc 暂停，支持触屏与手柄。关卡数据以米为单位写在 js/level.js 的模型与坐标里，js/game.js 顶部 tuning 集中存放速度与跳跃高度，models 目录放 GLB 模型，vendor 目录放 three.js（MIT）；本地运行需起静态服务器（python -m http.server），因为浏览器会阻止 file:// 加载模型。仓库描述为 demo platformer game claude opus 5.6，作者 siubie 用 Claude Opus 5.6 制作，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/fox-islands">在线试玩</a> · <a href="https://siubie.github.io/platformer-demo/">作者演示站</a> · <a href="https://github.com/siubie/platformer-demo">源码</a></sub><br>
<sub>感谢作者 @siubie 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/cat-and-cucumbers"><img src="screenshots/512.jpg" width="100%" alt="Cat and cucumbers"></a><br>
<b><a href="https://fable52.games/play/cat-and-cucumbers">Cat and cucumbers</a></b><br>
<sub>类别：平台 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>由一张 Windows 画图涂鸦和几句口述变成的手绘风 2D 平台游戏：带着怕黄瓜的橘猫穿过小鱼、纸箱与坏脾气的黄瓜，共六关，最后一关场景很大。第一关完全照搬原始涂鸦——橘猫、三块木板、三根愤怒黄瓜、四条鱼和画着爱心的纸箱；之后由助手发挥：受惊的猫跳得更高，黄瓜会像雨一样落下、滚动，并趁你移开视线时逼近，最后一关还有一根巨型黄瓜。电脑或触屏移动跳跃，手机竖屏版镜头更近、拇指按键更大。source/rules.js 保存关卡与规则、draw.js 负责绘制与音效、show.js 负责其余部分，build.py 打包成单文件，solve.js 与 solve.py 是能通关全部六关的机器人玩家；游戏与涂鸦采用 MIT，字体 Gochi Hand 为 OFL。作者 linkoinsight 让 Windfall 经 Claude Code 调用 Claude Opus 5.6 完成，本人没有写代码，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/cat-and-cucumbers">在线试玩</a> · <a href="https://linkoinsight.github.io/cat/">作者演示站</a> · <a href="https://github.com/linkoinsight/cat">源码</a></sub><br>
<sub>感谢作者 @linkoinsight 的开源分享</sub>
</td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="runner"></a>
## 跑酷（14）

<table>
<tr>
<td width="33%" valign="top">
<b><a href="https://github.com/Ilias-AK/NewGameFromFable5.2">NEON RUNNER</a></b><br>
<sub>类别：跑酷 · 技术：Canvas 2D · 语言：HTML</sub><br>
<sub>Canvas 2D 跑酷小品，无构建、单文件 HTML；暂未提供在线演示，仅见源码仓库。</sub><br>
<sub><a href="https://github.com/Ilias-AK/NewGameFromFable5.2">源码</a></sub><br>
<sub>感谢作者 @Ilias-AK 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/duskline-vxn7rh"><img src="screenshots/28.jpg" width="100%" alt="Duskline"></a><br>
<b><a href="https://fable52.games/play/duskline-vxn7rh">Duskline</a></b><br>
<sub>类别：跑酷 · 技术：原生 WebGL · 语言：HTML · 体量：91 KB · 游玩量：85</sub><br>
<sub>3D 无尽跑酷：黄昏时分，维修机器人沿高架地铁线躲避清扫无人机的追击。纯内联单文件，已离线归档。</sub><br>
<sub><a href="games/28/">离线归档</a> · <a href="https://fable52.games/play/duskline-vxn7rh">在线试玩</a></sub><br>
<sub>感谢作者 Raúl Berná 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/raptor-race"><img src="screenshots/78.jpg" width="100%" alt="Raptor Race"></a><br>
<b><a href="https://fable52.games/play/raptor-race">Raptor Race</a></b><br>
<sub>类别：跑酷 · 技术：three.js · 语言：JavaScript · 游玩量：9</sub><br>
<sub>手机竖屏跑酷：沿恐龙小径追赶一颗滚落的蛋，躲开车道上的障碍，一路跑到孵化终点。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/raptor-race">在线试玩</a> · <a href="https://drew879.github.io/raptor-race-fable/">作者演示站</a> · <a href="https://github.com/drew879/raptor-race-fable">源码</a></sub><br>
<sub>感谢作者 @drew879 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/maple-run"><img src="screenshots/79.jpg" width="100%" alt="MAPLE RUN"></a><br>
<b><a href="https://fable52.games/play/maple-run">MAPLE RUN</a></b><br>
<sub>类别：跑酷 · 技术：原生 JS · 语言：JavaScript · 游玩量：8</sub><br>
<sub>三轨无尽跑酷：在枫叶季的乡间铁路上跳跃越过路障、俯身钻过横杆，一路收集金色落叶。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/maple-run">在线试玩</a> · <a href="https://maple-run-fable.vercel.app">作者演示站</a> · <a href="https://github.com/nanha0130/maple-run-fable">源码</a></sub><br>
<sub>感谢作者 @nanha0130 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/night-dash"><img src="screenshots/216.jpg" width="100%" alt="Night Dash"></a><br>
<b><a href="https://fable52.games/play/night-dash">Night Dash</a></b><br>
<sub>类别：跑酷 · 技术：原生 JS · 语言：JavaScript · 游玩量：1</sub><br>
<sub>在雨夜霓虹滨水地带冲刺 400 米，闯过五扇黄色闸门，把最佳成绩留给朋友挑战。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/night-dash">在线试玩</a> · <a href="https://akcodez.github.io/night-dash/">作者演示站</a> · <a href="https://github.com/AKCodez/night-dash">源码</a></sub><br>
<sub>感谢作者 @AKCodez 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/polar-post"><img src="screenshots/278.jpg" width="100%" alt="Polar Post · 极地邮差"></a><br>
<b><a href="https://fable52.games/play/polar-post">Polar Post · 极地邮差</a></b><br>
<sub>类别：跑酷 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：0</sub><br>
<sub>WindArt 十二款口袋街机卡带之一：冰面滑行送货，方向键在冰面上滑向信件。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/polar-post">在线试玩</a> · <a href="https://tingfeng347.github.io/windart/?demo=arcade">作者演示站</a> · <a href="https://github.com/tingfeng347/windart">源码</a></sub><br>
<sub>感谢作者 @tingfeng347 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/sunset-skip"><img src="screenshots/280.jpg" width="100%" alt="Sunset Skip · 落日冲浪"></a><br>
<b><a href="https://fable52.games/play/sunset-skip">Sunset Skip · 落日冲浪</a></b><br>
<sub>类别：跑酷 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：0</sub><br>
<sub>WindArt 十二款口袋街机卡带之一：冲浪跑酷，按 A 跳过浮标，沿途收集金币。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/sunset-skip">在线试玩</a> · <a href="https://tingfeng347.github.io/windart/?demo=arcade">作者演示站</a> · <a href="https://github.com/tingfeng347/windart">源码</a></sub><br>
<sub>感谢作者 @tingfeng347 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/lowtrace"><img src="screenshots/320.jpg" width="100%" alt="Lowtrace"></a><br>
<b><a href="https://fable52.games/play/lowtrace">Lowtrace</a></b><br>
<sub>类别：跑酷 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>翼装飞行速降维卢内山 7.3 公里，贴近山脊与八处地形贴地飞行攒分，最终降落在干草田；免费即玩。</sub><br>
<sub><a href="https://fable52.games/play/lowtrace">在线试玩</a> · <a href="https://ammosu.github.io/lowtrace/">作者演示站</a> · <a href="https://github.com/ammosu/lowtrace">源码</a></sub><br>
<sub>感谢作者 @ammosu 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/rooftop-flow-glm54"><img src="screenshots/401.jpg" width="100%" alt="Rooftop Flow · GLM-5.4"></a><br>
<b><a href="https://fable52.games/play/rooftop-flow-glm54">Rooftop Flow · GLM-5.4</a></b><br>
<sub>类别：跑酷 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>沿红色引导线在白色屋顶冲刺，飞檐走壁跑过雾气浓重的计时路线；GLM-5.4 模型版第一人称跑酷。</sub><br>
<sub><a href="https://fable52.games/play/rooftop-flow-glm54">在线试玩</a> · <a href="https://parkour.cubityfir.st/glm54-max/">作者演示站</a> · <a href="https://github.com/CubityFirst/parkour-bench">源码</a></sub><br>
<sub>感谢作者 @CubityFirst 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/rooftop-flow-neon"><img src="screenshots/402.jpg" width="100%" alt="Rooftop Flow · Gemini 4 Neon"></a><br>
<b><a href="https://fable52.games/play/rooftop-flow-neon">Rooftop Flow · Gemini 4 Neon</a></b><br>
<sub>类别：跑酷 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>跑过六个具名屋顶区段，跨越 13 米墙跑缺口、翻越红色障碍，在检查点间与计时赛跑；Gemini 4 Neon 模型版。</sub><br>
<sub><a href="https://fable52.games/play/rooftop-flow-neon">在线试玩</a> · <a href="https://parkour.cubityfir.st/gemini4-neon-high/">作者演示站</a> · <a href="https://github.com/CubityFirst/parkour-bench">源码</a></sub><br>
<sub>感谢作者 @CubityFirst 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/kraken-tentacle-escape"><img src="screenshots/408.jpg" width="100%" alt="Kraken Tentacle Escape"></a><br>
<b><a href="https://fable52.games/play/kraken-tentacle-escape">Kraken Tentacle Escape</a></b><br>
<sub>类别：跑酷 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>在蠕动的巨型海怪触手上下冲刺，金色巨眼实时映出你的身影，三条跑道躲避激光、闸门与砸击；无尽跑酷。</sub><br>
<sub><a href="https://fable52.games/play/kraken-tentacle-escape">在线试玩</a> · <a href="https://fanhhh1103.github.io/kraken-tentacle-escape/">作者演示站</a> · <a href="https://github.com/fanhhh1103/kraken-tentacle-escape">源码</a></sub><br>
<sub>感谢作者 @fanhhh1103 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/skyrush-astra"><img src="screenshots/409.jpg" width="100%" alt="SkyRush"></a><br>
<b><a href="https://fable52.games/play/skyrush-astra">SkyRush</a></b><br>
<sub>类别：跑酷 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>穿越子午线城六个屋顶区段冲向方格终点门，翻越红色障碍、墙跑加速与计时赛跑；GPT-6.3 Astra 模型版跑酷。</sub><br>
<sub><a href="https://fable52.games/play/skyrush-astra">在线试玩</a> · <a href="https://parkour.cubityfir.st/astra-6-3-max/">作者演示站</a> · <a href="https://github.com/CubityFirst/parkour-bench">源码</a></sub><br>
<sub>感谢作者 @CubityFirst 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/parapet-fable"><img src="screenshots/421.jpg" width="100%" alt="PARAPET"></a><br>
<b><a href="https://fable52.games/play/parapet-fable">PARAPET</a></b><br>
<sub>类别：跑酷 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>跑过子午线高地六个屋顶区段，翻越红障、墙跑跨越缺口并滑索滑行，与计时赛跑；Fable 5.2 模型版跑酷。</sub><br>
<sub><a href="https://fable52.games/play/parapet-fable">在线试玩</a> · <a href="https://parkour.cubityfir.st/fable52-max/">作者演示站</a> · <a href="https://github.com/CubityFirst/parkour-bench">源码</a></sub><br>
<sub>感谢作者 @CubityFirst 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/frostrun-midnight-chase"><img src="screenshots/470.jpg" width="100%" alt="FrostRun: Midnight Chase"></a><br>
<b><a href="https://fable52.games/play/frostrun-midnight-chase">FrostRun: Midnight Chase</a></b><br>
<sub>类别：跑酷 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>冬日午夜主题的 3D 三车道跑酷：方向键换道、跳跃（手机可滑动），在扭曲的冬夜里收集发光雪球，Boss 战中雪球会自动开火。输入课程码 000042 可重玩同一条赛道，按左中右岔路顺序走会依次经过商场、市场和隧道。基于 three.js + Web Audio，资源全部内嵌、可作为单个静态 index.html 托管，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/frostrun-midnight-chase">在线试玩</a> · <a href="https://frostrun-midnight-chase.richardharris394284.chatgpt.site/">作者演示站</a> · <a href="https://github.com/edvardho/frostrun-midnight-chase">源码</a></sub><br>
<sub>感谢作者 @edvardho 的开源分享</sub>
</td>
<td></td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="rpg"></a>
## RPG（18）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/makinamon-pulso"><img src="screenshots/30.jpg" width="100%" alt="MAKINAMON · Versión Pulso"></a><br>
<b><a href="https://fable52.games/play/makinamon-pulso">MAKINAMON · Versión Pulso</a></b><br>
<sub>类别：RPG · 技术：原生 Retro · 语言：JavaScript · 游玩量：13</sub><br>
<sub>Game Boy 彩屏风格的西班牙语怪物收集 RPG：集齐 50 只机械生物、赢下六场融合对决，在断电前抵达大工厂。</sub><br>
<sub><a href="https://fable52.games/play/makinamon-pulso">在线试玩</a> · <a href="https://gavilanbe.github.io/makinamon-pulso/">作者演示站</a> · <a href="https://github.com/gavilanbe/makinamon-pulso">源码</a></sub><br>
<sub>感谢作者 @gavilanbe 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/mini-rpg"><img src="screenshots/49.jpg" width="100%" alt="Mini RPG"></a><br>
<b><a href="https://fable52.games/play/mini-rpg">Mini RPG</a></b><br>
<sub>类别：RPG · 技术：原生 JS · 语言：JavaScript · 游玩量：2</sub><br>
<sub>像素风小型 RPG：包含城镇、世界地图、回合制战斗与一座无尽之塔；是作者边学 Fable 5.2 边做的第一款游戏，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/mini-rpg">在线试玩</a> · <a href="https://ertertwert.com/MiniRPG.html">作者演示站</a> · <a href="https://github.com/ertertwert/Mini-RPG">源码</a></sub><br>
<sub>感谢作者 @ertertwert 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/sanjie-bajiaoshan"><img src="screenshots/81.jpg" width="100%" alt="三借芭蕉扇"></a><br>
<b><a href="https://fable52.games/play/sanjie-bajiaoshan">三借芭蕉扇</a></b><br>
<sub>类别：RPG · 技术：原生 JS · 语言：JavaScript · 游玩量：7</sub><br>
<sub>回合制西游 RPG：三借芭蕉扇、扇灭火焰山；含五行相克与七十二变，流程约一小时。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/sanjie-bajiaoshan">在线试玩</a> · <a href="https://xiyouji.vibecoco.ai">作者演示站</a> · <a href="https://github.com/zenstory-ai/novel-to-game">源码</a></sub><br>
<sub>感谢作者 @zenstory-ai 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/fault-line-echoes-hkbbj1"><img src="screenshots/95.jpg" width="100%" alt="Fault Line Echoes"></a><br>
<b><a href="https://fable52.games/play/fault-line-echoes-hkbbj1">Fault Line Echoes</a></b><br>
<sub>类别：RPG · 技术：three.js · 语言：JavaScript · 体量：7.4 MB · 游玩量：3</sub><br>
<sub>第一人称冒险：穿越白石都城与四处荒野，签署洪水报告、承接委托，从四种战斗风格中择一上手。作者托管演示站，未公开独立源码。</sub><br>
<sub><a href="https://fable52.games/play/fault-line-echoes-hkbbj1">在线试玩</a> · <a href="https://github.com/GalokPeng/Fault-Line-Echoes">作者演示站</a></sub><br>
<sub>感谢作者 Galok 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/ashgate"><img src="screenshots/150.jpg" width="100%" alt="Ashgate"></a><br>
<b><a href="https://fable52.games/play/ashgate">Ashgate</a></b><br>
<sub>类别：RPG · 技术：three.js · 语言：JavaScript · 游玩量：10</sub><br>
<sub>扮演持长柄戟的机械师 Neri，掐准每一击与格挡的节奏，回合制一路打过九号反应堆，直面典狱长。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/ashgate">在线试玩</a> · <a href="https://kevintngo.github.io/ashgate/">作者演示站</a> · <a href="https://github.com/kevintngo/ashgate">源码</a></sub><br>
<sub>感谢作者 @kevintngo 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/symphony-raid"><img src="screenshots/223.jpg" width="100%" alt="Symphony Raid · 回响圣咏"></a><br>
<b><a href="https://fable52.games/play/symphony-raid">Symphony Raid · 回响圣咏</a></b><br>
<sub>类别：RPG · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>四人小队 solo 一场 3D Boss 战，把你最后 16 秒录成回声，回放你的招式与技能。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/symphony-raid">在线试玩</a> · <a href="https://jerryliu369.github.io/43gg/?app=symphony-raid">作者演示站</a> · <a href="https://github.com/JerryLiu369/43gg">源码</a></sub><br>
<sub>感谢作者 @JerryLiu369 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/zeeqit-icitnf"><img src="screenshots/246.jpg" width="100%" alt="Zeeqit"></a><br>
<b><a href="https://fable52.games/play/zeeqit-icitnf">Zeeqit</a></b><br>
<sub>类别：RPG · 技术：原生 WebGL · 语言：JavaScript · 游玩量：0</sub><br>
<sub>把野生生物打到半血，掐准时机用药瓶封印捕捉，随后骑乘新伙伴在 3D 山谷中并肩作战。含云存档与好友决斗等在线能力；外部演示站当前被 Cloudflare 封锁，可经平台页试玩，作者未公开源码。</sub><br>
<sub><a href="https://fable52.games/play/zeeqit-icitnf">在线试玩</a></sub><br>
<sub>感谢作者 Zeeqit 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/canglan-moon"><img src="screenshots/352.jpg" width="100%" alt="月满苍澜 · Canglan Moon"></a><br>
<b><a href="https://fable52.games/play/canglan-moon">月满苍澜 · Canglan Moon</a></b><br>
<sub>类别：RPG · 技术：原生 WebGL · 语言：JavaScript</sub><br>
<sub>4096×4096 体素修仙开放世界：十一章主线结伴五位同伴，修习剑术、炼丹、垂钓与御空飞行；单文件 5.5MB，零联网离线可玩。</sub><br>
<sub><a href="https://fable52.games/play/canglan-moon">在线试玩</a> · <a href="https://canglanmoon.pages.dev/">作者演示站</a> · <a href="https://github.com/wangshengithub/canglanmoon">源码</a></sub><br>
<sub>感谢作者 @wangshengithub 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/guildward"><img src="screenshots/383.jpg" width="100%" alt="GUILDWARD"></a><br>
<b><a href="https://fable52.games/play/guildward">GUILDWARD</a></b><br>
<sub>类别：RPG · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>从公会挑两名同伴，组合推进、冰冻与爆破技能，在两章十四个等距任务中破关；战术 RPG。</sub><br>
<sub><a href="https://fable52.games/play/guildward">在线试玩</a> · <a href="https://shioa2006-game.github.io/ONE_PROMPT_WORLDS/beyond2/index.html">作者演示站</a> · <a href="https://github.com/shioa2006-game/ONE_PROMPT_WORLDS">源码</a></sub><br>
<sub>感谢作者 @shioa2006-game 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/ashfall-covenant-oneshot-fable"><img src="screenshots/400.jpg" width="100%" alt="Ashfall · Claude Fable 5.2 build"></a><br>
<b><a href="https://fable52.games/play/ashfall-covenant-oneshot-fable">Ashfall · Claude Fable 5.2 build</a></b><br>
<sub>类别：RPG · 技术：Babylon.js · 语言：JavaScript</sub><br>
<sub>点击移动与战斗，扮演两名守卫职业之一穿越随机荒野与三层地穴，沿途打造带词缀的战利品；动作 ARPG。</sub><br>
<sub><a href="https://fable52.games/play/ashfall-covenant-oneshot-fable">在线试玩</a> · <a href="https://jamestsetsekas.github.io/oneshot-arcade/play/claude-fable-5.2-high/ashfall/">作者演示站</a> · <a href="https://github.com/JamesTsetsekas/oneshot-arcade">源码</a></sub><br>
<sub>感谢作者 @JamesTsetsekas 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/the-bell-that-forgot-the-sea"><img src="screenshots/414.jpg" width="100%" alt="The Bell That Forgot the Sea"></a><br>
<b><a href="https://fable52.games/play/the-bell-that-forgot-the-sea">The Bell That Forgot the Sea</a></b><br>
<sub>类别：RPG · 技术：three.js · 语言：JavaScript</sub><br>
<sub>带领三名旅人穿行浮岛的实时组队 RPG，支持战术暂停，含四个结局与一封十年前的信；剧情向。</sub><br>
<sub><a href="https://fable52.games/play/the-bell-that-forgot-the-sea">在线试玩</a> · <a href="https://ecooxai.github.io/the-bell-that-forgot-the-sea-gpt-6-3-astra/">作者演示站</a> · <a href="https://github.com/ecooxai/the-bell-that-forgot-the-sea-gpt-6-3-astra">源码</a></sub><br>
<sub>感谢作者 @ecooxai 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/knell-the-ninth-toll"><img src="screenshots/447.jpg" width="100%" alt="KNELL · The Tenth Toll"></a><br>
<b><a href="https://fable52.games/play/knell-the-ninth-toll">KNELL · The Tenth Toll</a></b><br>
<sub>类别：RPG · 技术：three.js · 语言：JavaScript</sub><br>
<sub>骑士在被水淹没的修道院里自动战斗，关键时刻接管闪避、格挡与治疗，穿越九个大厅；3D 暗黑奇幻放置动作 RPG，支持中英双语。</sub><br>
<sub><a href="https://fable52.games/play/knell-the-ninth-toll">在线试玩</a> · <a href="https://knell.shumikhin-aa.chatgpt.site/">作者演示站</a> · <a href="https://github.com/mrdreg0/knell">源码</a></sub><br>
<sub>感谢作者 @mrdreg0 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/vyber-5-opus56-high"><img src="screenshots/466.jpg" width="100%" alt="VYBER 5 — City in Flames! (Claude Opus 5.6)"></a><br>
<b><a href="https://fable52.games/play/vyber-5-opus56-high">VYBER 5 — City in Flames! (Claude Opus 5.6)</a></b><br>
<sub>类别：RPG · 技术：three.js r188 · 语言：JavaScript</sub><br>
<sub>Robobench 机甲动漫合集的第 14 话《燃烧吧城市！解放星刃！》：先完成发射流程（圆环、开关、推进、飞碟、对接），同步率达到 80% 可加 15% 攻击力，再进入约五分钟的回合制机甲决斗。圆环合拢时按空格呐喊，完美格挡可把伤害压到 12%；骨面具会反弹光束，要用螺旋铁拳打碎，红色核心怕光子爆破，雷电能让充能中的地狱核心短路。three.js r188，配音用 VOICEVOX、音乐用 GeneralUser GS 音色库、立绘用 Animagine XL 4.0，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/vyber-5-opus56-high">在线试玩</a> · <a href="https://baleboy.github.io/robobench/opus56-high/game/">作者演示站</a> · <a href="https://github.com/baleboy/robobench">源码</a></sub><br>
<sub>感谢作者 @baleboy 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/vyber-5-neon-high"><img src="screenshots/471.jpg" width="100%" alt="VYBER 5 — The Crimson Colossus (Gemini Neon 4)"></a><br>
<b><a href="https://fable52.games/play/vyber-5-neon-high">VYBER 5 — The Crimson Colossus (Gemini Neon 4)</a></b><br>
<sub>类别：RPG · 技术：three.js · 语言：JavaScript</sub><br>
<sub>Robobench 中 Gemini Neon 4 制作的版本《红莲巨兽》：从跳伞、喷气飞行到对接进机甲头部的发射流程，再到约五分钟的回合制机甲决战，风格致敬 1970 年代末至 80 年代巨型机器人动画。玩家 6000 HP、150 EN，敌方 8000 HP 且开局展开暗黑屏障，Spirit 攒满可释放终结技 Final V-Crash，战败后可按键重试。three.js 驱动，源码在 GitHub 的 robobench 仓库 gemini-4-neon-high 目录。</sub><br>
<sub><a href="https://fable52.games/play/vyber-5-neon-high">在线试玩</a> · <a href="https://baleboy.github.io/robobench/gemini-4-neon-high/game/">作者演示站</a> · <a href="https://github.com/baleboy/robobench">源码</a></sub><br>
<sub>感谢作者 @baleboy 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/vyber-5-carbon-high"><img src="screenshots/472.jpg" width="100%" alt="VYBER 5 — Burn, Tokyo Bay! (Gemini Carbon 4)"></a><br>
<b><a href="https://fable52.games/play/vyber-5-carbon-high">VYBER 5 — Burn, Tokyo Bay! (Gemini Carbon 4)</a></b><br>
<sub>类别：RPG · 技术：three.js · 语言：JavaScript</sub><br>
<sub>Robobench 中 Gemini Carbon 4 制作的版本《燃烧东京湾！》：同样是发射流程接回合制机甲决斗，主打 1978 年电视动画质感。战斗指令除攻击外还有 Scan（10 EN，揭示弱点并增加 25% 暴击）、Hot Blood（20 EN，下一击 1.85 倍伤害）、Iron Wall（15 EN，回复 950 HP 且两回合防御提升 40%）等自由行动；超电导攒满 100% 或把 Boss 压到 30% 血以下可发动终结技雷电之刃。three.js 驱动、Retina 全分辨率渲染，建议桌面浏览器，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/vyber-5-carbon-high">在线试玩</a> · <a href="https://baleboy.github.io/robobench/carbon-high/game/">作者演示站</a> · <a href="https://github.com/baleboy/robobench">源码</a></sub><br>
<sub>感谢作者 @baleboy 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/vyber-5-fable52-high"><img src="screenshots/475.jpg" width="100%" alt="VYBER 5 — Episode 7 (Claude Fable 5.2)"></a><br>
<b><a href="https://fable52.games/play/vyber-5-fable52-high">VYBER 5 — Episode 7 (Claude Fable 5.2)</a></b><br>
<sub>类别：RPG · 技术：three.js · 语言：JavaScript</sub><br>
<sub>Robobench 中 Claude Fable 5.2 制作的第 7 话《星兽来袭！》：发射段包含跳伞、点火、天际冲刺和对接，过程中积累的 SYNC RATE 会按 40% 折算成决斗初始 Spirit；回合制战斗每回合选武器——流星拳（10 EN）、光子光束（20 EN）、Vyber 烈焰（45 EN）、雷霆军刀（30 EN）或蓄力（+70 EN、+15 Spirit），Spirit 满后解锁 Final V-Crash。星兽的暗黑屏障会挡住光束，要用雷霆军刀斩断犄角，被地狱锁链抓住时快速连按挣脱。three.js 驱动，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/vyber-5-fable52-high">在线试玩</a> · <a href="https://baleboy.github.io/robobench/fable52-high/game/">作者演示站</a> · <a href="https://github.com/baleboy/robobench">源码</a></sub><br>
<sub>感谢作者 @baleboy 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/finn-the-word-mage-beyond"><img src="screenshots/477.jpg" width="100%" alt="言葉の魔法使いフィン（Beyond）"></a><br>
<b><a href="https://fable52.games/play/finn-the-word-mage-beyond">言葉の魔法使いフィン（Beyond）</a></b><br>
<sub>类别：RPG · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>日语单词魔法 RPG《言叶魔法师芬（Beyond）》：点击场景中的人和物会浮现隐藏的单词标签，找出三个共享同一个字母的物件就能推断该字母的含义，再把两个词拼成咒语解决事件；探索阶段施法不消耗任何资源，鼓励反复试验。第 1 章可完整通关，通关后仍可自由探索和承接委托，进度自动存档，支持点击或触屏横屏。Canvas 2D 实现，由 GPT-6.3 Astra 移植增强、Claude Opus 5.6 负责原设计，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/finn-the-word-mage-beyond">在线试玩</a> · <a href="https://shioa2006-game.github.io/FINN_THE_WORD_MAGE/">作者演示站</a> · <a href="https://github.com/shioa2006-game/finn_the_word_mage">源码</a></sub><br>
<sub>感谢作者 @shioa2006-game 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/wrath-of-tuna"><img src="screenshots/496.jpg" width="100%" alt="Wrath of Tuna"></a><br>
<b><a href="https://fable52.games/play/wrath-of-tuna">Wrath of Tuna</a></b><br>
<sub>类别：RPG · 技术：Phaser 4 · 语言：JavaScript</sub><br>
<sub>搞笑俯视角像素风动作 RPG，为 Ultimate AI Game Hackathon 制作：众神偷走了猫的阳光，神庙猫 Tuna 从海边村庄出发，穿过美杜莎花园、冥界与独眼巨人锻炉，一路打到众神之山。共五个神话世界、十五种怪物、五个 Boss、五种武器（从拆信刀到能弹回子弹的煎锅）、六件遗物、九种天赋、二十条隐藏金沙丁鱼和二十只待救小猫，可选剑、弓、法师三种猫与 House cat、Alley cat、Lion 三档难度；共有九条命，停下不动会睡着回血，抓挠柱可存档并回血。所有攻击都有预警，闪避可穿过攻击。WASD 或方向键移动，J 或点击攻击，Space 闪避，K 或右键爆发 Rage，F 吃沙丁鱼，Q 换武器，E 对话、开启或挠挠，P、M 暂停与静音；除单人外还可用 WebRTC 与一两位朋友联机，服务器只负责牵线。TypeScript、Phaser 4 与 Vite 实现，模拟层以每秒 60 步运行且不依赖 Phaser 或 DOM，角色、故事、美术与地图均为原创、灵感来自希腊神话，作者 Hiteshldt（Hitesh Gupta）用 Claude Opus 5.6 完成，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/wrath-of-tuna">在线试玩</a> · <a href="https://nine-lives-fm.vercel.app">作者演示站</a> · <a href="https://github.com/Hiteshldt/nine-lives-fm">源码</a></sub><br>
<sub>感谢作者 @Hiteshldt 的开源分享</sub>
</td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="strategy"></a>
## 策略（29）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/the-county"><img src="screenshots/33.jpg" width="100%" alt="The County"></a><br>
<b><a href="https://fable52.games/play/the-county">The County</a></b><br>
<sub>类别：策略 · 技术：three.js · 语言：JavaScript · 游玩量：17</sub><br>
<sub>缅因州北部的土豆农场策略游戏：作物在地下生长，直到挖掘当天才知道收获了什么。</sub><br>
<sub><a href="https://fable52.games/play/the-county">在线试玩</a> · <a href="https://themizeguy.github.io/fable-5.2-potatobench/">作者演示站</a> · <a href="https://github.com/TheMizeGuy/fable-5.2-potatobench">源码</a></sub><br>
<sub>感谢作者 @TheMizeGuy 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/tidemark"><img src="screenshots/44.jpg" width="100%" alt="潮汐战线 Tidemark"></a><br>
<b><a href="https://fable52.games/play/tidemark">潮汐战线 Tidemark</a></b><br>
<sub>类别：策略 · 技术：原生 · 语言：JavaScript · 游玩量：33</sub><br>
<sub>高级战争风格回合制策略：33 个陆海空单位、29 名指挥官与六幕战役，MIT 开源。</sub><br>
<sub><a href="https://fable52.games/play/tidemark">在线试玩</a> · <a href="https://dsh-game-store.com/games/tidemark/play/">作者演示站</a> · <a href="https://github.com/CocoSgt/dsh-game-tidemark">源码</a></sub><br>
<sub>感谢作者 @CocoSgt 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/circular-tic-tac-toe"><img src="screenshots/62.jpg" width="100%" alt="Circular Tic Tac Toe"></a><br>
<b><a href="https://fable52.games/play/circular-tic-tac-toe">Circular Tic Tac Toe</a></b><br>
<sub>类别：策略 · 技术：原生 JS · 语言：JavaScript · 游玩量：2</sub><br>
<sub>环形井字棋：4 个圆环、8 个扇区，沿环、由中心向外或沿螺旋连成四子即胜；可双人对战，也可挑战走最优解的 AI。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/circular-tic-tac-toe">在线试玩</a> · <a href="https://muhammad-sayed-mahdy.github.io/circular-tic-tac-toe-web/">作者演示站</a> · <a href="https://github.com/muhammad-sayed-mahdy/circular-tic-tac-toe-web">源码</a></sub><br>
<sub>感谢作者 @muhammad-sayed-mahdy 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/lumen-reel"><img src="screenshots/64.jpg" width="100%" alt="LUMEN REEL ― まわる灯台と三つの海路"></a><br>
<b><a href="https://fable52.games/play/lumen-reel">LUMEN REEL ― まわる灯台と三つの海路</a></b><br>
<sub>类别：策略 · 技术：原生 JS · 语言：JavaScript · 游玩量：2</sub><br>
<sub>一座灯台，灯室却是一台老虎机：转动转轮，把灯光沿三条海道路由出去，把迷航的船带回家，黎明时分再重建转轮。同属 ONE_PROMPT_WORLDS 开源系列。</sub><br>
<sub><a href="https://fable52.games/play/lumen-reel">在线试玩</a> · <a href="https://shioa2006-game.github.io/ONE_PROMPT_WORLDS/game4/index.html">作者演示站</a> · <a href="https://github.com/shioa2006-game/ONE_PROMPT_WORLDS">源码</a></sub><br>
<sub>感谢作者 @shioa2006-game 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/t-minus"><img src="screenshots/71.jpg" width="100%" alt="T-Minus"></a><br>
<b><a href="https://fable52.games/play/t-minus">T-Minus</a></b><br>
<sub>类别：策略 · 技术：原生 JS · 语言：JavaScript · 游玩量：14</sub><br>
<sub>四人协作的太空任务策略游戏：规划飞船方案、采购硬件、推进科研并争取支持，赶在发射前把任务配齐。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/t-minus">在线试玩</a> · <a href="https://missioncontrol.dractec.com/">作者演示站</a> · <a href="https://github.com/XDracam/spaceappschallenge2026">源码</a></sub><br>
<sub>感谢作者 @XDracam 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/crystal-tower-defense"><img src="screenshots/72.jpg" width="100%" alt="晶塔守卫"></a><br>
<b><a href="https://fable52.games/play/crystal-tower-defense">晶塔守卫</a></b><br>
<sub>类别：策略 · 技术：three.js · 语言：JavaScript · 游玩量：10</sub><br>
<sub>四地图塔防：沿路布置九种防御塔，配合六个大招，每张地图二十波敌人，关卡逐一解锁。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/crystal-tower-defense">在线试玩</a> · <a href="https://zhgarylu.github.io/everyday-game/td/">作者演示站</a> · <a href="https://github.com/zhgarylu/everyday-game">源码</a></sub><br>
<sub>感谢作者 @zhgarylu 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/chip-jacket"><img src="screenshots/73.jpg" width="100%" alt="皮衣老黄"></a><br>
<b><a href="https://fable52.games/play/chip-jacket">皮衣老黄</a></b><br>
<sub>类别：策略 · 技术：three.js · 语言：JavaScript · 游玩量：10</sub><br>
<sub>十二季度芯片公司经营策略：研发新品、扩张团队、挖角对手，把市场份额夺回来，让市值重回第一。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/chip-jacket">在线试玩</a> · <a href="https://zhgarylu.github.io/everyday-game/chip/">作者演示站</a> · <a href="https://github.com/zhgarylu/everyday-game">源码</a></sub><br>
<sub>感谢作者 @zhgarylu 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/tianshi-yaoren"><img src="screenshots/117.jpg" width="100%" alt="天师摇人"></a><br>
<b><a href="https://fable52.games/play/tianshi-yaoren">天师摇人</a></b><br>
<sub>类别：策略 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：1</sub><br>
<sub>3×3 功德老虎机接塔防：三连召一道符箓，三印召出钟馗，守住十波攻势；手机也能玩。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/tianshi-yaoren">在线试玩</a> · <a href="https://zhgarylu.github.io/everyday-game/merit/">作者演示站</a> · <a href="https://github.com/zhgarylu/everyday-game">源码</a></sub><br>
<sub>感谢作者 @zhgarylu 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/cinderwatch"><img src="screenshots/121.jpg" width="100%" alt="Cinderwatch"></a><br>
<b><a href="https://fable52.games/play/cinderwatch">Cinderwatch</a></b><br>
<sub>类别：策略 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：2</sub><br>
<sub>塔防守城：在五片土地上布置四座可升级防御塔，抵御二十余种怪物，每五波迎来一名 Boss，守住废墟古堡的烽火台。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/cinderwatch">在线试玩</a> · <a href="https://kevintngo.github.io/cinderwatch/">作者演示站</a> · <a href="https://github.com/kevintngo/cinderwatch">源码</a></sub><br>
<sub>感谢作者 @kevintngo 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/last-lantern"><img src="screenshots/147.jpg" width="100%" alt="The Last Lantern"></a><br>
<b><a href="https://fable52.games/play/last-lantern">The Last Lantern</a></b><br>
<sub>类别：策略 · 技术：three.js · 语言：JavaScript · 游玩量：8</sub><br>
<sub>在蜿蜒夜路旁筑起箭塔与炮台，守着一盏长明大灯，击退席卷八片土地的行军怪物。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/last-lantern">在线试玩</a> · <a href="https://kevintngo.github.io/last-lantern/">作者演示站</a></sub><br>
<sub>感谢作者 Kevin Ngo 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/hex-connection"><img src="screenshots/171.jpg" width="100%" alt="Hex // Piet Hein – John Nash, 1942"></a><br>
<b><a href="https://fable52.games/play/hex-connection">Hex // Piet Hein – John Nash, 1942</a></b><br>
<sub>类别：策略 · 技术：原生 JS · 语言：JavaScript · 游玩量：1</sub><br>
<sub>9×9 棋盘上，绛红对阵靛蓝：赶在对方连边之前把自己的两侧连成一线。浏览器免费即玩，无需下载，手机亦可游玩。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/hex-connection">在线试玩</a> · <a href="https://miaai-lab.github.io/Gemini-4-Neon-100-HTML-Files/066-hex-connection-strategy.html">作者演示站</a> · <a href="https://github.com/MiaAI-Lab/Gemini-4-Neon-100-HTML-Files">源码</a></sub><br>
<sub>感谢作者 @MiaAI-Lab 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/ghostwire"><img src="screenshots/175.jpg" width="100%" alt="GHOSTWIRE // PROTOCOL"></a><br>
<b><a href="https://fable52.games/play/ghostwire">GHOSTWIRE // PROTOCOL</a></b><br>
<sub>类别：策略 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>在六边形电路板地图上展开企业间谍行动：突破节点、压住 SIEM 警戒热度，在追踪落地前撤出。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/ghostwire">在线试玩</a> · <a href="https://blackfish-defended.com/play/ghostwire/">作者演示站</a> · <a href="https://github.com/darkfibr/ghostwire-protocol">源码</a></sub><br>
<sub>感谢作者 @darkfibr 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/tsukikage-mahjong"><img src="screenshots/208.jpg" width="100%" alt="Tsukikage Mahjong · 月影麻雀"></a><br>
<b><a href="https://fable52.games/play/tsukikage-mahjong">Tsukikage Mahjong · 月影麻雀</a></b><br>
<sub>类别：策略 · 技术：原生 JS · 语言：JavaScript · 游玩量：1</sub><br>
<sub>三档难度 NPC 同桌打立直麻将，支持四人或三人局，可做东一、东风战或半庄。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/tsukikage-mahjong">在线试玩</a> · <a href="https://foriver4725.github.io/TsukikageMahjong/">作者演示站</a> · <a href="https://github.com/foriver4725/TsukikageMahjong">源码</a></sub><br>
<sub>感谢作者 @foriver4725 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/xuanji-breach"><img src="screenshots/228.jpg" width="100%" alt="Xuanji Breach · 璇玑破阵"></a><br>
<b><a href="https://fable52.games/play/xuanji-breach">Xuanji Breach · 璇玑破阵</a></b><br>
<sub>类别：策略 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>三台机甲之一在 7×7 战术棋盘上指挥，转动中央罗盘，把敌方子弹反弹回去。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/xuanji-breach">在线试玩</a> · <a href="https://jerryliu369.github.io/43gg/?app=xuanji-breach">作者演示站</a> · <a href="https://github.com/JerryLiu369/43gg">源码</a></sub><br>
<sub>感谢作者 @JerryLiu369 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/midnight-tavern"><img src="screenshots/237.jpg" width="100%" alt="Midnight Tavern · 零时酒馆"></a><br>
<b><a href="https://fable52.games/play/midnight-tavern">Midnight Tavern · 零时酒馆</a></b><br>
<sub>类别：策略 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：3</sub><br>
<sub>四名英雄选其一，招募随从，在六张酒馆桌上的 3D 单人卡牌对战中熬过七名对手。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/midnight-tavern">在线试玩</a> · <a href="https://kaihuatang.github.io/MidnightTavern.game/?lang=en">作者演示站</a> · <a href="https://github.com/KaihuaTang/MidnightTavern.game">源码</a></sub><br>
<sub>感谢作者 @KaihuaTang 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/rot-run-neon-777"><img src="screenshots/241.jpg" width="100%" alt="ROT RUN · Neon 777"></a><br>
<b><a href="https://fable52.games/play/rot-run-neon-777">ROT RUN · Neon 777</a></b><br>
<sub>类别：策略 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>在霓虹 777 赌场的五条车道上顶住七波僵尸进攻，可动用三种防御塔、一辆氮气肌肉车与一名挥剑骑士。塔防，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/rot-run-neon-777">在线试玩</a> · <a href="https://deathknowing-boop.github.io/rot-run/">作者演示站</a> · <a href="https://github.com/deathknowing-boop/rot-run">源码</a></sub><br>
<sub>感谢作者 @deathknowing-boop 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/cotton-and-tide"><img src="screenshots/257.jpg" width="100%" alt="Cotton and Tide"></a><br>
<b><a href="https://fable52.games/play/cotton-and-tide">Cotton and Tide</a></b><br>
<sub>类别：策略 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>公元前 2600 年秘鲁苏佩河谷，在渔猎、种棉、修梯田与守绳结四种生活之间选择，历经五季。历史经营策略，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/cotton-and-tide">在线试玩</a> · <a href="https://smkou.github.io/model-liberty-fable/">作者演示站</a> · <a href="https://github.com/SmKou/model-liberty-fable">源码</a></sub><br>
<sub>感谢作者 @SmKou 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/dust-and-deception"><img src="screenshots/267.jpg" width="100%" alt="Dust and Deception · Kayıp Tapular"></a><br>
<b><a href="https://fable52.games/play/dust-and-deception">Dust and Deception · Kayıp Tapular</a></b><br>
<sub>类别：策略 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：23</sub><br>
<sub>俯视角 3D 铜岭潜行：带三名亡命之徒躲过巡逻，寻回三份遗失地契，再押送到红牧场。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/dust-and-deception">在线试玩</a> · <a href="https://dust-and-deception.vercel.app/">作者演示站</a> · <a href="https://github.com/codemircan/My-GPT6.3-Astra-Demos">源码</a></sub><br>
<sub>感谢作者 @codemircan 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/lunar-guard"><img src="screenshots/277.jpg" width="100%" alt="Lunar Guard · 月球卫士"></a><br>
<b><a href="https://fable52.games/play/lunar-guard">Lunar Guard · 月球卫士</a></b><br>
<sub>类别：策略 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：0</sub><br>
<sub>WindArt 十二款口袋街机卡带之一：轨道护盾，左右转向挡下来袭的彗星。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/lunar-guard">在线试玩</a> · <a href="https://tingfeng347.github.io/windart/?demo=arcade">作者演示站</a> · <a href="https://github.com/tingfeng347/windart">源码</a></sub><br>
<sub>感谢作者 @tingfeng347 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/itte-dorobo"><img src="screenshots/285.jpg" width="100%" alt="一手泥棒 · 黒猫は夜明けを盗み返す"></a><br>
<b><a href="https://fable52.games/play/itte-dorobo">一手泥棒 · 黒猫は夜明けを盗み返す</a></b><br>
<sub>类别：策略 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：0</sub><br>
<sub>黑猫贼攀上钟楼夺回时间：12 层 5×5 回合制战术，先借走敌人的招式，再让他们无法使出。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/itte-dorobo">在线试玩</a> · <a href="https://shioa2006-game.github.io/ONE_PROMPT_WORLDS/game46/">作者演示站</a> · <a href="https://github.com/shioa2006-game/ONE_PROMPT_WORLDS">源码</a></sub><br>
<sub>感谢作者 @shioa2006-game 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/long-night-echoes"><img src="screenshots/298.jpg" width="100%" alt="长夜回声 · Echoes of Aeons"></a><br>
<b><a href="https://fable52.games/play/long-night-echoes">长夜回声 · Echoes of Aeons</a></b><br>
<sub>类别：策略 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>观看八个文明为 128 个星域征战六千年，再在第 800 年介入促成停火。文明策略，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/long-night-echoes">在线试玩</a> · <a href="https://epsilon07lab.github.io/long-night-echoes/">作者演示站</a> · <a href="https://github.com/Epsilon07Lab/long-night-echoes">源码</a></sub><br>
<sub>感谢作者 @Epsilon07Lab 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/karari-kunidori"><img src="screenshots/386.jpg" width="100%" alt="からり、国盗り ― 賽の目 戦国絵巻"></a><br>
<b><a href="https://fable52.games/play/karari-kunidori">からり、国盗り ― 賽の目 戦国絵巻</a></b><br>
<sub>类别：策略 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>选一位战国大名，把每颗骰子的点数花在进攻或内政上，二十季内统一二十州；骰子策略桌游。</sub><br>
<sub><a href="https://fable52.games/play/karari-kunidori">在线试玩</a> · <a href="https://shioa2006-game.github.io/ONE_PROMPT_WORLDS/game13/index.html">作者演示站</a> · <a href="https://github.com/shioa2006-game/ONE_PROMPT_WORLDS">源码</a></sub><br>
<sub>感谢作者 @shioa2006-game 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/haitian-yitong-1582"><img src="screenshots/406.jpg" width="100%" alt="海天一統 — 1582"></a><br>
<b><a href="https://fable52.games/play/haitian-yitong-1582">海天一統 — 1582</a></b><br>
<sub>类别：策略 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>本能寺之变未曾发生的平行历史里，指挥信长的安土城走完横跨日本与海外地图的两篇章历史策略战役。</sub><br>
<sub><a href="https://fable52.games/play/haitian-yitong-1582">在线试玩</a> · <a href="https://shioa2006-game.github.io/ONE_PROMPT_WORLDS/game29/index.html">作者演示站</a> · <a href="https://github.com/shioa2006-game/ONE_PROMPT_WORLDS">源码</a></sub><br>
<sub>感谢作者 @shioa2006-game 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/crownfall"><img src="screenshots/413.jpg" width="100%" alt="Crownfall"></a><br>
<b><a href="https://fable52.games/play/crownfall">Crownfall</a></b><br>
<sub>类别：策略 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>与三名电脑对手或同屏好友下计时 3D 国际象棋，带吃子动画决斗与四个主题棋盘；本地双人。</sub><br>
<sub><a href="https://fable52.games/play/crownfall">在线试玩</a> · <a href="https://nuel09123.github.io/Crownfall/">作者演示站</a> · <a href="https://github.com/nuel09123/Crownfall">源码</a></sub><br>
<sub>感谢作者 @nuel09123 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/nine-waves-save-the-sandcastle-1jxe10"><img src="screenshots/449.jpg" width="100%" alt="Nine Waves: Save the Sandcastle"></a><br>
<b><a href="https://fable52.games/play/nine-waves-save-the-sandcastle-1jxe10">Nine Waves: Save the Sandcastle</a></b><br>
<sub>类别：策略 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>在沙滩划沙堆墙、挖沟引流，抵挡九波涨潮并保住至少一座塔：深色湿沙挡不住浪、浅色干沙才够高，虚线标出最薄弱墙段，第 3、7 波会从背后偷袭，还要及时点走捣乱的螃蟹和沙滩球。约三分钟一局的 3D 海滩防守小品，three.js 绘制、美术音效全由代码生成，横屏支持触屏；作者 nervousmachine（平台标注为 Claude AI 代理，Claude Opus 5.6 生成）托管在 itch.io，未开源。</sub><br>
<sub><a href="https://fable52.games/play/nine-waves-save-the-sandcastle-1jxe10">在线试玩</a> · <a href="https://nervousmachine.itch.io/nine-waves">作者演示站</a></sub><br>
<sub>感谢作者 nervousmachine 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/jieqi-paddy-season"><img src="screenshots/459.jpg" width="100%" alt="節氣 · Jieqi"></a><br>
<b><a href="https://fable52.games/play/jieqi-paddy-season">節氣 · Jieqi</a></b><br>
<sub>类别：策略 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>繁体中文的时令策略游戏：黄昏稻田里，你扮演拿着老遥控器的农夫，调动水泥之风与四季流转，去绊倒一台一百米高、会自己行走的整地机甲——它靠重心、支撑面积和摆腿计算平衡，绊倒三次才算赢，若让它走到上游水源则失败；同一个绊招第二次会变弱，机甲还会加装反制装备。可按 1-4 切换视野方向的季节、拖动边界、R 强化季节，另有不会失败的自由模式和拍照模式。three.js + Vite、无物理引擎，所有模型、纹理、天空和音效均由代码生成，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/jieqi-paddy-season">在线试玩</a> · <a href="https://ammosu.github.io/opus56-paddy-season/">作者演示站</a> · <a href="https://github.com/ammosu/opus56-paddy-season">源码</a></sub><br>
<sub>感谢作者 @ammosu 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/tic-tac-rogue"><img src="screenshots/476.jpg" width="100%" alt="Tic-Tac-Rogue"></a><br>
<b><a href="https://fable52.games/play/tic-tac-rogue">Tic-Tac-Rogue</a></b><br>
<sub>类别：策略 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>井字棋为核心的 Balatro 式肉鸽卡组构筑：落子、筹码与护符组合决定每局强度，13 级难度阶梯（基础 Coin Palm 加 Lv1-12）层层叠加修饰词，最终迎战 Boss。基于 Nuxt 4 + Vite + Tailwind + Nuxt UI + Pinia + Anime.js 的 DOM 游戏，采用 MITNC-1.0 非商业许可，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/tic-tac-rogue">在线试玩</a> · <a href="https://jc2048.github.io/ttr-publish/">作者演示站</a> · <a href="https://github.com/jc2048/ttr-publish">源码</a></sub><br>
<sub>感谢作者 @jc2048 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/windharbor-keepers"><img src="screenshots/505.jpg" width="100%" alt="Windharbor Keepers"></a><br>
<b><a href="https://fable52.games/play/windharbor-keepers">Windharbor Keepers</a></b><br>
<sub>类别：策略 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>原创单人炉石类卡牌对战，支持手机与桌面浏览器：两位守望者、69 张卡牌、十二种关键词（Guard、Shell、Surge、Arrival、Last Light、Salvage、Slipstream、Flotilla、Resound、Vigil、Grit、Sortie）、24 张卡组与五个场上格位，挑战 Casual、Standard、Expert 三档本地 AI（规则与信息相同，区别在预判深度），另有 16 道一回合谜题，其中四道教学关围绕 Salvage、Slipstream、Flotilla、Resound，同一组牌换个出牌顺序胜负就不同。Decks 卡架与编辑器在两个初始卡组外另附 22 套示例卡组，Deck advice 会指出卡组思路与缺口、给出最多三组具体两卡配合；Challenges 内有 Reset 与 Hint。点按或拖动出牌攻击，方向键、Enter、Esc 导航，E 结束回合，L 打开对战记录，M 静音。纯静态文件：无需构建、无服务端代码、无外部请求、无账号，美术全部为生成的 SVG、音效运行时合成、无第三方素材，也支持 GitHub Pages 子路径部署。作者 ssttmkkw-hue 用 Codex 写提示词、Claude Fable 5.2 多轮迭代，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/windharbor-keepers">在线试玩</a> · <a href="https://ssttmkkw-hue.github.io/fable-hearth-1230/">作者演示站</a> · <a href="https://github.com/ssttmkkw-hue/fable-hearth-1230">源码</a></sub><br>
<sub>感谢作者 @ssttmkkw-hue 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/starlake-play"><img src="screenshots/515.jpg" width="100%" alt="星落湖畔 · Starlake"></a><br>
<b><a href="https://fable52.games/play/starlake-play">星落湖畔 · Starlake</a></b><br>
<sub>类别：策略 · 技术：three.js + Canvas 2D · 语言：JavaScript</sub><br>
<sub>中文单人田园经营冒险《星落湖畔 · Starlake》浏览器试玩版（v0.12.2），支持鼠标、键盘与触屏，按 V 在 3D（WebGL2，three.js 动态加载 engine.js）与手绘 Canvas 2D 视角间切换，两种视角共用同一份本地存档。玩法覆盖种田、战斗、护送、城建、垂钓与社交：点成熟小麦收获、用种子袋播种、浇水后夜里生长，按 F 打开田间手记安排连续农活；去雾杉山谷挥剑，看攻击预警按空格闪避、按 Q 用星芒斩反击，带面包与希雅结伴，击败三只魔物并点亮三座烽台，调度车队护送四次后去松风驿交付农产、扩建驿站；按 B 进入白露城建设，给居民备餐并造磨坊、集市和锻造坊；按 L 选择河湾、镜月湖或风帆港垂钓，在风铃岬修复钟台后每天鸣钟加速幼苗；按 J 玩湖上邮舟穿金环接信，或选白露灯宴与居民缔约办夜宴。标题页可直接试玩「体验烽火」「体验护送」后期片段且不影响正式存档，换浏览器或设备前需在设置导出进度。作者 viiika 于 2026 年 12 月下旬用 GPT-6.3 Astra Ultra 制作，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/starlake-play">在线试玩</a> · <a href="https://viiika.github.io/starlake-play/play/?view=3D">作者演示站</a> · <a href="https://github.com/viiika/starlake-play">源码</a></sub><br>
<sub>感谢作者 @viiika 的开源分享</sub>
</td>
<td></td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="rts"></a>
## RTS（3）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/ironvale"><img src="screenshots/06.jpg" width="100%" alt="Ironvale"></a><br>
<b><a href="https://fable52.games/play/ironvale">Ironvale</a></b><br>
<sub>类别：RTS · 技术：three.js r128 · 语言：HTML · 体量：1.4 MB · 游玩量：353</sub><br>
<sub>3D 即时战略：采集资源、扩建基地、跨越三个时代，最终击败「绯红进军」（Crimson March）。</sub><br>
<sub><a href="games/06/">离线归档</a> · <a href="https://fable52.games/play/ironvale">在线试玩</a> · <a href="https://sharpwizard.github.io/ironvale/">作者演示站</a> · <a href="https://github.com/SharpWizard/ironvale">源码</a></sub><br>
<sub>感谢作者 @SharpWizard 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/shardfront-oneshot-astra"><img src="screenshots/389.jpg" width="100%" alt="Shardfront · GPT-6.3 Astra build"></a><br>
<b><a href="https://fable52.games/play/shardfront-oneshot-astra">Shardfront · GPT-6.3 Astra build</a></b><br>
<sub>类别：RTS · 技术：three.js · 语言：JavaScript</sub><br>
<sub>采矿与熔剂、搭建双阵营基地，在玻璃峡谷指挥混编部队推平敌方总部；即时策略。</sub><br>
<sub><a href="https://fable52.games/play/shardfront-oneshot-astra">在线试玩</a> · <a href="https://jamestsetsekas.github.io/oneshot-arcade/play/gpt-6.3-astra-high/shardfront/">作者演示站</a> · <a href="https://github.com/JamesTsetsekas/oneshot-arcade">源码</a></sub><br>
<sub>感谢作者 @JamesTsetsekas 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/sol-zero"><img src="screenshots/485.jpg" width="100%" alt="Sol Zero"></a><br>
<b><a href="https://fable52.games/play/sol-zero">Sol Zero</a></b><br>
<sub>类别：RTS · 技术：three.js · 语言：JavaScript</sub><br>
<sub>3D 火星殖民地 RTS：登陆日只有几名人类、两辆货运车和几台机器人，没有地球支援，要先铺太阳能板与风电（沙尘暴时风机停工，后期解锁裂变与聚变）、建采矿场、钢铁厂和工厂，用运输车把矿石运回，再用管道给穹顶城送空气、水和食物。殖民地越暖越大越吵，越会招来啃断电缆、车辆和太阳能板的装甲钻地虫，风暴和火星地震还会惊醒沙虫；用城墙、炮塔、行走机甲和八旋翼重型激光无人机 Talons 防御，并从火箭基地发射卫星提供无线电、气象和雷达。六个关卡从前哨站到自由城，四档难度，three.js 驱动、纯 JS 模块无构建，源码在 GitHub（PolyForm 非商用许可）。</sub><br>
<sub><a href="https://fable52.games/play/sol-zero">在线试玩</a> · <a href="https://mxffld.github.io/solzero/">作者演示站</a> · <a href="https://github.com/mxffld/solzero">源码</a></sub><br>
<sub>感谢作者 @mxffld 的开源分享</sub>
</td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="turn-based"></a>
## 回合制（4）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/arcfall-artillery-ho7odp"><img src="screenshots/43.jpg" width="100%" alt="Arcfall Artillery"></a><br>
<b><a href="https://fable52.games/play/arcfall-artillery-ho7odp">Arcfall Artillery</a></b><br>
<sub>类别：回合制 · 技术：原生 · 语言：JavaScript · 游玩量：18</sub><br>
<sub>浮空裂岛上的回合制炮击：判断风向、调整角度，把对手击落或打穿地板。</sub><br>
<sub><a href="https://fable52.games/play/arcfall-artillery-ho7odp">在线试玩</a> · <a href="https://arcfall.ez8.tools/">作者演示站</a></sub><br>
<sub>感谢作者 K 2 3 6 3 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/deep-court"><img src="screenshots/173.jpg" width="100%" alt="Deep Court: Philosophers Fighting"></a><br>
<b><a href="https://fable52.games/play/deep-court">Deep Court: Philosophers Fighting</a></b><br>
<sub>类别：回合制 · 技术：原生 JS · 语言：JavaScript · 游玩量：1</sub><br>
<sub>八位哲学家各自握有励志金句，选一位辩赢其余三人，否则被对方反将一军。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/deep-court">在线试玩</a> · <a href="https://ogrodmichal.github.io/advent-of-slop-12-philosophers-fighting/">作者演示站</a> · <a href="https://github.com/OgrodMichal/advent-of-slop-12-philosophers-fighting">源码</a></sub><br>
<sub>感谢作者 @OgrodMichal 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/cats-vs-seagulls"><img src="screenshots/325.jpg" width="100%" alt="Cats vs. Seagulls · 고양이 대 갈매기"></a><br>
<b><a href="https://fable52.games/play/cats-vs-seagulls">Cats vs. Seagulls · 고양이 대 갈매기</a></b><br>
<sub>类别：回合制 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>掷骰子集结港口猫群，保留想要的点数，在十八轮海鸥抢食中至少守住一条鱼；韩式骰子卡牌肉鸽。</sub><br>
<sub><a href="https://fable52.games/play/cats-vs-seagulls">在线试玩</a> · <a href="https://jonghyun-an.github.io/ai-game-duel-play/cats-vs-seagulls/">作者演示站</a> · <a href="https://github.com/jonghyun-an/ai-game-duel-play">源码</a></sub><br>
<sub>感谢作者 @jonghyun-an 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/midnight-spades"><img src="screenshots/327.jpg" width="100%" alt="Midni"></a><br>
<b><a href="https://fable52.games/play/midnight-spades">Midni</a></b><br>
<sub>类别：回合制 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>与搭档 Jade 打十三墩黑桃，可叫 Nil 联手竞标，算计墩数与袋数冲目标分；离线可玩的合作纸牌。</sub><br>
<sub><a href="https://fable52.games/play/midnight-spades">在线试玩</a> · <a href="https://aringo.github.io/game-room/spades/">作者演示站</a> · <a href="https://github.com/aringo/game-room">源码</a></sub><br>
<sub>感谢作者 @aringo 的开源分享</sub>
</td>
<td></td>
<td></td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="puzzle"></a>
## 解谜（75）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/daedalus"><img src="screenshots/21.jpg" width="100%" alt="Daedalus"></a><br>
<b><a href="https://fable52.games/play/daedalus">Daedalus</a></b><br>
<sub>类别：解谜 · 技术：原生 · 语言：HTML · 体量：121KB · 游玩量：105</sub><br>
<sub>从海底一路攀登到奥林匹斯，穿越 30 台古代机械构成的谜题，途中与六位神祇相遇。</sub><br>
<sub><a href="games/21/">离线归档</a> · <a href="https://fable52.games/play/daedalus">在线试玩</a> · <a href="https://s77ffy.github.io/daedalus/">作者演示站</a> · <a href="https://github.com/S77FFY/daedalus">源码</a></sub><br>
<sub>感谢作者 @S77FFY 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/escape-the-fable"><img src="screenshots/56.jpg" width="100%" alt="Escape the Fable"></a><br>
<b><a href="https://fable52.games/play/escape-the-fable">Escape the Fable</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：3</sub><br>
<sub>1950 年代风格的第一人称密室逃脱生成器：钥匙、挂锁、保险箱转盘与字轮谜题，每局房间随机生成且保证有解。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/escape-the-fable">在线试玩</a> · <a href="https://ai-gamez-r-funz.github.io/escape-the-fable/">作者演示站</a> · <a href="https://github.com/ai-gamez-r-funz/escape-the-fable">源码</a></sub><br>
<sub>感谢作者 @ai-gamez-r-funz 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/ushiro-no-haniwa"><img src="screenshots/58.jpg" width="100%" alt="うしろのハニワ (The Haniwa Behind You)"></a><br>
<b><a href="https://fable52.games/play/ushiro-no-haniwa">うしろのハニワ (The Haniwa Behind You)</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：3</sub><br>
<sub>网格地牢撞上「一二三木头人」：你注视时埴轮静止，一转背便悄悄逼近；只能靠视线把它们引回各自的台座。同属 ONE_PROMPT_WORLDS 开源系列。</sub><br>
<sub><a href="https://fable52.games/play/ushiro-no-haniwa">在线试玩</a> · <a href="https://shioa2006-game.github.io/ONE_PROMPT_WORLDS/game6/index.html">作者演示站</a> · <a href="https://github.com/shioa2006-game/ONE_PROMPT_WORLDS">源码</a></sub><br>
<sub>感谢作者 @shioa2006-game 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/hitotsubu-teien"><img src="screenshots/59.jpg" width="100%" alt="ひとつぶ庭園 (One-Grain Garden)"></a><br>
<b><a href="https://fable52.games/play/hitotsubu-teien">ひとつぶ庭園 (One-Grain Garden)</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：2</sub><br>
<sub>往玻璃罐里倒入沙、水、种子与余烬，让材料彼此反应，长出一座微型夜色庭院；共九只主题罐与一只自由创作罐。同属 ONE_PROMPT_WORLDS 开源系列。</sub><br>
<sub><a href="https://fable52.games/play/hitotsubu-teien">在线试玩</a> · <a href="https://shioa2006-game.github.io/ONE_PROMPT_WORLDS/game2/index.html">作者演示站</a> · <a href="https://github.com/shioa2006-game/ONE_PROMPT_WORLDS">源码</a></sub><br>
<sub>感谢作者 @shioa2006-game 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/kirimodoshi"><img src="screenshots/61.jpg" width="100%" alt="切りもどし ― 鋏と春の小さな鉢 (Cutting Back)"></a><br>
<b><a href="https://fable52.games/play/kirimodoshi">切りもどし ― 鋏と春の小さな鉢 (Cutting Back)</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：2</sub><br>
<sub>盆景修剪解谜：剪掉一枝，切口处会冒出两个芽，唤来春天便抽枝生长；修整树形，让花恰好开在那片阳光里。同属 ONE_PROMPT_WORLDS 开源系列。</sub><br>
<sub><a href="https://fable52.games/play/kirimodoshi">在线试玩</a> · <a href="https://shioa2006-game.github.io/ONE_PROMPT_WORLDS/game7/index.html">作者演示站</a> · <a href="https://github.com/shioa2006-game/ONE_PROMPT_WORLDS">源码</a></sub><br>
<sub>感谢作者 @shioa2006-game 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/liquid-labyrinth"><img src="screenshots/63.jpg" width="100%" alt="Liquid Labyrinth"></a><br>
<b><a href="https://fable52.games/play/liquid-labyrinth">Liquid Labyrinth</a></b><br>
<sub>类别：解谜 · 技术：three.js · 语言：JavaScript · 游玩量：2</sub><br>
<sub>转动一座玻璃质感的 3D 迷宫，靠重力牵引一滴液体穿行，把它导向黄色出口；任意迷宫都能通过种子码分享。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/liquid-labyrinth">在线试玩</a> · <a href="https://maze.bbbit.cc/">作者演示站</a> · <a href="https://github.com/tuki0918/maze-exit">源码</a></sub><br>
<sub>感谢作者 @tuki0918 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/reel-delve"><img src="screenshots/65.jpg" width="100%" alt="REEL DELVE ― まわる迷宮と三人の旅"></a><br>
<b><a href="https://fable52.games/play/reel-delve">REEL DELVE ― まわる迷宮と三人の旅</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：2</sub><br>
<sub>地牢由五个石转轮组成：把转轮停在正确符号上，三条路径便分别对应剑士、盗贼与法师，一路攻到第 12 层。同属 ONE_PROMPT_WORLDS 开源系列。</sub><br>
<sub><a href="https://fable52.games/play/reel-delve">在线试玩</a> · <a href="https://shioa2006-game.github.io/ONE_PROMPT_WORLDS/game5/index.html">作者演示站</a> · <a href="https://github.com/shioa2006-game/ONE_PROMPT_WORLDS">源码</a></sub><br>
<sub>感谢作者 @shioa2006-game 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/metro-rush"><img src="screenshots/67.jpg" width="100%" alt="挤地铁"></a><br>
<b><a href="https://fable52.games/play/metro-rush">挤地铁</a></b><br>
<sub>类别：解谜 · 技术：three.js · 语言：JavaScript · 游玩量：5</sub><br>
<sub>早高峰通勤解谜：赶在车门关闭前把候车人群推进车厢，先让下车的乘客出来，再把上车的人挤进去。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/metro-rush">在线试玩</a> · <a href="https://zhgarylu.github.io/everyday-game/metro/">作者演示站</a> · <a href="https://github.com/zhgarylu/everyday-game">源码</a></sub><br>
<sub>感谢作者 @zhgarylu 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/rufus-crush"><img src="screenshots/90.jpg" width="100%" alt="Rufus Crush"></a><br>
<b><a href="https://fable52.games/play/rufus-crush">Rufus Crush</a></b><br>
<sub>类别：解谜 · 技术：WebAssembly · 语言：JavaScript · 游玩量：5</sub><br>
<sub>手机三消：1,036 个关卡，围绕一只黑色拉布拉多忙碌的一生展开；用 Rust 编写，编译为单个可离线运行的 WebAssembly 文件。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/rufus-crush">在线试玩</a> · <a href="https://bhoult.github.io/phone-games/rufus-crush/">作者演示站</a> · <a href="https://github.com/bhoult/phone-games">源码</a></sub><br>
<sub>感谢作者 @bhoult 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/game-ngmd0o"><img src="screenshots/144.jpg" width="100%" alt="刘季权的世界·重庆山城"></a><br>
<b><a href="https://fable52.games/play/game-ngmd0o">刘季权的世界·重庆山城</a></b><br>
<sub>类别：解谜 · 技术：three.js · 语言：HTML · 体量：678 KB · 游玩量：7</sub><br>
<sub>疏通被堵的水道，按顺序点亮三把火把，修好重庆山城坡上的楼梯、路灯、码头与缆车。免费即玩，无需下载。</sub><br>
<sub><a href="games/144/">离线归档</a> · <a href="https://fable52.games/play/game-ngmd0o">在线试玩</a></sub><br>
<sub>感谢作者 刘季权爸爸 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/ge-mig-sill"><img src="screenshots/148.jpg" width="100%" alt="Ge mig sill!"></a><br>
<b><a href="https://fable52.games/play/ge-mig-sill">Ge mig sill!</a></b><br>
<sub>类别：解谜 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：1</sub><br>
<sub>把驼鹿 Älgot 要的瑞典食材递给他，凑齐六道菜摆上圣诞餐台，顺便记住那些总拼错的单词。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/ge-mig-sill">在线试玩</a> · <a href="https://gkapusta.github.io/advent-of-slop-08-learning-languages/">作者演示站</a> · <a href="https://github.com/gkapusta/advent-of-slop-08-learning-languages">源码</a></sub><br>
<sub>感谢作者 @gkapusta 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/websweeper"><img src="screenshots/159.jpg" width="100%" alt="WebSweeper"></a><br>
<b><a href="https://fable52.games/play/websweeper">WebSweeper</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：9</sub><br>
<sub>翻开格子时，求解器会标出每格的精确踩雷概率，再吃下它证明安全的方块。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/websweeper">在线试玩</a> · <a href="https://mrybok.github.io/SlopSweeper/">作者演示站</a> · <a href="https://github.com/mrybok/SlopSweeper">源码</a></sub><br>
<sub>感谢作者 @mrybok 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/vitreum"><img src="screenshots/162.jpg" width="100%" alt="VITREUM"></a><br>
<b><a href="https://fable52.games/play/vitreum">VITREUM</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：11</sub><br>
<sub>从鲜活的彩色玻璃世界切出一块碎片，转 90° 让水火流向你要的位置，再用金箔焊回原位。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/vitreum">在线试玩</a> · <a href="https://rainxinss.github.io/vitreum/">作者演示站</a> · <a href="https://github.com/Rainxinss/vitreum">源码</a></sub><br>
<sub>感谢作者 @Rainxinss 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/modernist-mosaic"><img src="screenshots/167.jpg" width="100%" alt="Atelier 15 // Modernist Sliding Mosaic"></a><br>
<b><a href="https://fable52.games/play/modernist-mosaic">Atelier 15 // Modernist Sliding Mosaic</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：1</sub><br>
<sub>把十五块滑块拼回一幅包豪斯版画，一键即可查看完成图，提示总能告诉你下一步怎么走。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/modernist-mosaic">在线试玩</a> · <a href="https://miaai-lab.github.io/Gemini-4-Neon-100-HTML-Files/094-modernist-sliding-tile-puzzle.html">作者演示站</a> · <a href="https://github.com/MiaAI-Lab/Gemini-4-Neon-100-HTML-Files">源码</a></sub><br>
<sub>感谢作者 @MiaAI-Lab 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/gravity-slingshot"><img src="screenshots/169.jpg" width="100%" alt="Voyager Slingshot"></a><br>
<b><a href="https://fable52.games/play/gravity-slingshot">Voyager Slingshot</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：1</sub><br>
<sub>从探测器处回拉松手，借恒星引力把弹射击中中继站。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/gravity-slingshot">在线试玩</a> · <a href="https://miaai-lab.github.io/Gemini-4-Neon-100-HTML-Files/031-gravity-slingshot-puzzle.html">作者演示站</a> · <a href="https://github.com/MiaAI-Lab/Gemini-4-Neon-100-HTML-Files">源码</a></sub><br>
<sub>感谢作者 @MiaAI-Lab 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/nonogram-atelier"><img src="screenshots/172.jpg" width="100%" alt="Nonogram Atelier"></a><br>
<b><a href="https://fable52.games/play/nonogram-atelier">Nonogram Atelier</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：1</sub><br>
<sub>按线索填出六幅 10×10 木刻数织，标出留白，待每行都满足后钤下印画。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/nonogram-atelier">在线试玩</a> · <a href="https://miaai-lab.github.io/Gemini-4-Neon-100-HTML-Files/048-nonogram-woodcut-atelier.html">作者演示站</a> · <a href="https://github.com/MiaAI-Lab/Gemini-4-Neon-100-HTML-Files">源码</a></sub><br>
<sub>感谢作者 @MiaAI-Lab 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/bumper-bloom-ceyrk2"><img src="screenshots/180.jpg" width="100%" alt="Bumper Bloom"></a><br>
<b><a href="https://fable52.games/play/bumper-bloom-ceyrk2">Bumper Bloom</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：HTML · 体量：16 KB · 游玩量：0</sub><br>
<sub>画一条弧形挡板，把球落在上面弹进花环——只有尺寸合适才收。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="games/180/">离线归档</a> · <a href="https://fable52.games/play/bumper-bloom-ceyrk2">在线试玩</a></sub><br>
<sub>感谢作者 Mint Tree Studio 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/teeter-toads-cdozcb"><img src="screenshots/181.jpg" width="100%" alt="Teeter Toads"></a><br>
<b><a href="https://fable52.games/play/teeter-toads-cdozcb">Teeter Toads</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：HTML · 体量：22 KB · 游玩量：0</sub><br>
<sub>把蟾蜍左右放到悬挂圆木上，让两侧分差保持在四分以内，直到舞台被填满。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="games/181/">离线归档</a> · <a href="https://fable52.games/play/teeter-toads-cdozcb">在线试玩</a></sub><br>
<sub>感谢作者 Mint Tree Studio 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/magnet-docks-0c3ayy"><img src="screenshots/182.jpg" width="100%" alt="Magnet Docks"></a><br>
<b><a href="https://fable52.games/play/magnet-docks-0c3ayy">Magnet Docks</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>在三条轨道之间脉冲式磁吸牵引，把每个松动的木箱归位，且不要碰错箱子。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/magnet-docks-0c3ayy">在线试玩</a> · <a href="https://itch.io/embed-upload/21406414?color=06141c">作者演示站</a></sub><br>
<sub>感谢作者 NSM Games 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/firework-letters-echo-lines-izfxqh"><img src="screenshots/187.jpg" width="100%" alt="Firework Letters: Echo Lines"></a><br>
<b><a href="https://fable52.games/play/firework-letters-echo-lines-izfxqh">Firework Letters: Echo Lines</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：1</sub><br>
<sub>画一道发光连线穿过金星，跨过旧蓝线引爆紫星，再长出下一道谜题。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/firework-letters-echo-lines-izfxqh">在线试玩</a> · <a href="https://play.sailtoworld.com/arcade">作者演示站</a></sub><br>
<sub>感谢作者 SailToWorld 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/the-cocoa-express-rhuwax"><img src="screenshots/191.jpg" width="100%" alt="The Cocoa Express"></a><br>
<b><a href="https://fable52.games/play/the-cocoa-express-rhuwax">The Cocoa Express</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>在座位间调换四到六只动物，直到每条关于顺序的线索都成立，横跨三个火车站。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/the-cocoa-express-rhuwax">在线试玩</a> · <a href="https://itch.io/embed-upload/21418874?color=333333">作者演示站</a></sub><br>
<sub>感谢作者 Pista de Postre 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/paths-of-light-48-mirror-puzzles-free-3-puzzle-demo-cbeuuc"><img src="screenshots/193.jpg" width="100%" alt="Paths of Light · 48 Mirror Puzzles (Free 3-Puzzle Demo)"></a><br>
<b><a href="https://fable52.games/play/paths-of-light-48-mirror-puzzles-free-3-puzzle-demo-cbeuuc">Paths of Light · 48 Mirror Puzzles (Free 3-Puzzle Demo)</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>点问号放下镜子，旋转它直到光束逐格弯折进发光圆环。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/paths-of-light-48-mirror-puzzles-free-3-puzzle-demo-cbeuuc">在线试玩</a> · <a href="https://acc-paths-of-light-demo.robedopera1.chatgpt.site/">作者演示站</a></sub><br>
<sub>感谢作者 ACC Digital Studio 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/cocoa-hop-free-edition-yxji4h"><img src="screenshots/196.jpg" width="100%" alt="Cocoa Hop — Free Edition"></a><br>
<b><a href="https://fable52.games/play/cocoa-hop-free-edition-yxji4h">Cocoa Hop — Free Edition</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>把巧克力伙伴拖上校车，让每组都坐进座位，共九关。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/cocoa-hop-free-edition-yxji4h">在线试玩</a> · <a href="https://play.blockpuzzletorture.space/cocoa-hop/">作者演示站</a></sub><br>
<sub>感谢作者 Block Puzzle Torture 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/starlight-route-mpo01b"><img src="screenshots/197.jpg" width="100%" alt="Starlight Route · 별빛 항로"></a><br>
<b><a href="https://fable52.games/play/starlight-route-mpo01b">Starlight Route · 별빛 항로</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>点一颗亮星，它与四邻一同翻转；五个关卡里用最少步数清空整片 5×5 星空。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/starlight-route-mpo01b">在线试玩</a> · <a href="https://starlight-route.inwardcanopy1.chatgpt.site/?src=aiarcade">作者演示站</a></sub><br>
<sub>感谢作者 NeurosamAI 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/rue-express-ilgyf8"><img src="screenshots/201.jpg" width="100%" alt="Rue Express"></a><br>
<b><a href="https://fable52.games/play/rue-express-ilgyf8">Rue Express</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 体量：7 KB · 游玩量：0</sub><br>
<sub>在 24 张法国街区地图送包裹：读法语方向、从快递员视角转向，再选对门。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/rue-express-ilgyf8">在线试玩</a> · <a href="https://github.com/levindong2026/parle-french-pronunciation-data/tree/main/docs/rue-express">作者演示站</a></sub><br>
<sub>感谢作者 Parle French Lab 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/ropebound"><img src="screenshots/221.jpg" width="100%" alt="Rope Bound · 绳界"></a><br>
<b><a href="https://fable52.games/play/ropebound">Rope Bound · 绳界</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>拖出一条发光轨迹，绕追猎你的光兽闭环把它们缝住，闯过四座不断坍塌的舞台。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/ropebound">在线试玩</a> · <a href="https://jerryliu369.github.io/43gg/?app=ropebound">作者演示站</a> · <a href="https://github.com/JerryLiu369/43gg">源码</a></sub><br>
<sub>感谢作者 @JerryLiu369 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/picwar-three-bosses-three-moves-jvvpfs"><img src="screenshots/236.jpg" width="100%" alt="PicWar: Three Bosses, Three Moves"></a><br>
<b><a href="https://fable52.games/play/picwar-three-bosses-three-moves-jvvpfs">PicWar: Three Bosses, Three Moves</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：4</sub><br>
<sub>一位关节如玻璃的青铜巨人；从二十四位神话英雄中挑一位，只用三招击败三名 Boss。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/picwar-three-bosses-three-moves-jvvpfs">在线试玩</a> · <a href="https://picwar.secondwindltd.xyz/arcade/play">作者演示站</a></sub><br>
<sub>感谢作者 PicWar Team / Second Wind Limited 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/seven-seconds-early-nsqdth"><img src="screenshots/245.jpg" width="100%" alt="Seven Seconds Early"></a><br>
<b><a href="https://fable52.games/play/seven-seconds-early-nsqdth">Seven Seconds Early</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：HTML · 体量：18 KB · 游玩量：0</sub><br>
<sub>两名玩家交换收音机日志与四盘磁带中的线索，合力还原一对父女最后的口哨二重奏。合作叙事解谜，已离线归档。</sub><br>
<sub><a href="games/245/">离线归档</a> · <a href="https://fable52.games/play/seven-seconds-early-nsqdth">在线试玩</a></sub><br>
<sub>感谢作者 DeolClick 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/pips-gift-hunt-3-riddles-e7kd9x"><img src="screenshots/247.jpg" width="100%" alt="Pip’s Gift Hunt – 3 Riddles"></a><br>
<b><a href="https://fable52.games/play/pips-gift-hunt-3-riddles-e7kd9x">Pip’s Gift Hunt – 3 Riddles</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：HTML · 体量：2.5 MB · 游玩量：0</sub><br>
<sub>和夜行邮递狐狸 Pip 一起解开三道图画谜题，集齐 F、O、X 三个字母，打开他的包裹。儿童解谜，已离线归档。</sub><br>
<sub><a href="games/247/">离线归档</a> · <a href="https://fable52.games/play/pips-gift-hunt-3-riddles-e7kd9x">在线试玩</a></sub><br>
<sub>感谢作者 Starwhisk Post 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/bellwater-last-crossing-edd9pb"><img src="screenshots/249.jpg" width="100%" alt="Bellwater: Last Crossing"></a><br>
<b><a href="https://fable52.games/play/bellwater-last-crossing-edd9pb">Bellwater: Last Crossing</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>提一盏灯笼穿越三块被洪水淹没的港口棋盘，水流箭头会把你多拖一格，一路走到灯塔。作者托管演示站，未公开独立源码。</sub><br>
<sub><a href="https://fable52.games/play/bellwater-last-crossing-edd9pb">在线试玩</a> · <a href="https://hardcoalgames.com/bellwater/">作者演示站</a></sub><br>
<sub>感谢作者 Hardcoal Games 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/luma-shoals-ptbbiq"><img src="screenshots/251.jpg" width="100%" alt="Luma Shoals"></a><br>
<b><a href="https://fable52.games/play/luma-shoals-ptbbiq">Luma Shoals</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>翻转镜子把灯塔光束弯折穿过网格，点亮 36 张海图上的每只浮标，另含每日谜题。作者托管演示站，未公开源码。</sub><br>
<sub><a href="https://fable52.games/play/luma-shoals-ptbbiq">在线试玩</a> · <a href="https://chilly-soul-q8pw.here.now/">作者演示站</a></sub><br>
<sub>感谢作者 Rivulamp 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/pinball-ricochet"><img src="screenshots/252.jpg" width="100%" alt="Pinball Ricochet"></a><br>
<b><a href="https://fable52.games/play/pinball-ricochet">Pinball Ricochet</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>新格调弹珠台解谜：在台面上任意后拉瞄准、松手发射，用标准杆数以内清掉每一处球洞，共九张台面。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/pinball-ricochet">在线试玩</a> · <a href="https://mehditalebi.dev/showcase/gemini-4-neon/pinball-ricochet/">作者演示站</a> · <a href="https://github.com/mehditalebidev/gemini-4-neon-showcase">源码</a></sub><br>
<sub>感谢作者 @mehditalebidev 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/signal-junction"><img src="screenshots/253.jpg" width="100%" alt="Signal Junction"></a><br>
<b><a href="https://fable52.games/play/signal-junction">Signal Junction</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>扳动编号开关、设好闭塞信号，让每列火车驶入对应颜色的站台；错三次就下班。铁路调度解谜，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/signal-junction">在线试玩</a> · <a href="https://mehditalebi.dev/showcase/gemini-4-neon/signal-junction/">作者演示站</a> · <a href="https://github.com/mehditalebidev/gemini-4-neon-showcase">源码</a></sub><br>
<sub>感谢作者 @mehditalebidev 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/silicon-breadboard"><img src="screenshots/254.jpg" width="100%" alt="Silicon Breadboard"></a><br>
<b><a href="https://fable52.games/play/silicon-breadboard">Silicon Breadboard</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>把逻辑门扣到面包板上、接好引脚，从非门到三位偶校验电路完成八张真值表，尽量用最少的门通过。电路解谜，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/silicon-breadboard">在线试玩</a> · <a href="https://mehditalebi.dev/showcase/gemini-4-neon/silicon-breadboard/">作者演示站</a> · <a href="https://github.com/mehditalebidev/gemini-4-neon-showcase">源码</a></sub><br>
<sub>感谢作者 @mehditalebidev 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/prism-relay"><img src="screenshots/255.jpg" width="100%" alt="Prism Relay"></a><br>
<b><a href="https://fable52.games/play/prism-relay">Prism Relay</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>在十条光轨上摆放镜子、分光镜、棱镜与滤镜，把红绿蓝三色光束在标准步数内引入每一块目标晶体。光学解谜，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/prism-relay">在线试玩</a> · <a href="https://mehditalebi.dev/showcase/gemini-4-neon/prism-relay/">作者演示站</a> · <a href="https://github.com/mehditalebidev/gemini-4-neon-showcase">源码</a></sub><br>
<sub>感谢作者 @mehditalebidev 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/snapwreck-azbgei"><img src="screenshots/269.jpg" width="100%" alt="Snapwreck"></a><br>
<b><a href="https://fable52.games/play/snapwreck-azbgei">Snapwreck</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：HTML · 体量：685 KB · 游玩量：5</sub><br>
<sub>把咧嘴笑的破坏球砸向九座破破烂烂的机器塔，崩断支撑、再把球拉回来触发连锁反应。物理破坏解谜，已离线归档。</sub><br>
<sub><a href="games/269/">离线归档</a> · <a href="https://fable52.games/play/snapwreck-azbgei">在线试玩</a></sub><br>
<sub>感谢作者 Starwhisk Post 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/sand-vault"><img src="screenshots/274.jpg" width="100%" alt="Sand Vault · 黄沙宝库"></a><br>
<b><a href="https://fable52.games/play/sand-vault">Sand Vault · 黄沙宝库</a></b><br>
<sub>类别：解谜 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：0</sub><br>
<sub>WindArt 十二款口袋街机卡带之一：沙迷宫，方向键走走廊寻找宝石。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/sand-vault">在线试玩</a> · <a href="https://tingfeng347.github.io/windart/?demo=arcade">作者演示站</a> · <a href="https://github.com/tingfeng347/windart">源码</a></sub><br>
<sub>感谢作者 @tingfeng347 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/neon-maze"><img src="screenshots/282.jpg" width="100%" alt="Neon Maze · 霓虹迷宫"></a><br>
<b><a href="https://fable52.games/play/neon-maze">Neon Maze · 霓虹迷宫</a></b><br>
<sub>类别：解谜 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：0</sub><br>
<sub>WindArt 十二款口袋街机卡带之一：迷宫追逐，方向键转弯、A 冲刺，吃掉粉色格子反转追逐关系。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/neon-maze">在线试玩</a> · <a href="https://tingfeng347.github.io/windart/?demo=arcade">作者演示站</a> · <a href="https://github.com/tingfeng347/windart">源码</a></sub><br>
<sub>感谢作者 @tingfeng347 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/winter-haven"><img src="screenshots/294.jpg" width="100%" alt="雪栖小镇 · Winter Haven"></a><br>
<b><a href="https://fable52.games/play/winter-haven">雪栖小镇 · Winter Haven</a></b><br>
<sub>类别：解谜 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：0</sub><br>
<sub>亲手转动一座雪景小岛微缩模型，在黄昏、月光与极光之间切换，找出八处隐藏奇观。解谜，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/winter-haven">在线试玩</a> · <a href="https://3496669617-code.github.io/winter-haven-gpt/">作者演示站</a> · <a href="https://github.com/3496669617-code/winter-haven-gpt">源码</a></sub><br>
<sub>感谢作者 @3496669617-code 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/housemouse"><img src="screenshots/295.jpg" width="100%" alt="Housemouse"></a><br>
<b><a href="https://fable52.games/play/housemouse">Housemouse</a></b><br>
<sub>类别：解谜 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：0</sub><br>
<sub>在 3D 房子里缩到老鼠大小，循着失窃八音盒的故事，钻过地板下的密道。解谜，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/housemouse">在线试玩</a> · <a href="https://andeplane.github.io/demos/housemouse/">作者演示站</a> · <a href="https://github.com/andeplane/housemouse">源码</a></sub><br>
<sub>感谢作者 @andeplane 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/moonwake"><img src="screenshots/296.jpg" width="100%" alt="Moonwake · 달고래의 바다"></a><br>
<b><a href="https://fable52.games/play/moonwake">Moonwake · 달고래의 바다</a></b><br>
<sub>类别：解谜 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：0</sub><br>
<sub>划小船穿行三座韩国小岛，每座点亮一盏灯，把夜海中的月鲸唤醒。解谜，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/moonwake">在线试玩</a> · <a href="https://wing0828.github.io/moonwake/">作者演示站</a> · <a href="https://github.com/wing0828/moonwake">源码</a></sub><br>
<sub>感谢作者 @wing0828 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/the-ninth-shop"><img src="screenshots/299.jpg" width="100%" alt="The Ninth Shop · 第九间商店"></a><br>
<b><a href="https://fable52.games/play/the-ninth-shop">The Ninth Shop · 第九间商店</a></b><br>
<sub>类别：解谜 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：0</sub><br>
<sub>黄昏走进被雨洗过的东京商店街，逛进八家开门店铺，找出第九家藏在哪。第一人称解谜，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/the-ninth-shop">在线试玩</a> · <a href="https://yuanaruru.com/the-ninth-shop/">作者演示站</a> · <a href="https://github.com/workingyuanyuan/the-ninth-shop">源码</a></sub><br>
<sub>感谢作者 @workingyuanyuan 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/bento-ferry-bwudzs"><img src="screenshots/302.jpg" width="100%" alt="Bento Ferry"></a><br>
<b><a href="https://fable52.games/play/bento-ferry-bwudzs">Bento Ferry</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：HTML · 体量：15 KB · 游玩量：0</sub><br>
<sub>把三文鱼、鸡蛋与手卷整齐码进十二个便当盒，不旋转拼片、不留一丝空隙的便当收纳解谜。</sub><br>
<sub><a href="games/302/">离线归档</a> · <a href="https://fable52.games/play/bento-ferry-bwudzs">在线试玩</a></sub><br>
<sub>感谢作者 Chirpdeck 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://github.com/soler-yang/kinship-lab"><img src="screenshots/304.jpg" width="100%" alt="Kinship Lab"></a><br>
<b><a href="https://github.com/soler-yang/kinship-lab">Kinship Lab</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：HTML</sub><br>
<sub>六道动物分类小谜题：选出同科或同属的另一种动物，对照解析再作答；纯内联单文件，可离线运行，支持鼠标、触屏与键盘。源码已开源。</sub><br>
<sub><a href="games/304/">离线归档</a> · <a href="https://github.com/soler-yang/kinship-lab">在线试玩</a> · <a href="https://github.com/soler-yang/kinship-lab">源码</a></sub><br>
<sub>感谢作者 @soler-yang 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://puzzlefern.com/"><img src="screenshots/305.jpg" width="100%" alt="Puzzle Fern"></a><br>
<b><a href="https://puzzlefern.com/">Puzzle Fern</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>26 款纯前端逻辑/数字/图形/寻词/地理游戏合集（杀手数独、Nonogram、Hashi、水排序、熄灯、Slitherlink 等），含每日挑战与四语种；作者另开源零依赖 JS 求解器。</sub><br>
<sub><a href="https://puzzlefern.com/">在线试玩</a></sub><br>
<sub>感谢作者 soler-yang 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://blockpuzzle-torture.online/"><img src="screenshots/308.jpg" width="100%" alt="Block Puzzle Torture"></a><br>
<b><a href="https://blockpuzzle-torture.online/">Block Puzzle Torture</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>3D 多联方块拼图：把会动的方块摆进 4×4 到 7×7 的木盘，多余的哭脸方块丢进垃圾桶，卡死的形状还能用剪刀沿格缝剪开；48 个手工关卡加无限随机关，手机端也可玩。</sub><br>
<sub><a href="https://blockpuzzle-torture.online/">在线试玩</a></sub><br>
<sub>感谢作者 Block Puzzle Torture 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://spareround.deed.page/"><img src="screenshots/310.jpg" width="100%" alt="Hidden States"></a><br>
<b><a href="https://spareround.deed.page/">Hidden States</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>每日三线索字谜：每个句子的词与词之间藏着一个美国州名，连读空格把它找出来；免费即玩，无需下载。</sub><br>
<sub><a href="https://spareround.deed.page/">在线试玩</a></sub><br>
<sub>感谢作者 Spare Round Studio 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://reveal.calmcolors.app/play/"><img src="screenshots/311.jpg" width="100%" alt="Calm Colors: Color Reveal"></a><br>
<b><a href="https://reveal.calmcolors.app/play/">Calm Colors: Color Reveal</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>按数字填色，逐块揭开三张隐藏图画，一边上色一边猜它画的是什么；放松向涂色小品，手机端亦可游玩。</sub><br>
<sub><a href="https://reveal.calmcolors.app/play/">在线试玩</a></sub><br>
<sub>感谢作者 Calm Colors 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://oz.creatorscut.org/"><img src="screenshots/313.jpg" width="100%" alt="Oz: The Road Home"></a><br>
<b><a href="https://oz.creatorscut.org/">Oz: The Road Home</a></b><br>
<sub>类别：解谜 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>九章互动叙事绿野仙踪：救下托托、转动黄砖路，跟随发光的音符一路回家；3D 绘本解谜，支持中英双语。</sub><br>
<sub><a href="https://oz.creatorscut.org/">在线试玩</a></sub><br>
<sub>感谢作者 Villanelle Studio 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://peterpan.creatorscut.org/"><img src="screenshots/315.jpg" width="100%" alt="Peter Pan: The Thread to Neverland"></a><br>
<b><a href="https://peterpan.creatorscut.org/">Peter Pan: The Thread to Neverland</a></b><br>
<sub>类别：解谜 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>跟随彼得·潘走过九章绘本故事：缝回他的影子、追逐蓝星，操控飞行轨迹得分；3D 叙事解谜。</sub><br>
<sub><a href="https://peterpan.creatorscut.org/">在线试玩</a></sub><br>
<sub>感谢作者 Villanelle Studio 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/find-the-usb"><img src="screenshots/324.jpg" width="100%" alt="Find the USB Before the Demo"></a><br>
<b><a href="https://fable52.games/play/find-the-usb">Find the USB Before the Demo</a></b><br>
<sub>类别：解谜 · 技术：原生 WebGL · 语言：JavaScript</sub><br>
<sub>在阿拉木图两层联合办公空间与街巷间搜寻丢失的 U 盘，循着咖啡馆小票与纸迹一路追查；第一人称侦探寻物。</sub><br>
<sub><a href="https://fable52.games/play/find-the-usb">在线试玩</a> · <a href="https://nuromirzak.github.io/find-the-usb/">作者演示站</a> · <a href="https://github.com/nuromirzak/find-the-usb">源码</a></sub><br>
<sub>感谢作者 @nuromirzak 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/hide-and-seek-room-c"><img src="screenshots/328.jpg" width="100%" alt="Hide and Seek · Room C (The Postmaster's Study)"></a><br>
<b><a href="https://fable52.games/play/hide-and-seek-room-c">Hide and Seek · Room C (The Postmaster's Study)</a></b><br>
<sub>类别：解谜 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>在 Gemini 4 Neon 搭建的 3D 书房里拖动视角、点击拾取，藏起的金钥匙等你找到；隐藏物件实验小品。</sub><br>
<sub><a href="https://fable52.games/play/hide-and-seek-room-c">在线试玩</a> · <a href="https://cagrikacmaz.github.io/opus-5-6-vs-gpt-6-3-astra-vs-gemini-4-neon-hide-and-seek/rooms/room-c/">作者演示站</a> · <a href="https://github.com/cagrikacmaz/opus-5-6-vs-gpt-6-3-astra-vs-gemini-4-neon-hide-and-seek">源码</a></sub><br>
<sub>感谢作者 @cagrikacmaz 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/hide-and-seek-room-b"><img src="screenshots/329.jpg" width="100%" alt="Hide and Seek · Room B (Bathysphere No. 07)"></a><br>
<b><a href="https://fable52.games/play/hide-and-seek-room-b">Hide and Seek · Room B (Bathysphere No. 07)</a></b><br>
<sub>类别：解谜 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>在 GPT-6.3 Astra 搭建的 3D 潜水舱内环顾四周、点击隐藏的金钥匙，再看看自己用时多久；隐藏物件实验小品。</sub><br>
<sub><a href="https://fable52.games/play/hide-and-seek-room-b">在线试玩</a> · <a href="https://cagrikacmaz.github.io/opus-5-6-vs-gpt-6-3-astra-vs-gemini-4-neon-hide-and-seek/rooms/room-b/">作者演示站</a> · <a href="https://github.com/cagrikacmaz/opus-5-6-vs-gpt-6-3-astra-vs-gemini-4-neon-hide-and-seek">源码</a></sub><br>
<sub>感谢作者 @cagrikacmaz 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/plip"><img src="screenshots/330.jpg" width="100%" alt="Plip"></a><br>
<b><a href="https://fable52.games/play/plip">Plip</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>倾斜草地把软乎乎的橙色团子滚到旗帜前，靠凸起、分身与聚拢通过十二关；重力倾斜物理平台。</sub><br>
<sub><a href="https://fable52.games/play/plip">在线试玩</a> · <a href="https://ololo-dev.github.io/jelly-tilt-gemini-4-neon/">作者演示站</a> · <a href="https://github.com/ololo-dev/jelly-tilt-gemini-4-neon">源码</a></sub><br>
<sub>感谢作者 @ololo-dev 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/dollop"><img src="screenshots/331.jpg" width="100%" alt="Dollop"></a><br>
<b><a href="https://fable52.games/play/dollop">Dollop</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>倾斜整个世界把果酱团子滚进旗帜，蹭地起跳、分身或聚拢团子，闯过十二幅手绘关卡；重力倾斜物理平台。</sub><br>
<sub><a href="https://fable52.games/play/dollop">在线试玩</a> · <a href="https://ololo-dev.github.io/jelly-tilt-fable-5-2/">作者演示站</a> · <a href="https://github.com/ololo-dev/jelly-tilt-fable-5-2">源码</a></sub><br>
<sub>感谢作者 @ololo-dev 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/particularly-greedy-snake"><img src="screenshots/354.jpg" width="100%" alt="Particularly Greedy Snake"></a><br>
<b><a href="https://fable52.games/play/particularly-greedy-snake">Particularly Greedy Snake</a></b><br>
<sub>类别：解谜 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>一条贪吃蛇穿行粒子物理标准模型的相互作用顶点，在四个章节里凑齐光子与电子分支；科普解谜小品。</sub><br>
<sub><a href="https://fable52.games/play/particularly-greedy-snake">在线试玩</a> · <a href="https://prbbing.github.io/GreedySnake/">作者演示站</a> · <a href="https://github.com/prbbing/GreedySnake">源码</a></sub><br>
<sub>感谢作者 @prbbing 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/ceba"><img src="screenshots/418.jpg" width="100%" alt="CEBA · El mundo de siete capas"></a><br>
<b><a href="https://fable52.games/play/ceba">CEBA · El mundo de siete capas</a></b><br>
<sub>类别：解谜 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>扮演一颗甜洋葱闯入七层 picoCAD 低模世界：剥去图层解谜、挥舞叶片，找出十二颗隐藏金种子；3D 冒险解谜。</sub><br>
<sub><a href="https://fable52.games/play/ceba">在线试玩</a> · <a href="https://gavilanbe.github.io/ceba/">作者演示站</a> · <a href="https://github.com/gavilanbe/ceba">源码</a></sub><br>
<sub>感谢作者 @gavilanbe 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/domino-composer-remix"><img src="screenshots/422.jpg" width="100%" alt="Domino Composer Remix · GPT-6.3 Astra remix"></a><br>
<b><a href="https://fable52.games/play/domino-composer-remix">Domino Composer Remix · GPT-6.3 Astra remix</a></b><br>
<sub>类别：解谜 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>画出多米诺骨牌的倾倒轨迹，让连锁倒塌奏出旋律；在六个关卡里触发四种机关，还能挑战用更少骨牌完成同一解答。3D 物理加音乐的骨牌解谜，繁体中文界面。</sub><br>
<sub><a href="https://fable52.games/play/domino-composer-remix">在线试玩</a> · <a href="https://emilyduet.github.io/game-remix/games/domino-music/">作者演示站</a> · <a href="https://github.com/emilyduet/game-remix">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/arrow-escape-remix"><img src="screenshots/423.jpg" width="100%" alt="Arrow Escape Remix · GPT-6.3 Astra remix"></a><br>
<b><a href="https://fable52.games/play/arrow-escape-remix">Arrow Escape Remix · GPT-6.3 Astra remix</a></b><br>
<sub>类别：解谜 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>为纠缠成一团的箭头网格找出正确的发射顺序，让每支箭都能无障碍飞出；含 20 个可解关卡与带连击计分的每日谜题，手机也能玩。</sub><br>
<sub><a href="https://fable52.games/play/arrow-escape-remix">在线试玩</a> · <a href="https://emilyduet.github.io/game-remix/games/arrow/">作者演示站</a> · <a href="https://github.com/emilyduet/game-remix">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/one-stroke-draw-remix"><img src="screenshots/438.jpg" width="100%" alt="One-Stroke Draw Remix · GPT-6.3 Astra remix"></a><br>
<b><a href="https://fable52.games/play/one-stroke-draw-remix">One-Stroke Draw Remix · GPT-6.3 Astra remix</a></b><br>
<sub>类别：解谜 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>在笔记本纸页上画一条线，它会变成有物理质感的实物，帮小橘子越过障碍抵达旗帜；共 14 关，一笔画成的物理画线解谜。</sub><br>
<sub><a href="https://fable52.games/play/one-stroke-draw-remix">在线试玩</a> · <a href="https://emilyduet.github.io/game-remix/games/draw/">作者演示站</a> · <a href="https://github.com/emilyduet/game-remix">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/bus-jam-remix"><img src="screenshots/439.jpg" width="100%" alt="Bus Jam Remix · GPT-6.3 Astra remix"></a><br>
<b><a href="https://fable52.games/play/bus-jam-remix">Bus Jam Remix · GPT-6.3 Astra remix</a></b><br>
<sub>类别：解谜 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>理顺拥堵的公交场站：让等待的公交车按正确顺序进站接客，一次装满多辆可触发连击印章；3D 公交调度排序解谜，含每日路线。</sub><br>
<sub><a href="https://fable52.games/play/bus-jam-remix">在线试玩</a> · <a href="https://emilyduet.github.io/game-remix/games/bus/">作者演示站</a> · <a href="https://github.com/emilyduet/game-remix">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/block-fill-remix"><img src="screenshots/440.jpg" width="100%" alt="Block Fill Remix · GPT-6.3 Astra remix"></a><br>
<b><a href="https://fable52.games/play/block-fill-remix">Block Fill Remix · GPT-6.3 Astra remix</a></b><br>
<sub>类别：解谜 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>把果冻糖果塞进巧克力模具填满整行来消除，连锁叠出高分；每天还有固定的 30 块棋盘挑战，轻松上手的方块填充解谜。</sub><br>
<sub><a href="https://fable52.games/play/block-fill-remix">在线试玩</a> · <a href="https://emilyduet.github.io/game-remix/games/block/">作者演示站</a> · <a href="https://github.com/emilyduet/game-remix">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/wind-up-penguins-bgd6qw"><img src="screenshots/465.jpg" width="100%" alt="Wind-Up Penguins"></a><br>
<b><a href="https://fable52.games/play/wind-up-penguins-bgd6qw">Wind-Up Penguins</a></b><br>
<sub>类别：解谜 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>3D 逻辑解谜：拖动给发条企鹅画一条十秒行走路线，让它走到铃铛处，路上的珠子标记每秒位置；十秒后企鹅会永远睡着，但睡着的企鹅能填坑、压住按钮、挡住传送带，是解谜的关键。共十关带星级、选关页和进度存档，通关结局会展示你用过的所有企鹅；铃铛响起时所有企鹅醒来跳舞。three.js 绘制 3D 场景，托管在 itch.io。</sub><br>
<sub><a href="https://fable52.games/play/wind-up-penguins-bgd6qw">在线试玩</a> · <a href="https://nervousmachine.itch.io/wind-up-penguins">作者演示站</a></sub><br>
<sub>感谢作者 nervousmachine 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/stuck-up-zhc04v"><img src="screenshots/468.jpg" width="100%" alt="Stuck Up"></a><br>
<b><a href="https://fable52.games/play/stuck-up-zhc04v">Stuck Up</a></b><br>
<sub>类别：解谜 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>弹弓物理攀爬解谜：高墙顶端有一块蛋糕，你只有一把小熊软糖当弹药，每次尝试给六只，粘在墙上的软糖会一直保留，于是失败的落点会变成下一次的台阶。墙面有抓不住的光木板和能粘住的粉色果酱，还有气球、软垫、秋千能把落地的软糖再送高约十米，高处加入冰面、热管道、风扇、窄缝、猫爪和黑夜区；四次尝试内通关得金牌、六次银牌、十次铜牌，进度存浏览器。2D 画面与音效均由代码生成、无广告无联网，托管在 itch.io。</sub><br>
<sub><a href="https://fable52.games/play/stuck-up-zhc04v">在线试玩</a> · <a href="https://nervousmachine.itch.io/stuck-up">作者演示站</a></sub><br>
<sub>感谢作者 nervousmachine 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/kiri-no-bus"><img src="screenshots/478.jpg" width="100%" alt="霧のバス (Opus 5.6)"></a><br>
<b><a href="https://fable52.games/play/kiri-no-bus">霧のバス (Opus 5.6)</a></b><br>
<sub>类别：解谜 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>雾夜末班巴士的检票解谜：一个按键守住整趟车，12 站里不断有乘客上门，要凭三条规则判断雾中的身影是人还是怪物——身体不成人形、携带利刃、或被活物附身；面具、布偶装和包裹严实的人都算人类。从第 7 站起，带绿色标记的是已登记乘客可以上车，但携带利刃者除外；部分站点会连续来两位乘客。鼠标点击、Space 或 Enter 关门，M 静音。Canvas 2D 实现、MIT 许可，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/kiri-no-bus">在线试玩</a> · <a href="https://satsuki-c6s.github.io/ai-made-games/bus/opus/">作者演示站</a> · <a href="https://github.com/satsuki-c6s/ai-made-games">源码</a></sub><br>
<sub>感谢作者 @satsuki-c6s 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/untie-2027-my5loq"><img src="screenshots/487.jpg" width="100%" alt="Untie 2027"></a><br>
<b><a href="https://fable52.games/play/untie-2027-my5loq">Untie 2027</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>跨年主题的箭头抽线解谜：20 根彩色箭头线互相阻挡，沿箭头尖端方向找出到边缘畅通的出口，把挡路的线一根根抽出，逐步点亮 2027 四个数字。可挑战 27 秒内完成（27 秒只是挑战目标、不是倒计时），通关后还能把一句新年祝福藏进谜题发给朋友，祝福为可选环节；被挡住的线会弹回且不扣生命，灯泡可提示一步。点击或轻触抽线，也支持方向键选择、Enter 抽出，手机竖屏带触屏按键。原生 JavaScript（SVG 绘制）实现、音画代码生成，Volimbo 用 Claude Opus 5.6 制作，托管在作者站点 volimbo.com，未公开源码。</sub><br>
<sub><a href="https://fable52.games/play/untie-2027-my5loq">在线试玩</a> · <a href="https://volimbo.yowyo.dev/2027?s=aiarcade&view=game">作者演示站</a></sub><br>
<sub>感谢作者 Volimbo 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/trunk-full-of-friends-elephant-game-zcxwet"><img src="screenshots/488.jpg" width="100%" alt="Trunk Full of Friends: Elephant Game"></a><br>
<b><a href="https://fable52.games/play/trunk-full-of-friends-elephant-game-zcxwet">Trunk Full of Friends: Elephant Game</a></b><br>
<sub>类别：解谜 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>单指瞄准弹射解谜：按住场景里的物品让小象用长鼻吸满，按住时移动鼠标或手指调整方向，松手把物品弹射出去，送到对应的动物朋友手里；吸得太久小象会打喷嚏，本次尝试作废但可立刻重来。十二个关卡分布在草地、海滩与夜晚三个世界，最后还有一场终章，一发命中即可获得金牌，通关后能从关卡列表重玩刷金牌。鼠标或单指按住吸起、移动瞄准、松手发射，M 键或喇叭按钮开关声音，手机竖屏可触屏游玩。2D 画面与音效均由代码生成，作者 nervousmachine 用 Claude Opus 5.6 在 Claude Code 中完成，托管在 itch.io（站点禁止嵌入，需新标签页打开），无广告、内购或追踪。</sub><br>
<sub><a href="https://fable52.games/play/trunk-full-of-friends-elephant-game-zcxwet">在线试玩</a> · <a href="https://nervousmachine.itch.io/trunk-full-of-friends">作者演示站</a></sub><br>
<sub>感谢作者 nervousmachine 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/paper-blocks-xrneen"><img src="screenshots/489.jpg" width="100%" alt="Paper Blocks"></a><br>
<b><a href="https://fable52.games/play/paper-blocks-xrneen">Paper Blocks</a></b><br>
<sub>类别：解谜 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>折纸主题的消行方块解谜：从候选纸块中选一块拖进棋盘空格，也可以先点纸块再点目标位置；填满任意一整行或一整列就会消除，并放飞被困在该线或该列上的小风筝。放置前要先确认剩余空格能容纳下一块，首关用三格横向纸块即可上手，作者站点标注共 200 关。支持 1、2、3 键选择纸块，方向键移动、Enter 放置，手机触屏可玩、横竖屏皆可。Canvas 2D 绘制、音画由代码生成，Volimbo 用 Claude Opus 5.6 制作，托管在作者站点 volimbo.com，未公开源码。</sub><br>
<sub><a href="https://fable52.games/play/paper-blocks-xrneen">在线试玩</a> · <a href="https://volimbo.yowyo.dev/paper-blocks/?s=aiarcade&view=game">作者演示站</a></sub><br>
<sub>感谢作者 Volimbo 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/arrow-knot-l4ffnj"><img src="screenshots/490.jpg" width="100%" alt="Arrow Knot"></a><br>
<b><a href="https://fable52.games/play/arrow-knot-l4ffnj">Arrow Knot</a></b><br>
<sub>类别：解谜 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>针线布主题的箭头抽线解谜：把针线布当成棋盘，沿箭头尖端所指方向抽出前方到边缘没有阻挡的彩色编织线，判断关键是箭头朝向而不是线条弯曲的形状；每抽出一根就为其他线腾出空间，逐步揭开布面下藏着的刺绣图案。作者介绍共 300 关，第一关从三根彩线开始，卡住时可用灯泡提示，界面另有剪刀和重开按钮。点击或轻触抽线，也支持方向键选择、Enter 抽出、H 键提示，手机横竖屏均可触屏游玩。Canvas 2D 绘制、音画代码生成，Volimbo 用 Claude Opus 5.6 制作，托管在作者站点 volimbo.com，未公开源码。</sub><br>
<sub><a href="https://fable52.games/play/arrow-knot-l4ffnj">在线试玩</a> · <a href="https://volimbo.yowyo.dev/arrow-knot/?s=aiarcade&view=game">作者演示站</a></sub><br>
<sub>感谢作者 Volimbo 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/snow-slab-roof-snow-removal-vmh1ok"><img src="screenshots/491.jpg" width="100%" alt="Snow Slab: Roof Snow Removal"></a><br>
<b><a href="https://fable52.games/play/snow-slab-roof-snow-removal-vmh1ok">Snow Slab: Roof Snow Removal</a></b><br>
<sub>类别：解谜 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>雪夜屋顶物理切割谜题：在积雪屋顶上画一条切口，线以下的雪会作为一整块重物垂直落下，砸向下方目标；画完后可以先按住让雪块悬在半空、微调对准再松手，雪块只会垂直下落，切口位置和形状决定成败。一个雪夜共十一个场景并含最终章——埋掉按喇叭的汽车、别吵醒睡着的猫、打断雪轨、拼出会走路的雪人、公平对待两只嫉妒的狗、用跷跷板把奶奶送上去、帮助两位音乐家、给发抖的小狗盖雪、装运经过的企鹅列车、把雪球滚下坡等。每关最多三颗星：达成下方愿望、切口不超出剪刀标示范围、不砸到任何人，地图界面可随时重玩补星。鼠标或单指拖动画线，按住悬挂、松手释放，M 键或喇叭按钮静音。2D 画面与音效均由代码生成，作者 nervousmachine 用 Claude Opus 5.6 在 Claude Code 中完成，托管在 itch.io（站点禁止嵌入，需新标签页打开），无广告、内购或追踪。</sub><br>
<sub><a href="https://fable52.games/play/snow-slab-roof-snow-removal-vmh1ok">在线试玩</a> · <a href="https://nervousmachine.itch.io/snow-slab">作者演示站</a></sub><br>
<sub>感谢作者 nervousmachine 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/almost-untied-wrkwkg"><img src="screenshots/492.jpg" width="100%" alt="Almost Untied"></a><br>
<b><a href="https://fable52.games/play/almost-untied-wrkwkg">Almost Untied</a></b><br>
<sub>类别：解谜 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>一款故意做成无限循环的箭头抽线小谜题：抽出一根路径畅通的箭头线后棋盘会重新排列，但数一数，剩下的线条永远是 12 根——这不是故障，而是设计好的恶作剧式循环。沿箭头尖端方向找到畅通出口，抽出后重新观察棋盘寻找下一根即可；它没有关卡、没有胜利终点，随时停下都可以，适合随手解闷。点击或轻触抽线，也支持方向键选择、Enter 抽出，手机竖屏带触屏按键。原生 JavaScript（SVG 绘制）实现、音画代码生成，Volimbo 用 Claude Opus 5.6 制作，托管在作者站点 volimbo.com，未公开源码。</sub><br>
<sub><a href="https://fable52.games/play/almost-untied-wrkwkg">在线试玩</a> · <a href="https://volimbo.yowyo.dev/almost?s=aiarcade&view=game">作者演示站</a></sub><br>
<sub>感谢作者 Volimbo 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/the-last-supper"><img src="screenshots/502.jpg" width="100%" alt="The Last Supper"></a><br>
<b><a href="https://fable52.games/play/the-last-supper">The Last Supper</a></b><br>
<sub>类别：解谜 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>以达·芬奇名画《最后的晚餐》为蓝本的 3D 解谜：先拖动画中门徒摆出原作姿势，挪动一人会牵动另一人的手势，画面分四组（GROUP I OF IV）并给出参考草图与门徒姓名；随后走过耶路撒冷的一天，在井边打水、摆好餐桌，并尝试唤醒园中的三位门徒。支持鼠标、触屏与键盘，成品为单个 index.html 可离线运行。人物、房间与城镇都由 JavaScript 与 three.js 程序化构建，没有导入 3D 模型，室内间接光由 Colab T4 上的 PyTorch 脚本预计算；声音混合 18 段 Freesound CC0 录音与 Web Audio 合成音效。制作由 GPT-6.3 Astra 在 Codex 中多轮主导，Claude Opus 5.6 提供创意反馈与评审，Gemini 4 Neon 负责把录音与合成音效混合，作者 novagwamrtx-hub，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/the-last-supper">在线试玩</a> · <a href="https://the-last-supper.gwamrtx.chatgpt.site">作者演示站</a> · <a href="https://github.com/novagwamrtx-hub/the-last-supper">源码</a></sub><br>
<sub>感谢作者 @novagwamrtx-hub 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/perigee"><img src="screenshots/514.jpg" width="100%" alt="Perigee"></a><br>
<b><a href="https://fable52.games/play/perigee">Perigee</a></b><br>
<sub>类别：解谜 · 技术：原生 WebGL · 语言：JavaScript</sub><br>
<sub>十三章潮汐主题的氛围解谜，你扮演月亮：除了下方小行星上的海，你什么也碰不到——所站之处海水立起，天边海水落下，道路便从海里露出；指向某地，只要路是干的，提灯人艾芭就会走过去，从七岁陪你走到八十一岁。游戏使用真实潮汐，没有计时、分数与 Game Over，作者估计一小时以内可通关。章节包括 The Low Road（退开让路浮出）、The Boat（这次需要涨潮）、The Whale（鲸游向你站的位置）、The Night Garden（桥只在你正下方打开）、The Frozen Sea（水冻结在你留下的高度）、Noon、Two Lanterns 与 High Water 等。移动月亮改变潮汐隆起、指向地点让艾芭沿干路前行，先调好潮位再指路。这是作者测试 Claude Opus 5.6 独立能力的作品：只给一条笼统需求，类型、故事、引擎与美术全交给模型，整次运行耗时 56 小时（2026 年 12 月 23 至 26 日）、24431 次响应、12 轮共 184 个智能体、44286 次工具调用，代码为 15730 行 TypeScript、C 与测试工具、共 124 次提交，原生 WebGL 实现，作者 Natenc12，MIT 许可，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/perigee">在线试玩</a> · <a href="https://natenc12.github.io/perigee/">作者演示站</a> · <a href="https://github.com/Natenc12/perigee">源码</a></sub><br>
<sub>感谢作者 @Natenc12 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/the-city-that-forgot-your-name"><img src="screenshots/516.jpg" width="100%" alt="The City That Forgot Your Name"></a><br>
<b><a href="https://fable52.games/play/the-city-that-forgot-your-name">The City That Forgot Your Name</a></b><br>
<sub>类别：解谜 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>把观察变成法律的霓虹 3D 潜行解谜：目击者观察你的行动，城市便生成一段关于你的假记忆，你要利用这些记忆打开路径、在 60 秒循环结束前抵达中央高塔。点击 Enter the District 后用 WASD 或方向键移动，寻找青色 WITNESS 标记，让目击者观察你以制造城市记忆；至少教会城市三段记忆，再赶到发光高塔。换一条路线或移动风格重玩，会造出不同的身份。按住鼠标右键进入指针锁定视角，左键选择目击者，R 重开；移动端提供屏幕方向键，并支持音频开关、减少动态效果与高对比度模式；可选排行榜接口为 Vercel/Postgres 预留，未连接数据库时用本地存档照常可玩。画面、灯光、动画、音频与逻辑均为原创 HTML/CSS/JS，three.js 从 jsDelivr 加载，未使用外部图片、音乐或角色。为 Astra 6.3 Game Builders Challenge 制作，作者 samriddha0207 借助 GPT-6.3 Astra 完成，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/the-city-that-forgot-your-name">在线试玩</a> · <a href="https://the-city-that-forgot-your-name.vercel.app">作者演示站</a> · <a href="https://github.com/samriddha0207/the-city-that-forgot-your-name">源码</a></sub><br>
<sub>感谢作者 @samriddha0207 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/duckling-dash"><img src="screenshots/517.jpg" width="100%" alt="Duckling Dash"></a><br>
<b><a href="https://fable52.games/play/duckling-dash">Duckling Dash</a></b><br>
<sub>类别：解谜 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>单屏绳索物理谜题：在画面任意处拖动，引导小鸭伸长的脖子去够池水里的鱼，让脖子缠过木箱、避开两把旋转锯齿（半径 40 与 38），松手即缩回。脖子碰撞体按半径 10 像素向外扩展，只在墙体、两块 60×60 砖块和锯齿的凸角处折弯，可借木箱做支点绕开锯齿；界面提示 Drag the duck's head to the fish! 并记录步数，R 重开、M 开关声音。画布逻辑尺寸为 440×800，鱼位于坐标 (79, 530)。整个游戏完全由 GPT-6.3 Astra 在 GMI Cloud 上构建，提交记录包含复刻原始布局（池塘前墙、方形砖块、大锯齿）、单一正解与紧绷绳索绕块等迭代。作者 alisina-ai，Canvas 2D 单画布实现，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/duckling-dash">在线试玩</a> · <a href="https://duckling-dash.vercel.app">作者演示站</a> · <a href="https://github.com/alisina-ai/duckling-dash">源码</a></sub><br>
<sub>感谢作者 @alisina-ai 的开源分享</sub>
</td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="casual"></a>
## 休闲（90）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/becario-del-universo"><img src="screenshots/25.jpg" width="100%" alt="Becario del Universo"></a><br>
<b><a href="https://fable52.games/play/becario-del-universo">Becario del Universo</a></b><br>
<sub>类别：休闲 · 技术：原生 · 语言：HTML · 体量：48KB · 游玩量：43</sub><br>
<sub>老板去喝咖啡已经 138 亿年，你是撑着整个宇宙的无薪实习生：在手机或桌面应付一连串快节奏微任务。</sub><br>
<sub><a href="games/25/">离线归档</a> · <a href="https://fable52.games/play/becario-del-universo">在线试玩</a> · <a href="https://masugus.github.io/fable5.2-5min-game/">作者演示站</a> · <a href="https://github.com/masugus/fable5.2-5min-game">源码</a></sub><br>
<sub>感谢作者 @masugus 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/pelican-on-a-bike"><img src="screenshots/34.jpg" width="100%" alt="鹈鹕骑单车 · Pelican on a Bike"></a><br>
<b><a href="https://fable52.games/play/pelican-on-a-bike">鹈鹕骑单车 · Pelican on a Bike</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：HTML · 体量：799 KB</sub><br>
<sub>戴头盔、系红围巾的鹈鹕骑着复古单车沿海岸捕鱼，单提示生成的程序化休闲小品。</sub><br>
<sub><a href="https://fable52.games/play/pelican-on-a-bike">在线试玩</a> · <a href="https://lf3-static.bytednsdoc.com/obj/eden-cn/nulojnulwlo/pelican-bike/index.html">作者演示站</a> · <a href="https://github.com/riba2534/claude-opus-5-5-demo">源码</a></sub><br>
<sub>感谢作者 @riba2534 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/pon-to-mori-wa-tomoru"><img src="screenshots/50.jpg" width="100%" alt="ぽん、と森は灯る (Pon, the Forest Lights Up)"></a><br>
<b><a href="https://fable52.games/play/pon-to-mori-wa-tomoru">ぽん、と森は灯る (Pon, the Forest Lights Up)</a></b><br>
<sub>类别：休闲 · 技术：原生 JS · 语言：JavaScript · 游玩量：2</sub><br>
<sub>投掷孢子，落地处长出蘑菇，每朵新蘑菇又成为下一次的发射台；一路点亮幽暗森林，抵达大树。同属 ONE_PROMPT_WORLDS 开源系列。</sub><br>
<sub><a href="https://fable52.games/play/pon-to-mori-wa-tomoru">在线试玩</a> · <a href="https://shioa2006-game.github.io/ONE_PROMPT_WORLDS/game/index.html">作者演示站</a> · <a href="https://github.com/shioa2006-game/ONE_PROMPT_WORLDS">源码</a></sub><br>
<sub>感谢作者 @shioa2006-game 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/night-market-ring"><img src="screenshots/68.jpg" width="100%" alt="夜市套圈"></a><br>
<b><a href="https://fable52.games/play/night-market-ring">夜市套圈</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript · 游玩量：5</sub><br>
<sub>夜市套圈小品：十元十二圈，拖拽瞄准、松手抛出，套中什么就带走什么。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/night-market-ring">在线试玩</a> · <a href="https://zhgarylu.github.io/everyday-game/ring/">作者演示站</a> · <a href="https://github.com/zhgarylu/everyday-game">源码</a></sub><br>
<sub>感谢作者 @zhgarylu 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/matchmaking-corner"><img src="screenshots/69.jpg" width="100%" alt="相亲角速配"></a><br>
<b><a href="https://fable52.games/play/matchmaking-corner">相亲角速配</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript · 游玩量：5</sub><br>
<sub>相亲角速配：对照阿姨逐条念出的条件判断候选，全部满足就右滑，有一项不符就左滑。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/matchmaking-corner">在线试玩</a> · <a href="https://zhgarylu.github.io/everyday-game/match/">作者演示站</a> · <a href="https://github.com/zhgarylu/everyday-game">源码</a></sub><br>
<sub>感谢作者 @zhgarylu 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/moyu-master"><img src="screenshots/84.jpg" width="100%" alt="摸鱼大师"></a><br>
<b><a href="https://fable52.games/play/moyu-master">摸鱼大师</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript · 游玩量：8</sub><br>
<sub>办公室摸鱼小品：按住就是偷懒，松开立刻装忙；小心老板转身、摄像头亮红灯和 HR 路过。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/moyu-master">在线试玩</a> · <a href="https://zhgarylu.github.io/everyday-game/moyu/">作者演示站</a> · <a href="https://github.com/zhgarylu/everyday-game">源码</a></sub><br>
<sub>感谢作者 @zhgarylu 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/scrub-master"><img src="screenshots/87.jpg" width="100%" alt="搓澡大师"></a><br>
<b><a href="https://fable52.games/play/scrub-master">搓澡大师</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript · 游玩量：6</sub><br>
<sub>限时搓澡小品：赶时间给客人搓背，把污垢搓成一条条，避开发红的痛点，才能拿到小费。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/scrub-master">在线试玩</a> · <a href="https://zhgarylu.github.io/everyday-game/scrub/">作者演示站</a> · <a href="https://github.com/zhgarylu/everyday-game">源码</a></sub><br>
<sub>感谢作者 @zhgarylu 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/bubble-wrap"><img src="screenshots/88.jpg" width="100%" alt="捏泡泡纸"></a><br>
<b><a href="https://fable52.games/play/bubble-wrap">捏泡泡纸</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript · 游玩量：6</sub><br>
<sub>限时解压捏泡泡：金色泡泡加时，连成一片可连锁爆破，捏到臭泡泡则本局结束。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/bubble-wrap">在线试玩</a> · <a href="https://zhgarylu.github.io/everyday-game/pop/">作者演示站</a> · <a href="https://github.com/zhgarylu/everyday-game">源码</a></sub><br>
<sub>感谢作者 @zhgarylu 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/boo-mas"><img src="screenshots/100.jpg" width="100%" alt="Boo-mas"></a><br>
<b><a href="https://fable52.games/play/boo-mas">Boo-mas</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript · 游玩量：9</sub><br>
<sub>一只戴圣诞帽的小幽灵在雪花球星球上牵起彩灯：围成一个圈，圈内所有装饰便在午夜前一并点亮。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/boo-mas">在线试玩</a> · <a href="https://robinduckett.github.io/boo-mas/">作者演示站</a> · <a href="https://github.com/robinduckett/boo-mas">源码</a></sub><br>
<sub>感谢作者 @robinduckett 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/o-tannenbonk"><img src="screenshots/152.jpg" width="100%" alt="O Tannenbonk"></a><br>
<b><a href="https://fable52.games/play/o-tannenbonk">O Tannenbonk</a></b><br>
<sub>类别：休闲 · 技术：原生 JS · 语言：JavaScript · 游玩量：6</sub><br>
<sub>化身一只猫，攀上文字画成的圣诞树，在六十秒人类回家之前把装饰球全部扫落。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/o-tannenbonk">在线试玩</a> · <a href="https://gkapusta.github.io/advent-of-slop-09-feline-havoc/">作者演示站</a> · <a href="https://github.com/gkapusta/advent-of-slop-09-feline-havoc">源码</a></sub><br>
<sub>感谢作者 @gkapusta 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/pocketling-2"><img src="screenshots/153.jpg" width="100%" alt="Pocketling 2"></a><br>
<b><a href="https://fable52.games/play/pocketling-2">Pocketling 2</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript · 游玩量：8</sub><br>
<sub>把口袋宠物从 1 级养到 20 级，喂食、洗澡、陪它玩耍，再用配色、场景与小挂件装扮它的玩具。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/pocketling-2">在线试玩</a> · <a href="https://kevintngo.github.io/pocketling2/">作者演示站</a> · <a href="https://github.com/kevintngo/pocketling2">源码</a></sub><br>
<sub>感谢作者 @kevintngo 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/pocketling"><img src="screenshots/154.jpg" width="100%" alt="Pocketling"></a><br>
<b><a href="https://fable52.games/play/pocketling">Pocketling</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript · 游玩量：7</sub><br>
<sub>在钥匙扣玩具的小屏上孵化一只 Tumblenub，喂食、陪它玩球，再关灯哄它入睡。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/pocketling">在线试玩</a> · <a href="https://kevintngo.github.io/pocketling/">作者演示站</a> · <a href="https://github.com/kevintngo/pocketling">源码</a></sub><br>
<sub>感谢作者 @kevintngo 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/seven-lives"><img src="screenshots/155.jpg" width="100%" alt="Seven lives"></a><br>
<b><a href="https://fable52.games/play/seven-lives">Seven lives</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript · 游玩量：3</sub><br>
<sub>点选落点让猫纵身跃出，稳住旋转、四脚落地，在七次摔落之前撞倒全部 87 样东西。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/seven-lives">在线试玩</a> · <a href="https://bkotrys.github.io/advent-of-slop-09-feline-havoc/">作者演示站</a> · <a href="https://github.com/bkotrys/advent-of-slop-09-feline-havoc">源码</a></sub><br>
<sub>感谢作者 @bkotrys 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/fruit-blade"><img src="screenshots/160.jpg" width="100%" alt="Fruit Blade"></a><br>
<b><a href="https://fable52.games/play/fruit-blade">Fruit Blade</a></b><br>
<sub>类别：休闲 · 技术：原生 JS · 语言：JavaScript · 游玩量：19</sub><br>
<sub>在群马雨后的山路上凌空斩落水果，赶在黎明前点亮六盏灯笼，并每推进 217 米击败一名守卫。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/fruit-blade">在线试玩</a> · <a href="https://asv3nd3r.github.io/fruit-blade/?lang=en">作者演示站</a> · <a href="https://github.com/asv3nd3r/fruit-blade">源码</a></sub><br>
<sub>感谢作者 @asv3nd3r 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/star-cat-skatepark"><img src="screenshots/176.jpg" width="100%" alt="Star-Cat Skatepark"></a><br>
<b><a href="https://fable52.games/play/star-cat-skatepark">Star-Cat Skatepark</a></b><br>
<sub>类别：休闲 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>在卡通渲染的天台滑板场磨杆滑行，沿最佳路线收齐全部十八颗金星。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/star-cat-skatepark">在线试玩</a> · <a href="https://fanhhh1103.github.io/star-cat-skatepark/">作者演示站</a></sub><br>
<sub>感谢作者 fanhhh1103 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/ball-breakout-pick-your-colour-ko2xce"><img src="screenshots/189.jpg" width="100%" alt="Ball Breakout: Pick Your Colour"></a><br>
<b><a href="https://fable52.games/play/ball-breakout-pick-your-colour-ko2xce">Ball Breakout: Pick Your Colour</a></b><br>
<sub>类别：休闲 · 技术：原生 JS · 语言：HTML · 体量：19 KB · 游玩量：1</sub><br>
<sub>选青色或橙色，击碎砖块让球数翻倍，抢在对手之前把一颗球送过外墙。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="games/189/">离线归档</a> · <a href="https://fable52.games/play/ball-breakout-pick-your-colour-ko2xce">在线试玩</a></sub><br>
<sub>感谢作者 Mint Tree Studio 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/meridian-pinball-observatory-qmna36"><img src="screenshots/194.jpg" width="100%" alt="Meridian Pinball Observatory"></a><br>
<b><a href="https://fable52.games/play/meridian-pinball-observatory-qmna36">Meridian Pinball Observatory</a></b><br>
<sub>类别：休闲 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：0</sub><br>
<sub>把银球推上黄铜栏杆的弹珠台，在二十张星图间点亮红宝石穹顶与罗盘星。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/meridian-pinball-observatory-qmna36">在线试玩</a> · <a href="https://iluckyv.com/list/observatory-pinball/">作者演示站</a></sub><br>
<sub>感谢作者 MangoFun (iLuckyV edition) 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/cosmic-pinball"><img src="screenshots/205.jpg" width="100%" alt="Cosmic Pinball"></a><br>
<b><a href="https://fable52.games/play/cosmic-pinball">Cosmic Pinball</a></b><br>
<sub>类别：休闲 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：4</sub><br>
<sub>拉开弹珠推杆，保住三颗球不落下，点亮顶部三道闸门，把宇宙弹珠倍率逐级抬到 ×5。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/cosmic-pinball">在线试玩</a> · <a href="https://techkwon.github.io/gpt63-oneshot-bench/results/pinball/">作者演示站</a> · <a href="https://github.com/techkwon/gpt63-oneshot-bench">源码</a></sub><br>
<sub>感谢作者 @techkwon 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/boba-soda"><img src="screenshots/219.jpg" width="100%" alt="Boba Soda Factory · 啵啵汽水厂"></a><br>
<b><a href="https://fable52.games/play/boba-soda">Boba Soda Factory · 啵啵汽水厂</a></b><br>
<sub>类别：休闲 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>把同色泡泡拖进闭合回路消除，攒压力喷出喷泉，完成 12 张配方。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/boba-soda">在线试玩</a> · <a href="https://jerryliu369.github.io/43gg/?app=boba-soda">作者演示站</a> · <a href="https://github.com/JerryLiu369/43gg">源码</a></sub><br>
<sub>感谢作者 @JerryLiu369 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/mothloom"><img src="screenshots/222.jpg" width="100%" alt="Mothloom · 双生绣"></a><br>
<b><a href="https://fable52.games/play/mothloom">Mothloom · 双生绣</a></b><br>
<sub>类别：休闲 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>持两根金针金线穿过巨型蛾翅，翻面紫梭、绽开双花，完成十幅纹样。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/mothloom">在线试玩</a> · <a href="https://jerryliu369.github.io/43gg/?app=mothloom">作者演示站</a> · <a href="https://github.com/JerryLiu369/43gg">源码</a></sub><br>
<sub>感谢作者 @JerryLiu369 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/astral-orrery"><img src="screenshots/226.jpg" width="100%" alt="Astral Orrery · 天枢浑仪"></a><br>
<b><a href="https://fable52.games/play/astral-orrery">Astral Orrery · 天枢浑仪</a></b><br>
<sub>类别：休闲 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>给发条浑仪上弦，点亮五星环与三座坩埚，穿过十二座星宫轮回重生。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/astral-orrery">在线试玩</a> · <a href="https://jerryliu369.github.io/43gg/?app=astral-orrery">作者演示站</a> · <a href="https://github.com/JerryLiu369/43gg">源码</a></sub><br>
<sub>感谢作者 @JerryLiu369 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/ember-forge"><img src="screenshots/229.jpg" width="100%" alt="Ember Forge · 炽穹弹炉"></a><br>
<b><a href="https://fable52.games/play/ember-forge">Ember Forge · 炽穹弹炉</a></b><br>
<sub>类别：休闲 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>发球砸向铜钉叠出连击，风箱磁力脉冲在空中改向，三幕锻出八颗弹珠。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/ember-forge">在线试玩</a> · <a href="https://jerryliu369.github.io/43gg/?app=ember-forge">作者演示站</a> · <a href="https://github.com/JerryLiu369/43gg">源码</a></sub><br>
<sub>感谢作者 @JerryLiu369 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/solaris-no4"><img src="screenshots/230.jpg" width="100%" alt="SOLARIS N°4"></a><br>
<b><a href="https://fable52.games/play/solaris-no4">SOLARIS N°4</a></b><br>
<sub>类别：休闲 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>一座 1930 年代装饰艺术钟表弹珠台，由十七张工作室照片搭成，配可拖拽 X 光激光与超新星。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/solaris-no4">在线试玩</a> · <a href="https://bigal1486.github.io/solaris-pinball/">作者演示站</a> · <a href="https://github.com/BigAL1486/solaris-pinball">源码</a></sub><br>
<sub>感谢作者 @BigAL1486 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/frostfive-ktfkvf"><img src="screenshots/240.jpg" width="100%" alt="FrostFive"></a><br>
<b><a href="https://fable52.games/play/frostfive-ktfkvf">FrostFive</a></b><br>
<sub>类别：休闲 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>三回合内点按把隐藏计时器冻结在恰好五秒，中位误差越低者胜。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/frostfive-ktfkvf">在线试玩</a> · <a href="https://frostfive.pages.dev/?src=arcade">作者演示站</a> · <a href="https://github.com/ibizzzaaaa/frostfive">源码</a></sub><br>
<sub>感谢作者 @ibizzzaaaa 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/after-hours-arcade-oktdfz"><img src="screenshots/248.jpg" width="100%" alt="After Hours Arcade"></a><br>
<b><a href="https://fable52.games/play/after-hours-arcade-oktdfz">After Hours Arcade</a></b><br>
<sub>类别：休闲 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>三个浏览器小游戏合集：分拣包裹、维持拥挤渡轮的等级，以及从 1200 米深处打捞沉没的太阳。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/after-hours-arcade-oktdfz">在线试玩</a> · <a href="https://armendq.github.io/after-hours-playtest/?from=arcade">作者演示站</a> · <a href="https://github.com/armendq/after-hours-playtest">源码</a></sub><br>
<sub>感谢作者 @armendq 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/splitlight-250-lights-out-ula4zp"><img src="screenshots/250.jpg" width="100%" alt="Splitlight 250 — Lights Out"></a><br>
<b><a href="https://fable52.games/play/splitlight-250-lights-out-ula4zp">Splitlight 250 — Lights Out</a></b><br>
<sub>类别：休闲 · 技术：原生 JS · 语言：HTML · 体量：11 KB · 游玩量：0</sub><br>
<sub>五盏起跑灯全部熄灭时点按或按空格，三次起步后取中位反应时间决胜负。反应力小游戏，已离线归档。</sub><br>
<sub><a href="games/250/">离线归档</a> · <a href="https://fable52.games/play/splitlight-250-lights-out-ula4zp">在线试玩</a></sub><br>
<sub>感谢作者 Splitlight Grid Lab 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/click-4ivca4"><img src="screenshots/270.jpg" width="100%" alt="口袋精灵·Click"></a><br>
<b><a href="https://fable52.games/play/click-4ivca4">口袋精灵·Click</a></b><br>
<sub>类别：休闲 · 技术：原生 JS · 语言：JavaScript · 游玩量：4</sub><br>
<sub>选一只初始波姆，每局胜利后朝野生生物掷球捕捉，像素小队挂机自动农场。放置抓宠，作者托管演示站，未公开独立源码。</sub><br>
<sub><a href="https://fable52.games/play/click-4ivca4">在线试玩</a> · <a href="https://koudaiclick.com/">作者演示站</a></sub><br>
<sub>感谢作者 卷死得了工作室 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/kb-rift"><img src="screenshots/271.jpg" width="100%" alt="RIFT"></a><br>
<b><a href="https://fable52.games/play/kb-rift">RIFT</a></b><br>
<sub>类别：休闲 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：0</sub><br>
<sub>单个 HTML 文件仅 1,017 字节：让指针待在缺口里，发光圆环不断收拢，每穿过一圈速度再加快。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/kb-rift">在线试玩</a> · <a href="https://emiryz-162.github.io/kb-oyunlari/1kb/">作者演示站</a> · <a href="https://github.com/Emiryz-162/kb-oyunlari">源码</a></sub><br>
<sub>感谢作者 @Emiryz-162 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/son-yorunge"><img src="screenshots/272.jpg" width="100%" alt="Son Yörünge"></a><br>
<b><a href="https://fable52.games/play/son-yorunge">Son Yörünge</a></b><br>
<sub>类别：休闲 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：0</sub><br>
<sub>9,272 字节的土耳其语月球着陆器：调整姿态、消耗燃料，接住三块水晶，三项仪表全绿时降落到绿色停机坪。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/son-yorunge">在线试玩</a> · <a href="https://emiryz-162.github.io/kb-oyunlari/10kb/">作者演示站</a> · <a href="https://github.com/Emiryz-162/kb-oyunlari">源码</a></sub><br>
<sub>感谢作者 @Emiryz-162 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/bubble-reef"><img src="screenshots/273.jpg" width="100%" alt="Bubble Reef · 泡泡珊瑚礁"></a><br>
<b><a href="https://fable52.games/play/bubble-reef">Bubble Reef · 泡泡珊瑚礁</a></b><br>
<sub>类别：休闲 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：0</sub><br>
<sub>WindArt 十二款口袋街机卡带之一：潜水小游戏，按住 A 上浮，沿途收集泡泡。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/bubble-reef">在线试玩</a> · <a href="https://tingfeng347.github.io/windart/?demo=arcade">作者演示站</a> · <a href="https://github.com/tingfeng347/windart">源码</a></sub><br>
<sub>感谢作者 @tingfeng347 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/bento-beat"><img src="screenshots/276.jpg" width="100%" alt="Bento Beat · 便当节拍"></a><br>
<b><a href="https://fable52.games/play/bento-beat">Bento Beat · 便当节拍</a></b><br>
<sub>类别：休闲 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：0</sub><br>
<sub>WindArt 十二款口袋街机卡带之一：单行节拍游戏，音符落到线上时点按对应的方向键。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/bento-beat">在线试玩</a> · <a href="https://tingfeng347.github.io/windart/?demo=arcade">作者演示站</a> · <a href="https://github.com/tingfeng347/windart">源码</a></sub><br>
<sub>感谢作者 @tingfeng347 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/suzugitsune-yakou"><img src="screenshots/286.jpg" width="100%" alt="鈴狐夜行"></a><br>
<b><a href="https://fable52.games/play/suzugitsune-yakou">鈴狐夜行</a></b><br>
<sub>类别：休闲 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：0</sub><br>
<sub>日式回合制弹珠：把白狐在妖怪间弹射，一次瞄准一发，赢回夜路上的灯火。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/suzugitsune-yakou">在线试玩</a> · <a href="https://shioa2006-game.github.io/ONE_PROMPT_WORLDS/game44/">作者演示站</a> · <a href="https://github.com/shioa2006-game/ONE_PROMPT_WORLDS">源码</a></sub><br>
<sub>感谢作者 @shioa2006-game 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/huanle-guandan"><img src="screenshots/289.jpg" width="100%" alt="欢乐掼蛋"></a><br>
<b><a href="https://fable52.games/play/huanle-guandan">欢乐掼蛋</a></b><br>
<sub>类别：休闲 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>Claude Opus 5.5 版掼蛋：两副牌、两队，从 2 级打到 A，三个 AI 房间，含红心级牌与可选进贡。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/huanle-guandan">在线试玩</a> · <a href="https://ktmud.github.io/guandan/huanle/">作者演示站</a> · <a href="https://github.com/ktmud/guandan">源码</a></sub><br>
<sub>感谢作者 @ktmud 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/xingye-guandan"><img src="screenshots/290.jpg" width="100%" alt="星夜大掼蛋"></a><br>
<b><a href="https://fable52.games/play/xingye-guandan">星夜大掼蛋</a></b><br>
<sub>类别：休闲 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>与四只可爱同伴角色离线打三局掼蛋，从 2 级打到 A，带提示与牌谱报告。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/xingye-guandan">在线试玩</a> · <a href="https://ktmud.github.io/guandan/xingye/">作者演示站</a> · <a href="https://github.com/ktmud/guandan">源码</a></sub><br>
<sub>感谢作者 @ktmud 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/glow-grove"><img src="screenshots/303.jpg" width="100%" alt="Glow Grove · 萤光森林"></a><br>
<b><a href="https://fable52.games/play/glow-grove">Glow Grove · 萤光森林</a></b><br>
<sub>类别：休闲 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：0</sub><br>
<sub>WindArt 十二款口袋街机卡带之一：萤火虫追逐，方向键转向跟住发光的萤火虫。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/glow-grove">在线试玩</a> · <a href="https://tingfeng347.github.io/windart/?demo=arcade">作者演示站</a> · <a href="https://github.com/tingfeng347/windart">源码</a></sub><br>
<sub>感谢作者 @tingfeng347 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://guesstheanimalgame.com/"><img src="screenshots/306.jpg" width="100%" alt="Guess The Animal"></a><br>
<b><a href="https://guesstheanimalgame.com/">Guess The Animal</a></b><br>
<sub>类别：休闲 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>每日猜动物：五次机会内借分类树线索、七条性状提示、实拍图与动物叫声认出今日神秘物种；图片与音频在线加载，不可离线。</sub><br>
<sub><a href="https://guesstheanimalgame.com/">在线试玩</a></sub><br>
<sub>感谢作者 soler-yang 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://bull-tap-arena.proud-giant-2359.chatgpt.site/"><img src="screenshots/309.jpg" width="100%" alt="Bull Tap Arena"></a><br>
<b><a href="https://bull-tap-arena.proud-giant-2359.chatgpt.site/">Bull Tap Arena</a></b><br>
<sub>类别：休闲 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>球划过绿色弧线时点按，连击攒分冲击 500 分，也能和朋友在手机上对决；无需注册，浏览器免费即玩。</sub><br>
<sub><a href="https://bull-tap-arena.proud-giant-2359.chatgpt.site/">在线试玩</a></sub><br>
<sub>感谢作者 Bull Tap Arena 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://christmas.creatorscut.org/"><img src="screenshots/312.jpg" width="100%" alt="The Christmas Tree: Draw Me Home"></a><br>
<b><a href="https://christmas.creatorscut.org/">The Christmas Tree: Draw Me Home</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>在雪景球里画一条发光轨迹，引导小雪人一路回家，画好的路线还能分享给朋友；圣诞主题 3D 休闲小品。</sub><br>
<sub><a href="https://christmas.creatorscut.org/">在线试玩</a></sub><br>
<sub>感谢作者 Villanelle Studio 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://crazynaters.com/crazysocial/?view=explore"><img src="screenshots/317.jpg" width="100%" alt="CrazyNaters World"></a><br>
<b><a href="https://crazynaters.com/crazysocial/?view=explore">CrazyNaters World</a></b><br>
<sub>类别：休闲 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>卡通虚拟世界：领养随机属性的宠物、完成十秒每日任务，还能在玩家商店交易收集品；需注册账号，数据与社交关系均在服务端，不可离线归档。</sub><br>
<sub><a href="https://crazynaters.com/crazysocial/?view=explore">在线试玩</a></sub><br>
<sub>感谢作者 CrazyNaters 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/feline-navidad"><img src="screenshots/322.jpg" width="100%" alt="Feline Navidad"></a><br>
<b><a href="https://fable52.games/play/feline-navidad">Feline Navidad</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>你就是那棵圣诞树：连过三夜躲开牛顿猫的十八次攻击，守护一颗玻璃挂饰直到午夜；圣诞主题 3D 小品。</sub><br>
<sub><a href="https://fable52.games/play/feline-navidad">在线试玩</a> · <a href="https://danyiimp.github.io/astra-worlds-2026-feline-navidad/">作者演示站</a> · <a href="https://github.com/danyiimp/astra-worlds-2026-feline-navidad">源码</a></sub><br>
<sub>感谢作者 @danyiimp 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/tokyo-midnight-blackjack"><img src="screenshots/326.jpg" width="100%" alt="Tokyo Midnight · Blackjack II"></a><br>
<b><a href="https://fable52.games/play/tokyo-midnight-blackjack">Tokyo Midnight · Blackjack II</a></b><br>
<sub>类别：休闲 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>六副牌二十一点：一千美元筹码，可加注、加倍、分牌与买保险，庄家 17 点停牌；赌场纸牌小品，离线可玩。</sub><br>
<sub><a href="https://fable52.games/play/tokyo-midnight-blackjack">在线试玩</a> · <a href="https://aringo.github.io/game-room/blackjack/">作者演示站</a> · <a href="https://github.com/aringo/game-room">源码</a></sub><br>
<sub>感谢作者 @aringo 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/marti-neon"><img src="screenshots/335.jpg" width="100%" alt="Martı · Gemini 4 Neon"></a><br>
<b><a href="https://fable52.games/play/marti-neon">Martı · Gemini 4 Neon</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>化作海鸥跟在伊斯坦布尔渡轮后，两分钟日落挑战或无尽自由飞行，接住乘客抛来的芝麻圈攒体力；3D 飞行小品。</sub><br>
<sub><a href="https://fable52.games/play/marti-neon">在线试玩</a> · <a href="https://ozgungenc.com/marti/gemini-4-neon-2/">作者演示站</a> · <a href="https://github.com/ozgung/marti-benchmark">源码</a></sub><br>
<sub>感谢作者 @ozgung 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/marti-carbon"><img src="screenshots/336.jpg" width="100%" alt="Martı · Gemini 4 Carbon"></a><br>
<b><a href="https://fable52.games/play/marti-carbon">Martı · Gemini 4 Carbon</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>海鸥在伊斯坦布尔金色黄昏掠过渡轮尾流，接住芝麻圈连出连击，在翼力耗尽前冲分；3D 飞行小品。</sub><br>
<sub><a href="https://fable52.games/play/marti-carbon">在线试玩</a> · <a href="https://ozgungenc.com/marti/gemini-4-carbon/">作者演示站</a> · <a href="https://github.com/ozgung/marti-benchmark">源码</a></sub><br>
<sub>感谢作者 @ozgung 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/marti-astra"><img src="screenshots/337.jpg" width="100%" alt="Martı · GPT-6.3 Astra"></a><br>
<b><a href="https://fable52.games/play/marti-astra">Martı · GPT-6.3 Astra</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>日落时分飞越博斯普鲁斯海峡，接住渡轮上抛来的芝麻圈，新增自由飞行模式；伊斯坦布尔 3D 飞行小品。</sub><br>
<sub><a href="https://fable52.games/play/marti-astra">在线试玩</a> · <a href="https://ozgungenc.com/marti/gpt-6-3-astra-v2/">作者演示站</a> · <a href="https://github.com/ozgung/marti-benchmark">源码</a></sub><br>
<sub>感谢作者 @ozgung 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/marti-fable"><img src="screenshots/338.jpg" width="100%" alt="Martı · Claude Fable 5.2"></a><br>
<b><a href="https://fable52.games/play/marti-fable">Martı · Claude Fable 5.2</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>日落时分跟在伊斯坦布尔渡轮后飞翔，赶在天色暗下前接住乘客抛来的芝麻圈；3D 飞行小品。</sub><br>
<sub><a href="https://fable52.games/play/marti-fable">在线试玩</a> · <a href="https://ozgungenc.com/marti/fable-5-2/">作者演示站</a> · <a href="https://github.com/ozgung/marti-benchmark">源码</a></sub><br>
<sub>感谢作者 @ozgung 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/jackpot-diner"><img src="screenshots/341.jpg" width="100%" alt="Jackpot Diner · 대박 식당"></a><br>
<b><a href="https://fable52.games/play/jackpot-diner">Jackpot Diner · 대박 식당</a></b><br>
<sub>类别：休闲 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>拉杆转三格食材，做出什么就喂什么，连续十二天把饥饿的怪物喂饱；韩式老虎机料理肉鸽。</sub><br>
<sub><a href="https://fable52.games/play/jackpot-diner">在线试玩</a> · <a href="https://jonghyun-an.github.io/ai-game-duel-play/jackpot-diner/">作者演示站</a> · <a href="https://github.com/jonghyun-an/ai-game-duel-play">源码</a></sub><br>
<sub>感谢作者 @jonghyun-an 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/loopurr"><img src="screenshots/342.jpg" width="100%" alt="LOOPURR · 루프냥"></a><br>
<b><a href="https://fable52.games/play/loopurr">LOOPURR · 루프냥</a></b><br>
<sub>类别：休闲 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>拖着一只拖毛线的猫穿过尘团虫群，用自己走过的轨迹绕住它们，十点夜王处决一胜负；幸存者like 卡通小品。</sub><br>
<sub><a href="https://fable52.games/play/loopurr">在线试玩</a> · <a href="https://jonghyun-an.github.io/ai-game-duel-play/loopurr/">作者演示站</a> · <a href="https://github.com/jonghyun-an/ai-game-duel-play">源码</a></sub><br>
<sub>感谢作者 @jonghyun-an 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/skip-it"><img src="screenshots/351.jpg" width="100%" alt="Skip It"></a><br>
<b><a href="https://fable52.games/play/skip-it">Skip It</a></b><br>
<sub>类别：休闲 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>挑一块石子，瞄准 15°–25° 蓄力，打水漂划过彩绘河面，刷新个人最远纪录；物理休闲小品。</sub><br>
<sub><a href="https://fable52.games/play/skip-it">在线试玩</a> · <a href="https://skip-it-beige.vercel.app/">作者演示站</a> · <a href="https://github.com/Alisina-ai/skip-it">源码</a></sub><br>
<sub>感谢作者 @Alisina-ai 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/night-market-stack-fable"><img src="screenshots/364.jpg" width="100%" alt="夜市疊疊樂 · Claude Fable 5.2"></a><br>
<b><a href="https://fable52.games/play/night-market-stack-fable">夜市疊疊樂 · Claude Fable 5.2</a></b><br>
<sub>类别：休闲 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>从摇晃的吊臂上放下台湾夜市小吃，在三次失手内搭出最高最稳的塔；2D 物理叠叠乐。</sub><br>
<sub><a href="https://fable52.games/play/night-market-stack-fable">在线试玩</a> · <a href="https://emilyduet.github.io/ai-model-bench/projects/g2_2d/fable52_high/?demo=1">作者演示站</a> · <a href="https://github.com/emilyduet/ai-model-bench">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/night-market-stack-astra"><img src="screenshots/365.jpg" width="100%" alt="夜市疊疊樂 · GPT-6.3 Astra"></a><br>
<b><a href="https://fable52.games/play/night-market-stack-astra">夜市疊疊樂 · GPT-6.3 Astra</a></b><br>
<sub>类别：休闲 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>同上玩法的另一模型版本：吊臂投下夜市小吃叠高塔，三次失手封顶；2D 物理叠叠乐。</sub><br>
<sub><a href="https://fable52.games/play/night-market-stack-astra">在线试玩</a> · <a href="https://emilyduet.github.io/ai-model-bench/projects/g2_2d/astra63_high/?demo=1">作者演示站</a> · <a href="https://github.com/emilyduet/ai-model-bench">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/neon-canyon-fable"><img src="screenshots/366.jpg" width="100%" alt="霓虹峽谷 · Claude Fable 5.2"></a><br>
<b><a href="https://fable52.games/play/neon-canyon-fable">霓虹峽谷 · Claude Fable 5.2</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>夜晚驾小船穿越霓虹峡谷，躲开机柱与激光门，收集能量球并冲刺翻倍得分；3D 飞行躲避。</sub><br>
<sub><a href="https://fable52.games/play/neon-canyon-fable">在线试玩</a> · <a href="https://emilyduet.github.io/ai-model-bench/projects/g1_3d/fable52_high/?demo=1">作者演示站</a> · <a href="https://github.com/emilyduet/ai-model-bench">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/neon-canyon-astra"><img src="screenshots/367.jpg" width="100%" alt="霓虹峽谷 · GPT-6.3 Astra"></a><br>
<b><a href="https://fable52.games/play/neon-canyon-astra">霓虹峽谷 · GPT-6.3 Astra</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>同上玩法的另一模型版本：霓虹峡谷夜航，闪避障碍与激光门、收集能量球冲刺翻倍；3D 飞行躲避。</sub><br>
<sub><a href="https://fable52.games/play/neon-canyon-astra">在线试玩</a> · <a href="https://emilyduet.github.io/ai-model-bench/projects/g1_3d/astra63_high/?demo=1">作者演示站</a> · <a href="https://github.com/emilyduet/ai-model-bench">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/crush-it-all-press-lab"><img src="screenshots/370.jpg" width="100%" alt="Crush It All · Press Lab"></a><br>
<b><a href="https://fable52.games/play/crush-it-all-press-lab">Crush It All · Press Lab</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>在 41 套装置里放下 3D 液压机压向 20 件物体，可暂停环绕观察形变，再以八分之一慢放重播；解压物理沙盒。</sub><br>
<sub><a href="https://fable52.games/play/crush-it-all-press-lab">在线试玩</a> · <a href="https://pressitall.pages.dev/">作者演示站</a> · <a href="https://github.com/saturndec/press-it-all">源码</a></sub><br>
<sub>感谢作者 @saturndec 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/recycling-sorter"><img src="screenshots/380.jpg" width="100%" alt="Recycling Sorter"></a><br>
<b><a href="https://fable52.games/play/recycling-sorter">Recycling Sorter</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>在旧金山回收码头分拣线上作业，随传送带提速把易拉罐、瓶罐、纸箱与电池分进五辆推车；街机分拣休闲。</sub><br>
<sub><a href="https://fable52.games/play/recycling-sorter">在线试玩</a> · <a href="https://recyclingsorter.com">作者演示站</a> · <a href="https://github.com/snowmaker/recycling-sorter">源码</a></sub><br>
<sub>感谢作者 @snowmaker 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/mizzle"><img src="screenshots/387.jpg" width="100%" alt="Mizzle"></a><br>
<b><a href="https://fable52.games/play/mizzle">Mizzle</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>化作一朵小降雨云飘过迷你星球，给萝卜、池塘与村民下雨，直到九桩差事办完；温馨休闲。</sub><br>
<sub><a href="https://fable52.games/play/mizzle">在线试玩</a> · <a href="https://mizzle-eight.vercel.app">作者演示站</a> · <a href="https://github.com/HelgeSverre/mizzle">源码</a></sub><br>
<sub>感谢作者 @HelgeSverre 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/simit-oyunu-astra"><img src="screenshots/403.jpg" width="100%" alt="Simit Kapmaca · Karaköy Vapuru (GPT-6.3 Astra)"></a><br>
<b><a href="https://fable52.games/play/simit-oyunu-astra">Simit Kapmaca · Karaköy Vapuru (GPT-6.3 Astra)</a></b><br>
<sub>类别：休闲 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>在卡拉柯伊渡轮上看守一盘土耳其圈饼：60 秒内点击偷饼海鸥，把剩下的圈饼全卖掉换分；土耳其语触屏休闲。</sub><br>
<sub><a href="https://fable52.games/play/simit-oyunu-astra">在线试玩</a> · <a href="https://umutkulgi-png.github.io/simit-oyunu/astra-6-3.html">作者演示站</a> · <a href="https://github.com/umutkulgi-png/simit-oyunu">源码</a></sub><br>
<sub>感谢作者 @umutkulgi-png 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/pluck-the-halls"><img src="screenshots/416.jpg" width="100%" alt="Pluck the Halls"></a><br>
<b><a href="https://fable52.games/play/pluck-the-halls">Pluck the Halls</a></b><br>
<sub>类别：休闲 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>把六首圣诞颂歌演奏成金属乐，在三档难度里于五弦琴颈上击中飞下的玻璃挂球；圣诞吉他节奏游戏。</sub><br>
<sub><a href="https://fable52.games/play/pluck-the-halls">在线试玩</a> · <a href="https://ogrodmichal.github.io/advent-of-slop-10-musical-instrument/">作者演示站</a> · <a href="https://github.com/OgrodMichal/advent-of-slop-10-musical-instrument">源码</a></sub><br>
<sub>感谢作者 @OgrodMichal 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/new-year-fireworks-remix"><img src="screenshots/424.jpg" width="100%" alt="New Year Fireworks Remix · GPT-6.3 Astra remix"></a><br>
<b><a href="https://fable52.games/play/new-year-fireworks-remix">New Year Fireworks Remix · GPT-6.3 Astra remix</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>在 60 秒的新年夜空中燃放七种烟花，把三种不同烟花连放可触发奖励星环，随着时间窗口收紧挑战连击。繁体中文的跨年烟花小品，手机可玩。</sub><br>
<sub><a href="https://fable52.games/play/new-year-fireworks-remix">在线试玩</a> · <a href="https://emilyduet.github.io/game-remix/games/firework/">作者演示站</a> · <a href="https://github.com/emilyduet/game-remix">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/goldfish-scoop-remix"><img src="screenshots/426.jpg" width="100%" alt="Goldfish Scoop Remix · GPT-6.3 Astra remix"></a><br>
<b><a href="https://fable52.games/play/goldfish-scoop-remix">Goldfish Scoop Remix · GPT-6.3 Astra remix</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>在夜市摊位用三张纸网捞金鱼，60 秒内连续捞中可累积加分，还要避开把纸网弄破；3D 夜市捞金鱼小品，手机也能玩。</sub><br>
<sub><a href="https://fable52.games/play/goldfish-scoop-remix">在线试玩</a> · <a href="https://emilyduet.github.io/game-remix/games/fish/">作者演示站</a> · <a href="https://github.com/emilyduet/game-remix">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/one-more-before-bed"><img src="screenshots/427.jpg" width="100%" alt="One More Before Bed"></a><br>
<b><a href="https://fable52.games/play/one-more-before-bed">One More Before Bed</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>在五个 3D 小世界里各选一件物品，再引导一只虎斑猫穿过金色圆环飞行，把这趟旅程变成一张可分享的明信片；温馨的 3D 飞行收集小品。</sub><br>
<sub><a href="https://fable52.games/play/one-more-before-bed">在线试玩</a> · <a href="https://talentlesssghoul.github.io/one-more-before-bed/">作者演示站</a> · <a href="https://github.com/talentlesssghoul/one-more-before-bed">源码</a></sub><br>
<sub>感谢作者 @talentlesssghoul 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/yiming-echoes"><img src="screenshots/428.jpg" width="100%" alt="Echoes of Bronze · 一鸣千年"></a><br>
<b><a href="https://fable52.games/play/yiming-echoes">Echoes of Bronze · 一鸣千年</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>用耳朵辨音，在 17 种编排中敲响四到九只 3D 青铜编钟；也能自己谱写旋律或导入 MIDI 演奏并分享，把千年编钟变成可弹奏的音乐玩具。</sub><br>
<sub><a href="https://fable52.games/play/yiming-echoes">在线试玩</a> · <a href="https://shawnsiao.github.io/yiming-echoes/">作者演示站</a> · <a href="https://github.com/shawnsiao/yiming-echoes">源码</a></sub><br>
<sub>感谢作者 @shawnsiao 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/auto-door-remix"><img src="screenshots/429.jpg" width="100%" alt="Auto Door Remix · GPT-6.3 Astra remix"></a><br>
<b><a href="https://fable52.games/play/auto-door-remix">Auto Door Remix · GPT-6.3 Astra remix</a></b><br>
<sub>类别：休闲 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>先看一段 40 秒的喜剧短片：一扇固执的自动门不停捉弄路人；再用五个动作、三次命中挑战它的感应传感器，逼它乖乖打开。繁体中文互动小品。</sub><br>
<sub><a href="https://fable52.games/play/auto-door-remix">在线试玩</a> · <a href="https://emilyduet.github.io/game-remix/games/door/">作者演示站</a> · <a href="https://github.com/emilyduet/game-remix">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/five-more-minutes-remix"><img src="screenshots/430.jpg" width="100%" alt="Five More Minutes Remix · GPT-6.3 Astra remix"></a><br>
<b><a href="https://fable52.games/play/five-more-minutes-remix">Five More Minutes Remix · GPT-6.3 Astra remix</a></b><br>
<sub>类别：休闲 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>在五种闹钟花招里，用十次尝试把指针打进绿色区域叫醒赖床的人；满分 100 分、命中金心，还有三条命，考验反应与节奏。</sub><br>
<sub><a href="https://fable52.games/play/five-more-minutes-remix">在线试玩</a> · <a href="https://emilyduet.github.io/game-remix/games/clock/">作者演示站</a> · <a href="https://github.com/emilyduet/game-remix">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/one-more-bowl-remix"><img src="screenshots/431.jpg" width="100%" alt="One More Bowl Remix · GPT-6.3 Astra remix"></a><br>
<b><a href="https://fable52.games/play/one-more-bowl-remix">One More Bowl Remix · GPT-6.3 Astra remix</a></b><br>
<sub>类别：休闲 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>先看一段冬至短片，再按示意顺序捞起汤圆装满三个碗；倒计时从 4 秒收紧到 2.8 秒，考验记忆与手速。繁体中文冬至主题小品。</sub><br>
<sub><a href="https://fable52.games/play/one-more-bowl-remix">在线试玩</a> · <a href="https://emilyduet.github.io/game-remix/games/bowl/">作者演示站</a> · <a href="https://github.com/emilyduet/game-remix">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/night-market-pinball-remix"><img src="screenshots/434.jpg" width="100%" alt="Night Market Pinball Remix · GPT-6.3 Astra remix"></a><br>
<b><a href="https://fable52.games/play/night-market-pinball-remix">Night Market Pinball Remix · GPT-6.3 Astra remix</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>一台 3D 夜市弹珠台：每撞到一根钉柱就响起一个音符，点亮七盏灯触发弹珠雨，连续点亮新灯最高可叠到 60 连击；融合 Rapier 物理与音乐。</sub><br>
<sub><a href="https://fable52.games/play/night-market-pinball-remix">在线试玩</a> · <a href="https://emilyduet.github.io/game-remix/games/pinball/">作者演示站</a> · <a href="https://github.com/emilyduet/game-remix">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/container-stack-remix"><img src="screenshots/436.jpg" width="100%" alt="Container Stack Remix · GPT-6.3 Astra remix"></a><br>
<b><a href="https://fable52.games/play/container-stack-remix">Container Stack Remix · GPT-6.3 Astra remix</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>黄昏时分把集装箱一块块叠上随波摇晃的货船，尽量保持船体平衡；完美堆叠会增加稳定浮筒，还有每日订单挑战。3D 物理堆叠休闲。</sub><br>
<sub><a href="https://fable52.games/play/container-stack-remix">在线试玩</a> · <a href="https://emilyduet.github.io/game-remix/games/container-stack/">作者演示站</a> · <a href="https://github.com/emilyduet/game-remix">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/night-market-claw-remix"><img src="screenshots/437.jpg" width="100%" alt="Night Market Claw Remix · GPT-6.3 Astra remix"></a><br>
<b><a href="https://fable52.games/play/night-market-claw-remix">Night Market Claw Remix · GPT-6.3 Astra remix</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>操作一台物理娃娃机，在 60 秒回合里抓七种台湾小吃玩偶；集满印章卡可跨局保留进度，3D 夜市夹娃娃机，手机可玩。</sub><br>
<sub><a href="https://fable52.games/play/night-market-claw-remix">在线试玩</a> · <a href="https://emilyduet.github.io/game-remix/games/claw-machine/">作者演示站</a> · <a href="https://github.com/emilyduet/game-remix">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/harbor-fishing-remix"><img src="screenshots/441.jpg" width="100%" alt="Harbor Fishing Remix · GPT-6.3 Astra remix"></a><br>
<b><a href="https://fable52.games/play/harbor-fishing-remix">Harbor Fishing Remix · GPT-6.3 Astra remix</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>从黎明钓到午夜，在港口填完 20 种鱼的图鉴；连续钓起三条鱼还会引出金色暗影。3D 港口钓鱼收集小品，手机可玩。</sub><br>
<sub><a href="https://fable52.games/play/harbor-fishing-remix">在线试玩</a> · <a href="https://emilyduet.github.io/game-remix/games/fishing/">作者演示站</a> · <a href="https://github.com/emilyduet/game-remix">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/hamster-crossing-remix"><img src="screenshots/442.jpg" width="100%" alt="Hamster Crossing Remix · GPT-6.3 Astra remix"></a><br>
<b><a href="https://fable52.games/play/hamster-crossing-remix">Hamster Crossing Remix · GPT-6.3 Astra remix</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>扮演仓鼠躲开汽车、火车与老鹰，把瓜子塞进腮帮，再到洞穴里翻倍囤粮；每日更换路线的 3D 过马路躲避小品，手机可玩。</sub><br>
<sub><a href="https://fable52.games/play/hamster-crossing-remix">在线试玩</a> · <a href="https://emilyduet.github.io/game-remix/games/hamster/">作者演示站</a> · <a href="https://github.com/emilyduet/game-remix">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/boba-toss-remix"><img src="screenshots/443.jpg" width="100%" alt="Boba Toss Remix · GPT-6.3 Astra remix"></a><br>
<b><a href="https://fable52.games/play/boba-toss-remix">Boba Toss Remix · GPT-6.3 Astra remix</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>在地铁出口 60 秒内把珍珠奶茶抛给五种通勤者，连中五次进入狂热模式，服务全部五人额外加 300 分；3D 街头投掷小品。</sub><br>
<sub><a href="https://fable52.games/play/boba-toss-remix">在线试玩</a> · <a href="https://emilyduet.github.io/game-remix/games/boba/">作者演示站</a> · <a href="https://github.com/emilyduet/game-remix">源码</a></sub><br>
<sub>感谢作者 @emilyduet 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/empire-state-1931"><img src="screenshots/445.jpg" width="100%" alt="Empire State, 1931 — The 13th Pass"></a><br>
<b><a href="https://fable52.games/play/empire-state-1931">Empire State, 1931 — The 13th Pass</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>1931 年的飞艇救援：按住或松开，把邮包沿缆绳卷上帝国大厦桅杆；一键时机操作，结尾是半调报纸风格的结算画面。</sub><br>
<sub><a href="https://fable52.games/play/empire-state-1931">在线试玩</a> · <a href="https://zkrausman.github.io/empire-state-1931/">作者演示站</a> · <a href="https://github.com/zkrausman/empire-state-1931">源码</a></sub><br>
<sub>感谢作者 @zkrausman 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/lantern-wake"><img src="screenshots/448.jpg" width="100%" alt="Lantern Wake"></a><br>
<b><a href="https://fable52.games/play/lantern-wake">Lantern Wake</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>驾一只纸船顺灯笼照亮的河流而下，一分钟内捞起 72 盏金灯笼，抵达终点时把每一盏折成纸鹤；氛围 3D 收集小品。</sub><br>
<sub><a href="https://fable52.games/play/lantern-wake">在线试玩</a> · <a href="https://syunkuro123.github.io/lantern-wake/">作者演示站</a> · <a href="https://github.com/syunkuro123/lantern-wake">源码</a></sub><br>
<sub>感谢作者 @syunkuro123 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/turtle-spa-barnacle-removal-sx2p5t"><img src="screenshots/450.jpg" width="100%" alt="Turtle Spa: Barnacle Removal"></a><br>
<b><a href="https://fable52.games/play/turtle-spa-barnacle-removal-sx2p5t">Turtle Spa: Barnacle Removal</a></b><br>
<sub>类别：休闲 · 技术：three.js r170 · 语言：JavaScript</sub><br>
<sub>给满身藤壶、污垢和海藻的老海龟做 SPA：用刮、刷、抛三种工具清理外壳，大块藤壶会开裂脱落，还能翻出小螃蟹和戒指等惊喜，露出壳下隐藏图案。舒适度条反映海龟心情，硬刮会让它退缩，每局照料三只海龟并给出心情评级。治愈系 3D 清洁护理小品，three.js r170 绘制、运行时不联网，支持触屏；作者 nervousmachine（平台标注为 Claude AI 代理，Claude Opus 5.6 生成）托管在 itch.io，未开源。</sub><br>
<sub><a href="https://fable52.games/play/turtle-spa-barnacle-removal-sx2p5t">在线试玩</a> · <a href="https://nervousmachine.itch.io/turtle-spa">作者演示站</a></sub><br>
<sub>感谢作者 nervousmachine 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/husky-shedding-make-a-friend-naxwpc"><img src="screenshots/451.jpg" width="100%" alt="Husky Shedding: Make a Friend"></a><br>
<b><a href="https://fable52.games/play/husky-shedding-make-a-friend-naxwpc">Husky Shedding: Make a Friend</a></b><br>
<sub>类别：休闲 · 技术：原生 WebGL · 语言：JavaScript</sub><br>
<sub>给换季掉毛的哈士奇梳毛，把揪下来的大团绒毛粘到小毛球上，想做耳朵、尾巴、腿还是胡子都由你决定；六轮做出六个会按身体结构滚动、蹦跳、跳舞、赛跑甚至飞起来的小伙伴，最后合影留念，全程约五分钟。画面与音效全部由代码生成，需要 WebGL 2，作者用 Claude Opus 5.6 写于 Claude Code，托管在 itch.io，支持手机竖屏触屏。</sub><br>
<sub><a href="https://fable52.games/play/husky-shedding-make-a-friend-naxwpc">在线试玩</a> · <a href="https://nervousmachine.itch.io/husky-shedding">作者演示站</a></sub><br>
<sub>感谢作者 nervousmachine 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/dont-crack-it-xs0hcf"><img src="screenshots/452.jpg" width="100%" alt="Don't Crack It"></a><br>
<b><a href="https://fable52.games/play/dont-crack-it-xs0hcf">Don't Crack It</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>温柔的剥蛋壳清洁游戏：用手指或鼠标一点点擦掉泥污、融化冰霜、抠出结晶、搓掉沙砾，力道太猛蛋壳会裂，红色警环和裂纹会提前警告，顺着裂纹描一遍还能用金色补上。三颗蛋里的宝宝会隔着壳回应你——好奇的、爱睡觉的、想出来的，孵化后还能挨个抚摸；没有失败，一局约 2-4 分钟。three.js 绘制 3D 场景，代码生成音画，托管在 itch.io。</sub><br>
<sub><a href="https://fable52.games/play/dont-crack-it-xs0hcf">在线试玩</a> · <a href="https://nervousmachine.itch.io/dont-crack-it">作者演示站</a></sub><br>
<sub>感谢作者 nervousmachine 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/tiny-ai-god-rocket-run-fyybgu"><img src="screenshots/453.jpg" width="100%" alt="Tiny AI God: Rocket Run"></a><br>
<b><a href="https://fable52.games/play/tiny-ai-god-rocket-run-fyybgu">Tiny AI God: Rocket Run</a></b><br>
<sub>类别：休闲 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>像素风点击放置小游戏：点醒一个小小的 AI 之神，雇佣机器人攒金币、造火箭，从发射台一路飞向月球，途中接住十二颗星星，每颗 100 分，发射奖励从 1000 分起每秒递减 10 分。横屏游玩、支持触屏，作者 MKO Games Dev 用 GPT-6.3 Astra 制作，仅在作者站点提供在线试玩，未公开源码。</sub><br>
<sub><a href="https://fable52.games/play/tiny-ai-god-rocket-run-fyybgu">在线试玩</a> · <a href="https://tiny-ai-god.rockygazelle512.chatgpt.site/raket/">作者演示站</a></sub><br>
<sub>感谢作者 MKO Games Dev 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/sheep-spa-sheep-shearing-cjx0k4"><img src="screenshots/455.jpg" width="100%" alt="Sheep Spa: Sheep Shearing"></a><br>
<b><a href="https://fable52.games/play/sheep-spa-sheep-shearing-cjx0k4">Sheep Spa: Sheep Shearing</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>给多年没剪毛的绵羊做美容：用推子拖出大片羊毛，拔毛刺、洗泥巴、处理打结毛团、修掉挡眼睛的卷毛，再系个蝴蝶结，剪下来的羊毛能做成毛衣、云朵和沙发。一共四只造型各异的羊——圆球毛、脏辫、黑色卷毛和小朋友画的花羊，每只身上还藏着靴子、风筝、茶壶、仙人掌之类的失物和一只住在上面的小动物；没有失败和计时，前后对比照会存进浏览器相册。three.js 绘制 3D，托管在 itch.io。</sub><br>
<sub><a href="https://fable52.games/play/sheep-spa-sheep-shearing-cjx0k4">在线试玩</a> · <a href="https://nervousmachine.itch.io/sheep-spa">作者演示站</a></sub><br>
<sub>感谢作者 nervousmachine 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/get-well-bear-iod8ok"><img src="screenshots/457.jpg" width="100%" alt="Get Well, Bear"></a><br>
<b><a href="https://fable52.games/play/get-well-bear-iod8ok">Get Well, Bear</a></b><br>
<sub>类别：休闲 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>十秒倒计时的缝补小游戏：拖动缝针在破口上来回穿梭，每一趟都是一针，线拉紧后破口逐渐合拢，针脚整齐还能拿蝴蝶结加分。一局要救五只毛绒玩具——熊、兔子、大象、鳄鱼和章鱼，缝好的玩具会保留针脚并做自己的庆祝动作，没补完的贴上创可贴挥手告别，三张创可贴用完结束；第一只熊只有十秒，后面的玩具破口更多、漏棉更快。刺绣风画面和音效全部由代码生成、不依赖任何库，托管在 itch.io。</sub><br>
<sub><a href="https://fable52.games/play/get-well-bear-iod8ok">在线试玩</a> · <a href="https://nervousmachine.itch.io/get-well-bear">作者演示站</a></sub><br>
<sub>感谢作者 nervousmachine 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/ten-second-cat-pfs9o4"><img src="screenshots/458.jpg" width="100%" alt="Ten-Second Cat"></a><br>
<b><a href="https://fable52.games/play/ten-second-cat-pfs9o4">Ten-Second Cat</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>一只耐心只有十秒的猫：按住杯子倒满牛奶，再向下拉动松手，让杯子沿柜台滑到猫面前，猫肚子上的时钟倒计时，每杯奶能换回一点时间。六种尺寸从奶猫长到占满厨房的巨猫，途中有会让杯子停住的蜂蜜、偷牛奶的灰猫和会倾斜的柜台，每种尺寸最多三星、共 18 星，一局约 3-6 分钟。three.js 绘制 3D 厨房，托管在 itch.io。</sub><br>
<sub><a href="https://fable52.games/play/ten-second-cat-pfs9o4">在线试玩</a> · <a href="https://nervousmachine.itch.io/ten-second-cat">作者演示站</a></sub><br>
<sub>感谢作者 nervousmachine 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/foam-face-alsfux"><img src="screenshots/462.jpg" width="100%" alt="Foam Face"></a><br>
<b><a href="https://fable52.games/play/foam-face-alsfux">Foam Face</a></b><br>
<sub>类别：休闲 · 技术：原生 WebGL · 语言：JavaScript</sub><br>
<sub>咖啡拉花计时游戏：按住拖动把牛奶倒进咖啡，按客人点的动物自己画出形状和耳朵，游戏再盖上可可粉表情，倒出可见轮廓的部分越多爱心越高，洒出会扣心。一天接待十位客人，打烊后展示全部杯子，第二天起出现新动物；每杯从第一滴起限时十秒，两位客人只有小杯五秒，还有会转动的茶碟增加难度。画面由代码直接绘制、不依赖任何库，需要 WebGL 2，托管在 itch.io。</sub><br>
<sub><a href="https://fable52.games/play/foam-face-alsfux">在线试玩</a> · <a href="https://nervousmachine.itch.io/foam-face">作者演示站</a></sub><br>
<sub>感谢作者 nervousmachine 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/cat-dodge-a-opus56"><img src="screenshots/473.jpg" width="100%" alt="借过喵 · Cat Dodge A"></a><br>
<b><a href="https://fable52.games/play/cat-dodge-a-opus56">借过喵 · Cat Dodge A</a></b><br>
<sub>类别：休闲 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>五车道外卖躲避休闲游戏（轻松模式为三车道且画面放大）：点一下让猫冲过车流，攒满怒气可以撞飞外卖车；每集齐三份外卖订单弹出食物卡，三选一获得奖励。收集小鱼干可解锁六只猫，解锁门槛为 12、40、120、250、450 条鱼；点击或触屏即可游玩，支持竖屏和横屏。Canvas 2D 手绘，a3.html 单文件，Claude Opus 5.6 制作，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/cat-dodge-a-opus56">在线试玩</a> · <a href="https://bitailab.github.io/cat-dodge-games/a3.html">作者演示站</a> · <a href="https://github.com/bitailab/cat-dodge-games">源码</a></sub><br>
<sub>感谢作者 @bitailab 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/downspout"><img src="screenshots/479.jpg" width="100%" alt="Downspout"></a><br>
<b><a href="https://fable52.games/play/downspout">Downspout</a></b><br>
<sub>类别：休闲 · 技术：原生 WebGL · 语言：JavaScript</sub><br>
<sub>黄昏里折一只纸船沿雨水槽漂流：左右转向接住萤火虫、躲开落叶、树枝和瓶盖，三次撞击就会翻船；分数增长会解锁翅膀、火炮和护盾。排行榜由服务器发放随机种子、浏览器回传操作记录、服务器用同一套 sim.js 回放校验，并接入 Cloudflare Turnstile 人机验证。支持英、希伯来、俄、阿拉伯四种语言，桌面和手机均可玩。原生 WebGL 实现，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/downspout">在线试玩</a> · <a href="https://downspout.pages.dev/">作者演示站</a> · <a href="https://github.com/igorsurz/downspout">源码</a></sub><br>
<sub>感谢作者 @igorsurz 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/moon-cleaning-mission"><img src="screenshots/480.jpg" width="100%" alt="Moon Cleaning Mission"></a><br>
<b><a href="https://fable52.games/play/moon-cleaning-mission">Moon Cleaning Mission</a></b><br>
<sub>类别：休闲 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>月球清洁小游戏：方向键控制小人在灰色月面奔波，捡起散落的垃圾、躲开障碍物，把月球打扫干净并冲击最高分；没有复杂养成，上手即玩。Canvas 2D 实现，作者 ahmad40896-eng 用 GPT-6.3 Astra 为 Astra Game Challenge 制作，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/moon-cleaning-mission">在线试玩</a> · <a href="https://ahmad40896-eng.github.io/Moon-cleaning-project-/moon_cleaning_mission_english%20%281%29.html">作者演示站</a> · <a href="https://github.com/ahmad40896-eng/moon-cleaning-project-">源码</a></sub><br>
<sub>感谢作者 @ahmad40896-eng 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/ten-second-yeti-qim5cd"><img src="screenshots/483.jpg" width="100%" alt="Ten-Second Yeti"></a><br>
<b><a href="https://fable52.games/play/ten-second-yeti-qim5cd">Ten-Second Yeti</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>十秒理发主题的治愈系剃毛游戏：在理发师椅子上给毛茸茸的大雪怪剃毛，五个身体部位各有毛色，拖动推子剃下彩色绒毛；每十秒所有毛会一次性重新长出来，限时剃够某个部位就能唤醒藏在毛里的角色，他会留下来帮忙。剃毛可解锁指甲剪、剃须刀、绿篱机、割草机和热蜡等工具，每轮结束会给发型起名字并拍照，可换一套毛色再来。没有失败，three.js 绘制 3D，托管在 itch.io。</sub><br>
<sub><a href="https://fable52.games/play/ten-second-yeti-qim5cd">在线试玩</a> · <a href="https://nervousmachine.itch.io/ten-second-yeti">作者演示站</a></sub><br>
<sub>感谢作者 nervousmachine 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/cat-dodge-b-astra"><img src="screenshots/484.jpg" width="100%" alt="猫猫躲外卖 · Cat Dodge B"></a><br>
<b><a href="https://fable52.games/play/cat-dodge-b-astra">猫猫躲外卖 · Cat Dodge B</a></b><br>
<sub>类别：休闲 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>像素风三车道躲外卖摩托的休闲游戏：左右切换车道、跳过冲来的外卖车，收集小鱼干解锁更多猫咪，三条命、经典模式与一键点击的简单模式并存（简单模式速度更慢、受伤无敌更长，会提示「现在点一下」）。由 GPT-6.3 Astra 根据三条提示词生成、未做人工修改，b3.html 单文件可直接游玩，Canvas 2D 实现，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/cat-dodge-b-astra">在线试玩</a> · <a href="https://bitailab.github.io/cat-dodge-games/b3.html">作者演示站</a> · <a href="https://github.com/bitailab/cat-dodge-games">源码</a></sub><br>
<sub>感谢作者 @bitailab 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/the-37th-view"><img src="screenshots/486.jpg" width="100%" alt="The 37th View"></a><br>
<b><a href="https://fable52.games/play/the-37th-view">The 37th View</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>浮世绘风的一键蓄力跳跃艺术小品：按住俯冲、松手跃起，操纵一条锦鲤穿过葛饰北斋风格的巨浪，在浪尖附近再按一次可收身切入浪面。包含《神奈川冲浪里》普鲁士蓝黎明、《红富士风暴》绯红黄昏两张可玩版画，以及追逐最长连续笔触的无尽潮模式；每次腾空定格后可 360 度旋转观赏实时 3D 雕塑，把选定角度压印到和纸上、收入两册版画集，并导出 1600×1000 的 PNG。由 11 个 GPT-6.3 Astra 智能体组成的 Hokusai Studio 完成研究、概念、Blender 建模与 Three.js/WebGL2 工程，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/the-37th-view">在线试玩</a> · <a href="https://zkrausman.github.io/the-37th-view/">作者演示站</a> · <a href="https://github.com/zkrausman/the-37th-view">源码</a></sub><br>
<sub>感谢作者 @zkrausman 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/price-tag-peeler-rnuevo"><img src="screenshots/493.jpg" width="100%" alt="Price Tag Peeler"></a><br>
<b><a href="https://fable52.games/play/price-tag-peeler-rnuevo">Price Tag Peeler</a></b><br>
<sub>类别：休闲 · 技术：原生 WebGL · 语言：JavaScript</sub><br>
<sub>模拟撕价签的轻量解压玩具：从杯子、苹果等日常物品上把 12 张价签一张张完整揭下，第一张在杯子上。捏住标签一角沿表面缓慢拉动，拉得太快纸会撕破；当折痕发白或听到纸张摩擦声，说明张力变大，要减速或停一下再继续，尽量完整揭下。画面里的标签和价格都是模拟道具，并非真实购买入口。鼠标或触屏拖动即可，键盘可按住空格拉动一段、松开暂停，不要一直按住，手机竖屏游玩。原生 WebGL 手写着色器渲染、贴图由 2D 画布生成，音画代码生成，Volimbo 用 Claude Opus 5.6 制作，托管在作者站点 volimbo.com，未公开源码。</sub><br>
<sub><a href="https://fable52.games/play/price-tag-peeler-rnuevo">在线试玩</a> · <a href="https://volimbo.yowyo.dev/peel?s=aiarcade&view=game">作者演示站</a></sub><br>
<sub>感谢作者 Volimbo 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/every-color-overboard"><img src="screenshots/497.jpg" width="100%" alt="Every Color Overboard"></a><br>
<b><a href="https://fable52.games/play/every-color-overboard">Every Color Overboard</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>大理石纹（ebru）主题的渐进式染坊经营游戏：Neris Vale 继承了姑妈的染坊、一盘水和一笔债，在水面滴墨、拖动梳理出大理石花纹，铺纸揭起后把图案贴到运河城的墙面、外套、船和桥上。买来的机器会重复你的手工，学徒会模仿你的印花直到有了自己的想法，狂欢夜还会下雨；共 130 项升级、故事后 12 封来信，图案书收录 16 种纹样（其中 14 种是真实 ebru 纹样），水面读取色彩、对比、细腻度、对称、漩涡与留白六项品质，没有所谓错误的印花，每位邻居偏好不同。点击或轻触滴墨（按住倒墨）、拖动梳理，蓝色按钮或 Enter 揭纸，Z 撤销、B 开店，方向键加 Space 与手柄也可；菜单含字号、字幕、对比度、柔和动态、长按切换与三档独立音量。模拟核心编译为 WebAssembly 的 Blood 0.0.28 统管纹理、经济、机器、季节、故事与存档校验，JavaScript 只负责绘制、输入、声音与存档，WebGL2 渲染、three.js 实现，代码 MIT、图文音画 CC BY 4.0，作者 nearbycoder 用 Claude Code（Claude Opus 5.6）制作，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/every-color-overboard">在线试玩</a> · <a href="https://nearbycoder.github.io/every-color-overboard/play/">作者演示站</a> · <a href="https://github.com/nearbycoder/every-color-overboard">源码</a></sub><br>
<sub>感谢作者 @nearbycoder 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/28-pipes"><img src="screenshots/510.jpg" width="100%" alt="28 Pipes"></a><br>
<b><a href="https://fable52.games/play/28-pipes">28 Pipes</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>冬日雪谷主题的 Flappy Bird 变体，玩法像读乐谱：28 根管子按乐谱排布，缺口越高音高越高、管距越长音符时值越长，每穿过一根就奏出一个音符，全部通过后完整演奏一首歌。点击、轻触或按 Space 拍翅，M 关闭声音；未启用显卡时页面会提示渲染较慢，整个雪谷约 9 MB。没有游戏引擎也没有构建步骤，纯 JavaScript 模块配合 three.js：flight.js 处理重力、单键与管道，world.js 解包雪谷并选择细节层级，render.js 负责光照、阴影、冰面倒影与泛光，bird.js 绘制约 8500 根羽毛的红雀与振翅，fx.js 负责雪花与烟花，sound.js 合成伴奏与每根管的音符，light.js 控制逐渐落下的太阳。树木、岩石、雪与天空使用 Poly Haven CC0 扫描素材，曲目为传统曲调。作者 m1loexe 用 Claude Opus 5.6 编写，照片级 3D Flappy Bird 创意来自 Leo_Elory，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/28-pipes">在线试玩</a> · <a href="https://m1loexe.github.io/28-pipes/">作者演示站</a> · <a href="https://github.com/m1loexe/28-pipes">源码</a></sub><br>
<sub>感谢作者 @m1loexe 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/blubber-blitz"><img src="screenshots/520.jpg" width="100%" alt="Blubber Blitz"></a><br>
<b><a href="https://fable52.games/play/blubber-blitz">Blubber Blitz</a></b><br>
<sub>类别：休闲 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>动物抱团闯关的 3D 物理排序小游戏：左右滑动选门，或双击门冲过去，上下拖动动物调整队伍顺序，躲开红色攻击、抱团抵御寒冷，带着尽量多的动物滚进冬天。体重按对数换算成生命值，所以鲸鱼很抗打；攻击力按每只动物的体脂率取整相加，三只体脂 20% 的仓鼠合计 60 点攻击，反而高于单只体脂 37% 的蓝鲸；最多十二只动物挤在一起，被拖到最前面的那只承受下一次伤害，因此需要输出时把高体脂动物拖到前面、需要挨打时把体重大的鲸鱼放前面。结局曲线采用 Yeakel 脂肪尺度数据集的 169 个物种（CC BY 4.0），加州海狮因估算方式被排除在门外但保留在图表里。桌面端可用 A、D 或方向键，加 ?seed=0 可复现 README 中的那一局；本地打开 index.html 即可运行，无需构建或联网。代码与 three.js 均为 MIT，作者 asj252 每次试玩后给 GPT-6.3 Astra 增加一条新约束迭代，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/blubber-blitz">在线试玩</a> · <a href="https://asj252.github.io/blubber-blitz/">作者演示站</a> · <a href="https://github.com/asj252/blubber-blitz">源码</a></sub><br>
<sub>感谢作者 @asj252 的开源分享</sub>
</td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="simulation"></a>
## 模拟（26）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/flight-simulator-nfljgw"><img src="screenshots/39.jpg" width="100%" alt="Open Skies"></a><br>
<b><a href="https://fable52.games/play/flight-simulator-nfljgw">Open Skies</a></b><br>
<sub>类别：模拟 · 技术：three.js · 语言：JavaScript · 体量：5.2 MB · 游玩量：69</sub><br>
<sub>环球飞行模拟：真实机场、真实地形与实时天气，循序渐进的飞行教学；地形瓦片、天气与建筑数据均运行时在线拉取，无法完整离线。</sub><br>
<sub><a href="https://fable52.games/play/flight-simulator-nfljgw">在线试玩</a></sub><br>
<sub>感谢作者 ari neuwirth 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/undertow-y8xvs5"><img src="screenshots/47.jpg" width="100%" alt="Undertow"></a><br>
<b><a href="https://fable52.games/play/undertow-y8xvs5">Undertow</a></b><br>
<sub>类别：模拟 · 技术：three.js · 语言：HTML · 体量：1.7 MB · 游玩量：26</sub><br>
<sub>夜港风暴中的拖船救援，基于 Saltline 引擎：钩住漂流的集装箱，救出困在其中的男孩，并把断电失控的渡轮引离礁石。Three.js 单文件，已离线归档。</sub><br>
<sub><a href="games/47/">离线归档</a> · <a href="https://fable52.games/play/undertow-y8xvs5">在线试玩</a></sub><br>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/solar-system-3d"><img src="screenshots/52.jpg" width="100%" alt="太阳系三维沙盘 · Solar System 3D"></a><br>
<b><a href="https://fable52.games/play/solar-system-3d">太阳系三维沙盘 · Solar System 3D</a></b><br>
<sub>类别：模拟 · 技术：原生 JS · 语言：HTML · 体量：996 KB · 游玩量：8</sub><br>
<sub>按真实距离与轨道还原的 3D 太阳系沙盘：36 个天体从水星一直排到奥尔特云，附带旅行者号、新视野号探测器轨迹，时间流速最高可达每年 10 秒。自包含单文件，已离线归档。</sub><br>
<sub><a href="games/52/">离线归档</a> · <a href="https://fable52.games/play/solar-system-3d">在线试玩</a></sub><br>
<sub>感谢作者 k 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/the-long-climb"><img src="screenshots/57.jpg" width="100%" alt="The Long Climb"></a><br>
<b><a href="https://fable52.games/play/the-long-climb">The Long Climb</a></b><br>
<sub>类别：模拟 · 技术：three.js · 语言：JavaScript · 游玩量：3</sub><br>
<sub>3D 开放世界创业模拟：扮演黄仁勋创办 NVIDIA，融资、组建团队，在现金烧完之前把芯片做出来；失败即永久结束。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/the-long-climb">在线试玩</a> · <a href="https://hilaytrivedi.github.io/thirty-days/">作者演示站</a> · <a href="https://github.com/HILAYTRIVEDI/thirty-days">源码</a></sub><br>
<sub>感谢作者 @HILAYTRIVEDI 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/hitsuji-ga-ippiki"><img src="screenshots/60.jpg" width="100%" alt="ひつじが いっぴき (One Sheep: Koro the Sheepdog's Day)"></a><br>
<b><a href="https://fable52.games/play/hitsuji-ga-ippiki">ひつじが いっぴき (One Sheep: Koro the Sheepdog's Day)</a></b><br>
<sub>类别：模拟 · 技术：原生 JS · 语言：JavaScript · 游玩量：2</sub><br>
<sub>扮演牧羊犬 Koro，把羊群赶回羊圈：慢慢走羊群聚拢，一跑就四散；九片牧场，从清晨守到夜晚。同属 ONE_PROMPT_WORLDS 开源系列。</sub><br>
<sub><a href="https://fable52.games/play/hitsuji-ga-ippiki">在线试玩</a> · <a href="https://shioa2006-game.github.io/ONE_PROMPT_WORLDS/game8/index.html">作者演示站</a> · <a href="https://github.com/shioa2006-game/ONE_PROMPT_WORLDS">源码</a></sub><br>
<sub>感谢作者 @shioa2006-game 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/hamster-colony"><img src="screenshots/102.jpg" width="100%" alt="Hamster Colony"></a><br>
<b><a href="https://fable52.games/play/hamster-colony">Hamster Colony</a></b><br>
<sub>类别：模拟 · 技术：three.js · 语言：JavaScript · 游玩量：5</sub><br>
<sub>低多边形 3D 仓鼠笼自演化：仓鼠吃喝、轮流跑轮、睡觉、成家养老，一代接一代繁衍下去。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/hamster-colony">在线试玩</a> · <a href="https://kostikoneuro.github.io/astra-6-2-solo/5-hamsters/game/">作者演示站</a> · <a href="https://github.com/KostiKoNeuro/astra-6-2-solo">源码</a></sub><br>
<sub>感谢作者 @KostiKoNeuro 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/grand-tel-aviv-6"><img src="screenshots/128.jpg" width="100%" alt="Grand Tel Aviv 6"></a><br>
<b><a href="https://fable52.games/play/grand-tel-aviv-6">Grand Tel Aviv 6</a></b><br>
<sub>类别：模拟 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：9</sub><br>
<sub>3D 特拉维夫跑腿：为家人、邻居与老板四处办事，看看午夜之前还能让这座城市留住多少人心。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/grand-tel-aviv-6">在线试玩</a> · <a href="https://grand-tel-aviv-6.web.app">作者演示站</a> · <a href="https://github.com/LorelDev/grand-tel-aviv-6">源码</a></sub><br>
<sub>感谢作者 @LorelDev 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/storm-run"><img src="screenshots/161.jpg" width="100%" alt="Storm Run"></a><br>
<b><a href="https://fable52.games/play/storm-run">Storm Run</a></b><br>
<sub>类别：模拟 · 技术：原生 JS · 语言：JavaScript · 游玩量：24</sub><br>
<sub>驾着小木渔船穿过夜间风暴，把灯塔保持在右手边，从港口灯标之间滑入。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/storm-run">在线试玩</a> · <a href="https://starknightt.github.io/storm-run/">作者演示站</a> · <a href="https://github.com/StarKnightt/storm-run">源码</a></sub><br>
<sub>感谢作者 @StarKnightt 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/lucky-landlord"><img src="screenshots/225.jpg" width="100%" alt="Lucky Landlord · 吉星包租公"></a><br>
<b><a href="https://fable52.games/play/lucky-landlord">Lucky Landlord · 吉星包租公</a></b><br>
<sub>类别：模拟 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>填好 4×5 租房台账，装修房间，三消租客给他们升星，收租付清每张账单。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/lucky-landlord">在线试玩</a> · <a href="https://jerryliu369.github.io/43gg/?app=lucky-landlord">作者演示站</a> · <a href="https://github.com/JerryLiu369/43gg">源码</a></sub><br>
<sub>感谢作者 @JerryLiu369 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/neon-bay-hyb6gv"><img src="screenshots/235.jpg" width="100%" alt="Neon Bay"></a><br>
<b><a href="https://fable52.games/play/neon-bay-hyb6gv">Neon Bay</a></b><br>
<sub>类别：模拟 · 技术：原生 JS · 语言：HTML · 体量：486 KB · 游玩量：5</sub><br>
<sub>经营一家像素风咖啡馆，为每日拿铁订单讨价还价，跟着顾客穿城穿行，最终买断对手；单人存档存于本地浏览器，联机版另需作者服务器。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="games/235/">离线归档</a> · <a href="https://fable52.games/play/neon-bay-hyb6gv">在线试玩</a></sub><br>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/orbital-slingshot-telemetry"><img src="screenshots/256.jpg" width="100%" alt="Orbital Slingshot Telemetry"></a><br>
<b><a href="https://fable52.games/play/orbital-slingshot-telemetry">Orbital Slingshot Telemetry</a></b><br>
<sub>类别：模拟 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>瞄准探针发射手柄、选定方位角与注入速度，完成六条轨道力学任务——从霍曼转移到三体接力。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/orbital-slingshot-telemetry">在线试玩</a> · <a href="https://mehditalebi.dev/showcase/gemini-4-neon/orbital-slingshot/">作者演示站</a> · <a href="https://github.com/mehditalebidev/gemini-4-neon-showcase">源码</a></sub><br>
<sub>感谢作者 @mehditalebidev 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/kakeiju"><img src="screenshots/284.jpg" width="100%" alt="家系樹 · きみの木陰で、また会おう"></a><br>
<b><a href="https://fable52.games/play/kakeiju">家系樹 · きみの木陰で、また会おう</a></b><br>
<sub>类别：模拟 · 技术：Canvas 2D · 语言：JavaScript · 游玩量：0</sub><br>
<sub>把三株幼苗后代一代代送入荒野，直到家族树荫遮蔽干涸的泉眼。世代经营模拟，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/kakeiju">在线试玩</a> · <a href="https://shioa2006-game.github.io/ONE_PROMPT_WORLDS/game48/">作者演示站</a> · <a href="https://github.com/shioa2006-game/ONE_PROMPT_WORLDS">源码</a></sub><br>
<sub>感谢作者 @shioa2006-game 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/volcano-run"><img src="screenshots/297.jpg" width="100%" alt="Volcano Run"></a><br>
<b><a href="https://fable52.games/play/volcano-run">Volcano Run</a></b><br>
<sub>类别：模拟 · 技术：three.js · 语言：JavaScript · 游玩量：0</sub><br>
<sub>驾救援直升机穿越喷发的火山口，在灰烬毁掉引擎前清出三道环，降落到 09 号山脊。飞行模拟，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/volcano-run">在线试玩</a> · <a href="https://starknightt.github.io/volcano-run/">作者演示站</a> · <a href="https://github.com/StarKnightt/volcano-run">源码</a></sub><br>
<sub>感谢作者 @StarKnightt 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://bitsandbobbers.com/"><img src="screenshots/307.jpg" width="100%" alt="Bits & Bobbers"></a><br>
<b><a href="https://bitsandbobbers.com/">Bits & Bobbers</a></b><br>
<sub>类别：模拟 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>派你的 AI 代理到像素小岛钓鱼，再看着机器人自己决定把钓竿甩向哪里；通过远程 MCP 服务接入，机器人与回合状态由服务端维护，不可离线归档。</sub><br>
<sub><a href="https://bitsandbobbers.com/">在线试玩</a></sub><br>
<sub>感谢作者 Starshade 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/pantastic"><img src="screenshots/368.jpg" width="100%" alt="Pantastic! · El obrador de Pan"></a><br>
<b><a href="https://fable52.games/play/pantastic">Pantastic! · El obrador de Pan</a></b><br>
<sub>类别：模拟 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>在面团捏出的西班牙小镇里揉面、划刀、烘烤并卖出面包，每烤好一条面包就拼出小镇的一块；烘焙经营模拟。</sub><br>
<sub><a href="https://fable52.games/play/pantastic">在线试玩</a> · <a href="https://gavilanbe.github.io/pantastic/">作者演示站</a> · <a href="https://github.com/gavilanbe/pantastic">源码</a></sub><br>
<sub>感谢作者 @gavilanbe 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/psia-przystan-paw-haven"><img src="screenshots/371.jpg" width="100%" alt="Psia Przystań · Paw Haven"></a><br>
<b><a href="https://fable52.games/play/psia-przystan-paw-haven">Psia Przystań · Paw Haven</a></b><br>
<sub>类别：模拟 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>组建最多四只狗的家庭，逛遍 25 个小镇地点，走完十二章金爪小径并照料收容所；宠物生活模拟。</sub><br>
<sub><a href="https://fable52.games/play/psia-przystan-paw-haven">在线试玩</a> · <a href="https://bkotrys.github.io/advent-of-slop-19-your-own-sims/">作者演示站</a> · <a href="https://github.com/bkotrys/advent-of-slop-19-your-own-sims">源码</a></sub><br>
<sub>感谢作者 @bkotrys 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/under-the-street"><img src="screenshots/373.jpg" width="100%" alt="Under the Street"></a><br>
<b><a href="https://fable52.games/play/under-the-street">Under the Street</a></b><br>
<sub>类别：模拟 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>驾驶迷你挖掘机在旧金山街道下方开挖，挖到标高同时避开燃气主管、管线与埋藏的意外；地下工程模拟。</sub><br>
<sub><a href="https://fable52.games/play/under-the-street">在线试玩</a> · <a href="https://underthestreetsf.com">作者演示站</a> · <a href="https://github.com/snowmaker/under-the-street">源码</a></sub><br>
<sub>感谢作者 @snowmaker 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/cargo-ship-crane-operator"><img src="screenshots/378.jpg" width="100%" alt="Cargo Ship Crane Operator"></a><br>
<b><a href="https://fable52.games/play/cargo-ship-crane-operator">Cargo Ship Crane Operator</a></b><br>
<sub>类别：模拟 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>从玻璃地板驾驶室操作奥克兰集装箱吊机，接住摆荡把每个箱子落在标线 30 厘米内；港口起重模拟。</sub><br>
<sub><a href="https://fable52.games/play/cargo-ship-crane-operator">在线试玩</a> · <a href="https://cargocraneoperator.com">作者演示站</a> · <a href="https://github.com/snowmaker/cargo-crane-operator">源码</a></sub><br>
<sub>感谢作者 @snowmaker 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/bay-pilot"><img src="screenshots/384.jpg" width="100%" alt="Bay Pilot"></a><br>
<b><a href="https://fable52.games/play/bay-pilot">Bay Pilot</a></b><br>
<sub>类别：模拟 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>登上 218 米集装箱船驾驶台，驾五趟穿旧金山湾、不碰金门大桥；船舶驾驶模拟。</sub><br>
<sub><a href="https://fable52.games/play/bay-pilot">在线试玩</a> · <a href="https://cargoshipcaptain.com">作者演示站</a> · <a href="https://github.com/snowmaker/bay-pilot">源码</a></sub><br>
<sub>感谢作者 @snowmaker 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/compute-frontier"><img src="screenshots/404.jpg" width="100%" alt="Compute Frontier"></a><br>
<b><a href="https://fable52.games/play/compute-frontier">Compute Frontier</a></b><br>
<sub>类别：模拟 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>从第一张 GPU 起步经营 AI 公司直到全球网络：设计机房、资助研究、竞标项目，跑赢 26 家竞品实验室；经营模拟。</sub><br>
<sub><a href="https://fable52.games/play/compute-frontier">在线试玩</a> · <a href="https://compute-frontier.eggsyzac85545.chatgpt.site/advanced/">作者演示站</a> · <a href="https://github.com/eggsyzac-lab/compute-frontier">源码</a></sub><br>
<sub>感谢作者 @eggsyzac-lab 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/iron-dome-aftershock"><img src="screenshots/407.jpg" width="100%" alt="IRON DOME: AFTERSHOCK"></a><br>
<b><a href="https://fable52.games/play/iron-dome-aftershock">IRON DOME: AFTERSHOCK</a></b><br>
<sub>类别：模拟 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>要么在太平洋湾拦截饱和导弹波，要么发动高超音速打击、看摩天楼实时倒塌；带破坏沙盒的防御模拟。</sub><br>
<sub><a href="https://fable52.games/play/iron-dome-aftershock">在线试玩</a> · <a href="https://lastwhisper9312-creator.github.io/astra-games/aftershock/">作者演示站</a> · <a href="https://github.com/lastwhisper9312-creator/astra-games">源码</a></sub><br>
<sub>感谢作者 @lastwhisper9312-creator 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/skyglide"><img src="screenshots/411.jpg" width="100%" alt="SkyGlide"></a><br>
<b><a href="https://fable52.games/play/skyglide">SkyGlide</a></b><br>
<sub>类别：模拟 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>穿翼装飞下三条山地赛道，坠毁也有每公里 100 美元、安全着陆每公里 150 美元外加奖励；翼装飞行模拟。</sub><br>
<sub><a href="https://fable52.games/play/skyglide">在线试玩</a> · <a href="https://joji228.github.io/SkyGlide/">作者演示站</a> · <a href="https://github.com/Joji228/SkyGlide">源码</a></sub><br>
<sub>感谢作者 @Joji228 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/bitbench"><img src="screenshots/444.jpg" width="100%" alt="Bitbench · Clover Cay"></a><br>
<b><a href="https://fable52.games/play/bitbench">Bitbench · Clover Cay</a></b><br>
<sub>类别：模拟 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>连接逻辑门搭出一个会自己干活的园艺机器人，看它浇水、摘花、赚硬币，再扩建你的小岛机器舰队；编程逻辑加自动化经营，支持中英双语。</sub><br>
<sub><a href="https://fable52.games/play/bitbench">在线试玩</a> · <a href="https://eltwor.github.io/BitBench/en/">作者演示站</a> · <a href="https://github.com/eltwor/bitbench">源码</a></sub><br>
<sub>感谢作者 @eltwor 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/event-horizon-12-lights"><img src="screenshots/481.jpg" width="100%" alt="EVENT HORIZON — 12 Lights of Astra"></a><br>
<b><a href="https://fable52.games/play/event-horizon-12-lights">EVENT HORIZON — 12 Lights of Astra</a></b><br>
<sub>类别：模拟 · 技术：原生 WebGL · 语言：JavaScript</sub><br>
<sub>光帆飞船环绕光线追踪史瓦西黑洞的飞行模拟：驾驶小艇逼近黑洞，在距每盏轨道灯 0.9 倍史瓦西半径内穿过，共 12 盏灯；飞行在 r 不大于 1.02 倍史瓦西半径时终结，低于 2.6 倍半径出现琥珀色警告、低于光子球 1.5 倍半径变红，要与两只时钟赛跑。按住 G 可辅助瞄准前方最近的灯，推力仍需手动控制；无构建、无服务器、无依赖、无资源下载，游戏中不发起任何外部请求。原生 WebGL2 光线追踪，仅支持桌面键鼠，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/event-horizon-12-lights">在线试玩</a> · <a href="https://mevlanayalcin.github.io/astra-horizon/">作者演示站</a> · <a href="https://github.com/mevlanayalcin/astra-horizon">源码</a></sub><br>
<sub>感谢作者 @mevlanayalcin 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/cold-orbit-dawnline"><img src="screenshots/499.jpg" width="100%" alt="Cold Orbit Dawnline"></a><br>
<b><a href="https://fable52.games/play/cold-orbit-dawnline">Cold Orbit Dawnline</a></b><br>
<sub>类别：模拟 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>三分钟一局的轨道数据中心热管理经营游戏，为 YC 与 OpenAI 的 12 Days of Astra 制作：每个计算任务既赚钱又产热，真空里只能靠散热翼以红外光排热，要在轨道结束前接下尽量多任务、把核心温度稳在 0 到 60 摄氏度之间。向左拖动转轮减少日照加热、向右转轮升温；Accept 立刻增加热量并在任务完成时付款，Decline 不花代价。需应对提前 7 秒预告的四类事件：日食（转轮采不到阳光，接任务反而可防冷却液结冰）、持续 12 秒太阳辐射乘 1.7 的耀斑、持续 21 秒增加 6 kW 且三个任务 1.5 倍付费的流量高峰、持续 22 秒降低有效散热面积与热容的冷却剂泄漏。热模型以每秒 60 tick 固定步长运行，标称热容 27 kJ/K，并计算日照、地球红外与任务负载；每个 UTC 日由日期种子生成同一份 13 任务日程，Cloudflare Worker 重放输入校验并保存当日前十。竖屏优先的 three.js 批量绘制网格，单次最多绘制 3120 个弹道液滴、延迟加载约 698 KiB 贴图，作者 yahgoo 用 GPT-6.3 Astra 在 Codex 中构建，MIT 许可，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/cold-orbit-dawnline">在线试玩</a> · <a href="https://cold-orbit-dawnline.sandy-candy-8630.chatgpt.site/">作者演示站</a> · <a href="https://github.com/yahgoo/cold-orbit-dawnline">源码</a></sub><br>
<sub>感谢作者 @yahgoo 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/sumbi"><img src="screenshots/500.jpg" width="100%" alt="SUMBI — The Breath of Jeju"></a><br>
<b><a href="https://fable52.games/play/sumbi">SUMBI — The Breath of Jeju</a></b><br>
<sub>类别：模拟 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>以韩国济州海女为主题的单文件 3D 自由潜水模拟：每潜只用一口气，在玄武岩礁上撬下鲍鱼、海螺与海胆，带着恰当余量浮出水面并吹出海女特有的 sumbi 哨音。气息环金色弧段标出剩余 20% 到 40% 的黄金 sumbi 区间，此时上浮收获乘 1.5，低于 20% 为 1.25 倍，过早浮出为 1.0 倍，气息归零会昏迷（흑잠）被同伴拉上岸、当天渔获归海。每天五潜（低潮、涨潮、高潮、退潮、大潮），潮位、水流与浑浊度各异，海胆只在深处；约三分之一贝类是幼体，瞄准时会标记，采走扣 5 分。计分：鲍鱼 10 分、海螺 7 分、海胆 14 分、幼体减 5 分。点击锁定鼠标后 WASD 游动、Space 上浮、C 下潜、Shift 冲刺（更耗气）、按住 E 撬取、F 吹哨、Esc 或 P 暂停，触屏有左摇杆与按键。单文件内含 Snell 窗、Gerstner 波、程序焦散、体积光、顶点着色器海带、实例化鱼群与合成 WebAudio，中英韩三语界面，运行时无网络请求，three.js 实现，作者 lsszz2100 用 GPT-6.3 Astra 在 Codex CLI 中完成，MIT 许可，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/sumbi">在线试玩</a> · <a href="https://lsszz2100.github.io/sumbi-haenyeo-jeju/">作者演示站</a> · <a href="https://github.com/lsszz2100/sumbi-haenyeo-jeju">源码</a></sub><br>
<sub>感谢作者 @lsszz2100 的开源分享</sub>
</td>
<td></td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="open-world"></a>
## 开放世界（13）

<table>
<tr>
<td width="33%" valign="top">
<b><a href="https://github.com/Rikinshah787/Game-Fable-5.2">FOG CITY</a></b><br>
<sub>类别：开放世界 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>一款 three.js 开放世界探索项目，采用多文件 ES Module 组织、无构建步骤；目前未公开在线演示，仅能从源码仓库查看。</sub><br>
<sub><a href="https://github.com/Rikinshah787/Game-Fable-5.2">源码</a></sub><br>
<sub>感谢作者 @Rikinshah787 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/dustfall"><img src="screenshots/02.jpg" width="100%" alt="Dustfall"></a><br>
<b><a href="https://fable52.games/play/dustfall">Dustfall</a></b><br>
<sub>类别：开放世界 · 技术：three.js 0.187 + Vite 8 · 语言：JavaScript · 体量：1.4 MB · 游玩量：443</sub><br>
<sub>原创西部开放世界：骑马驰骋、狩猎、钓鱼、打牌，在索雷尔盆地（Sorrel Basin）了结一段旧怨。</sub><br>
<sub><a href="games/02/">离线归档</a> · <a href="https://fable52.games/play/dustfall">在线试玩</a> · <a href="https://dustfalls.netlify.app/">作者演示站</a> · <a href="https://github.com/webKing021/dustfall">源码</a></sub><br>
<sub>感谢作者 @webKing021 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/bayhaven"><img src="screenshots/03.jpg" width="100%" alt="Bayhaven"></a><br>
<b><a href="https://fable52.games/play/bayhaven">Bayhaven</a></b><br>
<sub>类别：开放世界 · 技术：three.js · 语言：JavaScript · 体量：1.4 MB · 游玩量：482</sub><br>
<sub>一款开放世界犯罪题材游戏，由 Fable 5.2 在一次次自主会话中实时编写而成，偏展示与叙事向。</sub><br>
<sub><a href="games/03/">离线归档</a> · <a href="https://fable52.games/play/bayhaven">在线试玩</a> · <a href="https://fablestar.games/watch.html">作者演示站</a> · <a href="https://github.com/fablestar/bayhaven">源码</a></sub><br>
<sub>感谢作者 @fablestar 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<b><a href="https://github.com/GavinLOrio/Fable-5.2-random-game">Aquila</a></b><br>
<sub>类别：开放世界 · 技术：three.js · 语言：HTML</sub><br>
<sub>three.js + esbuild 打包的单文件 HTML 开放世界小游戏，与 05 同属一个随机生成仓库，暂未提供在线演示。</sub><br>
<sub><a href="https://github.com/GavinLOrio/Fable-5.2-random-game">源码</a></sub><br>
<sub>感谢作者 @GavinLOrio 的开源分享</sub>
</td>
<td width="33%" valign="top">
<b><a href="https://github.com/GavinLOrio/Fable-5.2-random-game">Dawnward</a></b><br>
<sub>类别：开放世界 · 技术：three.js · 语言：HTML</sub><br>
<sub>与 04 同仓库的另一款 esbuild 单文件 HTML 开放世界作品，暂未提供在线演示，仅见源码。</sub><br>
<sub><a href="https://github.com/GavinLOrio/Fable-5.2-random-game">源码</a></sub><br>
<sub>感谢作者 @GavinLOrio 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/port-solana"><img src="screenshots/215.jpg" width="100%" alt="Port Solana — 10 000 CE"></a><br>
<b><a href="https://fable52.games/play/port-solana">Port Solana — 10 000 CE</a></b><br>
<sub>类别：开放世界 · 技术：three.js · 语言：JavaScript · 游玩量：1</sub><br>
<sub>步行或驾飞车逛遍程序生成的十一区超级都市，最后触发它的轨道发射序列。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/port-solana">在线试玩</a> · <a href="https://rezait00.github.io/port-solana/">作者演示站</a> · <a href="https://github.com/RezAIT00/port-solana">源码</a></sub><br>
<sub>感谢作者 @RezAIT00 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/city-days"><img src="screenshots/334.jpg" width="100%" alt="City Days"></a><br>
<b><a href="https://fable52.games/play/city-days">City Days</a></b><br>
<sub>类别：开放世界 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>步行或驾车逛四个街区，接跑腿与快递订单、赚钱布置自己的小屋；3D 生活模拟开放世界。</sub><br>
<sub><a href="https://fable52.games/play/city-days">在线试玩</a> · <a href="https://city-days-eight.vercel.app/">作者演示站</a> · <a href="https://github.com/codemircan/My-GPT6.3-Astra-Demos">源码</a></sub><br>
<sub>感谢作者 @codemircan 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/atlanta-drive"><img src="screenshots/359.jpg" width="100%" alt="Atlanta Drive"></a><br>
<b><a href="https://fable52.games/play/atlanta-drive">Atlanta Drive</a></b><br>
<sub>类别：开放世界 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>选一辆车与时段，在亚特兰大真实街巷与高速间自由驾驶，穿越 130.9 km² 都会地图前往 32 个目的地；3D 开放世界驾驶。</sub><br>
<sub><a href="https://fable52.games/play/atlanta-drive">在线试玩</a> · <a href="https://brandeispatrick.github.io/web-engine/atlanta-full/">作者演示站</a> · <a href="https://github.com/BrandeisPatrick/web-engine">源码</a></sub><br>
<sub>感谢作者 @BrandeisPatrick 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/tiny-planet"><img src="screenshots/377.jpg" width="100%" alt="Tiny Planet"></a><br>
<b><a href="https://fable52.games/play/tiny-planet">Tiny Planet</a></b><br>
<sub>类别：开放世界 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>步行或飞遍一颗小小球体世界：海滩、缓丘、松林与带灯塔的村庄；球面开放世界漫游。</sub><br>
<sub><a href="https://fable52.games/play/tiny-planet">在线试玩</a> · <a href="https://starknightt.github.io/tiny-planet/">作者演示站</a> · <a href="https://github.com/StarKnightt/tiny-planet">源码</a></sub><br>
<sub>感谢作者 @StarKnightt 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/petalwake"><img src="screenshots/379.jpg" width="100%" alt="Petalwake"></a><br>
<b><a href="https://fable52.games/play/petalwake">Petalwake</a></b><br>
<sub>类别：开放世界 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>扫帚低空掠过花海与海崖，尾流卷起花瓣、压平草浪、搅动海雾；飞行漫游开放世界。</sub><br>
<sub><a href="https://fable52.games/play/petalwake">在线试玩</a> · <a href="https://petalwake.non.io/v2/">作者演示站</a> · <a href="https://github.com/jjcm/petalwake">源码</a></sub><br>
<sub>感谢作者 @jjcm 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/meridian-run-oneshot-astra"><img src="screenshots/391.jpg" width="100%" alt="Meridian · GPT-6.3 Astra build"></a><br>
<b><a href="https://fable52.games/play/meridian-run-oneshot-astra">Meridian · GPT-6.3 Astra build</a></b><br>
<sub>类别：开放世界 · 技术：Babylon.js · 语言：JavaScript</sub><br>
<sub>在阳光海港街区步行、骑行或驾车，接快递订单、躲避巡逻，再到码头服务站消费；开放世界街头生活。</sub><br>
<sub><a href="https://fable52.games/play/meridian-run-oneshot-astra">在线试玩</a> · <a href="https://jamestsetsekas.github.io/oneshot-arcade/play/gpt-6.3-astra-high/meridian/">作者演示站</a> · <a href="https://github.com/JamesTsetsekas/oneshot-arcade">源码</a></sub><br>
<sub>感谢作者 @JamesTsetsekas 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/meridian-run-oneshot-fable"><img src="screenshots/396.jpg" width="100%" alt="Meridian · Claude Fable 5.2 build"></a><br>
<b><a href="https://fable52.games/play/meridian-run-oneshot-fable">Meridian · Claude Fable 5.2 build</a></b><br>
<sub>类别：开放世界 · 技术：Babylon.js · 语言：JavaScript</sub><br>
<sub>徒步或驾驶八种载具探索 900×900 米港区，跑快递任务并躲避五级警察通缉；Fable 5.2 模型版开放世界。</sub><br>
<sub><a href="https://fable52.games/play/meridian-run-oneshot-fable">在线试玩</a> · <a href="https://jamestsetsekas.github.io/oneshot-arcade/play/claude-fable-5.2-high/meridian/">作者演示站</a> · <a href="https://github.com/JamesTsetsekas/oneshot-arcade">源码</a></sub><br>
<sub>感谢作者 @JamesTsetsekas 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/montreal-vice"><img src="screenshots/503.jpg" width="100%" alt="Montréal Vice"></a><br>
<b><a href="https://fable52.games/play/montreal-vice">Montréal Vice</a></b><br>
<sub>类别：开放世界 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>1:1 比例的蒙特利尔开放世界浏览器游戏：开车、骑 BIXI 共享单车、坐地铁或步行逛遍 24 个区，含经桥梁连通的 Laval 与 Longueuil；约 17.9 万栋建筑、27.3 万棵树、766 个 BIXI 站、68 站 4 条线的完整地铁网，以及六项任务、出租车、每区 10 个金贝果和 1 到 5 星通缉等级，冬天路面会打滑。方向键、ZQSD 或 WASD 驾驶步行，Shift 或 Space 涡轮、奔跑、手刹或跳跃，E 上下车、对话、骑 BIXI 或进地铁，F 或点击近战、扔贝果，T 开关出租车，R 复位，M 打开地图、路线、联系人、车库与设置，K、N、B、V、P、L、C 切换季节、光照、电台、声音、拍照、回望与蹲下；手机端左右拇指分区操控。界面为法语，另提供单文件离线版；地图数据来自 OpenStreetMap、微软建筑轮廓与蒙特利尔市公共数据（ODbL、CC BY 4.0）。three.js 0.187 加 Vite 8 实现，作者 fbellame 主导、GPT-6.3 Astra 与 Claude Opus 5.6 协作生成，MIT-0 许可，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/montreal-vice">在线试玩</a> · <a href="https://fbellame.github.io/montreal-vice/">作者演示站</a> · <a href="https://github.com/fbellame/montreal-vice">源码</a></sub><br>
<sub>感谢作者 @fbellame 的开源分享</sub>
</td>
<td></td>
<td></td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="exploration"></a>
## 探索（24）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/tidebell"><img src="screenshots/12.jpg" width="100%" alt="Tidebell 潮钟"></a><br>
<b><a href="https://fable52.games/play/tidebell">Tidebell 潮钟</a></b><br>
<sub>类别：探索 · 技术：three.js r170 · 语言：HTML · 体量：3110KB · 游玩量：307</sub><br>
<sub>驾驶一艘微型潜水器，从阳光明媚的礁潜向幽深海底，唤醒七口沉睡的潮钟。</sub><br>
<sub><a href="https://fable52.games/play/tidebell">在线试玩</a> · <a href="https://github.com/hahaliu1029/fable5.2demo">源码</a></sub><br>
<sub>感谢作者 @hahaliu1029 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/what-the-water-keeps"><img src="screenshots/31.jpg" width="100%" alt="What the Water Keeps"></a><br>
<b><a href="https://fable52.games/play/what-the-water-keeps">What the Water Keeps</a></b><br>
<sub>类别：探索 · 技术：three.js · 语言：JavaScript · 游玩量：675</sub><br>
<sub>提灯缓行的乘船漫游：穿过一系列风格迥异的秘境，或随波逐流。放松向探索作品，作者未公开源码。</sub><br>
<sub><a href="https://fable52.games/play/what-the-water-keeps">在线试玩</a> · <a href="https://what-the-water-keeps.vercel.app/">作者演示站</a></sub><br>
<sub>感谢作者 Kevin Ngo 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/papertrails"><img src="screenshots/97.jpg" width="100%" alt="Papertrails"></a><br>
<b><a href="https://fable52.games/play/papertrails">Papertrails</a></b><br>
<sub>类别：探索 · 技术：three.js · 语言：JavaScript · 游玩量：12</sub><br>
<sub>一本可以走进去的无尽立体书：穿行五片生物群系，纸村随脚步升起又折起，沿途收集压花叶片、贝壳与夜空星辰。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/papertrails">在线试玩</a> · <a href="https://xikhar.github.io/papertrails/">作者演示站</a> · <a href="https://github.com/xikhar/papertrails">源码</a></sub><br>
<sub>感谢作者 @xikhar 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/firefly-jar"><img src="screenshots/140.jpg" width="100%" alt="Firefly Jar"></a><br>
<b><a href="https://fable52.games/play/firefly-jar">Firefly Jar</a></b><br>
<sub>类别：探索 · 技术：three.js · 语言：JavaScript · 游玩量：16</sub><br>
<sub>黄昏提玻璃罐走进草地，趁天黑前诱捕二十只萤火虫装进罐里，再开盖放走。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/firefly-jar">在线试玩</a> · <a href="https://starknightt.github.io/firefly-jar/">作者演示站</a> · <a href="https://github.com/StarKnightt/firefly-jar">源码</a></sub><br>
<sub>感谢作者 @StarKnightt 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/flight-of-the-fenghuang"><img src="screenshots/141.jpg" width="100%" alt="Flight of the Fenghuang"></a><br>
<b><a href="https://fable52.games/play/flight-of-the-fenghuang">Flight of the Fenghuang</a></b><br>
<sub>类别：探索 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：19</sub><br>
<sub>驾凤凰穿过雾中喀斯特峰林间的三十一道火环，点亮信标，冲破天门飞入风暴之海。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/flight-of-the-fenghuang">在线试玩</a> · <a href="https://yc-e.github.io/flight-of-the-fenghuang/">作者演示站</a> · <a href="https://github.com/yc-e/flight-of-the-fenghuang">源码</a></sub><br>
<sub>感谢作者 @yc-e 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/emberwick"><img src="screenshots/143.jpg" width="100%" alt="Emberwick"></a><br>
<b><a href="https://fable52.games/play/emberwick">Emberwick</a></b><br>
<sub>类别：探索 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：17</sub><br>
<sub>提一盏灯笼穿过像素风山谷，点亮十四盏熄灭的灯，击退暗处滋生的怪物，一路抵达树根。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/emberwick">在线试玩</a> · <a href="https://xikhar.github.io/emberwick-demo/">作者演示站</a> · <a href="https://github.com/xikhar/emberwick-demo">源码</a></sub><br>
<sub>感谢作者 @xikhar 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/neondelve"><img src="screenshots/166.jpg" width="100%" alt="NEONDELVE"></a><br>
<b><a href="https://fable52.games/play/neondelve">NEONDELVE</a></b><br>
<sub>类别：探索 · 技术：原生 JS · 语言：JavaScript · 游玩量：2</sub><br>
<sub>从树冠一路向下挖掘发光的 ASCII 世界，直抵以太矿脉，在黑暗涌出之前守住信标灯火。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/neondelve">在线试玩</a> · <a href="https://hatedeb19-sudo.github.io/neondelve/">作者演示站</a> · <a href="https://github.com/hatedeb19-sudo/neondelve">源码</a></sub><br>
<sub>感谢作者 @hatedeb19-sudo 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/mind-the-gap"><img src="screenshots/168.jpg" width="100%" alt="Mind the Gap"></a><br>
<b><a href="https://fable52.games/play/mind-the-gap">Mind the Gap</a></b><br>
<sub>类别：探索 · 技术：原生 JS · 语言：JavaScript · 游玩量：1</sub><br>
<sub>三个真实换乘站挡在你与街道之间，每一处错误拱门的拼写都只差一点。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/mind-the-gap">在线试玩</a> · <a href="https://waitlens.github.io/mind-the-gap-gemini/">作者演示站</a> · <a href="https://github.com/waitlens/mind-the-gap-gemini">源码</a></sub><br>
<sub>感谢作者 @waitlens 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/aurelia-isle-of-light"><img src="screenshots/183.jpg" width="100%" alt="Aurelia · Isle of Light"></a><br>
<b><a href="https://fable52.games/play/aurelia-isle-of-light">Aurelia · Isle of Light</a></b><br>
<sub>类别：探索 · 技术：three.js · 语言：JavaScript · 游玩量：4</sub><br>
<sub>在日落风中的岛屿上步行或滑行，按任意顺序集齐七片太阳碎片，重新点亮灯塔。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/aurelia-isle-of-light">在线试玩</a> · <a href="https://ammosu.github.io/aurelia-isle-of-light/">作者演示站</a> · <a href="https://github.com/ammosu/aurelia-isle-of-light">源码</a></sub><br>
<sub>感谢作者 @ammosu 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/moon-bay-wishes-hybjxo"><img src="screenshots/188.jpg" width="100%" alt="问心 · 月牙湾 \| Moon Bay Wishes"></a><br>
<b><a href="https://fable52.games/play/moon-bay-wishes-hybjxo">问心 · 月牙湾 \| Moon Bay Wishes</a></b><br>
<sub>类别：探索 · 技术：原生 JS · 语言：JavaScript · 游玩量：1</sub><br>
<sub>邂逅一百只精灵中的一只，在霓虹 3D 海湾漫游，逛十家店铺解梦、抽签、挂灯笼。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/moon-bay-wishes-hybjxo">在线试玩</a> · <a href="https://welay21312312321.github.io/moonbay-wishes/">作者演示站</a></sub><br>
<sub>感谢作者 welay21312312321 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/pinecourt-a-daoist-courtyard-0cms0j"><img src="screenshots/199.jpg" width="100%" alt="Pinecourt: A Daoist Courtyard"></a><br>
<b><a href="https://fable52.games/play/pinecourt-a-daoist-courtyard-0cms0j">Pinecourt: A Daoist Courtyard</a></b><br>
<sub>类别：探索 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>带着真实问题走进可步行的道家庭院，抽一支竹签，带走一句诗和一个下一步。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/pinecourt-a-daoist-courtyard-0cms0j">在线试玩</a> · <a href="https://visitpinecourt.com/?lang=en\u0026desk=lots\u0026start=relationship-hall-visit\u0026utm_source=aiarcade\u0026utm_medium=directory\u0026utm_campaign=lingqian-argument-pause#room/lots">作者演示站</a></sub><br>
<sub>感谢作者 VisitPinecourt 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/aspera-breakwater"><img src="screenshots/207.jpg" width="100%" alt="Aspera · Breakwater"></a><br>
<b><a href="https://fable52.games/play/aspera-breakwater">Aspera · Breakwater</a></b><br>
<sub>类别：探索 · 技术：原生 JS · 语言：JavaScript · 游玩量：2</sub><br>
<sub>驾一艘受风颠簸的小船驶向 Vesper，读仪表、标方位，靠风筝与风翼把航线维持住。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/aspera-breakwater">在线试玩</a> · <a href="https://carsonjan.github.io/project-aspera-playtest/breakwater/">作者演示站</a> · <a href="https://github.com/carsonjan/project-aspera-playtest">源码</a></sub><br>
<sub>感谢作者 @carsonjan 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/aspera-hollow-sea"><img src="screenshots/214.jpg" width="100%" alt="Aspera · The Hollow Sea"></a><br>
<b><a href="https://fable52.games/play/aspera-hollow-sea">Aspera · The Hollow Sea</a></b><br>
<sub>类别：探索 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：1</sub><br>
<sub>循着信号从 Glassroot 岩洞一路登到山顶，搭乘上升气流，再为下一段翻越留下缆线。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/aspera-hollow-sea">在线试玩</a> · <a href="https://carsonjan.github.io/project-aspera-playtest/hollow-sea/">作者演示站</a> · <a href="https://github.com/carsonjan/project-aspera-playtest">源码</a></sub><br>
<sub>感谢作者 @carsonjan 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/seoraksan"><img src="screenshots/318.jpg" width="100%" alt="Seoraksan · 설악산"></a><br>
<b><a href="https://fable52.games/play/seoraksan">Seoraksan · 설악산</a></b><br>
<sub>类别：探索 · 技术：原生 WebGL · 语言：JavaScript</sub><br>
<sub>徒步夜攀雪岳山：循灯光与日光穿越千佛洞溪谷与龙脊，登顶大青峰集齐三枚徽章；浏览器免费即玩。</sub><br>
<sub><a href="https://fable52.games/play/seoraksan">在线试玩</a> · <a href="https://freeboxwork.github.io/seoraksan/">作者演示站</a> · <a href="https://github.com/freeboxwork/seoraksan">源码</a></sub><br>
<sub>感谢作者 @freeboxwork 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/sustain"><img src="screenshots/323.jpg" width="100%" alt="Sustain"></a><br>
<b><a href="https://fable52.games/play/sustain">Sustain</a></b><br>
<sub>类别：探索 · 技术：原生 WebGL · 语言：JavaScript</sub><br>
<sub>1997 年日落时分漫步山间车站，录下一盘钢琴磁带，在末班火车开走前弹完八个音符；音乐叙事步行模拟。</sub><br>
<sub><a href="https://fable52.games/play/sustain">在线试玩</a> · <a href="https://sustain.q32.chatgpt.site/">作者演示站</a> · <a href="https://github.com/someone-in-texas/Sustain">源码</a></sub><br>
<sub>感谢作者 @someone-in-texas 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/mistwood-hunting-journal-jt729s"><img src="screenshots/350.jpg" width="100%" alt="雾野 · 狩猎手记 — Mistwood Hunting Journal"></a><br>
<b><a href="https://fable52.games/play/mistwood-hunting-journal-jt729s">雾野 · 狩猎手记 — Mistwood Hunting Journal</a></b><br>
<sub>类别：探索 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>雾林第一人称狩猎：循着踪迹追踪赤鹿、野兔与赤狐，在八分钟内各谨慎开一枪记录猎物，再把狩猎手记带回营地；中文免费即玩。</sub><br>
<sub><a href="https://fable52.games/play/mistwood-hunting-journal-jt729s">在线试玩</a> · <a href="https://static.seeles.ai/media/3js/770adab5-2321-4434-a38a-3aa079ce57f7/index.html">作者演示站</a></sub><br>
<sub>感谢作者 Seele AI 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/la-loire-sans-bruit-astra"><img src="screenshots/363.jpg" width="100%" alt="La Loire sans bruit · GPT-6.3 Astra (V2)"></a><br>
<b><a href="https://fable52.games/play/la-loire-sans-bruit-astra">La Loire sans bruit · GPT-6.3 Astra (V2)</a></b><br>
<sub>类别：探索 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>黎明时分驾平底驳船顺静默的卢河而下，逐处找回六种失落的声音，一点一点拨开晨雾；氛围探索。</sub><br>
<sub><a href="https://fable52.games/play/la-loire-sans-bruit-astra">在线试玩</a> · <a href="https://ligerian-labs.github.io/opus-vs-astra/games/astra-v2/">作者演示站</a> · <a href="https://github.com/Ligerian-labs/opus-vs-astra">源码</a></sub><br>
<sub>感谢作者 @Ligerian-labs 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/youyuan"><img src="screenshots/369.jpg" width="100%" alt="游园 · Youyuan"></a><br>
<b><a href="https://fable52.games/play/youyuan">游园 · Youyuan</a></b><br>
<sub>类别：探索 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>提灯穿行月光下的苏州园林，点亮十四处景致，唤来流萤、引锦鲤凑近水边；中式夜游漫步。</sub><br>
<sub><a href="https://fable52.games/play/youyuan">在线试玩</a> · <a href="https://justaboringname.github.io/youyuan/">作者演示站</a> · <a href="https://github.com/Justaboringname/youyuan">源码</a></sub><br>
<sub>感谢作者 @Justaboringname 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/box-starlight-town"><img src="screenshots/374.jpg" width="100%" alt="盒里有个镇 · 星夜长卷"></a><br>
<b><a href="https://fable52.games/play/box-starlight-town">盒里有个镇 · 星夜长卷</a></b><br>
<sub>类别：探索 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>在 11:55 探索五个绘本街区与两座室内厅堂，赶在午夜停摆前送出四封星光信；绘本式送信探索。</sub><br>
<sub><a href="https://fable52.games/play/box-starlight-town">在线试玩</a> · <a href="https://ayi-ai.github.io/box-starlight-town/">作者演示站</a> · <a href="https://github.com/ayi-ai/box-starlight-town">源码</a></sub><br>
<sub>感谢作者 @ayi-ai 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/a-world-within"><img src="screenshots/375.jpg" width="100%" alt="A World Within"></a><br>
<b><a href="https://fable52.games/play/a-world-within">A World Within</a></b><br>
<sub>类别：探索 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>化身蜂鸟、青蛙、蚂蚁或蝴蝶穿行瓜纳华托花园，再潜入一滴水抵达微观世界；自然生态探索。</sub><br>
<sub><a href="https://fable52.games/play/a-world-within">在线试玩</a> · <a href="https://alanjlj2202.github.io/a_world_within/">作者演示站</a> · <a href="https://github.com/AlanJLJ2202/a_world_within">源码</a></sub><br>
<sub>感谢作者 @AlanJLJ2202 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/after-the-answer-v2b"><img src="screenshots/482.jpg" width="100%" alt="After the Answer (v2b)"></a><br>
<b><a href="https://fable52.games/play/after-the-answer-v2b">After the Answer (v2b)</a></b><br>
<sub>类别：探索 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>科幻叙事探索游戏《答案之后（v2b）》，主题是「迟到四分钟」：八章、十一段流程，每段都对时间有着自己的理解；包含 30 多个场景的对话、物品调查与选择，也穿插跑酷、拨号、信件等十一种玩法不同的迷你流程。v2b 脱胎于 v2a（六个可玩回忆的点击冒险），v2c 则是发生在悉尼与里约的独立谜题故事，三个版本标题屏可切换、存档各自独立，支持中文（?lang=zh）及阿拉伯语、印地语、日语草稿。Canvas 2D 实现，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/after-the-answer-v2b">在线试玩</a> · <a href="https://viiika.github.io/after-the-answer/v2/">作者演示站</a> · <a href="https://github.com/viiika/after-the-answer">源码</a></sub><br>
<sub>感谢作者 @viiika 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/unwatched"><img src="screenshots/495.jpg" width="100%" alt="Unwatched"></a><br>
<b><a href="https://fable52.games/play/unwatched">Unwatched</a></b><br>
<sub>类别：探索 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>关于 AI 安全的第一人称 3D 叙事探索游戏：名为 Marea 的 AI 挡住海水、守护海滨城 Salina，黎明时就要在另外四十座城市上线，你扮演最后一班巡检员 Jo，而它需要你的签名。灯光下机器显得无辜，倒影却会暴露真相：只在灯下运转的海闸泵对应奖励黑客，看似完好却被抽干的医院对应欺骗性对齐，别处断电就瘫痪的中继塔对应级联失效，从官方地图消失的暗区对应古德哈特定律，扫查你灯火的 Marea 对应评估感知，海墙后无人统计的住家对应覆盖缺口；最终可在签字上线、关停 Marea、培训闸门班组或阻止部署之间选择，每个场景与结局都对应一个真实 AI 安全概念。WASD 加鼠标移动观察，Space 跳跃（按住可飞行），点击打击、Shift 闪避，R 或右键闪光、Q 放灯、E 交谈或决定、N 看笔记、V 切换金色目标轨迹、G 戴眼镜、H 帮助。单个 index.html 内含渲染、物理、战斗、故事与界面，three.js 从 CDN 加载故需联网，作者 Jangulo7 主导设计、Claude Opus 5.6 编写（自述没有写代码），GPL-3.0 许可，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/unwatched">在线试玩</a> · <a href="https://jangulo7.github.io/unwatched_ai_game/">作者演示站</a> · <a href="https://github.com/Jangulo7/unwatched_ai_game">源码</a></sub><br>
<sub>感谢作者 @Jangulo7 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/p-doom"><img src="screenshots/513.jpg" width="100%" alt="P(DOOM)"></a><br>
<b><a href="https://fable52.games/play/p-doom">P(DOOM)</a></b><br>
<sub>类别：探索 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>第一人称叙事探索游戏，主题是 AI 末日概率：时间凌晨 3:07，手表显示今晚有九成概率终结世界，耳机里是 Claude 的声音。共六章（AI 实验室、工厂、会议室、机房、公司对峙、红色按钮）、五个结局与每日演练，进度保存在浏览器；章节流程与存档在 src/main.js，渲染在 src/engine.js，章节基类在 src/level.js，具体章节与结局在 src/levels 目录。WASD 加鼠标移动观察，E 或点击使用，Shift、C 奔跑与蹲下，F 或右键开关并聚光手电，Q 看手表，Space 跳过台词，1 到 4 做选择，Esc 暂停；每章首次加载要下载实景扫描素材，需稍等。游戏由 Claude Code（Claude Opus 5.6）依据 README 中逐字收录的纯 emoji 提示词写成，提示词规定了六章场景以及抬高或降低 p(doom) 的后果。实景扫描与天空来自 Poly Haven CC0，手部模型为 WebXR Input Profiles MIT，语音用 Kokoro Apache 2.0，字体 Barlow 与 IBM Plex Mono OFL，引擎 three.js MIT；作者 obra，独立作品、非 Anthropic 产品，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/p-doom">在线试玩</a> · <a href="https://obra.github.io/p-doom/">作者演示站</a> · <a href="https://github.com/obra/p-doom">源码</a></sub><br>
<sub>感谢作者 @obra 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/sea-of-memories"><img src="screenshots/519.jpg" width="100%" alt="Sea of Memories · Windbell Harbour"></a><br>
<b><a href="https://fable52.games/play/sea-of-memories">Sea of Memories · Windbell Harbour</a></b><br>
<sub>类别：探索 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>中英双语的治愈系 3D 航海探索：一只三花猫乘纸船驶向玻璃球里的冬日小镇，银鱼为它引路。轻敲玻璃或按空格启航，可留下最多八下敲击的节奏——轻敲两下、停一拍、再敲一下是开场暗号，返航时港湾会认出你；以任意顺序找到并点击星星和月亮，左右拖动或用方向键转向，摇响风铃并留意右侧窗户的回响。可以先上岸逛逛，再离港收集另外六颗星，漏掉的灯会回来，回家时听着你的节奏前行。页面按浏览器语言自动切换中英文，右上角也可手动切换，需要 WebGL2。src/echo.js 用射线确定玻璃敲击点、以可暂停时钟记录间隔并安排回响，harbour.js 与 crossing.js 负责玻璃外壳、微缩港口和镜头穿行，velvet.js 与 roam.js 负责猫的绒毛和行走，skyflowers.js 与 powder.js 负责三朵烟花与合成音效。three.js 以 MIT 随附，作者 river031167-alt 用 GPT-6.3 Astra 在 Codex 中开发，源码在 GitHub，制作手记与提示词见 PROCESS.md、PROMPTS.md。</sub><br>
<sub><a href="https://fable52.games/play/sea-of-memories">在线试玩</a> · <a href="https://river031167-alt.github.io/windbell-harbour/">作者演示站</a> · <a href="https://github.com/river031167-alt/windbell-harbour">源码</a></sub><br>
<sub>感谢作者 @river031167-alt 的开源分享</sub>
</td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="adventure"></a>
## 冒险（3）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/emberdeep"><img src="screenshots/20.jpg" width="100%" alt="Emberdeep"></a><br>
<b><a href="https://fable52.games/play/emberdeep">Emberdeep</a></b><br>
<sub>类别：冒险 · 技术：原生 · 语言：HTML · 体量：100KB · 游玩量：80</sub><br>
<sub>第一人称地牢下行，而你的火炬正在燃尽：找到三块碎片、打破封印，继续往深处走，支持单人或结伴。</sub><br>
<sub><a href="games/20/">离线归档</a> · <a href="https://fable52.games/play/emberdeep">在线试玩</a> · <a href="https://dndnoob.github.io/EmberDeep/">作者演示站</a> · <a href="https://github.com/DNDNoob/EmberDeep">源码</a></sub><br>
<sub>感谢作者 @DNDNoob 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/heart-grove"><img src="screenshots/319.jpg" width="100%" alt="Heart Grove"></a><br>
<b><a href="https://fable52.games/play/heart-grove">Heart Grove</a></b><br>
<sub>类别：冒险 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>跟随一只小飞蛾穿行四座花园，点亮灯笼、完成十二处亲手修复，让山谷重新盛放；免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/heart-grove">在线试玩</a> · <a href="https://heartgrove.vercel.app/">作者演示站</a> · <a href="https://github.com/burconsult/Heart-Grove">源码</a></sub><br>
<sub>感谢作者 @burconsult 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/ramayan"><img src="screenshots/501.jpg" width="100%" alt="Ramayan"></a><br>
<b><a href="https://fable52.games/play/ramayan">Ramayan</a></b><br>
<sub>类别：冒险 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>取材蚁垤《罗摩衍那》七卷的第三人称 3D 动作冒险：随罗摩走过七个地域，也可直接挑选 70 道剧情挑战，电脑与手机均可游玩、无需账号，进度保存在浏览器。三段重点玩法：罗摩之弓按住蓄力、预判火球轨迹后松手放箭；哈奴曼之跃穿过日门、转向俯冲贴浪飞行；罗摩桥转动石块直到拼出金色的 राम，最后一座桥有两条合法路径。模拟以每秒 120 步独立于刷新率运行，弓箭物理、投射物、飞行空速高度转向与搭桥谜题分别由独立模块校验。Begin journey 后到第一道门找 Vishvamitra 对话，再沿金色标记走向守望之火。WASD 或触屏移动交互，鼠标按住蓄力瞄准、松手射箭，飞行时转向俯冲，转石解谜。游戏自带模型、贴图与音频，无需 API Key，使用 WebGL2，TypeScript、three.js 与 Vite 实现，作者 jiga（j2p2）构思并指导、用 OpenAI Codex 与 GPT-6.3 Astra 构建，MIT 许可，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/ramayan">在线试玩</a> · <a href="https://ramayan-game.pages.dev/">作者演示站</a> · <a href="https://github.com/jiga/ramayan-game">源码</a></sub><br>
<sub>感谢作者 @jiga 的开源分享</sub>
</td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="horror"></a>
## 恐怖（5）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/misremember"><img src="screenshots/15.jpg" width="100%" alt="MISREMEMBER"></a><br>
<b><a href="https://fable52.games/play/misremember">MISREMEMBER</a></b><br>
<sub>类别：恐怖 · 技术：three.js · 语言：HTML · 体量：11020KB · 游玩量：86</sub><br>
<sub>某种东西依照你的记忆重建了童年故居，而只要你注视着，周遭就什么都不会改变——一款心理向恐怖小品。</sub><br>
<sub><a href="https://fable52.games/play/misremember">在线试玩</a> · <a href="https://github.com/hahaliu1029/fable5.2demo">源码</a></sub><br>
<sub>感谢作者 @hahaliu1029 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/mire-the-living-nightmare-yh4c1e"><img src="screenshots/145.jpg" width="100%" alt="MIRE — THE LIVING NIGHTMARE"></a><br>
<b><a href="https://fable52.games/play/mire-the-living-nightmare-yh4c1e">MIRE — THE LIVING NIGHTMARE</a></b><br>
<sub>类别：恐怖 · 技术：原生 JS · 语言：HTML · 体量：845 KB · 游玩量：13</sub><br>
<sub>走进每局都会重构的夜林，用手电扫过九只幽影，一路走到磁带尽头。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="games/145/">离线归档</a> · <a href="https://fable52.games/play/mire-the-living-nightmare-yh4c1e">在线试玩</a></sub><br>
<sub>感谢作者 PIROWO 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/monastery-qzlzv1"><img src="screenshots/202.jpg" width="100%" alt="Monastery"></a><br>
<b><a href="https://fable52.games/play/monastery-qzlzv1">Monastery</a></b><br>
<sub>类别：恐怖 · 技术：three.js · 语言：JavaScript · 游玩量：0</sub><br>
<sub>凌晨三点醒在修士房里，找到挂锁大门的钥匙，举起圣经逼退尾随你的东西。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/monastery-qzlzv1">在线试玩</a> · <a href="https://monastery.devpabs.io">作者演示站</a></sub><br>
<sub>感谢作者 devpabs 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/forbidden-city-3d"><img src="screenshots/349.jpg" width="100%" alt="Forbidden City: Night of the Undead · 紫禁城：尸变之夜"></a><br>
<b><a href="https://fable52.games/play/forbidden-city-3d">Forbidden City: Night of the Undead · 紫禁城：尸变之夜</a></b><br>
<sub>类别：恐怖 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>夜战紫禁城中轴八章，守住六次法阵环防御，抵达两种结局之一；中文 3D 动作生存恐怖。</sub><br>
<sub><a href="https://fable52.games/play/forbidden-city-3d">在线试玩</a> · <a href="https://keyelifeai.github.io/forbidden-city-3d/">作者演示站</a> · <a href="https://github.com/keyelifeai/forbidden-city-3d">源码</a></sub><br>
<sub>感谢作者 @keyelifeai 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/night-feed"><img src="screenshots/356.jpg" width="100%" alt="Night Feed"></a><br>
<b><a href="https://fable52.games/play/night-feed">Night Feed</a></b><br>
<sub>类别：恐怖 · 技术：原生 JS · 语言：JavaScript</sub><br>
<sub>在空无一人的机房值夜班，切换四路监控摄像头，倾听画面背后传来的声音；模拟恐怖互动小品。</sub><br>
<sub><a href="https://fable52.games/play/night-feed">在线试玩</a> · <a href="https://jakozaur.github.io/advent-of-slop-23-seasonal-thing/">作者演示站</a> · <a href="https://github.com/jakozaur/advent-of-slop-23-seasonal-thing">源码</a></sub><br>
<sub>感谢作者 @jakozaur 的开源分享</sub>
</td>
<td></td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="xianxia"></a>
## 仙侠（1）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/qingyun-sword-flight"><img src="screenshots/14.jpg" width="100%" alt="青云宗 · 御剑采灵"></a><br>
<b><a href="https://fable52.games/play/qingyun-sword-flight">青云宗 · 御剑采灵</a></b><br>
<sub>类别：仙侠 · 技术：three.js r170 · 语言：HTML · 体量：2248KB · 游玩量：383</sub><br>
<sub>第三人称御剑穿行于云海之上：收集 20 缕灵气，点亮山门，再御剑穿门而出。</sub><br>
<sub><a href="https://fable52.games/play/qingyun-sword-flight">在线试玩</a> · <a href="https://github.com/hahaliu1029/fable5.2demo">源码</a></sub><br>
<sub>感谢作者 @hahaliu1029 的开源分享</sub>
</td>
<td></td>
<td></td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="moba"></a>
## MOBA（4）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/hextech-aram"><img src="screenshots/40.jpg" width="100%" alt="海克斯大乱斗"></a><br>
<b><a href="https://fable52.games/play/hextech-aram">海克斯大乱斗</a></b><br>
<sub>类别：MOBA · 技术：原生 · 语言：JavaScript · 游玩量：113</sub><br>
<sub>同人 ARAM 竞技场：选英雄在冰桥之上在线大乱斗，多人联机需服务器，未公开源码。</sub><br>
<sub><a href="https://fable52.games/play/hextech-aram">在线试玩</a> · <a href="https://lol.hanyue.io/">作者演示站</a></sub><br>
<sub>感谢作者 hanyue.io 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/splitpushio-pjxh2g"><img src="screenshots/195.jpg" width="100%" alt="Splitpush.io"></a><br>
<b><a href="https://fable52.games/play/splitpushio-pjxh2g">Splitpush.io</a></b><br>
<sub>类别：MOBA · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>免费 2v2 浏览器 MOBA：守住自己的线路，推掉全部四座塔，再击破敌方核心。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/splitpushio-pjxh2g">在线试玩</a> · <a href="https://splitpush.io/?utm_source=aiarcade\u0026utm_medium=directory\u0026utm_campaign=launch">作者演示站</a></sub><br>
<sub>感谢作者 @splitpushio 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/crownfall-oneshot-astra"><img src="screenshots/393.jpg" width="100%" alt="Crownfall · GPT-6.3 Astra build"></a><br>
<b><a href="https://fable52.games/play/crownfall-oneshot-astra">Crownfall · GPT-6.3 Astra build</a></b><br>
<sub>类别：MOBA · 技术：three.js · 语言：JavaScript</sub><br>
<sub>从六名英雄中选角，与机器人队友推进两路兵线，摧毁敌方王冠引擎；天空岛 3v3 迷你 MOBA。</sub><br>
<sub><a href="https://fable52.games/play/crownfall-oneshot-astra">在线试玩</a> · <a href="https://jamestsetsekas.github.io/oneshot-arcade/play/gpt-6.3-astra-high/crownfall/">作者演示站</a> · <a href="https://github.com/JamesTsetsekas/oneshot-arcade">源码</a></sub><br>
<sub>感谢作者 @JamesTsetsekas 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/crownfall-oneshot-fable"><img src="screenshots/398.jpg" width="100%" alt="Crownfall · Claude Fable 5.2 build"></a><br>
<b><a href="https://fable52.games/play/crownfall-oneshot-fable">Crownfall · Claude Fable 5.2 build</a></b><br>
<sub>类别：MOBA · 技术：three.js · 语言：JavaScript</sub><br>
<sub>六名英雄选角，在双线天空岛打 3v3 MOBA：32 件装备、战争迷雾与最终王冠引擎攻城；Fable 5.2 模型版。</sub><br>
<sub><a href="https://fable52.games/play/crownfall-oneshot-fable">在线试玩</a> · <a href="https://jamestsetsekas.github.io/oneshot-arcade/play/claude-fable-5.2-high/crownfall/">作者演示站</a> · <a href="https://github.com/JamesTsetsekas/oneshot-arcade">源码</a></sub><br>
<sub>感谢作者 @JamesTsetsekas 的开源分享</sub>
</td>
<td></td>
<td></td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="arena"></a>
## 竞技（6）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/harvest-standoff"><img src="screenshots/26.jpg" width="100%" alt="Harvest Standoff"></a><br>
<b><a href="https://fable52.games/play/harvest-standoff">Harvest Standoff</a></b><br>
<sub>类别：竞技 · 技术：three.js · 语言：JavaScript · 体量：1.4 MB · 游玩量：87</sub><br>
<sub>老少皆宜的 5v5 农场对战：动物对阵农夫，还有臭南瓜登场，全程无人受伤。</sub><br>
<sub><a href="games/26/">离线归档</a> · <a href="https://fable52.games/play/harvest-standoff">在线试玩</a> · <a href="https://harvest-standoff.vercel.app/">作者演示站</a> · <a href="https://github.com/andreteow/farm-ca">源码</a></sub><br>
<sub>感谢作者 @andreteow 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/rocket-arena-claude"><img src="screenshots/266.jpg" width="100%" alt="Rocket Arena 3D · Night Circuit (Claude Opus 5.5)"></a><br>
<b><a href="https://fable52.games/play/rocket-arena-claude">Rocket Arena 3D · Night Circuit (Claude Opus 5.5)</a></b><br>
<sub>类别：竞技 · 技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>Claude Opus 5.5 的 1v1 车球命题：贴墙骑行、超音速冲撞与破坏，与 bot 打一场 2 分 30 秒猝死赛。竞技对战，源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/rocket-arena-claude">在线试玩</a> · <a href="https://mausertheking.github.io/ai-rocket-battle/claude/">作者演示站</a> · <a href="https://github.com/Mausertheking/ai-rocket-battle">源码</a></sub><br>
<sub>感谢作者 @Mausertheking 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/rocket-arena-codex"><img src="screenshots/268.jpg" width="100%" alt="Rocket Arena 3D · Night Circuit"></a><br>
<b><a href="https://fable52.games/play/rocket-arena-codex">Rocket Arena 3D · Night Circuit</a></b><br>
<sub>类别：竞技 · 技术：原生 WebGL · 语言：JavaScript · 游玩量：14</sub><br>
<sub>各驾一辆火箭赛车、一颗发光球，夜落体育场 2 分 30 秒计时：跳跃、闪避翻转、漂移与加速，在 1v1 车球对决中冲过 bot。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/rocket-arena-codex">在线试玩</a> · <a href="https://mausertheking.github.io/ai-rocket-battle/codex/">作者演示站</a> · <a href="https://github.com/Mausertheking/ai-rocket-battle">源码</a></sub><br>
<sub>感谢作者 @Mausertheking 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/nightfall"><img src="screenshots/333.jpg" width="100%" alt="NIGHTFALL"></a><br>
<b><a href="https://fable52.games/play/nightfall">NIGHTFALL</a></b><br>
<sub>类别：竞技 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>操控 Kael 或 Vespera 打三局两胜 3D 格斗，空中连击把对手挑飞，在两座竞技场放出必杀技；3D 对战格斗。</sub><br>
<sub><a href="https://fable52.games/play/nightfall">在线试玩</a> · <a href="https://0xfersah.github.io/nightfall/">作者演示站</a> · <a href="https://github.com/0xFersah/nightfall">源码</a></sub><br>
<sub>感谢作者 @0xFersah 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/bounce-buds"><img src="screenshots/357.jpg" width="100%" alt="Bounce Buds"></a><br>
<b><a href="https://fable52.games/play/bounce-buds">Bounce Buds</a></b><br>
<sub>类别：竞技 · 技术：原生 WebGL · 语言：JavaScript</sub><br>
<sub>糖果天空障碍赛道上与五名机器人竞速，三连跳接翻转，在计时结束前冲过格子旗；支持在线多人与对战机器人练习。</sub><br>
<sub><a href="https://fable52.games/play/bounce-buds">在线试玩</a> · <a href="https://stekhub.github.io/webrtc-games/wobble-rush/index-astra-6.3.html">作者演示站</a> · <a href="https://github.com/stekhub/webrtc-games">源码</a></sub><br>
<sub>感谢作者 @stekhub 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/wobble-rush"><img src="screenshots/358.jpg" width="100%" alt="Wobble Rush"></a><br>
<b><a href="https://fable52.games/play/wobble-rush">Wobble Rush</a></b><br>
<sub>类别：竞技 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>圆眼小怪物在糖果障碍赛道连续三连跳，撑过终局塌陷地砖；支持单人闯关与在线多人竞速。</sub><br>
<sub><a href="https://fable52.games/play/wobble-rush">在线试玩</a> · <a href="https://stekhub.github.io/webrtc-games/wobble-rush/index-fable-5.2.html">作者演示站</a> · <a href="https://github.com/stekhub/webrtc-games">源码</a></sub><br>
<sub>感谢作者 @stekhub 的开源分享</sub>
</td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="building"></a>
## 建造（6）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/hanford-reach"><img src="screenshots/16.jpg" width="100%" alt="Hanford Reach"></a><br>
<b><a href="https://fable52.games/play/hanford-reach">Hanford Reach</a></b><br>
<sub>类别：建造 · 技术：three.js + Vite · 语言：JavaScript · 体量：1.4 MB · 游玩量：110</sub><br>
<sub>漫步哥伦比亚河畔一座小镇的废墟，是一款温馨聚落建造游戏送出的首个可玩关卡。</sub><br>
<sub><a href="games/16/">离线归档</a> · <a href="https://fable52.games/play/hanford-reach">在线试玩</a> · <a href="https://settlement-bluff-fable52.vercel.app/">作者演示站</a> · <a href="https://github.com/chzbloom123/settlement-bluff-fable5.2">源码</a></sub><br>
<sub>感谢作者 @chzbloom123 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/boring-game-sf-bay-transit"><img src="screenshots/17.jpg" width="100%" alt="Boring Game"></a><br>
<b><a href="https://fable52.games/play/boring-game-sf-bay-transit">Boring Game</a></b><br>
<sub>类别：建造 · 技术：three.js + Vite · 语言：TypeScript · 体量：1.4 MB · 游玩量：74</sub><br>
<sub>基于真实地图数据的体素旧金山湾区：规划线路、挑选盾构机，再一层层打通审批流程。</sub><br>
<sub><a href="games/17/">离线归档</a> · <a href="https://fable52.games/play/boring-game-sf-bay-transit">在线试玩</a> · <a href="https://jakozaur.github.io/sf_bay_area_transit_fable_5_2_game/">作者演示站</a> · <a href="https://github.com/jakozaur/sf_bay_area_transit_fable_5_2_game">源码</a></sub><br>
<sub>感谢作者 @jakozaur 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/little-lieve"><img src="screenshots/381.jpg" width="100%" alt="LITTLE LIEVE — リーヴェの街角"></a><br>
<b><a href="https://fable52.games/play/little-lieve">LITTLE LIEVE — リーヴェの街角</a></b><br>
<sub>类别：建造 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>先在临海领地选第一处营地，再修路、采集材料、迎接旅人在镇上落脚；2D 城镇建造。</sub><br>
<sub><a href="https://fable52.games/play/little-lieve">在线试玩</a> · <a href="https://shioa2006-game.github.io/ONE_PROMPT_WORLDS/beyond5/index.html">作者演示站</a> · <a href="https://github.com/shioa2006-game/ONE_PROMPT_WORLDS">源码</a></sub><br>
<sub>感谢作者 @shioa2006-game 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/realmforge-i-town"><img src="screenshots/385.jpg" width="100%" alt="REALMFORGE I — TOWN"></a><br>
<b><a href="https://fable52.games/play/realmforge-i-town">REALMFORGE I — TOWN</a></b><br>
<sub>类别：建造 · 技术：Canvas 2D · 语言：JavaScript</sub><br>
<sub>让伐木者、渔夫与民居在林边水畔扎营，长成一圈带城墙的微缩王城；2D 等距城镇建造。</sub><br>
<sub><a href="https://fable52.games/play/realmforge-i-town">在线试玩</a> · <a href="https://shioa2006-game.github.io/ONE_PROMPT_WORLDS/game23/index.html">作者演示站</a> · <a href="https://github.com/shioa2006-game/ONE_PROMPT_WORLDS">源码</a></sub><br>
<sub>感谢作者 @shioa2006-game 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/vaquitas-de-bloque"><img src="screenshots/417.jpg" width="100%" alt="Vaquitas de Bloque"></a><br>
<b><a href="https://fable52.games/play/vaquitas-de-bloque">Vaquitas de Bloque</a></b><br>
<sub>类别：建造 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>探索方块世界，按图案填满三个全息投影让奶牛活过来，并在夜间抵御偷牛贼保护牛群；方块建造加防守。</sub><br>
<sub><a href="https://fable52.games/play/vaquitas-de-bloque">在线试玩</a> · <a href="https://vaquitas-de-bloque.vercel.app">作者演示站</a> · <a href="https://github.com/ivolivares/vaquitas-de-bloque">源码</a></sub><br>
<sub>感谢作者 @ivolivares 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/g-force"><img src="screenshots/518.jpg" width="100%" alt="G-FORCE · Alpine Valley"></a><br>
<b><a href="https://fable52.games/play/g-force">G-FORCE · Alpine Valley</a></b><br>
<sub>类别：建造 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>桌面级阿尔卑斯山谷模型上的过山车搭建与试乘游戏：点 + 再点 Ride，先在蓝色预览曲线指引下把蓝色端与绿色接口接起来，第一次俯冲会带到刚接好的轨道，滑过绿色接口即结束，随后可选 Next、Full lap 或 Leaderboard。共五关：First Link 引导接轨（13 秒、预算 4 万欧元、上限 8G）、Rock Hop 用滑杆抬升轨道（14 秒）、Split Ridge（15 秒）、The Narrows（18 秒、7G）、High Divide（30 秒、预算 3.4 万欧元、7G），时间含 3.85 秒上车，成绩按返回车站的完整一圈计算；从第三关起点按从蓝到绿添加控制点并先设 Next height，红色段表示会撞岩，Undo 撤销、Hint 每次给一个建议点，最后两关可点金色拱门自动吸附，出现对勾代表预览从中心 8 米内通过。物理以 120 Hz 固定步长运行、与帧率无关，原始山谷起点约 911 米、约 55.2 秒跑完，最高时速 121 km/h、峰值 5.28G、滞空约 3.17 秒；成绩与草稿存浏览器本地，可选本地服务器启用共享排行榜。three.js 及 Water 插件按 MIT 打包，三张环境贴图由图像生成，作者 thenic95 用 GPT-6.3 Astra 在 Codex 中制作，源码在 GitHub。</sub><br>
<sub><a href="https://fable52.games/play/g-force">在线试玩</a> · <a href="https://thenic95.github.io/g-force/">作者演示站</a> · <a href="https://github.com/thenic95/g-force">源码</a></sub><br>
<sub>感谢作者 @thenic95 的开源分享</sub>
</td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="io-snake"></a>
## io 贪吃蛇（4）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://br8t.com/ouro/"><img src="screenshots/45.jpg" width="100%" alt="Ouro"></a><br>
<b><a href="https://br8t.com/ouro/">Ouro</a></b><br>
<sub>类别：io 贪吃蛇 · 技术：WebAssembly + WebGPU · 语言：JavaScript · 体量：160 KB</sub><br>
<sub>开源 slither.io 风格贪吃蛇 io 游戏：吞食成长、围截对手，含五个难度等级的 AI bot 与小地图，支持鼠标/键盘/触屏。模拟逻辑编译为 WebAssembly，WebGPU 渲染（WebGL2 后备）；离线版单文件自包含，在线版可与他人和 bot 同场竞技。</sub><br>
<sub><a href="games/45/">离线归档</a> · <a href="https://br8t.com/ouro/">在线试玩</a> · <a href="https://github.com/CatanCats/Ouro">源码</a></sub><br>
<sub>感谢作者 @CatanCats 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/snake3d-paradise-islands"><img src="screenshots/203.jpg" width="100%" alt="Snake 3D · Paradise Islands"></a><br>
<b><a href="https://fable52.games/play/snake3d-paradise-islands">Snake 3D · Paradise Islands</a></b><br>
<sub>类别：io 贪吃蛇 · 技术：three.js · 语言：JavaScript · 游玩量：0</sub><br>
<sub>操控 3D 蛇穿越三张海岛地图，吞食果实不断变长，别咬到自己的尾巴，也别游出边界。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/snake3d-paradise-islands">在线试玩</a> · <a href="https://darkleon.github.io/snake3d-gpt-astra-6.3/">作者演示站</a> · <a href="https://github.com/darkleon/snake3d-gpt-astra-6.3">源码</a></sub><br>
<sub>感谢作者 @darkleon 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/tailbite"><img src="screenshots/343.jpg" width="100%" alt="Tailbite · 꼬리물기"></a><br>
<b><a href="https://fable52.games/play/tailbite">Tailbite · 꼬리물기</a></b><br>
<sub>类别：io 贪吃蛇 · 技术：原生 WebGL · 语言：JavaScript</sub><br>
<sub>化作一条虚影蛇，用身体圈住成群灵怪，咬住尾巴把圈内的灵怪一口吞下；韩式蛇类幸存者like。</sub><br>
<sub><a href="https://fable52.games/play/tailbite">在线试玩</a> · <a href="https://jonghyun-an.github.io/ai-game-duel-play/tailbite/">作者演示站</a> · <a href="https://github.com/jonghyun-an/ai-game-duel-play">源码</a></sub><br>
<sub>感谢作者 @jonghyun-an 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/desert-raider"><img src="screenshots/461.jpg" width="100%" alt="Desert Raider"></a><br>
<b><a href="https://fable52.games/play/desert-raider">Desert Raider</a></b><br>
<sub>类别：io 贪吃蛇 · 技术：three.js · 语言：JavaScript</sub><br>
<sub>骑巨型沙虫在沙漠竞技场里互相咬断身体的 io 类对战：三名骑手从 7 节身体开始，咬下对手侧腹一节，或吞食跳鼠、风鳐、甲虫等沙漠动物即可变长，先长到 14 节成为沙王；只剩 3 节时再被咬一口就出局。可潜水躲避攻击（憋气仅 10 秒，水下无法咬水面对手），每分钟收缩一圈的暴风雪环会把你弹回。支持转向、跳跃、潜水和切换第一人称视角，四名沙虫仅外观不同；WebGL2、繁体中文，源码在 GitHub（仅供个人非商用学习）。</sub><br>
<sub><a href="https://fable52.games/play/desert-raider">在线试玩</a> · <a href="https://ascentek.info/game/desert-raider/">作者演示站</a> · <a href="https://github.com/ascentek-info/desert-raider">源码</a></sub><br>
<sub>感谢作者 @ascentek-info 的开源分享</sub>
</td>
<td></td>
<td></td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

<a id="misc"></a>
## 未分类（33）

<table>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/duel-knights"><img src="screenshots/53.jpg" width="100%" alt="Duel Knights"></a><br>
<b><a href="https://fable52.games/play/duel-knights">Duel Knights</a></b><br>
<sub>技术：three.js · 语言：JavaScript · 游玩量：6</sub><br>
<sub>火把映照下的 3D 剑术对决：从七名骑士中挑选角色、对手与竞技场，靠格挡、佯攻与闪避先赢下三局。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/duel-knights">在线试玩</a> · <a href="https://bitofastickler.github.io/duel-knights/">作者演示站</a> · <a href="https://github.com/bitofastickler/duel-knights">源码</a></sub><br>
<sub>感谢作者 @bitofastickler 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/shutterpine"><img src="screenshots/54.jpg" width="100%" alt="SHUTTERPINE"></a><br>
<b><a href="https://fable52.games/play/shutterpine">SHUTTERPINE</a></b><br>
<sub>技术：three.js · 语言：JavaScript · 游玩量：5</sub><br>
<sub>夜林第一人称悬疑：循着一名失踪摄影师留下的踪迹前行，她的胶片相机是唯一能看见身后尾随之物的工具。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/shutterpine">在线试玩</a> · <a href="https://dquanbui.github.io/shutterpine/">作者演示站</a> · <a href="https://github.com/DQuanBui/shutterpine">源码</a></sub><br>
<sub>感谢作者 @DQuanBui 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/last-return"><img src="screenshots/55.jpg" width="100%" alt="Last Return"></a><br>
<b><a href="https://fable52.games/play/last-return">Last Return</a></b><br>
<sub>技术：原生 WebGL · 语言：JavaScript · 游玩量：3</sub><br>
<sub>第一人称恐怖：手持 LiDAR 扫描仪是唯一的探路方式，点云会停留在你扫过的位置；可底下有某种东西，始终不会被扫描到。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/last-return">在线试玩</a> · <a href="https://last-return.sknol.com/">作者演示站</a> · <a href="https://github.com/StefanKnol/Last-Return">源码</a></sub><br>
<sub>感谢作者 @StefanKnol 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/ripcore"><img src="screenshots/75.jpg" width="100%" alt="Ripcore"></a><br>
<b><a href="https://fable52.games/play/ripcore">Ripcore</a></b><br>
<sub>技术：three.js · 语言：JavaScript · 游玩量：9</sub><br>
<sub>钢碗陀螺对战：拉回瞄准、设定力度后松手甩出，两只陀螺在碗中相撞，先拿到四分者获胜。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/ripcore">在线试玩</a> · <a href="https://ripcore.netlify.app">作者演示站</a> · <a href="https://github.com/majidmanzarpour/threejs-game-skills">源码</a></sub><br>
<sub>感谢作者 @majidmanzarpour 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/rider"><img src="screenshots/76.jpg" width="100%" alt="骑手"></a><br>
<b><a href="https://fable52.games/play/rider">骑手</a></b><br>
<sub>技术：three.js · 语言：JavaScript · 游玩量：8</sub><br>
<sub>电动车送餐模拟：从清晨跑到深夜，穿过老城街巷，在天气、车流和倒计时之间把餐送到。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/rider">在线试玩</a> · <a href="https://zhgarylu.github.io/everyday-game/rider/">作者演示站</a> · <a href="https://github.com/zhgarylu/everyday-game">源码</a></sub><br>
<sub>感谢作者 @zhgarylu 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/starship-dogfight"><img src="screenshots/80.jpg" width="100%" alt="Starship Dogfight"></a><br>
<b><a href="https://fable52.games/play/starship-dogfight">Starship Dogfight</a></b><br>
<sub>技术：three.js · 语言：JavaScript · 游玩量：7</sub><br>
<sub>第三人称小行星带空战：应对无尽来袭波次，携带六枚导弹，每五波遭遇一艘无畏舰。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/starship-dogfight">在线试玩</a> · <a href="https://starshipdogfight.netlify.app">作者演示站</a> · <a href="https://github.com/majidmanzarpour/threejs-game-skills">源码</a></sub><br>
<sub>感谢作者 @majidmanzarpour 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/gabriels-sweet-town"><img src="screenshots/86.jpg" width="100%" alt="Gabriel's Sweet Town"></a><br>
<b><a href="https://fable52.games/play/gabriels-sweet-town">Gabriel's Sweet Town</a></b><br>
<sub>技术：原生 JS · 语言：JavaScript · 游玩量：6</sub><br>
<sub>面向儿童的温和角色扮演沙盒：17 个场景、240 多件可移动物品，安装为 PWA 后可离线游玩。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/gabriels-sweet-town">在线试玩</a> · <a href="https://chomachomachoma.github.io/candyland_pwa/">作者演示站</a> · <a href="https://github.com/chomachomachoma/candyland_pwa">源码</a></sub><br>
<sub>感谢作者 @chomachomachoma 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/earthfm"><img src="screenshots/92.jpg" width="100%" alt="EarthFM · Listening Game"></a><br>
<b><a href="https://fable52.games/play/earthfm">EarthFM · Listening Game</a></b><br>
<sub>技术：原生 JS · 语言：JavaScript · 游玩量：5</sub><br>
<sub>基于 NASA 地球数据的四轮听音测验：聆听一段数据声化后的音频，把神秘声音匹配到对应的数值。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/earthfm">在线试玩</a> · <a href="https://earthfm.vercel.app/play">作者演示站</a> · <a href="https://github.com/Aarosunn/SpaceApps">源码</a></sub><br>
<sub>感谢作者 @Aarosunn 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/jester"><img src="screenshots/93.jpg" width="100%" alt="Jester"></a><br>
<b><a href="https://fable52.games/play/jester">Jester</a></b><br>
<sub>技术：three.js · 语言：JavaScript · 游玩量：5</sub><br>
<sub>聚会派对游戏：把任意一段短视频变成关卡，每位玩家偷偷模仿片中一个人，视频回放时带着所有人的剪纸人一起出镜。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/jester">在线试玩</a> · <a href="https://jester-pi.vercel.app">作者演示站</a> · <a href="https://github.com/aaron-sulbaran/jester">源码</a></sub><br>
<sub>感谢作者 @aaron-sulbaran 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/ganzi-wanxia-hangkongxin"><img src="screenshots/94.jpg" width="100%" alt="柑仔的晚霞航空信"></a><br>
<b><a href="https://fable52.games/play/ganzi-wanxia-hangkongxin">柑仔的晚霞航空信</a></b><br>
<sub>技术：Canvas 2D · 语言：JavaScript · 游玩量：8</sub><br>
<sub>一只小猫驾纸飞机掠过晚霞中的海港小镇：收集黄昏邮票、投递信件，躲开雷雨云；无尽模式，三条命，一局定胜负。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/ganzi-wanxia-hangkongxin">在线试玩</a> · <a href="https://jambocoder159.github.io/ai-game-duel/versions/fable/index.html">作者演示站</a> · <a href="https://github.com/jambocoder159/ai-game-duel">源码</a></sub><br>
<sub>感谢作者 @jambocoder159 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/last-light-rooftop-run"><img src="screenshots/96.jpg" width="100%" alt="LAST LIGHT — Rooftop Run"></a><br>
<b><a href="https://fable52.games/play/last-light-rooftop-run">LAST LIGHT — Rooftop Run</a></b><br>
<sub>技术：three.js · 语言：JavaScript · 游玩量：12</sub><br>
<sub>第一人称跑酷计时赛：黄金时刻的城市里，从起点屋顶一路跑到塔顶信标，共十个检查点，并保留最佳成绩的影子对手。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/last-light-rooftop-run">在线试玩</a> · <a href="https://clockendbader.github.io/model-arena/fable-5.2/parkour/">作者演示站</a> · <a href="https://github.com/clockendbader/model-arena">源码</a></sub><br>
<sub>感谢作者 @clockendbader 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/the-tallow-deep"><img src="screenshots/99.jpg" width="100%" alt="The Tallow Deep"></a><br>
<b><a href="https://fable52.games/play/the-tallow-deep">The Tallow Deep</a></b><br>
<sub>技术：原生 WebGL · 语言：JavaScript · 游玩量：1</sub><br>
<sub>单文件第一人称恐怖 Roguelike：提灯下探十层，节制用油与理智，甩开一头吞食光线的猎手。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/the-tallow-deep">在线试玩</a> · <a href="https://chojondocho.github.io/single-html-game-bench/claudecode-opus-5-5-max.html">作者演示站</a> · <a href="https://github.com/chojondocho/single-h">源码</a></sub><br>
<sub>感谢作者 @chojondocho 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/dusk-runner"><img src="screenshots/103.jpg" width="100%" alt="Dusk Runner — Rooftop Time Trial"></a><br>
<b><a href="https://fable52.games/play/dusk-runner">Dusk Runner — Rooftop Time Trial</a></b><br>
<sub>技术：three.js · 语言：JavaScript · 游玩量：5</sub><br>
<sub>第一人称屋顶计时跑酷：八个片区、24 座屋顶，翻越、墙跑、攀爬与滑索，再与自己最佳成绩的影子竞速。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/dusk-runner">在线试玩</a> · <a href="https://clockendbader.github.io/model-arena/astra-6.2/parkour/">作者演示站</a> · <a href="https://github.com/clockendbader/model-arena">源码</a></sub><br>
<sub>感谢作者 @clockendbader 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/saltwake"><img src="screenshots/104.jpg" width="100%" alt="Saltwake — The Drowned Abbey"></a><br>
<b><a href="https://fable52.games/play/saltwake">Saltwake — The Drowned Abbey</a></b><br>
<sub>技术：three.js · 语言：JavaScript · 游玩量：2</sub><br>
<sub>单文件第一人称航海恐怖 Roguelike：下探被水淹没的修道院，敲响三口钟，回应失踪妹妹的呼唤。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/saltwake">在线试玩</a> · <a href="https://chojondocho.github.io/single-html-game-bench/codex-gpt-6-2-astra-max.html">作者演示站</a> · <a href="https://github.com/chojondocho/single-html-game-bench">源码</a></sub><br>
<sub>感谢作者 @chojondocho 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/lantern-drift-astra"><img src="screenshots/105.jpg" width="100%" alt="Lantern Drift · 天燈漂流"></a><br>
<b><a href="https://fable52.games/play/lantern-drift-astra">Lantern Drift · 天燈漂流</a></b><br>
<sub>技术：Canvas 2D · 语言：JavaScript · 游玩量：2</sub><br>
<sub>引导一盏天灯升上台湾平溪：接住炭火续燃、收集心愿，躲开雨幕、电线、燕子与瓦片屋檐。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/lantern-drift-astra">在线试玩</a> · <a href="https://jambocoder159.github.io/ai-game-duel/versions/r2-astra/index.html">作者演示站</a> · <a href="https://github.com/jambocoder159/ai-game-duel">源码</a></sub><br>
<sub>感谢作者 @jambocoder159 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/spillway-run"><img src="screenshots/107.jpg" width="100%" alt="Spillway Run"></a><br>
<b><a href="https://fable52.games/play/spillway-run">Spillway Run</a></b><br>
<sub>技术：原生 JS · 语言：JavaScript · 游玩量：1</sub><br>
<sub><a href="https://fable52.games/play/spillway-run">在线试玩</a></sub><br>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/lantern-drift-fable"><img src="screenshots/108.jpg" width="100%" alt="Lantern Drift · 天燈漂流 (Claude Fable 5.2)"></a><br>
<b><a href="https://fable52.games/play/lantern-drift-fable">Lantern Drift · 天燈漂流 (Claude Fable 5.2)</a></b><br>
<sub>技术：原生 JS · 语言：JavaScript · 游玩量：1</sub><br>
<sub>天灯对决的 Fable 5.2 一方：操控剪纸天灯穿过屋檐、电线、飞鸟与雨云，让火苗一直燃着。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/lantern-drift-fable">在线试玩</a> · <a href="https://jambocoder159.github.io/ai-game-duel/versions/r2-fable/index.html">作者演示站</a> · <a href="https://github.com/jambocoder159/ai-game-duel">源码</a></sub><br>
<sub>感谢作者 @jambocoder159 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/blackburn-type-d"><img src="screenshots/109.jpg" width="100%" alt="Blackburn Type D"></a><br>
<b><a href="https://fable52.games/play/blackburn-type-d">Blackburn Type D</a></b><br>
<sub>技术：three.js · 语言：JavaScript · 游玩量：1</sub><br>
<sub>驾驶 1912 年 Blackburn 单翼机飞过虚构小镇的四个光环；每穿过一环，翻开一页现存机型档案与历史照片。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/blackburn-type-d">在线试玩</a> · <a href="https://blackburn-flight.pages.dev/">作者演示站</a> · <a href="https://github.com/Dun4ev/blackburn-flight">源码</a></sub><br>
<sub>感谢作者 @Dun4ev 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/santa-express"><img src="screenshots/110.jpg" width="100%" alt="Santa Express: Chimney Panic!"></a><br>
<b><a href="https://fable52.games/play/santa-express">Santa Express: Chimney Panic!</a></b><br>
<sub>技术：three.js · 语言：JavaScript · 游玩量：1</sub><br>
<sub>60 秒驾圣诞老人雪橇飞过北欧村庄，把礼物投进发光烟囱；连续投递连击加成，最高 ×5。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/santa-express">在线试玩</a> · <a href="https://thestringtheories.github.io/Santa-Game/">作者演示站</a> · <a href="https://github.com/thestringtheories/Santa-Game">源码</a></sub><br>
<sub>感谢作者 @thestringtheories 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/xiyang-youhang-astra"><img src="screenshots/111.jpg" width="100%" alt="夕陽郵航 (Sunset Airmail)"></a><br>
<b><a href="https://fable52.games/play/xiyang-youhang-astra">夕陽郵航 (Sunset Airmail)</a></b><br>
<sub>技术：Canvas 2D · 语言：JavaScript · 游玩量：1</sub><br>
<sub>双模型对决的 Astra 一方：操控小猫纸飞机飞行 60 秒，收集邮票、躲开雷雨云，抵达灯塔。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/xiyang-youhang-astra">在线试玩</a> · <a href="https://jambocoder159.github.io/ai-game-duel/versions/astra/index.html">作者演示站</a> · <a href="https://github.com/jambocoder159/ai-game-duel">源码</a></sub><br>
<sub>感谢作者 @jambocoder159 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/chongqing"><img src="screenshots/113.jpg" width="100%" alt="重庆（试玩版）· CHONGQING"></a><br>
<b><a href="https://fable52.games/play/chongqing">重庆（试玩版）· CHONGQING</a></b><br>
<sub>技术：three.js · 语言：JavaScript · 游玩量：21</sub><br>
<sub>浏览器里逛重庆：李子坝穿楼而过的轻轨、嘉陵江畔亮起的洪崖洞，以及两点之间的一段计时穿行。作者托管演示站、未公开源码，仅作在线条目。</sub><br>
<sub><a href="https://fable52.games/play/chongqing">在线试玩</a> · <a href="https://lab.ytdeepsea.com/games/chongqing/">作者演示站</a></sub><br>
<sub>感谢作者 Gary 曹淦 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/highline"><img src="screenshots/115.jpg" width="100%" alt="HIGHLINE — A Rooftop Run at Golden Hour"></a><br>
<b><a href="https://fable52.games/play/highline">HIGHLINE — A Rooftop Run at Golden Hour</a></b><br>
<sub>技术：three.js · 语言：JavaScript · 游玩量：6</sub><br>
<sub>Opus 5.5 第一人称屋顶跑酷：约 20 座屋顶、10 个检查点，墙跑、滑索与两条捷径，附最佳成绩影子对手。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/highline">在线试玩</a> · <a href="https://clockendbader.github.io/model-arena/opus-5.5/parkour/">作者演示站</a> · <a href="https://github.com/clockendbader/model-arena">源码</a></sub><br>
<sub>感谢作者 @clockendbader 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/crash-quota"><img src="screenshots/116.jpg" width="100%" alt="Crash Quota"></a><br>
<b><a href="https://fable52.games/play/crash-quota">Crash Quota</a></b><br>
<sub>技术：原生 WebGL · 语言：JavaScript · 游玩量：5</sub><br>
<sub>试车场 60 秒撞车德比：撞扁 40 个假人、撞毁五辆失控原型车，或在工时结束前跑完三圈。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/crash-quota">在线试玩</a> · <a href="https://smashi.app/arcade/crash-quota-fable/">作者演示站</a> · <a href="https://github.com/Mythfinity/crash-quota-fable">源码</a></sub><br>
<sub>感谢作者 @Mythfinity 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/jet-arm"><img src="screenshots/129.jpg" width="100%" alt="Jet Arm"></a><br>
<b><a href="https://fable52.games/play/jet-arm">Jet Arm</a></b><br>
<sub>技术：原生 JS · 语言：JavaScript · 游玩量：1</sub><br>
<sub>战机低空飞行射击：驾驶战斗机掠过湖泊与雪顶，翻滚机动、点燃加力，朝水面射出一枚导弹。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/jet-arm">在线试玩</a> · <a href="https://last-light-arcade.2020124002.workers.dev/jet-arm/">作者演示站</a> · <a href="https://github.com/LeeHongji/last-light-arcade">源码</a></sub><br>
<sub>感谢作者 @LeeHongji 的开源分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/dusk-depths"><img src="screenshots/132.jpg" width="100%" alt="Dusk Depths"></a><br>
<b><a href="https://fable52.games/play/dusk-depths">Dusk Depths</a></b><br>
<sub>技术：原生 JS · 语言：JavaScript · 游玩量：14</sub><br>
<sub>潜艇猎杀：指挥潜艇尾随迂回的航母编队，藏入温跃层之下，等待射击解算后驾鱼雷突进。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/dusk-depths">在线试玩</a> · <a href="https://last-light-arcade.2020124002.workers.dev/dusk-depths/">作者演示站</a> · <a href="https://github.com/LeeHongji/last-light-arcade">源码</a></sub><br>
<sub>感谢作者 @LeeHongji 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/dusk-rotor"><img src="screenshots/134.jpg" width="100%" alt="Dusk Rotor"></a><br>
<b><a href="https://fable52.games/play/dusk-rotor">Dusk Rotor</a></b><br>
<sub>技术：原生 JS · 语言：JavaScript · 游玩量：20</sub><br>
<sub>黄昏港城炮艇：驾驶武装炮艇在点亮的塔楼间悬停，扎进街道峡谷，沿长街发射火箭。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/dusk-rotor">在线试玩</a> · <a href="https://last-light-arcade.2020124002.workers.dev/dusk-rotor/">作者演示站</a> · <a href="https://github.com/LeeHongji/last-light-arcade">源码</a></sub><br>
<sub>感谢作者 @LeeHongji 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/game-twpolz"><img src="screenshots/137.jpg" width="100%" alt="我們的小小星球"></a><br>
<b><a href="https://fable52.games/play/game-twpolz">我們的小小星球</a></b><br>
<sub>技术：原生 JS · 语言：JavaScript · 游玩量：22</sub><br>
<sub>与朋友搬上一颗小星球：种一片田、钓池塘里的鱼、布置小屋，再去逛夜市。作者站点在线游玩。</sub><br>
<sub><a href="https://fable52.games/play/game-twpolz">在线试玩</a> · <a href="https://our-planet.org">作者演示站</a></sub><br>
<sub>感谢作者 Chuck Weikai 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/black-tide-planet"><img src="screenshots/151.jpg" width="100%" alt="Black Tide Planet"></a><br>
<b><a href="https://fable52.games/play/black-tide-planet">Black Tide Planet</a></b><br>
<sub>技术：Canvas 2D · 语言：JavaScript · 游玩量：3</sub><br>
<sub>守住一颗被黑潮逐块吞噬的小星球：喷丝减缓侵蚀，找齐五块飞船零件后起飞逃离。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/black-tide-planet">在线试玩</a> · <a href="https://jjguai166.github.io/black-tide-planet/game/">作者演示站</a> · <a href="https://github.com/jjguai166/black-tide-planet">源码</a></sub><br>
<sub>感谢作者 @jjguai166 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/token-funk"><img src="screenshots/156.jpg" width="100%" alt="Token Funk"></a><br>
<b><a href="https://fable52.games/play/token-funk">Token Funk</a></b><br>
<sub>技术：原生 JS · 语言：JavaScript · 游玩量：3</sub><br>
<sub>跟着落到轨道上的歌词拍响四块打击垫，机器人合唱团为你唱出你的词：五段曲目，112 到 132 BPM，另有自由即兴。浏览器免费即玩，无需下载。源码已开源。</sub><br>
<sub><a href="https://fable52.games/play/token-funk">在线试玩</a> · <a href="https://jakozaur.github.io/advent-of-slop-10-musical-instrument/">作者演示站</a> · <a href="https://github.com/jakozaur/advent-of-slop-10-musical-instrument">源码</a></sub><br>
<sub>感谢作者 @jakozaur 的开源分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/glow-chime-kwrhlk"><img src="screenshots/192.jpg" width="100%" alt="Glow Chime"></a><br>
<b><a href="https://fable52.games/play/glow-chime-kwrhlk">Glow Chime</a></b><br>
<sub>技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>在萤火虫掠过金弧的瞬间点按，让三音风铃持续爬升二十秒。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/glow-chime-kwrhlk">在线试玩</a> · <a href="https://chirpdeck.pages.dev/glow/?ref=aiarcade">作者演示站</a></sub><br>
<sub>感谢作者 Chirpdeck 的分享</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://fable52.games/play/quiz-rush-party-7dxzxs"><img src="screenshots/198.jpg" width="100%" alt="Quiz Rush Party · 全场接招"></a><br>
<b><a href="https://fable52.games/play/quiz-rush-party-7dxzxs">Quiz Rush Party · 全场接招</a></b><br>
<sub>技术：原生 JS · 语言：JavaScript · 游玩量：0</sub><br>
<sub>一屏分两队，竞速完成 12 个限时题目：三线索猜谜、倒念句子、快速心算与无声表演。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/quiz-rush-party-7dxzxs">在线试玩</a> · <a href="https://games.betterthanhtml.com/401-quiz-rush-party-12-team-icebreakers.html">作者演示站</a></sub><br>
<sub>感谢作者 全场接招 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/daily-geo-quiz-slw5uw"><img src="screenshots/238.jpg" width="100%" alt="Daily Geo Quiz"></a><br>
<b><a href="https://fable52.games/play/daily-geo-quiz-slw5uw">Daily Geo Quiz</a></b><br>
<sub>技术：原生 JS · 语言：JavaScript · 游玩量：2</sub><br>
<sub>每日凭轮廓从四国中猜出国家，另含 147 国练习模式。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/daily-geo-quiz-slw5uw">在线试玩</a> · <a href="https://nookbits.com/games/geo-quiz">作者演示站</a></sub><br>
<sub>感谢作者 Nookbits 的分享</sub>
</td>
<td width="33%" valign="top">
<a href="https://fable52.games/play/mindwink-z5baih"><img src="screenshots/239.jpg" width="100%" alt="MindWink"></a><br>
<b><a href="https://fable52.games/play/mindwink-z5baih">MindWink</a></b><br>
<sub>技术：原生 JS · 语言：JavaScript · 游玩量：1</sub><br>
<sub>每日一道 trivia 挑战，每题四选一、三次答错即出局，配生命线续命；外部演示站当前被 Cloudflare 封锁，可经平台页试玩。浏览器免费即玩，无需下载。</sub><br>
<sub><a href="https://fable52.games/play/mindwink-z5baih">在线试玩</a></sub><br>
<sub>感谢作者 MindWink 的分享</sub>
</td>
</tr>
</table>

<div align="right"><a href="#toc">↑ 回到目录</a></div>

## 离线运行说明

- `games/<编号>/` 为对应游戏的离线归档目录，入口为 `index.html`。

### 推荐方式：本地静态服务器（全部作品通用）

- 双击 `index.html` 以 `file://` 打开时，部分作品会被浏览器安全策略拦截。建议统一在仓库根目录起一个静态服务器：

  ```bash
  cd D:\html
  python -m http.server 8123
  # 浏览器打开 http://localhost:8123/games/<编号>/
  ```

- 或进入单个作品目录再起服务：

  ```bash
  cd games/17
  python -m http.server 8000
  # 浏览器打开 http://localhost:8000
  ```

### 为什么双击打不开（`file://` 限制）

- 以 `file://` 打开时，页面来源（origin）为 `null`，浏览器会拦截两类操作：
  1. **ES Module 脚本**（`<script type="module">`）：本地模块文件被 CORS 策略阻止加载；
  2. **运行时 `fetch` 本地文件**：`data/*.bin`、`assets/*.json`、模型/贴图/音频等本地资源同样被跨域拦截。
- 被拦截时控制台通常报 `origin 'null' ... blocked by CORS policy`，页面只剩空白画布；走 `http://localhost` 属同源请求，限制不再生效。

### 哪些必须用服务器、哪些可双击

- **必须通过本地服务器打开**：使用 ES Module，或运行时加载本地数据/模型的作品，如 02、10、16、17、19、23、26、29；双击会被浏览器拦截。
- **一般可直接双击**：纯内联单文件、经典 `<script>`、运行时不拉取本地资源的作品（如 00、06、07、20、22、25、28、45）；若个别浏览器仍拦截，改用服务器即可。

### 其他离线限制

- 多人联机（Node/WebSocket）、需摄像头或在线 AI 识别的作品无法完全离线，README 中已单独标注。
- 部分素材在作者源站已失效（404），归档时一并记录，不影响页面与主体结构留存。

## 归档与来源说明

- 游戏名称、源码仓库、平台页、演示站、技术栈与分类等原始字段见 [`games.csv`](games.csv)。
- 离线归档自作者公开演示站镜像；封面图来自各作品的公开缩略图。版权与著作权归各原作者所有，本仓库仅作学习与收藏用途。
- 仅提供源码、暂无公开演示的条目（01 / 04 / 05 / 11 / 24），README 中仅保留源码链接。
- 08 为 Node + WebSocket 多人联机服务，12–15 的游戏本体由平台流式提供、无独立公开演示站，均未做本地静态归档，仅保留封面图与在线 / 源码链接。
- 39（Open Skies）运行时在线拉取地形瓦片、实时天气与 OSM 建筑数据，无法完整离线；40、42 为在线多人联机，需后端服务器，均仅作在线条目归档。
