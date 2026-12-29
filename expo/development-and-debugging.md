# 开发和启动调试

- 使用 `bun i` 安装依赖
- 使用 `bun ios` 编译并启动原生 app 在模拟器和本地 metro 服务， 涉及到原生比如摄像头、蓝牙等功能需要带上 `--device iPhone` 走真机器调试
- 清理环境使用 `bun clean`
- release 测试 使用 `bun ios --configuration Release` 运行马甲包之后， 再 `bun ota` 发布热更新， 走下发热更新包测试
