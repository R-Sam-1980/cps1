# Wii 端 CPS-1 街机游戏 ROM 文件整理


## Arcade (FB Alpha 2012 CPS-1) 核心支持的游戏列表

1G1R 是 one Game one ROM 的缩写，意思是一个游戏只选取一个最佳版本的 ROM 文件。

下面表格里的 ROM 文件，是按照 1G1R 的策略筛选整理的：

序号 | ROM 文件 | CRC32 | 英文名 | 中文名
--- | --- | --- | --- | ---
1 | 1941.zip | 64E58DC3 | 1941 - Counter Attack | 1941 反击战
2 | 3wonders.zip | C1A3CC0C | Three Wonders | 奇迹三世界
3 | captcomm.zip | 903715AE | Captain Commando | 名将
4 | cworld2j.zip | 319BF022 | Adventure Quiz - Capcom World 2 | 冒险问答 卡普空世界2
5 | dino.zip | 5214C514 | Cadillacs and Dinosaurs | 恐龙快打
6 | dynwar.zip | 13133F73 | Dynasty Wars | 吞食天地 王朝战争
7 | ffight.zip | E5524363 | Final Fight | 快打旋风
8 | ghouls.zip | B5E40BEF | Ghouls'n Ghosts | 大魔界村
9 | knights.zip | 29BC394F | Knights of the Round | 圆桌骑士
10 | kod.zip | 4F51657C | The King of Dragons | 龙王战士
11 | mbombrd.zip | 7E214FC4 | Muscle Bomber Duo - Ultimate Team Battle | 摔角霸王 最终之战
12 | megaman.zip | 779C1CE7 | Mega Man - The Power Battle | 洛克人 力量之战(CPS-1版)
13 | mercs.zip | DD86F423 | Mercs | 战场之狼2
14 | msword.zip | CF246210 | Magic Sword - Heroic Fantasy | 魔法剑 英雄的幻想
15 | mtwins.zip | 37C648BE | Mega Twins | 双麒儿
16 | nemo.zip | 2DE12145 | Nemo | 梦幻冒险
17 | pang3.zip | 48BFD83A | Pang! 3 | 魔鬼气泡3
18 | pnickj.zip | 3A8E9DCB | Pnickies | 魔法方块
19 | punisher.zip | 2E7981B0 | The Punisher | 惩罚者
20 | qad.zip | BC181DDF | Quiz & Dragons | 龙之迷题
21 | qtono2j.zip | 847A5C2B | Quiz Tonosama no Yabou 2 - Zenkoku-ban | 问答 信长之野望2
22 | sf2.zip | B62D0BC7 | Street Fighter II - The World Warrior | 街头霸王2 天下斗士
23 | sf2ce.zip | 60FF7935 | Street Fighter II' - Champion Edition | 街头霸王2 四大天王
24 | sf2hf.zip | A86F0C6C | Street Fighter II' - Hyper Fighting | 街头霸王2 战斗宣言
25 | sfzch.zip | F9A2076F | Street Fighter Zero | 少年街霸(CPS-1版)
26 | slammast.zip | 26EB81A2 | Saturday Night Slam Masters | 摔角霸王
27 | strider.zip | 329FB3E2 | Strider | 出击飞龙
28 | unsquad.zip | 01ADC184 | U.N. Squadron | 战区88
29 | varth.zip | B732BB4D | Varth - Operation Thunderstorm | 威虎战机 雷暴行动
30 | willow.zip | 933DD83A | Willow | 威洛之旅
31 | wof.zip | DC01687D | Warriors of Fate | 吞食天地 赤壁之战

Wii 端最新版的 RetroArch 存在较明显的兼容性和稳定性问题，测试表明，最新 1.22.2 版本的核心文件 fbalpha2012_cps1_libretro_wii.dol 在访问 USB 设备的时候经常出错，频繁读写存档会造成程序崩溃甚至死机。因此大部分情况下，更推荐使用 **SS‑Hexaeco** 里的核心文件 Arcade CPS1.dol 来加载以上的 ROM 文件。

> **SS‑Hexaeco**（又称 RA‑Hexaeco），其中 SS = SuperrSonic，是这个改版作者的网名，Hexaeco 是项目名。它是专门给破解 Wii 主机定制的 RetroArch 民间改版，是 Wii 复古模拟器圈很有名的整合包。


## Arcade (FB Alpha 2012 CPS-1) 核心不支持的游戏列表

序号 | ROM 文件 | 英文名 | 中文名 | 问题描述
--- | --- | --- | --- | ---
1 | cawing.zip | Carrier Air Wing | 雌虎战机 | 第1关从云层下降到海面不久，后方出<br>现的敌机会呈现黑色，游戏随后卡死
2 | forgottn.zip | Forgotten Worlds | 失落的世界 | 部分按键无效
