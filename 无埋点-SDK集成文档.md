无埋点 SDK 具备自动采集基本的用户行为事件，比如点击和页面浏览等行为数据。

---

# 开发环境

- Xcode 9.0
- ARC
- iOS 8.0 以上

***

## 1. Cocoapods集成

在你的Podfile文件中添加

```c
pod 'GrowingAnalytics-cdp/Autotracker'
```

- Ex: 如果你是2.x版本迁移3.x版本的老用户，还需要导入
```c
pod 'GrowingAnalytics-upgrade/Autotracker-upgrade-2to3-cdp'
```
> 使用GrowingAnalytics-upgrade后，不需要修改相关的埋点api，只需要修改初始化方法
## 2. 添加 URL Scheme

URL Scheme 是您在 GrowingIO 平台创建应用时生成的该应用的唯一标识。把 URL Scheme 添加到您的项目，以便使用Mobile Debug等功能时唤醒您的应用。  

选择工程 -> Target -> Info -> URL Types -> 添加您的Url Scheme 即可

>  你需要在GrowingIO网站上先创建你的App应用，获取Url Scheme

## 3. SDK初始化配置

1. 导入头文件`"GrowingAutotracker.h"`请将以下 `GrowingTracker.startWithConfiguration`加在您的`AppDelegate` 的 `application:didFinishLaunchingWithOptions:` 方法中  
   代码示例:

```c
// Config GrowingIO
// 参数需要从GrowingIO网站上，创建新应用，或从已知应用中获取 
// YourProjectId eg:0a1b4118dd954ec3bcc69da5138bdb96
// YourServerHost eg:http://106.75.81.105:8080
// YourDatasourceId eg: 11223344aabbcc
GrowingTrackConfiguration *configuration = [GrowingTrackConfiguration configurationWithProjectId:@"YourProjectId"];
configuration.dataCollectionServerHost = @"YourProjectId";
configuration.dataSourceId = @"YourDatasourceId";
[GrowingAutotracker startWithConfiguration:configuration launchOptions:launchOptions];
```
- Ex: 如果你是2.x版本迁移3.x版本的老用户，还需要在此之前调用[Growing upgrade]，非老版本迁移用户请忽略：

```c
//导入Growing.h
[Growing upgrade];
GrowingTrackConfiguration *configuration = [GrowingTrackConfiguration configurationWithProjectId:@"YourProjectId"];
configuration.dataCollectionServerHost = @"YourProjectId";
configuration.dataSourceId = @"YourDatasourceId";
[GrowingAutotracker startWithConfiguration:configuration launchOptions:launchOptions];
```

2. 在appDelegate.m文件中实现urlSchme跳转以及DeepLink跳转的代理方法

```c
// url scheme跳转
- (BOOL)application:(UIApplication *)application
            openURL:(NSURL *)url
  sourceApplication:(NSNSString *)sourceApplication
         annotation:(id)annotation {

    return NO;
}

// universal Link执行
- (BOOL) application:(UIApplication *)application
continueUserActivity:(NSUserActivity *)userActivity
  restorationHandler:(void (^)(NSArray<id <UIUserActivityRestoring>> *_Nullable))restorationHandler {
    return YES;
}
```

3. 若使用了iOS 13的 UIScene，请在你指定的SceneDelegate中设置如下

```c
- (void)scene:(UIScene *)scene continueUserActivity:(NSUserActivity *)userActivity {
}

- (void)scene:(UIScene *)scene openURLContexts:(NSSet<UIOpenURLContext *> *)URLContexts {
}
```



> 上述代理方法空实现即可，SDK会自动加入处理代码

## 4. SDK 初始化配置项

