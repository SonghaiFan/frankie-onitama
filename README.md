<h1 align="center"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/brand/icon-dark.svg"><img src=".github/brand/icon-light.svg" width="56" height="56" alt=""></picture><br>Frankie Onitama</h1>

<p align="center"><b>A five-by-five board, a handful of movement cards, and one move to think through.</b></p>

<p align="center">一块五乘五的棋盘，几张移动卡，以及值得想清楚的下一步。</p>

<p align="center"><a href="https://onitama.songhai.site">Open app / 打开应用</a> · <a href="ARCHITECTURE.md">Architecture / 规则架构</a> · <a href="https://github.com/SonghaiFan/frankie-onitama/issues">Issues</a></p>

<p align="center"><img src="docs/readme/assets/demo.gif" width="760" alt="Frankie Onitama — live board movement and card exchange demo"></p>

## The five-card game / 五张牌的对局

Shimpei Sato’s minimalist martial-arts board game gives each player one master, four students, and two movement cards on a `5 × 5` board, with a fifth card waiting between them:

极简武道棋盘对弈——双方各执一名主将、四名学徒与两张移动卡，中间留一张等待卡：

- **Card exchange / 招式易手**：Select a piece and one of your two cards to highlight legal destinations; after every turn, your used card swaps with the waiting card so your opponent inherits it next. / 任选棋子与手牌查看可走落点，用过的牌会与等待卡互换，对手下一回合便可能接过它。
- **Two paths to victory / 两种胜法**：Capture the opposing master (**Way of the Stone**) or march your master onto their starting temple (**Way of the Stream**). / 吃掉对方主将（石之道），或让己方主将踏入对方起始神殿（水之道）。
- **Six packs & variants / 六个卡包与变体**：Mix classic and expansion packs before each deal, including **Wind Spirit** (a neutral spirit that can swap with any student) and **Mimicry** (separate movement patterns for masters and students on the same card). Play pass-and-play or against the built-in local search AI. / 开局前自由组合 6 个经典与扩展卡包，支持**风灵**与**摹形**双招变体，可同屏双人或挑战多档本地搜索 AI。

### Screenshots / 界面截图

<table>
  <tr>
    <td width="50%"><img src="docs/readme/assets/move-current.png" alt="5x5 Onitama board with selected piece, highlighted legal move, and five dealt cards"><br>Board & moves / 对局棋盘与高亮落点</td>
    <td width="50%"><img src="docs/readme/assets/packs-current.png" alt="Card pack selector including Way of the Wind and Way of the Mimicry"><br>Card packs / 六大卡包与扩展模式</td>
  </tr>
</table>

