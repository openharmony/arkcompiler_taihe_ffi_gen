# Taihe 面向对象/接口系统设计和实现文档

## 1. 概述

Taihe 面向对象系统的设计目标是提供一种完全基于**接口**的编程模型，允许接口的多重继承，菱形继承，静态转换和动态转换，并且支持接口对象的引用计数管理。为了实现这些目标，Taihe 定义了一套应用程序二进制接口（ABI），使得不同编译器生成的代码能够互操作。

本文的布局与调用规则以 `runtime/include/taihe/object.abi.h`、`object.hpp`、`runtime/src/object.cpp` 及 ABI/C++ 生成器为依据。示例中的接口符号采用简化名称；含 `...` 的片段用于说明局部操作，需放入相应的声明或实现上下文。

## 2. Taihe ABI 设计

### 2.1 IDL 接口定义示例

以一个菱形继承的场景为例，假设我们有一个接口 `IFancyObj`，它继承了两个接口 `IColor` 和 `IShape`，而这两个接口又都继承自 `IBase`。我们可以定义如下的接口：

```rust
interface IBase {
  getState(): bool;
  setState(s: bool): void;
}

interface IColor: IBase {
  getColor(): String;
  setColor(c: String): void;
}

interface IShape: IBase {
  getShape(): String;
  setShape(s: String): void;
}

interface IFancyObj: IColor, IShape {
  sparkle(): void;
}
```

### 2.2 Taihe 接口对象内存布局

#### 2.2.1 胖指针结构

一个 Taihe 接口对象由两个指针构成，它们分别指向**虚表**和**数据块**。

```c
struct IFancyObj {
  struct IFancyObj_vtable const* vtbl_ptr;  // 指向虚表
  struct DataBlockHead* data_ptr;           // 指向数据块头
};
```

#### 2.2.2 虚表

对于在 IDL 中定义的每个接口，其**虚表**结构体中的第一项应是指向该接口的**函数表**结构体的指针，接下来则应按顺序排入该接口*直接*继承的所有父接口的虚表中的*完整内存排布*。

```c
struct IBase_vtable {
  struct IBase_ftable const* ftbl_ptr;  // 指向 IBase 的函数表
};

struct IColor_vtable {
  struct IColor_ftable const* ftbl_ptr;  // 指向 IColor 的函数表
  struct IBase_vtable IBase_vtbl;        // IBase 的虚表
};

struct IShape_vtable {
  struct IShape_ftable const* ftbl_ptr;  // 指向 IShape 的函数表
  struct IBase_vtable IBase_vtbl;        // IBase 的虚表
};

struct IFancyObj_vtable {
  struct IFancyObj_ftable const* ftbl_ptr;  // 指向 IFancyObj 的函数表
  struct IColor_vtable IColor_vtbl;         // IColor 的虚表
  struct IShape_vtable IShape_vtbl;         // IShape 的虚表
};
```

实际生成的 ABI 层代码中，虚表的嵌套结构会被*扁平化展开*，例如上述的 `IFancyObj_vtable` 实际上会被展开为如下结构：

```c
struct IFancyObj_vtable {
  struct IFancyObj_ftable const* ftbl_ptr_0;  // 指向 IFancyObj 的函数表
  struct IColor_ftable const* ftbl_ptr_1;     // 指向 IColor 的函数表
  struct IBase_ftable const* ftbl_ptr_2;      // 指向 IBase 的函数表
  struct IShape_ftable const* ftbl_ptr_3;     // 指向 IShape 的函数表
  struct IBase_ftable const* ftbl_ptr_4;      // 指向 IBase 的函数表
};
```

注意到在 `IFancyObj_vtable` 中，有两个 `IBase_ftable` 的指针。在生成的 C++ 实现中，同一实现块的这两个指针指向同一个 `IBase` 接口的**函数表**；为了使得一个 `IFancyObj` 对象无论被静态转换成 `IColor` 还是 `IShape` 后都能正确地通过确定的虚表偏移量被转换为 `IBase`，这种重复是必要的。

#### 2.2.3 函数表

每个 Taihe 接口**函数表**结构体中的第一项是一个 64 位的**版本号**，表示对象所实现的该接口的版本。接下来是该接口中在当前版本定义的所有方法的函数指针。

方法按最低支持版本排序。ABI 函数返回 `void`，非 `void` 结果通过末尾的 `abi_ret` 输出。上面的 IDL 没有标记 `@noexcept`，所以还需在结果参数之前传入 `TError **abi_err`；标记 `@noexcept` 时才省略错误参数。

```c
struct IBase_ftable {
  uint64_t version;  // 接口版本号
  struct {
    void (*getState)(struct IBase self, TError **abi_err, bool *abi_ret);
    void (*setState)(struct IBase self, bool s, TError **abi_err);
  } methods;
};

struct IColor_ftable {
  uint64_t version;
  struct {
    void (*getColor)(struct IColor self, TError **abi_err, TString *abi_ret);
    void (*setColor)(struct IColor self, TString c, TError **abi_err);
  } methods;
};

struct IShape_ftable {
  uint64_t version;
  struct {
    void (*getShape)(struct IShape self, TError **abi_err, TString *abi_ret);
    void (*setShape)(struct IShape self, TString s, TError **abi_err);
  } methods;
};

struct IFancyObj_ftable {
  uint64_t version;
  struct {
    void (*sparkle)(struct IFancyObj self, TError **abi_err);
  } methods;
};
```

