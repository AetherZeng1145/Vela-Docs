# qrcode

## 概述

生成并显示二维码。

## 子组件

不支持

## 属性

支持通用属性

| 名称 | 类型 | 默认值 | 必填 | 描述 | 
|---|---|---|---|---|
| value | string | - | 是 | 用来生成二维码的内容 | 

## 样式

支持通用样式

| 名称 | 类型 | 默认值 | 必填 | 描述 | 
|---|---|---|---|---|
| color | `<color>` | #000000 | 否 | 二维码颜色 | 
| background-color | `<color>` | #ffffff | 否 | 二维码背景颜色 | 

## 事件

支持通用事件

## 示例代码

```
<template>
  <div>
    <qrcode value="test"></qrcode>
  </div>
</template>
```
