# 共享工程约束

按项目类型和当前改动范围读取对应分类入口。范围重叠时同时遵守，分类入口再指向具体规则文件；不要加载无关类别。

- 所有编程项目：[基本约束](basic/AGENTS.md)
- 所有 Expo / React Native 项目：[Expo 约束](expo/AGENTS.md)
- 所有 TypeScript 代码（不分项目类型）：[TypeScript 约束](typescript/AGENTS.md)

项目根 `AGENTS.md` 只需指向本文件及共享规则库来源；不重复抄写分类清单。