#### 2.2.4 数据块

Taihe 接口对象的**数据块**则由**数据头**和**实际对象内存**两部分构成，其中**数据头**存储了对象的**运行时类型信息**（RTTI）和**引用计数**等元数据。

```c
struct DataBlockHead {
  uint32_t mode;                   // 静态、共享或可提升存储模式
  struct TypeInfo const *rtti_ptr;  // 指向运行时类型信息
  TRefCount ref_count;              // 共享存储的持有者引用计数
};

struct DataBlock {
  struct DataBlockHead head;        // 数据块头
  /* ... */                         // 实际对象内存，包含用户具体实现类里的数据
};
```

#### 2.2.5 运行时类型信息

在**运行时类型信息**中，会包含对象的销毁函数、哈希函数及比较函数等通用函数的指针，还有一个**接口 ID 查询函数**指针，用于在运行时根据接口 ID 查找对应的虚表指针。

```c
typedef void free_func_t(struct DataBlockHead *);
typedef size_t hash_func_t(struct DataBlockHead *);
typedef bool same_func_t(struct DataBlockHead *, struct DataBlockHead *);
typedef void const *qivp_func_t(struct DataBlockHead *, InterfaceId);
typedef struct DataBlockHead *promote_func_t(struct DataBlockHead *);

struct TypeInfo {
  hash_func_t *hash_fptr;
  same_func_t *same_fptr;
  qivp_func_t *qivp_fptr;
  union {
    struct { free_func_t *free_fptr; };       // 共享存储
    struct { promote_func_t *promote_fptr; }; // 可提升存储
  };
};
```

