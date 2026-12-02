# UE5 肉鸽射击 — 框架清单

> **引擎版本**：UE 5.7.3 / Windows 11
> **项目类型**：蓝图为主，GAS 相关用 C++
> **开发者水平**：有 C++ 基础（面向对象 / STL / 常用特性）；蓝图已能独立搭系统
>
> **当前目标（只做这两件）**
> 1. **彻底改成 GAS** —— 伤害、属性、技能全部走 GameplayAbilitySystem
> 2. **完全整理和清理** —— 命名、目录、死资产、文档
>
> **暂缓**：具体玩法设计、肉鸽循环、美术替换
>
> **长期目标**：5 个月内做出可写进简历的 Gameplay + 性能优化方向作品

---

## 项目状态：学习项目收尾（2026-12-02）

> **定位修正**：这是一个 UE5 练手学习项目，不作为求职作品集。原计划里的「性能优化 + 数据对比」「文档 + 演示视频」不再执行。

**能玩到的状态**

```
进关卡 → 5 波敌人按配置刷出 → 打 → 清完进下一波 → 通关
死亡 → 结算界面 → 重开 / 退出
P 键暂停（时间膨胀实现）
HUD：血条 / 能量 / 弹药 / 钱 / 资源点宝石 / 6 个饰品槽 / 波次提示 / 准星
动画：玩家手臂 + 武器双 AnimBP、开火/换弹 Montage、敌人 Idle/Walk/Attack/Death
饰品：5 条，捡起即生效，35% 掉落率
```

**已完成（功能闭环）**

| 模块 | 状态 |
|---|---|
| 移动 / 相机 bob / 滑铲 | ✅ |
| 武器系统 + 数据驱动 | ✅ |
| 伤害 / 暴击 / 倍率 | ✅ |
| GAS（属性集、GE、GA、Tag、Cue） | ✅ |
| 敌人 AI（行为树、视线、近战/远程） | ✅ |
| 饰品（6 槽、事件驱动） | ✅ |
| 掉落 + 拾取 | ✅ |
| 波次系统（配置驱动、清完推进、通关） | ✅ |
| HUD 三层结构 | ✅ |
| 死亡结算 + 重开 + 暂停 | ✅ |
| 动画系统（手臂 + 武器 + 敌人） | ✅ |
| 受击相机抖动 + GameplayCue | ✅ |

**明确不做**

```
性能优化 + 数据对比       ← 原计划的第三批，取消
压力测试场景              ← 同上
README / 演示视频 / 博客  ← 同上
饰品补到 10 条            ← 内容量不做
开始界面（主菜单）         ← 未做，直接进关卡
关卡流程 / 多关卡         ← 不做
联机（阶段六）            ← 不做
美术与音效替换（阶段四）    ← 不做
```

**这个项目真正的产出**

> 不是作品集，是**踩坑记录**。学到的是"为什么"，不是"怎么做"：
>
> - Montage 的 Skeleton 不匹配 → `Montage_Play` 静默失败，所有回调不触发
> - `Set Actor Tick Enabled(false)` 不停组件 Tick，AnimBP 照样在算
> - 武器 ABP 里 `Try Get Pawn Owner` 返回 null（组件 Owner 是武器，不是玩家）
> - `UImage` 的 `DesiredSizeOverride` 无效（尺寸来自 Brush）
> - 半成品资源包的包路径写死，文件夹一挪全断，且不报错
> - 暂停用 `Set Game Paused` 会跳过 Pawn 输入，Esc 关不掉菜单
> - `Set Global Time Dilation` 不影响音频和 UMG，但会让 `Delay` 变长

---

## 使用说明

