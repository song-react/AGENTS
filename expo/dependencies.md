# package.json 工程依赖

- 工程使用 bun, 不使用 node, pnpm, yarm 等包管理工具
- \*.lock 过长不可读，会在.gitignore 忽略
- 因为涉及到原生， 原生 App 发布后，后续可能会发热更新，为了避免原生依赖和JS不匹配， 涉及到原生的依赖包需要固定版本号, 例如 "expo": "57.0.18", 后续更新通过 `bunx expo install <package>`, `bunx expo-doctor`, `bunx expo install --fix` 等命令更新或修复版本匹配
