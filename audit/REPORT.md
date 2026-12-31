# GKD 规则审计报告

- 检查时间：2026-12-31T05:10:08.459Z
- 上游订阅 ID/版本：667 / v673
- 清理版订阅 ID/版本：667 / v640
- 上游候选文件：/tmp/upstream-candidate.json5
- 注意：清理版版本落后上游 33 个版本；按要求不自动覆盖。
- 比较结果：上游与清理版存在差异
- 更新策略：校验通过后才写入 upstream.json5；绝不自动覆盖 gkd.json5。

## 校验结果

- JSON5 解析：通过
- 上游订阅 ID：通过
- 清理版订阅 ID：通过
- 上游版本号：通过
- 清理版版本号：通过

## 结构统计

| 指标 | 上游 | 清理版 |
|---|---:|---:|
| 应用数 | 1026 | 1008 |
| 规则组 | 2571 | 2501 |
| 规则总数 | 4094 | 3962 |
| 同组完全重复对象候选 | 0 | 0 |
| 跨组完全重复对象候选 | 23 | 22 |
| 同组选择器条件相同候选 | 1 | 1 |
| 跨组选择器条件相同候选 | 159 | 155 |

## 规则组与规则级差异（按稳定身份匹配）

规则组优先按应用包名 + group.key 匹配；没有 key 时退回应用包名 + group.name。数组索引仅用于定位，不作为身份。这样可避免新增应用或规则组导致后续索引整体偏移而产生误报。

- 上游有、清理版缺失的规则组：70
- 清理版额外规则组：0
- 规则组元数据变化：43
- 存在规则内容变化的匹配组：67
- 身份冲突、无法安全配对的组：0

