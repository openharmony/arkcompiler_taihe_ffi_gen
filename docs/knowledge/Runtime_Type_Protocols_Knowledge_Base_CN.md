# 运行时类型模型与扩展协议知识

本文记录运行时数据类型模型，以及类型或接口实现者可以自行实现的扩展协议。固定 ABI、对象内部结构和调用工具也在本文分类，但不称为协议。文件分层见 `Runtime_Architecture_Knowledge_Base_CN.md`；接口实现细节见 `docs/internal/runtime/InterfaceAbi.md`。

## 数据类型整体模型

| 类别 | 代表类型 | ABI 表示 | 参数形式与内存管理 |
| --- | --- | --- | --- |
| 基础类型 | `unit`，标量，枚举 | 标量或固定大小值 | 通常按值；没有独立堆内存。 |
| 复合类型 | 生成的结构体，联合体，`error` | C 结构体或标签联合 | 结构体/联合体参数为 `const&`；按字段语义复制。 |
| 独占堆内存类型 | `optional`, `array` | 指针，或指针加长度 | 参数使用借用类型；复制时分配独立存储并按元素类型的复制语义构造元素，不保证递归复制元素引用的对象；移动时转移指针。 |
| 引用计数容器 | `vector`, `map`, `set` | 指向共享存储的句柄 | 参数使用借用类型；复制 holder 增加引用计数，移动转移持有责任。 |
| 引用计数异步类型 | `future`, `completer` | 指向共享异步上下文的句柄 | `as_param_t` 为持有类型本身，按值传递；从左值传参会复制并增加引用计数，从右值传参可移动并转移持有责任。 |
| 准接口类型 | `common_string`, `shared_array` | 类型专用 ABI 结构 | 参数使用借用视图；获取 holder 时按各自存储模式复用静态存储、共享已有存储，或执行复制/acquire；不能假定必须经过缓存。 |
| 接口类型 | IDL 接口，`callback`, `shared_vector`, `shared_map`, `shared_set`，接口化容器 | 虚表指针与数据指针组成的胖指针 | 参数通常借用；holder 承担释放责任，具体复制与存储策略由对象运行时决定。 |

类型分类由 ABI 表示、复制方式和释放责任共同决定。`expected<T, E>` 是调用结果工具，不是独立 ABI 类型；容器的借用类型通常命名为 `*_view`。普通借用句柄（包括生成的 `weak::` 接口）不延长底层对象生命周期，也不等同于可检测对象失效的弱引用。

## 类型映射协议

| 协议 | 回答的问题 | 约束 |
| --- | --- | --- |
| `as_abi<T>` / `as_abi_t<T>` | C++ 类型 `T` 的 ABI 存储类型是什么？ | 持有类型与借用类型可以映射到同一 ABI 句柄，但生命周期不同。 |
| `as_param<Owner>` / `as_param_t<Owner>` | 持有类型作为 C++ 参数时使用什么类型？ | 标量/枚举通常按值，结构体/联合体为 `const&`，容器和接口通常使用借用类型。 |

## 固定 ABI 与调用工具

| 工具 | 方向 | 职责 |
| --- | --- | --- |
| `as_abi_func<Return, Params...>` | C++ 签名到 ABI 函数指针 | 按固定规则展开参数、返回值和错误输出参数。 |
| `into_abi<T>` | C++ 到 ABI | 将值、借用对象或引用转换为 `as_abi_t<T>`。 |
| `from_abi<T>` | ABI 到 C++ | 按 `T` 的投影和所有权约定恢复调用侧值。 |
| `function_calling_convention` | ABI 入口到 C++ 自由函数 | 生成从 ABI 调用到 C++ 实现的适配函数。 |
| `method_calling_convention` | ABI 入口到实现对象方法 | 构造保留实现块类型的对象视图；成员函数经 `Impl` 调用，普通函数或可调用对象以 `method(self, params...)` 形式调用，其中 `self` 为该视图。 |
| `call_abi_func` | C++ 调用到 ABI 函数指针 | 组织参数、返回值和 `expected` error 通道。 |

- 调用约定与 `call_abi_func` 的类型必须一一对应；调用侧先将 `expected` 的错误指针初始化为空，被调用侧只在失败时分配错误 ABI 存储。调用侧取出错误值并释放该存储，错误值自身持有的资源随后按其类型的生命周期管理，不能重复释放或遗漏释放。

## 接口类型实现协议

接口包装器提供接口的 ABI 句柄和表模板；运行时的实现块保存 `Impl`，对象工厂负责存储策略和类型信息。`callback_view` 与生成的接口借用类型可作为包装器示例：

| 实现者提供 | 消费位置 | 要求 |
| --- | --- | --- |
| ABI 句柄构造和 `m_handle` | 接口转换与调用代码 | 句柄包含虚表指针和数据指针；借用类型不增加引用计数。 |
| `view_type`, `holder_type`, `abi_type`, `vtable_type` | `is_interface_type`、`is_interface_view_type`、`is_interface_holder_type` | `is_interface_type` 核对别名、ABI 句柄字段类型、构造能力及 `m_handle` 类型；借用/持有 trait 再比较对应别名与当前类型，不要求 `is_holder` 成员。 |
| `ftbl_impl<ImplBlock>`, `vtbl_impl<ImplBlock>` | 虚表组装与 `with_typeinfo::get_vtbl_ptr<InterfaceType>()` | 模板参数是实现块；它继承 `DataBlockHead`，提供 `impl_type` 及返回 `impl_type *` 的 `get_impl_ptr()`，不是裸 `Impl`。 |
| `qivp_impl<ImplBlock>(InterfaceId)` | `with_typeinfo::qivp_impl(id)` | 对支持动态查询的接口 ID 返回对应虚表；不支持时返回空指针。`callback_view` 不提供可查询 ID，始终返回空指针。 |
| `vtable_helper` 与父接口、通用句柄转换 | `object_view` / `object_holder` 和生成接口 | 支持的静态转换由虚表规则确定；借用转换保持数据指针，从借用或左值复制得到 holder 时使用复制/提升操作的返回值；从 holder 右值移动时转移已有责任，不要求再次复制或提升。 |

