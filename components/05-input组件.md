# input

## 概述

提供可交互的界面，接收用户的输入。

## 子组件

不支持

## 属性

支持通用属性

| 名称 | 类型 | 默认值 | 必填 | 描述 |
|---|---|---|---|---|
| type | button | checkbox | radio | | button | 否 | 支持动态修改 |
| checked | `<boolean>` | false | 否 | 当前组件的 checked 状态，type 为 checkbox 时生效 |
| name | `<string>` | - | 否 | input 组件名称 |
| value | `<string>` | - | 否 | input 组件的值 |

## 样式

支持通用样式

| 名称 | 类型 | 默认值 | 必填 | 描述 |
|---|---|---|---|---|
| color | `<color>` | rgba(0, 0, 0, 0.87) | 否 | 文本颜色 |
| font-size | `<length>` | 37.5px | 否 | 文本尺寸 |
| width | `<length>`|`<percentage>` | - | 否 | type 为 button 时，默认值为 128px |
| height | `<length>`|`<percentage>` | - | 否 | type 为 button 时，默认值为 70px |

## 事件

支持通用事件

| 名称 | 参数 | 描述 |
|---|---|---|
| change | 不同 type 参数不同 | input 组件的值、状态发生改变时触发，type 为 button 时无 change 事件 |

### change 事件参数

| 参数 | checkbox | radio | 备注 |
|---|---|---|---|
| name | √ | √ | - |
| value | √ | √ | - |
| checked | √ | - | - |

## 方法

| 名称 | 参数 | 描述 |
|---|---|---|
| focus | {focus:true|false}，focus 不传默认为 true | 使组件获得或者失去焦点 |

## 示例代码

```
<template>
  <div class="page">
    <div class="section">
      <text class="title">input-button 组件</text>
      <input class="button" type="button" value="按钮" @click="onButtonClick" />
      <text>{{ buttonText }}</text>
    </div>
    <div class="section">
      <text class="title">input-checkbox 组件</text>
      <input class="checkbox" type="checkbox" checked="{{ checkboxChecked }}" @change="onCheckboxChange" />
      <text>我的勾选状态: {{ checkboxChecked }}</text>
    </div>
    <div class="section">
      <text class="title">input-radio 组件</text>
      <div>
        <input class="radio" type="radio" name="radio" value="1" checked="{{radioValue === '1'}}" @change="onRadioChange" />
        <input class="radio" type="radio" name="radio" value="2" checked="{{radioValue === '2'}}" @change="onRadioChange" />
        <input class="radio" type="radio" name="radio" value="3" checked="{{radioValue === '3'}}" @change="onRadioChange" />
      </div>
      <text>当前选中第{{ radioValue }}个</text>
    </div>
  </div>
</template>
<script>
  export default {
    private: {
      buttonText: '',
      checkboxChecked: true,
      radioValue: '1'
    },
    onButtonClick() {
      this.buttonText = '按钮被点击了'
    },
    onCheckboxChange(e) {
      this.checkboxChecked = e.checked
    },
    onRadioChange(e) {
      this.radioValue = e.value
    }
  }
</script>
```
