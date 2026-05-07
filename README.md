# Litematica — 蓝图模组

**版本**: 0.15.6 | **Minecraft**: 1.20.1 Fabric | **Java**: 17

Litematica 是一个客户端 Minecraft 模组，是 [Schematica](https://minecraft.curseforge.com/projects/schematica) 的精神续作。核心功能是将建筑"蓝图"（Schematic）以半透明全息投影方式渲染在游戏世界中，引导玩家逐块建造。同时提供材料列表、建造验证等辅助功能。

---

## 目录

- [功能详解](#功能详解)
  - [1. 蓝图系统](#1-蓝图系统)
  - [2. 区域选择](#2-区域选择)
  - [3. 蓝图放置](#3-蓝图放置)
  - [4. 粘贴方式](#4-粘贴方式)
  - [5. 材料列表](#5-材料列表)
  - [6. 验证器](#6-验证器)
  - [7. 渲染系统](#7-渲染系统)
  - [8. 工具模式](#8-工具模式)
  - [9. Easy Place（简易放置）](#9-easy-place简易放置)
  - [10. 重建模式](#10-重建模式)
  - [11. 任务调度](#11-任务调度)
  - [12. 配置与快捷键](#12-配置与快捷键)
- [使用方法](#使用方法)
- [编译与安装](#编译与安装)
- [已知限制](#已知限制)
- [MRQ 分支改进](#mrq-分支改进)
- [与原版的区别](#与原版的区别)
- [许可证](#许可证)

---

## 功能详解

### 1. 蓝图系统

**支持的文件格式**:

| 格式 | 扩展名 | 版本范围 | 说明 |
|------|--------|---------|------|
| Litematica 原生 | `.litematic` | v1–v6 | 方块调色板、方块实体、实体数据完整保存 |
| Sponge 兼容 | `.schem` | v1–v3 | 从 WorldEdit/Sponge 导出的蓝图 |
| 原版结构 | `.nbt` | — | 结构方块导出的文件 |

**蓝图操作**:
- **创建**: 基于区域选择扫描世界 → 保存为 `.litematic`
- **加载**: 从文件系统加载到内存（`SchematicHolder` 管理）
- **保存选项**: 可过滤"仅可见方块"、忽略实体
- **元数据**: 名称、作者、时间戳、子区域数量、总方块数
- **格式转换**: 支持 Litematica ↔ Sponge 双向转换
- **旧版升级**: 自动转换 1.12 → 1.13+ 方块状态

### 2. 区域选择

**两种模式**:

| 模式 | 特点 | 适用场景 |
|------|------|---------|
| 普通（Normal） | 多子区域盒子，每个可单独命名 | 复杂建筑 |
| 简单（Simple） | 单盒子快速选择 | 快速操作 |

**选择编辑**:
- **抓取（Grab）**: 鼠标拖拽移动角点或整个盒子
- **微调（Nudge）**: 方向键逐个方块微调
- **扩展（Expand/Cuboid）**: 点击添加位置扩展范围
- 射线追踪定位选择盒、角点、原点

### 3. 蓝图放置

将蓝图定位到游戏世界中的具体位置。

**放置属性**:
| 属性 | 说明 |
|------|------|
| 原点（Origin） | 蓝图在世界中的锚点坐标 |
| 旋转（Rotation） | 0°/90°/180°/270° |
| 镜像（Mirror） | 无/左右/前后 |
| 子区域偏移 | 每个子区域可单独设置位移/旋转/镜像 |
| 锁定 | 防止意外移动 |

**替换模式（Replace Behavior）**:
- **ALL**: 全部替换（空气也会覆盖已有方块）
- **NONE**: 不替换已有方块
- **WITH_NON_AIR**: 只替换空气为方块，不删除已有方块

### 4. 粘贴方式

| 方式 | 适用场景 | 说明 |
|------|---------|------|
| **直接粘贴（Direct）** | 单人游戏 | 直接访问世界数据，最快，完整 NBT 恢复 |
| **命令粘贴（Command）** | 服务器 | 发送 `/setblock`/`/fill` 命令 |
| **mcfunction 导出** | 不写入世界 | 生成命令函数文件 |

**命令粘贴进阶配置**: 命令频率限制、是否使用 `/fill` 合并、NBT 恢复策略（Place & Data Modify / Clone / Teleport & Place）、方块实体/实体/物品栏分别控制。

### 5. 材料列表

- 基于蓝图或放置生成所需材料清单
- 基于区域选择分析已有/缺失方块
- 支持按总数/名称/缺失数量排序
- 过滤：隐藏已有、按类型（全部/缺失/错误）
- 忽略方块状态（只看类型不区分朝向）
- 从物品栏/箱子实时计算已有数量
- HUD 屏幕显示和 GUI 内置显示

### 6. 验证器

对比蓝图与实际建造的差异：

| 不匹配类型 | 颜色 | 说明 |
|----------|------|------|
| 缺少（Missing） | 蓝色 | 蓝图有，世界无 |
| 多余（Extra） | 粉色 | 世界有，蓝图无 |
| 错误类型（Wrong Block） | 红色 | 方块类型不同 |
| 错误状态（Wrong State） | 橙色 | 类型同但状态不同 |

支持分层验证、结果排序、忽略特定不匹配、错误标记在世界中高亮渲染。

### 7. 渲染系统

**方块渲染**:
- 完整模型渲染 + 半透明"鬼影"模式
- 穿透渲染（水下/雪地建造可见）
- 按渲染层（Solid/Cutout/Translucent）分通道

**覆盖层渲染**:
- 缺失/多余/错误类型/错误状态 四色叠加
- 轮廓线 / 填充面 / 模型顶点 三种模式
- 透墙显示、线宽可调、各类型独立开关

**其他渲染**: 选择框渲染、Info HUD（材料列表/验证结果显示）、Tool HUD（工具操作提示）。

### 8. 工具模式

使用配置的工具物品（默认木棍），共 9 种模式：

| 模式 | 功能 |
|------|------|
| 区域选择（Area Selection） | 创建/编辑选择区域 |
| 蓝图放置（Schematic Placement） | 管理放置位置 |
| 填充（Fill） | 区域内方块填充（创造） |
| 替换（Replace Block） | 区域内方块替换 |
| 粘贴示意图（Paste） | 将蓝图粘贴到世界 |
| 网格粘贴（Grid Paste） | 网格化批量粘贴 |
| 移动（Move） | 移动世界区域 |
| 删除（Delete） | 删除区域内方块 |
| 重建（Rebuild） | 编辑示意图中方块 |

### 9. Easy Place（简易放置）

启用后，右键示意图位置自动放置正确方块：
- 自动从物品栏/快捷栏找到正确方块
- 支持长按连续放置
- 多服务器协议兼容（Auto/V3/V2/Slab Only/None）
- 放置间隔控制
- 快速选取（Pick Block）：看示意图方块自动切换手中物品

### 10. 重建模式

在世界中直接编辑示意图方块：
- 破坏示意图方块（单个/序列/全部相同）
- 放置方块到示意图位置
- 替换方块（保留属性/全部替换/方向替换）
- 彩色叠加层指示不同操作类型

### 11. 任务调度

双调度器（Client + Server）管理耗时操作。支持多种任务：粘贴（直接/命令/mcfunction）、填充、删除、方块计数、保存。可配置执行间隔和每 tick 任务上限。

### 12. 配置与快捷键

5 大配置分类：通用（Generic）、视觉效果（Visuals）、信息叠加（InfoOverlays）、颜色（Colors）、快捷键（Hotkeys）。所有快捷键可自定义。

---

## 使用方法

1. **获取蓝图**: 从网上下载 `.litematic` 或 `.schem` 文件，放入 `.minecraft/schematics/` 目录
2. **加载蓝图**: 按 `M` → "Schematic Manager" → 浏览并加载
3. **创建放置**: 在 Schematic Manager 中选择蓝图 → "Create Placement"
4. **定位放置**: 使用工具模式调整放置的原点、旋转、镜像
5. **开始建造**: 开启渲染，按全息投影引导逐块建造
6. **验证**: 使用验证器检查建造是否正确

**默认快捷键**:
- `M`: 打开 Litematica 菜单
- `M + C`: 打开配置界面
- `M + S`: 切换示意图渲染

---

## 编译与安装

```bash
git clone https://github.com/marongqiang/litematica_MRQ.git
cd litematica_MRQ
./gradlew build
# 编译产物位于 build/libs/
```

**依赖**: malilib 0.16.0+, Fabric Loader 0.14.21+, Fabric API

---

## 已知限制

- Easy Place 在部分服务器上需要 Carpet 模组支持精确放置协议
- 极大蓝图（>1000万方块）的材料列表和验证可能消耗较多内存
- 蓝图渲染的可见性受客户端渲染距离限制
- 命令粘贴模式在高延迟服务器上速度较慢

---

## MRQ 分支改进

### 严重修复
| 问题 | 位置 | 修复内容 |
|------|------|---------|
| `getSchematicWorld()` NPE | `WorldUtils.java` 4处 + `SchematicUtils.java` 1处 | 添加空值检查，防止蓝图世界为 null 时崩溃 |
| Y 轴边界缺失 | `SchematicPlacingUtils.java` | 添加 Y 轴范围验证 |
| NBT 标签未校验 | `LitematicaSchematic.java` | 读取 Metadata/Regions 前检查类型 |
| `chunkArray` 空值 | `ChunkCacheSchematic.java` | 渲染边缘区块时防止 NPE |
| 文件写入非原子 | `LitematicaSchematic.java` | FileOutputStream → try-with-resources |

### 并发安全
| 组件 | 修复 |
|------|------|
| `ChunkRendererSchematicVbo` | `schematicWorldView`/`clientWorldView` 添加 `volatile` |
| `MaterialCache` | `IdentityHashMap` → `Collections.synchronizedMap()` |
| `SchematicVerifier` | `getMapForMismatchType` 默认分支日志 |

### 构建修复
- `build.gradle`: 移除已废弃的 `sourceSourceSets`，Loom 版本适配

---

## 与原版的区别

| 方面 | 原版 masa/litematica | MRQ 分支 |
|------|---------------------|---------|
| NPE 防护 | 多处未检查 null | 5 处关键 null 检查 |
| 并发安全 | 无保护 | volatile + synchronizedMap |
| NBT 校验 | 缺少类型检查 | 类型验证 + 缺省处理 |
| Y 轴边界 | 未验证 | 完整 XYZ 边界检查 |
| 构建系统 | Loom 1.4 + 废弃配置 | Loom 1.2 兼容 |
| 文件操作 | 手动 close | try-with-resources |

---

## 许可证

LGPL-3.0

---

## 相关链接

- [malilib MRQ](https://github.com/marongqiang/malilib_MRQ)（必要依赖）
- [MiniHUD MRQ](https://github.com/marongqiang/minihud_MRQ)
- [Tweakeroo MRQ](https://github.com/marongqiang/tweakeroo_MRQ)
