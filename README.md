Litematica
==============
Litematica is a client-side Minecraft mod using LiteLoader.
It is more or less a re-creation of or a substitute for [Schematica](https://minecraft.curseforge.com/projects/schematica),
for players who don't want to have Forge installed.
For compiled builds (= downloads), see http://minecraft.curseforge.com/projects/litematica

## MRQ 修复

本分支基于上游代码进行了以下 bug 修复和安全性改进：

### 严重修复
- **getSchematicWorld() NPE**: `WorldUtils.java` 4 处、`SchematicUtils.java` 1 处添加空值检查，防止蓝图世界为 null 时崩溃
- **Y 轴边界检查**: `SchematicPlacingUtils.placeBlocksWithinChunk()` 添加 Y 轴范围验证，防止非标准尺寸蓝图导致数组越界
- **NBT 标签校验**: `LitematicaSchematic.readFromNBT()` 在读取 Metadata/Regions 前检查标签类型

### 并发安全
- `ChunkRendererSchematicVbo`: `schematicWorldView`/`clientWorldView` 添加 `volatile` 修饰，防止工作线程替换引用时渲染线程看到半构造对象
- `MaterialCache`: `IdentityHashMap` 改为 `Collections.synchronizedMap()`，防止多线程读写数据损坏
- `ChunkCacheSchematic`: `chunkArray[][]` 添加空值检查，防止渲染边缘区块时 NPE

### 其他修复
- `LitematicaSchematic.writeToFile()` 和 `WorldUtils` 中 FileOutputStream 改为 try-with-resources
- `SchematicVerifier.getMapForMismatchType()` 默认分支添加日志
- `build.gradle`: 移除已废弃的 `sourceSourceSets` 配置，Loom 版本适配

Compiling
=========
* Clone the repository
* Open a command prompt/terminal to the repository directory
* run 'gradlew build'
* The built jar file will be in build/libs/