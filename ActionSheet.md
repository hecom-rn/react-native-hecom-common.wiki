下方弹出式选择框，在iOS和Android上统一样式。

### 使用方法

```
static showActionSheetWithOptions(options: Object, callback: Function) 
```

在iOS设备上显示一个ActionSheet弹出框，其中options参数为一个对象，其属性必须包含以下一项或多项：

* options（字符串数组）- 一组按钮的标题（必选）
* cancelButtonIndex（整型）- 选项中取消按钮所在的位置（索引）
* destructiveButtonIndex（整型）- 选项中删除按钮所在的位置（索引）
* title（字符串）- 弹出框顶部的标题
* message（字符串）- 弹出框顶部标题下方的信息

例如：

```
const actions = ['DefaultButton', 'Button1', 'Button2'].concat('取消');
ActionSheet.showActionSheetWithOptions(
    {
        options: actions,
        cancelButtonIndex: actions.length - 1,
        destructiveButtonIndex: 0,
        maskClosable: true,
    },
    (index) => {
        if (index === actions.length - 1) {
            return;
        }
        // ...
    }
);
```

### 运行截图

<p float="left">
<img src="image/ActionSheet-iOS.png" width="49%" />
</p>
<p float="left">
<img src="image/ActionSheet-Android.jpeg" width="49%" />
</p>