| API                        | 参数类型         | 是否必填 | 默认值 | 说明                                                      |
| :------------------------- | :--------------- | :------: | :----- | :-------------------------------------------------------- |
| `projectId`                | `NSNSString`     |    是    | `nil`  | 官网的中您的项目ID                                        |
| `urlScheme`                | `NSNSString`     |    是    | `nil`  | 官网的中您的相应APP的UrlScheme                            |
| `dataSourceId`             | `NSNSString`     |    是    | `nil`  | 官网的中您的相应APP的DataSourceId                         |
| `dataCollectionServerHost` | `NSNSString`     |    是    | `nil`  | 您部署服务的后端Host                                      |
| `uploadExceptionEnable`    | `BOOL`           |    否    | `YES`  | 收集SDK内部异常上报服务端                                 |
| `debugEnabled`             | `BOOL`           |    否    | `NO`   | 调试模式，会打印SDK log，抛出错误异常，在线上环境务必关闭 |
| `cellularDataLimit`        | `NSUInteger`     |    否    | `10`   | 每天发送数据的流量限制，单位MB                            |
| `dataUploadInterval`       | `NSTimeInterval` |    否    | `15`   | 数据发送的间隔，单位秒                                    |
| `sessionInterval`          | `NSTimeInterval` |    否    | `30`   | 每次访问会话的最大时长，单位秒                            |
| `dataCollectionEnabled`    | `BOOL`           |    否    | `YES`  | 是否采集数据                                              |
| `impressionScale`          | `float`          |    否    | `0`    | 元素曝光事件中的比例因子,范围 [0-1]                       |
| `excludeEvent`             | `NSUInteger`     |    否    | `0`    | 需要过滤的事件类型计算的掩码值                            |
| `ignoreField`              | `NSUInteger`     |    否    | `0`    | 事件中需要过滤的属性计算的掩码值                           |

### 1 设置需要过滤的事件类型 `excludeEvent`
初始化时调用，设置需要过滤的事件类型，设置的事件类型将不会再发送
#### 参数说明
| 参数     | 参数类型 | 说明 |
| :-------  | :------   | :---|
| `excludeEvent` | `NSUInteger` | 需要过滤的事件类型计算得到的掩码值 |

#### 示例

```c
// 当前支持设置的事件类型定义在 `GrowingEventFilter.h` 类中，包括 GrowingFilterEventVisit, GrowingFilterEventCustom, GrowingFilterEventVisitorAttributes, GrowingFilterEventLoginUserAttributes, GrowingFilterEventConversionVariables, GrowingFilterEventAppClosed, GrowingFilterEventPage, GrowingFilterEventPageAttributes, GrowingFilterEventViewClick, GrowingFilterEventViewChange, GrowingFilterEventFormSubmit, GrowingFilterEventReengage

//1、设置单个事件类型进行过滤
configuration.excludeEvent = GrowingFilterEventViewClick;
//2、设置多个事件类型的组合进行过滤
configuration.excludeEvent = (GrowingFilterEventViewClick | GrowingFilterEventViewChange | GrowingFilterEventFormSubmit);
//3、此外，常量 GrowingFilterClickChangeSubmit 专用于过滤 GrowingFilterEventViewClick、GrowingFilterEventViewChange、GrowingFilterEventFormSubmit 这三种事件，等效于设置这三种事件的组合进行过滤
configuration.excludeEvent = GrowingFilterClickChangeSubmit;
```

### 2 设置事件中需要忽略的属性 `ignoreField`
初始化时调用，设置事件中需要忽略的属性，发送的事件中将不再包含这些属性
#### 参数说明
| 参数     | 参数类型 | 说明 |
| :-------  | :------   | :---|
| `ignoreField` | `NSUInteger` | 事件中需要过滤的属性计算的掩码值 |

#### 示例

