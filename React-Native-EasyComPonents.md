以下功能需Android Startalk222 版本以上

原生功能接口
1.浏览图片

```
params['imageUrl'] = imageUrl;
try {
    NativeModules.QtalkPlugin.browseBigImage(params, function () {

    })
}catch (e){

}
//imageUrl为网络请求地址,调起本方法可通过native组件浏览地址大图
```

2.文件下载查看
```
let params ={}
params['httpUrl']=data['url'];//文件下载地址
params['fileName']=data['attachName'];//文件名称
params['fileSize']=data['size'];//文件尺寸
params['fileMD5']=data['md5'];//文件md5
params['isQtalkNative']=data['isQtalkNative']// boolean值,false为从http路径中获取,针对qtalk使用
try{
    NativeModules.QtalkPlugin.openDownLoad(params,function () {

    })
}catch(e){

}
//调用本方法打开native文件下载页查看 开发调试时不可测试
```
3.打开单人会话
```
let params ={}

params['UserId']='hubin.hu@ejabhost1';
try{
    NativeModules.QtalkPlugin.openSignleChat(params)
}catch(e){

}
//调用本方法打开native单人会话页

```



4.打开用户手机号界面

```
let params ={}

params['UserId']='hubin.hu@ejabhost1';
try{
    NativeModules.QtalkPlugin.showUserPhoneNumber(params)
}catch(e){

}
//调用本方法打开native用户手机号 进行拨打电话
```
5.给指定id发送邮件
```
let params ={}

params['UserId']='hubin.hu@ejabhost1';
try{
    NativeModules.QtalkPlugin.sendEmail(params)
}catch(e){

}
//调用本方法打开native给用户发送邮件
```

6.打开指定地址
```
openWebView(linkurl) {
    let params = {};
    params['linkurl'] = linkurl;
    try {
        NativeModules.QtalkPlugin.openNativeWebView(params);
    } catch (e) {
        console.log("打开WebView ：" + linkurl + "失败");
    }
}
//调用本方法打开native webview浏览器

```
原生数据接口
1.获取基础用户信息
```
getUserInfo(){
    try{
        NativeModules.QtalkPlugin.getUserInfo(function (info) {
            let userId = info['userId']; //获取用户id (hubin.hu)
            let domain = info['domain']; //获取用户域名 (ejabhost1)
            let ckey = info['ckey'];     //鉴权用ckey
        });
    }catch (e){

    }
}
```
2.获取指定联系人名片
```
getUserNick(){
    try{
        NativeModules.QtalkPlugin.getContactsNick(xmppid,function (info) {
            let Name = info['Name']; //获取用户中文名 (胡滨)
            let HeaderUri = info['HeaderUri']; //获取用户头像地址 (http:////)
			let SearchIndex = info['SearchIndex']; //获取用户拼音,快捷搜索
			let XmppId = info['XmppId']; //获取用户xmppid
			let Remark = info['Remark']; //获取用户备注名
        });
    }catch (e){

    }
}
```