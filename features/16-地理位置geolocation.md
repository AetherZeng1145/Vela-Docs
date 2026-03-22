# 地理位置 geolocation

## 接口声明

```
{ "name": "system.geolocation" }
```

## 导入模块

```
import geolocation from '@system.geolocation'
// 或 
const geolocation = require('@system.geolocation')
```

## 接口定义

### geolocation.getLocation(OBJECT)

获取地理位置

#### 权限要求

需要在 manifest.json 中配置权限：

```
{
  "permissions": [
    { "name": "hapjs.permission.LOCATION" }
  ]
}
```

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| timeout | Number | 否 | 超时时间（ms），默认 30000 |
| success | Function | 是 | 成功回调 |
| fail | Function | 否 | 失败回调 |
| complete | Function | 否 | 执行结束后的回调 |

#### success 返回值：

| 参数名 | 类型 | 说明 |
|---|---|---|
| longitude | Number | 经度 |
| latitude | Number | 纬度 |
| altitude | Number | 海拔（m） |
| speed | Number | 速度（m/s） |
| accuracy | Number | 精确度 |
| accuracyInfo | Object | 精确度信息 |

#### 示例：

```
geolocation.getLocation({
  success: function(data) {
    console.log(`longitude = ${data.longitude}, latitude = ${data.latitude}`)
  },
  fail: function(data, code) {
    console.log(`handling fail, code = ${code}`)
  }
})
```

### geolocation.subscribe(OBJECT)

监听地理位置变化

#### 权限要求

需要在 manifest.json 中配置权限：

```
{
  "permissions": [
    { "name": "hapjs.permission.LOCATION" }
  ]
}
```

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| callback | Function | 是 | 位置变化回调 |
| fail | Function | 否 | 失败回调 |

#### callback 返回值：

| 参数名 | 类型 | 说明 |
|---|---|---|
| longitude | Number | 经度 |
| latitude | Number | 纬度 |
| altitude | Number | 海拔 |
| speed | Number | 速度 |
| accuracy | Number | 精确度 |

#### 示例：

```
geolocation.subscribe({
  callback: function(data) {
    console.log(`longitude = ${data.longitude}, latitude = ${data.latitude}`)
  }
})
```

### geolocation.unsubscribe()

取消监听地理位置

#### 示例：

```
geolocation.unsubscribe()
```

## 支持明细

| 设备产品 | 说明 |
|---|---|
| Xiaomi Watch S3 | 支持 |
| Xiaomi Watch S4 | 支持 |
| REDMI Watch 5 | 支持 |
