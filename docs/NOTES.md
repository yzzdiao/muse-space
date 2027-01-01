# 使用与排查记录

## 已验证环境
- 设备：小米 HyperOS，Android 17（API 37），arm64-v8a
- 已测应用：Meta Muse (`com.facebook.aura`) 与 DeepSeek (`com.deepseek.chat`) 均可克隆并进入各自登录页
- 应用并非 Muse 专用：底层是 BlackBox / NewBlackbox 通用虚拟容器，安装页列出全部已装第三方应用

## 已知问题
- 部分虚拟空间内应用出现无法联网；怀疑与 Android 17 下 `IConnectivityManagerProxy` / `IDnsResolverProxy` 的网络能力伪造和 DNS 回退有关，尚未定位到具体失败点。
- 强风控应用（微信/支付宝/银行/大型游戏）不保证兼容，属免 Root 虚拟容器共性限制。

## 签名与升级
- 本仓库附带的 v1.1.0 APK 为上游作者签名 `CN=MuseSpace`。后续自编译发版若换签名，Android 将拒绝覆盖安装，需先卸载旧版（会清空分身数据）。
- 商用前请固定自有 keystore，保留 LICENSE / NOTICE 与上游归属，不使用上游商标背书。
