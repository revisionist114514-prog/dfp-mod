# 社民党模拟器：架空历史 · 德国进步民主党（DFP）

《Social Democracy: An Alternate History》中文版的融合 mod。原版由 **Autumn Chen** 用
[dendrynexus](https://github.com/aucchen/dendry) 引擎写成，中文版来自 [kapp.pp.ua](https://kapp.pp.ua)。
本仓库在原版中文版的**编译产物**之上叠加了一个虚构政党「德国进步民主党（Deutsche Fortschrittliche
Partei, DFP）」，并围绕它重做了一整套议会与组阁玩法。

直接打开 Pages 地址即可游玩，无需下载、无需安装。

## 加了什么

- **DFP 作为可玩政党**：建党、党纲定位、党代会、党内派系（含中间派马克思主义者的不满值）
- **选举**：七个州 + 普鲁士 + 中央议会，独立的席位与得票模型
- **组阁**：三档联盟方案（多数 / 少数 /  Tolerance），联盟内部不满与 `coalition_dissent` 机制
- **议会斗争**：不信任案、宪法改革计票、总统权力削减案
- **司法线**：司法清洗、司法武器化（政务手牌）
- **军事与总统**：装甲巡洋舰案、兴登堡免职反制

共 3376 个场景，0 语法错误、0 断链。

## 技术说明

原版中文版只发布了编译后的 `core.js`（`window.game = { compiled: '<9MB JSON>' }` + 引擎 bundle），
没有 `.dry` 源码。所以这个 mod 不是 fork 源码，而是：

1. 解析 `core.js` 里的 `compiled` JSON；
2. 依次执行一串补丁脚本（新增场景、改写场景、改政党/选举/内阁的字段）；
3. 重新序列化回 `core.js`，原版镜像一行不动。

也就是说，本仓库里的 `core.js` 是「原版 + 补丁」的成品，`game.css` 里额外加了 DFP 的党派配色。
其余图片、音乐、引擎库文件与原版一致。

## 版权与致谢

- 原作：**Autumn Chen** — *Social Democracy: An Alternate History*（MIT）
- 引擎：[aucchen/dendry](https://github.com/aucchen/dendry)（MIT）
- 中文版：kapp.pp.ua 的第三方汉化
- 本 mod：非官方衍生作品，仅供学习与交流，不含任何商业用途。图片与音乐版权归原各自作者所有
  （见原作 `credits_images.txt` / `credits_music.txt`）。
