#
# Copyright (C) 2025 Your Name <your@email.com>
# This is free software, licensed under the Apache License, Version 2.0.
#
include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-cquauth
PKG_VERSION:=1.1.5
PKG_RELEASE:=1

PKG_MAINTAINER:=lurenjiamax <lurenjiamax@gmail.com>

LUCI_TITLE:=CQU Auth (Chongqing University Authentication)
LUCI_PKGARCH:=all
# 1.1.5: 加固共享/代理检测: 关键词补"代理", 覆盖"根据相关规定，禁止使用代理上网！"文案; 守护进程在
#        在线->未认证时自动拍 diag 快照(门禁踢人时刻的 conntrack/DHCP 现场), 之后登录被拒才有据查.
# 1.1.4: 修正门户计费时长/流量单位 + JSONP 解析加固 + 诊断端口识别兼容单端口规则.
#        页面: 门户 chkstatus 的 time 实为累计计费分钟(在线每分钟+1, 多终端累加),
#              flow 单位实为 KB(见门户首页 flow1/1024=MB), 原先分别误当作秒(差60倍)与字节(差1024倍);
#              两者都是长期累计值, 实测不按月清零(跨 11-01 未归零; 12-01 零点归零一天后次日跳回原值);
#              立即认证/注销成功后清后端缓存并立即刷新表格, 同时清理已禁用接口残留行.
#        ucode: JSONP 提取正则改为匹配最外层 {...}, 防止 msg 含右括号时截断;
#               login/logout 成功后失效对应接口的 chk_cache.
#        diag: 兼容单端口(tcp dport 80)、集合(dport {...})与拓宽(dport != 443)三种 tproxy 规则,
#              修复单端口规则下回退旧列表导致 8080 等被误标为 caught 的问题.
# 1.1.3: 修 rpcd 后端的 shell 命令注入 + 日志打码.
#        ucode: log() 原先把消息原样拼在 logger 后面交给 shell, 而不少日志直接写门户返回的原文
#               (明文 HTTP, 同网段可伪造), 能伪造门户响应的人就能以 root 执行命令. 新增 shq()
#               单引号转义, 所有拼进命令的内容(日志、uclient-fetch 的 URL、诊断脚本参数)都经它;
#               门户返回的 v46ip 必须是合法 IPv4 才会被使用; service 的 action 只收白名单;
#               enable_ecmp 校验接口名/路由表/网关, get_gw 改用 jq --arg (原先拼进 jq 表达式
#               且没加引号, 本来就会报错).
#               删掉 "Generated URL" 日志: 它截取的那段 URL 其实含账号和密码, 之前只是碰巧被
#               shell 当成后台符号的 & 截断才没写出来, 修好引号后会原样泄露.
#        lua+ucode: 日志里的学号/账号打码, 只留首尾各 4 位.
#        ucode: running 改用 pidof; pgrep -f 会把调用它的 sh -c 也算进去, 多报一个 PID.
# 1.1.2: 日志瘦身 + 门户不可达时页面不卡.
#        lua: 查门户带 quiet+fresh, 不再每轮写状态日志与 "Sleeping.."; 改为状态变化时记一行
#             (启动/在线/未认证/门户不可达 之间切换) + 每小时一行心跳. 原先每分钟 3 行,
#             logread 环形缓冲只能保留约 4 小时, 出事后回头查往往已被覆盖.
#        ucode: chkstatus 结果按接口缓存; 页面查询(quiet 不 fresh) 8 秒内用缓存, 否则现查且
#               超时 2s; 守护进程(fresh) 照旧现查 5s. rpcd 串行处理调用, 门户连不上时原先
#               每次都等满 5s, 期间 LuCI 其他请求全部排队.
#        页面: 轮询 5s -> 10s.
# 1.1.1: 修页面状态表重复行 + 页面轮询刷日志.
#        页面: 状态表只列启用的账号, 同一接口只一行(门户状态按接口查, 多账号同接口原先会
#              生成内容相同的重复行, 并成倍查询门户).
#        ucode: get_status 加 quiet 参数, 页面轮询传 quiet 不写日志(原先开着页面每 5 秒
#               写 2 行/账号, 挤掉 logread 环形缓冲里守护进程的有用日志); 守护进程不传, 照常记录.
# 1.1.0: 页面功能增强 + 后端新增 running/get_logs/logout.
#        ucode: +running(pgrep 查守护进程是否存活) +get_logs(页面看 logread) +logout
#               (解绑终端MAC, 失败回退老式 logout, 参考 cqu-net-auth); +ip_to_int 辅助.
#        页面: 新增守护进程存活指示(区别于门户状态)、每账号"立即认证/注销/诊断"按钮、
#              最近日志面板; 在线时长按秒格式化, 流量标注"计费口径·非实时"(实测门户 flow
#              非实时); 修正过时说明("保存后自动生效"), Ping目标/ECMP路由表仅在开 ECMP 时显示.
#        acl: 放行 running/get_logs/logout.
# 1.0.10: 补齐守护进程的运行时依赖 +luci-compat +libubus-lua.
#        /usr/bin/cquauth_client 是 #!/usr/bin/lua, 且 require "luci.model.uci" 与 "ubus";
#        OpenWrt 24.10.x 默认镜像连 lua 都不带, 之前漏声明导致在默认固件上装完守护进程
#        直接 crash loop (procd 重试 11 次后放弃), 只在恰好手动装过 luci-compat 的机器上能跑.
# 1.0.9: 修复"自救反而弄断网"的 bug: 一次瞬时 chkstatus 空响应会导致 ifup 释放正常
#        的 DHCP 租约, 每 60s 重复一次打断进行中的 DHCP, 实测造成 20 分钟断网.
#        lua: is_authenticated(bool) -> portal_state(三态 online/offline/unreachable);
#             新增 iface_link_ok() 用 ubus 查 up+IPv4+默认路由, 链路正常时绝不 ifup;
#             真需要 ifup 时加 300s 退避, 且改为轮询等接口就绪(最多 30s)再认证;
#             删掉 check_authserver/LOGIN_SERVER (ping 判定已被链路检查取代).
#        ucode: get_status 增加 reachable 字段, 区分"门户说未登录"和"门户连不上".
# 1.0.8: 修复开机不自启 + ctx:load 竞态 + ipk 文件所有者问题.
#        init: 删除 boot() 函数 (它阻止 start_service 执行), START=95→99 (晚启动等 ubus 就绪).
#        lua: ctx:load("cquauth") 失败时跳过本轮 (不空转), ENABLED/ENABLE_ECMP 改为 (tonumber()==1) and 1 or 0 确保是数字.
#        ipk: 打包时用 tar --owner=0 --group=0 强制 root, 防止 UID 1000 泄露导致 LuCI 不显示启动项.
# 1.0.7: init 加 service_triggers (procd_add_reload_trigger "cquauth") + reload_service,
#        lua daemon 把 uci 读移到 while 循环每轮重读 + ctx:load("cquauth").
#        修复改账号/切 phone-pc 需要手动 restart cquauth_client 的 bug.
# 1.0.6: 改用 uclient-fetch (OpenWrt 基础组件, 不怕固件 curl/libcurl 版本不匹配),
#        并补上 get_gw 真正依赖的 jq (1.0.5 漏声明导致部分固件 jq 缺失).
LUCI_DEPENDS:=+jq +uclient-fetch +luci-compat +libubus-lua

include $(TOPDIR)/feeds/luci/luci.mk

define Package/$(PKG_NAME)/postinst
#!/bin/sh
chmod 0755 /etc/init.d/cquauth_client /usr/bin/cquauth_client \
           /usr/share/rpcd/ucode/cquauth /usr/share/cquauth/diag-sharing.sh
if [ -z "$${IPKG_INSTROOT}" ] && [ -f /tmp/cquauth.bak ]; then
        mv /tmp/cquauth.bak /etc/config/cquauth
fi
exit 0
endef

# Reserve configs
define Package/$(PKG_NAME)/conffiles
/etc/config/cquauth
endef

define Package/$(PKG_NAME)/preinst
#!/bin/sh
# check if we are on real system
if [ -z "$${IPKG_INSTROOT}" ]; then
        #Backup config file
        cp /etc/config/cquauth /tmp/cquauth.bak
fi
exit 0
endef

# call BuildPackage - OpenWrt buildroot signature
