# 自研依赖包

- `package.json` 中的 `github:song-react/*` 是自研依赖包，覆盖了多个核心能力。项目使用这些依赖时，遇到已有能力，建议优先复用自研依赖，并遵守其 `AGENTS.md`（如有）。如有需求或 bug，可临时修改 `node_modules` 中的代码，调试通过后，经过开发者确认再同步到 GitHub。
