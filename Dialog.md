***

## 使用
```
import Dialog from '@/components/dialog';
// ...

Dialog.alert('msg');
```

### alert
   * @param   {String}    弹出内容
   * @param   {Function}  关闭后的回调方法
   * @param   {Object}    配置选项
   * @return  {String}    pop对象

配置选项参数

| 名字      |     说明 |   备注   |
| :-------- | :-------:| :------- |
| content  |   要显示的内容 |  |
| callback |  关闭后的回调函数 | 有两个预设值：<br>snb.RELOAD 关闭后刷新<br>snb.BACK 关闭后返回<br>网址 关闭后跳转 |
| opts| 可选参数 | title 标题 <br>noBtn  无任何按钮（可通过返回值调用close方法关闭）<br>okText  确定按钮文字|

```
dialog.alert('text');
dialog.alert('text', snb.RELOAD);
dialog.alert('text', function () {
  console.log('close')
});
dialog.alert('text',function () {
 // do something
},{title: 'title', okText: 'OK'});
dialog.alert('text',{title: 'title', okText: 'OK'});
```

### confirm
   * @param   {String}    弹出内容
   * @param   {Function}  确定后的回调方法
   * @param   {Object}    配置选项

配置选项参数

| 名字      |     说明 |   备注   |
| :-------- | :-------:| :------- |
| content  |   要显示的内容 |  |
| callback |  点击**确定**的回调函数 | 有两个预设值：<br>snb.RELOAD 关闭后刷新<br>snb.BACK 关闭后返回<br>网址 关闭后跳转 |
| opts| 可选参数 | title 标题 <br>okText  确定按钮文字|

```
dialog.confirm("confirm"); // 参考alert
```

### close
`dialog.close();`

***

通用配置选项

| 名字      |    类型 | 默认 |   备注   |
| :-------- | :-------:| :-------:| :------- |
| title | string | '提示' | 弹出层标题（为false时，不显示标题） |
| layerClick | Boolean | false | 点击遮罩层关闭 |
| attachBg | Boolean | false | 当弹出框弹出时禁止页面滚动 |
| okText | string | | 设置弹出框的确定按钮文字 |
| cancelText | string | | 设置弹出框的取消按钮文字 |
| shown | Function | | 弹出框弹出后的回调方法 |


