# 代码格式化

- 代码精简指减少冗余和无意义的抽象，不是减少换行。缩进、换行、引号、分号和 JSX 排版交给 Prettier，不手动压成一行。
- 交付前对本次新增、修改的源码文件实际执行：先用 TypeScript 的 Organize Imports 整理导入，再运行 Prettier `--write`，最后以相同配置运行 `--check` 并通过。后续再次修改文件时重新执行。
- 使用项目的 Prettier 版本和以下配置；未有项目配置时，将以下 JSON 写入临时配置文件，通过 `bunx prettier --config <配置文件> --write <文件列表>` 执行，检查时将 `--write` 换成 `--check`，Prettier 格式化也不能替代 Organize Imports。

```json
{
  "arrowParens": "avoid",
  "semi": true,
  "singleQuote": true,
  "jsxSingleQuote": true,
  "trailingComma": "es5",
  "bracketSpacing": true,
  "bracketSameLine": true,
  "tabWidth": 2,
  "singleAttributePerLine": false,
  "endOfLine": "lf",
  "printWidth": 80,
  "useTabs": false
}
```
