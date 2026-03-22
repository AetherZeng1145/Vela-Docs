# 应用上下文 app

## 接口声明

无需声明

## 导入模块

```
import app from '@system.app'
// 或 
const app = require('@system.app')
```

## 接口定义

### app.getInfo()

获取当前应用信息

#### 参数：

无

#### 返回值：

| 参数名 | 类型 | 说明 |
|---|---|---|
| packageName | String | 应用包名 |
| icon | String | 应用图标路径 |
| name | String | 应用名称 |
| versionName | String | 应用版本名称 |
| versionCode | Integer | 应用版本号 |
| logLevel | String | log 级别 |
| source | Object | 应用来源 |

#### source参数说明：

| 参数名 | 类型 | 说明 |
|---|---|---|
| packageName | String | 来源 app 的包名 |
| type | String | 来源类型，可选值：shortcut、push、url、barcode、nfc、bluetooth、other |

#### 示例：

```
console.log(JSON.stringify(app.getInfo()))
// 输出: {"packageName":"com.example.demo","name":"demo","versionName":"1.0.0","versionCode":1,"icon":"/common/logo.png","logLevel":"debug","source":{"packageName":"","type":"shortcut"}}
```

### app.terminate()

退出当前应用

#### 参数：

无

#### 示例：

```
app.terminate()
```

### app.canIUse()

查询能力是否可用

#### 参数：

| 参数名 | 类型 | 描述 |
|---|---|---|
| String | 要查询的能力，格式见下方 |

#### 返回值：

Boolean

#### 入参格式

**查询接口**
```
// 查询feature下的方法是否支持 
 '@${featureName}.${method}' 
// 查询某个feature是否支持 
 '@${featureName}'
```

**查询组件**
```
// 查询组件下的属性、样式、方法是否支持 
 `${componentName}.${type}.${name}`
// 查询组件是否支持 
 `${componentName}`
```

#### 示例：

```
import app from '@system.app';

if (app.canIUse('@system.router.push')) {
  // 可以使用方法@system.router.push
}

if (app.canIUse('scroll')) {
  // 可以使用scroll组件
}
```
