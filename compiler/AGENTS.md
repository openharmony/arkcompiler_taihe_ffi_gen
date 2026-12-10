# compiler/ 模块指引

> 维护声明：编译器目录路由、命令或模块约束变化时更新本文件；编译阶段、扩展协议或生成产物的稳定契约变化时更新对应知识文件。

## 1. 定位

`compiler/` 是 Taihe 编译器：把 `.taihe`（IDL）源码编译为目标语言源码。三段式：前端（`parse`）→ 语义（`semantics`）→ 代码生成（`codegen`）。

## 2. 目录结构

| 路径 | 职责 | 风险 |
| --- | --- | --- |
| `taihe/parse/`（含 `antlr/`） | ANTLR 前端：`Taihe.g4` → AST → IR | 🔴 改 `.g4` 需重生成 ANTLR 产物并 `uv build` |
| `taihe/semantics/` | 语义分析：IR→IR，附加分析结果 | 🔴 语言无关 IR 不承载语言/平台信息 |
| `taihe/driver/` | 编译驱动：`backend.py`/`contexts.py`/`options.py`/`toolchain.py` | 🟡 后端选择与配置流 |
| `taihe/codegen/abi/` | C 风格 ABI 接口生成 | 🔴 生成产物契约 |
| `taihe/codegen/cpp/` | C++ 投影（`.proj.0/1/2.hpp`） | 🔴 生成产物契约 |
| `taihe/codegen/ani/`、`taihe/codegen/napi/`、`taihe/codegen/jni/` | ANI/NAPI/JNI 平台后端 | 🟡 平台绑定 |
| `taihe/codegen/modobj/` | 模块对象生成（`gen_proxy`/`gen_stub`/`typelib_schema`） | 🟡 typelib schema 兼容 |
| `taihe/cli/` | 命令行入口（`tryit.py` 等） | 🟡 CLI 契约 |
| `taihe/utils/` | Analysis、诊断、异常、Outputs、Writer、Sources | 🟡 诊断与输出 |
| `tests/` | 前端/语义/后端输出测试 | 🟢 |
| `taihe/codegen/jni/test_*.py` | JNI 分析、选项与生成输出测试；需单独收集 | 🟡 不在 `scripts/test` 的 pytest 组内 |

## 3. 知识路由

| 场景 | 先读 |
| --- | --- |
| IR 结构 / TypeRefDecl / 注解载体 | `../docs/knowledge/Compiler_IR_Design_Knowledge_Base_CN.md` |
| 编译阶段 / 状态转移 / 失败短路 | `../docs/knowledge/Compiler_Pipeline_Knowledge_Base_CN.md` |
| 后端 / Options / BackendConfig / hooks | `../docs/knowledge/Compiler_Extensibility_Knowledge_Base_CN.md` |
| Analysis / 诊断 / Outputs / Writer | `../docs/knowledge/Compiler_Utils_Knowledge_Base_CN.md` |
| 编译器总体设计 | `../docs/internal/compiler/Compiler.md` |
| 验证范围与证据选择 | `../docs/knowledge/Validation_Strategy_Knowledge_Base_CN.md` |

## 4. 约束

- 修改 `Taihe.g4` 必须重生成 ANTLR 产物并运行 `uv build`，再补充前端或语义验证。

### 禁止事项

- 不要把目标语言或平台信息加入语言无关 IR；用注解系统、Analysis 或后端私有结构承载。
- 不要单边改变生成产物（`.proj.*.hpp`、abi 头）的命名与分层。
- 不要虚构接口、生成结果或测试通过记录；生成成功不能替代编译和跨语言运行证据。

## 5. 验证

| 变更类型 | 验证 |
| --- | --- |
| 前端 / 语义 | `scripts/test --run pytest` |
| ABI / C++ / ANI / NAPI 后端 | 对应 `scripts/test --run core` / `scripts/test --run ani` / `scripts/test --run napi`；单工程命令见根 `AGENTS.md` |
| JNI 后端 | `PYTHONPATH=compiler uv run pytest compiler/taihe/codegen/jni`；这是分析与生成输出验证，互操作行为另需 Java/JNI 编译和 JVM 运行证据 |
| 未列出的后端 | 选择实际启用该后端的工程，核对生成、编译和运行证据；不能用无关测试组代替 |
| 共享生成产物契约 | `scripts/test --mode full`，并补充受影响但未纳入该模式的后端验证（包括 JNI） |

以上命令均从仓库根目录执行，并先完成根指引中的环境同步与构建。
