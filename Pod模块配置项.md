# Pod模块配置项

在podfile文件中，可以可选配置如下模块

- `禁用`IDFA

```c
pod 'GrowingAnalytics/DISABLE_IDFA'
```
禁用后，不再获取IDFA，也不再调用相关接口，详情见 `GROWING_ANALYSIS_DISABLE_IDFA` 代码部分。

- `启用`加密（压缩+加密）

```c
pod 'GrowingAnalytics/ENABLE_ENCRYPTION'
```

启用后，事件发送使用压缩+加密的方式，Post请求不再为明文，详情见 `GROWING_ANALYSIS_ENABLE_ENCRYPTION` 代码部分
