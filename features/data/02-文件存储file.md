# 文件存储 file

## 接口声明

```
{ "name": "system.file" }
```

## 导入模块

```
import file from '@system.file'
// 或
const file = require('@system.file')
```

## 接口定义

### file.move(OBJECT)

将源文件移动到指定位置

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| srcUri | String | 是 | 源文件的 uri，不能是应用资源路径和 tmp 类型的 uri |
| dstUri | String | 是 | 目标文件的 uri，不能是应用资源路径和 tmp 类型的 uri |
| success | Function | 否 | 成功回调，返回目标文件的 uri |
| fail | Function | 否 | 失败回调 |
| complete | Function | 否 | 执行结束后的回调 |

#### fail 返回错误代码：

| 错误码 | 说明 |
|---|---|
| 202 | 参数错误 |
| 300 | I/O 错误 |

### file.copy(OBJECT)

将源文件复制一份并存储到指定位置

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| srcUri | String | 是 | 源文件的 uri |
| dstUri | String | 是 | 目标文件的 uri，不能是应用资源路径和 tmp 类型的 uri |
| success | Function | 否 | 成功回调，返回目标文件的 uri |
| fail | Function | 否 | 失败回调 |
| complete | Function | 否 | 执行结束后的回调 |

### file.list(OBJECT)

获取指定目录下的文件列表

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| uri | String | 是 | 目录 uri |
| success | Function | 否 | 成功回调 |
| fail | Function | 否 | 失败回调 |
| complete | Function | 否 | 执行结束后的回调 |

#### success 返回值：

| 参数名 | 类型 | 说明 |
|---|---|---|
| fileList | Array | 文件列表，每个文件的格式为{uri:'file1', lastModifiedTime:1234456, length:123456} |

### file.get(OBJECT)

获取本地文件的文件信息

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| uri | String | 是 | 文件的 uri，不能是应用资源路径和 tmp 类型的 uri |
| recursive | Boolean | 否 | 是否递归获取子目录文件列表。默认 false |
| success | Function | 否 | 成功回调 |
| fail | Function | 否 | 失败回调 |
| complete | Function | 否 | 执行结束后的回调 |

#### success 返回值：

| 参数名 | 类型 | 说明 |
|---|---|---|
| uri | String | 文件的 uri |
| length | Number | 文件大小，单位 B。当 type = dir 时，返回0 |
| lastModifiedTime | Number | 文件的保存时的时间戳 |
| type | String | 文件类型，dir：目录；file：文件 |
| subFiles | Array | 当 type = dir 时，返回目录中的文件列表 |

### file.delete(OBJECT)

删除本地存储的文件

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| uri | String | 是 | 需要删除的文件 uri，不能是应用资源路径和 tmp 类型的 uri |
| success | Function | 否 | 成功回调 |
| fail | Function | 否 | 失败回调 |
| complete | Function | 否 | 执行结束后的回调 |

### file.writeText(OBJECT)

写文本到文件

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| uri | String | 是 | 本地文件路径，不支持资源文件路径和 tmp 分区，如果文件不存在会创建文件 |
| text | String | 是 | 需要写入的字符串 |
| encoding | String | 否 | 编码格式，默认 UTF-8 |
| append | Boolean | 否 | 是否追加模式，默认 false |
| success | Function | 否 | 成功回调 |
| fail | Function | 否 | 失败回调 |
| complete | Function | 否 | 执行结束后的回调 |

### file.writeArrayBuffer(OBJECT)

写 Buffer 到文件

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| uri | String | 是 | 本地文件路径 |
| buffer | Uint8Array | 是 | 需要写入的 Buffer |
| position | Number | 否 | 指向文件开始写入数据的位置的偏移量，默认 0 |
| append | Boolean | 否 | 是否追加模式，默认 false |
| success | Function | 否 | 成功回调 |
| fail | Function | 否 | 失败回调 |
| complete | Function | 否 | 执行结束后的回调 |

### file.readText(OBJECT)

从文件中读取文本

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| uri | String | 是 | 本地文件路径，支持应用资源路径 |
| encoding | String | 否 | 编码格式，默认 UTF-8 |
| success | Function | 否 | 成功回调 |
| fail | Function | 否 | 失败回调 |
| complete | Function | 否 | 执行结束后的回调 |

#### success 返回值：

| 参数名 | 类型 | 说明 |
|---|---|---|
| text | String | 读取的文本 |

### file.readArrayBuffer(OBJECT)

从文件中读取 Buffer

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| uri | String | 是 | 本地文件路径 |
| position | Number | 否 | 读取的起始位置，默认值为文件的起始位置 |
| length | Number | 否 | 读取的长度，不填写则读取到文件结尾 |
| success | Function | 否 | 成功回调 |
| fail | Function | 否 | 失败回调 |
| complete | Function | 否 | 执行结束后的回调 |

#### success 返回值：

| 参数名 | 类型 | 说明 |
|---|---|---|
| buffer | Uint8Array | 读取的文件内容 |

### file.access(OBJECT)

判断文件或目录是否存在

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| uri | String | 是 | 目录或文件 uri |
| success | Function | 否 | 成功回调 |
| fail | Function | 否 | 失败回调 |
| complete | Function | 否 | 执行结束后的回调 |

### file.mkdir(OBJECT)

创建目录

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| uri | String | 是 | 目录的 uri |
| recursive | Boolean | 否 | 是否递归创建该目录的上级目录后再创建该目录。默认 false |
| success | Function | 否 | 成功回调 |
| fail | Function | 否 | 失败回调 |
| complete | Function | 否 | 执行结束后的回调 |

### file.rmdir(OBJECT)

删除目录

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| uri | String | 是 | 目录的 uri |
| recursive | Boolean | 否 | 是否递归删除子文件和子目录。默认 false |
| success | Function | 否 | 成功回调 |
| fail | Function | 否 | 失败回调 |
| complete | Function | 否 | 执行结束后的回调 |

> 注意：当您使用文件写入接口时，请务必注意及时清理无用的文件，特别是在 IoT 设备内存较小的情况下，可以避免内存过载和应用崩溃的问题。