```c
// 当前支持设置的属性定义在 `GrowingFieldsIgnore.h` 类中，包括 GrowingIgnoreFieldsNetworkState, GrowingIgnoreFieldsScreenWidth, GrowingIgnoreFieldsScreenHeight, GrowingIgnoreFieldsDeviceBrand, GrowingIgnoreFieldsDeviceModel, GrowingIgnoreFieldsDeviceType

//1、设置单个属性进行忽略
configuration.ignoreField = GrowingIgnoreFieldsNetworkState;
//2、设置属性的组合进行忽略
configuration.ignoreField = (GrowingIgnoreFieldsNetworkState | GrowingIgnoreFieldsScreenHeight | GrowingIgnoreFieldsScreenWidth);
//3、此外，常量 GrowingIgnoreFieldsAll 专用于过滤当前支持忽略的所有属性，等效于设置当前支持忽略的所有属性的组合
configuration.ignoreField = GrowingIgnoreFieldsAll;

## 5. 数据采集API
### 1. 数据采集开关 `dataCollectionEnabled`

打开或关闭数据采集

#### 参数说明

| 参数      | 参数类型 | 说明                                |
| :-------- | :------- | :---------------------------------- |
| `enabled` | `BOOL`   | `YES`打开数据采集，`NO`关闭数据采集 |

#### 示例

```c
[[GrowingAutotracker sharedInstance] setDataCollectionEnabled:YES];
```

### 2. 设置登录用户ID `setLoginUserId`

当用户登录之后调用`setLoginUserId` API，设置登录用户ID

#### 参数说明

| 参数     | 参数类型     | 说明                                                         |
| :------- | :----------- | :----------------------------------------------------------- |
| `userId` | `NSNSString` | 长度限制大于0且小于等于1000，如果大于长度1000将只截取前1000长度 |

#### 示例

```c
[[GrowingAutotracker sharedInstance] setLoginUserId:@"112333445"];
```

### 3. 清除登录用户ID  `cleanLoginUserId`

当用户登出之后调用`cleanLoginUserId`，清除已经设置的登录用户ID。

#### 示例

```c
[[GrowingAutotracker sharedInstance] cleanLoginUserId];
```

### 4. 设置用户的地理位置 `setLocation`

设置用户当前的地理位置，基于WGS-84坐标

#### 参数说明

| 参数        | 参数类型 | 说明           |
| :---------- | :------- | :------------- |
| `latitude`  | `double` | 地理坐标点纬度 |
| `longitude` | `double` | 地理坐标点经度 |

#### 示例

```c
[[GrowingAutotracker sharedInstance] setLocation:39.9 longitude:116.36];
```

### 5. 清除用户的地理位置 `cleanLocation`

清除用户当前的地理位置

#### 示例

```c
[[GrowingAutotracker sharedInstance] cleanLocation];
```

### 6. 设置自定义事件 `trackCustomEvent`

发送一个自定义事件。在添加所需要发送的事件代码之前，需要在事件管理用户界面配置事件以及事件级变量。

#### 参数说明

| 参数         | 参数类型                               | 说明                       |
| :----------- | :------------------------------------- | :------------------------- |
| `eventName`  | `NSNSString`                           | 事件名，事件标识符         |
| `attributes` | `NSDictionary<NSNSString, NSNSString>` | 事件发生时所伴随的维度信息 |
| `itemKey`    | `NSNSString`                           | 事件发生关联的物品模型Key  |
| `itemId`     | `NSNSString`                           | 事件发生关联的物品模型ID   |

#### 示例

```java
[[GrowingAutotracker sharedInstance] trackCustomEvent:@"resourceItemTest" itemKey:@"testkey" itemId:@"testid" withAttributes:@{@"ok":@"false"}];
```

### 7. 设置登录用户变量 `setLoginUserAttributes`

以登录用户的身份定义用户属性变量，用于用户信息相关分析。

#### 参数说明

| 参数         | 参数类型                               | 说明         |
| :----------- | :------------------------------------- | :----------- |
| `attributes` | `NSDictionary<NSNSString, NSNSString>` | 用户属性信息 |

#### 示例

```java
[[GrowingAutotracker sharedInstance] setLoginUserAttributes:@{@"fff":@"xxx"}];
```

### 8. 获取设备ID `getDeviceId`

获取设备id，又称为匿名用户id，SDK 自动生成用来定义唯一设备。
如果没有初始化SDK 或者关闭采集开关可能返回值为nil，且可能有IO操作。

#### 示例

```java
[[GrowingAutotracker sharedInstance] getDeviceId];
```

### 9. 设置页面别名 `setPageAlias`

给页面设置一个别名。

#### 属性说明

UIViewController分类声明的属性，设置需要在viewDidAppear执行之前

| 参数               | 参数类型   | 说明     |
| :----------------- | :--------- | :------- |
| `growingPageAlias` | `NSString` | 页面别名 |

#### 示例

```c
- (void)viewDidLoad {
  [super viewDidLoad];
  ...
  self.growingPageAlias = @"xxxx";
  ...
}
```

### 10. 设置忽略的页面 `ignorePage`

被设置忽略的页面，不再触发无埋点的page事件。

#### 属性说明

UIViewController分类声明的属性，设置需要在viewDidAppear执行之前

| 属性                      | 属性类型              | 说明                                                         |
| :------------------------ | :-------------------- | :----------------------------------------------------------- |
| `growingPageIgnorePolicy` | `GrowingIgnorePolicy` | 1. `GrowingIgnoreSelf` 只忽略自己<br> 2. `GrowingIgnoreChildren` 只忽略该页面的子页面<br> 3. `GrowingIgnoreAll` 忽略所有，包括自己和该页面的子页面 |

#### 示例

```c
- (void)viewDidLoad {
  [super viewDidLoad];
  ...
  self.growingPageIgnorePolicy = GrowingIgnoreChildren;
  ...
}
```

### 11. 设置忽略的View `ignoreView`

被设置忽略的VIew，不再触发点击、曝光等任何事件，被忽略的WebView也不会采集Hybrid的事件。

#### 属性说明

UIView 分类声明的属性，设置需要在viewDidAppear执行之前

| 属性                      | 属性类型              | 说明                                                         |
| :------------------------ | :-------------------- | :----------------------------------------------------------- |
| `growingViewIgnorePolicy` | `GrowingIgnorePolicy` | 1. `GrowingIgnoreSelf` 只忽略自己<br/> 2. `GrowingIgnoreChildren` 只忽略该页面的子页面<br/> 3. `GrowingIgnoreAll` 忽略所有，包括自己和该页面的子页面 |

#### 示例

```c
view.growingViewIgnorePolicy = GrowingIgnoreSelf;
```

### 12 设置采集View的曝光事件 `trackViewImpression`

当被设置的View出现在屏幕内时将触发曝光事件

#### 方法说明

UIView分类方法

| 参数         | 参数类型                           | 说明           |
| :----------- | :--------------------------------- | :------------- |
| `eventName`  | `NSString`                         | 曝光的事件名   |
| `attributes` | `NSDictionary<NSString, NSString>` | 曝光的事件属性 |

#### 示例

```c
[self.view growingTrackImpression:@"xxxx" attributes:@{@"111":@"222"}];
```

### 13 停止采集View的曝光事件 `stopTrackViewImpression`

停止采集View的曝光事件

#### 方法说明

UIView分类方法

#### 示例

```c
[self.view growingStopTrackImpression];
```

### 14 设置View唯一Tag `setUniqueTag`

给View设置唯一的Tag，方便点击等事件确定唯一的View，一般用于动态布局的场景

#### 属性说明

 UIView 分类声明的属性

| 属性               | 属性类型   | 说明          |
| :----------------- | :--------- | :------------ |
| `growingUniqueTag` | `NSString` | 需要设置的Tag |

#### 示例

```c
self.view.growingUniqueTag = @"我是一个特别的view";
```

# 6.Pod模块配置项
如果想去掉某个模块，或者打开模块功能，例如禁用IDFA,可以使用Pod配置，见 [Pod模块配置项](https://github.com/growingio/growingio-sdk-ios-autotracker-cdp/wiki/Pod%E6%A8%A1%E5%9D%97%E9%85%8D%E7%BD%AE%E9%A1%B9)