- 上游新增规则组：AIPro (dulang.chatai.can) / 通知提示-公告通知（app:dulang.chatai.can|key:1，1 条规则）
- 上游新增规则组：AppShare (info.muge.appshare) / 功能类-每日签到[全自动]（app:info.muge.appshare|key:9，7 条规则）
- 上游新增规则组：Breezy Weather (org.breezyweather) / 功能类-打开app自动点击[体感温度]（app:org.breezyweather|key:1，1 条规则）
- 上游新增规则组：Chrome (com.android.chrome) / 功能类-下载-自动确认（app:com.android.chrome|key:2，1 条规则）
- 上游新增规则组：JavDB (xxx.pornhub.fuck) / 更新提示（app:xxx.pornhub.fuck|key:2，1 条规则）
- 上游新增规则组：Luna (com.mt.luna) / 功能类-自动确认下载（app:com.mt.luna|key:1，1 条规则）
- 上游新增规则组：QQ (com.tencent.mobileqq) / 局部广告-可能想认识的人（app:com.tencent.mobileqq|key:25，1 条规则）
- 上游新增规则组：Sunri (com.xlkj.international.sunri) / 全屏广告（app:com.xlkj.international.sunri|key:1，1 条规则）
- 上游新增规则组：Venice AI (com.ai.venice) / 局部广告（app:com.ai.venice|key:1，1 条规则）
- 上游新增规则组：(小米)应用包管理组件 (com.miui.packageinstaller) / 功能类-关闭[未验证应用]提示（app:com.miui.packageinstaller|key:20，1 条规则）
- 上游新增规则组：101围棋 (com.pangqing.weiqi101app) / 更新提示（app:com.pangqing.weiqi101app|key:1，1 条规则）
- 上游新增规则组：安克影音 (com.oceanwing.soundcore) / 权限提示-通知权限（app:com.oceanwing.soundcore|key:1，1 条规则）
- 上游新增规则组：哔哩哔哩 (tv.danmaku.bili) / 全屏广告-视频暂停时的广告（app:tv.danmaku.bili|key:35，1 条规则）
- 上游新增规则组：哔哩哔哩 (tv.danmaku.bili) / 局部广告-视频页直播预约横幅（app:tv.danmaku.bili|key:36，1 条规则）
- 上游新增规则组：测测 (com.xxwolo.cc5) / 权限提示-通知权限（app:com.xxwolo.cc5|key:0，2 条规则）
- 上游新增规则组：测测 (com.xxwolo.cc5) / 全屏广告-小组件弹窗（app:com.xxwolo.cc5|key:1，1 条规则）
- 上游新增规则组：测测 (com.xxwolo.cc5) / 局部广告-右下角浮窗（app:com.xxwolo.cc5|key:2，1 条规则）
- 上游新增规则组：测测 (com.xxwolo.cc5) / 青少年模式-未成年人模式提醒（app:com.xxwolo.cc5|key:3，1 条规则）
- 上游新增规则组：橙啦 (com.xcgl.chengla) / 功能类-自动打卡（app:com.xcgl.chengla|key:1，1 条规则）
- 上游新增规则组：刺猬猫阅读 (com.kuangxiangciweimao.novel) / 全屏广告-Sigmob[广告商]（app:com.kuangxiangciweimao.novel|key:3，2 条规则）
- 上游新增规则组：刺猬猫阅读 (com.kuangxiangciweimao.novel) / 功能类-自动关闭看视频领奖励（app:com.kuangxiangciweimao.novel|key:4，1 条规则）
- 上游新增规则组：抖省省 (com.ss.android.ugc.lifeservices) / 功能类-选择[继续支付]（app:com.ss.android.ugc.lifeservices|key:2，1 条规则）
- 上游新增规则组：抖省省 (com.ss.android.ugc.lifeservices) / 功能类-自动[确认切换]支付方式（app:com.ss.android.ugc.lifeservices|key:3，1 条规则）
- 上游新增规则组：抖省省 (com.ss.android.ugc.lifeservices) / 功能类-确认放弃绑卡支付（app:com.ss.android.ugc.lifeservices|key:4，1 条规则）
- 上游新增规则组：豆包 (com.larus.nova) / 全屏广告（app:com.larus.nova|key:2，1 条规则）
- 上游新增规则组：番茄免费小说 (com.dragon.read) / 功能类-自动[展开]简介（app:com.dragon.read|key:22，2 条规则）
- 上游新增规则组：番茄小说 (com.dragon.read.oversea.gp) / 权限提示-通知权限（app:com.dragon.read.oversea.gp|key:1，3 条规则）
- 上游新增规则组：飞常准业内版 (com.feeyo.vz.pro.cdm) / 开屏广告（app:com.feeyo.vz.pro.cdm|key:1，3 条规则）
- 上游新增规则组：粉笔四六级 (com.fenbi.android.yingyu) / 功能类-每日自动[打卡]（app:com.fenbi.android.yingyu|key:1，1 条规则）
- 上游新增规则组：红果免费漫剧 (com.kylin.read) / 功能类-[上滑]继续观看剧集（app:com.kylin.read|key:1，1 条规则）
- 上游新增规则组：华为阅读 (com.huawei.hwread.dz) / 分段广告-阅读页面广告（app:com.huawei.hwread.dz|key:2，2 条规则）
- 上游新增规则组：华为阅读 (com.huawei.hwread.dz) / 全屏广告（app:com.huawei.hwread.dz|key:3，1 条规则）
- 上游新增规则组：华为阅读 (com.huawei.hwread.dz) / 全屏广告-会员弹窗（app:com.huawei.hwread.dz|key:4，1 条规则）
- 上游新增规则组：华为阅读 (com.huawei.hwread.dz) / 局部广告-右侧小悬浮窗（app:com.huawei.hwread.dz|key:5，1 条规则）
- 上游新增规则组：华为主题 (com.huawei.android.thememanager) / 功能类-禁止添加桌面小组件（app:com.huawei.android.thememanager|key:10，1 条规则）
- 上游新增规则组：京东 (com.jingdong.app.mall) / 功能类-自动进入[快速验证]（app:com.jingdong.app.mall|key:18，1 条规则）
- 上游新增规则组：快对AI (com.kuaiduizuoye.scan) / 局部广告-讲解视频浮窗（app:com.kuaiduizuoye.scan|key:2，1 条规则）
- 上游新增规则组：快手极速版 (com.kuaishou.nebula) / 功能类-[上滑]继续看短剧（app:com.kuaishou.nebula|key:11，1 条规则）
- 上游新增规则组：美团外卖 (com.sankuai.meituan.takeoutnew) / 功能类-付款后自动点击完成（app:com.sankuai.meituan.takeoutnew|key:5，1 条规则）
- 上游新增规则组：荣耀应用市场 (com.hihonor.appmarket) / 功能类-安装应用时自动[忽略]安全检测（app:com.hihonor.appmarket|key:6，2 条规则）
- 上游新增规则组：软件包安装程序 (com.android.packageinstaller) / 功能类-确认[来历不明的应用]（app:com.android.packageinstaller|key:8，1 条规则）
- 上游新增规则组：软件包安装程序 (com.android.packageinstaller) / 通知提示-VIVO-关闭超级守护弹窗（app:com.android.packageinstaller|key:9，1 条规则）
- 上游新增规则组：网易有道词典 (com.youdao.dict) / 功能类-自动[展开释义]（app:com.youdao.dict|key:11，1 条规则）
- 上游新增规则组：微博 (com.sina.weibo) / 全屏广告-小组件弹窗（app:com.sina.weibo|key:28，1 条规则）
- 上游新增规则组：微博 (com.sina.weibo) / 全屏广告-发现页弹窗（app:com.sina.weibo|key:29，1 条规则）
- 上游新增规则组：微博 (com.sina.weibo) / 其他-关闭关注提示（app:com.sina.weibo|key:30，2 条规则）
- 上游新增规则组：微博 (com.sina.weibo) / 全屏广告-连续签到弹窗（app:com.sina.weibo|key:31，1 条规则）
- 上游新增规则组：微博 (com.sina.weibo) / 全屏广告-超话头衔收集瓶弹窗（app:com.sina.weibo|key:32，1 条规则）
- 上游新增规则组：微博 (com.sina.weibo) / 全屏广告-优质博主推荐弹窗（app:com.sina.weibo|key:33，1 条规则）
- 上游新增规则组：沃钱包 (com.unicom.wopay) / 全屏广告-弹窗广告（app:com.unicom.wopay|key:0，1 条规则）
- 上游新增规则组：下厨房 (com.xiachufang) / 功能类-评论区自动展开更多回复（app:com.xiachufang|key:3，1 条规则）
- 上游新增规则组：小红书 (com.xingin.xhs) / 评价提示-评论区满意度询问（app:com.xingin.xhs|key:21，1 条规则）
- 上游新增规则组：小红书 (com.xingin.xhs) / 功能类-自动展开系统折叠评论（app:com.xingin.xhs|key:22，1 条规则）
- 上游新增规则组：小米服务框架 (com.xiaomi.xmsf) / 权限提示-b站申请通知权限（app:com.xiaomi.xmsf|key:1，1 条规则）
- 上游新增规则组：小米应用商店 (com.xiaomi.market) / 功能类-自动[展开]更新内容（app:com.xiaomi.market|key:17，1 条规则）
- 上游新增规则组：雪球 (com.xueqiu.android) / 局部广告（app:com.xueqiu.android|key:4，5 条规则）
- 上游新增规则组：雪球 (com.xueqiu.android) / 全屏广告-开通股票账户（app:com.xueqiu.android|key:5，1 条规则）
- 上游新增规则组：雪球 (com.xueqiu.android) / 功能类-自动点击[查看原图]（app:com.xueqiu.android|key:6，1 条规则）
- 上游新增规则组：雪球 (com.xueqiu.android) / 其他-关闭关注Tip（app:com.xueqiu.android|key:7，1 条规则）
- 上游新增规则组：云成绩 (com.wish.ycj) / 开屏广告（app:com.wish.ycj|key:1，6 条规则）
- 上游新增规则组：支付宝 (com.eg.android.AlipayGphone) / 全屏广告-学生模式体验提示（app:com.eg.android.AlipayGphone|key:36，2 条规则）
- 上游新增规则组：中国移动 (com.greenpoint.android.mc10086.activity) / 全屏广告-卡券兑换成功弹窗（app:com.greenpoint.android.mc10086.activity|key:3，1 条规则）
- 上游新增规则组：中国移动 (com.greenpoint.android.mc10086.activity) / 其他-已订业弹窗提醒（app:com.greenpoint.android.mc10086.activity|key:4，1 条规则）
- 上游新增规则组：中国移动云盘 (com.chinamobile.mcloud) / 评价提示（app:com.chinamobile.mcloud|key:6，1 条规则）
- 上游新增规则组：Choice数据 (com.eastmoney.android.choice) / 权限提示-通知权限（app:com.eastmoney.android.choice|key:1，1 条规则）
- 上游新增规则组：Google Play 商店 (com.android.vending) / 功能类-[仍要安装]可能有害的应用（app:com.android.vending|key:8，2 条规则）
- 上游新增规则组：QQ邮箱 (com.tencent.androidqqmail) / 开屏广告（app:com.tencent.androidqqmail|key:-1，5 条规则）
- 上游新增规则组：UU远程 (com.netease.uuremote) / 更新提示（app:com.netease.uuremote|key:2，1 条规则）
- 上游新增规则组：VIVO服务 (com.vivo.daemonService) / 功能类-自动关闭温度过低提示（app:com.vivo.daemonService|key:1，1 条规则）
- 上游新增规则组：X(推特) (com.twitter.android) / 分段广告-主页信息流推广帖子（app:com.twitter.android|key:16，3 条规则）
- 规则组配置变化：AppShare (info.muge.appshare) / 功能类-每日签到[半自动]；字段：activityIds, desc, fastQuery, name
- 规则组配置变化：Chrome (com.android.chrome) / 功能类-文件可能有害-点击[仍然下载]；字段：actionCd, actionDelay, activityIds, fastQuery
- 规则组配置变化：GitHub (com.github.android) / 功能类-自动批准授权验证；字段：fastQuery
- 规则组配置变化：Gmail (com.google.android.gm) / 局部广告-首页卡片；字段：desc
- 规则组配置变化：QQ (com.tencent.mobileqq) / 局部广告；字段：fastQuery
- 规则组配置变化：QQ (com.tencent.mobileqq) / 分段广告；字段：activityIds
- 规则组配置变化：YouTube (com.google.android.youtube) / 局部广告；字段：activityIds, fastQuery
- 规则组配置变化：(小米)应用包管理组件 (com.miui.packageinstaller) / 功能类-安装来源不可信；字段：enable
- 规则组配置变化：(小米)应用包管理组件 (com.miui.packageinstaller) / 功能类-无视风险继续安装；字段：enable
- 规则组配置变化：(小米)应用包管理组件 (com.miui.packageinstaller) / 功能类-自动勾选[已了解此应用存在风险]；字段：enable
- 规则组配置变化：安全服务/小米手机管家 (com.miui.securitycenter) / 功能类-应用信息页-自启动提示；字段：activityIds, desc, fastQuery
- 规则组配置变化：百度贴吧 (com.baidu.tieba) / 分段广告-信息流广告；字段：activityIds
- 规则组配置变化：哔哩哔哩 (tv.danmaku.bili) / 功能类-自动[展开更多评论]；字段：activityIds, desc, fastQuery, name
- 规则组配置变化：哔哩哔哩 (tv.danmaku.bili) / 功能类-自动[展开]长评论；字段：activityIds, fastQuery, name
- 规则组配置变化：大麦 (cn.damai) / 开屏广告；字段：desc
- 规则组配置变化：钉钉 (com.alibaba.android.rimet) / 功能类-自动点击原图；字段：resetMatch
- 规则组配置变化：番茄免费小说 (com.dragon.read) / 功能类-自动[展开更多]评论；字段：actionCd, desc, fastQuery
- 规则组配置变化：红果免费短剧 (com.phoenix.read) / 功能类-[上滑]继续看短剧；字段：desc
- 规则组配置变化：红果免费短剧 (com.phoenix.read) / 权限提示-通知权限；字段：actionMaximumKey, desc
- 规则组配置变化：华为应用市场 (com.huawei.appmarket) / 功能类-自动安装应用；字段：desc
- 规则组配置变化：京东 (com.jingdong.app.mall) / 局部广告-悬浮广告；字段：activityIds, desc
- 规则组配置变化：快对AI (com.kuaiduizuoye.scan) / 分段广告；字段：activityIds
- 规则组配置变化：快手极速版 (com.kuaishou.nebula) / 全屏广告；字段：activityIds, name
- 规则组配置变化：拼多多 (com.xunmeng.pinduoduo) / 功能类-多多视频每日自动签到；字段：desc
- 规则组配置变化：起点读书 (com.qidian.QDReader) / 功能类-书友圈自动[打卡]；字段：actionDelay, actionMaximum, fastQuery, forcedTime, resetMatch
- 规则组配置变化：汽水音乐 (com.luna.music) / 功能类-全自动看广告领VIP；字段：desc
- 规则组配置变化：网易有道词典 (com.youdao.dict) / 功能类-点击[显示释义]；字段：activityIds, name
- 规则组配置变化：微博 (com.sina.weibo) / 权限提示-通知权限；字段：desc, fastQuery
- 规则组配置变化：微信 (com.tencent.mm) / 功能类-网页版文件传输助手扫码自动授权；字段：actionMaximum, desc, fastQuery, matchTime
- 规则组配置变化：系统升级(VIVO) (com.bbk.updater) / 更新提示；字段：desc, name
- 规则组配置变化：闲鱼 (com.taobao.idlefish) / 分段广告-信息流广告；字段：forcedTime
- 规则组配置变化：闲鱼 (com.taobao.idlefish) / 功能类-自动点击[查看原图]；字段：activityIds
- 规则组配置变化：小黑盒 (com.max.xiaoheihe) / 功能类-签到成功弹窗；字段：matchTime
- 规则组配置变化：小红书 (com.xingin.xhs) / 权限提示-通知权限；字段：activityIds
- 规则组配置变化：小米商城 (com.xiaomi.shop) / 全屏广告-弹窗广告；字段：actionMaximum, matchTime, resetMatch
- 规则组配置变化：携程旅行 (ctrip.android.view) / 全屏广告-弹窗广告；字段：desc
- 规则组配置变化：雪球 (com.xueqiu.android) / 全屏广告；字段：actionMaximum, fastQuery, matchTime, resetMatch
- 规则组配置变化：一个木函 (com.One.WoodenLetter) / 评价提示；字段：desc
- 规则组配置变化：移动爱家 (com.cmri.universalapp) / 全屏广告-弹窗广告；字段：activityIds
- 规则组配置变化：WiFi万能钥匙 (com.snda.wifilocating) / 局部广告-右侧悬浮广告；字段：name
- 规则组配置变化：WiFi万能钥匙 (com.snda.wifilocating) / 局部广告；字段：name
- 规则组配置变化：X(推特) (com.twitter.android) / 分段广告-主页信息流广告；字段：desc
- 规则组配置变化：全局规则 / 开屏广告-全局；字段：apps
- 规则变化：AppShare (info.muge.appshare) / 开屏广告；key=0 字段变化[matches, snapshotUrls]
- 规则变化：AppShare (info.muge.appshare) / 功能类-每日签到[半自动]；key=0 字段变化[activityIds, fastQuery, name, versionCode]；key=1 字段变化[activityIds, excludeSnapshotUrls, matches, name, snapshotUrls, versionCode]；上游独有：key=2 / name=①点击[签到]Compose子页; key=20 / name=②点击[完成]xml; key=21 / name=②点击[完成]ComposeUI; name=③退出[签到页]；清理版独有：(无 key/name)
- 规则变化：Chrome (com.android.chrome) / 功能类-文件可能有害-点击[仍然下载]；无 key 规则可能修改，字段变化[activityIds, fastQuery, matches, snapshotUrls]
- 规则变化：GitHub (com.github.android) / 功能类-自动批准授权验证；key=0 字段变化[matchRoot, matches, name]；无 key 规则可能修改，字段变化[matches, name]
- 规则变化：Gmail (com.google.android.gm) / 局部广告-首页卡片；无 key 规则可能修改，字段变化[activityIds, matches, snapshotUrls]
- 规则变化：JavDB (xxx.pornhub.fuck) / 通知提示-公告弹窗；无 key 规则可能修改，字段变化[activityIds, exampleUrls, matches, snapshotUrls]
- 规则变化：QQ (com.tencent.mobileqq) / 局部广告；key=0 字段变化[fastQuery]；key=1 字段变化[fastQuery]；key=2 字段变化[fastQuery]；key=3 字段变化[fastQuery]；key=4 字段变化[actionDelay, activityIds, exampleUrls, matches, snapshotUrls]；上游独有：key=5; key=6; key=7
- 规则变化：QQ (com.tencent.mobileqq) / 分段广告；key=0 字段变化[snapshotUrls]；key=50 字段变化[snapshotUrls]；key=100 字段变化[snapshotUrls]
- 规则变化：YouTube (com.google.android.youtube) / 全屏广告-会员广告；key=0 字段变化[matches, snapshotUrls]
- 规则变化：YouTube (com.google.android.youtube) / 局部广告；上游独有：key=0; key=1；清理版独有：(无 key/name)
- 规则变化：安全服务/小米手机管家 (com.miui.securitycenter) / 功能类-应用信息页-自启动提示；key=0 字段变化[action, activityIds, fastQuery, matches, snapshotUrls]；清理版独有：key=1
- 规则变化：安小家 (cn.luowice.anxiaojia) / 全屏广告-弹窗广告；上游独有：key=14
- 规则变化：安小家 (cn.luowice.anxiaojia) / 局部广告；key=3 字段变化[matches, snapshotUrls]
- 规则变化：百度贴吧 (com.baidu.tieba) / 分段广告-信息流广告；key=50 字段变化[matches, snapshotUrls]
- 规则变化：哔哩哔哩 (tv.danmaku.bili) / 全屏广告-会员弹窗；key=4 字段变化[activityIds, exampleUrls, excludeSnapshotUrls, matches, snapshotUrls]；上游独有：key=3
- 规则变化：哔哩哔哩 (tv.danmaku.bili) / 分段广告-视频详情页下方推广；key=50 字段变化[matches, snapshotUrls]
- 规则变化：哔哩哔哩 (tv.danmaku.bili) / 功能类-自动[展开更多评论]；上游独有：key=0; key=1；清理版独有：(无 key/name)
- 规则变化：哔哩哔哩 (tv.danmaku.bili) / 功能类-自动[展开]长评论；上游独有：key=0 / name=①点击[展开]; key=1 / name=②坐标点击[展开]；清理版独有：(无 key/name)
- 规则变化：菜鸟 (com.cainiao.wireless) / 全屏广告-弹窗广告；上游独有：key=9
- 规则变化：车来了 (com.ygkj.chelaile.standard) / 局部广告-卡片广告；key=0 字段变化[activityIds, snapshotUrls]
- 规则变化：钉钉 (com.alibaba.android.rimet) / 功能类-自动点击原图；key=0 字段变化[matches]；上游独有：key=1
- 规则变化：抖省省 (com.ss.android.ugc.lifeservices) / 功能类-自动[放弃支付]；无 key 规则可能修改，字段变化[activityIds, snapshotUrls]
- 规则变化：抖音 (com.ss.android.ugc.aweme) / 权限提示-通知权限；无 key 规则可能修改，字段变化[activityIds, matches, snapshotUrls]
- 规则变化：抖音 (com.ss.android.ugc.aweme) / 全屏广告-小组件弹窗；无 key 规则可能修改，字段变化[snapshotUrls]
- 规则变化：豆瓣 (com.douban.frodo) / 开屏广告；key=2 字段变化[excludeMatches, excludeSnapshotUrls]；key=4 字段变化[actionCdKey]；key=10 字段变化[actionCdKey, anyMatches, matches]；key=11 字段变化[anyMatches, matches]；key=12 字段变化[anyMatches, matches, snapshotUrls]；key=13 字段变化[anyMatches, matches]
- 规则变化：番茄免费小说 (com.dragon.read) / 全屏广告；上游独有：key=9 / name=金币奖励弹窗; key=10 / name=坐标点击[x]掉电商惊喜券
- 规则变化：番茄免费小说 (com.dragon.read) / 权限提示-通知权限；key=1 字段变化[matches, snapshotUrls]
- 规则变化：番茄免费小说 (com.dragon.read) / 功能类-自动[展开更多]评论；上游独有：key=1 / name=①[展开]点评; key=2 / name=②[展开]评论/回复; key=3 / name=③剧评详情-点击[展开n条回复]; key=4 / name=③点击[更多]展开长剧评；清理版独有：(无 key/name)
- 规则变化：红果免费短剧 (com.phoenix.read) / 功能类-[上滑]继续看短剧；key=2 字段变化[matches, snapshotUrls]
- 规则变化：红果免费短剧 (com.phoenix.read) / 权限提示-通知权限；上游独有：key=0; key=1；清理版独有：(无 key/name)
- 规则变化：华为应用市场 (com.huawei.appmarket) / 功能类-自动安装应用；key=0 字段变化[name]；key=1 字段变化[exampleUrls, matches, name, preKeys, snapshotUrls]；上游独有：key=20 / name=②点击[继续安装/仍然安装]; key=30 / name=③点击[完成]；清理版独有：key=2
- 规则变化：京东 (com.jingdong.app.mall) / 局部广告-悬浮广告；key=0 字段变化[activityIds, excludeSnapshotUrls, matches, snapshotUrls]；清理版独有：key=1; key=2
- 规则变化：京东 (com.jingdong.app.mall) / 权限提示-通知权限；key=0 字段变化[activityIds, matches, snapshotUrls]；key=1 字段变化[activityIds, matches, snapshotUrls]；上游独有：key=2
- 规则变化：快对AI (com.kuaiduizuoye.scan) / 分段广告；key=1 字段变化[matches, snapshotUrls]；key=20 字段变化[snapshotUrls]
- 规则变化：快手极速版 (com.kuaishou.nebula) / 全屏广告；key=0 字段变化[activityIds, matches]；key=1 字段变化[activityIds]；上游独有：key=2
- 规则变化：慢慢买 (com.manmanbuy.bijia) / 全屏广告-弹窗广告；无 key 规则可能修改，字段变化[excludeSnapshotUrls, matches]
- 规则变化：美团 (com.sankuai.meituan) / 功能类-付款后自动点击完成；key=0 字段变化[name]；key=1 字段变化[exampleUrls, matches, name]
- 规则变化：拼多多 (com.xunmeng.pinduoduo) / 功能类-多多视频每日自动签到；key=0 字段变化[exampleUrls, name]；key=1 字段变化[exampleUrls, matches, name, snapshotUrls]
- 规则变化：起点读书 (com.qidian.QDReader) / 功能类-书友圈自动[打卡]；上游独有：key=0; key=1；清理版独有：(无 key/name)
- 规则变化：汽水音乐 (com.luna.music) / 全屏广告-VIP弹窗；key=3 字段变化[anyMatches, matches]
- 规则变化：汽水音乐 (com.luna.music) / 功能类-全自动看广告领VIP；key=42 字段变化[position, snapshotUrls]；key=43 字段变化[position, snapshotUrls]
- 规则变化：淘宝 (com.taobao.taobao) / 全屏广告-弹窗广告；key=1 字段变化[matches, snapshotUrls]；key=4 字段变化[activityIds, snapshotUrls]；上游独有：key=6
- 规则变化：腾讯文档 (com.tencent.docs) / 开屏广告；key=0 字段变化[matches, snapshotUrls]
- 规则变化：网易有道词典 (com.youdao.dict) / 功能类-点击[显示释义]；无 key 规则可能修改，字段变化[activityIds, exampleUrls]
- 规则变化：微博 (com.sina.weibo) / 权限提示-通知权限；key=0 字段变化[exampleUrls, fastQuery, matches, snapshotUrls]
- 规则变化：微信 (com.tencent.mm) / 功能类-网页版文件传输助手扫码自动授权；无 key 规则可能修改，字段变化[actionMaximum, activityIds, exampleUrls, fastQuery, matchTime, snapshotUrls]
- 规则变化：闲鱼 (com.taobao.idlefish) / 分段广告-信息流广告；key=2 字段变化[excludeSnapshotUrls, matches]；key=20 字段变化[forcedTime, matchRoot, matches]
- 规则变化：闲鱼 (com.taobao.idlefish) / 功能类-自动点击[查看原图]；上游独有：key=0 / name=直接; key=1 / name=反射法；清理版独有：(无 key/name)
- 规则变化：小黑盒 (com.max.xiaoheihe) / 功能类-签到成功弹窗；无 key 规则可能修改，字段变化[snapshotUrls]
- 规则变化：小红书 (com.xingin.xhs) / 权限提示-通知权限；key=0 字段变化[activityIds, exampleUrls, name, snapshotUrls]；key=1 字段变化[exampleUrls, name]；上游独有：key=2 / name=全屏弹窗2
- 规则变化：小红书 (com.xingin.xhs) / 更新提示；key=1 字段变化[matches, snapshotUrls]
- 规则变化：小米商城 (com.xiaomi.shop) / 全屏广告-弹窗广告；key=0 字段变化[actionMaximum, matchTime, resetMatch]；key=1 字段变化[actionMaximum, matchTime, resetMatch]；上游独有：key=2; key=3
- 规则变化：携程旅行 (ctrip.android.view) / 全屏广告-弹窗广告；key=0 字段变化[activityIds, exampleUrls, matches, snapshotUrls]；清理版独有：key=1; key=2
- 规则变化：雪球 (com.xueqiu.android) / 局部广告-信息流广告；无 key 规则可能修改，字段变化[activityIds, exampleUrls, snapshotUrls]
- 规则变化：雪球 (com.xueqiu.android) / 局部广告-评论区广告；无 key 规则可能修改，字段变化[exampleUrls, matches, snapshotUrls]
- 规则变化：雪球 (com.xueqiu.android) / 全屏广告；上游独有：key=0 / name=首页; key=1 / name=小雪理财课；清理版独有：(无 key/name)
- 规则变化：一个木函 (com.One.WoodenLetter) / 评价提示；key=1 字段变化[exampleUrls, matches, snapshotUrls]
- 规则变化：移动爱家 (com.cmri.universalapp) / 全屏广告-弹窗广告；上游独有：key=0 / name=点击1次[7天内不再展示]; key=1; key=2；清理版独有：(无 key/name)
- 规则变化：运动世界 (com.zjwh.android_wh_physicalfitness) / 全屏广告-弹窗广告；key=13 字段变化[matches, snapshotUrls]
- 规则变化：中国移动云盘 (com.chinamobile.mcloud) / 全屏广告-弹窗广告；key=0 字段变化[matches, snapshotUrls]
- 规则变化：WiFi万能钥匙 (com.snda.wifilocating) / 全屏广告-弹窗广告；key=2 字段变化[activityIds, matches, snapshotUrls]
- 规则变化：WiFi万能钥匙 (com.snda.wifilocating) / 局部广告-右侧悬浮广告；key=0 字段变化[activityIds, snapshotUrls]
- 规则变化：WiFi万能钥匙 (com.snda.wifilocating) / 局部广告；key=0 字段变化[activityIds, snapshotUrls]
- 规则变化：X(推特) (com.twitter.android) / 分段广告-主页信息流广告；key=0 字段变化[exampleUrls, snapshotUrls]；key=2 字段变化[excludeSnapshotUrls, matches, snapshotUrls]；key=11 字段变化[matches, preKeys, snapshotUrls]；上游独有：key=3
- 规则变化：X(推特) (com.twitter.android) / 功能类-自动显示可能的垃圾信息；上游独有：key=0; key=1；清理版独有：(无 key/name)
- 规则变化：全局规则 / 开屏广告-全局；key=0 字段变化[anyMatches, snapshotUrls]；key=1 字段变化[anyMatches, snapshotUrls]；上游独有：key=2
- 规则变化：全局规则 / 更新提示-全局；key=0 字段变化[matches, snapshotUrls]

