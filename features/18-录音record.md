# 录音 record

## 接口声明

```
{ "name": "system.record" }
```

## 导入模块

```
import record from '@system.record'
// 或 
const record = require('@system.record')
```

## 接口定义

### record.start(OBJECT)

开始录音

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| duration | Number | 否 | 录音时长（ms） |
| sampleRate | Number | 否 | 采样率，默认 8000 |
| numberOfChannels | Number | 否 | 录音通道数（1/2） |
| encodeBitRate | Number | 否 | 编码码率 |
| format | String | 否 | 音频格式（pcm/opus/wav），默认 pcm |
| success | Function | 否 | 成功回调 |
| fail | Function | 否 | 失败回调 |
| complete | Function | 否 | 执行结束后的回调 |

#### success 返回值：

| 参数名 | 类型 | 说明 |
|---|---|---|
| uri | String | 录音文件的存储路径 |

#### fail 返回错误码：

| 错误码 | 说明 |
|---|---|
| 205 | 录音已在进行中 |
| 202 | 参数错误 |

#### 示例：

```
record.start({
  duration: 10000,
  sampleRate: 8000,
  numberOfChannels: 1,
  format: 'pcm',
  success: function(data) {
    console.log(`handling success: ${data.uri}`)
  },
  fail: function(data, code) {
    console.log(`handling fail, code = ${code}`)
  }
})
```

### record.stop()

停止录音

#### 示例：

```
record.stop()
```
