# ohos.array_buffer (Binary Data Buffer and Typed Arrays)

<!--Del-->
> **Note:**
>
> Currently in the beta phase.
<!--DelEnd-->

This module provides binary data buffer and typed array capabilities, including [ArrayBuffer](#class-arraybuffer) and seven typed arrays ([Int8Array](#class-int8array), [UInt8Array](#class-uint8array), [Int16Array](#class-int16array), [UInt16Array](#class-uint16array), [Int32Array](#class-int32array), [UInt32Array](#class-uint32array), and [Float32Array](#class-float32array)), for storing binary data and reading/writing it in batches by element type.

When you need to process binary data as fixed-width elements (such as Int8 or Float32), or exchange binary data with interfaces such as file and network APIs, use the interfaces of this module.

## Import Module

```cangjie
import kit.CangjieKit.*
```

The interface capabilities of this module (ohos.array_buffer) are encapsulated in CangjieKit and can be used after being imported through `import kit.CangjieKit.*`. For more details about importing Kits, see [Interface Usage Notes](../cj-development-intro.md#interface-usage-notes).

## Usage Instructions

API example code usage instructions:

- If the first line of example code contains a "// index.cj" comment, it indicates that the example can be compiled and run in the "index.cj" file of the Cangjie template project.
- If the example requires obtaining the [Context](../AbilityKit/cj-apis-app-ability-ui_ability.md#class-context) application context, it needs to be configured in the "main_ability.cj" file of the Cangjie template project.

For details about the example project and configuration template mentioned above, refer to [Cangjie Sample Code Notes](../cj-development-intro.md#cangjie-sample-code-notes).

## class ArrayBuffer

```cangjie
public class ArrayBuffer {
    public prop byteLength: Int64
    public init(byteLength: Int64)
}
```

**Description:** Represents a raw buffer of binary data, which is used to store data for the different typed arrays. ArrayBuffers cannot be read from or written to directly, but can be passed to a typed array to interpret the raw buffer as needed. This type is provided for compatibility purposes, aligning with the existing ArkTS APIs.

**Since:** 26.1.0

### prop byteLength

```cangjie
public prop byteLength: Int64
```

**Description:** Length of the ArrayBuffer in bytes.

**Type:** Int64

**Access:** Read-only

**Since:** 26.1.0

### init(Int64)

```cangjie
public init(byteLength: Int64)
```

**Description:** Creates an ArrayBuffer with the given byte length. The allocated memory is initialized to 0.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| byteLength | Int64 | Yes | - | Buffer size in bytes. The value ranges from 0 to 2147483647. |

**Exceptions:**

- IllegalArgumentException: Thrown when byteLength is negative or exceeds 2147483647.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let buffer = ArrayBuffer(8)
```

### func slice(Int64, ?Int64)

```cangjie
public func slice(begin: Int64, end!: Option<Int64> = None): ArrayBuffer
```

**Description:** Selects a range of bytes in this ArrayBuffer to create a new ArrayBuffer.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| begin | Int64 | Yes | - | Start byte index. If a negative number is passed in, it refers to the index of begin + arrayBuffer.byteLength; out-of-range values are truncated automatically. |
| end | ?Int64 | No | None | **Named parameter.** End byte index (exclusive). If a negative number is passed in, it refers to the index of end + arrayBuffer.byteLength; when omitted, it is the byte length of the original ArrayBuffer. |

**Return Value:**

| Type | Description |
|:---|:---|
| [ArrayBuffer](#class-arraybuffer) | New ArrayBuffer generated. |

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let buffer = ArrayBuffer(8)
let head = buffer.slice(0, end: 4)
let tail = buffer.slice(-2)
```

## class Float32Array

```cangjie
public class Float32Array {
    public prop buffer: ArrayBuffer
    public prop byteLength: Int64
    public prop byteOffset: Int64
    public prop length: Int64
    public init(values: Array<Float32>)
    public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
    public init(length: Int64)
}
```

**Description:** A typed array of 32-bit floating-point numbers. The contents are initialized to 0.

**Since:** 26.1.0

### prop buffer

```cangjie
public prop buffer: ArrayBuffer
```

**Description:** Underlying ArrayBuffer used by the typed array.

**Type:** [ArrayBuffer](#class-arraybuffer)

**Access:** Read-only

**Since:** 26.1.0

### prop byteLength

```cangjie
public prop byteLength: Int64
```

**Description:** Number of bytes occupied by the typed array.

**Type:** Int64

**Access:** Read-only

**Since:** 26.1.0

### prop byteOffset

```cangjie
public prop byteOffset: Int64
```

**Description:** Offset between the typed array and the start position of the ArrayBuffer.

**Type:** Int64

**Access:** Read-only

**Since:** 26.1.0

### prop length

```cangjie
public prop length: Int64
```

**Description:** Number of elements in the typed array.

**Type:** Int64

**Access:** Read-only

**Since:** 26.1.0

### init(Array\<Float32>)

```cangjie
public init(values: Array<Float32>)
```

**Description:** Creates an Float32Array from the given element values.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| values | Array\<Float32> | Yes | - | Element values. |

**Exceptions:**

- IllegalArgumentException: Thrown when the total bytes of the element values exceed 2147483647.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Float32Array([Float32(1.5), Float32(-2.5)])
```

### init(ArrayBuffer, Int64, Int64)

```cangjie
public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
```

**Description:** Creates an Float32Array view over the given ArrayBuffer.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| buffer | [ArrayBuffer](#class-arraybuffer) | Yes | - | ArrayBuffer object used to construct the Float32Array. |
| byteOffset | Int64 | No | 0 | **Named parameter.** Byte offset of the buffer, beginning at 0. |
| length | Int64 | No | -1 | **Named parameter.** Length of the Float32Array. The value -1 means the view covers the remaining bytes of the buffer starting from byteOffset; when explicitly specified, the total element bytes must not exceed the remaining bytes. |

**Exceptions:**

- IllegalArgumentException: Thrown when byteOffset is negative, out of the buffer range, or not a multiple of the bytes per element (4 bytes); when length is -1 and the remaining bytes starting from byteOffset is not a multiple of the bytes per element; or when length is another negative value or the total element bytes exceed the remaining bytes.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let buffer = ArrayBuffer(16)
let view = Float32Array(buffer)
let tail = Float32Array(buffer, byteOffset: 4)
let explicit = Float32Array(buffer, byteOffset: 4, length: 2)
```

### init(Int64)

```cangjie
public init(length: Int64)
```

**Description:** Creates an Float32Array with the given length.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| length | Int64 | Yes | - | Number of elements. |

**Exceptions:**

- IllegalArgumentException: Thrown when length is negative or exceeds the maximum number of elements allowed for this type.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Float32Array(4)
```

### operator func \[](Int64)

```cangjie
public operator func [](index: Int64): Float32
```

**Description:** Reads the element at the given index.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| index | Int64 | Yes | - | Element index. |

**Return Value:**

| Type | Description |
|:---|:---|
| Float32 | Element value returned. |

**Exceptions:**

- IllegalArgumentException: Thrown when index is negative or not less than the number of elements.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Float32Array([Float32(1.5), Float32(-2.5)])
let first = array[0]
```

### operator func \[](Int64, Float32)

```cangjie
public operator func [](index: Int64, value!: Float32): Unit
```

**Description:** Writes the element value at the given index.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| index | Int64 | Yes | - | Element index. |
| value | Float32 | Yes | - | **Named parameter.** Element value to write, passed in through a subscript assignment statement such as `array[0] = value`. |

**Exceptions:**

- IllegalArgumentException: Thrown when index is negative or not less than the number of elements.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Float32Array(4)
array[0] = Float32(1.5)
```

## class Int16Array

```cangjie
public class Int16Array {
    public prop buffer: ArrayBuffer
    public prop byteLength: Int64
    public prop byteOffset: Int64
    public prop length: Int64
    public init(values: Array<Int16>)
    public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
    public init(length: Int64)
}
```

**Description:** A typed array of 16-bit signed integers. The contents are initialized to 0.

**Since:** 26.1.0

### prop buffer

```cangjie
public prop buffer: ArrayBuffer
```

**Description:** Underlying ArrayBuffer used by the typed array.

**Type:** [ArrayBuffer](#class-arraybuffer)

**Access:** Read-only

**Since:** 26.1.0

### prop byteLength

```cangjie
public prop byteLength: Int64
```

**Description:** Number of bytes occupied by the typed array.

**Type:** Int64

**Access:** Read-only

**Since:** 26.1.0

### prop byteOffset

```cangjie
public prop byteOffset: Int64
```

**Description:** Offset between the typed array and the start position of the ArrayBuffer.

**Type:** Int64

**Access:** Read-only

**Since:** 26.1.0

### prop length

```cangjie
public prop length: Int64
```

**Description:** Number of elements in the typed array.

**Type:** Int64

**Access:** Read-only

**Since:** 26.1.0

### init(Array\<Int16>)

```cangjie
public init(values: Array<Int16>)
```

**Description:** Creates an Int16Array from the given element values.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| values | Array\<Int16> | Yes | - | Element values. |

**Exceptions:**

- IllegalArgumentException: Thrown when the total bytes of the element values exceed 2147483647.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int16Array([258i16, -2i16])
```

### init(ArrayBuffer, Int64, Int64)

```cangjie
public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
```

**Description:** Creates an Int16Array view over the given ArrayBuffer.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| buffer | [ArrayBuffer](#class-arraybuffer) | Yes | - | ArrayBuffer object used to construct the Int16Array. |
| byteOffset | Int64 | No | 0 | **Named parameter.** Byte offset of the buffer, beginning at 0. |
| length | Int64 | No | -1 | **Named parameter.** Length of the Int16Array. The value -1 means the view covers the remaining bytes of the buffer starting from byteOffset; when explicitly specified, the total element bytes must not exceed the remaining bytes. |

**Exceptions:**

- IllegalArgumentException: Thrown when byteOffset is negative, out of the buffer range, or not a multiple of the bytes per element (2 bytes); when length is -1 and the remaining bytes starting from byteOffset is not a multiple of the bytes per element; or when length is another negative value or the total element bytes exceed the remaining bytes.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let buffer = ArrayBuffer(16)
let view = Int16Array(buffer)
let tail = Int16Array(buffer, byteOffset: 4)
let explicit = Int16Array(buffer, byteOffset: 4, length: 2)
```

### init(Int64)

```cangjie
public init(length: Int64)
```

**Description:** Creates an Int16Array with the given length.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| length | Int64 | Yes | - | Number of elements. |

**Exceptions:**

- IllegalArgumentException: Thrown when length is negative or exceeds the maximum number of elements allowed for this type.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int16Array(4)
```

### operator func \[](Int64)

```cangjie
public operator func [](index: Int64): Int16
```

**Description:** Reads the element at the given index.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| index | Int64 | Yes | - | Element index. |

**Return Value:**

| Type | Description |
|:---|:---|
| Int16 | Element value returned. |

**Exceptions:**

- IllegalArgumentException: Thrown when index is negative or not less than the number of elements.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int16Array([258i16, -2i16])
let first = array[0]
```

### operator func \[](Int64, Int16)

```cangjie
public operator func [](index: Int64, value!: Int16): Unit
```

**Description:** Writes the element value at the given index.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| index | Int64 | Yes | - | Element index. |
| value | Int16 | Yes | - | **Named parameter.** Element value to write, passed in through a subscript assignment statement such as `array[0] = value`. |

**Exceptions:**

- IllegalArgumentException: Thrown when index is negative or not less than the number of elements.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int16Array(4)
array[0] = 100i16
```

## class Int32Array

```cangjie
public class Int32Array {
    public prop buffer: ArrayBuffer
    public prop byteLength: Int64
    public prop byteOffset: Int64
    public prop length: Int64
    public init(values: Array<Int32>)
    public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
    public init(length: Int64)
}
```

**Description:** A typed array of 32-bit signed integers. The contents are initialized to 0.

**Since:** 26.1.0

### prop buffer

```cangjie
public prop buffer: ArrayBuffer
```

**Description:** Underlying ArrayBuffer used by the typed array.

**Type:** [ArrayBuffer](#class-arraybuffer)

**Access:** Read-only

**Since:** 26.1.0

### prop byteLength

```cangjie
public prop byteLength: Int64
```

**Description:** Number of bytes occupied by the typed array.

**Type:** Int64

**Access:** Read-only

**Since:** 26.1.0

### prop byteOffset

```cangjie
public prop byteOffset: Int64
```

**Description:** Offset between the typed array and the start position of the ArrayBuffer.

**Type:** Int64

**Access:** Read-only

**Since:** 26.1.0

### prop length

```cangjie
public prop length: Int64
```

**Description:** Number of elements in the typed array.

**Type:** Int64

**Access:** Read-only

**Since:** 26.1.0

### init(Array\<Int32>)

```cangjie
public init(values: Array<Int32>)
```

**Description:** Creates an Int32Array from the given element values.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| values | Array\<Int32> | Yes | - | Element values. |

**Exceptions:**

- IllegalArgumentException: Thrown when the total bytes of the element values exceed 2147483647.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int32Array([1, -1])
```

### init(ArrayBuffer, Int64, Int64)

```cangjie
public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
```

**Description:** Creates an Int32Array view over the given ArrayBuffer.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| buffer | [ArrayBuffer](#class-arraybuffer) | Yes | - | ArrayBuffer object used to construct the Int32Array. |
| byteOffset | Int64 | No | 0 | **Named parameter.** Byte offset of the buffer, beginning at 0. |
| length | Int64 | No | -1 | **Named parameter.** Length of the Int32Array. The value -1 means the view covers the remaining bytes of the buffer starting from byteOffset; when explicitly specified, the total element bytes must not exceed the remaining bytes. |

**Exceptions:**

- IllegalArgumentException: Thrown when byteOffset is negative, out of the buffer range, or not a multiple of the bytes per element (4 bytes); when length is -1 and the remaining bytes starting from byteOffset is not a multiple of the bytes per element; or when length is another negative value or the total element bytes exceed the remaining bytes.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let buffer = ArrayBuffer(16)
let view = Int32Array(buffer)
let tail = Int32Array(buffer, byteOffset: 4)
let explicit = Int32Array(buffer, byteOffset: 4, length: 2)
```

### init(Int64)

```cangjie
public init(length: Int64)
```

**Description:** Creates an Int32Array with the given length.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| length | Int64 | Yes | - | Number of elements. |

**Exceptions:**

- IllegalArgumentException: Thrown when length is negative or exceeds the maximum number of elements allowed for this type.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int32Array(4)
```

### operator func \[](Int64)

```cangjie
public operator func [](index: Int64): Int32
```

**Description:** Reads the element at the given index.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| index | Int64 | Yes | - | Element index. |

**Return Value:**

| Type | Description |
|:---|:---|
| Int32 | Element value returned. |

**Exceptions:**

- IllegalArgumentException: Thrown when index is negative or not less than the number of elements.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int32Array([1, -1])
let first = array[0]
```

### operator func \[](Int64, Int32)

```cangjie
public operator func [](index: Int64, value!: Int32): Unit
```

**Description:** Writes the element value at the given index.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| index | Int64 | Yes | - | Element index. |
| value | Int32 | Yes | - | **Named parameter.** Element value to write, passed in through a subscript assignment statement such as `array[0] = value`. |

**Exceptions:**

- IllegalArgumentException: Thrown when index is negative or not less than the number of elements.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int32Array(4)
array[0] = 100
```

## class Int8Array

```cangjie
public class Int8Array {
    public prop buffer: ArrayBuffer
    public prop byteLength: Int64
    public prop byteOffset: Int64
    public prop length: Int64
    public init(values: Array<Int8>)
    public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
    public init(length: Int64)
}
```

**Description:** A typed array of 8-bit signed integers. The contents are initialized to 0.

**Since:** 26.1.0

### prop buffer

```cangjie
public prop buffer: ArrayBuffer
```

**Description:** Underlying ArrayBuffer used by the typed array.

**Type:** [ArrayBuffer](#class-arraybuffer)

**Access:** Read-only

**Since:** 26.1.0

### prop byteLength

```cangjie
public prop byteLength: Int64
```

**Description:** Number of bytes occupied by the typed array.

**Type:** Int64

**Access:** Read-only

**Since:** 26.1.0

### prop byteOffset

```cangjie
public prop byteOffset: Int64
```

**Description:** Offset between the typed array and the start position of the ArrayBuffer.

**Type:** Int64

**Access:** Read-only

**Since:** 26.1.0

### prop length

```cangjie
public prop length: Int64
```

**Description:** Number of elements in the typed array.

**Type:** Int64

**Access:** Read-only

**Since:** 26.1.0

### init(Array\<Int8>)

```cangjie
public init(values: Array<Int8>)
```

**Description:** Creates an Int8Array from the given element values.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| values | Array\<Int8> | Yes | - | Element values. |

**Exceptions:**

- IllegalArgumentException: Thrown when the total bytes of the element values exceed 2147483647.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int8Array([-1i8, 0i8, 1i8])
```

### init(ArrayBuffer, Int64, Int64)

```cangjie
public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
```

**Description:** Creates an Int8Array view over the given ArrayBuffer.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| buffer | [ArrayBuffer](#class-arraybuffer) | Yes | - | ArrayBuffer object used to construct the Int8Array. |
| byteOffset | Int64 | No | 0 | **Named parameter.** Byte offset of the buffer, beginning at 0. |
| length | Int64 | No | -1 | **Named parameter.** Length of the Int8Array. The value -1 means the view covers the remaining bytes of the buffer starting from byteOffset; when explicitly specified, the total element bytes must not exceed the remaining bytes. |

**Exceptions:**

- IllegalArgumentException: Thrown when byteOffset is negative, out of the buffer range, or not a multiple of the bytes per element (1 bytes); when length is -1 and the remaining bytes starting from byteOffset is not a multiple of the bytes per element; or when length is another negative value or the total element bytes exceed the remaining bytes.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let buffer = ArrayBuffer(16)
let view = Int8Array(buffer)
let tail = Int8Array(buffer, byteOffset: 4)
let explicit = Int8Array(buffer, byteOffset: 4, length: 2)
```

### init(Int64)

```cangjie
public init(length: Int64)
```

**Description:** Creates an Int8Array with the given length.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| length | Int64 | Yes | - | Number of elements. |

**Exceptions:**

- IllegalArgumentException: Thrown when length is negative or exceeds the maximum number of elements allowed for this type.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int8Array(4)
```

### operator func \[](Int64)

```cangjie
public operator func [](index: Int64): Int8
```

**Description:** Reads the element at the given index.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| index | Int64 | Yes | - | Element index. |

**Return Value:**

| Type | Description |
|:---|:---|
| Int8 | Element value returned. |

**Exceptions:**

- IllegalArgumentException: Thrown when index is negative or not less than the number of elements.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int8Array([-1i8, 0i8, 1i8])
let first = array[0]
```

### operator func \[](Int64, Int8)

```cangjie
public operator func [](index: Int64, value!: Int8): Unit
```

**Description:** Writes the element value at the given index.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| index | Int64 | Yes | - | Element index. |
| value | Int8 | Yes | - | **Named parameter.** Element value to write, passed in through a subscript assignment statement such as `array[0] = value`. |

**Exceptions:**

- IllegalArgumentException: Thrown when index is negative or not less than the number of elements.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int8Array(4)
array[0] = 1i8
```

## class UInt16Array

```cangjie
public class UInt16Array {
    public prop buffer: ArrayBuffer
    public prop byteLength: Int64
    public prop byteOffset: Int64
    public prop length: Int64
    public init(values: Array<UInt16>)
    public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
    public init(length: Int64)
}
```

**Description:** A typed array of 16-bit unsigned integers. The contents are initialized to 0.

**Since:** 26.1.0

### prop buffer

```cangjie
public prop buffer: ArrayBuffer
```

**Description:** Underlying ArrayBuffer used by the typed array.

**Type:** [ArrayBuffer](#class-arraybuffer)

**Access:** Read-only

**Since:** 26.1.0

### prop byteLength

```cangjie
public prop byteLength: Int64
```

**Description:** Number of bytes occupied by the typed array.

**Type:** Int64

**Access:** Read-only

**Since:** 26.1.0

### prop byteOffset

```cangjie
public prop byteOffset: Int64
```

**Description:** Offset between the typed array and the start position of the ArrayBuffer.

**Type:** Int64

**Access:** Read-only

**Since:** 26.1.0

### prop length

```cangjie
public prop length: Int64
```

**Description:** Number of elements in the typed array.

**Type:** Int64

**Access:** Read-only

**Since:** 26.1.0

### init(Array\<UInt16>)

```cangjie
public init(values: Array<UInt16>)
```

**Description:** Creates an UInt16Array from the given element values.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| values | Array\<UInt16> | Yes | - | Element values. |

**Exceptions:**

- IllegalArgumentException: Thrown when the total bytes of the element values exceed 2147483647.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt16Array([48879u16])
```

### init(ArrayBuffer, Int64, Int64)

```cangjie
public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
```

**Description:** Creates an UInt16Array view over the given ArrayBuffer.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| buffer | [ArrayBuffer](#class-arraybuffer) | Yes | - | ArrayBuffer object used to construct the UInt16Array. |
| byteOffset | Int64 | No | 0 | **Named parameter.** Byte offset of the buffer, beginning at 0. |
| length | Int64 | No | -1 | **Named parameter.** Length of the UInt16Array. The value -1 means the view covers the remaining bytes of the buffer starting from byteOffset; when explicitly specified, the total element bytes must not exceed the remaining bytes. |

**Exceptions:**

- IllegalArgumentException: Thrown when byteOffset is negative, out of the buffer range, or not a multiple of the bytes per element (2 bytes); when length is -1 and the remaining bytes starting from byteOffset is not a multiple of the bytes per element; or when length is another negative value or the total element bytes exceed the remaining bytes.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let buffer = ArrayBuffer(16)
let view = UInt16Array(buffer)
let tail = UInt16Array(buffer, byteOffset: 4)
let explicit = UInt16Array(buffer, byteOffset: 4, length: 2)
```

### init(Int64)

```cangjie
public init(length: Int64)
```

**Description:** Creates an UInt16Array with the given length.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| length | Int64 | Yes | - | Number of elements. |

**Exceptions:**

- IllegalArgumentException: Thrown when length is negative or exceeds the maximum number of elements allowed for this type.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt16Array(4)
```

### operator func \[](Int64)

```cangjie
public operator func [](index: Int64): UInt16
```

**Description:** Reads the element at the given index.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| index | Int64 | Yes | - | Element index. |

**Return Value:**

| Type | Description |
|:---|:---|
| UInt16 | Element value returned. |

**Exceptions:**

- IllegalArgumentException: Thrown when index is negative or not less than the number of elements.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt16Array([48879u16])
let first = array[0]
```

### operator func \[](Int64, UInt16)

```cangjie
public operator func [](index: Int64, value!: UInt16): Unit
```

**Description:** Writes the element value at the given index.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| index | Int64 | Yes | - | Element index. |
| value | UInt16 | Yes | - | **Named parameter.** Element value to write, passed in through a subscript assignment statement such as `array[0] = value`. |

**Exceptions:**

- IllegalArgumentException: Thrown when index is negative or not less than the number of elements.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt16Array(4)
array[0] = 100u16
```

## class UInt32Array

```cangjie
public class UInt32Array {
    public prop buffer: ArrayBuffer
    public prop byteLength: Int64
    public prop byteOffset: Int64
    public prop length: Int64
    public init(values: Array<UInt32>)
    public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
    public init(length: Int64)
}
```

**Description:** A typed array of 32-bit unsigned integers. The contents are initialized to 0.

**Since:** 26.1.0

### prop buffer

```cangjie
public prop buffer: ArrayBuffer
```

**Description:** Underlying ArrayBuffer used by the typed array.

**Type:** [ArrayBuffer](#class-arraybuffer)

**Access:** Read-only

**Since:** 26.1.0

### prop byteLength

```cangjie
public prop byteLength: Int64
```

**Description:** Number of bytes occupied by the typed array.

**Type:** Int64

**Access:** Read-only

**Since:** 26.1.0

### prop byteOffset

```cangjie
public prop byteOffset: Int64
```

**Description:** Offset between the typed array and the start position of the ArrayBuffer.

**Type:** Int64

**Access:** Read-only

**Since:** 26.1.0

### prop length

```cangjie
public prop length: Int64
```

**Description:** Number of elements in the typed array.

**Type:** Int64

**Access:** Read-only

**Since:** 26.1.0

### init(Array\<UInt32>)

```cangjie
public init(values: Array<UInt32>)
```

**Description:** Creates an UInt32Array from the given element values.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| values | Array\<UInt32> | Yes | - | Element values. |

**Exceptions:**

- IllegalArgumentException: Thrown when the total bytes of the element values exceed 2147483647.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt32Array([2147483648u32])
```

### init(ArrayBuffer, Int64, Int64)

```cangjie
public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
```

**Description:** Creates an UInt32Array view over the given ArrayBuffer.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| buffer | [ArrayBuffer](#class-arraybuffer) | Yes | - | ArrayBuffer object used to construct the UInt32Array. |
| byteOffset | Int64 | No | 0 | **Named parameter.** Byte offset of the buffer, beginning at 0. |
| length | Int64 | No | -1 | **Named parameter.** Length of the UInt32Array. The value -1 means the view covers the remaining bytes of the buffer starting from byteOffset; when explicitly specified, the total element bytes must not exceed the remaining bytes. |

**Exceptions:**

- IllegalArgumentException: Thrown when byteOffset is negative, out of the buffer range, or not a multiple of the bytes per element (4 bytes); when length is -1 and the remaining bytes starting from byteOffset is not a multiple of the bytes per element; or when length is another negative value or the total element bytes exceed the remaining bytes.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let buffer = ArrayBuffer(16)
let view = UInt32Array(buffer)
let tail = UInt32Array(buffer, byteOffset: 4)
let explicit = UInt32Array(buffer, byteOffset: 4, length: 2)
```

### init(Int64)

```cangjie
public init(length: Int64)
```

**Description:** Creates an UInt32Array with the given length.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| length | Int64 | Yes | - | Number of elements. |

**Exceptions:**

- IllegalArgumentException: Thrown when length is negative or exceeds the maximum number of elements allowed for this type.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt32Array(4)
```

### operator func \[](Int64)

```cangjie
public operator func [](index: Int64): UInt32
```

**Description:** Reads the element at the given index.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| index | Int64 | Yes | - | Element index. |

**Return Value:**

| Type | Description |
|:---|:---|
| UInt32 | Element value returned. |

**Exceptions:**

- IllegalArgumentException: Thrown when index is negative or not less than the number of elements.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt32Array([2147483648u32])
let first = array[0]
```

### operator func \[](Int64, UInt32)

```cangjie
public operator func [](index: Int64, value!: UInt32): Unit
```

**Description:** Writes the element value at the given index.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| index | Int64 | Yes | - | Element index. |
| value | UInt32 | Yes | - | **Named parameter.** Element value to write, passed in through a subscript assignment statement such as `array[0] = value`. |

**Exceptions:**

- IllegalArgumentException: Thrown when index is negative or not less than the number of elements.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt32Array(4)
array[0] = 100u32
```

## class UInt8Array

```cangjie
public class UInt8Array {
    public prop buffer: ArrayBuffer
    public prop byteLength: Int64
    public prop byteOffset: Int64
    public prop length: Int64
    public init(values: Array<UInt8>)
    public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
    public init(length: Int64)
}
```

**Description:** A typed array of 8-bit unsigned integers. The contents are initialized to 0.

**Since:** 26.1.0

### prop buffer

```cangjie
public prop buffer: ArrayBuffer
```

**Description:** Underlying ArrayBuffer used by the typed array.

**Type:** [ArrayBuffer](#class-arraybuffer)

**Access:** Read-only

**Since:** 26.1.0

### prop byteLength

```cangjie
public prop byteLength: Int64
```

**Description:** Number of bytes occupied by the typed array.

**Type:** Int64

**Access:** Read-only

**Since:** 26.1.0

### prop byteOffset

```cangjie
public prop byteOffset: Int64
```

**Description:** Offset between the typed array and the start position of the ArrayBuffer.

**Type:** Int64

**Access:** Read-only

**Since:** 26.1.0

### prop length

```cangjie
public prop length: Int64
```

**Description:** Number of elements in the typed array.

**Type:** Int64

**Access:** Read-only

**Since:** 26.1.0

### init(Array\<UInt8>)

```cangjie
public init(values: Array<UInt8>)
```

**Description:** Creates an UInt8Array from the given element values.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| values | Array\<UInt8> | Yes | - | Element values. |

**Exceptions:**

- IllegalArgumentException: Thrown when the total bytes of the element values exceed 2147483647.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt8Array([10u8, 20u8])
```

### init(ArrayBuffer, Int64, Int64)

```cangjie
public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
```

**Description:** Creates an UInt8Array view over the given ArrayBuffer.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| buffer | [ArrayBuffer](#class-arraybuffer) | Yes | - | ArrayBuffer object used to construct the UInt8Array. |
| byteOffset | Int64 | No | 0 | **Named parameter.** Byte offset of the buffer, beginning at 0. |
| length | Int64 | No | -1 | **Named parameter.** Length of the UInt8Array. The value -1 means the view covers the remaining bytes of the buffer starting from byteOffset; when explicitly specified, the total element bytes must not exceed the remaining bytes. |

**Exceptions:**

- IllegalArgumentException: Thrown when byteOffset is negative, out of the buffer range, or not a multiple of the bytes per element (1 bytes); when length is -1 and the remaining bytes starting from byteOffset is not a multiple of the bytes per element; or when length is another negative value or the total element bytes exceed the remaining bytes.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let buffer = ArrayBuffer(16)
let view = UInt8Array(buffer)
let tail = UInt8Array(buffer, byteOffset: 4)
let explicit = UInt8Array(buffer, byteOffset: 4, length: 2)
```

### init(Int64)

```cangjie
public init(length: Int64)
```

**Description:** Creates an UInt8Array with the given length.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| length | Int64 | Yes | - | Number of elements. |

**Exceptions:**

- IllegalArgumentException: Thrown when length is negative or exceeds the maximum number of elements allowed for this type.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt8Array(4)
```

### operator func \[](Int64)

```cangjie
public operator func [](index: Int64): UInt8
```

**Description:** Reads the element at the given index.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| index | Int64 | Yes | - | Element index. |

**Return Value:**

| Type | Description |
|:---|:---|
| UInt8 | Element value returned. |

**Exceptions:**

- IllegalArgumentException: Thrown when index is negative or not less than the number of elements.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt8Array([10u8, 20u8])
let first = array[0]
```

### operator func \[](Int64, UInt8)

```cangjie
public operator func [](index: Int64, value!: UInt8): Unit
```

**Description:** Writes the element value at the given index.

**Since:** 26.1.0

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| index | Int64 | Yes | - | Element index. |
| value | UInt8 | Yes | - | **Named parameter.** Element value to write, passed in through a subscript assignment statement such as `array[0] = value`. |

**Exceptions:**

- IllegalArgumentException: Thrown when index is negative or not less than the number of elements.

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt8Array(4)
array[0] = 10u8
```

