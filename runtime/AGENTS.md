# runtime/ 模块指引

> 维护声明：运行时目录路由、命令或模块约束变化时更新本文件；ABI、类型映射或对象模型的稳定契约变化时更新对应知识文件。

## 1. 定位

`runtime/` 提供跨语言 ABI 所需的 C/C++ 运行时与对象模型基础设施。ABI 表示与 C++ 封装是两个视角；实际文件分层和依赖方向以运行时架构知识为准，不按扩展名判断层次。

## 2. 目录结构

| 路径 | 职责 | 风险 |
| --- | --- | --- |
| `include/taihe/common.h`、`include/taihe/common.hpp` | 公共基础；C++ 类型映射模板 `as_abi` / `as_param` | 🔴 公共依赖边界 |
| `include/taihe/*.abi.h` | C ABI 布局与函数声明 | 🔴 ABI 兼容 |
| `include/taihe/object.hpp` | 对象句柄、实现块、类型信息与对象工厂 | 🔴 接口协议核心 |
| `include/taihe/expected.hpp`、`include/taihe/invoke.hpp` | 调用结果与 ABI 调用适配 | 🔴 调用约定 |
| `include/taihe/{array,vector,map,set,string,async}.hpp` 等类型头 | 数据类型与容器投影 | 🔴 所有权与类型映射 |
| `include/taihe/callback.hpp` | 接口化类型协议范例 | 🟡 |
| `include/taihe/string_builder.h`、`include/taihe/unit.hpp` | 字符串构建、单元类型 | 🟢 |
| `include/taihe/runtime_*.hpp`、`src/runtime_*.cpp` | 平台运行时，可依赖 SDK，不得依赖生成代码 | 🟡 |
| `include/taihe/runtime.hpp` | 作者入口，按构建配置选择平台运行时 | 🟡 |
| `include/taihe/platform/{ani,napi}.hpp` | 平台桥，供生成桥代码使用，可依赖标准库生成声明 | 🟡 |
| `src/` | `object`/`runtime_ani`/`runtime_napi`/`shared_array`/`string` 实现 | 🟡 |

## 3. 知识路由

| 场景 | 先读 |
| --- | --- |
| 类型映射 / 内存模型 / 接口投影 / 调用适配 | `../docs/knowledge/Runtime_Type_Protocols_Knowledge_Base_CN.md` |
| 公共基础 / 调用 / 对象 / 平台桥分层 | `../docs/knowledge/Runtime_Architecture_Knowledge_Base_CN.md` |
| 接口 ABI 详细设计 | `../docs/internal/runtime/InterfaceAbi.md` |
| 验证范围与证据选择 | `../docs/knowledge/Validation_Strategy_Knowledge_Base_CN.md` |

## 4. 约束

- 修改 `.abi.h`、类型映射或调用约定，必须验证已有生成代码的编译和运行。
- 借用句柄不承担释放责任；持有句柄必须且只能履行一次释放责任，移动时转移该责任。具体存储模式与提升规则见运行时类型协议知识。
- `as_abi` 与 `as_param` 不得从一者推断另一者。
- 新增接口化类型前，按运行时类型协议知识核对接口包装器、实现块和对象工厂的职责；对照 `callback.hpp` 与生成接口，不要将运行时辅助成员误作接口必须提供的成员。

### 禁止事项

- 不要把平台 SDK 或生成代码依赖引入公共基础、对象、调用或通用容器层。
- 不要将借用句柄作为 holder 释放，或把复制、提升和移动视为相同操作。
- 不要虚构运行时契约或验证结果；主机探针不能替代依赖平台资源的实际验证。

## 5. 验证

| 变更类型 | 验证 |
| --- | --- |
| ABI / 类型映射 / 调用约定 | `scripts/test --mode full`，并补充受影响且未纳入该模式的后端验证；范围见根指引与验证策略知识 |
| 对象模型 | `scripts/test --run core`（含 `test/rgb`、`test/object`）；所有权、析构或共享布局变化时追加受影响平台及异常路径验证 |

以上命令均从仓库根目录执行。