新增接口化类型时必须核对上述能力。`get_vtbl_ptr` 是运行时 `with_typeinfo` 的辅助成员，不是接口包装器必须实现的成员；`impl_view` / `impl_holder` 是对象句柄的别名。优先对照 `callback.hpp` 和生成的 `*.proj.1.hpp`；`DataBlockHead` 和 `TypeInfo` 属于对象内部结构。

## 对象内部结构与工具

| 分类 | 数据或工具 | 作用 |
| --- | --- | --- |
| ABI 与存储 | `DataBlockHead`, `TypeInfo`, `impl_block<Impl>`, `with_typeinfo` | 数据块保存存储模式与类型信息；实现块保存 `Impl` 并提供 `get_impl_ptr()`。 |
| 对象工厂 | `static_object_factory`, `shareable_object_factory`, `promotable_object_factory` | 按存储模式初始化数据块、绑定类型信息并构造句柄。 |
| 生命周期工具 | `tobj_init_static`, `tobj_init_shareable`, `tobj_init_promotable`, `tobj_dup`, `tobj_drop` | 初始化模式、获取独立 holder 和履行释放责任；并非所有模式都使用引用计数。 |
| 通用句柄 | `object_view` / `object_holder`；`data_*`, `interface_*`, `impl_*` 别名 | 保存数据指针及接口虚表指针元组，按类型擦除程度限制静态访问能力。 |
| 创建入口 | `make_holder`, `make_view`, `scoped_view` | 创建共享持有对象或作用域内可提升的借用对象；提升细节见内部设计。 |

- 普通借用句柄不承担释放责任；从借用构造 holder 必须经复制/提升路径获取独立释放责任，不能直接接管借用指针。
- `static` 存储由外部保证生命周期，复制不增加计数；`shareable` 存储通过引用计数共享；`promotable` 借用通过提升回调获得 holder。不得将存储模式当作句柄所有权。
- `tobj_dup` 可能返回不同的数据指针，尤其在借用存储提升时；不得忽略返回值或强制要求提升前后指针相同。
- 带延迟 acquire/copy 缓存的借用视图及其派生视图，不得活得比所依赖的底层存储或缓存更久。是否复用缓存取决于派生 API 和配置，不能仅由“派生视图”推断；缓存为空时，成功复制/acquire 会填充缓存并使其自持一份持有责任，每次返回的有效 holder 各自持有独立责任，销毁缓存不得使仍存活的 holder 失效。
- 对象 holder 移动时必须清空源数据指针并转移释放责任；析构调用 `tobj_drop` 履行该责任。共享存储计数归零时调用 `free_fptr`，静态存储不由 `tobj_drop` 销毁；不要将此释放入口套用于所有容器或异步持有类型。
- 不要让 `data_*` 等低信息句柄隐式恢复已经擦除的实现类型或接口集合。
- `TypeInfo` 的操作必须解释传入数据块的实际类型和存储模式；动态查询通过 `qivp_fptr(data_ptr, id)` 执行，要求有效非空的数据指针，不能由 `dup/drop` 的空指针行为推断查询也允许空输入。提升操作返回的 holder 可指向另一个数据块。运行时 ABI 和生成器不得单边修改。
- 修改 `.abi.h`、类型映射或调用约定时，必须验证已有生成代码的编译和运行。

## 修改前检查

| 问题 | 决策 |
| --- | --- |
| 新类型属于哪种 ABI 和内存管理类别？ | 先确定复制、移动、借用和释放责任。 |
| 它的 ABI 表示和参数投影是什么？ | 再定义 `as_abi` / `as_param`，不要从一者推断另一者。 |
| 是否新增接口化类型？ | 对照 `callback` 和生成接口，逐项实现接口类型协议。 |
| 是否改变运行时 ABI？ | 必须运行 ABI 和跨语言互操作回归。 |

## 代码和测试

| 主题 | 锚点 |
| --- | --- |
| 类型映射与容器 | `runtime/include/taihe/{common,optional,array,vector,map,set,string,async}.hpp`, `compiler/taihe/codegen/{abi,cpp}/analyses.py` |
| 接口类型协议示例 | `runtime/include/taihe/callback.hpp`, `test/rgb/idl/*.taihe`（测试期由 cpp codegen 生成 `*.proj.1.hpp`） |
| 对象内部结构与工具 | `runtime/include/taihe/object.{abi.h,hpp}` |
| ABI 值和调用适配 | `runtime/include/taihe/invoke.hpp` |
| 详细设计与回归 | `docs/internal/runtime/InterfaceAbi.md`, `test/object/`, `test/ani_callback/`, `test/napi_callback/` |
