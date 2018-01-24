## 微信企业号联调

### 1、创建企业应用获取 corpid、corpsecre

|参数|必须|说明|
|:---|:---|:---|
|corpid	   |是	|企业Id
|corpsecre |是	|管理组的凭证密钥

### 2、获取签名 一般由服务端获取传给前端，流程如下：
#### ①获取AccessToken（AccessToken是企业号的全局唯一票据，调用接口时需携带AccessToken）
    https://qyapi.weixin.qq.com/cgi-bin/gettoken?corpid=id&corpsecret=secrect
#### ②获得jsapi_ticket（有效期7200秒，开发者必须在自己的服务全局缓存jsapi_ticket）
    https://qyapi.weixin.qq.com/cgi-bin/get_jsapi_ticket?access_token=ACCESS_TOKE
#### ③签名算法
签名生成规则如下：参与签名的字段包括noncestr（随机字符串）, 有效的jsapi_ticket, timestamp（时间戳）, url（当前网页的URL，不包含#及其后面部分） 。对所有待签名参数按照字段名的ASCII 码从小到大排序（字典序）后，使用URL键值对的格式 （即 key1=value1&key2=value2…）拼接成字符串string1。这里需要注意的是所有参数名均为小写字符。对string1作sha1加密，字段名和字段值都采用原始值，不进行URL 转义。
> 步骤1. 对所有待签名参数按照字段名的ASCII 码从小到大排序（字典序）后，使用URL键值对的格式（即key1=value1&key2=value2…）拼接成字符串string1：
    jsapi_ticket=sM4AOVdWfPE4DxkXGEs8VMCPGGVi4C3VM0P37wVUCFvkVAy_90u5h9nbSlYy3-Sl-HhTdfl2fzFy1AOcHKP7qg&noncestr=Wm3WZYTPz0wzccnW&timestamp=1414587457&url=http://mp.weixin.qq.com

> 步骤2. 对string1进行sha1签名，得到signature：
    0f9de62fce790f9a083d5c99e95740ceb90c27ed
* 注意事项
签名用的noncestr和timestamp必须与wx.config中的nonceStr和timestamp相同。
签名用的url必须是调用JS接口页面的完整URL。
出于安全考虑，开发者必须在服务器端实现签名的逻辑。

### 3、引入JS文件
	http://res.wx.qq.com/open/js/jweixin-1.2.0.js
### 4、通过config接口注入权限验证配置，所有需要使用JS-SDK的页面必须先注入配置信息，否则将无法调用
	wx.config({
	    debug: true, // 开启调试模式,调用的所有api的返回值会在客户端alert出来，若要查看传入的参数，可以在pc端打开，参数信息会通过log打出，仅在pc端时才会打印。
	    appId: '', // 必填，企业号的唯一标识，此处填写企业号corpid
	    timestamp: , // 必填，生成签名的时间戳
	    nonceStr: '', // 必填，生成签名的随机串
	    signature: '',// 必填，签名，见附录1
	    jsApiList: [] // 必填，需要使用的JS接口列表，所有JS接口列表见附录2
	});
#### ①通过ready接口处理成功验证
	wx.ready(function(){

	});
#### ②通过error接口处理失败验证
	wx.error(function(res){
		
	});