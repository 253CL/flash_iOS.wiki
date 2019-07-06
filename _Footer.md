# 常见问题
<a name="BsxI8"></a>
### 高频问题
<br />**1.移动报 ****获取移动****token****失败**** Code=1003 ****“(****null****)”**** UserInfo={desc=****错误的请求签名, resultCode=103101}**<br />**【获取token失败、错误的请求签名、103101】**<br />工程中的Info.plist中添加bundleId对应的key-value。搜索Xcode项目工程中的.strings国际化文件，如果app存在本地国际化文件**，**请在每个本地国际化文件中添加CFBundleIdentifier，各个语言版本文件中都需要添加。

![image.png](https://cdn.nlark.com/yuque/0/2019/png/282058/1560861181669-f69d6081-2d59-4f63-aa47-f19be03f1d8a.png#align=left&display=inline&height=193&name=image.png&originHeight=273&originWidth=1055&size=217095&status=done&width=746)


**`2.移动报错[UASDKLogin getAuthorizationWithModel:complete:] has nil model or nil model.currentVC `【`has nil model or nil model.currentVC`】**<br />请检查拉起授权页接口配置参数传参，传入模型是否为空或者传入的**baseUIConfigure.viewController**是否为当前控制器

**3.拉起授权页面方法无回调【拉不起授权页面、授权页+无回调、授权页+无反应】**

- 请检查拉起授权页接口配置参数传参，传入模型是否为空或者传入的**baseUIConfigure.viewController**是否为当前控制器
- 确认配置是否传入vc，拉起页面时vc必须为当前正在显示的vc；若传self，需确认当前self就是当前vc；对于从后台启动等方式需要立即拉起授权页的，需确认调用时机是否为当前vc已经显示出来再调方法



**4.何时手动销毁授权页 【手动销毁授权页、授权页释放时机】**

- 关闭授权页时机

      a.SDK拉起授权页方法 直接回调失败时<br />      b.置换手机号有返回结果时

- 当前页面直接销毁
```objectivec
[self.PresentedViewController dismissViewControllerAnimated:YES completion:nil];
```

- 找到topVC进行dismiss
```objectivec
dispatch_async(dispatch_get_main_queue(), ^{
    //建议使用授权页面配置对象传入的viewcontroller 调 dismiss
    if (self.navigationController.viewControllers.lastObject.navigationController) {
        [self.navigationController.viewControllers.lastObject dismissViewControllerAnimated:YES completion:nil];
    } else {
        UIViewController *topRootViewController = [[UIApplication  sharedApplication] keyWindow].rootViewController;
        // 在这里加一个这个样式的循环
        while (topRootViewController.presentedViewController) {
            // 这里固定写法
            topRootViewController = topRootViewController.presentedViewController;
        }
        // 然后再进行present操作
        [topRootViewController dismissViewControllerAnimated:YES completion:nil];
    }
});
```

5**.ATS开关(Http与Https) 【http+白名单、禁用http、****App Transport Security、ATS****】**<br />****报错信息：The resource could not be loaded because the App Transport Security policy requires the use of a secure connection.**<br />**![屏幕快照 2019-06-24 下午4.23.05.png](https://cdn.nlark.com/yuque/0/2019/png/282058/1561364605592-3440fef4-e6db-44c6-af8c-9f3ffa51d44e.png#align=left&display=inline&height=104&name=%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%884.23.05.png&originHeight=104&originWidth=1718&size=75244&status=done&width=1718)**<br />**<br />**处理方式：**<br />**1.info.plist中添加App Transport Security Settings->Allow Arbitrary Loads->YES**

**![屏幕快照 2019-06-24 下午4.18.52.png](https://cdn.nlark.com/yuque/0/2019/png/282058/1561364380009-c3aa99f8-903f-471c-ab2f-784a9e5d8953.png#align=left&display=inline&height=72&name=%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%884.18.52.png&originHeight=72&originWidth=1022&size=28262&status=done&width=1022)**<br />**<br />**2.配置白名单**<br />目前运营商个别接口为http请求，对于全局禁用Http的项目，需要设置Http白名单。以下为运营商http接口host名单：*.cmpassport.com、id6.me、*.wostore.cn、mdn.open.wo.cn、*.zzx9.cn，*为通配符，建议按以下方式配置Info.plist

```jsx
<key>NSAppTransportSecurity</key>
	<dict>
		<key>NSExceptionDomains</key>
		<dict>
			<key>zzx9.cn</key>
			<dict>
				<key>NSIncludesSubdomains</key>
				<true/>
				<key>NSTemporaryExceptionAllowsInsecureHTTPLoads</key>
				<true/>
			</dict>
			<key>cmpassport.com</key>
			<dict>
				<key>NSIncludesSubdomains</key>
				<true/>
				<key>NSTemporaryExceptionAllowsInsecureHTTPLoads</key>
				<true/>
			</dict>
			<key>id6.me</key>
			<dict>
				<key>NSIncludesSubdomains</key>
				<true/>
				<key>NSTemporaryExceptionAllowsInsecureHTTPLoads</key>
				<true/>
			</dict>
			<key>wostore.cn</key>
			<dict>
				<key>NSIncludesSubdomains</key>
				<true/>
				<key>NSTemporaryExceptionAllowsInsecureHTTPLoads</key>
				<true/>
			</dict>
			<key>mdn.open.wo.cn</key>
			<dict>
				<key>NSIncludesSubdomains</key>
				<true/>
				<key>NSTemporaryExceptionAllowsInsecureHTTPLoads</key>
				<true/>
			</dict>
		</dict>
	</dict>
```


**6.****移动、联通页面错乱或联通拉起默认界面 【界面错乱、联通拉起默认界面****、移动拉起默认界面****】**<br />产生原因：<br />1.短时（3s内）内多次点击拉起授权页面时，会导致SDK内部页面布局不生效，用户会看到各运营商的默认界面<br />2.用户拉起授权页方法写在控制器`- (void)viewWillAppear;`方法内部，导致授权页反复被拉起，产生界        面错乱、显示默认界面问题<br />
<br />解决方案：<br />1.拉起授权页按钮点击后禁止该按钮再次点击，禁止控件交互<br />2.拉起授权页方法执行时添加loading框，禁止页面交互<br />3.设置全局标志，默认为NO，拉起授权页方法执行后改变标志状态为YES，回调时再次改变标志状态为NO

```objectivec
-(void)quickLogin{
	if(flag == NO) {
		拉起授权页
        flag = YES;
	} else {
	   不做处理
	}
}
```

注：待新版本闪验新版本SDK内部解决

<a name="EmHSn"></a>
### 崩溃问题


**1.联通崩溃【联通+崩溃、资源找不到】**<br />测试过程中 移动、电信正常，联通卡运行项目时直接崩溃，请检查项目中**`sdk_oauth.bundle`**资源文件是否正常copy导入

**2.联通预取号崩溃【预取号+联通+崩溃、NSDictionary + setObject、空指针】**<br />**联通SDK内部会读取校验info.plist文件中Bundle identifier、Bundle name、Bundle versions string, short、Bundle version字段，如未配置相关字段Value会导致以下崩溃**<br />**![image.png](https://cdn.nlark.com/yuque/0/2019/png/282058/1560864028480-622a89e9-ef86-4b51-a85a-ce95fb0ed636.png#align=left&display=inline&height=328&name=image.png&originHeight=656&originWidth=1320&size=140016&status=done&width=660)**<br />**<br />**![image.png](https://cdn.nlark.com/yuque/0/2019/png/282058/1560864129981-37945b3f-f570-4806-8e1e-0b3836f674f8.png#align=left&display=inline&height=479&name=image.png&originHeight=582&originWidth=808&size=645871&status=done&width=665)**

**3.运行****报****`Terminating app due to uncaught exception 'NSInvalidArgumentException', reason: '-[CLSDKInitModel cl_modelInitWithCoder:]: unrecognized selector sent to instance`**** 错误 **<br />**【运行报错、编译报错****】**

- 添加`OtherLinkerFlags`项`-force_load`并添加framework路径，参考 Xcode配置添加`-force_load`
- 或工程项目->Genaral->Linked Frameworks and Libraries 中添加CL_ShanYanSDK.framework

**4. iOS12.0beta版系统奔溃问题 【12.0beta+ 崩溃】**

- 问题描述：所有12.0 beta版本找不到serviceSubscriberCellularProviders系统方法导致[CTTelephonyNetworkInfo serviceSubscriberCellularProviders]: unrecognized selector send to  instance崩溃

**5. iOS13.0beta版系统奔溃问题 【13.0beta+ 崩溃】**

- 问题描述：所有13.0 beta版本[UIApplication valueForKey@"statusBar"]:崩溃
- 解决方案：2.1.3到2.2.0.3之间版本(包含)，需接入方手动加入版本判断，当判断为iOS13.0系统时跳过闪验。从2.2.0.4版本开始sdk内部使用兼容方式修复

**

<a name="qx00Z"></a>
### 常规问题

**1.编译报 `ld: 38 duplicate symbols for architecture arm64 ****clang: error: linker command failed with exit code 1 (use -v to see invocation)` 【****编译报错、OtherLinkerFlags、framework路径错误****】**<br />`OtherLinkerFlags`项去掉`-all_load`添加`-force_load`并添加framework路径，参考 Xcode配置添加`-force_load`<br />
<br />**2.运行报****`Terminating app due to uncaught exception 'NSInvalidArgumentException', reason: '-[CLSDKInitModel cl_modelInitWithCoder:]: unrecognized selector sent to instance`**** 错误 **<br />**【运行报错、编译报错】**<br />添加`OtherLinkerFlags`项`-force_load`并添加framework路径，参考 Xcode配置添加`-force_load` <br />
<br />**3.报 403000 6006 请求非法，签名验证不通过 【请求非法、签名验证通不过、验签失败、403000、6006】**

- 替换Demo中appid/appkey和bundleID为自己申请的，运行Demo确定Demo是否可以正常完成流程，如果不能，请联系客服。
- 如果Demo正常运行，用开发者自己的工程运行报403000，请检查最后一步用获取到的token调用`手机号查询API`是，是否是以form-data格式发送参数：使用AFN或者Alamofire直接发送completeResult.data，使用原生NSURLSession请将completeResult.data的每个字段值进行**URLEncode编码**再拼接成form-data格式字符串（"key1=value1&key2=value2&..."）再发送，**Objc版Demo内有两种方式发送的示例代码**
- 关于如何确定最终是否以formData形式发送，可以使用charls抓包工具，查看request的headers里的Content-Type是否为`application/x-www-form-urlencoded`，以及completeResult.data的sign字段带有 **+** 号时 **+** 号丢失的情况
- 如果开发者后台已经接入`手机号查询API`，请开发者后台也确认后台的发送格式

**4.移动连续报`1005` 获取移动token失败, **`**resInfoDict,{desc = "request is time out.";resultCode = 200023;}**` 【**200023、time out、超时**】<br />运营商限制不允许短时间内连续多次频繁调用登录接口，请过段时间再试，测试时不要短时间内频繁调用

**5.移动报 ****获取移动****token****失败**** Code=1003 ****“(****null****)”**** UserInfo={desc=****错误的请求签名, resultCode=103101}**【获取token失败、错误的请求签名、103101】**<br />工程中的Info.plist国际化文件，添加bundleId对应的key-value。如果app存在本地国际化文件**，**请在每个本地国际化文件中添加CFBundleIdentifier，各个语言版本文件中都需要添加。

**6.****关于频繁调用 【频繁调用、操作频繁】**<br />为了防止恶意刷量攻击，SDK从v2.1.1开始,会限制拉起授权页的调用频率，在短时间内，多次调用将会报频繁操作

**7.集成sdk后app包体增量 【bitCode、包体大小、包体增量】**<br />release模式,bitCode为NO，developmentTarget 8.0+ 下，ipa增量约950Kb。

**8.其他移动端开发框架或平台支持说明 【跨平台开发、插件集成、支持平台】**<br />理论上凡支持调用原生代码模块的平台或框架，都可以集成闪验SDK，集成方式参考各框架中调用原生代码或制作原生插件教程。目前已确认支持的平台有ReactNative、Weex、Flutter、Hbuild

**9.iOS****系统集成一键登录时，内嵌的协议页面中无法执行脚本吗？ 【协议打不开、协议页面加载失败】**<br />213版本及之前只支持纯H5链接，如果有js脚本可能导致协议页面web加载异常

**10.是否支持控制自由关闭****授权页****，方便我们逻辑的衔接 【授权页销毁、手动销毁授权页】**<br />213版本之前不支持，213及之后版本支持

**11.是否支持BitCode 【bitcode】**<br />不支持（运营商sdk不支持），221版本开始支持。

**12.置换手机号时报错 【置换手机号报错、token非法、105312】**<br />**[{String:"300011885619"},{String:"STsid00000015591314406938cJcYsd0Hbwue4002SE2qxYcF0NCpNFk"}]--result:{"code":-6,"message":"token非法","success":false}或{"resultCode":"105312","taskId":"ea913ef63aa7430f97e8e1603e2cc290"}**<br />三大运营商token置换手机号码时的接口分别有对应的url，需要调用相对应的地址。

**13.关于重签名打包【重签名】**<br />sdk读取的是工程中的_CFBundleIdentif_ier,请确保项目工程中配置的_CFBundleIdentif_ier与闪验后台申请的BundleID一致即可

**14.220版本CheckBox隐藏时电信用户提示“请勾选协议”【CheckBox、CheckBox 隐藏、请勾选协议】**<br />闪验授权登录页各运营商协议默认勾选，用户可自行设置默认状态且勾选框CheckBox默认不隐藏。当用户设置checkBox隐藏时，电信用户登录就会提示“请勾选协议”，导致用户无法进行登录操作。<br />暂处理方式：设置checkbox显示，同时checkBox开放了一个尺寸设置属性，只要单独设置checkBox的size为{0,0}即可达到隐藏checkbox的目的<br />**


<a name="23Kzb"></a>
# 服务端问题

**1.错误****：****appId****不能为空**<br />{"message":"请求非法，appId不能为空","code":"403000"}<br />请检测是否传入appId字段。如传入请确保请求参数Body以multipart/form-data方式提交。<br /> <br />**2.****错误****：****请求非法，签名验证不通过**<br />{"message":"请求非法，签名验证不通过","code":"403000"}<br />请确保SDK返回的参数都传入，且不能多传不能少传。如参数传入正确请确保参数使用POST方法，Body以multipart/form-data提交。SDK返回的字段accessToken、device和sign是Base64字符串格式字符串，其中会包含特殊字符，在客户APP发送到客户服务端和客户服务端发送到闪验后端这个两个环节都有可能导致特殊字符丢失，所以在提交数据到闪验后端前请检查数据内容正确性。客户APP与客户后台服务交互时应避免使用URL拼接字符串的传值方式。<br />** **<br />**3.错误：请求非法，timestamp超时**<br />** **{"message":"请求非法，timestamp超时","code":"403000"}<br />请使用SDK中返回的timestamp时间作为请求参数，且请求参数中的timestamp时间与当前时间相差在三分钟以内。

**4.错误：请求非法，重复请求**<br />** **{"message":"请求非法，重复请求","code":"403000"}<br />请确保请求参数中randoms字段的值唯一。每次从SDK获取的数据只能用于请求一次闪验后端获取手机号接口，否则会报此错误。 有必要检查是否APP前端和后端都调用了闪验服务端接口，推荐闪验服务端接口只由客户服务端调用，闪验技术逻辑图见：产品指南>业务流程。<br /> <br />**5.返回参数mobileName密文无法解密**<br />mobileName加密方式为DES加密算法，使用CBC模式，PKCS5Padding填充原则。<br />CBC模式对应的iv偏移向量为：byte[] iv = { 1, 2, 3, 4, 5, 6, 7, 8 }。
