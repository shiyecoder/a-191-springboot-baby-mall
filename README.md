# 基于SpringBoot+Vue的育婴商场系统

**项目编号** `A-191`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-191，基于SpringBoot+Vue的育婴商场系统」。具体材料以回复为准。

## 项目简介

为管理员提供商品、会员、订单、分类、用户、优惠券等后台管理能力，保证基础数据可维护、业务记录可追溯。

后端由 MemberController、MemberLevelController 承载，对应前端页面 1 个。

后端由 CouponController、PortalController 承载，对应前端页面 1 个。

#### 适用角色

- **普通用户 (member)**　浏览商品、下单、评价、参与营销活动。
- **管理员 (admin)**　后台所有管理功能，菜单依角色动态加载。
- **运营 (operator)**　仅商品/订单/内容/营销，无系统管理权限。

#### 核心功能

- **依据论文（图**　基于 Spring Boot 的育婴商城的设计与实现）以及补充要求。

手机号/用户名 + 密码注册（密码 BCrypt 加密）。

**商品管理模块**

- **品牌管理**　品牌 CRUD（名称 / Logo / 产地 / 状态）。商品选择品牌下拉、前台按品牌筛选。
- **SKU 规格**　同一 SPU 下多规格（色号/容量/套餐等），详情页可选。下单及库存按 SKU 维度。
- **商品发布**　草稿 → 提交 → 上架。按分类、关键字、品牌、适用月龄、价格区间搜索。分页。
- **低库存预警**　可设置安全阈值，低于阈值时后台顶部/控制台提醒管理员补货。

**订单管理模块**

- **订单查询**　按订单号/用户/状态/时间范围。分页。
- **订单状态**　待付款 → 已付款 → 待发货 → 已发货 → 已完成。可取消/退款。
- **订单处理**　管理员发货（填快递单号）、确认收货、关闭订单。
- **下单事务**　下单时同时完成 库存校验、库存扪减、订单写入，任一环节失败全部回滚。
- **会员端**　在「我的订单」发起退货退款或换货申请（仅本人且已付款/已发货/已完成状态可以发起）。
- **后台端**　售后列表可查看、审核通过/拒绝、记录处理结果与备注。
- 退款通过后订单状态转为已退款，释放对应锁定库存。

- **广告位管理**　首页轮播图（图片上传 + 跳转链接 + 排序 + 起止时间）。

**优惠营销模块**

- **优惠券**　名称、类型（满减/折扣/直减）、面额、门槛、有效期、库存、状态。
- **积分规则**　行为类型（下单/评价/签到）、奖励积分、抵扣比例。
- **育儿打卡管理**　配置打卡活动、奖励规则、起止时间。会员每日打卡获得积分/优惠券。

**用户前台 (User Web)**

- **商品列表**　支持按分类/品牌/适用月龄/价格区间/销量等多维度筛选与排序。
- **商品详情**　轮播图 + 规格选择 (SKU) + 库存状态提示 + 加购物车/立即购买。
- **下单**　选地址 → 优惠券/积分 → 提交 → 支付。库存不足拦截并提示。
- **我的订单**　全部/待付款/待发货/待收货/已完成/已退款/已关闭。支持付款、取消、确认收货、申请退款/退货/换货。
- **商品评价**　已完成订单可发表评价（星级+内容+图片）。详情页陕示历史评价与平均分。

#### 业务流程与规则

**全局技术与样式约束**

SQL 每张表 充分测试数据，create_time 跨多日真实分布。全局时间格式化函数（dayjs 封装）formatTime(value, pattern)。隐藏「菜单管理」与「分配菜单中的菜单管理项」。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-191/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-191/01.jpg)
[![演示视频 00:04](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-191/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-191/02.jpg)

[![演示视频 00:09](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-191/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-191/03.jpg)
[![演示视频 00:14](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-191/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-191/04.jpg)

[![演示视频 00:29](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-191/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-191/05.jpg)
[![演示视频 00:36](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-191/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-191/06.jpg)

[![演示视频 00:48](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-191/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-191/07.jpg)
[![演示视频 01:13](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-191/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-191/08.jpg)

[![演示视频 01:15](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-191/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-191/09.jpg)
[![演示视频 02:34](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-191/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-191/10.jpg)

图片来自演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-191」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
