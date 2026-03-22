# 页面路由 router

## 接口声明

无需声明

## 导入模块

```
import router from '@system.router'
// 或 
const router = require('@system.router')
```

## 接口定义

### router.push(OBJECT)

跳转到应用内的某个页面

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| uri | String | 是 | 要跳转到的 uri，支持以下格式：<br>1. 包含 schema 的完整 uri<br>2. 以'/'开头的应用内页面的路径（如：/about）<br>3. 非'/'开头的应用内页面名称（如：About）<br>4. "/" 跳转到 path 为"/" 的页面 |
| params | Object | 否 | 跳转时需要传递的数据 |

#### 示例：

```
router.push({
  uri: '/about',
  params: { id: '1' }
})
```

### router.replace(OBJECT)

用应用内的某个页面替换当前页面，并销毁被替换的页面

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| uri | String | 是 | 要跳转到的 uri |
| params | Object | 否 | 跳转时需要传递的数据 |

#### 示例：

```
router.replace({
  uri: '/test',
  params: { testId: '1' }
})
```

### router.back(OBJECT)

返回指定页面

#### 参数：

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| path | String | 否 | 返回目标页面的路径 |

#### 示例：

```
// 返回上一页
router.back()

// 返回到指定页面
router.back({ path: '/A' })
```

### router.clear()

清空所有历史页面记录，仅保留当前页面

#### 示例：

```
router.clear()
```

### router.getState()

获取当前页面状态

#### 返回参数：

| 参数名 | 类型 | 说明 |
|---|---|---|
| index | Number | 当前页面在页面栈中的位置 |
| name | String | 当前页面的名称 |
| path | String | 当前页面的路径 |

#### 示例：

```
var page = router.getState()
console.log(`page index = ${page.index}`)
console.log(`page name = ${page.name}`)
console.log(`page path = ${page.path}`)
```
