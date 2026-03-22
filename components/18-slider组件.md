# slider

## 概述

滑动选择器

## 子组件

不支持

## 属性

支持通用属性

| 名称 | 类型 | 默认值 | 必填 | 描述 | 
|---|---|---|---|---|
| min | `<number>` | 0 | 否 | 最小值 | 
| max | `<number>` | 100 | 否 | 最大值 | 
| step | `<number>` | 1 | 否 | 步长 | 
| value | `<number>` | 0 | 否 | 当前值 | 

## 样式

支持通用样式

| 名称 | 类型 | 默认值 | 必填 | 描述 | 
|---|---|---|---|---|
| color | `<color>` | #dddddd | 否 | 滑轨背景色 | 
| selected-color | `<color>` | #33b4ff | 否 | 已选择部分滑块背景色 | 
| thumb-color | `<color>` | #ffffff | 否 | 滑块颜色 | 

## 事件

支持通用事件

| 名称 | 参数 | 描述 | 
|---|---|---|
| change | {value:currentValue} | 滑动结束后触发 | 
| thumbdrag | {action:action, position:position} | 滑动过程中触发 | 

## 示例代码

```
<template>
  <div class="page">
    <text>slider 组件</text>
    <slider class="slider" min="0" max="100" step="1" value="{{value}}" @change="onSliderChange"></slider>
    <text>当前值：{{value}}</text>
  </div>
</template>
<script>
  export default {
    private: {
      value: 30
    },
    onSliderChange(e) {
      this.value = e.value
    }
  }
</script>
<style>
  .page {
    flex-direction: column;
    padding: 30px;
  }
  .slider {
    margin-top: 20px;
  }
</style>
```
