# 密码算法 crypto

## 接口声明

```
{ "name": "system.crypto" }
```

## 导入模块

```
import crypto from '@system.crypto'
// 或 
const crypto = require('@system.crypto')
```

## 接口定义

### crypto.hashDigest(OBJECT)

创建数据的哈希摘要

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| data | String/Uint8Array | 否 | 待计算内容，和 uri 二者必须有一个 |
| uri | String | 否 | 待计算文件地址 |
| algo | String | 否 | 算法，默认 SHA256，可选：MD5、SHA1、SHA256、SHA512 |

#### 示例：

```
crypto.hashDigest({
  data: 'test',
  algo: 'SHA256',
  success: function(data) {
    console.log(`hash: ${data}`)
  }
})
```

### crypto.hmacDigest(OBJECT)

创建加密 HMAC 摘要

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| data | String | 是 | 待计算数据 |
| algo | String | 否 | 算法，默认 SHA256 |
| key | String | 是 | 密钥 |
| success | Function | 否 | 成功回调 |
| fail | Function | 否 | 失败回调 |

### crypto.sign(OBJECT)

用于生成签名

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| data | String/Uint8Array | 否 | 被签名文本，和 uri 二者必须有一个 |
| uri | String | 否 | 被签名文件地址 |
| algo | String | 否 | 签名算法，默认 RSA-SHA256 |
| privateKey | String | 是 | 私钥 |
| success | Function | 否 | 成功回调 |
| fail | Function | 否 | 失败回调 |

### crypto.verify(OBJECT)

用于验证签名

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| data | String/Uint8Array | 否 | 被签名文本 |
| uri | String | 否 | 被签名文件地址 |
| algo | String | 否 | 签名算法 |
| signature | String/Uint8Array | 是 | 签名 |
| publicKey | String | 是 | 公钥 |
| success | Function | 否 | 成功回调 |
| fail | Function | 否 | 失败回调 |

### crypto.encrypt(OBJECT)

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| data | String/Uint8Array | 是 | 待加密数据 |
| algo | String | 否 | 加密算法，默认 RSA，可选：AES |
| key | String | 是 | 密钥（base64编码） |
| options | Object | 否 | 加密参数 |

#### RSA 参数options：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| transformation | String | 否 | 加密模式，默认 RSA/None/PKCS1Padding |

#### AES 参数options：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| transformation | String | 否 | 加密模式 |
| iv | String | 否 | 初始向量（base64编码） |

### crypto.decrypt(OBJECT)

解密

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| data | String/Uint8Array | 是 | 待解密数据 |
| algo | String | 否 | 解密算法，默认 RSA |
| key | String | 是 | 密钥（base64编码） |
| options | Object | 否 | 解密参数 |

### crypto.btoa(STRING)

String 对象转 base64 编码

#### 参数：

| 参数名 | 类型 | 描述 |
|---|---|---|
| String | 要编码的字符串 |

#### 返回值：String

### crypto.atob(STRING)

base64 编码解码

#### 参数：

| 参数名 | 类型 | 描述 |
|---|---|---|
| String | 要解码的 base64 字符串 |

#### 返回值：String

## 支持明细

| 设备产品 | 说明 |
|---|---|
| Xiaomi Watch S3 | 支持 |
| Xiaomi Watch S4 | 支持 |
| REDMI Watch 5 | 支持 |
