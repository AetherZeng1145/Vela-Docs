# 传感器 sensor

## 接口声明

```
{ "name": "system.sensor" }
```

## 导入模块

```
import sensor from '@system.sensor'
// 或 
const sensor = require('@system.sensor')
```

## 接口定义

### sensor.subscribePressure(OBJECT)

监听压力、压强感应数据

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| callback | Function | 是 | 回调函数 |

#### callback 返回值：

| 参数名 | 类型 | 说明 |
|---|---|---|
| pressure | Number | 压力、压强（hpa） |

#### 示例：

```
sensor.subscribePressure({
  callback: function(data) {
    console.log(`pressure: ${data.pressure}`)
  }
})
```

### sensor.unsubscribePressure()

取消压力、压强感应数据

#### 示例：

```
sensor.unsubscribePressure()
```

### sensor.subscribeAccelerometer(OBJECT)

监听加速度感应数据

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| interval | String | 否 | 回调频率，可选：game、ui、normal |
| callback | Function | 是 | 回调函数 |
| fail | Function | 否 | 失败回调 |

#### interval 的合法值：

| 值 | 说明 |
|---|---|
| game | 适用于游戏，约 20ms/次 |
| ui | 适用于 UI，约 60ms/次 |
| normal | 普通，约 200ms/次 |

#### callback 返回值：

| 参数名 | 类型 | 说明 |
|---|---|---|
| x | Number | x 轴坐标 |
| y | Number | y 轴坐标 |
| z | Number | z 轴坐标 |

#### 示例：

```
sensor.subscribeAccelerometer({
  interval: 'normal',
  callback: function(data) {
    console.log(`x: ${data.x}, y: ${data.y}, z: ${data.z}`)
  }
})
```

### sensor.unsubscribeAccelerometer()

取消监听加速度感应数据

#### 示例：

```
sensor.unsubscribeAccelerometer()
```

### sensor.subscribeCompass(OBJECT)

监听罗盘数据

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| callback | Function | 是 | 回调函数 |
| fail | Function | 否 | 失败回调 |

#### callback 返回值：

| 参数名 | 类型 | 说明 |
|---|---|---|
| direction | Number | 方向角度 |
| accuracy | Number | 精度 |

### sensor.unsubscribeCompass()

取消监听罗盘数据

#### 示例：

```
sensor.unsubscribeCompass()
```

## 支持明细

| 接口 | 支持设备 |
|---|---|
| subscribePressure | Xiaomi Watch S3、小米手环 9 Pro、小米手环 10、Xiaomi Watch S4 |
| subscribeAccelerometer | 小米手环 9 / 9 Pro、小米手环 10 |
| subscribeCompass | Xiaomi Watch S4、REDMI Watch 5、REDMI Watch 6 |
