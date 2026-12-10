# test/ 模块指引

> 维护声明：新增测试子目录时同步 `CMakeLists.txt`；测试路由、类别或验证命令变化时更新本文件。

## 1. 定位

`test/` 是端到端测试：覆盖生成代码、运行时和跨语言互操作的回归。`test/rgb` 是 C++ 用户基准工程。

## 2. 目录结构

| 路径 | 职责 |
| --- | --- |
| `test/rgb/` | C++ 用户基准工程（`idl/`、`author/`、`user/`） |
| `test/object/` | C++ 对象、接口转换与生命周期回归 |
| `test/ani_*/` | ANI 用户工程 |
| `test/napi_*/` | NAPI 用户工程 |
| `test/CMakeLists.txt` | 测试工程注册 |

## 3. 测试组

`scripts/test --run` 支持：`pytest`、`core`、`ani`、`cmake-ani`、`napi`、`cmake-napi`；使用 `scripts/test --mode full` 聚合这些测试组。

`core` 固定编排 `rgb` 和 `object`；`napi` 遍历含非空 `idl/` 的 `napi_*` 工程；`ani` 清理根 `build/` 后构建根 CMake 工程，覆盖其中注册的测试和 cookbook，并非按 `ani_*` 目录名自动收集。CMake 两组验证生成代码构建；判断实际执行范围及通过条件时，核对日志和目标产物。

`pytest` 组仅收集 `compiler/tests/`。JNI 后端测试位于 `compiler/taihe/codegen/jni/`，不在 `full` 模式内，单独验证命令见 `../compiler/AGENTS.md`。测试证据的选择与升级条件见 `../docs/knowledge/Validation_Strategy_Knowledge_Base_CN.md`。

## 4. 约束

- 新增子目录必须同步 `CMakeLists.txt`。
- 生成物（`*.proj.*.hpp`）由 codegen 在测试期生成。

### 禁止事项

- 不要将生成投影文件入库。
- 不要虚构测试内容或通过记录；必须区分「实际运行」「跳过」与「未运行」。
- 不要只凭退出码或聚合模式名称声称覆盖完整；以实际目标、产物和日志为据。

## 5. 验证

从仓库根目录执行：

```sh
scripts/test --mode full
taihe-tryit test -u cpp test/rgb
taihe-tryit test -u sts -Carkts:keep-name -Carkts:use-ats-extension test/ani_primitives
taihe-tryit test -u ts test/napi_primitives
```

单工程 CLI 不会自动继承 `CMakeLists.txt` 的生成配置；必须传入该工程需要的 `-C` 选项。