其中 `qivp_fptr` 接受数据块指针和一个**接口 ID**，返回该接口对应的虚表指针；如果对象未实现该接口，则返回 `NULL`。该函数在 C++ 层中由对象工厂适配（参见[第 3 节](#3-c-层设计和实现)），经由 `with_typeinfo` 逐一调用各接口的 `qivp_impl<ImplBlock>` 查询接口 ID 对应的虚表指针。

#### 2.2.6 接口 ID

**接口 ID** 是一个全局唯一的标识符，在运行时对 Taihe 接口对象进行动态转换时会根据此标识判断该对象是否实现了特定接口。每个在 Taihe IDL 中声明的接口在编译时都会分配一个唯一的 ID。

```c
InterfaceId const IBase_iid = &IBase_iid;
InterfaceId const IColor_iid = &IColor_iid;
InterfaceId const IShape_iid = &IShape_iid;
InterfaceId const IFancyObj_iid = &IFancyObj_iid;
```

### 2.3 方法

#### 2.3.1 静态转换

由于所有的接口继承关系都是已知的，因此可以在编译时直接计算出从一个接口虚表到另一个接口虚表的偏移量。因此静态转换函数的实现就是通过给虚表指针加上固定的偏移量来实现的。

需要注意的时，有些情况下，一个接口可能通过不同路径重复继承了同一个接口。在这种情况下，无论增加该祖先在哪一条路径所对应的偏移量，结果都是正确的，不过通常我们会选择第一条路径。例如，在上面的例子中，`IFancyObj` 通过 `IColor` 和 `IShape` 两条路径都继承了 `IBase`，因此无论是在 `IFancyObj` 对应虚表指针的基础上增加 2 个还是 4 个指针的偏移量，都能正确得到 `IBase` 的虚表指针，但实际实现中我们会选择增加 2 个指针的偏移量。

以下是 `IFancyObj` 接口和它的父接口的静态转换函数示例：

```cpp
struct IColor_vtable const* static_cast_from_IFancyObj_to_IColor(struct IFancyObj_vtable const* vtbl_ptr) {
  if (vtbl_ptr == NULL) {
    return NULL;
  }
  return (struct IColor_vtable const*)((void* const*)vtbl_ptr + 1);
}

struct IBase_vtable const* static_cast_from_IFancyObj_to_IBase(struct IFancyObj_vtable const* vtbl_ptr) {
  if (vtbl_ptr == NULL) {
    return NULL;
  }
  return (struct IBase_vtable const*)((void* const*)vtbl_ptr + 2);
}

struct IShape_vtable const* static_cast_from_IFancyObj_to_IShape(struct IFancyObj_vtable const* vtbl_ptr) {
  if (vtbl_ptr == NULL) {
    return NULL;
  }
  return (struct IShape_vtable const*)((void* const*)vtbl_ptr + 3);
}
```

要对对象进行静态转换时：

```cpp
struct IFancyObj fancy = ...;
struct IBase base = {
  .vtbl_ptr = static_cast_from_IFancyObj_to_IBase(fancy.vtbl_ptr),
  .data_ptr = fancy.data_ptr,
};
```

#### 2.3.2 动态转换

每个对象的数据块头部都有指向其具体类型运行时信息的指针。其中存有该类型的动态转换表。动态转换表是从接口 ID 到相应虚表的映射，用于在运行时查询对象实现的所有接口，从而实现运行时的向下转换。

以下是代码样例，展示了如何从一个不知道实现了哪些接口的对象的运行时类型信息中动态判断其是否实现了 `IFancyObj` 接口并取得对应的虚表指针：

```cpp
struct IFancyObj_vtable const* dynamic_cast_to_IFancyObj(struct DataBlockHead* data_ptr) {
  return (struct IFancyObj_vtable const*)data_ptr->rtti_ptr->qivp_fptr(data_ptr, IFancyObj_iid);
}
```

该函数通过调用 `TypeInfo` 中的 `qivp_fptr` 函数指针，传入数据块和目标接口的 ID，直接获取对应的虚表指针。如果对象未实现该接口，`qivp_fptr` 返回 `NULL`。生成的查询函数不检查空数据指针，调用者必须保证数据块有效且非空。

如果要将一个对象转换为 `IFancyObj`，就可以这样做：

```cpp
struct IBase base = ...;
struct IFancyObj fancy = {
  .vtbl_ptr = dynamic_cast_to_IFancyObj(base.data_ptr),
  .data_ptr = base.data_ptr,
};
```

#### 2.3.3 方法调用

函数调用通过虚表中的函数指针实现。调用时，首先获取对象的虚表指针，然后根据接口的函数表指针调用相应的方法。

```cpp
void call_IFancyObj_sparkle(struct IFancyObj self, TError **abi_err) {
  self.vtbl_ptr->ftbl_ptr_0->methods.sparkle(self, abi_err);
}
```

如果接口中的某个方法是在特定版本后新增的，那么，接口作者必须为该方法提供一个默认实现，该默认实现会和新增的接口定义一起发布，从而保证任何可能调用到这个新方法的代码，都能在被调用对象不支持该方法时回退到这个默认实现。

实际调用时，调用者先检查对象所实现的接口版本号，如果不低于方法定义的版本号，则调用对象的实现，否则回退到默认实现。

版本注解需要开启 `-Cenable-default-method`，当前使用整数参数的 `@version` 和 `@since`。下例假定扩展后的函数表已声明 `newMethod`，并定义了其最低版本 `NEW_METHOD_VERSION`；默认实现须另外提供并链接。标记 `@default` 的可选方法还会在版本检查通过后检查函数指针是否为空。详见 `VersionEvolutionStandard.md`。

```cpp
void default_IFancyObj_newMethod(struct IFancyObj self, TError **abi_err);

void call_IFancyObj_newMethod(struct IFancyObj self, TError **abi_err) {
  if (self.vtbl_ptr->ftbl_ptr_0->version >= NEW_METHOD_VERSION) {
    self.vtbl_ptr->ftbl_ptr_0->methods.newMethod(self, abi_err);
  } else {
    default_IFancyObj_newMethod(self, abi_err);
  }
}
```

#### 2.3.4 对象的构造、拷贝和销毁

以下代码摘自 `runtime/src/object.cpp`，展示共享存储的初始化，以及三种存储模式下的拷贝和销毁过程。静态和可提升存储分别通过 `tobj_init_static`、`tobj_init_promotable` 初始化，初始计数为 0：

```cpp
void tobj_init_shareable(struct DataBlockHead *data_ptr, struct TypeInfo const *rtti_ptr) {
  data_ptr->mode = TOBJ_STORAGE_SHAREABLE;
  data_ptr->rtti_ptr = rtti_ptr;
  tref_init(&data_ptr->ref_count, 1);
}

struct DataBlockHead *tobj_dup(struct DataBlockHead *data_ptr) {
  if (!data_ptr) {
    return nullptr;
  }
  if (data_ptr->mode == TOBJ_STORAGE_PROMOTABLE) {
    return data_ptr->rtti_ptr->promote_fptr(data_ptr);
  }
  if (data_ptr->mode == TOBJ_STORAGE_SHAREABLE) {
    tref_inc(&data_ptr->ref_count);
  }
  return data_ptr;
}

void tobj_drop(struct DataBlockHead *data_ptr) {
  if (!data_ptr) {
    return;
  }
  if (data_ptr->mode == TOBJ_STORAGE_SHAREABLE) {
    if (tref_dec(&data_ptr->ref_count)) {
      data_ptr->rtti_ptr->free_fptr(data_ptr);
    }
  }
}
```

`tobj_dup` 获取一份独立 holder，提升时可能返回不同指针，必须使用返回值。`tobj_drop` 只消费 holder 的释放责任；借用句柄不能直接交给它。静态存储的 drop 不释放数据，其生命周期由外部保证。

#### 2.3.5 对象的哈希和比较

对象的哈希和比较通过 `TypeInfo` 中的 `hash_fptr` 和 `same_fptr` 函数指针实现。这些函数指针在对象的运行时类型信息中定义，允许在运行时对对象进行哈希和比较操作。

以下是分发逻辑示意，`tobj_hash` / `tobj_same` 不是运行时导出的函数。实际 C++ 入口是 `std::hash<data_holder>` 和 `operator==(data_view, data_view)`；数据指针须有效且非空。

```cpp
size_t tobj_hash(struct DataBlockHead *data_ptr) {
  return data_ptr->rtti_ptr->hash_fptr(data_ptr);
}

bool tobj_same(struct DataBlockHead *left_ptr, struct DataBlockHead *right_ptr) {
  return left_ptr->rtti_ptr->same_fptr(left_ptr, right_ptr);
}
```

## 3. C++ 层设计和实现

### 3.1 核心设计思想

Taihe IDL 的 C++ 层旨在为开发者提供一种现代化、易于使用且高性能的方式来与 Taihe ABI（应用程序二进制接口）进行交互。其核心设计思想可以概括为以下几点：

1. **零成本抽象**：C++ 层的封装（如对象包装器、方法调用）在编译后应尽可能地减少性能开销。用户在 C++ 中调用一个接口方法，其最终的执行路径应与直接操作 C ABI 的函数指针调用几乎一致。

2. **类型安全与现代 C++ 语法**：将底层的 C 风格 ABI (struct*, void*) 包装成类型安全的 C++ 类。提供 `operator->`、隐式转换等语法糖，使得与 Taihe 对象的交互体验尽可能接近原生的 C++ 对象。

3. **所有权与生命周期管理自动化**：通过类似智能指针的 RAII 机制自动管理对象的持有和释放责任。这极大地简化了开发者的心智负担，避免了手动调用 `tobj_dup` 和 `tobj_drop` 带来的内存泄漏或重复释放问题。并提供 Holder（承担释放责任的持有者）和 Borrow（不承担释放责任的借用者）两种语义，分别对应拥有对象所有权和仅借用对象的场景。

4. **编译时生成与类型擦除**：利用 C++ 模板元编程的强大能力，在编译期为用户的具体实现类 (Impl Class) 自动生成所有必要的 ABI 结构，包括虚表 (VTable) 和运行时类型信息 (RTTI)。这避免了在运行时进行复杂的结构构造，并能提前进行大量的类型检查。无论用户在 C++ 中实现的具体业务逻辑类 (Impl Class) 是什么，一旦它被包装成一个 Taihe 接口对象，其具体的类型信息就会被“擦除”，统一表示为 ABI 定义的 `vtbl_ptr` + `data_ptr` 结构。所有操作都通过虚表和运行时类型信息进行动态分发。

### 3.2 总体架构

面向对象的 C++ 封装主要由两个部分协作完成：

1. **泛型引擎 (`runtime/include/taihe/object.hpp`)**: 提供了与具体接口无关的、通用的对象创建、生命周期管理和类型转换的模板工具。

2. **接口包装器 (`*.proj.{0,1,2}.hpp`)**: 这些是 IDL 工具根据用户定义的 `.taihe` IDL 文件自动生成的文件。它们为每个 IDL 接口（如 `IBase`, `IFancyObj`）提供了具体的 C++ 包装类如 `IBase`（持有者）, `weak::IBase`（借用者）等，并包含了用于构建 VTable 和 RTTI 的关键 `constexpr` 模板元数据。

当开发者希望将一个自己的 C++ 类（我们称之为 Impl）包装成 Taihe 接口对象时，实际上是 `object.hpp` 中的泛型引擎使用了 `proj.*.hpp` 中为该接口准备好的“蓝图”和“零件”，在编译时根据这个特定的 Impl 类特化相应模板并组装出完整的 ABI 结构。

#### 3.2.1 句柄类型总览

`object.hpp` 中的泛型引擎定义了若干对 view/holder 句柄类型，它们在**类型擦除程度**和**可访问能力**上各有不同。每对句柄类型中，`view` 类型是借用语义（不管理引用计数），`holder` 类型是持有语义（RAII 管理释放责任，共享存储使用引用计数），`holder` 继承自对应的 `view`。

下表汇总了所有句柄类型，从类型擦除程度最高到最低排列：

| 句柄类型 | 模板参数 | 成员 | 编译期已知信息 | 运行时可访问能力 |
|---------|---------|------|--------------|----------------|
| `data_{view,holder}` | 无 | `data_ptr`、空的 `vtbl_ptr_tuple` | 无 | 无直接方法访问能力；仅可通过 RTTI 执行哈希、比较和动态转换 |
| `impl_{view,holder}<Impl>` | `Impl` | `data_ptr`、空的 `vtbl_ptr_tuple` | 具体实现类类型 | 可通过 `operator->`、`operator*` 直接访问 `Impl` 的所有成员方法（静态分发）；不知道实现了哪些接口 |
| `weak::IXxx` / `IXxx` | 无（由代码生成确定） | `vtbl_ptr` + `data_ptr` | 接口类型 | 可通过 `operator->` 访问该接口定义的方法（虚表分发）；不知道底层的具体实现类类型 |
| `impl_{view,holder}<Impl, Is...>` | `Impl`, `InterfaceTypes...` | `data_ptr`、`vtbl_ptr_tuple` | 具体实现类类型 + 接口列表 | 可通过 `operator->` 直接访问 `Impl` 的所有成员方法（静态分发）；可**隐式**转换为已声明的任何接口或其基接口 |

各类型的详细说明如下：

**`data_{view,holder}`**

完全类型擦除的句柄。保存 `data_ptr`，虚表指针元组为空，不包含具体实现类或接口的编译期类型信息。它是所有 Taihe 对象的最小公共表示，是**动态转换的枢纽**——任何 Taihe 接口对象或实现类容器都可以隐式转换为 `data_{view,holder}`，而从 `data_{view,holder}` 到某个具体接口则需要通过该接口的**显式构造函数**完成动态转换。

**`impl_{view,holder}<Impl>`**

保留了具体实现类类型 `Impl` 的句柄。保存指向 `impl_block<Impl>` 的 `data_ptr`，虚表指针元组为空，编译期知道底层实现对象的类型，因此可以通过 `operator->` 和 `operator*` 直接访问 `Impl` 的所有方法（静态分发，无虚表查找）。但它不知道对象实现了哪些 Taihe 接口，因此**不能**隐式转换为任何接口类型。它适合于仅需要操作具体实现类的公开方法、而不关心接口层面交互的场景。

**`weak::IXxx` / `IXxx`**（由代码生成产生）

特定 Taihe 接口的句柄，同时持有 `vtbl_ptr` 和 `data_ptr`。编译期知道接口类型但不知道底层的具体实现类类型，因此方法调用通过虚表分发。它可以隐式转换为其父接口类型（静态转换：指针偏移），或者隐式转换为 `data_{view,holder}`（丢弃 `vtbl_ptr`）。从 `data_{view,holder}` 到接口类型的转换是显式的（动态转换：RTTI 查询）。

**`impl_{view,holder}<Impl, InterfaceTypes...>`**

信息量最完整的句柄。保存 `data_ptr` 和接口虚表指针元组 `vtbl_ptr_tuple`，编译期同时知道具体实现类 `Impl` 和它所实现的接口列表 `InterfaceTypes...`。因此它既可以像未指定接口列表的 `impl_{view,holder}<Impl>` 一样直接访问 `Impl` 的所有方法（静态分发），也可以隐式转换为声明的任何接口类型或其基接口（按静态类型选择已保存的虚表指针），还可以向下隐式转换为 `impl_{view,holder}<Impl>` 以及 `data_{view,holder}`。它是 `taihe::make_holder` 的返回类型。

`interface_{view,holder}<Is...>` 是 `object_{view,holder}<DataBlockHead, Is...>` 的别名，保留接口元组但擦除实现类型；不指定接口时即为 `data_{view,holder}`。生成接口中的 `weak::` 只表示借用，不提供弱引用失效检测。

#### 3.2.2 隐式（静态）转换关系

各句柄类型之间存在明确的隐式转换（向上）关系。所有隐式转换都是静态的，在编译期即可确定，不涉及运行时 RTTI 查询。下图展示了转换方向（箭头表示“可隐式转换为”）：

```
impl_{view,holder}<Impl, Is...>
    ├──→ weak::IXxx / IXxx         (选择已保存的 vtbl_ptr，任何 Is... 及其基接口)
    ├──→ impl_{view,holder}<Impl>  (丢弃接口信息)
    └──→ data_{view,holder}        (完全类型擦除)

impl_{view,holder}<Impl>
    └──→ data_{view,holder}        (丢弃 Impl 类型信息)

weak::IXxx / IXxx
    ├──→ weak::IParent / IParent   (vtbl_ptr 指针偏移)
    └──→ data_{view,holder}        (丢弃 vtbl_ptr)
```

#### 3.2.3 显式（动态）转换关系

- **接口间的动态转换**：从 `data_view` / `data_holder` 到 `weak::IXxx` / `IXxx` 的转换是**显式**的，通过接口的 `explicit` 构造函数触发运行时 RTTI 查询（`qivp_fptr`）。接口句柄和实现类句柄可先擦除为通用句柄再查询；已知接口的静态转换仍按上一节执行。如果对象未实现目标接口则 `vtbl_ptr` 为 `NULL`，可通过 `is_error()` 检查。查询要求有效非空数据指针；`is_error()` 只检查虚表，不能证明借用生命周期有效，也不能据此调用已移动的源对象。
- **恢复具体类型**：从已经擦除了具体 `Impl` 类型信息的句柄到 `impl_{view,holder}<Impl>` 或 `impl_{view,holder}<Impl, ...>` 的转换在当前设计中无法实现。这是因为 `data_ptr` 中不携带编译期的 `Impl` 类型信息，无法安全地恢复。

### 3.3 使用

#### 3.3.1 对象创建

创建 Taihe 接口对象的 C++ 工具函数是 `taihe::make_holder<Impl, InterfaceA, InterfaceB, ...>(args...)`。它接受一个用户定义的具体实现类 `Impl`，以及该实现类所实现的 Taihe 接口列表 `InterfaceA, InterfaceB, ...`，并传递给 `Impl` 的构造函数参数 `Impl(args...)`。

例如，假设 `MyObject` 实现了 `IColor` 和 `IShape` 两个接口中的所有方法，那么我们可以这样创建一个 Taihe 接口对象：

```cpp
auto obj = taihe::make_holder<MyObject, IColor, IShape>(constructor_args...);
```

这个调用的过程如下（模板片段分别位于其所属类的上下文中）：

1. `make_holder<MyObject, IColor, IShape>` 将保存实现对象并附加类型信息的实现块交给 `shareable_object_factory`：

    ```c++
    template<typename Impl, typename... InterfaceTypes, typename... Args>
    auto make_holder(Args &&...args) {
      return shareable_object_factory<impl_block_with_typeinfo<Impl, InterfaceTypes...>>::make_holder(
          std::in_place, std::forward<Args>(args)...);
    }
    ```

2. `impl_holder<Impl, InterfaceTypes...>` 是 `object_holder` 的别名，并继承对应的 `object_view`。它表示保存实现块类型和接口集合的持有句柄；自身没有静态 `make()` 成员：

    ```c++
    template<typename Impl, typename... InterfaceTypes>
    using impl_view = object_view<impl_block<Impl>, InterfaceTypes...>;
    template<typename Impl, typename... InterfaceTypes>
    using impl_holder = object_holder<impl_block<Impl>, InterfaceTypes...>;
    ```

3. 对象的分配在 `shareable_object_factory<ShareableDataBlock>` 内完成。其内部 `pack_unpacker<object_view<DataBlock, InterfaceTypes...>>` 根据句柄类型构造数据块，初始化共享存储并取得各接口虚表：

    ```c++
    template<typename... Args>
    static auto make_holder(Args &&...args) {
      ShareableDataBlock *ptr = new ShareableDataBlock(std::forward<Args>(args)...);
      tobj_init_shareable(ptr, &shareable_rtti);
      return object_holder<DataBlock, InterfaceTypes...>(ptr, ptr->template get_vtbl_ptr<InterfaceTypes>()...);
    }
    ```

4. `impl_block<Impl>` 继承自 `DataBlockHead`，并包含 `Impl` 类的实际内存，通过 `get_impl_ptr()` 访问：

    ```c++
    template<typename Impl>
    struct impl_block : DataBlockHead {
      using impl_type = Impl;

      template<typename... Args>
      explicit impl_block(std::in_place_t, Args &&...args) : impl(std::forward<Args>(args)...) {}

      impl_type *get_impl_ptr() { return &impl; }

    private:
      Impl impl;
    };
    ```

5. `impl_block_with_typeinfo<Impl, InterfaceTypes...>` 是 `with_typeinfo<impl_block<Impl>, InterfaceTypes...>` 的别名。`with_typeinfo` 提供哈希、比较、接口查询和虚表获取；完整 RTTI 则由对象工厂的 `pack_unpacker` 绑定：

    ```c++
    static constexpr TypeInfo shareable_rtti = {
      .hash_fptr = [](DataBlockHead *data_ptr) -> size_t {
        return static_cast<ShareableDataBlock *>(data_ptr)->hash_impl();
      },
      .same_fptr = [](DataBlockHead *data_ptr, DataBlockHead *other_data_ptr) -> bool {
        return static_cast<ShareableDataBlock *>(data_ptr)->same_impl(data_view(other_data_ptr));
      },
      .qivp_fptr = [](DataBlockHead *data_ptr, InterfaceId id) -> void const * {
        return static_cast<ShareableDataBlock *>(data_ptr)->qivp_impl(id);
      },
      .free_fptr = [](DataBlockHead *data_ptr) -> void {
        delete static_cast<ShareableDataBlock *>(data_ptr);
      },
    };
    ```

6. 上面的 `free_fptr` 将指针转回完整的 `ShareableDataBlock` 后删除对象，是步骤 3 中分配操作的逆操作。其在 RTTI 中的回调定义如下：

    ```c++
    .free_fptr = [](DataBlockHead *data_ptr) -> void {
      delete static_cast<ShareableDataBlock *>(data_ptr);
    },
    ```

    动态转换表的查找逻辑被封装在 `with_typeinfo<ImplBlock, RichInterfaceTypes...>::qivp_impl` 中，通过折叠表达式依次调用各接口的查询模板：

    ```c++
    void const *qivp_impl(InterfaceId id) const {
      void const *dest_vtbl_ptr = nullptr;
      bool success = ([&dest_vtbl_ptr, id] {
        void const *cand_vtbl_ptr = RichInterfaceTypes::template qivp_impl<ImplBlock>(id);
        if (cand_vtbl_ptr) {
          dest_vtbl_ptr = cand_vtbl_ptr;
          return true;
        }
        return false;
      }() || ...);
      return success ? dest_vtbl_ptr : nullptr;
    }
    ```

7. `qivp_impl<ImplBlock>` 是生成接口借用类（如 `weak::IColor`）中的静态模板成员函数，定义在 `*.proj.1.hpp` 中。它接受接口 ID，通过 if 链比较当前接口及其父接口的 ID，匹配时返回虚表指针，否则返回 `nullptr`。例如：

    ```c++
    template<typename ImplBlock>
    static constexpr void const *qivp_impl(InterfaceId id) {
      if (id == IColor_iid) {
        return &vtbl_impl<ImplBlock>.ftbl_ptr_0;
      }
      if (id == IBase_iid) {
        return &vtbl_impl<ImplBlock>.ftbl_ptr_1;
      }
      return nullptr;
    }
    ```

8. `vtbl_impl<ImplBlock>` 同样是定义在接口类中的静态模板成员变量。它是具体实现块对于该接口的完整虚表结构体。以下 C++ 投影片段以 `object` 包名为例，ABI 名称由生成器确定：

    ```c++
    template<typename ImplBlock>
    static constexpr object_IColor_vtable vtbl_impl = {
      .ftbl_ptr_0 = &object::weak::IColor::template ftbl_impl<ImplBlock>,
      .ftbl_ptr_1 = &object::weak::IBase::template ftbl_impl<ImplBlock>,
    };
    ```

9. `ftbl_impl<ImplBlock>` 是该实现块对于接口的函数表，声明在 `*.proj.1.hpp`、定义在 `*.proj.2.hpp`。生成器通过 `method_as_abi_func_required_v` 或可选方法的 `method_as_abi_func_optional_v` 选择入口，后者可生成空函数指针以使用默认实现。这些入口使用 `method_calling_convention` 将 ABI 参数转换为 C++ 类型、调用实现方法，并将返回值转换回 ABI 输出参数；可失败方法还需处理 `expected` 错误通道。普通必需方法的入口如下：

    ```c++
    template<typename ImplBlock>
    constexpr object_IColor_ftable object::weak::IColor::ftbl_impl = {
      .version = 0,
      .methods = {
        .getColor = ::taihe::method_as_abi_func_required_v<ImplBlock, &ImplBlock::impl_type::getColor, ::taihe::expected<::taihe::string, ::taihe::error>, ::object::weak::IColor>,
        .setColor = ::taihe::method_as_abi_func_required_v<ImplBlock, &ImplBlock::impl_type::setColor, ::taihe::expected<void, ::taihe::error>, ::object::weak::IColor, ::taihe::string_view>,
      },
    };
    ```

10. `method_calling_convention` 通过 `impl_method_invoker` 构造保留实现块类型的视图。成员函数经视图的 `operator*` 和实现块的 `get_impl_ptr()` 访问业务对象；普通函数或可调用对象采用 `method(self, params...)` 调用形式，其中 `self` 为对象视图：

    ```c++
    template<typename ImplBlock, auto method, typename InterfaceView>
    struct impl_method_invoker {
      object_view<ImplBlock, InterfaceView> self;

      explicit impl_method_invoker(InterfaceView obj)
          : self(static_cast<ImplBlock *>(obj.m_handle.data_ptr), obj.m_handle.vtbl_ptr) {}

      template<typename... Params>
      decltype(auto) operator()(Params &&...params) const {
        if constexpr (std::is_member_function_pointer_v<decltype(method)>) {
          return (*self.*method)(std::forward<Params>(params)...);
        } else {
          return method(self, std::forward<Params>(params)...);
        }
      }
    };
    ```

需要注意的是，通过上述流程创建出来的对象类型是 `taihe::impl_holder<MyObject, IColor, IShape>`，这其实更像是是一个未被类型擦除的，`Impl` 的智能指针，而不是一个具体的 Taihe 接口对象（`IColor` 或 `IShape`）。该对象还保有 `MyObject` 的编译期类型，所有方法调用都是静态分发的（句柄保存的是 `vtbl_ptr_tuple`，而非单个 `vtbl_ptr` 成员），因此可以调用 `MyObject` 的所有方法，包括那些没在 Taihe 接口中声明的方法。

但是，一个 `taihe::impl_holder<MyObject, IColor, IShape>` 对象可以隐式转换为 `IColor`, `IShape` 或者 `IBase`（该对象所实现的所有 Taihe 接口及基接口），从而获得一个真正的 Taihe 接口对象：

```c++
taihe::impl_holder<MyObject, IColor, IShape> obj = ...;
IColor color_obj = obj;          // 隐式转换为 IColor 接口对象（拷贝语义）
IShape shape_obj = obj;          // 隐式转换为 IShape 接口对象（拷贝语义）
IBase base_obj = std::move(obj); // 隐式转换为 IBase 接口对象（移动语义）
```

当尝试将一个 `taihe::impl_holder<...>` 对象隐式转换为某个 Taihe 接口对象（以移动转换为持有者类型为例）时，过程如下：

1. 调用 `object_holder` 的模板转换运算符，通过 `is_interface_holder_type` 及静态虚表转换条件检查目标类型，再将 `data_ptr` 转移给新的接口对象。此过程不读取 `is_holder` 静态成员：

    ```c++
    template<typename InterfaceHolder,
             std::enable_if_t<std::conjunction_v<is_interface_holder_type<InterfaceHolder>,
                                                 is_interface_static_castable_to<InterfaceHolder>>, int> = 0>
    operator InterfaceHolder() && {
      typename InterfaceHolder::abi_type handle = {
        this->interface_static_cast_to<InterfaceHolder>(),
        std::exchange(this->data_ptr, nullptr),
      };
      return InterfaceHolder(handle);
    }
    ```

2. `interface_static_cast_to<InterfaceDest>()` 从句柄保存的 `vtbl_ptr_tuple` 中选择可转换的虚表，再按 `vtable_helper` 的规则转换到目标接口。这里使用的虚表指针在步骤 3 的构造过程中取得；`get_vtbl_ptr` 属于 `with_typeinfo`，不属于 `impl_view`：

    ```c++
    template<typename InterfaceDest>
    typename InterfaceDest::vtable_type const *interface_static_cast_to() const {
      return std::apply(vtable_static_cast_to_from_any<typename InterfaceDest::vtable_type,
                                                       typename InterfaceTypes::vtable_type...>,
                        this->vtbl_ptr_tuple);
    }
    ```

借用转换保持原数据指针；复制为 holder 时必须使用 `tobj_dup` 返回的指针，移动 holder 则转移责任并清空源数据指针。不能将这三种情况统一理解为“原指针引用计数加一”。

#### 3.3.2 静态转换和动态转换

每个 Taihe 接口类（如 `IColor`, `IShape`, `IFancyObj`, `weak::IFancyObj` 等等）都定义了静态转换和动态转换的成员函数，这些函数在 `*.proj.1.hpp` 中生成。

静态转换是隐式的（以 `IFancyObj` 通过移动方式转换为 `IBase` 为例）：

```c++
operator object::IBase() && {
  return object::IBase({
      static_cast_from_IFancyObj_to_IBase(this->m_handle.vtbl_ptr),
      std::exchange(this->m_handle.data_ptr, nullptr),
  });
}
```

所有 Taihe 接口对象都可以被隐式转换为 `taihe::data_{view,holder}`，它们定义在 `object.hpp` 中，表示一个任意/未知类型的 Taihe 对象，只包含 `data_ptr`，没有 `vtbl_ptr`。接口类内的转换函数定义在 `IXxx`, `weak::IXxx` 等类内：

```c++
operator taihe::data_view() const & {
  return taihe::data_view(this->m_handle.data_ptr);
}

operator taihe::data_holder() const & {
  return taihe::data_holder(tobj_dup(this->m_handle.data_ptr));
}
```

此外，每个 Taihe 接口类中也定义了从 `taihe::data_view` 或 `taihe::data_holder` 到该接口的显式动态转换函数（以从 `data_view` 转换为 `weak::IFancyObj` 为例）：

```c++
explicit IFancyObj(::taihe::data_view other)
    : IFancyObj({
          dynamic_cast_to_IFancyObj(other.data_ptr),
          other.data_ptr,
      }) {}
```

这样以来，当尝试从 `IBase` 显式转换为 `weak::IFancyObj` 时，会先将 `IBase` 隐式转换为 `data_view`，然后调用 `weak::IFancyObj` 的构造函数完成动态转换。

#### 3.3.3 方法调用

可以直接在 Taihe 接口对象上通过 `operator->` 访问其接口方法：

```c++
IShape shape_obj = ...;
taihe::expected<taihe::string, taihe::error> result = shape_obj->getShape();
if (result.has_value()) {
  taihe::string shape = std::move(result.value());
  // 使用 shape；失败时从 result.error() 获取错误。
}
```

1. `operator->` 定义在 `weak::IShape` 类中，并被 `IShape` 类继承。调用时，它会将 `m_handle` 成员（一个 `object_IShape_t` 结构体，包含 `vtbl_ptr` 和 `data_ptr`）的指针强制转换为 `weak::IShape::virtual_type const *`：

    ```c++
    virtual_type const *operator->() const & {
      return reinterpret_cast<virtual_type const *>(&m_handle);
    }
    ```

2. `weak::IShape::virtual_type` 的定义在 `proj.2.hpp` 中，其中包含了 `getShape` 方法的实现。在调用时，它通过 `invoke.hpp` 中提供的 `taihe::call_abi_func` 模板函数来完成 ABI 函数的调用。`call_abi_func` 接受返回值类型和参数类型列表作为模板参数，内部自动完成 C++ 类型到 ABI 类型的参数转换（`into_abi`）、ABI 函数调用、以及 ABI 返回值到 C++ 类型的转换（`from_abi`）：

    ```c++
    struct ::object::weak::IShape::virtual_type {
      ::taihe::expected<::taihe::string, ::taihe::error> getShape() const & {
        return ::taihe::call_abi_func<::taihe::expected<::taihe::string, ::taihe::error>, ::object::weak::IShape>(&object_IShape_getShape_m, *reinterpret_cast<::object::weak::IShape const *>(this));
      }

      ::taihe::expected<void, ::taihe::error> setShape(::taihe::string_view s) const & {
        return ::taihe::call_abi_func<::taihe::expected<void, ::taihe::error>, ::object::weak::IShape, ::taihe::string_view>(&object_IShape_setShape_m, *reinterpret_cast<::object::weak::IShape const *>(this), ::std::forward<::taihe::string_view>(s));
      }
    };
    ```

`virtual_type` 只声明当前接口的方法；访问祖先接口方法时，应先转为对应祖先接口。可失败调用先将错误指针置空，被调用侧仅在失败时分配错误 ABI 存储，调用侧移出错误值并释放该存储，成功时才读取 `abi_ret`。这条通道适配 `expected`，不负责捕获任意抛出的 C++ 异常。
