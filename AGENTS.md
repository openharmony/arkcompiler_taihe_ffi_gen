# Taihe 指引

> 维护声明：目录路由、全局命令或全局约束变化时，必须同步更新本文件；稳定设计约束变化时，更新 `docs/knowledge/` 对应篇目。局部实现或示例变化不要求改写入口文件。

## 1. 定位

本仓库是 Taihe 语言、编译器、运行时、标准库、测试和示例的源码树根目录。它把 `.taihe`（IDL）源码编译为 C ABI、C++/ArkTS/TypeScript/Java 等语言的投影及 ANI/NAPI/JNI 桥接代码，并配套跨语言 ABI 所需的 C/C++ 运行时。

## 2. 代码地图

| 目录 | 职责 | 风险 |
| --- | --- | --- |
| `compiler/` | IDL 前端（parse）、语义（semantics）、编译驱动（driver）、后端框架与代码生成（codegen/abi·ani·cpp·jni·napi·modobj）、CLI 与工具（cli/utils） | 🔴 改动影响全仓生成代码与 IR 核心字段 |
| `runtime/` | 跨语言 ABI 所需的 C/C++ 运行时、头文件分层（`include/taihe/`）与对象模型基础设施 | 🔴 ABI/类型映射/调用约定兼容性敏感 |
| `stdlib/` | 编译器内置或后端注入的标准 IDL 定义 | 🟡 与后端注入行为强耦合 |
| `test/` | 生成代码、运行时和跨语言互操作的端到端测试 | 🟢 新增子目录需同步 `CMakeLists.txt` |
| `cookbook/` | 公开行为的示例工程，不替代 `test/` 回归 | 🟢 示例边界需说明 |
| `docs/public/`、`docs/internal/`、`docs/knowledge/` | 公开规格、内部设计文档、Agent 知识库 | 🟢 分层约定勿混淆 |
| `scripts/`、`cmake/` | 构建、检查、测试和 CMake 集成脚本 | 🟡 测试组/构建模式变更影响 CI |

## 3. 知识路由

### 3.1 任务路由（场景）

| 场景 | 先读 |
| --- | --- |
| 源码树、模块所有权、语言/编译器/ABI/运行时边界、文档分层 | `docs/knowledge/Project_Overview_Knowledge_Base_CN.md` |
| IR 声明和类型、TypeRefDecl、注解载体、Visitor、数据结构 | `docs/knowledge/Compiler_IR_Design_Knowledge_Base_CN.md` |
| 编译阶段、状态转移、失败短路、工具使用时段 | `docs/knowledge/Compiler_Pipeline_Knowledge_Base_CN.md` |
| 注解、Options、BackendConfig、后端依赖和 hooks | `docs/knowledge/Compiler_Extensibility_Knowledge_Base_CN.md` |
| Analysis、诊断、异常、Outputs、Writer | `docs/knowledge/Compiler_Utils_Knowledge_Base_CN.md` |
| 公共基础、调用、对象、容器、平台运行时、作者入口和平台桥分层 | `docs/knowledge/Runtime_Architecture_Knowledge_Base_CN.md` |
| 运行时数据类型与内存模型、类型映射、对象/句柄、接口投影和调用适配 | `docs/knowledge/Runtime_Type_Protocols_Knowledge_Base_CN.md` |
| pytest、集成测试、taihe-tryit、CMake、验证证据选择 | `docs/knowledge/Validation_Strategy_Knowledge_Base_CN.md` |

### 3.2 路径路由

| 路径 | 先读 |
| --- | --- |
| `compiler/` | `compiler/AGENTS.md`（前端/语义/驱动/codegen 后端细分） |
| `runtime/` | `runtime/AGENTS.md`（ABI/对象模型/头文件分层） |
| `test/`、`cookbook/` | `test/AGENTS.md`、`cookbook/AGENTS.md` |
| `docs/public/` | 公开规格（spec、backend-*、supported-attributes） |
| `docs/internal/` | 内部设计（compiler/、runtime/） |
| `scripts/`、`cmake/` | `scripts/test` 与 `scripts/build` 的测试组/构建模式定义 |

### 3.3 术语路由

| 术语 | 先读 |
| --- | --- |
| IDL / IR / TypeRefDecl / 注解载体 | `docs/knowledge/Compiler_IR_Design_Knowledge_Base_CN.md` |
| ABI / 类型映射 / 对象 / 句柄 / 接口投影 | `docs/knowledge/Runtime_Type_Protocols_Knowledge_Base_CN.md` |
| 后端 / codegen / BackendConfig / hooks | `docs/knowledge/Compiler_Extensibility_Knowledge_Base_CN.md` |
| 诊断 / Outputs / Writer / Analysis | `docs/knowledge/Compiler_Utils_Knowledge_Base_CN.md` |
| 生成产物 / CLI / 构建 target | `compiler/AGENTS.md`、`docs/knowledge/Validation_Strategy_Knowledge_Base_CN.md`；确认要求见 4.2 |

## 4. 约束

### 4.1 禁止（Do not）

- 不要把 `AGENTS.md` 展开为领域知识；只放路由、全局命令和全局硬约束。
- 稳定设计约束写入 `docs/knowledge/`；不要在知识库中写入临时状态、具体后端当前实现细节或教程式说明。
- 不要把目标语言或平台特有信息写入语言无关 IR；优先通过注解系统、Analysis 或后端私有结构承载。
- 不要单边修改 `.abi.h`、类型映射或调用约定而不验证已有生成代码的编译和运行。
- 不要新增 `test/` 或 `cookbook/` 子目录而不同步注册到对应 `CMakeLists.txt`。
- 不要虚构路径、接口、行为或验证结果；源码核对、实际执行和未验证推断必须明确区分。

