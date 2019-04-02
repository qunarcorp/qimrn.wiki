
1.搜索

胡滨hubin > Easy-ComPonents UI界面 > image2018-12-25_14-34-7.png
```
<QSearch showCancel={false}></QSearch> //是否显示取消按钮
<QSearch placeholder='search' value="默认搜索文本"></QSearch> //可设置默认搜索文本
<QSearch 
        // onCancel={()=>{alert('cancel')}} //当点击取消时的操作
        onChangeText={(text)=>{alert('change:'+text)}} //当文本改变时的操作
        onSubmit={(text)=>{alert('submit:'+text)}} //当点击提交时的操作
        // onBlur={()=>{alert('Blur')}} //失去焦点操作
        onFocus={()=>{alert('Focus')}} //获取焦点操作
        // onClear={()=>{alert('clear')}} //当点击x时操作
></QSearch>
<QSearch
    onStopInput={(text)=>{alert('stop:'+text)}}//当停止输入时操作 默认间隔 500ms
    onSubmit={(text)=>{alert('submit:'+text)}} 
></QSearch>
```

2.行列表展示

胡滨hubin > Easy-ComPonents UI界面 > image2018-12-25_14-37-59.png
```
<QDoubleLineBar   //双行按钮
topBorder={true} 
                                             
showNavigate={true} //是否显示右方箭头
                                             
title={childrenTitle} //左侧文本内容


subTitle={subTitle} //描述信息


titleIcon={titleIcon} //图片地址


detailIcon={detailIcon} //详细信息
                                             
navigateTo={function () { //右方箭头单击事件
                                                 
this.showFile(data);
                                                 
// Alert.alert('点击了文件')
                                             
}.bind(this)}
                             
/>
```






```
<QSignleLineBar 
detailIcon={imgUrl} //图片地址 
detail={detail} //详情说明
topBorder={true} 


showNavigate={true} //是否显示右方箭头
                                             
title={childrenTitle}//左侧文字说明
titleIcon={titleIcon}//图片地址

                                             
navigateTo={function () {{ //单击事件触发事件  
this.showImage(imgUrl)}}.bind(this)}
                             
/>
```

3.提示框

胡滨hubin > Easy-ComPonents UI界面 > image2018-12-25_16-4-37.png
```
this.modal = new QModal({
             title: '测试说明',  //弹窗标题
             detail: '标题说明标题说明标题说明标题说明标题说明标题说明标题说明标题说明标题说明标题说明标题说明标题说明', //弹窗提示语
             firtBtnTitle: '确定', //确定按键文字说明
             firtBtnPressHandle: function () {  //确定按键回调
                 console.log('确定');
             },
             closeHandle: function () {   //取消按键回调
                 console.log('关闭');
             }
         });


//使用方法
//展示弹窗
 this.modal.showModal();
//关闭弹窗
 this.modal.closeModal();
```

4.节点展示

胡滨hubin > Easy-ComPonents UI界面 > image2018-12-25_16-13-5.png


```
<QSteps data={dataArray}/>//不支持自定义设置 按照规则传入参数进行展示


//数据格式如下(RN对象)
[{
		title: "chengyan.liang开始节点",
		avatar: "https://qt.qunar.com/file/v2/download/avatar/new/2…jpg&fileName=2b5b1161bf3057039beb4e48dc3d8869.jpg",
		state: "success",
		description: "发起流程",
		stamp: "2018-11-22 12:32:14"
	},
	{
		title: "xing.zhou牛逼的管理员",
		avatar: "https://qt.qunar.com/file/v2/download/perm/3ca05f2d92f6c0034ac9aee14d341fc7.png",
		description: "[拒绝][来自移动端审批]",
		stamp: "2018-11-22 15:12:43"
	},
	{
		avatar: "https://file.leeguoo.com/end.png",
		title: "流程审批结束",
		state: "end"
	}
]
```

5.按钮

胡滨hubin > Easy-ComPonents UI界面 > image2018-12-25_16-51-15.png
```
<QButton size="large" //尺寸大小 分为large  small
type='info'       //按钮类型分为 primary  info error
onPress={this.newShow.bind(this)}  //单击按钮事件
onLongPress={this.showModal}       //长按按钮事件


>刷新  //文字直接写在元素中间, 类似textview 使用方法
</QButton> 

```





6.表格展示 

胡滨hubin > Easy-ComPonents UI界面 > image2018-12-25_16-56-37.png
```
<QTable headData={headData} tableData={tableData}/> //不支持自定义, 按照规则传入参数


//headData


[
  {prop: "column0", label: "123213123sdfdasfasdfasdfdasfasdfdasfadsfdasfdasfdasfasfadsfadsfadsfdasf", width: 300},
  {prop: "column1", label: "列1", width: 150},
  {prop: "column2", label: "列2", width: 150}
]


//tableData


[
  {column0: "文本内容", column1: "文本内容", column2: "文本内容", column3: "文本内容", column4: "文本内容", …},
  {column0: "文本内容", column1: "文本内容", column2: "文本内容", column3: "文本内容", column4: "文本内容", …},
  {column0: "文本内容", column1: "文本内容", column2: "文本内容", column3: "文本内容", column4: "文本内容", …},
  {column0: "文本内容", column1: "文本内容", column2: "文本内容", column3: "文本内容", column4: "文本内容", …}
]

```
7.标签

胡滨hubin > Easy-ComPonents UI界面 > image2018-12-25_17-12-50.png


```
<QLabel 
children={title} //纯文本展示,请输入 text
/>
```