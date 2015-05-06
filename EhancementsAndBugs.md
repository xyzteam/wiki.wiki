## Enhancements And Bugs
* 系统安装到信息办测试服务器，供信息办安全检测
* 系统切换到信息办正式机器上 （安装到正式服务器， 开通新域名， 修改微信配置）
* 电影座位按三列显示
* 电影排片时，可设定多少小时停止线上售票，缺省24小时
* 电影订票时，如果最近1月内累计2次订票未取票，不允许订票。


##Closed Enhancements And Bugs
### 后台问题：
* 备案号和联系邮件,放到footer里面 CLOSED
* 生产环境不能提交修改 CLOSED
* 生产环境所有用到bootstrap或者simple form的格式显示有问题 CLOSED
* 在商家点赞时,登陆,应该维持在原来页面.目前是跳到首页. CLOSED
* 需要写脚本，导入访问日志到数据库里。 CLOSED
* 添加一个角色，需要刷新才能继续添加。 CLOSED
* 生产环境图标不能显示,CLOSED
* 购物里，购物清单里，下载清单，出错  -fixed,CLOSED
* merchant角色的用户，不能增加推荐商品 --fixed,CLOSED
* 订单发货时，页面刷新后，需要能够保留原来过滤条件。--fixed,CLOSED
* 创建用户，加提示“用户名（最低5个字符）", --FIXED, CLOSED
* 修改商户，增加图片时出错。--FIXED, CLOSED
* 新增宝贝，有图片时出错。--FIXED, CLOSED
* 修改宝贝，增加图片时出错。--FIXED, CLOSED
* 购物管理里清单下载，点”下载清单“时出错。 --已修改，请重测， CLOSED
* 退出登陆，会打开微信端，不能返回后台-- FIXED， CLOSED
* 访问 www.xyzteam.com/admin，需要能打开后台网站 -- FIXED， CLOSED
* 修改密码不能工作-- FIXED， CLOSED
* 影片上映，点开时空的  --电影暂未开发，上线时会从menu中去除 -- FIXED, CLOSED


### 微信问题：
* 购物连接 -- FIXED， CLOSED
* 生产机的商户清单，目前不是根据点赞数量倒排。 CLOSED
* 我的手机，出现过2次微信登陆问题，目前不能微信登陆，自动跳到后台登陆页面 CLOSED
* 购物中，点购买时，支付方式：在线支付，暂时关掉，不让选。 CLOSED
* 购物修改数量后，才有总价。如果缺省数量，总价为空。 CLOSED
* 库存为0的时候,应该不让购买.目前是数量显示为空. CLOSED
 