### 4.2 先问（Ask before）

以下变更若超出用户已授权范围，实施前先确认；已有明确授权时不重复询问。

- 修改运行时 ABI、`.abi.h`、类型映射或调用约定。
- 修改语言无关 IR 的核心字段或结构（TypeRefDecl 等）。
- 修改生成产物契约（codegen 输出格式、`.proj.*.hpp` 命名/分层）。
- 修改 CLI 接口、构建 target 或 bundle 依赖。
- 修改注解系统或后端 hooks 的语义。

### 4.3 架构不变量

- 语言无关 IR 不承载目标语言或平台特有信息。
- ABI 表示（`as_abi`）与参数投影（`as_param`）不得从一者推断另一者。
- 借用句柄不承担释放责任；持有句柄必须且只能履行一次释放责任，移动时转移该责任。存储模式与具体规则见运行时类型协议知识。

## 5. 验证

### 5.1 构建命令（从仓库根执行）

以下 uv/scripts 命令在 `taihe_ffi_gen` 仓库根目录执行：

先准备 Python 3.11（至少 3.11.4）、uv 和可用的 Java 运行环境（ANTLR 生成需要 `java`）。集成测试按仓库支持的 Ubuntu 22.04 环境执行，并准备支持 C++17 的 Clang、CMake 3.18 及以上和 Ninja；ANI 的 CMake 链路显式选用 Clang，编译器测试通过不能替代 Linux 集成验证。

```sh
# 同步 Python 开发环境
uv sync --python 3.11

# 使 scripts/test 与单工程命令使用项目解释器和已安装工具
source .venv/bin/activate

# 构建 Python 包；修改 compiler/Taihe.g4 后必须重新生成 ANTLR 产物
uv build

# 代码格式与类型检查
scripts/check
```

OpenHarmony 部件构建（**从 OpenHarmony 源码根目录执行，不在本仓库子目录执行**）：

```sh
./build.sh --product-name rk3568 --build-target arkcompiler/taihe_ffi_gen:build_taihe_wrapper
```

### 5.2 测试命令

```sh
# 脚本聚合模式：pytest + core + ani + cmake-ani + napi + cmake-napi
scripts/test --mode full

# 单维度测试组
scripts/test --run pytest      # compiler/tests 下的前端、语义、生成输出和工具测试
scripts/test --run core        # C++ 用户；单工程使用 -u cpp
scripts/test --run ani         # 根 CMake 中注册的测试和 cookbook；单工程使用 -u sts
scripts/test --run cmake-ani   # ANI 用户的 CMake 集成
scripts/test --run napi        # NAPI 用户；单工程使用 -u ts
scripts/test --run cmake-napi  # NAPI 用户的 CMake 集成

# JNI 后端测试（未纳入上述 pytest 组和 full 模式；先完成 uv sync / uv build）
PYTHONPATH=compiler uv run pytest compiler/taihe/codegen/jni

# 单个端到端工程
taihe-tryit test -u cpp test/rgb
taihe-tryit test -u sts -Carkts:keep-name -Carkts:use-ats-extension test/ani_primitives
taihe-tryit test -u ts test/napi_primitives
```

`taihe-tryit` 不读取工程 `CMakeLists.txt` 中的生成配置，单工程命令必须显式传入对应的 `-C` 选项。上面的 ANI 工程需要保留接口名称，并生成其测试链路收集的 `.ats` 文件。

`full` 仅聚合脚本已注册的测试组，不代表仓库所有测试。JNI 命令验证编译器分析与生成输出，不替代生成的 Java/JNI 代码编译及 JVM 互操作验证。

`ani` 组会清理仓库根目录的 `build/`，再构建根 CMake 工程；该组覆盖其中已注册的测试和示例，并执行带运行目标的工程。`cmake-ani` / `cmake-napi` 主要验证生成代码的 CMake 构建，不能替代跨语言运行证据；通过判定规则见验证策略知识。

ANI/NAPI 集成还需要与测试匹配的 Panda VM / NAPI SDK；资源管理器和构建脚本可能下载配套资源。必须确认 SDK 的宿主工具能在测试机的系统与 CPU 架构上执行，下载或生成成功不代表互操作验证通过。

### 5.3 禁止伪造验证

不得将未执行的验证描述为已通过。涉及设备、平台 SDK 或服务集成的行为，若实际环境不可用，必须列出应执行的命令、预期结果与未验证原因，而不是声称验证完成。

### 5.4 Done 定义

任务完成须同时满足：

- 行为已实现，且与目标语言/平台无关的约束未被破坏。
- 相关验证已运行（按变更类型选择 5.2 对应测试组），或明确说明未运行原因。
- `git diff` 仅包含预期改动。
- 新增错误路径具备诊断信息或返回值语义。
- 涉及 ABI、类型映射或生成代码的改动已跑对应跨语言互操作回归；环境不可用时，按 5.3 列出验证缺口，不得标为验证通过。
- 新增 `test/`/`cookbook/` 子目录已同步 `CMakeLists.txt`。
- 修改 `compiler/Taihe.g4` 后已运行 `uv build` 并补充前端或语义验证。
