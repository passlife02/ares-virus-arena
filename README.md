# Ares Virus Arena · 2D 俯视角波次生存射击（Unity）

<p align="center">
<b>一个可完整通关的 2D 俯视角波次生存 Demo：近战蓄力、远程投掷、两种 BOSS、装备成长与商人交易。</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Unity-2022.3%20LTS-black.svg" alt="Unity">
  <img src="https://img.shields.io/badge/C%23-Built--in%20RP-512bd4.svg" alt="C#">
  <img src="https://img.shields.io/badge/version-v1.0.0-green.svg" alt="Version">
  <img src="https://img.shields.io/badge/platform-Windows-lightgrey.svg" alt="Platform">
  <img src="https://img.shields.io/badge/assets-licensed%20pack-orange.svg" alt="Assets">
</p>

## 项目是什么

一款用 Unity 2022.3（Built-in 管线）实现的 2D 俯视角生存射击 Demo，玩法参考《阿瑞斯病毒》的「俯视角 + 物资 + 波次」组合，复刻为一个可完整通关的竞技场版本。

面向对 **Unity 2D 玩法实现、代码构建 UI、编辑器工具链** 感兴趣的开发者：全部逻辑与界面由 C# 代码构建，不依赖预制体搭界面，可直接打开工程阅读与运行。

> 本仓库**不含** Windows 构建产物。构建包体积超过 GitHub 单文件 100 MB 上限，如需试玩请用 Release 附件分发，或本地用 Unity 2022.3 打开 `UnityProject/` 直接运行。

## 截图

| | |
|---|---|
| ![中心湖与雨天](docs/screenshots/01_雨天与中心湖.png) | ![湖面](docs/screenshots/02_中心湖水面.png) |
| 中心湖地图 + 降雨粒子 | 手绘池塘与水面波纹 |
| ![波次](docs/screenshots/03_波次与BOSS血条.png) | ![近战](docs/screenshots/04_近战与怪物血条.png) |
| 波次提示与 BOSS 血条 | 近战挥砍与怪物血条 |
| ![商人](docs/screenshots/05_商人界面与立绘.png) | ![地图选择](docs/screenshots/08_主界面地图选择.png) |
| 商人界面（立绘 + 对话） | 主界面地图选择 |
| ![漫剧](docs/screenshots/06_宣传片_漫剧.png) | ![标题卡](docs/screenshots/07_宣传片_标题卡.png) |
| 开场漫剧（分镜 + 拟声） | 标题卡（徽标 + 按任意键） |

## 为什么开发这个项目

学习 Unity 时最常见的瓶颈不是「会不会 API」，而是三件事：

1. **玩法跑不起来就调手感** —— 没有完整的关卡循环，改数值看不出效果
2. **界面全靠拖控件** —— 换分辨率、加一个弹窗就要重做一遍布局
3. **资源与配置散落各处** —— 数值写在代码里，改一次要重编译

这个项目刻意反着来：把一整套玩法闭环（地图 → 波次 → BOSS → 拾取 → 商人 → 存档）先跑通，再谈表现；界面全部代码构建、按屏幕边界自适应；数值走 Excel → JSON 配置管线，改表不改编译。

## 项目目标

1. **闭环可玩**：从主菜单到通关结算、存档读档，一条完整链路不留断点
2. **手感可调**：蓄力、弹道、翻滚、受击反馈都拆成参数，改配置即可验证
3. **工具化**：场景生成、Excel 导表、打包全部收进编辑器菜单，减少手工步骤

## ✨ 核心玩法

| 系统 | 内容 |
|---|---|
| 波次 | 1 / 5 / 10 / 20 / 30 / 无尽；敌人血量 +12%/波、伤害 +5%/波，第 30 波封顶 |
| 近战蓄力 | 长按左键 0.9 秒，伤害 1.0~1.5 倍、扇形范围随蓄力变远；松手即普通攻击 |
| 远程与投掷 | 火枪 / 铁皮弓（不同弹道）、手榴弹（弹射 + 对自己也有 70% 伤害）、木栅栏 |
| BOSS | 穿山甲（冲撞 + 落地震波）、蜘蛛（吐网 + 产可击碎的卵） |
| 成长 | 武器改造 / 装备强化双线各 10 级、铁匠打造与修理、商人交易与救济、里程碑、图鉴 |
| 存档 | SQLite 单文件，覆盖背包、仓库、耐久、改造等级与里程碑 |

## 技术亮点

| 主题 | 做法 | 位置 |
|---|---|---|
| 地图切换不卡顿 | 启动时构建 5 套布局，运行期只做 `SetActive` + 重烤导航（实测 0~13 ms） | `Scripts/Core/MapVariants.cs` |
| 切图不卡角色 | 黑屏过场期间完成换图与重生，避免落进新碰撞体 | `Scripts/Core/MapTransition.cs` |
| AI 不绕圈僵死 | 网格 A* + 三档恢复：贴墙侧移 / 卡死跟随同伴 / 绕圈 3.5 s 走地图中心 | `Scripts/Core/GridNav.cs`、`Scripts/Enemies/EnemyBase.cs` |
| 千级实体 UI 开销 | 血条只对已受伤目标显示，上限 24 条 | `Scripts/UI/EnemyBars.cs` |
| 全代码构建 UI | 不依赖 prefab，浮窗按屏幕边界钳制、统一悬停/按压反馈 | `Scripts/UI/UiFactory.cs`、`Scripts/UI/UiPressFx.cs` |
| 水面着色器 | 双噪声 UV 扰动 + 采样差分近似高光 + 波带 | `Resources/Shaders/WaterSurface.shader` |
| 配置管线 | Excel → JSON（JsonUtility）→ 运行时数据库 | `Scripts/Editor/AresSetup.cs`、`Scripts/Items/ItemDatabase.cs` |

