# Seed Oracle v0.115.0 兼容性核查

核查日期为 2026-12-12。游戏安装目录的 `release_info.json` 为 v0.115.0，commit `5b7e59a8`，主程序集哈希 `241414375`。

## 适配结论

- `SeedOracle.json` 的 `min_game_version=0.114.0` 可以覆盖 v0.115.0，最低版本无需提高。
- 当前运行时使用 RitsuLib `0.6.19` 的 `compat/0.114.0` 分支、Random Foreseer `0.19.0` 的 v0.115.0 变体和 Combat Solver `1.1.0`。
- 这次更新未发现需要修改 Seed Oracle 源码、补丁目标或依赖最低版本的内容变化。

## 构建与加载

使用当前游戏程序集和依赖执行 Release 构建：

```powershell
dotnet build .\SeedOracle.csproj -c Release --no-restore `
  -p:Sts2Dir='D:\SteamLibrary\steamapps\common\Slay the Spire 2' `
  -p:RitsuLibDir='D:\SteamLibrary\steamapps\workshop\content\2868840\3747602295' `
  -p:RitsuLibReferenceTarget='0.114.0' `
  -p:RandomForeseerDir='D:\SteamLibrary\steamapps\workshop\content\2868840\3747531952\lib\0.19.0' `
  -p:CopyModOnBuild=false
```

构建结果为 0 个警告、0 个错误。隔离 headless 自检确认四个 Mod 均完成初始化，Seed Oracle 版本为 `0.1.66`，Random Foreseer 选中 v0.115.0 变体，RitsuLib 主机版本为 v0.115.0，兼容分支为 0.114.0。

## 回归结果

- RitsuLib 补丁：745 applied、1 optional ignored、0 failed；其余设置、内容资产、角色资产、内容注册、持久化和解锁补丁均为 0 failed。
- Combat Solver 补丁：42 applied、0 ignored、0 failed。
- Seed Oracle 当前报告中的影子隔离、路线性能、准确性、宝箱、极速商店、规划面板和 UI 生命周期回归均为 PASS。
- 极速商店 20 类商品 parity、512 条混合随机流原生回放和规划战斗模拟均通过。
- 事件审计：`ok=118 degraded=14 nondeterministic=0 failed=0`。
- 规划战斗模拟：3 个样本全部 `Succeeded`，状态往返和真实跑局状态保持不变。

本次核查使用 headless 隔离运行，未替代玩家重启游戏后的可见界面验收。
