埋点 SDK只自动采集用户访问事件和APP关闭事件，其他事件均需要开发同学调用相应埋点 API 采集自定义事件。

---

# 开发环境

- Xcode 9.0
- ARC
- iOS 8.0 以上

***

## 1. Cocoapods集成

在你的Podfile文件中添加

```c
pod 'GrowingAnalytics-cdp/Tracker'
```

## 2. 添加 URL Scheme

URL Scheme 是您在 GrowingIO 平台创建应用时生成的该应用的唯一标识。把 URL Scheme 添加到您的项目，以便使用Mobile Debug等功能时唤醒您的应用。  

选择工程 -> Target -> Info -> URL Types -> 添加您的Url Scheme 即可

>  你需要在GrowingIO网站上先创建你的App应用，获取Url Scheme

## 3. SDK初始化配置

1. 导入头文件`"GrowingTracker.h"`,请将以下 `GrowingTracker.startWithConfiguration`加在您的`AppDelegate` 的 `application:didFinishLaunchingWithOptions:` 方法中  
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
[GrowingTracker startWithConfiguration:configuration launchOptions:launchOptions];
```

2. 在appDelegate.m文件中实现urlSchme跳转以及DeepLink跳转的代理方法

```c
// url scheme跳转
- (BOOL)application:(UIApplication *)application
            openURL:(NSURL *)url
  sourceApplication:(NSString *)sourceApplication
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
| `projectId`                | `NSString`       |    是    | `nil`  | 官网的中您的项目ID                                        |
| `urlScheme`                | `NSString`       |    是    | `nil`  | 官网的中您的相应APP的UrlScheme                            |
| `dataSourceId`             | `NSString`       |    是    | `nil`  | 官网的中您的相应APP的DataSourceId                         |
| `dataCollectionServerHost` | `NSString`       |    是    | `nil`  | 您部署服务的后端Host                                      |
| `uploadExceptionEnable`    | `BOOL`           |    否    | `YES`  | 收集SDK内部异常上报服务端                                 |
| `debugEnabled`             | `BOOL`           |    否    | `NO`   | 调试模式，会打印SDK log，抛出错误异常，在线上环境务必关闭 |
| `cellularDataLimit`        | `NSUInteger`     |    否    | `10`   | 每天发送数据的流量限制，单位MB                            |
| `dataUploadInterval`       | `NSTimeInterval` |    否    | `15`   | 数据发送的间隔，单位秒                                    |
| `sessionInterval`          | `NSTimeInterval` |    否    | `30`   | 每次访问会话的最大时长，单位秒                            |
| `dataCollectionEnabled`    | `BOOL`           |    否    | `YES`  | 是否采集数据                                              |

## 5. 数据采集API

### 1. 数据采集开关 `dataCollectionEnabled`

打开或关闭数据采集

#### 参数说明

| 参数      | 参数类型 | 说明                                |
| :-------- | :------- | :---------------------------------- |
| `enabled` | `BOOL`   | `YES`打开数据采集，`NO`关闭数据采集 |

#### 示例

```c
[[GrowingTracker sharedInstance] setDataCollectionEnabled:YES];
```

### 2. 设置登录用户ID `setLoginUserId`

当用户登录之后调用`setLoginUserId` API，设置登录用户ID

#### 参数说明

| 参数     | 参数类型   | 说明                                                         |
| :------- | :--------- | :----------------------------------------------------------- |
| `userId` | `NSString` | 长度限制大于0且小于等于1000，如果大于长度1000将只截取前1000长度 |

#### 示例

```c
[[GrowingTracker sharedInstance] setLoginUserId:@"112333445"];
```

### 3. 清除登录用户ID  `cleanLoginUserId`

当用户登出之后调用`cleanLoginUserId`，清除已经设置的登录用户ID。

#### 示例

```c
[[GrowingTracker sharedInstance] cleanLoginUserId];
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
[[GrowingTracker sharedInstance] setLocation:39.9 longitude:116.36];
```

### 5. 清除用户的地理位置 `cleanLocation`

清除用户当前的地理位置

#### 示例

```c
[[GrowingTracker sharedInstance] cleanLocation];
```

### 6. 设置自定义事件 `trackCustomEvent`

发送一个自定义事件。在添加所需要发送的事件代码之前，需要在事件管理用户界面配置事件以及事件级变量。

#### 参数说明

| 参数         | 参数类型                           | 说明                       |
| :----------- | :--------------------------------- | :------------------------- |
| `eventName`  | `NSString`                         | 事件名，事件标识符         |
| `attributes` | `NSDictionary<NSString, NSString>` | 事件发生时所伴随的维度信息 |
| `itemKey`    | `NSString`                         | 事件发生关联的物品模型Key  |
| `itemId`     | `NSString`                         | 事件发生关联的物品模型ID   |

#### 示例

```java
[[GrowingTracker sharedInstance] trackCustomEvent:@"resourceItemTest" itemKey:@"testkey" itemId:@"testid" withAttributes:@{@"ok":@"false"}];
```

### 7. 设置登录用户变量 `setLoginUserAttributes`

以登录用户的身份定义用户属性变量，用于用户信息相关分析。

#### 参数说明

| 参数         | 参数类型                           | 说明         |
| :----------- | :--------------------------------- | :----------- |
| `attributes` | `NSDictionary<NSString, NSString>` | 用户属性信息 |



#### 示例

```java
[[GrowingTracker sharedInstance] setLoginUserAttributes:@{@"fff":@"xxx"}];
```

### 8. 获取设备ID `getDeviceId`

获取设备id，又称为匿名用户id，SDK 自动生成用来定义唯一设备。
如果没有初始化SDK 或者关闭采集开关可能返回值为nil，且可能有IO操作。

#### 示例

```java
[[GrowingTracker sharedInstance] getDeviceId];
```

# 6.Pod模块配置项
如果想去掉某个模块，或者打开模块功能，例如禁用IDFA,可以使用Pod配置，见 [Pod模块配置项](https://github.com/growingio/growingio-sdk-ios-autotracker-cdp/wiki/Pod%E6%A8%A1%E5%9D%97%E9%85%8D%E7%BD%AE%E9%A1%B9)