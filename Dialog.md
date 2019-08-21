Dialog，又称作Modal模态框, 功能类似于浏览器自带的 alert/confirm。

### ➢ Code ☟：

    <Dialog :isShow="isShow" @submitDialog="submitDialog"></Dialog>

### ➢ Options ☟
 > 通过v-bind绑定isShow属性:

参数 | 描述 | 类型 | 可选值 | 默认值
:-: | :-: | :-: | :-: | :-:
isShow | 显示状态，Modal是否可见 | Boolean | true/false | false| 

 > 通过v-bind绑定oDialogOptions对象, 该对象内包含以下参数:
 
参数 | 描述 | 类型 | 可选值 | 默认值
:-: | :-: | :-: | :-: | :-:
title | 标题 | String | - | 温馨提示| 
text | 提示信息说明 | String | - | 欢迎使用uniqueUI| 
isCancelButton | 显示状态，是否显示取消按钮 | Boolean | true/false | false| 
submitText | 确定按钮文字 | String | - | 确定| 
cancelText | 取消按钮文字 | String | - | 取消| 
submitBtnStyle | 确定按钮的样式 | Object | - | {}| 
cancelBtnStyle | 取消按钮的样式 | Object | - | {}| 

### ➢ Events ☟
 > 给父组件emit的事件, 通过v-on来接收:

事件名 | 描述 | 参数 
:-: | :-: | :-: 
submitDialog | 点击确认按钮后触发 | 事件对象 e| 
cancelDialog | 点击取消按钮后触发 | 事件对象 e| 

### ➢ Preview ☟：

