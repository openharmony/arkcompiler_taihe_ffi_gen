# cookbook/ 模块指引

> 维护声明：新增示例工程时同步 `CMakeLists.txt`；示例路由或模块约束变化时更新本文件。

## 1. 定位

`cookbook/` 存放公开行为的示例工程，展示 Taihe 的 IDL 语法与后端投影能力；不替代 `test/` 中的回归测试。

## 2. 约束

- 示例边界需说明：哪些行为是示例、哪些需在 `test/` 中做回归。
- 新增子目录同步 `CMakeLists.txt`。
- 允许后端或平台专用示例，但必须说明适用后端、SDK/平台前置条件与验证命令；不要将平台专有行为描述为通用语言语义。

### 禁止事项

- 不要用示例代替必要的负向测试和回归覆盖。
- 不要省略平台前置条件或虚构示例行为；未执行的示例不能标为验证通过。

## 3. 参考

- 验证策略与证据选择：`../docs/knowledge/Validation_Strategy_Knowledge_Base_CN.md`
- 项目概览与文档分层：`../docs/knowledge/Project_Overview_Knowledge_Base_CN.md`
