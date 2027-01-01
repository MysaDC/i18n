# 游戏简中汉化

这里是收录个人游玩时自用的的简体中文译稿和直装补丁仓库。全部项目均**有使用AI辅助**汉化，**不提供游戏本体**，请自备对应版本的原作。译稿含成人内容和剧情剧透。

| 游戏 | 适用版本 | 汉化内容 |
| --- | --- | --- |
| [触手少女狩猎 ～废校狂欢～](https://github.com/MysaDC/i18n-cthuhunt) | CthuHunt · Windows 1.0.0 | 标题、剧情、结局、强化与回想、动态计数栏、五页键鼠及手柄图解 |
| [莱蒂西娅的堕落](https://github.com/MysaDC/i18n-corruption-of-laetitia) | Corruption of Laetitia · RPG Maker VX Ace | 剧情、任务、战棋、菜单、物品、书籍与图鉴，含英文旧存档适配 |
| [Corruption of Champions · Xianxia Streamline (WIP)](https://github.com/MysaDC/i18n-cocx-streamline) | Streamline v3 | 纯汉化与附加修改版共用 50,968 条系统译文和 129,355 条游玩场景译文，涵盖装备、战报、种族评分及营地等动态文本。部分支线保留英文。[汉化进度](https://github.com/MysaDC/i18n-cocx-streamline#汉化进度) |
| [乖乖女学坏记](https://github.com/MysaDC/i18n-good-girl-gone-bad) | Good Girl Gone Bad · Windows 1.2 | 主篇、分支、结局、贾丝敏 DLC、菜单、选项与图中文字 |

本项目由个人维护，不接收 PR。发现错字或漏译，请在对应游戏的仓库提 Issue。

## 获取译稿

只需一款时，点击表中的游戏名，按子仓库的 README 操作。要一次取得全部项目及当前配套版本：

```sh
git clone --recurse-submodules https://github.com/MysaDC/i18n.git
```

已有父仓库时，在根目录运行：

```sh
git pull --ff-only
git submodule update --init --recursive
```

父仓库用 Git 子模块固定四个版本。GitHub 的 **Download ZIP** 不会包含子模块内容，请到对应子仓库下载。安装补丁前请退出游戏并备份存档。

## 许可

汉化译稿、工具和文档采用 [MITNC-1.0](LICENSE)。原作、字体和第三方组件保留各自的许可。

[fuck you anthropic](CLAUDE-MITNC.md)
