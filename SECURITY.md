# 安全、隐私与兼容性边界

本文件是项目检查说明，不是对第三方DNS运营方的安全认证。核查日：2026-12-02。

配置只有 `com.apple.dnsSettings.managed` 一个载荷，协议HTTPS，服务 `https://dns.adguard-dns.com/dns-query`，六个有限域名的 `SupplementalMatchDomains`；不使用空字符串、通配符或泛主API整域。允许手动移除，有独立标识和UUID；不含根证书、MDM、代理、邮件账号、VPN节点、Web Clip、遥测、App下载或远程脚本。

按 Apple 配置模型，匹配域及其子域交给此DNS，不能按App或广告位隔离；非匹配域未主动指定该服务，不代表证明整个工作网络行为完全不变。现有VPN、自有HTTPDNS、IP直连与缓存可改变生效路径；不要求用户更改VPN来制造通过结果。没有物理手机访问，真实安装/恢复/工作兼容性都为PHONE_TEST_REQUIRED。

服务方处理域名、来源IP和查询时序等必要元数据。AdGuard隐私政策描述聚合统计与匿名域名数据库，不能据此称“无第三方数据处理”。公共服务器策略可能变化或误拦，没有本项目可控的逐条白名单、规则版本锁定或服务保证。域名属于多个App共用SDK时，其他App同域功能也可能受影响。

当前电脑的A/AAAA过滤/非过滤对照见 `dns-observation.json`，只证明当前查询响应；不能证明红果短剧使用这些接口，不能证明积分、正片、工作网络正常。正常域名只是误拦截样本，不是完整保护清单。`verify.py`模拟匹配边界也不是iPhone实测。

奖励广告风险已明确：同路线原始漫剧配置有用户反馈在配置存在时奖励广告加载失败，移除后恢复。最新回测的具体App与版本未再次确认，不据此声称只影响某一个App。本候选没有真机奖励流程记录，不尝试奖励伪造或绕过验证。

公开包不含用户图片、身份、账号、Key、Mac路径或私有网络信息。公开DNS响应中的IP是查询的公共目标记录，不是用户来源IP。构建和验证脚本只使用Python标准库，无网络请求、不读环境凭据、不改系统网络；输出限项目内 `build/` 或 `profiles/`，拒绝路径穿越和软链接目标。

原生载荷iOS14起支持，但App要求另计；固定官方schema在iOS27标为deprecated。schema字段/类型检查、plist语法、源码构建和有限误拦截样本可在电脑检查，Apple设备实际接受/安装行为只能由手机确认。不把弃用解释为立即移除或长期兼容保证。

参考资料：

- Apple固定schema：https://github.com/apple/device-management/blob/9e7fdbe23990b2551c4b29b39bc8b0de956805eb/mdm/profiles/com.apple.dnsSettings.managed.yaml
- Apple DNS配置：https://developer.apple.com/documentation/devicemanagement/dnssettings
- Apple VPN与加密DNS：https://developer.apple.com/videos/play/wwdc2020/10047/
- AdGuard公共服务：https://adguard-dns.io/en/public-dns.html
- 隐私政策：https://adguard-dns.io/en/privacy.html

若发现凭据泄漏，不要把Secret贴到公开Issue。普通兼容性问题按TESTING.md脱敏反馈即可。维护不保证响应时限或所有问题都能在当前约束下解决。
