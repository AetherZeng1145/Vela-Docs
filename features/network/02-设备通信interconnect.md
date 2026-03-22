# 设备通信 interconnect

用于和搭配使用的手机 app 进行通信，收发手机 app 数据。 通信连接会自动建立，应用内不用关心连接的创建和销毁，但是可以注册回调函数来接收连接状态改变的信息，以便于进行相应处理，例如对用户进行提示。

## 接口声明

```
{ "name": "system.interconnect" }
```

## 导入模块

```
import interconnect from '@system.interconnect'
// 或
const interconnect = require('@system.interconnect')
```

## 接口定义

### interconnect.instance()

获取连接对象，在 app 中以单例形式存在，后续的数据收发都是基于这个连接对象

#### 参数：

无

#### 返回值：

interconnect 的链接实例 connect 对象

#### 示例：

```
const connect = interconnect.instance()
```

### connect.getReadyState(OBJECT)

获取 App 连接状态

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| success | Function | 否 | 成功回调 |
| fail | Function | 否 | 失败回调 |

#### success 返回值：

| 属性值 | 类型 | 说明 |
|---|---|---|
| status | Number | 1：连接成功，2：连接断开 |

#### fail 返回值：

| 参数值 | 类型 | 说明 |
|---|---|---|
| data | String | 错误信息 |
| code | Number | 错误码 |

#### 错误码说明：

| 错误码 | 说明 |
|---|---|
| 1006 | 连接断开 |

#### 示例：

```
connect.getReadyState({
  success: (data) => {
    if (data.status === 1) {
      console.log('连接成功')
    } else if (data.status === 2) {
      console.log('连接失败')
    }
  },
  fail: (data, code) => {
    console.log(`handling fail, code = ${code}`)
  }
})
```

### connect.diagnosis(OBJECT)

诊断手表应用和对端应用的连接情况，如果连接成功则返回ok，连接失败则返回失败原因。如果调用时正在连接则等待连接结束后再返回最终状态。

#### 参数：

| 属性 | 类型 | 必填 | 说明 |
|---|---|---|---|
| timeout | Number | 否 | 等待诊断的超时时间，单位毫秒 默认值：10000ms |
| success | Function | 否 | 成功回调 |
| fail | Function | 否 | 失败回调 |

#### success 返回值：

| 属性值 | 类型 | 说明 |
|---|---|---|
| status | Number | 0: OK 链接成功 204：CONNECT_TIMEOUT 连接超时 1001：APP_UNINSTALLED 对端应用未安装 1000：OTHERS 其他链接错误 |

#### fail 返回值：

| 参数值 | 类型 | 说明 |
|---|---|---|
| data | String | 错误信息 |
| code | Number | 错误码 |

#### 示例：

```
connect.diagnosis({
  success: function (data) {
    console.log(`handling success, version = ${data.status}`)
  },
  fail: function (data, code) {
    console.log(`handling fail, code = ${code}`)
  },
})
```

### connect.send(OBJECT)

发送数据到手机 App 端

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| data | Object | 是 | 发送的数据 |
| success | Function | 否 | 成功回调 |
| fail | Function | 否 | 失败回调 |

#### 示例：

```
connect.send({
  data: {
    str: 'test',
    num: 123
  },
  success: ()=>{
    console.log(`handling success`)
  },
  fail: (data, code)=> {
    console.log(`handling fail, errMsg = ${data.data}, errCode = ${data.code}`)
  }
})
```

## 事件

### connect.onmessage

接收手机 App 端数据

#### 回调参数：

| 参数名 | 类型 | 说明 |
|---|---|---|
| data | String | 接收的数据 |

#### 示例：

```
connect.onmessage = (data) => {
  console.log(`received message: ${data.data}`)
}
```

### connect.onopen

连接打开时的回调函数

#### 回调参数：

| 参数名 | 类型 | 说明 |
|---|---|---|
| isReconnected | Boolean | 是否是重新连接 |

#### 示例：

```
connect.onopen = function (data) {
  console.log('connection opened isReconnected: ', data.isReconnected)
}
```

### connect.onclose

连接关闭时的回调函数

#### 回调参数：

| 参数名 | 类型 | 说明 |
|---|---|---|
| code | Number | 链接关闭状态码 |
| data | String | 连接关闭返回的数据 |

#### 示例：

```
connect.onclose = (data) => {
  console.log(`connection closed, reason = ${data.data}, code = ${data.code}`)
}
```

### connect.onerror

连接出错时的回调函数

#### 回调参数：

| 参数名 | 类型 | 说明 |
|---|---|---|
| code | Number | 错误码，见错误码说明 |
| data | String | 错误信息 |

#### 错误码说明：

| 错误码 | 说明 |
|---|---|
| 1000 | 未知错误 |
| 1001 | 手机 APP 未安装 |
| 1006 | 连接断开 |

#### 示例：

```
connect.onerror = (data)=> {
  console.log(`connection error, errMsg = ${data.data}, errCode = ${data.code}`)
}
```

## 开发注意事项

interconnect 通信前提要保证快应用和三方应用安卓端两者的包名及签名保持一致。

- 保证快应用 manifest.json 里 package 字段与 需要接入的三方app 安卓端包名一致。
- 快应用签名需要使用三方应用安卓端签名

参考附录

- 小米穿戴第三方APP能力开放接口文档
- interconnect开发测试demo
