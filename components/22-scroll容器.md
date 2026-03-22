# scroll

## 概述

滚动视图容器。竖向或水平方向滚动容器，竖向滚动需要设置定高，水平滚动需要设置定宽。

## 子组件

支持。也支持嵌套子 scroll。

## 属性

支持通用属性

| 名称 | 类型 | 默认值 | 必填 | 描述 | 
|---|---|---|---|---|
| scroll-x | `<boolean>` | false | 否 | 是否允许横向滚动 | 
| scroll-y | `<boolean>` | false | 否 | 是否允许纵向滚动 | 
| scroll-top | `<number>`|`<string>` | 否 | 设置竖向滚动条位置，内容顶部到 scroll 顶部的距离 | 
| scroll-bottom | `<number>`|`<string>` | 否 | 设置竖向滚动条位置，内容底部到 scroll 底部的距离 | 
| scroll-left | `<number>`|`<string>` | 否 | 设置横向滚动条位置，内容左侧到 scroll 左侧的距离 | 
| scroll-right | `<number>`|`<string>` | 否 | 设置横向滚动条位置，内容右侧到 scroll 右侧的距离 | 
| bounces | `<boolean>` | false | 否 | 是否边界回弹 | 

## 样式

支持通用样式

## 事件

| 名称 | 参数 | 描述 | 
|---|---|---|
| scrolltop | - | 滚动到顶部触发 | 
| scrollbottom | - | 滚动到底部触发 | 
| scroll | { scrollX, scrollY } | 滚动触发，scrollX 表示滚动的水平距离；scrollY 表示滚动的垂直距离 | 

## 方法

| 名称 | 参数 | 返回值 | 描述 | 
|---|---|---|---|
| getScrollRect | 无 | `<object>` | 获取滚动内容的尺寸 | 
| scrollTo | Object | 无 | 让滚动组件窗口滚动到某个坐标位置 | 
| scrollBy | Object | 无 | 使滚动组件窗口滚动一定距离 | 

## 示例代码

```
<template>
  <div class="page">
      <scroll id="scrollId" scroll-y="true" onscrolltop="handleScrollTop">
          <div class="item">
             <text>北京</text>
          </div>
          <div class="item">
             <text>上海</text>
          </div>
          <div class="item">
             <text>广州</text>
          </div>
          <div class="item">
             <text>深圳</text>
          </div>
       </scroll>
  </div>
</template>
<script>
  export default {
    onShow() {
      this.$element('scrollId').getScrollRect({
        success({ width, height }) {
          console.log('宽度', width);
          console.log('高度', height);  
        }
      })
    },
    handleScrollTop() {
      console.info('scrolled top.')
    },
    scrollTo() {
      this.$element('scrollId').scrollTo({
        top: 1000,
        left: 0,
        behavior: 'smooth'
      })
    },
    scrollBy() {
      this.$element('scrollId').scrollBy({
        top: 1000,
        left: 0,
        behavior: 'smooth'
      })
    }
  }
</script>
<style>
  .page {
    justify-content: center;
    align-items: center;
  }
  #scrollId {
    width: 50%;
    height: 100px;
    flex-direction: column;
    background-color: yellowgreen;
  }
  .item {
    width: 100%;
    height: 50px;
    justify-content: center;
  }
</style>
```