- 状态标记：`[x]` 完成 / `[~]` 进行中 / `[ ]` 未开始
- **顺序是按依赖关系排的，不要跳项**
- 第 3 个月底必须打完「阶段一 + 阶段二」，否则**砍功能，不砍美术时间**
- 每项都写了「验收标准」，达不到就不算完成
- **当前只推进标了 P0 的部分**，其余先冻住
- **改动前先看[附录 E：项目结构](#附录-e项目结构2026-10-22-快照)** —— 里面是当前真实存在的类和资产（不是计划）

---

## 进度总览

| 阶段 | 内容 | 状态 | 当前优先级 |
|---|---|---|---|
| 阶段一 | 核心战斗地基 | **1~4 完成 · 5 暂停 · 6 基本完成（6.6 余投掷/锁定）· 7 部分完成** | 收尾 |
| 阶段二 | 肉鸽循环 | **饰品 + 掉落 + 拾取全链路打通** | 待补内容 |
| 阶段三 | 流程与 UI | **UI 系统主体完成（10.3.1~10.3.7）· 弹窗层与关卡流程未开始** | **P0（当前主线：波次系统）** |
| 跨阶段 | 手感 | 第一批完成 | — |
| 阶段四 | 美术与音效替换 | 未开始 | 暂缓 |
| 阶段五 | 性能优化实战 | **观测能力已建立（11 完成）· 未做优化** | P1（拿到可玩版本后开始） |

**当前主线：波次系统**（第 5 项 —— 做完才有"一局"的边界，死亡结算和通关才有条件可判）

**当前能玩到的状态：**

> 进关卡 → 打敌人（会追、会打、隔墙不开枪）→ 敌人死亡 35% 概率掉饰品 → 走过去捡 → 属性变强 → 受击敌人显示血条 3 秒 → 完整 HUD（血条 / 能量 / 弹药 / 钱 / 6 个饰品槽 / 三个资源点宝石）。

**剩两个断层**：一局没有终点（敌人一直刷）/ 死了没有结算重开。

**已完成但不在原清单里的东西：**

- 属性集拆分：`UMyAttributeSet`（基础 4 个）+ `UResourceSet`（玩家专属 16 个）
- `AWeaponBase`：武器持有能力数组，装备/卸下时授予/移除到 Owner 的 ASC
- 三层伤害数值模型：武器基础值（DA）+ 玩家倍率属性（ResourceSet）+ 全局倍率（占位 ×1.0）
- `GetFinalStats` / `CalculateFinalDamage` 已挪到 C++（`AWeaponBase`，返回 `TArray<float>`：`[0]` 伤害 `[1]` 暴击率 `[2]` 暴击倍率）
- Character 拆成 Base / Player / Enemy 三层：`ARushBattlePlayerCharacter` / `ARushBattleEnemyCharacter`
- `InitStats` 数据资产驱动初始属性（`UCharacterInitStats` / `UPlayerInitStats`），蓝图可换、不重编译
- 饰品掉落全链路：`UTrinketPoolDataAsset::Roll` → `ULootTableDataAsset` → `ULootSubSystem`（`UWorldSubsystem`）→ `ATrinketPickup`
- 敌人视线检测：`BTS_CheckLineOfSight` 写黑板 `bHasLineOfSight`，行为树装饰器决定是否进入攻击分支
- 敌人血条：默认隐藏，受击显示 3 秒，重复受击重置（`Retriggerable Delay`）
- `BTS_FaceToTarget`：敌人持续转向（0.05s）
- **HUD 三层结构**：`WBP_HUD`（容器）/ `WBP_HealthBar` / `WBP_AmmoPanel` / `WBP_TrinketBar` / `WBP_Crosshair`（部件）/ 弹出层待做；由 `BP_RushBattlePlayerController` 创建与持有
- **`WBP_Gem` + `WBP_GemRow`**：宝石图标的最小单元与带对象池的列表容器（`CountCache` 命中直接返回），可复用到所有"数量可变"的 UI
- 性能观测方法：PIE 里测 Slate 会混入编辑器 UI，必须用 `-game` / Standalone

---

## 排期（2026-11 起）

**按"能演示"倒推，不按清单顺序做。**

### 第一批：能看　**✅ 已完成（2026-11-13 ~ 11-15，实际约 3 天）**

```
10.3.1   PlayerController + 准星            ✅
10.3.2   WBP_HealthBar                      ✅
10.3.5   WBP_HUD 容器（删旧 MainUI）         ✅
10.3.3   WBP_AmmoPanel                      ✅
10.3.4   WBP_TrinketBar                     ✅
10.3.7   资源点宝石 WBP_Gem + WBP_GemRow     ✅（追加项）
```

**做完的标志**：录一段 10 秒视频，别人能看懂"你在打怪、捡东西、变强"。 ✅

### 第二批：能玩一局（约 5 天）　**← 当前**

```
5      波次系统（清完一波刷下一波，10 波通关）      ← 主线，先做
10.3.6 暂停菜单 + 死亡结算 + 重开
9      关卡流程（GameMode / GameState 状态机）
内容    补齐 10 条饰品，加入 2~3 条负面效果做取舍
```

**做完的标志**：能完整打一局，死了能重开，状态不残留。

**顺序理由**：波次是地基 —— 没有它，死亡结算不知道显示"第几波"，通关也没有条件可判。

### 第三批：能讲故事（约 1 周）

```
12    压力测试场景（干净空场景 + 一键拉 N 个敌人）
13    性能优化 + 数据对比（至少 1 个完整的"发现→定位→解决"案例）
E     文档收尾（DevLog 补齐、README、演示 GIF）
```

**做完的标志**：简历上有"帧率从 A 优化到 B，原因是什么"的具体故事。

### 第四批：联机能力（约 4 周）　**← 阶段六，求职向**

```
6-N.1  概念地图（先想通再看代码）
6-N.2  第 1 周：最小联机跑通（2 人 PIE + 一个复制变量）
6-N.3  第 2 周：属性复制 + Server RPC（DealDamageTo 拆分）
6-N.4  第 3 周：GAS 网络（ReplicationMode / GameplayCue / PredictionKey）
6-N.5  第 4 周：200ms 延迟调试 + 写坑文档
平行   算法复健（419 题基础，4 周保持手感）
```

**做完的标志**：面试能讲"联机的话我会怎么改"，而不是"没做过"。

### 暂不做（明确排除，避免分心）

```
投掷 / 锁定攻击（6.6 剩余）
多角色 / 多武器类型
商店 / 奖励房
Steam 接入 / 存档系统
```

---

# 阶段一：核心战斗地基

> 目标：把「射击游戏」做扎实。这一阶段的产出应该是一个手感能玩的射击游戏。

## [x] 1. 角色移动 + 相机 + 射击

**已完成**：基础移动逻辑、射击逻辑、练枪关卡。

**遗留检查**：
- [x] 移动参数是否外置成变量？（速度、跳跃高度）
- [x] 射击逻辑是否放在组件里，还是全塞在角色蓝图里？
- [x] 输入用的是 Enhanced Input 吗？（5.7 默认是）

**后续追加**（2026-09 手感批次）：
- [x] 冲刺（Shift）：速度 + FOV
- [x] 滑铲（C / Ctrl）：降摩擦 + 相机下沉 + 速度阈值结束
- [x] 速度驱动 FOV、镜头晃动（bob）、空中关闭晃动
- [x] 相机结构修正：**胶囊只跟 Yaw / 相机接管 Pitch / 手臂挂相机下**

---

## [x] 2. 武器系统 + 数据驱动

**为什么排第二**：这是整个项目的地基。伤害、词条、升级、掉落全部要挂在武器数据上。

**要做的事**：
- [x] 定义武器数据结构：射速、单发伤害、弹匣容量、换弹时间、射程、散射、后坐力、子弹类型
- [x] 用 **DataAsset** 存这些数据
- [x] 把射击逻辑抽成组件
- [x] 支持至少 3 把武器（手枪 / 步枪 / 霰弹枪）
- [x] 支持切枪
- [x] 弹匣 + 换弹逻辑
- [x] 开火时通知 UI（弹药变化）

**实际做法（与原始计划的差异）**：
- 武器是**独立的 Actor `BP_GunBase`**，不是挂在角色上的组件。已达成"逻辑不在角色里、敌人可复用"的目标
- 字段清单：`FireInterval` `Damage` `Range` `Spread` `Recoil` `MagazineSize` `ReloadTime` `PelletsPerShot` `bAutomatic` `MaxReserveAmmo` `CritChance` `CritMultiplier` `WeaponMesh`
- 切枪用**开局全部生成 + 可见性切换**，不 `SpawnActor`

**2026-11 补充：`AWeaponBase`（C++ 基类）**

```cpp
// 武器持有"能力数组"，装备/卸下时授予/移除到 Owner 的 ASC
TArray<TSubclassOf<UGameplayAbility>> WeaponAbilities;
TArray<FGameplayAbilitySpecHandle> GrantedAbilityHandles;

GrantAbilitiesToOwner()      // 去重：ASC 上已有同类 GA 就跳过
RemoveAbilitiesFromOwner()
```

- 蓝图子类重写 `EquipWeapon` / `UnequipWeapon`（`BlueprintNativeEvent`），C++ 保证核心逻辑
- `InitWeapon` 改为**显式调用**（生成方调），去掉了原来"等一帧 Delay"的做法
- 换武器顺序必须是：**旧武器 Remove → 新武器 Grant**（否则共用能力会被一起撤掉）

**验收标准**：
> 不改任何蓝图节点，只在编辑器里新建一份武器数据资产，就能做出一把新武器。 ✅ 已通过

---

## [x] 3. 伤害系统

**要做的事**：
- [x] 统一伤害入口
- [x] 支持暴击（暴击率 / 暴击倍率）
- [x] 支持伤害倍率修正（词条加成接口）
- [x] 受击反馈：击退、受击音效
- [x] 死亡处理统一：广播死亡事件
- [x] 「可受伤」契约

**实际做法（2026-10 已迁 GAS）**：

| 系统 | 现状 |
|---|---|
| 属性 | `MyAttributeSet`（C++，`ATTRIBUTE_ACCESSORS_BASIC`） |
| 伤害 | `GE_Damage`（Instant + `SetByCaller(Data.Damage)`） |
| 死亡 | `Wait for Attribute Changed` → 原 GameMode 流程 |
| `BP_HealthComponent` | 已从角色删除 |

- 伤害计算：`CalculateFinalDamage` 纯函数（攻击方算）→ 结果喂 `Set By Caller` → GE 施加
- 受击闪烁延后到阶段四（需要带参数的材质）

**2026-11 补充：三层伤害数值模型**

| 层 | 内容 | 存哪 | 谁改 |
|---|---|---|---|
| 第一层 | 基础伤害 / 基础暴击率 / 基础暴击倍率 | `DA_Gun_*`（数据资产） | 武器出厂参数 |
| 第二层 | `DamageMultiplier` / `CritChanceBonus` / `CritMultiplierBonus` / `FireRateMultiplier` / `ReloadSpeedMultiplier` | `UResourceSet`（玩家 ASC 属性） | 饰品、词条（Infinite GE） |
| 第三层 | 全局倍率（角色/模式） | 公式里先写死 `× 1.0` | 以后接配置 |

```
暴击率 = Clamp(基础 + 层2加成 + 层3加成, 0, 1)     ← 加算
暴击倍率 = 基础 + 层2加成 + 层3加成                 ← 加算
伤害 = 基础 × 层2倍率 × 层3倍率 × (暴击 ? 暴击倍率 : 1)   ← 层间乘算
```

**已拆成两个函数：**
- `GetFinalStats()` → 只算 `Damage / CritChance / CritMultiplier`（不判暴击，UI 可复用）
- `CalculateFinalDamage()` → 调 `GetFinalStats` + 判暴击

**验收标准**：
> 敌人受伤、玩家受伤、可破坏物受伤，走的是同一套逻辑。 ✅ 已通过

---

## [x] 4. 敌人 AI

**已完成**：`NavMeshBoundsVolume` 已放进关卡；两种敌人（近战 / 远程）已跑通。

**前置清理**：
- [x] 删掉 `BP_EnemyBase` 里旧的 `Set Timer by Event`（0.2 秒）+ `AI Move To`，避免与行为树抢控制权

**命名规范**：`AIC_` 控制器 / `BB_` 黑板 / `BT_` 行为树 / `BTT_` 任务 / `BTD_` 装饰器 / `BTS_` 服务

**要做的事**：
- [x] 至少 2 种敌人类型，行为有差异（近战冲锋 / 远程射击）
- [x] 用 `AIController + Behavior Tree + Blackboard`
- [x] 发现玩家 → 追击 → 攻击 → 失去目标
- [x] 攻击有前摇、间隔
- [x] 敌人之间不互相严重重叠
- [x] 敌人参数外置

**当前结构**：

```
AIC_Enemy + BB_Enemy
├─ BT_Enemy_Melee   → BTT_MeleeAttack
└─ BT_Enemy_Ranged  → BTT_RangedAttack
   （共用 BTS_UpdateCombatRange，每 0.3 秒刷新目标 / 距离）

BP_EnemyBase → BP_Enemy_Melee / BP_Enemy_Ranged
BP_EnemyData → DA_Enemy_Melee / DA_Enemy_Ranged
SA_EnemySpawn3D（刷怪点）
```

**敌人攻击已走 GAS**：行为树 Task 内施加 `GE_Damage`，不再用 `Apply Damage`。

**BP_EnemyData 字段**：
`MaxHealth` `MoveSpeed` `ChaseSpeed` `AttackDamage` `AttackRange` `AttackCooldown` `SightRadius` `LoseSightTime`

**关键概念**：
- `AIController` —— AI 的大脑，和角色是分开的两个东西
- `Behavior Tree` —— 每帧从根重新评估的决策树；不存数据
- `Blackboard` —— 行为树的共享数据板
- `NavMesh` —— AI 移动的前提。**记得在关卡里放 NavMeshBoundsVolume**

**验收标准**：
> 两种敌人在同一场景里行为明显不同；敌人不会卡在墙上原地抽搐；打死敌人后原有的伤害/死亡逻辑仍正常。 ✅ 已通过

**已知坑（本项目已踩）**：

| 坑 | 现象 | 解法 |
|---|---|---|
| 忘记 NavMesh | AI 完全不动，不报错 | 按 `P` 确认绿色覆盖 |
| **`BlackboardKeySelector` 变量设不了** | `Set Blackboard Value` **静默失败** | **改用 `Get Blackboard` + `Set Value as X`（键名是普通字符串）** |
| `Move To` 的黑板键没设 | 节点显示 `move target: None / (invalid)`，任务立即失败 | 选中节点在 Details 里设 |
| 节点左右顺序错 | 序列行为完全不对 | 行为树从左到右执行 |
| 行为树直接改子对象属性 | 耦合 | 在角色蓝图里开函数，行为树调它 |
| **敌人被自己的碰撞挖空脚下导航网格** | 关卡里摆的敌人不动，动态生成能动 | 敌人组件取消 `Can Ever Affect Navigation`，再重建路径 |

**行为树调试方法（必用）**：
> 跑起来，看三样：**行为树面板**（哪个节点高亮/失败）、**黑板面板**（各键实时值）、**节点属性文字**（`move target: xxx`）。连线看不出的问题全在这里。

---

## [~] 5. 生成系统（波次 + 难度曲线）　**← 当前主线（2026-11 恢复）**

**原暂停原因（保留）**：先把 GAS 和项目结构理顺，再回来做玩法。

**恢复原因**：GAS、饰品、UI 都已完成，剩下的核心缺口就是"一局没有边界"。

**要做的事**：
- [ ] 波次管理器：按波生成，波与波之间有间隔
- [ ] 难度曲线：每波敌人数量/血量/类型按规则递增
- [ ] 生成本身要**不卡顿**
- [ ] 生成位置：玩家周边环形，不在视野内贴脸生成
- [ ] 场上敌人上限控制

**实施要点**：
```
① 波次管理器挂在 GameMode 或独立 Actor 上
② 每波：按权重抽敌人类型 → 在玩家周围环形取点（用导航可达性验证）
③ 生成间隔用定时器，不要一帧内生成完
④ 敌人数量/血量按波数查曲线（数据资产或曲线资产）
⑤ 与已有钩子对接：敌人 OnDeath → 计数器减一 → 本波清空则开下一波
```

**关键概念**：
- **对象池（Object Pooling）** —— 预先生成一批敌人反复复用，避免运行时 `SpawnActor` 卡顿
- `Weighted Random` —— 按权重随机，比纯随机有节奏感

**验收标准**：
> 连续打 10 波不掉帧；敌人从 20 涨到 200 时，能说出帧率变化了多少。

**常见坑**：
- 每波 `SpawnActor` 几十个 → 明显卡顿
- 难度只有数量递增 → 玩到后面只是变卡，不是变难

---

## [~] 6. GAS 体系完善　**← 主体完成，6.7 饰品系统中**

> 迁移已完成。玩家资源、敌人攻击都已 GAS 化。
> 剩 6.6 的投掷/锁定（设计未定），以及 6.7 饰品系统的抽取与掉落。

**已完成：6.2 / 6.3 / 6.4 / 6.4b / 6.5 / 6.6（远程+近战）**

**进行中：6.7 饰品系统**

**属性集现状（拆分后的最终形态）：**

```cpp
UMyAttributeSet（玩家 + 敌人共用，C++ CreateDefaultSubobject 自动注册）
    Health / MaxHealth
    Speed  / MaxSpeed          ← 仍然空转，没接到 MaxWalkSpeed

UResourceSet（只有玩家，BP_Player 里 Init Stats 创建，敌人不调）
    Ammo / MaxAmmo / Energy / MaxEnergy / Money
    HealthPoint / MaxHealthPoint
    AmmoPoint   / MaxAmmoPoint
    EnergyPoint / MaxEnergyPoint
    DamageMultiplier / FireRateMultiplier / ReloadSpeedMultiplier
    CritChanceBonus  / CritMultiplierBonus
```

**为什么拆分**：11/15 个属性只有玩家用，敌人身上带一堆死字段。

**为什么不用 Character 子类**：蓝图不能给 Actor 加非组件子对象，但 `Init Stats` 可以从蓝图调用（内部 `NewObject + AddSpawnedAttribute`）。

### 6.1 迁移收尾（已完成）

| 项 | 说明 |
|---|---|
| ✅ `GE_InitStats` + 敌人血量数据驱动 | `DA_Enemy_*.MaxHealth` 生效，改数值不改蓝图 |
| ✅ 玩家初始属性 | C++ `FCharacterAttributes` + `ApplyInitialAttributes()`，蓝图调用 |
| ✅ `AttackDamage` 归属 | **留 `BP_EnemyData`**（现在没有 Effect 会改它） |
| ✅ 敌人技能数据驱动 | `BeginPlay` 自动 `GrantAbilities(StartingAbilities)` |
| ✅ 通用 GE 施加函数 | `ApplyEffectToSelfByCaller(GE, Tag, Value)` —— 一个节点替代 8 个 |
| ⏭️ 换弹蒙太奇 | 阻塞：需要手臂网格 + AnimBP + 蒙太奇资产 |

**属性初始化两条路（有意保留）**：

| | 数据源 | 方式 |
|---|---|---|
| 玩家 | `InitialAttributes`（Class Defaults） | `ApplyInitialAttributes()` 直设 |
| 敌人 | `CurrentEnemyData.MaxHealth`（DataAsset） | `ApplyEffectToSelfByCaller(GE_InitStats, …)` |

---

### [x] 6.2 玩家：资源属性

**目标**：给 `UMyAttributeSet` 补上资源，让「打死黄敌人给弹」有地方落。

| 属性 | 说明 |
|---|---|
| `Ammo` / `MaxAmmo` | 备弹（**int 语义，显示时 `FloorToInt`**） |
| `Energy` / `MaxEnergy` | 能量（技能的消耗端） |
| `Money` | 货币（成长层） |

**要点**：

- **必须有上限** —— 没有上限的资源不是资源，玩家永远不缺
- `Ammo` 在 `PreAttributeChange` 里 `FloorToFloat`，避免出现 `33.7 发`
- 加完后同步更新 `FCharacterAttributes`（玩家用）和 `BP_EnemyData`（敌人用）

**验收**：`showdebug abilitysystem` 按 3 能看到这 5 个属性；`ApplyEffectToSelfByCaller` 能把它们改上去。

---

### [x] 6.3 玩家：Killer 追踪

**问题**：`GE_Damage` 只改血量，**没人记录"谁打的"** → 敌人死了不知道该奖励谁。

**做法**：

```cpp
// ARushBattleCharacter
UPROPERTY(BlueprintReadOnly, Category = "GAS")
TObjectPtr<AActor> LastDamageInstigator;

// BeginPlay 里绑定
AbilitySystemComponent->OnGameplayEffectAppliedDelegateToSelf.AddUObject(
    this, &ARushBattleCharacter::HandleEffectApplied);
```

**同时**：`ApplyEffectToSelfByCaller` 加 `Instigator` 参数，内部调 `Context.AddInstigator(Instigator, Causer)`。

**验收**：敌人打玩家 → 玩家的 `LastDamageInstigator` = 那个敌人。

---

### [x] 6.4 玩家：Ammo 从武器搬到属性

**现状**：`BP_GunBase` 同时管 `CurrentAmmo`（弹匣）+ `ReserveAmmo`（备弹）。

**目标**：

```
角色属性   Ammo / MaxAmmo      ← 备弹（跨武器共享）
武器       MagazineSize        ← 弹匣容量
           CurrentAmmo         ← 弹匣内当前数（每把枪独立）
```

**换弹逻辑改成**：

```
需要   = MagazineSize - CurrentAmmo
实际补 = Min( 需要, 角色 Ammo )
CurrentAmmo += 实际补
角色 Ammo   -= 实际补
```

**要处理**：备弹不够时只补一部分，不报错、不卡住。

**验收**：打空弹匣 → 换弹 → 角色 `Ammo` 减少 → 弹匣补满；备弹为 0 时换弹无效。

---

### [x] 6.4b 资源点机制（击杀获得 → 按键兑换）

**设计变更**：击杀敌人**不再直接加资源**，而是掉一个「资源点」，由玩家按键消耗点数换资源。

| 机制 | 实现 |
|---|---|
| 点数属性 | `HealthPoint / MaxHealthPoint / AmmoPoint / MaxAmmoPoint / EnergyPoint / MaxEnergyPoint` |
| 获得 | 敌人死亡 → `OnKilledEnemy` → `Switch on EnemyTag` → `GE_Add_*Point`（+1） |
| **上限** | 做成独立属性 —— 以后升级 / 词条用 GE 改 `Max*Point` 即可，**不用改代码** |
| 兑换 | 按键 → 检查点数 ≥ 1 → 施加 `GE_Add_*Point`（**传 -1**，复用同一个 GE）→ 施加 `GE_Heal / GE_RefillAmmo / GE_RefillEnergy` |

**为什么好**：资源满时击杀不再浪费；把「什么时候换」变成玩家的**主动决策**。

**风险**：玩家会忘记按 → 必须配 HUD 提示（有可用点数时图标呼吸闪烁；低资源 + 有对应点数时屏幕边缘脉冲）。

**验收**：打死敌人 → +1 点（不超过上限）；按键 → 点数 -1、资源 +N；0 点时按键无效；资源满时兑换不溢出。

---

### [x] 6.5 敌人：攻击走 GA（基础框架）

**目标**：敌人攻击从「行为树 Task 里直接施加 GE」改成「**Task 触发 GA，GA 里执行攻击**」。

**为什么要这样**：让敌人也受**冷却 GE、Tag 互斥、打断**管理。子类重写做不到这些。

**结构**：

```
BTT_Attack（通用任务）
    Target = 黑板.TargetActor
    → BP_EnemyBase.Attack(Target)
        → SendGameplayEvent( CurrentEnemyData.AttackEventTag, Payload.Target )

GA_Enemy_RangedAttack
    Ability Triggers: Gameplay Event = Event.Attack.Ranged
    ActivateAbility
        → 取目标
        → 前摇（Wait Delay）
        → 攻击（射线 / 球形检测 / Spawn 投射物）
        → CommitAbility（冷却 GE）
        → EndAbility
```

**关键**：行为树只负责「什么时候打」，不关心「怎么打」。**攻击方式由数据资产里的 Tag 决定。**

**验收**：远程敌人在行为树下能通过 GA 打到你；冷却期间调 `Attack` 无效。

---

### [~] 6.6 敌人：四种攻击方式（后续）

> 进度：远程 ✅ / 近战 ✅ / 投掷 ⬜ / 锁定 ⬜（设计未定）
> 打通用 `GA_EnemyAttackFromEvent`（`Event Activate Ability From Event` + Break GameplayEventData 取 Target）

| 攻击 | 实现要点 |
|---|---|
| **枪射击** | 复用 `BP_GunBase.PerformShot()`，和玩家 `GA_Fire` 同构 |
| **近战** | `SphereOverlap` 前方 → 命中 ASC 施加 `GE_Damage`；**必须有前摇**，否则贴脸秒杀 |
| **投掷物** | `SpawnActor(BP_Projectile)`，投射物自己飞 + 命中施加 GE |
| **远程锁定** | 待定（追踪弹 / 锁定必中 / 持续照射，三种实现完全不同） |

**投掷物**建议独立 Actor：`BP_Projectile` + `ProjectileMovementComponent` + `OnHit → 施加 GE → Destroy`。

**加一种攻击 = 写一个 GA + 加一个 Tag + 数据里配一个 Tag，不改任何蓝图类。**

**实际实现（2026-11）：**

- 远程：`GA_Enemy_GunFire`，事件 `Event.Attack.Ranged`，前摇 0.3s，调 `BP_GunBase.PerformShot`
- 近战：`GA_Enemy_MeleeAttack`，事件 `Event.Attack.Melee`，前摇 0.4s，`BP_EnemyBase.PerformMeleeAttack` 做距离/球形检测
- 冷却：`GE_EnemyAttackCooldown`，两个攻击共用 `Cooldown.EnemyAttack` Tag
- 入口：`BP_EnemyBase.Attack(Target) -> bool`（查冷却 → 存目标 → `SendGameplayEvent`）
- 用 `Event Activate Ability From Event` + `Break GameplayEventData` 取 Target（无参版拿不到 payload）

---

### [~] 6.7 饰品系统（局内成长）

> 这是清单原「阶段二 肉鸽循环」的地基，先放到这里推进。
> 进度：数据结构 ✅ / 组件核心 ✅ / 抽取 ⬜ / 掉落 ⬜

**设计决策（已定）：**

| 项 | 决定 |
|---|---|
| 槽位 | 6 个（`MaxSlots`） |
| 同种饰品 | 可以占多个槽，**不设上限**（唯一限制是槽位数） |
| 获取方式 | **掉落在地上**，走过去拾取（不是三选一） |
| 效果实现 | 一条饰品 = 一个 `Infinite` GE（可含多个 Modifier） |

**数据结构：**

```cpp
UTrinketDataAsset : UPrimaryDataAsset
    DisplayName / Description / Icon
    Rarity (ETrinketRarity: White/Blue/Purple/Gold)
    Weight (抽取权重)
    Category (GameplayTag，暂时留空)
    EffectToApply (TSubclassOf<UGameplayEffect>)

UTrinketPoolDataAsset : UPrimaryDataAsset
    TArray<TObjectPtr<UTrinketDataAsset>> TrinketPool   ← 注意是 TObjectPtr 不是 TSubclassOf
```

**`UTrinketComponent`（挂 BP_Player）：**

```cpp
MaxSlots / TrinketPool / EquippedTrinkets
struct FEquippedTrinket { Data, EffectHandle }

EquipTrinket(Data) -> bool
ReplaceTrinket(Data, Index) -> 被替换的旧饰品
RemoveTrinket(Index) -> 被移除的饰品
ClearAllTrinkets()
GetSlotsCount() / HasEmptySlot()

事件：OnTrinketEquipped(Data, Index) / OnTrinketRemoved(Data, Index)
```

**已验证：** 装 6 个 → 属性正确叠加；清空 → 属性正确回落到基础值。

**关键坑（已解决）：**

```
GE 的 Duration Policy 必须是 Infinite
    → Instant 的 GE 施加后不产生 ActiveGameplayEffect
    → ApplyGameplayEffectSpecToSelf 返回无效 handle
    → 属性变了但撤不掉（"clear 没效果"）
    → 判断信号：日志里 handle valid=NO 但属性确实变了
```

**还没做：**

- [ ] `UTrinketPoolDataAsset::Roll` / `RollOne`（加权随机，不重复）
- [ ] `ULootTableData`（引用池子 + Min/Max 掉落数 + 散布半径）
- [ ] `ATrinketPickup`（地面掉落物，`Overlap` 拾取，槽满不捡）
- [ ] `SpawnLoot` 静态函数（按表生成一批）
- [ ] 触发点：关卡结束 / 奖励房 / 商店

**掉落系统的三种用法（差异只在调用方）：**

```
关卡结束     → SpawnLoot(DA_LootTable_Level, 玩家位置)
奖励房       → SpawnLoot(DA_LootTable_Reward, 房间中心)
商店         → 不用 SpawnLoot，货架 Actor 各自 RollOne + 定价
```

---

## [~] 7. 项目整理与清理　**← 部分完成，剩余跳过**

### [x] 7.1 命名欠账

| 原 | 新 | 状态 |
|---|---|---|
| `IA_Number_1` / `IA_Number_2` | `IA_Weapon_1` / `IA_Weapon_2` | ✅ |
| `IA_Key_SwitchWeapon` | `IA_NextWeapon` | ✅ |
| `GE_FireCooldoown` | `GE_FireCooldown` | ✅ |
| 文件夹 `GamepalyEffect` | `GameplayEffect` | ✅ |
| `EnemyTag` | `E_EnemyTag` | ✅ |
| `UI_MainUi` | `WBP_MainUI` | ✅ |
| `DA_EnemyTest` | `DA_Enemy_Test` | ✅ |
| 文件夹 `BluePointInterface` | — | ✅ 已删（`BI_Fire` 不再用） |
| `MyAttributeSet` | ~~`RushBattleAttributeSet`~~ | ⏭️ **不改** —— C++ 改名会摧毁蓝图父类（见 10-20 日志） |
| `SA_EnemySpawn3D` | ~~`BP_EnemySpawnPoint`~~ | ⏭️ 跳过 |

### [~] 7.3 死资产清理

| 资产 | 状态 |
|---|---|
| `BP_HealthComponent` | ✅ 已删 |
| `BP_GunFireComponent` | ✅ 已删 |
| `Player/Temp_Anim/` | ✅ 已删 |
| `BP_Enemy_1` | ✅ 已删 |
| `BP_Enemy_Health/Ammo/Energy` | ⚠️ 测试用，**玩法功能接完后再删** |
| `DA_Enemy_Test` | ⚠️ 同上 |
| `BP_GameMode` 的刷怪套件 | ⏭️ **删之前先搜 `HandleEnemyDeath` 有没有人调** |

### ⏭️ 7.2 / 7.4 跳过

目录结构（`Enemy/Enemy/` 合并等）和蓝图内部清理（临时 `Print String`）暂不动 —— 收益低于打扰成本。

### [~] 7.5 文档

- [x] 框架清单放回仓库，修好 5 个死链
- [x] 附录 E：项目结构快照（2026-10-22）
- [x] 补开发日志：09-22、09-26、10-10 ~ 10-21

---

# 阶段二：肉鸽循环　**← 主体完成，待补内容**

> **打完这一阶段才算「是肉鸽」。** 前 7 项只是射击游戏。

**原暂缓原因（保留）**：玩法设计还没定。当前方向是「敌人类型 ↔ 玩家资源」，但细节（资源上限、溢出、消耗端）要先想清楚。

**2026-11 现状**：设计已定（掉落式、6 槽、无限叠），全链路跑通。剩内容量（饰品条数）和触发点扩展。

## [~] 8. 肉鸽核心循环

> **2026-11 进展**：方案已从「三选一」改为「**掉落在地上，走过去拾取**」。
> 全链路已打通：`Roll` → `LootTableDataAsset` → `ULootSubSystem` → `ATrinketPickup` → `EquipTrinket`。
> 敌人死亡 35% 概率掉落（`BP_EnemyBase` 的 `Drop Chance` + `Loot Table`）。

**要做的事**：
- [x] 饰品数据结构（`UTrinketDataAsset` / `UTrinketPoolDataAsset`）
- [x] 饰品槽位组件（`UTrinketComponent`，装/换/撤/清空）
- [x] 饰品效果走 Infinite GE，能施加也能干净移除
- [x] 从池子随机抽取（`Roll` / `RollOne`）
- [x] 掉落表（池子 + 数量范围 + 散布）
- [x] 地面掉落物 + 拾取
- [x] 触发点：敌人死亡掉落
- [ ] 触发点扩展：关卡结束 / 奖励房 / 商店
- [~] 饰品库至少 10 条，效果有差异（清单已给，按需补齐）
- [ ] 稀有度分级影响出现概率（`Weight` 字段已留）
- [ ] 饰品栏 UI（见第 10 项 10.4）
- [ ] 负面效果饰品（做取舍，不是纯加数值）

**GAS 迁移后，词条的实现方式变了**：
> 词条不再"改数据资产的读取结果"，而是**施加一个 Duration / Infinite 的 GameplayEffect**。
> 例如「+20% 伤害」= 一个修改相关属性的 Infinite GE。

**验收标准**：
> 玩一局能明显感觉到「这局变强了」；同样的武器配不同饰品，手感有可见差异。

**常见坑**：
- 饰品效果写死在 UI 里 → 加一条饰品要改五处
- 只做数值加成，没有质变型（如「子弹弹射」）
- 掉落池里全是数值型，没有组合乐趣

---

# 阶段三：流程与 UI　**← 进行中（先从 UI 系统重做开始）**

## [ ] 9. 关卡流程

> **排期**：等第 10 项（UI 系统）做完再做 —— 结算界面、暂停菜单都属于 UI，先有 UI 系统再做流程，不用返工。

**要做的事**：
- [ ] 开始界面 → 游戏 → 死亡结算 → 重开
- [ ] 用 `GameMode` / `GameState` / `PlayerState` 管理状态
- [ ] 中途可暂停
- [ ] 死亡后一键重开，且状态完全重置

**关键概念**：
- `GameMode` —— 规则 / `GameState` —— 全局状态 / `PlayerState` —— 玩家数据

**验收标准**：
> 连续重开 5 次，没有状态残留。

**常见坑**：
- 逻辑全写关卡蓝图 → 换关卡就没了
- 重开时忘了清理计时器 / 事件绑定 → 重开后行为异常

## [~] 10. UI 系统（重做）　**← 主体完成（10.3.1~10.3.5、10.3.7），弹窗层待做（10.3.6）**

> **2026-11 决定重做**。原来的 `WBP_MainUI` 把所有东西塞进一个 Widget：改血条要翻半天、加一个 HUD 元素要动主文件、出问题分不清是哪块坏了。
> 改为「容器层 / 部件层 / 弹出层」三层，`PlayerController` 负责创建，数据走「0.1s Timer 轮询数值 + 事件驱动结构变化」。

**原来的「要做的事」（保留）**：
- [ ] HUD：血量、弹药、当前波次、分数
- [ ] 升级三选一界面（方案已废弃，改掉落式，见第 8 项）
- [ ] 结算界面
- [ ] 血条用 `ProgressBar`，**不要每帧更新**

**原来的「关键概念」（保留）**：
- UMG 的**属性绑定（Binding）会每帧执行** → 改事件驱动
- `Widget` 不要直接 Cast 到角色拿数据，用事件广播

### 10.0 三层结构

| 层 | 职责 | 例子 |
|---|---|---|
| 容器层 | 只做布局，不含任何逻辑 | `WBP_HUD` |
| 部件层 | 一个 Widget 只管一件事 | `WBP_HealthBar` / `WBP_AmmoPanel` / `WBP_TrinketBar` / `WBP_Crosshair` |
| 弹出层 | 按需 Create / Remove，不常驻 | `WBP_PauseMenu` / `WBP_GameOver` |

**拆分的好处**：改血条不碰主 UI；加 HUD 元素 = 加一个 Widget + 在容器里放一下；出问题定位快。

### 10.1 归属：`PlayerController` 创建

```
BP_RushBattlePlayerController
    BeginPlay
        → Create Widget( WBP_HUD, Owning Player = self )
        → Add to Viewport
        → 存变量 HUDWidget
```

- **不用 `BP_Player` 创建**：Pawn 死了 HUD 要还在（死亡界面）
- **不用 `AHUD` 子类**：多一层没必要

### 10.2 数据来源（两条路）

| 数据类型 | 方式 | 用于 |
|---|---|---|
| 数值（高频变化） | `Set Timer by Event(0.1, looping)` 轮询 `Get Gameplay Attribute Value` | 血量、弹药、能量、钱 |
| 结构变化（需要索引） | 订阅 `UTrinketComponent` 的 `OnTrinketEquipped` / `OnTrinketRemoved` | 饰品栏 |

- ❌ 不用 Widget **属性绑定（Binding）** —— 每帧执行
- ❌ 不用 Widget **Tick** —— 每个 Widget 每帧都在跑蓝图 VM
- ❌ 不用 Attribute Change 委托 —— BP 里逐个属性比较太啰嗦，0.1s 轮询对这个量级完全够

### 10.3 子项清单

#### [x] 10.3.1 `BP_RushBattlePlayerController` + `WBP_Crosshair`

- [x] 新建 `BP_RushBattlePlayerController`，项目设置 → 地图和模式 → 玩家控制器类
- [x] 建 `WBP_Crosshair`（纯图形，不读任何数据）
- [x] Controller `BeginPlay`：`Create Widget` → `Add to Viewport`
- **验证**：PIE 能看到准星 —— 先跑通「创建 → 显示」这条路

#### [x] 10.3.2 `WBP_HealthBar`

- [x] `ProgressBar` + 文本 `Cur/Max`
- [x] `Event Construct` 起 0.1s Timer
- [x] 数据：`UMyAttributeSet` 的 `Health` / `MaxHealth`
- **验证**：受伤后进度条和数字同步变化

#### [x] 10.3.3 `WBP_AmmoPanel`

- [x] 弹药 / 能量 / 钱 三个数值
- [x] 数据：`UResourceSet` 的 `Ammo` / `MaxAmmo` / `Energy` / `MaxEnergy` / `Money`
- **验证**：开枪、换弹、捡资源点都对得上

#### [x] 10.3.4 `WBP_TrinketBar`

- [x] 6 个槽（空槽虚线框，有饰品显示 `Icon`）
- [x] `Event Construct` 绑 `OnTrinketEquipped` / `OnTrinketRemoved`
- [x] **必须用事件** —— 需要「哪个槽变了」的信息
- **验证**：捡饰品立刻出现，`ClearAllTrinkets` 后立刻清空

#### [x] 10.3.5 `WBP_HUD`（容器）

- [x] `Canvas Panel` 摆好四个部件（血量左下 / 弹药右下 / 饰品栏底部中间 / 准星居中）
- [x] 自己没有任何逻辑
- [x] Controller 改成只创建 `WBP_HUD`
- [x] 删掉旧的 `WBP_MainUI`

#### [ ] 10.3.6 弹出层

- [ ] `WBP_PauseMenu`（Esc 打开/关闭，`Set Game Paused`）
- [ ] `WBP_GameOver`（死亡时显示，按钮重开）
- [ ] 用 `Create Widget` + `Add to Viewport`，关闭时 `Remove from Parent`

> **排期**：和第 9 项（关卡流程）一起做 —— 结算界面依赖"这一局结束了"这个状态。

#### [x] 10.3.7 资源点宝石（`WBP_Gem` + `WBP_GemRow`）

> 2026-11 追加。原来资源点只显示数字，改成"一颗颗宝石"。

- [x] `WBP_Gem`：`SizeBox` + `Image`，两个函数 `SetGem(Tex, Size)` / `SetGemSize(Size)`
- [x] `WBP_GemRow`：内部维护 `WBP_Gem` 池 + `CountCache`，数量不变直接返回
- [x] `WBP_ResourceSet_T` 用三个 `WBP_GemRow` 显示生命点 / 弹药点 / 能量点
- [x] 三色：生命红 / 弹药黄 / 能量青，形状也区分（色盲友好）
- **验证**：数量变化时宝石跟着增减，多余的不占位（`Collapsed`），数量不变时零创建开销

**这个"池子 + 数量缓存"的模式可以直接复用到**：弹药图标、护盾格、任务进度点、连击数、波次进度。

### 10.4 迁移顺序

```
10.3.1 → 验证「能显示」
10.3.2 → 把旧 MainUI 的血量部分搬过来
10.3.5 → 建容器，把准星 + 血量放进去，删旧 MainUI
10.3.3 → 弹药迁过来
10.3.4 → 饰品栏
10.3.6 → 弹出层
```

**每迁一个就提交一次。**

### 10.5 验收标准

> UI 数据始终准确；打开 `stat game` 时 UI 没有明显的每帧开销。

**补充**：加一个 HUD 元素只需改 `WBP_HUD` 的布局 + 新建一个 Widget，不动其他代码。

### 10.6 常见坑

- Widget 里 `Cast To BP_Player` → 改成 `Get Owning Player → Get Pawn → Cast To ARushBattlePlayerCharacter`（C++ 基类，换蓝图子类不用改 UI）
- 用 `Create Widget` 创建常驻子部件 → 直接在设计器里把子 Widget 拖进 `Canvas Panel`（随父自动创建/销毁）
- Widget 用 `Event Tick` 轮询 → 改 Timer 或事件
- 血条用 `Binding` → 每帧执行
- 旧的 `WBP_MainUI` 留着当参考 → 会有人误改，迁完尽早删

**2026-11 实做时踩到的（补充）：**

- **`Set Desired Size Override` 对 `UImage` 无效** —— `UImage` 的尺寸来自 `Brush.ImageSize`，`SImage::ComputeDesiredSize()` 不看 `UWidget` 的 `DesiredSizeOverride`。想动态改尺寸必须用 `SizeBox` 的 `SetWidthOverride` / `SetHeightOverride`
- **`Construct Object from Class` vs `Create Widget`** —— `UserWidget` 必须用 `Create Widget`（它要 `Initialize` + 建立 `WidgetTree`）；`UImage` 这类裸控件只能用 `Construct Object from Class`，而且它不出现在 `Create Widget` 的类列表里
- **`Add Child` 的 `Content` 要实例，不是类** —— 引脚显示「选择资产」时说明你给的是类或 None，下拉框里永远空（Widget 实例是运行时才有的）
- **Image 没有 Brush → DesiredSize 是 0** —— `Add Child` 进去了也看不见，先 Print `Get Desired Size` 确认
- **`SizeBox` 的 `Width/Height Override` 前面必须勾上** —— 只填数值不勾，等于没设
- **`Canvas Panel Slot` 的 `尺寸X/Y` 不要手填** —— 勾「尺寸到内容（Auto Size）」，尺寸由子 Widget 的 `DesiredSize` 决定，DPI 缩放只负责整体放大
- **槽位变量不要手动建** —— 在設計器里勾「是变量」生成，手建的永远是 `None`
- **资产目录**：`Content/Code/Core/UI/` 放所有 `WBP_*`；`Content/Code/Core/Icons/` 只放纹理（`T_*`）。混放会导致找东西时先看错类型

---

# 跨阶段：手感

> **定位**：手感是「放大器」，不是「特色」。需要搭配一个一句话能说清的机制特色。
> **原则**：不为了手感停下主线；但**反馈接口必须早留**。

## 第一批 — 已完成（只留接口）

- [x] 建函数 `PlayAttackFeedback`（攻击方）/ `PlayHurtFeedback`（受击方）
- [x] 以后所有反馈（特效、震屏、飘字）都往这两个入口里加

> **GAS 迁移后的建议**：这两个入口最终应该换成 **GameplayCue**（按 Tag 自动触发，不用手动调）。

## 第二批 — 纯逻辑，随时可做

- [ ] **命中停顿（Hit Stop）**：命中时 `Set Global Time Dilation` 降到 0.1，持续 30~50ms 后恢复
      —— **打击感收益最大、成本最低的一项**
- [ ] **镜头后坐力**：开火 → 摄像机加 Pitch/Yaw 输入 + 自动回正
- [ ] **震屏**：`CameraShake` 资产，开火 / 命中各播一次
- [ ] **音效分层**：一次开火 = 主音 + 尾音 + 机械音

## 第三批 — 需要美术素材

- [ ] 第一人称手臂模型 + 动画（**依赖武器模型定型**）
- [ ] Niagara：枪口火焰、弹道、命中火花、血雾
- [ ] 真实音效替换占位音

## 第四批 — 最后

- [ ] 数值调优：后坐力大小、震屏强度、命中停顿时长、敌人反应速度

**验收标准**：
> 能录一段 10 秒视频，让人不看说明就能感到「打击很爽」。

---

# 阶段四：美术与音效替换　**← 暂缓**

> **时间预算：1 个月，不可压缩。** 灰盒项目在简历上吃亏。

- [ ] 替换角色模型和动画（Mixamo 可白嫖基础动画）
- [ ] 替换敌人模型
- [ ] 替换武器模型（M1911 / AK47 / 武士刀已导入）
- [ ] 枪口火焰、弹道、命中、爆炸特效（Niagara）
- [ ] 音效：射击、换弹、命中、受伤、UI、背景音乐
- [ ] **受击闪烁**（需要带参数的材质）
- [ ] 场景搭建，至少一个完整可玩的关卡
- [ ] 简单光照和后处理

**资源来源**：
- **Fab**（5.7 内置）—— 每月有永久免费的资源
- **Mixamo** —— 免费人形动画
- **Quixel / Megascans** —— 场景材质
- 引擎自带的基础音效库

**优先级**：音效 > 特效 > 模型。**因为手感提升最明显，成本最低。**

**第三方资源管理规则**：
> 第三方包**不进版本控制**（授权 + 体积），本地保留、编辑器里照常使用。
> 已在 `.gitignore` 排除：`Free_Sounds_Pack/` `M1911/` `Fab/` `SamuraiSword/` `Assets/`。
> 换机器后从 Fab 重新下载导入到同名目录即可。

---

# 阶段五：性能优化实战　**← P1**

> **这是简历上最值钱的部分。** 面试官要的是「发现 → 定位 → 解决 → 数据对比」的完整故事。

## [x] 11. 建立性能观测能力

- [x] 学会 `stat unit` / `stat game` / `stat slate` / `stat scenerendering` / `stat ai` / `stat physics`
- [x] 能看懂：Game 线程 / Draw 线程 / GPU 谁先到瓶颈
- [ ] 学会用 **Unreal Insights** 抓取分析（还没实际操作过）

**已建立的方法论（重要）：**

```
❌ 在 PIE 里测 Slate → 测到的是编辑器 UI（Elements 568、Slate 6.2ms）
✅ 用 -game / Standalone → 才是真实值（Elements 12、Slate 0.35ms）
```

**判断瓶颈的流程：**

```
① stat unit → Frame ≈ 三者中最大的那个
② 进去对应 stat group，找 InclusiveAvg 最大的行
③ 看 Max 列：远大于 Avg → 尖峰；≈ Avg → 持续开销
④ 一直挖到 Exclusive ≈ Inclusive（叶子节点）
```

**已测出的基线（Standalone，1280×720，100% 屏幕百分比）：**

| 场景 | Frame | Game | Draw | GPU | Draws |
|---|---|---|---|---|---|
| 空场景 | 8.41 | 4.97 | 8.40 | — | 276 |
| 48 敌人 | 9.07 | 6.72 | 9.08 | 6.51 | 499 |

**结论：Gameplay 每敌人 0.036 ms，非常健康；瓶颈在 Draw 线程。**

**已发现的渲染开销：**

- 光追：`Ray tracing dynamic update primitives = 75,081`，关掉后 Draw 8.97 → 7.02
- GPU 7.26 ms 偏高，怀疑体积云（`r.VolumetricCloud 0` 未验证）
- 测试关卡本身 160K 三角形，空场景 Draw 就有 8.4 ms → 需要一个干净的压测场景

**验收**：能对当前项目说出一句话诊断：「当前瓶颈在 Game 线程，主要来自 XX」。
→ 已达成：「瓶颈在 Draw 线程，空场景就有 8.4ms，与 Gameplay 无关」。

## [ ] 12. 压力测试场景

- [ ] 用练枪关卡改造出压力测试场景
- [ ] 能一键把敌人数量拉到 200+
- [ ] 记录基准数据：不同敌人数量下的帧率、Game 线程耗时

**验收**：有一张自己的性能数据表，而不是「感觉挺流畅」。

## [ ] 13. 优化并记录

**常见优化点（按收益排序）**：

| 优化点 | 说明 |
|---|---|
| **Tick 滥用** | 关掉不需要每帧跑的 Tick，或改低频/定时器 |
| **SpawnActor 开销** | 改对象池 |
| **GAS 开销** | 检查 ActiveGameplayEffects 数量、Ability 的更新频率 |
| **Cast 频繁调用** | 缓存结果，或用接口 |
| **UMG 属性绑定** | 改事件驱动（本项目 HUD 已用事件驱动） |
| **物理与碰撞** | 简化碰撞体，减少重叠检测 |
| **Draw Call** | 合并材质、用实例化 |
| **AI 开销** | 降低行为树更新频率，远处敌人降频 |

- [ ] 每做一项优化，**记录优化前后的数据**
- [ ] 整理成：问题现象 → 定位过程 → 原因 → 解决方案 → 数据对比

**验收**：
> 能对着这份记录讲 5 分钟，包含具体数字。

---

# 玩法设计待定

> **现在只记录方向，不写进计划。** 等 P0 完成后细化。

**当前方向**：敌人类型 ↔ 玩家资源

```
绿色敌人 → Health
黄色敌人 → Ammo
蓝色敌人 → Energy
（金色 → Money，待定）
```

**必须先回答的问题**：

| # | 问题 | 为什么重要 |
|---|---|---|
| 1 | **资源上限要多低？** | 上限决定节奏。DOOM Eternal 上限极低，资源一直在流动 |
| 2 | **资源满了怎么办？** | 否则玩家会故意不打某种敌人 |
| 3 | **玩家能不能只打一种敌人？** | 必须让"无视某种敌人"付出代价 |
| 4 | **energy 的消耗端在哪？** | 没有出口的资源不是资源（需要先有技能） |
| 5 | **money 是不是该单独一层？** | 它是成长货币，不是战斗资源 |

**参考**：《DOOM Eternal》（不同击杀方式给不同资源）、[The aggressive resource management of Doom Eternal](https://www.gamedeveloper.com/design/the-aggressive-resource-management-of-i-doom-eternal-i-)。

---

# 阶段六：联机能力（求职向）　**← 项目收口后开始**

> **这一阶段的目标不是让游戏变好，是让简历从"单机 Demo"变成"有工程经验"。**
> 国内客户端岗的 JD 里几乎没有不提网络的。单机项目在面试里最容易被问死的一句是：「你这个联机的话会怎么改？」

**前置条件**：第二批（能玩一局）完成之后再开始，不要和波次/结算混着做。

## 6-N.1 概念地图（8 个，先想通再看代码）

```text
① 权威服务器        只有服务器算数，客户端只是"请求 + 显示"
② 属性复制          UPROPERTY(Replicated) + GetLifetimeReplicatedProps
③ OnRep_XXX        客户端收到复制后的回调（表现层放这里）
④ RPC               Server（客户端请求服务器）/ Client（服务器调某客户端）/
                     NetMulticast（服务器调所有客户端）
⑤ 客户端预测        本地先执行，不等服务器确认（移动、开火）
⑥ Rollback          预测错了，服务器回声后回滚重演
⑦ 平滑/插值         远端玩家位置不能瞬移，要插值
⑧ 相关性 Relevancy  只复制"附近"的 Actor，远了不占带宽
```

**入门推荐**：搜「Gabriel Gambetta client server game architecture」，他关于预测/回滚/插值的四篇文章比 UE 文档更讲得通。

**UE 官方入口**：[Property Replication in Unreal Engine](https://dev.epicgames.com/documentation/unreal-engine/property-replication-in-unreal-engine)

## 6-N.2 四周计划

### 第 1 周：最小联机跑通

```text
① PIE → 多人游戏 → 玩家数量 = 2
② 确认两个角色都能动
③ 用一个测试 Actor（球）加 UPROPERTY(Replicated) 的 float
④ 服务器改值，客户端 Print 出来
```

**验收**：客户端能看到服务器改的值；客户端改值会被服务器覆盖。

### 第 2 周：属性复制 + RPC

```text
① ARushBattleCharacter 加 GetLifetimeReplicatedProps
② 检查 UMyAttributeSet 的 DOREPLIFETIME 是否全
③ DealDamageTo 拆成：客户端只做射线 + 表现，服务器真正施加 GE（Server RPC）
④ 加 OnRep_Health，客户端刷血条
```

**验收**：客户端开枪 → 服务器扣血 → 两边一致；200ms 延迟下血条有延迟但不回跳。

### 第 3 周：GAS 的网络部分（最难的）

```text
① 吃透 ASC 的三种 ReplicationMode（Full / Mixed / Minimal）
② 搞清楚为什么 GE 对 SimulatedProxy 不复制 → 表现必须走 GameplayCue
③ 给伤害/死亡加 GameplayCue
④ 饰品 Infinite GE：服务器施加，靠属性复制影响客户端
⑤ 简单用 PredictionKey（开火、换弹）
```

**验收**：联机下打死敌人两边都播表现；捡饰品后两边伤害数字一致；换弹不会"弹匣跳回去"。

### 第 4 周：延迟、调试、文档

```text
① PIE 网络模拟：延迟 200ms / 丢包 5%
② 处理手感：开火反馈要不要本地预测
③ stat net / net.PktLag / PackageMap
④ 写一份「从单机到联机踩了哪些坑」
```

**验收**：200ms 下"能玩"（不是"能跑"）；有一份 5~10 条的坑列表。

## 6-N.3 在现有代码上的改造清单

**已经联机友好的部分（改造量比从零小）：**

```text
✅ UMyAttributeSet 已有 ReplicatedUsing + DOREPLIFETIME_CONDITION_NOTIFY
✅ ASC 的 ReplicationMode 已设 Mixed
✅ Character 三层拆分清晰
```

**必须改的：**

```text
□ ARushBattleCharacter::GetLifetimeReplicatedProps（LastDamageInstigator 等）
□ DealDamageTo → Server RPC 版本
□ UResourceSet → 加 COND_OwnerOnly 复制
□ ULootSubSystem::SpawnFromTable → 加 HasAuthority 检查
□ ATrinketPickup 的拾取 → Server RPC
□ UTrinketComponent::EquipTrinket → 只在服务器调
□ BP_EnemyBase 死亡掉落 → 加 HasAuthority
□ 开火表现本地预测，扣弹 + 伤害走服务器
```

**提前知道的坑：**

```text
· 客户端 SpawnActor 出来的东西不会自动复制
· 客户端改属性会被服务器下一帧覆盖
· SimulatedProxy 上的 GE 不执行 → 必须用 Cue
· Widget 在客户端、数据在服务器 → 只能靠属性复制拿
· PIE 单人测试暴露不了任何网络问题 → 必须开 2 人
```

## 6-N.4 面试时能讲的七条

```text
① 为什么用权威服务器而不是客户端权威
② COND_ 有哪些，什么时候用哪个
③ 客户端预测解决什么问题，代价是什么
④ GAS 三种 ReplicationMode 的区别，为什么 Mixed 是玩家常用
⑤ 为什么 GE 对 SimulatedProxy 不复制，要用 GameplayCue
⑥ 200ms 延迟下哪些要预测、哪些不能
⑦ 你踩过的具体坑 ← 这条区分"看过文档"和"做过"
```

## 6-N.5 平行任务：算法复健

> 已有 419 题（111 易 / 284 中 / 24 难），超过 98.7%，但半年没刷。

**复健方案（4 周，每天 40~60 分钟）：**

```text
每周 3~4 次，每次 2 题，限时 25 分钟
每周 1 次白板模拟（纸笔 / 关 IDE 补全）
```

**优先复习（按遗忘速度）：**

```text
① 动态规划（状态定义、背包、LIS、区间 DP）
② 图论（拓扑排序、并查集、Dijkstra）
③ 二分答案
④ 滑动窗口 / 双指针
⑤ 单调栈 / 单调队列
⑥ 树的非递归遍历
⑦ 堆 / TopK
⑧ 前缀和 / 差分
```

**不熟的挑 20~30 题重做，比重刷 419 题高效。**

---

# 附录 A：蓝图结构规范

> 目的：为后期转 C++ 铺路。**乱堆的蓝图转 C++ 等于重写。**

- [x] **少用关卡蓝图**，逻辑放 Actor / Component
- [x] **一个功能一个组件**
- [x] 用 **事件广播** 解耦，UI 和逻辑不要互相持有引用
- [~] 用 **接口** 通信，不用到处 Cast
- [x] 蓝图只做「连线和配置」，复杂计算留给 C++

**命名规范**：

| 前缀 | 类型 | 本项目现有 |
|---|---|---|
| `BP_` | 蓝图类 | `BP_Player` `BP_EnemyBase` `BP_GunBase` `BP_EnemySpawnPoint` |
| `WBP_` | UMG 控件 | `WBP_EnemyHealthBar` `WBP_MainUI` |
| `DA_` | DataAsset | `DA_Enemy_Melee` `DA_Enemy_Ranged` `DA_Weapon_*` |
| `DT_` | DataTable | — |
| `IA_` / `IMC_` | 输入 | `IA_Fire` `IA_Reload` `IA_Weapon1` `IA_Weapon2` |
| `E_` | 枚举 | `E_EnemyType` |
| **`AS_`** | **AttributeSet** | `AS_RushBattle`（C++） |
| **`GA_`** | **GameplayAbility** | `GA_Fire` `GA_Reload` |
| **`GE_`** | **GameplayEffect** | `GE_Damage` `GE_FireCooldown` `GE_InitStats` |
| `AIC_` | AI 控制器 | `AIC_Enemy` |
| `BB_` | Blackboard | `BB_Enemy` |
| `BT_` | Behavior Tree | `BT_Enemy_Melee` `BT_Enemy_Ranged` |
| `BTT_` / `BTD_` / `BTS_` | BT 任务 / 装饰器 / 服务 | `BTT_MeleeAttack` `BTT_RangedAttack` `BTS_UpdateCombatRange` |

**已知的命名欠账**：见 7.1。

---

# 附录 B：C++ 与蓝图的边界

**已经确立的分工：**

| 写 C++ | 写蓝图 |
|---|---|
| `UAttributeSet`（虚函数 + 宏只有 C++ 能用） | `UGameplayAbility`（逻辑调度） |
| 引擎没给蓝图开口子的部分（`InitAbilityActorInfo`、`AddSpawnedAttribute`） | UI、特效 |
| 性能敏感代码（以后） | 配置、关卡事件 |

**判断法则**：

> **C++ 只负责"引擎机制没给蓝图开的口子"，玩法逻辑尽量留蓝图。**

**实践记录（2026-10 接入 GAS 时踩的）**：

- 转 C++ 入口：`工具 → New C++ Class`
- `Build.cs` 必须加 `GameplayAbilities` / `GameplayTags` / `GameplayTasks`
- **改完 `Build.cs` 必须重新生成项目文件**（右键 `.uproject` → Generate Visual Studio project files），否则 VS 满屏红波浪线
- `.cpp` 里 include 自己的头文件用**裸文件名**，写全路径会报 `C1083`
- C++ 里 `CreateDefaultSubobject` 的 AttributeSet **会自动注册**（`InitializeComponent` 扫描 Owner 子对象）
- `InitAbilityActorInfo` 也会自动调（`Owner, Owner`）—— **但 ASC 挂 PlayerState 时 Avatar 会错，必须手动重设**

**什么该转 C++，什么留蓝图**：

| 留蓝图 | 转 C++ |
|---|---|
| UI | 核心玩法逻辑 |
| 特效 | 性能敏感代码 |
| 配置 | 需要复用的系统 |
| 关卡事件 | 数据结构和算法 |
| 原型验证 | |

---

# 附录 C：静默失败清单

> **UE 里最耗时的 bug：不报错、不中断，只是行为不对。**
> 排查必须看 `输出日志 (Output Log)`，不能只看画面。

## 蓝图 / 引擎层

| # | 类型 | 表现 | 怎么防 |
|---|---|---|---|
| 1 | `Cast` 失败 | 后面整条链不执行 | 接 `Cast Failed` 打印 |
| 2 | **派发器参数没接** | 广播出去的是 `null` / `0` | 接收方打印参数的显示名 |
| 3 | **空引用读取** | **只有日志一行红字，游戏照跑** | 出问题先看日志 |
| 4 | **绑定 ≠ 立即执行一次** | 数据对，但 UI 要等下一次广播 | 「切换当前对象」后手动刷一次 |
| 5 | **`BlackboardKeySelector` 未设** | 黑板写入静默失败 | 改用 `Get Blackboard` + 名字字符串 |

## GAS 层（2026-10 踩的）

| # | 坑 | 表现 | 解法 |
|---|---|---|---|
| 6 | **`Give Ability And Activate Once` 拒绝 `Local Only`** | 返回空 Handle，只打一条 Error | 用 `Give Ability` + `Try Activate Ability` |
| 7 | **冷却 GE 不授予 Tag** | **冷却完全无效** | 加 `Target Tags Gameplay Effect Component`（5.3 后标签搬到这里） |
| 8 | **`SetByCaller` 用错节点** | Modifier 被静默跳过，不扣血 | 必须用 **`Assign Tag Set By Caller Magnitude`**（引脚 `Data Tag`），不是 `Data Name` 那个 |
| 9 | **`Delay` 不可打断** | 技能取消后回调仍执行 | 用 `AbilityTask_WaitDelay` |
| 10 | **`InstancedPerExecution` 下靠"技能已激活"挡重复** | 挡不住 | 每次激活是新实例，**必须用 `Activation Owned Tags` + `Activation Blocked Tags`** |
| 11 | **`Make Outgoing Spec` 的目标忘了接** | 默认是 `self`（不是 ASC）→ 静默失败 | 用攻击者的 ASC |
| 12 | **`PreAttributeChange` 拦不住 GameplayEffect** | Health 扣成负数，UI 显示 `-66/100` | GE 改的是 Aggregator，**不经过 `Set`** → `PreAttributeChange` 不跑。必须在 `PostGameplayEffectExecute` 里 `SetXxx(Clamp(GetXxx(), 0, GetMaxXxx()))` 补一次 |
| 13 | **改了 C++ 但没重新编译** | 代码明明改了，行为一点没变 | 关编辑器 → 删 `Binaries/` `Intermediate/` → 生成项目文件 → **重新生成**。编辑器开着时链接会 `LNK1104` 失败，但 VS 可能只给个警告 |

---

# 附录 D：第三方资源与版本控制

| 项 | 规则 |
|---|---|
| 仓库 | GitHub 私有 |
| 二进制资产 | Git LFS（`.uasset` / `.umap` / 模型 / 贴图 / 音频） |
| 缓存目录 | `Saved/` `Intermediate/` `DerivedDataCache/` `Binaries/` 已忽略 |
| **第三方资源** | **不进版本控制**（授权 + 体积），本地保留 |
| 已排除 | `Content/Free_Sounds_Pack/` `Content/M1911/` `Content/Fab/` `Content/SamuraiSword/` `Content/Assets/` |
| 开发日志 | `Docs/DevLog/`，按日期，模板 `_TEMPLATE.md` |

**提交规范**：
```
类型: 一句话说清做了什么
feat / fix / refactor / perf / docs / chore
```
> **`perf` 提交必须带数字**（如 `Game 线程 18ms → 9ms`）——阶段五的优化履历靠它。

**提交前必看**：
```bash
git status          # 确认没有 Content/Assets/ 的东西混进来
```

---

# 附录 E：项目结构（2026-10-22 快照）

> **这是"现在真实存在的东西"，不是计划。**
> 每完成一项大改动就更新一次这个附录。

## E.1 C++ 层（`Source/RushBattle/`）

### 目录结构（2026-11 现状，待重组）

```
Source/RushBattle/
├── RushBattle.h / .cpp / RushBattle.Build.cs
└── GameplayAbilitySystem/          ← 名字偏窄，以后按功能域重组
    ├── MyAttributeSet.h / .cpp
    ├── ResourceSet.h / .cpp
    ├── Character/
    │   └── RushBattleCharacter.h / .cpp
    ├── Weapon/
    │   └── WeaponBase.h / .cpp
    ├── Component/
    │   └── TrinketComponent.h / .cpp
    └── DataAsset/
        ├── TrinketDataAsset.h / .cpp
        └── TrinketPoolDataAsset.h / .cpp
```

**计划重组成**：`Character/` · `AbilitySystem/AttributeSet/` · `Weapon/` · `Trinket/` · `Core/`

### `ARushBattleCharacter : ACharacter, IAbilitySystemInterface`

**玩家和敌人的共同基类。**

```cpp
// 组件（构造函数里 CreateDefaultSubobject）
UAbilitySystemComponent*  AbilitySystemComponent;
UMyAttributeSet*          AttributeSet;        // 自动注册，不需要 Init Stats

// 配置（Class Defaults 里填）
TArray<TSubclassOf<UGameplayAbility>> StartingAbilities;
FCharacterAttributes                  InitialAttributes;
    // { MaxHealth, Health, Speed, MaxSpeed }

// 函数
GrantAbilities(Abilities)          → BeginPlay 自动调用，批量 GiveAbility
RemoveAbility(Handles)
GetAbilitySystemComponent()        → 接口实现
ApplyInitialAttributes()           → 直设属性，不走 GE
EffectToSelfByCaller(              → 通用 GE 施加
    EffectClass, DataTag, Magnitude, Level)
DealDamageTo(                      → 对别人造成伤害，记录 LastDamageInstigator
    Target, EffectClass, DataTag, Magnitude, Causer)
NotifyKilledEnemy(Victim)          → 广播 OnKilledEnemy
```

**`BeginPlay` 自动做**：`GrantAbilities(StartingAbilities)`。

### 属性集：**已拆成两个**（2026-10-26）

```cpp
// ① 基础集 —— 玩家和敌人都挂（C++ CreateDefaultSubobject，自动注册）
UMyAttributeSet : UAttributeSet
    Health / MaxHealth
    Speed  / MaxSpeed          ← 目前空转（没接到 MaxWalkSpeed）

    PreAttributeChange()        ← clamp，只管「手动 Set」这条路
    PostGameplayEffectExecute() ← clamp，管 GameplayEffect 这条路（两个都要写）

// ② 资源集 —— 只挂玩家（BP_Player 里 Init Stats 创建，敌人不调）
UResourceSet : UAttributeSet
    Ammo / MaxAmmo / Energy / MaxEnergy / Money
    HealthPoint / MaxHealthPoint
    AmmoPoint   / MaxAmmoPoint
    EnergyPoint / MaxEnergyPoint

    // 2026-11 新增：饰品/词条可改的倍率
    DamageMultiplier / FireRateMultiplier / ReloadSpeedMultiplier
    CritChanceBonus  / CritMultiplierBonus

    **不做复制**（没有 GetLifetimeReplicatedProps）
    默认值写在构造函数里 —— 蓝图零节点
```

**为什么拆**：11/15 个属性只有玩家用，敌人身上带一堆死字段语义错误、调试时噪音大。

**为什么不新建 Character 子类**：蓝图不能给 Actor 加非组件子对象，但 **`Init Stats` 可以从蓝图调用**，内部 `NewObject + AddSpawnedAttribute` —— 一行解决。

**读取方式不变**：`Get Gameplay Attribute Value(Actor, UResourceSet.Ammo)` 会遍历所有 `SpawnedAttributes`，不需要任何指针。

### `AWeaponBase : AActor`（2026-11）

**武器的 C++ 基类。`BP_GunBase` 已重新父类到它。**

```cpp
// 配置（Class Defaults）
TArray<TSubclassOf<UGameplayAbility>> WeaponAbilities;   // 这把武器提供的能力
TObjectPtr<UPrimaryDataAsset>         WeaponData;        // 数据资产（之后可换 UWeaponData）

// 运行时
TArray<FGameplayAbilitySpecHandle> GrantedAbilityHandles;

GrantAbilitiesToOwner()     // 去重：ASC 上已有同类 GA 就跳过
RemoveAbilitiesFromOwner()  // 按记录下来的 handle 逐个 ClearAbility

// 蓝图可重写的钩子（BlueprintNativeEvent）
EquipWeapon() / UnequipWeapon()
```

**换武器顺序必须**：旧武器 `RemoveAbilitiesFromOwner()` → 新武器 `GrantAbilitiesToOwner()`。

**`InitWeapon` 改成显式调用**（由生成方在 `SpawnActor` 后调），去掉了原来"等一帧 Delay"的补丁。

### 饰品系统（2026-11，进行中）

```cpp
UTrinketDataAsset : UPrimaryDataAsset
    DisplayName / Description / Icon
    Rarity (ETrinketRarity: White / Blue / Purple / Gold)
    Weight / Category
    EffectToApply (TSubclassOf<UGameplayEffect>)     // 必须是 Infinite

UTrinketPoolDataAsset : UPrimaryDataAsset
    TArray<TObjectPtr<UTrinketDataAsset>> TrinketPool   // 注意：TObjectPtr 不是 TSubclassOf
    Roll(Count) / RollOne()                             // ⬜ 待实现

UTrinketComponent : UActorComponent（挂 BP_Player）
    MaxSlots = 6 / TrinketPool / EquippedTrinkets
    EquipTrinket / ReplaceTrinket / RemoveTrinket / ClearAllTrinkets
    GetSlotsCount / HasEmptySlot
    事件 OnTrinketEquipped / OnTrinketRemoved
```

**关键坑**：GE 的 `Duration Policy` 必须是 `Infinite`。`Instant` 的 GE 施加后不产生 `ActiveGameplayEffect`，`ApplyGameplayEffectSpecToSelf` 返回**无效 handle** → 属性变了但撤不掉，表现为"清空没效果"。

## E.2 蓝图继承树

```
ACharacter
└── ARushBattleCharacter (C++)
    ├── BP_Player
    └── BP_EnemyBase
        ├── BP_Enemy_Melee        空手 · 近战
        ├── BP_Enemy_Ranged       持 BP_GunBase · 远程
        ├── BP_Enemy_Health       ⚠️ 测试用，待删
        ├── BP_Enemy_Ammo         ⚠️ 测试用，待删
        └── BP_Enemy_Energy       ⚠️ 测试用，待删

AActor
└── BP_GunBase                    武器（独立 Actor，挂到角色上）
```

### `BP_EnemyBase` 的变量

| 变量 | 类型 | 作用 |
|---|---|---|
| `CurrentWeapon` | `BP_GunBase` | 近战敌人为**空** |
| `CurrentEnemyData` | `BP_EnemyData` | 行为参数 + 血量 |
| `EnemyTag` | `E_EnemyTag` | **打算用来决定掉什么资源，目前没人读** |

### `BP_EnemyBase` 的函数

```
Init()                    初始化（血量 + 血条）
UpdateHealthBar()
WaitForAttributeChanged() 注册属性监听
PlayHurtFeedback()        受击反馈入口
```

## E.3 数据资产与枚举

```
BP_WeaponData (PrimaryDataAsset) → DA_Pistol / DA_Rifle / DA_Shotgun

BP_EnemyData  (PrimaryDataAsset) → DA_Enemy_Melee / DA_Enemy_Ranged
                                   DA_Enemy_Test ⚠️ 测试用
    字段：MaxHealth / AttackDamage / AttackRange / AttackCooldown / ...

E_EnemyTag → Health / Ammo / Energy / Money      （资源类型）
```

## E.4 GAS 资产

```
GameplayAbility
    GA_Fire                   开火（射速 = 冷却 GE）
    GA_Reload                 换弹（AbilityTask_WaitDelay）

GameplayEffect
    GE_Damage                 Instant + SetByCaller(Data.Damage)
    GE_FireCooldown           Duration + Target Tags(Cooldown.Fire)
    GE_InitStats              Instant + SetByCaller(Data.MaxHealth)
```

**GameplayTag**（`Config/DefaultGameplayTags.ini`）：

```
Ability.Fire / Ability.Reload / Ability.Test
Cooldown.Fire / Cooldown.Reload
Data.Damage / Data.MaxHealth
State.Firing / State.Reloading
```

## E.5 敌人 AI

```
AIC_Enemy                    行为树控制器
BB_Enemy                     黑板

BT_Enemy_Melee  → BTT_MeleeAttack
BT_Enemy_Ranged → BTT_RangedAttack
                  ├─ BTS_UpdateCombatRange    每 0.3s 刷新目标/距离
                  └─ Start Fire / Stop Fire → BP_GunBase
```

敌人攻击**已走 GAS**：Task 内施加 `GE_Damage`，不再用 `Apply Damage`。

## E.6 输入 / UI / 其它

```
输入
    IMC_Game
    IA_Move / Look / Fire / Jump / Sprint / Slide / Reload
    IA_Weapon_1 / IA_Weapon_2 / IA_NextWeapon

UI
    WBP_MainUI                 主界面（HUD）
    WBP_EnemyHealthBar         敌人头顶血条

场景
    SA_EnemySpawn3D            刷怪点

BP_GameMode   ⚠️ 临时刷怪器，待删
    ├── Enemies : Array<Actor>
    ├── EnemyLimitCount : int
    ├── BeginPlay → Set Timer(2s, Loop) → SpawnEnemy
    ├── HandleEnemyDeath(Dead Actor) → Remove from Enemies
    ├── Tick → Print Enemies.Length      ← 调试
    └── RegisterEnemy / SpawnEnemy
```

## E.7 三条核心数据流

### ① 开火

```
IA_Fire（BP_Player）
    → Try Activate Ability( GA_Fire )
        → CanFire()?               （冷却 Tag + 弹药）
        → PerformShot()            （BP_GunBase）
            → 射线检测
            → CalculateFinalDamage()
            → 目标 ASC → ApplyEffectToSelfByCaller( GE_Damage, Data.Damage, -伤害 )
```

### ② 受伤 / 死亡

```
GE_Damage 施加
    → Health 属性下降
    → Wait for Attribute Changed(Health) 触发
        → UpdateHealthBar()
        → Branch(NewValue <= 0)
            → 死亡流程
```

### ③ 敌人攻击

```
AIC_Enemy → 行为树
    → BTT_MeleeAttack / BTT_RangedAttack
        → 目标 ASC → ApplyEffectToSelfByCaller( GE_Damage, Data.Damage, -AttackDamage )
```

## E.8 属性初始化：两条路并存（各自合理）

| | 玩家 | 敌人 |
|---|---|---|
| 数据源 | `InitialAttributes`（Class Defaults） | `CurrentEnemyData.MaxHealth`（DataAsset） |
| 调用 | `ApplyInitialAttributes()` | `ApplyEffectToSelfByCaller(GE_InitStats, Data.MaxHealth, …)` |
| 方式 | 直接 `SetMaxHealth` | 走 GE |

**为什么合理**：玩家只有一个 → 蓝图里填最直接；敌人有多种 → 集中在 DataAsset 配置；敌走 GE → 以后能在初始化时挂 GameplayCue。

## E.9 当前缺口

> **2026-11 更新**：原来的 🔴 P0 三条（Ammo/Energy/Money 不存在、EnemyTag 没人读、Ammo 在武器上）**已全部解决**。
> 现在的缺口换成了"饰品掉落"和"肉鸽循环"。

### 🟢 已解决（保留记录）

| 原问题 | 现状 |
|---|---|
| `Ammo` / `Energy` / `Money` 属性不存在 | ✅ 已加到 `UResourceSet` |
| `EnemyTag` 没有任何逻辑读它 | ✅ `OnKilledEnemy` → `EnemyTag` → 加资源点 |
| Ammo 在 `BP_GunBase` 上 | ✅ 已迁到 `UResourceSet` |

### ✅ 已解决：饰品掉落链路（保留记录）

| 原缺口 | 现状 |
|---|---|
| 没有 `Roll` / `RollOne` | ✅ `UTrinketPoolDataAsset` 已实现 |
| 没有掉落表 | ✅ `ULootTableDataAsset` |
| 没有地面掉落物 | ✅ `ATrinketPickup` + `ULootSubSystem` |
| 没有触发点 | ✅ 敌人死亡 35% 掉落 |

### ✅ 已解决：UI 系统重做（保留记录）

| 原缺口 | 现状 |
|---|---|
| `WBP_MainUI` 巨型 Widget | ✅ 拆成 `WBP_HUD` + 5 个部件 |
| 没有 PlayerController 管理 HUD | ✅ `BP_RushBattlePlayerController` |
| 没有饰品栏 | ✅ `WBP_TrinketBar`（6 槽 + 事件驱动） |
| 没有资源点显示 | ✅ `WBP_Gem` + `WBP_GemRow` |

### 🔴 当前 P0：一局没有边界

| # | 缺口 |
|---|---|
| 1 | 没有波次系统 → 敌人一直刷，没有"第几波"的概念 |
| 2 | 没有通关条件 → 不知道什么时候算赢 |
| 3 | 没有死亡结算 / 重开 → 一局无法结束 |
| 4 | 没有暂停菜单 |

**详见第 5 项（波次）+ 第 9 项（关卡流程）+ 10.3.6（弹窗层）。**

### 🟡 P1：待清理

| # | 项目 | 备注 |
|---|---|---|
| 5 | `BP_GameMode` 的刷怪套件 | **删之前先搜 `HandleEnemyDeath` 有没有人调** |
| 6 | `BP_Enemy_Health/Ammo/Energy` | 测试用，功能接完就能删 |
| 7 | `DA_Enemy_Test` | 同上 |
| 8 | `Content/Code` 文件夹结构 | 按功能域重组，分批移动 + Fix Up Redirectors |
| 9 | `Config/DefaultEngine.ini` 的 `CoreRedirects` | 迁移稳定后可删（Tinket → Trinket 残留） |
| 10 | 测试关卡太重（160K 三角形） | 需要一个干净的空场景做压测基线 |
| 11 | 旧的 `WBP_MainUI` | UI 迁完后删掉 |

### 🟢 P2：设计上以后要处理

| # | 项目 | 什么时候 |
|---|---|---|
| 12 | `CurrentWeapon : BP_GunBase` 类型过窄 | 加近战 / 能量武器时 |
| 13 | `Speed` / `MaxSpeed` 空转 | 做减速 / Buff 时接到 `MaxWalkSpeed` |
| 14 | 三层数值模型的第三层（全局倍率） | 做"模式难度 / 角色天赋"时 |
| 15 | `UWeaponData`（C++ 数据类） | 武器字段超过 15 个 / 要做武器改装时 |
| 16 | 6.6 投掷 / 锁定攻击 | 设计定了以后 |
| 17 | `MaxXxx` 降低时不 clamp 当前值 | 做第一个"改变上限"的负面饰品时 |
| 9 | `UMyAttributeSet` 的复制代码 | 随时可精简（单机不需要） |
| 10 | `GE_InitStats` 只设了 Health，没设 Speed | 敌人要用 Speed 属性时补 |

## E.10 一句话

> **战斗地基完整，GAS 迁移完成，数据驱动成型。**
> **但「敌人类型 ↔ 资源」这个核心玩法，卡在「属性不存在」这一步 —— 一点都还没开始。**