[Publisher’s rules / 出版方规则](https://www.arcanewonders.com/product/onitama/) · [Game state and search / 局面与搜索](ARCHITECTURE.md)

## Quick Start / 本地运行

Requires Node.js 20+ and npm. No environment variables or external API keys are required—card packs and local search AI are bundled with the app.

需要 Node.js 20+ 与 npm。无需环境变量或外部 API 密钥，所有卡包数据与本地搜索 AI 均随应用内置。

```sh
git clone https://github.com/SonghaiFan/frankie-onitama.git
cd frankie-onitama
npm ci
npm run dev
```

## Architecture & Structure / 技术栈与目录结构

Built with **Next.js 15** (App Router + Turbopack), **React 19**, **TypeScript**, **Tailwind CSS 4**, **Zustand**, **Motion**, **Howler**, and **@use-gesture/react**.

基于 **Next.js 15**（App Router + Turbopack）、**React 19**、**TypeScript**、**Tailwind CSS 4**、**Zustand**、**Motion**、**Howler** 与 **@use-gesture/react** 构建。

- `src/app/` — Next.js App Router layout and main game entry<br>Next.js App Router 布局与对局入口页面
- `src/components/` — 5×5 board, movement card views, pack selector, and AI settings UI<br>5×5 棋盘、移动卡展示、卡包选择与 AI 设置组件
- `src/utils/` & `src/hooks/` — Move legality, card exchange, Wind Spirit / Mimicry variants, and local search AI (Monte Carlo / Alpha-Beta)<br>走棋合法性校验、换牌逻辑、风灵/摹形变体与本地搜索 AI
- `public/pack/` — Bundled JSON movement card packs (`normal`, `senseis`, `promo`, `special`, `windway`, `dual`)<br>内置 JSON 移动卡包数据
- `ARCHITECTURE.md` & `docs/` — Game state, card exchange, and variant [architecture notes](ARCHITECTURE.md), branding notes, and README assets<br>游戏状态与变体[架构说明](ARCHITECTURE.md)、品牌说明及 README 素材

## Development & Testing / 开发与测试

| Command / 命令 | Description / 说明 |
| --- | --- |
| `npm run dev` | Start Next.js dev server with Turbopack / 启动 Next.js Turbopack 开发服务器 |
| `npm run lint` | Run ESLint (`next lint`) / 运行代码规范检查 |
| `npm run build` | Build production bundle (`next build`) / 构建生产版本 |
| `npm start` | Start built production server / 启动生产服务 |

When modifying game rules or UI, manually verify move legality, card exchange, win conditions, and pointer/touch controls in local play.

修改规则或交互后，请在本地对局中验证走棋合法性、卡牌交换、胜负判定与触控操作。

## Contributing / 参与贡献

1. Fork the repo and create a branch from `main`.<br>Fork 本仓库并从 `main` 创建功能或修复分支。
2. Run `npm run lint` and `npm run build`, and verify affected rules or card packs locally.<br>运行 `npm run lint` 与 `npm run build`，并在本地验证相关规则或卡包。
3. Open a Pull Request describing your changes and verification steps.<br>提交 Pull Request，说明改动内容与验证步骤。

## License / 许可证

No open-source license file is currently included in this repository. Please open an issue or contact the author before redistributing code or assets.

本仓库暂未包含独立的开源许可证文件；如需在外部项目中使用或再分发代码与素材，请先通过 Issue 或联系作者确认授权。

---

<!-- series-footer:start -->

<p align="center">
<a href="https://github.com/SonghaiFan/frankie-dictionary"><picture data-monochrome="frankie-dictionary"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-dictionary-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-dictionary.png" width="32" height="32" alt="Blue Dictionary" title="Blue Dictionary" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/frankie-mbti"><picture data-monochrome="frankie-mbti"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-mbti-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-mbti.png" width="32" height="32" alt="Frankie MBTI" title="Frankie MBTI" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/frankie-cards"><picture data-monochrome="frankie-cards"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-cards-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-cards.png" width="32" height="32" alt="Frankie Cards" title="Frankie Cards" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/frankie-onitama"><picture data-monochrome="frankie-onitama"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-onitama-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-onitama.png" width="32" height="32" alt="Frankie Onitama" title="Frankie Onitama" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/frankie-owspace-api"><picture data-monochrome="frankie-owspace-api"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-owspace-api-badge-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-owspace-api-badge.png" width="32" height="32" alt="OWSPACE Archive" title="OWSPACE Archive · API" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/frankie-poker"><picture data-monochrome="frankie-poker"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-poker-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-poker.png" width="32" height="32" alt="Frankie Poker" title="Frankie Poker" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/frankie-werewolf"><picture data-monochrome="frankie-werewolf"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-werewolf-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-werewolf.png" width="32" height="32" alt="Werewolf Local" title="Werewolf Local" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/frankie-guitar"><picture data-monochrome="frankie-guitar"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-guitar-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-guitar.png" width="32" height="32" alt="Frankie Guitar" title="Frankie Guitar" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/frankie-generative-art"><picture data-monochrome="frankie-generative-art"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-generative-art-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-generative-art.png" width="32" height="32" alt="Frankie Generative Art Gallery" title="Frankie Generative Art Gallery" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/frankie-brain"><picture data-monochrome="frankie-brain"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-brain-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-brain.png" width="32" height="32" alt="Frankie Brain" title="Frankie Brain" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/frankie-stocks"><picture data-monochrome="frankie-stocks"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-stocks-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-stocks.png" width="32" height="32" alt="Frankie Stocks" title="Frankie Stocks" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/frankie-tarot-api"><picture data-monochrome="frankie-tarot-api"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-tarot-api-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-tarot-api.png" width="32" height="32" alt="Frankie Tarot API" title="Frankie Tarot · API" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/frankie-goal"><picture data-monochrome="frankie-goal"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-goal-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/frankie-goal.png" width="32" height="32" alt="Frankie Goal" title="Frankie Goal" /></picture></a>
</p>

<p align="center"><sub>Frankie series · Made by <a href="https://github.com/SonghaiFan">Songhai Fan</a></sub></p>

<!-- series-footer:end -->

<p align="right"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/brand/signature-dark.svg"><img src=".github/brand/signature-light.svg" width="90" alt="Frankie"></picture></p>
