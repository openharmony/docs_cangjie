# API接口说明模板（仓颉版）

## 总体写作说明

> **说明：**
>
> 所有的写作说明，在完成写作后，都要删除。

| 序号 | 说明项 | 细则 |
| --- | ----- | ---- |
|1|客户化写作基本要求| **写作中，请变身开发者，对于开发者使用该API时所需的使用场景、参数选取原则、开发建议/经验、示例等信息进行清晰描述，达到指导开发者顺利使用本API进行开发的目标。** |
|2|上传路径|文档路径：<br>docs_cangjie/zh-cn/application-dev/reference/xxx（可能为XxxKit、arkui-cj、ArkData等）<br>图片路径：<br>API参考的公共章节：docs_cangjie/zh-cn/application-dev/reference/figures<br>API各模块：docs_cangjie/zh-cn/application-dev/reference/xxx/figures<br>并在markdown文件中通过路径!\[](figures/xxx.png)引用。|
|3|文件命名|一个package对应一篇API文档，文件名称为`cj-apis-包名ohos后面的部分.md`，全小写，包名中的`.`使用`-`代替。<br>例如，**ohos.multimedia.audio**包对应的文档命名为**cj-apis-multimedia-audio.md** |
|4|目录修改|增删文件时，需要修改对应的`README`和`website`，即`docs_cangjie/zh-cn/application-dev/reference/XxxKit/README_zh.md`和`docs_cangjie/zh-cn/application-dev/website.md`。 |
|5|文档结构|- 导入模块<br>- 权限列表（如不涉及请删除）<br>- 使用说明<br>- API（const、let/var、func、interface、class、struct、enum、type...）<br> API按上述类型顺序展示，同类型的按API字母序，请注意排列。 |
|6|示例代码规范|参考[示例规范](#示例规范) |
|7|链接写法|格式：\[链接文字](链接内容)<br>跨文件夹链接：\[指南](../../xxx/xxx.md)，一个`../`表示上移一层文件夹。<br>页面内链接：\[class A](#class-a)，链接文字和需要链接到的标题尽量保持一致，全小写无特殊符号无标签。**注意**：如果文中提到仓颉自定义类型，均需添加链接。 |
|8|废弃API |如果源码中API对应的`APILevel`注解中有`deprecated`字段，在文档对应标题结尾加上`<sup>(deprecated)</sup>`，并在功能描述结尾加上注意事项：<br>> \**注意：**<br>><br>> 从xx版本开始废弃不再使用 / 未来版本即将废弃, 可使用xxx替代。 |
|9|说明/告警格式|\> \*\*说明：**<br>><br>> - xxx<br>> - xxx（如果只有一条内容，去掉无序列表-）|
|10|泛型类型加`\`转义符|API类型若为泛型，形如`A<B>`、`A<B<C>>`，<>中的内容在markdown文本中不会显示，请在<前加转义符`\`，正确写法为`A\<B>`、`A\<B\<C>>`。|

## cj.d标签与文档字段的对应关系

在cj.d源码中，公开的API均添加了自定义注解APILevel，其中涉及的字段与文档描述字段的对应关系详见下表。

> 以下字段均需下沉到每一个API中。

| APILevel的字段 | 含义 | 文档字段 |
| ---------- | ---- | ------- |
| since | 起始版本 | \*\*起始版本：** xx |
| syscap | 系统能力 | \*\*系统能力：** SystemCapability.xxx.xxx |
| permission | 需要权限 |  1. 如果仅涉及一个权限，格式：<br>    **需要权限**：ohos.permission.xxxx   <br>2. 如果该接口涉及多个权限，则采用“和、或”进行分割，格式：<br>    **需要权限**：ohos.permission.A 和 ohos.permission.B<br>    **需要权限**：ohos.permission.A 或 ohos.permission.B <br>3. 涉及版本变更时，“需要权限”后跟当前版本的权限要求，历史版本的权限要求换行按列表描述，样例：<br>**需要权限**：ohos.permission.A <br>- 在API (y-1)时，需要申请权限ohos.permission.A和B。<br>- 从API y开始，仅需申请ohos.permission.A。<br>4. 仅在某些固定场景下，需要申请权限。“需要权限”后跟cj.d中的permission保持一致，再补充情况说明，分为两类情况，当情况较为简单时，可采用括号补充描述；当情况较为复杂时，换行描述。<br>样例1：<br> **需要权限**：ohos.permission.A（仅当创建窗口类型为AA时需要申请）<br>样例2：<br> **需要权限**：ohos.permission.A<br>- 当应用处于xx情况时，需要同步申请ohos.permission.B。<br>- 当应用处于yy情况时，无需申请任何权限。|

## 示例规范

所有的示例代码采用代码块的样式，并标记开发语言。

仓颉语言标注`cangjie`、ArkTS标注`ts`、C语言标注`c`、C++语言标注`cpp`。

```cangjie
// 1. 所有的示例代码需要进行自检，确保运行结果符合预期。
// 2. 不能出现缺符号、变量前后不一致等低错。
// 3. 所有使用到的变量要进行声明。
// 4. 接口传参异常时，需验证代码能否捕获错误，抛出对应错误码。即：如果API中包含错误码描述，示例中应使用try-catch捕获错误信息；如果不涉及错误码，则正常添加示例代码即可。

// 5. 不允许直接写参数名，必须是可使用、易替代的实际用例。如果非用户自定义填写，需通过注释进行说明。
// 例如：let result = xxx.createExample(parameterOne); // parameterOne由扫描自动获取

// 6. 示例中不允许出现硬编码。如涉及，需将硬编码换成显示占位符：
// let test_passwd = YOUR_PASSWD // 请输入密钥

// 7. 示例中不允许出现真实的三方网址。如涉及，需使用"exmple.com"代替。

// 8. 注释要精简、突出要点。在中文文档中，注释需使用中文（常见术语或参数名除外）。需提供注释的典型场景还有：
//   - 当代码不能说明变量命名的具体含义，或不能说明代码逻辑时，必须提供注释。
//   - 涉及到复杂算法或特殊语法时，必须提供注释。

// 9. 示例上方需添加示例自动看护标签。
//   - <!-- compile -->：仅编译检查，期望编译成功。
//   - <!-- compile.error -->：仅编译检查，期望编译失败（反例）。
//   - <!-- run -->：编译且运行检查，期望编译且运行成功。
//   - <!-- verify -->：验证结果检查，结果使用`text`呈现，期望示例结果和实际结果一致。
//   - <!-- code_check_manual -->：示例无法被自动编译运行，需手动验证。
//   - <!-- code_no_check -->：伪代码，无需编译运行。

<!--compile-->

try {
    ...
} catch (e: BusinessException) {
    AppLog.error("ErrorCode: ${e.code}, ErrorMessage: ${e.message}")
}
```

## 其他说明

### 父类型

若API声明（扩展除外）中存在 `<:` ，则其后面的类型为父类型。

注意一种特殊情况：若类型A声明中的父类型B对外不可见，则寻找整条继承链上与A最近的公开父类型，体现在文档（声明、父类型字段）中。如果没有公开父类型，则文档中不体现。

**示例1（单个父类型）：**

```cangjie
public class A <: B
```

**功能：** xxx

**父类型：**

- [B](link)

> 如果父类型未公开，不体现

**示例2（多个父类型）：**

```cangjie
abstract sealed class A <: B & C
```

**功能：** xxx

**父类型：**

- [B]()
- [C]()

### 默认值未公开

- 代码里**函数参数/变量的默认值是非公开常量**（基础数值类型）：文档用数值字面量作为初始值。

  代码：

  ```cangjie
  const NUMBER_ONE: Int64 = 1
  public var number: Int64 = NUMBER_ONE
  ```

  文档：

  ```cangjie
  public var number: Int64 = 1
  ```

- 代码里**公开变量的初始值是公开类型的非公开构造方式**：文档不写初始值，只写类型，文字说明其初始值含义。

  代码：

  ```cangjie
  public static let compact: WriteConfig = WriteConfig(_newline: "", _indent: "", ...)
  ```

  文档：

  ```cangjie
  public static let compact: WriteConfig
  （在功能里说明）初始值是一个 newline 为 "xx"、indent 为 "xx"...的 WriteConfig 对象。
  ```

- 代码里**函数参数默认值是非公开构造方式**：代码加一个公开常量。

- 代码里**函数返回值非公开**：代码规范层面分析。

***

# 文档标题

> *写作说明*
>
> 1. **文档标题**：`包名（功能）`，要求使用中文短语概括本模块功能；但如果部分概念术语使用英文更便于开发者理解，可以直接使用。如Ability、SIM卡管理等。
> 2. **标题层级**：
>     - 二级标题：package中的全局API。如：const、var/let、function、interface、class、struct、enum、type等；
>     - 三级标题：全局API的子成员。如：class下的const、var、let、init、function等。
> 3. 每篇API文档以包为单元进行撰写，子包和父包应当分为两个文档。

<!--Del-->
> **说明：**
>
> 当前为Beta阶段。
<!--DelEnd-->

模块描述。此处对该模块的定义、功能、使用场景、使用建议进行描述，采用如下固定句式。

**（模块介绍，可选）** xxx是xxx。

**（功能描述，必选）** 提供xxx能力，包括xxx、xxx等，用于xxx。（当模块名不够语义化时，推荐此句式）/xxx模块，用于xxx、xxx。（当模块名已经表达了清晰的语义时，推荐此句式）

**（使用场景，可选）** 当需要xxx时，使用本模块API xxx。

**（使用建议或注意事项，可选）** 本模块API可与xxx联合使用，以提升开发效率……。

**举例1**：“后台任务管理模块”的模块描述示例

```text
本模块提供后台任务管理能力。

当应用或业务模块处于后台（无可见界面）时，如果有需要继续执行或者后续执行的业务，可基于业务类型，申请短时任务延迟挂起（Suspend），或长时任务避免进入挂起状态。
```

**举例2**：“拨打电话模块”的模块描述示例

```text
本模块提供呼叫管理能力，包括拨打电话、跳转到拨号界面、获取通话状态、格式化电话号码等。

如需订阅通话状态，请使用observer.on('callStateChange')。
```

**举例3**：“分布式数据管理模块”的模块描述示例

```text
分布式数据管理模块为应用程序提供不同设备间数据库的分布式协同能力。

通过调用分布式数据各个接口，应用程序可将数据保存到分布式数据库中，并可对分布式数据库中的数据进行增加、删除、修改、查询、同步等操作。
```

## 导入模块

> *写作说明*
>
> 必选，从开发者角度出发，写kit粒度的导入。

```cangjie
import kit.xxx.*
```

## 权限列表

> *写作说明*
>
> 可选，如果没有需要的权限可删除此二级标题。

ohos.permission.xxx

ohos.permission.xxx

## 使用说明

> *写作说明*
>
> 给出使用上的特殊要求、限制或情况。
> 可选，如果不涉及可删除此二级标题。
> 如果本文档涉及API示例，则需提供以下内容：

API示例代码使用说明：

- 若示例代码首行有“// index.cj”注释，表示该示例可在仓颉模板工程的“index.cj”文件中编译运行。
- 若示例需获取[Context](../../application-dev/reference/AbilityKit/cj-apis-app-ability-ui_ability.md#class-context)应用上下文，需在仓颉模板工程中的“main_ability.cj”文件中进行配置。

上述示例工程及配置模板详见[仓颉示例代码说明](../../application-dev/reference/cj-development-intro.md#仓颉示例代码说明)。

## const XXX

> *写作说明*
>
> 1. 可选，如果没有`全局常量`可删除。如果有多个常量，请分多个二级标题内容描述，并按字母序展示。
> 2. 需给出的内容为：签名、功能、类型、需要权限（可选）、系统能力、起始版本。

```cangjie
public const XXX: Type = DEFAULT
```

**功能：** xxx。

**类型：** [Type]()。

**系统能力：** SystemCapability.xxx.xxx

**起始版本：** xx

## let xxx

> *写作说明*
>
> 1. 可选，如果没有`全局变量`可删除。如果有多个变量，请分多个二级标题内容描述，并按字母序展示。
> 2. 需给出的内容为：签名、功能、类型、需要权限（可选）、读写能力、系统能力、起始版本。

```cangjie
public let XXX: Type
```

**功能：** xxx。

**类型：** [Type]()。

**读写能力：** 只读/可读写（var是可读写，let是只读）

**系统能力：** SystemCapability.xxx.xxx

**起始版本：** xx

## var xxx

参考[let](#let-xxx)

## static func xxx(Type1, Type2, ...)

参考[func](#func-xxxtype1-type2-)

## func xxx(Type1, Type2, ...)

> *写作说明*
>
> 1. 可选，如果没有`全局函数`可删除。如果有多个函数，请分多个二级标题内容描述，并按字母序展示。
>
> 2. 二级标题为`func + 函数名称 + (各入参类型，与签名中顺序一致)`。如无参也需加`()`。
>
> 3. 需给出的内容为：签名、功能、需要权限（可选）、系统能力、起始版本、参数（若涉及）、返回值（若涉及）、异常（若涉及）、示例。
>
> 4. **方法描述**：对方法实现的功能进行描述，包括其使用的前提条件（*如：在xx方法调用后才能调用、需要确保网络已连接……*）、使用之后的影响（*如：调用该接口后再进行xx将不起效*）等。
>
> 5. **表格内换行**：在表格中，换行采用特殊标记\<br>；在普通正文中描述中，增加空行即代表换行。
>
> 6. **参数表格**：参数顺序、参数名、参数类型应严格与签名中保持一致；根据签名中**参数是否有形如`= DEFAULT`的默认值**（无=为必填，默认值列填`-`；反之非必填，默认值列填=后的默认值）和**形参最后一个非命名参数是否是Array**（若满足，则为变长参数，为可选参数；反之为必填参数）来判断是否必填；根据签名中参数名后是否有`!`来判断是否为命名参数，有则在“说明”列开头加上**命名参数。**
>
> 7. 示例为必选项，需严格遵守[示例规范](#示例规范)。

```cangjie
public func funcName(param1: Type1, param2!: Type2 = DEFAULT, param3: ?Type3): ReturnType
```

**功能：** xxx。

**需要权限：** ohos.permission.xxx

**系统能力：** SystemCapability.xxx.xxx

**起始版本：** xx

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| ----- | --- | ---- | --- | --- |
| param1 | Type1 | 是 | - | 参数描述（包括参数的含义与用途、使用场景、选取建议、参数间关联关系等）。另需包含以下内容：<br>1. 参数取值说明（包括取值范围、单位、默认值、取值原则或建议值；<br>2. 边界值涉及限制/异常时，需讲明具体场景；<br>3. 如果有固定格式，需要给出格式样例，尤其是URI）；<br>4. 非必填参数，或默认值为None时，需说明不填写该参数或为None的含义或后果。<br>5. 自定义类型需要进行建链说明。 |
| param2 | Type2 | 否 | DEFAULT | **命名参数。** 参数描述。 |
| param3 | ?Type3 | 是 | - | 参数描述。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| ReturnType | 返回值描述。需包含以下内容：<br>1. 取到返回值之后，可以用来做什么。<br>2. 返回值如果可枚举，需枚举说明返回值意义。<br>3. 返回值如果为某个具体值/格式，需和实际实现保持一致。  |

**异常：**

- XxxException：对应错误码如下表，详见[xxx错误码]()。*（链接到对应模块的错误码参考文档）*

  | 错误码ID | 错误信息 |
  | ------- | ------- |
  | xxxx  | The parameter is invalid. |
  | xxxx  | ... |

**示例：**

```cangjie

try {
    ...
} catch (e: BusinessException) {
    AppLog.error("ErrorCode: ${e.code}, ErrorMessage: ${e.message}")
}
```

## interface XXX

> *写作说明*
>
> 1. 可选，如果没有可删除。如果有多个interface，请分多个二级标题内容描述，并按字母序展示。
>
> 2. 此二级标题需给出的内容为：签名、功能、需要权限（若涉及）、系统能力、起始版本、父类型（若涉及）、扩展（若涉及）、示例。
>
> 3. interface中的每个prop、function单独新建三级标题，顺序为prop、func，同类型内部按字母序展示。
>
> 4. **注意可见性**：若该interface继承的包可见性为非public，则该interface不应当体现在文档中。

```cangjie
public interface XXX
```

**功能：** interface描述。如果有使用限制，需要在此说明。例如，是否有前提条件，是否需要通过什么方法先构造一个实例等。

**需要权限：** ohos.permission.xxx

**系统能力：** SystemCapability.xxx.xxx

**起始版本：** xx

**扩展：**

- [extend XXX <: Interface1 & Interface2](#extend-xxx--interface1--interface2)

### prop property1

> *写作说明*
>
> 1. 可选，如果没有属性可删除此二级标题。
>
> 2. 类型如果为自定义类型，需要建立链接到对应的interface或enum中。
>
> 3. 需给出的内容为：签名、功能、需要权限（若涉及）、系统能力、起始版本。
>
> 4. **读写能力**：根据签名中是否有mut关键字来判断，有mut为可读写，反之为只读。

```cangjie
public mut prop xxx: Type
```

**功能：** ……。

**类型：** [Type]()

**读写能力：** 只读/可读写

**系统能力：** SystemCapability.xxx.xxx

**起始版本：** xx

### func xx(Type1)

参考[func](#func-xxxtype1-type2-)

## class XXX

> *写作说明*
>
> 1. 可选，如果没有可删除。如果有多个class，请分多个二级标题内容描述，并按字母序展示。
>
> 2. 此二级标题需给出的内容为：签名、功能、需要权限（可选）、系统能力、起始版本、父类型（若涉及）、扩展（若涉及）、示例。
>
> 3. class中的每个const、let/var、function单独新建三级标题，顺序为const、let、var、init、func等，同类型按字母序排序展示。
>
> 4. **注意可见性**：若该class继承的包可见性为非public，则该class不在文档中体现。

```cangjie
public class XXX <: ParentClass
```

**功能：** ……。

**需要权限：** ohos.permission.xxx

**系统能力：** SystemCapability.xxx.xxx

**起始版本：** xx

**父类型：**

- [ParentClass]()

**扩展：**

- [extend XXX](#extend-xxx)
- [extend XXX <: Interface1 & Interface2](#extend-xxx--interface1--interface2)

**示例：**

参考[示例规范](#示例规范)

### const CONST_XXX

参考[const](#const-xxx)

### let/var variable

参考[let/var](#let-xxx)

### init(Types)

标题名为`init(Types)`，其余参考[func](#func-xxxtype1-type2-)

### func xxx(Types)

参考[func](#func-xxxtype1-type2-)

## struct XXX

参考[class](#class-xxx)

## enum XXX

> *写作说明*
>
> 1. 可选，如果没有可删除。如果有多个枚举，请分多个二级标题内容描述，并按字母序展示。
>
> 2. 此二级标题需给出的内容为：签名、功能、需要权限（可选）、系统能力、起始版本、父类型（若涉及）、示例。
>
> 3. enum中的每个公开构造器、function单独新建三级标题，顺序为构造器、成员函数，同类型按字母序排序展示。

```cangjie
public enum XXX
```

**功能：** 在此处给出该枚举类型的简要描述。如：表示连接的充电器类型的枚举。

**需要权限：** ohos.permission.xxx

**系统能力：** SystemCapability.xxx.xxx

**起始版本：** xx

### NAME1

```cangjie
NAME1
```

**功能：**……。

**系统能力：** SystemCapability.xxx.xxx

**起始版本：** xx（与代码注解中的APILEVEL保持一致）

### NAME2(Int)

```cangjie
NAME2(...)
```

**功能：** ……。（带参数的枚举构造器）

**系统能力：** SystemCapability.xxx.xxx

**起始版本：** xx

## type XXX

> *写作说明*
>
> 1. 可选，如果没有可删除此二级标题，对应cj.d中的type定义。
>
> 2. 如果取值为固定值，如字符串、已定义的枚举值等，需说明其数据类型和指定取值；如果取值为指定类型，需说明是否可取该类型任意值，还是有取值范围。
>
> 3. 类型如果为自定义类型，需要建立对应超链接。

```cangjie
public type XXX = xx
```

**功能：** ……。

**类型：** [xx]()

（如果类型为lambda表达式`(Type1, Type2) -> ReturnType`，按需提供如下**类型参数**和**类型返回值**表格）

|类型参数|说明|
| --- | --- |
|[Type1]()|（类型参数具体含义）|
|[Type2]()|...|

|类型返回值|说明|
| --- | --- |
|[ReturnType]()|（类型返回值具体含义）|

## `@XX1` 宏

> *写作说明*
>
> 1. 可选，如果没有可删除此二级标题，对应cj.d中的macro定义。
> 2. 宏(macro)按 **普通宏（单参数）、属性宏（双参数）顺序** 展示。普通宏、属性宏分别按 **字母顺序** 排列。

**功能：** (*一句话概述宏功能*)

(*功能描述，详细介绍宏功能及使用注意事项*)

**宏参数：** xxx

**示例：**

xxx

## `@XX2` 属性宏

**功能：** (*一句话概述宏功能*)

(*功能描述，详细介绍宏功能及使用注意事项*)

**宏属性：** xxx

**宏参数：** xxx

**示例：**

xxx

## extend XXX

> *写作说明*
>
> 1. 可选，如果没有可删除此二级标题，对应cj.d中的type定义。
> 2. 扩展(extend)按 [直接扩展](#extend-xxx)、[接口扩展](#extend-xxx--interface1--interface2)的顺序展示。直接扩展、接口扩展分别按 **字母顺序** 排列。扩展下的子API顺序参考[class](#class-xxx)子API顺序。
> 3. extend文档写在其代码定义的package中。
> 4. extend文档中需要体现的成员与其.cj.d中的实现保持一致。
> 5. extend文档需要通过 `扩展`、`被扩展类型`、`扩展接口`这些字段来体现其关联关系。
>
>    - `扩展`字段：写在被扩展类型的文档中，参考[class](#class-xxx)、[interface](#interface-xxx)。
>    - `被扩展类型`字段：写在扩展定义文档中，包括直接扩展和接口扩展文档，参考[extend](#extend-xxx)。
>    - `扩展接口`字段：写在扩展定义文档中，仅在接口扩展文档中涉及，参考[extend](#extend-xxx)。
>
> 6. 扩展与被扩展API需要提供互相链接，来体现扩展关系（如果是标准库的类型，则提供标准库开源仓中对应的网页链接）。详见示例。

```cangjie
extend XXX
```

**功能：** ……。

**被扩展类型：**

- [XXX](#class-xxx)

### func a()

参考[func xxx](#func-xxxtype1-type2-)。

### func b()

参考[func xxx](#func-xxxtype1-type2-)。

## extend XXX <: Interface1 & Interface2

```cangjie
extend XXX <: Interface1 & Interface2（接口扩展）
```

**功能：** ……。

**被扩展类型：**

- [XXX](#class-xxx)

**扩展接口：**

- [Interface1](#interface-xxx)
- [Interface2](#interface-xxx)

### func a()

参考[func xxx](#func-xxxtype1-type2-)。

### func b()

参考[func xxx](#func-xxxtype1-type2-)。