## 技术栈

| 技术 | 用途 |
|---|---|
| Unity 2022.3 LTS（Built-in 管线） | 运行时与编辑器 |
| C# | 全部逻辑与 UI 构建 |
| 网格 A* | 敌人寻路与卡死恢复 |
| Excel → JSON | 数值配置管线（`Items/ItemDatabase.cs` 加载） |
| SQLite | 单文件存档 |
| EditorWindow / 菜单命令 | 场景生成、导表、打包 |

## 环境要求

- Unity **2022.3.x**（其他版本未验证）
- Windows（构建与调试均在 Windows 上完成；工程本身跨平台）
- 无需额外插件或付费工具

## 安装与运行

```bash
git clone https://github.com/passlife02/ares-virus-arena.git
```

1. Unity Hub 用 **2022.3.x** 打开 `UnityProject/`
2. 首次打开会自动导入；若无场景，菜单 **Tools ▸ Ares ▸ Build Scene** 生成
3. 点击 Play 即可开始；打开 `Main` 场景后按任意键进入主界面

修改数值：编辑 `docs/GameConfig.xlsx` → 菜单 **Tools ▸ Ares ▸ Import Excel Config**，运行期读取 JSON，无需重新编译。

## 操作

`WASD` 移动 · 左键攻击（近战可长按蓄力）· `空格` 翻滚 · `Q` 手榴弹 · `E` 栅栏 · `F` 拾取 · `Tab` 背包 · `R` / 右键 换武器 · `Esc` 暂停

## 项目结构

```
UnityProject/
  Assets/
    Scripts/
      Core/       GameManager Game GameConfig MapVariants MapTransition Trailer
                  AudioManager InputService Motion GridNav ArenaLayout Weather WaterSurface SaveService
      Player/     PlayerController PlayerCombat PlayerRig MeleeArcView
      Combat/     CombatSystem Projectile Grenade Barrel Fence WebProjectile SheetFx WarnPip Fx
      Enemies/    EnemySpawner EnemyBase MeleeEnemy RangedEnemy BossEnemy SpiderEgg EnemyBars
      Items/      ItemDatabase ItemDef InventoryModel EquipmentModel CraftingSystem LootPickup
                  WeaponMods Enhancement Armors
      UI/         HudUI MenuUI ShelterUI InventoryUI CodexUI MinimapUI LoreUI StoryUI UiFactory ...
    Editor/       AresSetup（场景生成 + 导表 + 打包脚本）
    Resources/    Config(JSON) Audio Art UI Map Shader Trailer ...
docs/             设计说明 / 核心类图 / 配置说明 / 演示视频
```

## ⚙️ 配置说明

- **数值配置**：`docs/GameConfig.xlsx`，经菜单 **Tools ▸ Ares ▸ Import Excel Config** 转成 `Assets/Resources/Config/*.json`
- **场景生成**：菜单 **Tools ▸ Ares ▸ Build Scene**，按参数生成竞技场（地形、碰撞、出生点、相机与灯光）
- **打包**：菜单命令串联「建场景 → 导出 → 版本标记」

## 已知限制

- **无自动化测试**：玩法逻辑靠手工验证与日志，未引入 EditMode/PlayMode 测试套件。
- **素材为第三方授权包**：工程内美术与音频来自购买或授权素材，**请勿直接商用或再分发**（详见 `NOTICE.md`）。
- **仅验证 Windows**：构建与调试在 Windows 完成，macOS / 移动端未适配。
- **工程体积较大**：含完整美术与音频资源，克隆需要一些时间。

## 路线图

**已完成**

- 完整关卡循环（地图选择 → 波次战斗 → BOSS → 结算）
- 近战蓄力、远程弹道、投掷物与栅栏
- 两种 BOSS 与蜘蛛卵机制
- 装备改造 / 强化、铁匠、商人、图鉴、里程碑
- 代码构建 UI 与浮窗自适应
- Excel 导表与场景生成工具

**计划中**

- PlayMode 自动化测试（战斗与存档流程）
- 键位与手柄支持配置化
- 移动端适配与触屏操作

## 贡献指南

欢迎提交 Issue 与 Pull Request：

1. 新增玩法请同步更新 `docs/GameConfig.xlsx` 与说明文档
2. 提交前在 Unity 2022.3 中完整跑一遍关卡，确认无报错
3. 提交信息使用 `feat:` / `fix:` / `docs:` / `chore:` 前缀

## License 与素材说明

代码用于学习与技术展示。工程内的美术与音频素材版权归原作者，来自购买或授权的素材包，**不可商用或再分发**，详见 [`NOTICE.md`](NOTICE.md)。

玩法参考《阿瑞斯病毒》，本项目仅用于学习与技术展示。

## ⭐ 支持项目

如果这个项目对你有帮助，欢迎 Star、分享或提交改进建议。

- **Issues**：报告 bug、提出玩法建议
- **Discussions**：2D 俯视角玩法与 Unity 工程组织