## 完全重复规则对象候选

完整规则对象相同仍不等于可删除；不同应用、不同规则组、组级 enable、Activity、执行顺序和前置规则均可能使其具有不同作用。

- [跨规则组] Gemini (com.google.android.apps.bard) / 其他-⚠️请移步至Google应用规则页(壳App)：$.apps[47].groups[0].rules[0] ↔ $.apps[61].groups[0].rules[0]；组上下文差异：desc, name
- [跨规则组] Gemini (com.google.android.apps.bard) / 其他-⚠️请移步至Google应用规则页(壳App)：$.apps[47].groups[0].rules[0] ↔ $.apps[62].groups[0].rules[0]；组上下文差异：desc, name
- [跨规则组] OMOFUN (com.cyl.musiccy.ou) / 开屏广告：$.apps[84].groups[0].rules[1] ↔ $.apps[85].groups[0].rules[1]；组上下文差异：fastQuery
- [跨规则组] 哔哩哔哩 (tv.danmaku.bili) / 功能类-视频自动x1.5倍速(⚠️三选一)：$.apps[230].groups[23].rules[0] ↔ $.apps[230].groups[24].rules[0]；组上下文差异：desc, key, name
- [跨规则组] 哔哩哔哩 (tv.danmaku.bili) / 功能类-视频自动x1.5倍速(⚠️三选一)：$.apps[230].groups[23].rules[1] ↔ $.apps[230].groups[24].rules[1]；组上下文差异：desc, key, name
- [跨规则组] 哔哩哔哩 (tv.danmaku.bili) / 功能类-视频自动x1.5倍速(⚠️三选一)：$.apps[230].groups[23].rules[2] ↔ $.apps[230].groups[24].rules[2]；组上下文差异：desc, key, name
- [跨规则组] 丁香园 (cn.dxy.idxyer) / 功能类-📋病例视频自动x0.8倍速(⚠️四选一)：$.apps[287].groups[9].rules[0] ↔ $.apps[287].groups[10].rules[0]；组上下文差异：desc, key, name
- [跨规则组] 丁香园 (cn.dxy.idxyer) / 功能类-📋病例视频自动x0.8倍速(⚠️四选一)：$.apps[287].groups[9].rules[0] ↔ $.apps[287].groups[11].rules[0]；组上下文差异：desc, key, name
- [跨规则组] Blued X (com.danlan.xiaolan) / 开屏广告：$.apps[14].groups[0].rules[0] ↔ $.apps[402].groups[0].rules[0]；组上下文差异：priorityTime
- [跨规则组] Blued X (com.danlan.xiaolan) / 开屏广告：$.apps[14].groups[0].rules[0] ↔ $.apps[618].groups[0].rules[0]；组上下文差异：actionMaximumKey, desc, priorityTime
- [跨规则组] 系统界面 (com.android.systemui) / 功能类-自动允许网易云音乐共享整个屏幕：$.apps[746].groups[0].rules[1] ↔ $.apps[746].groups[1].rules[1]；组上下文差异：key, name
- [跨规则组] 系统界面 (com.android.systemui) / 功能类-自动允许网易云音乐共享整个屏幕：$.apps[746].groups[0].rules[2] ↔ $.apps[746].groups[1].rules[2]；组上下文差异：key, name
- [跨规则组] 系统界面 (com.android.systemui) / 功能类-自动允许网易云音乐共享整个屏幕：$.apps[746].groups[0].rules[1] ↔ $.apps[746].groups[2].rules[1]；组上下文差异：key, name
- [跨规则组] 系统界面 (com.android.systemui) / 功能类-自动允许网易云音乐共享整个屏幕：$.apps[746].groups[0].rules[2] ↔ $.apps[746].groups[2].rules[2]；组上下文差异：key, name
- [跨规则组] 系统界面 (com.android.systemui) / 功能类-自动允许USB调试：$.apps[746].groups[3].rules[1] ↔ $.apps[746].groups[4].rules[1]；组上下文差异：desc, key, name
- [跨规则组] 小红书 (com.xingin.xhs) / 功能类-自动倍速⏩x1.25⚠️五选一：$.apps[767].groups[11].rules[0] ↔ $.apps[767].groups[12].rules[0]；组上下文差异：desc, key, name
- [跨规则组] 小红书 (com.xingin.xhs) / 功能类-自动倍速⏩x1.25⚠️五选一：$.apps[767].groups[11].rules[0] ↔ $.apps[767].groups[13].rules[0]；组上下文差异：desc, key, name
- [跨规则组] 小红书 (com.xingin.xhs) / 功能类-自动倍速⏩x1.25⚠️五选一：$.apps[767].groups[11].rules[0] ↔ $.apps[767].groups[14].rules[0]；组上下文差异：desc, key, name
- [跨规则组] Blued X (com.danlan.xiaolan) / 开屏广告：$.apps[14].groups[0].rules[0] ↔ $.apps[1006].groups[0].rules[0]；组上下文差异：key, priorityTime
- [跨规则组] Blued X (com.danlan.xiaolan) / 开屏广告：$.apps[14].groups[0].rules[0] ↔ $.apps[1018].groups[0].rules[0]；组上下文差异：key, priorityTime
- [跨规则组] X(推特) (com.twitter.android) / 分段广告-帖子详情页、搜索页信息流广告：$.apps[1021].groups[1].rules[0] ↔ $.apps[1021].groups[2].rules[0]；组上下文差异：activityIds, desc, key, name
- [跨规则组] X(推特) (com.twitter.android) / 分段广告-帖子详情页、搜索页信息流广告：$.apps[1021].groups[1].rules[1] ↔ $.apps[1021].groups[2].rules[1]；组上下文差异：activityIds, desc, key, name
- [跨规则组] X浏览器 (com.mmbox.xbrowser) / 功能类-自动允许打开外部App：$.apps[1022].groups[0].rules[0] ↔ $.apps[1023].groups[0].rules[0]；组上下文差异：

