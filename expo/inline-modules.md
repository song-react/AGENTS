# Inline Modules（iOS）

- Expo 57 已启用 Inline Modules。可在受支持的目录中将 `.swift` 与 `.ts` / `.tsx` 文件放在一起；模块使用 Expo Modules API。
- Swift 文件名、模块类名和模块名保持一致，JS 通过 `import { requireNativeModule } from 'expo'` 获取模块。
- 官方文档：https://docs.expo.dev/modules/inline-modules-reference
