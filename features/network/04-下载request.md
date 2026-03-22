# 下载 request

## 接口声明

```
{ "name": "system.request" }
```

## 导入模块

```
import request from '@system.request'
// 或
const request = require('@system.request')
```

## 接口定义

### request.download(OBJECT)

下载文件

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| url | String | 是 | 资源 url |
| header | String | 否 | 请求的 header，会将其所有属性设置到请求的 header 部分 |
| filename | String | 否 | 下载文件名。默认从网络请求或 URL 中获取 |
| success | Function | 否 | 成功回调 |
| fail | Function | 否 | 失败回调 |
| complete | Function | 否 | 结束回调（调用成功、失败都会执行） |

#### success 返回值：

| 参数名 | 类型 | 说明 |
|---|---|---|
| token | String | 下载 token，用于获取下载状态 |

#### 示例：

```
request.download({
  url: 'https://example.com/file.pdf',
  filename: 'myfile.pdf',
  success: function(data) {
    console.log('download token: ' + data.token)
  },
  fail: function(data, code) {
    console.log('fail: ' + code)
  }
})
```

### request.onDownloadComplete(OBJECT)

监听下载任务

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| token | String | 是 | 下载接口返回的 token |
| success | Function | 否 | 成功回调 |
| fail | Function | 否 | 失败回调 |
| complete | Function | 否 | 结束回调 |

#### success 返回值：

| 参数名 | 类型 | 说明 |
|---|---|---|
| uri | String | 下载文件的 URI（默认情况下，此文件在应用的缓存目录中。如果文件类型是图片或视频，需要在图库或其他应用中查看，应使用 media 接口的方法将其移动到公共目录） |

#### fail 错误码：

| 错误码 | 说明 |
|---|---|
| 1000 | 下载失败 |
| 1001 | 下载任务不存在 |

#### 示例：

```
request.onDownloadComplete({
  token: 'xxx',
  success: function(data) {
    console.log('file uri: ' + data.uri)
  },
  fail: function(data, code) {
    console.log('fail: ' + code)
  }
})
```

## 支持明细

| 设备产品 | 说明 |
|---|---|
| 小米 S1 Pro 运动健康手表 | 支持 |
| 小米手环 8 Pro | 不支持 |
| 小米手环 9 / 9 Pro | 不支持 |
| Xiaomi Watch S3 | 支持 |
| Redmi Watch 4 | 不支持 |
| 小米腕部心电血压记录仪 | 不支持 |
| 小米手环 10 | 不支持 |
| Xiaomi Watch S4 | 支持 |
| REDMI Watch 5 | 支持 |
| REDMI Watch 6 | 支持 |