## 选择器条件字段完全相同候选

比较字段：matches, anyMatches, allMatches, noneMatches, excludeMatches, activityIds, matchTime, preKeys, key。签名相同仅表示这些字段的值相同，不代表动作、规则组或实际 UI 行为相同。

- 上游选择器候选总数：160
- 同一应用包名内候选：25
- 不同应用包名之间候选：135
- 同一规则组内候选：1
- 跨规则组候选：159

### 候选对中的规则级上下文差异字段（出现次数）

- snapshotUrls：145
- exampleUrls：78
- fastQuery：39
- excludeSnapshotUrls：24
- action：20
- name：19
- excludeActivityIds：19
- actionMaximum：3
- actionCd：2
- actionDelay：2
- position：2
- order：1
- matchDelay：1

### 候选对中的规则组级上下文差异字段（出现次数）

- key：103
- name：57
- desc：43
- fastQuery：41
- activityIds：32
- priorityTime：29
- actionMaximum：22
- resetMatch：17
- matchTime：15
- actionMaximumKey：13
- forcedTime：3
- matchRoot：3
- actionDelay：2
- actionCd：1

- [跨规则组] AppShare (info.muge.appshare) / 功能类-每日签到[半自动]：$.apps[7].groups[2].rules[3] ↔ $.apps[7].groups[9].rules[4]；规则级差异：name, snapshotUrls；组级差异：actionCd, actionMaximum, activityIds, desc, forcedTime, key, name, priorityTime, resetMatch
- [跨规则组] OMOFUN (com.cyl.musiccy.ou) / 开屏广告：$.apps[84].groups[0].rules[1] ↔ $.apps[85].groups[0].rules[1]；规则级差异：；组级差异：fastQuery
- [跨规则组] Blued X (com.danlan.xiaolan) / 开屏广告：$.apps[14].groups[0].rules[0] ↔ $.apps[115].groups[0].rules[0]；规则级差异：action, fastQuery, snapshotUrls；组级差异：actionMaximumKey, fastQuery, key, priorityTime
- [跨规则组] Telegram (org.telegram.messenger) / 权限提示-通讯录权限：$.apps[123].groups[2].rules[0] ↔ $.apps[124].groups[2].rules[0]；规则级差异：snapshotUrls；组级差异：key
- [跨规则组] Telegram (org.telegram.messenger) / 功能类-更多-保存到相册：$.apps[123].groups[3].rules[0] ↔ $.apps[124].groups[3].rules[0]；规则级差异：excludeSnapshotUrls, snapshotUrls；组级差异：key
- [跨规则组] Telegram (org.telegram.messenger) / 功能类-只保存单个媒体：$.apps[123].groups[4].rules[0] ↔ $.apps[124].groups[4].rules[0]；规则级差异：snapshotUrls；组级差异：key
- [跨规则组] YouTube (com.google.android.youtube) / 功能类-退出自动关闭小窗：$.apps[147].groups[11].rules[0] ↔ $.apps[150].groups[2].rules[0]；规则级差异：exampleUrls, snapshotUrls；组级差异：key
- [跨规则组] Blued X (com.danlan.xiaolan) / 开屏广告：$.apps[14].groups[0].rules[0] ↔ $.apps[152].groups[0].rules[0]；规则级差异：exampleUrls, snapshotUrls；组级差异：key, priorityTime
- [跨规则组] 爱奇艺极速版 (com.qiyi.video.lite) / 开屏广告：$.apps[187].groups[0].rules[0] ↔ $.apps[189].groups[0].rules[0]；规则级差异：exampleUrls, snapshotUrls；组级差异：desc
- [跨规则组] Blued X (com.danlan.xiaolan) / 开屏广告：$.apps[14].groups[0].rules[0] ↔ $.apps[211].groups[0].rules[0]；规则级差异：exampleUrls, snapshotUrls；组级差异：key, priorityTime
- [跨规则组] Blued X (com.danlan.xiaolan) / 开屏广告：$.apps[14].groups[0].rules[0] ↔ $.apps[222].groups[0].rules[0]；规则级差异：snapshotUrls；组级差异：key, priorityTime
- [跨规则组] 哔哩哔哩 (tv.danmaku.bili) / 功能类-视频自动x1.25倍速(⚠️三选一)：$.apps[230].groups[22].rules[0] ↔ $.apps[230].groups[23].rules[0]；规则级差异：excludeSnapshotUrls, snapshotUrls；组级差异：desc, key, name
- [跨规则组] 哔哩哔哩 (tv.danmaku.bili) / 功能类-视频自动x1.25倍速(⚠️三选一)：$.apps[230].groups[22].rules[1] ↔ $.apps[230].groups[23].rules[1]；规则级差异：snapshotUrls；组级差异：desc, key, name
- [跨规则组] 哔哩哔哩 (tv.danmaku.bili) / 功能类-视频自动x1.25倍速(⚠️三选一)：$.apps[230].groups[22].rules[2] ↔ $.apps[230].groups[23].rules[2]；规则级差异：snapshotUrls；组级差异：desc, key, name
- [跨规则组] 哔哩哔哩 (tv.danmaku.bili) / 功能类-视频自动x1.25倍速(⚠️三选一)：$.apps[230].groups[22].rules[0] ↔ $.apps[230].groups[24].rules[0]；规则级差异：excludeSnapshotUrls, snapshotUrls；组级差异：key, name
- [跨规则组] 哔哩哔哩 (tv.danmaku.bili) / 功能类-视频自动x1.25倍速(⚠️三选一)：$.apps[230].groups[22].rules[1] ↔ $.apps[230].groups[24].rules[1]；规则级差异：snapshotUrls；组级差异：key, name
- [跨规则组] 哔哩哔哩 (tv.danmaku.bili) / 功能类-视频自动x1.25倍速(⚠️三选一)：$.apps[230].groups[22].rules[2] ↔ $.apps[230].groups[24].rules[2]；规则级差异：snapshotUrls；组级差异：key, name
- [跨规则组] 百词斩 (com.jiongji.andriod.card) / 开屏广告：$.apps[208].groups[0].rules[0] ↔ $.apps[234].groups[0].rules[0]；规则级差异：action, exampleUrls, excludeActivityIds, excludeSnapshotUrls, snapshotUrls；组级差异：actionMaximum, key
- [跨规则组] Avmini (com.hongjing.avmini) / 全屏广告：$.apps[9].groups[1].rules[0] ↔ $.apps[242].groups[1].rules[0]；规则级差异：exampleUrls, name, snapshotUrls；组级差异：activityIds, key, name
- [跨规则组] Blued X (com.danlan.xiaolan) / 开屏广告：$.apps[14].groups[0].rules[0] ↔ $.apps[263].groups[0].rules[0]；规则级差异：exampleUrls, fastQuery, snapshotUrls；组级差异：fastQuery, key, priorityTime
- [跨规则组] Blued X (com.danlan.xiaolan) / 开屏广告：$.apps[14].groups[0].rules[0] ↔ $.apps[271].groups[0].rules[0]；规则级差异：action, snapshotUrls；组级差异：actionMaximumKey, key, priorityTime
- [跨规则组] Soul (cn.soulapp.android) / 开屏广告：$.apps[115].groups[0].rules[1] ↔ $.apps[274].groups[0].rules[1]；规则级差异：snapshotUrls；组级差异：actionMaximumKey, fastQuery
- [跨规则组] Blued X (com.danlan.xiaolan) / 开屏广告：$.apps[14].groups[0].rules[0] ↔ $.apps[280].groups[0].rules[0]；规则级差异：fastQuery, snapshotUrls；组级差异：fastQuery, key, priorityTime
- [跨规则组] 刺猬猫阅读 (com.kuangxiangciweimao.novel) / 开屏广告：$.apps[263].groups[0].rules[2] ↔ $.apps[280].groups[0].rules[1]；规则级差异：exampleUrls, snapshotUrls；组级差异：
- [跨规则组] 丁香园 (cn.dxy.idxyer) / 功能类-📋病例视频自动x0.5倍速(⚠️四选一)：$.apps[287].groups[8].rules[0] ↔ $.apps[287].groups[9].rules[0]；规则级差异：snapshotUrls；组级差异：desc, key, name
- [跨规则组] 丁香园 (cn.dxy.idxyer) / 功能类-📋病例视频自动x0.5倍速(⚠️四选一)：$.apps[287].groups[8].rules[0] ↔ $.apps[287].groups[10].rules[0]；规则级差异：snapshotUrls；组级差异：desc, key, name
- [跨规则组] 丁香园 (cn.dxy.idxyer) / 功能类-📋病例视频自动x0.5倍速(⚠️四选一)：$.apps[287].groups[8].rules[0] ↔ $.apps[287].groups[11].rules[0]；规则级差异：snapshotUrls；组级差异：desc, key, name
- [跨规则组] 丁香园 (cn.dxy.idxyer) / 功能类-📖课程视频自动x1.2倍速(❗三选一)：$.apps[287].groups[12].rules[0] ↔ $.apps[287].groups[13].rules[0]；规则级差异：actionCd, actionMaximum；组级差异：desc, key, name
- [跨规则组] 丁香园 (cn.dxy.idxyer) / 功能类-📖课程视频自动x1.2倍速(❗三选一)：$.apps[287].groups[12].rules[0] ↔ $.apps[287].groups[14].rules[0]；规则级差异：actionCd, actionMaximum, snapshotUrls；组级差异：desc, key, name
- [跨规则组] Blued X (com.danlan.xiaolan) / 开屏广告：$.apps[14].groups[0].rules[0] ↔ $.apps[293].groups[0].rules[0]；规则级差异：action, snapshotUrls；组级差异：key, priorityTime
- [跨规则组] 百度地图 (com.baidu.BaiduMap) / 开屏广告：$.apps[211].groups[0].rules[1] ↔ $.apps[296].groups[0].rules[1]；规则级差异：exampleUrls, snapshotUrls；组级差异：key, matchRoot
- [跨规则组] 百词斩 (com.jiongji.andriod.card) / 开屏广告：$.apps[208].groups[0].rules[0] ↔ $.apps[302].groups[0].rules[0]；规则级差异：exampleUrls, excludeActivityIds, excludeSnapshotUrls, snapshotUrls；组级差异：key
- [跨规则组] 抖音 (com.ss.android.ugc.aweme) / 功能类-自动开启[自动连播]：$.apps[302].groups[30].rules[0] ↔ $.apps[303].groups[12].rules[0]；规则级差异：excludeSnapshotUrls, snapshotUrls；组级差异：activityIds, desc, key
- [跨规则组] 抖音 (com.ss.android.ugc.aweme) / 功能类-自动开启[自动连播]：$.apps[302].groups[30].rules[1] ↔ $.apps[303].groups[12].rules[1]；规则级差异：snapshotUrls；组级差异：activityIds, desc, key
- [跨规则组] 抖音 (com.ss.android.ugc.aweme) / 功能类-自动开启[自动连播]：$.apps[302].groups[30].rules[2] ↔ $.apps[303].groups[12].rules[2]；规则级差异：snapshotUrls；组级差异：activityIds, desc, key
- [跨规则组] Avmini (com.hongjing.avmini) / 全屏广告：$.apps[9].groups[1].rules[0] ↔ $.apps[313].groups[0].rules[0]；规则级差异：exampleUrls, fastQuery, name, snapshotUrls；组级差异：activityIds, fastQuery, name
- [跨规则组] 番茄免费小说 (com.dragon.read) / 权限提示-通知权限：$.apps[319].groups[7].rules[0] ↔ $.apps[320].groups[0].rules[0]；规则级差异：snapshotUrls；组级差异：activityIds, key
- [跨规则组] 番茄免费小说 (com.dragon.read) / 权限提示-通知权限：$.apps[319].groups[7].rules[2] ↔ $.apps[320].groups[0].rules[2]；规则级差异：snapshotUrls；组级差异：activityIds, key
- [跨规则组] OmoFun (com.xifeng.fun) / 全屏广告-弹窗广告：$.apps[86].groups[0].rules[0] ↔ $.apps[323].groups[0].rules[0]；规则级差异：actionDelay, fastQuery, snapshotUrls；组级差异：desc, fastQuery, name
- [跨规则组] 懂球帝 (com.dongqiudi.news) / 全屏广告-弹窗广告：$.apps[293].groups[3].rules[1] ↔ $.apps[324].groups[0].rules[1]；规则级差异：exampleUrls, snapshotUrls；组级差异：desc, key, name
- [跨规则组] Blued X (com.danlan.xiaolan) / 开屏广告：$.apps[14].groups[0].rules[0] ↔ $.apps[326].groups[0].rules[0]；规则级差异：snapshotUrls；组级差异：actionMaximum, priorityTime
- [跨规则组] 777影视 (com.changyou.app.qi) / 全屏广告-弹窗广告：$.apps[178].groups[0].rules[1] ↔ $.apps[331].groups[1].rules[1]；规则级差异：exampleUrls, fastQuery, snapshotUrls；组级差异：desc, fastQuery, key, name
- [跨规则组] Avmini (com.hongjing.avmini) / 全屏广告：$.apps[9].groups[1].rules[0] ↔ $.apps[332].groups[0].rules[0]；规则级差异：exampleUrls, fastQuery, name, snapshotUrls；组级差异：actionMaximum, activityIds, fastQuery, matchTime, name, resetMatch
- [跨规则组] 懂球帝 (com.dongqiudi.news) / 全屏广告-数据页弹窗广告：$.apps[293].groups[4].rules[1] ↔ $.apps[332].groups[0].rules[2]；规则级差异：name, snapshotUrls；组级差异：activityIds, key, matchTime, name
- [跨规则组] 百词斩 (com.jiongji.andriod.card) / 开屏广告：$.apps[208].groups[0].rules[0] ↔ $.apps[343].groups[0].rules[0]；规则级差异：exampleUrls, excludeActivityIds, excludeSnapshotUrls, fastQuery, snapshotUrls；组级差异：fastQuery, key
- [跨规则组] Blued X (com.danlan.xiaolan) / 开屏广告：$.apps[14].groups[0].rules[0] ↔ $.apps[346].groups[0].rules[0]；规则级差异：snapshotUrls；组级差异：key, priorityTime
- [跨规则组] 车e兴 (com.anshibo.activity) / 开屏广告：$.apps[250].groups[0].rules[0] ↔ $.apps[347].groups[0].rules[0]；规则级差异：exampleUrls, excludeSnapshotUrls, fastQuery, snapshotUrls；组级差异：fastQuery
- [跨规则组] Blued X (com.danlan.xiaolan) / 开屏广告：$.apps[14].groups[0].rules[0] ↔ $.apps[348].groups[0].rules[0]；规则级差异：action, snapshotUrls；组级差异：actionMaximumKey, priorityTime
- [跨规则组] 百词斩 (com.jiongji.andriod.card) / 开屏广告：$.apps[208].groups[0].rules[0] ↔ $.apps[390].groups[0].rules[0]；规则级差异：action, exampleUrls, excludeActivityIds, excludeSnapshotUrls, fastQuery, snapshotUrls；组级差异：fastQuery
- [跨规则组] 百词斩 (com.jiongji.andriod.card) / 开屏广告：$.apps[208].groups[0].rules[0] ↔ $.apps[395].groups[0].rules[0]；规则级差异：action, exampleUrls, excludeActivityIds, excludeSnapshotUrls, snapshotUrls；组级差异：
- [跨规则组] 百词斩 (com.jiongji.andriod.card) / 开屏广告：$.apps[208].groups[0].rules[0] ↔ $.apps[397].groups[0].rules[0]；规则级差异：action, exampleUrls, excludeActivityIds, excludeSnapshotUrls, fastQuery, snapshotUrls；组级差异：fastQuery, key
- [跨规则组] 华为视频 (com.huawei.himovie) / 开屏广告：$.apps[392].groups[0].rules[0] ↔ $.apps[398].groups[0].rules[0]；规则级差异：snapshotUrls；组级差异：actionMaximumKey
- [跨规则组] Blued X (com.danlan.xiaolan) / 开屏广告：$.apps[14].groups[0].rules[0] ↔ $.apps[402].groups[0].rules[0]；规则级差异：；组级差异：priorityTime
- [跨规则组] 大学搜题酱 (com.zmzx.college.search) / 分段广告-底部卡片广告：$.apps[271].groups[7].rules[1] ↔ $.apps[411].groups[0].rules[1]；规则级差异：name, snapshotUrls；组级差异：activityIds, desc, key, name
- [跨规则组] 海尔智家 (com.haier.uhome.uplus) / 权限提示-通知权限：$.apps[363].groups[1].rules[1] ↔ $.apps[413].groups[1].rules[1]；规则级差异：exampleUrls, snapshotUrls；组级差异：activityIds, fastQuery, key, name
- [跨规则组] 百词斩 (com.jiongji.andriod.card) / 开屏广告：$.apps[208].groups[0].rules[0] ↔ $.apps[414].groups[0].rules[0]；规则级差异：action, exampleUrls, excludeActivityIds, excludeSnapshotUrls, snapshotUrls；组级差异：key
- [跨规则组] 百词斩 (com.jiongji.andriod.card) / 开屏广告：$.apps[208].groups[0].rules[0] ↔ $.apps[416].groups[0].rules[0]；规则级差异：exampleUrls, excludeActivityIds, excludeSnapshotUrls, snapshotUrls；组级差异：
- [跨规则组] Blued X (com.danlan.xiaolan) / 开屏广告：$.apps[14].groups[0].rules[0] ↔ $.apps[427].groups[0].rules[0]；规则级差异：excludeActivityIds, excludeSnapshotUrls, fastQuery, snapshotUrls；组级差异：fastQuery, key, priorityTime
- [跨规则组] Soul (cn.soulapp.android) / 开屏广告：$.apps[115].groups[0].rules[1] ↔ $.apps[427].groups[0].rules[1]；规则级差异：excludeActivityIds, excludeSnapshotUrls, snapshotUrls；组级差异：actionMaximumKey
- [跨规则组] 777影视 (com.changyou.app.qi) / 全屏广告-弹窗广告：$.apps[178].groups[0].rules[1] ↔ $.apps[445].groups[0].rules[1]；规则级差异：exampleUrls, fastQuery, snapshotUrls；组级差异：fastQuery
- [跨规则组] OMOFUN (com.ksf.yyx) / 全屏广告-插屏广告：$.apps[85].groups[2].rules[1] ↔ $.apps[448].groups[0].rules[2]；规则级差异：snapshotUrls；组级差异：key, name
- [跨规则组] 看剧 (com.bx.game.dgg) / 全屏广告-弹窗广告：$.apps[448].groups[0].rules[3] ↔ $.apps[450].groups[0].rules[3]；规则级差异：actionDelay, fastQuery, name, snapshotUrls；组级差异：desc, fastQuery
- [跨规则组] Blued X (com.danlan.xiaolan) / 开屏广告：$.apps[14].groups[0].rules[0] ↔ $.apps[455].groups[0].rules[0]；规则级差异：action, exampleUrls, fastQuery, snapshotUrls；组级差异：actionMaximum, fastQuery, key, priorityTime
- [跨规则组] 安全服务/小米手机管家 (com.miui.securitycenter) / 功能类-高敏感权限自动确定：$.apps[197].groups[4].rules[1] ↔ $.apps[468].groups[0].rules[1]；规则级差异：exampleUrls, snapshotUrls；组级差异：actionMaximum, activityIds, desc, key, matchTime, name, resetMatch
- [跨规则组] Avmini (com.hongjing.avmini) / 全屏广告：$.apps[9].groups[1].rules[0] ↔ $.apps[472].groups[0].rules[0]；规则级差异：exampleUrls, name, snapshotUrls；组级差异：activityIds, desc, key, name
- [跨规则组] 懂球帝 (com.dongqiudi.news) / 全屏广告-数据页弹窗广告：$.apps[293].groups[4].rules[1] ↔ $.apps[473].groups[0].rules[2]；规则级差异：name, snapshotUrls；组级差异：actionMaximum, activityIds, key, name, resetMatch
- [跨规则组] 刺猬猫阅读 (com.kuangxiangciweimao.novel) / 开屏广告：$.apps[263].groups[0].rules[2] ↔ $.apps[474].groups[0].rules[2]；规则级差异：exampleUrls, fastQuery, snapshotUrls；组级差异：fastQuery
- [跨规则组] 美团 (com.sankuai.meituan) / 局部广告-直播讲解悬浮窗：$.apps[505].groups[10].rules[0] ↔ $.apps[506].groups[2].rules[0]；规则级差异：exampleUrls, snapshotUrls；组级差异：key, name
- [跨规则组] OmoFun (com.xifeng.fun) / 全屏广告-弹窗广告：$.apps[86].groups[0].rules[0] ↔ $.apps[522].groups[0].rules[0]；规则级差异：exampleUrls, fastQuery, snapshotUrls；组级差异：actionMaximum, desc, fastQuery, matchTime, resetMatch
- [跨规则组] 百度网盘-三星版本 (com.baidu.netdisk.samsung) / 全屏广告-弹窗广告：$.apps[216].groups[0].rules[0] ↔ $.apps[524].groups[2].rules[0]；规则级差异：fastQuery, name, snapshotUrls；组级差异：activityIds, desc, key, name
- [跨规则组] Avmini (com.hongjing.avmini) / 全屏广告：$.apps[9].groups[1].rules[0] ↔ $.apps[530].groups[0].rules[0]；规则级差异：exampleUrls, name, snapshotUrls；组级差异：actionMaximum, activityIds, desc, matchTime, name
- [跨规则组] 京东读书 (com.jd.app.reader) / 开屏广告：$.apps[429].groups[0].rules[0] ↔ $.apps[536].groups[0].rules[0]；规则级差异：exampleUrls, snapshotUrls；组级差异：key
- [跨规则组] OmoFun (com.xifeng.fun) / 全屏广告-弹窗广告：$.apps[86].groups[0].rules[0] ↔ $.apps[537].groups[1].rules[0]；规则级差异：exampleUrls, fastQuery, snapshotUrls；组级差异：fastQuery
- [跨规则组] 大学搜题酱 (com.zmzx.college.search) / 分段广告-底部卡片广告：$.apps[271].groups[7].rules[1] ↔ $.apps[538].groups[7].rules[1]；规则级差异：snapshotUrls；组级差异：activityIds, desc, key, name
- [跨规则组] 百词斩 (com.jiongji.andriod.card) / 开屏广告：$.apps[208].groups[0].rules[0] ↔ $.apps[539].groups[0].rules[0]；规则级差异：exampleUrls, excludeActivityIds, excludeSnapshotUrls, snapshotUrls；组级差异：
- [跨规则组] 京东读书 (com.jd.app.reader) / 开屏广告：$.apps[429].groups[0].rules[0] ↔ $.apps[549].groups[0].rules[0]；规则级差异：exampleUrls, snapshotUrls；组级差异：
- [跨规则组] 番茄免费小说 (com.dragon.read) / 功能类-看广告自动领奖励：$.apps[319].groups[9].rules[3] ↔ $.apps[549].groups[3].rules[14]；规则级差异：name, snapshotUrls；组级差异：desc, key, name
- [同一规则组] 汽水音乐 (com.luna.music) / 功能类-全自动看广告领VIP_单日：$.apps[549].groups[8].rules[8] ↔ $.apps[549].groups[8].rules[9]；规则级差异：actionMaximum, name, order, position；组级差异：
- [跨规则组] (三星)应用商店 (com.sec.android.app.samsungapps) / 开屏广告：$.apps[158].groups[0].rules[0] ↔ $.apps[553].groups[0].rules[0]；规则级差异：action, exampleUrls, snapshotUrls；组级差异：
- [跨规则组] 123云盘 (com.mfcloudcalculate.networkdisk) / 全屏广告：$.apps[166].groups[0].rules[5] ↔ $.apps[556].groups[1].rules[5]；规则级差异：exampleUrls, snapshotUrls；组级差异：key, name
- [跨规则组] 解压专家 (com.fileunzip.zxwknight) / 全屏广告-弹窗广告：$.apps[420].groups[0].rules[1] ↔ $.apps[561].groups[0].rules[1]；规则级差异：name, snapshotUrls；组级差异：actionMaximum, activityIds, key, matchTime, resetMatch
- [跨规则组] OMOFUN (com.cyl.musiccy.ou) / 开屏广告：$.apps[84].groups[0].rules[0] ↔ $.apps[580].groups[0].rules[0]；规则级差异：fastQuery, snapshotUrls；组级差异：fastQuery
- [跨规则组] 百词斩 (com.jiongji.andriod.card) / 开屏广告：$.apps[208].groups[0].rules[0] ↔ $.apps[598].groups[0].rules[0]；规则级差异：action, exampleUrls, excludeActivityIds, excludeSnapshotUrls, snapshotUrls；组级差异：
- [跨规则组] 百词斩 (com.jiongji.andriod.card) / 开屏广告：$.apps[208].groups[0].rules[0] ↔ $.apps[612].groups[0].rules[0]；规则级差异：action, exampleUrls, excludeActivityIds, excludeSnapshotUrls, snapshotUrls；组级差异：key
- [跨规则组] Blued X (com.danlan.xiaolan) / 分段广告-卡片广告：$.apps[14].groups[1].rules[1] ↔ $.apps[613].groups[0].rules[1]；规则级差异：snapshotUrls；组级差异：activityIds, key
- [跨规则组] Blued X (com.danlan.xiaolan) / 开屏广告：$.apps[14].groups[0].rules[0] ↔ $.apps[618].groups[0].rules[0]；规则级差异：；组级差异：actionMaximumKey, desc, priorityTime
- [跨规则组] 水果派 (com.oneshareclap.malaysian) / 开屏广告：$.apps[628].groups[0].rules[0] ↔ $.apps[630].groups[0].rules[0]；规则级差异：exampleUrls, fastQuery, matchDelay, snapshotUrls；组级差异：fastQuery
- [跨规则组] Blued X (com.danlan.xiaolan) / 开屏广告：$.apps[14].groups[0].rules[0] ↔ $.apps[638].groups[0].rules[0]；规则级差异：snapshotUrls；组级差异：forcedTime, priorityTime
- [跨规则组] OMOFUN (com.cyl.musiccy.ou) / 通知提示-公告弹窗：$.apps[84].groups[1].rules[0] ↔ $.apps[657].groups[0].rules[0]；规则级差异：snapshotUrls；组级差异：key
- [跨规则组] 百度网盘-三星版本 (com.baidu.netdisk.samsung) / 全屏广告-弹窗广告：$.apps[216].groups[0].rules[0] ↔ $.apps[672].groups[1].rules[0]；规则级差异：exampleUrls, fastQuery, snapshotUrls；组级差异：activityIds, desc, fastQuery, key, name
- [跨规则组] MyComic (com.qc.mycomic) / 开屏广告：$.apps[80].groups[0].rules[0] ↔ $.apps[688].groups[0].rules[0]；规则级差异：exampleUrls, fastQuery, snapshotUrls；组级差异：actionMaximum, fastQuery, key, matchTime, resetMatch
- [跨规则组] 荣耀天气 (com.hihonor.android.totemweather) / 分段广告-卡片广告：$.apps[586].groups[1].rules[1] ↔ $.apps[698].groups[0].rules[1]；规则级差异：exampleUrls, snapshotUrls；组级差异：activityIds, key, name
- [跨规则组] 百度贴吧 (com.baidu.tieba) / 开屏广告：$.apps[214].groups[0].rules[1] ↔ $.apps[709].groups[0].rules[1]；规则级差异：snapshotUrls；组级差异：
- [跨规则组] 百度贴吧 (com.baidu.tieba) / 开屏广告：$.apps[214].groups[0].rules[1] ↔ $.apps[710].groups[0].rules[1]；规则级差异：snapshotUrls；组级差异：
- [跨规则组] 京东读书 (com.jd.app.reader) / 开屏广告：$.apps[429].groups[0].rules[2] ↔ $.apps[710].groups[0].rules[2]；规则级差异：exampleUrls, position, snapshotUrls；组级差异：
- [跨规则组] 微博极速版 (com.sina.weibolite) / 分段广告-信息流广告：$.apps[716].groups[0].rules[0] ↔ $.apps[717].groups[1].rules[0]；规则级差异：name, snapshotUrls；组级差异：activityIds, desc, forcedTime, key, matchRoot
- [跨规则组] 爱其意 (com.taitedi.hdd.ayi) / 全屏广告-弹窗广告：$.apps[185].groups[1].rules[0] ↔ $.apps[740].groups[0].rules[0]；规则级差异：exampleUrls, snapshotUrls；组级差异：key
- [跨规则组] 系统界面 (com.android.systemui) / 功能类-自动允许网易云音乐共享整个屏幕：$.apps[746].groups[0].rules[1] ↔ $.apps[746].groups[1].rules[1]；规则级差异：；组级差异：key, name
- [跨规则组] 系统界面 (com.android.systemui) / 功能类-自动允许网易云音乐共享整个屏幕：$.apps[746].groups[0].rules[2] ↔ $.apps[746].groups[1].rules[2]；规则级差异：；组级差异：key, name
- [跨规则组] 系统界面 (com.android.systemui) / 功能类-自动允许网易云音乐共享整个屏幕：$.apps[746].groups[0].rules[1] ↔ $.apps[746].groups[2].rules[1]；规则级差异：；组级差异：key, name
- [跨规则组] 系统界面 (com.android.systemui) / 功能类-自动允许网易云音乐共享整个屏幕：$.apps[746].groups[0].rules[2] ↔ $.apps[746].groups[2].rules[2]；规则级差异：；组级差异：key, name
- [跨规则组] 系统界面 (com.android.systemui) / 功能类-自动允许USB调试：$.apps[746].groups[3].rules[1] ↔ $.apps[746].groups[4].rules[1]；规则级差异：；组级差异：desc, key, name
- [跨规则组] Soul (cn.soulapp.android) / 开屏广告：$.apps[115].groups[0].rules[1] ↔ $.apps[748].groups[0].rules[1]；规则级差异：snapshotUrls；组级差异：actionMaximumKey, fastQuery
- [跨规则组] Soul (cn.soulapp.android) / 开屏广告：$.apps[115].groups[0].rules[1] ↔ $.apps[755].groups[0].rules[1]；规则级差异：fastQuery, snapshotUrls；组级差异：actionMaximumKey, key
- [跨规则组] 小红书 (com.xingin.xhs) / 功能类-自动倍速⏩x0.75⚠️五选一：$.apps[767].groups[10].rules[0] ↔ $.apps[767].groups[11].rules[0]；规则级差异：exampleUrls, snapshotUrls；组级差异：desc, key, name
- [跨规则组] 小红书 (com.xingin.xhs) / 功能类-自动倍速⏩x0.75⚠️五选一：$.apps[767].groups[10].rules[0] ↔ $.apps[767].groups[12].rules[0]；规则级差异：exampleUrls, snapshotUrls；组级差异：desc, key, name
- [跨规则组] 小红书 (com.xingin.xhs) / 功能类-自动倍速⏩x0.75⚠️五选一：$.apps[767].groups[10].rules[0] ↔ $.apps[767].groups[13].rules[0]；规则级差异：exampleUrls, snapshotUrls；组级差异：desc, key, name
- [跨规则组] 小红书 (com.xingin.xhs) / 功能类-自动倍速⏩x0.75⚠️五选一：$.apps[767].groups[10].rules[0] ↔ $.apps[767].groups[14].rules[0]；规则级差异：exampleUrls, snapshotUrls；组级差异：desc, key, name
- [跨规则组] 百词斩 (com.jiongji.andriod.card) / 开屏广告：$.apps[208].groups[0].rules[0] ↔ $.apps[781].groups[0].rules[0]；规则级差异：action, exampleUrls, excludeActivityIds, excludeSnapshotUrls, snapshotUrls；组级差异：priorityTime
- [跨规则组] OmoFun (com.xifeng.fun) / 全屏广告-弹窗广告：$.apps[86].groups[0].rules[0] ↔ $.apps[790].groups[0].rules[0]；规则级差异：fastQuery, name, snapshotUrls；组级差异：actionMaximum, desc, fastQuery, matchTime, resetMatch
- [跨规则组] Soul (cn.soulapp.android) / 开屏广告：$.apps[115].groups[0].rules[1] ↔ $.apps[802].groups[0].rules[1]；规则级差异：fastQuery, snapshotUrls；组级差异：actionMaximumKey
- [跨规则组] 刺猬猫阅读 (com.kuangxiangciweimao.novel) / 开屏广告：$.apps[263].groups[0].rules[2] ↔ $.apps[802].groups[0].rules[2]；规则级差异：exampleUrls, snapshotUrls；组级差异：
- [跨规则组] Avmini (com.hongjing.avmini) / 全屏广告：$.apps[9].groups[1].rules[0] ↔ $.apps[808].groups[1].rules[0]；规则级差异：exampleUrls, fastQuery, name, snapshotUrls；组级差异：actionDelay, actionMaximum, activityIds, desc, fastQuery, key, matchTime, name, resetMatch
- [跨规则组] 豆瓣 (com.douban.frodo) / 全屏广告-弹窗广告：$.apps[306].groups[5].rules[1] ↔ $.apps[808].groups[1].rules[1]；规则级差异：snapshotUrls；组级差异：actionDelay, actionMaximum, activityIds, key, matchTime, resetMatch
- [跨规则组] OMOFUN (com.cyl.musiccy.ou) / 通知提示-公告弹窗：$.apps[84].groups[1].rules[0] ↔ $.apps[815].groups[1].rules[0]；规则级差异：snapshotUrls；组级差异：key
- [跨规则组] EASI (com.easi.customer) / 全屏广告：$.apps[35].groups[0].rules[0] ↔ $.apps[817].groups[0].rules[0]；规则级差异：snapshotUrls；组级差异：
- [跨规则组] Blued X (com.danlan.xiaolan) / 开屏广告：$.apps[14].groups[0].rules[0] ↔ $.apps[824].groups[0].rules[0]；规则级差异：excludeActivityIds, excludeSnapshotUrls, snapshotUrls；组级差异：key, priorityTime
- [跨规则组] 刺猬猫阅读 (com.kuangxiangciweimao.novel) / 开屏广告：$.apps[263].groups[0].rules[2] ↔ $.apps[824].groups[0].rules[2]；规则级差异：exampleUrls, fastQuery, snapshotUrls；组级差异：fastQuery
- [跨规则组] 小猿搜题 (com.fenbi.android.solar) / 评价提示：$.apps[801].groups[0].rules[0] ↔ $.apps[826].groups[0].rules[0]；规则级差异：exampleUrls, snapshotUrls；组级差异：activityIds, desc, key, name
- [跨规则组] 百词斩 (com.jiongji.andriod.card) / 开屏广告：$.apps[208].groups[0].rules[0] ↔ $.apps[828].groups[0].rules[0]；规则级差异：exampleUrls, excludeActivityIds, excludeSnapshotUrls, snapshotUrls；组级差异：
…另有 40 项未展开

## 行为等价审查与安全结论

- 逐项核对时必须同时考虑 matches、anyMatches、allMatches、noneMatches、excludeMatches、activityIds、preKeys、matchTime、key。
- 还必须核对 action/actionCd/actionMaximum/resetMatch、priorityTime/forcedTime、order、actionDelay、position、规则组 enable、disableIfAppGroupMatch 及应用包名。
- snapshotUrls、excludeSnapshotUrls、exampleUrls 是理解规则真实 UI 上下文的重要证据；快照相同或缺失都不能单独证明规则冗余。
- 当前静态审计只能定位候选，不能替代设备上的可复现触发测试，也不能证明不同选择器表达式之间的包含、交集或可达性。
- 不确定项一律保留；只有完整上下文与可复现测试均证明行为不变时，才允许人工删除。
- 本轮未自动删除、合并或改写任何规则。
