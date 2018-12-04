## SDK说明
### 适用版本
本文匹配的 SDK 版本：V2.0.5及以上版本。 使用 Xcode 9.4.1 及以上版本

### 资源文件
闪验SDK_iOS_v2.X.X压缩文件内目录详情：
ShanYanSDK_Demo：闪验Demo代码
framework：是存放sdk的framework和资源文件bundle的
framework --> CL_ShanYanSDK.framework：闪验的静态库
framework --> TYRZResource.bundle：中国移动资源文件
framework --> uni_account_login_sdk_res.bundle：中国联通资源文件
framework --> HTMLResource.bundle：中国电信资源文件
framework --> account_login_sdk_core.framework：联通静态库
framework --> account_verify_sdk_core.framework：联通静态库
framework --> OAuth.framework：联通静态库
framework --> EAccountApiSDK.framework：电信静态库
framework --> TYRZSDK.framework：移动静态库



## 创建应用
在 [创蓝万数平台的闪验产品](http://flash.253.com/#/index) 上创建应用，通过审核后将会得到`appKey`和`appID`

## 集成闪验SDK基本步骤：
1. **导入SDK**
2. **预初始化**
3. **调起一键登录并获取Token**  

**注： Token用于获取真实手机号，开发者需在SDK外部，将SDK获取到的Token及其附带信息作为参数，以<font color=red size=4>multipart/form-data</font>格式发送，自行调用`查询手机号接口`。此接口可参考`闪验后台接入文档`**
## 一. **导入SDK**
### 方式 1：手动导入：
1. 导入framework： 将闪验SDK压缩包中framework文件夹下所有资源添加到工程中（注意勾选`copyItems if need`）
2. Xcode配置：
    - 关闭`BitCode`：在`xcode->BuildSetting->EnableBitcode` 设置为 **NO**
    - 添加`OtherLinkerFlags`项 **-ObjC**：在`xcode->BuildSetting->Other Linker Flags` 添加 **-ObjC**
    - 添加`libc++.1.tdb`: 在`xcode->General->Linked Frameworks and Libraries`中点击 **+** ，搜索并选择添加 **libc++.1.tdb** 
3. **Swift**工程需要额外添加`-force_load`：

   - 在`xcode->BuildSetting->Other Linker Flags` 添加`-force_load`
   - 在`-force_load`下方添加`CL_ShanYanSDK.framework/CL_ShanYanSDK`所在路径，具体操作可以将`CL_ShanYanSDK.framework`拖入空栏，在尾部拼接静态库名称`CL_ShanYanSDK`，将前缀绝对地址改成相对地址`$(SRCROOT)`，最终为 `"$(SRCROOT)/.../CL_ShanYanSDK.framework/CL_ShanYanSDK"`形式

### 方式 2：CocoaPods自动导入：即将开放
  
## 二. 预初始化
<font color=red size=3>2.0.5 版本开始，API 类名为 CLShanYanSDKManager，使用类方法直接调用，不再需要开发者维护实例化对象</font>
    
### 接口说明
- 接口名称

```ObjC
/**预初始化*/
+(void)initWithAppId:(NSString *)appId AppKey:(NSString *)appKey timeOut:(NSTimeInterval)timeOut  complete:(nullable CLComplete)complete;
```
- 接口参数详细说明
    - `appId`: **必填**   闪验appID
    - `appKey`: **必填**  闪验appKey
    - `timeOut`: **选填** 超时时间，单位s，传大于0有效，传小于等于0使用默认，默认5s
    - `complete`: **选填** 预初始化回调block，可以在此回调block中接收预初始化情况，也可以不关心预初始化结果
    
### 接口作用
1. **初始化SDK** :传入用户的appID、appKey, 初始化SDK
2. **电信预取号** :初始化成功后，SDK内部自动判断，如果当前为电信，将调用预取号，可以提前获知当前用户的手机网络环境是否符合一键登录的使用条件，成功后将得到用于一键登录使用的临时凭证，有效期60s。（非电信不做处理，第1步`初始化SDK`成功即为预初始化成功）

- 预取号成功后，在临时凭证有效期内查询预初始化状态将返回为成功,失效后预初始化状态为失败
- 即使预初始化失败，开发者也可以调用一键登录方法执行登录逻辑，SDK内部会尝试再次初始化 
- 开发者调一键登录时，可以获取预初始化的状态，根据结果决定后续是否使用闪验一键登录(预初始化成功获取到临时凭证时，再调用一键登录方法，将大大缩减取号时延) 具体参考 <a href="#进阶使用说明">`进阶使用说明`</a>

### 使用场景
 - 建议在app启动时调用
 - 必须在一键登录前至少调用一次
 - 可以在即将调起一键登录的前一分钟开始调用，此时调用能确保电信预取号凭证有效，对于电信的情况效果最好，非电信由于没有预取号环节，与直接 在app启动时调用效果一致
 - 只需调用一次，多次调用不会多次初始化和预取号，与一次调用效果一致


### 请求示例代码
- **ObjC**:
    1. 导入闪验SDK头文件 `#import <CL_ShanYanSDK/CL_ShanYanSDK.h>`
    2. 在AppDelegate中的`didFinishLaunchingWithOptions`方法中添加预初始化代码

    ```ObjC
        - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
            ...
            //预初始化
            [CLShanYanSDKManager initWithAppId:cl_SDK_APPID AppKey:cl_SDK_APPKEY timeOut:4 complete:nil];
            ...
    ```

- **Swift**:
    1. 创建混编桥接头文件并导入闪验SDK头文件`#import <CL_ShanYanSDK/CL_ShanYanSDK.h>`
    2. 在AppDelegate中的`didFinishLaunchingWithOptions`方法中添加预初始化代码
    
    ```swift
        func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
            ...
            //预初始化        
            CLShanYanSDKManager.initWithAppId("eWWfA2KJ", appKey: "tDo3Ml2K", timeOut: 4)
            ...
    ```

## 三. 调起一键登录

### 接口说明
- 接口名称

```ObjC
    //闪验一键登录接口
    +(void)quickAuthLoginWithConfigureCTCC:(CLCTCCUIConfigure *)ctccConfigure
                                      CMCC:(CLCMCCUIConfigure *)cmccConfigure
                                      CUCC:(CLCUCCUIConfigure *)cuccConfigure
                               timeOut:(NSTimeInterval)timeOut
                              complete:(nonnull CLComplete)complete;
```
- 接口参数详细说明
    - `ctccConfigure`: **必填** 电信配置对象
        - `.navigationController`：要拉起授权页的导航,（如果为空则使用viewController present方式弹出授权页）
        - `.viewController`：//要拉起授权页的vc,（如果为空则使用navigationController push方式弹出授权页）
        - <font color=red size=3>`.viewController` `.navigationController`两个属性至少传一个</font>，优先使用.nav push
        - 其他属性为授权页页面微调属性，均为**选填**，不传则使用默认
        
    - `cmccConfigure`: **必填** 移动配置对象
        - `.viewController`：**必填** 调一键登录的vc
        - 其他属性为授权页页面微调属性，均为**选填**，不传则使用默认
        
    - `cuccConfigure`: **必填** 联通配置对象
        - `.viewController`：**必填** 调一键登录的vc
        - 其他属性为授权页页面微调属性，均为**选填**，不传则使用默认  
    - timeOut：**选填** 超时时间，单位s，传大于0有效，传小于等于0使用默认，默认5s 
    
    - complete：**必填** 回调block，用于接收一键登录的结果
    

### 使用场景
- 用户进行一键登录操作时，调用一键登录方法，如果初始化成功，SDK将会拉起授权页面，用户授权后，SDK将返回取号 token给到应用客户端。
- 可以在多处调用
- 需在调用预初始化方法之后调用

### 一键登录逻辑说明
- 电信：
    1. 存在调用预初始化时获取的临时凭证，调用一键登录方法将立即拉起授权页面 
    2. 不存在临时凭证或临时凭证过期时(临时凭证有效期60s)，调用一键登录方法，将有一个很短的时延，待取号成功后拉起授权页面 
    3. 取号失败时，返回失败
- 移动、联通：  
    - 将有一个短暂的延迟，待取号成功后拉起授权页面 
    
###  请求示例代码
- **ObjC**:
    1. 导入闪验SDK头文件 `#import <CL_ShanYanSDK/CL_ShanYanSDK.h>`
    2. 在需要使用一键登录的地方调用闪验一键登录接口
    ```ObjC
        // 用户需要使用闪验一键登录时的方法
        - (void)quickLoginBtnClick:(UIButton *)sender {
            
            __weak typeof(self) weakself = self;
            
            //电信配置
            CLCTCCUIConfigure * ctccUIConfigure = [CLCTCCUIConfigure new];
            //ctccUIConfigure.navigationController = self.navigationController;
            ctccUIConfigure.viewController = self;
            
            //移动配置
            CLCMCCUIConfigure * cmccUIConfigure = [CLCMCCUIConfigure new];
            cmccUIConfigure.viewController = self;
            
            //联通配置
            CLCUCCUIConfigure * cuccUIConfigure = [CLCUCCUIConfigure new];
            cuccUIConfigure.viewController = self;
        
            //用户自己的loading
            [SVProgressHUD setContainerView:self.view];
            [SVProgressHUD show];
            
            //闪验一键登录接口（将拉起授权页）
            [CLShanYanSDKManager quickAuthLoginWithConfigureCTCC:ctccUIConfigure CMCC:cmccUIConfigure CUCC:cuccUIConfigure timeOut:4 complete:^(CLCompleteResult * _Nonnull completeResult) {
                
                if (completeResult.error) {
                    dispatch_async(dispatch_get_main_queue(), ^{
                        if (completeResult.code == 1009){
                            // 无SIM卡
                        }else if (completeResult.code == 1011 || completeResult.code == 1012){
                            // 用户取消登录
                        }else if (completeResult.code == 1013){
                            // 用户选择其他方式登录 
                        }else if (completeResult.code == -9999){
                            //未打开蜂窝移动网络
                        }else {
                            //网络状况不稳定，切换至验证码登录
                        }
                    });
                }else{
                    NSString * telecom = [completeResult.data valueForKey:@"telecom"];
                    
                    //urlStr:用户后台对接闪验后台后配置的API，以下为Demo提供的调试API及调用示例，在调试阶段可暂时调用此API，也可用此API验证后台API是否正确配置
                    NSString * urlStr = nil;
                    if ([telecom isEqualToString:@"CMCC"]) {
                        urlStr = [cl_SDK_URL stringByAppendingString:@"open/flashsdk/mobile-query-m"];
                    }else if ([telecom isEqualToString:@"CUCC"]) {
                        urlStr = [cl_SDK_URL stringByAppendingString:@"open/flashsdk/mobile-query-u"];
                    }else if ([telecom isEqualToString:@"CTCC"]) {
                        urlStr = [cl_SDK_URL stringByAppendingString:@"open/flashsdk/mobile-query-t"];
                    }else{
                        //失败
                        return;
                    }
                    
                    if (urlStr) {
                        NSLog(@"tokenParamr:%@",completeResult.data);
                        
                        [NetWorkManager POST_url:urlStr withParameter:completeResult.data complete:^(NSDictionary * _Nonnull responseObject, NSError * _Nonnull error) {
                            if (error) {
                                NSLog(@"%@",error);
                            }else{
                                NSInteger chargeStatus = [[responseObject valueForKey:@"chargeStatus"] integerValue];
                                if (chargeStatus == 1) {
                                    NSString * mobileName = responseObject[@"data"][@"mobileName"];
                                    NSString * mobileCode = [mobileName decryptUseDESKey:cl_SDK_APPKEY];
                                    dispatch_async(dispatch_get_main_queue(), ^{
                                        [SVProgressHUD showSuccessWithStatus:[NSString stringWithFormat:@"免密登录成功,手机号：%@",mobileCode]];
                                    });
                                    NSLog(@"免密登录成功,手机号：%@",mobileCode);
                                } else {
                                    dispatch_async(dispatch_get_main_queue(), ^{
                                        [SVProgressHUD showSuccessWithStatus:[NSString stringWithFormat:@"免密登录失败"]];
                                    });
                                    NSLog(@"免密登录失败:%@",responseObject);
                                }
                            }
                        }];
                    }
                }
            }];
    }
    ```
- **Swift**:
    - 在需要使用一键登录的地方调用闪验一键登录接口
    ```swift
        // 用户需要使用闪验一键登录时的方法
        @IBAction func quickLogin(_ sender: UIButton) {
        
            //电信定制界面
            let ctccUIConfigure = CLCTCCUIConfigure()
            //requried
            ctccUIConfigure.viewController = self
            
            //移动定制界面
            let cmccUIConfigure = CLCMCCUIConfigure()
            //requried
            cmccUIConfigure.viewController = self
            
            //联通定制界面
            let cuccUIConfigure = CLCUCCUIConfigure()
            //requried
            cuccUIConfigure.viewController = self
            
            //开发者自己的loading
            SVProgressHUD.setContainerView(self.view)
            SVProgressHUD.show()
            
            CLShanYanSDKManager.quickAuthLogin(withConfigureCTCC: ctccUIConfigure, cmcc: cmccUIConfigure, cucc: cuccUIConfigure, timeOut: 4) { (completeResult) in
                
                if completeResult.error != nil {
                    
                    DispatchQueue.main.async(execute: {
                        if completeResult.code == 1011 || completeResult.code == 1012{
                            //1011移动/联通取消 1012电信取消
                            // 用户取消登录
                            //处理建议：如无特殊需求可不做处理，仅作为状态回调，此时已经回到当前用户自己的页面
                            SVProgressHUD.showInfo(withStatus: "用户取消免密登录")
                        }else{
                            //处理建议：其他错误代码表示闪验通道无法继续，可以统一走开发者自己的其他登录方式，也可以对不同的错误单独处理
                            
                            if completeResult.code == 1009{
                                // 无SIM卡
                                SVProgressHUD.showInfo(withStatus: "此手机无SIM卡")
                            }else if completeResult.code == 1013{
                                // 其他方式登录 @"用户使用手机验证码进行注册登录"
                                SVProgressHUD.showInfo(withStatus: "用户使用手机验证码进行注册登录")
                            }else if completeResult.code == 1008{
                                SVProgressHUD.showInfo(withStatus: "请打开蜂窝移动网络")
                            }else {
                                // 跳转验证码页面   1001  1002  1003  1004  1005 1006 1007
                                SVProgressHUD.showInfo(withStatus: "网络状况不稳定，切换至验证码登录")
                            }
                        }
                    })
                }else{
                    NSLog("quickAuthLogin Success:%@",completeResult.data ?? "")
                    
                    //urlStr:用户后台对接闪验后台后配置的API，以下为Demo提供的调试API及调用示例，在调试阶段可暂时调用此API，也可用此API验证后台API是否正确配置
                    var urlStr : String?
                    let APIString = "https://api.253.com/"
                    
                    if let telecom = completeResult.data?["telecom"] as! String?{
                        switch telecom {
                        case "CMCC":
                            urlStr = APIString.appendingFormat("open/flashsdk/mobile-query-m")
                            break
                        case "CUCC":
                            urlStr = APIString.appendingFormat("open/flashsdk/mobile-query-u")
                            break
                        case "CTCC":
                            urlStr = APIString.appendingFormat("open/flashsdk/mobile-query-t")
                            break
                        default:
                            break
                        }
                    }
                    
                    if let urlStr = urlStr{
                        let dataDict = completeResult.data as! Parameters
                        
                        Alamofire.request(urlStr, method:.post, parameters:dataDict, encoding:URLEncoding.default, headers:[:]).responseJSON(completionHandler: { (response) in
                            if response.result.isSuccess {
                                if let json = response.result.value{
                                    let jsonDict = JSON(json)
                                    if jsonDict["chargeStatus"].int ?? 0 == 1{
                                        let mobileName = jsonDict["data"]["mobileName"].string ?? ""
                                        let mobileCode = StringDecryptUseDES.decryptUseDESString(mobileName, key: "tDo3Ml2K")//appKey
                                        DispatchQueue.main.async(execute: {
                                            SVProgressHUD.showSuccess(withStatus: ("免密登录成功,手机号：\(mobileCode)"))
                                        })
                                        print(("免密登录成功,手机号：\(mobileCode)"))
                                        return;
                                    }
                                }
                            }
                            DispatchQueue.main.async(execute: {
                                SVProgressHUD.showInfo(withStatus: ("免密登录失败：\(response.description)"))
                                print(("免密登录失败：\(response.description)"))
                            })
                        })
                    }
                }
            }
        }
    ```

#### -quickAuthLoginWith:complete:正确返回示例
```ObjC
completeResult->_data:
{
    accessToken = 453039d47fa7e10a3624763d49606e44;
    appId = XXXXXXXX;
    device = iPhone6sPlus;
    randoms = "34988845-27cb-4b6d-b433-15cde08d009c";
    sign = "0uhhHU6CBT9eifq9iuL7UNxAhQA=";
    telecom = CUCC;
    timestamp = 1542607996672;
    version = "2.0.5";
}
```
开发者需将此data字典作为参数，以<font color=red size=4>form-data</font>格式完整地发送到开发者后台配置的`查询手机号API`，在调试阶段也可以使用Demo中的API

#### -quickAuthLoginWith:complete:报错处理

`completeResult->_error`:
- 用户取消登录(授权页点击返回) 【处理建议：若无特殊需求可不做处理】
- 用户选择其他方式登录(点击授权页自带的其他方式登录): 【处理建议：可根据实际情况跳转其他登录方式 】
- 其他错误 【处理建议：使用闪验通道失败，可根据实际情况跳转其他登录方式 】

#### `token查询手机号API`正确返回示例

```ObjC
{
	"chargeStatus": 1,
	"message": "成功",
	"data": {
		"tradeNo": "18112115031414011",
		"mobileName": "OaLj8kkXPwFGp/eRk+3vQQ\u003d\u003d"
	},
	"code": "200000"
}
```
- chargeStatus：1成功，其他失败
- tradeNo：交易流水号
- mobileName：DES加密的真实手机号，使用CBC模式，PKCS5Padding填充原则。CBC模式对应的iv偏移向量为：byte[] iv = { 1, 2, 3, 4, 5, 6, 7, 8 }，key为appKey


### 授权页页面调整说明
#### 电信
##### 电信授权页页面可调整属性：

```ObjC
//电信配置
**CLCTCCUIConfigure**:

UIColor * bkColor;//页面背景色
NSString * ctcctitle;//导航栏标题
UIColor * NavTitleColor;//导航栏标题颜色
CGFloat NavTitleFont;//导航栏标题文字大小
NSString *  NavtitleType;//导航栏标题字体
UIColor *  NavBKColor;//导航栏背景颜色

CGFloat logoImageWidth;//logo的宽
CGFloat logoImageHeigh;//logo的高
CGFloat logoImageOffsetX;//logo的左右偏移量
CGFloat logoImageOffsetY;//logo的上下偏移量
BOOL logoHiden;//logo的显隐
CGFloat leftImageOffsetX;//logo声明的左右偏移量
CGFloat leftImageOffsetY;//logo声明的上下偏移量
CGFloat declaractionOffsetX;//文字声明的左右偏移量
CGFloat declaractionOffsetY;//文字声明的上下偏移量
CGFloat phoneViewWidth;//文本框的宽
CGFloat phoneViewHeigh;//文本框的高
CGFloat phoneViewOffsetX;//文本框的左右偏移量
CGFloat phoneViewOffsetY;//文本框的上下偏移量
UIColor * phoneViewBK;//文本框的背景颜色
NSString * phoneNum;//显示特定手机号
UIColor * phoneNumColor;//手机号颜色
CGFloat phoneNumFont;//手机号字体大小
BOOL changeNumBtnHiden;//其他号码的显隐
UIColor * changeNumBtnColor;//其他号码字体颜色
CGFloat changeNumFont;//其他号码字体大小

//免密登录按钮
NSString * loginBtnTitle;//免密登录按钮的文字
UIColor * loginBtnTitleColor;//免密登录按钮字体颜色
CGFloat loginBtnTitleFont;//免密登录按钮字体大小
NSAttributedString * loginBtnAttributedTitle;//AttributedString,如果设置了该属性，loginBtnTitle/loginBtnTitleColor/loginBtnTitleFont 将无效

CGFloat loginBtnWidth;//免密登录按钮的宽
CGFloat loginBtnHeigh;//免密登录按钮的高
CGFloat loginBtnOffsetX;//免密登录按钮的左右偏移量
CGFloat loginBtnOffsetY;//免密登录按钮的上下偏移量
UIColor * loginBtnBKColor;//免密登录按钮背景颜色

/**
 * The array of CGColorRef objects defining the color of each gradient
 * stop. Defaults to nil. Animatable.
 *eg. colors = @[(id)[UIColor redColor].CGColor, (id)[UIColor whiteColor].CGColor, (id)[UIColor blueColor].CGColor];
 */
NSArray * loginBtnBgColors;//一键登录按钮渐变色

CGFloat otherLoginWayBtnOffsetX;//其他方式登录按钮左右偏移量
CGFloat otherLoginWayBtnOffsetY;//其他方式登录按钮上下偏移量
UIColor * otherLoginWayBtnTextColor;//其他方式登录按钮文字颜色
UIColor * otherLoginWayBtnBgColor;//其他方式登录按钮背景颜色
BOOL otherLoginWayBtnHidden;//其他方式登录按钮是否隐藏
CGFloat protocolOffsetX;//底部协议的左右偏移量
CGFloat protocolOffsetY;//底部协议的上下偏移量
```
##### 修改电信授权页中的图片：<a name="修改电信授权页中的图片"></a>
HTMLResource.bundle 文件夹为电信资源文件夹，可用同名图片替换（bundle中无法直接查看原图片尺寸，可以将图片复制到外部查看）

#### 移动
##### 移动授权页页面可调整属性：

```ObjC
//移动配置
**CLCMCCUIConfigure**:

//MARK:导航栏*************

/**导航栏颜色*/
 UIColor *navColor;
/**状态栏着色样式*/
 UIBarStyle barStyle;
/**导航栏标题*/
 NSAttributedString *navText;
/**导航返回图标*/
 UIImage *navReturnImg;
/**导航栏右侧自定义控件*/
 UIBarButtonItem *navControl;

//MARK:图片设置************

/**LOGO图片*/
 UIImage *logoImg;
/**LOGO图片宽度*/
 CGFloat logoWidth;
/**LOGO图片高度*/
 CGFloat logoHeight;
/**LOGO图片偏移量*/
 CGFloat logoOffsetY;
/**LOGO图片隐藏*/
 BOOL logoHidden;

//MARK:登录按钮************

/**登录按钮文本*/
 NSString *logBtnText;
/**登录按钮Y偏移量*/
 CGFloat logBtnOffsetY;
/**登录按钮文本颜色*/
 UIColor *logBtnTextColor;
/**登录按钮背景颜色*/
 UIColor *logBtnColor;

//MARK:号码框设置************

/**显示旧版号码栏样式*/
 BOOL oldStyle;
/**手机号码字体颜色*/
 UIColor *numberColor;
/**隐藏切换账号按钮*/
 BOOL swithAccHidden;
/**切换账号字体颜色*/
 UIColor *swithAccTextColor;
/**号码栏Y偏移量*/
 CGFloat numFieldOffsetY;

//MARK:隐私条款************

/**复选框未选中时图片*/
 UIImage *uncheckedImg;
/**复选框选中时图片*/
 UIImage *checkedImg;
/**隐私条款名称（含书名号）*/
 NSString *appPrivacy;
/**隐私条款名称颜色（含书名号）*/
 UIColor *appPrivacyColor;
/**隐私栏文字颜色（不包含条款）*/
 UIColor *privacyTextColor;
/**隐私条款链接*/
 NSString *appPrivacyURL;
/**隐私条款Y偏移量*/
 CGFloat privacyOffsetY;

//MARK:底部标识Title************

/**slogan偏移量Y*/
 CGFloat sloganOffsetY;
/**slogan文字颜色*/
 UIColor *sloganTextColor;

```

##### 移动授权页添加自定义控件示例：
- **ObjC**:

    ```ObjC
    // 快捷登录
    - (void)quickLoginBtnClick:(UIButton *)sender {
        ...
        //移动定制界面
        CLCMCCUIConfigure * cmccUIConfigure = [CLCMCCUIConfigure new];
        cmccUIConfigure.viewController = self;
        cmccUIConfigure.cmccCustomAreaView = ^(UIView * _Nonnull customAreaView) {
            UIButton *otherLoginWayBtn = [[UIButton alloc] init];
            [otherLoginWayBtn.titleLabel setFont:[UIFont systemFontOfSize:15.0*WIDTHRADIU]];
            [otherLoginWayBtn setTitle:@"其他方式登录" forState:UIControlStateNormal];
            otherLoginWayBtn.titleLabel.textAlignment  = NSTextAlignmentCenter;
            // 根据字体得到NSString的尺寸
            CGSize otherLoginWayBtnSize = [otherLoginWayBtn.titleLabel.text sizeWithAttributes:[NSDictionary dictionaryWithObjectsAndKeys:[UIFont systemFontOfSize:15.0*WIDTHRADIU],NSFontAttributeName, nil]];
            CGFloat otherLoginWayBtnOffsetX = 0.5*(UIScreen.mainScreen.bounds.size.width - otherLoginWayBtnSize.width*WIDTHRADIU);
            CGFloat otherLoginWayBtnOffsetY = 340*WIDTHRADIU+cl_kNavBarHeight-30*WIDTHRADIU;
            otherLoginWayBtn.frame = CGRectMake(otherLoginWayBtnOffsetX, otherLoginWayBtnOffsetY, otherLoginWayBtnSize.width*WIDTHRADIU, otherLoginWayBtnSize.height*WIDTHRADIU);
            [otherLoginWayBtn setTitleColor:[UIColor colorWithRed:139/255.0 green:142/255.0 blue:149/255.0 alpha:1] forState:UIControlStateNormal];
            [otherLoginWayBtn addTarget:weakself action:@selector(otherLoginWayBtnClicedCMCC:) forControlEvents:UIControlEventTouchUpInside];
            dispatch_async(dispatch_get_main_queue(), ^(void) {
                [customAreaView addSubview:otherLoginWayBtn];
            });
        };
        ...
     }
    //移动授权页 点击其他方式登录
    -(void)otherLoginWayBtnClicedCMCC:(UIButton *)sender{
        dispatch_async(dispatch_get_main_queue(), ^{
            [self.navigationController.viewControllers.lastObject dismissViewControllerAnimated:YES completion:nil];
        });
        [SVProgressHUD showInfoWithStatus:@"用户使用手机验证码进行注册登录"];
    }
    ```

- **Swift**:

    ```swift
    @IBAction func quickLogin(_ sender: UIButton) {
        ...
        //移动定制界面
        let cmccUIConfigure = CLCMCCUIConfigure()
        //requried
        cmccUIConfigure.viewController = self
        //Optional:
        cmccUIConfigure.cmccCustomAreaView = {
                [unowned self] view in
                let otherLoginButtonWay = UIButton()
                otherLoginButtonWay.setTitle("其他方式登录", for: .normal)
                otherLoginButtonWay.setTitleColor(UIColor.gray, for: .normal)
                otherLoginButtonWay.titleLabel?.font = UIFont.systemFont(ofSize: 15)
                view.addSubview(otherLoginButtonWay)
                otherLoginButtonWay.snp.makeConstraints { (make) in
                    make.centerX.equalToSuperview()
                    make.centerY.equalToSuperview().offset(50)
                    make.width.equalToSuperview()
                    make.height.equalTo(40)
                }
                otherLoginButtonWay.addTarget(self, action: #selector(self.otherLoginButtonWay(_:)), for: .touchUpInside)
        }
        ...
    }
        
    //移动授权页 点击其他方式登录
    @objc func otherLoginButtonWay(_ sender: UIButton) {
            DispatchQueue.main.async(execute: {
                SVProgressHUD.showSuccess(withStatus: ("用户选择其他方式登录"))
            })
        }
    ```
##### 修改移动授权页中的图片：<a name="修改移动授权页中的图片"></a>
TYRZResource.bundle 文件夹为电信资源文件夹，可用同名图片替换（bundle中无法直接查看原图片尺寸，可以将图片复制到外部查看）

#### 联通
##### 联通授权页页面可调整属性：

```ObjC
//联通配置
**CLCUCCUIConfigure**:

UIImage * UAPageNavLeftLogo;//设置导航栏返回图标
UIColor * UAPageNavBackgroundColor;//设置导航栏背景色
NSString * UAPageNavTitle;//设置导航栏标题文字内容
NSNumber * UAPageNavHelpHidden;//设置帮助按钮显示或隐藏，YES隐藏，NO显示
NSNumber * UAPageNavLineHidden;//设置导航栏头部横线显示或隐藏，YES隐藏，NO显示
UIImage *  UAPageContentLogo;//设置logo图片，默认为联通logo
UIColor * UAPageContentLoginButtonBGColor;//设置登录按钮的底色
UIImage * UAPageContentLoginButtonBGImage;//设置登录按钮背景图（如果同时设置按钮底色，底色将覆盖背景图）
NSNumber * UAPageContentLoginButtonCornerRadius;//设置登录按钮圆角（根据按钮高度调整圆角）
UIFont * UAPageContentLoginButtonTitleFont;//设置登录按钮字体和大小
UIColor * UAPageContentLoginButtonTitleColor;//设置登录按钮字体颜色
NSString * UAPageContentLoginButtonTitle;//设置登录按钮文字
NSNumber * UAPageLoadingBackgroundWidth;//设置Loading背景宽度
NSNumber * UAPageLoadingBackgroundHeight;//设置Loading背景高度
UIColor * UAPageLoadingBackgroundColor;//设置Loading背景颜色
NSNumber * UAPageLoadingBackgroundRadius;//设置Loading背景圆角
NSString * UAPageLoadingTitle;//设置Loading提示文字内容
UIColor * UAPageLoadingTitleColor;//设置Loading提示文字颜色
UIFont * UAPageLoadingTitleFont;//设置Loading提示文字大小
NSNumber * UAPageLoadingTitleHeight;//设置Loading提示文字高度
NSMutableArray * UAPageLoadingResArray;//设置Loading动画帧图片数组（必须为UIImage对象
NSNumber * UAPageLoadingResDuration;//设置Loading动画一次完整效果的持续时间
NSNumber * UAPageLoadingResWidth;//设置Loading动画宽度
NSNumber * UAPageLoadingResHeight;//设置Loading动画高度

//添加自定义控件
void (^cuccCustomAreaView)(UIView *customAreaView);
```

##### 联通授权页添加自定义控件示例：

- **ObjC**:
    ```ObjC
    // 快捷登录
    - (void)quickLoginBtnClick:(UIButton *)sender {
        ...
            //联通定制界面
            CLCUCCUIConfigure * cuccUIConfigure = [CLCUCCUIConfigure new];
            cuccUIConfigure.viewController = self;
            //授权页添加自定义视图示例，可选
            cuccUIConfigure.cuccCustomAreaView = ^(UIView * _Nonnull customAreaView) {
                UIButton *otherLoginWayBtn = [[UIButton alloc] init];
                [otherLoginWayBtn.titleLabel setFont:[UIFont systemFontOfSize:15.0*WIDTHRADIU]];
                [otherLoginWayBtn setTitle:@"其他方式登录" forState:UIControlStateNormal];
                otherLoginWayBtn.titleLabel.textAlignment  = NSTextAlignmentCenter;
                // 根据字体得到NSString的尺寸
                CGSize otherLoginWayBtnSize = [otherLoginWayBtn.titleLabel.text sizeWithAttributes:[NSDictionary dictionaryWithObjectsAndKeys:[UIFont systemFontOfSize:15.0*WIDTHRADIU],NSFontAttributeName, nil]];
                CGFloat otherLoginWayBtnOffsetX = 0.5*(UIScreen.mainScreen.bounds.size.width - otherLoginWayBtnSize.width*WIDTHRADIU);
                CGFloat otherLoginWayBtnOffsetY = 30*WIDTHRADIU;
                otherLoginWayBtn.frame = CGRectMake(otherLoginWayBtnOffsetX, otherLoginWayBtnOffsetY, otherLoginWayBtnSize.width*WIDTHRADIU, otherLoginWayBtnSize.height*WIDTHRADIU);
                [otherLoginWayBtn setTitleColor:[UIColor colorWithRed:139/255.0 green:142/255.0 blue:149/255.0 alpha:1] forState:UIControlStateNormal];
                [customAreaView addSubview:otherLoginWayBtn];
                [otherLoginWayBtn addTarget:weakself action:@selector(otherLoginWayBtnClicedCUCC:) forControlEvents:UIControlEventTouchUpInside];
            };
            //开发者自己的Loading
            [SVProgressHUD setContainerView:self.view];
            [SVProgressHUD show];
            
            [CLShanYanSDKManager quickAuthLoginWithConfigureCUCC:cuccUIConfigure timeOut:4 complete:^(CLCompleteResult* _Nonnull completeResult) {
            ...
    }
    
    //自定义界面绑定的方法
    -(void)otherLoginWayBtnClicedCUCC:(UIButton *)sender{
        dispatch_async(dispatch_get_main_queue(), ^{
            //建议用联通传入的viewcontroller来dismiss
            [[UIApplication sharedApplication].delegate.window.rootViewController dismissViewControllerAnimated:YES completion:nil];
        });
        [SVProgressHUD showInfoWithStatus:@"用户使用手机验证码进行注册登录"];
    }
    ```

- **Swift**:
    
    ```swift
    @IBAction func quickLogin(_ sender: UIButton) {
    ...
    //联通定制界面
    let cuccUIConfigure = CLCUCCUIConfigure()
    //requried
    cuccUIConfigure.viewController = self
    //Optional:
    cuccUIConfigure.cuccCustomAreaView = {
            [unowned self] view in
            let otherLoginButtonWay = UIButton()
            otherLoginButtonWay.setTitle("其他方式登录", for: .normal)
            otherLoginButtonWay.setTitleColor(UIColor.gray, for: .normal)
            otherLoginButtonWay.titleLabel?.font = UIFont.systemFont(ofSize: 15)
            view.addSubview(otherLoginButtonWay)
            otherLoginButtonWay.snp.makeConstraints { (make) in
                make.center.equalToSuperview()
                make.width.equalToSuperview()
                make.height.equalTo(40)
            }
            otherLoginButtonWay.addTarget(self, action: #selector(self.otherLoginButtonWay(_:)), for: .touchUpInside)
        }
    ...
    }
    //自定义界面绑定的方法
    @objc func otherLoginButtonWay(_ sender: UIButton) {
        sender.isEnabled = false
        DispatchQueue.main.asyncAfter(deadline: .now()+0.5, execute:{
            sender.isEnabled = true
        })
    
        DispatchQueue.main.async(execute: {
            self.dismiss(animated: true, completion: nil)
            SVProgressHUD.showSuccess(withStatus: ("用户选择其他方式登录"))
        })
}
    ```

##### 修改联通授权页中的图片：<a name="修改联通授权页中的图片"></a>
`uni_account_login_sdk_res.bundle` 文件夹为联通资源文件夹，可用同名图片替换（bundle中无法直接查看原图片尺寸，可以将图片复制到外部查看）    

### 进阶使用说明
 <a name="进阶使用说明"></a>
#### 查询SDK预初始化状态API

```ObjC
typedef NS_ENUM(NSInteger, CLSDKInitStutas) {
    CLSDKInitStutasERRORIniting,//失败-未完成（正在进行中）
    CLSDKInitStutasERRORTimeOut,//失败-超时
    CLSDKInitStutasERRORFailure,//失败-出错
    CLSDKInitStutasSUCCESS,//成功
};

/**
 获取SDK预初始化完成情况（成功/失败），用户可以在将要调用闪验一键登录方法处，通过此方法获取SDK预初始化情况，对于预初始化失败的，仍可以直接调一键登录接口，由用户自行决定*/
+(CLSDKInitStutas)clSDKInitStutas;
```



在调用一键登录前，可以通过SDK提供的`查询SDK预初始化状态API`查询SDK预初始化状态,然后根据根据预初始化状态自行决定是否继续使用闪验一键登录。（当预初始化状态为失败时，SDK在调用一键登录时，内部会重新执行预初始化，成功后拉起授权页，此种情况会导致拉起授权页会有短暂的延迟，开发者可以选择接受此延迟并继续使用闪验一键登录，也可以选择跳过闪验，走其他方式登录）
#### 进阶使用示例代码
- **ObjC**:
    
    ```ObjC
    // 用户需要使用闪验一键登录时的方法
    - (void)quickLoginBtnClick:(UIButton *)sender {
        __weak typeof(self) weakself = self;
            //此处可查询SDK预初始化状态，根据预初始化状态自行决定是否继续使用闪验一键登录。也可以不判断，直接调用闪验一键登录
            if ([CLShanYanSDKManager clSDKInitStutas] == CLSDKInitStutasERRORIniting) {
                //调一键登录时，查询预初始化失败：未完成
                //走其他方式登录...
                return;
            }else if ([CLShanYanSDKManager clSDKInitStutas] == CLSDKInitStutasERRORFailure){
                //调一键登录时，查询预初始化失败：失败
                //走其他方式登录...
                return;
            }else if ([CLShanYanSDKManager clSDKInitStutas] == CLSDKInitStutasERRORTimeOut){
                //调一键登录时，查询预初始化失败：超时
                //继续使用闪验一键登录
            }
        
        //继续使用闪验一键登录
        //电信配置
        CLCTCCUIConfigure * ctccUIConfigure = [CLCTCCUIConfigure new];
        //ctccUIConfigure.navigationController = self.navigationController;
        ctccUIConfigure.viewController = self;
        //移动配置
        CLCMCCUIConfigure * cmccUIConfigure = [CLCMCCUIConfigure new];
        cmccUIConfigure.viewController = self;
        //联通配置
        CLCUCCUIConfigure * cuccUIConfigure = [CLCUCCUIConfigure new];
        cuccUIConfigure.viewController = self;
        //用户自己的loading
        [SVProgressHUD setContainerView:self.view];
        [SVProgressHUD show];
        //闪验一键登录接口（将拉起授权页）
        [CLShanYanSDKManager quickAuthLoginWithConfigureCTCC:ctccUIConfigure CMCC:cmccUIConfigure CUCC:cuccUIConfigure timeOut:4 complete:^(CLCompleteResult * _Nonnull completeResult) {
            if (completeResult.error) {
            ...
    ```

    
- **Swift**:
    
    ```swift
        @IBAction func quickLogin(_ sender: UIButton) {
            sender.isEnabled = false
            DispatchQueue.main.asyncAfter(deadline: .now()+0.5, execute:{
                sender.isEnabled = true
            })
    
            //此处可查询SDK预初始化状态，根据预初始化状态自行决定是否继续使用闪验一键登录。也可以不判断，直接调用闪验一键登录
            if CLShanYanSDKManager.clSDKInitStutas() != .SUCCESS {
                print("闪验预初始化失败，开发者自行决定是否继续使用闪验，可以继续使用，但拉起授权页会有短暂延迟")
               // return; //不继续使用闪验则return，走开发者自己的通道，如短信验证码通道等
            }
    
            //电信定制界面
            let ctccUIConfigure = CLCTCCUIConfigure()
            //requried
            ctccUIConfigure.viewController = self
            ...
    ```




## SDK 错误代码对照表

### 外层错误码：用于快速分类问题，同一外层码可能对应不同的内层码

| 外层返回码	| 返回码描述 | 
| ------ | ------ |
| 1000	    |一键登录成功，解析result，可得到网络请求参数
| 1001	    |SDK初始化失败
| 1002	    |运营商信息获取失败
| 1003	    |一键登录联通获取token失败
| 1004	    |一键登录电信获取token失败
| 1005	    |一键登录移动获取token失败
| 1007	    |网络请求失败
| 1008	    |未开启移动网络
| 1009	    |未检测到sim卡
| 1010	    |OPPO手机第一次使用需关闭WiFi
| 1011	    |移动/联通取消免密登录
| 1012    |电信取消免密登录
| 1013	    |用户使用验证码进行注册登录
| 1014	    |未知错误
| 1015	    |签名验证不通过
| 1016  	|APPID为空
| 1017	    |AppKey为空
| 1018	    |无网络（缺少时间参数）
| 1019    |系统异常/余额不足/请求非法超时
| 1020	    |非三大运营商，无法使用一键登录功能
| 1021	    |运营商信息获取失败（accessToken失效）
| 1022	    |移动、电信预初始化完成
| 1023    |预初始化失败
| 1024	    |联通预初始化完成
| 1027    |联通获取Token超时

### 内层code返回码：用于精确定位问题
- 外层Code为1003或者1103时，内层code返回码（联通返回码）

| 状态码| 信息（msg）|	示例说明 
| ------| ------------   | ------------ 
|100    |成功                           
|101	|鉴权失败	|公钥或者apiKey不正确           
|103	|成功（无数据返回）                         
|104	|系统繁忙	                                
|100000	|通用，未明确定义的其他错误	                
|100001	|网络出错	|apiKey配置错误或者404错误
|100002	|参数错误	|服务未初始化
|100003	|数据格式错误	|服务器返回结果在客户端解析出错
|100004	|无结果	|服务器返回null
|100005	|数据不匹配|短信上行的认证结果与填入的不匹配计为认证失败
|100006	|包名不匹配	|服务器返回的结果非本app计为失败
|100007	|apikey为空	|应用未填入apiKey密钥
|100008	|超时	|取号或认证时间超过超时时间
|100009	|取消	|用户取消操作，计为失败
|100012	|无公钥	|应用未填入公钥
|100016	|公钥出错	
|2001	|取号/认证失败	
|5001	|序列号不存在|seq过期或已使用（seq只能使用一次）
|6001	|参数出错	|配置信息填写错误
|6002	|应用信息错误	
|6003	|SDK信息错误	
|6005	|接入信息错误	
|6006	|获取接入信息流控类型错误	
|6008	|流控超限	
|6009	|设备信息未注册	
|6010	|应用秘钥信息不匹配	
|7004	|公司或应用ID信息出错	
|8001	|无支付权限	
|8002	|余额不足	

- 外层Code为1004或者1104时，内层返回码（电信返回码）

| 返回码 | 返回码描述 |
| --- | --- 
| 0  | 请求成功
|-64	|permission-denied(无权限访问)
|-65	|API-request-rates-Exceed-Limitations(调用接口超限)
|-10001	|取号失败
|-10002	|参数错误
|-10003	|解密失败
|-10004	|ip受限
|-10005	|异网取号回调参数异常
|-10006	|Mdn取号失败，且属于电信网络
|-10007	|重定向到异网取号
|-10008	|超过预设取号阈值
|-10009	|时间戳过期
|-20005	|sign-invalid(签名错误）
|-7999	|服务不可用（其他错误，默认返回值）
|-8000	|responseCode非200（网络错误，http状态码错误）
|-8001	|请求网络异常
|-8100	|无网络连接（网络错误）
|-8101	|获取失败（切换失败）
|-9999	|网络故障(networkauth-fail)
|-30003 |topClass-invalid
|-8003	|请求超时

- 外层Code为1005或者1105或者 1015时，内层返回码（移动返回码）

|SDK返回码|  |
| --- | --- 
| 返回码 | 返回码描述 
|103000	|成功
|102101	|无网络
|102102	|网络异常
|102103	|未开启数据网络
|102121	|用户取消登录
|102203	|输入参数错误
|102223	|数据解析异常
|102507	|请求超时
|102508	|数据网络切换失败
|200002	|手机未安装sim卡
|200005	|用户未授权（READ_PHONE_STATE）
|200006	|用户未授权（SEND_SMS）
|200007	|authType仅使用短信验证码认证
|200008	|1. authType参数为空；2. authType参数不合法；
|200009	|应用合法性校验失败（包名包签名未填写正确）
|200010	|预取号时imsi获取失败或者没有sim卡
|200012	|取号失败，跳短信验证码登录
|200013	|短信上行发送短信失败（短信上行）
|200014	|手机号码格式错误（短验）
|200015	|短信验证码格式错误
|200016	|更新KS失败
|200017	|非移动卡不支持短信上行
|200018	|不支持网关登录
|200019	|不支持短信验证码登录
|200020	|用户取消登录
|200021	|数据解析异常（服务器异常可重新尝试）
|200022	|无网络状态
|200023	|请求超时
|200024	|数据网络切换失败
|200025	|未知错误一般出现在线程捕获异常，请配合异常打印分析
|200026	|输入参数错误
|200027	|预取号时未开启数据流量
|200028	|网络请求出错（根据日志分析）
|200029	|请求出错,上次请求未完成
|200030	|没有初始化参数
|200031	|生成token失败
|200032	|KS缓存不存在
|200033	|复用中间件获取Token失败
|200034	|预取号token失效
|200035	|协商ks失败
|200036	|预取号失败
|200037	|获取不到openid
|200038	|电信重定向失败
|200039	|电信取号接口返回失败
|200040	|UI资源加载异常
|200042	|授权页弹出异常
|200060	|用户点击“切换账号”且使用应用自己的短信验证码时返回
|200062	|联通号码不支持预取号
|200063	|电信号码不支持预取号
|
|获取手机号码接口返回码
| 返回码 | 返回码描述 
|103000	|返回成功
|103101	|签名错误
|103102	|包名/包签名/bundle id错误
|103106	|输入手机号不合法（短验）
|103107	|已存在相同的随机数（短验）
|103108	|短信验证码错误
|103109	|短信验证码超时
|103111	|wap网关IP错误
|103112	|错误的请求
|103113	|token校验错误
|103119	|appid不合法
|103122	|btid不存在
|103125	|手机号格式错误（短验）
|103127	|证书验证：版本过期
|103133	|sourceid不合法
|103138	|appid已存在
|103139	|sourceid已存在
|103202	|缓存用户不存在或者验证短信输入失败次数过多
|103203	|缓存用户不存在（短信上行）
|103204	|缓存随机数不存
|103205	|服务器异常
|103207	|发送短信失败
|103211	|其他错误
|103214	|访问缓存或数据库错误
|103401	|消息签名为空
|103404	|加密失败
|103408	|此sourceId注册已达上限99次
|103409	|query参数为空
|103412	|无效的请求
|103414	|参数效验异常
|103505	|重放攻击
|103511	|源IP不合法
|103810	|token校验失败，接口版本不一致
|103811	|token为空
|103901	|短信验证码下发次数已达上限 (一分钟内最多5次,一天最多10次)
|103902	|临时取号凭证scrip校验失败
|103911	|请求过于频繁（短信校验）
|103922	|自动升级文件没找到
|104201	|token已经被校验过或者超时失效
|104202	|短信验证失败过多
|105001	|联通网关取号失败
|105002	|移动网关取号失败
|105003	|电信网关取号失败
|105005	|短信上行发送信息为空
|105007	|手机号码格式错误（短信上行）
|105008	|短信内容为空（短信上行）
|105010	|script失效或者非法
|105011	|参数加密的私钥失效或者非法
|105012	|不支持电信取号
|105013	|不支持联通取号
|105018	|用户权限不够
|105019	|应用未授权（未勾选能力）
|105302	|AppId不在白名单


- 外层Code为1019或者1002时，内层返回码（java后台返回码）

|	返回码|	返回码描述
| ------| ------------  
|	0   |成功
|403000	|网关校验失败(例如验签等等)
|6006	|鉴权失败(例如验签等等)
|6007	|账户余额不足
|10022	|参数校验不通过
|000102	|SDK未初始化完成，请联系客服
|9999	|系统异常

## 常见问题
- 编译报 `ld: 38 duplicate symbols for architecture arm64
clang: error: linker command failed with exit code 1 (use -v to see invocation)`
    - 解决方案：`OtherLinkerFlags`项去掉`-all_load`添加`-force_load`并添加framework路径，参考 Xcode配置添加`-force_load`

- 运行报`Terminating app due to uncaught exception 'NSInvalidArgumentException', reason: '-[CLSDKInitModel cl_modelInitWithCoder:]: unrecognized selector sent to instance` 错误
    - 解决方案：添加`OtherLinkerFlags`项`-force_load`并添加framework路径，参考 <a href="#工程配置">Xcode配置添加`-force_load`</a>

- 报 403000 6006 请求非法，签名验证不通过
    - 解决方案：
        - 替换Demo中appid/appkey和bundleID为自己申请的，运行Demo确定Demo是否可以正常完成流程，如果不能，请联系客服。
        - 如果Demo正常运行，用开发者自己的工程运行报403000，请检查最后一步用获取到的token调用`手机号查询API`是，是否是以form-data格式发送参数：使用AFN或者Alamofire直接发送completeResult.data，使用原生NSURLSession请将completeResult.data的每个字段值进行**URLEncode编码**再拼接成form-data格式字符串（"key1=value1&key2=value2&..."）再发送，**Objc版Demo内有两种方式发送的示例代码**
        - 关于如何确定最终是否以formData形式发送，可以使用charls抓包工具，查看request的headers里的Content-Type是否为`application/x-www-form-urlencoded`，以及completeResult.data的sign字段带有 **+** 号时 **+** 号丢失的情况
        - 如果开发者后台已经接入`手机号查询API`，请开发者后台也确认后台的发送格式
- 如何修改授权页返回按钮和logo图标
    - 解决方案：参考<a href="#修改授权页中的图片">修改联通授权页中的图片</a>

